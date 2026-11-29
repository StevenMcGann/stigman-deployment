# Update: Microsoft OpenJDK 17.0.21.0.2 to 17.0.21.1, with the compromised eMudhra root removed again

**Superseded on 2026-11-29.** Microsoft re-issued this release as the
17.0.21.1-1 security re-spin with a corrected truststore. Use
`STIG-Manager-Update-2026-11-29-Jdk.md` instead of this record. The re-spin
record supports a direct update from either 17.0.21.0.2 or the original
17.0.21.1 build and includes its tested rollback.

Tested on a test server on 2026-11-18, including the rollback.

## Summary

Apply this update at the next maintenance window. Microsoft published OpenJDK
17.0.21.1 on 2026-11-18. It fixes the vulnerabilities in the out-of-band
OpenJDK security advisory of 2026-11-17, which affects 17.0.21.0.3 and earlier —
so the 17.0.21.0.2 build this deployment runs is affected. Eight of the
advisory's CVEs apply to Java 17. One of them is in `javax.net.ssl`
(CVE-2026-114940, CVSS 7.4), the TLS code Keycloak runs on, one is in
GSS-API/Kerberos (CVE-2026-114939, CVSS 7.4), and the highest-scored is in the
HotSpot compiler (CVE-2026-114938, CVSS 8.1). Keycloak is the only component that runs on Java.
Keycloak, STIG Manager and the Watcher are restarted once; allow about 10
minutes, during which users cannot sign in. MySQL and Caddy are not touched. If
Keycloak connects to Active Directory over LDAPS, complete the certificate
check in "Before you start" first.

## What changes

- **Java runtime.** Keycloak runs on the new JDK in
  `C:\Program Files\Microsoft\jdk-17.0.21.1`, installed from the ZIP file. The
  old JDK folder, `C:\Program Files\Microsoft\jdk-17.0.21.0.2`, stays in place
  for the rollback.
- **Security fixes in the new JDK.** The 2026-11-17 OpenJDK advisory's risk
  matrix marks eight CVEs as affecting Java 17: `javax.net.ssl`
  CVE-2026-114940 (7.4) — Keycloak's TLS, inbound on its listener and outbound,
  including the LDAPS connection to Active Directory where that is configured;
  `org.ietf.jgss` CVE-2026-114939 (7.4); two HotSpot compiler issues
  (CVE-2026-114938 8.1, CVE-2026-114946 4.8) and one HotSpot runtime issue
  (CVE-2026-114943 6.5); two core-libraries issues (CVE-2026-114942 7.0,
  CVE-2026-114945 5.3); and one in `java.lang.management` (CVE-2026-114944
  5.9). Two further CVEs in the advisory, CVE-2026-114941 (HotSpot compiler)
  and CVE-2026-114947 (`javax.net.ssl`), do not affect Java 17. The advisory's
  OpenJFX issue (CVE-2026-86144) affects Java 21, 25 and 27 only, and no JavaFX
  is used here.
- **Trust store.** The 17.0.21.1 build still trusts one compromised eMudhra
  (emSign) root, `emSign Root CA - G1`: the 2026-11-17 advisory does not include
  CVE-2026-114820 and names no fix for JDK-8395690, so the interim action from
  openjdk.org/emudhra still applies. The new build's truststore had 118 entries,
  one of them that root; the procedure below deletes it and leaves 117, with a
  `cacerts.bak` beside the keystore. The old JDK's truststore was already
  cleaned on 2026-10-26, so for it the list prints nothing. When Microsoft
  releases a build whose notes name JDK-8395690, update to it and this step
  finds nothing to delete.
- **Keycloak.** Keycloak does not change. It stays on 26.8.2, needs no rebuild
  (`kc.bat build` bakes keycloak.conf, not the JVM), and its database is not
  touched.
