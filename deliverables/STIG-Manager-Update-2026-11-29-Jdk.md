# Update: Microsoft OpenJDK 17.0.21.0.2 or 17.0.21.1 to the 17.0.21.1-1 security re-spin

Tested on a test server on 2026-11-29, including rollback to both earlier builds and re-application of the re-spin.

## Summary

Apply this update at the next maintenance window. Microsoft re-issued its
November 2026 Critical Patch Update package on 2026-11-27 to address a security
vulnerability in the packaged `cacerts` truststore. The OpenJDK product version
remains 17.0.21.1 and Microsoft states that there are no Java source-code
changes, but the corrected package has a new Microsoft build ID and an updated
truststore. Keycloak, STIG Manager and the Watcher are restarted once; allow
about 10 minutes, during which users cannot sign in. MySQL and Caddy are not
touched.

This record supersedes the JDK update record dated 2026-11-18. A server still
on 17.0.21.0.2 can move directly to this package and also receives the eight
Java 17 security fixes from the OpenJDK advisory dated 2026-11-17. If Keycloak
connects to Active Directory over LDAPS, complete the certificate-chain check
in "Before you start" first.

## What changes

- **Corrected truststore.** The re-spin applies the eMudhra follow-up fix and
  updates the packaged root store using Mozilla Network Security Services
  3.134. The new truststore contains 109 entries. The original 17.0.21.1
  package contained 118, and the test server's manually cleaned installation
  contained 117. The re-spin removes these nine public roots:
  - emSign Root CA – G1 (eMudhra);
  - Autoridad de Certificacion Firmaprofesional CIF A62634068;
  - Buypass Class 2 Root CA and Buypass Class 3 Root CA;
  - Certigna Root CA;
  - DigiCert Trusted Root G4;
  - Izenpe.com; and
  - QuoVadis Root CA 1 G3 and QuoVadis Root CA 3 G3.

  No replacement entries were added. These are public certification authority
  roots, not an enterprise certification authority used to issue normal
  Active Directory LDAPS certificates. An enterprise or public service whose
  certificate chain depends on a removed root must be corrected before the
  update.
- **No Java product-version or source-code change.** The new runtime still
  prints `openjdk version "17.0.21.1"` and identifies the same source commit,
  `99bd36684118`. The Microsoft build ID changes from `Microsoft-16059596` on
  the original 17.0.21.1 build, or `Microsoft-15779939` on 17.0.21.0.2, to
  `Microsoft-16142590`. The build ID, not the product-version string, proves
  that the re-spin is installed.
- **Separate installation folder.** The download page names the package
  17.0.21.1-1, but its archive still extracts as `jdk-17.0.21.1+2`, exactly as
  the original package did. This procedure installs it as
  `C:\Program Files\Microsoft\jdk-17.0.21.1-1`, leaving the earlier JDK folder
  untouched for rollback.
- **Keycloak and the other components do not change.** Keycloak stays on
  26.8.2, needs no rebuild and makes no database change. STIG Manager,
  Watcher, Caddy and MySQL keep their existing versions.
- **Download identity.** The Windows x64 archive used below is 187,838,519
  bytes and has SHA-256 hash
  `364901796b376c427b4a0ff1caebc7ed37c0b055d6a1846b2e2258fc3b166683`.
  The original 17.0.21.1 archive has a different size and hash; do not use it.

## Test results

