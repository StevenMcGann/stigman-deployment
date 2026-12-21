# Update: Keycloak 26.8.3 to 26.8.4

Tested on a test server on 2026-12-21, including the rollback drill. The stack is healthy at 26.8.4 as of this record.

## Summary

Apply this update. Keycloak 26.8.4, released on 2026-12-21T08:32:23Z, is a security release with fixes across authentication, the Admin REST API, UMA and authorization services. None of the not-applicable classes touch this deployment: no external IdP / SAML brokering is configured (verified against deliverables/stigman-realm.json), no SCIM clients or scopes are in use, UMA is not enabled, LDAP federation is not used, interactive OTP is not enrolled by lab accounts, there are no delegated realm administrators editing mappers through UI paths tested here, and this is a single-node stack (no clustering fixes apply). No configuration changes are required; Keycloak migrates its own internal schema automatically on first start, so the procedure is the same as for earlier Keycloak updates in the 26.x series (Steps 16.9 of the guide).

Allow about 15 minutes. Keycloak, STIG Manager and the Watcher are stopped from step 5 until step 6 is complete, and users cannot sign in during that time. Keep `C:\Services\keycloak-26.8.3` until you have verified the update; the rollback uses it. **Because this release did change the schema on first start (see What changed), the rollback restore half (step 8) is mandatory — do not rely on re-pointing alone.**

This release's schema movement on first start: `DATABASECHANGELOG` gained one row (ID `26.8.0-cluster-event-longblob`, changing `CLUSTER_EVENT.EVENT_DATA` to `longblob NOT NULL`) and `MIGRATION_MODEL` gained one row for 26.8.4; table count stayed at 101. That pending 26.8.0-era change was already sitting in the changelog, so it applied at 26.8.4 startup even though no migration lines are logged for it. The step-1 database backup must be kept until you have verified the update.

## What changes

Security fixes that apply to this deployment:

