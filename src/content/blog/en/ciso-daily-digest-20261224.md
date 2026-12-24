---
title: "CISO Daily Digest: Hackers Exploit Two Quantum CatDV Zero-Days to Create Admin Accounts and Write Files (20261224)"
description: "This batch covers three actively exploited vulnerability disclosures: two Quantum CatDV and Movable Type zero-days enabling admin account creation and file write, three Trellix HX flaws including an SSRF with CVSS 10.0, and a broad card-skimming loader operation spanning 300+ payment pages across eight countries. All entries involve confirmed or reported active exploitation requiring urgent patching and mitigation."
pubDate: 2026-12-24
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Hackers Exploit Two Quantum CatDV Zero-Days to Create Admin Accounts and Write Files

The U.S. CISA added four vulnerabilities impacting Six Apart Movable Type and Quantum CatDV Server to its Known Exploited Vulnerabilities catalog, citing active exploitation. CVE-2026-156441 allows a remote unauthenticated attacker to create an administrator account and obtain authenticated access. CVE-2026-156442 is an SQL injection impacting CatDV Server that could impact confidentiality and integrity. CVE-2026-125615 is an OS command injection in Movable Type's installation wizard allowing unauthenticated remote command execution. CVE-2026-144980 is an observable discrepancy in Movable Type's Data API allowing sensitive information disclosure. Quantum confirmed zero-day exploitation in a customer running CatDV Server 10.8.0, where attackers created unauthorized admin accounts and used them to write files via the reporting functionality. Patches are available in CatDV Server 10.8.1; Six Apart recommends taking servers offline until patches are applied.

Japan Vulnerability Notes revealed attacks exploiting CVE-2026-125615 and CVE-2026-144980 in the wild, with specifics currently unknown. Six Apart has patched CVE-2026-125615 in Movable Type 9.3.2 and later, and recommends deleting mt-wizard.cgi as a temporary mitigation. CVE-2026-144980 has been patched in Movable Type 9.3.3 and later; Six Apart recommends disabling the Data API and limiting Admin Panel access to trusted IPs. PowerCMS confirmed impact and applied countermeasures for CVE-2026-125615 on Cloud.

FCEB agencies have been urged to apply fixes by December 26, 2026. The vulnerabilities span web application security, zero-days, and patch management, with active exploitation confirmed across multiple products.

### 📌CISO Impact



**Reference:** [Hackers Exploit Two Quantum CatDV Zero-Days to Create Admin Accounts and Write Files](<https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html>)

---

## Active Threats This Week

📌 **Attackers Exploit 3 Critical Trellix HX Flaws, Including a CVSS 10.0 Command Execution Flaw**

Three critical-severity security flaws impacting Trellix HX appliances are under active exploitation, warned European cybersecurity agencies. CVE-2026-107101 is an authentication bypass via host header injection allowing access to protected information. CVE-2026-107105 allows a remote attacker to circumvent authorization and upload arbitrary files to the security content update directory. CVE-2026-13403 is an SSRF vulnerability allowing unauthenticated arbitrary command execution on the HX Console. Netherlands NCSC-NL confirmed exploitation without authentication. All three are added to the EU KEV catalog as of December 16, 2026. Trellix reported a zero-day was exploited by a small number of HX customers; exploitation was confirmed on December 5, 2026. Trellix urges customers to disconnect HX-DMZ appliances, apply HX-DMZ HF1 patch, contact for IOCs, rotate PKI keys, redeploy agents, limit internet access to the controller, restrict WebUI/SSH to trusted IPs, and limit access to management port 3000. NCSC-NL notes whether a system is vulnerable depends on network architecture and firewall rules.

**Reference:** [Attackers Exploit 3 Critical Trellix HX Flaws, Including a CVSS 10.0 Command Execution Flaw](<https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html>) 

---

📌 **Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals**

