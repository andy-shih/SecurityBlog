---
title: "CISO Daily Digest: Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls (20261217)"
description: "Cisco, Fortinet, and Drupal have disclosed actively exploited critical flaws in firewall, web application firewall, and content management products, with CISA adding the Cisco and Fortinet vulnerabilities to its Known Exploited Vulnerabilities catalog; patches are available but do not remove already implanted backdoors or undetected intrusions."
pubDate: 2026-12-17
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls

Cisco disclosed CVE-2026-131524, a CVSS 10.0 flaw in Secure Firewall ASA and FTD software that allows an unauthenticated remote attacker to run code as root or crash the device when remote-access VPN is enabled. Cisco learned of active exploitation in November, though it did not identify the attacker, the number of affected organizations, or what the attacks achieved. CISA added the flaw to its Known Exploited Vulnerabilities catalog with a federal patch deadline of Saturday.

The vulnerability sits in the VPN web server and affects 133 ASA releases and 60 FTD releases, with affected devices including those running SSL VPN or IKEv2 remote-access VPN with client services enabled. Cisco said fixes existed since September 16 in scheduled hardening releases, but those releases did not cover four additional VPN flaws disclosed yesterday, so devices patched in September may still need newer updates. Release trains marked migrate must move to a fixed build, and no workaround exists for any of the five flaws.

Four companion flaws affect only SSL VPN deployments where tunnel groups authenticate users interactively, such as through LDAP, RADIUS, or local databases; deployments using certificate authentication with SCEP enrollment disabled are not affected by those four. The most serious companion flaw, CVE-2026-131525, is an authentication bypass rated 7.4. Cisco is not aware of public announcements or malicious use of the four non-exploited flaws, and Secure FMC, Secure Access, and cloud-delivered firewall products are not affected.

### 📌CISO Impact

- **Patch exposed VPN firewalls and verify companion fixes —** Prioritize updating Cisco ASA and FTD devices with remote-access VPN enabled to the listed fixed releases or hot fixes, and check whether September-patched systems still require newer updates for the four additional VPN flaws disclosed alongside CVE-2026-131524.
- **Hunt for persisted FortiWeb backdoors after patching —** Apply FortiWeb updates for CVE-2026-142383, then audit administrator accounts, device configurations, and stored secrets because patching closes the flaw but does not remove backdoor accounts already planted.
- **Update Drupal JSON:API modules and assess dependencies —** Install the fixed Drupal core releases or the Drupal 10 one-off patch, uninstall JSON:API only after confirming dependent front ends can tolerate it, and recognize that Drupal Steward does not cover all exploit vectors.

**Reference:** [Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls](<https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html>)

---

## Active Threats This Week

📌 **Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching**

Attackers are actively exploiting CVE-2026-142383, a CVSS 9.8 path-traversal flaw in FortiWeb's GUI that lets remote unauthenticated attackers bypass authentication and execute requests as administrators. Lava Security first detected exploitation against honeypots on December 15, 2026; one day later an intruder used a planted backdoor account to steal the device configuration, recover stored passwords, and access an internal application behind the WAF.

**Reference:** [Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching](<https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html>) 

---

📌 **Drupal Warns of Actively Exploited Critical JSON:API Flaw That Can Expose Restricted Data**

Drupal disclosed CVE-2026-154269, a critical information-disclosure flaw in the core JSON:API module caused by insufficient access checks, which can be exploited without authentication. Fixed versions were released for Drupal 12.0.1, 11.5.1, 11.4.15, and a one-off Drupal 10.6.24 patch, while unsupported Drupal 8, 9, and 11.3.x and earlier branches receive no fix.

**Reference:** [Drupal Warns of Actively Exploited Critical JSON:API Flaw That Can Expose Restricted Data](<https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html>) 

---

📌 **Cisco Secure Firewall ASA and FTD Heap Buffer Overflow Vulnerability (CVE-2026-131524)**

JPCERT/CC warned of a heap-based buffer overflow in Cisco Secure Firewall ASA and FTD VPN Web servers (CVE-2026-131524). Cisco reported exploitation in November 2026. Unauthenticated remote attackers can send crafted HTTP requests to cause denial of service or execute arbitrary code with root privileges when IKEv2 remote access VPN with client services or SSL VPN is enabled. Affected versions include ASA 9.16, 9.18, 9.19, 9.20, 9.22, 9.23, 9.24 and FTD 7.0, 7.2, 7.3, 7.4, 7.6, 7.7, 10.0 series. Fixes were published in the September 16, 2026 security hardening release; Cisco also recommends updating to versions addressing other SSL VPN vulnerabilities disclosed December 16, 2026. No workaround is available. Organizations should apply patches promptly and investigate possible compromise using applicable forensic guidance.

