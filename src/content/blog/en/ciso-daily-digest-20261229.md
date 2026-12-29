---
title: "CISO Daily Digest: Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Hack and More (20261229)"
description: "This week's security reporting covers an actively exploited iPhone zero-day in MobileBackup, a Coinbase platform exploit resulting in corporate fund theft, a W3C breach exposing credentials and internal data, a Citrix Endpoint Management cloud breach tied to an Apache Axis flaw, and a year-long anacron backdoor affecting Ubuntu and Kali Linux."
pubDate: 2026-12-29
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Hack and More

Apple has patched an actively exploited iPhone zero-day tracked as CVE-2026-145459, which impacts MobileBackup and could allow arbitrary code execution when processing a maliciously crafted SQLite database; Apple said it may have been exploited in sophisticated attacks against specific targeted individuals on iOS versions before 27.3, and credited Maddie Stone of OpenAI and Bill Marczak of Citizen Lab with the discovery.

Coinbase confirmed a Christmas Day platform exploit in which threat actors stole corporate funds through a deposit processing bug that facilitated withdrawals; blockchain analytics reported over $86 million in suspicious withdrawals from 40 wallets, while Coinbase stated no customer funds or systems were accessed and that the bug has been patched.

The W3C disclosed a breach between December 19 and 20, 2026, in which an unknown actor exploited a critical RCE vulnerability in the Nu HTML Checker to access account password hashes, internal databases, emails, confidential documents, source code, system configurations, and internal communication credentials, with the attacker searching stolen mail for payment, banking, and cryptocurrency terms indicating a possible financial motive.

### 📌CISO Impact

- **Prioritize emergency iOS patching for high-risk users —** CISOs should accelerate iOS and iPadOS updates to versions addressing CVE-2026-145459, especially for targeted individuals, since Apple confirmed active sophisticated exploitation of the MobileBackup zero-day.
- **Treat Citrix Endpoint Management credentials as exposed —** Customers should rotate API keys, access tokens, certificates, directory credentials, and policy-distributed Wi-Fi and VPN passwords, and review enrolled devices for unrecognized activity since December 24, 2026.
- **Validate Linux package integrity for anacron —** CISOs running Ubuntu 26.10 or Kali Linux should verify anacron package sources and integrity, apply available remediation, and assess whether root-level backdoor access may have already occurred.

