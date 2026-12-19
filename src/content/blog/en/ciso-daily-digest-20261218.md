---
title: "CISO Daily Digest: Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution (20261218)"
description: "Three high-severity vulnerability advisories demand immediate attention: ServiceNow AI Platform critical sandbox escape (CVE-2026-138442) with confirmed limited exploitation, Node.js V8 JSON.parse memory corruption (CVE-2026-143945) enabling unauthenticated RCE, and CISA KEV additions for PingAM, Barracuda ESG, and Drupal flaws under active attack. All three sources confirm exploitation activity, elevating patching urgency for exposed enterprise systems."
pubDate: 2026-12-18
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution

ServiceNow has released patches for three vulnerabilities in its AI Platform, including a critical sandbox escape flaw tracked as CVE-2026-138442 with a CVSS score of 9.3. The vulnerability allows unauthenticated users to bypass script sandbox restrictions and execute arbitrary code on affected instances. ServiceNow confirmed limited exploitation prior to remediation and directly notified affected customers, though it did not disclose when attacks began, how many organizations were impacted, or whether exploitation attempts were successful.

Hosted instances have already received the update, while self-hosted customers and partners must apply the appropriate patches or upgrade to a patched release. Fixed versions span multiple regional release trains including Zurich Patch 12a W48, Australia Patch 5b W48, and Brazil Patch 2 W46 and later. Two additional flaws were addressed: CVE-2026-133518 (CVSS 6.9), an access control issue allowing unauthorized data modification, and CVE-2026-129922 (CVSS 8.7), a cross-site scripting vulnerability enabling script execution in victims' browsers.

Self-hosted customers are urged to apply updates immediately. The unauthenticated nature of the critical flaw means any exposed instance is at risk, and the confirmed exploitation activity elevates urgency beyond typical patch cycles. Organizations should verify their specific patch version against the regional release matrix and prioritize deployment across all ServiceNow AI Platform instances.

### 📌CISO Impact

- **Prioritize ServiceNow AI Platform Patching Across All Instances —** The critical CVE-2026-138442 allows unauthenticated arbitrary code execution with confirmed exploitation. Inventory all ServiceNow AI Platform instances (hosted and self-hosted), verify regional patch versions against the release matrix (Zurich, Australia, Brazil trains), and deploy updates immediately. Hosted instances are already patched; self-hosted deployments require manual action. Treat as maximum urgency due to unauthenticated attack vector and confirmed exploitation.
- **Upgrade Node.js Runtimes to Patched Versions and Restart Processes —** CVE-2026-143945 affects Node.js 26.x before 26.15.1 and 27.x before 27.0.0-alpha.0.4.0 with no workaround. Scan all applications and embedded products using Node.js runtimes, upgrade to fixed versions (26.15.1 LTS or 27.0.0-alpha.0.4.0), and restart all Node.js processes post-update. Coordinate with development teams for testing to avoid service disruption while recognizing active exploitation risk.
- **Apply CISA KEV Patches for PingAM, Barracuda ESG, and Drupal by Federal Deadline —** Three newly cataloged KEVs require immediate remediation: PingAM CVE-2026-133146 (harden self-service registration in self-hosted deployments), Barracuda ESG CVE-2026-151754 (patch appliances, especially the \~3,440 internet-exposed devices), and Drupal CVE-2026-154269 (update JSON:API and related web services modules). Federal Civilian Executive Branch agencies face a December 20, 2026 deadline; all organizations should treat KEV listings as evidence of active exploitation warranting emergency patching.

**Reference:** [Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution](<https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html>)

---

## Active Threats This Week

📌 **JPCERT/CC Warns of Critical Node.js JSON.parse Memory Corruption Vulnerability**

JPCERT/CC has issued an alert for CVE-2026-143945, a memory corruption vulnerability in the V8 engine's JSON.parse() implementation bundled with Node.js. The Node.js Project confirmed that under specific conditions, unauthenticated remote attackers can send crafted JSON requests to trigger denial-of-service crashes or achieve arbitrary code execution. Affected versions include Node.js 27.x prior to 27.0.0-alpha.0.4.0 and 26.x prior to 26.15.1, while versions 24.x and 22.x are not affected. No workaround exists; users must upgrade to patched versions and restart all Node.js processes.

