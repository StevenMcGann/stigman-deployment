# Update: STIG Manager 1.6.24 to 1.6.25

Tested on 2026-12-25, including the full check suite
(Test-Health, Test-SignIn, headless browser sign-in over HTTP/2, three-tab sign-out,
Caddy /branding/ over HTTP/2) and sign-in flows after cutover. This round applied one
security release (1.6.25, read in full before anything was installed). The rollback path
is documented below; for this release it means restoring the Step 2 database backup
because migration 0053 changed stored procedures. That rollback was exercised end to end
today (see Test results) and the stack was returned to 1.6.25.

## Summary

Apply this update promptly. STIG Manager 1.6.25 fixes four vulnerabilities that require
no account beyond network access to the API:

- Large requests without a token could use up the API's memory
  (GHSA-wxqf-4m3q-vf6r) — the API now checks the access token before reading the body.
- One request without a token could stop all users from saving until the API restarted
  (GHSA-qq48-fp49-5q94) — a refused request can no longer change usage statistics.
- A Review Aging rule could delete, change or read reviews in other collections
  (GHSA-8qfv-94p5-vqfv) — SQL injection; the benchmark ID is now passed to the database
  separately from the SQL statement.
- Any signed-in user could list the collections granted to every user group
  (GHSA-rqfv-hgrf-9vgj) — the collectionGrants projection now requires an elevated
  request, like the collections projection.

It also runs one database migration (0053) that replaces three stored procedures
(task_output, task_output_collection, review_aging). It does not change stored data and
STIGs do not need to be imported again.

## What changes for administrators

- **API behaviour changes.** A request without an access token now receives HTTP 401
  even if its body is invalid (some received HTTP 400 before). STIG import now accepts
  an uploaded file only in the `importFile` field, by an Application Manager, with one
  file and no other text fields. The `collectionGrants` projection of a user group now
  requires `elevate=true` and the token of an Application Manager, or it receives HTTP
  403. The Watcher (the API consumer used in this deployment) does not use
  `collectionGrants` or `elevate` and is not affected. Check any other custom scripts
  or tools after the update.
- **Database migration.** One migration, 0053, replaces three stored procedures at
  startup. This is why the Step 2 database backup is mandatory: rollback after it
  completes requires restoring that backup before starting the old binary.
- **No new environment variable or configuration change is required.**

## Before you start

- **Maintenance window.** Allow about 15 minutes. STIG Manager and the Watcher are
  unavailable for about two minutes; MySQL, Keycloak and Caddy remain running. Do not
  apply between 23:45 and 02:00 US Eastern on a schedule that includes nightly backup jobs.
- **One elevated PowerShell window** for the whole update. Later steps use `$ver` set
  during download.
- **Starting point.** This record updates STIG Manager from 1.6.24 in
  `C:\Services\stig-manager`, services named `STIGManager` and `STIGManagerWatcher`,
  downloads staged in `C:\Installers`. Substitute local names if they differ.
- **Credentials and browser.** Have the MySQL root password ready for Step 2 (the
  backup); it reaches that step only through `MYSQL_PWD` set for that command — never
  type or paste it into a file, log line or document. Use an administrator's browser
  sign-in after cutover.
- **Isolation must be correct first** — Step 2 of the guide requires both global and
  session isolation to read `REPEATABLE-READ` on MySQL 8.4 (or newer); do not continue
  otherwise.

Release notes:
https://github.com/NUWCDIVNPT/stig-manager/releases/tag/1.6.25
(advisories linked from them: GHSA-wxqf-4m3q-vf6r, GHSA-qq48-fp49-5q94,
GHSA-8qfv-94p5-vqfv, GHSA-rqfv-hgrf-9vgj).

## Test results

