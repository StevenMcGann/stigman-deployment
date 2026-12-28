# Update: STIG Manager 1.6.26 to 1.6.27

Tested on 2026-12-28, including the full check suite
(Test-Health, Test-SignIn, headless browser sign-in over HTTP/2, three-tab sign-out,
Caddy /branding/ over HTTP/2) and sign-in flows after cutover. This round applied one
security release (1.6.27, read in full before anything was installed). The rollback path
is documented below; for this release it is a binary swap only, because the release runs
no database migration. That rollback was exercised end to end today (see Test results)
and the stack was returned to 1.6.27.

## Summary

Apply this update promptly. STIG Manager 1.6.27 fixes several vulnerabilities present
in 1.6.26 and earlier. The API now refuses a request unless its path starts with
exactly `/api` — other spellings such as `/API/users` return 404 instead of being
served, closing a path that could skip access-token, scope, parameter and body checks
(GHSA-mh5c-hcm8-65cx). It also updates the `ws` library to 8.23.4, limits what a log
stream client can send before presenting a valid token, makes OIDC signing-key fetching
single-flight with recovery from truncated answers, renders lists in imported checklist
or Application Info files as text in the legacy web app, recognises only the
`Content-Type` values it uses, and refuses a query parameter whose name contains `[`.
Normal use of the web apps does not change. The release runs no database migration.

## What changes for administrators

- **API clients must use exactly `/api`.** A client using another spelling, such as
  `/API/users`, or setting `STIGMAN_CLIENT_API_BASE` to one, now receives 404 and must
  use `/api`. Check custom scripts and API clients.
- **Query parameter names must not contain `[`.** A client that writes a list as
  `projection[]=owners` now receives 400 and must send `projection=owners`, repeating
  the parameter for more than one value.
- **`STIGMAN_EXPERIMENTAL_LOGSTREAM=false` now disables the log stream in the API,**
  not only in the web apps. This deployment does not set the variable; the log stream
  stays on (startup config reports `logStream: true`).
- **Consider setting `STIGMAN_JWT_AUD_VALUE`.** With it set, the API accepts only
  access tokens whose `aud` claim includes that value. Do not set it until you have
  checked the `aud` claim in current access tokens, for users and for any service
  accounts, and chosen a value that identifies STIG Manager. A wrong value refuses all
  requests that need a token until it is corrected and the API is restarted. Not set
  in this update.
- **No database migration and no new required environment variable.** Startup logs
  `MySQL schema is up to date`; rollback is a binary swap only and does not need a
  database restore. The Step 16.2 database backup was taken before the change as a
  required step of the update procedure, as for every STIG Manager update; it simply
  was not needed as a restore because this release runs no migration.

## Before you start

- **Maintenance window.** Allow about 15 minutes. STIG Manager and the Watcher are
  unavailable for about two minutes; MySQL, Keycloak and Caddy remain running. Do not
  apply between 23:45 and 02:00 US Eastern on a schedule that includes nightly backup jobs.
- **One elevated PowerShell window** for the whole update. Later steps use `$ver` set
  during download.
- **Starting point.** This record updates STIG Manager from 1.6.26 in
  `C:\Services\stig-manager`, services named `STIGManager` and `STIGManagerWatcher`,
  downloads staged in `C:\Installers`. Substitute local names if they differ.
- **Credentials and browser.** Have the MySQL root password ready for Step 2 (the
  backup); it reaches that step only through `MYSQL_PWD` set for that command — never
  type or paste it into a file, log line or document. Use an administrator's browser
  sign-in after cutover.
- **Isolation must be correct first** — both global and session isolation must read
  `REPEATABLE-READ` on MySQL 8.4 (or newer); do not continue otherwise.

Release notes:
https://github.com/NUWCDIVNPT/stig-manager/releases/tag/1.6.27

## Test results