**Reference:** [注意喚起: Node.js同梱のV8が実装するJSON.parse\(\)におけるメモリ破損の脆弱性（CVE-2026-143945）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260041.html>) 

---

📌 **CISA Adds Three Actively Exploited Flaws to KEV Catalog Including PingAM, Barracuda ESG, and Drupal**

CISA has added three vulnerabilities to its Known Exploited Vulnerabilities catalog citing active exploitation: CVE-2026-133146 (CVSS 9.5) in Ping Identity PingAM allowing reserved username registration and elevated access in default self-hosted deployments with self-service registration; CVE-2026-151754 (CVSS 9.2) in Barracuda Email Security Gateway enabling unauthenticated remote command execution and root access on appliances, with roughly 3,440 internet-accessible ESG devices identified; and CVE-2026-154269 (CVSS 5.3) in Drupal Core JSON:API module permitting unauthorized information disclosure. Federal agencies have a December 20, 2026 deadline to patch.

**Reference:** [CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and Drupal](<https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html>) 

---

📌 **PHP Patches Five Critical Flaws, Including Two Decades-Old Apache Command Execution Bugs**

PHP has patched five critical and three high-severity flaws across supported versions 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1. Two Apache mod\_php bugs dating to 2003 and 2005 permit unauthenticated command execution where PHP runs inside the Apache worker process; exploitation has been demonstrated but no active attacks are reported. A gb18030 SQL injection flaw and an OS command injection via escapeshellcmd() or mail() additional parameters are also critical, alongside an OPcache flaw that can crash workers.

**Reference:** [PHP Patches Five Critical Flaws, Including Two Decades-Old Apache Command Execution Bugs](<https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html>) 

---

📌 **Chinese Code Found in Air Force's Platform One**

The US Air Force suspended access to its Platform One software delivery environment after American Intelligence Corp. discovered code from Alibaba, Tencent, Huawei, and Baidu inside 22 hardened container images. Sixteen images contained flaws listed in CISA's Known Exploited Vulnerabilities catalog. The Pentagon described the shutdown as planned upgrades, while researchers warned a malicious dependency update could reach Defense builds undetected.

