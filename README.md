# 🧹 opencode-prune

> Clean up sessions in the opencode database – **the analysis (dry run) is the default**,
> deleting only happens with `--apply`.

| | |
|---|---|
| 🏃 Dry run first | `./oc-prune-db.sh` – nothing is modified |
| 💥 Delete | `./oc-prune-db.sh --apply` – export, then delete |
| 🗜️ Compact | `./oc-prune-db.sh --vacuum` – verified backup of the database, then compact it |
| 🧹 V1 leftovers | `./oc-prune-db.sh --cleanup-legacy` – backup, then delete stale V1 rows a v2 migration left behind |
| 🔒 Database | read-only (`sqlite3 -readonly`), the exceptions are `--vacuum` and the legacy cleanup |
| 📦 Export | every session is exported to `BACKUP` **before** it is deleted |
| 🛰️ Remote backup | with `BACKUP_REMOTE`, the full database copy before `--vacuum`/`--cleanup-legacy` goes over SSH/rsync |
| 🧪 Vacuum stage | with `VACUUM_STAGE`, a temporary compacted copy can live on another filesystem (e.g. scratch) when the DB disk is too small |
| 🧬 Schemas | works with both opencode **v1** (`session`/`message`/`part`) and **v2** (`session_v2`/`session_message`/`session_part`) |

---

## 📑 Contents

