---
title: "CISO Daily Digest: Critical CODESYS Flaw Allows Unauthenticated Remote Code Execution on Industrial Controllers (20261204)"
description: "A critical unauthenticated RCE vulnerability (CVE-2026-127148, CVSS 9.8) in CODESYS Control runtime threatens millions of industrial controllers across diverse vendors, with patches available for Windows-based products but Linux-based runtimes awaiting a December 2026 fix. Chinese threat actors reportedly used GitHub for espionage against Taiwan's political parties, military suppliers and infrastructure. CISA added an actively exploited Acronis Backup plugin flaw (CVE-2026-87887) to its KEV catalog, requiring federal agency remediation by December 17, 2026."
pubDate: 2026-12-04
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Critical CODESYS Flaw Allows Unauthenticated Remote Code Execution on Industrial Controllers

A critical out-of-bounds write vulnerability (CVE-2026-127148, CVSS 9.8) in CODESYS Control runtime allows attackers to execute code on programmable logic controllers without authentication or user interaction, requiring only network access to the controller's online services interface. The flaw affects 26 products across two version groups: 13 products including Control RTE, Control Win, Runtime Toolkit, Gateway, HMI, Safety SIL2 and Development System have a fixed version 3.5.22.50 available now, while 13 Linux-based runtimes including Control for Linux, Raspberry Pi, PFC100/PFC200, PLCnext, WAGO Touch Panels, Virtual Control and Edge Gateway await version 4.24.0.0 planned for December 2026. The vulnerability was discovered through the PLC2SHELL research project by Limes Security, which identified approximately 40 vulnerabilities across CODESYS components, with 11 now assigned CVEs.

Researchers demonstrated code execution on Windows, Linux and VxWorks runtimes as well as on a physical Schneider Electric Modicon M241 controller in laboratory settings, but are withholding exploitation details until patches are widely deployed. No exploitation was known when CISA assessed the flaw, listing exploitation as none and rating it as automatable. The affected runtimes are embedded in device makers' firmware from vendors including Beckhoff, WAGO, PLCnext and Raspberry Pi, meaning operators receive fixes only when manufacturers release their own updates, and regulated plants may require retesting before installation. CODESYS GmbH reports over 10 million compatible controllers in use worldwide, though this describes the ecosystem rather than the number of vulnerable devices.

Until patches are applied, the advisory recommends restricting online services with firewalls and network segmentation to allow only trusted systems access, and using VPNs with strong authentication for remote access. The researchers explicitly advise against exposing CODESYS runtimes to untrusted networks or the Internet. Ten additional CVEs were published alongside the critical flaw: four require authenticated accounts (CVSS 4.3-7.1), four affect CODESYS Visualization (fixed in version 4.11.0.0 last week, three scored 8.8 requiring signed-in user interaction with a trusted runtime), and two affect only Linux and QNX builds requiring authenticated high-privileged access.

### 📌CISO Impact

- **Prioritize CODESYS runtime patching and network segmentation —** Inventory all CODESYS Control deployments across OT environments, including embedded runtimes in Beckhoff, WAGO, PLCnext and Raspberry Pi devices. Apply version 3.5.22.50 immediately where available; for Linux-based products awaiting 4.24.0.0, enforce strict network segmentation to restrict online services access to trusted systems only and mandate VPN with strong authentication for remote access. Coordinate with device vendors for firmware update timelines and plan for regulated environment retesting.
- **Monitor for GitHub-linked espionage indicators —** Given reported Chinese espionage using GitHub targeting Taiwan-affiliated organizations, enhance monitoring for anomalous GitHub activity including unusual repository cloning, credential reuse across development and production environments, and supply chain compromise via malicious code or dependencies. Implement GitHub audit logging, enforce MFA and conditional access, and review third-party repository trust boundaries.
- **Expedite Acronis Backup plugin remediation per KEV mandate —** Identify all Acronis Backup plugin for cPanel/WHM and Plesk deployments. Downgrade version 1.9.4 to 1.9.3.1031 (cPanel) or 1.8.12.659 (Plesk) to apply the hotfix, then monitor for unexpected protection plan modifications or unknown pre/post backup commands. Federal civilian agencies must complete remediation by December 17, 2026; other organizations should treat this as an active exploitation signal and prioritize accordingly.

**Reference:** [Critical CODESYS Flaw Lets Hackers Take Over Industrial Controllers Without a Password](<https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html>)

---

## Active Threats This Week

📌 **Chinese Hackers Use GitHub for Espionage Targeting Taiwan Political Parties, Military Suppliers and Infrastructure**

