# Security Assessment: Metasploitable 2

Recon · Scanning · Vulnerability Analysis

**Narresh Tamilselvan** · Batch 04 · Submitted 25.12.2026 · Trainer: Bhanu Prakash

[PDF version](report/Security_Assessment_Report.pdf) · [Raw tool outputs](outputs/) · [Screenshots](screenshots/)

## 1. Executive summary

I assessed an old Linux server (Metasploitable 2) in an isolated lab. The full port scan found 30 open TCP ports, several running very old software. The most serious problem is a backdoor in the file transfer (FTP) service: a safe test showed it gives full administrator (root) control. The server also shares its entire file system with any machine that asks, and runs a chat server version linked to a known backdoor. This server should stay off real networks until these three are fixed.

## 2. Scope and rules

| Item | Detail |
|---|---|
| Target | 192.168.56.102 (Metasploitable 2) |
| Assessment machine | Kali Linux, 192.168.56.104 (host-only), 10.0.3.15 (NAT, for internet) |
| Lab network | VirtualBox host-only, 192.168.56.0/24 |
| External domain | nmap.org: public records and search only, no port or vulnerability scans (ping used once to test internet access) |

Not done: no exploitation for access, no password guessing, no testing of other systems. One exception is allowed by the project guide: the Nmap vsftpd check runs the harmless command "id" on the lab target to prove the flaw.

## 3. Method and tools

| Phase | What was done | Tools |
|---|---|---|
| Passive recon | Domain, DNS and search engine records | whois, dig, nslookup, Google |
| Scanning | Live hosts, open ports, versions, OS | ping, nmap 7.99 |
| Analysis | Checked versions and configuration for weaknesses | Nmap scripts, whatweb, Nikto 2.6.1, showmount, netcat, public CVE records |

![S1: Lab addresses on the Kali machine](<img width="1919" height="1079" alt="S1 png" src="https://github.com/user-attachments/assets/1a16aa1b-c2ca-4269-a971-f6ae00ffbc4a" />
)
*S1: Lab addresses on the Kali machine*

## 4. Passive reconnaissance (nmap.org)

| Fact found | How an attacker could misuse it |
|---|---|
| Registrar is Dynadot Inc; created 18 Jan 1999, registry expiry 18 Jan 2032 | Send fake registrar or renewal emails to the owners |
| Name servers are ns1 to ns5.linode.com; DNSSEC is unsigned | Target the DNS provider account; unsigned DNS answers are easier to spoof |
| Mail is handled by Google servers (ASPMX.L.GOOGLE.COM and alternates) | Craft phishing that imitates Google sign-in pages |
| SPF record lists the server IPs 50.116.1.184 and 2600:3c01::..., and ends in "\~all" (soft fail) | Learn which hosts send mail; spoofed mail may be marked rather than rejected |
| Public PDF slides on the site name the author, Gordon "Fyodor" Lyon | Use the name in impersonation or targeted phishing |

Certificate transparency (crt.sh) subdomain search: not recorded in this assessment.

![S2: DNS records and nslookup](<img width="1919" height="1079" alt="S2 png" src="https://github.com/user-attachments/assets/80b43293-8935-4154-b2a4-eb44c9f6a11d" />
)
*S2: DNS records and nslookup*

![S2_search: Search: site:nmap.org filetype:pdf](<img width="1919" height="1079" alt="S2_search png" src="https://github.com/user-attachments/assets/0cbe7f56-fda7-41e1-ac3c-458745e540ac" />
)
*S2_search: Search: site:nmap.org filetype:pdf*

## 5. Scanning results

Host discovery found four addresses: .100 (likely the VirtualBox DHCP server), .101 (likely the host adapter), .102 (target) and .104 (Kali). The quick scan of 1,000 common ports found 23 open ports. The full scan found 30, adding 3632, 6697, 8787, 33538, 35947, 56333 and 58370. A quick scan alone would have missed these.