**Reference:** [⚡ Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Hack and More](<https://thehackernews.com/2026/12/recap-iphone-0-day-halo2shell.html>)

---

## Active Threats This Week

📌 **Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation**

Citrix disclosed that an attacker exploited CVE-2026-90436, a known Apache Axis 1.4 flaw, to compromise a Citrix Endpoint Management cloud server and copy customer data, affecting some customers but prompting credential-rotation advice for all cloud customers.

**Reference:** [Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation](<https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html>) 

---

📌 **Linux scheduling tool anacron backdoored for up to a year, affecting Ubuntu 26.10 and Kali Linux, allowing attackers to obtain root privileges**

iThome reports that the Linux scheduling tool anacron was implanted with a backdoor for up to a year, affecting Ubuntu 26.10 and Kali Linux, and enabling attackers to obtain root privileges.

**Reference:** [Linux排程工具anacron遭植入後門長達一年，波及Ubuntu 26.10及Kali Linux，攻擊者可藉此取得root權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBUemNSdmRjZHNfV2RQeHVia1hKYlJ2WlkwQXk3ajhTQlBzSkdwVFU1V2J0eVMzYTU5clN1djRKU1JxTHQ1WXc1blgtOWR0UQ?oc=5>) 

---

📌 **React2Shell attacker steals LiteLLM master key and creates virtual key with $1 million budget**

Researchers disclosed two campaigns compromising LiteLLM deployments to steal AI provider credentials. Lupovis traced one intrusion from a Turkish company’s compromised Next.js front end through its Kubernetes cluster to the LiteLLM master key, then to a fraudulent virtual key with a $1 million budget used against the LiteLLM\_CredentialsTable via CVE-2025-55182 originating from 172.86.86\[.\]97. A second campaign exploited internet-facing LiteLLM gateways through a patched SQL injection flaw, CVE-2026-42208, from 15.235.119\[.\]50, extracting encrypted credentials character by character. Lupovis also observed an MCP command execution attempt from 39.43.191\[.\]75 on December 21, 2026, consistent with CVE-2026-42271, an actively exploited LiteLLM command injection flaw. Shodan data from that date counted 7,795 internet-facing LiteLLM hosts, mainly in the U.S., China, Germany, Singapore, Japan, and India. Separately, Broadcom reported an unsuccessful campaign from October 10 to 16, 2026, from 192.255.229\[.\]92 targeting LiteLLM proxies and MCP interfaces with SSRF, MCP code injection, SQL injection, and AWS metadata theft, with 399 requests issued at median 44-minute intervals under the Mooncrack client name.

**Reference:** [React2Shell Attacker Steals LiteLLM Master Key, Creates Virtual Key With $1 Million Budget](<https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html>) 

---

📌 **Hackers backdoor nine AdalFlow releases on PyPI with stealer that survives uninstallation**

Unknown actors uploaded nine backdoored versions of the AdalFlow Python library—1.1.5 through 1.1.13—to PyPI over two hours on December 24, 2026, while version 1.1.4 remains the last clean release. The packages, unrelated to the official AdalFlow GitHub repository, execute a credential stealer on import, downloading a second-stage payload that harvests AI API keys, cloud credentials, SSH keys, browser data, cryptocurrency wallets, Discord tokens, project files, and shell history, then exfiltrates to attacker-controlled domains. Persistence is installed via a zzzzz\_adlrt.pth file in site-packages, a systemd service, cron jobs, and PAM modifications, allowing operation even after package removal. SylphAI also quarantined adalflow-runtime and adalflow-common on PyPI. Affected organizations should pin AdalFlow to 1.1.4, inspect for persistence artifacts, audit external C2 connections, isolate affected hosts as compromised, and rotate all reachable credentials.

**Reference:** [Hackers Backdoor 9 AdalFlow Releases on PyPI With Stealer That Can Survive Uninstallation](<https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html>) 

---

📌 **PaperCut ships urgent patches after attackers chain up to four flaws for remote code execution**

PaperCut released NG 26.0.8 and MF 25.0.15 addressing seven vulnerabilities, including two critical flaws, after confirming a small number of targeted attacks involving chained exploitation for remote code execution. CVE-2026-160619 (CVSS 9.2) enables unauthenticated remote code execution through Java deserialization in MF integrations when an attacker can place a crafted file in a sensitive location; CVE-2026-160620 (CVSS 9.2) allows privilege escalation in NG and MF when a registered username normalizes to an administrator’s name. Other flaws include CVE-2026-160621, CVE-2026-160616, CVE-2026-160617, CVE-2026-150054, and CVE-2026-160618. All NG and MF versions on Windows, Linux, and macOS are affected; Hive, Pocket, Mobility Print, and Print Deploy are not. PaperCut advises patching immediately, checking all installations—including upgraded and non-internet-facing servers—for compromise indicators such as unfamiliar accounts, unexpected .jar files, modified logs, service restarts, and outbound connections to 89.124.117\[.\]240. Patching alone does not remediate existing compromise; suspected breaches require rebuilding from clean pre-incident backups. Older 24.x branches receive no fix and should move to 26.0.8 after verifying upgrade requirements. The vendor described the activity as AI-assisted and credited Aharon Shuvax, Ismail Kamran, Anthropic’s Threats team, and Attack Delta.

**Reference:** [PaperCut Ships Urgent Patches After Attackers Chain Up to 4 Flaws for Remote Code Execution](<https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html>) 

---

📌 **Researchers Discover Anthropic's Claude Desktop App Secretly Scans User Computers For Hardware and Security Information**

LinkedIn reports that researchers discovered Anthropic's Claude Desktop app scans user computers for hardware and security information.

**Reference:** [‼️ Researchers Discover Anthropic’s Claude Desktop App Secretly Scans User Computers For Hardware and Security Information - LinkedIn](<https://news.google.com/rss/articles/CBMiiwFBVV95cUxNUlR1SF9HQnZoQnpBcEZ1Wm5scExJV3U1U1FoM0RiV0piZUdJUVFuaFVyU0p1ck9nWHhSSm9vbEpmZGUyTldYLU1NM0hFcU9JSWJ1allMaklZVnliVE9XRjQwV1hubkY5TzdLNTJQV0ZfRk5YLTZSVVlpazIwSlprS2RvOFpBNnFhbVA4?oc=5>) 

---

📌 **mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server**

The Hacker News reports that attackers are exploiting a mailcow SOGo flaw allowing unauthenticated file reads inside the SOGo container, potentially exposing every mailbox on a server through SOGo's internal Dovecot master credential. mailcow released version 2026-12b to fix it; versions 2026-12 and 2026-12a remain vulnerable despite shipping the same SOGo 5.12.14 version. Until updating, administrators can disable SOGo with SKIP\_SOGO=y or apply three nginx request-uri blocking rules. The flaw has no CVE yet, and no victim counts, indicators, or confirmed mailbox access were provided.

**Reference:** [mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server](<https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html>) 

---

📌 **VMware vCenter Critical Vulnerability Exploited Five Days After Disclosure, Attackers Steal Over 1,500 SSO Directory Records in 69 Seconds**

iThome reports that attackers exploited a VMware vCenter critical vulnerability five days after disclosure, stealing over 1,500 SSO directory records in 69 seconds.

**Reference:** [VMware vCenter重大漏洞公開5天即遭利用，駭客69秒竊取逾1,500筆SSO目錄資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5VNGNhRHk1cGhCSlVIOWZ1RzN3ejJsajM0Skt0T0VMWFUydkN4X05UYzNSRlJlVFVZdHZqM3VEbWgtUUI0R1dOcE8wYTUxQQ?oc=5>) 

---

📌 **Anthropic withdraws Claude fraud-prevention test amid privacy concerns, says data will be deleted**

The Economic Times reports Anthropic has withdrawn a Claude fraud-prevention test due to privacy concerns and says the data will be deleted.

**Reference:** [Anthropic withdraws Claude fraud-prevention test amid privacy concerns, says data will be deleted - The Economic Times](<https://news.google.com/rss/articles/CBMiiwJBVV95cUxNS3hUaWFsVTBXcXgyVk9lMFp3NEFQSVlaN3B3ZlZ1dVRIWERpVnFsc0pFY3JuclVFd3BabGVOVFF4LW15dU45UzRzM1loc1lxbW5leFM1ZHRQck9Od3EtRDhfOUdOcjFjU0pJRmZWZ0UtSXM5MVNBQnktMUwyWEtaMDNrbGQ3bEZiVE1uMXFvdEhVOGNfWTFfQmktWFdmajBxRFJMaUJaR0Z5OHg0REtkQmZzY1RRVWlUUUMtemlTVGRqOV9Vc0tSczNmLWZ6eGYzZFRNZVZkNVVtWllDajZ6MmhjU2d6ckRpdFVUckxYV1VWclphNVJCOHFxNnRnM29WSEVxcHg3VnJ3QmvSAZACQVVfeXFMTVVMX2tSTVhUbUdDbnhXS2hsYmpsUlBpdXFBam5Mc1pwbUR6bk5YOWtnV3c0eThKblVYdDcteExKakVTcjVhdmUzSzFfSVdUbVFuOHA0d2N4RDBwZ09xZExXWEpCT1pqcHRDa09McnpabThTYlpucTczYy1PUXl0NzhlN2t3QUpTdHl3bVhvYW5uX3dzOVpybDdCZ1pUZFJudkFKQUhaSVFfTElUSTc0M0NtOFRmX0JaX1JIckN6Ri1CVl9TRVd2aHd5OGFjTVgweW9QY25pNEdsU0hyb1FkaGpRaUdocXNXaWRLRTFReHBMWHdSclRrTHVpR2ROWTJmekd1ZWljOVhUZm9uVmhPNGo?oc=5>) 

---

📌 **New BunkerBuster Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules**

Ikotas Labs disclosed CVE-2026-157642, a Linux kernel IPv6 firewall bypass that lets public internet traffic reach services blocked by local firewall rules by confusing connection-tracking reassembly about destination ports. The demonstration stopped at SSH's password prompt and no exploits have been reported. Fixed kernel releases include 6.6.166, 6.12.123, 6.18.69, and 7.3.10, while Ubuntu, Debian, RHEL, and Amazon Linux have not yet shipped stable fixes. Red Hat advises disabling IPv6 where unnecessary as a temporary mitigation, noting it breaks dependent applications and container networking.

**Reference:** [New "BunkerBuster" Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules](<https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html>) 

---

📌 **A Defensive Framework to Mitigate Agentic Attacks**

The Hacker News published a contributed framework from CTM360 founder Mirza Asrar Baig describing how AI agentic offensive frameworks conduct machine-speed intrusions against old weaknesses. The article outlines CTM360's Agentic Defense Baseline, eight behavior-based rules implemented at the edge across products such as Cloudflare, AWS, Azure, F5 BIG-IP, Akamai, Imperva, NGINX, Apache, HAProxy, and IIS, plus attack-surface reduction steps like removing undocumented APIs and forgotten staging sites.

**Reference:** [A Defensive Framework to Mitigate Agentic Attacks](<https://thehackernews.com/2026/12/a-defensive-framework-to-mitigate.html>) 

---

📌 **Zero-day vulnerability found in HaloPSA ticketing and professional services automation platform; attacks observed**

iThome reports that a zero-day vulnerability in HaloPSA has been disclosed with active attack activity already observed.

**Reference:** [工單與專業服務自動化平臺HaloPSA遭揭露零時差漏洞，已出現攻擊活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA2R1VJelZUaXlkMkpnSmt6V3czdE1KLUhrVDEwdnRQeEFUVFk0UzFpR2ljVzMya3dsYnFHbkt0NUlsQWZpalVUbW1lXzR0dw?oc=5>) 

---

📌 **Failed attack on Curve Finance costs hacker $63,000**

Xakep reports that a failed attack against Curve Finance cost the hacker $63,000.

**Reference:** [Провалившаяся атака на Curve Finance обошлась хакеру в $63 000](<https://xakep.ru/2026/12/28/curve-failed-attack>) 

---

📌 **CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo**

The Hacker News reports on the CryRaster malware campaign, which uses three npm packages (raster-svg, raster-decode, and raster-run) to distribute CryBound RAT. The packages were removed from npm. raster-svg embeds an encrypted 64 MB Windows installer in an SVG metadata block; raster-decode decrypts it; raster-run launches it. The signed installer delivers an Electron app that performs sandbox checks, contacts breakingxz\[.\]lat to fetch a key, decodes lib/cry.bin, then downloads cry\_advanced.dll from artxz\[.\]lat. The Advanced CryBound RAT, offered as malware-as-a-service from $80 per month, supports 38 remote commands via C2 endpoints and can steal Discord secrets, browser passwords and cookies, data from eight cryptocurrency wallets, stream screen/webcam/microphone, and run PowerShell commands. One command displays a fake PIX payment screen. The packages were published by lofy0001 using an Apple Hide My Email address, with possible links to LofyGang, a Brazilian group previously tied to malicious npm packages targeting Minecraft players. Users who installed the packages should remove them; if the installer ran, treat the Windows host as compromised and change Discord passwords, rotate browser credentials, sign out of sessions, and move cryptocurrency to a new wallet.

**Reference:** [CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo](<https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html>) 

---

📌 **Unauthorized access to cloud learning management platform Blackboard LMS causes approximately 40 hours of global service disruption**

iThome reports that Blackboard LMS was accessed without authorization, disrupting global services for about 40 hours.

**Reference:** [雲端學習管理平臺Blackboard LMS遭未經授權存取，全球服務中斷約40小時 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5TbEM0T3RyLUZGRTJrYm9ONTBmRlFlLXdZeFNyT05YOUdxQm9hOEg2NnBXemxDSWtMWGdKVlZiRXE0Mi1OV1RGTTFZckZKUQ?oc=5>) 

---

📌 **Lava**

iThome reports on Lava.

**Reference:** [Lava - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE0zUE5WWjhpVFYtNzczOVh0ZUV4RmdVOWZZR1ZmM1Izb1pJbmZWVWstTC0wd2xRckpuamF2dnBnLXdsazM1ejdVcy1BRQ?oc=5>) 

---

📌 **More than 50 payment providers in China reportedly compromised, hackers manipulate bank and enterprise direct interfaces and steal millions of yuan**

iThome reports that more than 50 payment providers in China were compromised, with attackers controlling bank and enterprise direct connection interfaces and stealing millions of yuan.

**Reference:** [中國逾50家支付業者傳遭入侵，駭客操控銀行與企業直連介面，盜走數百萬元人民幣 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE44aXVuMHdhOTZ5VHR2NENfZllXZ2ljSzVIYWMxVk5SX1NwZk9Qczc0OGZwc1pNUmo2MnJPZzFxOExrSnRyS2dNczBkanhQZw?oc=5>) 

---

📌 **iOS exploit chain compromises global news websites, nine media outlets implanted with malicious code**

iThome reports an iOS exploit chain used to compromise global news websites, with malicious code implanted on nine media outlets. The report is headline-only, so compromise scope, affected regions, timing, and customer impact are not confirmed.

**Reference:** [iOS漏洞利用工具鏈入侵全球新聞網站，9家媒體遭植入惡意程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE12TDRwVVp0bUk2WllsdkNtNmJGa3ZCcEVYNTFUNFFoTFRteE4yQXRwaGpaS3ZuTUoxWWdFNHloMXZ1TDBXY1V6THNBblRRZw?oc=5>) 

---

📌 **Hackers exploit CVSS 10.0 ByteDance UI-TARS flaw still unpatched in 3 npm packages**

The Hacker News reports active exploitation of CVE-2026-81735 in ByteDance UI-TARS, a missing-authentication flaw allowing arbitrary command execution as the server user. Pluto Security found ByteDance patched GitHub but never ported the fix to npm; vulnerable versions remain in mcp-http-server 1.2.4, @agent-infra/mcp-server-commands 1.2.29, and @agent-infra/mcp-server-filesystem 1.2.29. A related DNS rebinding flaw, GHSA-h392-jwjc-v348, CVSS 9.6, can reach localhost MCP servers. Both flaws remain unpatched as of writing, and VulnCheck has added CVE-2026-81735 to its KEV catalog amid active exploitation efforts.

**Reference:** [Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages](<https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html>) 

---

📌 **CISA warns of active attacks exploiting SonicWall, Movable Type and Rocket Software flaws**

CISA added three actively exploited flaws to its KEV catalog: CVE-2026-152654, CVSS 9.8, an authentication bypass in SonicWall SMA 1000 appliances that could allow remote configuration reads, security setting changes, and OS takeover if SSH is reachable; CVE-2026-139968, CVSS 9.3, code injection in Six Apart Movable Type permitting unauthenticated arbitrary Perl code execution, which Six Apart says it has observed being actively exploited; and CVE-2026-155261, CVSS 7.0, missing authentication in Rocket Software Rocket Terminal Emulator Web Edition that can be abused as a proxy for TCP connections via WebSocket. Rocket urges RTE Web customers to update to 10.3.1.5 and change stored mainframe credentials. FCEB agencies must patch by December 31, 2026.

**Reference:** [CISA Warns of Active Attacks Exploiting SonicWall, Movable Type and Rocket Software Flaws](<https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html>) 

---

📌 **GitHub Push Protection Adds Three Types of Anthropic OAuth Credential Detection to Prevent AI Service Authorization Token Leakage**

iThome reports that GitHub push protection now detects and blocks three types of Anthropic OAuth credentials, aiming to prevent AI service authorization tokens from leaking through code pushes.

**Reference:** [GitHub推送保護新增3類Anthropic OAuth憑證攔截，防範AI服務授權權杖外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LMmdKbE5xNy11WWsyZVBqRmdMQmt0ajByeEw3YmJEVnQ2dWNEb0lQSnJRcm9KVFZQMFBUQWQxN2w3dzgwY3p4dG5vc3J1Zw?oc=5>) 

---

📌 **Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers**

Halo has disclosed limited exploitation of the Halo2Shell zero-day in unpatched self-hosted HaloPSA PSA servers, with at least one organization impacted as of December 28, 2026. Hosted instances were patched and show no evidence of compromise. The flaw lets unauthenticated attackers obtain admin API keys, reset admin passwords, and execute commands as SYSTEM by abusing SeImpersonate and an MCP management service COM object reference trick. Huntress reports the published proof of concept can create an admin API key, reset an admin password, and run programs on the server; incident activity began December 27, 2026, and was contained before progressing further. Halo urges self-hosted customers to update to versions 2.250.115 stable and 2.264.9 beta, preserve logs and take database backups before upgrading, isolate suspected hosts, review SQL Server permissions, disable xp\_cmdshell, and run compromise checks even on patched systems because upgrading does not remove an already-present attacker.

**Reference:** [Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers](<https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html>) 

---

📌 **Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One**

Lantern’s December breach exposed Android and Linux signing keys. The Android direct-download APKs, including a Sunday test build, remain signed with the exposed key because installed apps only accept updates signed by their trusted certificate and no migration has shipped. Google Play submissions now use a replacement key; Play rejected bundles signed with the old key. Windows, macOS, and iOS build keys are not named in breach records. The Linux repository key and Spark module signing key were rotated last week, but direct-download users still face risk because whoever holds the exposed Android key can sign a malicious update accepted by existing installs. No altered installer or public evidence of key misuse has been identified. The download bucket briefly accepted anonymous writes until December 19, though no link to the intruder is established. A forum account says user email addresses, account IDs, subscription status, language settings, and first and last use dates were copied; no user count, passwords, or payment details are mentioned. No public incident report has been issued.

**Reference:** [Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One](<https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html>) 

---

📌 **Blackboard LMS - iThome**

iThome reports on Blackboard LMS.

**Reference:** [Blackboard LMS - iThome](<https://news.google.com/rss/articles/CBMiWEFVX3lxTE4weDdfS1d3M3QtWDVFNWZpeHRMT1BMeDh5YzJoeFZfYmJXWTNIaWhhdHRyRHNsSmU4eGtxOVB3OVVkRGplQW5vcEpsSW5WSlU5TXliY2VCOTU?oc=5>) 

---

📌 **Proxmox VE patches major console vulnerability that could allow container users to obtain underlying host root privileges if not updated**

iThome reports that Proxmox VE has patched a serious console vulnerability; unupdated systems may allow container users to gain root privileges on the underlying host.

**Reference:** [Proxmox VE修補重大主控臺漏洞，若未更新可能導致容器使用者取得底層主機root權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE52d3FDSFpUU0xQTmlPdHM2ZUt3Z0lDRHR2RnNuMWpncm9kQ3ViMk9vZlNaT1hIRXpNdkVHVm9wSmtCc2VVRjY0cm5wbmFBUQ?oc=5>) 

---

📌 **Windows 11 and Windows Server reportedly have unpatched SMB signing vulnerability that attackers may exploit to tamper with file-sharing traffic**

iThome reports an unpatched SMB signing vulnerability affecting Windows 11 and Windows Server that could allow attackers to tamper with file sharing traffic.

**Reference:** [Windows 11與Windows Server傳出尚未修補的SMB簽章漏洞，攻擊者可能藉此竄改檔案分享流量 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9sR1JxNlZBRmpDMHlSVVAzRlhnX09ERXpXV0gxM05hRU1weGNSc2tBVTFoOUNLU21GZGRwLWwyYVVCakZJdklzS2g0Vnp0dw?oc=5>) 

---

📌 **Claude users are canceling in fury over Anthropic's hidden tracking tool**

Axios reports Anthropic ran a hidden tracking tool called Umber Finch on fewer than 10% of Free, Pro, Max, and Ultra desktop accounts from December 15 to 27, excluding Team and Enterprise accounts. The software could check security settings, screen lock status, drive encryption, antivirus settings, unique computer IDs, and keystroke, click, scroll, and mouse movement counts within Claude over five-second periods without requiring an app update or offering an opt-out. Anthropic says the tool has been removed from the latest Mac and Windows app versions and that collected test data is being deleted.

**Reference:** [Claude users are canceling in fury over Anthropic's hidden tracking tool - Axios](<https://news.google.com/rss/articles/CBMihgFBVV95cUxQTWh6MERXandLRWtJY0JUOC04X2hYS0lZT2xZbkE2NzFQeHVleHdSc0Q5R1lWd2dyQXhSTTBxLXphbFZsSXdsbW5NRnBDcTg0R0k2WWwwV1JzaGZyTVZmZklqaVcwblJJVnNHNXNueWRpVUE4b2NZXzBSUGRMTE5nelRqQndfUQ?oc=5>) 

---

📌 **Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code**

Livewire has patched a critical unauthenticated remote code execution flaw tracked as GHSA-cj62-77f8-5j8p, affecting versions 4.3.2 through 4.4.13 and fixed in 4.4.14. The vulnerability stems from unvalidated external input used to dynamically load or invoke classes, methods, or code through reflection, potentially exposing APP\_KEY and configuration, reading database records, and executing arbitrary PHP code. Any Livewire component using the WithPagination trait is affected, including components behind open registration, with no special configuration required. Livewire credits @lukmanazri and @vicevirus for the report, says there are no known workarounds other than updating, and makes no mention of in-the-wild exploitation.

**Reference:** [Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code](<https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html>) 

---

📌 **Critical bug in MongoDB Ops Manager allows administrator password reset**

Xakep reports a critical vulnerability in MongoDB Ops Manager that allows administrator passwords to be reset, tracked as CVE-2026-155101.

**Reference:** [Критический баг в MongoDB Ops Manager позволяет сбрасывать пароли администраторов](<https://xakep.ru/2026/12/29/cve-2026-155101>) 

---

📌 **Google Bans Use of Gemini to Crack Encryption Following OpenAI and Anthropic**

Google is rolling out safeguards in its latest Gemini models, Carbon and Neon, to prevent their use in breaking widely used cryptographic schemes, weakening cryptographic hardness assumptions, or reducing computational complexity gaps that affect cryptography. The company updated its Generative AI Prohibited Use Policy and expects the guardrails to affect only a limited number of requests while preserving access for defensive security, education, research, post-quantum cryptography work, security reviews, and codebase improvements. Anthropic and OpenAI have introduced similar curbs, and concerns about AI-assisted cryptanalysis have prompted some organizations to accelerate post-quantum migration timelines, including WhatsApp’s rollout of quantum-resistant encryption.

**Reference:** [Google Bans Use of Gemini to Crack Encryption Following OpenAI and Anthropic](<https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html>) 

---

📌 **AI Gateway LiteLLM Targeted as Attackers Exploit React2Shell and Other Flaws to Steal AI Model API Keys**

iThome reports that attackers are targeting AI gateway LiteLLM and attempting to steal AI model API keys by exploiting vulnerabilities including React2Shell. As this is headline-only evidence, customer impact is conditional and practical remediation depends on the full advisory.

**Reference:** [AI閘道LiteLLM遭到鎖定，攻擊者利用React2Shell等漏洞企圖竊取AI模型的API金鑰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9lTXp6WjFseWsxcGl1NERIZDUxQ2NfclBXWk9oc1RQTmlRWWFfUmRrNzJnRXZZa3BGTDNTZEtjRVFZek1BV0lMNk53dTJXdw?oc=5>) 

---

📌 **Users Find 'Spyware' in Claude Desktop; Anthropic Calls It a Test**

Decrypt reports that users discovered software characterized as spyware in Claude Desktop, which Anthropic described as a test. As this is headline-only evidence, the scope and customer impact remain conditional pending further details.

**Reference:** [Users Find 'Spyware' in Claude Desktop. Anthropic Calls It a Test - Decrypt](<https://news.google.com/rss/articles/CBMigwFBVV95cUxPcmJSR2pab0tiNm5hNUU2ZUNCRTRhRHJNc1dOdXFNVU11TVJFU0NGNFZ1WGJOQlZmb1ljWXdkNk1qTHg5cjRkZkU2QXRTS1Q3M0NOUVVMMEt1bWZBSXRHYTNsTUhqeDQ2Y0N4NWl5eloyTkNZaWR0Z2N0bjNEYXdYZWhRVQ?oc=5>) 

---

📌 **Electrolux Australian retail website injected with malicious script, nearly 18,000 customers' credit card information at risk of exposure - iThome**

iThome reports that a malicious script was implanted on Electrolux's Australian retail website, potentially exposing credit card information belonging to almost 18,000 customers.

**Reference:** [伊萊克斯澳洲零售網站被植入惡意Script，近1.8萬名客戶信用卡資訊恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9DMzlhYktxTWZWN1pLV0NnUkRqM0ZTYi10Wmc4c20wT2RwQTJ3RHFlcUJZOG5ZMjYxcUcyLTRBbVVSdktyd21vd3cyWUpzQQ?oc=5>) 

---

📌 **Anthropic's push to catch Claude resellers sparks privacy backlash - Business Insider**

Business Insider reports that Anthropic's effort to identify Claude resellers has triggered concerns over user privacy.

**Reference:** [Anthropic's push to catch Claude resellers sparks a privacy backlash - Business Insider](<https://news.google.com/rss/articles/CBMilAFBVV95cUxNbHlSQ0taN2RfRkxQTDJaTXNPSS0zbkFsQXZUM2xKbGtDZXJnUGVodk5wdEx6a0FjeUIzREJNNVotSnp1UHRvWnlCTnktUFpjaU5XQkdGaDhYN2JkSmt3Ymxlc3hvVUYyTjNOMGthTlhWT3dMODFvNU15RC1zT0EyYmJjWVpBQ3g5V0dyajV2aUk2T1Ja?oc=5>) 

---

📌 **Anthropic Faces Claude Desktop 'Spyware' Backlash, Says Hidden Tool Was Account-Abuse Test - bloomingbit**

Bloomingbit reports that Anthropic faces backlash over alleged spyware in Claude Desktop, stating that a hidden tool was part of an account-abuse test.

**Reference:** [Anthropic Faces Claude Desktop ‘Spyware’ Backlash, Says Hidden Tool Was Account-Abuse Test - bloomingbit](<https://news.google.com/rss/articles/CBMiVEFVX3lxTE13LXlZeEVkb1RGeUY3MTFVOWx6alIwSHB6eHRZeDkyLUJKWEVtZzE0Rms3Q1RVSFZTbkp4TGQ4QTN3TmtMSFFGd2tDanhRMW02VnRCZA?oc=5>) 

---

📌 **Ansible Galaxy hit by zero-day vulnerability, officials urgently close package sharing platform**

iThome reports that Ansible Galaxy was attacked through a zero-day vulnerability, prompting officials to temporarily shut down the package sharing platform.

**Reference:** [Ansible Galaxy遭零時差漏洞攻擊，官方緊急關閉套件分享平臺 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5kcWkzdzBURTlMTXU1djZXMEFDcExaQXlfTXlkY3NpcXBMS0tmN1dPVHRhd0M1NlVUWXBHbDlnVmJDLWtybVFqM2Joem5DZw?oc=5>) 

---

📌 **Taiwan's cybersecurity agency releases results of 2026 government cyber offense-defense exercise, uncovering nearly 400 potential vulnerabilities with access control and identity authentication issues accounting for over 40%**

iThome reports that Taiwan's cybersecurity agency announced findings from the 2026 government cyber offense-defense exercise, identifying nearly 400 potential vulnerabilities, with access control and identity authentication problems comprising more than 40%.

**Reference:** [資安署公布2026政府網路攻防演練成果，發掘近400項潛在弱點，存取控管及身分驗證問題占逾四成 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE82VWFQMlFEbkFxaVdWUWd6ZXpkeWZhdFJ4bTlsbWtlV0RpdkctajBiSXJHS0ZhWVdIWXc5NmliWmFOaVpFZ2JXdENweWtmZw?oc=5>) 

---

📌 **Torrent tracker EZTV hacked; hackers distribute Windows malware instead of TV series**

Xakep reports that the EZTV torrent tracker was compromised, with hackers distributing Windows malware in place of TV series.

**Reference:** [Торрент-трекер EZTV взломали. Вместо сериалов хакеры раздают малварь для Windows](<https://xakep.ru/2026/12/29/eztv-hacked>) 

---

📌 **Anthropic pulls Claude fraud test after privacy concerns over device data collection**

Storyboard18 reports that Anthropic pulled a Claude fraud test due to privacy concerns over device data collection.

**Reference:** [Anthropic pulls Claude fraud test after privacy concerns over device data collection - Storyboard18](<https://news.google.com/rss/articles/CBMiwAFBVV95cUxNcHM3NUFKbkQzYWVQS3ZCc3dldTVoQzZtZEtSeVBKMUNYZ0xHNUpVYmI5WjB5NDNZMkxkQUk5b3FJYmliVkpUZUhPYmlLMlJTNTYxMDRPMVRJX1F4NTVDWnJFMS1WS0JIT2ozalVSRXR3UlVkc0VnMTNhYUJYWFpIODBmd2hkU1NtbG9FS3l2RzFab0xicVVvS25rN0Nham05LWtTZV9vbURFQklDREtNV1dVaHpFR3otb2FhNUtmc0jSAcYBQVVfeXFMTUxzT0FZaXBZVmtwSWE3LW13cWduZTh3RDl1NTJWUUw3TUJaVGVacExrUEtSLUgzbmZ2eFJNM3d6LVBYcWlDZTJaZ05xeHB2RUY2b0Zic1JhQzdCT1c5MHZmOGMwc09BaGhlN2d3S0NRN1hJb3RJUWQxamtFNk9JdnRMblVKUXYxbklGRFJZeTJsbm1hVFZjUV83OHJ2dW1wYm5veGNkSWNjNXNsalU2VVVGWUlfUnhjdUNRb0hYREl4Y0FYM2p3?oc=5>) 

---

📌 **Bangladesh banking sector hit by consecutive cyberattacks; nearly half banks temporarily suspend online services, five institutions reportedly lose about US$4.33 million in fraudulent transfers**

iThome reports consecutive cyberattacks against Bangladesh’s banking sector, with nearly half banks temporarily suspending online services and five financial institutions reportedly losing about US$4.33 million through fraudulent transfers.

**Reference:** [孟加拉金融業接連遭網攻，近半銀行一度暫停線上服務，傳出5家金融機構遭盜轉約433萬美元 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ISmp1NmpOazhTbVZGT2gwSFhwYjhIUWtVLVJMQ0RaZ0hzRVpJZkxzVkswTUhMU1RjSlZOczRQbm9Kd0RZYmF1U2V4V1kyZw?oc=5>) 

---

📌 **Anthropic revised security rules about eight days before Opus 4 launch**

Forbes Middle East reports that Anthropic revised its security rules about eight days before the Opus 4 launch.

**Reference:** [Anthropic Revised Security Rules About 8 Days Before Opus 4 Launch - Forbes Middle East](<https://news.google.com/rss/articles/CBMi6wFBVV95cUxQQzhJNlhDRnhTY3pHX2pjUm5jZy1MYkhNXzBCU0xyT3N1bzc4VU95S1RMWlhjaGRqNG40emZqdkJzYjhCck1QRFBDQkxKbWVRbTY5MWQyVGQ5X3owaFQzWWVScFdfa1k2cWJ4ZGNJMUhOWHNsV3N2SUI2d3Zuc3UwNWhGRlh2X0RrcldFcXV0Qm1MWlpJM2hfdjdfWlV0VlJMRi1nYVVacUtEdmhObk5FTjNHN08ta3N3QmtZN0xzX0ZHMExTaDV1T0tOT2JzUnM3eERmM2lmbkdVeFYzcG5xQS04dGkyQWhtNGlv?oc=5>) 

---

📌 **San Shang Jia Gou**

iThome reports an item under the headline 'San Shang Jia Gou.'

**Reference:** [三商家購 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE9qTTlrYjJQeU41eXkyLUpMTW91UzF0a1loNlRGY2U3NkJaUzNNNW5QUUVvOGpGY2FPeDdFRHFScVMxNHNvOFY4dEpURFJSNTZRQ3IwOWZiTjNxY3hiQU8zb0dYejZVd3VBUW55VUdlVHY0ZDh3dUE?oc=5>) 

---

📌 **San Shang Jia Gou Member Data Unauthorized Access, Hongsu Server Hit by Encryption Attack**

iThome reports that San Shang Jia Gou member data was accessed without authorization and that Hongsu servers were encrypted in an attack.

**Reference:** [三商家購會員資料遭未授權存取、宏塑伺服器遭加密攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1SLTVOLU5wdXI5aFVVVWNiOS0wWkY3alh0SGRqOHlIbGpvZ2pGcjBXcDVBQnQ0TDN6a3hSWEc1OVB0VXdSczNmSmJVSXZDUQ?oc=5>) 

---

📌 **MyData Nearly 460,000 Household Registration Records Suspected Leak, Multiple Security Checks Failed to Find Weaknesses, Digital Ministry to Strengthen API Security**

iThome reports that nearly 460,000 household registration records in MyData are suspected to have been leaked despite multiple security checks failing to find weaknesses, and that the Ministry of Digital Affairs will strengthen API security.

**Reference:** [MyData近46萬戶戶籍資料疑外洩，多次資安檢測未能發現弱點，數發部將強化API安全 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9OclM1UGFSbnN3Y3FsRmExT2RNV3QxRTBQQ3BudERjaEpPZmNMdFdjTW1oV2tqNnA0YWR4clA1WVlzZEY5dlRLOEphN04zdw?oc=5>) 

---

📌 **Wyoming hit by consecutive cyberattacks, declares emergency, confirms some personal data stolen**

iThome reports that the U.S. state of Wyoming suffered consecutive cyberattacks, declared a state of emergency, and confirmed that some personal information was stolen.

**Reference:** [美國懷俄明州接連遭網攻宣布進入緊急狀態，證實部分個資遭竊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5rVTM0anE0UjhpX0stb1pWelpIOUFJVXBiQS1ZWmwzbEZpMzJmODNOU0tUZnJleGRFQVR1Q29fS2xMWXdwZ0hzWkY3NUdUdw?oc=5>) 

---

📌 **North Korean hackers used Gemini, Claude, ChatGPT, and Grok to run a fake video-call crypto scam**

TechSpot reports that North Korean hackers used Gemini, Claude, ChatGPT, and Grok to run a fake video-call cryptocurrency scam.

**Reference:** [North Korean hackers used Gemini, Claude, ChatGPT, and Grok to run a fake video-call crypto scam - TechSpot](<https://news.google.com/rss/articles/CBMimgFBVV95cUxQVXpTc01vZ19zamwxN0dJVjB6TmJTelIycDhsb2NvYS0tLXhvNDNLRDlWbE1fTkZ1b0E3ZVowdVdPNWl6LWNZWFp5cnRHRE5ESXA5aU45eWxVamJ5eTQ1VlMxTGZDRGxlekFXT3NPQUtTbm1mZDJWT09hOGZzQkY2WnZkbEFUWW5CZVZ3T0Z2TUxJOURKVzdVTm5B?oc=5>) 

---

📌 **Eight state-owned banks in Taiwan strengthen transaction security; First Bank and Chang Hwa Bank introduce "shake phone" confirmation to verify physical operation and prevent remote-controlled mobile fund transfers**

iThome reports that eight state-owned banks in Taiwan are strengthening transaction security, with First Bank and Chang Hwa Bank introducing a "shake phone" confirmation feature to verify physical operation and prevent remote-controlled mobile phone fund theft.

**Reference:** [八大公股銀行強化交易安全，一銀、彰銀導入「搖手機」確認實體操作，防範遠端操控手機盜轉 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9BZnNfQ3F2eEVMNjl5ZklyVkR6VUZncGJVWVdTcS1SUVREN0xCYUlJa2JCMHpoQ3VTVHpraGhOTXpMeGRwLXZMSnM1REtIQQ?oc=5>) 

---

📌 **OpenSSH 10.7 replaces default key algorithm from Ed25519 to ECDSA P-384**

OpenSSH 10.7 is changing its default key algorithm from Ed25519 to ECDSA P-384.

**Reference:** [OpenSSH 10.7更換預設金鑰演算法，從Ed25519改用ECDSA P-384 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1sV2xYdnJkVnRjTVFEXzRMOElUS0RCT0ZrLVllU0pHcUR2cWZQeGdpSW9vdnRWV2ZIdS1Rd01SeGlSdG5yak1yVVFOZEI0dw?oc=5>) 

---

📌 **Vim patches high-risk terminal vulnerability that could execute system commands via crafted text files**

Vim has patched a high-risk vulnerability in its terminal version that could allow system command execution when opening specially crafted text files.

**Reference:** [Vim修補終端機版高風險漏洞，開啟特製文字檔就可能執行系統命令 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBsTXA4RTliZjhiU2t1c0NNQThfZEtxeEpxM3dJQXdjRE5NUnVKV3BoajlWS0k2RmlxVnJRNUNtbTNFMk53YXAwaElsNmJXUQ?oc=5>) 

---

📌 **Kali Linux 2026.4 includes five new tools**

Kali Linux 2026.4 adds five new tools.

**Reference:** [В состав Kali Linux 2026.4 вошли пять новых инструментов](<https://xakep.ru/2026/12/28/kali-linux-2026-4>) 

---

📌 **When API logs show abnormal access or suspicious external connections, how can enterprise IT quickly verify source IP/domain risk?**

iThome reports that enterprise IT teams need methods to quickly assess the risk of source IPs and domains when API logs show abnormal access or suspicious external connections, but this RSS headline alone provides no confirmed incident, actor, or affected organization details.

**Reference:** [當 API 日誌出現異常存取、或發現可疑外部連線時，企業 IT 如何快速確認來源IP / Domain 的風險？ - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1JSjBpRkFCMktkbmwxUTZUTGdROW0xaWZDWkhQZ2NNa1haWjgyMFFKZG1LaVV5VEpxdHRZWFJVVk5ZU3B1ckQ4bEhaSQ?oc=5>) 

---

📌 **US authorities reveal identities of two ShinyHunters members and accuse them of creating BreachForums**

Xakep reports that US authorities have identified two ShinyHunters participants and accuse them of creating BreachForums, but the RSS headline alone provides no names, charges, arrest status, or confirmed victim impact.

**Reference:** [Власти США раскрыли личности двух участников ShinyHunters и обвиняют их в создании BreachForums](<https://xakep.ru/2026/12/28/shinyhunters-breachforums>) 

---

📌 **A hidden scanner found in Claude's desktop app raises questions about AI privacy**

The Los Angeles Times reports that a hidden scanner discovered in Claude's desktop app raises AI privacy concerns, but this RSS headline alone provides no confirmed data collection, transmission, or user impact details.

**Reference:** [A hidden scanner found in Claude’s desktop app raises questions about AI privacy - Los Angeles Times](<https://news.google.com/rss/articles/CBMiyAFBVV95cUxNNG8wYmxVWDZFTTdaanE3SW5hZHplcmRGRDVVSU1Ea0VGbnp4VC1NdEV0ZXh4LXRpMmM5QXl0ZkFOUFQ0V2I1YnowS0htS25tcHc4ejQxU01NSnZQeU5MMFR4clRPZGptWVA5Y2diLXFUaThvTjlBMzdXQzJ5Y09UaG93UjhXQVh5a1FGSFhOdl9qOWI4THRfdDducV92bUc3QlZ2Smk2QkpidG5xbmI4cTdWd2hKbmk5VHNUc3hDVlpXYzhIWEhYOQ?oc=5>) 

---

📌 **Hengyi suddenly pushed to front line? Don't use company Linux systems as testbeds; building regular operations capability in 70 hours - iThome**

iThome reports that Hengyi was suddenly pushed into emergency operations, cautioning against using corporate Linux systems as testbeds and describing efforts to establish regular operations capability within 70 hours.

**Reference:** [恆逸\>臨時被推上火線？別拿公司Linux系統當試驗場，70小時建立正規軍維運實力 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFA0V1RfdURwUV95TURRUXBaUURfZWx6MndsM2JjX3Q2VDZFa2Y4V0FUc3lqNXJhV1RWaHdQWTRUTFB1SU5Yb3Z1LXVJVQ?oc=5>) 

---

📌 **a16z outlines 2027 security trends, focusing on deception technology, external AI agent permission management, and cryptographic agility - iThome**

iThome reports a16z's 2027 security outlook highlighting deception technology, external AI agent permission management, and cryptographic agility as key focus areas.

**Reference:** [a16z展望2027年資安趨勢，欺敵技術、外部AI代理權限管理與密碼學敏捷性成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5WX2xRaGhQdjVpbzdMd1ZnYktkX09YR1U2dXRBMXp5MHhpUGttVjVPc2EwdzV5bXhqb1VoSUx2NlhwaWlhOXlXUmRtb2ZDdw?oc=5>) 

---

📌 **Trend Micro TrendLife releases 2027 five major consumer digital risk trend predictions - iThome**

iThome reports Trend Micro TrendLife's 2027 forecast of five major consumer digital risk trends.

**Reference:** [趨勢科技TrendLife™發布2027五大消費者數位風險趨勢預測 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9UWU5uVzdXRUdkN2duUEU2WFN4cmhWd2FoS3VnQV83SnZTbGRoUWF3Ry1CZ1hHY296MEYwMklxNmFTdklZcGQxRFQwWQ?oc=5>) 

---

📌 **Google accelerates Android post-quantum cryptography transition from chip secure boot to app signing**

iThome reports that Google is accelerating Android’s post-quantum cryptography shift, extending it from chip-level secure boot to application signing.

**Reference:** [Google加速Android後量子密碼學轉型，從晶片安全開機延伸至應用程式簽署 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBVdmpKX0piVU1pVEZOMkpiXzFaSWd2b3lDd3RfbDFKeW1Jb3RheWhielpqWnRDZkNVeWQ3cWU5VTE5eVZscHFaUF9pTS0wQQ?oc=5>) 

---

📌 **What Happens When Security Teams Give AI a Goal Instead of a Task**

The Hacker News describes goal-oriented AI cyber defense, in which autonomous bots carry work from planning through verification within human-set limits, versus task-based agents that wait for engineers between steps. The article includes a vendor walkthrough of Vega’s Cyber Defense Factory and lists sample goals such as covering newly disclosed edge-VPN zero-days across internet-facing hosts.

**Reference:** [What Happens When Security Teams Give AI a Goal Instead of a Task](<https://thehackernews.com/2026/12/what-happens-when-security-teams-give.html>) 

---

📌 **OpenAI takes a dig at Anthropic over spyware backlash after Claude secretly collects users device data**

Benzinga reports that OpenAI criticized Anthropic following backlash over Claude allegedly collecting user device data, framed as a spyware concern.

**Reference:** [OpenAI Takes a Dig at Anthropic Over 'Spyware' Backlash After Claude Secretly Collects Users' Device Data - Benzinga](<https://news.google.com/rss/articles/CBMijAFBVV95cUxPeGNpbE1DM1l5Z0xwUzlvbjRFcnhITUJXLXBHRkc3S3RDSVRZUE8tazVTQzBXdVNnLWRET0RXV2pGZHhWRk9nbjg3QUVqNXdDUWNJbjZ5dlJfUEpRTUdZbXdlT2NhbjRWUjVodk83bXpKQ3k5akt1Z1hjMHRSTUY0R0tYcjZLNEc2WDJHaw?oc=5>) 

---

📌 **Unauthorized access to Mistral Vibe sandbox may expose user source code and credentials**

iThome reports that Mistral Vibe's sandbox experienced unauthorized access, potentially exposing user source code and access credentials.

**Reference:** [Mistral Vibe沙箱遭未授權存取，使用者原始碼與存取憑證恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9VSzhhUXRJV25WYm1PblFKQ2w1YzI3Q3I5N0UtNnhaZGdqa2VfbUFpbGIxdVk0SDd6akVERUpZeVlOWXdjWDYxV1kwX3ktUQ?oc=5>) 

---

📌 **MikroTik versus DDoS: Configuring RouterOS for protection against DDoS attacks**

Xakep reports on configuring MikroTik RouterOS to defend against DDoS attacks.

**Reference:** [MikroTik против DDoS. Настраиваем RouterOS для защиты от DDoS-атак](<https://xakep.ru/2026/12/29/mikrotik-defense-2>) 

---

📌 **Panic, Prepare &amp; Nothing Happens: The Paradox of Crisis Prevention**

Dark Reading covers the paradox that successful crisis prevention can make preparation appear unnecessary.

**Reference:** [Panic, Prepare &amp;amp; Nothing Happens: The Paradox of Crisis Prevention](<https://www.darkreading.com/cyber-risk/panic-prepare-nothing-paradox-crisis-prevention>) 

---

📌 **Technical breakdown of two major local search research approaches**

iT 邦幫忙 reports on a technical breakdown of two major local search research approaches.

**Reference:** [一、兩大在地搜尋研究的技術口徑拆解 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE1IRkdsckVMZ0tWNTVraXF1QnVpRnFHT2RpWnp6bWItclJQSWlYUGJUYjBXVFgwQWtacmRpX1Y5ekI5cGRPaTlYektva216VkQyRmxMdjhlQzI4ZVh2MzVIY1JnckE3OWM?oc=5>) 

---

📌 **Helping solve difficult problems and saving IT professionals' day**

iT 邦幫忙 reports on helping solve difficult problems and saving IT professionals' day.

**Reference:** [一起幫忙解決難題，拯救 IT 人的一天 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBsdFMwUGQ0RTF0dFRYSm1MdjdSZFdyZk4xNlJGNG5jdTNxcy1udmNxbXBqQXZlUXplQ0ZFM05jN3Z3SllGR3lCOTBfbXpsMVVQbmFUTmJFSE1selV5eTZBQWdnS1BpOGM?oc=5>) 

---

📌 **Musk: Grok 1.8T meeting or exceeding every public AI model at chip design, threatening Anthropic's lead**

TIKR.com reports Elon Musk stating that Grok 1.8T is meeting or exceeding every public AI model at chip design, posing a threat to Anthropic's lead.

**Reference:** [Musk: Grok 1.8T Is “Meeting or Exceeding” Every Public AI Model at Chip Design. That’s a Threat to Anthropic’s Lead - TIKR.com](<https://news.google.com/rss/articles/CBMi0AFBVV95cUxPejNhLTVseWliMXVHbEZEbnE2bmJjNktYTDRyWTc4THY4b2hyeGx1bHNpV05GQTViX3lNbTJRcVliaXJLMW9WLUFDYjRXVjNlYTNheUFtbmg2TkF1U05URWxCbXBJaldseXRxM3h6M2k4OW1HamJiQ1F2N3Q4a3NOdDQ5LWdzclVaZXFWNGEyU3lxSXhzMXZNdk5xNWQ0SXlXaHplMjFFZGNFVUVXYUJzMGVJQ05ONTFBQlgzMFQ1TVBNd19oT2RiNmVDckI3YS02?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261229-1-1798567499920 -->
