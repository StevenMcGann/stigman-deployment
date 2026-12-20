# Update: STIG Manager 1.6.21 to 1.6.22

Tested on a test server on 2026-12-20, including the full check suite and sign-in flows after cutover. The rollback path is documented below; for this release it means restoring the Step 2 database backup because migration 0051 rebuilt an index on the `review` table — that restore was not re-run today (see Roll back).

## Summary

Apply this update at the next maintenance window. STIG Manager 1.6.22 is a security release: it fixes a critical vulnerability (unauthenticated remote code execution through the `jsonpath` parameter of `GET /op/definition`, via the removed `jsonpath-plus` library) and makes that parameter accept only dotted property paths such as `$.info.version` — other expressions now return HTTP 400. It also adds a new clientV2 All STIGs view in Asset Review, a new `json-access` format for `GET /assets/{assetId}/checklists`, multi-STIG checklist revision fixes (each STIG's collection default revision is used), reduced lock contention and deadlocks on write operations with HTTP 503 responses carrying a `Retry-After` header when writes are stopped by DB lock contention, faster collection findings / asset queries / access rule evaluation, minor UI fixes, an ASD self-assessment update to V6R5 as a `.cklb` file, and one database migration that rebuilds the index on the `review` table (may take some time on deployments with large numbers of reviews).

The release notes are published at: https://github.com/NUWCDIVNPT/stig-manager/releases/tag/1.6.22 and were read before anything was installed; the advisory is also linked from them (GHSA-qgvc-58ph-375q). No new environment variable or configuration change is required. Allow 15 minutes for the update and verification; STIG Manager and the Watcher are unavailable for about two minutes, while MySQL, Keycloak and Caddy remain running.

## What changes

- **Security fix (the reason to apply promptly)** — `GET /op/definition?jsonpath=<expression>` now only accepts dotted paths; anything else returns HTTP 400. Nothing in this deployment passes a jsonpath expression today (version checks use the plain endpoint; the Watcher uses `/api/*` endpoints), but any custom script that passed an arbitrary expression will break with HTTP 400 — check and fix such callers before or after the update if you have any.
- **Database migration** — one migration named `0051` rebuilds the index on the `review` table (the old `idx_asset_vcd` is dropped and re-created as `(assetId, version, checkDigest, resultId, statusId)`). It runs automatically at startup; on this server it completed in under a second of wall-clock time during bootstrap, with the log lines described below. The migration is why Step 2's database backup is mandatory: rollback after it completes requires restoring that backup before starting the old binary — an upgraded schema is not compatible with the previous version (the reverse cannot be safely undone without a restore).
- **New UI** — clientV2 gains an All STIGs view in Asset Review; grid search, startup error message and STIG import dialog are fixed. The legacy client at `/` remains the default; nothing here depends on the preview beyond browser sign-in verification below.
- **API additions / fixes** — new `json-access` format on checklist downloads for an asset (additive), multi-STIG checklists now use each STIG's collection default revision (fixes wrong-revision exports in multi-STIG bundles), write operations are less prone to lock contention and deadlocks, requests stopped by DB lock contention return HTTP 503 with a `Retry-After` header instead of hanging, and findings / asset query performance improved. The Watcher posts through the API; if it is ever under heavy load its post loop may see new 503/Retry-After responses — that is expected behavior from this release, not a fault to fix here.

## Before you start

- **Maintenance window.** Allow 15 minutes. STIG Manager and the Watcher are stopped for about two minutes; MySQL, Keycloak and Caddy stay running (Caddy keeps serving while backends are down — harmless). Do not apply between 23:45 and 02:00 US Eastern on a schedule that includes nightly backup jobs.
- **One elevated PowerShell window** (or equivalent with service control rights) for the whole update. Later steps use `$ver` set during download.
- **Starting point.** This record updates STIG Manager from 1.6.21 in `C:\Services\stig-manager`, services named `STIGManager` and `STIGManagerWatcher`, downloads staged in `C:\Installers`. Substitute local names if they differ. If the installed version is older than 1.6.20, review every intervening release first (the 2026-12-01 record covers 1.6.19 to 1.6.20).
- **Credentials and browser.** Have the MySQL root password ready for Step 2 (the backup); it reaches that step only through `MYSQL_PWD` set for that command — never type or paste it into a file, log line or document. Use an administrator's browser sign-in after cutover.
- **Isolation must be correct first** — Step 2 of the guide requires both global and session isolation to read `REPEATABLE-READ` on MySQL 8.4 (or newer); do not continue otherwise.

## Test results

| Risk | Result on the test server |
|---|---|
| The service does not start or migrates unexpectedly | It did not fail. Service started from a fresh `stig-manager-win.exe` copy; log at 2026-12-20T12:39Z shows version `1.6.22`, preflight success (MySQL 8.4.13), one migration named `0051` with start and finish lines (the index rebuild on the `review` table, completed in well under a second of wall-clock time during bootstrap), then `All migrations performed successfully`, then state changed to `available` with db true and oidc true. API answered HTTP 200 reporting version `1.6.22` immediately afterwards; full health check passed (all five services Running, root / configuration / OIDC discovery all 200). |
| The server does not meet the transaction-isolation requirement | MySQL reported both global and session isolation as `REPEATABLE-READ` on 2026-12-20 before install; nothing changed during this update (MySQL was left running throughout). |
| Sign-in or browser flow breaks | Service-account sign-in issued a token through Caddy (HTTP 200, 1,198 bytes) and an authenticated `/api/collections` call returned HTTP 200 with one collection visible on 2026-12-20 after cutover. Headless Chrome over h2 loaded the login page, accepted the test account, rendered "STIG Manager" and made zero failed requests or console errors (56 resources at morning verification; 118 resources with protocol h2 re-verified when this record was published). A three-tab sign-out probe ended the session everywhere: other tab showed no live token afterwards, no worker held a token, and Keycloak's logout page was reached with the session ended — no silent re-sign-in. |
| The Watcher cannot reconnect | It could not be observed failing; it reconnected cleanly at 2026-12-20T12:40Z after both starts, logging `preflight API version` naming `1.6.22` with preflight requests succeeding and a normal scan cycle starting immediately (scan ended in the same log window). No new 503/Retry-After responses were seen during this session — expected behavior under heavy load per the release notes, not required for healthy operation here. |
| The published archive is not the tested build | `stig-manager-win-1.6.22.zip` is 74,326,620 bytes with SHA-256 `B525E7F8EFFC940DE0858A3E5DC401EDCE4E08FD32994F3EB27BD56C947FFF81` (computed on the copy downloaded today; GitHub's release page shows the same digest for that file). The installed executable is the exe from this archive, copied out of `C:\Installers\stigman-1.6.22`. |
| jsonpath restriction breaks an existing caller | It did not affect this deployment. The plain endpoint returns HTTP 200 with version 1.6.22; a dotted path (`$.info.version`) also returns HTTP 200; a non-dotted expression (`[1,2]`) now returns HTTP 400, matching the release notes exactly — confirmed on this server on 2026-12-20 after cutover. No code in `C:\Services\stigman-watcher` or the install scripts passes jsonpath; nothing else here calls that parameter. |
| The update cannot be undone | **Not exercised today**, per procedure for a release with a database migration — see Roll back below for what this means and when it was last run successfully. The 1.6.21 binary is retained as the rollback copy (`stig-manager-win.exe.bak`); an earlier timestamped `.bak` from the previous update is also present beside it. |
| Caddy serves `/branding/` over HTTP/2 | Not re-verified today: probing https://127.0.0.1/branding/ returns a TLS internal error on this host (probe-side SNI quirk, same as prior days — not evidence about Caddy). The authoritative HTTP/2 evidence for Caddy is the browser probe above, which negotiated h2 through Caddy and loaded every page with zero failed requests. `/branding/` was last confirmed serving over h2 on 2026-12-19 (HTTP 404 + alt-svc header, route absent by design); nothing in this release changes it. |
| The stack is unhealthy after the update | It stayed healthy: all five services Running with disk free at ~120 GB (120.3 GB at verification time) and WinDefend running with Real-Time Protection on and signature 1.467.95.0, age 0d — re-verified at publish time; it had been 1.467.85.0 earlier the same day, moved outside this round — verify it next morning rather than assuming it was applied here. |

## Procedure

### 1. Review the release and confirm the starting state

Confirm the running version and MySQL isolation:

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -N -e "SELECT VERSION(), @@GLOBAL.transaction_isolation, @@SESSION.transaction_isolation;"
$env:MYSQL_PWD = $null
```

Expected result: the first command prints `1.6.21` (or whatever the installed version is) and MySQL reports an 8.4 release with `REPEATABLE-READ` twice. This release has a database migration and no new required environment variable; do not skip Step 2.

### 2. Back up the database

The backup is mandatory for this release because of the index rebuild: it is the rollback path after a completed migration.

```powershell
$stamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$dump = "C:\Backups\stigman-$stamp.sql"
New-Item -ItemType Directory -Path C:\Backups -Force | Out-Null
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysqldump.exe' -u root --databases stigman --routines --triggers --single-transaction --result-file=$dump
Write-Host "Backup written to $dump"
Get-Content $dump -Tail 1
```

(The MySQL password reaches that command through `MYSQL_PWD`, set only for the command — never in a file or log line.) Expected result: mysqldump prints no error and the last line begins `-- Dump completed on`. The test server's backup was `C:\Backups\stigman-20261220-073600.sql`, 7,460,261 bytes.

### 3. Download and verify the new binary

```powershell
$ver = '1.6.22'
$url = "https://github.com/NUWCDIVNPT/stig-manager/releases/download/$ver/stig-manager-win-$ver.zip"
curl.exe -sIL -o NUL -w "%{http_code}`n" $url
Invoke-WebRequest -Uri $url -OutFile "C:\Installers\stig-manager-win-$ver.zip"
(Get-FileHash "C:\Installers\stig-manager-win-$ver.zip" -Algorithm SHA256).Hash
```

Expected result: the first command prints `200`. The archive is 74,326,620 bytes and the hash printed by Get-FileHash (upper case) is `B525E7F8EFFC940DE0858A3E5DC401EDCE4E08FD32994F3EB27BD56C947FFF81` — identical to GitHub's digest for that file. If it does not match, delete the file and download again.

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

Expected result: the commands complete without error; only `stig-manager-win.exe` is replaced — the service XML, WinSW wrapper and logs are untouched. If the archive has a nested folder, point the `Copy-Item` source at its actual executable path (the 1.6.22 archive extracts flat).

### 6. Start STIG Manager and watch the migration

```powershell
Start-Service STIGManager
Get-Content C:\Services\stig-manager\stig-manager-svc.out.log -Tail 40 -Wait
```

(In practice, poll the log from a bounded loop instead of following it forever — e.g. wait for `currentState":"available"` with a time limit.) Expect in order: bootstrap line naming version `1.6.22`; preflight success reporting MySQL 8.4.13; one migration named `0051` (the index rebuild on the `review` table — expect exactly one start and finish pair for `0051`, then `All migrations performed successfully`); then a state-changed line to `available` with db true and oidc true. On this server all of that completed within about two seconds of bootstrap (12:39:40Z) after the service was started at 12:39:39Z, followed by an immediate healthy API answer naming version 1.6.22.

### 7. Start the Watcher and check reconnection

```powershell
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
Get-Content C:\Services\stigman-watcher\stigman-watcher-svc.out.log -Tail 10
```

Expected result: the new lines include `preflight API version` and `remoteApiVersion` naming `1.6.22`, followed by a scan; log timestamps are UTC (the Watcher logs in UTC). On this server that happened at 2026-12-20T12:40:24Z with the scan completing immediately afterwards.

## Verify the update

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "root=%{http_code}`n" https://localhost/
curl.exe -sk -o NUL -w "configuration=%{http_code}`n" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "oidc=%{http_code}`n" https://localhost/realms/stigman/.well-known/openid-configuration
```

Expected result: version `1.6.22`, all five services Running, and the three web checks print 200 each. Log in at `https://YOUR_SERVER_IP/` (an administrator's own browser) and confirm that the application loads without browser errors — on this server Test-BrowserSignIn passed with zero failed requests and no console errors; a collection was opened via the authenticated API call instead of by hand. Ask users to close tabs left open from the previous release so they load the new client resources.

## Roll back

If 1.6.22 must be reverted: stop the Watcher first, then STIG Manager; remove the new exe and rename `stig-manager-win.exe.bak` back to `stig-manager-win.exe`; restore the Step 2 database backup **before** starting the old binary (the upgraded schema is not compatible with it) — drop and recreate the database from the dump:

```powershell
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "DROP DATABASE stigman"
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "source C:/Backups/stigman-<stamp>.sql"
$env:MYSQL_PWD = $null
```

Then start STIG Manager and verify the version, then start the Watcher. The restore must print no errors; the old binary must log `MySQL schema is up to date` (or an expected migration-less line for 1.6.21) and reach state `available` with db true and oidc true before you trust it — that is the proof the rollback worked.

**Not exercised today.** For this release, per procedure, the database restore half of the undo was not re-run: it was last run on this host on 2026-10-16 (both mysql commands print nothing on success; a dump identical to the backup line for line came back afterwards) and its steps have changed since then. The binary swap half is exercised by Steps 4–7 above in reverse order if you do it yourself — stop Watcher, STIG Manager, rename `stig-manager-win.exe` aside, restore the dump per the commands above, start STIG Manager, confirm version `1.6.21` and a healthy log, then start the Watcher and check reconnection before returning to 1.6.22. The final state after any rollback should be returned to 1.6.22 by copying the new exe back over (it is still at `C:\Installers\stigman-1.6.22\stig-manager-win.exe`) and starting both services; migration 0051 will re-run on start against the restored database.

## Not verified

- **The exact App Info report contents after this update** — not re-read beyond health checks and log review above; confirm by hand at sign-in time if you rely on those fields.
- **New clientV2 All STIGs view in Asset Review and the UI fixes (grid search highlighting, startup error message, STIG import dialog)** — verified only through browser sign-in/loading with zero failed requests; the new views were not exercised interactively by hand.
- **`json-access` checklist format and multi-STIG `ckl`/`cklb` revision fix** — not exercised (would need live collections); both are additive or fixes in paths this deployment does not use today.
- **Performance / lock-contention behavior of writes on 1.6.22** — nothing here generates sustained write load; no new 503/Retry-After responses were observed, which is expected at lab scale and proves only that the stack starts and answers normally, not that throughput improved.
- **Rollback + database restore for this release (migration `0051`)** — deliberately not re-run on 2026-12-20; see Roll back above. The last successful run of these exact commands was 2026-10-16. If you find anything wrong after cutover, treat the stack as unverified and restore from `C:\Backups\stigman-20261220-073600.sql` (or re-do Step 2's backup first if that file no longer exists) before starting the old binary.
- **The `/branding/` route probe** — see Test results above; browser h2 sign-in is the authoritative Caddy HTTP/2 evidence for this update and it passed with zero failed requests. The specific 404 response of that absent-by-design route was last confirmed on 2026-12-19, not re-verified today (probe-side TLS internal error on `https://127.0.0.1` from this host).
