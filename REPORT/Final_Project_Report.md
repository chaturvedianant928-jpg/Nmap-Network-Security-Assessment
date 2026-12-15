# Nmap Network Scanning, Service Enumeration & Vulnerability Assessment

## 1. Introduction

Network security assessment is an important process used to identify exposed services, open ports, outdated software, and insecure configurations in a computer network.

This project demonstrates the use of Nmap (Network Mapper) to perform network discovery, TCP port scanning, service version detection, and service enumeration.

The assessment was conducted in an isolated virtual lab using Kali Linux as the assessment machine and Metasploitable 2 as the intentionally vulnerable target.

The objective was to identify potential security weaknesses and document appropriate remediation measures.

## 2. Objectives

The main objectives of this project were:

- To understand network discovery and port scanning.
- To identify open TCP ports on a target machine.
- To detect running services and their software versions.
- To perform default service enumeration using Nmap scripts.
- To enumerate SMB network shares.
- To research potential vulnerabilities using SearchSploit.
- To assess identified security risks.
- To recommend suitable security improvements.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security assessment environment |
| Nmap | Network discovery and port scanning |
| SearchSploit | Preliminary vulnerability research |
| Metasploitable 2 | Intentionally vulnerable target machine |
| Oracle VirtualBox | Virtual lab environment |

## 4. Lab Environment

The project was conducted using two virtual machines.

**Assessment Machine:**
- Operating System: Kali Linux
- IP Address: `192.168.56.102`
- Role: Network scanning and security assessment

**Target Machine:**
- Operating System: Metasploitable 2
- IP Address: `192.168.56.104`
- Role: Intentionally vulnerable assessment target

**Network Configuration:**

Both machines were connected through a VirtualBox Host-Only Network.

The target machine was isolated from external networks to maintain a controlled testing environment.

## 5. Methodology

The assessment was performed in the following stages:

1. Lab environment preparation.
2. Network connectivity verification.
3. Host discovery.
4. TCP port scanning.
5. Service and version detection.
6. Detailed service enumeration.
7. SMB share enumeration.
8. Preliminary vulnerability research.
9. Risk assessment.
10. Remediation recommendations and documentation.

## 6. Network Discovery

Nmap host discovery was performed to determine whether the target machine was reachable.

**Target IP:** `192.168.56.104`

**Result:**
- Target host was detected as active.
- Network connectivity was successfully established.
- The target MAC address was identified as an Oracle VirtualBox virtual network adapter.

This confirmed that the assessment machine could communicate with the target.

## 7. TCP Port Scanning

A default Nmap TCP scan was performed against the target.

**Result:**
- Open TCP ports detected: 23
- Closed TCP ports detected: 977
- Total default TCP ports examined: 1000

### Identified Open Ports

| Port | Service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | RPCBind |
| 139 | NetBIOS |
| 445 | SMB |
| 512 | Remote Execution |
| 513 | Remote Login |
| 514 | Remote Shell |
| 1099 | RMI Registry |
| 1524 | Ingreslock |
| 2049 | NFS |
| 2121 | FTP |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 6000 | X11 |
| 6667 | IRC |
| 8009 | AJP |
| 8180 | HTTP / Tomcat |

The scan revealed several network services exposed on the target machine.

## 8. Service and Version Detection

Nmap service detection was used to identify the software running on the open ports.

Important observations included:

| Port | Detected Service / Version |
|---|---|
| 21 | vsftpd 2.3.4 |
| 22 | OpenSSH 4.7p1 |
| 23 | Linux Telnet |
| 25 | Postfix SMTP |
| 53 | ISC BIND 9.4.2 |
| 80 | Apache httpd 2.2.8 |
| 139/445 | Samba |
| 2121 | ProFTPD 1.3.1 |
| 3306 | MySQL 5.0.51a |
| 5432 | PostgreSQL 8.3.x |
| 5900 | VNC |
| 6667 | UnrealIRCd |
| 8009 | Apache JServ AJP 1.3 |
| 8180 | Apache Tomcat 5.5 |

Service version detection provided useful information for identifying potentially outdated software and planning further security research.

## 9. Detailed Service Enumeration

Nmap default scripts were used alongside service detection to collect additional information about the target.

Important observations included:

- FTP anonymous login was reported as allowed.
- SSH service information and host keys were identified.
- SMTP service information was collected.
- DNS service version information was identified.
- Samba version and configuration information were collected.
- MySQL and PostgreSQL service information was identified.
- VNC authentication information was reported.
- Additional information about RPC and NFS services was collected.

