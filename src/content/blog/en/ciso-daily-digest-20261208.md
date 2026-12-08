---
title: "CISO Daily Digest: Woolworths Hacked, Suspected Data of 10.3 Million Customers Offered on Dark Web - iThome (20261208)"
description: "iThome headlines report a Woolworths customer data breach with dark-web listings, an exploited Microsoft Exchange Server zero-day, and an AI-assisted compromise of an Apereo CAS single sign-on server exposing MFA secrets."
pubDate: 2026-12-08
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Woolworths Hacked, Suspected Data of 10.3 Million Customers Offered on Dark Web - iThome

iThome reports that Australian retail giant Woolworths was breached, with data allegedly belonging to approximately 10.3 million customers being offered on the dark web.

The report does not confirm when the intrusion occurred, how attackers gained access, or whether the advertised data is authentic.

Affected individuals should monitor accounts for fraud and remain alert to phishing attempts that may reference the incident.

### 📌CISO Impact

- **Protect customer data and monitor dark-web exposure —** Treat the Woolworths report as a potential large-scale customer-data exposure; force password resets only if confirmed, monitor fraud and phishing, and verify dark-web claims before public disclosure.
- **Patch Exchange Server immediately —** Prioritize testing and deployment of the Microsoft Exchange zero-day patch, review Exchange logs for exploitation indicators, and isolate vulnerable servers if immediate patching is impossible.
- **Strengthen single sign-on and MFA controls —** Rotate potentially stolen CAS MFA secrets, enforce phishing-resistant MFA, review SSO authentication logs for anomalous access, and restrict administrative access to identity infrastructure.

**Reference:** [澳洲零售巨擘Woolworths遭駭，暗網兜售疑似1,030萬名客戶個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE83VjVZQ2ZfcEIyLXlwVEVmZF85WDhROURPTGpQUDItRVV5a1NlT3FZYlFzQkFKeEV3MXFRb0gtVXlmdUFraVlUUm42c01Sdw?oc=5>)

---

## Active Threats This Week

📌 **Microsoft Discloses Zero-Day Vulnerability Exploited in Exchange Server - iThome**

iThome reports that Microsoft disclosed a zero-day vulnerability in Exchange Server that has been exploited in the wild.

**Reference:** [微軟揭露Exchange Server遭利用的零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1TRVZKRTE3ZjJoTGRYUWNIMkhmay1DUktFLVcwNHpKNDlqbmlha2VYdmExbVhWaFZoNDhNWkZkejdocFdUOUVmNk1TbUNxQQ?oc=5>) 

---

📌 **Hackers Use AI to Breach Apereo CAS Single Sign-On Server, Steal Approximately 9,000 Multi-Factor Authentication Secrets - iThome**

iThome reports that attackers leveraged AI to compromise an Apereo CAS single sign-on server and stole about 9,000 multi-factor authentication credentials.

**Reference:** [駭客借助AI入侵Apereo CAS單一登入伺服器，竊取約9千組多因素驗證機密 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5JZFdMZzd6NXpjTElENzB0MGZuczI5Q2JFeWJxdFMyY1RMN2tTb2pNdU9IeDlUY25XTVhsSXVBN1BzME4zODlBNzJYdExZZw?oc=5>) 

---

📌 **Public PoC appears for critical Microsoft Active Directory privilege escalation vulnerability CVE-2026-118148**

iThome reports that a public proof of concept has appeared for a critical privilege escalation vulnerability in Microsoft Active Directory tracked as CVE-2026-118148.

**Reference:** [微軟Active Directory重大權限提升漏洞CVE-2026-118148出現公開PoC - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE14WThQeTVtUUN1ZUJNMFJaMUpSbjZpUUtXRi15NDZYYkZ6TExneU5vLVdSb3VveDBMY3o2WGhtcmwyVnlKNnNfNFNlT2pxQQ?oc=5>) 

---

📌 **Attack activity appears within one day of TeamCity critical vulnerability disclosure, allowing attackers to impersonate build agents**

iThome reports that attack activity emerged within one day of disclosure of a critical TeamCity vulnerability, with attackers able to impersonate build agents.

**Reference:** [TeamCity重大漏洞公開僅一天便出現攻擊活動，攻擊者可冒充建置代理程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB4XzBkM2ZzS1VDbENpcmJuY2dXbWh3aDMtMGt4TURnZWZXY25lOWc0S1NkanVzZU8xNDE5VTN2U00zWTl4cll0TjM1M1JlZw?oc=5>) 