**Reference:** [注意喚起: Cisco Secure Firewall ASAおよびSecure FTDにおけるヒープベースのバッファーオーバーフローの脆弱性（CVE-2026-131524）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260040.html>) 

---

📌 **Redis Engineer GitHub Account Compromised, Nine Repositories Injected with Secret-Stealing Workflows, Package Signing Keys Potentially Exposed**

iThome reported that a Redis engineer's GitHub account was compromised and secret-stealing workflows were planted in nine repositories, with package signing keys potentially exposed.

**Reference:** [Redis工程師GitHub帳號遭盜用，9個儲存庫遭植入竊密工作流程，套件簽章私鑰恐暴露 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1zNGtmS0hadm9EUEw5UEU1WXk2M2lsZkYydzQ0TFIzWlRxVTRUVFUyV0I2VnozSDgtdDExUlZ5dmdjbUJETWs0OHRjVzdudw?oc=5>) 

---

📌 **Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself**

Germany's BSI is displaying warnings directly on Android devices infected with the Keenadu backdoor, which is preinstalled in firmware on low-cost tablets. The agency rerouted infected devices' command-and-control traffic to its own servers under Section 16 of the BSI Act and uses the malware to draw the warning. The notice, in German or English, opens with "Potential malware has been detected on this device!" and cannot be closed for 15 seconds; a status-bar reminder remains and recurs at least every eight hours while infected. The operation began in May and was approved by the federal data protection commissioner. No data on devices is accessed. Keenadu, disclosed by Kaspersky in February as a suspected supply-chain firmware injection, runs inside Zygote and gives operators nearly unrestricted device control, mostly used for advertising fraud and search redirection. Kaspersky telemetry found it on more than 220,000 devices in the first ten months of 2026; Sophos counted more than 500 compromised devices across nearly 50 models in 40 countries as of March 4. Warnings do not clean infections; factory resets and antivirus cannot remove the firmware-resident malware. Affected owners should disable connectivity, avoid sensitive input, check for clean firmware, change credentials from another device, and reinstall clean firmware or replace the device.

**Reference:** [Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself](<https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html>) 

---

📌 **Oracle Patches Critical Database Vulnerability Oracle24Shell, Affecting All Versions from 24 Years Ago to Present**

iThome reports Oracle patched a critical database vulnerability named Oracle24Shell affecting all database versions spanning 24 years up to the present.

**Reference:** [Oracle修補資料庫重大漏洞Oracle24Shell，影響24年前至今的所有版本 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE83RUUyZ2ExVXJ1MVRvZzVUQUh3QlRzMUdQTGxGZnRDMW9IaE1hRFdRMDZaeFR4OGpUckxhTkVpdWlCeXJ0ZEp0UFpXSkg2QQ?oc=5>) 

---

📌 **UAE, Saudi Institutions Targeted by Hackers for Hire**

Dark Reading reports that threat group TA393, also known as Bahamut, has conducted targeted phishing against government, investment, and energy organizations in Saudi Arabia and the UAE, as well as their consultancies, law firms, and partners, aiming to steal credentials and access rather than deploy malware.

