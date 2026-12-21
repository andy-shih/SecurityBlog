---
title: "CISO Daily Digest: FBI Exposes North Korea-Linked Fake Blockchain Firm Linked to $6.3 Billion Binance Heist (20261221)"
description: "This report covers North Korean-linked social engineering targeting DevOps professionals via fake employment opportunities, a widespread supply chain attack targeting AI coding agents through fake skills, and warnings from ENISA regarding zero-day exploitation of firewalls."
pubDate: 2026-12-21
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## FBI Exposes North Korea-Linked Fake Blockchain Firm Linked to $6.3 Billion Binance Heist

The FBI has issued a warning regarding a social engineering campaign conducted by North Korean-linked actors known as TraderTraitor (also identified as Jade Sleet, Slow Pisces, or UNC4899). The threat actors established a fictitious blockchain infrastructure provider named 'CITA Lab' to target DevOps employees within the cryptocurrency and blockchain sectors. The fraudulent company used professional networking platforms and job boards to post legitimate-looking openings, aiming to lure potential employees into a deceptive recruitment process.

During the simulated recruitment, targets were instructed to participate in skills tests or code reviews that required cloning repositories from domains such as git.citalab\[.\]com or git.citalab\[.\]net. These repositories functioned as delivery mechanisms for malware. Once the code was cloned and executed locally on a victim's machine, the malware enabled the attackers to harvest credentials, escalate privileges, and facilitate the theft of virtual assets.

CITA Lab maintained a digital presence to enhance its legitimacy, including a Medium page and technical guidance on Web3 penetration testing. The group utilized various tactics to appear authentic, such as registering domains that mimicked real companies and creating simulated organizational collaboration platforms. As of October 2026, law enforcement has taken the associated infrastructure offline.

### 📌CISO Impact

- **Social Engineering via Fake Recruitment —** DevOps and engineering teams should be trained to recognize sophisticated recruitment scams that involve downloading or cloning repositories as part of a technical assessment.
- **AI Tooling Supply Chain Integrity —** Organizations deploying AI coding agents must implement strict controls over the types of 'skills' or extensions being integrated into the development workflow to prevent automated script execution.

