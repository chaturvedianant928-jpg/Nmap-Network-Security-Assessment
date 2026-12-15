# Risk Assessment

## 1. Overview

This document evaluates the security risks identified during the Nmap Network Security Assessment of the Metasploitable 2 virtual machine.

**Target IP:** `192.168.56.104`  
**Assessment Machine:** Kali Linux  
**Network:** Isolated VirtualBox Host-Only Network

The assessment focuses on exposed services, insecure configurations, anonymous access, and outdated software.

## 2. Risk Rating Method

Risks are classified qualitatively as:

- **High:** A configuration or exposure that could significantly affect confidentiality, integrity, or system security.
- **Medium:** A weakness that increases security risk and should be addressed.
- **Low:** A limited concern with comparatively lower potential impact.
- **Unverified:** A possible software vulnerability that requires further validation before assigning a confirmed risk level.

These ratings represent priorities within this lab assessment, not universal CVSS ratings.

## 3. Identified Risks

| Finding | Evidence | Lab Priority |
|---|---|---|
| Anonymous writable Samba shares | Nmap reported anonymous READ/WRITE access for `IPC$` and `tmp`. | High |
| Guest-accessible Samba configuration | `testparm` showed `guest ok = Yes` and `read only = No` for the `[tmp]` share. | High |
| Anonymous FTP access | Nmap's `ftp-anon` script reported that anonymous FTP login was allowed on port 21. | Medium |
| SMB signing disabled | Nmap's SMB enumeration reported that message signing was disabled. | Medium |
| Telnet and remote shell services | Legacy services were detected on ports 23, 512, 513 and 514. | Medium |
| Outdated software versions | Multiple older service versions were identified through service detection. | Medium |
| Potential software vulnerabilities | SearchSploit returned historical matches for some detected software versions. Applicability remains unverified. | Unverified |

## 4. Risk Analysis

### 4.1 Samba Share Permissions

The Samba enumeration identified anonymous READ/WRITE permissions for the `IPC$` and `tmp` shares.

The Samba configuration also showed guest access enabled and read-only access disabled for the `[tmp]` share.

**Potential Impact:** Unauthenticated users may gain access to shared resources beyond the intended access policy.

**Recommendation:**
- Disable guest access where it is not required.
- Restrict write permissions to authorized users.
- Review shared directory permissions.
- Enable appropriate SMB security settings.

### 4.2 Anonymous FTP Access

The FTP enumeration script reported that anonymous login was allowed on port 21.

**Potential Impact:** Anonymous users may access files made available through the FTP service.

**Recommendation:**
- Disable anonymous FTP access if it is unnecessary.
- Restrict access to authorized users.
- Prefer secure file-transfer protocols.
- Review FTP directory permissions.

### 4.3 SMB Signing Disabled

The SMB enumeration reported that message signing was disabled.

**Potential Impact:** This configuration can weaken protection against certain network-based attacks in environments where an attacker can intercept or influence SMB traffic.

**Recommendation:**
- Enable SMB message signing.
- Apply secure SMB configuration policies.
- Review client and server compatibility.

### 4.4 Legacy Remote Access Services

Telnet and remote shell services were detected during scanning.

**Potential Impact:** Legacy remote-access protocols may transmit information without modern transport protection.

**Recommendation:**
- Disable unnecessary Telnet and remote shell services.
- Use SSH for secure remote administration.
- Restrict remote access to trusted systems.

### 4.5 Outdated Software and Potential Vulnerabilities

Several services reported older software versions. SearchSploit returned historical vulnerability references for some of these versions.

However, a matching version or database entry does not prove that a vulnerability is exploitable on the target. Exact package versions, configuration requirements, and patch status must be verified.

**Recommendation:**
- Upgrade unsupported software.
- Apply vendor security patches.
- Verify vulnerabilities against authoritative advisories.
- Remove services that are not required.

## 5. Overall Assessment

The assessment identified multiple security weaknesses, particularly in Samba share permissions and anonymous access.

The most important remediation priorities are:

1. Restrict anonymous and guest access to Samba shares.
2. Review and restrict writable shared directories.
3. Disable unnecessary anonymous FTP access.
4. Enable SMB signing.
5. Replace or disable insecure legacy remote-access services.
6. Update outdated software and verify potential vulnerabilities.

## 6. Scope and Limitations

- The assessment was performed in an isolated VirtualBox Host-Only environment.
- Nmap was used for host discovery, port scanning, service detection, and enumeration.
- SearchSploit was used for preliminary vulnerability research.
- No exploit was executed.
- SearchSploit results were treated as research leads, not confirmed vulnerabilities.
- The assessment reflects the observations available during the lab exercise.

## 7. Conclusion

The assessment demonstrates how network scanning and service enumeration can identify exposed services and insecure configurations.

The findings highlight the importance of restricting anonymous access, securing network services, applying software updates, and following least-privilege principles.

This assessment provides a baseline for improving the security posture of the tested lab environment.