- **Folder name.** The 17.0.21.1 archive extracts as `jdk-17.0.21.1+2` — the
  build number is +2, not +1 — so the rename finds the extracted folder by
  pattern instead of hard-coding the number.

## Test results

| Risk | Result on the test server |
|---|---|
| Keycloak does not start on the new JDK | Keycloak started cleanly in three stop-and-start cycles (forward, rollback, forward). OIDC discovery answered 200 within 15 seconds of `Start-Service Keycloak` each time, and the log showed no new ERROR lines. |
| Keycloak still runs on the old JDK | The running `java.exe` was in the new JDK folder after the forward update and in the old folder after the rollback, confirmed with the `Win32_Process` ExecutablePath check both times. |
| The new JDK changes TLS behaviour | A browser sign-in over HTTP/2 loaded the application with 118 resources, no failed requests and no console errors; a service-account sign-in through the proxy got a token and an authenticated 200. All three health URLs answered 200. |
| Removing the eMudhra root breaks Keycloak's TLS connections | Keycloak was healthy on the cleaned truststore (117 entries), OIDC discovery answered 200, and both sign-in paths worked. The test server has no LDAPS connection to test (see "Not verified"). |
| The service wrapper rejects the edited service file | No. `Set-Content -Encoding UTF8` adds a byte order mark, and the WinSW wrapper read the file without errors after the update and after the rollback. |
| The rename command fails because the build number is not +1 | It would have: 17.0.21.1 extracts as `jdk-17.0.21.1+2`. The procedure finds the folder with a `jdk-<version>+*` pattern, which was verified to rename the folder correctly. |
| STIG Manager, MySQL, Caddy or the Watcher are affected | None of them use Java. The Watcher resumed its 5-minute scans against API 1.6.19 after every restart, with no errors. |
| The update cannot be rolled back | The rollback was run, and the update was then applied again. The stack was healthy in both states, verified with the health checks, the service-account sign-in and a browser sign-in. |

## Before you start

- **Maintenance window.** Allow about 10 minutes.
- **One PowerShell window.** Run every command in one elevated PowerShell
  window, in order. Later steps use the `$ver` variable that step 2 sets.
- **LDAPS to Active Directory.** If Keycloak connects to Active Directory over
  LDAPS, confirm that your domain controllers' LDAPS certificates do not chain
  to an eMudhra (emSign) root. Certificates issued by your own enterprise CA
  are not affected. If one does chain to an eMudhra root, Keycloak will stop
  trusting it after this update; resolve that before you continue.
- **Backups.** No database backup is needed, because the procedure changes no
  database. It keeps a copy of each file it edits: `keycloak-svc.xml.bak` beside
  the Keycloak service file, and `cacerts.bak` beside the new JDK's truststore.
- **Folder names.** This procedure starts from the JDK in
  `C:\Program Files\Microsoft\jdk-17.0.21.0.2` and Keycloak in
  `C:\Services\keycloak-26.8.2`. If step 1 shows different folders on your
  server, use those names wherever this document names these folders.

## Procedure

### 1. Check the current state

Confirm which JDK Keycloak uses, and that the stack is healthy:

```powershell
$svc = [xml](Get-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Raw)
($svc.service.env | Where-Object { $_.name -eq 'JAVA_HOME' }).value
[System.Environment]::GetEnvironmentVariable('JAVA_HOME','Machine')
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/realms/stigman/.well-known/openid-configuration
```

Expected result: both JAVA_HOME values are
`C:\Program Files\Microsoft\jdk-17.0.21.0.2`, all five services are Running,
and each `curl.exe` command prints `200`. The value in the service file is the
one the Keycloak service actually uses.

### 2. Download the JDK and verify it