| Port | Service | Version / note |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4, anonymous login allowed |
| 22 | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 80 | HTTP | Apache 2.2.8, PHP 5.2.4, WebDAV |
| 139, 445 | SMB | Samba 3.0.20-Debian |
| 2049 | NFS | versions 2-4 |
| 3306 | MySQL | 5.0.51a-3ubuntu5 |
| 6667 | IRC | UnrealIRCd 3.2.8.1 |
| 53, 111, 512-514, 1099, 1524, 2121, 3632, 5432, 5900, 6000, 6697, 8009, 8180, 8787 | Others | Open; versions and weaknesses not assessed |
| 33538, 35947, 56333, 58370 | Unknown | High ports, not identified |

Operating system: Linux 2.6.x (Nmap guess 2.6.9 to 2.6.33; Nmap warned the OS result may be unreliable).

![S3: Quick port scan](<img width="1919" height="1079" alt="S3 png" src="https://github.com/user-attachments/assets/fca54ec4-266e-445d-afea-5d2f0384ddab" />
)
*S3: Quick port scan*

![S4: Default scripts and service versions](<img width="1919" height="1079" alt="S4 png" src="https://github.com/user-attachments/assets/2e9b2f85-23f0-4e30-a366-7296130d1b64" />
)
*S4: Default scripts and service versions*

## 6. Findings

### F1. Backdoor in FTP server (vsftpd 2.3.4) - Critical

| Field | Detail |
|---|---|
| Affected | 21/tcp |
| CVE / CVSS | CVE-2011-2523, 9.8 Critical (CVSS v3.1) |
| Evidence | S5, ftp_vuln.txt: state VULNERABLE, "id" returned uid=0(root). Anonymous login also allowed (ftp_anon.txt). |
| Impact | An attacker can take full root control without a password. |
| Fix | Remove this build, use a supported FTP server or SFTP, disable anonymous login, firewall port 21. |

![S5: FTP anonymous login and backdoor check](<img width="1919" height="1079" alt="S5 png" src="https://github.com/user-attachments/assets/eefd54ba-756d-4aa0-a93a-a68af56dff64" />
)
*S5: FTP anonymous login and backdoor check*

### F2. Whole file system shared over NFS - High

| Field | Detail |
|---|---|
| Affected | 2049/tcp |
| CVE / CVSS | No CVE (misconfiguration). Self-rated High. |
| Evidence | S8, nfs.txt: export "/ *" (root directory, any client) |
| Impact | Any machine on the network may mount the system and read files; changes may be possible depending on export options (not tested). |
| Fix | Export only required folders, name allowed clients, use read-only where possible, keep root_squash on. |

### F3. UnrealIRCd 3.2.8.1 (possible trojaned release) - High

| Field | Detail |
|---|---|
| Affected | 6667/tcp |
| CVE / CVSS | CVE-2010-2075, 7.5 High (CVSS v2) |
| Evidence | S9, irc_version.txt: server reports Unreal3.2.8.1. Backdoor not tested. |
| Impact | If this copy is the trojaned download, a remote attacker can run commands. |
| Fix | Remove the service, or install a supported release from a verified source. |

![S9_irc: Version reported by the IRC server](<img width="1920" height="1080" alt="Irc_version tpng" src="https://github.com/user-attachments/assets/6cc3dba5-550c-4d9d-8cc8-197f253e46e4" />
)
*S9_irc: Version reported by the IRC server*

### F4. Samba username map script flaw - Medium score

| Field | Detail |
|---|---|
| Affected | 139 and 445/tcp |
| CVE / CVSS | CVE-2007-2447, 6.0 Medium (CVSS v2) |
| Evidence | S7, smb_os.txt: Samba 3.0.20-Debian. Matched by version; not exploited. |
| Impact | Remote command execution where the "username map script" option is in use. SMB message signing is also disabled (scripts.txt). |
| Fix | Upgrade Samba, remove that option, enable signing, restrict SMB to trusted hosts. |

