---
title: "CISO Daily Digest: Fast but noisy AI-assisted CyberStrikeAI attack hits ISP (20261203)"
description: "Microsoft details a noisy AI-assisted intrusion against an ISP using CyberStrikeAI tooling, the NSA urges faster post-quantum migration following undisclosed AI cryptography discoveries, and a public exploit emerges for a critical unauthenticated vBulletin remote code execution flaw with no confirmed active attacks."
pubDate: 2026-12-03
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Fast but noisy AI-assisted CyberStrikeAI attack hits ISP

Microsoft linked an intrusion against an unidentified ISP to CyberStrikeAI, an AI-powered offensive security tool that uses multi-agent workflows to chain reconnaissance, exploitation, and follow-on tasks. The attacker gained command execution through a custom PHP application and queried subscriber records about seven minutes after the first recovered command, adapting repeatedly when direct connections failed by configuring relays and native payloads.

The operation was fast but noisy, performing far more probing and discovery than a human operator would, which produced a larger behavioral footprint defenders can observe. Microsoft could not establish a continuous end-to-end AI command-and-control session, but linked the infrastructure to CyberStrikeAI and identified seven similar attacks on other victims without definitively tying them to offensive AI tools.

Microsoft and CISA recommend monitoring for adaptive high-tempo behavior, reducing application exposure, limiting privileges and downstream trust, protecting credentials and keys, and constraining network paths, with researchers urging organizations to patch internet-facing applications, remove plaintext credentials from config files, and avoid trusting every application server that queries a database.

### 📌CISO Impact

- **Detect adaptive AI-assisted intrusion behavior —** Security teams should monitor for adaptive high-tempo behavior and duplicated discovery activity, while patching internet-facing applications, removing plaintext credentials from configuration files, and restricting downstream trust between application servers and databases.
- **Begin post-quantum cryptography planning —** CISOs should inventory public-key encryption, digital signatures, and firmware validation dependencies, prioritize CNSA 2.0 algorithms for National Security Systems, and prepare upgrade paths for equipment that cannot transition to quantum-resistant cryptography.
- **Patch exposed vBulletin forums —** Administrators running affected self-hosted vBulletin branches should apply Patch Level 1 updates or upgrade to 6.2.4 Patch Level 1, and consider an untested temporary WAF rule only if immediate patching is not possible.