| Risk | Result on the test server |
|---|---|
| The original and re-spin archives cannot be installed side by side because they have the same product version and internal folder name | Both extracted as `jdk-17.0.21.1+2`. Renaming the re-spin to `jdk-17.0.21.1-1` preserved the original `jdk-17.0.21.1` folder and its manually cleaned truststore. |
| The download is not the corrected package | The archive matched Microsoft's published SHA-256 digest. Its `java.exe` reported `Microsoft-16142590`, the Windows x64 build ID in Microsoft's re-spin verification table. |
| Keycloak does not start on the re-spin | Keycloak started successfully in every forward, rollback and re-application cycle. OIDC discovery answered 200 within 15 seconds after each start, and the post-start log contained no new ERROR lines. |
| The service or command-line tools still use the old runtime | The running `java.exe` path and both JAVA_HOME values changed together. The running executable reported `Microsoft-16142590` on the re-spin, `Microsoft-16059596` after rollback to the original 17.0.21.1 build, and `Microsoft-15779939` after rollback to 17.0.21.0.2. |
| The truststore update removes the intended certificates | `keytool.exe` reported 109 entries in the re-spin and no eMudhra, emSign or Comodo AAA Certificate Services entry. Comparison with the original package found exactly the nine removals listed above and no additions. |
| Ordinary outbound Java TLS stops working | A small Java HTTPS client running on the re-spin connected to Microsoft Learn and GitHub. Both completed TLS handshakes and returned HTTP 200. |
| Sign-in or the application stops working | All health URLs answered 200, the Watcher service account obtained a token and made an authenticated API call, and browser sign-in over HTTP/2 loaded 118 resources with no failed requests or console errors or warnings. The Watcher resumed its five-minute scans after each restart. |
| The update cannot be undone | Rollback to the original 17.0.21.1 build passed health, service-account sign-in and browser sign-in. A separate rollback to 17.0.21.0.2 passed health and service-account sign-in. The re-spin was then re-applied successfully in both cases. |
| STIG Manager, MySQL, Caddy or the Watcher requires a separate update | None did. Only the two JAVA_HOME references changed. The other components kept their versions, and MySQL and Caddy continued running throughout the procedure. |

## Before you start

- **Maintenance window.** Allow about 10 minutes. Users cannot sign in while
  Keycloak and STIG Manager are stopped.
- **One PowerShell window.** Run every command in one elevated Windows
  PowerShell window, in order. Later commands use variables set in step 1.
- **LDAPS and other outbound TLS.** If Keycloak connects to Active Directory
  over LDAPS, confirm that the domain controller certificate does not chain to
  any of the nine removed roots listed above. Certificates issued by an
  enterprise certification authority are not affected. Apply the same check to
  any other outbound Java TLS integration you have added.
- **Backups.** No database backup is needed because this procedure changes no
  database. It keeps the earlier JDK folder, saves the original Keycloak
  service file as `keycloak-svc.xml.bak`, and preserves any existing truststore
  backup. Use the ZIP package and the tested side-by-side procedure below;
  do not substitute an MSI upgrade.
- **Starting versions.** The complete download, installation, rollback and
  re-application were tested from the original 17.0.21.1 build. The direct
  transition between 17.0.21.0.2 and the re-spin was also tested. Other
  starting versions are not covered by this record.

## Procedure

### 1. Check the current state and set the folder variables

The Keycloak service file is the source of truth for the runtime the service
uses. Read it before changing either JAVA_HOME value:

```powershell
$svc = [xml](Get-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Raw)
$oldHome = ($svc.service.env | Where-Object { $_.name -eq 'JAVA_HOME' }).value
$oldJdk = Split-Path $oldHome -Leaf
$ver = '17.0.21.1-1'
$product = '17.0.21.1'
$newJdk = "jdk-$ver"
$oldHome
[System.Environment]::GetEnvironmentVariable('JAVA_HOME','Machine')
& "$oldHome\bin\java.exe" -version
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/realms/stigman/.well-known/openid-configuration
```

Expected result: `$oldHome` is
`C:\Program Files\Microsoft\jdk-17.0.21.1` or
`C:\Program Files\Microsoft\jdk-17.0.21.0.2`; all five services are Running;
and each `curl.exe` command prints `200`. If the Java output already reports
`Microsoft-16142590`, the corrected package is installed and no further action
is needed.

### 2. Download the re-spin and verify it

