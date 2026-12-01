# Update: STIG Manager 1.6.19 to 1.6.20

Tested on a test server on 2026-12-01, including the rollback and re-application.

## Summary

Apply this update at the next maintenance window. STIG Manager 1.6.20 reduces
database deadlocks during asset operations and fixes a database connection leak
that occurred when deadlock retries were exhausted. It also expands the MySQL
information in the App Info report and improves the preview web client. There is
no database migration and no new required environment variable, so the undo is a
single file replacement. Allow 15 minutes for the update and verification;
STIG Manager and the Watcher are stopped for about two minutes, while MySQL,
Keycloak and Caddy remain running.

Before updating, confirm that MySQL uses `REPEATABLE-READ` transaction isolation.
This is an explicit requirement from 1.6.20. The test server already used the
required default and needed no configuration change.

## What changes

- **Fewer asset-operation deadlocks.** Creating an asset no longer recalculates
  every default revision in its collection. It adds defaults only for newly
  assigned benchmarks. Revision-map cleanup is now limited to the affected
  collection and, where applicable, the affected benchmark when assets or their
  STIG assignments are created, updated or deleted. Previously, an unscoped
  cleanup could lock mapping rows across the whole instance.
- **Exhausted deadlock retries no longer leak a connection.** The pooled
  connection is now released in a `finally` block for every outcome. The retry
  policy remains 15 retries after the initial attempt, 16 attempts in total,
  with a 200 millisecond interval. Rollback failures no longer hide the original
  database error. Two other collection operations, cloning and
  export-to-collection, now wait for their initial MySQL session-variable query
  before continuing.
- **More MySQL detail in App Info.** The report adds the deadlock-detection and
  deadlock-logging settings, transaction isolation, binary-log state, SQL mode,
  event scheduler, connection timeout, character set, collation, letter-case and
  time-zone settings. It also adds rollback and maximum-connection-error status
  counters.
- **Preview-client improvements.** The client at `/client-v2/` adds quick
  filters and a streamlined rule builder, hidden-column searching, collection
  filters retained in the URL, restoration of the last collection view,
  resizable review fields, formatted review text, double-click row actions and
  additional tooltips. The legacy client at `/` remains the default. No proxy or
  Keycloak change is needed.
- **MySQL transaction isolation is a stated requirement.** The server or the
  STIG Manager account must use MySQL's default `REPEATABLE-READ` level. The API
  depends on its locking behaviour for consistent concurrent writes. Do not set
  `transaction_isolation` to another level.
- **No migration, configuration or dependency-version work is required.** The
  migration set is unchanged and still ends at `0050`. The source comparison
  shows no new environment variable, and the dependency lock file changes only
  the application's own version.
- **One newly published dependency advisory remains.** On 2026-12-01 a moderate
  advisory, GHSA-qxr8-q827-836c (CVE-2026-137196), was published for the shipped
  `glob@14.0.3` package. Specially constructed `ignore` patterns can consume
  disproportionate CPU; version 14.0.6 is the first patched release. The package
  arrives through `archiver-utils`. STIG Manager uses Archiver only to append
  generated export data and a manifest to ZIP output and does not pass
  user-controlled `ignore` patterns to glob, so the vulnerable path is not
  reachable through the current API. Track this advisory for an upstream
  dependency update.

## Test results

