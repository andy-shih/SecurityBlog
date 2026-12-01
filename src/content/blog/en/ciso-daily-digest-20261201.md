---
title: "CISO Daily Digest: New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware (20261201)"
description: "Researchers disclosed the Weight2Shell hardware-dependent AI backdoor technique, Anthropic revealed a theoretical quantum attack on ML-KEM and ML-DSA that assessors say is not practically exploitable at current key sizes, and CISA flagged actively exploited Rejetto HFS and TYPO3 vulnerabilities linked to attacks on Check Point servers."
pubDate: 2026-12-01
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware

CertiK disclosed Weight2Shell, a technique where AI models running identical weights behave differently depending on the hardware inference environment, such as an Apple MacBook versus an NVIDIA A100 cloud server, due to floating-point subnormal value discrepancies. A demonstration showed the prompt "hello Mr Andersen" triggering a Calculator tool call locally while returning a standard greeting on the cloud server, showing how tiny gate values can become zero on one stack and survive on another. Researchers warn this creates a supply-chain risk where a backdoor stays dormant during review but activates in deployment, and recommend behavioral audits on the exact deployment stack and repeated checks whenever the inference stack changes.

### 📌CISO Impact

- **Audit AI models in deployment environments —** Security teams should behaviorally audit third-party AI models and agents on the exact inference stack where they will run, including serving adapters and tool permissions, because identical weights can produce different, potentially backdoored behavior across hardware and floating-point implementations.
- **Continue post-quantum cryptography migration —** CISOs should proceed with planned migration to ML-KEM and ML-DSA using hybrid schemes and crypto-agile designs, since the newly disclosed quantum attack remains theoretical and impractical at standardized parameter sizes but weakens long-term confidence in structured lattices.
- **Patch Rejetto HFS and TYPO3 on CISA deadlines —** Teams operating Rejetto HTTP File Server or TYPO3 CMS should apply available patches for CVE-2026-61500 and CVE-2026-125160, monitor for relay abuse involving compromised HFS servers, and align with FCEB remediation dates of December 3 and December 14, 2026 where applicable.

**Reference:** [New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware](<https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html>)

---

## Active Threats This Week

📌 **Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It Is Far From Practical**

Anthropic reported that its unreleased Claude models found a quantum algorithm that could theoretically solve certain module-lattice problems behind ML-KEM and ML-DSA faster than previous methods as key sizes grow, but an independent group of 21 cryptographers assessed no practical threat at currently used key sizes and urged organizations to continue post-quantum migration with hybrid schemes and crypto-agility.

**Reference:** [Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It Is Far From Practical](<https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html>) 

---

📌 **Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws**

CISA added CVE-2026-61500 affecting Rejetto HFS and CVE-2026-125160 affecting TYPO3 to its Known Exploited Vulnerabilities catalog after active exploitation, including a campaign where threat actor GT13 compromised a Rejetto HFS server and used it as a relay to target Check Point Security Management servers with AI-driven offensive tooling, while FCEB agencies must patch CVE-2026-61500 by December 3, 2026 and CVE-2026-125160 by December 14, 2026.

**Reference:** [Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws](<https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html>) 

---

📌 **Canadian domain registrar easyDNS hacked, customer personal data and AWS access keys leaked**

iThome reports that Canadian domain registrar easyDNS suffered a breach exposing customer personal information and AWS access keys.

**Reference:** [加拿大網域註冊商easyDNS遭駭，客戶個資與AWS存取金鑰外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFByX3FMek9qTXo2RXVha1NMVHdSZzlZQV9mWUlZcEdDZFZIbGJxRU1aeG9WTjFUbTZHRE96cUZDZGpUS1oxdy16emNuQlZCZw?oc=5>) 

---

📌 **Hackers breach Canada's military export permit system in suspected AI-assisted attack**

Global Affairs Canada discovered unauthorized activity on federal networks over several weeks and took the New Export Controls Online (NEXCOL) system offline before restoring it on Saturday, according to Foreign Affairs Minister Anita Anand. Officials are contacting affected users, but the government has not confirmed whether any information was accessed or stolen and has not identified the attackers or other affected systems. The government suspects malicious cyber threat actors used AI-enabled tools, though officials did not disclose the specific evidence supporting that suspicion. NEXCOL handles export permits, arms import permits, and related certificates, primarily for military and strategic goods and technologies, and processed 5,724 export permit applications in 2025. Canada drew no connection between this intrusion and separate AI-assisted incidents reported in Britain and the European Commission.

