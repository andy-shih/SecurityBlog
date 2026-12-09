---
title: "CISO Daily Digest: Critical vBulletin vulnerability allows arbitrary command execution (20261209)"
description: "A critical vBulletin flaw may allow arbitrary command execution, Microsoft issued over 1,300 Patch Tuesday fixes including two actively exploited zero-days, and JPCERT/CC warns of observed exploit attempts against JetBrains TeamCity on-premises authentication bypass CVE-2026-136858."
pubDate: 2026-12-09
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Critical vBulletin vulnerability allows arbitrary command execution

Xakep reports a critical vulnerability in vBulletin that enables arbitrary command execution. The report identifies the flaw as critical but provides no further technical details in the available headline evidence.

Organizations running vBulletin should treat the flaw as potentially exploitable pending vendor confirmation and patch availability.

Administrators should monitor vBulletin advisories and apply updates immediately once released.

### 📌CISO Impact

- **Prioritize TeamCity patching —** Update JetBrains TeamCity on-premises immediately because JPCERT/CC reports observed exploitation attempts for CVE-2026-136858.
- **Accelerate December Patch Tuesday deployment —** Test and deploy Microsoft's 1,300-plus fixes, prioritizing the two actively exploited zero-days and the critical NemesIIS .Net flaw.
- **Monitor vBulletin advisory —** Track vBulletin vendor guidance for the reported arbitrary command execution flaw and apply patches once available.

