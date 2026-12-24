# Update: STIG Manager 1.6.22 to 1.6.24

Tested on a test server on 2026-12-24, including the full check suite and sign-in flows after cutover. This round applied two security releases in one step (1.6.23 and 1.6.24, read in full before anything was installed). The rollback path is documented below; for this release it means restoring the Step 2 database backup because migration 0052 changed the `username` column collation — that restore was not re-run today (see Roll back).

## Summary

Apply this update promptly. STIG Manager 1.6.23 fixes five vulnerabilities that require a valid account (stored cross-site scripting in the legacy web client, batch review requests writing and revealing reviews in other collections, batch reviews not always enforcing per-STIG access, look-alike usernames treated as an existing user, and Unavailable users reading the log stream) and tightens several API access rules. STIG Manager 1.6.24 fixes a vulnerability in the legacy web client where a crafted attachment key could let a user delete an asset or a collection, and makes the Attachments Archive export skip attachments with unusable data instead of failing. Both releases are security releases; all deployments should update.

What changes for administrators:

- **Usernames are now case-sensitive.** A user whose STIG Manager username is not exactly the username in their identity-provider token (including upper and lower case) is treated as a new user with no grants. Check pre-registered users for case mismatches before or immediately after the update; the advisory GHSA-8j66-f758-9w9v includes a query that finds them. Migration 0052 makes this change in the database (see below).
- **API access rules tightened (1.6.23).** Collection `metadata` is returned only to users with the Manage or Owner role; creating labels and exporting to another collection now require the `stig-manager:collection` scope; `elevate=true` requests no longer return `settings`, `metadata`, `assets`, `stigs`, or `labels` of a collection; the `grants` and `users` projections require Manage/Owner or an elevated request; the privileges claim of an access token must be an array, not a string; requests for an asset outside the collection consistently return HTTP 403. Integrations that relied on the old behaviour may receive HTTP 403 — check custom scripts and tools after the update.
- **Legacy client hardening.** Names, review text, attachment details and imported file content are displayed as plain text; STIG and rule identifiers are encoded in request URLs; attachment keys are checked and encoded before use. In clientV2, API request paths are encoded and a request with an unknown parameter is rejected instead of being sent without it.
- **Attachments Archive export.** An attachment with unusable data is now left out of the export instead of failing the whole export, and reserved characters in file names are escaped in the archive (for example `a:b.png` is written as `a&colon;b.png`).
- **Database migration.** One migration, 0052, changes the `username` column collation to `utf8mb4_0900_bin`. It runs automatically at startup. This is why the Step 2 database backup is mandatory: rollback after it completes requires restoring that backup before starting the old binary.
- **No new environment variable or configuration change is required.**

Allow about 15 minutes. STIG Manager and the Watcher are unavailable for about two minutes, while MySQL, Keycloak and Caddy remain running.

Release notes: https://github.com/NUWCDIVNPT/stig-manager/releases/tag/1.6.23 and https://github.com/NUWCDIVNPT/stig-manager/releases/tag/1.6.24 (advisories linked from them: GHSA-vcj8-676m-j7qg, GHSA-4rhc-p4q9-w4gx, GHSA-84fp-vxq9-c5p4, GHSA-8j66-f758-9w9v, GHSA-7p6m-228c-2ffr, GHSA-rv6j-59w8-xv2j).

## What changes

- **Security fixes (the reason to apply promptly)** — as listed in the Summary. The 1.6.23 fixes all require a valid account; the 1.6.24 attachment fix requires a valid account with write access to a review plus another user removing the crafted attachment.
- **Case-sensitive usernames and migration 0052** — `ALTER TABLE user_data MODIFY username varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin NOT NULL`. On this server it completed during bootstrap in well under a second. The migration is why Step 2's database backup is mandatory.
- **API changes (1.6.23)** — unexpected errors return a generic message plus a `requestId`; a new user's first request to a collection returns HTTP 403 instead of HTTP 500; batch reviews no longer create duplicate reviews when requested STIGs share rules; transferring an asset removes aging rules that target it; the number of unknown signing keys kept in memory is limited and a failed key refresh no longer cancels the scheduled one. Projections (`assets`, `stigs`, asset metadata, STIG `collectionIds`) now include only what the user has access to.
- **Legacy client and clientV2** — plain-text rendering, URL encoding of identifiers and API paths, unknown-parameter rejection in clientV2, attachment key checking/encoding, and the Archive export behaviour above.

## Before you start