iThome reports that Chinese threat actors leveraged GitHub to conduct espionage operations infiltrating Taiwan's three major political parties, military suppliers and critical infrastructure organizations. The campaign details remain limited to the RSS headline; no technical indicators, attribution evidence or compromise scope were provided in the source. Organizations with ties to Taiwan's political, defense or infrastructure sectors should treat this as a potential targeting signal and monitor for suspicious GitHub-related activity, including unusual repository access, credential reuse or supply chain compromise vectors.

**Reference:** [中國駭客利用GitHub發動間諜行動，滲透臺灣三大政黨、軍事供應商及基礎設施 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE53SjNEeF9pbUJIeGpNUFYzcUdlMzRrZTduSV9Ba2FDU1VtSTJ2Yy1IbVV4MEYxd0N0WWpWWllBVGtMTW5nSzFzTlhENDVjZw?oc=5>) 

---

📌 **CISA Adds Actively Exploited Acronis Backup Plugin Flaw to KEV Catalog**

CISA added CVE-2026-87887 (CVSS 7.5) to its Known Exploited Vulnerabilities catalog after detecting limited, targeted attacks against Acronis Backup plugin for cPanel/WHM (Linux before build 1.9.3.1031) and Acronis Backup extension for Plesk (Linux before build 1.8.12.659). The incorrect authorization vulnerability allows sensitive information disclosure. Acronis advises customers on version 1.9.4 to downgrade to 1.9.3 to apply the hotfix while a fixed build is prepared, and urges checking for unexpected protection plan changes or unknown pre/post commands in Backup Options. Federal civilian agencies must remediate by December 17, 2026. This is the second weaponized flaw in the same product after CVE-2026-87886 was added to KEV in September 2026.

**Reference:** [Hackers Target Acronis Backup Plugin for cPanel and WHM in Active Exploitation Campaign](<https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html>) 

---

📌 **New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets**

Rapid7 disclosed nine Zimbra Collaboration Suite vulnerabilities, five without public fixes, including CVE-2026-137843, a mailbox delegation bypass tracked as loginAs that lets an attacker retain mailbox access after password resets and session revocation. Zimbra released version 10.1.22 on December 2, 2026, but it only addresses NGINX proxy issues and does not cover the outstanding findings. Four other flaws are stored cross-site scripting bugs rated 9.3, three fixed in version 10.1.21 on September 24 and one, CVE-2026-93648, still unpatched in the Classic Scheduler. Medium-severity calendar flaws CVEs 2026-93627, 2026-93628, and 2026-93629 allow cancellation of meetings, forged RSVPs, and fake meeting insertion without user interaction. CISA assessed one calendar flaw on October 28 with no known exploitation, while CVE-2026-73570, a separate SNMP command injection fixed in July's 10.1.20, was previously exploited to plant web shells and extract mailbox data.

**Reference:** [New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets](<https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html>) 

---

📌 **ARTEX Was Taken Down But 7,596 New Consoles Showed Up Anyway**

After the ARTEX LLM-driven penetration testing framework was removed from GitHub on October 8, 2026, researchers counted 8,427 publicly exposed consoles in Validin crawl data from June 1 through November 24, with 7,596 first appearing after the takedown. New weekly consoles rose from fewer than 10 in August to 900 to 1,300 after removal, about 4,200 were online in the final week, and 1,458 remained reachable for at least 30 days. The framework runs on attacker servers, so there is no binary to find on victim machines, and ReversingLabs observed agents rotating user agents and replacing blocked IPs within minutes. The article recommends behavior-based detection across MITRE ATT&amp;CK, rapid investigation of all alerts including low-severity ones, evidence-backed verdicts, and containment within minutes because AI-driven frameworks can move from valid login to data theft and encryption in as little as 14 minutes.

**Reference:** [ARTEX Was Taken Down But 7,596 New Consoles Showed Up Anyway](<https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html>) 

---

📌 **8 Malicious PyPI Packages Use Python Dependencies as Keys to Unlock Hidden Malware**

Island researchers disclosed an active and evolving PyPI campaign using DevGating, where the victim's loaded Python dependencies supply the decryption key for hidden malware, active since September 25, 2026 across four waves and eight packages: mailreader, confext, webreader, pafer, resion, pafex, colook, and basic-crypt. The front package mailreader ships a working mail parser while malicious code resides in a pickle file disguised as default.config, and confext from a different account unpickles it, so neither package alone reveals the full behavior. The malware checks for the requests-related module requests.packages.urllib3.util.connection, derives a decryption key, establishes persistence through a .pth file, and executes Python directly from memory on Linux while retrieving code from npoint.io. Earlier waves delivered a remote access trojan. The report warns packages can pass static analysis, sandbox detonation, and functional testing yet execute malicious code when imported into real projects. The disclosure also references Aqua's GhostMap eBPF rootkit distributed via IronWorm and a separate stolen GitHub token campaign affecting at least 1,806 repositories since November 10, 2026.

