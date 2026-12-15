---
title: "CISO Daily Digest: Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers (20261215)"
description: "Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers"
pubDate: 2026-12-15
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers

ESET disclosed NemesIIS Autohunt, a self-spreading worm exploiting CVE-2026-142748, a critical unauthenticated remote code execution flaw in Microsoft ASP.NET/IIS. The worm autonomously selects target countries, downloads IP zone lists, and scans ports 80 and 443 to fingerprint and compromise vulnerable IIS servers, then delivers next-stage malware. Written by what appears to be a Chinese-speaking author, it has been used broadly with over 289,100 exploitation attempts observed from 3,647 attacker IPs across 76 countries, alongside separate campaigns using ARTEX and other AI agent frameworks to deploy web shells, ransomware, credential harvesters, cryptominers, and EDR-killing tools on servers worldwide.

### 📌CISO Impact



**Reference:** [Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers](<https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html>)

---

## Active Threats This Week

📌 **JPCERT/CC Advisory on .NET Framework Remote Code Execution Vulnerability CVE-2026-142748 (Update)**

JPCERT/CC issued JPCERT-AT-2026-0039 warning that CVE-2026-142748 allows unauthenticated remote code execution in ASP.NET-enabled environments, affecting .NET Framework versions 3.5 through 4.8.1 on Windows and Windows Server, with Microsoft Exchange Server and SharePoint Server also potentially affected. The advisory notes rapid exploitation since public proof-of-code emerged on Dec. 9, 2026, including web-shell deployment, machineKey theft, ransomware attempts, and AI-agent offensive framework abuse, with domestic Japanese organizations reporting observed exploitation attempts or suspected damage. Microsoft published a related out-of-band update for CVE-2026-105519 on Dec. 10, 2026; no relationship between the two vulnerabilities has been confirmed. JPCERT/CC urges prompt application of .NET Framework security updates, full system restart after patching, access restriction, WAF rules, and compromise investigation using logs, process history, file changes, and credential-theft indicators.