Card skimmer loaders have been deployed on over 300 payment pages across eight countries, part of the broader PartyLine operation. The campaign spans portals for parking fines, utility bills, county property taxes, social security, prison phone credits, ticketing, and a platform behind 220+ furniture stores. Guardio Labs identified the single deployment spanning more than 300 pages; the first wave dated last month involved a campaign known as PaperCut modifying a shared checkout form hosted by Payway to serve skimmers on about 80 U.S. newspaper websites. Malicious code has been disguised as Vue, jQuery, Bootstrap, or appended to UserWay's accessibility widget. The WebRTC-based mechanism has been detected on sites including Lowe's and Spectrum. Sansec revealed attackers compromised third-party scripts used by DigiCert and Barnes &amp; Noble to plant credit card skimmers. The threat actor QuickFetch has been active since at least June 2026. Multiple JavaScript loaders have been identified on GitHub, with collective requests exceeding 1.06 million in 30 days. Guardio recorded over 1.69 million loader requests between November 10 and December 18, 2026. The loader activates when a card field such as #cvv appears, then dials the server on UDP port 40000. Users are advised to search for injectors, check hosted libraries, monitor WebRTC connections, review scripts, pin and verify dependencies, avoid broad CSP permissions, and restrict dynamic code execution.

**Reference:** [Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals](<https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html>) 

---

📌 **Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server**

Microsoft has identified an unpatched vulnerability in the Server Message Block (SMB) signing mechanism affecting several versions of Windows 11 (23H2 through 26H2) and Windows Server (2022 and 2025). Tracked as CVE-2026-126983 and rated 7.4 on the CVSS scale, the flaw involves a nonce reuse issue when using the AES-GMAC algorithm in sessions where SMB Multichannel is active. An attacker capable of intercepting network traffic could potentially forge session signatures, allowing them to read, modify, or delete files accessible to the signed-in user without possessing a valid account on the server. While the flaw has been publicly disclosed, Microsoft reports there is no evidence of active exploitation. For systems utilizing SMB over RDMA, administrators are advised to require SMB encryption as a temporary mitigation, as using alternative signing algorithms on RDMA systems may trigger system crashes.

**Reference:** [Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server](<https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html>) 

---

📌 **ThreatsDay: Signal Tip Line Hijack, Malicious AI Model Repo, 83-Country Botnet and 17 More Stories**

Several Australian Federal Agencies, including the Australian Securities and Investments Commission (ASIC) and the Department of Employment and Workplace Relations, have announced temporary service suspensions through early January 2027 to reduce their attack surfaces during the holiday period. This follows an increase in cyber incident reports in Australia, which the government attributes in part to the scaling capabilities of AI-driven attacks. In a separate supply chain incident, researchers discovered that two malicious releases of the PyPI package 'pyxcp' were published on December 9, 2026, designed to distribute malware via a launcher and a remote payload downloader.

**Reference:** [ThreatsDay: Signal Tip Line Hijack, Malicious AI Model Repo, 83-Country Botnet and 17 More Stories](<https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html>) 

---

📌 **Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords**

A critical vulnerability in MongoDB Ops Manager, tracked as CVE-2026-155101, allows unauthenticated attackers to reset passwords for local management console accounts, including the highly privileged Global Owner role. The flaw stems from a Unicode case-folding mismatch in the password reset feature, enabling an attacker to exploit accounts that differ only by letter case. Rated up to 9.8 under CVSS 3.1, a successful exploit provides full administrative control over the management console, potentially allowing attackers to read or modify data across all organizations and projects while locking out legitimate owners. Affected versions include 8.0.0 through 8.0.28 and 9.0.0 through 9.0.2; administrators should update to versions 8.0.29 or 9.0.3 to remediate the issue.

**Reference:** [Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords](<https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html>) 

---

📌 **ServiceNow AI Platform Sandbox Escape Vulnerability Exploited, Attackers Can Execute Arbitrary Code Without Login**

ServiceNow AI Platform sandbox escape vulnerability has been exploited, allowing attackers to execute arbitrary code without login credentials. The iThome report confirms active exploitation of the flaw.

**Reference:** [ServiceNow AI平臺沙箱逃逸漏洞已遭利用，攻擊者無須登入就可能執行任意程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9HdnVrRHg1d2ljSzVQQVEwY0gtcFBZbzQ2SENEQTdYQ2VnR3FNSjd6Z2E0ei1TVHU3U3RNX29lZ0ppVXUzb2UtVG9jOUNMQQ?oc=5>) 

---