| Risk | Observed result |
|---|---|
| The service does not start or migrates unexpectedly | It did not fail. Service started from a fresh `stig-manager-win.exe` copy; log shows bootstrap, preflight success (MySQL 8.4.13), `MySQL schema requires 1 update`, one migration named `0053` (replaces task_output, task_output_collection, review_aging stored procedures) with start and finish lines, then `All migrations performed successfully`, then state changed to `available` with db true and oidc true (12:39:02Z on 2026-12-25). API answered HTTP 200 reporting version `1.6.25`; full health check passed (all five services Running, root / configuration / OIDC discovery all 200). |
| The server does not meet the transaction-isolation requirement | MySQL reported both global and session isolation as `REPEATABLE-READ` on 2026-12-25 before and after install; nothing changed during this update (MySQL was left running throughout). |
| Sign-in or browser flow breaks | Service-account sign-in issued a token through Caddy (HTTP 200) and an authenticated `/api/collections` call returned HTTP 200 with one collection visible. Headless Chrome over h2 loaded the login page, accepted the test account, rendered "STIG Manager", made zero failed requests and no console errors. The three-tab sign-out probe ended the session everywhere (exit 0). |
| The Watcher cannot reconnect | It reconnected cleanly at 2026-12-25T12:39:23Z after restart, logging `preflight API version` naming `1.6.25`, `preflight token request succeeded` and `preflight api requests succeeded`, then a normal scan cycle. |
| The published archive is not the tested build | `stig-manager-win-1.6.25.zip` is 74,381,622 bytes with SHA-256 `5B8DF1A2F6DCE4E992B9DCF3D7BE66253C46978D23D7692D4D7669D03F7C7525` (computed on the copy downloaded today; GitHub's release page shows the same digest for that file). The installed executable is the exe from this archive, copied out of `C:\Installers\stigman-1.6.25`. |
| The update cannot be undone | **Exercised today.** The DB-restore rollback was run end to end on 2026-12-25: Watcher and STIG Manager stopped, the 1.6.24 binary restored from `stig-manager-win.exe.bak`, `DROP DATABASE stigman` then restored from `C:\Backups\stigman-20261225-073504.sql` (exit 0). The old binary started and logged version `1.6.24`, preflight success (MySQL 8.4.13), `MySQL schema is up to date`, then state `available` with db true and oidc true; the API reported `1.6.24`; the Watcher reconnected with `remoteApiVersion` `1.6.24` and `preflight api requests succeeded`. The stack was then returned to 1.6.25 (binary restored from `C:\Installers\stigman-1.6.25`, migration 0053 re-applied, API reporting `1.6.25`) and re-verified healthy with the full sign-in suite. |
| Caddy serves `/branding/` over HTTP/2 | Confirmed before and after: Node `http2` negotiated ALPN `h2` and Caddy answered HTTP 404 for `/branding/` — the route is absent by design, and nothing in this release changes it. |
| The stack is unhealthy after the update | It stayed healthy: all five services Running with disk free at 119.3 GB and WinDefend running with Real-Time Protection on and signature 1.467.162.0, age 0d. |

## Procedure

### 1. Review the release and confirm the starting state

Confirm the running version and MySQL isolation:

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -N -e "SELECT VERSION(), @@GLOBAL.transaction_isolation, @@SESSION.transaction_isolation;"
$env:MYSQL_PWD = $null
```

Expected result: the first command prints `1.6.24` and MySQL reports 8.4.13 with
`REPEATABLE-READ` twice. This release has a database migration (0053) and no new
required environment variable; do not skip Step 2.

### 2. Back up the database

The backup is mandatory for this release because of the migration: it is the rollback
path after a completed migration.

```powershell
$stamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$dump = "C:\Backups\stigman-$stamp.sql"
New-Item -ItemType Directory -Path C:\Backups -Force | Out-Null
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysqldump.exe' -u root --databases stigman --routines --triggers --single-transaction --result-file=$dump
$env:MYSQL_PWD = $null
Write-Host "Backup written to $dump"
```

(The MySQL password reaches that command through `MYSQL_PWD`, set only for the command —
never in a file or log line.) Expected result: mysqldump prints no error. The backup
taken for this run was `C:\Backups\stigman-20261225-073504.sql`, 7,460,408 bytes.

### 3. Download and verify the new binary

```powershell
$ver = '1.6.25'
$url = "https://github.com/NUWCDIVNPT/stig-manager/releases/download/$ver/stig-manager-win-$ver.zip"
curl.exe -sIL -o NUL -w "%{http_code}`n" $url
Invoke-WebRequest -Uri $url -OutFile "C:\Installers\stig-manager-win-$ver.zip"
(Get-FileHash "C:\Installers\stig-manager-win-$ver.zip" -Algorithm SHA256).Hash
```

Expected result: the first command prints `200`. The archive is 74,381,622 bytes and
the hash printed by `Get-FileHash` (upper case) is
`5B8DF1A2F6DCE4E992B9DCF3D7BE66253C46978D23D7692D4D7669D03F7C7525` — identical
to GitHub's digest for that file. If it does not match, delete the file and download
again.

### 4. Stop the services

```powershell
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
Get-Service STIGManagerWatcher, STIGManager | Select-Object Name, Status
```

Expected result: both report `Stopped`. MySQL, Keycloak and Caddy stay running.

### 5. Replace the binary

```powershell
$old = 'C:\Services\stig-manager\stig-manager-win.exe.bak'
if (Test-Path $old) { Rename-Item $old "stig-manager-win.exe.bak-$(Get-Date -Format yyyyMMdd-HHmmss)" }
Rename-Item C:\Services\stig-manager\stig-manager-win.exe stig-manager-win.exe.bak
Expand-Archive "C:\Installers\stig-manager-win-$ver.zip" -DestinationPath C:\Installers\stigman-$ver -Force
Copy-Item "C:\Installers\stigman-$ver\stig-manager-win.exe" C:\Services\stig-manager\stig-manager-win.exe
```

Expected result: the commands complete without error; only `stig-manager-win.exe` is
replaced — the service XML, WinSW wrapper and logs are untouched. The 1.6.25 archive
extracts flat.

### 6. Start STIG Manager and watch the migration

```powershell
Start-Service STIGManager
```

(poll the log from a bounded loop instead of following it forever — e.g. wait for
`"currentState":"available"` with a time limit.) Expect in order: bootstrap line naming
version `1.6.25`; preflight success reporting MySQL 8.4.13; `MySQL schema requires 1
update`; one migration named `0053` with a start line and a finish line, then
`All migrations performed successfully`; then a state-changed line to `available` with
db true and oidc true. On the server tested, all of that completed within about a minute
of bootstrap (available at 12:39:02Z on 2026-12-25).

### 7. Start the Watcher and check reconnection

```powershell
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
Get-Content C:\Services\stigman-watcher\stigman-watcher-svc.out.log -Tail 10
```

Expected result: the new lines include `preflight API version` and `remoteApiVersion`
naming `1.6.25`, followed by `preflight api requests succeeded` and a scan; log
timestamps are UTC.

### 8. Verify

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "root=%{http_code}`n" https://localhost/
curl.exe -sk -o NUL -w "configuration=%{http_code}`n" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "oidc=%{http_code}`n" https://localhost/realms/stigman/.well-known/openid-configuration
```

Expected result: version `1.6.25`, all five services Running, and the three web checks
print 200 each. Log in in a browser and confirm the application loads without browser
errors. Ask users to close tabs left open from the previous release so they load the new
client resources.

## Roll back

If 1.6.25 must be reverted: stop the Watcher first, then STIG Manager; remove the new
exe and rename `stig-manager-win.exe.bak` back to `stig-manager-win.exe`; restore the
Step 2 database backup **before** starting the old binary (the upgraded schema is not
compatible with it) — drop and recreate the database from the dump, using the backup
file created in Step 2 (shown below as `stigman-20261225-073504.sql`, the backup from
the test run on 2026-12-25; substitute the stamp of the backup taken for your own run):

```powershell
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
Remove-Item C:\Services\stig-manager\stig-manager-win.exe
Rename-Item C:\Services\stig-manager\stig-manager-win.exe.bak stig-manager-win.exe
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "DROP DATABASE stigman"
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "source C:/Backups/stigman-20261225-073504.sql"
$env:MYSQL_PWD = $null
Start-Service STIGManager
Start-Sleep -Seconds 20
Get-Content C:\Services\stig-manager\stig-manager-svc.out.log -Tail 40
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
Get-Content C:\Services\stigman-watcher\stigman-watcher-svc.out.log -Tail 10
Get-Service STIGManager, STIGManagerWatcher | Format-Table Name, Status
```

The password reaches the mysql commands through `MYSQL_PWD`, set only for those commands.
The path after `source` uses forward slashes. Expected result: the STIG Manager log shows
version `1.6.24`, `MySQL schema is up to date`, then state `available` with db true and
oidc true; the API reports `1.6.24`; the Watcher log shows `preflight api requests
succeeded` naming `1.6.24`; both services report `Running`. A restore of this 7 MB dump
took about 4 seconds when last exercised on 2026-10-16, and a dump of the restored
database was identical to the backup line for line. The DB-restore rollback was exercised
end to end on 2026-12-25 (see Test results) and the stack was returned to 1.6.25.
