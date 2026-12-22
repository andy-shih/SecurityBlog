---
title: "CISO Daily Digest: SonicWall SMA 1000 Authentication Bypass Vulnerability CVE-2026-152654 With Suspected Exploitation Attempts (20261222)"
description: "Three critical infrastructure vulnerabilities are actively being addressed: SonicWall SMA 1000 authentication bypass with suspected exploitation attempts, Apple iOS zero-day linked to targeted spyware campaigns, and a 13-year-old OpenWrt router flaw enabling pre-authentication root access. Each affects widely deployed network or endpoint assets and requires urgent patching or compensating controls."
pubDate: 2026-12-22
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## SonicWall SMA 1000 Authentication Bypass Vulnerability CVE-2026-152654 With Suspected Exploitation Attempts

SonicWall disclosed a critical authentication bypass vulnerability (CVE-2026-152654, CVSS 9.8) in the SMA 1000 series management REST API affecting firmware 12.4.x on SMA 6210, 7210, and 8200v appliances. An unauthenticated attacker who can reach the management interface may read device configuration and modify security settings, and if SSH (TCP 22) is also reachable, could potentially gain underlying OS control without credentials or user interaction.

SonicWall reported receiving indications of suspected exploitation attempts as of December 18, 2026, though no confirmed customer compromises had been verified. The vendor released platform hotfix 12.4.3-04052 to remediate the flaw and urged immediate firmware updates.

For organizations unable to patch immediately, SonicWall recommends restricting management interface TCP 8443 to trusted administrative networks via upstream firewall or ACL, blocking SSH TCP 22 entirely or limiting it to specific administrator IPs, and not relying solely on the appliance's own SSH access controls since a successful exploit could modify those settings.

### 📌CISO Impact

- **Prioritize SonicWall SMA 1000 Patching and Network Segmentation —** Apply firmware 12.4.3-04052 immediately to all SMA 6210, 7210, and 8200v appliances. Where immediate patching is not feasible, enforce upstream firewall rules restricting management interface TCP 8443 to known administrative subnets and block or tightly restrict SSH TCP 22, as the appliance's own controls can be subverted post-exploitation.
- **Deploy Apple iOS/iPadOS/macOS 27.3.1 Updates Across Fleet —** Roll out the 27.3.1 updates to all managed Apple devices promptly, given the suspected exploitation of CVE-2026-145459 in targeted attacks against civil society. Prioritize high-risk users (executives, legal, HR, travelers) and verify installation via MDM compliance reporting.
- **Audit and Upgrade OpenWrt Deployments in OT and Branch Networks —** Inventory all OpenWrt devices, especially in operational technology and branch-office environments. Upgrade to 25.12.7 or later, or apply mitigations: restrict LuCI/uhttpd access to trusted management networks via firewall, disable uhttpd where not needed, and manage via SSH only. Note that 24.10 and older releases are end-of-life and will not receive a fix.

**Reference:** [SonicWall SMA 1000管理API存在重大身分驗證繞過漏洞，已出現嘗試利用活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wTXpwSHRMLTJiLWxxZkNac2lIanJkcU5BUzk3ajlhTnRGM3hFTGxIdVVKdmdkaWZfVGp1VnRTV3JoaWNvbzFGMnRUTDF2UQ?oc=5>)

---

## Active Threats This Week

📌 **Apple Patches iPhone Zero-Day CVE-2026-145459 Suspected in Targeted Spyware Attacks**

Apple released iOS 27.3.1, iPadOS 27.3.1, macOS Golden Gate 27.3.1, and Safari 27.3.1 addressing three vulnerabilities, including CVE-2026-145459 (CVSS 7.0) in MobileBackup that could allow arbitrary code execution via a maliciously crafted SQLite database during backup processing; Apple stated it may have been exploited in extremely sophisticated attacks against specific targeted individuals on iOS versions before 27.3, with discovery credited to Maddie Stone of OpenAI and Bill Marczak of Citizen Lab, suggesting possible mercenary spyware activity.

**Reference:** [Apple Patches iPhone Zero-Day Vulnerability Suspected of Exploitation in Targeted Attacks](<https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html>) 

---

📌 **OpenWrt Fixes 13-Year-Old uhttpd Flaw Allowing Pre-Auth Root Command Execution**

OpenWrt 25.12.7 patches a critical vulnerability (GHSA-788h-w5m4-j5xv, CVSS 9.8) in the uhttpd web server's /ubus endpoint that permits unauthenticated root command execution on affected builds; the flaw dates to 2013 in uhttpd-mod-ubus used by the LuCI web interface, and while default firewall rules block internet access to the web interface, local network attackers or those with permitted access can exploit it, with a demonstrated exploit on one architecture and other builds considered potentially exploitable.

**Reference:** [OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access](<https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html>) 

---

📌 **Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365**

