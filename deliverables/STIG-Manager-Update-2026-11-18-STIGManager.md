# Update: STIG Manager 1.6.18 to 1.6.19

Tested on a test server on 2026-11-18, including the rollback.

## Summary

Apply this update at the next maintenance window. STIG Manager 1.6.19 fixes the
sign-out weakness that affects 1.6.18 and earlier — signing out of the web client
did not end the session at the identity provider until the person clicked
"Logout" on a Keycloak page, so other tabs stayed signed in and a new tab opened
the application without a password — and it reports an export-to-collection
failure as a top-level error event in the response, which the release notes say
was previously reported as a success.
It also adds a preview of the new web client at `/client-v2/` beside the legacy
client at `/`, and its dependency updates clear all four published npm advisories
that 1.6.18 carried. There is no database migration, so the undo is a single
file replacement. STIG Manager and the Watcher are stopped for about five
minutes; MySQL, Keycloak and Caddy stay running. After the upgrade, ask every
user to close their open STIG Manager browser tabs.

## What changes

- **Sign-out ends the session everywhere.** The web client now sends the
  `id_token_hint` when signing out, so the session at Keycloak ends at once: the
  other open tabs show the sign-in page, and a new tab asks for the password. On
  1.6.18 and earlier the sign-out stopped at a Keycloak page headed "Logging
  out" that asks "Do you want to log out?", and until that button was clicked the
  other tabs stayed signed in and a new tab opened the application without a
  password. This was the open production item; it is fixed on both clients.
- **Export-to-collection failures are reported as errors.** The API returns HTTP
  200 as soon as an export starts, so a failure has to be found in the response
  stream. From 1.6.19 the stream ends with a top-level event
  (`status:"error"`, with the stage and the database error) when the export
  fails. On 1.6.18 the same failure produced no top-level error event: the
  error appeared only inside a `progressJson` field of the last event, where a
  program that reads the `status` of each event does not see it. The release
  notes describe the old behaviour as reporting the failure as a success.
- **A preview of the new web client is served at `/client-v2/`.** It uses the
  same API and the same data; the legacy client at `/` remains the default. The
  reverse proxy's catch-all route already forwards `/client-v2/`, and the
  standard realm import registers the wildcard callback
  `https://<server-address>/*`, which already covers `/client-v2/` and
  `/client-v2/reauth.html` — no proxy or Keycloak change is needed. A client
  registration that lists specific redirect URIs instead of a wildcard must add
  those two addresses. Review attachments are deprecated and are not available
  in the new client; they remain available in the legacy client.
- **Dependency updates clear all published advisories.** The lock file at
  1.6.19 resolves to zero advisories on runtime packages and zero on build and
  test packages. The four advisories 1.6.18 carried are gone:
  `fast-xml-parser` 5.7.3 (low, GHSA-474x-hrwr-fgx4, reachable only through a CKL
  import by an authenticated importer) is now 5.12.0; `express` 4.21.2 is now
  4.22.3; `glob` 10.5.0 is now 14.0.3; `minimatch` 9.0.9 is now 11.0.4;
  `qs` 6.16.0 is now 6.17.1. The three moderate ones were not reachable in this
  deployment in any case.
- **Environment variables.** `STIGMAN_CLIENT_RESPONSE_MODE` is ignored; the
  clients always use the `query` response mode, which was already the effective
  value here. `STIGMAN_CLIENT_HISTORY_BASE` is new; unset, it gives the default
  (hash-style URLs in the new client). Setting it to `/` gives hashless URLs,
  which suits deployments whose mail or ticketing tools strip the `#` fragment;
  it is not required for this update. `STIGMAN_CLIENT_REAUTH_ACTION` is
  deprecated; the legacy client still honours it, the new client always uses a
  popup. This deployment sets none of the three.
- **User web preferences and the App Info report.** New `tours` and
  `lastWhatsNewV2` user preferences are stored in the existing JSON column, and
  `GET /api/op/appinfo` gains `users.userTourCounts` alongside the existing
  fields. No schema change. The endpoint requires `elevate=true`; without it it
  answers HTTP 403.
- **No database migration.** The migration set at tag 1.6.19 is identical to
  tag 1.6.18 — the last migration is still `0050` — so no migration runs and the
  rollback needs no database restore.

## Test results