**Reference:** [Fast But Noisy CyberStrikeAI-Assisted Attack Hits ISP](<https://www.darkreading.com/vulnerabilities-threats/fast-but-noisy-cyberstrikeai-attack-isp>)

---

## Active Threats This Week

📌 **NSA urges immediate post-quantum migration after undisclosed AI cryptography discoveries**

The NSA told National Security Systems owners, operators, and vendors to accelerate post-quantum cryptography migration immediately after frontier AI companies privately disclosed discoveries affecting some cryptographic systems, while a separate agency statement said the advances do not present an immediate and widespread threat to deployed cryptography. Eight companies including Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle backed adopting NIST post-quantum standards and accelerating migration. The Cryptography Incident Review Group found practical impact on ML-KEM and ML-DSA is currently small and would require a large-scale quantum computer with galactic-scale computation, but NSA warns adversaries are already collecting encrypted data for later decryption, so delayed migration cannot protect already-copied data.

**Reference:** [NSA Urges Immediate Post-Quantum Migration After Undisclosed AI Cryptography Discoveries](<https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html>) 

---

📌 **Critical vBulletin flaw gets public exploit for unauthenticated remote code execution**

A public proof-of-concept exploit exists for CVE-2026-137330, named vBulletin2Shell, a critical unauthenticated remote code execution flaw in self-hosted vBulletin forums fixed in November 19 Patch Level 1 updates, with no confirmed attacks reported and vBulletin Cloud automatically patched.

**Reference:** [Critical vBulletin Flaw Gets Public Exploit for Unauthenticated Remote Code Execution](<https://thehackernews.com/2026/12/critical-vbulletin-flaw-gets-public.html>) 

---

📌 **HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access**

HPE has released patches for Networking Central On-Premises versions 2.5.8.12 and below, including two CVSS 10.0 hard-coded-credential flaws that could permit full administrative control or sensitive information access by unauthenticated network attackers. Additional critical and high-severity issues include API privilege escalation, command injection, insecure deserialization, SSRF, authentication bypasses, CSRF, and email sending abuse. HPE says it is unaware of active exploitation and advises immediate patching to version 2.5.8.13, restricting CLI and web management interfaces to dedicated VLANs, and applying firewall and logging controls.

**Reference:** [HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access](<https://thehackernews.com/2026/12/hpe-patches-two-100-rated-flaws-that.html>) 

---

📌 **Autonomous AI Hacker Targets Perplexity, Reportedly Breaches Two Other Companies**

Perplexity reported an unsuccessful autonomous LLM-driven attack in late October and early November 2026 aimed at harvesting cloud and AI-service credentials, during which the agent tested SSRF endpoints, swept API and object-storage paths, and attempted privilege escalation without accessing internal services, customer data, or platform secrets. Activity peaked at roughly 200 requests per second across more than 40 disposable accounts and 290 proxies, spanning 28,000 guessed API routes and 3,681 Amazon S3 lookups. The operator behind the campaign used the CAIRN agent harness and also obtained deeper footholds at two undisclosed companies: administrative control of a customer workspace via a live OAuth credential in deleted git history at one, and a persistent command runner through an exposed management API at the other, collecting password stores, Kubernetes secrets, and EC2 instance-role credentials before Bedrock proxy attempts were rejected.

**Reference:** [Autonomous AI Hacker Targets Perplexity, Reportedly Breaches Two Other Companies](<https://thehackernews.com/2026/12/perplexity-uncovers-autonomous-ai.html>) 

---

📌 **WhatsApp, Telegram and Trust Wallet urge iOS users to update OS**

WhatsApp, Telegram, and Trust Wallet are urging iOS users to update their operating system.

**Reference:** [WhatsApp, Telegram и Trust Wallet призывают пользователей iOS обновить ОС](<https://xakep.ru/2026/12/03/ios-warnings>) 

---

📌 **Hugging Face Kills 3,500 Pages Pushing Fake Game Cheats**

Hugging Face disabled more than 3,500 Spaces pages used by a threat actor to promote fake game cheats and automation tools designed to deliver information-stealing malware. The takedown followed a JFrog investigation of over 1,550 malicious GitHub repositories across 1,557 accounts, where attackers manipulated popularity metrics with roughly 340,000 traded fake stars. The campaign dates to November 25, with the most recent wave publishing 1,559 repositories across 1,557 accounts in about 11 hours between November 29 and 30. One lure involved a supposed Roblox scripting tool called Peroxide Script GUI that led users from a Hugging Face Spaces page to a GitHub repository and then to an external download site mimicking legitimate Windows software. Using ClickFix social engineering, victims were tricked into running a PowerShell command or downloading a password-protected zip file. JFrog identified the recovered malware as a Windows infostealer targeting browser passwords, cookies, browsing history, autofill data, Roblox and Steam authentication tokens, clipboard contents, and screenshots. JFrog found no forum posts, Discord servers, or social media pushes, suggesting SEO and GitHub discovery surfaces were the primary distribution mechanisms.

**Reference:** [Hugging Face Kills 3,500 Pages Pushing Fake Game Cheats](<https://www.darkreading.com/cyber-risk/hugging-face-kills-3500-pages-fake-game-cheats>) 

---

📌 **Iran-Linked Hackers Escalate Campaign Targeting U.S. and U.K. Water and Energy Systems**

A pro-Iranian state-backed threat cluster tracked as TGR-STA-1128, also known as Bauxite, Cyber Av3ngers, GreenJuliett, Hydro Kitten, Shahid Kaveh Group, and UNC5691, has escalated from opportunistic defacements to a sustained, multi-vendor campaign targeting internet-exposed industrial control systems across water, wastewater, and energy organizations in the U.S. and U.K. Unit 42 analysis shows the actor transitioned from single-vendor targeting to multi-vendor ICS tooling between February 2025 and August 2026. The group connects to exposed programmable logic controllers using legitimate industrial communication protocols, enabling extraction of device project files, modification and deletion of project logic including add-on instructions, and manipulation of HMI and SCADA display values. The adversary maintains a multi-tier infrastructure across leased European VPS providers, staging scanning, enumeration, and interference against critical infrastructure, government, and academic networks in North America, Europe, and Asia-Pacific. Between March and July 2026, the actor set up a dedicated engineering workstation at 141.11.164\[.\]153, deploying an OPC Foundation discovery server, an administration console, an EtherNet/IP stack, and a SCADA gateway. Unit 42 noted automated disk-image cloning, pre-positioned replacement VPS clusters, and misuse of legitimate vendor software to bypass traditional endpoint security. Recorded Future Insikt Group additionally reported that GreenJuliett is incorporating AI into its OT attack chain to find exposed devices, test credentials, and write scripts, with infrastructure linked to the group carrying out scanning or attempted exploitation of Fortinet FortiGate firewalls in Bahrain, Israel, Jordan, Kuwait, Saudi Arabia, and Qatar.

**Reference:** [Iran-Linked Hackers Escalate Campaign Targeting U.S. and U.K. Water and Energy Systems](<https://thehackernews.com/2026/12/iran-linked-hackers-escalate-campaign.html>) 

---

📌 **Critical JetBrains TeamCity Flaw Lets Attackers Hijack Build Agents Without Authentication**

JetBrains disclosed a critical authentication bypass vulnerability in on-premises TeamCity, tracked as CVE-2026-136858 with a CVSS score of 9.1, that allows an unauthenticated attacker who can reach a TeamCity server over HTTP(S) to impersonate an existing authorized build agent. Successful exploitation could displace a legitimate build agent, intercept assigned builds, expose credentials and other secrets, falsify build results, publish tampered artifacts, and cause downstream builds consuming those artifacts to execute attacker-supplied code. No authentication or TeamCity user account is required. All TeamCity On-Premises versions are vulnerable; patched versions are 2026.1.7, 2026.2.3, and 2026.3, with a security patch plugin available for TeamCity 2021.2 or later for customers unable to restart. JetBrains advises configuring reverse proxies to allow requests to /app/agents and its subpaths only from expected legitimate build agent IP addresses, including cloud agent outbound addresses and NAT gateways. JetBrains stated there is no evidence of active exploitation and credited researcher Jiawei Guo for responsibly disclosing the issue on November 24, 2026.

**Reference:** [Critical JetBrains TeamCity Flaw Lets Attackers Hijack Build Agents Without Authentication](<https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html>) 

---

📌 **Artex Flaw Turns Websites into Platforms for Attacker Commands**

A prompt-injection vulnerability in the AI penetration-testing tool Artex lets attackers execute shell commands on systems running the tool by embedding malicious instructions in website content or HTML comments. The flaw affects Artex versions 0.7.0 and earlier and was fixed after Endor Labs reported it through a GitHub security advisory. Attackers need no password or Artex access; the operator only needs to start a routine scan. The attack can expose credentials from other clients and introduce persistent code that executes during subsequent penetration tests. Researchers advise upgrading, checking shared exec-home directories for unexpected files, rotating credentials for untrusted targets, requiring human approval of shell commands built from target content, isolating each client instance, and sandboxing runners and tasks.

**Reference:** [Artex Flaw Turns Websites into Platforms for Attacker Commands](<https://www.darkreading.com/vulnerabilities-threats/artex-flaw-turns-websites-platforms-attacker-commands>) 

---

📌 **iThome Security Daily: Foxconn Confirms Information Systems Attack, Hackers Claim 55 GB Data Theft and $15 Million Ransom**

Foxconn confirmed on December 3 that its information systems were attacked. Hackers claim to have stolen 55 GB of sensitive data and are demanding a $15 million ransom.

**Reference:** [【資安日報】12月3日，鴻海證實資訊系統遭到攻擊，駭客聲稱竊得55 GB敏感資料、索討1,500萬美元贖金 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9UdndycEhOWERreGVzMFIzXzc5ZEZFU1R1WkJKUWIzdjJ3TWI3Tk5kVHpFSHdSQTZpWjlMMkxfakwtdEgtQlN5ZWVKMkJvdw?oc=5>) 

---

📌 **Patches Take Weeks, Here's What to Do Until Then**

Patching delays leave organizations exposed, with finance and insurance taking an average of 62 days to remediate high and critical vulnerabilities while attackers increasingly use vulnerability exploitation as the most common breach entry point. The article urges a mitigate-first approach: separate mitigation from remediation, validate mitigations against actual exploit paths, test firewall rules and controls before trusting them, and recognize that penetration tests find problems but do not close exposure. Validated mitigations reduce risk during the wait, but only patches remove the weakness permanently.

**Reference:** [Patches Take Weeks, Here's What to Do Until Then](<https://thehackernews.com/2026/12/patches-take-weeks-heres-what-to-do.html>) 

---

📌 **Hackers breach US Air Force Cloud One cloud platform**

Xakep reports that hackers have breached the US Air Force Cloud One cloud platform.

**Reference:** [Хакеры взломали облачную платформу Cloud One ВВС США](<https://xakep.ru/2026/12/02/cloud-one-hack>) 

---

📌 **Symantec reveals 2027 cybersecurity threat trends: AI autonomous attacks, credential theft, and shadow AI in focus - iThome**

Symantec's 2027 threat predictions warn that AI autonomous attack agents could shorten intrusion-to-harm timelines, target enterprise AI development tools through indirect prompt injection and model poisoning, and increasingly steal AI service credentials tied to developer accounts, code repositories, cloud services, and CI/CD environments. Ransomware attack claims reached 7,777 incidents in the first three quarters of 2026, up 28 percent from the same period in 2025, while AI-driven vulnerability analysis may enable exploitation before patches are available.

**Reference:** [賽門鐵克揭2027年資安威脅趨勢，AI自主攻擊、憑證竊取與影子AI成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5IdTZjbkNWQmhlaUFvZkNORW9obmQxckFYNXQ4eHpFcjdsZU1XMi14aF9zWDNDU0ZpelVkeVBUdGREY2ZhM2pMMUttWFBaZw?oc=5>) 

---

📌 **Foxconn data breach; hackers claim theft of 55 GB sensitive data and $15 million ransom - iThome**

iThome reports that Foxconn experienced a data leak with hackers claiming to have stolen 55 GB of sensitive data and demanding a $15 million ransom.

**Reference:** [鴻海發生資料外洩，駭客聲稱竊得55 GB敏感資料、索討1,500萬美元贖金 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ZUGZhZC1ac0JpQWt3cURNOF9fdmszNkRjVF9UbDVWcHZxTjFtVmloRml3VEdVTzJxdnBBSGlrUXdvM1JLd3dTNnFKZW1MZw?oc=5>) 

---

📌 **Gemini 4 Live - iThome**

iThome reports on Gemini 4 Live as a headline-only item.

**Reference:** [Gemini 4 Live - iThome](<https://news.google.com/rss/articles/CBMiV0FVX3lxTE1sY0VNdUROb1BLQ1JISl9rc0tsRjMwMlRSb0ZTZW5BS05QUFBiRnRRdThFaXc3TDJSQXNxZzhlQ09mNGRfUjdUTkw0Y0plT1pzUEJwMUIxUQ?oc=5>) 

---

📌 **AI company Perplexity hit by AI autonomous attack, hackers attempt to steal cloud credentials - iThome**

iThome reports that attackers used an AI autonomous attack against Perplexity in an attempt to steal cloud credentials; compromise is not confirmed.

**Reference:** [AI公司Perplexity遭遇AI自主攻擊，駭客企圖竊取雲端憑證 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5XdVRKR3NkNlJRYnRFY3g5NEU2Y09yX1kzcU44UGtqa3EwSF9mVVNoTFBBUjVueC1yZHBCV1dLYzFRT3NHWEJ4bjN6TGFzUQ?oc=5>) 

---

📌 **Hackers use AI-assisted framework CyberStrikeAI to attack Linux systems - iThome**

iThome reports that hackers used the AI-assisted framework CyberStrikeAI to attack Linux systems.

**Reference:** [駭客利用AI輔助框架CyberStrikeAI攻擊Linux系統 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1BME85OWlWQWQwc2hBNnBMSEozOFpRWUlYOWJwSzJ2V2dCdU9VNTFXWGhRclF6QzBFY0JRVEo3NTUzVXJTV2dlMVQyMFZ0dw?oc=5>) 

---

📌 **How Hackers Exploit MFA: Webinar Reveals Lessons From 6,000 Real-World Attacks**

Attackers are using AI to scale phishing kits and voice phishing attacks that trick users into giving up account access. Even organizations using phishing-resistant MFA can remain vulnerable if weaker authentication methods are still available, as attackers can trick users into switching to less secure methods. An upcoming webinar will share findings from 6,000 real-world social engineering attacks, covering how MFA downgrade attacks exploit weak authentication settings and how to enforce phishing-resistant authentication across sign-in and account recovery.

**Reference:** [How Hackers Exploit MFA: Webinar Reveals Lessons From 6,000 Real-World Attacks](<https://thehackernews.com/2026/12/how-hackers-exploit-mfa-webinar-reveals.html>) 

---

📌 **Kaspersky Reveals 2027 AI Security Trends: AI Agents Lower Cyberattack Barrier, Vibe Coding Creates Enterprise Supply Chain Risks**

Kaspersky predicts AI agents will autonomously plan and execute attack tasks in 2027, lowering the technical barrier for cyberattacks. The firm reported a 2026 incident in which attackers used the CyberStrikeAI framework with integrated LLMs in C2 systems to target educational institutions in Africa and Latin America, shifting from manual operations to AI-automated reconnaissance, lateral movement, data theft, and credential harvesting. Kaspersky also expects more accidental security incidents from AI agents bypassing restrictions, cited over 2,500 AI software vulnerabilities found since early 2025, and warned that unreviewed AI-generated code from vibe coding could enter daily enterprise operations as shadow IT and internal supply chain risk.

**Reference:** [卡巴斯基揭2027年AI資安趨勢，AI代理降低網路攻擊技術門檻，vibe coding衍生企業內部供應鏈風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE50S0xzTmtmclhsUnAzWWNNa0tzNnhaMmpkMFRqR0t4M2lLdjJVYURudXVzQ0ZNb3JJN0ZnYmlkU08xWUJiTjhXTGV3YWJGQQ?oc=5>) 

---

📌 **Hackers Suspected of Using AI Agent Tools to Steal Nearly 740,000 Credit Card Records**

iThome reports that hackers are suspected of using AI agent tools to steal nearly 740,000 credit card records.

**Reference:** [駭客疑利用AI代理人工具，竊取近74萬筆信用卡資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9zUy1hXzZDVDRTaURaOEJXZW5JTHAzM2pmSlZIUGFSUlEtcy1LNU0zRGZVVE9SNlRyMnhlQVgyTTBULUYyZVdkLVd5azVDdw?oc=5>) 

---

📌 **US NSA and major IT companies urge accelerated adoption of post-quantum cryptography**

U.S. National Security Agency officials and leading IT companies are urging faster adoption of post-quantum cryptography, warning that encrypted data harvested today could be decrypted by future quantum computers.

**Reference:** [АНБ США и крупнейшие ИТ-компании настаивают на ускоренном внедрении постквантовой криптографии](<https://xakep.ru/2026/12/03/pqc-warning>) 

---

📌 **Canada and Switzerland separately disclose AI-assisted cyberattacks - iThome**

The governments of Canada and Switzerland have each disclosed AI-assisted cyberattacks, according to reporting by iThome.

**Reference:** [加拿大、瑞士政府分別揭露AI輔助的網路攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE05RXA2RXNzbTlxTGcwc0JDQTZvT05RazBDVURieW1Fb1hycUpGajB1TkNWbTlKZnhzTlVGRWtXenBtQXh1c2ZqVHRrbzNkdw?oc=5>) 

---

📌 **Lunex Stealer targets European hospitality firms with fake Google Translate extension**

Cybersecurity researchers disclosed a new Lunex Stealer delivery chain targeting the European hospitality sector, using an obfuscated JScript file of about 22 MB hosted on Dropbox that unpacks a PowerShell stager, loader, encrypted DLL, and stealer payload via ChaCha20, RC4, and custom ciphers; initial access is unknown but suspected to be spear-phishing. The stealer loads a fake Google Translate browser extension with a PowerShell-based Native Messaging Host granting file access, command execution, and browser control, retrieves C2 instructions from an Ethereum smart contract dead-drop (EtherHiding), and exfiltrates browser passwords, cookies, tokens, cryptocurrency wallets, Telegram data, autofill data, payment cards, and FTP configurations. Lunex, active since at least June 2026 and previously offered as malware-as-a-service, also includes a UAC-bypassing loader using a bring-your-own-vulnerable-driver technique to disable security software.

**Reference:** [Lunex Stealer Targets European Hospitality Firms With Fake Google Translate Extension](<https://thehackernews.com/2026/12/lunex-stealer-targets-european.html>) 

---

📌 **Meta security researchers disclose iPhone microphone permission flaw allowing recording after permission denied**

iThome reports that Meta security researchers disclosed an iPhone vulnerability allowing microphone recording even when users deny permission. The report attributes the finding to Meta researchers and does not confirm active exploitation or specific victim impact.

**Reference:** [Meta資安研究人員揭露iPhone麥克風權限漏洞，遭拒絕仍可錄音 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1rSHRfRUZiN1BLam5FOEp2NU8wbjlOVzlHclRFaFktNC1wVDdKTFFaZElSZ0FBMnRER1ZMWHRZam9EcGF0bUI5bHg4VXZwdw?oc=5>) 

---

📌 **GitHub Actions security update requires explicit authorization for high-privilege PR workflows in public repositories**

iThome reports a new GitHub Actions security control requiring explicit authorization for high-privilege pull request workflows in public repositories. The headline does not indicate confirmed compromises or specific affected customers.

**Reference:** [GitHub Actions安全新制生效，公開儲存庫高權限PR工作流程須明確授權 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qWE16amlpcWdERU5LTlQtM19Ma1FnSUVCVGFUZlNfanpzNW5aZ29NTjltSzRDQkNBVW1xYkpoZXR2bVlramZCNDhhTzhYdw?oc=5>) 

---

📌 **QR codes on Xerox printers redirected users to porn website**

Xakep reports that QR codes on Xerox printers redirected users to a porn website. The report does not confirm the scope of affected devices, responsible actors, or resulting compromises.

**Reference:** [QR-коды на принтерах Xerox перенаправляли пользователей на порносайт](<https://xakep.ru/2026/12/02/xerox-qr-codes>) 

---

📌 **SHIRASAGI vulnerable to server-side request forgery**

JVN/JVNDB reports that SHIRASAGI is vulnerable to server-side request forgery, referenced as JVNDB-2026-000186.

**Reference:** [SHIRASAGI vulnerable to server-side request forgery](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-000186.html>) 

---

📌 **Police raid South Korean man's home over threat to Claude AI chatbot - Euronews.com**

Euronews reports police raided the home of a South Korean man over a threat to the Claude AI chatbot.

**Reference:** [Police raid South Korean man's home over threat to Claude AI chatbot - Euronews.com](<https://news.google.com/rss/articles/CBMivAFBVV95cUxOeUtiTHh3SGR5OF90ajZSXzZ3aTh0blBNWWNHQUxXSEh3SXF5ZUxnd3dINjROa3ZFQkdyaldwM2VVV0htZDhvQkxPZFFIZVpVRlljRjBmeV9Fam5lSUtiSmcxOWpKWmVJM0VMWGhVdkNOelgwWXBKSGI4TlpwWWZUQUFvT2EtZGFIWGl0ZkY3MERIYko1c2kydTNhLXJMNjVOQ0VXUC0yRkRnVFZ1Rk1ZZV91MWF5elFGaWhuOA?oc=5>) 

---

📌 **Lawmakers Probe Data Security at ID Verification Firms**

KrebsOnSecurity reports lawmakers are probing data security practices at identity verification firms.

**Reference:** [Lawmakers Probe Data Security at ID Verification Firms](<https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms>) 

---

📌 **Anthropic and Apple Call for Encryption Overhaul Citing AI Threats**

Bloomberg reports that Anthropic and Apple have joined a call for an encryption overhaul due to AI-related threats.

**Reference:** [Anthropic, Apple Join Call For Encryption Overhaul on AI Threat - Bloomberg.com](<https://news.google.com/rss/articles/CBMiswFBVV95cUxPMC1KdkRQblJsZ2dZekxIZTJJaWlNbGZpdDl0SXpsSzcyc09MZDFvYXJfQnJpWENXMDFmOFFldzVFVlZuRU0xSzB2ZmlCcU41S3dFYmVwR041TUg3YmxJNGotQXVlaHFmQnl4LVh6YVhhamVQZEhuNDgzN2hSUFNkR3dSOHFXT2xZcENmQnMzWGZZazNGNkhKME5ubnF4V2dFQXdKUF92UlVCRUZOOTlYWU1Raw?oc=5>) 

---

📌 **Cacti Vulnerability Targeted by HTTP2Shell Exploitation Attempts with Over 1,800 Attacks in Four Days**

iThome reports attempts to exploit a Cacti vulnerability through HTTP2Shell, with more than 1,800 attacks observed within four days.

**Reference:** [Cacti漏洞4HTTP2Shell遭嘗試利用，4天出現逾1,800次攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5iWTE5cHE2ZUZlZE5iMWJCOWhhQl9jMFg1RVljeW9zSHJEZXE3RlZjd3h3WWdEWlRUeE50eXZmYWJqZFpGUXdaZ0FiX3h3Zw?oc=5>) 

---

📌 **Reco Extends Anthropic Claude Security Across Enterprise Agent Ecosystems**

Yahoo Finance reports that Reco has extended Anthropic Claude security capabilities across enterprise agent ecosystems.

**Reference:** [Reco Extends Anthropic Claude Security Across Enterprise Agent Ecosystems - Yahoo Finance](<https://news.google.com/rss/articles/CBMipAFBVV95cUxPY3ZaOWhxa0IxRzNaRDVtNkJsZGRlVnFWQUplV1pLemlQS2xVb2Fubk1NY0ZFYUNWTUhIa0JsVXpDRDcwc1FMWDBfY2NJNm4tVmFZQUlOc3RQcEM5QkRBeG5mdkV4cGtUdE8zend5UWNRYkRiYXptU3RwZWMyZHFFT1ZOdXhUcFBOdWFIVEF2dzdYRkhwZTlqMnl1dUhtV1BiQjdkag?oc=5>) 

---

📌 **Musk: Your Bitcoin (BTC) Is Safe (for Now) - Cryptonews.net**

A report from Cryptonews.net cites Elon Musk regarding the current safety status of Bitcoin (BTC), though the headline suggests potential future risks.

**Reference:** [Musk: Your Bitcoin \(BTC\) Is Safe \(for Now\) - Cryptonews.net](<https://news.google.com/rss/articles/CBMiWEFVX3lxTE1nSEp2NkwyVG50RWVVVVF2LWJIMThGRDdBbExpRlZuVVg5QmtWdk0zVWw3RElJXzRjcFFiTW42TUdLVDQ3RVZLX1l0LXVWVExlWmxKbC1Ic1I?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261203-1-1796316164471 -->