| Risk | Observed result |
|---|---|
| The service does not start or migrates unexpectedly | It did not fail. Service started from a fresh `stig-manager-win.exe` copy; log shows bootstrap naming version `1.6.27`, preflight success (MySQL 8.4.13), `MySQL schema is up to date` (no migration, as the release notes state), then state changed to `available` with db true and oidc true (12:36:20Z on 2026-12-28). API answered HTTP 200 reporting version `1.6.27`; full health check passed (all five services Running, root / configuration / OIDC discovery all 200). |
| The server does not meet the transaction-isolation requirement | MySQL reported both global and session isolation as `REPEATABLE-READ` on 2026-12-28 before install; nothing changed during this update (MySQL was left running throughout). |
| Sign-in or browser flow breaks | Service-account sign-in issued a token through Caddy (HTTP 200) and an authenticated `/api/collections` call returned HTTP 200 with one collection visible. Headless Chrome over h2 loaded the login page, accepted the test account, rendered "STIG Manager", made no failed requests and no console errors. The three-tab sign-out probe ended the session everywhere (exit 0: other tab not signed in, worker token cleared, Keycloak session ended). |
| The Watcher cannot reconnect | It reconnected on the first start at 12:36:32Z after restart, logging `preflight API version` naming `1.6.27`, `preflight token request succeeded` and `preflight api requests succeeded`, then a normal scan cycle. |
| The published archive is not the tested build | `stig-manager-win-1.6.27.zip` is 74,388,500 bytes with SHA-256 `43C1220A07D08DB988CDB0AD574593A16B48492954CE496EF21E10D155D9059F` (computed on the copy downloaded today; the GitHub API digest for that asset is identical). The installed executable is the exe from this archive, copied out of `C:\Installers\stigman-1.6.27`. |
| The update cannot be undone | **Exercised today.** Binary-only rollback was run end to end on 2026-12-28: Watcher and STIG Manager stopped, the 1.6.26 binary restored from `stig-manager-win.exe.bak`, service started and logged `MySQL schema is up to date` then state `available` with db true and oidc true; the API reported `1.6.26`; the Watcher reconnected with `preflight api requests succeeded`. The stack was then returned to 1.6.27 (binary restored from `C:\Installers\stigman-1.6.27`, `MySQL schema is up to date`, API reporting `1.6.27`, Watcher reconnected naming `1.6.27`) and re-verified healthy. No database restore was needed or performed: 1.6.27 runs no migration, so the schema was unchanged. The Step 16.2 backup taken for this run (`C:\Backups\stigman-20261228-073333.sql`, 7,460,917 bytes) was taken before the change as required and retained. |
| API path case-sensitivity changes | Measured before and after: unauthenticated `GET /api/op/configuration` returned 200 on both 1.6.26 and 1.6.27, while `GET /API/op/configuration` returned 200 on 1.6.26 and 404 on 1.6.27. Unauthenticated `GET /api/collections` returned 401 on both. |
| Bracket query parameters are refused | **Could not verify** on authenticated routes: the public `/api/op/*` endpoints returned 400 for any query parameter on both versions, and unauthenticated `/api/collections` returned 401 on both, so the probes did not isolate the new rule. No authenticated probe was run against a bracket parameter (the service-account probe uses no query parameters). |
| Log-stream or JWT-audience setting changes | Neither `STIGMAN_EXPERIMENTAL_LOGSTREAM` nor `STIGMAN_JWT_AUD_VALUE` is set in `stig-manager-svc.xml`; startup config reported `logStream: true`. No setting was changed. Setting `STIGMAN_JWT_AUD_VALUE` is left as a follow-up that needs `aud` claims checked first (see Summary). |
| Caddy serves `/branding/` over HTTP/2 | Confirmed before and after: Node `http2` negotiated ALPN `h2` and Caddy answered HTTP 404 for `/branding/` — the route is absent by design, and nothing in this release changes it. |
| The stack is unhealthy after the update | It stayed healthy: all five services Running with disk free at 118.5 GB and WinDefend running with Real-Time Protection on and signature 1.469.1.0, age 0d. |

## Procedure

### 1. Review the release and confirm the starting state