False negative: the smb-vuln* scripts did not report CVE-2007-2447 (one script also failed to run). No alert does not mean safe, so versions must be researched by hand.

![S7_samba: Samba version and smb-vuln scripts](<img width="1919" height="1079" alt="Samba png" src="https://github.com/user-attachments/assets/ccfe904a-4290-40ce-bd16-73a6f71051ba" />
)
*S7_samba: Samba version and smb-vuln scripts*

### F5. Unencrypted remote login (Telnet) - High

| Field | Detail |
|---|---|
| Affected | 23/tcp |
| CVE / CVSS | No CVE (insecure protocol). Self-rated High. |
| Evidence | S8, telnet.txt |
| Impact | Passwords and commands can be read by anyone able to capture the traffic. |
| Fix | Disable Telnet; use a supported SSH version with key login. |

![S8_challenge: Telnet, NFS and IRC checks](<img width="1920" height="1080" alt="S7 png" src="https://github.com/user-attachments/assets/03fe3669-d64e-4735-8047-cbb9c8e02a3a" />
)
*S8_challenge: Telnet, NFS and IRC checks*

### F6. phpinfo() page is public - Medium

| Field | Detail |
|---|---|
| Affected | 80/tcp, /phpinfo.php |
| CVE / CVSS | No CVE. Self-rated Medium (information disclosure). |
| Evidence | S6b, nikto.txt |
| Impact | Reveals PHP, system and path details that help an attacker plan. |
| Fix | Delete the file or restrict access. |

### F7. HTTP TRACE method enabled - Low

| Field | Detail |
|---|---|
| Affected | 80/tcp |
| CVE / CVSS | No CVE assigned here. Self-rated Low. |
| Evidence | S6, nikto.txt |
| Impact | Can assist Cross-Site Tracing attacks in some conditions. |
| Fix | Set TraceEnable Off in Apache. |

Other web observations: Apache 2.2.8 and PHP 5.2.4 are outdated; directory listing on /doc/, /test/ and /icons/; phpMyAdmin files are reachable. The Nikto scan stopped at its 180-second limit, so the web results may be incomplete.

![S6: whatweb and Nikto results](<img width="1920" height="1080" alt="S6 1 png" src="https://github.com/user-attachments/assets/a6210e82-fd12-467d-93d0-dc6174e77a64" />
)
*S6: whatweb and Nikto results*

![S6b: Nikto results, continued](<img width="1920" height="1080" alt="S6 2 png" src="https://github.com/user-attachments/assets/ef57b7ba-9589-40bf-9879-f041d2abdbee" />
)
*S6b: Nikto results, continued*

## 7. Priority list

| Order | Finding | Fix within | Why |
|---|---|---|---|
| 1 | F1 FTP backdoor | Immediately | Proven root access |
| 2 | F2 NFS export | Immediately | Direct file access, confirmed setting, simple fix |
| 3 | F3 UnrealIRCd | Immediately | Known backdoor release; raised because of possible impact |
| 4 | F4 Samba | Few days | Known command execution flaw, depends on configuration |
| 5 | F5 Telnet | Few days | Credentials exposed |
| 6 | F6 phpinfo | Few weeks | Helps attackers |
| 7 | F7 TRACE | Next cycle | Limited risk |

Also recommended: investigate the unassessed ports, especially 1524, 512-514 and 3632, and close anything not needed.

## 8. Conclusion

I learned to build an isolated lab, collect public information, scan a target and link service versions to known weaknesses. Two lessons stood out: a full port scan finds services a quick scan misses, and a silent scanner does not prove a service is safe.

Problem solved: the NAT adapter (eth1) first had no IP address. Connecting it moved the existing network profile off the lab adapter, so eth0 lost its address. I fixed this by creating a separate connection profile for each adapter with nmcli.

## Legal

Performed only on my own lab machine. For nmap.org, only public records, search results and a connectivity ping were used. Testing systems without written permission can be an offence, including under India's IT Act, 2000.