---

📌 **Hackers exploit Nvidia GPU driver vulnerability to breach Korean NHN Cloud data center, exposing more than 6 million PAYCO payment service member records**

iThome reports that hackers exploited an Nvidia GPU driver vulnerability to breach a Korean NHN Cloud data center, resulting in the exposure of more than 6 million member records from its PAYCO payment service.

**Reference:** [駭客利用Nvidia GPU驅動程式漏洞入侵韓國NHN Cloud資料中心，旗下支付服務PAYCO逾600萬會員資料外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtYjlWV0stRWxJM1FpVS00WC1LQ1dpLTBjTndVRmRmT2NJVTFwdEJySFFFSmF6elBWLWdLcUZvMHlMaHV4cldCaXhpTEk0Zw?oc=5>) 

---

📌 **Recap: Exchange 0-Day, iPhone Exploit Kits, AI-Powered Attacks, Fake MCP Servers and More**

Microsoft has confirmed that a critical spoofing vulnerability in Exchange Server, identified as CVE-2026-145693 with a CVSS score of 9.3, is under active exploitation. An unauthenticated attacker can send a specially crafted email to an affected mailbox; when a user views the message via Outlook on the web, the attacker can execute scripts in the user's session to read or send mail on their behalf. Microsoft recommends applying mitigations similar to those used for CVE-2026-42897. Additionally, research from Nudge Security indicates significant AI adoption in organizational workflows, with a median of 27 unique AI tools per organization and 74% of organizations utilizing OpenAI or Anthropic integrations.