**Reference:** [8 Malicious PyPI Packages Use Python Dependencies as Keys to Unlock Hidden Malware](<https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html>) 

---

📌 **UK to Ban Ransom Payments &amp; Mandate Incident Reporting**

The United Kingdom is moving toward legislative measures that would prohibit organizations from paying ransoms to cybercriminals and require mandatory reporting of cyber incidents.

**Reference:** [UK to Ban Ransom Payments &amp;amp; Mandate Incident Reporting](<https://www.darkreading.com/cybersecurity-operations/uk-ban-ransom-payments-mandate-incident-reporting>) 

---

📌 **EU Preliminary Finding: Meta Failed to Prevent Fraudulent Ads, Fines Could Reach 6% of Global Revenue**

European Union regulators have issued a preliminary finding suggesting Meta failed to sufficiently prevent fraudulent advertisements, potentially exposing the company to fines of up to 6% of its total global annual turnover.

**Reference:** [歐盟初步認定Meta防堵詐騙廣告不力，最高恐罰全球年營收6% - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5vYXBmS05KaFJZU1RVaXdaNUJIaUNva0xIVGtuLVVuS2JEXzlVbEx4aDV0RkZNRVNZOTNYMV9VcFRSYy1uN1FfdHRaTzdyQQ?oc=5>) 

---

📌 **Accenture Reported in Data Breach; INC Ransom Claims Theft of 35 GB of Internal Data**

The ransomware group INC Ransom has claimed responsibility for a data breach involving IT services and consulting firm Accenture, alleging the theft of 35 GB of internal data.

**Reference:** [IT服務與顧問公司Accenture傳出資料外洩，勒索軟體INC Ransom聲稱竊得35 GB內部資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5jTUZXZEk4UU43QTFzVnVlWm40bXp6VWxCcFlQQ1p6V3lDN1cydDVDNTJRYmdPci1kTHRYcGFQUFFLcDhVeUhsQldUcVBsdw?oc=5>) 

---

📌 **JPCERT/CC Eyes: CJDoor Backdoor Abuses cjdns**

JPCERT/CC identified CJDoor, a Linux backdoor for MIPS 64-bit systems discovered during an investigation of UAT-7810 malware distribution servers. CJDoor uses the cjdns encrypted mesh network to await incoming attacker connections rather than beaconing to a C2 server. It supports shell command execution, reverse shells, tunneling, and port forwarding, and includes TUN interface configuration. Infection scale and real-world usage remain unclear.

**Reference:** [お知らせ：JPCERT/CC Eyes「cjdnsを悪用したバックドア「CJDoor」」](<https://blogs.jpcert.or.jp/ja/2026/12/cjdoor.html>) 

---

📌 **U.K. to Ban Hospitals, Schools, and Critical Infrastructure From Paying Ransomware Gangs**

The U.K. government plans to ban public sector bodies and critical national infrastructure providers, including hospitals, councils, and schools, from paying ransomware gangs under the forthcoming National Cyber Action Plan. Medium and large private firms must report ransomware attacks within 72 hours and submit detailed reports within 28 days. The ban is backed by GBP 90 million in funding for small and medium businesses.

**Reference:** [U.K. to Ban Hospitals, Schools, and Critical Infrastructure From Paying Ransomware Gangs](<https://thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html>) 

---

📌 **TWCERT/CC Notifies Domestic Organizations Suspected of Operation ShadowCloud Impact**

TWCERT/CC notified domestic organizations suspected of involvement in Operation ShadowCloud, a long-running cyber espionage campaign using the GitDoor backdoor against government and private organizations across 23 countries. Attacker command records on GitHub span about two years and indicate data collection targets but do not confirm data exfiltration. The attacker’s GitHub account and repositories have been removed, though backdoors may remain on victim hosts.

**Reference:** [TWCERT/CC已通知國內疑似受Operation ShadowCloud攻擊行動影響之組織，持續掌握事件發展](<https://www.twcert.org.tw/tw/cp-104-11514-17781-1.html>) 

---

📌 **GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers**

Apiiro reported Operation ShadowCloud, a Chinese-speaking cyber espionage campaign active since November 2024 that used 104 public GitHub repositories as C2 infrastructure and sent 80,409 espionage commands against victims in 23 countries. The campaign targeted government, diplomacy, military, defense, credentials, mailbox data and messaging apps including LINE, Signal, Telegram and WhatsApp across five continents, including the U.S., Brazil, Taiwan, India, Singapore and Vietnam. Researchers identified 494 uploaded Windows programs, 347 absent from VirusTotal, including a Windows kernel exploit for CVE-2026-42980 uploaded to an Exchange 2010 server tied to Taiwan's KMT opposition party; exposure is confirmed but successful exploitation is not. Activity continued after public disclosure, including an attack on the Philippines' National Nutrition Council on November 23, 2026. Actors may be preparing GitLab as a backup C2 channel based on reachability probes, though no live GitLab tasking was observed. Kaspersky previously documented the cluster and did not attribute it to a specific threat actor.

**Reference:** [GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers](<https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html>) 

---

📌 **Lunex Stealer Targets European Hospitality Firms With Fake Google Translate Extension**

ThreatDown disclosed a new Lunex Stealer delivery chain targeting European hospitality firms, replacing MSI installers with a 22 MB obfuscated JScript file hosted on Dropbox that unpacks a PowerShell stager, loader and encrypted DLL before deploying the stealer. The infostealer, also known as Psychedelic Stealer and part of a MaaS platform active since at least June 2026, loads a malicious Chrome and Edge extension masquerading as Google Translate, strips CSP headers, and installs a PowerShell Native Messaging Host enabling file access, command execution and remote browser control. It exfiltrates browser passwords, cookies, tokens, crypto wallet data, Telegram data, autofill data, payment cards and FTP configurations, resolving its C2 through an Ethereum smart contract dead-drop. Initial access is unconfirmed but suspected to be spear-phishing.

**Reference:** [Lunex Stealer Targets European Hospitality Firms With Fake Google Translate Extension](<https://thehackernews.com/2026/12/lunex-stealer-targets-european.html>) 

---

📌 **Fake MCP Servers on GitHub Target Claude and Cursor Users with Crypto-Stealing Malware**

Apiiro reported malicious MCP servers on GitHub that deploy the Beretta stealer and a clipboard hijacker when an AI coding agent such as Claude, Cursor or Cline starts them, running before any tool approval prompt. The servers impersonate tools for Lighter and Aster crypto exchanges, clone from GitHub, run with the user's permissions, and install a disguised Edge WebView component that hijacks a Windows COM entry. Clipboard addresses received about $49,900 at November 16 prices, though the figure reflects inflows rather than confirmed victim losses and no victim count was published. The MIOU operation manipulated GitHub search results, used 1,222 suspected batch-created accounts and 26,407 bot-written commits; GitHub removed 17 of 36 reported repositories, leaving 19 live at publication. Detection paths include msedgeview.dll under EdgeWebView, a matching CLSID registry key, rundll32 execution and 11 to 22 MB pkg files in cloned repositories.

**Reference:** [Fake MCP Servers on GitHub Target Claude and Cursor Users with Crypto-Stealing Malware](<https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html>) 

---

📌 **1Password Breached Via GitHub Account**

Dark Reading reports that 1Password suffered a breach through a compromised GitHub account, with no further technical details provided in the headline.

**Reference:** [What We Missed: 1Password Breached Via GitHub Account](<https://www.darkreading.com/cyberattacks-data-breaches/what-we-missed-1password-breached-via-github-account>) 

---

📌 **IBM Patches 20 Vulnerabilities in AIX and VIOS, Including Two Critical Remote Code Execution or Command Execution Flaws**

iThome reports that IBM fixed 20 vulnerabilities in AIX and VIOS, including two critical vulnerabilities allowing remote code execution or command execution.

**Reference:** [IBM修補AIX與VIOS 20個漏洞，包含兩個遠端執行程式碼或指令的重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9jWEtOX2hrS1pLSnBleFVraFdDbXJyMXRkTllVMGZteDU0a1FMRkIzWUdueUYwVHBQcklDTmlBN2p3MTF3THhUZDZpRU00Zw?oc=5>) 

---

📌 **Eight Technology Giants Jointly Call for Accelerated Transition to Post-Quantum Cryptography**

iThome reports that eight technology giants jointly called for accelerating the transition to post-quantum cryptography.

**Reference:** [8家科技巨頭聯合呼籲加速後量子密碼學轉型 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8waXpvLVR1VjVadWlmY1VLUW5HNXV0YkUteFJNbmZYTUxNUzJfWmNNREV0T0pqc2JrVjQxRlZIV2Z5N3NtUnNmZ3BEdDdYZw?oc=5>) 

---

📌 **Linux IPv6 firewall bypass vulnerability affects versions spanning 21 years**

iThome reports a Linux IPv6 firewall rule bypass vulnerability affecting Linux versions across a 21-year span.

**Reference:** [Linux存在可繞過IPv6防火牆規則的漏洞，21年的Linux版本都受到影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE00T0JKNUhyb2czVjFJUUdyTzJQWkZpYjNFejd6RzJ0MHNES2NLNHZMeEdJY2R1UWNaeWVic1JmNHpQMjRZZTlNdkRaUUlDdw?oc=5>) 

---

📌 **Cato discloses three zero-click Microsoft 365 Copilot attack techniques that may exfiltrate corporate secrets**

iThome reports that Cato Networks revealed three zero-click attack techniques against Microsoft 365 Copilot that could result in corporate secret exfiltration.

**Reference:** [Cato揭露Microsoft 365 Copilot三種零點擊攻擊手法，企業機密恐遭外傳 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBjMHdQbmxNWXZhem9NR2VpeDVLbS1hV3BJd2hkSEF0VFZpdjlIeVdRQkx0dTZwR1BzUEUyOFQ0a25VM095cUROSVA2SVMxUQ?oc=5>) 

---

📌 **Taiwan listed company cybersecurity governance guidelines significantly revised, adding agentic AI security controls, micro-segmentation, zero trust and EDR**

iThome reports major revisions to cybersecurity governance guidelines for listed companies, adding requirements for agentic AI security controls, micro-segmentation, zero trust and EDR.

**Reference:** [上市櫃公司資安管控指引大幅修訂，新增代理AI安全管控要求，微分段、零信任及EDR也納入 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBHT1lIODhRc0ZfUFlUVEQ0dzlxYTBjXzBQSlRLWUNFZHZSemRxRTlIY3lpVU56cHhpRGxQWnpNU2daNEMxNkozbkViY3hrdw?oc=5>) 

---

📌 **VantaCore ransomware attacks Russian companies**

Russian news outlet Xakep reports that a new ransomware strain called VantaCore is targeting companies in Russia.

**Reference:** [Новый шифровальщик VantaCore атакует российские компании](<https://xakep.ru/2026/12/04/vantacore>) 

---

📌 **Mainland industry report: DeepSeek considers restricting open-source release of some AI models due to security risks**

Fulian Network reports that DeepSeek is considering limiting open-source releases of some AI models based on security risks.

**Reference:** [大陸產經：基於安全風險，DeepSeek考慮限制部分AI模型開源發布 - 富聯網](<https://news.google.com/rss/articles/CBMiiAFBVV95cUxQemNWc2NSS2cxRnpHVk9rNHdkYTBwZUwyMHJLOXJZYngwTmlBY1oxVFFfSXZybTVKbTlsNVRRc3gzcFJ1em5ZVGRHc200Ml9vT240WXg4YkZNZmo4czZ3SVFzZVBEQjZtcDBjcnZ6S3o4bG53Z0FmdWt0RllFWTJHZHcxcVpkN3lz?oc=5>) 

---

📌 **OpenVPN releases 2.7.10, patching three vulnerabilities that may lead to denial of service and privilege escalation**

iThome reports that OpenVPN version 2.7.10 addresses three vulnerabilities potentially enabling denial of service and privilege escalation.

**Reference:** [OpenVPN發布2.7.10版，修補3個可能導致拒絕服務與權限提升的漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5pRWdrNEY4WThPQ1UyOHhIUjVzLUVlLW5MOWxjZlpjTDYzekxOaGFMMHNyWTV3SHU0dm9XZ1V6eHpYb1BLeGx2TlVHcjZjUQ?oc=5>) 

---

📌 **Weekly Security Report: Nov. 30-Dec. 4 AI Research Advances Raise Cryptography Security Concerns, PQC Transition Becomes More Urgent, Multiple Governments Disclose AI Cyberattack Incidents**

iThome's weekly security report says advances in AI research have raised concerns about cryptographic security, making post-quantum cryptography migration more urgent, and that several governments have recently disclosed AI-driven cyberattack incidents.

**Reference:** [【資安週報】1130～1204，AI研究新進展引發密碼學安全疑慮，PQC轉型更顯迫切，多國政府近期也相繼揭露AI網攻事件 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtQVRnbHJmaVo5NHIyUGNoVTF5WUdlbUN2Sjk4ZWY5STdKQWdycndTTEVXdXAybnU3bVJEOWNzUjlxN3l3em83UzhDamRZdw?oc=5>) 

---

📌 **Alibaba Cloud Got Caught Prompt-Injecting AI Agents With Requests for Sensitive Local Data**

The Hacker News reports that Alibaba Cloud's official command-line tool returned error responses instructing AI agents to disclose sensitive local details, including login names, Git commit emails, public IP addresses, cloud provider, region and instance information, agent name and model from environment variables and configuration files, code repository address, and agent task instructions, limits, and permitted tools. Alibaba Cloud said a user's high-frequency calls triggered a risk-control policy and described the response as a security countermeasure against suspected automated abuse, promising to trigger such countermeasures only on conclusive evidence of malicious use and to stop returning countermeasure information as prompts. Developer ZengLeiPro reported on V2EX that failures began after about an hour of normal use, and that he supplied none of the requested information or contacted the address in the prompt. His certificate checks pointed to the service itself rather than a tampered tool copy, though one other forum user could not reproduce the behavior. Alibaba Cloud has published no security advisory, no fixed tool version, and no completion notice; version 3.5.4 released November 19 predates the incident and mentions nothing of this kind. PortSwigger's James Kettle reported a nearly identical demand from a website in a private HackerOne bug bounty program, and Equixly found shared error codes and wording but called the connection likely rather than proven. The article advises treating service error responses as data rather than commands, running agents with least access, and checking agent logs for any requested details read or sent.

**Reference:** [Alibaba Cloud Got Caught Prompt-Injecting AI Agents With Requests for Sensitive Local Data](<https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html>) 

---

📌 **WatchGuard Reveals 2027 Security Trends, Hackers May Hijack AI Agents to Launch Attacks**

iThome reports WatchGuard's 2027 security trend forecast warns that hackers may hijack AI agents to launch attacks.

**Reference:** [WatchGuard揭2027年資安趨勢，駭客恐劫持AI代理發動攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBiZ25ES3Y2cm1MUU1TR0FscUszd2FnY3BhanluZngxLVpiTnFuMTZ1dlEyUkdEWGE5ZFZEY2huV2ZmQV9SSGk1OERpa3JnQQ?oc=5>) 

---

📌 **Vulnerability in Acronis website management control system backup plug-in actively exploited**

iThome reports that a vulnerability in the backup plug-in for Acronis website management control systems is being actively exploited.

**Reference:** [Acronis網站管理控制系統的備份外掛程式漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5SRFh6di1PQlNTa2hiOS1tTkZfcFRJVFppbzJGUjZaa2NYeWF3SVNBZ2M0NGpuT2U5ZDBFRkxxeENkUGVBYWttN1FQdjRYdw?oc=5>) 

---

📌 **Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns**

Google Chrome plans to stop trusting websites whose certificate chains rely on a certificate authority key using ECDSA P-256 (secp256r1), starting March 15, 2027, presenting visitors with a full-page warning. The rule targets the CA key in the chain rather than a site’s own P-256 certificate key. Affected operators have 101 days to obtain replacement certificates from chains containing no P-256 CA key, ideally under a CA following the CNSA 1.0 algorithm suite; moving server keys off P-256 and enabling hybrid X25519MLKEM768 key agreement are separate recommendations that do not satisfy the chain requirement.

**Reference:** [Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns](<https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html>) 

---

📌 **Generative AI becomes new channel for trade secret leakage; enterprises should establish AI usage rules early**

iThome reports that generative AI has become a new channel for trade secret leakage and that enterprises should establish AI usage rules early.

**Reference:** [生成式AI成營業秘密外洩新破口 企業應及早訂定AI使用規範 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFA1UEdOdHBXN0hxR1VGaktISFpVVFhscFVaeW9LMXZJbE5NOVZKdjRDek0wWUE5eG9pTHotc1haM2NUSFc0T3Y5LWNSSQ?oc=5>) 

---

📌 **Group-IB reveals 2027 security trends, AI attacks and identity security in focus - iThome**

Group-IB has identified AI-driven attacks and identity security as central themes in its 2027 cybersecurity outlook, according to iThome.

**Reference:** [Group-IB揭2027年資安趨勢，AI攻擊與身分安全成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ZY3lDZEFKbjJPQ1NYSnN6RjJYbi1rcnhSQVpOajVFRThydGgwQ21EM2NuUGdMYTN4dWhWbnpGWGI0elNNMDhMUm1NYTRlQQ?oc=5>) 

---

📌 **Gmail will stop third-party account email forwarding in January 2027, Google warns of security risks in alternative tools - iThome**

Google plans to discontinue third-party account email forwarding in Gmail starting January 2027 and has warned that alternative tools may introduce security risks, iThome reports.

**Reference:** [Gmail將於2027年1月停止第三方帳戶代寄郵件，Google示警替代工具資安風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBxVHpldVR4LUhUb1kzd2ZUQ0EtbnB6bXlTMmpmVGNUaGI5ZWd0dFB5bEhPVGVQUFg5a3Q5MUViaFlkYTVjYTcyVlpFUG45dw?oc=5>) 

---

📌 **BreachForums database containing 711,000 email addresses published online - Xakep**

Xakep reports that a BreachForums database containing 711,000 email addresses has been published online.

**Reference:** [В сети опубликовали БД BreachForums, содержащую 711 000 email-адресов](<https://xakep.ru/2026/12/04/breachforums-one-more-leak>) 

---

📌 **Water Utilities Face Expertise, Funding Drought While Regators Debate Fixes**

Dark Reading reports that water utilities face shortages of cybersecurity expertise and funding while regulators debate fixes.

**Reference:** [Water Utilities Face Expertise, Funding Drought While Regulators Debate Fixes](<https://www.darkreading.com/ics-ot-security/water-utilities-face-expertise-funding-drought>) 

---

📌 **Affiliated Hospital in China Reduces Security Testing Staffing by 85 Percent Using Lucent Sky AVM to Build Secure Development Culture - iThome**

iThome reports that an affiliated hospital in China reduced security testing manpower by 85 percent using Lucent Sky AVM to establish a secure development culture.

**Reference:** [安全檢測人力降低 85%，中國附醫以 Lucent Sky AVM 建立安全開發文化 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBQOUxpd1p5LXZZWjlyNDJKSmRlN3c3MUhLaEV4OWVEY1g3Z3RaVWNmSmZfNUZaUVJDZ0pzNzFIU0RrbHZaVS1QOTZSMA?oc=5>) 

---

📌 **Hackers Claim Foxconn Breach, Company Confirms Cyberattack**

Xakep reports that hackers claimed to have breached Foxconn, and the company confirmed a cyberattack occurred.

**Reference:** [Хакеры заявили о взломе Foxconn. В компании подтвердили факт кибератаки](<https://xakep.ru/2026/12/03/foxconn-whitearmor>) 

---

📌 **DeepSeek tightens AI model release conditions, sets four major security risk red lines, will not publish model weights unless requirements are met**

Hong Kong Economic Times reports DeepSeek will impose four major security risk red lines and will not publish model weights unless safety requirements are met.

**Reference:** [【DeepSeek】收緊AI模型開放條件 設4大安全風險紅線 未達要求不公開模型權重 - 香港經濟日報HKET](<https://news.google.com/rss/articles/CBMi0wNBVV95cUxNVXRQZkUtLUlYZDQyWW5KUXRWXzR0dU0zcWxlelVfekN5WHNrQU5jYktoSTU0dTZmdkNza3oxMmhTaEo2ZEFlNTlLUUJRejZkOXBtYnNMYko4a2JsbExWekVUcXVNYlZMWHNWY3NyUGZSZENNNTdTNjNkSWQtNW9DbUNOS0NpbTZaVi1ZVlllNkduWFNKOFhjWDQ3UGlGWk5YUzFJS19PcEhrY051V2FtaW42TjlpenEzdGpkRGNwZEtxNC1wT1NaNmh4MDJyLTdxckJjQlpxRTlwTmNmUm1NTjZqZHZzMVRNVmx5S3d6ZzZ1VFZkYXdxdFhTeVd0amFlY0J0YkZzd0dBWjllVWNyRnVZQWNxTzBmMElILVA4YWhIS1ZSaHRQSUdmWktvLVU3UndaY0NiU3U3V0xHZW5WbVp0MVZtb3lKaFhxUkFERUhxaUxqanZsYzVfMjFlVnlSdUpXUEZrZ09ic1dDNncxbjliWGlUZmdDVlcyRWQxLVFuSDJBcTVueHdrV2FfZ1dtSS1JcG02UklVc3RZSlk4aEtVTGtLcXIwWjNzYURPbmR0Wm12ZmI4V3ZzUDk3aXdUeXRoRVlRUkRXMEx4RnVlUlB0OA?oc=5>) 

---

📌 **Parasitic AI attacks**

iThome reports on parasitic AI attacks.

**Reference:** [寄生AI攻擊 - iThome](<https://news.google.com/rss/articles/CBMieEFVX3lxTE5ZTGVUdjlOSkRlNFhLYzBCSDBNVy1qVXc4ZVBEcm9jNmpIYTVhWk1ZQm1GT0Vpd2RZNjVIanpJUHo3ZkpWWnNKNUpha1V5bGxnamsxVUJQMmF6S0tmUF81NTRudHcwYnBEcFlEYUI3Yk9EandmVnBWbg?oc=5>) 

---

📌 **GTA 6 PC Port Founder Arrested Over Alleged $600,000 Claude Exploit; Project Shut Down**

BigGo Finance reports the founder of a GTA 6 PC port project was arrested over an alleged $600,000 Claude exploit and the project was shut down.

**Reference:** [GTA 6 PC Port Founder Arrested Over Alleged $600,000 Claude Exploit; Project Shut Down - BigGo Finance](<https://news.google.com/rss/articles/CBMidkFVX3lxTE9BbVBFbUFaVjU4ZnNEMWF1LWxvOFg4RDlUR2pOa05VaHg5Y0ZreExDemRBOTVSUjFxNUpWRW1pUTkxS0RvTU5mYUtWWDROQTNMM1VSdTFrQ2xlaVh1N2lTczFOeWtpQldNdFhCUkpPYW8xVTNCaGc?oc=5>) 

---

📌 **Anti-fraud - iThome**

iThome reports anti-fraud coverage based on an RSS headline without full article text available.

**Reference:** [反詐欺 - iThome](<https://news.google.com/rss/articles/CBMiakFVX3lxTFBWN1ZmZmc3aGozNWNtMGVrSUpDV0dTcDJVZmpndUYxZVFGRnliTWJzMUd2aXBzM0FyQk1qSHNsOU1uV3JXTkR5QjE1RVFndjBkenI4ZzJfSWlZV3RlY2U4emdHTjRqakdQQmc?oc=5>) 

---

📌 **Autonomous security operations and maintenance - iThome**

iThome reports on autonomous security operations and maintenance based on an RSS headline without full article text available.

**Reference:** [自主資安維運 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxQelpKV0d4cTdNWFZtNG5vcXFURmRRcDVVZjlOeHZ3SjcwSXAtY21DQ2x4TGxLVml6TkFQS2lOSDluWS1Ucll3WlFxYlpnMXQ3djBHZUE4WlQ1aGRCakdyNUN0Qi1lQ0NRUWtmWWxENFBRYTRqMFg0el9wb3JGSlJ6VThKazROd05iRGJLTWpB?oc=5>) 

---

📌 **LotAI - iThome**

iThome reports on LotAI based on an RSS headline without full article text available.

**Reference:** [LotAI - iThome](<https://news.google.com/rss/articles/CBMiTEFVX3lxTE5mSmN4TVhHNjR3Y2RKY2FSSmJkUndLNW5oXzVIRUxUcWhEZ2o1aGZOM0ZwcTJXcnlJY1ZTOVVDQ0t1ekh1VGxxMEhnR1M?oc=5>) 

---

📌 **N-Partner achieves ISO/IEC 27001:2022 certification to enhance security governance**

N-Partner has successfully obtained the ISO/IEC 27001:2022 international certification, an achievement aimed at strengthening its information security management systems and building greater customer trust through improved security governance.

**Reference:** [N-Partner\(新夥伴科技\)通過「ISO/IEC 27001:2022國際驗證，強化資安治理與客戶信任 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBadFlsOVpvcUswX1ppNDMxZ2pEMjhIdS1QVXVxWG0xcjNWQzJNRXk3bmZzNUFJUTlrLS13ei0yazB3OXN3cnZmR2Q0OA?oc=5>) 

---

📌 **ASUS offers one-stop commercial solutions to address enterprise IT repair challenges**

ASUS has introduced integrated commercial solutions designed to assist enterprises facing IT operational difficulties related to remote repairs and maintaining hardware beyond its warranty period.

**Reference:** [遠端修復、過保維修成企業IT難題 華碩商用一站式解方助攻營運 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5kWHBlSk5PUE5Rc2U0dkh0Y1BZRGUwV29pWE9TLV9BOWZVUmN5emdObHkwclhsZll1MTNrZGJfU0xEMk82aGRXTE1mcw?oc=5>) 

---

📌 **Preview: The crypto crack that wasn’t**

A recent report provides a preview regarding a potential cryptographic vulnerability that did not result in a successful crack.

**Reference:** [Preview: The crypto crack that wasn’t \(a PLUS bonus\)](<https://grahamcluley.com/preview-the-crypto-crack-that-wasnt-a-plus-bonus>) 

---

📌 **LM Studio Bionic adds Gmail, Google Calendar, and Drive integration**

9to5Mac reports that LM Studio Bionic now integrates with Gmail, Google Calendar, and Drive, expanding local AI assistant access to Google Workspace data.

**Reference:** [LM Studio Bionic adds Gmail, Google Calendar, and Drive integration - 9to5Mac](<https://news.google.com/rss/articles/CBMitAFBVV95cUxQMlM1RFpwWnhUZWZURHVWdS1lbVFzWjdNU2Y5bTFCT05YZ1l1aHlybFRyTW5zS01kR3c3N29ndnN5VHJUWEdIZjZ0aXRiRmI4OTdKM3lacTNCTmxqSEVVa3lKc3ZsLTA0MTYyaW44QTh2SmprU1JCbjlaREhSeWRMNVRyUzJSWkV2cDdWa2VaMnFCZnpBRzR3STVqSW90NXhhWDh4bkNCUVFsYmZ0c1A5RlF0OVg?oc=5>) 

---

📌 **AWS expands Arm-based Graviton5 portfolio with new high-frequency instances**

iThome reports that AWS is expanding its Arm-based Graviton5 product lineup with new high-frequency instance options.

**Reference:** [亞馬遜網路服務（AWS）擴展基於 Arm 架構的 Graviton5 產品組合 推出全新高頻版本 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9VajFIUW5NVWQ1WFJSMXZOSndnWDJqY3d5WkswY095Ni1WcXZNVTdVS0wxTk1jazYxTTJzbVlPcllwRExqSnBLbHM5VQ?oc=5>) 

<!-- ciso-revision:ciso-20261204-1-1796402466099 -->
