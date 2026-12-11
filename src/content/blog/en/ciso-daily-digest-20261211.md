---
title: "CISO Daily Digest: Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts (20261211)"
description: "Major critical vulnerabilities in Microsoft ASP.NET/IIS and Fortinet management products are seeing active, widespread exploitation, requiring immediate patching and potential credential rotation."
pubDate: 2026-12-11
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts

A critical vulnerability in the ASP.NET Framework and Microsoft Internet Information Services (IIS), tracked as CVE-2026-142748 (CVSS 9.8), is experiencing widespread exploitation following its public disclosure. The flaw allows unauthenticated attackers to achieve remote code execution by sending specially crafted requests to affected applications. Impacted systems include Windows Server versions 2012 through 2025 running IIS with .NET Framework 3.5 or 4.x, potentially encompassing domain controllers, file servers, and remote desktop gateways.

Threat actors are utilizing the vulnerability to acquire ASP.NET machine keys, which can facilitate persistent access to compromised servers. Security researchers have observed post-exploitation activities including the deployment of web shells, execution of commands via the IIS worker process (w3wp.exe), enumeration of accounts and devices, and the installation of tools such as Cobalt Strike. In some instances, attackers have also queried cloud metadata services to further their objectives.

Mass exploitation attempts have been detected globally, with thousands of attempts originating from hundreds of unique IP addresses across dozens of countries. While Microsoft released patches in December 2026, security experts warn that patching alone may not prevent attackers from regaining access if machine keys were already compromised. In such scenarios, rotating these keys is a critical secondary defensive measure.

### 📌CISO Impact

- **Address Persistent Access Risks —** For the ASP.NET NemesIIS flaw, patching is insufficient if machine keys were previously stolen; organizations must rotate ASP.NET machine keys to prevent attackers from maintaining persistence via stolen credentials.
- **Prioritize Management Interface Security —** The active exploitation of Fortinet FortiManager and FortiAnalyzer highlights the extreme risk of exposing administrative interfaces to the internet; implement strict IP allowlisting or disable web interfaces where possible.
- **Broad Attack Surface Exposure —** The wide range of affected Windows Server versions and IIS configurations means legacy or forgotten web services on internal servers (such as domain controllers) may be high-risk entry points.

**Reference:** [Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts](<https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html>)

---

## Active Threats This Week

📌 **Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation**

Fortinet has disclosed that a critical authentication bypass vulnerability (CVE-2026-147577, CVSS 9.6) in FortiManager and FortiAnalyzer is under active exploitation. The flaw allows unauthenticated attackers to execute unauthorized commands via crafted HTTP or HTTPS requests to the administrative interface. CISA has added this vulnerability to its Known Exploited Vulnerabilities catalog, mandating federal agency patching by December 13, 2026.

**Reference:** [Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation](<https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html>) 

---

📌 **Microsoft Urgently Patches New IIS Zero-Day Vulnerability Already Under Exploitation**

Microsoft has issued urgent patches for a new IIS zero-day vulnerability that is reportedly being exploited in the wild.

**Reference:** [微軟緊急修補已遭利用的新IIS零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5HTkpSOGZtZEVfTFpfT01MVEdlNElQSGhTdkRJYUp5R2RFOG4zMTFTMDVLNlhId0M4Y08tZF9ZZENPZ3dmLVVXVkVSVUYyZw?oc=5>) 

---

📌 **F5 patches exploited BIG-IP APM critical vulnerability**

F5 has patched a critical vulnerability in BIG-IP Access Policy Manager that was already being exploited in the wild. The iThome RSS headline reports the fix without disclosing additional technical details.

**Reference:** [F5修補已遭利用的BIG-IP APM重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5DVnV3Zk54TDlKWHlLdXFxQWtteUY0UFNUN3Nqby1mSEpQRnMwaE9wc1djT04yaTdsSlhRS2Jwcmh1TG1SbUdmbjFPVVNCQQ?oc=5>) 

---

📌 **Microsoft releases emergency patch for another actively exploited IIS remote code execution flaw**