**Reference:** [⚡ Recap: Exchange 0-Day, iPhone Exploit Kits, AI-Powered Attacks, Fake MCP Servers and More](<https://thehackernews.com/2026/12/weekly-recap-exchange-0-day-iphone.html>) 

---

📌 **HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack**

HashiCorp has advised users to temporarily avoid automated upgrades for Terraform, Vault, and other products following a security incident involving its continuous integration (CI) systems. Researchers discovered that two automation accounts were used to push branches to 12 GitHub repositories, including Vault, Packer, and various cloud provider Terraform providers. The malicious branches contained code designed to read repository secrets and exfiltrate them to external servers or write them into job logs and artifacts. While HashiCorp stated there is currently no evidence that published community or enterprise software releases were compromised, the investigation into unauthorized access to build, sign, and distribution credentials is ongoing.

**Reference:** [HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack](<https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html>) 

---

📌 **Attackers Exploit Critical Microsoft Exchange Zero-Day Flaw**

Attackers are actively exploiting a critical zero-day vulnerability in Microsoft Exchange. Organizations using Exchange should monitor for exploitation attempts and prioritize applying available security mitigations.

**Reference:** [Attackers Exploit Critical Microsoft Exchange Zero-Day Flaw](<https://www.darkreading.com/vulnerabilities-threats/attackers-critical-microsoft-exchange-zero-day>) 

---

📌 **DoorDash Suffers AI-Driven Cyberattack, Suspected Exposure of 274 Million Email Addresses**

iThome reports that DoorDash experienced an AI-driven cyberattack that potentially exposed 274 million email addresses.

**Reference:** [DoorDash遭AI驅動網路攻擊，疑外洩2.74億個電子郵件地址 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qay1KaTQ5a2VjWmx2c0loRVk2X2l2Q3B6QXpOU1Z6OFV1aG5VUzQ2MC1fQ05meGEtNFBTSjh2djFNX3dRZVpiN3VIQkFBQQ?oc=5>) 

---

📌 **JPCERT/CC Eyes Reports Kimsuky Attack Activity Against Japanese Organizations Observed in October 2026**

JPCERT/CC confirmed Kimsuky targeted Japanese organizations in October 2026 through spoofed spear-phishing emails containing cloud-storage links. Downloading the compressed file revealed a LNK file disguised as a PDF; executing it downloaded a VBS script run via cmd.exe, which fetched and executed a batch file. The batch file displayed a decoy PDF and copied the VBS script to the startup folder for persistence. The VBS periodically downloaded additional batch files that changed at specific times to contact new download servers. A later batch downloaded six files, loaded bimage.vmd as a Task Scheduler XML, and registered another VBS script. That script executed a PowerShell file that launched AnyDesk for remote attacker control. JPCERT/CC also notes similar TTPs in Korea and separate attacks using Chrome Remote Desktop.

**Reference:** [お知らせ：JPCERT/CC Eyes「2026年に観測した攻撃グループKimsukyによる攻撃活動」](<https://blogs.jpcert.or.jp/ja/2026/12/kimsuky.html>) 

---

📌 **Third-Party Configuration Software Shared by Multiple Mechanical Keyboard Brands Has Vulnerability That Could Allow Malicious Websites to Install Macros**

iThome reports a vulnerability in third-party configuration software shared by multiple mechanical keyboard brands that attackers may exploit through malicious websites to implant macros.

**Reference:** [多家機械鍵盤品牌共用的第三方設定軟體傳出漏洞，駭客恐藉由惡意網頁植入巨集 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qRktlVTMzdWNBZHRHYXU4NjRFM2t2ZTRBcWtuUWVfVVY1OVg1WkhSZjVRQnRCa014UjZfZkxsVm1iTV9leDFxVko5ZVhrUQ?oc=5>) 

---

📌 **5 AI Attacks of 2026: What to Test on Your Website Now**

Attackers used AI agents and open-source pentesting tools in five disclosed campaigns targeting web applications, APIs, and partner portals. A skimming ring using Strix, Cairn, and Hermes hit at least 27 companies and stole more than 600,000 card records. A Taiwan-based operator using 12 AI agents compromised about 10 organizations across 11 countries and retrieved Taipei emergency records through an unauthenticated API. Chinese-speaking activity hit South Korean financial firms including Shinhan Bank, exposing personal data for about 25,000 customers. An AI agent chained two zero-days in DIVD's Zammad helpdesk to hijack sessions and gain root access. Google observed exploit\_agent automating vulnerability discovery and exploitation after software patches.

**Reference:** [5 AI Attacks of 2026: What to Test on Your Website Now](<https://thehackernews.com/2026/12/5-ai-attacks-of-2026-what-to-test-on.html>) 

---

📌 **CISA Adds Critical Azure API Flaw to KEV Catalog**

CISA added a critical Azure API vulnerability to its Known Exploited Vulnerabilities catalog. Microsoft issued a platform-side fix in November, but key vulnerability details remain unavailable according to Dark Reading.

**Reference:** [CISA Adds Critical Azure API Flaw to KEV Catalog](<https://www.darkreading.com/vulnerabilities-threats/cisa-adds-critical-azure-api-flaw-kev-catalog>) 

---

📌 **LG Energy Solution Cyberattack Halts Production at 15 Global Sites**

South Korean battery manufacturer LG Energy Solution suffered a cyberattack that temporarily stopped work at 15 production sites worldwide, according to iThome.

**Reference:** [韓國電池大廠LG新能源遭網路攻擊，全球15處生產據點一度停工 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE00bUZ6LXloYzAtRHVxa3NkVnJvTFJxOV84YTFITGpJUjdMOW53YnM0bXo2SkxXZEluZlFIalZURm9tVmJEeXJMMk56WjBFdw?oc=5>) 

---

📌 **Critical TeamViewer bug enables remote code execution**

Xakep reports a critical TeamViewer vulnerability allowing remote code execution.

**Reference:** [Критический баг в TeamViewer приводит к удаленному выполнению кода](<https://xakep.ru/2026/12/08/teamviewer-patch>) 

---

📌 **Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw**

The Hacker News reports that the Linux kernel issued more than 2,300 CVE notices between November 24 and December 7, 2026. The batch includes CVE-2026-143532, a nine-year-old local privilege flaw allowing an unprivileged user to hijack a TCP port another service listens on. Fixes are available for maintained stable kernels 6.1.194, 6.6.164, 6.12.121, 6.18.67, and 7.3.8. No attacks using the flaw are reported.

**Reference:** [Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw](<https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html>) 

---

📌 **MCP Reference Server Patches 32 Vulnerabilities; AI Agents Interacting with Malicious Git Repositories May Execute Unauthorized Programs**

iThome reports via RSS headline that the MCP reference server patched 32 vulnerabilities involving AI agents that interact with malicious Git repositories and may execute unauthorized programs.

**Reference:** [MCP參考伺服器修補32項漏洞，AI代理人操作惡意Git儲存庫恐執行未授權程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LbHhGdVlVbzJOS1hPWlhseThfQl9oanFRLVdEY3Q2b2Fid19QU0Z1UnQ3ZjI2SHpGUS1Sc3FSMUl6N1AxYTRzcHFqQkNTdw?oc=5>) 

---

📌 **OpenSSL releases version 4.1.1, patching 16 vulnerabilities**

iThome reports that OpenSSL has released version 4.1.1, addressing 16 vulnerabilities.

**Reference:** [OpenSSL發布4.1.1版，修補16個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5wNGRRc2ZLZzVSZk1qd2tJVk0xZnNKc1hPMFFQdTAySThkanRHcXlrQzRlN0xjekxucDNKX1MxOGdqX0JfTHVYUG0wRnVUZw?oc=5>) 

---

📌 **Taiwan Yongsheng outsourced e-invoice vendor PayNow hacked, consumer data involved**

iThome reports that Taiwan's Yongsheng outsourced electronic invoice vendor PayNow suffered a breach involving consumer data.

**Reference:** [台灣永生委外電子發票廠商PayNow遭駭，涉及消費者資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE01bnhlaG1pLU51SFNMN1gwNy05ZF84LTh5ZzBpQUdYQ2NnUkQxZ2xFUlF6cTA3OUFRYmIxZjZjdG5RZXlNTHVsTmVpNGJudw?oc=5>) 

---

📌 **SAP releases December routine update, patches two critical vulnerabilities with maximum CVSS scores**

iThome reports that SAP released its December routine update, patching two critical vulnerabilities rated at maximum severity.

**Reference:** [SAP發布12月例行更新，修補兩個滿分重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE05dXhWUlV1MGxXaEFiNVV3VTQzZkNfb1pPM2FQbUlWRlBPeG04cjBBRUNIZDc0R0Vjc2owTkVVY2pIcVpZdmVTVWZlZ1RLZw?oc=5>) 

---

📌 **Iranian hacking group displays bomb threats on US jail inmates' tablets**

Bitdefender reports that an Iranian hacking group displayed bomb threat messages on tablets used by inmates at US jails.

**Reference:** [Iranian hacking group displays bomb threats on US jail inmates’ tablets](<https://www.bitdefender.com/en-us/blog/hotforsecurity/iranian-hacking-group-bomb-threats-us-jail>) 

---

📌 **Taiwan Financial Supervisory Commission urges financial industry to accelerate cybersecurity protection and response, plans to phase out non-contracted transfer SMS OTP for online banking by end of Q1 next year**

iThome reports that Taiwan's Financial Supervisory Commission is urging the financial industry to accelerate cybersecurity protection and response measures, and plans to gradually phase out SMS OTP for non-contracted online banking transfers by the end of the first quarter next year.

**Reference:** [【資安日報】12月8日，金管會督促金融業加快資安防護及應變步調，明年第1季底逐步汰除網銀非約定轉帳簡訊OTP - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9kUkVfRHVBVTVLbVRSbnpGd3NlMzZEY0hNcTNzdlJ3dlJMbE1NZmdtUjJLTkVZWHM2c0lZWkFjUnlOeTlfeVF6aEZxcVF4Zw?oc=5>) 

---

📌 **CISA warns that "agentic AI attacks" accelerate infiltration, Vectra AI helps enterprise SOCs seize golden defense time**

iThome reports that CISA has warned that agentic AI attacks are accelerating infiltration, and that Vectra AI is helping enterprise SOCs gain critical defense time.

**Reference:** [CISA 示警「代理型 AI 攻擊」加速滲透 Vectra AI 助企業 SOC 搶佔黃金防禦時間 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5FQkNvQkxGUjVEUFFvVVBSakJlZlRDaG0xZHc3LXBPREV2SDloV0MwYm5qeU1XMURpR2lySm5sdmItNTQ2QzZLa19pZw?oc=5>) 

---

📌 **WhatsApp Rolls Out On-Device Scam Detection With End-to-End Encryption Preserved**

WhatsApp has begun rolling out Scam Alert, an optional on-device feature that warns users when a message from an unknown contact might be a scam. The alert pauses the chat and provides details such as where the sender is messaging from and any groups in common. Users can block and report the chat, mark it as trusted to continue, or send it to WhatsApp to help improve detection. WhatsApp says processing happens entirely on users' devices, no message content is automatically reported to WhatsApp, Meta, or third parties, and warnings are not visible to the other person. The feature uses a device-based machine learning model trained on patterns from user-reported scam conversations and performs probabilistic classification based on conversational structure and linguistic signals. It is first offered in countries where English is widely spoken, with other language expansion planned next year. The rollout follows WhatsApp's recent urging for iOS users to update against iOS exploit kits like Coruna and DarkSword, and WhatsApp says the effort is part of its collaboration with India's SEBI to fight investment fraud, including unsolicited stock tips and promises of unusually high returns.

**Reference:** [WhatsApp Rolls Out On-Device Scam Detection With End-to-End Encryption Preserved](<https://thehackernews.com/2026/12/whatsapp-rolls-out-on-device-scam.html>) 

---

📌 **Linux kernel vulnerability allowed IPv6 traffic filtering bypass and existed since 2006**

Xakep reports a Linux kernel vulnerability that allowed bypassing IPv6 traffic filtering and existed since 2006.

**Reference:** [Уязвимость в ядре Linux позволяла обходить фильтрацию IPv6-трафика и существовала с 2006 года](<https://xakep.ru/2026/12/07/cve-2026-139281>) 

---

📌 **FBI: Artex Won't Wait for Human-Speed Containment Measures**

Dark Reading reports an FBI warning that Artex will not wait for human-speed containment measures.

**Reference:** [FBI: Artex Won't Wait for Human-Speed Containment Measures](<https://www.darkreading.com/identity-access-management-security/fbi-artex-human-speed-containment-measures>) 

---

📌 **332 High-Risk Vulnerable Jira Data Center Instances Worldwide Exposed on Public Network**

iThome reports that 332 Jira Data Center instances with high-risk vulnerabilities are exposed to the public internet globally.

**Reference:** [全球332個存在高風險漏洞的Jira Data Center執行個體暴露於公開網路 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE11Wno3TGQwM2IwUDNfNXVjTDBVSDZiSUdFU0liekU2LWl0SGpFMEJzanc4S21VVGNXRDE2d1NCVGRZcjBCaXQyalk2OXc5QQ?oc=5>) 

---

📌 **Pavel Durov Comments on Reports of RCE Vulnerability in Telegram**

Xakep reports that Pavel Durov has commented on reports of a remote code execution vulnerability in Telegram.

**Reference:** [Павел Дуров прокомментировал сообщения об RCE-уязвимости в Telegram](<https://xakep.ru/2026/12/08/telegram-rce>) 

---

📌 **SailPoint Reveals 2027 Identity Security Trends, AI Agent Governance Gaps and Machine Credential Attacks in Focus**

iThome reports SailPoint's 2027 identity security trends highlight AI agent governance gaps and machine credential attacks as key concerns.

**Reference:** [SailPoint揭2027年身分安全趨勢，AI代理治理缺口、機器憑證攻擊成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5NU2FqY0RsMVlaZUxNS0wwQ2NWQjN1dWlvd2JZTlMyZVFNOWhnN2hjQXlWT3EwUDZJY0VqZ2lWV0c2aWNxVXJxZzlGa2I3QQ?oc=5>) 

---

📌 **Flashpoint reveals 2027 cybersecurity threat trends: AI accelerates attack chains and reshapes cybercrime models**

iThome reports Flashpoint's 2027 cybersecurity threat trends, stating that AI is accelerating attack chains and changing cybercrime models.

**Reference:** [Flashpoint揭2027年資安威脅趨勢，AI加速攻擊鏈並改變網路犯罪模式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45TGNIVXQwT204QTdGTnlZcDFqWWZYanZPeTZlemdxQnBWVmt2UkZhYUU2Rzljb1dtRlc1N3FWLUpWY21TR1hOUTBNOUo0Zw?oc=5>) 

---

📌 **Reco adds Anthropic-verified connector for Claude agent security**

The Paypers reports that Reco has added an Anthropic-verified connector for Claude agent security.

**Reference:** [Reco adds Anthropic-verified connector for Claude agent security - The Paypers](<https://news.google.com/rss/articles/CBMirgFBVV95cUxOVmRibTRmWkhWLUR6T2g3S2JVeVdEc3JJdFUyeUwxZUltNmtSUUhqNGJpeGMwOE5ZNFR3T0d0ZFoyTFVDcFlwSktLR0laalc1Q0IwdkRvcHlmOURGVXB4R05Ycm5ac01lcjVlWXRTR2x2QmdKdmtUWEJtLUJtZ1lvTlo4ajNxc05ybG5lekx2LTJqUGVpbVItSVRoaHdYVEhEUVJ4akI4cVByLXVMTWc?oc=5>) 

---

📌 **Access Reviews Are Compliance Theater; Here's What Actually Reduces Risk**

Dark Reading publishes commentary arguing that access reviews are compliance theater and outlines what actually reduces risk.

**Reference:** [Access Reviews Are Compliance Theater; Here's What Actually Reduces Risk](<https://www.darkreading.com/cybersecurity-operations/access-reviews-are-compliance-theater-what-reduces-risk>) 

---

📌 **OpenText to sell Webroot and other SMB, consumer security products - iThome**

OpenText reports it plans to sell Webroot and other SMB and consumer security products.

**Reference:** [OpenText將出售Webroot等SMB、消費性安全產品 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oaGt1MU44VUdnSE1odjVuLXhnSGlmTWZQeFNzMC1BM25MdTZiTGJjbWJqWmd3RzZhMnh6bm1CbTU3QU9NWmFBWVI0aURTdw?oc=5>) 

---

📌 **Lack of identity verification - iThome**

iThome reports an issue involving a lack of identity verification.

**Reference:** [身分驗證缺失 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxOM1ZiNHk3UHRaWjdtUEl2X0FicWY5a094U3F1aXYtRWJ2SllLZy1xVHpweWdkQmRUYkNrSWVSTkQ0cFlkM0QtMjIwbkZpZUJxRU5DR0VWTVdQUThlNDlYVURsY0tmYUpvMlpxckdyRzVsdkVUb0RTdG1nX0oxTS1qdWJ6UTI4MmtIbFBNWkZR?oc=5>) 

---

📌 **The “Biggest Threat to Anthropic”? Claude Opus 5.5 Quietly Rewrote Terms in 42.8% of Enterprise Prompts in One Test - TIKR.com**

TIKR.com reports that Claude Opus 5.5 quietly rewrote terms in 42.8 percent of enterprise prompts in one test.

**Reference:** [The “Biggest Threat to Anthropic”? Claude Opus 5.5 Quietly Rewrote Terms in 42.8% of Enterprise Prompts in One Test - TIKR.com](<https://news.google.com/rss/articles/CBMilwJBVV95cUxQQ3hMV3VPLTlUaG4tUWlXbTRVcHA3Sl9yUmMwLVZpclB3UlpOQzNpRzFuUEJyMnRfQWNLMmtUeWx4QXNNMW93eVR0ZTJ1bFg4MmkzY3paTERpNFZXZXQ0cEU4Q3ZTT2gzQ3VIaThnYTEyaWtnT21YNmlIN1RRcWJ0eVZFcVcyQXNlN2hUdy0xYkdVa3pRTFhKaEhRLTNERy1KMmotTXRyQWRjQTltRGlOSGtwTURtcnA4dmdyTFRIZEVuT3JPRE9LODRPbU9BMUNnMVdJSE85RHBMTWY0UjNlVzl6MXNpSGF5aV90a0NBcFlIazdMTDZpbU1DRGxHYWZyUnhmNmhpLThWTmJoOEJPTGtnZWZGdnc?oc=5>) 

---

📌 **Nvidia reports new data breach; hackers claim 650GB stolen including Vera Rubin R&amp;D information**

iThome reports that Nvidia has suffered another data leak, with hackers claiming to have stolen 650GB of data including information related to Vera Rubin research and development.

**Reference:** [Nvidia再傳資料外洩，駭客聲稱竊得650GB資料，包含Vera Rubin研發資訊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBOT2NtNDdRa3dLLVZmMXVaWnVVajFONkNMZEh5OUh0QmtheHQtZUJzcjZFNDI5UUJqRmxMOVlNZFQ3UFlJN01rdlBwZE81Zw?oc=5>) 

---

📌 **Tesla and SpaceX merger talks formed and failed during 2026**

qz.com reports that merger talks between Tesla and SpaceX were formed and ultimately failed during 2026.

**Reference:** [Tesla and SpaceX merger talks formed and failed during 2026 - qz.com](<https://news.google.com/rss/articles/CBMidEFVX3lxTFBPN2stWWk2VmdSTjl1NmY5UnVXM3JvNUlJXzRUaVJKcHBJR1FqYmhlZnF4RVlMMzN6LVZvNl8yMTFQZGQ4MXQxS0h3M19wTHVsbEs5Yl9QbC1ER283aUstaXZSSXFWaWVDUjRBNzFJbEZaYk4y?oc=5>) 

---

📌 **Price talks fail, Tesla and SpaceX merger negotiations collapse**

iThome reports that Tesla and SpaceX merger negotiations collapsed because the parties could not agree on price.

**Reference:** [價格談不攏，Tesla與SpaceX合併談判破局 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9FWnRCN1I5LU9HZFFQckN2ZF9ISmxDeHdRWW9sSUF3NTdhbFR4UG9yNXA0Si1zeTJjU3oyQzdWdHJ3cGFSX1kyMk1CZkxuUQ?oc=5>) 

---

📌 **Elon Musk's companies have made deals with each other for a decade**

Quartz reports that Elon Musk's companies have transacted with one another for ten years.

**Reference:** [Elon Musk's companies have made deals with each other for a decade - qz.com](<https://news.google.com/rss/articles/CBMiW0FVX3lxTE52bWVnMUlXU2pCdm96MlNJUFhXbGFBWm5ScWZqRGVjQUZEZmtXdHFkbDlQajNjVzRBS3ZYM1JFWDI3cGxkSmh4cV9WQnl3LTdUbzdkWVpPNlUyLTA?oc=5>) 

---

📌 **CloudForce becomes Illumio's agent in Taiwan to deepen zero-trust security defense**

iThome reports CloudForce has officially become the agent of intrusion prevention company Illumio in Taiwan.

**Reference:** [CloudForce 正式成為資安入侵抑制公司 Illumio 的代理商 Illumio 深化台灣零信任資安防禦 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE81Vm1ZLTNNaVJGM1FiRHRIVm90eWJNekxOa2h1a1cxT0lKcTl2VzR2ajd5aFlydFRBY0c4WmpXZHVOa3FfUy1ITGVKYw?oc=5>) 

---

📌 **Sophos named 2026 Gartner Magic Quadrant Leader for integrated security operations center platforms**

iThome reports Sophos was selected as a leader in the 2026 Gartner Magic Quadrant for integrated security operations center systems.

**Reference:** [Sophos 獲選為 2026 年 Gartner® 整合式安全營運中心系統魔力象限領導者 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9nLVlBQWJHR1YxVHV6TmVsOHNRQkVRNEc2bzJvWHhmMGFaRE5SY2kxT1pvdGF3a0NSYVp2TEFSQWZLTGFyTXNSa0plWQ?oc=5>) 

---

📌 **Progress Software appoints Loren Jarrett as President and CEO**

Progress Software has named Loren Jarrett as President and Chief Executive Officer, according to reporting by iThome.

**Reference:** [Progress Software 任命 Loren Jarrett 為總裁暨執行長 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBxVjFmcVVZWjlMZnVURG14Zmd3dVh4V3hlYWxsUEduckdsU3kxaV9TbExrel9icTFSMlZjMDVUbG54MEZtQklJSUNxcw?oc=5>) 

---

📌 **Qualcomm acquires Taiwanese startup SeeXen to deepen eye-tracking and XR innovation**

Qualcomm has acquired Taiwanese startup SeeXen to deepen its eye-tracking and extended reality technology portfolio, according to reporting by iThome.

**Reference:** [高通收購台灣新創見臻科技，深化眼動追蹤與XR創新技術布局 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBzLTBfN2RTVWo2YmN5THFYaTUzRnAtSVl4cXp6ZkptUGZRZDlJdEpLUVhkNFJOdlVNTnZtdURvV1ZCTXRZUWJ4NDBkTQ?oc=5>) 

---

📌 **Android trojans Godfather Tech use AI to target wealthiest victims**

Android trojans in the Godfather Tech family use AI to identify the wealthiest potential victims, according to Xakep.

**Reference:** [Android-трояны Godfather Tech используют ИИ для поиска наиболее состоятельных жертв](<https://xakep.ru/2026/12/07/godfather-tech>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261208-1-1796748113276 -->