Ivanti suspended its cloud-hosted IT Service Management (ITSM) service on December 20, 2026, after attackers accessed a database of customer-shared integration credentials and used them to sign in to Microsoft 365 environments. The credentials belonged to application integrations connecting the hosted service desk to customer email and directory systems, allowing authentication as the application without user passwords or MFA. Security partner Nomios detected misuse starting December 19, observing successful and failed sign-ins to Microsoft Entra applications linked to Ivanti integrations, followed by Microsoft Graph requests for directory data within the apps' existing permissions. Ivanti reports only a handful of customers potentially affected and has contacted them directly; whether data was actually exfiltrated remains unconfirmed. The suspension followed four days of disruption including a global VPN outage and regional environment lockdowns. Microsoft tracks the campaign as Storm-3429, noting attackers used application credentials for reconnaissance, mailbox searches, and persistent access, assessing the use of an agentic AI offensive framework. Ivanti and Nomios advise customers to inventory and rotate all shared integration secrets, hunt for unusual application sign-ins and Graph activity from December 17 onward, reduce app permissions to minimum required, preserve logs, and consider geofencing suspected source regions including Hong Kong, China, and Singapore along with blocking listed malicious IP addresses.

**Reference:** [Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365](<https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html>) 

---

📌 **ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants**

Marketing automation platform ClickDimensions took its service offline on December 22, 2026, after Huntress detected unauthorized abuse of customer application secrets across 18 Microsoft 365 or Google Workspace tenants. Attackers used stolen client secrets to authenticate as service principals and obtain tokens for Dataverse, Azure Resource Manager, and Microsoft Graph. In one tenant, the attacker also compromised an app owner's password-only identity and added six new secrets across three applications. Huntress has revoked the detected secrets on behalf of affected customers. ClickDimensions instructs online customers to remove the client secret from the Click application registration in Microsoft Entra ID without creating a replacement, and on-premises customers to change the associated service account password. Indicators include IP ranges 38.179.74.0/24, 149.126.93.0/24, and 154.64.155.0/24, and User-Agent strings Python-urllib/3.12 and python-requests/2.34.2. Huntress advises reviewing affected app sign-in activity for unrecognized accounts, permissions, or secrets, and securing the app owner account including MFA.

**Reference:** [ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants](<https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html>) 

---

📌 **Recap: WeChat 0-Click, Microsoft 365 Spoofing, Redis Hack, AI Passcode Guessing and More**

The Hacker News weekly recap for December 21, 2026, covers multiple threats including a Microsoft 365 flaw tracked as SoftSeal that allowed attackers to spoof over 100 trusted brands and bypass email authentication for months; a patched zero-click RCE exploit chain dubbed BADFRIEND targeting WeChat Android via friend requests, attributed to Candiru and possibly AI-assisted; the 1Password breach originating from a fake job interview that compromised a developer's personal device and pivoted via SSH to steal a GitHub CLI OAuth token and limited customer data; Cisco's actively exploited ASA/FTD VPN RCE (CVE-2026-131524, CVSS 10.0) fixed in September but disclosed in December; Germany's BSI sinkholing Keenadu Android malware infrastructure to warn over 220,000 infected devices; malware found in official Mailbird Windows installer version 4.38.2; and Redis build system compromise leading to package signing key rotation and theft of 8.4 MB of backup data from 26 entry-level databases without software modification. The recap also notes a massive CVE list for the week, Thread platform takedown on December 20, ScyllaDB credential theft affecting 11 customers, GitHub Actions supply chain attacks via malicious pull requests stealing CI secrets, Akamai Guardicore limited unauthorized access, BTMOB Android malware using CyberArmor hardening, post-quantum SSH key rollouts by GitHub, GitLab, and Hugging Face, Binance and Microsoft accelerating PQC timelines, Kimsuky spear-phishing Japanese organizations with LNK files, Contagious Interview campaign keylogger infrastructure exposure, Venezuelan ATM jackpotting sentencing, FinCEN identity-related BSA report statistics, UK ICO record cyber incident reports, and ReliaQuest findings that agentic offensive frameworks like ARTEX drove one-third of critical incidents in Sep-Nov 2026.