**Reference:** [Критическая уязвимость в vBulletin позволяет выполнять произвольные команды](<https://xakep.ru/2026/12/08/vbulletin-bug>)

---

## Active Threats This Week

📌 **Microsoft closes 2026 with 1,300+ Patch Tuesday fixes**

Dark Reading reports Microsoft released more than 1,300 security updates in December 2026, the second-largest Patch Tuesday ever, including patches for two actively exploited zero-days and a critical .Net flaw dubbed NemesIIS.

**Reference:** [Microsoft Closes 2026 With 1,300+ Patch Tuesday Fixes](<https://www.darkreading.com/vulnerabilities-threats/microsoft-2026-1300-patch-tuesday-fixes>) 

---

📌 **Weekly Report: Authentication bypass vulnerability in JetBrains TeamCity on-premises version**

JPCERT/CC Weekly Report 2026-12-09 states JetBrains TeamCity on-premises has an authentication bypass vulnerability tracked as CVE-2026-136858, and JPCERT/CC confirms observed exploitation attempts; updating to a fixed version resolves the issue.

**Reference:** [Weekly Report: JetBrains TeamCity（オンプレミス版）に認証回避の脆弱性](<https://www.jpcert.or.jp/wr/2026/wr261209.html>) 

---

📌 **JPCERT/CC Issues Advisory on December 2026 Microsoft Security Updates**

JPCERT/CC published JPCERT-AT-2026-0037 on December 9, 2026, warning that Microsoft released security updates fixing vulnerabilities exploitable for remote code execution or privilege escalation. The advisory highlights CVE-2026-139934, an Azure API Management privilege elevation vulnerability, and CVE-2026-145693, a Microsoft Exchange Server spoofing vulnerability whose fix is scheduled for future release; JPCERT/CC urges organizations to apply Microsoft updates via Windows Update or Microsoft Update Catalog and review mitigations for the unfixed Exchange issue.

**Reference:** [注意喚起: 2026年12月マイクロソフトセキュリティ更新プログラムに関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260037.html>) 

---

📌 **Microsoft Patches Record 1,329 Security Flaws as Hackers Actively Exploit Two of Them**

Microsoft's December 2026 Patch Tuesday addressed a record 1,329 security flaws across Windows, Office, SQL Server, Developer Tools, SharePoint, and 197 non-Microsoft components, totaling 1,526 fixes including 560 privilege escalation, 390 remote code execution, and 220 information disclosure vulnerabilities. Two publicly known flaws under active exploitation—CVE-2026-139934 (CVSS 9.8) in Azure API Management and CVE-2026-145693 (CVSS 9.3) in Exchange Server—were added to CISA's Known Exploited Vulnerabilities catalog with federal mitigation deadlines of December 7 and 10. Other notable flaws include CVE-2026-135312 (Windows Narrator lock-screen privilege bypass), CVE-2026-20961 (Microsoft Entra Connect Sync syncjacking allowing full cloud tenant takeover), CVE-2026-142748 (NemesIIS unauthenticated IIS RCE), and CVE-2026-145705 (IIS2Bleed HTTP.sys information disclosure). Tenable reported nearly 6,500 Microsoft CVEs patched in 2026, a 474% increase over 2025.

**Reference:** [Microsoft Patches Record 1,329 Security Flaws as Hackers Actively Exploit Two of Them](<https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html>) 

---

📌 **Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure**

CVE-2026-142748, dubbed NemesIIS (CVSS 9.8), is an unauthenticated remote code execution flaw in classic ASP.NET on IIS running .NET Framework that Microsoft patched in December 2026; .NET 5+ and .NET Core are not affected. Previdian observed 126 exploitation attempts from 16 attacker IPs against its sensors within hours of disclosure, with attempts verifying code execution through markers in HTTP responses; no successful exploitation has been confirmed. watchTowr and Defused Cyber also reported in-the-wild attempts, including against SharePoint and Exchange honeypots, with some reusing public proof-of-concepts and others using alternative traversal forms. VulnCheck data indicates at least 2.2 million internet-facing IIS, ASP.NET, Exchange, or SharePoint hosts are potentially exposed, and organizations are urged to patch internet-facing IIS servers promptly, restart them, and apply mitigations where immediate patching is not possible.

**Reference:** [Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure](<https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html>) 

---

📌 **Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts**

Researchers have identified a software supply chain attack targeting the ExtendThemes ecosystem, where attackers poisoned remote notification feeds used by eight WordPress plugins to execute malicious JavaScript. Instead of modifying plugin source code directly on WordPress.org, the threat actors compromised the vendor-controlled REST API endpoints that deliver promotional notices to the WordPress dashboard. When a logged-in user views these notices, the injected script can abuse administrator privileges to create rogue administrator accounts, install unauthorized plugins, and exfiltrate credentials to a command-and-control server. Affected plugins include Kubio AI Page Builder, Colibri Page Builder, Mesmerize Companion, One Page Express Companion, Materialis Companion, SiteLeads, iConvert Email Marketer, and iConvert Promoter. The WordPress Plugins Team has temporarily disabled downloads for six of these plugins pending review, and fixes have been released for some, such as Kubio version 2.9.5.1.

**Reference:** [Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts](<https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html>) 

---

📌 **IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers**

A vulnerability in the Windows HTTP.sys driver, tracked as CVE-2026-145705, can be leveraged to leak server memory and achieve unauthenticated remote code execution (RCE) on IIS servers. Researchers demonstrated in a lab setting that by exploiting how the driver handles multiple HTTP/2 or HTTP/3 range requests, an attacker can cause the driver to read memory past the end of a file. This memory leak can expose sensitive data such as ASP.NET cryptographic machineKeys, web.config files, and database passwords. Using these leaked secrets, researchers successfully achieved RCE as the application pool account. While Microsoft rated the flaw a 7.5 for information disclosure, researchers suggest treating it as a critical RCE under default configurations. The flaw affects any Windows service utilizing HTTP/2 or HTTP/3 via the driver, and a patch was released in recent Microsoft security updates.

**Reference:** [IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers](<https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html>) 

---

📌 **Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root**

A chain of four vulnerabilities in Google's gVisor sandbox allows a malicious container image to escape the sandbox and execute code with root privileges on the host machine. The vulnerabilities, identified by researchers at Xint, reside in the Sentry application kernel—specifically within the systrap and DirectFS components. By exploiting these flaws, researchers demonstrated that a container could gain read and write access to the host's root disk without requiring special configurations. The exploit chain affects gVisor releases from October 22, 2026, through November 11, 2026. While no active exploitations have been reported and no public CVEs have been assigned yet, the researchers recommend that operators of untrusted containers update to release-20261130.0 or later to mitigate the risk.

**Reference:** [Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root](<https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html>) 

---

📌 **Anthropic Bans Claude Use for Developing Cryptographic Attacks**

Unite.AI reports that Anthropic has prohibited the use of Claude for developing cryptographic attacks, according to the available headline. Full article details are not available, so any customer impact or recommended actions remain conditional pending further reporting.

**Reference:** [Anthropic Bans Claude Use for Developing Cryptographic Attacks - Unite.AI](<https://news.google.com/rss/articles/CBMijAFBVV95cUxPb3dlWEpoczdNVGpJQmd1YkdKOGNobE5rakZFNkdZMmlYeUoxcXU2Ny1rdm1nVXpuU0ZoRGxzRnBCMEQ1WklUdnViZ0d1VzZSU2laOHhZVXNFWnhKanFYNFJwZHE4VTE2V2xUdVVwQnRuV0c3ODR6RlpMSVh1YjlGMW9ZbDhNWmg3M292cQ?oc=5>) 

---

📌 **Insecure, Vibe-Coded MCP Servers Are Jeopardizing the AI Ecosystem**

Dark Reading reports on a Pluto Security audit finding more than 100 vulnerabilities in widely used MCP server projects and vendor-specific implementations from companies including Microsoft, Google, and AWS, with 39 flaws assigned CVEs. The research highlights DNS rebinding as the most common vulnerability, affecting more than half of analyzed MCP servers, potentially allowing attackers to access infrastructure, manipulate agents, and conduct indirect prompt-injection attacks. Pluto Security advises enterprises to vet MCP software thoroughly and implement governance and security controls before deployment rather than downloading and deploying MCP servers directly from the web.

**Reference:** [Insecure, Vibe-Coded MCP Servers Are Jeopardizing the AI Ecosystem](<https://www.darkreading.com/vulnerabilities-threats/insecure-vibe-coded-mcp-servers-jeopardizing-ai-ecosystem>) 

---

📌 **JPCERT/CC Alert on Adobe Acrobat and Reader Vulnerability (APSB26-204)**

JPCERT/CC issued JPCERT-AT-2026-0038 on December 9, 2026, warning that vulnerabilities in Adobe Acrobat and Acrobat Reader could allow arbitrary code execution if a user opens malicious PDF content. Affected products include Adobe Acrobat Continuous and Reader Continuous 26.003.22182 and earlier, and Adobe Acrobat 2024 Classic 24.001.30429 and earlier for Windows and macOS. JPCERT/CC advises updating to Acrobat Continuous 26.003.22210, Reader Continuous 26.003.22210, and Acrobat 2024 Classic 24.001.30529.

**Reference:** [注意喚起: Adobe AcrobatおよびReaderの脆弱性（APSB26-204）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260038.html>) 

---

📌 **Fortra Hit by AI-Driven Attack, Suspends Cobalt Strike Downloads and Revokes Licenses**

iThome reports that Fortra experienced an AI-driven cyberattack and responded by suspending Cobalt Strike download services and revoking authorization keys.

**Reference:** [Fortra遭遇AI驅動的攻擊事件，緊急停用Cobalt Strike下載服務並撤銷授權金鑰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA4Tk4wcDR0YXhKaHhJSkV3RGpGV1VjcWJKczZISEpIX3Y1WGtkbFNoRUs0QU5GcWhrTFJmc1NKYU1XT0dnYUdWQjlNUmNMZw?oc=5>) 

---

📌 **Fortra Revoked All Cobalt Strike License Keys Due to Cyberattack**

Xakep reports that Fortra revoked all Cobalt Strike license keys following a cyberattack.

**Reference:** [Компания Fortra отозвала все лицензионные ключи Cobalt Strike из-за кибератаки](<https://xakep.ru/2026/12/09/fortra-hacked>) 

---

📌 **Microsoft Releases December Routine Updates, Discloses 1,329 Vulnerabilities Including Four Zero-Days**

iThome reports that Microsoft released its December routine updates and disclosed 1,329 vulnerabilities, including four zero-day vulnerabilities.

**Reference:** [微軟發布12月例行更新，揭露1,329個漏洞，包括4個零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ELUo2M2hocFo0ZDVhdmhab3h2QmhmZ2NQYmtPVVNLQnRpZEstbS14NC1tMEFpMWpianQzb014QTBhRnBzOXhnemlRMUlWQQ?oc=5>) 

---

📌 **South Korea, Singapore, Hong Kong Scramble Following Financial Breaches**

Threat actors hit three Asian financial centers within days, prompting regulators to urge banks and consumers to shore up security.

**Reference:** [South Korea, Singapore, Hong Kong Scramble Following Financial Breaches](<https://www.darkreading.com/cyberattacks-data-breaches/south-korea-singapore-hong-kong-scramble-financial-breaches>) 

---

📌 **Dell Patches 14 Container Storage Modules Vulnerabilities, Including Two CVSS 9.9 Critical Flaws**

Dell has patched 14 vulnerabilities in Container Storage Modules, two of which are rated CVSS 9.9 critical.

**Reference:** [Dell修補Container Storage Modules 14個漏洞，含兩個CVSS 9.9分重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9uVUNEcGR2SWMxOGdqQTllczJ4dlU5UWpsWjRkYXBVSmFfYzVlTGptVmdhTGNCTDFuNmFYQmhWdFlPYWs3eHVTZXlnNmdMdw?oc=5>) 

---

📌 **Anthropic Bans Use of Claude AI to Develop New Attacks on Widely Used Cryptography**

Anthropic updated its Claude usage policy to prohibit using its models to develop novel or improved methods to break widely used cryptography, including attacks on current algorithms, post-quantum replacements, or secure communication protocol design. The safeguards are live on Claude Opus 5.5, Fable 5.2, and Mythos 5.2 and are expected to affect less than 0.006% of Opus sessions. The company said it will still permit adding encryption to applications, finding flaws in implementations, and fixing outdated cipher suites.

**Reference:** [Anthropic Bans Use of Claude AI to Develop New Attacks on Widely Used Cryptography](<https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html>) 

---

📌 **Google Releases Chrome 159 to Patch 273 Vulnerabilities**

Google has issued Chrome version 159, which includes fixes for 273 identified vulnerabilities.

**Reference:** [Google發布Chrome 159，修補273個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9qeS1uNDIxd1Ztcm40aEJCU1VMbGpRbGhjLWpramtJaXoxeEUzLVdwa0FZb1NxOVZ5MVJOX29rQjMwM3JrYnJCZkRqRTltdw?oc=5>) 

---

📌 **Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login**

Ivanti, SAP, and WatchGuard have released patches for several critical vulnerabilities, including three flaws rated with a CVSS score of 10.0 that do not require authentication for exploitation. A critical flaw in Ivanti IT Service Management (ITSM), tracked as CVE-2026-126124, allows remote attackers to execute code via untrusted data deserialization; cloud-hosted instances were patched in November, while on-premises versions require the Nov 2026 Security Patch. Additionally, Ivanti Virtual Traffic Manager is affected by CVE-2026-141275, which allows for administrator authentication bypass, and CVE-2026-142393, which permits OS command execution by administrators. SAP disclosed flaws in Commerce Cloud (CVE-2026-120171) and BTP Kyma deployments that allow unauthorized reading or modification of protected data under specific configurations. While Ivanti and WatchGuard report no evidence of active exploitation for these specific flaws, attackers have previously exploited similar bypasses in Ivanti products.

**Reference:** [Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login](<https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html>) 

---

📌 **Mirai's IoT/OT Threat Dominance Exposes Persistent Security Gaps**

The continued dominance of the Mirai botnet within IoT and OT environments highlights ongoing security gaps in these sectors.

**Reference:** [Mirai's IoT/OT Threat Dominance Exposes Persistent Security Gaps](<https://www.darkreading.com/ics-ot-security/mirais-iot-ot-threat-dominance-security-gaps>) 

---

📌 **UN refugee agency pleads with hackers not to release health data of 140,000 people**

The UN refugee agency has asked hackers not to release the health data of 140,000 people.

**Reference:** [UN refugee agency pleads with hackers not to release health data of 140,000 people](<https://www.bitdefender.com/en-us/blog/hotforsecurity/un-refugee-hackers-release-health-data-140-000-people>) 

---

📌 **Massive GitHub Infostealer Campaign Faked Legitimacy for Months**

Dark Reading reports that Socket uncovered a Mops Stealer campaign spanning more than 3,500 GitHub repositories across over 350 accounts, using fake game mods, cheats, cracked software, AI tools, emulators, and crypto trading bots as lures. Victims download a password-protected archive and run an EXE stub that fetches the stealer from an attacker C2 server. Mops can seize browser credentials, crypto wallets, extension data, gaming accounts such as Steam, Epic Games, and Rockstar Social Club, and developer and admin accounts, while evading analysis and disabling itself in virtual machines. Malicious accounts were registered between June and September, most repositories were created November 24-25, and repos forked each other more than 3,400 times. GitHub has responded to the campaign accounts and removed many malicious repositories. Socket advises that stars, forks, and recent commits are not reliable legitimacy signals.

**Reference:** [Massive GitHub Infostealer Campaign Faked Legitimacy for Months](<https://www.darkreading.com/application-security/github-infostealer-campaign-faked-legitimacy-months>) 

---

📌 **Woolworths security incident expands, suspending online shopping services in Australia and New Zealand**

iThome reports that Woolworths' security incident has expanded and online shopping services in Australia and New Zealand have been suspended.

**Reference:** [Woolworths資安事件擴大，暫停澳洲及紐西蘭線上購物服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE41VTBtWU5Nc2lPTXBKcVdkMWlYQk1QMEh0RU03VUE2M1FhSzRNN2M1UXZncmhlV2pvaTRNODFWcUY0RG1BN1lRNUFuTGNoUQ?oc=5>) 

---

📌 **After Identifying Cryptographic Weakness, Anthropic Tightens Guardrails Around Claude**

Analytics India Magazine reports that Anthropic tightened guardrails around Claude after identifying a cryptographic weakness.

**Reference:** [After Identifying Cryptographic Weakness, Anthropic Tightens Guardrails Around Claude - Analytics India Magazine](<https://news.google.com/rss/articles/CBMirwFBVV95cUxNX0NIWG9wUE5YTnV1b28xRXFDTUYwaDRYSmhuMlI3a3NyOEV3VExtQl9Cb1pRUzJ6b3FCWE5IeVhNZnphdldwaDMwY3hOUGp3d0NjSlQwQmFqQnV4ZG90bXF2U0wzUjdBU0I0MVFUSTB6cHQ2eDROTGVzNUhBSDVSR0tTTm56MVViVUc3a2VULTlnTTdYVko0VjRFR3o4RW9ndl9NN0hqZGIyNXlSV3BZ?oc=5>) 

---

📌 **Mozilla releases Firefox 162, patching 114 vulnerabilities**

iThome reports that Mozilla has released Firefox 162, addressing 114 vulnerabilities.

**Reference:** [Mozilla發布Firefox 162，修補114個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE80dFJ0bC02dHM0YTdSS3pXeVJlRTBwWHpOTlE1R0pXVjhoNWNzZFpfM01oREtYdHhxanZRUVRFYWg1Q1Ixdkt3TlR0U2E3UQ?oc=5>) 

---

📌 **Nestlé reportedly breached; ransomware hackers claim theft of nearly 1 million employee records**

iThome reports that Nestlé appears to have suffered an intrusion, with ransomware hackers claiming to have stolen nearly one million employee records.

**Reference:** [雀巢傳出遭到入侵，勒索軟體駭客聲稱竊得近100萬筆員工紀錄 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4zdDJrUGdpSTFrV185UjNmRy1aR2VkeGJTek9FOGVJYUwwLUhUNjROalpXdzhVZmw0RmRWR0JIU1lnU0NmLWtiS2dTSXNRQQ?oc=5>) 

---

📌 **Red Hat AI 3.6 strengthens AI agent security controls, introduces sandbox and cross-cluster model service**

iThome reports that Red Hat AI 3.6 enhances AI agent security management by introducing sandbox capabilities and cross-cluster model services.

**Reference:** [Red Hat AI 3.6強化AI代理人安全控管，引進沙箱及跨叢集模型服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9RZzBOTk9tc19mYjIxQjBSUXFySWpWbVZ3LUlFLVFZRTNOWllFVjNJWWxwR0QwU2ROeWpQbVlxeXlMMnZDV3B2Q2l3US1xQQ?oc=5>) 

---

📌 **Security Daily: December 9, South Korean cloud computing company NHN Cloud was attacked, hackers suspected of exploiting Nvidia driver vulnerability**

iThome reports that NHN Cloud, a South Korean cloud computing company, was reportedly compromised on December 9, with hackers suspected of exploiting an Nvidia driver vulnerability.

**Reference:** [【資安日報】12月9日，韓國雲端運算公司NHN Cloud被入侵，駭客疑似利用Nvidia驅動程式弱點得逞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE10aU5QQXA5dXo4a2ZPYXNKTUNMQlBFUEpHZF9idzdnVnRHX2RHYlJOSDUwUVloUnZlNkpXRzVJXzdVRXV3QUY2QUlUX1pMZw?oc=5>) 

---

📌 **Claude AI code breaking: Anthropic prohibits cryptographic attacks amid NSA warnings - Malay Mail**

Malay Mail reports that Anthropic prohibits cryptographic attacks on Claude AI amid NSA warnings.

**Reference:** [Claude AI code breaking: Anthropic prohibits cryptographic attacks amid NSA warnings - Malay Mail](<https://news.google.com/rss/articles/CBMi1AFBVV95cUxQbGN1TU42ak94U3BlWnRIekdHbWtNQWJheWZfanQyYlZLczk0c2FlS1RKT3VtVTR0NlBjM3FybmFrRTZjYWppRWZRYXo4ZVF6Mkt3ODk3bVZZOUFqNnp6eFpfSWUwdVd6TmptMUlaQnpqd21IdEt1Y2pxTng0MXFRSXVpMm11ZFBVWTEtQ2VXeGk3c01XS0kzaUpVeWFTdmQ5aWRqOG9qSkUyZXl4NnlSRUdTTnBQMkczN1liSTlxQ3VubkZidUlBVGVsTHpCR2dQYklSQdIB2gFBVV95cUxOdkJSc2N6ZDY4blVTcGVtaF9sNEpUemlsSG9PMXlsb3N1WWh2Y1hWeTRhOUJXM3BuVDZDbmo3QncxdGN5SGZTQkgtb05SYzlWZHctVVhoYjJrYldJUElUQVRhdjFCNEl1NjlpUzgzdklkNnpOS2swWWFra3ZuSFRXUE1HQjdUR2daU0luTXU5WWJlcUxzSkZxVXF2V2lLbHdBV0dzV2N4VlJTb281dkIta3RxXzA3NFRhN1NkcEJaelBOTnJnS3B0Q3U3RzJwVjNyNWlOY09YVDhPZw?oc=5>) 

---

📌 **Anthropic bans Claude from cracking internet encryption as AI gets too good at breaking security codes**

India Today reports Anthropic has restricted Claude from breaking internet encryption amid rising AI capability in security code analysis.

**Reference:** [Anthropic bans Claude from cracking internet encryption as AI gets too good at breaking security codes - India Today](<https://news.google.com/rss/articles/CBMi_gFBVV95cUxNSXk0ZkRER25xNkpXR2NrakZLU2JMajNxQjlKR0Z6d0JibjdnQ0VUckFGQU9DUzJ6Z1UzTWZQNy1vaXMyZjduNUNvLTFrd2xCVFZkNWZZYTctcC1MLTdfQUVNWGZPWlJvQndRTld1Wm1QWkRHUThZZnZIOHVkYlVwSmR4X2x4MUtZRkxnWnhQUGQzMmZLck56bDZ0VWJlWTlqdEVnRENNUnVuV0hMZ0YwU3pVWDZId21hSFZJd2V0WUluXzFLVF9MTHlaZUZSWFJzdWRtMFY0R3IybzNZUElzTXI2ZFQyaDVnUWlDbzFEY2pYY01CVmtZSExqdEtLZ9IBgwJBVV95cUxQMm9faTdUa0hOUTlFVlhRa1p6RFVHbkNVSUtvZnBCX0EzdnAxWWVCdk5FTnpJbFdITE9CT3Q1bnJQekdOUGttazhxcHlXOGdrVE84OXNDTGF6U2ZiZ0ViWi1NalNERnVEYUdBcVZzd25zbl8xYWJxaDJ4MFhaWjQtZ0lQT3VlcUJ1VHMzS01raDR2b3NrQVF0OURYOEl0ZGVoUEx2VG5BeXVHWElKNjhtSmcwSC1LN3Q2X01UWjlmSW5kN2pzdmdzTUR5c0ZxNU1VeHBnZW1faWdHY1Q4ZnBQUjBGbVVKemFpc3oybEJWWWIwd2k1aDc4elNmdjJsNDN5Vy1R?oc=5>) 

---

📌 **EU cybersecurity agency ENISA becomes third top-level root authority in CVE program alongside US CISA and MITRE**

iThome reports ENISA has joined CISA and MITRE as a top-level root authority in the CVE program.

**Reference:** [歐盟網路安全局ENISA成為CVE計畫第三個頂層根機構，與美國CISA、MITRE並列 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5uZkhtV0JUOUZNRy1jSXhtSVhERlY3Q1ZDVmxfRGZEWGhzd3VJN1ZSWGhscE9FT2FsNWIyQmFKNjlwV0pYWEhvVk1WLU4zUQ?oc=5>) 

---

📌 **Anthropic Limits Claude’s Ability to Find New Weaknesses in Encryption**

Security Affairs reports Anthropic has limited Claude’s ability to identify new weaknesses in encryption.

**Reference:** [Anthropic Limits Claude’s Ability to Find New Weaknesses in Encryption - Security Affairs](<https://news.google.com/rss/articles/CBMiuAFBVV95cUxPcUF2NnAyYkZYc2ZuZVN6TE1YRjZmeTMyeW1lQ0lGUGZ3LW43NDNyeTV1VDh2cjZwblkxMzJtelJ0bjJrZkhDVDdtV0RHcnVYUXFTa253NEV3bnQycFdqNnRBU0ZNMXBSQzNGSEpGYU5JRU1selVTNkpCaDZQY3VCQVhOb0d1d0ZSNV9jM2ZSMEVLRVhHNGcxSlNNVHJZZnhMX2tKQkphM2VyZnEwY1BPU09fclFGRjJV0gG-AUFVX3lxTE9LUE0zNGRFZndzMnpKNEFsb1VDVXhjWVpMblhDakN5MERlMUNkR1UwZWlYNDVXLVYwdjV4eGtSVU9pclc2MEtTUXN4VXVoYVltamQzMG11UHExSzVKUXNWTlJoaWd6RE9TV2FaU21wNnk2MzVia0M0Uy1BNFlxSVMwN3F2cnM1M0lBNVA3cUdwZVg2Z25WdWdJb0F1SFBGdkFLeVNJTzdLb0dKQjR1QzhXSGNGaXJidW5FTU43d2c?oc=5>) 

---

📌 **DoorDash delivery service user data stolen**

Xakep reports that user data was stolen from the DoorDash delivery service, based on a Russian-language headline.

**Reference:** [У сервиса доставки DoorDash похитили данные пользователей](<https://xakep.ru/2026/12/08/doordash-leak>) 

---

📌 **Trusted identity delivery - iThome**

iThome reports on trusted identity delivery, based on a Chinese-language headline.

**Reference:** [可信身分傳遞 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNVG1vdnd0R1RsMjB3eGJZQXNwaWtnWHRKbTgtX3otc1MyM29YUHRnVEVzbFBtbVo3MXBMVFc0ZnNpS0NuV0tuNzl3TENycW9KUEN6SEZndm1nQVhiSHpqalkwRms0YjhuZHNOZV9zZ2c3cWFrRmpFc2ZuUmY5c0ZCVlRYMlRrRzBPdFdPWVVB?oc=5>) 

---

📌 **Nvidia patches critical command injection vulnerability in CUDA-Quantum quantum computing development platform - iThome**

iThome reports that Nvidia patched a critical command injection vulnerability in its CUDA-Quantum quantum computing development platform, based on a Chinese-language headline.

**Reference:** [Nvidia修補量子運算開發平臺CUDA-Quantum重大指令注入漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA2QXAzd1l2d3NmcDNuTHQ0S1ZlWmhxbnBmYjNkaFl1Y0lOc1RfYUdPRl92bEZFSU1zZjBvcEVWRVN4blREckQtYlJndlFXdw?oc=5>) 

---

📌 **Deep Trust - iThome**

iThome reports on deep trust.

**Reference:** [縱深信任 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE9MeHRqZ3lfSjBhQ2dnR25YMzRsczlZWlZaNjBFQm5FY0pobnRpdmZraEFLdDBFX2dRamptNEFBZ21VSjh6RGs2MzZuVC15eXJNSks2dEJqT1NVV3BZa2lGcnoyRHZLbXZBZWpYVW5LT0ljWXNKV2c?oc=5>) 

---

📌 **Anthropic restricts Claude AI models from testing internet encryption over security concerns - Moneycontrol.com**

Moneycontrol reports that Anthropic has restricted its Claude AI models from testing internet encryption due to security concerns.

**Reference:** [Anthropic restricts Claude AI models from testing internet encryption over security concerns - Moneycontrol.com](<https://news.google.com/rss/articles/CBMi6gFBVV95cUxOakhLUm5kQ0M5bFRpUGJZODBOUFdFbDRhdXRzdU51RW05UzRfSGZfOFk5R09PeU9wMXgwMXF0bnVDVmN2TkVGVW4yZTgyYVlSWlc4Sy1zNDhHR2hBV2VudmdCQzkzVlZnaWd6YVNab0N2d1RicXlYY1N3WGloTkt5OGc4M24wOUl0c25ZWldBQXdsUVFULXlTTWtLdWJhUndwcFlJc3ZJZXRtMWo1bEFOYmdINTZSMTdDSms1bzFwLTA1MWtyQWR0RmxuSzU4S0ZQdUM4WnBqSUlzXzE4amw5dG9HVk9tMTlYRXfSAe8BQVVfeXFMTmxja21zNmo5d1pCSTBxdXVnX2ZvRmZRVm00RGg3UElON0U2NWpMVjhtSWlHM29NLUVHc1piX1RfTW0zNUpnTWtSWnZJXzhaa1NmbXNoX1U1NGhMaWo4RGtwSWdOTHFJV2M0dmhLazVEYXh6eTV3S2xRYVlxM3p4dGJxeklrWkp5cTQweUtrRGExdHloV25vcU1QUms0V1dKY29vV1RUMFQ3d25BZ0M2c3FQdUdLMnkyUjlrRFlMUWRBWEtjblFoY2N1RDJvYnVnYTZyN29HNXlKRG54amxNVXpPLWdrZ01LUktSTWpwRGM?oc=5>) 

---

📌 **Hackers monitored Russian organization via its own monitoring system for 268 days**

Xakep reports that hackers monitored a Russian organization through its own monitoring system for 268 days.

**Reference:** [Хакеры следили за российской организацией через ее собственную систему мониторинга 268 дней](<https://xakep.ru/2026/12/09/dark-poll>) 

---

📌 **Ready, Set, Remediate! Lessons From the Outlook Outage &amp; Beyond**

Recent service disruptions involving Microsoft Outlook have highlighted the critical importance of rapid remediation strategies for cybersecurity operations teams.

**Reference:** [Ready, Set, Remediate! Lessons From the Outlook Outage &amp;amp; Beyond](<https://www.darkreading.com/cybersecurity-operations/lessons-outlook-outage-remediate-fast>) 

---

📌 **Anthropic Tightens Claude Safeguards to Prevent Attacks on Cryptography**

Anthropic has implemented enhanced safeguards for its Claude AI model to mitigate potential attempts to use the system for cryptographic attacks.

**Reference:** [Anthropic Tightens Claude Safeguards to Prevent Attacks on Cryptography - PYMNTS.com](<https://news.google.com/rss/articles/CBMiyAFBVV95cUxPSUdQYWhzMldpdzJfSXI0cm9JV2MzQ1lDYkJzMkNROFZoMmhFclpBcTdPWWZTbjh5UzZYUGxsWXdLenhvZDhkMlNlalNQelJtcHo4ZC1wbnZWbDQ3S3htS19OTzBKOUV0akwwelp5dWFPTmt5QUlWS05Dc1pVcUFqSTc5cGNaVlVNSFNfUWVfeFpxbTVCUWM4NjdYOV91eVNkSXJGLXRZc1g2Vkx0T3h5X0lqSXcycklWLTVoZ3l1bFIzeEVwc2czeA?oc=5>) 

---

📌 **AWS CloudTrail**

Reporting via iThome discusses AWS CloudTrail, a service used for monitoring and auditing account activity within Amazon Web Services environments.

**Reference:** [AWS CloudTrail - iThome](<https://news.google.com/rss/articles/CBMiWEFVX3lxTE9tdDhFOVNrUXZzcllyQTNnVG9BU29UZHAtQkxFM0Z0SnJSNnJNN3RIbjBCVFhocVF0RmNucFpHLV9Jcl9fUS1MYkpDWFJRVXFtMTVTdlNfN1I?oc=5>) 

---

📌 **Gemini 4 Carbon and 3.8 Flash API pricing will return to original rates in December and January 2027 respectively - iThome**

iThome reports that Gemini 4 Carbon will restore API original pricing in December, followed by Gemini 3.8 Flash in January 2027.

**Reference:** [Gemini 4 Carbon、3.8 Flash分別於12月及2027年1月恢復API原價 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45QmVrd0VrQ3l0R0EwUFdlc1NMWGd3SDl2TkJvOFhXVmc5MkJaaExIWnJTdlNZSUtMMUY5bnRJX0RDbnVjYjdqN3RWUGZ0QQ?oc=5>) 

---

📌 **Anthropic tests giving Claude agents their own credentials - Help Net Security**

Help Net Security reports that Anthropic is testing the ability for Claude agents to use their own credentials.

**Reference:** [Anthropic tests giving Claude agents their own credentials - Help Net Security](<https://news.google.com/rss/articles/CBMilwFBVV95cUxPRE5LTHQxdzQyckZvYllGaktOZ2ZjdGNMR00zcXJxenl2VURKTVlSMEg1TnJFdTNUSXF6bFBVZFFuc3RmRjJYaFlrbXZjdXUzX3EwQkJla3Z3NTdNUk82WFZ1Qm9xVXdFWF8xVk1QSmJuTDREOUNFbkZfbU9nNkIxQkd0LVZ0M2txdEkyeVVFOEN5SDZHdlBF?oc=5>) 

---

📌 **Third-party configuration software shared by multiple mechanical keyboard brands has a vulnerability; attackers may inject macros via malicious websites - iThome**

iThome reports that third-party configuration software used across several mechanical keyboard brands contains a vulnerability that could let attackers plant macros through malicious web pages.

**Reference:** [多家機械鍵盤品牌共用的第三方設定軟體傳出漏洞，駭客恐藉由惡意網頁植入巨集 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qRktlVTMzdWNBZHRHYXU4NjRFM2t2ZTRBcWtuUWVfVVY1OVg1WkhSZjVRQnRCa014UjZfZkxsVm1iTV9leDFxVko5ZVhrUQ?oc=5>) 

---

📌 **AWS Expands Trusted Identity Delivery Mechanism to Strengthen Access Authorization and Auditing for Human and Non-Human Identities**

iThome reports that AWS has expanded its trusted identity delivery mechanism to strengthen access authorization and auditing for both human and non-human identities.

**Reference:** [AWS擴大可信身分傳遞機制，強化人類與非人類身分的存取授權及稽核 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9zLW8wcUZ0UWVWNnJ4UFNTWHBrMDdUYXRRM3ppSEo0bGE5RUF1blhPcVdNUVBhTGRLUzE2V25USjFiV3ZNZkFFMHc2bTFMdw?oc=5>) 

---

📌 **JVN: OS Command Injection Vulnerability in PowerCMS**

JVN reports an OS command injection vulnerability in PowerCMS.

**Reference:** [JVN: PowerCMSにおけるOSコマンドインジェクションの脆弱性](<https://jvn.jp/jp/JVN47533099>) 

---

📌 **Bitcoin Developers Prepare for Network Attacks in Case of Attacks on Cryptography in Post-Quantum Era**

Xakep reports that Bitcoin developers are preparing for network attacks in the event of attacks on cryptography in a post-quantum era.

**Reference:** [Разработчики BTC подготовились к атакам на сеть в случае атак на криптографию в постквантовой эре](<https://xakep.ru/2026/12/09/bitcoin-quantum-signatures>) 

---

📌 **The Top 5 Predictions for AI Penetration Testing in 2027**

The rapid acceleration of vulnerability discovery driven by AI is shifting the focus of penetration testing from simple vulnerability counts to the validation of actual exploitability and attack paths. As the window between discovery and exploitation narrows, organizations are expected to move toward continuous testing models—triggered by infrastructure changes or new cloud deployments—rather than annual checkpoints. Furthermore, AI workloads and MLOps infrastructure are becoming primary testing targets due to risks like prompt injection and data leakage, while the demand for 'human-in-the-loop' capabilities in autonomous testing tools is becoming a standard procurement requirement to ensure production safety.

**Reference:** [The Top 5 Predictions for AI Penetration Testing in 2027](<https://thehackernews.com/2026/12/the-top-5-predictions-for-ai.html>) 

---

📌 **AI Cryptography Breakthrough: Anthropic Restricts Claude as Chrome and Edge Prepare for Security Shift**

Reports indicate a potential shift in the security landscape involving Anthropic's Claude restrictions alongside upcoming security updates for the Chrome and Edge browsers.

**Reference:** [AI Cryptography Breakthrough: Anthropic Restricts Claude as Chrome and Edge Prepare for Security Shift - Brave New Coin](<https://news.google.com/rss/articles/CBMi0AFBVV95cUxNVkF2UEJfOXlNQmxxVXJQZXIxYXhvYWJPaWU4QjZWX3BiQ0trWGR4cEZKTTE4Zm41WGRoTnRGaEdERmJlTk8tV252RHotMlg1S1hjTkhSNG9nVnpVUHEwMldHTGZydnVZNlg4UGc5dlFtdXJTUzAtZE9ZeEJCQVQ0OGppaEhEVUZxTWhHSEpjMUNhUUZ4azk4V21Kc3dpSjRKbERLb3lhQXNuM2dodVo3MkFuaEp3Qmt0VVdxdWZGaEdtU042VklidGQ1NVRVUng3?oc=5>) 

---

📌 **JVN: Vulnerability regarding DLL loading in Apache OpenOffice installer**

A vulnerability has been reported involving improper DLL loading within the Apache OpenOffice installer.

**Reference:** [JVN: Apache OpenOfficeのインストーラにおけるDLL読み込みに関する脆弱性](<https://jvn.jp/jp/JVN72414978>) 

---

📌 **OpenShell**

iThome reports on OpenShell.

**Reference:** [OpenShell - iThome](<https://news.google.com/rss/articles/CBMiUkFVX3lxTFBTaW5pci1nQVk0Qi1CRDhkSlV5T2JTc3doT0lTUUIzcFFLelUyNXZraTI3TUN2ZlpRT2JHekIwVzgySlFZdmFxb20zMDFtcWQ2Y3c?oc=5>) 

---

📌 **Google to Terminate Gemini 4 Argon Just Two Months After Launch, Sparking User Dissatisfaction**

Google has announced the termination of Gemini 4 Argon only two months after its release, leading to dissatisfaction among users.

**Reference:** [Google將終止才推出2個月的Gemini 4 Argon，引發用戶不滿 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1hQ3d4cklvam5qd3JfRWFGMl8yNkVuYTlxVjFuaDFBYkhqMTg2bzZ6eGJZX05lNDRYQk1iVG9qMFlRZTRjdTdsRk5JSVBydw?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261209-1-1796836956026 -->