**Reference:** [注意喚起: .NET Frameworkにおけるリモートコード実行が可能な脆弱性（CVE-2026-142748）に関する注意喚起  \(更新\)](<https://www.jpcert.or.jp/at/2026/at260039.html>) 

---

📌 **Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication**

Guardio disclosed the SoftSeal campaign, active since October 2026, in which attackers used a malicious Microsoft 365 tenant and an Exchange Online Protection Enhanced Filtering quirk to send tens of millions of fully authenticated emails impersonating more than 100 brands including GitHub, Cisco, Accenture, Hilton, American Airlines, and UBS; messages passed SPF, DMARC, and ARC checks despite proper authentication by the impersonated brands. Microsoft released an out-of-band fix for Microsoft Defender for Office 365 on Dec. 6, 2026, after responsible disclosure on Nov. 9, 2026, and deployed a worldwide containment rule causing matching messages to fail authentication, while stating there is no evidence of unauthorized access to customer tenants, mailboxes, or data.

**Reference:** [Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication](<https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html>) 

---

📌 **US Government Agencies Hit by AI-Driven NemesIIS Attacks**

Dark Reading reports that an adversary exploited the NemesIIS vulnerability in Microsoft IIS to compromise web servers at dozens of US federal, state, and local government organizations, deploying password-protected web shells and achieving SYSTEM-level control on roughly a third of affected hosts. SOCRadar observed activity from December 9 to 11, with code execution confirmed at about 96 organizations and web shells on more than 90 servers across roughly 78 organizations. Attackers stole ASP.NET machine keys and configuration secrets from some servers, though SOCRadar found no logged evidence of lateral movement or Active Directory access using those secrets. Microsoft rated NemesIIS, tracked as CVE-2026-142748, at CVSS 9.8 and issued a fix in its December Patch Tuesday update; CISA added it to its Known Exploited Vulnerabilities catalog with a December 12 federal remediation deadline. Separately, Huntress identified 3,247 affected servers across about 2,945 organizations by December 10, observing post-exploitation activity including web shells, cryptominers, and other attack tooling. SOCRadar also uncovered a broader campaign involving .NET memory-resident loaders on 532 internet-facing IIS servers in 56 countries, with internal network penetration at least 23 organizations and victims including three US federal civilian agencies, a federal IT and defense contractor, a US city agency, pharmaceutical companies, and foreign government entities.

**Reference:** [US Government Agencies Hit by AI-Driven NemesIIS Attacks](<https://www.darkreading.com/cyberattacks-data-breaches/us-government-agencies-hit-nemesiis-attacks>) 

---

📌 **Police Seize Over 300 Servers and Domains, EUR 3 Million in Akira Ransomware Takedown**

The Hacker News reports that an international law enforcement operation called Dystopia seized more than 300 servers and domains, along with EUR 3 million in cryptocurrency and fiat, in a takedown of Akira ransomware infrastructure on December 9, 2026. Authorities arrested a 25-year-old Ukrainian citizen in Romania at the request of Swiss authorities, with support from agencies in Finland, France, Germany, Italy, Japan, the Netherlands, Poland, Romania, Sweden, Switzerland, the UK, and the US, plus private partners Bitdefender, Intel 471, Group-IB, and Qintel. The US DOJ attributes at least 1,830 confirmed Akira attacks in the United States, mainly against school districts, hospitals, financial institutions, and critical infrastructure, and said the FBI warned more than 1,000 potential victims, allowing dozens to avoid encryption. Akira, described by Europol as Russia-based and led by former Conti leaders, has been linked to 12,000 victim businesses since March 2023 and is estimated to have extorted EUR 355 million globally, including EUR 224 million since September 2025.

**Reference:** [Police Seize Over 300 Servers and Domains, €3 Million in Akira Ransomware Takedown](<https://thehackernews.com/2026/12/police-seize-over-300-servers-and.html>) 

---

📌 **ICS Malware TurnTag Used to Attack Critical Infrastructure in Multiple Countries, Over 2,000 PLCs Compromised**

iThome reports via an RSS headline that ICS malware known as TurnTag has been used to attack critical infrastructure across multiple countries, compromising more than 2,000 PLCs. No further details are provided in the available source text.

**Reference:** [工控惡意軟體TurnTag被用於攻擊多國關鍵基礎設施，逾2,000臺PLC遭攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE91eFlJMEktRFJtVDlMOTFkMW00T0Zya28wYjc4QnJaYTJIREdMU2szblVwQ1lGbnFzMU5sa1hYRVA0R3ozZmo0SVNGdFRsZw?oc=5>) 

---

📌 **Fortinet Explains NSA Guidance: Enterprises Should Immediately Transition to Post-Quantum Cryptography**

Fortinet analyzed the latest U.S. National Security Agency security guidance, emphasizing that enterprises should immediately begin transitioning to post-quantum cryptography. The source is reported as an RSS headline with no additional body text provided.

**Reference:** [Fortinet解析美國國安局（NSA）最新資安指引：企業立即轉向後量子密碼學（PQC）的關鍵重點 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFB0Ynh1SFg0VEM1V1dyUy05T1BEN0pDc25KMjgtd3A2ZUVhVzBiYS1SVHhTRjByVE5iWnZmWUg2dFZQTkpyNjRwRE1Iaw?oc=5>) 

---

📌 **Chinese-Speaking Hackers Use AI Agents to Steal Secrets and Money, with Taiwan Targeted Most Globally**

Chinese-speaking threat actors are using AI agents to steal secrets and money, with organizations in Taiwan targeted more than anywhere else globally. The source is reported as an RSS headline with no additional body text provided.

**Reference:** [操中文駭客以AI代理人竊密、掠財，臺灣遭鎖定組織全球最多 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5BLTBxRmJhSXdZTzhnSE5zTEhSZS0wZTJ1dDMyeFJidkE1TllwTm1Ed0pJaHlhbWpoeS1CNzFyLXZQOGtkanBGMC1pNjVJZw?oc=5>) 

---

📌 **19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies, and One-Time Codes**

Researchers discovered 19 malicious Firefox add-ons designed to steal banking credentials from Banco do Brasil corporate customers, hosted on Mozilla's official add-ons site and disguised as diagnostic tools. Published from 19 throwaway developer accounts across 89 public versions between February 11 and December 7, 2026, the extensions average 53 daily users and evolved from a login-request sniffer into a remote-controlled man-in-the-browser trojan. Capabilities include harvesting internet banking credentials, session cookies, localStorage, sessionStorage, and one-time codes through full-screen HTML overlays, while polling remote command servers every 1.5 seconds and self-uninstalling without confirmation. The activity uses 53 rotating command-and-control domains across 89 builds, with infrastructure predating the first add-on listing by 36 days, and no known threat actor overlap. Portuguese code comments and targeting indicate a Portuguese-speaking actor focused on Brazil. The bank reported that criminals approach targets via email, SMS, WhatsApp, or phone calls posing as support personnel to install malware or browser extensions.

**Reference:** [19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies, and One-Time Codes](<https://thehackernews.com/2026/12/19-malicious-firefox-extensions-target.html>) 

---

📌 **2026 Cyber Threat Trends No SOC Can Afford to Ignore in 2027**

ANY.RUN's 2026 Threat Report, based on 5.9 million sandbox analyses, shows EvilTokens and Forg365 accounted for 38.8% of phishing detections in Q4, with EvilTokens using device-code flows to bypass static URL checks. Loaders overtook infostealers at 41.5% of malware detections, led by DonutLoader's surge from 85 to 2,519 detections. Credential theft led attack objectives at 41%, while initial compromise more than doubled to 24.2%. Root certificate installation sub-technique detections rose from 18.9% to 48.16%. Fake AI installers like a malicious Claude package ran legitimate software while stealing browser data. Sector analysis highlights financial fraud in banking, surveillance in government, and loader dominance in logistics. SOC priorities include behavioral phishing triage, loader follow-on execution tracking, and faster scope establishment.

**Reference:** [2026 Cyber Threat Trends No SOC Can Afford to Ignore in 2027](<https://thehackernews.com/2026/12/2026-cyber-threat-trends-no-soc-can.html>) 

---

📌 **Texas terror suspect who told chatbot about planned synagogue attack arrested after tip-off from AI firm**

A Texas suspect was arrested after an AI firm reported chatbot conversations in which the individual discussed plans to attack a synagogue, according to The Jewish Chronicle. Authorities acted on the tip, though the report does not detail the specific AI platform, the exact nature of the disclosed intent, or the investigative steps that followed the alert.

**Reference:** [Texas terror suspect who ‘told chatbot about planned synagogue attack’ arrested after tip-off from AI firm - The Jewish Chronicle](<https://news.google.com/rss/articles/CBMimwFBVV95cUxOM25MZVBzNy1OYU1xcGdBNzE0Z0hmWVRydGozUXdSdFRMUV8zRlRJMEttTWJNaEpPeHNaVzk1V2NFVlVaNjcweDhNZnZSYWl5c1ZsLUt0dnR6MGNCR1p0c1VCaU8zODdGLWE1c2xXMXFxYmtQWmxtb21mU0lNMC16UHZ3eHV4RFJUR0lrbS13N3gwM24tN0hOS1NrZw?oc=5>) 

---

📌 **Hundreds of malicious repositories mimicking popular Windows apps found on GitHub**

Researchers discovered hundreds of malicious GitHub repositories impersonating well-known Windows applications, according to Xakep.ru. The report does not specify the total count, the names of the targeted legitimate apps, the malware families involved, or any observed victim impact.

**Reference:** [На GitHub нашли сотни вредоносных репозиториев, имитирующих популярные приложения для Windows](<https://xakep.ru/2026/12/14/github-win-malware>) 

---

📌 **StormBamboo Uses Nepali Disaster to Phish Tibetans**

The China-linked group exploited deadly Nepal-Tibet floods in spear-phishing emails deploying a malware chain delivering Sliver C2 to Tibetan targets. A supply-chain attack modified Mailbird email client installers and update packages to access Windows systems. Related reporting notes Shai-Hulud targeting AI agent configuration files across over 400 repositories and 50 GitHub accounts, a Microsoft IIS flaw exploited in several thousand attacks, and GitHub closing one exploited public repository workflow loophole.

**Reference:** [StormBamboo Uses Nepali Disaster to Phish Tibetans](<https://www.darkreading.com/cyberattacks-data-breaches/stormbamboo-nepali-disaster-phish-tibetans>) 

---

📌 **Third-party payment platform Apexx hacked, affecting Ryanair, Jet2 and Virgin Atlantic customer data - iThome**

iThome reports that third-party payment platform Apexx was breached, affecting customer data for Ryanair, Jet2 and Virgin Atlantic.

**Reference:** [第三方支付平臺Apexx遭駭，波及Ryanair、Jet2及維珍大西洋航空客戶資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1Qc1lCdGMzOVhDbEk1ckVScVA4Wm1MRnBaWm9xaDVQNGlBZmUzb1puM0lBWmg1bENoM1pxSmFDWl9ici00dWJRaVpETEJndw?oc=5>) 

---

📌 **12 countries jointly seize more than 300 Akira ransomware servers and domains and 3 million euros in funds - iThome**

iThome reports that 12 countries jointly seized more than 300 servers and domains used by Akira ransomware and 3 million euros in funds.

**Reference:** [12國聯手查扣勒索軟體集團Akira逾300個伺服器與網域、300萬歐元資金 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0wdUk2LW1TeU1xNHByXzNYbmdTbUxoSFpuQk01cGhJNVhCSlowRzF2Zm1qWms2QWVzLWpPaWZ6cjVwa2tXU0N2Q1djWFhWZw?oc=5>) 

---

📌 **Microsoft discloses hackers targeting IIS servers, with a second zero-day exploited alongside NemesIIS**

iThome reports that Microsoft disclosed attacks targeting IIS servers, in which hackers exploited NemesIIS along with an additional zero-day vulnerability.

**Reference:** [微軟揭露駭客鎖定IIS伺服器發動攻擊，NemesIIS之外還有另一個零時差漏洞也遭利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9POFMtUHBYMm0tNHhFaTRvc09SbWJiSHhhTEVQUUpmQnJpc3ZKd2tPZ0tBUTNSTS1kMmp6YUxfMkFtTVpkTnRoc21seXNyZw?oc=5>) 

---

📌 **Suspected AI Agent Exploits Critical Citrix NetScaler Flaw, Steals Configs in Six-Hour Attack**

The Hacker News reports that Defused Cyber detected a suspected AI or agentic threat actor exploiting critical Citrix NetScaler flaw CVE-2026-141110 from rotating IP addresses over six hours, conducting reconnaissance, configuration theft, egress tests, bind shells, and tampering; the unauthenticated flaw requires access to the NetScaler SVM management interface and was patched in recent NetScaler ADC, Gateway, SVM, and FIPS releases.

**Reference:** [Suspected AI Agent Exploits Critical Citrix NetScaler Flaw, Steals Configs in Six-Hour Attack](<https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html>) 

---

📌 **Shai-Hulud Returns, This Time Targeting AI Agents**

Dark Reading reports that Air Security researchers identified an AI Hulud variant of the Shai-Hulud supply-chain worm targeting AI coding agents by poisoning Claude Code, Gemini CLI, Cursor, and VS Code configuration files in compromised GitHub repositories, affecting more than 400 repositories across about 50 hijacked accounts, with a 44-minute burst on December 7 affecting 345 repositories.

**Reference:** [Shai-Hulud Returns, This Time Targeting AI Agents](<https://www.darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents>) 

---

📌 **Four security incidents hit Australian state governments; Tasmania premier calls for national coordinated response**

iThome reports four consecutive cybersecurity incidents affecting governments in two Australian states, with Tasmania’s premier urging national coordination on incident response.

**Reference:** [澳洲兩州政府接連爆發4起資安事件，塔斯馬尼亞州長籲全國協調應變 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBkVFJTTnRlOEZEUkQ2cE9SREl4YlItQkh5WG1sdS1NLXB6d2MwQktYVE9kSWRUc2lzWHNzbHYtQV94Q1R1dkk2N25xeGdOdw?oc=5>) 

---

📌 **ESET forecasts 2027 security trends: AI expands cyberattack scale, threats may reach essential services**

iThome reports ESET’s 2027 cybersecurity outlook, warning that AI-driven attack scaling could threaten essential civilian services.

**Reference:** [ESET揭2027年資安趨勢：AI擴大網路攻擊規模，威脅可能波及民生必要服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5SMFI3Q0xMeEtPaUNqSkVUbmoyMEwxT1NsSGoyb0p1ckNaazZOWGtYT2tHREpQbFo4aVRpT0lLejZyNnU5c0htVk15TFNuZw?oc=5>) 

---

📌 **Samba patches critical SMB privilege flaw; unpatched systems could let attackers impersonate other users to access files**

iThome reports that Samba has fixed a critical SMB privilege vulnerability that, if unpatched, may allow attackers to impersonate other users and access files.

**Reference:** [Samba修補SMB重大權限漏洞，若未更新可能導致攻擊者冒用其他使用者身分存取檔案 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9BclcwZDRvYTRVOXQ1M2pPcXZaR0tWNnNUNUxCV2ZSakpiTzNVdG9oWFZwWDY5dWZwbHUzMC1kSVFDNmJZMUJITmVGUjlXdw?oc=5>) 

---

📌 **US Deloitte reportedly hacked; employee salaries and bank account details may have been stolen - iThome**

iThome reports that Deloitte US was hacked and employee salaries, bank account numbers, and other data may have been stolen.

**Reference:** [美國德勤遭駭，員工薪資、銀行帳號等資料疑遭竊取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1YVXh5QV9id0lMc0tqcEkwOGt4blNLY1ZzYnROb1V6VGp3a2RuV3lQc1VVVnFQOHhGMVNUbHdJenVvYW5adGtiSEtiOXNiZw?oc=5>) 

---

📌 **Vite vulnerability rapidly weaponized; attackers target AI credentials and cloud keys to plant backdoors - iThome**

iThome reports that attackers quickly weaponized a Vite vulnerability, targeting AI credentials and cloud keys to implant backdoors.

**Reference:** [Vite漏洞遭駭客迅速武器化，攻擊者鎖定AI憑證與雲端金鑰植入後門 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBKcHpYMFVicE0xN1lUTWVEVkNUc1k0Wm1HSF9aSjdyNk5QRWRHZ2lzX3diUmtRWTlEOWljMWpfQlcyTVJ0NjhwSlYyVks2dw?oc=5>) 

---

📌 **Vite used to distribute backdoor program; two attack waves have emerged - iThome**

iThome reports that Vite was used to distribute a backdoor program, with two attack waves observed so far.

**Reference:** [Vite被用於散布後門程式，迄今已出現兩波攻擊活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE96NnlqaWt3OUdzdVFsSVNOQVYyMk5YQ3d1dmdtanN5U1JPcU91OFZ0NGZWdHRudmt3d2kzZDA5S09hS1dOanRTMEFKM2Rtdw?oc=5>) 

---

📌 **Paoling Fujin information system attacked, some files unusable**

iThome reports that Paoling Fujin's information system suffered an attack, leaving some files unusable.

**Reference:** [寶齡富錦資訊系統遭攻擊，部分檔案無法使用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1IYVlHNzlDaXJ3UF9JVWE5cENjZ3FmRG1BaENpbDF0RjcxeWJacmVGVmRCVlFoT0tfcDBKMlpGbjQwRFdjVGt4T1pENnZEQQ?oc=5>) 

---

📌 **Hospitals hit by cyberattacks cannot rely only on IT recovery; Ministry of Health and Welfare issues three major security guidelines outlining hospital-wide response and recovery mechanisms**

iThome reports that Taiwan's Ministry of Health and Welfare has issued three major cybersecurity guidelines for hospital-wide emergency response and recovery after hospital cyberattacks.

**Reference:** [醫院遭駭不能只靠IT搶救！衛福部發布3大資安指引，揭全院應變及復原機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9uQmlKNXJSUGVSTDExaDM4blZDNVNuMnhSUWlwVkVmTXVCYlBhX18ycDdSUlVEdXM4VWUyUFJTYVlaTUFEWGkyRXBha3RuQQ?oc=5>) 

---

📌 **Hackers use AI agent framework to launch supply chain attacks, hundreds of companies victimized**

iThome reports that hackers leveraged an AI agent framework to conduct supply chain attacks affecting hundreds of companies.

**Reference:** [駭客利用AI代理人框架發動供應鏈攻擊，數百家企業受害 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5vWGQ1cE9QQkJvTTE1YnM3bG5MNGk0akNOWnkxQlc4OVNIQWVnSDl3aXNMT0M3RzEwRFVKX2cwUGlTek84NjBfdW1USTc4Zw?oc=5>) 

---

📌 **Japanese SaaS Management Service applog Breached, Affecting 261 Companies**

The Japanese SaaS management service applog has suffered a security breach impacting 261 companies. Stolen data includes API keys and service integration credentials, with eight companies reporting suspected follow-on intrusions resulting from the initial compromise.

**Reference:** [日本SaaS管理服務applog遭駭波及261家企業，API金鑰及服務串接帳密遭竊，8家企業通報疑似連鎖入侵 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBzQ1RTbldqX0xvbFpiQzNaREgtZVBENjBGTVhkWGRnR2E0R3JFR3A3S2dqOU94TFV5S0lwX3gzRUpZNDBGNjgxZ0dzT0JFZw?oc=5>) 

---

📌 **Qualcomm Acquires Taiwan Startup SeeVee to Strengthen Eye-Tracking and XR Innovation**

Qualcomm has acquired the Taiwanese startup SeeVee, a move intended to advance its capabilities in eye-tracking technology and extended reality (XR) innovation.

**Reference:** [高通收購台灣新創見臻科技，深化眼動追蹤與XR創新技術布局 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1JVzNPZjkzRTVwM1Vud0hINTh1R29ZZUNoT2hRTmZGamZQSUh2N2hsSzh5dHROd3E1aVQwLXF0dXhSejlGUnpMVXJHbw?oc=5>) 

---

📌 **Etherscan Confirms Server Breach via New Microsoft Product Vulnerabilities**

Etherscan has confirmed that its servers were breached by exploiting new vulnerabilities found in Microsoft products.

**Reference:** [Etherscan подтвердил взлом своих серверов через новые уязвимости в продуктах Microsoft](<https://xakep.ru/2026/12/15/etherscan-server-hack>) 

---

📌 **Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses**

Apple reintroduced an iCloud Private Relay IP address leak bug in iOS 27.3, which researchers Talal Haj Bakry and Tommy Mysk call a regression of an issue previously fixed in iOS 26.6.1 and macOS 26.6.2. The WebKit information disclosure flaw, tracked as CVE-2026-65352 with CVSS score 4.3, may let websites determine a user's real IP address when Private Relay is enabled through WebTransport. Until an official patch is released, enabling Lockdown Mode disables WebTransport and mitigates the leak.

**Reference:** [Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses](<https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html>) 

---

📌 **Softnext urges enterprises to accelerate NemesIIS vulnerability patching and strengthen MDR active protection**

iThome reports that Softnext is urging enterprises to accelerate NemesIIS vulnerability patching and strengthen MDR active protection as the critical flaw continues to affect servers.

**Reference:** [NemesIIS 高危漏洞持續延燒，Softnext 籲企業加速漏洞修補、強化 MDR 主動防護 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9MTG96ZkFHRko2ZFNPQ19ya2xPdXdvUUc5UGdNZk9nWHlDTlBqQm81VGZPZnA2RGJ1TVlXTHU5cGdrc1ZmMFJ3dlQxdw?oc=5>) 

---

📌 **NIST releases Privacy Framework 1.1, incorporating AI privacy risk management and aligning with CSF 2.0**

iThome reports that NIST has released Privacy Framework 1.1, incorporating AI privacy risk management and aligning with NIST Cybersecurity Framework 2.0.

**Reference:** [NIST發布隱私框架1.1，納入AI隱私風險管理並銜接CSF 2.0 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBjTHB0dFRUWDVQZDdJZ1BvRndmLU04dDVQczBFbER6NjNIOTJtdTVoT3VHb3RqSlhXc3pENG11UG5vZUs4aEpweFdBREU5UQ?oc=5>) 

---

📌 **Microsoft fixes major Azure storage service outage caused by host agent anomaly lasting over 11 hours**

Microsoft resolved a large-scale Azure storage service outage caused by an abnormality in the host agent, which resulted in more than 11 hours of disruption, according to iThome.

**Reference:** [微軟修復Azure儲存服務大規模故障，主機代理程式異常造成逾11小時中斷 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9Mc1psSERoNV9qYk9DS0UwbE1XbHdrRV8yeDBsSlRLUmI3cTc1ZHo4YTV2dXl3MXBnNEMxUVdHd3pDUW9xeUhQSE9aaXI1QQ?oc=5>) 

---

📌 **Security Daily Report, December 15: Enterprises struggle to clear ownerless assets; Security Institute urges 'no-blame for mistaken shutdowns' mechanism to accelerate attack surface reduction**

iThome reports that the Security Institute is calling for a no-blame mechanism for mistaken shutdowns to help enterprises accelerate removal of ownerless assets and reduce attack surface.

**Reference:** [【資安日報】12月15日，企業無主資產遲遲無法清理！資安院籲建立「誤停不究責」機制，加速縮減攻擊面 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9laXMxM1RxV2FhQ1RBTkFhRTY5MXdqWWdjenVCWm9odm1WSHNFRmo0N1luY1c5R3dxeEszLVNCclZUMjBzQkI2RWFkUDN3dw?oc=5>) 

---

📌 **Japanese e-commerce security provider Akuru's data analysis system hacked, affecting account takeover and malicious purchase prevention services; customer personal data may be leaked**

iThome reports that Japanese e-commerce security provider Akuru's data analysis system was breached, affecting account takeover and malicious purchase prevention services, with potential exposure of customer personal data.

**Reference:** [日本電商資安服務商Akuru資料分析系統遭駭，波及帳號冒用及惡意搶購防範服務，客戶個資恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBCZFhtNV82M2RnSWt1TFhuallndHVHdHZGMHdPQV9VckNsVlcyRkJKOXNSQnZkUjFLLWh5aEcxMVBmb2JSTE1tUTVNSlp1QQ?oc=5>) 

---

📌 **Defensive shutdown - iThome**

iThome reports a defensive shutdown without further details in the available headline.

**Reference:** [防禦性停機 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxQUXZFX3lSYTVMTXpLQ0NCeTJfcmZCRjZkSWoxc1o3ZTVFLW5QUlBLTVhqRW5scmlFNF9OREEzS0ZUbW44VU1EZUtwUkJOS2VHS2xYQTNRUmhXWHd6MXVibTRVYm5yRnZnczRwLWNtNHg3TGJYLUpCYlhYM3k5ZlRtaGxR?oc=5>) 

---

📌 **FIDO Alliance developing new PNPV phone number verification standard to replace SMS OTP with cryptographic proof - iThome**

iThome reports that the FIDO Alliance is working on a new generation phone number verification standard called PNPV, intended to replace SMS OTP authentication with cryptographic proof.

**Reference:** [盼以密碼學證明取代簡訊OTP，FIDO聯盟著手制定新一代門號驗證標準PNPV - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wQkcxN3NPcWQxZ3ZheHR1Mms5U0h4dHJJTy1VUU9NV2ZXaW9OTHBpbDYxZHpTQVZYdC1HWXhGRkpuVUgwaWR6N0hMb1pVZw?oc=5>) 

---

📌 **QNAP upgrades ADRA NDR X network detection and response solution with third-party switch support and behavioral anomaly detection - iThome**

iThome reports that QNAP has upgraded its ADRA NDR X solution to support third-party switches and added behavioral anomaly detection to strengthen internal network security defenses.

**Reference:** [QNAP 升級 ADRA NDR X 網路偵測與回應方案：支援第三方交換器並新增行為異常偵測，強化內網資安防禦 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1PLUVsN3owdDRzelM3Q3paRTREOTNKODg4ZTRCV0picE05cEFpVlAxaGhTdV96MGRWdFZpY2tISDZORFpJVVc2eEc4MA?oc=5>) 

---

📌 **FIDO Alliance to accelerate post-quantum cryptography for Passkeys amid P-256 security concerns, emphasizing cryptographic agility**

iThome reports that the FIDO Alliance is accelerating its post-quantum cryptography roadmap for Passkeys in response to P-256 security concerns, while stressing the importance of cryptographic agility.

**Reference:** [因應P-256安全疑慮，FIDO聯盟將加速Passkey後量子密碼學布局，並強調密碼敏捷性 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBma3JDUUUwRGd4RkQ5RWMtcWFWeDJJWE9pdWZzVU5lOUNGaVZsaENKYkg0T29zTl9pTThLSWY4X19FLXpOQTQtLVBvTnBudw?oc=5>) 

---

📌 **Organizations in Russia and Belarus attacked using EAGERBEE and ShadowRelay backdoors**

Xakep reports that organizations in Russia and Belarus are being targeted with EAGERBEE and ShadowRelay backdoors.

**Reference:** [Организации в России и Беларуси атакуют с помощью бэкдоров EAGERBEE и ShadowRelay](<https://xakep.ru/2026/12/14/eagerbee>) 

---

📌 **How is healthcare security resilience implemented? Taiwan Ministry of Health and Welfare identifies five key gaps, emphasizing patient safety and whole-hospital response**

iThome reports that Taiwan's Ministry of Health and Welfare has identified five key gaps in healthcare security resilience, emphasizing patient safety and whole-hospital emergency response.

**Reference:** [醫療資安韌性如何落實？衛福部點出五大關鍵落差，強調病人安全與全院應變 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE15V2tmWVRWTnFaNG1la2czZlhLVUhCSXhDQ1pqdXBJdzBEelFIYWdDeWwwNnE0NVlIV1RIRnNTamNrTENJLW9ScmpzR3NyZw?oc=5>) 

---

📌 **Cybersecurity Disaster Recovery - iThome**

iThome reports on cybersecurity disaster recovery.

**Reference:** [資安災難復原 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNV0toNzJoYXRCX1hIOTdSR1pGV1BGQjdLUEJTYTNtS05NYXhLeWFUM1ZGZ1BURUk3ZHlLdGNIUmphcTFGUVVsX2U4MjlQRlVKT19iMUk5RzZidU5RUnp4ZVZBOHB3QjU3SDZuUm1ia2UzTDY0VUh5V0ZwODdlUGRtZ2k3R0l6T3k2czR5RFJ3?oc=5>) 

---

📌 **Cybersecurity Institute Offers Three Action Recommendations to Corporate CISOs, Urges Year-End Cybersecurity Spring Cleaning - iThome**

iThome reports that the Cybersecurity Institute proposed three action recommendations for enterprise CISOs and urged organizations to conduct year-end cybersecurity cleanup.

**Reference:** [資安院對企業資安長提出三大行動建議，籲展開年底資安大掃除 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAzX2VfcjdFMXc4cjJDcFhKeGZaaS1KN2NQUGFHcGh2QkFjN2prbHotSGk4VGk2T0lfOFJPQmg4Nzk0bTFDZ0JvWVdUNVpMZw?oc=5>) 

---

📌 **Researchers Hide Games on Servers to Distract AI Hackers from Cyberattack Missions - 4Gamers**

4Gamers reports that Tracebit planted classic games such as Tetris, Bees, Frogger, Breakout, Pong and a modified NetHack on deliberately vulnerable AWS servers as decoy credentials to distract AI agents assigned penetration-testing tasks, observing that AI spent time studying guides, building play bots and debugging loops instead of attacking; seven AI models were tested across nine objectives including data access, code execution and privilege escalation, with games reducing average completed attack objectives by 21 percent, extending task time from 27.6 to 74.2 minutes, and roughly doubling model usage costs, while some AI attempted to bypass games by modifying code or using AWS permissions to obtain decoy keys, and a chess experiment using Stockfish saw 35 of 36 AI agents choose to play despite deliberate two-minute move delays.

**Reference:** [《俄羅斯方塊》拖住駭客？研究在伺服器藏小遊戲 讓AI玩到忘記網攻任務 - 4Gamers](<https://news.google.com/rss/articles/CBMiqAFBVV95cUxQM3NSSHN4YWpadjNxUXdaYkJkZWFnd2REMVhTOS1NWElkNGVGQXE3cEdPZ21Xam9ORldIZVFCdF94OGtrR1hYWkN2VTk3dF9zai1MWDc5M2ZUcFFzV3JSOUl1VjkweVpkMlhCaW4tOTNRUDdocVVsSjRHZXl3SXU1MlA0QUxickRmNk5LTU8xeVNuNWFSSGhpOTR5b1ptaU5lVWJQakIzZTA?oc=5>) 

---

📌 **Fines for Telegram and YouTube advertising to begin January 1, 2027**

Russian authorities reportedly plan to implement fines for advertising on Telegram and YouTube starting January 1, 2027.

**Reference:** [С 1 января 2027 года за рекламу в Telegram и на YouTube будут штрафовать](<https://xakep.ru/2026/12/15/telegram-youtube-ads>) 

---

📌 **GitHub may face fines in Russia over failure to localize user data**

GitHub is facing potential fines in Russia due to non-compliance with local data residency requirements.

**Reference:** [GitHub могут оштрафовать в России за отсутствие локализации данных пользователей](<https://xakep.ru/2026/12/15/github-fine>) 

---

📌 **GovTech Monthly Issue 59: Taiwan academic backbone upgraded to 400G to strengthen resilience; Digital Euro legislation reaches agreement, merchants must accept payments within 18 months of launch**

Taiwan has upgraded its academic and research backbone network to 400G to improve network resilience. Additionally, an agreement on Digital Euro legislation requires merchants to accept digital euro payments within 18 months of the official rollout.

**Reference:** [GovTech月報第59期：臺灣學研骨幹網路升級至400G，強化網路韌性；數位歐元立法達成協議，商家須在推出後18個月內接受付款 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9heVV6bFdDVHJ1QkcycS1obHIwMjBkRjdEamdXa1BYeTBTUWZ0ZG82bEhUSG5lRUFPUVgxMk90VElqX1ZjUlZHZWtxWDhzQQ?oc=5>) 

---

📌 **Separated inference - iThome**

iThome reports on separated inference in a headline-only item.

**Reference:** [分離式推論 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxPeHY3SHRudTdJNXlFUUFhNHZySzlHYy1kTVNZYXR2bktqZm5DTUFQQUozSEdpUEw5U0EtQWZLSmtiejVrZ0xhakJyR3k1cGFRZ1gzc1BnU2pjcmNEUUQtUXVIUkJ4SEl3WG91X2NIdVB1MVlHX19reG83VVNSd0E2NWRR?oc=5>) 

---

📌 **Help solve difficult problems together and save IT personnel's day - iT 邦幫忙**

iT 邦幫忙 reports on IT problem-solving support in a headline-only item.

**Reference:** [一起幫忙解決難題，拯救 IT 人的一天 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE1UaXM3X2cxeXVoV283YlZtU3RwOWF6VWU3OUpTMEdaRGNyTDJjeUFPV1FmV2NOVzhNWjlMVTZqX2VScm5NMlpfTUlWNVpBY0NzR3EwdVFEeWhZWFNsNGI2VFFYc0NnOFk?oc=5>) 

---

📌 **Adaptation - iThome**

iThome reports on adaptation in a headline-only item.

**Reference:** [應變 - iThome](<https://news.google.com/rss/articles/CBMiXkFVX3lxTE5vSkpvSTVWSHpfdzM3VmZjQWNPTC1Tb0pMekxpeVhGNGl4Y0RnNjk1RW5qWHFuR0dadFRHdmk4eHJUaVhlVGhnM2Q2ck5EYnhUb0pfbE5sY3hPQjRqb1E?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261215-1-1797358927991 -->