The detailed enumeration also reported SSLv2 support and an expired-range test certificate on certain services.

These observations helped identify potential areas requiring security improvement.

## 10. SMB Share Enumeration

An SMB share enumeration scan was performed against ports 139 and 445.

The scan identified the following shares:

| Share | Reported Anonymous Access |
|---|---|
| ADMIN$ | No anonymous access |
| IPC$ | READ/WRITE |
| opt | No anonymous access |
| print$ | No anonymous access |
| tmp | READ/WRITE |

Further Samba configuration inspection showed:

- Guest access enabled for the `[tmp]` share.
- Read-only access disabled for that share.
- The share path was `/tmp`.
- SMB message signing was reported as disabled.

These observations indicate potentially insecure share permissions and configuration.

The enumeration results report access permissions; actual file-writing operations were not performed.

## 11. Vulnerability Research Using SearchSploit

SearchSploit was used to research historical vulnerability references associated with detected software versions.

The following services were investigated:

- vsftpd 2.3.4
- Samba 3.0.20
- Apache httpd 2.2.8
- Apache Tomcat 5.5
- ProFTPD 1.3.1
- MySQL 5.0.51
- OpenSSH 4.7p1
- BIND 9.4.2
- PostgreSQL 8.3
- UnrealIRCd

SearchSploit returned several historical vulnerability references for some of these services.

However, a SearchSploit match does not automatically confirm that the target is vulnerable. Applicability depends on the exact software build, configuration, and other required conditions.

The research was limited to vulnerability identification and reference analysis. No exploits were executed.

## 12. Risk Assessment

The assessment identified several security concerns.

| Finding | Lab Priority |
|---|---|
| Anonymous writable Samba shares | High |
| Guest-accessible Samba configuration | High |
| Anonymous FTP access | Medium |
| SMB signing disabled | Medium |
| Legacy Telnet and remote shell services | Medium |
| Outdated software versions | Medium |
| Unverified software vulnerability matches | Unverified |

### Major Risks

**Samba Configuration:**

Anonymous READ/WRITE access was reported for the `IPC$` and `tmp` shares. Guest access and writable configuration were also observed.

**FTP Configuration:**

Anonymous FTP login was reported as allowed, potentially exposing files made available through the service.

**Legacy Services:**

Telnet and remote shell services were detected. These older protocols may provide weaker security than modern alternatives.

**Outdated Software:**

Several older software versions were identified, requiring patch and configuration review.

Detailed findings are documented separately in `Findings/Risk_Assessment.md`.

## 13. Remediation Recommendations

The following security improvements are recommended:

1. Disable unnecessary anonymous FTP access.
2. Restrict guest access to Samba shares.
3. Remove unnecessary write permissions from shared directories.
4. Enable SMB message signing.
5. Disable unnecessary Telnet and remote shell services.
6. Replace insecure legacy protocols with secure alternatives.
7. Update outdated software packages.
8. Apply relevant vendor security patches.
9. Restrict access to exposed network services.
10. Regularly perform network security assessments.

## 14. Limitations

- The assessment was performed in an isolated virtual lab.
- The results represent observations from the configured lab environment.
- Service version detection alone cannot prove vulnerability.
- SearchSploit results were treated as preliminary research references.
- Some vulnerability configuration requirements were not independently verified.
- No exploit execution or destructive testing was performed.

## 15. Conclusion

This project demonstrated the practical use of Nmap for network discovery, TCP port scanning, service version detection, and service enumeration.

The assessment identified 23 open TCP ports and several services running on the Metasploitable 2 target machine.

Further enumeration identified anonymous FTP access, potentially insecure Samba share permissions, and disabled SMB signing.

SearchSploit was used to research historical vulnerability references, while risk assessment helped prioritize security improvements.

Overall, the project provided practical experience in network reconnaissance, service identification, vulnerability research, risk assessment, and security documentation.

## 16. References

- Nmap Official Documentation: https://nmap.org/book/man.html
- Nmap Scripting Engine: https://nmap.org/book/nse.html
- Kali Linux Official Website: https://www.kali.org/
- Exploit Database: https://www.exploit-db.com/
- SearchSploit Documentation: https://www.exploit-db.com/searchsploit

## 17. Project Evidence

The following evidence is maintained separately:

- Screenshots of lab configuration.
- Host discovery and TCP port scan screenshots.
- Service version detection screenshots.
- Detailed enumeration screenshots.
- SMB share enumeration screenshots.
- SearchSploit research screenshots.
- Saved Nmap output files in `.nmap`, `.xml`, and `.gnmap` formats.
- Separate vulnerability and risk assessment documents.