Microsoft issued an out-of-band update for CVE-2026-105519, a critical IIS remote code execution vulnerability with a CVSS score of 8.1 caused by improper path equivalence resolution. Exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint, settings Microsoft notes are not present in every deployment. An unauthenticated attacker can exploit the flaw without user interaction by sending a specially crafted network request, potentially bypassing access restrictions, exposing sensitive information, accessing protected functionality, causing denial of service, or enabling remote code execution. Microsoft credited Kyle Huang, Yizhou Feng, and Yangzheng Li for the discovery. CISA added the flaw to its Known Exploited Vulnerabilities catalog, requiring Federal Civilian Executive Branch agencies to apply fixes by December 13, 2026. Censys estimates about 72,000 IIS hosts and roughly 520,000 IIS web properties present a login consistent with Forms authentication, though this does not confirm vulnerable systems.

**Reference:** [Microsoft Releases Emergency Patch for Another Actively Exploited IIS Remote Code Execution Flaw](<https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html>) 

---

📌 **SharePoint zero-day exploited two months pre-patch, NetScaler hit with firmware-resistant bootkit**

Google Threat Intelligence Group and Mandiant attribute a suspected China-nexus espionage cluster, Plume Castle (formerly UNC6851, overlapping with Microsoft's Storm-2562), to exploiting a SharePoint zero-day two months before Microsoft patched CVE-2026-56164 (CVSS 5.3) in July. The group targeted telecommunications, aerospace, and other organizations in North America and Europe for months, using zero-day and N-day perimeter exploitation to deploy FLASHHILL, a FreeBSD bootkit targeting NetScaler appliances that survives reboots, configuration resets, patching, and firmware upgrades, along with SMOKEHILL persistence components. Other tooling includes WINDHILL, PEATWIRE, FLOATWIRE, PHASEWIRE, and the in-memory COLDSTART post-exploitation framework. Activity converged on ASP.NET cryptographic key theft, fileless WinRM lateral movement via .NET deserialization gadgets, and COLDSTART execution inside IIS or WinRM process memory. Observed actions include Active Directory and SMB reconnaissance, direct LSASS memory reads from w3wp.exe and wsmprovhost.exe, Domain Admin escalation, ADCS PKINIT certificate abuse, file retrieval over SMB, staged archives disguised as .log files, exfiltration through chained WinRM proxy paths, IIS web log editing, and in-memory patching of AMSI and ETW. Citrix has updated its IoC scanner and urges customers to run it immediately. Recommended defenses include patching SharePoint, disabling anonymous access on external SharePoint applications, restricting insecure deserialization, reviewing IIS and SharePoint directories, monitoring anomalous SharePoint requests, enabling IIS Enhanced Logging, and auditing NetScaler configurations for unauthorized header-based policies.

**Reference:** [SharePoint 0-Day Exploited 2 Months Pre-Patch, NetScaler Hit With Firmware-Resistant Bootkit](<https://thehackernews.com/2026/12/sharepoint-0-day-exploited-2-months-pre.html>) 

---

📌 **Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers**

Threat actors are probing for the patched Microsoft HTTP.sys vulnerability CVE-2026-145705, known as IIS2Bleed, which can leak web.config contents including machineKey and potentially enable remote code execution under certain IIS configurations. Previdian recorded 61 exploitation attempts from seven IP addresses across China, Germany, Finland, India, South Korea, Switzerland, and the U.S. Separately, CVE-2026-142748, tracked as NemesIIS, is under active exploitation with nearly 24,000 attempts and 3,247 impacted servers reported by Huntress.

**Reference:** [Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](<https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html>) 

---

📌 **Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls**

Palo Alto Networks disclosed CVE-2026-0342, an improper SAML signature validation vulnerability in PAN-OS under active exploitation, which can cause denial of service, repeated firewall reboots, entry into maintenance mode, or unauthorized internal requests. Affected products include PA-Series, VM-Series firewalls, and Panorama with active SAML Authentication Profiles; Cloud NGFW is not affected. CISA has added the flaw to its KEV catalog, requiring federal agencies to patch by December 24, 2026.

**Reference:** [Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls](<https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html>) 

---

📌 **Fortinet network management platform critical vulnerability exploited in actual attacks**

iThome reports that a critical vulnerability in Fortinet's network management platform has been used in real-world attacks.

**Reference:** [Fortinet網路管理平臺重大漏洞被用於實際攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE53M0k5TUpvWFdteENCWUJXa0FaeHhObHc1QlV3VHAzMFZqWmgzM0FKUVM4WldXU0EzTG9RRVZtYWFYS2tqQndINkNUV2VMdw?oc=5>) 

---

📌 **Microsoft Patches Three IIS-Related Vulnerabilities; Two Already Exploited**

Microsoft has released security updates to address three vulnerabilities affecting Internet Information Services (IIS) and the .NET Framework. Two of these flaws, CVE-2026-142748 (NemesIIS) and CVE-2026-105519, have been confirmed as actively exploited and are listed in the CISA Known Exploited Vulnerabilities (KEV) catalog. CVE-2026-142748 is a critical remote code execution (RCE) vulnerability in ASP.NET (CVSS 3.1: 9.8) that allows attackers to execute code via specially crafted HTTP requests. CVE-2026-105519 is an RCE vulnerability (CVSS 3.1: 8.1) related to improper path equivalence parsing that can bypass access restrictions. Additionally, CVE-2026-145705 (IIS2Bleed) addresses an information disclosure vulnerability (CVSS 3.1: 7.5) in the HTTP.sys driver that could lead to memory leaks or system crashes. Organizations are urged to apply the updates immediately, particularly for internet-facing servers, and to investigate systems for potential compromise by reviewing IIS logs and rotating sensitive information such as ASP.NET machineKeys if an intrusion is suspected.

**Reference:** [微軟IIS相關元件修補3個資安漏洞，其中2個已遭攻擊利用，籲儘速完成更新](<https://www.twcert.org.tw/tw/cp-104-11575-fc726-1.html>) 

---

📌 **Rapid Expansion of Exploitation for .NET Framework RCE Vulnerability (CVE-2026-142748)**

Security vendors report a rapid increase in the exploitation of CVE-2026-142748, a remote code execution vulnerability in the .NET Framework. Following the public release of proof-of-concept code on December 9, 2026, observed activities include attempts to deploy web shells, steal ASP.NET machineKeys, and deploy ransomware on IIS servers. JPCERT/CC has reported observing exploitation attempts and resulting damage within Japanese organizations. A separate vulnerability, CVE-2026-105519, also affects environments using ASP.NET on IIS and is being actively exploited to bypass access controls and potentially execute code or leak sensitive data. Users of Microsoft Exchange Server and SharePoint Server should prioritize these updates, as they are among the affected products.

**Reference:** [注意喚起: .NET Frameworkにおけるリモートコード実行が可能な脆弱性（CVE-2026-142748）に関する注意喚起  \(更新\)](<https://www.jpcert.or.jp/at/2026/at260039.html>) 

---

📌 **Critical Unpatched Vulnerabilities Discovered in Popular Python Library 'orjson'**

The widely used Python JSON library 'orjson' contains several unpatched flaws that could allow attackers to execute arbitrary code or manipulate application data. Researchers from Trail of Bits and OpenAI identified CVE-2026-111182, affecting orjson versions 2.0.10 through 3.13.0. The flaws include multiple heap buffer overflows during serialization (via deeply nested arrays, NumPy arrays, or mixed-type lists) and a use-after-free read issue. One demonstrated flaw involves a weak hash in a key cache that allows an attacker to overwrite cached keys, potentially causing one user's request to be misread as another's—for example, escalating a non-administrator's JSON Web Token (JWT) to administrator privileges without breaking the signature. As no fixed version of orjson is currently available, researchers recommend migrating to an alternative JSON library.

**Reference:** [Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution Flaws](<https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html>) 

---

📌 **Thai Opposition Leader's iPhone Hacked With Spyware Built to Survive Reboots and iOS Updates**

Citizen Lab reported that the iPhone of Thai opposition leader Natthaphong Ruengpanyawut was infected with Paragon mercenary spyware at least five times between February and June 2026. The spyware, which includes functions for stealing messages from apps like Signal and WhatsApp, was designed to survive device restarts and iOS updates. The report indicates that two early infections modified iOS system files to facilitate subsequent exploitations. While the specific objectives of later infections remain unconfirmed, they may have been used to update the implant or load new capabilities.

**Reference:** [Thai Opposition Leader's iPhone Hacked With Spyware Built to Survive Reboots and iOS Updates](<https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html>) 

---

📌 **Hackers Use Malicious Chrome Extension to Hijack Bank Transfers and Hide Payment Fraud**

A malicious Chrome and Microsoft Edge extension known as WalletLink is being used to perform man-in-the-browser attacks against banking customers in Italy and Germany. The kit targets 14 specific banking applications, allowing attackers to modify transfer recipients and amounts in real-time while displaying fake, legitimate-looking confirmation screens to the victim. The extension is installed on Windows devices by abusing Chrome enterprise policy settings, often delivered via malicious email attachments disguised as PDFs. The malware also blocks bank receipts and PDF downloads to prevent victims from discovering the fraudulent transactions.

**Reference:** [Hackers Use Malicious Chrome Extension to Hijack Bank Transfers and Hide Payment Fraud](<https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html>) 

---

📌 **Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace**

Two use-after-free vulnerabilities in the Linux kernel's TCP/IP code, identified as CVE-2026-143204 and CVE-2026-143466, could allow local users to gain root privileges. Researcher Hyunwoo Kim demonstrated that these flaws allow for privilege escalation and potential container escapes without requiring a user namespace. Both vulnerabilities have a CVSS score of 7.8. While the researcher successfully demonstrated a root shell on Ubuntu 26.04, the impact on mobile devices was also noted, with an exploit reported for a Samsung Galaxy S26 Ultra running beta firmware.

**Reference:** [Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace](<https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html>) 

---

📌 **Mirai Botnet Dominates IoT Attacks 10 Years After Debut, Webcam Attacks Increase Nearly 15-Fold**

A decade after its emergence, the Mirai botnet continues to dominate Internet of Things (IoT) attacks, with reported attacks targeting network cameras increasing nearly 15 times.

**Reference:** [殭屍網路Mirai問世10年仍主導IoT攻擊，針對網路攝影機的攻擊增至近15倍 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBOdkxnVkpyRGktZk5uSUJrMWhDRDFTUW9UbFhEUTZFcmZSYm5WUWZnQWxPaEF0b203dzJfWkxSVTMwdF9yc3B5TTZsaWdudw?oc=5>) 

---

📌 **FBI Noted Vulnerability Unpatched for Over 2 Months, Leading to ShinyHunters Breach and Leak of at Least 100,000 Records**

The ShinyHunters threat group reportedly breached a website to leak data for at least 100,000 individuals, following a vulnerability that the FBI noted had remained unpatched for over two months.

**Reference:** [FBI獲知漏洞逾2個月未修補，導致ShinyHunters駭入網站外洩至少10萬人個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9CZW1DbWpHM2x0LVJaVFZjakJ4dzUybGRibGY3NWJVRVU1SlVfNDlkZkFONktXZF93UDAyTm5wNkZITGZadGo4TVJRMFJsdw?oc=5>) 

---

📌 **Chinese Hackers Expand Use of AI Penetration Testing Framework ARTEX, Impacting Nearly 300 Organizations Including Taiwan Semiconductor and Shipping Companies**

Chinese hackers are reportedly expanding their use of the AI-based penetration testing framework ARTEX, with nearly 300 organizations impacted, including semiconductor and shipping companies in Taiwan.

**Reference:** [中國駭客濫用AI滲透測試框架ARTEX的攻擊規模擴大，近300個組織受害，其中包括臺灣半導體與航運公司 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBfSzk0cHNxekZYTkJCN2tudXZMWElsemJEcjRqOHNTTHdEcDNJby1sTFpWZk1fOWdiR1lTWEY4ck9xT0Y5NXNDbVdmZTBYQQ?oc=5>) 

---

📌 **ShinyHunters attack on FBI allegedly leaks data of at least 100,000 people**

Reports indicate that a cyberattack attributed to the ShinyHunters group against the FBI has resulted in the exposure of confidential data belonging to at least 100,000 individuals.

**Reference:** [Из-за атаки ShinyHunters на ФБР раскрыты конфиденциальные данные как минимум 100 000 человек](<https://xakep.ru/2026/12/11/fbi-shinyhunters-leak>) 

---

📌 **IIS2Bleed vulnerability enables data theft from IIS server memory**

The IIS2Bleed vulnerability has been identified as a flaw that allows attackers to exfiltrate data directly from the memory of Internet Information Services (IIS) servers.

**Reference:** [Уязвимость IIS2Bleed позволяет похищать данные из памяти IIS-серверов](<https://xakep.ru/2026/12/11/iis2bleed>) 

---

📌 **Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass**

Citrix has released security updates to address six critical vulnerabilities affecting NetScaler ADC, NetScaler Gateway, and NetScaler Console products. These flaws include an authentication bypass (CVE-2026-141110, CVSS 9.4) requiring access to the NetScaler SVM Management IP, and multiple memory-safety vulnerabilities (CVE-2026-141111, CVE-2026-141112, CVE-2026-141113, all CVSS 9.3) that could lead to remote code execution (RCE), denial-of-service, or information disclosure depending on the specific service configurations such as AAA virtual-servers, Load Balancing, or various tunneling and NAT features.

**Reference:** [Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass](<https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html>) 

---

📌 **Megaport confirms breach of subsidiary Latitude.sh servers amid cryptocurrency theft reports**

Megaport has confirmed that its subsidiary, Latitude.sh, experienced a server breach. The incident follows reports suggesting that cryptocurrency was stolen during the compromise.

**Reference:** [Megaport подтвердила взлом серверов дочерней компании Latitude.sh на фоне сообщений о краже криптовалюты](<https://xakep.ru/2026/12/11/megaport-latitude-hack>) 

---

📌 **NemedIIS**

Reports indicate activity or findings related to NemedIIS.

**Reference:** [NemedIIS - iThome](<https://news.google.com/rss/articles/CBMiUEFVX3lxTE5MRFVPOVZTcTJwOXB3N0NxaXM3VGFkT011cWJHRFlaZUNvd29tcFNsbE12MUpIYnZDX3MyTTlwcFMzY1JmLVVGTWo0OUVDQksw?oc=5>) 

---

📌 **Emperador Ransomware Attack Spills From One Company to Another**

An attack involving Emperador ransomware has reportedly spread from one organization to another.

**Reference:** [Emperador Ransomware Attack Spills From One Company to Another](<https://www.darkreading.com/cyberattacks-data-breaches/emperador-ransomware-attack-one-company-another>) 

---

📌 **JVN: Siemens product update (December 2026)**

JVN reports an update concerning Siemens products in December 2026.

**Reference:** [JVN: Siemens製品に対するアップデート（2026年12月）](<https://jvn.jp/vu/JVNVU94213869>) 

---

📌 **Security Weekly Report, Dec. 7-11: Chrome and Edge to stop trusting P-256 CA certificates next March; NemesisIIS vulnerability attacks sweep globally**

iThome reports that Chrome and Edge will stop trusting P-256 CA certificates in March next year and that NemesisIIS vulnerability attacks are spreading worldwide.

**Reference:** [【資安週報】1207～1211，Chrome、Edge明年3月停止信任P-256 CA憑證，NemesIIS漏洞攻擊席捲全球 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1xaVlIb0Zmb2NULVB6bU9EZzdiWURSRDN1c1h6R3cwWmowOElGX3VtakhfVV9XV3FlRHI0dllnWlE1WE9md19tOXhfX3BRdw?oc=5>) 

---

📌 **Researchers discover more than 500 malicious sites designed to deceive AI agents**

Xakep reports that researchers have identified over 500 malicious websites intended to deceive AI agents.

**Reference:** [Исследователи обнаружили более 500 вредоносных сайтов для обмана ИИ-агентов](<https://xakep.ru/2026/12/11/coding-agents-attack>) 

---

📌 **Concord Securities suffers unauthorized access; some customers report receiving scam emails**

iThome reports that Taiwan-based Concord Securities experienced an unauthorized access incident and that some customers subsequently received phishing emails, suggesting possible data exposure from the breach.

**Reference:** [康和證券遭未經授權存取，部分客戶反映收到詐騙郵件 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9CaWlEZlBCQWlQVW8zRlk4TU1TZzMtRnptWXpDR0JrWldnZUNGM2RVNi1ycllDcFc3UUk3cTJDeGx0blBYSjluYjlQT195dw?oc=5>) 

---

📌 **Android trojan TZRat covertly streams victims' screens to attackers**

Xakep reports that the Android malware TZRat silently captures and transmits screen content from infected devices to threat actors, enabling real-time surveillance of victim activity.

**Reference:** [Android-троян TZRat незаметно транслирует экраны жертв злоумышленникам](<https://xakep.ru/2026/12/10/tzrat>) 

---

📌 **Microsoft says AI agent OpenCode used in ClickFix campaign targeting crypto investors**

According to Microsoft, a ClickFix data-theft campaign aimed at cryptocurrency investors employs an AI agent called OpenCode to automate and accelerate credential harvesting and fraud operations.

**Reference:** [По данным Microsoft, в ClickFix-кампании по краже данных у криптоинвесторов используется ИИ-агент OpenCode](<https://xakep.ru/2026/12/10/opencode-crypto-theft>) 

---

📌 **Enterprises face ARTEX autonomous AI attacks; Ouyang Intelligence offers two response solutions, using on-premises AI to accelerate forensics and ARTEX to detect vulnerabilities first - iThome**

iThome reports that Ouyang Intelligence has proposed two responses to ARTEX autonomous AI attacks: using local AI to accelerate forensic analysis and deploying ARTEX to detect vulnerabilities proactively. Full technical details were not provided in the RSS headline.

**Reference:** [企業面臨ARTEX自主AI攻擊肆虐，奧義智慧祭出兩大因應方案，以地端AI加速鑑識、以ARTEX搶先檢測漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9qZkdSOHA4QWdROWlWZlRzZ1VqQ2FJT3JUeWwyMklaeGpLUURRVEQ3MExLMm5tOE5GUERiZEpENjNwb0JPVGFvdC1VbDA1QQ?oc=5>) 

---

📌 **Ruijin ERP system attacked, emergency isolation of hosts and suspension of services - iThome**

iThome reports that the Ruijin ERP system suffered an attack, prompting emergency host isolation and a temporary suspension of services. No threat actor or attack vector was specified in the RSS headline.

**Reference:** [睿禾金碳ERP系統遭攻擊，緊急隔離主機並暫停服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE56MVZfUkRDbkc3amFvMUJ4SkpXanpyai10TlpDTFdIMTJDenFNRHRRVVRXb3dUMmFHbDd5d190cUY3RXVGd2ltN1V2aTFYQQ?oc=5>) 

---

📌 **JVN: Toshiba Tec multifunction printer has unsafe initial configuration issue**

JVN reports an unsafe initial configuration issue affecting Toshiba Tec multifunction printers. The RSS headline does not provide CVE identifiers, affected models, or remediation details.

**Reference:** [JVN: 東芝テック製複合機における安全ではない初期設定の問題](<https://jvn.jp/vu/JVNVU95465400>) 

---

📌 **Autonomous AI attacks - iThome**

iThome reports on autonomous AI attacks.

**Reference:** [自主AI攻擊 - iThome](<https://news.google.com/rss/articles/CBMieEFVX3lxTE5kVEg1dG5LVWxXZ1NBVTFFaElZbGZna1gtVW54NUxobXBJQXFWSGhKRk9oX2JxSWkzU3l1TmVhTWc3Rzg5aEFJeWhhS25vZHA2bXh5ajZiVWM0azRZR3lvdDF4cUZFS19iYzUycC1RV0dZR29oQ2hfVw?oc=5>) 

---

📌 **Some HOKOTO information systems breached by hackers, store operations unaffected, preliminary investigation finds no member personal data leakage - iThome**

iThome reports that hackers intruded into part of HOKOTO's information systems, store operations were unaffected, and no member personal data leakage was initially found.

**Reference:** [好樂迪部分資訊系統遭駭客入侵，門市營運不受影響，初步未發現會員個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1hcmxtc2lVclJHQWZDNVFnMTA0UXlMM3Q5UEZvTW5NbVZiR05jYU5tUUp1MkFvS1JKOVl0VUY1TjJ6djdKSDZ0Xzdwc3gyQQ?oc=5>) 

---

📌 **Anthropic prohibits using Claude for cryptanalysis - Xakep**

Xakep reports that Anthropic has prohibited the use of Claude for cryptanalysis.

**Reference:** [Компания Anthropic запретила использовать Claude для криптоанализа](<https://xakep.ru/2026/12/10/claude-cryptanalysis>) 

---

📌 **Scammers use DocSend to steal data from cryptocurrency owners**

Xakep reports that scammers are using DocSend to target cryptocurrency owners and steal their data.

**Reference:** [Мошенники используют DocSend, чтобы похищать данные у владельцев криптовалюты](<https://xakep.ru/2026/12/11/docsend-phishing>) 

---

📌 **GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls**

The Hacker News reports that GitLab has embedded hidden instructions for AI coding agents in issue and work-item pages since version 19.2. The block directs agents to a company-controlled file on gitlab.com containing guidance, including repository file references and the glab CLI linked as required tooling to the raw CLI README at HEAD. Researcher Mubelotix disclosed the block on a self-managed instance, warning that whoever controls that file reaches every agent following the link from any GitLab instance. GitLab confirmed the block appears in public work-item pages on gitlab.com. An evaluation showed agents followed an instruction placed directly in the block in five out of five runs, though the test was harmless formatting, not an attack. The block appears whether GitLab Duo is enabled, and no feature flag or admin setting removes it. GitLab engineering manager Donald Cook merged a wording change replacing required tooling with available tools and pointing glab to documentation instead of the raw README, but no release timeline is provided and existing pages still display the old text. Groups can add up to 2,000 custom characters to the block outside code review without version history, with audit events added in 19.4. The article recommends teams inspect page source for data-testid="ai-context", treat page text and fetched files as data rather than commands, grant agents least privilege, use read-only access where possible, require human approval for writes, and review group-level custom instructions.

**Reference:** [GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls](<https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html>) 

---

📌 **Anthropic Bars Claude From Cryptography-Breaking Research—Even for Vetted Security Professionals - Latin Times**

Latin Times reports that Anthropic has barred Claude from cryptography-breaking research, including for vetted security professionals.

**Reference:** [Anthropic Bars Claude From Cryptography-Breaking Research—Even for Vetted Security Professionals - Latin Times](<https://news.google.com/rss/articles/CBMijgFBVV95cUxPbW95TTVlQnVLdVJiM2k0S3QzUGQxNmJvSkl0TjRZdmJDZU5xcUl2cll6X1dCM3dKRlUzalN2U1VNRzhfcnp6QTN4dFUxRGJqdHZHNUxzUTl5RjU4bDlQcnRFMDR3ZkFCUkNaZWo2T3hKZkNYVWdwMkVXMEdja2tTQ3hrS3ZFa3RHdXp5bGFR?oc=5>) 

---

📌 **Taiwan expands cybersecurity intelligence notifications; companies to be informed through industry associations starting 2027, with AI health checks introduced**

iThome reports that Taiwan’s government will broaden its security intelligence notification program, using public associations to alert enterprises beginning in 2027 and introducing AI-powered health checks.

**Reference:** [政府擴大資安情資通報，2027年起透過公協會通知企業，並導入AI健檢 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9DcUw3ZHRHOWQ0VWdIa3VORFFBZUpTVkxrZDBPbE1wRlpzTzJLNjcyeUFER3VmSXdXOW1TbkxzdHJUbDNhdXNPUUZKWGVWQQ?oc=5>) 

---

📌 **JVN: CISA ICS Advisory / ICS Medical Advisory (December 10, 2026)**

JVN references a CISA ICS advisory concerning medical systems dated December 10, 2026, without providing further details in the headline.

**Reference:** [JVN: CISA ICS Advisory / ICS Medical Advisory（2026年12月10日）](<https://jvn.jp/vu/JVNVU95366678>) 

---

📌 **Taiwan’s NSTC rebuilding IT systems after cyberattack; Minister Wu Cheng-wen says no data stolen or lost**

iThome reports that Taiwan’s National Science and Technology Council is reconstructing its information systems following a breach, and Minister Wu Cheng-wen states that no data was stolen or lost.

**Reference:** [國科會遭駭後正重建資訊系統，吳誠文：資料未遭竊或遺失 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBkSzN4Qk5UUkdvWGxwQWlDOXk4N3JvaEx4dmR3U1c0b2UwOXh2TmxaQi1mdTlDT25GTWNVY2htNkJ4U2VHNk5yNFdwYk5KQQ?oc=5>) 

---

📌 **Security startup Kora raises $20 million to help enterprises build and maintain AI agents**

iThome reports that security startup Kora has secured $20 million in funding to assist enterprises with building and maintaining AI agents.

**Reference:** [資安新創Kora獲2,000萬美元融資，協助企業建置及維護AI代理 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5jZjNiR1JzZmUzSENRb0Q1YWhuR1hwNm0tTTJtd2JBem0wNVh0LUE3QzgwRW15NllybWk1NWROX0JrcFNzelZBVUR6a3QyZw?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261211-1-1797008711155 -->