- [✨ What you get](#-what-you-get)
- [🗑️ Deletion rules](#-deletion-rules)
- [🧭 Command reference](#-command-reference)
- [📁 Files](#-files)
- [⚙️ Configuration](#-configuration)
- [🚀 Deleting sessions](#-deleting-sessions)
- [🗜️ Reclaiming disk space](#-reclaiming-disk-space)
- [🗄️ Database access](#-database-access)
- [🧰 Requirements](#-requirements)
- [⚠️ Gotchas](#-gotchas)

---

## ✨ What you get

```
Database (read-only): $HOME/.local/share/opencode/opencode.db
  schema v2 (session_v2/session_message/session_part)
  V1 rows 0 (left over by the v2 migration; cleaned with --cleanup-legacy)
  opencode 2.0.12 (CLI) | sessions up to 2.0.12 (3 versions)
  file 4.59 GiB | WAL 59.1 MiB | freelist 0 B (0.0 %)
  sessions 381 (+ 199 subagents)
  Missing directories:
    /home/user/projects/legacy-tool                4 sessions (+2 subagents)
    /home/user/projects/gone-again                 3 sessions
  event 4.04 GiB | part 297.7 MiB | message 240.1 MiB | session 316.0 KiB
  orphan events 0 (0 B) | data per directory: cached (snapshot v2/completed/580/0)

Rule: older than 30 days, keep at least 3 per directory
Rule: missing directory, keep nothing
Cutoff: 2026-09-06

DIRECTORY                                   COUNT      NEWEST      OLDEST   DELETE        MB    NOTE
/home/user/projects/legacy-tool                4  2026-08-10  2026-08-10        4       7.2 missing
/home/user/projects/demo-app                  25  2026-09-28  2026-09-20        0    1773.8

Total: 381 sessions in 34 directories, 267 deletable

Dry run. To delete: ./oc-prune-db.sh --apply
```

### 📊 Columns

| Column | Emoji | Meaning |
|---|---|---|
| `COUNT` | 🔢 | top-level sessions in the directory (subagent sessions not counted) |
| `NEWEST` / `OLDEST` | 📅 | date of the youngest / oldest session |
| `DELETE` | 🗑️ | how many sessions `--apply` would remove |
| `MB` | 💾 | event + message/part data of that directory in the database (`-` while sizes are not computed yet) |
| `NOTE` | 🏷️ | `missing` = directory no longer exists, `purge` = below `PURGE_ROOTS`, `worktree` = below `WORKTREE_ROOTS`, `outside` = outside of `ROOT` |

### 📈 Besides the table

| | |
|---|---|
| 📂 | **Missing directories** with their session and subagent counts – your main cleanup targets |
| version | **Installed CLI** (`oc_cli_version`) and the `version` values the sessions in the active schema were written with; a mismatch between CLI major and schema is called out (`WARNING` for a v1 CLI on a v2 database, a note for a v2 CLI on a v1 database) |
| 🏭 | **Table sizes** (`event`, `part`/`session_part`, `message`/`session_message`, `session`/`session_v2`) and the **freelist** – space inside the file that a `--vacuum` could give back |
| 🧹 | **V1 rows** left over by a v2 migration (rows in `session` without a `session_v2` counterpart) – removed with `--cleanup-legacy` |
| 🕳️ | **Orphan events** without a session (should be `0`) |
| ⏱️ | **Scan progress** per directory (`oc-prune.sh`) or a single `0 s` query (`oc-prune-db.sh`) |

---

## 🗑️ Deletion rules

1. 🕰️ **Default**: sessions older than `DAYS` (default **30**) – but the `MIN` (default **3**)
   youngest sessions of each directory always stay.
2. 🌿 **Worktrees**: directories below `WORKTREE_ROOTS` (colon-separated, empty = off)
   use `WORKTREE_DAYS` (default **1**) and `WORKTREE_MIN` (default **0**) instead: all
   sessions older than one day are deleted, none are kept.
3. 🧨 **Purge**: directories below `PURGE_ROOTS` (colon-separated, empty = off) are
   always deleted completely – regardless of age and without keeping a minimum. This
   has priority over the worktree and default rules.
4. 🚫 **Missing directory**: if the directory is gone, **nothing is kept** – not even
   recent sessions.
5. 🧬 On top of that the **subagent sessions** of those directories are removed, because
   the session tables have no `CASCADE` on `parent_id`.
6. 🧹 In a database that opencode **v2** migrated in place, deleting through the v2 CLI
   leaves the old V1 rows (`session`, `message`, `part`) behind. `--apply` therefore
   removes the V1 copy of every deleted session subtree as well; rows of sessions that
   were already deleted in v2 are removed separately with `--cleanup-legacy`.

Priority in the table and target list: **missing → purge → worktree → default**.

---

## 🧭 Command reference

Every command starts with the same report and the same table – only the options after
that differ. Steps in **bold** are the ones that change something.

### `./oc-prune-db.sh` (no option) – dry run

1. read environment and `.env`
2. detect the schema (V1, V2 or V2 with a still-running migration) and open the
   database **read-only**: file size, WAL, freelist, session count,
   missing directories, table sizes, V1 leftovers, orphan events, data per directory
3. **read-only scan** of all top-level sessions (one `SELECT`; `oc-prune.sh` runs
   `opencode session list` per directory instead)
4. the table with the `DELETE` counts and the total
5. `Dry run. To delete: …` – nothing is exported, nothing is deleted, the database is
   never opened writable

### `--apply` – export and delete

1. 🛑 `pgrep -x opencode` / `pgrep -x opencode2` – abort with code 1 while an instance runs
2. abort if a **V1 → V2 migration is still running** (the `kv` state is not `completed`)
3. `Export to: $BACKUP`, create the directory
4. build the target list (rules 1–3), subagents of missing directories first
5. **per session**: `opencode export <id>` (v1) or `opencode session export <id>` (v2)
   `> $BACKUP/<directory>/<id>.json` → an empty export **aborts** the run →
   `opencode session delete <id>`
6. in a migrated v2 database: delete the **stale V1 copy** of the session subtree
   (`DELETE FROM session …`, cascades to `message`/`part`)
7. `Freelist after delete: …` plus the hint to compact with `--vacuum`

### `--cleanup-legacy` – remove V1 leftovers (backup-first)

1. 🛑 `pgrep -x opencode` / `pgrep -x opencode2` – abort with code 1 while an instance runs
2. abort unless the schema is **V2 with a completed migration** (and V1 tables exist)
3. **backup** exactly like `--vacuum` (skipped with `--no-backup`): full database copy
   in `$BACKUP` or, with `BACKUP_REMOTE`, uploaded via `rsync`
4. **delete every `session` row without a `session_v2` counterpart** in one transaction
   (`PRAGMA foreign_keys=ON`) – the old `message`/`part` rows cascade
5. nothing else is touched; combine with `--apply`/`--vacuum` as needed

### `--vacuum` – backup and compact (with or without `--apply`)

1. 🛑 `pgrep -x opencode` / `pgrep -x opencode2` – abort with code 1 while an instance runs
2. **backup** (skipped with `--no-backup`):
   - without `BACKUP_REMOTE`: `$BACKUP` must already exist and have at least the
     size of the database free →
     `sqlite3 -readonly "$DB" ".backup '$BACKUP/opencode-<timestamp>.db'"` →
     size compared with the original → `PRAGMA integrity_check` on the copy.
     That check reads the whole copy **again**; on a network target it can take as
     long as the copy itself, so the run announces it with a progress line
   - with `BACKUP_REMOTE`: the remote directory must exist, be writable by the
     SSH user and have at least the database size free →
     `PRAGMA wal_checkpoint(TRUNCATE)` must leave an empty WAL →
     `PRAGMA integrity_check` on the database → `rsync` streams the raw
     file to `host:path/opencode-<timestamp>.db` (no local copy) → `sha256sum`
     is compared on both sides
3. **space check**: the filesystem of the database must have the **expected compacted
   size** (live pages + a safety margin: 10 %, at least 256 MiB) free – not 2× the
   file size, because we use `VACUUM INTO`
4. **if that check fails and `VACUUM_STAGE` is set**: the stage must already exist, be
   writable, lie on a **different filesystem** than the database and have the expected
   compacted size free. On success the copy is written there, verified, then installed
   as described below
5. **otherwise, if a terminal is attached**: the question
   `Do it via the backup target? [y/N]` – on `y` the compacted copy is written to
   `$BACKUP` and installed ([details](#when-the-disk-is-too-small)), on `n` the run
   stops without changing anything. The local space is checked against the **actual**
   size of the compacted copy: if the DB filesystem can hold it, the copy is placed
   next to the DB and swapped atomically; otherwise `cp` overwrites the database after
   truncating it, so it fits as long as `compacted ≤ file + free`
6. `PRAGMA wal_checkpoint(TRUNCATE)` – abort if the WAL stays non-empty
7. `PRAGMA integrity_check` on the database
8. **`VACUUM INTO`** – either `$DB.vac`, `$VACUUM_STAGE/vacuum-<ts>.db` or
   `$BACKUP/vacuum-<ts>.db`; the original is untouched if anything fails
9. `PRAGMA integrity_check` on the copy, then the **swap**: `mv` over `$DB` if the copy
   was written next to it, otherwise copy to `$DB.vac` for an atomic swap when space
   allows, or `cp` over `$DB` as the in-place fallback; the old `-wal`/`-shm` are
   removed, `journal_mode=wal` is restored. Verified staging copies stay until the
   database passed `integrity_check`, then are removed
10. `before`, `after` and what was freed

### The combinations

| Command | Steps that run |
|---|---|
| *(none)* | report + table (read-only) |
| `--apply` | report + table → export + delete (+ V1 copy in a migrated v2 db) → freelist hint |
| `--vacuum` | report + table → **backup** → **compact** |
| `--cleanup-legacy` | report + table → **backup** → **delete stale V1 rows** |
| `--apply --vacuum` | report + table → **backup** → export + delete (+ V1 copy) → **compact** |
| `--apply --cleanup-legacy` | report + table → **backup** → delete stale V1 rows → export + delete |
| `--apply --vacuum --cleanup-legacy` | report + table → **backup** → delete stale V1 rows → export + delete → **compact** |
| `--apply --vacuum --no-backup` | same, but without the backup copy |
| `--no-backup` alone | same as a dry run (backup only ever matters with `--vacuum`/`--cleanup-legacy`) |

> ❗ The backup and the compaction always cover the **whole database** – `ONLY` has no
> influence on them. `ONLY` only limits which sessions are shown, exported and deleted.
> With `BACKUP_REMOTE` the full backup goes over SSH; `$BACKUP` is then only used for
> the exports of deleted sessions.

---

## 📁 Files

| File | Emoji | Purpose |
|---|---|---|
| `oc-lib.sh` | 📚 | shared logic: schema detection, database report, table, totals, backup, `--apply`, `--vacuum`, legacy cleanup |
| `oc-prune.sh` | 🐢 | scan with `opencode session list` per directory (shows progress) |
| `oc-prune-db.sh` | 🐇 | scan with a single `SELECT` (0 s instead of ~70 s) |
| `.env` | 🔐 | local configuration (gitignored), see `.env.example` |
| `.env.example`, `.gitignore` | 🛡️ | template and protection against publishing personal paths |
| `README.md` | 📖 | this file |
| `AGENTS.md` | 🤖 | instructions for AI agents working in this repository |

Both scripts print the same table. The database variant is faster **and** more complete:
a directory scan cannot find sessions in deleted or renamed directories (the `cd` fails)
and misses sessions when one directory holds two projects. Such sessions are added back
by `oc_augment_missing` in both scripts.

---

## ⚙️ Configuration

**Precedence: environment variable → `.env` → default.** Read as `ROOT`, `DAYS`, `MIN`,
`WORKTREE_ROOTS`, `WORKTREE_DAYS`, `WORKTREE_MIN`, `PURGE_ROOTS`, `BACKUP`,
`BACKUP_REMOTE`, `VACUUM_STAGE`, `DB`, `ONLY`, `SIZES`, `SIZE_CACHE`, `OC_BIN`.

| Variable | 🟢 Default | 📝 Meaning |
|---|---|---|
| `ROOT` | `$HOME/Code` | root that gets scanned; rows outside get `outside` |
| `DAYS` | `30` | sessions older than that are candidates for deletion |
| `MIN` | `3` | this many youngest sessions stay per directory |
| `WORKTREE_ROOTS` | *(empty)* | colon-separated absolute prefixes treated as worktrees; empty disables the rule |
| `WORKTREE_DAYS` | `1` | sessions below `WORKTREE_ROOTS` older than that are deleted |
| `WORKTREE_MIN` | `0` | this many youngest sessions stay per worktree directory |
| `PURGE_ROOTS` | *(empty)* | colon-separated absolute prefixes that are always deleted completely, regardless of age or `MIN`; takes precedence over the worktree rule |
| `BACKUP` | `$HOME/opencode-export` | receives the exports of deleted sessions **and** (with `--vacuum`/`--cleanup-legacy`, if no `BACKUP_REMOTE`) the full database copy `opencode-<timestamp>.db`; the directory must already exist |
| `BACKUP_REMOTE` | *(empty)* | `[user@]host:/absolute/path` – with `--vacuum`/`--cleanup-legacy` the full database copy is uploaded there via `ssh`/`rsync` instead of `$BACKUP` (no local temporary copy); exports still go to `$BACKUP` |
| `VACUUM_STAGE` | *(empty)* | existing directory on a **different filesystem** for a temporary compacted copy when the database filesystem is too small; if the final in-place copy fails, the verified copy stays there until the problem is fixed |
| `DB` | `~/.local/share/opencode/opencode.db` | opencode database |
| `ONLY` | *(empty)* | work on this directory (and everything below) only |
| `SIZES` | `1` | `0` skips the size computation (the `MB` column stays `-`) |
| `SIZE_CACHE` | `~/.cache/oc-prune/db-data.tsv` | cache for the size computation |
| `OC_BIN` | `opencode` | opencode binary to call (e.g. `opencode2` for a v2 preview installed under another name) |
| `ENV_FILE` | `./.env` | path of an alternative `.env` |

`.env` lives next to the scripts (`KEY=VALUE`, `#` lines are comments):

```
BACKUP=$HOME/opencode-export
#BACKUP_REMOTE=user@host:/path/to/backup
#VACUUM_STAGE=/scratch/oc-prune
#PURGE_ROOTS=/path/to/project-to-purge
#ONLY=/home/user/projects/demo-app
#WORKTREE_ROOTS=/home/user/worktrees:/mnt/worktrees
#WORKTREE_DAYS=1
#WORKTREE_MIN=0
```

💡 **Tip:** run with `SIZES=0` while you only want a fast overview.

---

## 🚀 Deleting sessions

Only with the `--apply` flag:

```bash
# 1️⃣  check first
ONLY=/home/user/projects/legacy-tool ./oc-prune-db.sh

# 2️⃣  delete when all opencode instances are closed
ONLY=/home/user/projects/legacy-tool ./oc-prune-db.sh --apply
```

What happens:

1. 🛑 `pgrep -x opencode` / `pgrep -x opencode2` – if an instance is still running the script exits with code 1.
2. 📤 `Export to: ...` is printed and the directory is created.
3. 📦 Per session: `opencode export <id>` (v1) or `opencode session export <id>` (v2),
   then and only then `opencode session delete <id>`. An empty export aborts the run
   **before** anything has been deleted.
4. 🧹 In a migrated v2 database the stale V1 copy of the session subtree is deleted
   afterwards (the v2 CLI does not touch the old `session`/`message`/`part` tables).
5. 🧬 Subagent sessions of missing directories run first, then the top-level sessions.
6. 📊 at the end: `Freelist after delete: X` plus a hint that the file itself did not
   shrink – and how to get the space back.

> ❗ Without `--apply` nothing is exported and nothing is deleted.

To remove rows of sessions that were already deleted in v2 (V1 rows without a
`session_v2` counterpart), use the separate maintenance action:

```bash
./oc-prune-db.sh --cleanup-legacy            # backup, then delete stale V1 rows
./oc-prune-db.sh --cleanup-legacy --no-backup
```

---

## 🗜️ Reclaiming disk space

**opencode never shrinks its database itself.** The file is created with
`auto_vacuum = NONE`, no release runs a `VACUUM`, and `opencode db` is only a query
shell. Deleted sessions therefore only mark pages as *reusable inside the file*
(`freelist` in the header) – the size on disk stays exactly the same until you compact
it.

```bash
./oc-prune-db.sh --vacuum             # opencode must be closed
./oc-prune-db.sh --apply --vacuum     # backup, delete, then compact
./oc-prune-db.sh --apply --vacuum --no-backup   # without the backup copy
./oc-prune-db.sh --cleanup-legacy     # backup, then delete stale V1 rows (migrated v2 db)
```

The exact step list of every command is in
[🧭 Command reference](#-command-reference); the essentials of `--vacuum`:

- 💾 it starts with a **verified full copy** of the database – in `$BACKUP`
  (`opencode-<timestamp>.db`, copied with the read-only backup API) or, if
  `BACKUP_REMOTE` is set, uploaded to the SSH target with `rsync` after a
  checkpoint (no local temporary copy)
- 📏 it **aborts** unless the database filesystem, `VACUUM_STAGE`, or the interactive
  backup target can hold the **expected compacted size** (live pages + a safety margin:
  10 %, at least 256 MiB) – a plain `VACUUM` would need 2×, `VACUUM INTO` only needs
  the copy
- 🗜️ it compacts with `VACUUM INTO` and only swaps the file in after the copy
  passed an `integrity_check`
- 🧪 with `VACUUM_STAGE` it can stage the temporary compacted copy on another local
  filesystem (e.g. `/scratch`) without prompt
- 💬 in a terminal it **asks** when the expected compacted copy fits neither on the
  database filesystem nor in `VACUUM_STAGE` – the backup-target route then needs only
  the actual compacted size (the old file is freed first), see the next section

With `BACKUP_REMOTE` the backup step looks like this (the SSH host is only an
example):

```
Backup:
  to user@host:/path/to/backup (ssh) | size 4.59 GiB
  free there 9.49 TiB
  integrity check … ok
  uploading (4.59 GiB) …
  user@host:/path/to/backup/opencode-20261014-221530.db (sha256 ok, 96s)
```

> 💡 The remote route needs key-based SSH (`BatchMode=yes`), `rsync` and
> `sha256sum` on the remote. `sqlite3` is **not** required there: the database is
> integrity-checked locally before the upload and the transfer is verified with
> `sha256sum` on both sides. The SSH target must be a simple ASCII path (no spaces,
> colons or shell metacharacters).

### When the disk is too small

Sometimes the compacted copy does not fit even though it is much smaller than the
original (a 5 GiB database on a disk with 3.2 GiB free is the typical case).

**With `VACUUM_STAGE`** (for example `/scratch/oc-prune`), `--vacuum` automatically
uses that directory when the database filesystem is too small. It must already
exist, be writable, be on a different filesystem than the database (so an
unmounted scratch path cannot silently fill `/`) and have the expected compacted
size free. The route is: checkpoint → `integrity_check` → `VACUUM INTO
$VACUUM_STAGE/vacuum-<ts>.db` → `integrity_check` → install → `integrity_check`
of the database. If the database filesystem can hold the **actual** copy, the copy
is moved to `$DB.vac` and swapped atomically; otherwise the verified copy is
`cp`-ed over the database in place and stays in the stage until the database
passed its check. No question is asked in this route.

**Without a stage** (or if it is too small), in a terminal `--vacuum` asks:

```
  before 5.00 GiB | free on disk 3.20 GiB | expected compacted ~3.60 GiB | reserve 3.96 GiB
  The expected compacted copy (~3.60 GiB + margin = 3.96 GiB) does not fit:
  only 3.20 GiB is free on the database filesystem.
  Compact via /mnt/backup/opencode instead: the compacted copy travels over the
  network and is copied over the database, which frees the old file
  first. It fits locally as long as the compacted copy is at most
  8.20 GiB (old file + 3.20 GiB free).
  Do it via the backup target? [y/N]
```

On `y` the route is: checkpoint → `integrity_check` → `VACUUM INTO $BACKUP/vacuum-<ts>.db`
→ `integrity_check` on that copy → check its **actual** size against the database
filesystem: if it fits, copy to `$DB.vac` and swap atomically; otherwise `cp` it
over the database (which frees the old pages first) → `integrity_check` again →
remove the temporary copy only after success. The local peak is the size of
the **compacted** copy, not old file + copy – which is exactly the space that was
missing. If even that does not fit, the database stays untouched and the verified
copy stays on the backup target (`cp $BACKUP/vacuum-<ts>.db …` once space is free).
On `n` (or without a terminal, e.g. in a script) the run stops and nothing is changed.

> ⚠️ During an in-place copy the local database *is* the new file – if that copy dies
> halfway the verified file in `$VACUUM_STAGE` or `$BACKUP` is the way back:
> `cp $BACKUP/vacuum-<ts>.db ~/.local/share/opencode/opencode.db`

What the tail of a full run looks like:

```
Backup:
  to /mnt/backup/opencode | size 4.59 GiB | free there 9.49 TiB
  copying … done
  integrity check of the copy (reads the whole backup again) … ok
  /mnt/backup/opencode/opencode-20261014-221530.db (integrity ok, 96s)
Export to: /mnt/backup/opencode
deleting [1/267] ses_… (/home/user/projects/legacy-tool) … deleted
…
Freelist after delete: 1.33 GiB – the file itself does not shrink

Vacuum:
  before 4.59 GiB | free on disk 9.54 GiB | expected compacted ~3.26 GiB | reserve 3.59 GiB
  integrity check … ok
  VACUUM INTO opencode.db.vac … done
  after  3.26 GiB (freed 1.33 GiB)
```

### Why not a plain `VACUUM`?

| | `VACUUM` (plain) | `VACUUM INTO` (what we do) |
|---|---|---|
| 💿 Worst case free space | up to **2×** the file size | only the **compacted copy** |
| 🛟 If it fails halfway | original already rewritten | original untouched until the swap |
| 📏 What we reserve | **2×** – a plain `VACUUM` needs it | the **expected compacted size** (live pages + margin) |

### How much is really left?

Deleting 2/3 of the sessions does **not** free 2/3 of the file – a real example:

| | |
|---|---|
| 🗑️ deleted (368 sessions incl. subagents) | 1.43 GB |
| 📅 still there, younger than `DAYS` | **3.16 GB** (98.4 % of what remains) |
| 🔒 still there, old but within `MIN` | 0.05 GB |
| 📚 indexes and page overhead | ~0.3 GB |

Almost everything that stays is **recent sessions** – the rule only looks at `DAYS`.
And their weight is not the messages themselves but their history: `message.updated`
events store a **full snapshot on every update** (114k snapshots of 31.5k messages ≈
3.7 GB, while the `message` table holds only 0.24 GB).

The same skew shows up after weeks without pruning: a 15 GiB database held
880k `event` rows (≈ 12.8 GiB), 54k `message` rows (≈ 1.0 GiB) and 223k `part`
rows (≈ 0.7 GiB), with a **freelist of 0** – there was nothing deleted to
reclaim, so `--vacuum` alone would not have shrunk anything. The growth was
entirely live event-snapshot history.

💡 Want less than 3.3 GiB left over? Use a smaller `DAYS`, or hit one heavy directory:
`ONLY=/path/to/heavy-project ./oc-prune-db.sh`. Removing the snapshot history itself is
*compaction*, not vacuuming – upstream is working on that
([#41711](https://github.com/anomalyco/opencode/pull/41711),
[#31526](https://github.com/anomalyco/opencode/issues/31526)).

---

## 🗄️ Database access

Every report, scan and table uses `sqlite3 -readonly` (plus `PRAGMA cache_size=8000`),
and so does the local backup copy (`sqlite3 -readonly "$DB" ".backup ..."`). The
exceptions are the `--vacuum` path (`run_vacuum` opens the database writable for the
checkpoint and the `VACUUM INTO`, and when `BACKUP_REMOTE` is set `run_backup` also
opens it writable for the checkpoint that makes the raw `rsync` snapshot consistent)
and the V1 cleanup (`--apply` removes the stale V1 copy of each deleted session, and
`--cleanup-legacy` removes all V1 rows without a `session_v2` counterpart – both run
through a transaction with `PRAGMA foreign_keys=ON` and only after the v2 migration is
complete). Besides our own size cache under `~/.cache/oc-prune/`, the files under
`$BACKUP`, the backup on `$BACKUP_REMOTE` and a temporary copy under `$VACUUM_STAGE`
(removed after a successful swap) are written.

The `MB` values need a full scan of the `event` table (4 GiB, about 60 s) and are
therefore cached; the key is `schema/count/max(time_created)/V1-rows` so the cache stays
valid while opencode is working but is invalidated by a v1 → v2 upgrade or a legacy
cleanup. Later runs then take about **0 s** (without the directory scan).

| | First run | Later runs |
|---|---|---|
| ⏱️ Time | ~60 s 🐢 | ~0 s 🚀 |
| 💾 Cache | written to `SIZE_CACHE` | read from `SIZE_CACHE` |

---

## 🧰 Requirements

- 🐚 bash ≥ 4.4
- 📊 `jq`
- 🗄️ `sqlite3` ≥ 3.33 (for `-json`)
- 🤖 `opencode` in `PATH` (or `OC_BIN` pointing at it); v1 for the `session`/`message`/`part`
  schema, v2 for `session_v2`/`session_message`/`session_part`
- 🔑 read access to the database (`--vacuum`/`--cleanup-legacy` need write access to it)
- 📐 `df`, `stat`, `pgrep` (standard coreutils / procps)
- 🐘 with `VACUUM_STAGE`: an existing writable directory on a different filesystem than the DB
- 🛰️ with `BACKUP_REMOTE`: `ssh` with key auth (`BatchMode=yes`), `rsync` and
  `sha256sum` on the remote, and an existing remote directory that is writable by
  the SSH user; `sqlite3` on the remote is **not** required

---

## ⚠️ Gotchas

| ⚠️ Trap | ✅ Solution |
|---|---|
| 💥 `CAST(data AS BLOB)` over the 4 GiB `event` table gets killed by the OOM killer | use `length(data)` (counts characters, slightly underestimates multi-byte characters) plus `PRAGMA cache_size=8000` (otherwise ~3 GiB RSS, with it ~1,3 GiB) |
| 🚫 `GROUP BY 1` with aggregates in the same select list is forbidden in SQLite | `GROUP BY <column>` |
| 📤 Progress messages on stdout corrupt `SESSIONS=$(…)` | print them with `printf … >&2` |
| 🧬 opencode v2 migrates the database in place and keeps the old `session`/`message`/`part` tables | the tool detects the schema (`session_v2` + the `kv` state), reads from the active tables only and removes the stale V1 copy on delete / with `--cleanup-legacy` |
| 🚧 deleting or reading while the V1 → V2 migration is still running would mix old and new sessions | dry runs show `schema v2, V1 migration still running`; `--apply`/`--cleanup-legacy` abort until the migration is `completed` |
| 🗣️ v1 has `opencode export`, v2 only `opencode session export` | `oc_export_session` picks the right command from the detected schema |
| 🧟 V1 rows of sessions already deleted in v2 would reappear in a naive union | after a completed migration only `session_v2` is read; `--cleanup-legacy` removes those rows |
| 🎯 `pgrep -f 'opencode'` also matches `vim opencode.json` and our own command line (`…/opencode-prune/…`) | `pgrep -x opencode` (and `-x opencode2` / the `OC_BIN` basename) |
| 💥 a plain `VACUUM` wants twice the file size as free space and can fail halfway through | we reserve the expected compacted size (hard check before anything happens) but compact with `VACUUM INTO` + swap, so the original survives a failure – and a verified copy sits in `$BACKUP` already |
| ☠️ a leftover `-wal` from the old file applied to the new one would corrupt it | the checkpoint empties the WAL first (checked), afterwards `-wal`/`-shm` are removed |
| 📡 writing a backup or stage copy onto an unmounted path would silently fill `/` | `$BACKUP` must already exist, and `$VACUUM_STAGE` must exist on a different filesystem than the database; otherwise the run stops before copying anything |
| 🛰️ remote backup target unreachable or missing | `--vacuum` aborts before the checkpoint; create the directory, make it writable by the SSH user and set up key-based SSH (`ssh-copy-id`, `BatchMode=yes`) |
| 🧪 a raw `cp`/`rsync` of the database with a non-empty WAL is not a consistent snapshot | the remote route checkpoints the WAL first and verifies the database; with `--no-backup` you are responsible for a consistent backup yourself |
| 📉 the disk is too small for the expected compacted copy (typical for a big database) | `--vacuum` first uses `$VACUUM_STAGE` if set; otherwise in a terminal it asks whether to compact via `$BACKUP` instead; scripts abort and have to free space themselves |

---

Made with ❤️ for tidying up a very full opencode database.