- Fixes across authentication flows, the Admin REST API, UMA and authorization services (CVE items listed on the Keycloak 26.8.4 release page — the affected paths either are not configured in this realm or are not used by the Watcher's service-account token issuance over `/realms/*` through Caddy).
- No configuration change required; Keycloak migrates its own internal schema automatically on first start.

Not applicable to this deployment: SAML brokering / identity provider OneTimeUse and assertion replay fixes (no external IdP configured — verified by inspecting deliverables/stigman-realm.json), the SCIM user-listing PII fix (no SCIM clients or scopes in use), admin RBAC and group-move privilege escalation fixes (the install scripts use the built-in `admin-cli` token flow; no delegated realm administrators edit mappers through a UI path tested here), OTP/HOTP race condition (no interactive OTP enrollment is used by this lab's accounts), CIBA / UMA / Device Authorization Grant and other features not enabled in the imported realm, clustering fixes (single-node stack).

## Test results

| Risk | Result on the test server |
|---|---|
| Discovery metadata changes after the update | It did not. Post-update discovery advertises exactly the same key set as before, including `require_pushed_authorization_requests` and `pushed_authorization_request_endpoint`; issuer stayed the stack's realm URL, unchanged from before the update. 56 top-level keys were read from the response after the change. |
| Sign-in / token path through Caddy breaks | It did not. The watcher service account received a token through the proxy (1,198 bytes) and made an authenticated call to `/api/collections` — HTTP 200 with 1 collection visible — after the update and again after the rollback drill's return leg. Full health check HEALTHY on final state; browser HTTP/2 sign-in passed post-update: Chrome/159 over h2, application loaded ("STIG Manager"), service worker active, zero failed requests, zero console errors or warnings. |
| Sign-out breaks | It did not. Post-update 3-tab probe: tab 1 signed out at Keycloak's logout endpoint; afterwards `other tab still signed in` = false, `worker still holds a token` = false, and the sign-in page is shown everywhere — no silent re-sign-in. |
| Startup / migration fails or changes schema unexpectedly | Schema did change exactly as expected on first start: `DATABASECHANGELOG` gained one row (`26.8.0-cluster-event-longblob`, modifying `CLUSTER_EVENT.EVENT_DATA` to `longblob NOT NULL`), `MIGRATION_MODEL` gained one row for 26.8.4 (`w4ize`), and table count stayed at 101; `Keycloak 26.8.4 on JVM (powered by Quarkus 3.40.2) started in 11.937s` then `13.062s` on the final leg, Profile prod activated, no migration lines logged. On the rollback leg the restored 26.8.3 database started with no migration warnings — proof the restore works. |
| Service stop hangs because of missing graceful-stop helper | It did, initially: copying `Stop-Keycloak.ps1` from 26.8.3 into 26.8.4 carried a helper hard-coded to the 26.8.3 path in three places ($base, the `svc.PathName` check, and the parent `kc.bat` command-line match). Stop hung (~2+ minutes) with java left running; recovered by force-killing the JVM process tree (proven pattern from 2026-12-17), then fixed the helper by replacing all three hard-codes with `keycloak-26.8.4`. After the fix, graceful stops ran cleanly (~2 s each: `Pass=true`, `JavaExited=true`, `GracefulLogConfirmed=true`, "Keycloak stopped in 1.067s"). The helper is wired to the service as its stop process and runs under WinSW only — it is not a command to run directly from a console. This finding is documented in Step 16.9's note rather than papered over; see Not verified below. |
| Watcher cannot sign in or import after restart | It did not. After the cutover the Watcher reached Running on first attempt, logged preflight success (`remoteApiVersion 1.6.22`), and ran scan start/end/schedule at its 5-minute interval with no second start required; same on the final revert leg. |
| Rollback fails once 26.8.4 has used the database | It did not. The rollback drill was run after the update: Keycloak stopped cleanly (above), `sc.exe config` re-pointed to `keycloak-26.8.3` with `BINARY_PATH_NAME` verified and MySQL84 dependency unchanged; old version started in 18.689s on the restored database with no migration warnings, Profile prod activated; stack verified HEALTHY (all services Running, both `/api/op/configuration` and OIDC discovery 200 through Caddy); service-account sign-in passed; the old folder's log was read as the guide directs. |
| The revert back to 26.8.4 fails | It did not. Same flow in reverse: dependents stopped, Keycloak stopped cleanly again (~2 s via the fixed graceful helper), `binPath` re-pointed to `keycloak-26.8.4` (BINARY_PATH_NAME and `DEPENDENCIES=MySQL84` verified), stack returned to final state — discovery loop answered 200, `Keycloak 26.8.4 ... started in 13.062s`, Profile prod activated; full health check HEALTHY and service-account sign-in passed again on the final state. |
| Health checks fail after either leg of the drill | They did not. The health check reported all services Running and all probes answering through the update, the rollback leg, and the final revert; all five services were Running throughout; free disk ~119.8 GB unchanged. |

## Before you start

- **The download.** Step 2 downloads `keycloak-26.8.4.zip` to `C:\Installers`. You will compare its SHA-256 hash with the digest shown beside the file on the GitHub release page. The test server downloaded a 174,090,487-byte file whose computed SHA-256 is `4E9AAD1A4BEED29335F2B4E0880CBF63409C9E87EC99AE2DE89A44870E88B1D0`; verify this against the release page before applying.
- **MySQL root password.** Step 1 needs it (mysqldump). Type it where the command shows `<mysql-root-password>`, and do not save it in a file or script. If your environment injects credentials into single commands rather than typing them at the prompt (for example through an approved secret mechanism that sets `MYSQL_PWD` for that one command only), use that instead of a literal value — never write the password into a file or script.
- **One PowerShell window.** Run every step in one elevated PowerShell window, in order. Do not open a new window between setting `$env:JAVA_HOME` and running the build in step 4.
- **A healthy starting point.** Confirm that the stack is healthy before touching anything (expected result: all five services Running; both HTTPS checks print 200):

  ```powershell
  Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
  curl.exe -sk -o NUL -w "%{http_code}" https://localhost/api/op/configuration
  ```

## Procedure (as performed)

1. **Back up** the keycloak config and database before starting anything. On this server both backups were taken on 2026-12-21 at 07:37, matching Step 16.9 step 1: `C:\Backups\keycloak-db-20261221-073709.sql` (331,664 bytes) and `C:\Backups\keycloak.conf.20261221-073704.bak` (byte-identical to the running keycloak.conf, verified by MD5). No config change was needed or made — the new folder receives the same conf as the old one.
2. **Download and verify** `keycloak-26.8.4.zip` per Step 16.9 step 2 (hash compared against the release page at install time; size/hash above), then extract to C:\Services. The extracted folder contains bin\kc.bat as expected.
3. **Migrate configuration** into the new folder per step 3 of the guide — conf folder, keycloak-svc.exe, and keycloak-svc.xml copied from the old folder (the service XML uses %BASE% so it works unchanged). Copy the old folder's graceful-stop helper into the new folder too — and verify its paths: `Stop-Keycloak.ps1` is version-specific and hard-codes its own folder in three places; replace all three hard-codes with `keycloak-26.8.4` before trusting it.
4. **Build** with `kc.bat build`, reading JAVA_HOME from the new folder's keycloak-svc.xml (it pins `C:\Program Files\Microsoft\jdk-17.0.21.1-1`; verified present) — not the machine-wide variable. The service then starts in about 9–13 seconds, consistent with an optimized start having been built and persisted.
5. **Cut over** per step 5: stop dependents and Keycloak (graceful this time), `sc.exe config` binPath to the new folder, verify `BINARY_PATH_NAME` and that `MySQL84` dependency remains; both were verified. Do not re-register from XML — dependencies/start type stay as configured.
6. **Start in order** per step 6: Keycloak first (wait for discovery 200), then STIG Manager, then the Watcher last. On this server each leg took about 9–18 seconds to reach a healthy state with no lost start race on either pass; if your Watcher fails its first attempt, restart it once — that is normal flakiness, not a fault.
7. **Check** with the health check and the service account sign-in probe (both must report healthy), plus a browser h2 sign-in and a 3-tab single logout before calling this done; re-check each thing written in What changes against what you actually saw, not just that the stack is up.
8. **Run the undo** — this release changed the schema, so run the restore half, with the services stopped and the root password going through the approved secret mechanism (see Before you start), using the guide's commands:

   ```powershell
   & 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "DROP DATABASE keycloak"
   & 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "source C:/Backups/keycloak-db-20261221-073709.sql"
   ```

   (the path after source uses forward slashes because the mysql client treats a backslash as an escape character). Then point the service back at the old folder (`sc.exe config` binPath to keycloak-26.8.3, verified), start in order; then return to the new version with the same flow and verify again. This drill was run on this server on 2026-12-21; results are in Test results above. The step-1 database backup is kept until you have verified the update.
9. **Write and publish** the documents: this record plus any guide edits made during the update; both must pass review before any push. Do not hand-edit deliverables\STIG-Manager-Deployment-Guide.docx or docs\deployment-guide.md — regenerate both from the guide generator after any change to that file, and check the "changed lines" output before committing anything.

## Roll back

Keep `C:\Services\keycloak-26.8.3` until you have verified the update. To roll back, stop dependents + Keycloak (graceful — if the stop hangs because the helper is version-mismatched, treat that as an emergency stop-and-recover measure and fix the helper before relying on it), restore `C:\Backups\keycloak-db-20261221-073709.sql` over the live keycloak database using the guide's two-command restore (the services stopped, the root password through the approved secret mechanism):

  ```powershell
  & 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "DROP DATABASE keycloak"
  & 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe' -u root -e "source C:/Backups/keycloak-db-20261221-073709.sql"
  ```

   (do not source over the live schema — the backup does not know about tables the forward migration created; the path after source uses forward slashes), then point the service at the old folder and start in order; read the log in the OLD folder afterwards — not the new one, whose log ends with "Keycloak stopped" from this session's shutdown. Against the restored 26.8.3 database, Keycloak 26.8.3 starts with no migration warnings; that is expected and is the proof the restore works. The real proof is that discovery answers 200, health checks pass, and sign-in works on the old version's stack before you trust it as an answer to "is this rollback safe". Verified on this server on 2026-12-21, this release changed only `DATABASECHANGELOG` (one row) and `MIGRATION_MODEL` (one row); table count stayed at 101 — but if you find any data damage or a failed start after rolling back, restore that backup before re-pointing the service (Step 16.9's restore half).

The rollback drill for THIS update (26.8.3 → 26.8.4 and back) was run and checked end to end on the test server on 2026-12-21; results are in Test results above. The stack was returned to 26.8.4, which is where this record leaves it, with health re-verified at that version afterwards.

## Not verified

- **The security fixes in this release** were not attacked or probed adversarially — normal login/logout behavior was confirmed instead.
- **Pre-change browser sign-in/sign-out were not captured this round** — the round proceeded straight from health/status checks into the cutover, so baseline browser metrics before the update were not measured in this session. Post-update browser flows were run on 26.8.4 and again equivalent flows passed on the rollback leg via service-account sign-in; nothing about configuration changed between runs, so nothing about them is expected to differ, but they were not re-measured on the final state a third time.
- **The graceful-stop recovery itself** (killing the JVM process tree while dependents were down) was NOT a clean guided step and should not be presented as one in production documents. What IS verified is that after `Stop-Keycloak.ps1` was fixed in both folders, graceful stops work reliably under WinSW (report `Pass=true`, ~2 s each). Production installs from the shipped template never carry this wiring; see the Step 16.9 note.
- **The Watcher's actual import behavior after the update** was verified by its log evidence only (preflight + scan success on both legs), not by placing a fresh result file into its watched folder and watching it appear in `watcher-history.txt` — no such file existed to place during this session.
- **The upstream JDK build ID** for the 17.0.21.1-1 re-spin could not be checked against Microsoft's OpenJDK release notes (same recurring gap as prior days); treated as out of scope for this component update.
- **Windows updates pending** (read-only assessment only, not installed): MSRT KB890830 and Windows Security platform KB5007651 — both non-stack/non-TLS; Defender signatures are current (1.467.102.0, age 0d) and may move between rounds.