- **Maintenance window.** Allow 15 minutes. STIG Manager and the Watcher are stopped for about two minutes; MySQL, Keycloak and Caddy stay running. Do not apply between 23:45 and 02:00 US Eastern on a schedule that includes nightly backup jobs.
- **One elevated PowerShell window** for the whole update. Later steps use `$ver` set during download.
- **Starting point.** This record updates STIG Manager from 1.6.22 in `C:\Services\stig-manager`, services named `STIGManager` and `STIGManagerWatcher`, downloads staged in `C:\Installers`. Substitute local names if they differ. If the installed version is older than 1.6.22, read every intervening release first (the 2026-12-20 record covers 1.6.21 to 1.6.22).
- **Credentials and browser.** Have the MySQL root password ready for Step 2 (the backup); it reaches that step only through `MYSQL_PWD` set for that command — never type or paste it into a file, log line or document. Use an administrator's browser sign-in after cutover.
- **Isolation must be correct first** — Step 2 of the guide requires both global and session isolation to read `REPEATABLE-READ` on MySQL 8.4 (or newer); do not continue otherwise.
- **Check usernames for case.** Before the update, compare pre-registered STIG Manager usernames with the usernames in the identity provider, including case. A mismatch becomes a new user with no grants after migration 0052.

## Test results