| Risk | Result on the test server |
|---|---|
| The service does not start or unexpectedly migrates the database | The service started in 1.9 seconds and logged `MySQL schema is up to date`, followed by `currentState: available` with `db: true` and `oidc: true`. No migration ran, as the source assessment predicted. |
| The server does not meet the transaction-isolation requirement | MySQL 8.4.13 reported `REPEATABLE-READ` for both global and session isolation before and after the update. The deployment scripts do not override this setting. |
| The connection leak is not really fixed | A source-level test used the real `async-retry` package and a mocked pooled connection. After 16 deadlocked attempts, 1.6.19 released the connection zero times, reproducing the leak; 1.6.20 released it exactly once and called the pre-release cleanup once. A successful transaction committed and released once, and a non-deadlock error rolled back and released once. No deadlock was induced on the live database. |
| Ordinary asset writes break | A temporary asset was created with a benchmark previously unassigned in the collection (HTTP 201), updated with its STIG assignment (200), stripped of one STIG (200), reattached (200), stripped of all STIGs (200), reattached again (200), and deleted (200). Reading the assignments confirmed each removal. |
| The new App Info fields are absent or wrong | `GET /api/op/appinfo?elevate=true` returned HTTP 200. On 1.6.19 the new fields were absent; on 1.6.20 the report named `REPEATABLE-READ`, deadlock detection `ON`, deadlock printing `OFF`, binary logging `ON`, and the other server settings and counters added by this release. |
| The stack is unhealthy after the update | All five services were Running. The web UI and Keycloak's OpenID Connect discovery returned HTTP 200, and the API configuration returned 200 and named STIG Manager 1.6.20. |
| Service-account sign-in breaks | A token was issued through Caddy and an authenticated collection API call returned HTTP 200. |
| A browser sign-in or collection view breaks | Sign-in worked over HTTP/2 on both `/` and `/client-v2/`, with no failed requests or browser console errors or warnings. In the preview, the Watcher Imports collection opened at its remembered STIG view and loaded its metrics and grids with no failed requests. |
| CKL or CKLB export breaks | Both exports returned HTTP 200 and ZIP data with `application/zip`: CKL was 157,266 bytes and CKLB was 274,503 bytes in the final check. |
| The Watcher cannot reconnect | Its new start logged `preflight api requests succeeded` with `remoteApiVersion: 1.6.20`, followed by a normal scan and five-minute schedule. |
| The published archive is not the build tested | The Windows archive is 93,754,285 bytes with SHA-256 `54003BDE5104D3553B89AFE6A3FD6EF86E00528E1C557AFD4FAF02C2142A39ED`, identical to GitHub's published digest. Its detached signature verified as a good signature from the project subkey (`74BD 12ED 5CD4 8F36 D9BB 0DD5 54E5 9CD3 1F04 79FC`). The installed executable's SHA-256 is `6D62387B79EBDCAEC4DAF70E3CC9D165C0E8803D48509025DB5FD03DD3047327`. |
| Published dependency advisories are missed | The advisory check against the 1.6.20 lock file had a working control and checked 218 packages. It found the one moderate runtime advisory described above and zero advisories on build/test-only packages. |
| The update cannot be undone | The documented binary rollback restored 1.6.19 without a database restore. Health, service-account sign-in and browser sign-in passed on 1.6.19. The 1.6.20 update was then applied again, and all final health and sign-in checks passed. |

## Before you start

- **Maintenance window.** Allow 15 minutes. STIG Manager and the Watcher are
  unavailable for about two minutes; MySQL, Keycloak and Caddy stay running.
- **One elevated PowerShell window.** Run the commands in order. Later steps use
  the `$ver` variable set during download.
- **Starting point.** This record updates 1.6.19 from
  `C:\Services\stig-manager`, with services named `STIGManager` and
  `STIGManagerWatcher` and downloads staged in `C:\Installers`. Substitute local
  names if they differ. If the installed version is older than 1.6.19, also
  review every intervening release.
- **Credentials and browser.** Have the MySQL root password and an
  administrator's browser sign-in ready. Use the server address registered in
  the Keycloak client's valid redirect URIs, not an unregistered localhost
  address.
- **Isolation must be correct first.** The query in Step 1 must return
  `REPEATABLE-READ` twice. Do not proceed with another isolation level; restore
  the MySQL default through the server's normal configuration process first.

## Procedure

### 1. Review the release and confirm the starting state