**Reference:** [⚡ Recap: WeChat 0-Click, Microsoft 365 Spoofing, Redis Hack, AI Passcode Guessing and More](<https://thehackernews.com/2026/12/recap-wechat-0-click-microsoft-365.html>) 

---

📌 **1Password Breach Illustrates the Dangers of Fake Interviews**

Dark Reading reports that 1Password disclosed a November breach stemming from a fake job interview, in which a threat actor posing as a recruiter tricked a developer into downloading a malicious coding-challenge repository on a personal computer. The malware allowed the attacker to pivot via SSH to a company Linux device with partial security tooling, obtain a GitHub CLI OAuth token, access source code, and push malicious code that deployed a backend service to production. The attacker stole customer names, email addresses, internal identifiers, account metadata, and verification tokens, but not vault data or passwords. 1Password detected and rolled back the compromised service the same day and rotated credentials.

**Reference:** [1Password Breach Illustrates the Dangers of Fake Interviews](<https://www.darkreading.com/cyberattacks-data-breaches/1password-breach-dangers-fake-interviews>) 

---

📌 **India State-Owned Bank Hacked, Over 900 Million Rupees Illegally Transferred, Police Investigation Points to OTP and Transaction Approval Mechanisms**

iThome reports via an RSS headline that an Indian state-owned bank was hacked, with more than 900 million rupees illegally transferred, and police are investigating OTP and transaction approval mechanisms. No further details are provided in the available source.

**Reference:** [印度國營銀行遭駭，逾9億盧比遭非法移轉，警方調查指向OTP及交易核准機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5EakczMVczNGZRb1lqdjZSbV82WnFNcGF3OTZ4R09UZnphSVJ6a0dEa3l3azZYdWZiWTNKR0lGWTdHcUNhWGNqc0RTZ3lqdw?oc=5>) 

---

📌 **Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign**

The Hacker News reports that Microsoft disclosed an AI-assisted campaign tracked as Storm-3429 targeting Ivanti service principals and Entra ID application integrations since December 19, 2026. The activity involved unauthorized use of application credentials to access Microsoft Graph, conduct reconnaissance, search mailboxes, and establish persistent access. Ivanti took its cloud ITSM service offline and stopped VPN, BIDS, and Anonymous User services after suspicious logins from Hong Kong, China, and Singapore. Ivanti says a handful of customers may be impacted and recommends rotating credentials across email, collaboration, identity, and dozens of other categories. Microsoft urges organizations to review service principal sign-ins, investigate unauthorized credential additions, and rotate exposed secrets.

**Reference:** [Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign](<https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html>) 

---

📌 **Apple releases operating system update 27.3.1 patching zero-day used against iPhone users**

Apple has issued operating system update 27.3.1 to patch a zero-day vulnerability actively exploited in attacks against iPhone users.

**Reference:** [蘋果發布作業系統更新27.3.1，修補被用於攻擊iPhone用戶的零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5hY3N0OEZ0REtFNDcwa2hKa1RrUUVBVnp5RWQzZ2hQLUZOYldITl8wUzdVOWVBdVRlZjV3TjRraEtKbUlyUGFFX0cxTlhVZw?oc=5>) 

---

📌 **U.S. Unseals ShinyHunters Indictment Over Alleged Hacks of More Than 60 Companies**

The U.S. Department of Justice unsealed an indictment charging Adel Zohair El Mainy and Rafael Lenoir, two French nationals alleged to be members of ShinyHunters, with conspiracy and wire fraud over data theft from more than 60 companies between 2020 and 2021. El Mainy is additionally charged with aggravated identity theft and is accused of extorting at least 30 victims for over $30 million, receiving more than $6.9 million, and operating BreachForums with Lenoir from 2023 to 2025.

**Reference:** [U.S. Unseals ShinyHunters Indictment Over Alleged Hacks of More Than 60 Companies](<https://thehackernews.com/2026/12/us-unseals-shinyhunters-indictment-over.html>) 

---

📌 **China-linked ARTEX campaign targets U.S. semiconductor and media firms, abuses privileged credentials to infiltrate enterprises**

iThome reports that a China-linked ARTEX campaign targeted U.S. semiconductor and media organizations, using compromised high-privilege credentials to penetrate enterprise networks.

**Reference:** [中國背景的ARTEX攻擊行動鎖定美國半導體與媒體機構，濫用高權限帳密滲透企業 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBERlh3LV9FNll6SkxiR2Z2ZXBiWFJuNzh3cGpmMV91LVpyVkkweWdRX1NJeVNJN0dCakFGdzJiR0lXa29qY09Nd3duTmJPZw?oc=5>) 

---

📌 **ShinyHunters Suspect Accused of Plotting to Kill Former Google Researcher and Ex-Group Member**

Dutch prosecutors allege that suspected ShinyHunters hacker Pepijn van der Stap offered payment and shared target information to have Google researcher Austin Larsen and former ShinyHunters member Adel E. killed. The arrest dates to September 15 and was made public September 29. Van der Stap denies the allegations and his lawyer called the statements nonsense. Police also linked him to ShinyHunters infrastructure and seized two million euros in cryptocurrency.

**Reference:** [ShinyHunters Suspect Accused of Plotting to Kill Former Google Researcher and Ex-Group Member](<https://thehackernews.com/2026/12/shinyhunters-suspect-accused-of.html>) 

---

📌 **Pig Butchering Scam Adds Mobile Malware to Steal Crypto, Keychains**

Dark Reading reports that pig butchering scams now incorporate mobile malware designed to steal cryptocurrency and keychain data.

**Reference:** [Pig Butchering Scam Adds Mobile Malware to Steal Crypto, Keychains](<https://www.darkreading.com/mobile-security/pig-butchering-scam-mobile-malware-crypto-keychains>) 

---

📌 **Alleged ShinyHunters Members Indicted as Murder-for-Hire Details Emerge**

Krebs on Security reports that alleged ShinyHunters members have been indicted amid emerging murder-for-hire details.

**Reference:** [Alleged ShinyHunters Members Indicted as Murder-for-Hire Details Emerge](<https://krebsonsecurity.com/2026/12/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge>) 

---

📌 **700 French supermarket refrigeration systems hacked; EU sanctions Iranian cyber army and three military personnel - iThome**

A headline from iThome reports that hackers compromised refrigeration and freezing systems at 700 supermarkets in France, and that the European Union has sanctioned an Iranian cyber army and three military personnel.

**Reference:** [法國700家超市冷凍、冷藏系統遭駭，歐盟制裁伊朗網軍及3名軍方人員 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBfc0lXQ2J5dXdPQkx1TlZpNWpnV1BkbGRUVUxlZ3NmLW9PblBfamFNaDBCREd6SXE1SlF4VEVSYXdnX3NrZUVsUG9lem5PZw?oc=5>) 

---

📌 **Akamai subsidiary Guardicore technical environment accessed without authorization; customers notified and investigation underway - iThome**

A headline from iThome reports that Guardicore's technical environment experienced unauthorized access, with Akamai notifying customers and launching an investigation.

**Reference:** [Akamai旗下Guardicore技術環境遭未經授權存取，已通知客戶並展開調查 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5MNmFQbXNhV0lGelF5VW5GR2pYaGdjbWEyM3RTV0x1TktTUHdSeV90TGhpLXdtWDNrSFhqckJXQlEyLTE1SGFaTG9TVm5XQQ?oc=5>) 

---

📌 **Microsoft Digital Defense Report 2026 - iThome**

A headline from iThome references Microsoft's Digital Defense Report 2026.

**Reference:** [微軟數位防禦報告2026 - iThome](<https://news.google.com/rss/articles/CBMiqwFBVV95cUxPMUFMd1oxX1AycWV5bjRHQlA5N0xJOXZSVEtBZHhaUE1TeTZKMXlJb3BOaDJvQjZGS1dieFFaVkdxYjFUZHNVbnNldndRQU9vdWw1S3JpVU5INGp3YVdHMG9pY2xFSWU0Sl9Ea2pIQTN4QUFIdXVrS21jOTJYZy03N0psUFJJTVREZmQweGUzbkQ0clZUOU1hQU9oTUNDeXJzeWJJa0dBZHNSdEE?oc=5>) 

---

📌 **Rolex confirms early-December hack, customer data across multiple countries may have been exposed**

Rolex confirmed a breach discovered in early December and said customer data from multiple countries may have been exposed.

**Reference:** [Rolex證實12月上旬發現遭駭，疑外洩多國客戶資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8tbHZFblpuSC1ENWdZZU1VWXNubW94YTBCSHJ1dEl5azZfZ2FmRUF3VlZnU1o0QXlRNDNiSmxHdUxYaTE5YmE0TmRkQUhTZw?oc=5>) 

---

📌 **Nestlé confirms hack, breach may involve more than one million accounts**

Nestlé confirmed a security breach and said data involving more than one million accounts may have been exposed.

**Reference:** [雀巢證實遭駭，外洩資料可能涉及逾百萬個帳號 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5CM2FuV0NVbHNKSXBydGRxVnpzSjBzLTh2SzlDQ1M1aldFTFk0TzV3RjVTVm5SUk1FNEs1cFdPTkRlYklLdzczbXdvcGk0Zw?oc=5>) 

---

📌 **Dogecoin bridge loses about $5 million as hacker releases two septillion fake DOGE**

A Dogecoin bridge hack resulted in about $5 million in losses after an attacker released two septillion counterfeit DOGE tokens.

**Reference:** [Мост Dogecoin потерял около $5 млн: хакер выпустил 2 септиллиона поддельных DOGE](<https://xakep.ru/2026/12/22/dogecoin-bridge-hack>) 

---

📌 **Advantech, UOB Securities, Tung Ho, and Yageo disclose security incidents**

iThome reports that Advantech, UOB Securities, Tung Ho, and Yageo have disclosed security incidents.

**Reference:** [展碁國際、美好證券、同致、國巨揭露資安事故 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8yUG9ZX2lNSkhySkhlOWd2WG84cVJPM29OTGtEQjI1UllIamtYQWNUN2RUeDJIWHNvZDRoaEg3c1pPbUcwamg4V2xYM2huUQ?oc=5>) 

---

📌 **Advisory: Multiple vulnerabilities in Movable Type (CVE-2026-139968, CVE-2026-144980, CVE-2026-150519, CVE-2026-154040)**

JPCERT/CC warns that multiple vulnerabilities in Movable Type could allow arbitrary Perl code execution or exposure of sensitive information. Six Apart has observed exploitation of CVE-2026-144980. Affected versions include Movable Type 9.3.2 and earlier, 9.0.12 and earlier, and 8.8.8 and earlier, including Premium editions, while the cloud version was patched during maintenance on December 22, 2026. Fixed versions are 9.3.3, 9.0.13, and 8.8.9. Recommended mitigations include disabling the Data API and restricting access to mt.cgi and mt-data-api.cgi.

**Reference:** [注意喚起: Movable Typeにおける複数の脆弱性（CVE-2026-139968、CVE-2026-144980、CVE-2026-150519、CVE-2026-154040）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260042.html>) 

---

📌 **ARTEX attack campaign allegedly aligned with Chinese interests targets U.S. semiconductor and media organizations, abusing high-privilege credentials to infiltrate enterprises**

iThome reports that the ARTEX campaign, allegedly aligned with Chinese interests, targets U.S. semiconductor and media organizations by abusing high-privilege credentials to infiltrate enterprises.

**Reference:** [疑似與中國利益一致的ARTEX攻擊行動鎖定美國半導體與媒體機構，濫用高權限帳密滲透企業 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBhUVFFbUV0NTRsMkhlZTFELTN6WmdsaGt0eTNUeENWenBRd0tGZ2toaVdCMkZ5clFSR1NVUVZST1B2aTNFbGh5WnRvMWFmZw?oc=5>) 

---

📌 **Samba Critical Vulnerability Allows Access to Sensitive Data or Arbitrary Code Execution Without an Account**

iThome reports that a critical Samba vulnerability disclosed on December 22 could allow attackers to obtain sensitive data or execute arbitrary code without needing an account.

**Reference:** [【資安日報】12月22日，Samba存在重大漏洞，攻擊者無須帳號就可能取得敏感資料或執行任意程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE91V0ppcEROZzh5Wi1DTWpLUnRKVUk4bHdqTTNJTkJTVXROSzdsZy1hYlVFTDU1Yno1MXRQY05fNUZVTHRiSk9Ua1FFc3VyUQ?oc=5>) 

---

📌 **Anthropic and OpenAI Launch New AI Models With Stronger Offensive Cyber Capabilities**

Anthropic unveiled Claude Opus 5.6 and Sonnet 5.6 with updated cybersecurity classifiers, while OpenAI released GPT-6.2 Cyber for exploit discovery, vulnerability identification, and red-teaming, claiming it achieved arbitrary code execution against Chrome in 82.7% of ExploitBench PLUS cases and helped identify an in-the-wild iOS zero-day tracked as CVE-2026-145459.

**Reference:** [Anthropic and OpenAI Launch New AI Models With Stronger Offensive Cyber Capabilities](<https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html>) 

---

📌 **Palo Alto Networks Acquires Clutch Security to Expand Identity Security and AI Agent Access Control**

iThome reports that Palo Alto Networks has acquired Clutch Security to strengthen identity security and identity identification and access permission management for AI agents.

**Reference:** [Palo Alto Networks併購Clutch Security，擴大身分安全布局，強化AI代理的身分識別及存取權限控管 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBFSXMtVnMwTHh1LVpfZHpVZTZNY0pSNlY0aXVMMjNadzNXbzhRWmMwWll0dUVnZk5McHRqZ1VmbTFVNGpiYUFpX0UzTVROdw?oc=5>) 

---

📌 **Microsoft Threat Intelligence - iThome**

iThome reports on Microsoft Threat Intelligence coverage. No full article text was retrieved from the RSS feed, so specific findings, actors, or affected sectors cannot be summarized.

**Reference:** [Microsoft Threat Intelligence - iThome](<https://news.google.com/rss/articles/CBMibEFVX3lxTE00bnZkaEVibVlYcUNGc3lrMm9SUkZKZVNPQkMzSllqejhsa0s3WTlCWlpBcHNrS1JDSk5qOENseXp2NURBVzllRzBaSVlEUXE5WVFjQ2dXaUprbjdta0YzNkxBX3Q4TTBRNm44Rg?oc=5>) 

---

📌 **Tophant's MopMonk Security LLM Lifts DeepSeek Score by 58% on ExploitGym**

Shanghai-based Tophant Technology disclosed MopMonk-DS-1.0-Preview, a domain-specific LLM built atop DeepSeek-V4.1-Flash for authorized offensive security tasks. The model achieved a 24.3% pass rate (211 of 869 targets) on the ExploitGym end-to-end exploitation benchmark, a 58% relative improvement over the base model's 15.3%. It outperformed specialized peers VDM-Dawn (18.4%) and GLM-5.3 (15.0%) as well as Anthropic's Claude Opus 5 (22.0%), though proprietary frontier models such as Gemini 4 Carbon (54.8%) and GPT-6.1 Sol (35.1%) remain ahead. Training used a two-stage pipeline: 241.1 billion tokens of continuous pre-training with 31% curated cybersecurity content, followed by supervised fine-tuning on 5.4 billion tokens of verified agent trajectories from containerized exploitation runs. The team emphasizes the model is closed-source, deployed behind controlled inference endpoints with session auditing, token budgets, and rate limits, and evaluated only against patched vulnerabilities in air-gapped environments. Two underlying bugs (a second path traversal and a memory-corruption flaw) remain unpatched in current builds, but the exploit chain relies on the entry-point filename traversal that Google has since fixed in Google Messages builds 328483063 and 329290063.

**Reference:** [Tophant's MopMonk Security LLM Lifts DeepSeek Score by 58% on ExploitGym](<https://thehackernews.com/2026/12/tophants-mopmonk-security-llm-lifts.html>) 

---

📌 **Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages**

Security researcher Gabriele Digregorio demonstrated a zero-click native code execution chain in Google Messages on Android via RCS attachments. The exploit starts with a path traversal in the attachment filename (../ escapes the intended folder), allowing the attacker to plant forged spam-classifier settings files. When the app restarts, an incoming text from an unsaved contact triggers the spam check, which loads the planted files through the app's TinyScheme interpreter and a heap memory-corruption bug to achieve code execution in the Google Messages process. The chain was validated on a Pixel 9 Pro XL; reliability is limited by heap conditions and build-specific addresses, but failed attempts can be repeated and planted files persist until the user clears app data. Google accepted the report via its Mobile Vulnerability Reward Program on September 23, 2026, awarded a $5,000 novelty bonus on November 19, and mitigated the entry point by truncating filenames to their last component (build 328483063) and rejecting the abused TinyScheme and TensorFlow Lite component formats (build 329290063). Two underlying bugs (a second path traversal and the memory-corruption flaw) remain in current versions but are no longer reachable because the entry point is closed. Fixes ship via Play Store app updates; no CVEs have been assigned and no real-world exploitation is reported.

**Reference:** [Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages](<https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html>) 

---

📌 **U.S. Department of Justice Emergency Communication System Potentially Breached; Employee Phone and SMS Data Suspected Accessed**

Reports indicate that the U.S. Department of Justice emergency communication system may have been targeted by a cyberattack, with unauthorized access suspected regarding employee telephone numbers and SMS message data.

**Reference:** [美國司法部緊急通訊系統傳出遭駭，員工電話及簡訊資料疑遭存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5lcTlUQndLclktUmhtcElDNldzT2RmZVN1WXBWRkxFOFhuZXNDSWVUYWdIV0ZCZElWa3B0X3Z4aUtaaGhHV08tbjRPZkFLUQ?oc=5>) 

---

📌 **Critical Vulnerability in Samba May Allow Unauthenticated Access to Sensitive Data or Arbitrary Code Execution**

A significant vulnerability has been identified in Samba that could allow attackers to access sensitive information or execute arbitrary code without requiring any user credentials.

**Reference:** [Samba存在重大漏洞，攻擊者無須帳號就可能取得敏感資料或執行任意程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0xeFFqY2ZhZjZWTkpwU20yaVk5cy1PRm5PaUZOWVNoTkhOYm5YVnVxWHIyX2hHOG9WYi10SVdXR2EteXMtRlgzU20zdE1jZw?oc=5>) 

---

📌 **ARTEX Hackers Standardize Intrusion Processes and Quantify Credential Theft Success; Organizations Urged to Prioritize Rapid Credential Revocation**

The ARTEX threat actor group has reportedly professionalized its network intrusion workflows, implementing methods to quantify the effectiveness of credential theft, highlighting the need for enterprises to focus on the speed of credential revocation.

**Reference:** [ARTEX駭客將網路入侵流程化，甚至量化管理憑證竊取成效，企業須關注憑證撤銷速度 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9mVDhqOG1QdHZwdjVoZHI4RHBUMTlhdHFwSTVQT01UbDlQZTk4eXQwV3NaY0RScjFUal9scGI5MGo1SGNpdmtFRlByWE5Vdw?oc=5>) 

---

📌 **Bank of India discloses mobile banking security incidents at Kenya branch and Ugandan subsidiary; Kenyan core banking system preventively suspended**

Bank of India has disclosed consecutive security incidents affecting mobile banking at its Kenya branch and Ugandan subsidiary, with the Kenyan branch's core banking system suspended as a precaution. The report is RSS headline-only, so further technical details are not confirmed.

**Reference:** [印度國營銀行Bank of India接連揭露肯亞分行及烏干達子公司行動銀行資安事故，肯亞分行核心銀行系統也預防性暫停運作 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5sc3pJR25jVXlPaHpNV3hqR2g3MjNYbkliYXJjVG1KUFlITjE1R0dIN1RDcW1BZWw5NV9aTlh2SVZweWtpVG9aNkFqSlNPZw?oc=5>) 

---

📌 **Two Polish energy companies hit by cyberattacks; Orlen halts fuel depot shipments, Tauron customer data suspected leaked**

Two Polish energy firms, Orlen and Tauron, have been hit by cyberattacks. Orlen temporarily suspended fuel depot shipments, while Tauron faces suspected customer personal data leakage. The report is RSS headline-only, so further details are not confirmed.

**Reference:** [兩家波蘭能源業者遭網攻，Orlen一度中斷油庫出貨，Tauron傳客戶個資疑外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtYm9LbVQwaVdsVVJNVmdOTmp5TWtHWllydUthcklqYk1lU2lTMWtkd2tFeGVzdmg4LWZJYUtuRktUUnVqUUtMN2hIS05aQQ?oc=5>) 

---

📌 **Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks**

Kaspersky observed suspected Silver Fox activity targeting Belarus in October 2026 using Telegram phishing messages containing ZIP archives with malicious Windows shortcut files that deploy ValleyRAT through a multi-stage PowerShell and sideloading chain. The attacker, attributed with medium confidence, previously focused mainly on Asian countries and Russia, indicating a possible expansion of its victimology footprint. ValleyRAT can collect sensitive data, run commands, retrieve modules, take screenshots, and delete Telegram, QQ, and browser data. Kaspersky also found similar infection chains on hosts in China without Telegram phishing, and Palo Alto Networks Unit 42 detected a multi-host intrusion using ISO disk images delivered via web messaging between December 8 and 9, 2026, likely delivering ValleyRAT with Polygon smart-contract staging, Salsa20 decryption, and DoH rotation.

**Reference:** [Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks](<https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html>) 

---

📌 **French ANSSI recommends PQC transition, ECC at least 384-bit and RSA at least 3072-bit**

France's ANSSI has proposed post-quantum cryptography transition guidance, recommending ECC use at least 384-bit keys and RSA use at least 3072-bit keys, and plans to revise its main cryptography guidelines.

**Reference:** [法國ANSSI提出PQC轉型過渡建議，ECC至少採用384位元、RSA至少3072位元，將修訂主要密碼學指引 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0ydXYyNU03R2UtVzBodlpUZi1yQnNCaEZuUzhDajhRMGtqcmVLem1GSF9HQ0o4U2VuMmI4WnVYZnU3eHNCdmFLX19IbkRiZw?oc=5>) 

---

📌 **Japan warns of year-end and New Year holiday security risks, suggests preventive suspension of non-essential systems if vulnerabilities cannot be addressed promptly**

The Japanese government has warned of security risks during the year-end and New Year holidays, advising organizations to consider preemptively suspending non-essential system operations if vulnerabilities cannot be addressed in time.

**Reference:** [日本政府示警年末年初長假資安風險，若無法及時因應漏洞，可預防性暫停非必要系統運作 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1IaWZPb3o3Vm5qcTR3ZUpyMm5EdWRvUFh3dFQ4Nk5qeTVCVVQ5bldnODZqMzVuVE9wRGljMjBvTUlyT3dwMkY2bjhLZjVWdw?oc=5>) 

---

📌 **Russian hacker jailed for over 8 years after offering to sell attacks on US and European energy facilities**

A Russian hacker has been sentenced to more than eight years in prison for offering to sell cyberattacks targeting energy facilities in the United States and Europe.

**Reference:** [Russian hacker jailed for over 8 years after offering to sell attacks on US and European energy facilities](<https://www.bitdefender.com/en-us/blog/hotforsecurity/russian-energy-hacker-jailed-8-years>) 

---

📌 **Linux Dirty Wrap vulnerability enables root access**

Xakep reports a Linux vulnerability called Dirty Wrap that permits root privilege escalation.

**Reference:** [Linux-уязвимость Dirty Wrap позволяет получить root-права](<https://xakep.ru/2026/12/22/dirty-wrap>) 

---

📌 **Frontier AI keeps getting better at prioritizing attack paths: What Tenable learned testing Anthropic's Claude Opus 5.6 - Security Boulevard**

Security Boulevard reports Tenable testing indicating frontier AI models such as Claude Opus 5.6 increasingly prioritize attack paths.

**Reference:** [Frontier AI keeps getting better at prioritizing attack paths: What Tenable learned testing Anthropic's Claude Opus 5.6 - Security Boulevard](<https://news.google.com/rss/articles/CBMi7AFBVV95cUxPb2JmdExOWXRKazBBTEY2ZHMtaUN5TTNaeW5hTlN0RFFiLWhpaGRSdUVNMXk2X0Q5djU5RXNaOExJNGRrS2ZyU094aWRwMktrTzFMV3dzRTV0TGZHR0ltdUdyYmJxZUVjOUNIWG0wdW42bVVfYWtXeGpwdW1yMTEwSUFiV1ViYktUbllDc3hyU3JxZFFWQ05XbFdfb2RJdkJGR3M3ai1vaTNiWkhjUi02RDB5UEw0V3hfVjAya1doUkVfQmdpSFhlSkpnOGVUM0J4NXEzS2xOQVFMa2pIbWQtcTBiak5sdDlxclBwbA?oc=5>) 

---

📌 **Old vulnerability attacks persist, SQL injection still exploited, level-based practical challenge strengthens web application defenses - iThome**

iThome reports persistent exploitation of old vulnerabilities and continued SQL injection use, alongside a level-based practical challenge to reinforce web application defenses.

**Reference:** [舊漏洞攻擊不減、SQL 注入仍遭利用，關卡式實戰挑戰補強 Web 應用程式防線 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE91NzJ0WFl5ZmVLM2pOa2VTaF85M3hJeVV1dVhrMnM2dUtQZy1HTUJCS0JCajBJdk1nWVNQNkJ3MVRUeG1IZ2V1WGM3QQ?oc=5>) 

---

📌 **TongZhi - iThome**

iThome reports on TongZhi.

**Reference:** [同致 - iThome](<https://news.google.com/rss/articles/CBMiXkFVX3lxTFBXNl9pM3cyY05JQmZQWUNHSjUwcXBPYVJQS0VxYXlRR3pkWDhZRjVtd3ZZQmNpSE1JTmJvUldkbHV0OVU3YmNKWG9IeTFzdmNVNm1DWXc2MExOdlB2QXc?oc=5>) 

---

📌 **Poland issues new profit distribution guidelines to encourage banks to increase cybersecurity investment, recommending at least 10% of annual net profit be reserved for cybersecurity spending - iThome**

iThome reports that Poland has issued new profit distribution guidelines urging banks to retain at least 10% of annual net profit as a reserve for cybersecurity spending.

**Reference:** [為促使銀行加大資安投資，波蘭祭出盈餘分配新指引，建議保留至少年度淨利10%作為資安支出準備 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBVTWMyeE9pV2NoY1Zxb1BGLWZ2VkxqVlNaU3ZtSEszVmpLYzVrOHdWRmZZN1pSYTJHd1lINTNNUVlpalhSeE50VUtOY1Ezdw?oc=5>) 

---

📌 **More than 9100 fake skills on skills.sh spread a Windows stealer**

Xakep reports that over 9100 fake skills on skills.sh are distributing a Windows stealer.

**Reference:** [Более 9100 фальшивых скиллов на skills.sh распространяют стилер для Windows](<https://xakep.ru/2026/12/22/fake-skills>) 

---

📌 **Check Point identifies AI-accelerated exploitation, AI agent governance gaps, and data tampering risks in 2027 cybersecurity threat outlook - iThome**

iThome reports Check Point’s analysis of 2027 cybersecurity threat trends, highlighting AI-accelerated vulnerability exploitation, AI agent governance gaps, and data tampering risks.

**Reference:** [分析2027年資安威脅發展趨勢，Check Point點出AI加速漏洞利用、AI代理治理缺口與資料竄改風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5TYjBOR05RMjVFT2xVbkZtZDFpNlk0X2tUZk44QW52ZXQtU21QNnI0QlZXZnVPa2FxdXVlaXJ6OFFkZzNUSkVvR1JibjVRZw?oc=5>) 

---

📌 **Quantitative defense metrics - iThome**

iThome reports on quantitative defense metrics.

**Reference:** [量化防禦指標 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxQSXhPNGxobTE3ZmNWRHVnd2ZBNEFxR0x2XzV5S2FEZlBZb2I5aWVaOHdRV3hWdWNObHRXalE5bUpMaUM3WWlzNDJwd0EzelA0bEN3eG1ETV9nZmdfRGd3QmJDLUY2S0ZiMEdWYnBMV1lES21fanZRRFFXYVZ1eUctVEdTTVRLQmNoMlVnb1l3?oc=5>) 

---

📌 **AI intensifies network device security threats; Sophos opens device integrity monitoring (AIM) technology to Linux device manufacturers - iThome**

iThome reports that Sophos is offering its open device integrity monitoring (AIM) technology to Linux device manufacturers as AI intensifies network device security threats.

**Reference:** [AI 加劇網路設備資安威脅，Sophos 開放設備完整性監控 \(AIM\) 技術予 Linux 設備製造商 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE82ak1PQkItcFFDNDk4Q2hfNFhicGVoQ1J1cjZuVWJyNTNVWVRLeFpMZDlqcFlJMFVsTElJQzYwNG1ZeE8za2RRVjhxOA?oc=5>) 

---

📌 **Hong Mei Technology becomes distributor of Chuangwei Technology DC Keeper risk governance platform to strengthen enterprise security and digital governance**

Taiwanese distributor Hong Mei Technology has begun representing Chuangwei Technology's DC Keeper risk governance platform, aiming to deepen enterprise cybersecurity and digital governance deployment.

**Reference:** [紘瑒科技正式代理創唯科技 DC Keeper 風險治理平台深化企業資安與數位治理布局 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5NLTJuWjAyLTRxZ0Y4elFJdzdxeHFRNkVyclpIdTdQMjlkQXZlQ1p0OUY3UEhBOXZ0U084UTNFM0xVTDJ6TFlmN0Jzbw?oc=5>) 

---

📌 **Breaking down "fourteen days" into evaluable conditions**

iT 邦幫忙 reports an analysis of the fourteen-day period, breaking it into conditions that can be judged and evaluated.

**Reference:** [先把「十四天」拆成可以判斷的條件 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBsOGJ2Q0U4bzRaY2VYUUttejMweU1JSGk0dmUtbl9GNG5JeFFKRkQzaDY1MDRWak1qSEJfeEtpVTRzMFZfd1FaU2xPQkk1UXRBalI1VHZrei1WNjhqd1JRaDRVTk50RWc?oc=5>) 

---

📌 **Eight checkpoints for enterprises selecting an electronic invoice value-added center**

iThome outlines eight checkpoints enterprises should evaluate when choosing an electronic invoice value-added center.

**Reference:** [企業選電子發票加值中心，先看這 8 個檢查點 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1qLVJMbVE2REJ1Yld0UV9uMF9OeGNQUVFEZnFlZGd4aEtabVI0ckE0VnFYOV91SmVHNVJlX3pQMGZTSlpwSUVYVElsRQ?oc=5>) 

---

📌 **Wisdom Cyber Security and GlobalWafers Launch Palo Alto Networks XDR**

Wisdom Cyber Security has partnered with GlobalWafers to deploy Palo Alto Networks Extended Detection and Response (XDR) solutions.

**Reference:** [智慧資安科技攜手鉅晶國際 推出 Palo Alto Networks XDR - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFAxSl9JZnpnSkxmR1FVRVM5SlEtdFVIaHo1UHdhNXVSTG9wRTVLalNPWE9IM0NiY3FnY1gtLUNEc0VBQng1ZEtPT3N1QQ?oc=5>) 

---

📌 **Anthropic Implements New Usage Limits on Claude 5.6 Models for Bio, Cyber, and AI Research**

Anthropic has introduced new restrictions on its Claude 5.6 models concerning queries related to biological agents, cybersecurity, and AI research.

**Reference:** [Anthropic ships Claude 5.6 models with new limits on bio, cyber, and AI research - Dealroom](<https://news.google.com/rss/articles/CBMisgFBVV95cUxQTks5OVRSeWRxdXY1N0FZeGN0RlQxSFRPc2lVeW1mcmxzdDFDNXpoNU5XZXBHd2hyV2RSX0dZa3hkbWRtYVZlWUdZT1RsZDBfMlZNLTNWMFF3aUhFRmEyMlpYNzI0WWNOOFVNb3QzcnN0ME5LU25JUWd3Nmc0Z1BaVl9fVXcteHNTZW1CeXRYVXl2REVJYzZ6Z1prbjRhVVNfZFBMTjRocGZsSVFJSzZoNkxR?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261222-1-1797959154002 -->