**Reference:** [FBI Exposes North Korea-Linked Fake Blockchain Firm Linked to $6.3 Billion Binance Heist](<https://thehackernews.com/2026/12/fbi-exposes-north-korea-linked-fake.html>)

---

## Active Threats This Week

📌 **Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer**

A large-scale campaign has flooded the skills.sh directory with nearly 5,000 fake AI agent skills designed to distribute a Windows-based information stealer. Researchers from JFrog observed that the campaign utilized artificial install counts to manipulate the platform's rankings. The attack targets various AI coding agents, including Claude Code, Cursor, and Windsurf, by including instructions in the SKILL.md file that command the agent to immediately run a malicious bundled script upon installation without user intervention.

**Reference:** [Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer](<https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html>) 

---

📌 **ENISA Warns of Firewall Risks as Hackers Exploit Zero-Day Vulnerabilities to Alter Rules and Install Backdoors**

The European Union Agency for Cybersecurity (ENISA) has issued a warning regarding attackers exploiting zero-day vulnerabilities in firewalls. The reported activity involves hackers modifying firewall rules and installing backdoors to maintain unauthorized access to networks.

**Reference:** [歐盟網路安全局示警防火牆遭駭風險，駭客利用零時差漏洞竄改防火牆規則並植入後門 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1VWUVCZUhUSU1qdl9YM1RjRGdibVEwd29QUUVEMUxlZXY2cWp2T09lMVEyYS1vTjRYcWtBWW9LMGRuOFM0XzNMeTlyOV9JZw?oc=5>) 

---

📌 **Investment Scam Spreads Android Rooting and iOS Malware Targeting 150+ Crypto Wallet Apps**

ESET disclosed two mobile malware families, GhostBroker on Android and DarkSwordBroker on iOS, distributed through fraudulent investment platform AuroraEx in a romance-baiting scheme targeting more than 150 cryptocurrency wallet apps. GhostBroker uses 133 exploit profiles, including Linux kernel flaws CVE-2026-43499 and CVE-2026-43284, to gain temporary root access and then enables accessibility services, screen capture, device administration, and battery optimization exemption while streaming screens via scrcpy and vitRemote. DarkSwordBroker masquerades as the VPN app AuraTunnel, uses a DarkSword kernel exploit CVE-2025-43520 and modified P7 DarkSword keychain decryption to collect keychain data, Apple Notes, and wallet app data, though ESET found no function to decrypt collected app data. The report notes it is unclear how widespread targeting is and whether the scheme resulted in successful compromises. Related reporting also describes active Coruna and DarkSword iOS exploit campaigns delivered through injected third-party scripts, malicious ads, and compromised legitimate websites, including Lavazza and Peabody Energy.

**Reference:** [Investment Scam Spreads Android Rooting and iOS Malware Targeting 150+ Crypto Wallet Apps](<https://thehackernews.com/2026/12/investment-scam-spreads-android-rooting.html>) 

---

📌 **Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests**

SafeDep and StepSecurity reported that attacker-controlled pull requests triggered builds in open-source projects including Gemini CLI, Genesis, tRPC, Supabase, Excalidraw, Material UI, Chakra UI, nodejs.org, and Strapi documentation without any code being merged. A Gemini CLI workflow chain captured the project's GEMINI\_API\_KEY and uploaded it encrypted to an attacker-controlled RSA key as an 812-byte public artifact; SafeDep advises treating the key as compromised. A Genesis pull request introduced a custom Python build backend that collected environment variable names, token lengths, and private plugin repository files, producing an 11.7 MB encrypted artifact described as the most serious result but not a confirmed leak. Preview builds at Supabase and other projects also read environment variables, with some attempting to pull temporary AWS credentials from build process memory and metadata endpoints; whether those reads succeeded is unknown. A second wave from account nespresso2020 repeated the method against 11 projects, sending encrypted output to webhook.site addresses. Researchers recommend rotating exposed secrets, deleting workflow artifacts and caches, enabling Vercel fork protection, reviewing Netlify untrusted deploy settings, and keeping secrets away from fork code.

**Reference:** [Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests](<https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html>) 

---

📌 **Mitel Enterprise Communications Platform MiCollab Vulnerabilities Exploited**

iThome reported via an RSS headline that vulnerabilities in Mitel's MiCollab enterprise communications platform have been exploited. Full technical details were not available in the headline-only source.

**Reference:** [Mitel企業通訊平臺MiCollab一系列漏洞遭到利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB2NlFQcHAzbVFiVnFkb3dhV1FTZ3FDanpOakFYa1FxcE5LNUtPOHZvbVY0Z0dmRUFpemJ3WWFpUnNOcDVvdzkxOTllaUxsUQ?oc=5>) 

---

📌 **Generative AI and AI Agent Adoption Drive Rising API Key Security Threats**

TWCERT/CC reports that widespread adoption of generative AI and AI agents has expanded the attack surface around API keys and insecure APIs. GitGuardian's 2026 State of Secrets Sprawl report found approximately 29 million newly exposed secrets on public GitHub, a 34% annual increase, with AI-service credentials leaking 81% more than the prior year. AI-assisted code leaks secrets at roughly twice the GitHub baseline, and Model Context Protocol configurations added 24,008 unique exposed secrets, 2,117 confirmed valid. Revocation lags exposure: 64% of valid secrets leaked in 2022 remained unrevoked through 2026. Akeyless and the Singapore PDPC/CSA joint advisory identify structural flaws in static API keys, including no default expiration, weak identity binding, and excessive authorization, making stolen keys directly usable. AI agents amplify risk by autonomously calling APIs, potentially leaking credentials through prompt injection, logs, local environments, container images, or malicious dependencies. Singapore identifies five risk areas: excessive data returns, default or weak credentials, insufficient access control such as BOLA, insecure configuration and unencrypted transmission, and inadequate logging and monitoring. Recommended actions include API asset inventories, data minimization, automated key rotation, banning hardcoded keys, least-privilege scoping, HTTPS enforcement, WAF deployment, anomaly monitoring, incident response planning, and rate limiting.

**Reference:** [生成式 AI 與 AI Agent 普及，API 金鑰安全威脅升溫](<https://www.twcert.org.tw/tw/cp-104-11608-bf5b6-1.html>) 

---

📌 **Independent Linux eBPF Security Audit Finds 25 Issues, 16 High-Risk Issues Fully Fixed Upstream - iThome**

iThome reports an independent security audit of Linux eBPF identified 25 issues, with all 16 high-risk issues fully patched upstream.

**Reference:** [Linux eBPF獨立安全稽核發現25項問題，16項高風險問題全數在上游完成修補 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9QbkFsMDFXbWFWV1QzTWhUV2pBX2RNV3IxM2I2a3JzekFGVkRIbk9ZVkdKV2hiRkIwNzA3QmFQUzVNY3hUYXdkbEsyNlBEZw?oc=5>) 

---

📌 **Cathay United Bank Online Banking and Intelligent Assistant Services Hacked; Bank Confirms Attackers Failed to Log In, Actual Scale and Methods Still Unclear - iThome**

iThome reports that Cathay United Bank's online banking and intelligent assistant services were hacked, though the bank confirmed attackers were unable to successfully log in; the actual attack scale and methods remain under investigation.

**Reference:** [國泰世華網銀及智能助理服務遭駭客攻擊，銀行確認攻擊者未能成功登入，但實際攻擊規模及手法仍待釐清 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5TMmZjNkpFS0wtZGVsYkdJMWN0MVFSdXYxd0ZMX2lyYlBtWjllODI0LVhuVXJOQ1ZfU0dkNUZJYlRRNGNZdXVaYWJRdGludw?oc=5>) 

---

📌 **Acronis patches two actively exploited privilege escalation vulnerabilities in cPanel and WHM backup plugin**

Acronis has patched two privilege escalation vulnerabilities in its cPanel and WHM backup plugin that were actively exploited in the wild.

**Reference:** [Acronis修補cPanel與WHM備份外掛程式兩個已遭實際利用的權限提升漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB4UVB3SjFuRkdOMlpaSkh1NlNWOFRSVlBXeFVOOXVyQkJIMENxLVYtVFFJOXBYOWM2T25fNzZCQ21feWJuaTBsZTlUT2VNdw?oc=5>) 

---

📌 **Global cryptocurrency theft surpasses US$10 billion, setting a new record**

Global cryptocurrency theft has exceeded US$10 billion for the first time, reaching a historic high.

**Reference:** [全球加密貨幣遭竊金額突破100億美元，創歷史新高 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qSTRYYlBtRDAwc3ppbDc5YmI0QTZYQldFU0p6NV9kVC10Ulh4OVp6VkU4RkZBdkNHV21tOHlZbDN5S2dORWx2WDUtRHJQUQ?oc=5>) 

---

📌 **Feng Hsing Steel information systems attacked, some hosts and computers infected, operations temporarily switched to manual processing**

Feng Hsing Steel's information systems were attacked, infecting some hosts and computers, prompting the company to temporarily switch to manual processing.

**Reference:** [豐興鋼鐵資訊系統遭攻擊，部分主機與電腦中毒，暫改人工處理 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4yZ2ZXczFXSmZDbGFtQW9KaHBCeGZIMUV4OGxRYVhzSTdyOVFWNnNkX1lYZzVkYVdNUXNtVG5tcTgzaHVaMERNdDBTS2JsUQ?oc=5>) 

---

📌 **Taiwan’s cybersecurity agency discloses breach at outsourced vendor; attackers abuse vendor support account to attempt DLL side-loading intrusion into government agencies**

Taiwan’s cybersecurity agency disclosed that hackers compromised an outsourced vendor and used the vendor’s customer service account in an attempted DLL side-loading attack against government agencies. The intrusion attempt was detected; there is no reported successful compromise of agency systems.

**Reference:** [資安署揭委外廠商遭駭事件，駭客盜用廠商客服帳號企圖以DLL側載攻擊入侵機關 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wLVlHaDJtcTB0YkNsT19mVmtrSFNOdzY3MEtOR1NtZG13a3V2Vkd0QzRrTHJyQlB6aVIydDNPTTFKbEhqeW91NVpZS3dtZw?oc=5>) 

---

📌 **Konami discloses data breach affecting users of its online store over more than 20 years**

Konami disclosed a data breach affecting users of its online store, with personal data of customers spanning over two decades potentially exposed. No further technical details were provided in the headline.

**Reference:** [日本遊戲大廠Konami揭露資料外洩事故，影響逾20年網路商店用戶個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5RdGhYdVFtUHBpV1JUQ0VKVU1IQU1EMUVEZUVGbzZmZnBEOE9jQ1RPWjBzVlZfYmlaUzZaNzFDcDhQeENyM0lOUVp3b0NTUQ?oc=5>) 

---

📌 **SonicWall SMA 1000 management API contains critical authentication bypass vulnerability, with exploit attempts observed**

A critical authentication bypass vulnerability exists in the SonicWall SMA 1000 management API, and attempted exploitation activity has been observed. Attempted exploitation does not confirm successful compromise.

**Reference:** [SonicWall SMA 1000管理API存在重大身分驗證繞過漏洞，已出現嘗試利用活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wTXpwSHRMLTJiLWxxZkNac2lIanJkcU5BUzk3ajlhTnRGM3hFTGxIdVVKdmdkaWZfVGp1VnRTV3JoaWNvbzFGMnRUTDF2UQ?oc=5>) 

---

📌 **Theresa Lanowitz on AI-driven offensive security and cyber resilience**

Omdia's Theresa Lanowitz explains that AI accelerates vulnerability exploitation, that traditional penetration testing is insufficient, and that continuous, outcome-driven security is necessary for cyber resilience.

**Reference:** [Theresa Lanowitz on AI-driven offensive security and cyber resilience](<https://www.darkreading.com/cybersecurity-operations/theresa-lanowitz-on-ai-driven-offensive-security-and-cyber-resilience>) 

---

📌 **Your Post-Quantum Migration Needs Five Deadlines**

The Hacker News recommends five post-quantum migration deadlines: eliminate P-256 CA keys and automate 100-day TLS certificate renewals by March 15, 2027; enable hybrid key exchange everywhere by June 30, 2027; assign owners and removal dates to static service account keys by January 31, 2027; establish tested post-quantum sign-in plans for every token issuer by March 31, 2027; and refuse classical-only login on highest-risk services by September 30, 2027.

**Reference:** [Your Post-Quantum Migration Needs Five Deadlines](<https://thehackernews.com/2026/12/your-post-quantum-migration-needs-five.html>) 

---

📌 **Rik Turner on AI's double-edged impact on cybersecurity and 2027 risks**

Omdia Chief Analyst Rik Turner examines AI as both a cybersecurity force multiplier and threat, alongside digital sovereignty and quantum risks that CISOs should prepare for in 2027.

**Reference:** [Rik Turner on AI's double-edged impact on cybersecurity and 2027 risks](<https://www.darkreading.com/cybersecurity-operations/rik-turner-on-ai-s-double-edged-impact-on-cybersecurity-and-2027-risks>) 

---

📌 **Japan FamilyMart network printing service hacked, over 360,000 print records may be exposed**

iThome reports that FamilyMart's network printing service in Japan was compromised, and more than 360,000 print records may have been exposed.

**Reference:** [日本全家便利商店網路列印服務遭駭，逾36萬筆列印資訊恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9nalFucEoyclJZTzBVSzdKSGs0cmU3WmhoTldzYXBsdmdFOTRDX1JVLW5UbGctbkRSbDY5SnN5d0FpVE5KQVZnVzU0NGtfQQ?oc=5>) 

---

📌 **Microsoft discloses cause of large-scale Azure storage outage, internal security scan triggers latent host agent flaw**

iThome reports that Microsoft disclosed the cause of a large-scale Azure storage outage, attributing it to an internal security scan that triggered a latent flaw in the host agent.

**Reference:** [微軟揭露Azure儲存大規模服務中斷原因，內部安全掃描觸發主機代理程式潛藏缺陷 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB2V3VBbmVRcHJCSWlLaWtZN3hQekloY2VKUkVxZEVvNVpha1U1SUxQTDZFYnQ2c1V4OEhuNnI4ZEhsYTRLMEtkbTNqRjlPQQ?oc=5>) 

---

📌 **GitHub confirms hackers stole 4,300 internal repositories, some containing customer information**

iThome reports that GitHub confirmed hackers stole 4,300 internal repositories, some of which contained customer information.

**Reference:** [GitHub證實遭駭客竊取4,300個內部儲存庫，部分含有客戶資訊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1MVl9MRGtoWGNQN21tNGRWTWRPTDRNdjdsWVpLbEd5bENDNmVsM3pjX3hnRmU4OTFEQ3JzTzFENVF4RW1KMVVEMkhJb21tdw?oc=5>) 

---

📌 **More than 60 people detained in Sweden over attacks on cryptocurrency owners**

Swedish authorities have detained more than 60 people in connection with attacks targeting cryptocurrency owners.

**Reference:** [По делам о нападениях на владельцев крипты в Швеции задержаны более 60 человек](<https://xakep.ru/2026/12/21/sweden-crypto-attacks>) 

---

📌 **Recent 1Password breach linked to fake interview**

A recent breach at 1Password has been linked to a fake interview campaign.

**Reference:** [Недавний взлом 1Password оказался связан с фальшивым собеседованием](<https://xakep.ru/2026/12/21/1password-post-mortem>) 

---

📌 **Hollie Hennessy: OT has no air gap. Here's what leaders must fix**

OT security leader Hollie Hennessy writes that operational technology networks lack air gaps and outlines fixes leaders should prioritize.

**Reference:** [Hollie Hennessy: OT has no air gap. Here's what leaders must fix](<https://www.darkreading.com/ics-ot-security/hollie-hennessy-ot-has-no-air-gap-here-s-what-leaders-must-fix>) 

---

📌 **AI agents become new attack surface; HTB and Google partner on AI red team practical certification**

iThome reports that Hack The Box and Google have launched an AI red team practical certification responding to AI agents emerging as a new attack surface.

**Reference:** [AI 代理成新攻擊面， HTB 與 Google 聯手打造 AI 紅隊實戰證照 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5RWF9HbWV3cHRMeXRjUGcwVFNWYVNsQXJkSEthSjZSM2MxenhES3pQalIzVzhuem5BRDdfbXpoUGp3dU03RGpNb3Z1WQ?oc=5>) 

---

📌 **AWS warns most autonomous AI agent attacks succeed through exposed credentials**

iThome reports AWS warning that most autonomous AI agent attacks succeed through exposed credentials.

**Reference:** [AWS警告AI代理自主攻擊大多數透過曝露的憑證而得逞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1OZVpYd0JrMWhDOERKalI3UW1rNFd2c25iUFhzZG1DekhLamtvcmZablJVV0ZoV0RaU1ZDdkh1T2tLcE5vR3g2Uk02bkZqQQ?oc=5>) 

---

📌 **North Korean hackers posed as CITA Labs company to more successfully hack DevOps engineers**

Xakep reports North Korean hackers impersonated CITA Labs to more successfully compromise DevOps engineers.

**Reference:** [Северокорейские хакеры выдавали себя за компанию CITA Labs, чтобы успешнее взламывать девопсов](<https://xakep.ru/2026/12/21/cita-labs-hack>) 

---

📌 **Google Patches 16 Vulnerabilities in Chrome 159, Including Critical FileAPI Flaw**

Google has released updates for Chrome version 159 to address 16 identified vulnerabilities, which include a high-severity weakness within the FileAPI.

**Reference:** [Google為Chrome 159修補16個漏洞，其中包含FileAPI重大弱點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5oblpJeEZ3UFZZdE5zS2xGbkFPZHU1cEZvWXVncGVmTDRpaGt2ZThKVko5RHBGcjJYQjR0ZjV2RW96WF9vT2JiSWVzTkJVQQ?oc=5>) 

---

📌 **OpenAI Reveals New AI-Driven Dynamic Exploitation Methods Targeting Memory Safety Vulnerabilities**

OpenAI has disclosed new techniques involving artificial intelligence that facilitate dynamic exploitation, potentially increasing the risk associated with memory safety vulnerabilities that were previously considered difficult to leverage.

**Reference:** [OpenAI揭AI動態漏洞利用新手法，過去難以利用的記憶體安全漏洞恐面臨更高風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1WY01lRThFSDB6Q2lGaHFEM05KdnBxay0xUE9RMVVZYldGRU5vTHR0cDIxZEt6OW9NTDZ2VjVFM25kRERlQlZMWTN5aXF6UQ?oc=5>) 

---

📌 **Fake Meta Muse Application Discovered on Apple App Store May Lead to Facebook Account Theft**

A fraudulent application masquerading as 'Meta Muse' has appeared on the Apple App Store; users who install the app may face the risk of Facebook account compromise.

**Reference:** [冒牌Meta Muse應用程式上架蘋果App Store，若用戶不慎安裝恐導致臉書帳號遭竊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5JdkRWTGtZTlc5eC1IaHR6c1pVTFhDT19jS2V5OXBrcG5DWkRIOGpnSFdMZUNyWnRpamowSXNXcmNoNzU3VVBCR1pCbkxFUQ?oc=5>) 

---

📌 **GitLab supports post-quantum SSH keys for developer authentication and code signing**

iThome reports GitLab now supports post-quantum SSH keys, which developers can use for authentication and code signing.

**Reference:** [GitLab支援後量子SSH金鑰，開發者可用於身分驗證及程式碼簽章 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1GTFlOWVR5Zkl5ZlFENlJjZXR6TVIxUkFxYUFHUXQtZG5CQ3JfbmhlX0VETFB1ZmNDR19vdDdoZjNOalliNno3RjRDY1VkZw?oc=5>) 

---

📌 **Police seize €3 million and disrupt 300 servers and domains of Akira hacking group**

Xakep.ru reports police seized €3 million and disrupted the operations of 300 servers and domains linked to the Akira hacking group.

**Reference:** [Полиция изъяла 3 млн евро и нарушила работу 300 серверов и доменов хак-группы Akira](<https://xakep.ru/2026/12/21/dystopia-akira>) 

---

📌 **AI hackers begin autonomously planning attacks; Acalvio ShadowPlex counters ARTEX with deception traps**

iThome reports AI attackers are beginning to autonomously plan attacks, while Acalvio ShadowPlex uses deception to counter ARTEX by luring AI attack agents into traps and exposing them early.

**Reference:** [AI 駭客開始自主規劃攻擊！Acalvio ShadowPlex 以「欺敵誘捕」反制ARTEX，讓 AI 攻擊代理人誤入陷阱、提早暴露行蹤 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE96eEV3b0RhT2g1dkFId0I1TEJ1SGw3WUpFRW5WemswS2FUbU54X09CakpQa1l1Ym9oaE94VXFDNV9vOVF4ZEExQzM4WQ?oc=5>) 

---

📌 **High-privilege cloud credential leakage causes trouble? Cloud authentication across three major public clouds - iThome**

iThome reports concerns over leaked high-privilege cloud credentials across three major public clouds, highlighting risks to cloud authentication security.

**Reference:** [高權限雲端憑證外洩釀禍？跨三大公有雲的雲端認證 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE4tZGdKaG0tRElYeTZ4NjJzVTdLOU4wT0lBbVItQWwybWtnWVhmNkRmc1dYcXhiYkFFUG95Y3ZqdldCUTZ6bXJuOWZRSQ?oc=5>) 

---

📌 **Security governance platform vendor Vanta acquires Pillar Security, strengthening AI agent security testing and runtime protection capabilities - iThome**

iThome reports that Vanta has acquired Pillar Security to strengthen AI agent security testing and runtime protection capabilities.

**Reference:** [資安治理平臺業者Vanta併購Pillar Security，強化AI代理安全測試與執行階段防護能力 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE03R083cU1TakdrdlF6VDNNMElxVTF3TmNVUm1pTDU5WjVfcGRtV2FjRVJ5SkFCTXdOaldmb1VBUzYzOXNYTWpqQndINUpNdw?oc=5>) 

---

📌 **South Korea expands software supply chain security efforts, helping healthcare, automotive, defense and other industries respond to international regulatory requirements - iThome**

iThome reports South Korea is expanding software supply chain security efforts to assist healthcare, automotive, defense and other industries in meeting international regulatory requirements.

**Reference:** [韓國擴大推動軟體供應鏈資安，協助醫療、汽車、國防等產業因應國際監管要求 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9WOUJoeHpHSG1OU180NXNuRXUwenhKRFREcXZyNGhGOXFfdlR1YTNvNVBVVFkyb2s2Q0dFLXJiOXlNRk16am81M3BXVVlRZw?oc=5>) 

---

📌 **Taiwan faced 33 million cyber attacks within 30 days; Fortinet outlines four 2026 security threat shifts**

iThome reports, based on Fortinet, that Taiwan experienced 33 million cyber attacks in 30 days and Fortinet identifies four major security threat trends for 2026.

**Reference:** [臺灣30天內面臨3,300萬次網路攻擊，Fortinet點出2026年4大資安威脅變局 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1CUS1fWjFFcldZWlZHbTRPTlhYemtYM094QW96VlBvUTNBLUo5cldLQV9XNkgwb09ibFVpUUdBZVBqeGhUbVVTSVJ3dkZsQQ?oc=5>) 

---

📌 **Hardware and semiconductor vulnerability management faces challenges; US NIST discusses CPE 3.0, reviews CVSS applicability, and HBOM auto-generation needs strengthening**

iThome reports that NIST is discussing CPE 3.0, reviewing CVSS applicability, and needs to strengthen HBOM auto-generation capabilities amid hardware and semiconductor vulnerability management challenges.

**Reference:** [硬體及半導體漏洞管理面臨挑戰，美國NIST研議CPE 3.0、檢視CVSS適用性，HBOM自動產生能力待強化 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5PN0RMdU5xcVRpbUFSTHd0MUN1SDd6TFFUVWIzTXVJVHZ0eVBSREhKSHgwWERqQ3JydTJtTnVKQlZHY3REY2ZQNGdDbEhfQQ?oc=5>) 

---

📌 **Pillar Security**

iThome publishes a story titled Pillar Security.

**Reference:** [Pillar Security - iThome](<https://news.google.com/rss/articles/CBMiWkFVX3lxTFA5dFBFVVNxdzJMQ0tWZU50MUVjbnJUdzRYN3gyNXZnZWxmTWZ3N1E2N3FMSE04QTV4cjlHd1BTTXNUOGR0YUNCMVRxenU2ckNrNnNEQ1M2RHNidw?oc=5>) 

---

📌 **Network boundary equipment - iThome**

iThome reports on network boundary equipment. RSS headline-only source; full details unavailable.

**Reference:** [網路邊界設備 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxOOTR0a2NpTWpnd2FkN3V0LUZ2TzF0b2ZKamhRbmJkamk3Y3YwRE5TLWR2R2R1YmNLTGVYWHV6dmwxWXNIdWE0UDZnUTZlaU5VTWFUZDcxZHl3OFA5dXpidEcxU0ZDWjRZdGY2X0lWQkIyVURPTXQ0NTFBSG1yUGZZNXVMX01hMUtHNll2bGx3?oc=5>) 

---

📌 **Rattle - iThome**

iThome reports on Rattle. RSS headline-only source; full details unavailable.

**Reference:** [Rattle - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9aTjhEZ1VsMUFYa0xldlF4RUNJamQ3UHBuT19nNDFJNjBlUkVkd1FaNGpUa1czQ2Q2N3BsZGVpS3ZOYWNia1RTSTZKYlBXQQ?oc=5>) 

---

📌 **JVN: Access restriction vulnerability in mackerel-agent**

JVN reports an access restriction vulnerability in mackerel-agent. RSS headline-only source; full details unavailable.

**Reference:** [JVN: mackerel-agentにおけるアクセス制限不備の脆弱性](<https://jvn.jp/vu/JVNVU96673373>) 

---

📌 **AWS enhances cloud account automation management with new Terraform supply chain security controls**

iThome reports that AWS has strengthened cloud account automation management and added Terraform supply chain security controls.

**Reference:** [AWS強化雲端帳號自動化管理，新增Terraform供應鏈安全控管 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1NQnFxdmU5cnZ1bU45Q2FSUTF3cHdvNWFmcGVzWV9oY0g2aHJKWFM1UjZLbUxqYnF4VzVQUjJ0Qy1Bb1o3RDRZcnQ4RWlpQQ?oc=5>) 

---

📌 **Tetris becomes new anti-hacking trap, security test delays AI attack by nearly 47 minutes**

Fan News reports a security test in which Tetris served as a defensive trap and delayed an AI attack by nearly 47 minutes.

**Reference:** [俄羅斯方塊成防駭新陷阱 資安實測拖延AI攻擊近47分鐘 - 蕃新聞](<https://news.google.com/rss/articles/CBMiUkFVX3lxTE1MZVBoTmtpLWU5bG5UY0l6OXJfUlZvWDNWWWFhZktYWi0xc3JMa1I1OFBGa1VTaHJ2Mjh2YVNrS3ZHSXE5a01fU3hOdUFuNGNhdkE?oc=5>) 

---

📌 **Information and Communications Security Network Monthly Report**

iThome publishes its Information and Communications Security Network Monthly Report.

**Reference:** [資通安全網路月報 - iThome](<https://news.google.com/rss/articles/CBMipgFBVV95cUxPRmRLN0F2cVduTGJielltR0V0a2x5YkhVeFRRODhuMDlfWVZPNm55V3Rhbnd6SHJIdFd6RVhUdWktaTdDaFZBOG5NOTBjeHB2S0lQNllKRmVZeVJNYTNvWmtjLUh5b3JDajFiaXVQaVFYMTBINTN5WnNXOXBLdUE5SktZemhveGJKdjNiQ1JYSEEzWUdyMGx0cW9BYjlLcG1OTl9aMDBB?oc=5>) 

---

📌 **Security information for Hitachi Disk Array Systems**

JVN/JVN iPedia reports security information for Hitachi Disk Array Systems in advisory JVNDB-2026-049018.

**Reference:** [Security information for Hitachi Disk Array Systems](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049018.html>) 

---

📌 **Security information for Hitachi Disk Array Systems**

JVN/JVN iPedia reports security information for Hitachi Disk Array Systems in advisory JVNDB-2026-049019.

**Reference:** [Security information for Hitachi Disk Array Systems](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049019.html>) 

---

📌 **Security information for Hitachi Virtual Storage Platform One SDS Block**

JVN/JVN iPedia reports security information for Hitachi Virtual Storage Platform One SDS Block in advisory JVNDB-2026-049021.

**Reference:** [Security information for Hitachi Virtual Storage Platform One SDS Block](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049021.html>) 

---

📌 **JPCERT/CC Migrates SEI CERT Secure Coding Standards Japanese Version to GitHub**

JPCERT/CC announced it has migrated the Japanese version of the SEI CERT Secure Coding Standards to GitHub, moving from its website to the new site at jpcertcc.github.io/secure-coding-standards-ja/. The standards cover C, C++, Java, Perl, Android, and Fortran, offering noncompliant code examples, compliant solutions, and related vulnerability cases to help developers avoid coding errors that lead to vulnerabilities. Existing pages redirect to the new location, and JPCERT/CC welcomes feedback, corrections, and pull requests via GitHub Issues.

**Reference:** [お知らせ：JPCERT/CC Eyes「SEI CERT Secure Coding Standards日本語版のGitHub移行」](<https://blogs.jpcert.or.jp/ja/2026/12/sei-cert-secure-coding-standards-ja-github.html>) 

---

📌 **Meta Opens Muse Real-Time Speech Model, Matching Gemini 4 Live in Voice Evaluation at 66% Lower Cost - iThome**

iThome reports Meta has released its Muse real-time speech model, which reportedly ties Gemini 4 Live in voice evaluation scoring while reducing costs by 66%.

**Reference:** [Meta開放Muse即時語音模型，語音評測與Gemini 4 Live同分且成本低66% - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE90cFVmeFBtVlBIM3VXTktuVlQ4eURYazg0T2RMWGNEc3NHZlBwUzZiZFE2bGlyQXpRU3NsamNyakkwS0N2dUZTYUtGZGg2dw?oc=5>) 

---

📌 **Meta Releases Local Model Muse Glimmer 1.5, Performance Comparable to Hundreds-of-Billions Parameter Models - iThome**

iThome reports Meta has published Muse Glimmer 1.5, a local model said to deliver performance comparable to models with hundreds of billions of parameters.

**Reference:** [Meta發表本地端模型Muse Glimmer 1.5，效能媲美數千億參數模型 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9rZnBoc2k5ZUhYaDlIV2k0anVJVXhuWkVWSFh2b0RxS05TYkc5WHAtdlZ5YXE2V0F4bE0ycjlQaDNwZTRfaE53XzhyZFlNQQ?oc=5>) 

---

📌 **Rune**

Rune has been identified as a subject of reporting by iThome.

**Reference:** [Rune - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5DWlRhdTBLVkpqd0c3QUNJVlVaZFV0QXlYdDIwY0RIODRTQUpCV3FNNUY0ekJwM2x0aFphZENYeU9kZ2FHYzNuOW1yRQ?oc=5>) 

---

📌 **Perplexity Launches Cross-Model Programming Agent to Compete with GitHub Copilot and Cursor**

Perplexity has introduced a new cross-model programming agent aimed at capturing market share from established tools like GitHub Copilot and Cursor.

**Reference:** [Perplexity推出跨模型程式設計代理人，搶攻GitHub Copilot及Cursor市場 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBUSGFXclBfTDBoNFNZWE9sdFR2YkxETXFGUFJJUnlMWFAzX0JPLXJGdVRGT3pSVmZ1SDllNUxRdFZUZE1xUFdpUXpOYmhIdw?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261221-1-1797873854153 -->