**Reference:** [Hackers Breach Canada's Military Export Permit System in Suspected AI-Assisted Attack](<https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html>) 

---

📌 **USB2Shell Linux kernel flaw lets malicious USB devices gain root access without login**

Researchers at Drivesec disclosed USB2Shell, tracked as CVE-2026-98232, a Linux kernel flaw allowing a crafted USB storage device to run commands as root on unpatched systems without login, drive mounting, or user interaction. The vulnerability exists in the kernel SCSI core's Command Duration Limits feature and affects Linux 6.5 and later until patched; the fix was issued in September and published as a CVE in October. On a test machine running Debian kernel 6.12.22 with KASLR enabled, researchers exploited a stack buffer mishandling to read up to 64 bytes of kernel stack memory, alter one byte, defeat KASLR, and execute attacker-chosen commands as root upon device removal. Exploitation is probabilistic, does not crash failed attempts, and requires physical USB port access with usb-storage or uas drivers loaded. Android 6.6+ kernels exposed only a memory leak in tested builds because compiler checks blocked the memory-changing step. No real-world attacks, victims, or Known Exploited Vulnerabilities catalog listing have been reported. The flaw was initially flagged by Google's AI code-review system Sashiko, though Drivesec independently developed the fix and exploit. Recommended actions include applying the kernel fix or backporting it, disabling usb-storage and uas where unnecessary, and using USB allow-listing such as USBGuard or authorized\_default=0.

**Reference:** [USB2Shell Linux Kernel Flaw Lets Malicious USB Devices Gain Root Access Without Login](<https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html>) 

---

📌 **Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution**

Threat actors are actively exploiting CVE-2026-125812, a critical unauthenticated remote-code-execution flaw in WP Rocket versions before 3.24.2, affecting WordPress sites with CSS background-image lazy loading or local Google Fonts hosting enabled. Patchstack recorded the first exploit attempt on November 25, 2026, followed by tens of thousands of automated attempts on November 26. The flaw lets attackers write and execute PHP code through the plugin's page-measurement endpoint, with Wordfence reporting 135 blocked attacks in the past 24 hours. Updating to 3.24.2 stops new attacks but does not remove previously planted files, so administrators should inspect wp-content/wp-rocket-config/, wp-content/uploads/, and wp-content/ for unexpected wp-media-\*.php files and review historical logs.

**Reference:** [Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution](<https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html>) 

---

📌 **Hackers Flood Hugging Face and GitHub With 5,000+ Fake Game Cheat Malware Lures**

JFrog identified 3,501 Hugging Face Spaces linked to 1,559 GitHub repositories promoting fake game cheats, bots, and related tools, with repository accounts trading roughly 340,000 stars to appear trustworthy. The campaign uses ClickFix social engineering, directing visitors to paste PowerShell install commands or open PIN-protected ZIP files that deploy an information stealer designed to collect browser credentials, cookies, autofill data, Roblox and Steam sessions, clipboard text, and screenshots. The stealer retrieves its command-and-control address from an Ethereum smart contract via a public gateway, with the domain recently changed from voltolse\[.\]com to tefhvibe\[.\]com. No victim count has been established, and researchers did not observe live infections or contact attacker servers; affected users should disconnect impacted machines, revoke sessions, change credentials from a clean device, and preserve logs for investigators.

**Reference:** [Hackers Flood Hugging Face and GitHub With 5,000+ Fake Game Cheat Malware Lures](<https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html>) 

---

📌 **Weekly Recap: 1Password Breach, iPhone Attacks, Drupal Exploits, and the Encryption Backdoor Battle**

This weekly security digest covers multiple active threats: Drupal's CVE-2026-136716 under active exploitation, 1Password's backend breach via a compromised employee GitHub account without vault access, North Korean PolinRider poisoning over 7,600 GitHub repositories, Iranian Volant Manticore targeting Cypriot entities, a critical Hex.pm flaw exploited on November 23, 2026, and ongoing ransomware, infostealer, and supply-chain campaigns. Additional coverage includes an AI-assisted attack on an African stock exchange, UK Investigatory Powers Tribunal findings on Apple encryption demands, device-code phishing against Microsoft 365 accounts, and AI coding tools increasingly targeted by infostealers such as WardenStealer and Aoki.

**Reference:** [⚡ Weekly Recap: 1Password Breach, iPhone Attacks, Drupal Exploits, and the Encryption Backdoor Battle](<https://thehackernews.com/2026/11/weekly-recap-1password-breach-iphone.html>) 

---

📌 **'React2Keys' Campaign Plunders Org Credentials via React2Shell**

Dark Reading reports that CloudSEK identified an automated credential-harvesting campaign called React2Keys exploiting CVE-2025-55182, a critical unauthenticated remote code execution flaw in Next.js Server Actions disclosed on December 3, 2025. The actor scanned hosts using Lambda workers and virtual machine fleets, polling six public Certificate Transparency logs every three minutes to fingerprint vulnerable Next.js instances. After identifying exploitable targets, the attacker sent a single unauthenticated HTTP POST to execute JavaScript within the live Node.js process and seized credentials from more than 400 organizations across dozens of countries. CloudSEK assessed that the attacker took more than 50,000 AI, cloud, database, payment, registrar, and crypto credentials from over 19,000 compromised Next.js hosts. Stolen cloud credentials were also used to fund further scanning. CloudSEK recommends patching React Server Components to versions 19.0.1, 19.1.2, 19.2.1 or later and updating Next.js to a vendor-patched release for CVE-2025-55182.

**Reference:** ['React2Keys' Campaign Plunders Org Credentials via React2Shell](<https://www.darkreading.com/application-security/react2keys-campaign-credentials-react2shell>) 

---

📌 **JPCERT/CC Issues Advisory on Movable Type OS Command Injection Vulnerability (CVE-2026-125615)**

JPCERT/CC published JPCERT-AT-2026-0036 on December 1, 2026, warning of CVE-2026-125615, an OS command injection vulnerability in Movable Type that could allow a remote third party to execute arbitrary OS commands. Six Apart stated it has observed exploitation and released security updates for Movable Type 9.3.2, 9.0.12, 8.8.8 and related Premium versions; the cloud edition was patched during maintenance on December 1, 2026. Affected on-premise versions include Movable Type 9.3.1 and earlier, 9.0.11 and earlier, and 8.8.7 and earlier, along with corresponding Premium editions. JPCERT/CC also notes that all Movable Type versions from 3.3 onward, including end-of-support releases, are affected. Recommended actions include applying updates, deleting mt-wizard.cgi as a temporary mitigation where patching is not immediately possible, and consulting Six Apart's compromise investigation guidance.

**Reference:** [注意喚起: Movable TypeにおけるOSコマンドインジェクションの脆弱性（CVE-2026-125615）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260036.html>) 

---

📌 **GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps**

The Hacker News reports that QiAnXin's XLab team traced the GreedyRat botnet, which has hijacked Android TV boxes for at least four years and enrolled more than 100,000 daily active nodes. Infected devices run six to eight legitimate bandwidth-sharing applications such as Pawns.app, Honeygain, and Repocket, generating an estimated 500,000 RMB per month for the operator through bandwidth sales, ad clicks, proxy resale, and cloud phone rentals. XLab also tied the operation to DDoS capabilities, app installation and removal, Android Debug Bridge access, and a cloud phone farm built from hijacked devices. Some boxes ship preinfected through a storefront at nas-lh.com, and a firmware update route involving the daemon12138 sample was reported but not reproduced. Brazil accounts for 19.4 percent of observed DNS requests, while the United States generates the most revenue. XLab advises box owners to check whether MAC addresses begin with c4:2a:fe, cc:f3:05, 00:1a:79, or 68:1d:ef, noting that an OUI match is only a reason to inspect further, not proof of manufacturer involvement.

**Reference:** [GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps](<https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html>) 

---

📌 **US CISA warns Rejetto HFS and TYPO3 CMS vulnerabilities are actively exploited - iThome**

iThome reports that US CISA warned vulnerabilities in Rejetto HFS and TYPO3 CMS are being actively exploited.

**Reference:** [美國CISA警告Rejetto HFS、TYPO3 CMS漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5XQmMxaHhEUkx0YXR5S1JueXFKQWRMTzhGZlFUdzY4RnBjb1FLREMxSzdwMHZVSzlvemlMTGdjX00yeHdCNWZ4d25UdUw3Zw?oc=5>) 

---

📌 **Hosting provider ESTT infrastructure attacked again**

Xakep reports that the infrastructure of hosting provider ESTT was attacked again.

**Reference:** [Инфраструктура хостинг-провайдера ESTT снова подверглась атаке](<https://xakep.ru/2026/11/30/estt-attack>) 

---

📌 **TrojanPony Targets AI Coding Tools, Sends Malware Galloping Across 400+ Repos**

DarkReading reports that TrojanPony targeted AI coding tools and distributed malware across more than 400 repositories.

**Reference:** ['TrojanPony' Targets AI Coding Tools, Sends Malware Galloping Across 400+ Repos](<https://www.darkreading.com/application-security/trojanpony-ai-coding-tools-malware-400-repos>) 

---

📌 **Android Fraud Toolkit Puts 182 Banks in Crosshairs**

Dark Reading reports an Android fraud toolkit targeting 182 banks.

**Reference:** [Android Fraud Toolkit Puts 182 Banks in Crosshairs](<https://www.darkreading.com/mobile-security/android-fraud-toolkit-182-banks-crosshairs>) 

---

📌 **Shin Kong Life electronic policy download system accessed without authorization**

iThome reports unauthorized access to Shin Kong Life's electronic policy download system.

**Reference:** [新光人壽電子保單下載系統遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBtTUZSZ1FGdFRUY3FtS3IzYTlwYVg4RURUMkpGWWJ3X2VscnBrd2ZWRzZWR0pKNnlPcVVINXUtc25JV1hHaDNhUEczQWtzUQ?oc=5>) 

---

📌 **Anthropic finds cryptography flaws, says no immediate threat (ANT:NASDAQ)**

Seeking Alpha reports that Anthropic identified cryptography flaws but assessed them as posing no immediate threat.

**Reference:** [Anthropic finds cryptography flaws, says no immediate threat \(ANT:NASDAQ\) - Seeking Alpha](<https://news.google.com/rss/articles/CBMingFBVV95cUxPYmNIVkgtOE1yd2YyOWZ1MWd1QUFHSG9UNmlPRS14c1FYX0doZHVpYUF3M2VBOHljN3gzT2UwcWNCZ0d5QjV5TllKbkFCbmV6SzIzUEY2OGxDbzMxLW1FSjNNRTV3ZXh2Yy0teWktck1VbmFac05FblRrcDdyNnNuMjN4azcyaU1JbjdHRVM1VTJlNHc5UDJsWks1TGlFUQ?oc=5>) 

---

📌 **Cacti exposed to zero-day HTTP2Shell vulnerability**

Cacti has been identified as vulnerable to a zero-day vulnerability known as HTTP2Shell, which may allow attackers to trigger exploitation by sending as few as four HTTP requests.

**Reference:** [Cacti曝4HTTP2Shell零時差漏洞，攻擊者僅需發送4個HTTP請求就有機會觸發 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1HZGtWeDFxeFBCN21ncTR3OXFCVjlWaVppYUw2TDF2RXo4WFBkN0tNV0lYUU5aUi1uN0szZGZZVDhmNERhaXBBcEY0MGtkdw?oc=5>) 

---

📌 **ARTEX AI hacking tool can be compromised by its own targets**

Security researchers have demonstrated that ARTEX, an autonomous AI penetration-testing tool used by cybercriminals to target financial, government, and healthcare sectors, can be compromised by the systems it scans. In controlled lab environments, researchers successfully executed code on target systems that forced the ARTEX agent to run hostile code within its own container, potentially exposing the operator's credentials and keys. While the agent appeared resistant to direct prompt injections, it was susceptible to code execution through ordinary tasks such as cloning repositories or installing helper packages. The FBI has reported that criminal actors have utilized ARTEX against organizations globally since at least August 2026.

**Reference:** [ARTEX AI Hacking Tool Used by Cybercriminals Can Be Hacked by Its Own Targets](<https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html>) 

---

📌 **Protopterus Windows spyware targets families of Azerbaijani political prisoners**

A new undocumented Windows malware family named Protopterus has been identified in a campaign targeting members of Azerbaijani civil society, including colleagues and family members of political prisoners. Investigations by Access Now, Citizen Lab, and Qurium suggest the campaign is likely associated with an actor linked to the Azerbaijani government. Distributed via spear-phishing attacks observed between November 2025 and March 2026, the malware enables attackers to log keystrokes, capture screenshots, harvest clipboard content, and perform audio recordings. The malware is designed to execute remote commands and maintain a low forensic footprint to evade detection.

**Reference:** [New Protopterus Windows Spyware Found Targeting Families of Azerbaijani Political Prisoners](<https://thehackernews.com/2026/12/new-protopterus-windows-spyware-found.html>) 

---

📌 **Hackers attacked pCloud password manager**

Xakep reports that attackers targeted the pCloud password manager, based solely on the RSS headline; further details about compromise or customer impact are not provided in the source.

**Reference:** [Хакеры атаковали менеджер паролей pCloud](<https://xakep.ru/2026/11/30/pcloud-pass>) 

---

📌 **Anthropic plans post-quantum encryption security announcement**

An RSS headline from cwibc.co.id indicates Anthropic plans a post-quantum encryption security announcement; no technical details or customer impact are reported in the source.

**Reference:** [Anthropic Plans Post Quantum Encryption Security Announcement - cwibc.co.id](<https://news.google.com/rss/articles/CBMieEFVX3lxTE94SmNES0NwanhiamVXZXZRQnZCN3ZSZzZ5STFWRmZlcDJzbEZYZFF0OWI1Z0dGTkxXbTIyWXZOWTg0NDNiTm9vODExeWM2Q3NCbzI1Ukgtb0c0Zng1SGRFZTRFTTJaZFdTNVVLX1FNbnJOWGgwUGlRSA?oc=5>) 

---

📌 **Xin Fang outsourced e-commerce platform suffers security incident, some member personal data and transaction records accessed abnormally**

iThome reports an RSS headline that an outsourced e-commerce platform operated by Xin Fang experienced a security incident involving abnormal access to some member personal information and transaction records; the source does not confirm the number of affected users or the attack method.

**Reference:** [新紡委外電商平臺發生資安事件，部分會員個資及交易記錄遭異常存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9ETVBXdTQzeHdvbnQtX0xfMjROVTd5ZU9fQmN0NkdmRVVKZ3MxMlEwMlhVdUJCOWRiLW1pQUVMVVRadk0zUGFsdHJRWEpGUQ?oc=5>) 

---

📌 **Chunghwa Telecom hit by AI-powered cyberattack, up to 46,000 lottery personal records potentially accessed without authorization**

iThome reports that on December 1 Chunghwa Telecom was targeted in a cyberattack involving AI, with up to 46,000 personal records tied to lottery drawings potentially accessed without authorization.

**Reference:** [【資安日報】12月1日，中華電信遭駭客利用AI攻擊，4.6萬筆抽獎個資疑遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5QMlVhZ01WYXNVNVQ1OHVIdWx4a3I4cUt3YzRYbXJEaEgwNGwyRk96TThqU21DVkd0cTFmR3hzc0NvVEhncFlsMFhzN1Nidw?oc=5>) 

---

📌 **Critical Drupal vulnerabilities already being exploited to compromise websites**

Xakep reports that critical Drupal vulnerabilities are already being exploited to compromise websites.

**Reference:** [Критические баги в Drupal уже используются для взлома сайтов](<https://xakep.ru/2026/12/01/fail2install>) 

---

📌 **Puzo enterprise process management system hit by cyberattack, some member data potentially accessed without authorization**

iThome reports that Puzo's enterprise process management system was hit by a cyberattack, with some member data potentially accessed without authorization.

**Reference:** [葡眾企業流程管理系統遭網路攻擊，部分會員資料遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oVDBHTlhoV29BUUpDUTNUN3NfVWRtQjN1Q3JJbDNQdWIxT2tmeTBuRFlja2k3ZkJmbnNLM25LdVNiZjl3ZVVVTXVnS1lJZw?oc=5>) 

---

📌 **KnowBe4 study: spear phishing attacks up 41% as hackers shift to targeted attacks and abuse legitimate AI platforms - iThome**

KnowBe4 reports a 41% increase in spear phishing attacks, with attackers shifting toward precise targeting and abusing legitimate AI platforms.

**Reference:** [KnowBe4 最新研究：魚叉式網路釣魚攻擊增加 41%，駭客轉向精準攻擊與濫用合法 AI 平台 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5Eb01VZXB3LXI2LXd2RS1pYXQ1LV9VZ3Vub3lyUTd0SUhTSmhPdmpWa2xYRTNGejd5Qm5yYWJiejI3YWVWek5NbktSRQ?oc=5>) 

---

📌 **pCloud cloud service platform password manager hit by cyberattack, some user email addresses leaked and abnormal logins observed - iThome**

pCloud's password manager service suffered a cyberattack, resulting in some user email addresses being leaked and abnormal logins detected.

**Reference:** [雲端服務平臺pCloud密碼管理器遭網路攻擊，部分使用者電子郵件地址外洩並出現異常登入 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5Fam5jV0M2MVdaMnhnOVotU194dkgwc3ZUSGFDMmhyU1FFN2JWbUExS0hQNjNSS3pmYVlXX18wcHg5M014TlYxSThnVEZmQQ?oc=5>) 

---

📌 **Google to Let Users Stop AI Training on Their Data Without Losing Search History**

Google is introducing a granular setting allowing users to opt out of AI model training on future Search services activity while keeping Search Services History enabled, rolling out globally over the coming months.

**Reference:** [Google to Let Users Stop AI Training on Their Data Without Losing Search History](<https://thehackernews.com/2026/12/google-to-let-users-stop-ai-training-on.html>) 

---

📌 **Deepfake technology - iThome**

iThome reports on deepfake technology.

**Reference:** [深偽技術 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTFBjS3FmNklyUGo4V0psQUdCcThmaThfWU5wQ2dmUklUc2hULWVrQzlJUVkyNW9FYjN0U1cwczJ1TklRUDlCR2d4X1dsMVc4QUtodEdFRk9LY3FYWlFVOFRXbjEySDA1djhKY09aaUN1VzkxWnVab0E?oc=5>) 

---

📌 **21 international cryptography experts form independent review group CIRG to help address risks of cryptographic mechanisms being compromised - iThome**

iThome reports that 21 international cryptography experts have established the independent Cryptography Incident Review Group (CIRG) to assist in responding to risks where cryptographic mechanisms are compromised.

**Reference:** [21名國際密碼學專家成立獨立審查小組CIRG，協助因應密碼學機制遭破解的風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBTMmVmeExrZFUxZHhUQUVaeXl3MHVfcTJJY2Z4ajB2ejdoQ3lRYW9yQ004LWdQbHJhZGJKdU96dEl1bUJiQmRfRjhpM2dJQQ?oc=5>) 

---

📌 **Anthropic finally reveals bombshell AI cybersecurity news — here’s what it means - New York Post**

The New York Post reports that Anthropic has revealed significant AI cybersecurity news.

**Reference:** [Anthropic finally reveals bombshell AI cybersecurity news — here’s what it means - New York Post](<https://news.google.com/rss/articles/CBMitwFBVV95cUxONE1oWDBLLUZnQ1pGbnZFdWZBYkdzUFNDcjNocUNqOVd5YjRCenJPcl9xdVp0aUtxTURjNG03MmVSUUI5Q2hWNHI0NS1pQTI4R1hmb3BmRWVkaGxkZjM1dnhPX05HWndRbmZiQ1lxc0V3QmRINXp2ZnlTRWpmNFh5SXRzaWZ0WmRIVmRrMzZQUnpBTTJvOTlIdGQ4MER1dzhodFZZQmVicDM0bHhWeDB0UHdqU3JaWXc?oc=5>) 

---

📌 **JVN: Multiple vulnerabilities in Apache Struts 2 (November 2026)**

JVN reports multiple vulnerabilities affecting Apache Struts 2, dated November 2026.

**Reference:** [JVN: Apache Struts 2における複数の脆弱性（2026年11月）](<https://jvn.jp/vu/JVNVU91472227>) 

---

📌 **HPE launches mission-critical systems with real-time analysis and enhanced data protection - iThome**

iThome reports HPE has launched mission-critical systems featuring real-time analysis and enhanced data protection.

**Reference:** [HPE推出具備即時分析與強化資料保護功能的關鍵任務系統 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBaN0ljaDFyckpyQ1VjaUtYMXRPMGhkTHliVG5QZ2Z2U2V2Ni11eUo3ZElQU29Danc1RVU4LTFoSlVycFJ4Z2hIaWxPOA?oc=5>) 

---

📌 **60 government agency security audits reveal four major areas and six deficiencies, IoT security configuration issues most common - iThome**

iThome reports that security audits of 60 government agencies identified six major deficiencies across four areas, with IoT security configuration problems being the most widespread.

**Reference:** [60場機關資安稽核揭露四大面向六大缺失，物聯網安全設定問題最普遍 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9WS1h6dzVib0lrM3JmellSWWtZVkpzbzJ3NUQ1ZDFjQ04wUUIxLWppaDZyNXh2Zm1aQ2RyMXJ2SnNLVnVMa0Y0dnJQRmlnUQ?oc=5>) 

---

📌 **Anthropic Says Claude Found Flaws in Post-Quantum Encryption Standards, No Imminent Threat - TradingView**

TradingView reports that Anthropic says Claude found flaws in post-quantum encryption standards, though it poses no imminent threat.

**Reference:** [Anthropic Says Claude Found Flaws in Post-Quantum Encryption Standards, No Imminent Threat - TradingView](<https://news.google.com/rss/articles/CBMi5wFBVV95cUxQekp5ZWh1T1RBUU9HMXN3QjB3ZFhwLXJDVEU1MVllVC12aW12LWFZTHU1b05jMEJic3NodTZIWlMzZHpVdE9scUFJTnFwemFsWkZWSGllVzl2TjV0SGNLUGRVX0dScXJVczc1ME5CV0p0RzZqOEhmYllFYjhTUnZ4T1hFdThCUmwwRmtqQldnXzQzb01DZWNYdV95QmFBM01nQng0Tjl4Qm5kTFhOX0FPN2lpWnZVUHpnUUU2cHJaNXVuM3RGNm9kYlF2Mm1MUUNuUUN4bWtKeHB3NlpMTUEwY0s4T2dwYkk?oc=5>) 

---

📌 **Tool integration difficulties and poor security incident detection are the main challenges enterprises face in using threat intelligence - iThome**

iThome reports that difficult tool integration and weak security incident detection are major challenges for enterprises using threat intelligence.

**Reference:** [工具整合不易、資安事件偵測不彰成為企業運用威脅情資的主要挑戰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBMSnNoRnA1QjktR082NENsM2hhd01nZ3lEaVRneE1FalV1eFdCRTY2VXhyclVIRnh5UjR6RFJoRE51NEwybTdaOUFHLUJldw?oc=5>) 

---

📌 **Anthropic's models uncover potential cybersecurity weakness - DW.com**

DW.com reports that Anthropic's models have uncovered a potential cybersecurity weakness.

**Reference:** [Anthropic's models uncover potential cybersecurity weakness - DW.com](<https://news.google.com/rss/articles/CBMilgFBVV95cUxPR3J4a1dNTnBoR0FmN2w0ZjllN2xGclJYVFF2cTc3LUM5TTZrMm1wYUFYUmxsdjlHdlctYTJQRjg4U1hDSDlOS0ZLRmZHU3E1Z0VrZFBwOTgwWHBuSHBXQ1prbzZNYlJTX2xfWU9RaDRaZXBKUnBVRUxsQkV0OWV2OEx6cElQeVNYWk5HVGc3dElZYTc3VFHSAZYBQVVfeXFMTmRHdUFXZWZHemNtNW5PcUVHdVIxOEUtWFRmSDNMUWR6aERoN3hxN2Fma2tiTVBZREwxNHlRRURFWnMtcnp2SnRyaVpNV29DTWZIMTlNMWs5RWZpN1lfUUtiRXhPS2RjQ1RnS3J1dElKMk5YSjVXYlBPZDlHREFKcTBfZ1NYUU0yaktfYTBicFh2TjU5cVpB?oc=5>) 

---

📌 **Berkeley Branch - iThome**

iThome reports on a Berkeley Branch item in a headline-only feed.

**Reference:** [柏克萊分校 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxPd2R1Z3Zhbi1tQ2h0T1MzcGNRQkxUbkNUYXNIWjZEOU80T2YxcEV6X3BsVFZxVVRwLUtuQ3dfS3JCN2ttMzc3RzV6OEJKR3lYN0lENjZWTDc0bGdVUmZBRFFQOVVBMzctaWRGYkxjUWczUmZZdjBibVZNWWc1a1RGN1BR?oc=5>) 

---

📌 **Three Major Telecom Operators Officially Launch 5G SA Standalone Networking Service! Supports SUCI Encryption and Network Slicing - iThome**

iThome reports that Taiwan's three major telecom operators officially launched 5G SA standalone networking services supporting SUCI encryption and network slicing.

**Reference:** [電信三雄正式推出5G SA獨立組網服務！支援SUCI加密及網路切片 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA2VFpkRkszTjBJUlVjdDl5dEtDN2I2bHRBMWxsbFJjbFBxMHJhWEE1ZmZkb2xERXhwNEs5RkJvSEFVTlFKWFhEWTVIdnJrUQ?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261201-1-1796143498150 -->
