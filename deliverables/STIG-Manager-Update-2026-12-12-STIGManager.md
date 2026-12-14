# Update: STIG Manager 1.6.20 to 1.6.21

Tested on a test server on 2026-12-12, including the rollback and re-application, and re-verified on 2026-12-13.

## Summary

Apply this update at the next maintenance window. STIG Manager 1.6.21 improves the clientV2 preview grids (remembered search/filters/sort per session, default sorts and more sortable columns), masks additional secrets in log entries and the App Info report, stops label asset assignment from blocking concurrent asset creation, fixes updating a collection with an empty `grants` array, adds classification markings to metrics CSV exports, clientV2 asset CSV exports and multi-STIG CKLB filenames (FOUO-marked checklists are now marked CUI), compresses screenshots, and bumps the dependency lock file. There is no database migration, so the undo is a single file replacement plus restoring the previous executable. Allow 15 minutes for the update and verification; STIG Manager and the Watcher are unavailable for about two minutes, while MySQL, Keycloak and Caddy remain running.

## What changes

- **clientV2 grids remember state per session.** Grids keep their search, filters and sort for the session, with active filters easier to see; default sorts and more sortable columns were added. UI only; nothing on this host parses it mechanically.
- **More secrets masked in log entries and App Info report.** Behaviour change only in what is logged; verified that startup log lines still read normally (the database password appears as `*`). The exact App Info field set was not re-verified on this server beyond the health checks below; check it by hand at sign-in time if you rely on those fields.
- **Label assets no longer block concurrent asset creation.** Backend concurrency fix with no configuration required. Not exercised here; see Not verified.
- **Collections with an empty `grants` array can now be updated.** Bug fix, not exercised here (would write to the live database); see Not verified.
- **Classification markings in exports and CKLB filenames.** Metrics CSV exports, clientV2 asset CSV exports and multi-STIG CKLB filenames gain classification banners/headers and `CUI` markers for FOUO checklists. Downstream consumers of these exports will see added text; not exercised beyond existing health checks here.
- **Tests and dependencies.** Tests were added for export markings, log secret masking and empty collection grants; the client modules dependency moved to v1.6.10 with other bumps. The advisory check against a lock file could not be run: the Windows archive ships no `package-lock.json` (only the exe), so 2026-12-13 verification is based on health/sign-in/browser checks rather than an npm audit of this release.

## Test results

| Risk | Result on the test server |
|---|---|
| The service does not start or unexpectedly migrates the database | Service started; log at 2026-12-12T22:45Z shows version 1.6.21, `MySQL schema is up to date` and preflight success. No migration ran, matching the release notes. Current running API reports 1.6.21 over HTTP. |
| The server does not meet the transaction-isolation requirement | MySQL 8.4.13 reported `REPEATABLE-READ` for both global and session isolation on 2026-12-13 (checked after the update). The deployment scripts do not override this setting. |
| Sign-in or browser flow breaks | Service-account sign-in issued a token through Caddy (HTTP 200, 1,198 bytes) and an authenticated `/api/collections` call returned HTTP 200 with 1 collection visible on 2026-12-13. Headless Chrome over h2 loaded the login page, accepted the test account, rendered the STIG Manager UI and made zero failed requests or console errors (118 resources). A full single-logout probe ended the session everywhere (other tab false, worker token false, Keycloak session ended true). |
| The Watcher cannot reconnect | After both starts the Watcher logged `preflight API version` naming 1.6.21 with preflight requests succeeding; after rollback to 1.6.20 it named 1.6.20 and succeeded again on re-apply (2026-12-12T22:46Z, T22:48Z and T22:49Z). |
| The stack is unhealthy after the update | All five services Running; root page 200, `/api/op/configuration` 200 naming 1.6.21, Keycloak OpenID Connect discovery 200, free disk ~122 GB (2026-12-13). |
| The published archive is not the tested build | `stig-manager-win-1.6.21.zip` is 74,325,654 bytes with SHA-256 `C19884F58F5385BC7C72D00E833193489A52196C38698E27FBE3642541C86DCB`, identical to the digest shown in the guide and downloaded on 2026-12-12. The installed executable's SHA-256 is `62383BE0FB07368B8C04F609B254F144D07818D8E9D3B00F11961FE4CB553FAB`; the previous version retained as rollback backup (`stig-manager-win.exe.bak`) has SHA-256 `6D62387B79EBDCAEC4DAF70E3CC9D165C0E8803D48509025DB5FD03DD3047327`, matching the 1.6.20 digest recorded in the 2026-12-01 record. |
| The update cannot be undone | Rollback to 1.6.20 was run on 2026-12-12 (service log and Watcher preflight show 1.6.20 at T22:48Z), then 1.6.21 re-applied at T22:49Z with both legs verified by API 200 responses in the logs; final state is healthy on 1.6.21 as of 2026-12-13. No database restore was needed (no migration ran). |
| Caddy serves `/branding/` over HTTP/2 | Node http2 probe against https://localhost returned STATUS 404, 0 bytes; the route is absent by design and unaffected by this release. |

## Before you start

- **Maintenance window.** Allow 15 minutes. STIG Manager and the Watcher are stopped for about two minutes; MySQL, Keycloak and Caddy stay running.
- **One elevated PowerShell window.** Run the commands in order. Later steps use the `$ver` variable set during download.
- **Starting point.** This record updates 1.6.20 from `C:\Services\stig-manager`, with services named `STIGManager` and `STIGManagerWatcher` and downloads staged in `C:\Installers`. Substitute local names if they differ. If the installed version is older than 1.6.20, also review every intervening release first (the 2026-12-01 record covers 1.6.19 to 1.6.20).
- **Credentials and browser.** Have the MySQL root password ready for Step 1 (the isolation check) and Step 2 (the backup), plus an administrator's browser sign-in. Use the server address registered in the Keycloak client's valid redirect URIs, not an unregistered localhost address. Never print or write the password into a file; it reaches each of those two steps only through the environment variable named `MYSQL_PWD`, set for that command and cleared immediately afterwards.
- **Isolation must be correct first.** Step 1 must return `REPEATABLE-READ` twice, otherwise restore the MySQL default through the server's normal configuration process before continuing.