These are the links in the 17.0.21.1 section of Microsoft's OpenJDK download
page (https://learn.microsoft.com/java/openjdk/download). They redirect to
Microsoft's download servers, which is why `curl.exe` needs `-L`.

```powershell
$ver = '17.0.21.1'
$jdkZip = "https://aka.ms/download-jdk/microsoft-jdk-${ver}-windows-x64.zip"
curl.exe -sL -o "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip" $jdkZip
curl.exe -sL -o "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip.sha256sum.txt" "$jdkZip.sha256sum.txt"
$published = ((Get-Content "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip.sha256sum.txt") -split '\s+')[0]
$actual = (Get-FileHash "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip" -Algorithm SHA256).Hash
$published -eq $actual
```

Expected result: the last command prints `True`. The file is 187,256,687 bytes,
and its published SHA-256 hash is
`a07e270f86aec056d9c2acf981eb64a38e30814dacfadbc5f80f31c55d5a4427`. If the
result is `False`, delete both files and download them again.

### 3. Install the new JDK beside the old one

Use the ZIP file, not the MSI installer. The MSI removes the previous JDK, and
the rollback depends on it.

```powershell
Expand-Archive "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip" -DestinationPath 'C:\Program Files\Microsoft'
$newJdk = (Get-ChildItem 'C:\Program Files\Microsoft' -Directory | Where-Object Name -like "jdk-${ver}+*").Name
Rename-Item "C:\Program Files\Microsoft\$newJdk" "jdk-${ver}"
& "C:\Program Files\Microsoft\jdk-${ver}\bin\java.exe" -version
```

Expected result: the last command prints `openjdk version "17.0.21.1"`. The
archive extracts to `jdk-17.0.21.1+2`; the two commands before the last one
find that folder by pattern and rename it to `jdk-17.0.21.1`, removing the `+2`
from the path.

### 4. Remove the compromised eMudhra root from the new JDK

Back up the trust store, list the eMudhra entries, and delete the one entry the
new JDK contains. `changeit` is the standard default password of the JDK trust
store, not a site secret.

```powershell
Copy-Item "C:\Program Files\Microsoft\jdk-${ver}\lib\security\cacerts" "C:\Program Files\Microsoft\jdk-${ver}\lib\security\cacerts.bak"
& "C:\Program Files\Microsoft\jdk-${ver}\bin\keytool.exe" -list -cacerts -storepass changeit | Select-String emsign,emudhra,aaa_certificate_services
& "C:\Program Files\Microsoft\jdk-${ver}\bin\keytool.exe" -delete -cacerts -storepass changeit -alias 'cn=emsign_root_ca_-_g1,o=emudhra_technologies_limited,ou=emsign_pki,c=in'
```

Expected result: the list shows one entry, beginning
`cn=emsign_root_ca_-_g1` (the build has 118 truststore entries before the
delete, 117 after). If the list shows other entries, delete each of them with
the same `-delete` command and its name. If the list shows nothing, that build
already dropped the root and there is nothing to do.

### 5. Check the old JDK's truststore

A rollback returns Keycloak to the old JDK, so its truststore must be clean too.
A JDK set up by the 2026-10-26 procedure already is; an older JDK can still hold
eMudhra roots.

```powershell
& 'C:\Program Files\Microsoft\jdk-17.0.21.0.2\bin\keytool.exe' -list -cacerts -storepass changeit | Select-String emsign,emudhra,aaa_certificate_services
```

Expected result: on a server set up by the 2026-10-26 procedure the command
prints nothing. If it prints entries, back up that JDK's cacerts beside itself
and delete each entry with the same `-delete` command and its alias. A delete
that reports "alias does not exist" is harmless.

### 6. Point Keycloak at the new JDK

The JDK is named in two places: the Keycloak service file, which the service
uses, and the machine-wide JAVA_HOME variable, which command-line Keycloak tools
use. Back up the service file, then change both:

```powershell
Copy-Item C:\Services\keycloak-26.8.2\keycloak-svc.xml C:\Services\keycloak-26.8.2\keycloak-svc.xml.bak
$xml = Get-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Raw
$xml = $xml.Replace('jdk-17.0.21.0.2', 'jdk-17.0.21.1')
Set-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Value $xml -Encoding UTF8
[System.Environment]::SetEnvironmentVariable('JAVA_HOME', 'C:\Program Files\Microsoft\jdk-17.0.21.1', 'Machine')
```

Expected result: no output. To confirm the change, run the first three commands
of step 1 again. Both values should now be
`C:\Program Files\Microsoft\jdk-17.0.21.1`.

### 7. Restart the services

Stop the services that depend on Keycloak, then Keycloak, and start them again
in order:

```powershell
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
Stop-Service Keycloak
Start-Service Keycloak
$n = 0; do { Start-Sleep -Seconds 5; $n++; $code = curl.exe -s -o NUL -w "%{http_code}" http://localhost:8080/realms/stigman/.well-known/openid-configuration; $code } until ($code -eq '200' -or $n -ge 36)
Start-Service STIGManager
Start-Service STIGManagerWatcher
```

Expected result: stopping takes about 15–35 seconds, most of it for Keycloak,
which prints "Waiting for service ... to stop" warnings. This is normal. The
loop prints `000` while Keycloak starts and then `200`, which took about 15
seconds on the test server. It stops trying after three minutes. If it never
prints `200`, check the Keycloak log (see "Verify the update") and consider
rolling back.

## Verify the update

```powershell
Get-CimInstance Win32_Process -Filter "name='java.exe'" | Select-Object -ExpandProperty ExecutablePath
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/realms/stigman/.well-known/openid-configuration
Get-Content C:\Services\keycloak-26.8.2\keycloak-svc.out.log -Tail 15
& 'C:\Program Files\Microsoft\jdk-17.0.21.1\bin\keytool.exe' -list -cacerts -storepass changeit | Select-String emsign,emudhra,aaa_certificate_services
```

Expected result:

- The first command prints
  `C:\Program Files\Microsoft\jdk-17.0.21.1\bin\java.exe`. This is the check
  that shows which JDK Keycloak is running on. It needs an elevated window; in a
  window without administrator rights it prints nothing.
- All five services are Running, and each `curl.exe` command prints `200`.
- The last lines of the Keycloak log show a clean start and no new ERROR lines.
- The last `keytool.exe` command prints nothing.

Then sign in at https://YOUR_SERVER_IP/ in a browser and open a collection. This
tests the sign-in path that people use, which the commands above do not.

## Roll back

If Keycloak does not work correctly on the new JDK, point it back at the old
JDK:

```powershell
$xml = Get-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Raw
$xml = $xml.Replace('jdk-17.0.21.1', 'jdk-17.0.21.0.2')
Set-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Value $xml -Encoding UTF8
[System.Environment]::SetEnvironmentVariable('JAVA_HOME', 'C:\Program Files\Microsoft\jdk-17.0.21.0.2', 'Machine')
```

Then run the commands in step 7 and the checks in "Verify the update". Expected
result: the `java.exe` path is in `jdk-17.0.21.0.2`, and the stack is healthy.

These commands were run on the test server, and the update was then applied
again. The stack was healthy on the old JDK, verified with the health checks,
the service-account sign-in and a browser sign-in. Because step 5 left the old
JDK's truststore clean, a rollback does not restore the compromised
certificates. The rollback takes about a minute once the services are stopped.

## Not verified

- **LDAPS to Active Directory.** The test server has no LDAPS connection, so
  LDAPS was not tested on the cleaned truststore or the new JDK. The removed
  certificate is an eMudhra root. If your domain controllers' certificates do
  not chain to an eMudhra root (see "Before you start"), neither the removal
  nor the JDK change affects them.
- **A person's own account.** The browser sign-in was tested with the
  deployment's test account, not a person's own credentials.
- **JavaFX.** The advisory's OpenJFX fix affects Java 21, 25 and 27 only; no
  JavaFX runs here, and it was not tested.