| Risk | Result on the test server |
|---|---|
| The service does not start on the new binary | It started cleanly in 1.3 seconds and logged `MySQL schema is up to date` followed by `state-changed` with `currentState: available`, `db: true`, `oidc: true`. No migration ran, as the assessment predicted. |
| The service reads a changed configuration | The configuration it logged shows the defaults for this deployment's unchanged settings: `responseMode: query`, `strictPkce: true`, `reauthAction: popup`. |
| The stack is unhealthy after the update | All five services Running; `https://localhost/` answered 200; the API configuration named STIG Manager 1.6.19; Keycloak's OIDC discovery answered 200. |
| Service-account sign-in breaks | A token was issued through the proxy and an authenticated API call returned 200. |
| A person's browser sign-in breaks | Sign-in worked over HTTP/2 on both clients: the legacy client at `/` (118 resources, no failed requests, no console errors) and the preview at `/client-v2/` (72 resources, none failed, no console errors). No Keycloak or proxy change was needed. |
| The sign-out weakness is still there | It is gone. On both clients the sign-out request carried `id_token_hint`; after it, the second tab, the shared sign-in worker and a third new tab all held no token and showed the sign-in page. The check passed on both clients. On 1.6.18, measured the same day for comparison, the same check failed: the sign-out stopped at the "Logging out" page, the other tab stayed signed in, and a new tab opened the application without a password. |
| Export-to failures are still reported as success | A failure forced with a temporary database trigger produced a top-level `status="error"` event (`stage: assets`) in the response stream on 1.6.19; on 1.6.18 the same failure produced no top-level error event, only an error nested inside a `progressJson` field. The trigger was dropped afterwards and the destination collection's state was restored. |
| Exports break | CKL export of collection 1 answered HTTP 200 with 157,268 bytes; CKLB answered HTTP 200 with 274,488 bytes. |
| The Watcher breaks | It reconnected on its own, logged `preflight api requests succeeded` with `remoteApiVersion: 1.6.19`, and resumed its scans with no errors. |
| The published archive is not the build tested | The Windows archive on the release page is 93,720,395 bytes with SHA-256 `1EA84B078BF9995B541AF45FE96FDBDFA632D5421F2786461C0D0F9AF9749A0C`, identical to the digest shown beside the file on GitHub, and its detached signature verified as a good signature from the project key (`74BD 12ED 5CD4 8F36 D9BB 0DD5 54E5 9CD3 1F04 79FC`). The installed binary's SHA-256, `1A31BFEE3500505DBF2ABA44520089343391ED3FD001DF6D7A4EF2DBB5C569E6`, is the executable inside that archive. |
| Published advisories remain | The advisory check against the lock file at tag 1.6.19, with a working control query, reports 0 advisories on runtime packages and 0 on build/test-only packages. |
| The update cannot be rolled back | The rollback was run: the old binary was restored, the stack was healthy on 1.6.18 (health check and sign-in passed), and 1.6.19 was then installed again. |
| The temp folder fills up over time | 6 leftover `pkg-` folders (34.6 MB) were deleted while the service was stopped, as the guide describes, and the service started cleanly on the empty folder. |

## Before you start

- **Maintenance window.** Allow about 15 minutes; the two services that depend
  on STIG Manager are down for about five of them.
- **One PowerShell window.** Run every command in one elevated PowerShell
  window, in order. Later steps use the `$ver` variable that step 2 sets.
- **Back up the database anyway.** This release has no migration, but the
  backup is cheap and it is the rollback path for any release that does have
  one. The backup taken before this update on the test server was
  `C:\Backups\stigman-20261118-071848.sql`, about 7 MB.
- **Folder and service names.** This procedure starts from the service in
  `C:\Services\stig-manager` with the service names `STIGManager` and
  `STIGManagerWatcher`, and archives staged in `C:\Installers`. If your server
  uses different names, substitute them.
- **After the upgrade**, ask every user to close their open STIG Manager browser
  tabs: a tab left open from the previous release keeps the old sign-in worker,
  and a new tab opened before the old one is closed may fail to sign in.

## Procedure

Follow Steps 16.1 to 16.8 of the deployment guide exactly; the commands below
are those steps.

### 1. Review the release notes (Step 16.1)

Read the release notes for every version between the installed version and
1.6.19, checking for database migrations, breaking changes, new required
environment variables, and platform notes. For 1.6.19: no migration, no
breaking change, no new required variable; see "What changes" above.

### 2. Back up the database (Step 16.2)

```powershell
$stamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$dump = "C:\Backups\stigman-$stamp.sql"
New-Item -ItemType Directory -Path C:\Backups -Force | Out-Null
& 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysqldump.exe' -u root -p --databases stigman --routines --triggers --single-transaction --result-file=$dump
Write-Host "Backup written to $dump"
```

Expected result: you are prompted for the MySQL root password, mysqldump prints
nothing, and the message prints the file name. Check the last line of the file
ends with `-- Dump completed on`.

### 3. Download and stage the new binary (Step 16.3)