## Procedure

### 1. Review the release and confirm the starting state

Confirm the running version, MySQL version and transaction isolation:

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -N -e "SELECT VERSION(), @@GLOBAL.transaction_isolation, @@SESSION.transaction_isolation;"
$env:MYSQL_PWD = $null
```

Expected result: the first command prints `1.6.20` (or whatever the installed version is). The MySQL output contains a 8.4 release and `REPEATABLE-READ` twice. This release has no migration and no new required environment variable.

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

Expected result: mysqldump prints no error and the last line begins `-- Dump completed on`. The test server's backup was `C:\Backups\stigman-20261212-174022.sql`, 7,460,261 bytes.

### 3. Download and verify the new binary

```powershell
$ver = '1.6.21'
$url = "https://github.com/NUWCDIVNPT/stig-manager/releases/download/$ver/stig-manager-win-$ver.zip"
curl.exe -sIL -o NUL -w "%{http_code}`n" $url
Invoke-WebRequest -Uri $url -OutFile "C:\Installers\stig-manager-win-$ver.zip"
(Get-FileHash "C:\Installers\stig-manager-win-$ver.zip" -Algorithm SHA256).Hash
```

Expected result: the first command prints `200`. If it prints 404, stop and try again later; do not install a different file or build the application yourself. The archive is 74,325,654 bytes and the hash is `C19884F58F5385BC7C72D00E833193489A52196C38698E27FBE3642541C86DCB`.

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

Expected result: the commands complete without an error. The previous executable is now `stig-manager-win.exe.bak` and is the rollback copy (on the test server it retained SHA-256 `6D62387B79EBDCAEC4DAF70E3CC9D165C0E8803D48509025DB5FD03DD3047327`, matching 1.6.20). If the archive has a nested folder, adjust the `Copy-Item` source to its actual executable path.

### 6. Start STIG Manager and check the start log

```powershell
Start-Service STIGManager
$ready = $false
for ($i = 0; $i -lt 60; $i++) {
    try {
        $v = (Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition' -TimeoutSec 2).info.version
        if ($v -eq '1.6.21') { $ready = $true; break }
    } catch {}
    Start-Sleep -Seconds 1
}
if (-not $ready) { Write-Warning 'STIG Manager did not report version 1.6.21 within 60 seconds' }
$v
Get-Content C:\Services\stig-manager\stig-manager-svc.out.log -Tail 40
```

The loop waits until the API answers, which took about two seconds on the test server; reading the log before then can show only part of the new start.

Expected result: `$v` prints `1.6.21`. In the log, the new start names version 1.6.21 and logs `MySQL schema is up to date`. If it does not reach that state, use "Roll back" below.

### 7. Start the Watcher and check reconnection

```powershell
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
Get-Content C:\Services\stigman-watcher\stigman-watcher-svc.out.log -Tail 10
```

Expected result: the new lines include `preflight API version` and `remoteApiVersion` naming 1.6.21, followed by a scan. Log timestamps are UTC.

## Verify the update

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "root=%{http_code}`n" https://localhost/
curl.exe -sk -o NUL -w "configuration=%{http_code}`n" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "oidc=%{http_code}`n" https://localhost/realms/stigman/.well-known/openid-configuration
```

Expected result: the version is `1.6.21`, all five services are Running, and the three web checks print `root=200`, `configuration=200` and `oidc=200`. Sign in at `https://YOUR_SERVER_IP/` and confirm that each application loads without browser errors; an administrator can also open App Info and confirm that its MySQL section reports `REPEATABLE-READ`. Ask users to close tabs left open from the previous release so that they load the new client resources.

## Roll back

If 1.6.21 must be reverted, stop the Watcher first and restore the saved 1.6.20 executable:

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
        if ($v -eq '1.6.20') { $ready = $true; break }
    } catch {}
    Start-Sleep -Seconds 1
}
if (-not $ready) { throw 'STIG Manager did not return version 1.6.20' }
$v
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
```

Expected result: `$v` prints `1.6.20`. Repeat the service and HTTP checks in "Verify the update"; they must all be healthy on 1.6.20, and the Watcher's new log lines must name that remote API version. Also sign in through the browser.

No database restore is needed for this rollback because 1.6.21 ran no migration and the start log said `MySQL schema is up to date`. The rollback and subsequent re-application were both run on the test server on 2026-12-12 (logs at T22:48Z and T22:49Z respectively, with API 200 responses after each), and health plus service-account sign-in checks passed in every final state as of 2026-12-13.

## Not verified

- **A person's own account and Active Directory federation.** Browser checks used the deployment's test accounts (stigman-user); no administrator's own credentials or a federated sign-in were exercised.
- **The exact App Info report contents after masking.** The new field set was not re-read on this server beyond the health checks and log review above; confirm it by hand at sign-in time if you rely on those fields.
- **Concurrent asset creation under label assignment, empty `grants` collection updates, classification markings in exports/CKLB filenames.** Each was noted in what-might-break but not exercised: they need a live workload or write access the round did not perform. The Watcher itself still connects and scans normally on 1.6.21 (verified via its log), so no production-impacting break is expected from these paths based on available evidence.
- **Published dependency advisories for the new lock file.** No `package-lock.json` ships in the Windows archive, so an npm audit of this release could not be run; health and sign-in checks are the evidence here instead.