These are the Windows x64 links in the 17.0.21.1-1 section of Microsoft's
OpenJDK download page (https://learn.microsoft.com/java/openjdk/download).
The local filename retains `-1` so that it cannot be confused with the original
package:

```powershell
$jdkZip = "https://aka.ms/download-jdk/microsoft-jdk-${ver}-windows-x64.zip"
curl.exe -sL -o "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip" $jdkZip
curl.exe -sL -o "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip.sha256sum.txt" "$jdkZip.sha256sum.txt"
$published = ((Get-Content "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip.sha256sum.txt") -split '\s+')[0]
$actual = (Get-FileHash "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip" -Algorithm SHA256).Hash
$published -eq $actual
```

Expected result: the last command prints `True`. The archive is 187,838,519
bytes, and `$actual` is
`364901796B376C427B4A0FF1CAEBC7ED37C0B055D6A1846B2E2258FC3B166683`.
If the comparison prints `False`, delete both downloaded files and download
them again. Do not extract an archive that fails this check.

### 3. Install the re-spin beside the earlier JDK

```powershell
Expand-Archive "C:\Installers\microsoft-jdk-${ver}-windows-x64.zip" -DestinationPath 'C:\Program Files\Microsoft'
$extracted = Get-ChildItem 'C:\Program Files\Microsoft' -Directory | Where-Object Name -like "jdk-${product}+*" | Sort-Object LastWriteTime -Descending | Select-Object -First 1
$extracted.FullName
Rename-Item $extracted.FullName $newJdk
& "C:\Program Files\Microsoft\$newJdk\bin\java.exe" -version
& "C:\Program Files\Microsoft\$newJdk\bin\keytool.exe" -list -cacerts -storepass changeit | Select-String 'keystore contains|emsign|emudhra|aaa_certificate_services'
```

Expected result: `$extracted.FullName` ends in `jdk-17.0.21.1+2`. Java reports
product version 17.0.21.1 and runtime build `Microsoft-16142590`. The last
command prints only `Your keystore contains 109 entries`; it must not print an
eMudhra, emSign or Comodo AAA Certificate Services entry. `changeit` is the
JDK truststore's documented default password, not a site secret.

### 4. Confirm that the rollback JDK does not restore compromised roots

The earlier JDK stays available for rollback, so its active truststore must
also be clean:

```powershell
& "$oldHome\bin\keytool.exe" -list -cacerts -storepass changeit | Select-String 'keystore contains|emsign|emudhra|aaa_certificate_services'
```

Expected result on a server prepared by the earlier procedures: the command
prints only `Your keystore contains 117 entries`. If it also lists the emSign
G1 entry, back up that truststore and remove the entry before continuing:

```powershell
if (-not (Test-Path "$oldHome\lib\security\cacerts.bak")) { Copy-Item "$oldHome\lib\security\cacerts" "$oldHome\lib\security\cacerts.bak" }
& "$oldHome\bin\keytool.exe" -delete -cacerts -storepass changeit -alias 'cn=emsign_root_ca_-_g1,o=emudhra_technologies_limited,ou=emsign_pki,c=in'
& "$oldHome\bin\keytool.exe" -list -cacerts -storepass changeit | Select-String 'keystore contains|emsign|emudhra|aaa_certificate_services'
```

The final command must print no matching root. If it lists a different affected
entry, stop and resolve that entry before using the JDK as a rollback. The
supported earlier builds on the test server required no deletion during this
update.

### 5. Point Keycloak and command-line tools at the re-spin

Back up the service file, then change the runtime folder in both places:

```powershell
Copy-Item C:\Services\keycloak-26.8.2\keycloak-svc.xml C:\Services\keycloak-26.8.2\keycloak-svc.xml.bak
$xml = Get-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Raw
$xml = $xml.Replace($oldJdk, $newJdk)
Set-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Value $xml -Encoding UTF8
[System.Environment]::SetEnvironmentVariable('JAVA_HOME', "C:\Program Files\Microsoft\$newJdk", 'Machine')
$svc = [xml](Get-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Raw)
($svc.service.env | Where-Object { $_.name -eq 'JAVA_HOME' }).value
[System.Environment]::GetEnvironmentVariable('JAVA_HOME','Machine')
```

Expected result: both final commands print
`C:\Program Files\Microsoft\jdk-17.0.21.1-1`. The backup beside the service
file retains the earlier value.

### 6. Restart the services

Stop the components that depend on Keycloak, then Keycloak. Start them again in
dependency order:

```powershell
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
Stop-Service Keycloak
Start-Service Keycloak
$n = 0; do { Start-Sleep -Seconds 5; $n++; $code = curl.exe -s -o NUL -w "%{http_code}" http://localhost:8080/realms/stigman/.well-known/openid-configuration; $code } until ($code -eq '200' -or $n -ge 36)
Start-Service STIGManager
Start-Service STIGManagerWatcher
```

Expected result: PowerShell can print "Waiting for service ... to stop"
several times for Keycloak; this is normal. The polling loop prints `000` while
Keycloak starts and then `200`, which took 10 to 15 seconds on the test server.
It stops after three minutes. If it never prints `200`, inspect the Keycloak
log and use the rollback below.

## Verify the update

```powershell
Get-CimInstance Win32_Process -Filter "name='java.exe'" | Select-Object -ExpandProperty ExecutablePath
& "C:\Program Files\Microsoft\$newJdk\bin\java.exe" -version
Get-Service MySQL84, Keycloak, STIGManager, Caddy, STIGManagerWatcher | Format-Table Name, Status
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/api/op/configuration
curl.exe -sk -o NUL -w "%{http_code}" https://localhost/realms/stigman/.well-known/openid-configuration
Get-Content C:\Services\keycloak-26.8.2\keycloak-svc.out.log -Tail 15
& "C:\Program Files\Microsoft\$newJdk\bin\keytool.exe" -list -cacerts -storepass changeit | Select-String 'keystore contains|emsign|emudhra|aaa_certificate_services'
```

Expected result:

- The running executable is
  `C:\Program Files\Microsoft\jdk-17.0.21.1-1\bin\java.exe`, and Java reports
  `Microsoft-16142590`.
- All five services are Running, and each `curl.exe` command prints `200`.
- The Keycloak log shows a clean start with no new ERROR lines.
- The truststore command prints only `Your keystore contains 109 entries`.

Then sign in at https://YOUR_SERVER_IP/ in a browser and open a collection.
This checks the sign-in path that people use; it does not test Active Directory
LDAPS or another outbound Java TLS integration.

## Roll back

If Keycloak does not work correctly on the re-spin, point both JAVA_HOME values
back to the earlier folder captured in step 1:

```powershell
$xml = Get-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Raw
$xml = $xml.Replace($newJdk, $oldJdk)
Set-Content C:\Services\keycloak-26.8.2\keycloak-svc.xml -Value $xml -Encoding UTF8
[System.Environment]::SetEnvironmentVariable('JAVA_HOME', "C:\Program Files\Microsoft\$oldJdk", 'Machine')
Stop-Service STIGManagerWatcher
Stop-Service STIGManager
Stop-Service Keycloak
Start-Service Keycloak
$n = 0; do { Start-Sleep -Seconds 5; $n++; $code = curl.exe -s -o NUL -w "%{http_code}" http://localhost:8080/realms/stigman/.well-known/openid-configuration; $code } until ($code -eq '200' -or $n -ge 36)
Start-Service STIGManager
Start-Service STIGManagerWatcher
Get-CimInstance Win32_Process -Filter "name='java.exe'" | Select-Object -ExpandProperty ExecutablePath
& "$oldHome\bin\java.exe" -version
```

Expected result: the running executable is in `$oldHome`, and Java reports
`Microsoft-16059596` on the original 17.0.21.1 build or `Microsoft-15779939` on
17.0.21.0.2. Repeat the health and sign-in checks in "Verify the update",
substituting `$oldHome` for the new JDK path.

Rollback to both supported earlier builds was run on the test server. The
original-build rollback passed health, service-account sign-in and browser
sign-in; the 17.0.21.0.2 rollback passed health and service-account sign-in.
The re-spin was then re-applied and verified. To reapply it after a rollback,
repeat steps 5 and 6 and the verification checks.

## Not verified

- **Active Directory LDAPS.** The test server has no LDAPS connection. An
  administrator with LDAPS federation must check the domain controller chain
  and test directory sign-in during the maintenance window.
- **A service using a removed public root.** No configured service on the test
  server depends on any of the nine removed roots. General outbound Java HTTPS
  was verified against Microsoft Learn and GitHub, but every possible public
  certificate chain could not be tested.
- **A person's own account.** Browser sign-in used the deployment's test
  account, not a person's own credentials.