Confirm the running version and MySQL isolation:

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -N -e "SELECT VERSION(), @@GLOBAL.transaction_isolation, @@SESSION.transaction_isolation;"
$env:MYSQL_PWD = $null
```

Expected result: the first command prints `1.6.26` and MySQL reports 8.4.13 with
`REPEATABLE-READ` twice. This release runs no database migration and no new required
environment variable.

### 2. Back up the database

This release runs no migration, so the backup is not the rollback path for this
release — but Step 16.2 is a required step of every STIG Manager update and the
backup was taken before the services were stopped, as the procedure requires.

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
taken for this run was `C:\Backups\stigman-20261228-073333.sql`, 7,460,917 bytes.

### 3. Download and verify the new binary

```powershell
$ver = '1.6.27'
$url = "https://github.com/NUWCDIVNPT/stig-manager/releases/download/$ver/stig-manager-win-$ver.zip"
curl.exe -sIL -o NUL -w "%{http_code}`n" $url
Invoke-WebRequest -Uri $url -OutFile "C:\Installers\stig-manager-win-$ver.zip"
(Get-FileHash "C:\Installers\stig-manager-win-$ver.zip" -Algorithm SHA256).Hash
```

Expected result: the first command prints `200`. The archive is 74,388,500 bytes and
the hash printed by `Get-FileHash` (upper case) is
`43C1220A07D08DB988CDB0AD574593A16B48492954CE496EF21E10D155D9059F` — identical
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
replaced — the service XML, WinSW wrapper and logs are untouched. The 1.6.27 archive
extracts flat.

### 6. Start STIG Manager and check the log

```powershell
Start-Service STIGManager
```

(poll the log from a bounded loop instead of following it forever — e.g. wait for
`"currentState":"available"` with a time limit.) Expect in order: bootstrap line naming
version `1.6.27`; preflight success reporting MySQL 8.4.13; `MySQL schema is up to
date` (no migration); then a state-changed line to `available` with db true and oidc
true. On the server tested, all of that completed within about two seconds of preflight
(available at 12:36:20Z on 2026-12-28).

### 7. Start the Watcher and check reconnection

```powershell
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
Get-Content C:\Services\stigman-watcher\stigman-watcher-svc.out.log -Tail 10
```

Expected result: the new lines include `preflight API version` and `remoteApiVersion`
naming `1.6.27`, followed by `preflight api requests succeeded` and a scan; log
timestamps are UTC.

### 8. Verify

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "root=%{http_code}`n" https://localhost/
curl.exe -sk -o NUL -w "configuration=%{http_code}`n" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "oidc=%{http_code}`n" https://localhost/realms/stigman/.well-known/openid-configuration
curl.exe -sk -o NUL -w "upper-case-api=%{http_code}`n" https://localhost/API/op/configuration
```

Expected result: version `1.6.27`, all five services Running, and the three web checks
print 200 each, while the upper-case `/API/` check prints 404. Log in in a browser and
confirm the application loads without browser errors. Ask users to close tabs left open
from the previous release so they load the new client resources.

## Roll back

1.6.27 runs no migration, so rollback is a binary swap only — no database restore is
needed. Stop the Watcher first, then STIG Manager; remove the new exe and rename
`stig-manager-win.exe.bak` back to `stig-manager-win.exe`; start STIGManager, verify
the version, then start the Watcher:

```powershell
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
Remove-Item C:\Services\stig-manager\stig-manager-win.exe
Rename-Item C:\Services\stig-manager\stig-manager-win.exe.bak stig-manager-win.exe
Start-Service STIGManager
Start-Sleep -Seconds 20
Get-Content C:\Services\stig-manager\stig-manager-svc.out.log -Tail 40
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
Get-Content C:\Services\stigman-watcher\stigman-watcher-svc.out.log -Tail 10
Get-Service STIGManager, STIGManagerWatcher | Format-Table Name, Status
```

Expected result: the STIG Manager log shows `MySQL schema is up to date`, then state
`available` with db true and oidc true; the API reports `1.6.26`; the Watcher log shows
`preflight api requests succeeded` naming `1.6.26`; both services report `Running`.
The binary-only rollback was exercised end to end on 2026-12-28 (see Test results)
and the stack was returned to 1.6.27.