**Reference:** [What We Missed: Chinese Code Found in Air Force's Platform One](<https://www.darkreading.com/application-security/what-we-missed-chinese-code-air-force-platform-one>) 

---

📌 **SonicWall Warns of Suspected Exploitation Attempts Targeting Critical SMA 1000 Vulnerability**

SonicWall patched CVE-2026-152654 (CVSS 9.8), an authentication bypass in the SMA 1000 management API affecting models 6210, 7210, and 8200v on firmware 12.4.3-03670 and older. Suspected exploitation attempts have been observed, though customer compromise remains unconfirmed. Fixed versions are 12.4.3-04052 and higher, and 12.5.\* releases; interim steps include restricting management and SSH access and monitoring for suspicious API requests, configuration exports, and unauthorized SSH changes.

**Reference:** [SonicWall Warns of Suspected Exploitation Attempts Targeting Critical SMA 1000 Vulnerability](<https://thehackernews.com/2026/12/sonicwall-warns-of-suspected.html>) 

---

📌 **1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft**

1Password said an attacker started the intrusion with a fake LinkedIn recruiter offering a backend job, then sent a malicious coding exercise that a developer ran on a personal computer on November 14. From that machine, the attacker crossed an SSH connection to a corporate Linux device and took a GitHub token, first used on November 17 to list and copy private repositories. Because release-tag and deployment rules had gaps, the attacker tagged an unreviewed commit as a release on November 19, and the pipeline deployed malicious code to one backend service at 13:46:49 UTC. The service exported customer account rows for one second before responders rolled back at 14:11, 24 minutes later. 1Password said names, emails, language settings, identifiers, permissions, preferences, public keys, SRP parameters, Secret Key format and identifiers, and email verification tokens were exposed from user rows in its U.S. environment. Canadian, European, and other regional accounts were not affected, and no encrypted vaults, vault keys, or production signing keys were taken. The company also addressed a separate, unrelated browser extension autofill issue called 1Leak that can leak saved names, emails, and partial card digits; card digits were fixed December 1 and name matching was removed in version 8.12.50.20, while email leakage persists under default settings. Fixes include blocking inbound remote access to corporate devices, requiring full security tooling on Linux work machines, limiting release tags to approved automation, requiring pull-request approvals, and issuing per-job credentials.

**Reference:** [1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft](<https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html>) 

---

📌 **Four Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts**

Broadcom patched 13 VMware vulnerabilities across ESXi, vCenter, Workstation, Fusion, and Remote Console, including three critical flaws rated CVSS 9.3 that allow arbitrary code execution on hosts. CVE-2026-149556 is an SVGA graphics heap out-of-bounds issue requiring local admin rights on a VM with 3D acceleration and is characterized by Broadcom as a VM escape; disabling 3D graphics may reduce exposure but requires rebooting every affected VM. CVE-2026-149557 is a shared folders 9PFS heap overflow for Workstation and Fusion, disabled by default. CVE-2026-149558 is an out-of-bounds write in the VMXNET3 virtual network adapter for Workstation and Fusion. CVE-2026-149568 is an out-of-bounds write in Workstation, Fusion, and Remote Console reachable by convincing a user to open a specially crafted link. A high-severity HGFS reparse point abuse flaw, CVE-2026-149559, lets a non-admin VM user read, write, create, or delete host files outside shared folders when a writable shared folder is enabled. Broadcom also patched CVE-2026-149565, an 8.8-rated vCenter SMB backup command injection allowing arbitrary commands on vCenter through write access to the file-based backup repository.

**Reference:** [Four Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts](<https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html>) 

---

📌 **ThreatsDay: 18-Second Account Hijack, AI-Powered Bank Hacks, 100+ Critical Flaws and 17 More Stories**

This weekly ThreatsDay roundup reports on an adversary-in-the-middle phishing kit called Hostile Harbor attributed by Huntress to more than 2,890 successful logins across 286 identities in 265 partner organizations, with scripted account takeover enrolling an attacker-controlled authenticator within about 18 seconds of sign-in. It also covers CERT-EU urging organizations to power off unneeded systems over the holiday break, a patched Plesk flaw CVE-2026-138268 that could lead to full server compromise, a Lupovis patient-data campaign against clinical integration engines and FHIR APIs, a RatHat Android campaign using Gemini to target IndianOil-branded users in India, UAC-0247 using Ukrainian Queens to deliver SilentLoop, a fake FTK Imager hiding VZLoader, active IIS2Bleed and NemesIIS exploitation against 60,488 web servers, the MidBot botnet targeting mainland China, 16 malicious Open VSX extensions targeting Solidity developers, Windscribe relocating outside Canada due to Bill C-22, a multistate AI safety lawsuit, Google's Gemini Titanium uncovering over 100 critical flaws in a 48-hour test, Com-affiliated actors using ARTEX, UAT-10147 scanning more than 650,000 internet-facing systems in APJC, Operation Fake Badge targeting Israelis with SimpleHelp, MCP authorization trust gap research, OpenAI's dynamic weird machine programming, and Storm-3358 using AI agents to drive ARTEX-based bank intrusions.

**Reference:** [ThreatsDay: 18-Second Account Hijack, AI-Powered Bank Hacks, 100+ Critical Flaws and 17 More Stories](<https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html>) 

---

📌 **AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment**

Researchers at Bloom Security demonstrated skill rotsquatting, in which attackers register names referenced by stale AI agent skills and trick agents at multiple enterprises, including Fortune 500 companies, into downloading malicious packages. AI agents interpreted trusted instructions and fetched packages without human interaction, recording over 200,000 downloads in 48 hours. Bloom analyzed skills from five public marketplaces and aggregators, including LobeHub, skills.sh, and agentskill.sh, identifying 3,749 dangling references in 3,526 skills; 2,692 referenced names remain freely registrable across 5,183 skills. The technique extends slopsquatting, HalluSquatting, and phantom squatting by exploiting dangling skill references rather than repository typos. Package ecosystems such as PyPI and npm offer lockfiles, integrity hashes, and namespace protections, but skill registries lack equivalent safeguards. Bloom advised skill developers to test commands on clean machines, pin exact versions, repositories, or commits, avoid public references to internal packages or domains, and search for skills pointing to renamed or moved repositories.

**Reference:** [AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment](<https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html>) 

---

📌 **Abbott Suffers 14M+ Data Breach &amp; Class 1 Device Recall**

Dark Reading headlined a reported Abbott data breach affecting more than 14 million people alongside a Class 1 device recall. No further article text is available in the source. Customers should treat the report as unconfirmed until Abbott issues official details, then assess exposure, initiate breach response where applicable, and follow any regulatory or recall guidance.

**Reference:** [Abbott Suffers 14M+ Data Breach &amp;amp; Class 1 Device Recall](<https://www.darkreading.com/cyberattacks-data-breaches/abbott-14m-data-breach-class-1-device-recall>) 

---

📌 **Hackers Exploit Two More Acronis Backup Flaws in cPanel Privilege Escalation Attacks**

Acronis reported limited, targeted attacks exploiting two high-severity privilege escalation flaws in the Acronis Backup plugin for cPanel and WHM: CVE-2026-152070, improper authorization in system log collection, and CVE-2026-152079, operating system command injection. Both require local low-privileged access and no user interaction. Fixed build 1.9.3.1039 is available for version 1.9.3, while a fixed version 1.9.4 build is still being prepared; customers on 1.9.4 should downgrade to 1.9.3 until then. Acronis advises checking backup plans for unexpected changes and unknown pre- or post-commands, and replacing plugin API client credentials if compromise is suspected. Victim numbers, dates, outcomes, and attacker identity are undisclosed. CISA had not added either flaw to its KEV catalog at publication time. These are the third and fourth exploited plugin flaws reported since September.

**Reference:** [Hackers Exploit Two More Acronis Backup Flaws in cPanel Privilege Escalation Attacks](<https://thehackernews.com/2026/12/hackers-exploit-two-more-acronis-backup.html>) 

---

📌 **1Password autofill vulnerability lets malicious pages infer personal information without user clicks**

iThome reports that a vulnerability in 1Password's autofill feature allows malicious webpages to infer personally identifiable information without requiring user interaction. No further technical details were provided in the headline-only report.

**Reference:** [密碼管理工具1Password自動填入功能藏漏洞，惡意網頁無須使用者點擊即可推算個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE04N2J2bDRGUkEwTmF3SlgyQ1pOWFM3bTNnRS15emRMY2EySU9ya0g0RXhiaUtEYy1Jb2JUTWlqUUpTbEt6MklNb3VOSnc2QQ?oc=5>) 

---

📌 **AI-generated attack on Bitcoin and Ethereum cryptography goes public but remains impractical**

A researcher at Tsinghua University has published an AI-assisted classical algorithm for solving the elliptic curve discrete logarithm problem used by Bitcoin and Ethereum, but the author estimates it requires about 2^151 operations on a 256-bit curve, worse than the best existing attack at roughly 2^128 operations, and no real key has been cracked. The machine-checked Lean proof covers only a weaker claim with an unspecified time constant; the sharper headline result lacks a complete formal proof, and external verification efforts remain incomplete or unreviewed. Separately, the Ethereum Foundation issued a December 6 security warning treating the BN254 curve used by Tornado Cash, RAILGUN, and Privacy Pools as insecure even against ordinary computers, advising users to withdraw funds without sharing secret notes. The Foundation also said it is in "war mode" to deploy post-quantum cryptography on Ethereum mainnet, targeting Hegotá in Q1 2027 and a post-quantum Ethereum by the first half of 2027, while ordinary wallets and Ethereum itself need no immediate action.

**Reference:** [AI-Generated Attack on Bitcoin and Ethereum Cryptography Goes Public but Stays Impractical](<https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html>) 

---

📌 **Compromised Mailbird for Windows installer distributed malware**

Xakep reports that the Windows installer for the Mailbird email client was compromised and used to distribute malware. No further technical details were provided in the headline-only report.

**Reference:** [Установщик почтового клиента Mailbird для Windows скомпрометирован и распространял малварь](<https://xakep.ru/2026/12/17/mailbird-malware>) 

---

📌 **SoftBank Air Terminal 6 has an OS command injection vulnerability**

JVN reports an OS command injection vulnerability in SoftBank Air Terminal 6.

**Reference:** [JVN: SoftBank製Airターミナル6におけるOSコマンドインジェクションの脆弱性](<https://jvn.jp/jp/JVN64740097>) 

---

📌 **Delta Electronics, WaTai, Guanghong Art, and Tai Zhi Cloud disclose security incidents**

iThome reports that Delta Electronics, WaTai, Guanghong Art, and Tai Zhi Cloud have disclosed security incidents.

**Reference:** [大同、和泰、寬宏藝術、台智雲揭露資安事故 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBHRjlTdkNNa2ZFaDhzMjhJOXBYVWtrYldWaVpCeExVTk96eFhfT0xvY290TFd1MGJ5SlZZMDN1Z1drOU85Z1BSWmNMaTFuQQ?oc=5>) 

---

📌 **OMEGA online store vulnerability abused, customer personal data from 2017 to 2021 orders exposed**

iThome reports that a vulnerability in the OMEGA online store was abused, exposing personal data of customers who placed orders between 2017 and 2021.

**Reference:** [名錶品牌OMEGA線上商店漏洞被濫用，外洩2017至2021年下單客戶個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9nQWYtVHNvUmJwbGZYZlpvcVBMaEJwdDB2UWZScEowbmlzREpIQm93RVd1U2VQT2tvdDc4bDV4dUhIMTcwMjdxTlVGVlhvZw?oc=5>) 

---

📌 **Vulnerabilities in Drupal and Two Other Systems Actively Exploited**

iThome reports that vulnerabilities in Drupal and two other systems are actively being exploited.

**Reference:** [Drupal等3個系統的漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA4aHF5RVRkSlhQaHhPaDQ1UXBxV3NDU3c5SmU4dkRQdVBjajRXLWE4RmJVamY2bFQyVVJfNGYwTnY0SERydGJoaGljV21FUQ?oc=5>) 

---

📌 **Linux Kernel Privilege Escalation Flaw Dirty Wrap Exists for Nearly 8 Years, Docker Containers May Be Compromised**

iThome reports that researchers disclosed Dirty Wrap, a Linux kernel privilege escalation vulnerability tracked as CVE-2026-145930 with CVSS score 7.8, introduced in Linux 4.20 in 2018 and patched on December 6 and 14 across stable branches including 6.1.195, 6.6.165, 6.12.122, 6.18.68, and 7.3.9. The flaw in the kTLS module lets local attackers modify cached read-only file pages in memory, potentially gaining root privileges by altering /bin/su or escaping Docker containers to the host in certain environments. Testing confirmed exploitation on Ubuntu, Debian, RHEL, SLES, openSUSE, Amazon Linux, and Fedora, while RHEL 7.9 and SLES 12 SP5 were unaffected. Administrators unable to patch immediately can temporarily block the tls module from loading to reduce exploitation risk.

**Reference:** [Linux核心存在近8年的權限提升漏洞Dirty Wrap，Docker容器恐遭突破 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBQLUFDeE95eks1NjZKOVpCUlU0WTFiZmxKbGVSLWxMajhoNi1pbXVuNmFscGpXRWZ5eEp3SThELTNlZWZJaDc3M1ZlcVItZw?oc=5>) 

---

📌 **Researchers Find Malicious AI Models on Hugging Face**

Xakep reports that researchers discovered malicious AI models on Hugging Face.

**Reference:** [Исследователи нашли вредоносные ИИ-модели на Hugging Face](<https://xakep.ru/2026/12/17/pickle-attacks>) 

---

📌 **Japanese Online Beauty Consultation Service Hacked, Leaking Over 5,000 User Records and 3,000 Images**

A security breach at a Japanese online beauty consultation service has resulted in the unauthorized exposure of more than 5,000 user records and 3,000 image files.

**Reference:** [日本高絲線上美容諮詢服務被駭，外洩超過5000筆用戶個資及3000筆影像資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA0aF85cENna0FVcDlJNVJPb1EyalU3MW1oU2o3TDRhZmhfN2x6VEpPQUNBbTBLemdmTUhxc01jcTVwRU1xanBxQUhrXzkzZw?oc=5>) 

---

📌 **EU Fines TikTok 1.91 Billion Euros for Addictive Design Violating Digital Services Act**

The European Union has imposed a 1.91 billion euro fine on TikTok, ruling that the platform's addictive design features violate the Digital Services Act.

**Reference:** [歐盟認定TikTok成癮性設計違反《數位服務法》，開罰19.1億歐元 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA4MHFpLTFIRlpFTGpNZzZvWTNHU3RwMWNOcUlMOWZHR0hBc1BHLThYRzlqMVJHRXhzclFDTUJkWlhQakJGSENKd0VTaUFGdw?oc=5>) 

---

📌 **Accenture Survey: Only 10% of Large Enterprises Have Sufficient Security Measures to Counter AI Threats**

An Accenture investigation reveals that while enterprises are rapidly deploying artificial intelligence, security defenses are lagging, with only 10% of large companies possessing adequate measures to address AI-related threats.

**Reference:** [企業加速部署AI，資安防護卻未能跟上，Accenture調查僅一成大型企業具備足以因應AI威脅的安全措施 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1pd0lydGZxSG1iTEQzd0pTZFRObEVrTi1FOHJfSmR2ekYwMjJ3LU5LeU1jczlRTUR4MUdKME94bkwyV21NaUhtdzhBQU51dw?oc=5>) 

---

📌 **Cloudflare reports doubling of vulnerability exploitation traffic and over 70 percent post-quantum HTTPS encryption adoption in 2026 security outlook**

iThome reports Cloudflare’s 2026 cybersecurity outlook observation that traffic related to vulnerability exploitation doubled, while post-quantum encryption adoption for HTTPS exceeded 70 percent.

**Reference:** [回顧2026年網路安全態勢，Cloudflare觀察漏洞利用相關流量占比倍增、HTTPS後量子加密採用率逾7成 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9HSFJCSFlHVzlBNUUxT0h2R3g2RTV3WHpwbmxCN09DMEc1cmctMXIyMWRRSUdfdllYVkt5NU41Z0JGRG04Z0M3SVZpV0c3Zw?oc=5>) 

---

📌 **Microsoft helps government and medical centers strengthen security governance for managed official devices and AI agents**

iThome reports Microsoft is assisting government bodies and medical centers with security governance for managed official devices and AI agents.

**Reference:** [納管公務設備與 AI Agent，微軟協助政府與醫學中心強化資安治理 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBQRXRqRWoxMndIdzRCXzQ0eTk3YndXemNncFJJc1hfXzRCUS1yc3VOb09FbU1BNzczblNKZEpNNjE4dElYMXhqdm82UQ?oc=5>) 

---

📌 **Global post-election report**

OpenAI published a global post-election report.

**Reference:** [Global post-election report](<https://openai.com/index/global-post-election-report>) 

---

📌 **Anna’s Archive creators announce likely shutdown after losing server access**

Anna’s Archive creators said the project will likely close after losing access to its servers, according to Xakep.

**Reference:** [Создатели Anna’s Archive объявили о вероятном закрытии проекта после потери доступа к серверам](<https://xakep.ru/2026/12/18/anna-s-archive>) 

---

📌 **Cloudforce partners with US security startup XBOW to bring AI-driven autonomous offensive security platform to Taiwan**

Cloudforce has formally partnered with XBOW to introduce an AI-driven autonomous offensive security platform in Taiwan, iThome reported.

**Reference:** [Cloudforce紘瑒科技正式攜手美國資安新創 XBOW，將 AI 驅動自主攻擊性資安平台引進臺灣 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5KWXhNRGlpY0ZwdFVISVMzVm5hMFVNTW5TVkQyZlNKY1VEbjNCWWN3bi1SRGFfZ2xUTFFDWXRMWVVxbXNKV09HMkRCMA?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261218-1-1797648438986 -->