```powershell
$ver = '1.6.19'
$url = "https://github.com/NUWCDIVNPT/stig-manager/releases/download/$ver/stig-manager-win-$ver.zip"
curl.exe -sIL -o NUL -w "%{http_code}`n" $url
Invoke-WebRequest -Uri $url -OutFile "C:\Installers\stig-manager-win-$ver.zip"
(Get-FileHash "C:\Installers\stig-manager-win-$ver.zip" -Algorithm SHA256).Hash
```

Expected result: the first command prints `200` (a release can be announced
before its files are attached; if it prints 404, wait and try again later — do
not install a different file). The archive is 93,720,395 bytes and its SHA-256
is `1EA84B078BF9995B541AF45FE96FDBDFA632D5421F2786461C0D0F9AF9749A0C`, the
digest GitHub shows beside the file. The release page also publishes a detached
signature (`.asc`) for the archive, which verifies as a good signature from the
project's key.

### 4. Stop the services (Step 16.4)

Stop the Watcher first, because it depends on STIG Manager. MySQL, Keycloak and
Caddy stay running.

```powershell
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
```

Expected result: both report Stopped.

### 5. Replace the binary (Step 16.5)

```powershell
$old = 'C:\Services\stig-manager\stig-manager-win.exe.bak'
if (Test-Path $old) { Rename-Item $old "stig-manager-win.exe.bak-$(Get-Date -Format yyyyMMdd-HHmmss)" }
Rename-Item C:\Services\stig-manager\stig-manager-win.exe stig-manager-win.exe.bak
Expand-Archive "C:\Installers\stig-manager-win-$ver.zip" -DestinationPath C:\Installers\stigman-$ver -Force
Copy-Item "C:\Installers\stigman-$ver\stig-manager-win.exe" C:\Services\stig-manager\stig-manager-win.exe
```

Expected result: no output. The old binary is now
`C:\Services\stig-manager\stig-manager-win.exe.bak`; that file is the rollback.

### 6. Start the service and watch the log (Step 16.6)

```powershell
Start-Service STIGManager
Get-Content C:\Services\stig-manager\stig-manager-svc.out.log -Tail 40 -Wait
```

Expected result: the service reaches the available state in a couple of seconds.
Because this release has no migration, the log shows `MySQL schema is up to date`
followed by a `state-changed` line with `currentState: available`, `db: true`,
`oidc: true`. Press Ctrl+C to stop following the log. If the service does not
reach the available state, see "Roll back" below.

### 7. Verify and restart the Watcher (Step 16.7)

```powershell
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/realms/stigman/.well-known/openid-configuration
Start-Service STIGManagerWatcher
Start-Sleep -Seconds 20
Get-Content C:\Services\stigman-watcher\stigman-watcher-svc.out.log -Tail 10
```

Expected result: the first command prints `1.6.19`; all five services are
Running; each `curl.exe` command prints `200`; the Watcher log shows new lines
with `preflight api requests succeeded` and `remoteApiVersion` naming 1.6.19
(times in the log are UTC, so check the lines are new).

Then sign in at `https://YOUR_SERVER_IP/` in a browser and confirm the
application loads and a collection opens without errors. Do the same at
`https://YOUR_SERVER_IP/client-v2/`. Then check the sign-out: sign in, open a
second tab on the same address, sign out in the first tab, and confirm the
second tab and a third new tab both show the sign-in page and ask for the
password. On 1.6.19 this check passes without any confirmation page; a failure
on a version later than 1.6.19 must be reported.

Also confirm the exports still work: `POST /api/collections/{collectionId}/archive/ckl`
and `.../archive/cklb` with a JSON array body of `{"assetId":"<id>"}` objects
(the asset id must be a string). On the test server these answered HTTP 200 with
157,268 bytes (CKL) and 274,488 bytes (CKLB).

## Roll back

If 1.6.19 must be reverted:

```powershell
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
Remove-Item C:\Services\stig-manager\stig-manager-win.exe
Rename-Item C:\Services\stig-manager\stig-manager-win.exe.bak stig-manager-win.exe
Start-Service STIGManager
(Invoke-RestMethod -Uri 'http://localhost:54000/api/op/definition').info.version
Start-Service STIGManagerWatcher
```

Expected result: the version prints `1.6.18`, and after the health checks and a
sign-in pass, the Watcher starts and reconnects.

No database restore is needed for this rollback, because no migration ran — the
start log said `MySQL schema is up to date`. If a migration had run, restore the
Step 16.2 backup first, with the services stopped, using the commands in Step
16.8 of the deployment guide (drop the `stigman` database, then source the dump
with forward slashes in the path).

This rollback was run on the test server on 2026-11-18: the old binary was put
back, the stack was healthy on 1.6.18 (health check, service-account sign-in and
a browser sign-in all passed), and 1.6.19 was then installed again. The rollback
takes about five minutes.

## Not verified

- **A person's own account.** The browser sign-in and sign-out were tested with
  the deployment's test account, not a person's own credentials.
- **The new client beyond sign-in.** `/client-v2/` is a preview offered for
  feedback; the legacy client remains the default, and no long-term support for
  the preview is implied by this update.
- **Export-to success paths with large selections.** Only a single-asset export
  of one collection was run (CKL and CKLB, both HTTP 200); the failure path was
  forced with a temporary database trigger, which was dropped afterwards.