| Risk | Result on the test server |
|---|---|
| The service does not start or migrates unexpectedly | It did not fail. Service started from a fresh `stig-manager-win.exe` copy; log at 2026-12-24T12:37:25Z shows version `1.6.24`, preflight success (MySQL 8.4.13), `MySQL schema requires 1 update`, one migration named `0052` (username collation to `utf8mb4_0900_bin`) with start and finish lines, then `All migrations performed successfully`, then state changed to `available` with db true and oidc true. API answered HTTP 200 reporting version `1.6.24`; full health check passed (all five services Running, root / configuration / OIDC discovery all 200). |
| The server does not meet the transaction-isolation requirement | MySQL reported both global and session isolation as `REPEATABLE-READ` on 2026-12-24 before install; nothing changed during this update (MySQL was left running throughout). |
| Sign-in or browser flow breaks (case-sensitive usernames, API tightening) | Service-account sign-in issued a token through Caddy (HTTP 200, 1,198 bytes) and an authenticated `/api/collections` call returned HTTP 200 with one collection visible — before and after cutover. Headless Chrome over h2 loaded the login page, accepted the test account, rendered "STIG Manager", made zero failed requests and no console errors (55 resources before, 51 after). The three-tab sign-out probe ended the session everywhere: other tab showed no live token afterwards, no worker held a token, and a third tab was shown the sign-in page with the Keycloak session ended — exit 0, before and after the same on the previous release. |
| The Watcher cannot reconnect | It reconnected cleanly at 2026-12-24T12:37:36Z after restart, logging `preflight API version` naming `1.6.24`, `preflight token request succeeded` and `preflight api requests succeeded`, then a normal scan cycle. |
| The published archive is not the tested build | `stig-manager-win-1.6.24.zip` is 74,376,683 bytes with SHA-256 `4FFE20DE5D1F589D40EB8BF05A760DE465235114D5D4E4975ACFFF2CD44457F3` (computed on the copy downloaded today; GitHub's release page shows the same digest for that file). The installed executable is the exe from this archive, copied out of `C:\Installers\stigman-1.6.24`. |
| The update cannot be undone | **Not exercised today**, per procedure for a release with a database migration — see Roll back below for what this means and when it was last run successfully. The 1.6.22 binary is retained as the rollback copy (`stig-manager-win.exe.bak`). |
| Caddy serves `/branding/` over HTTP/2 | Confirmed before and after: Node `http2` negotiated `h2` and Caddy answered HTTP 404 with an `alt-svc` header — the route is absent by design, and nothing in this release changes it. |
| The stack is unhealthy after the update | It stayed healthy: all five services Running with disk free at 119.7 GB and WinDefend running with Real-Time Protection on and signature 1.467.147.0, age 0d. |

## Procedure

### 1. Review the release and confirm the starting state

Confirm the running version and MySQL isolation:

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -N -e "SELECT VERSION(), @@GLOBAL.transaction_isolation, @@SESSION.transaction_isolation;"
$env:MYSQL_PWD = $null
```

Expected result: the first command prints `1.6.22` (or whatever the installed version is) and MySQL reports an 8.4 release with `REPEATABLE-READ` twice. This release has a database migration (0052) and no new required environment variable; do not skip Step 2.

### 2. Back up the database

The backup is mandatory for this release because of the username-collation migration: it is the rollback path after a completed migration.

```powershell
$stamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$dump = "C:\Backups\stigman-$stamp.sql"
New-Item -ItemType Directory -Path C:\Backups -Force | Out-Null
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysqldump.exe' -u root -p --databases stigman --routines --triggers --single-transaction --result-file=$dump
Write-Host "Backup written to $dump"
Get-Content $dump -Tail 1
```

(The MySQL password reaches that command through `MYSQL_PWD`, set only for the command — never in a file or log line.) Expected result: mysqldump prints no error and the last line begins `-- Dump completed on`. The test server's backup was `C:\Backups\stigman-20261224-073434.sql`, 7,460,322 bytes.

### 3. Download and verify the new binary

```powershell
$ver = '1.6.24'
$url = "https://github.com/NUWCDIVNPT/stig-manager/releases/download/$ver/stig-manager-win-$ver.zip"
curl.exe -sIL -o NUL -w "%{http_code}`n" $url
Invoke-WebRequest -Uri $url -OutFile "C:\Installers\stig-manager-win-$ver.zip"
(Get-FileHash "C:\Installers\stig-manager-win-$ver.zip" -Algorithm SHA256).Hash
```

Expected result: the first command prints `200`. The archive is 74,376,683 bytes and the hash printed by Get-FileHash (upper case) is `4FFE20DE5D1F589D40EB8BF05A760DE465235114D5D4E4975ACFFF2CD44457F3` — identical to GitHub's digest for that file. If it does not match, delete the file and download again.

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

Expected result: the commands complete without error; only `stig-manager-win.exe` is replaced — the service XML, WinSW wrapper and logs are untouched. The 1.6.24 archive extracts flat.

### 6. Start STIG Manager and watch the migration

```powershell
Start-Service STIGManager
Get-Content C:\Services\stig-manager\stig-manager-svc.out.log -Tail 40 -Wait
```

(In practice, poll the log from a bounded loop instead of following it forever — e.g. wait for `currentState":"available"` with a time limit.) Expect in order: bootstrap line naming version `1.6.24`; preflight success reporting MySQL 8.4.13; `MySQL schema requires 1 update`; one migration named `0052` (username collation) with a start line and a finish line, then `All migrations performed successfully`; then a state-changed line to `available` with db true and oidc true. On this server all of that completed within about a quarter of a second of bootstrap (12:37:25Z) after the service was started, followed by an immediate healthy API answer naming version 1.6.24.

### 7. Start the Watcher and check reconnection

```powershell
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
Get-Content C:\Services\stigman-watcher\stigman-watcher-svc.out.log -Tail 10
```

Expected result: the new lines include `preflight API version` and `remoteApiVersion` naming `1.6.24`, followed by `preflight api requests succeeded` and a scan; log timestamps are UTC.

### 8. Verify

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "root=%{http_code}`n" https://localhost/
curl.exe -sk -o NUL -w "configuration=%{http_code}`n" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "oidc=%{http_code}`n" https://localhost/realms/stigman/.well-known/openid-configuration
```

Expected result: version `1.6.24`, all five services Running, and the three web checks print 200 each. Log in at `https://YOUR_SERVER_IP/` (an administrator's own browser) and confirm the application loads without browser errors. Ask users to close tabs left open from the previous release so they load the new client resources. If a user is signed out with no grants after this update, check first that their STIG Manager username matches their identity-provider username exactly, including case.

## Roll back

If 1.6.24 must be reverted: stop the Watcher first, then STIG Manager; remove the new exe and rename `stig-manager-win.exe.bak` back to `stig-manager-win.exe`; restore the Step 2 database backup **before** starting the old binary (the upgraded schema is not compatible with it) — drop and recreate the database from the dump:

```powershell
$env:MYSQL_PWD = '<mysql-root-password>'
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "DROP DATABASE stigman"
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "source C:/Backups/stigman-<stamp>.sql"
$env:MYSQL_PWD = $null
```

Then start STIG Manager and verify the version, then start the Watcher. The restore must print no errors; the old binary must log `MySQL schema is up to date` and reach state `available` with db true and oidc true before you trust it — that is the proof the rollback worked.

**Not exercised today.** For this release, per procedure, the database restore half of the undo was not re-run: it was last run on this host on 2026-10-16 (both mysql commands print nothing on success; a dump identical to the backup line for line came back afterwards) and the restore steps in the guide have not changed since that run. The binary swap half is exercised by Steps 4–7 above in reverse order if you do it yourself — stop Watcher, STIG Manager, rename `stig-manager-win.exe` aside, restore the dump per the commands above, start STIG Manager, confirm version `1.6.22` and a healthy log, then start the Watcher and check reconnection before returning to 1.6.24. The final state after any rollback should be returned to 1.6.24 by copying the new exe back over (it is still at `C:\Installers\stigman-1.6.24\stig-manager-win.exe`) and starting both services; migration 0052 will re-run on start against the restored database.

## Not verified

- **Case-mismatch users in production data** — the lab's test account signed in normally, so no case mismatch surfaced here. No production user list was checked; run the advisory's query against your own user set before/after.
- **Legacy-client XSS and crafted-attachment fixes** — verified only through sign-in/loading with zero failed requests; no payload or crafted attachment was tested.
- **Attachments Archive export behaviour** — not exercised (no export run on this server); the skip-unusable-attachments and file-name escaping changes are taken from the release notes.
- **API tightening against custom integrations** — only the Watcher's service-account calls were exercised (sign-in, `/api/collections`, Watcher preflight/scan). Label creation, collection export, `elevate=true` projections and privileges-claim shape changes were not exercised against other clients.
- **clientV2 unknown-parameter rejection and URL encoding** — verified only through browser sign-in/loading; no clientV2 flows were exercised interactively by hand.
- **Rollback + database restore for this release (migration `0052`)** — deliberately not re-run on 2026-12-24; see Roll back above. The last successful run of these exact commands was 2026-10-16. If you find anything wrong after cutover, treat the stack as unverified and restore from `C:\Backups\stigman-20261224-073434.sql` (or re-do Step 2's backup first if that file no longer exists) before starting the old binary.
