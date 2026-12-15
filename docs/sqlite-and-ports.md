# SQLite & Local Port Reference (PowerShell)

Reference for inspecting the SQLite database (`storage/app/swe-pr.sqlite`) and managing local server ports (`8000`, `5173`) in PowerShell, based on official SQLite, Laravel for Rust, and PowerShell documentation.

---

## 1. Set the Database Path Variable

Run commands from the app root (`C:\Users\Joshua\project\SWE-PRC`):

```powershell
$db = "storage/app/swe-pr.sqlite"
```

> **Always pass `-readonly` when inspecting.** Without `-readonly`, `sqlite3` creates a new empty file if the path has a typo and acquires write locks unnecessarily.

---

## 2. Inspect Tables, Columns & Indexes (SQLite)

### List tables and indexes
```powershell
sqlite3 -readonly $db ".tables"
sqlite3 -readonly -box $db "SELECT type, name, tbl_name FROM sqlite_schema WHERE name NOT LIKE 'sqlite_%' ORDER BY type, name;"
```

### Row counts for every table
```powershell
sqlite3 -readonly $db "SELECT name FROM sqlite_schema WHERE type = 'table' AND name NOT LIKE 'sqlite_%' ORDER BY name;" |
    ForEach-Object {
        [pscustomobject]@{
            Table = $_
            Rows  = [int](sqlite3 -readonly $db "SELECT count(*) FROM [$_];")
        }
    } | Format-Table -AutoSize
```

### Inspect table schema, columns, indexes, and foreign keys
Use a PowerShell single-quoted here-string (`@' ... '@`) piped to `sqlite3` so SQL quotes don't get mangled by PowerShell:

```powershell
@'
.mode box
.schema users
PRAGMA table_info(users);
SELECT * FROM pragma_index_list('users');
SELECT * FROM pragma_foreign_key_list('sessions');
'@ | sqlite3 -readonly $db
```

---

## 3. SQLite Health, WAL Mode & Safe Backups

### Check integrity, journal mode, and foreign keys
```powershell
@'
.mode box
PRAGMA journal_mode;
PRAGMA quick_check;
PRAGMA foreign_key_check;
PRAGMA foreign_keys;
.lint fkey-indexes
'@ | sqlite3 -readonly $db
```

- `PRAGMA integrity_check;` performs a full check (slower on large DBs than `quick_check`).
- `.dbinfo` prints page size, page count, and freelist count.

### Safe online backup (WAL mode)
Because `.env` uses `journal_mode=wal`, recent writes live in `swe-pr.sqlite-wal` until checkpointed. **Do not** copy just the `.sqlite` file with `Copy-Item` while the app is running. Use SQLite's online backup instead:

```powershell
sqlite3 -readonly $db "VACUUM INTO 'storage/app/backup.sqlite';"
# or:
sqlite3 -readonly $db ".backup 'storage/app/backup.sqlite'"
```

---

## 4. Laravel for Rust Migrations & Schema Commands

```powershell
laravel migrate:status          # list migrations and batch status
laravel migrate                 # run pending migrations
laravel migrate:fresh           # drop all tables and re-run all migrations (local dev only)
laravel schema:dump             # dump schema to database/schema/ (uses sqlite3)
```

*(If the `laravel` CLI is not on `PATH`, use `cargo run --quiet -- <command>`.)*

In `.env`, the recommended SQLite URL enables WAL mode and a 5s busy timeout:

```ini
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://storage/app/swe-pr.sqlite?mode=rwc&journal_mode=wal&synchronous=normal&busy_timeout=5000
```

---

## 5. Checking & Stopping Local Ports (PowerShell)

Default local ports:
- **`8000`** — Laravel for Rust HTTP server (`laravel serve` / `cargo run`)
- **`5173`** — Vite dev server (`npm run dev:vite`)

### Check what is listening on a port
```powershell
Get-NetTCPConnection -LocalPort 8000,5173 -State Listen -ErrorAction SilentlyContinue |
    Select-Object LocalAddress, LocalPort, State, OwningProcess
```

### Inspect the owning process before stopping it
```powershell
Get-NetTCPConnection -LocalPort 8000 -State Listen -ErrorAction SilentlyContinue |
    Select-Object -ExpandProperty OwningProcess -Unique |
    ForEach-Object {
        Get-CimInstance Win32_Process -Filter "ProcessId = $_" |
            Select-Object ProcessId, ParentProcessId, Name, CommandLine
    }
```

### Stop the process listening on port 8000
Filter with `-State Listen` (ignores `TIME_WAIT` or outbound sockets) and `-Unique` (avoids calling `Stop-Process` twice on dual-stack sockets):

```powershell
Get-NetTCPConnection -LocalPort 8000 -State Listen -ErrorAction SilentlyContinue |
    Select-Object -ExpandProperty OwningProcess -Unique |
    ForEach-Object { Stop-Process -Id $_ -Force }
```

*(Add `-WhatIf` after `-Force` to preview which process would be stopped without terminating it.)*

### Quick port & `/up` health check
```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 8000 -InformationLevel Quiet
(Invoke-WebRequest -Uri http://127.0.0.1:8000/up -UseBasicParsing).StatusCode
```

Laravel's built-in `/up` route returns HTTP `200` once the application has booted.