Read the 1.6.20 release notes and the changes summarised above. Confirm the
running version, MySQL version and transaction isolation:

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -N -e "SELECT VERSION(), @@GLOBAL.transaction_isolation, @@SESSION.transaction_isolation;"
$env:MYSQL_PWD = $null
```

Expected result: the first command prints `1.6.19`. The MySQL output contains
`8.4.13` (or a later supported 8.4 release), `REPEATABLE-READ`,
`REPEATABLE-READ`. This release has no migration and no new required environment
variable.

### 2. Back up the database

The backup is a precaution; it was not needed for the tested rollback.

```powershell
$stamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$dump = "C:\Backups\stigman-$stamp.sql"
New-Item -ItemType Directory -Path C:\Backups -Force | Out-Null
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysqldump.exe' -u root --databases stigman --routines --triggers --single-transaction --result-file=$dump
$env:MYSQL_PWD = $null
Write-Host "Backup written to $dump"
Get-Content $dump -Tail 1
```

Expected result: mysqldump prints no error and the last line begins
`-- Dump completed on`. The test server's backup was
`C:\Backups\stigman-20261201-064447.sql`, 7,244,863 bytes.

### 3. Download and verify the new binary

```powershell
$ver = '1.6.20'
$url = "https://github.com/NUWCDIVNPT/stig-manager/releases/download/$ver/stig-manager-win-$ver.zip"
curl.exe -sIL -o NUL -w "%{http_code}`n" $url
Invoke-WebRequest -Uri $url -OutFile "C:\Installers\stig-manager-win-$ver.zip"
(Get-FileHash "C:\Installers\stig-manager-win-$ver.zip" -Algorithm SHA256).Hash
```

Expected result: the first command prints `200`. If it prints 404, stop and try
again later; do not install a different file or build the application yourself.
The archive is 93,754,285 bytes and the hash is
`54003BDE5104D3553B89AFE6A3FD6EF86E00528E1C557AFD4FAF02C2142A39ED`.
The release's detached signature also verified against the project key on the
test server.

### 4. Stop the services

Stop the Watcher first. MySQL, Keycloak and Caddy stay running.

```powershell
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
Get-Service STIGManagerWatcher, STIGManager | Select-Object Name, Status
```

Expected result: both services report `Stopped`.

### 5. Replace the binary

```powershell
$old = 'C:\Services\stig-manager\stig-manager-win.exe.bak'
if (Test-Path $old) { Rename-Item $old "stig-manager-win.exe.bak-$(Get-Date -Format yyyyMMdd-HHmmss)" }
Rename-Item C:\Services\stig-manager\stig-manager-win.exe stig-manager-win.exe.bak
Expand-Archive "C:\Installers\stig-manager-win-$ver.zip" -DestinationPath C:\Installers\stigman-$ver -Force
Copy-Item "C:\Installers\stigman-$ver\stig-manager-win.exe" C:\Services\stig-manager\stig-manager-win.exe
```

Expected result: the commands complete without an error. The 1.6.19 executable
is now `stig-manager-win.exe.bak` and is the rollback copy. If the archive has a
nested folder, adjust the `Copy-Item` source to its actual executable path.

### 6. Start STIG Manager and check the start log

```powershell
Start-Service STIGManager
$ready = $false
for ($i = 0; $i -lt 60; $i++) {
    try {
        $v = (Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition' -TimeoutSec 2).info.version
        if ($v -eq '1.6.20') { $ready = $true; break }
    } catch {}
    Start-Sleep -Seconds 1
}
if (-not $ready) { Write-Warning 'STIG Manager did not report version 1.6.20 within 60 seconds' }
$v
Get-Content C:\Services\stig-manager\stig-manager-svc.out.log -Tail 40
```

The loop waits until the API answers, which took about two seconds on the test
server; reading the log before then can show only part of the new start.

Expected result: `$v` prints `1.6.20`. In the log, the new start names version 1.6.20, logs
`MySQL schema is up to date`, and reaches `currentState: available` with both
`db: true` and `oidc: true`. If it does not reach that state, use "Roll back"
below.

### 7. Start the Watcher and check reconnection

```powershell
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
Get-Content C:\Services\stigman-watcher\stigman-watcher-svc.out.log -Tail 10
```

Expected result: the new lines include `preflight api requests succeeded` and
`remoteApiVersion` naming 1.6.20, followed by a scan. Log timestamps are UTC.

## Verify the update

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "root=%{http_code}`n" https://localhost/
curl.exe -sk -o NUL -w "configuration=%{http_code}`n" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "oidc=%{http_code}`n" https://localhost/realms/stigman/.well-known/openid-configuration
```

Expected result: the version is `1.6.20`, all five services are Running, and the
three web checks print `root=200`, `configuration=200` and `oidc=200`.

Sign in at `https://YOUR_SERVER_IP/` and
`https://YOUR_SERVER_IP/client-v2/`, replacing the address with the approved
server address. Confirm that each application loads without browser errors and
open a collection in the preview. An administrator can also open App Info and
confirm that its MySQL section reports `REPEATABLE-READ` and the deadlock
settings. Ask users to close tabs left open from the previous release so that
they load the new client resources.

## Roll back

If 1.6.20 must be reverted, stop the Watcher first and restore the saved 1.6.19
executable:

```powershell
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
Remove-Item C:\Services\stig-manager\stig-manager-win.exe
Rename-Item C:\Services\stig-manager\stig-manager-win.exe.bak stig-manager-win.exe
Start-Service STIGManager
$ready = $false
for ($i = 0; $i -lt 60; $i++) {
    try {
        $v = (Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition' -TimeoutSec 2).info.version
        if ($v -eq '1.6.19') { $ready = $true; break }
    } catch {}
    Start-Sleep -Seconds 1
}
if (-not $ready) { throw 'STIG Manager did not return version 1.6.19' }
$v
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
```

Expected result: `$v` prints `1.6.19`. Repeat the service and HTTP checks in
"Verify the update"; they must all be healthy on 1.6.19, and the Watcher's new
log lines must name that remote API version. Also sign in through the browser.

No database restore is needed for this rollback because 1.6.20 ran no migration
and the start log said `MySQL schema is up to date`. The rollback and subsequent
re-application were both run on the test server on 2026-12-01. Health,
service-account sign-in and browser sign-in passed in every final state.

## Not verified

- **A person's own account and Active Directory federation.** Browser checks
  used the deployment's test accounts. They did not test a person's own
  credentials or a federated Active Directory sign-in.
- **A live deadlock or concurrent production workload.** The retry comparison
  used the release source, the real retry package and a mocked connection. No
  deadlock was induced in MySQL, and no high-concurrency asset workload was
  run.
- **Every new preview-client control.** Both clients loaded and a collection
  opened in the preview, but each new filter, double-click action, resize
  control and navigation variation was not exercised individually.
- **Collection cloning and export-to-collection.** The added `await` calls in
  those source paths were reviewed but those operations were not run. CKL and
  CKLB archive exports were run successfully.