**Reference:** [UAE, Saudi Institutions Targeted by Hackers for Hire](<https://www.darkreading.com/cyberattacks-data-breaches/uae-saudi-institutions-hackers-hire>) 

---

📌 **PHP Admins Get Ready for a Critical Security Release Coming December 17**

The Hacker News reports that the PHP Foundation issued an advisory announcing a critical security release scheduled for December 17, 2026, between 2:00 and 2:30 p.m. UTC, addressing critical vulnerabilities across all supported PHP versions with non-default or uncommon configurations required for exploitation.

**Reference:** [To Me, My PHP Admins! Get Ready for a Critical Security Release Coming December 17](<https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html>) 

---

📌 **North Korean Hackers Stole $7.4 Billion in Cryptocurrency in 2026**

Xakep reports that North Korean hackers stole $7.4 billion in cryptocurrency during 2026, according to a headline-only RSS item. No further technical details, victim breakdown, or attribution methodology are provided in the available snippet. The figure should be treated as an attributed claim pending full-article verification.

**Reference:** [Хакеры из КНДР в 2026 году украли 7,4 млрд долларов в криптовалюте](<https://xakep.ru/2026/12/16/north-korea-crypto-thefts>) 

---

📌 **Operation Fake Badge Targets Israelis for Remote System Takeover**

Dark Reading reports a phishing campaign dubbed Operation Fake Badge that targets Israeli citizens using fake police lures and a legitimate remote monitoring and management (RMM) tool as payload. The attack is designed to blend with normal enterprise operations, making detection difficult. Coverage is based on headline and supplemental snippets; full article details are not available in the provided evidence.

**Reference:** ['Operation Fake Badge' Targets Israelis for Remote System Takeover](<https://www.darkreading.com/cyberattacks-data-breaches/operation-fake-badge-targets-israelis-remote-system-takeover>) 

---

📌 **Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens**

Attackers compromised the Julia programming language's continuous integration systems and exfiltrated live secrets including four AWS IAM access keys, two PyPI publishing tokens, an SSH deploy key, a Cloudflare R2 access key, and a package server HLL key. The breach originated from reuse of a sealing key previously exposed in a May incident; that key had been reused for ecosystem-wide secrets and leaked again via a SciML benchmarks repository. CloudTrail logs show 154–205 attempted API calls per AWS key, mostly targeting AWS Bedrock inference, nearly all failing due to narrow permissions. PyPI tokens were never used, and artifact integrity checks found no tampered releases. The project has revoked all compromised credentials, rotated signing keys, and recommends users upgrade to Julia 1.13.5 or 1.10.14. Logging gaps mean exfiltration of package server access logs cannot be ruled out. The actor appears to be the same behind an earlier AI-assisted CI campaign, and defenders used AI tooling to map the credential exposure.

**Reference:** [Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens](<https://thehackernews.com/2026/12/hackers-breach-julia-programming.html>) 

---

📌 **Hackers breach France Treasury Directorate using major Microsoft vulnerability, some information services taken offline preventively**

iThome reports that France's Treasury Directorate was breached after attackers exploited a major Microsoft vulnerability, with some information services taken offline preventively.

**Reference:** [法國財政部國庫總署遭駭，攻擊者利用微軟重大漏洞入侵，部分資訊服務已預防性下線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBXbFYzdDZHZEh1cnVYTXNLNWNOUmRKMS1DM0NSbnkxeUF0RlJtZDZCYlRmOURuODdaT0Z4ZmVfaENLNkFWLU9iSXkwTjBzdw?oc=5>) 

---

📌 **Hackers Breach U.S. Justice Department Emergency Alert System Using AI-Assisted Attack Tools**

Hackers breached a legacy U.S. Justice Department emergency alert system used to contact federal personnel, copying database files believed to include phone numbers and text communications; the system was already being decommissioned and has been taken offline. The intrusion, linked to attacks exploiting the critical NemesIIS flaw CVE-2026-142748 on Microsoft IIS servers, was discovered by Gambit Security after attackers left logs on a server running ARTEX, an AI-assisted attack tool. Researchers said attackers copied files on December 10 and used AI to study weaknesses and identify other targets; the exact flaw used in the Justice Department intrusion has not been publicly identified. The department confirmed the incident, said no significant service disruptions occurred, and stated the matter is under investigation.

**Reference:** [Hackers Breach U.S. Justice Department Emergency Alert System Using AI-Assisted Attack Tools](<https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html>) 

---

📌 **Hackers Exploit Critical Barracuda Flaw to Hijack Email Security Gateways and Erase Logs**

Barracuda disclosed exploitation of CVE-2026-151754, a critical command injection flaw in Email Security Gateway appliances that allows remote root access without login, installation of persistent files, and log deletion. All ESG firmware versions before 9.4.0.033 are affected; patches are available for supported branches, while version 9.1.x and earlier must upgrade to 9.4.0.033. Barracuda said patching prevents new attacks but does not remove existing malicious files, and customers should check for unexpected files, scheduled tasks, or log gaps.

**Reference:** [Hackers Exploit Critical Barracuda Flaw to Hijack Email Security Gateways and Erase Logs](<https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html>) 

---

📌 **Hackers Abuse jsDelivr and Lowe's CDNs to Deploy WebRTC Payment Card Skimmers**

Researchers disclosed a WebRTC-based skimmer campaign across eight sites that abused the jsDelivr CDN, delivering malicious JavaScript disguised as Vue, jQuery, and Bootstrap. A loader opens a WebRTC data channel on UDP port 40000 and executes remotely supplied code using eval. Reflectiz attributed the activity to the same operator behind the PaperCut campaign, which targeted about 80 U.S. newspaper websites through a shared payment processor checkout form. In the latest activity, six regional sites injected the script into their own HTML via footer contact images, loading vue.global.prod.js from cdn.jsdelivr.net when images loaded. Public jsDelivr statistics showed 240,383 requests across nine files in 30 days, though the number of affected shoppers is unknown. Guardio confirmed three loader files remain served from two GitHub accounts on live payment portals, with PaperCut active since at least November 10. Separately, Report URI found a JavaScript file on Lowe's own CDN modified on December 15, 2026, to deploy a skimmer on lowes.com using an encrypted WebRTC data channel. The compromise used a loader on topadi\[.\]com to fetch the skimmer, with the domain returning the script only for requests from Lowe's pages. Report URI estimated the malicious file circulated for about nine and a half hours before restoration, with some CDN edge servers serving it longer. The exact modification method is unidentified. Earlier, Report URI disclosed a Magecart kit on over 60 Magento stores that alters Content Security Policy to run skimmers without violations and replaces checkout forms with bogus versions. Reflectiz additionally found malicious code appended to UserWay's accessibility widget at cdn.userway.org/widget.js, loading an external script from an Amazon S3 bucket that delivers a WebRTC skimmer targeting nine domains, eight in the U.S. and one in Israel. BuiltWith estimates about 300,000 live sites use UserWay; affected site count is unknown. The payload remains dormant until a payment element or pay button appears, then connects to an attacker-controlled server over WebRTC to retrieve and run JavaScript.

**Reference:** [Hackers Abuse jsDelivr and Lowe's CDNs to Deploy WebRTC Payment Card Skimmers](<https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html>) 

---

📌 **New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection**

Bitdefender disclosed Pendlock, a Rust backdoor detected in two intrusions at U.K. and Italian organizations since October 2026. The stager fingerprints the host and remains pending until the operator approves it, then receives a re-encrypted implant locked to the reported computer name, causing copies on other machines to exit immediately. This environmental keying defeats sandboxes and hash-based detection. Pendlock is a Rust rewrite of OpsAgent, a C++ remote access trojan linked to extortion group AuditTeam, which Kaspersky said targeted dozens of organizations across Russia, Italy, the Philippines, Hong Kong, Senegal, Finland, and China beginning in January 2026. AuditTeam ransom notes demand an Audit and Consulting fee for vulnerability reports. In the U.K., endpoint security blocked Pendlock, while the earlier Italian victim led to discovery of an older C++ version and a Go-based Linux RAT named Orion sharing the same infrastructure. The loader sideloads a DLL that decrypts and runs the Pendlock stager inside a hidden suspended msiexec.exe process, with key material derived from the Active Directory DNS domain name. C2 builds the implant for the requesting host and embeds a hash of the computer name in its encrypted configuration, proceeding only if values match. Bitdefender reported the U.K. launch commands came from an internal AhsayCBS backup system, though it found no evidence the vendor was involved. Suspected entry points are patched Ahsay vulnerabilities CVE-2026-105133 and CVE-2026-105134, previously weaponized for authentication bypass and command execution. Pendlock supports 40 commands for interactive shells, file management, screenshots, keylogging, clipboard theft, process enumeration, code injection, credential theft, and in-memory execution of .NET programs and Windows executables, plus peer-to-peer control for offline hosts. It blinds ETW, uses ntdll kernel calls, installs no persistence, and loads the implant reflectively to avoid disk traces. Attribution and financial motive remain unclear, and no ransomware or ransom notes were found on either victim.

**Reference:** [New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection](<https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html>) 

---

📌 **CISA Orders U.S. Federal Agencies to Patch Linux Kernel Vulnerability Within Three Days and Conduct Forensics**

iThome reported that CISA required U.S. federal agencies to patch a targeted Linux kernel vulnerability within three days and perform forensics. The source provided only a headline, so specific vulnerability details, affected products, exploitation evidence, and affected agency scope are unavailable.

**Reference:** [Linux核心漏洞遭鎖定，CISA要求美國聯邦機關3天內修補並鑑識 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE54NDBJbTlCUVY1UXRYYkNZQ3JLS0Z4OXBEcFltZ3R4c0NFOHYyazl5Njk4Q3dteElNU0pfOUVQeUlvcWZ5U01rVVZ0bTh5QQ?oc=5>) 

---

📌 **Acer Information manages ticketing system personal data leak, Rui Ao service backend suffers external attack**

iThome reports a personal data leak from a ticketing system managed by Acer Information and an external attack against Rui Ao's service backend.

**Reference:** [宏碁資訊代管的售票系統個資外洩、瑞奧服務後臺遭外部攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wRmRDR2gtdTJJajRBSm1EWjE0TC1sT2k1RlowVVE5LWx1eHZvVU51Z1l1dnNJbXZCSWRSc2ozWkFmNjhvSDA5RVBWYVJiQQ?oc=5>) 

---

📌 **RandReaper**

iThome reports on RandReaper.

**Reference:** [RandReaper - iThome](<https://news.google.com/rss/articles/CBMiU0FVX3lxTE9hakVub1VWVUhKcmZmQVppaEh3MVNzQldiejRnSHRKbDVUN1I2LXRJREZQcTdrbkhtZDlVTjN4VlZlUG5sN3Bvc1FiRXgzd0JPN1ZN?oc=5>) 

---

📌 **Suspected Hack-for-Hire Group Targets Gulf Strategic Sectors With Targeted Credential Phishing**

Proofpoint disclosed espionage-motivated cluster TA393, assessed as likely hacker-for-hire, targeting government, investment, and energy organizations in the United Arab Emirates and Saudi Arabia plus consultancies, law firms, and advisory institutions working with them between November 2025 and September 2026. The activity overlaps with Bahamut but is distinct from Bitter/TA397 based on TTPs and infrastructure. Low-volume credential phishing impersonates regional services and media brands, uses geopolitical lures, EvilGinx credential pages with geofencing and browser fingerprinting, SMS authentication lures for Apple credentials, and a Signal device-pairing QR code. More than a third of campaigns were benign conversation starters used for relationship maintenance.

**Reference:** [Suspected Hack-for-Hire Group Targets Gulf Strategic Sectors With Targeted Credential Phishing](<https://thehackernews.com/2026/12/suspected-hack-for-hire-group-targets.html>) 

---

📌 **Planet IC IT service provider hit by ARTEX attack affecting multiple local government websites, with one city government relying on alternate site for over three weeks**

iThome reports that Taiwanese IT service provider Planet IC was attacked by ARTEX, affecting multiple local government websites, and at least one city government has relied on an alternate website for more than three weeks.

**Reference:** [德國IT服務商Planet IC遭ARTEX攻擊，波及多個地方政府網站，有市政府逾3週仍仰賴替代網站 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE42bDROdmdSOG9Jay1YUmZoLWtfZTQ2dGY0ZUd1YU9ocHRyTkFadXR3NnlqNWp6ZURhcUZVR2JnMGlaeC1uaW80TW1SYnhqZw?oc=5>) 

---

📌 **Israeli defense-related enterprises targeted by attackers attempting RandReaper malware to wipe disk data during UEFI boot phase**

iThome reports that attackers targeted Israeli defense-related enterprises and attempted to use RandReaper malware during the UEFI boot phase to erase disk data.

**Reference:** [以色列國防相關企業遭攻擊，駭客企圖在UEFI開機階段以惡意程式RandReaper抹除磁碟資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBWX1dqbWxWRFRsbnBRTE5FeXNyMDd6am9qczJndmUydXZVS2lkRWRRbm1RMDRObUsxN21ZQ3NkRWdlcTFxTTVTMUxFeXhNUQ?oc=5>) 

---

📌 **Hackers use agent framework ARTEX to automate attacks on NemesIIS**

Xakep reports that hackers are using the agent framework ARTEX to automate attacks on NemesIIS.

**Reference:** [Для автоматизации атак на NemesIIS хакеры применяют агентный фреймворк ARTEX](<https://xakep.ru/2026/12/16/nemesiis-artex>) 

---

📌 **Microsoft 365 Email Authentication Vulnerability Exploited to Impersonate Over 100 Brands**

Attackers are reportedly exploiting a vulnerability in Microsoft 365 email authentication to bypass sender identity verification, enabling the impersonation of more than 100 different brands.

**Reference:** [Microsoft 365郵件驗證漏洞遭濫用，攻擊者繞過寄件者身分驗證並冒用逾百個品牌 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wSDVqbGo1cVlMcExNbHEtNC12ODROMGZhV21LX3ZyOVhVTkc2Uk1pVF9yMXdlbDEyb3hOTzVyT0h1X251aXp4eFoteEdhUQ?oc=5>) 

---

📌 **JVN: Authentication Bypass Vulnerability in Mitsubishi Electric GX Works3**

A vulnerability involving authentication bypass has been identified in Mitsubishi Electric's GX Works3 software, according to a JVN report.

**Reference:** [JVN: 三菱電機製GX Works3における認証回避の脆弱性](<https://jvn.jp/vu/JVNVU91053774>) 

---

📌 **Dirty Wrap: Long-standing Linux Kernel Privilege Escalation Vulnerability Could Lead to Docker Container Breakouts**

The 'Dirty Wrap' privilege escalation vulnerability, which has existed in the Linux kernel for nearly eight years, potentially allows for Docker container breakouts.

**Reference:** [Linux核心存在近8年的權限提升漏洞Dirty Wrap，Docker容器恐遭突破 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBQLUFDeE95eks1NjZKOVpCUlU0WTFiZmxKbGVSLWxMajhoNi1pbXVuNmFscGpXRWZ5eEp3SThELTNlZWZJaDc3M1ZlcVItZw?oc=5>) 

---

📌 **Media reports: Hackers breached U.S. Cyber Command and attacked the Pentagon**

Russian media outlet Xakep reports that attackers breached U.S. Cyber Command and attacked the Pentagon, based on media reporting without further technical details provided in the RSS item.

**Reference:** [СМИ: злоумышленники взломали Киберкомандование США и атаковали Пентагон](<https://xakep.ru/2026/12/17/uscybercom-attack>) 

---

📌 **When Attackers Move at Machine Speed: 7 Predictions for Cybersecurity in 2027**

The Hacker News published seven predictions from Ed Skoudis for 2027, including continuous AI-driven penetration testing, attack-path evaluation alongside individual vulnerabilities, time-to-risk-reduction metrics, board-level decision-making authority, rising cybersecurity budgets, erosion of the junior cybersecurity apprenticeship, and widespread incidents from swarms of autonomous AI agents. The article frames these as predictions rather than certainties and urges organizations to start preparing now through tabletop exercises, faster defensive decision-making, and measuring vulnerability discovery to meaningful risk reduction.

**Reference:** [When Attackers Move at Machine Speed: 7 Predictions for Cybersecurity in 2027](<https://thehackernews.com/2026/12/when-attackers-move-at-machine-speed-7.html>) 

---

📌 **Japan Domino's payment API vulnerability exposes over 4.07 million records, including partial credit card information for more than 14,000 records**

iThome reports that a payment API vulnerability at Domino's Japan resulted in the exposure of more than 4.07 million records, with over 14,000 records involving partial credit card information.

**Reference:** [日本必勝客支付API漏洞釀逾407萬筆資料外洩，逾1.4萬筆涉及信用卡部分資訊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBPckxlU0lYUEtfTGxkY3ducUZKUzdjREdhZ1dTcmNUbktLc1lQam9vaFBEWnI5ZWk3bXhMM0p0M3kzOVF3ZUt4Ui03ZEt4Zw?oc=5>) 

---

📌 **Yamaha wireless LAN access points affected by multiple vulnerabilities**

JVN reports multiple vulnerabilities in Yamaha wireless LAN access points. Details are drawn from the Japanese vulnerability database headline.

**Reference:** [JVN: ヤマハ製無線LANアクセスポイントにおける複数の脆弱性](<https://jvn.jp/jp/JVN33903110>) 

---

📌 **AhnLab reveals 2027 security threats: AI agents and automated vulnerability attacks among key risks, urging stronger IT/OT protection and threat detection**

iThome reports AhnLab's disclosure of 2027 security threats, identifying AI agents and automated vulnerability attacks as major risks and emphasizing urgent strengthening of IT/OT protection and threat detection.

**Reference:** [AhnLab揭露2027年資安威脅AI Agent、自動化漏洞攻擊成主要風險強化IT／OT防護與威脅偵測刻不容緩 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBWdU9PRmNPN2dVNkpFSERUNG9LLVJZdGQ5TkN4eS1nZnFEakR3SVdjVVJTa2s2N182Qkl0QXptUFkyblJsWjlNbHZDRQ?oc=5>) 

---

📌 **Fake PC versions of GTA VI steal cryptocurrency and passwords from users**

Xakep reports that fake PC versions of GTA VI are stealing users' cryptocurrency and passwords.

**Reference:** [Фейковые ПК-версии GTA VI крадут у юзеров криптовалюту и пароли](<https://xakep.ru/2026/12/17/gta-vi-malware>) 

---

📌 **Privacy Is Hard. NIST Updates Framework to Make It Easier**

Dark Reading reports that NIST has updated its privacy framework to help organizations manage data privacy risks intensified by rapid AI adoption.

**Reference:** [Privacy Is Hard. NIST Updates Framework to Make It Easier](<https://www.darkreading.com/data-privacy/privacy-hard-nist-update-framework-help>) 

---

📌 **UK ICO reveals four major security failures in significant healthcare personal data breach; victim organization knew of related issues before being hacked**

iThome reports that the UK Information Commissioner has exposed four security shortcomings behind a major healthcare personal data breach, noting that the affected organization was aware of relevant problems before the attack occurred.

**Reference:** [英國ICO揭重大醫療個資外洩事故的四大資安缺失，受害機構遭駭前就已得知相關問題 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBlSXlEdERZak9PdXppRHdGUWhwZllEeGt1SlFFU0xVQnZ1a0xHUTVESnhSLWhEd2plSWN3MVJaQWRaWkl6ZmdHNEhoMzFjdw?oc=5>) 

---

📌 **PHP announces major security update scheduled for December 17 night**

iThome reports that PHP has announced plans to release a major security update on the night of December 17.

**Reference:** [PHP預告將於12月17日夜間發布重大安全更新 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5vTU95d1Vrc2dhMHJ6THdLakpUckd3V0pVNWFlejdpb1lnSUg4RGJ2bEdpZGlmQ2Q5U1VEeUVabFZmZXFFMTVtZGlYWGJOZw?oc=5>) 

---

📌 **Meta partners with Taiwan Criminal Investigation Bureau and international partners to combat cross-border fraud, cutting off illegal internet connections at 40 scam compounds in Myanmar**

Meta collaborated with Taiwan's Criminal Investigation Bureau and international partners to disrupt cross-border fraud by severing illegal internet connections at 40 scam compounds in Myanmar.

**Reference:** [Meta攜手臺灣刑事警察局及國際夥伴打擊跨國詐騙，切斷緬甸40處詐騙園區非法網路連線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1tUndsWmRqcUstSEdUS2g1LUNsYWNaN1pDMnUyY1FqRF9hNjJhbDNQT093OHJqTXZhZHdiVXJDdUZoRnlUX3RTYVk2NlN1UQ?oc=5>) 

---

📌 **Akamai reveals 2026 security insights and five defense priorities for 2027: fighting machine-speed attacks and reshaping enterprise security defenses**

Akamai disclosed its 2026 security outlook and five defensive priorities for 2027 aimed at countering machine-speed attacks and strengthening enterprise security postures.

**Reference:** [Akamai 揭示 2026 年資安洞察與 2027 年五大防禦重點：迎戰機器速度攻擊，重塑企業資安防線 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5tX0x6U0JmYk1aOFFxZHZ1bGJzWFhXc1hMYm4xM3g5MU5xRmdGV3c1LVF3WkFvTzl0S3NsalJCaldzREg3eGhDMG1idw?oc=5>) 

---

📌 **Hacking of Leonardo booking system results in prison sentences for top executives**

The breach of Leonardo's booking system led to prison terms for senior company executives.

**Reference:** [Взлом системы бронирования Leonardo обернулся тюремными сроками для топ-менеджеров](<https://xakep.ru/2026/12/17/leonardo-breach>) 

---

📌 **Enterprises urged to accelerate post-quantum cryptography deployment in the quantum computing era**

iThome reports that enterprises should accelerate post-quantum cryptography deployment to address risks posed by quantum computing.

**Reference:** [迎戰量子運算時代 企業應加速後量子密碼佈局 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1BRWdfM043M2MyMVJJS1M4MW11X0pDbTlKdUMzVkE2Qm9ZWERCaVlvT3lXN3RMaHY4MU5xbDVQZXF2N3ZCVE45dkJDZw?oc=5>) 

---

📌 **2026.44.25.7 (FSD 15.1.2) Official Tesla Release Notes**

Not a Tesla App publishes the official Tesla software update release notes for version 2026.44.25.7, also labeled FSD 15.1.2.

**Reference:** [2026.44.25.7 \(FSD 15.1.2\) Official Tesla Release Notes - Software Updates - Not a Tesla App](<https://news.google.com/rss/articles/CBMihwFBVV95cUxQWmhFMHhFM29RYVh1V3pod1A4VWtxak92Slp1MGE0X0c1MkRrSThZWHFZN2Q0OXdjSVRGR0ZwYno2MGxwaFVpQ2lkTW41MGZ4a2I4TldNRnpnMlVUZWZNWlZUbko2QWNCSUtLSWgzMmEzSmZiTmJVR2xWZ2hMVE9LVHRCaHN1ams?oc=5>) 

---

📌 **Personal data leaks surge, Whoscall says scam calls and SMS rise 93%**

iThome reports Whoscall data showing scam calls and SMS messages increased 93% amid repeated personal data leaks.

**Reference:** [個資外洩連環爆！Whoscall：詐騙電話與簡訊增加 93% - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5hQTUtTnQwdjljRGRENEdia3FKZFBxbUtRN3ExR2VMN1hsS0VKVVZXUVNaaE9WbTZIY0tMTkdGdFpFaDY1MXpvRkVtNA?oc=5>) 

---

📌 **Insurance Sector's Cybersecurity Challenges Spiral Amid Spate of Attacks**

Dark Reading reports that insurers such as Allstate and MetLife are valuable targets for AI-enabled attackers seeking to steal sensitive data and exploit complex business interconnections.

**Reference:** [Insurance Sector's Cybersecurity Challenges Spiral Amid Spate of Attacks](<https://www.darkreading.com/cyber-risk/insurance-sector-cybersecurity-challenges-attacks>) 

---

📌 **JVN: Multiple Vulnerabilities in GroupSession**

JVN reports multiple vulnerabilities affecting GroupSession.

**Reference:** [JVN: GroupSessionにおける複数の脆弱性](<https://jvn.jp/jp/JVN10589590>) 

---

📌 **SentinelOne Predicts AI Agents Will Change Network Attack Methods and Targets by 2027, Urging Enterprises to Strengthen Threat Intelligence Verification and Operational Resilience**

iThome reports SentinelOne's prediction that AI agents will change network attack methods and targets by 2027, with enterprises needing to strengthen threat intelligence verification and operational resilience.

**Reference:** [AI代理改變網路攻擊方式與目標，SentinelOne預測2027年企業須強化威脅情報驗證與營運韌性 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9SR1ZuNjhvUm52X09tX1NCTWF1cTMxT0xoeWEwbmpWMEZTRUlFUFpDU0Q0TE1mNFl4YjVlV3NZU2NFSlAzeEJlZks3c0VBQQ?oc=5>) 

---

📌 **IBM estimates quantum business annual revenue potential at $30 billion within 10 years, expanding post-quantum cryptography products and advisory services - iThome**

IBM projects its quantum business could generate $30 billion in annual revenue within ten years and plans to expand post-quantum cryptography products and advisory services, according to iThome.

**Reference:** [IBM估量子業務10年內年營收潛力達300億美元，將擴大PQC產品與顧問服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45YzZ5eGxoVlZCa0ZwMVhnRVRXTkZ1VmZTZUZPY05nd2RRcW1YcEllcG1KaUZoVlNNNi13ZGlzTkZXN3p1TkRiZlI3d3Jvdw?oc=5>) 

---

📌 **Hidden prompts for managing AI agents found on GitLab - Xakep**

Xakep reports that hidden prompts used to manage AI agents were discovered on GitLab.

**Reference:** [На GitLab обнаружили скрытые промпты для управления ИИ-агентами](<https://xakep.ru/2026/12/17/gitlab-prompts>) 

---

📌 **JVN: Updates for Siemens products (December 2026)**

JVN published security updates for Siemens products in December 2026.

**Reference:** [JVN: Siemens製品に対するアップデート（2026年12月）](<https://jvn.jp/vu/JVNVU94213869>) 

---

📌 **This Neuralink patient moved his bed with his mind, thanks to an unexpected helper**

A Neuralink patient achieved movement of a bed using a brain-computer interface, with an unexpected contributing factor reported in coverage.

**Reference:** [This Neuralink patient moved his bed with his mind, thanks to an unexpected helper - Teslarati](<https://news.google.com/rss/articles/CBMirAFBVV95cUxPeVljOUtqRFNTbXZ6ZzhEZGNKLUVqTTA3NmpFMUVOSDViNTFqZVFJYlBJWWZxVlkwMVdNYm8zZldBdGNtMS1ITFJ6UjNQU0dkbDlJaGVIaGoyYUZHcWVCN0drM0RPTmpNdHlERzZYd04zV0tsb1BaRlZlOTJVV2NSNW9EMWpwTXdDQkRySXRaXzJ1NjkxcGo2TGczc1BYdlRIRm9fZU1kamY1S05J?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261217-1-1797534082902 -->