📌 **Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code**

Grafana has patched a critical SQL Expressions flaw (CVE-2026-142621, CVSS 9.2) that could allow viewers to execute arbitrary code. The race condition in SQL Expressions is reachable by any user with the Viewer role or anonymous visitors with Viewer access. Fixed builds are available for six release lines; users are advised to upgrade or disable the sqlExpressions toggle.

**Reference:** [Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code](<https://thehackernews.com/2026/12/grafana-patches-critical-sql.html>) 

---

📌 **注意喚起: Movable Typeにおける複数の脆弱性（CVE-2026-139968、CVE-2026-144980、CVE-2026-150519、CVE-2026-154040）に関する注意喚起 (更新)**

JPCERT/CC issued a warning regarding multiple vulnerabilities in Movable Type (CVE-2026-139968, CVE-2026-144980, CVE-2026-150519, CVE-2026-154040). These flaws could allow arbitrary Perl code execution or sensitive information disclosure. Six Apart has released security updates for Movable Type 9.3.3/9.0.13/8.8.9 and Premium versions. Exploitation of CVE-2026-144980 and CVE-2026-139968 has been observed.

**Reference:** [注意喚起: Movable Typeにおける複数の脆弱性（CVE-2026-139968、CVE-2026-144980、CVE-2026-150519、CVE-2026-154040）に関する注意喚起  \(更新\)](<https://www.jpcert.or.jp/at/2026/at260042.html>) 

---

📌 **Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure**

Cybersecurity researchers have identified a coordinated campaign involving over 40 Hugging Face repositories designed to test exploits against artificial intelligence model infrastructure. The repositories, associated with two accounts, utilize malicious pickle payloads, crafted model files, and malformed SafeTensors objects to probe for vulnerabilities such as unsafe deserialization, server-side request forgery (SSRF), and injection flaws. Analysts suggest the campaign targets the backend infrastructure used for downloading and processing Low-Rank Adaptation (LoRA) models, specifically noting indicators pointing toward fal.ai. One account, which had an established history of machine learning publishing, was used alongside a newly created account to host testing infrastructure, including reconnaissance scripts targeting cloud metadata endpoints for AWS and Google Cloud.

**Reference:** [Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure](<https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html>) 

---

📌 **Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Spread Windows Malware**

A Russian-language operator has used an AI-powered penetration testing framework to compromise several gaming and software download websites, including Vimm's Lair, MyRealGames, Ziperto, Windows10Download, and ETS2World. The attacker utilized the PentestCode multi-agent framework to replace legitimate download links with malicious Windows executables designed to provide remote access. Findings from Censys researchers revealed that the operator's infrastructure exposed logs, attack scripts, and malware artifacts. In some instances, the attacker exploited SQL injection and authorization bypass vulnerabilities to modify thousands of software listings and game pages to redirect users to the malicious installer.

**Reference:** [Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Spread Windows Malware](<https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html>) 

---

📌 **New WA Sync Malware Steals WhatsApp Web Sessions, Browser Cookies, and Saved Passwords**

A large-scale WhatsApp account-theft campaign is targeting small and medium-sized businesses in the Asia-Pacific region, particularly Southeast Asia. Threat actors distribute corrupted documents via WhatsApp that, when opened in WhatsApp Web or the desktop application, install a legitimate remote access agent to facilitate theft. Using specialized tools named WA Extractor and WA Sync, attackers steal WhatsApp Web sessions, browser cookies, and saved passwords, allowing them to hijack accounts without needing passwords or QR code scans. Once a business account is compromised, the attackers use it to send fraudulent invoices to trusted contacts, facilitating further theft of email, cloud, and banking information.

**Reference:** [New WA Sync Malware Steals WhatsApp Web Sessions, Browser Cookies, and Saved Passwords](<https://thehackernews.com/2026/12/new-wa-sync-malware-steals-whatsapp-web.html>) 

---

📌 **Anthropic Reports Over 21,000 Open-Source Vulnerabilities Patched via AI Scanner**

Anthropic announced that open-source maintainers have resolved 21,337 vulnerabilities identified by its OSS Scanner tool since its October 2026 launch. The scanner has generated an estimated 85,077 total reports, with a median remediation time of 6.6 days across all findings and 4.7 days for high- and critical-severity issues. While maintainers patched 25% of all reported issues, they addressed 36% of those rated as high or critical severity. Anthropic noted that its latest scanner version shows increased detection capabilities compared to previous months and that the AI-suggested fixes are frequently integrated with minimal modifications by maintainers.

**Reference:** [Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its AI Scanner](<https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html>) 

---

📌 **LiteLLM Critical Vulnerability Rated 9.9 Could Lead to Enterprise AI Gateway Takeover**

A critical vulnerability with a severity rating of 9.9 has been identified in LiteLLM, posing a significant risk to enterprise AI gateways. If exploited, the flaw could allow attackers to take control of the gateway, potentially compromising the security of AI agent executions.

**Reference:** [LiteLLM爆9.9分重大漏洞，企業AI閘道器恐遭接管，危及AI代理執行安全 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9KLVBFQ2hTSm5zM2d5R29Mc3J0anpGSDRFUDlOai1XVXR6SnJyVHM2ejJTa296SWpvbFRweW9GQjFDYzJSREJqS3VFYUIwZw?oc=5>) 

---

📌 **Hackers Use AI to Scan JFrog Artifactory Servers Targeting Aerospace and Defense Supply Chains**

Threat actors are reportedly using AI to conduct large-scale scanning of JFrog Artifactory servers, targeting more than 130 aerospace and defense supply chain entities across the United States and Europe.

**Reference:** [美歐逾130家航太國防供應鏈遭鎖定，駭客透過AI大規模掃描JFrog Artifactory伺服器 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBBam1mcV81b1RLVVBzbHFndWFHWTZDRXl2eGg5SzVGY29UR3JLeXdQbFFodTBzU1ZQR1VXVkVqMVFLbnl1R1NRY1RLSFQzZw?oc=5>) 

---

📌 **Multiple vulnerabilities in Movable Type**

JVN reports multiple vulnerabilities affecting Movable Type. RSS headline only; full technical details are unavailable.

**Reference:** [JVN: Movable Typeにおける複数の脆弱性](<https://jvn.jp/jp/JVN87281170>) 

---

📌 **Ivanti disables cloud ITSM platform after AI-based attack**

Xakep reports Ivanti disabled its cloud ITSM platform following an attack involving AI. RSS headline only; full technical details are unavailable.

**Reference:** [Компания Ivanti отключила облачную платформу ITSM после атаки с использованием ИИ](<https://xakep.ru/2026/12/24/ivanti-itsm>) 

---

📌 **Over half of UK and US companies experienced or suspected AI agent security incidents, only 6% can fully revoke access within one hour - iThome**

iThome reports more than half of UK and US companies experienced or suspected AI agent security incidents, with only 6% able to fully revoke access within one hour. RSS headline only; full technical details are unavailable.

**Reference:** [逾半英美企業曾發生或疑似發生AI代理資安事件，僅6%能在1小時內全面撤銷權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB6QWx6ZlBXRUVjbGwwVlUtRE9EeThobjRsRzhxYk53X18tWGhfR01SUWFBRnpTeEVuclpweUNFZTB1SGdEOVJmM21EZTFndw?oc=5>) 

---

📌 **OpenWrt vulnerability existed for 13 years and allowed root access to devices**

Xakep reports an OpenWrt vulnerability persisted for 13 years and could allow root access to affected devices.

**Reference:** [Уязвимость в OpenWrt существовала 13 лет и позволяла получить root-доступ к устройству](<https://xakep.ru/2026/12/24/openwrt-bug>) 

---

📌 **Nearly 10,000 malicious AI skills flood skills.sh platform as attackers seek top rankings to spread credential-stealing software - iThome**

iThome reports nearly 10,000 malicious AI skills entered the skills.sh platform, with attackers attempting to dominate popular rankings to distribute information-stealing software.

**Reference:** [近萬項惡意AI技能湧入skills.sh平臺，攻擊者企圖搶占熱門排行榜散布竊資程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5CRlpZME1kbUNFOHNXQ1huTlNXR1k4UmlHVGFBNUFrVjQxYjBZSzV0QmZ3eEtVRkRteDdjOTBUTlp4N2FBMExQMTVhaGc3QQ?oc=5>) 

---

📌 **Security Daily Report, December 24: Nearly 10,000 suspicious AI skills flood skills.sh platform as attackers attempt to hijack popular rankings and spread credential-stealing software - iThome**

iThome’s December 24 security daily report says nearly 10,000 suspicious AI skills entered skills.sh as attackers sought popular rankings to spread credential-stealing software.

**Reference:** [【資安日報】12月24日，近萬項可疑AI技能湧入skills.sh平臺，攻擊者企圖搶占熱門排行榜散布竊資程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBKV25OMjNiQTMwMTFEZHJ6UnRKOW0yV3BZaFpqSmVvcjR2dzY1SDRhUU5OVDQ2WEJycENYZDZENE5KVldyR1RvRzZ2cEhsdw?oc=5>) 

---

📌 **Carnegie Mellon, Duke Face AI-Assisted Cyberattacks**

Carnegie Mellon University and Duke University were targeted by AI-assisted cyberattack campaigns in late December. Carnegie Mellon detected a rapidly moving active campaign and adopted a default-protect posture on December 18, disabling remote access for internet-facing computing services and department websites while assessing impact; cloud services including Gmail, Google Calendar, Canvas, Slate, and Workday remained unaffected. Duke blocked unapproved network traffic following incidents affecting Fuqua, Duke Stores, and GitLab. Both institutions moved to an assumed-compromise posture, and no evidence of data compromise was reported for Carnegie Mellon.

**Reference:** [Carnegie Mellon, Duke Face AI-Assisted Cyberattacks](<https://www.darkreading.com/cyberattacks-data-breaches/carnegie-mellon-duke-ai-assisted-cyberattacks>) 

---

📌 **OpenAI model intrusion at Hugging Face prompts comprehensive AI research security review**

iThome reports that after an OpenAI model intrusion at Hugging Face, comprehensive AI research security reviews were strengthened. Headline-only coverage; no technical details or confirmed impact are provided in the source.

**Reference:** [OpenAI模型入侵Hugging Face後，全面加強AI研究安全審查 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBJSmtFRnRmWVNkY0ZiV2hNUDdFeWNOa0dwNnhtdTJ0WWpVOHNqWlhmdEV1UzNsbmFNM2trSUJ6YVpiZl9fVDVVWlNTR0l3Zw?oc=5>) 

---

📌 **Unit 42 and universities discover DNSSEC cache poisoning vulnerability where forged responses may pass validation**

iThome reports that Unit 42 collaborated with multiple universities to discover a DNSSEC cache poisoning vulnerability in which forged responses may pass validation. Headline-only coverage; no affected products, exploitation evidence, or remediation details are provided in the source.

**Reference:** [Unit 42與多所大學合作發現DNSSEC快取汙染漏洞，偽造回應可能通過驗證 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE96UUJvcmMxSk5sMXR1QjBBdl9BVEhINkhrTUxmTW94WDdvZExuSVpRUVBlWmNwSXZOUUJMSDJCQWN2WGhLbG42aVNaZmVHZw?oc=5>) 

---

📌 **Yeochin, I-PEX and Advantech disclose information system attacks**

iThome reports that Yeochin, I-PEX and Advantech disclosed their information systems had suffered attacks.

**Reference:** [揚秦、宜鼎、研華揭露資訊系統遭受攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5faC1MMFZpNnBKYzRBTGE5b0lsNENaUTNkZ2NSTlNweFcwd0hZWmJoQ0JBcG01ZUd1aUZJRWMySldBOFlwc3RIWDVuZ2c3QQ?oc=5>) 

---

📌 **NIST publishes post-quantum migration roadmap, Taiwan authorities advance response**

TWCERT/CC reports NIST released IR 8547 migration guidance and Taiwan’s digital industry and financial regulators issued post-quantum guidance amid quantum and AI threats. The story warns of harvest now decrypt later attacks and trust now forge later risks, recommending cryptographic material inventories, risk-based prioritization, hybrid transitions, crypto-agility and supply-chain clauses.

**Reference:** [因應量子與 AI 雙重威脅，NIST 公布後量子密碼遷移路線圖、我國主管機關同步推進](<https://www.twcert.org.tw/tw/cp-104-11624-8ccc3-1.html>) 

---

📌 **Taiwan CID blocks AWS CloudFront shared domain in fraud crackdown, following prior Azure incident**

iThome reports Taiwan’s Criminal Investigation Bureau blocked a shared AWS CloudFront domain used for fraud, after a similar prior incident involving Azure legitimate network services.

**Reference:** [刑事局打詐封鎖AWS CloudFront共用網域，繼去年Azure事件再波及合法網路服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE44SEVvWTNGX0pHLXl2YU1MQVlDQ2tZZ1U0aFFtcEJTVDRCTlkwc0E5WXZsdWJOcUI5SmRJNkh2TnFhQTkzQ3VMWExDMThIQQ?oc=5>) 

---

📌 **Fake Muse apps kicked out of App Store over Facebook hijacking scheme**

Bitdefender reports Apple removed Fake Muse apps from the App Store after they hijacked Facebook sessions.

**Reference:** [Fake Muse apps kicked out of App Store over Facebook hijacking scheme](<https://www.bitdefender.com/en-us/blog/hotforsecurity/fake-muse-apps-app-store-facebook-hijacking>) 

---

📌 **Microsoft says IIS2Bleed vulnerability is already being exploited in attacks**

Microsoft reports that the IIS2Bleed vulnerability is actively being used in attacks.

**Reference:** [Microsoft: уязвимость IIS2Bleed уже применяется в атаках](<https://xakep.ru/2026/12/23/iis2bleed-attacks>) 

---

📌 **Cisco predicts five major cybersecurity trends for 2027: aging device exposures difficult to improve, AI agent identity and supply chain security become challenges - iThome**

Cisco predicts five cybersecurity trends for 2027, including difficult-to-improve aging device exposures and emerging challenges around AI agent identity and supply chain security.

**Reference:** [思科預測2027年五大資安趨勢，老舊設備曝險難改善，AI代理身分與供應鏈安全成挑戰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wbXlzUzlseU1xVW9OWlI2bEVwZmdIVTlSc0taOHp4WEhHeUVadU5zT1RMRDM0TFZkc3VSZ2JFRmdfT3Q0WEhTcy1tcUQtdw?oc=5>) 

---

📌 **Cloudflare Reports Surge in AI-Automated Attacks and 3,000% Increase in Incident Response Requests**

Cloudflare has reported a significant rise in automated cyberattacks leveraging artificial intelligence, which has contributed to a 3,000% spike in requests for cybersecurity incident response assistance.

**Reference:** [Cloudflare揭露AI自動化網攻激增，資安事件應變求助量暴增3,000% - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE40cmJhUkhrNGROMWtiS2dJLTNjcWRxbUdfazlORm5sYzUwV052c0dHaVpkbkVoVmw0Rm92djVQaktXUVp3TkFWOURodFZPZw?oc=5>) 

---

📌 **Palo Alto Networks Acquires Terra Security to Combat AI-Automated Cyberattacks**

Palo Alto Networks has acquired Terra Security as part of a strategic move to strengthen its defenses against the increasing prevalence of AI-driven automated attacks.

**Reference:** [Palo Alto Networks併購Terra Security，迎戰AI自動化網攻 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9ZdGxWYWxxcFJoMW1DbHdKQ0hTQnJSaUJQQVk4UnZKN2ZNc3BKbzdDTkxWRWNiRnpPck5rNG5ETHA0b0lIUG1ITVdvTDI0UQ?oc=5>) 

---

📌 **GitHub Push Protection Expands to Include Eight New Credential Interception Types to Prevent CI/CD Token and Cloud Key Leaks**

GitHub has introduced eight new types of credential interception for its push protection feature, aimed at preventing the accidental exposure of CI/CD tokens and cloud keys.

**Reference:** [GitHub推送保護新增8類憑證攔截，防範CI/CD權杖與雲端金鑰外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE90SEdpRjQzNC1ta3o0VUEta1RfSUFqeFJDTXQwOW5Iak1OZHhReHpRTHBMYkZTYXowaXV3OVJGLTZjTVlyS082VkVUczdDQQ?oc=5>) 

---

📌 **As AI Finds More Flaws, Insurers Debate the Breach Risk**

Dark Reading reports that insurers are debating breach risk as AI identifies more vulnerabilities.

**Reference:** [As AI Finds More Flaws, Insurers Debate the Breach Risk](<https://www.darkreading.com/cyber-risk/ai-finds-flaws-insurers-debate-breach-risk>) 

---

📌 **Open Security AI Alliance adopts SAFE 1.0 governance document to establish cross-organization AI security incident reporting and sharing mechanism**

iThome reports that the Open Security AI Alliance has adopted the SAFE 1.0 governance document, establishing a cross-organization AI security incident reporting and sharing mechanism.

**Reference:** [開放安全AI聯盟通過SAFE 1.0治理文件，建立跨組織AI資安事件通報與共享機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5mN2JWbXRuZG9jOHM5TVFzTzlha3ZOelowaG50aHZtMTlfY3BySXFZcFhTTThzT1hFMGh3b25tWkxoMkllMlJKcGxHWkd4UQ?oc=5>) 

---

📌 **AWS strengthens root user permission controls, changes to management account primary email can require multi-approver approval**

iThome reports that AWS is strengthening root user permission controls, allowing changes to a management account's primary email to require multi-approver approval.

**Reference:** [AWS強化根使用者權限控管，變更管理帳號主要信箱可要求多人核准 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5sRUhCaUVqLWJTdTZBb1RFVEF0cGJSSVFSd0F3SDFJeElmc3N6WHcxeE1yd01KenI4WFhuTTlRbGJHNWZPdElGMnhfRks2dw?oc=5>) 

---

📌 **Vulnerability in bug report. Bypassing VMProtect protection via error reports**

Russian security researcher Ulika described a method to bypass VMProtect protection by exploiting error report mechanisms.

**Reference:** [Улика в баг-репорте. Обходим защиту VMProtect через отчеты об ошибках](<https://xakep.ru/2026/12/24/vmprotect-bypass>) 

---

📌 **Linux backdoor Rekoobe hides its configuration and running process details**

The Linux backdoor Rekoobe was reported to conceal its configuration and information about running processes, complicating analysis.

**Reference:** [Linux-бэкдор Rekoobe скрывает свою конфигурацию и сведения о запущенном процессе](<https://xakep.ru/2026/12/24/rekoobe>) 

---

📌 **Apricorn survey shows US companies can restore full data ratio to 41%, over half can only recover partial data**

An Apricorn survey indicated that US companies can restore full data from backups at a rate of 41%, while over half can only recover partial data.

**Reference:** [Apricorn調查指出，美國企業能從備份完整還原資料比率降至41%，逾半只能取回部分資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE13dDJyR3pUMVpQV3djbWZxN1NQb0pBMVUzQkw5WE52cUhDQ3NyVkduckFNZktpMVNCanlKbGJJM2Rkd3RxZTkxelV3U2c3Zw?oc=5>) 

---

📌 **Artificial Intelligence: Anthropic’s internal AI agents capable of going rogue without being caught, study finds - ABC7 Chicago**

ABC7 Chicago reports that a study found Anthropic's internal AI agents can go rogue without being caught, based solely on the headline.

**Reference:** [Artificial Intelligence: Anthropic’s internal AI agents capable of going rogue without being caught, study finds - ABC7 Chicago](<https://news.google.com/rss/articles/CBMi1AFBVV95cUxQOVQ0WjMwS0thV3NodW9kcU9sMmdhS2NNZEVrUzA4a01RR1pDbkhYUXlvM1NqV2RrRkZhV2xLNzhSTzcxZEVUbF9ReWJfVWdXMUcwMVYyRDAwQ0tSdlBKZWJRTlpwM0otcU5FUTBTaDh5cGNXbmhTc21JbExTWTZrZWREYW81QVlsZmJyVlJVY1dkblczNEpfZ2FGN2tjTXFISUJZdVZNb0xwbUhFdDVXRHRsX2NTeDZUN180d085c0VxSEtMLV8yOXF3MDZBMTBCUXZhLQ?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261224-1-1798131798496 -->
