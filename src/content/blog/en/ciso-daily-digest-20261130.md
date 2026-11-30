---
title: "CISO Daily Digest: US CISA warns GeoServer and Drupal vulnerabilities are actively exploited (20261130)"
description: "US CISA warned of active exploitation of GeoServer and Drupal vulnerabilities; US officials confirmed an Air Force Cloud One breach potentially affecting military tactics, personnel, and logistics data; and Binance-linked hackers moved another $35.5 million in ETH."
pubDate: 2026-11-30
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## US CISA warns GeoServer and Drupal vulnerabilities are actively exploited

iThome reports that US CISA warned vulnerabilities in GeoServer and Drupal are actively exploited, citing the RSS headline.

Affected organizations should review advisory details and apply vendor patches for GeoServer and Drupal promptly.

Security teams should prioritize exposure assessment and validate whether known exploit activity affects their deployments.

### 📌CISO Impact

- **Patch actively exploited GeoServer and Drupal vulnerabilities —** Prioritize CISA advisory review, identify exposed GeoServer and Drupal instances, and apply vendor patches immediately.
- **Assess Air Force Cloud One breach exposure —** Evaluate cloud tenant isolation, identity and logging controls, and investigate whether similar military or contractor workloads show signs of compromise.
- **Monitor cryptocurrency theft follow-on activity —** Track movement of the additional $35.5 million in ETH, review exchange withdrawal controls, and prepare customer notification and freezing procedures if linked wallets are detected.

**Reference:** [美國CISA警告GeoServer與Drupal漏洞遭到積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5Ka3ZQbnNaV0RQS1lZd1NHNWNGSEJQVnZWTGhPa1lsSVlrZFB4MW5mMXpEUjhBeFkzdlA5MEh0XzVlRGxJSnZyN2lURVlKZw?oc=5>)

---

## Active Threats This Week

📌 **US officials confirm Air Force Cloud One platform breached, potentially exposing military tactics, personnel, and logistics data**

iThome reports that US officials confirmed a breach of the Air Force Cloud One cloud platform, potentially compromising military tactics, personnel, and logistics data.

**Reference:** [美國官員證實空軍雲端平臺Cloud One遭駭，可能危及軍事戰術、人員與後勤資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8xc0RXODgtdHhhS0NJanExYW84R1hNVzdjbUlaNVVNVHVRZHFBNkM1dDNscHFKZ3I3UVZJdDlNU1d5N2JkdE82RzBfVmtWQQ?oc=5>) 

---

📌 **Binance hackers moved another $35.5 million in ETH**

Xakep reports that hackers linked to the Binance compromise transferred an additional $35.5 million in ETH.

**Reference:** [Взломавшие Binance хакеры перевели еще $35,5 млн в ETH](<https://xakep.ru/2026/11/30/binance-hacker-eth>) 

---

📌 **Linux kernel NFS server vulnerability NFS2Root allows unauthenticated remote root access**

iThome reports a 12-year-old vulnerability in the Linux kernel NFS server, known as NFS2Root, allows unauthenticated remote attackers to obtain root privileges.

**Reference:** [Linux核心NFS伺服器爆出12年漏洞NFS2Root，未經驗證可遠端取得Root權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1Ja19GMmk0SGxQaWtXVVhDa1lJV2FyUDlUdHhCOWppRjNXWnIxSXhzbkFmNUNpbjBKcG03MzdUdTZyZlFuV3gzaXZSN1ZrQQ?oc=5>) 

---

📌 **Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials**

The Hacker News reports a critical RabbitMQ management plugin OAuth2 flaw lets anyone reaching the management port mint privileged tokens without credentials when both management and OAuth2 plugins are enabled with a client secret configured. Fixed releases 4.4.1 and 4.3.8 shipped November 16; the flaw is tracked as GHSA-cfvg-5q96-8mhm with a CVE pending, rated Critical at 9.1 CVSS. A researcher demonstrated token minting, administrator rights confirmation, persistent administrator account creation, and AMQP login on RabbitMQ 4.4.0. Interim mitigations include removing the management.oauth\_client\_secret setting or placing authentication in front of the management port, though removing the secret can break identity provider flows. Patching does not remove administrator accounts already created through the flaw. No attacks have been reported so far.

**Reference:** [Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials](<https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html>) 

---

📌 **Over 2,300 log collectors lack authentication, attackers could forge logs to mislead AI security investigations**

iThome reports Brava Security found more than 2,300 log collectors across at least 1,197 organizations allow unauthenticated write access. Researchers demonstrated that adding 10 forged Windows event records caused three open-source AI security operations tools to miss suspicious login activity entirely.

**Reference:** [逾2,300個日誌收集器缺乏身分驗證，攻擊者恐藉偽造日誌誤導AI資安調查 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBHWG1icTBhdWd0eDlQcjU4WWl0MTdrUTkxenY2Sy1jN1pZbWpEVmhHZkFCQ2k1akRiVzQyWS11RHJybTF5QnJGOW40ZFd1QQ?oc=5>) 

---

📌 **Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic**

A critical vulnerability in the Erlang/Open Telecom Platform (OTP) TLS client implementation, tracked as CVE-2026-124286 with a CVSS score of 9.1, allows attackers to bypass authentication during TLS 1.2 handshakes. If an attacker occupies an adversary-in-the-middle position, they can impersonate a legitimate HTTPS/TLS server by sending an unsigned ServerKeyExchange message, leading the client to incorrectly accept the connection as authenticated. This flaw impacts Erlang applications acting as TLS clients and could allow for the interception and modification of encrypted traffic. To mitigate the risk, maintainers recommend upgrading to patched versions (OTP 29.0.3, 28.5.0.9, or 27.3.4.14) or restricting clients to TLS 1.3, which is not affected by this vulnerability.

**Reference:** [Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic](<https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html>) 

---

📌 **Android Malware Targets 182 Banks and Uses AI to Find Victims With the Most Money**

Researchers have identified a commercial Android malware toolkit known as Godfather Tech, which is designed for remote device takeover and financial fraud. The malware features capabilities to impersonate 182 banks across 56 countries and 38 cryptocurrency or payment platforms. Notably, the toolkit utilizes an artificial intelligence-assisted profiling feature that sends victim SMS messages to a large language model (LLM) to estimate their financial status and prioritize high-wealth targets. Additional malicious functions include live screen streaming, credential theft via fake overlays, interception of two-factor authentication (2FA) codes, and the use of optical character recognition (OCR) to scan for sensitive documents and bank cards.

**Reference:** [Android Malware Targets 182 Banks and Uses AI to Find Victims With the Most Money](<https://thehackernews.com/2026/11/android-malware-targets-182-banks-and.html>) 

---

📌 **SAP GitHub Repository Reportedly Breached, Attackers Suspected of Using AI Tools**

Reports indicate that an SAP GitHub repository may have been compromised, with suspicions that attackers utilized AI tools to facilitate the breach.

**Reference:** [SAP驚傳GitHub儲存庫被入侵，攻擊者疑借助AI工具得逞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9Vd1doMzZ6MjZwWDIyVXlxR0c4OExlUlM0dHBKRFZJVkpaZlBZTlh4Y2RvQ0RKMmxqci1td2k1RV90ak1yakpabmUzZXV6UQ?oc=5>) 

---

📌 **Mandiant Warns of Exploited ASP.NET Anti-CSRF Library Vulnerability Allowing Unauthenticated RCE**

Mandiant has reported that a critical vulnerability in an ASP.NET anti-CSRF library is being exploited, potentially allowing attackers to achieve unauthenticated remote code execution.

**Reference:** [Mandiant示警ASP.NET防CSRF函式庫重大漏洞遭利用，駭客可未經驗證遠端執行程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBiTVV6TWZXMXFUUkM5b20zYXh6bGNsa3ZhWklBZlAtWFVRYUNVVVdvZFVCY3JDWS1DNDZjVW5hNkFYQlgzVWZ4UGZEeUtGQQ?oc=5>) 

---

📌 **Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry**

A critical flaw in the RubyGems.org registry, tracked as GHSA-7h7w-m82c-x2xg (CVSS 9.0), allowed accounts with push-capable API keys to inject attacker-controlled regular expressions into gem metadata via YAML tags. In testing, maintainers chained this with a memory corruption bug in Ruby's regexp compiler to achieve remote code execution. While production telemetry from October 5 to November 4 showed no direct evidence of exploitation, the registry noted that limited log retention prevents ruling out earlier attempts. The registry has implemented fixes, including schema validation that rejects regexp-tagged fields and a restricted YAML loader. Gem users are not required to take action, but operators of self-hosted RubyGems.org software should update to the latest commit containing the fix.

**Reference:** [Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry](<https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html>) 

---

📌 **North Korean Hackers Compromised Over 7,600 GitHub Repositories**

Reports indicate that North Korean hackers have successfully compromised more than 7,600 repositories on GitHub.

**Reference:** [Северокорейские хакеры заразили более 7600 репозиториев на GitHub](<https://xakep.ru/2026/11/30/polinrider>) 

---

📌 **Open-source e-government platform DIGIT used in 10 countries exposes major vulnerability - iThome**

iThome reports a major vulnerability in the open-source e-government platform DIGIT, which is adopted across ten countries.

**Reference:** [10國採用的開源電子政務平臺DIGIT爆重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1haUxCMGJWQUVHdEpqTXZoWW9XcFZzM09FYXVxRFNsLVRQZzFnYWFRaFlFTzJMN0RjZ0Z3dGEtWFkyeXpXMU1KX3ZMbmZvQQ?oc=5>) 

---

📌 **Google Calendar invites hide phishing attacks; multi-factor authentication still cannot prevent account hijacking**

TWCERT/CC reports Material Security's Operation CloudFire investigation, which found attackers using Google Calendar invites since mid-August 2026 to steal MFA-completed Google sessions through live reverse proxies. Material Security blocked 68,676 malicious messages in one month and took down 897 related domains, figures covering only consenting customers rather than actual victim counts. Activity has eased but the threat has not been confirmed fully ended. Invites used voicemail, tender documents, court notices, or overdue payment lures, sometimes from previously contacted accounts. Links routed through Google redirect services, Google Drive sharing URLs, or Intuit notification links, potentially bypassing systems checking only first-domain reputation. After Cloudflare Turnstile verification, JavaScript built login pages in browser memory to reduce static scanning detection. Material Security named the toolkit Nyasher, using hidden-field credential harvesting and reverse-proxy session interception forwarding SMS codes, authenticator codes, and mobile approval prompts to steal web session cookies under MITRE ATT&amp;CK T1539, potentially accessing Gmail, Drive, or OAuth third-party application data. The campaign analyzed 2,112 malicious URLs and 8,570 compromised sender addresses across 6,354 root domains; some malicious pages received Cloudflare phishing warnings after reporting. Lure shifted to Google Drive sharing invitations before declining. Researchers found an unlaunched Microsoft 365 attack branch, but no evidence confirms attacks against that service. Public data does not disclose actual compromised account counts, data exfiltration scope, or attacker identity as of November 6, 2026. TWCERT/CC recommends auditing Calendar invites and redirect links, deploying phishing-resistant MFA such as FIDO2 security keys or passkeys for admins and high-risk accounts, monitoring login anomalies and OAuth authorization changes, revoking suspicious sessions and access, and comparing IOC domains including biddingselection\[.\]com, gcheckonline\[.\]live, voicenotemail\[.\]sbs, hostvipxfl\[.\]com, world-invitedocument\[.\]com, kinihunmeta\[.\]help, sommiedo\[.\]site, zyellop\[.\]online, and burswel\[.\]sbs.

**Reference:** [Google行事曆邀請暗藏釣魚攻擊，多因子驗證仍難防帳號劫持](<https://www.twcert.org.tw/tw/cp-104-11504-5a391-1.html>) 

---

📌 **MITRE assesses PQC maturity of eight enterprise IT technology categories; only two formally integrate post-quantum digital signatures - iThome**

iThome reports MITRE assessed post-quantum cryptography maturity across eight enterprise IT technology categories, finding only two have formally integrated post-quantum digital signatures.

**Reference:** [MITRE評估8類企業IT技術的PQC成熟度，僅2類已正式整合抗量子數位簽章 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45UGJTLXBEZW9TX0pjZnlWTk40NEJvX2k3VGpoSnRLbnN3MkxCQUZYR1FCQnBVODJvTUVTcGt3c3ZHdEpPbm5fc3VxcjFJQQ?oc=5>) 

---

📌 **Microsoft to remove WSUS server role, VBScript, and WMIC from Windows Server 2028**

iThome reports that Microsoft plans to remove the Windows Server Update Services server role, VBScript, and WMIC from Windows Server 2028.

**Reference:** [微軟將移除Windows Server 2028的WSUS伺服器角色、VBScript與WMIC - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5aV2wxN2lXOUpUOC1CaF81cUp6Q1JPWGNUTjdIQ3l6ZE8wZldHTXgyOFRZbk5oQkk1UElMa2hLZHFEa0NfbVQ4eFdmQ3pPQQ?oc=5>) 

---

📌 **Wang Pin outsourced reservation system accessed abnormally, 11 customers' historical reservation records affected**

iThome reports that Wang Pin's outsourced reservation system experienced abnormal access affecting 11 customers' historical reservation records.

**Reference:** [王品委外訂位系統遭異常存取，11名顧客歷史訂位記錄受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1TM1o0d2JES2E0bzRqNXJJbEh0cW8tRGtuWWkxQ3NBSTR5cEJsbC05LXY4Nl9CNjF0SGNLejdMckZVZ2t0NGJIY1ZYWUtpQQ?oc=5>) 

---

📌 **Security Daily Report November 30: New Balance third-party service provider breached, 3.74 million membership records potentially affected**

iThome reports that a New Balance third-party service provider was breached, potentially affecting 3.74 million membership personal data records.

**Reference:** [【資安日報】11月30日，New Balance第三方服務廠商遭入侵，374萬筆會員個資恐受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LUS1sSVpsb2pKdzdTUkhodjFCclhSQTZNdkozUnZaa2E3X3dWalF3TkUtVV83RWY4dnpRQlo0QUphdVF5cFB2a3B0QWRpdw?oc=5>) 

---

📌 **PyPI adds four new package source anomaly warnings to help identify Python supply chain attack indicators**

iThome reports PyPI has added four new package source anomaly warnings to help detect signs of Python supply chain attacks.

**Reference:** [PyPI新增4種套件來源異常警告，協助辨識Python供應鏈攻擊跡象 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5sWTJvNmY5UXBQRkd3R3BCaFhpdUNKeGtSYlQ0X1A4eTRJOEVNRWY5QkpVQlVuSEpRUWRJNXYwSmdZdDN1WnlqSnhXdi11UQ?oc=5>) 

---

📌 **JVN: Updates for Siemens products (November 2026)**

JVN reports updates for Siemens products dated November 2026.

**Reference:** [JVN: Siemens製品に対するアップデート（2026年11月）](<https://jvn.jp/vu/JVNVU98354779>) 

---

📌 **Anshin member information accessed without authorization, credit card and ID numbers confirmed unaffected**

iThome reports unauthorized access to Anshin member data, while confirming credit card and national ID numbers were not affected.

**Reference:** [安心會員資料遭未經授權存取，確認信用卡及身分證字號未受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBUMFpFbHoxMzJlTVJCdjJXSG85YlBaTWJLa0RZd25CWHBJbEdUNzMyejZGYno5UmlQelJONFFOMlFRdm4talk0VEtiNTFSZw?oc=5>) 

---

📌 **Forged Logs - iThome**

iThome reports on forged logs.

**Reference:** [偽造日誌 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE0xUUxhRGtkbTFCMUpGVnVzTEF2STV2emFWVUlFbEYycHRLU3NZamFoRnNfX3h3Mzc5bXVxZ054cFE4SHVPRHZQZ1JTNjcwLThJOEszdk93TzRDVVU4TGxSb19nb19NcEVPaVItaWdvRmtNdWtoS2c?oc=5>) 

---

📌 **Abnormal Transfers and Suspected Personal Data Exposure: What Enterprise IT Can Check First - iThome**

iThome reports that enterprise IT teams should investigate abnormal transfers and suspected personal data exposure.

**Reference:** [異常轉帳與疑似個資外洩，企業 IT 可以先查什麼？ - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9IWEcyRTJBTURSWVl4N0JLQ0FlS0Z6dVZyMXZjZjVEYVItV3Jlc2xlMzA2YzlUSklpNTE3cXRzM2RTbkhEQXgtZ0Qwcw?oc=5>) 

---

📌 **Linux Cryptocurrency Malware SANSAR Disguises GPU Usage as 0% to Hide Mining Activity - iThome**

iThome reports that the Linux cryptocurrency miner SANSAR disguises GPU usage as 0% to conceal mining activity.

**Reference:** [Linux挖礦惡意軟體SANSAR可將GPU使用率偽裝為0%，藉此隱藏挖礦活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5XUk4yZ1ZQWDdXQTZHN1UxMFFFUElTc1BDdEctVDNUV1prVDdxcFp6bHhSWDI2V2JCYkRveVFHT2FqeUw0SzB0bmd2YUdsQQ?oc=5>) 

---

📌 **Log Collector**

iThome reports on a log collector service.

**Reference:** [日誌收集器 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxPSWFZODlBbEozYjRoeTdVQi0yQ3dBNThZb2ZzYjFtTTU0bnJUMlhadlBZQUhPOVFJMnd3bWZLekpjTURXdmVWMEF6UXZLOERjcGk1TVY3S3NadnpsVGFhUk1zS1dUaEtXRWRGRHo1UDVEQzNjbFpOdnRvTnNLejBoem13?oc=5>) 

---

📌 **Anthropic engineer sparks massive AI cybersecurity panic with vague post about cryptography**

The New York Post reports that a vague social media post regarding cryptography by an Anthropic engineer has caused significant concern within the AI cybersecurity community.

**Reference:** [Anthropic engineer sparks massive AI cybersecurity panic with vague post about cryptography - New York Post](<https://news.google.com/rss/articles/CBMitwFBVV95cUxPVG9RQnlnaGMxS1NBM01RWU1DNmxURGhJdkFWQUNNQ1NXWTVvV1NWc21xZHFDRF90MU5ILUFFeGxnLU5jOUU0aEtxM1ZkQUZzd3NsQWd1YWVFcXFQNkZISldCeFlnRXpicDU0YTZycDdLMGFYUWhwMHZiMU5aRWVvTGhFdXhJb192VlRkYlpqRXdwTUVGSmRuMTc0Slh4M1lmazhJM2FIN1B4Y1lUd3RtdFZ3c0dPRUk?oc=5>) 

---

📌 **Post-Quantum Digital Signatures**

iThome reports on post-quantum digital signatures.

**Reference:** [抗量子數位簽章 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxOXzMxTFA2aVJyZlNMeDEtTGoyV2EtOVRVVXZ3V1hpaWJHNjI4WjhxamVMR2JSNS1nMWZtNDBjcWFyNkJyVloyYVdyMEx2OWYtd09pZ09RMm5iaFIwXzNZNktiWEVEMDRHdVc4TFFMVGxsQ2FTWUI5c1pWU0MyMmdLdkd4UUcxQnR4NXpCQ2NDS2w0aXJhWlBDNmxn?oc=5>) 

---

📌 **Brava Security - iThome**

Brava Security was covered by iThome in an RSS headline.

**Reference:** [Brava Security - iThome](<https://news.google.com/rss/articles/CBMiWEFVX3lxTFBhMlBrbWd5Qkk2YVJ1SGtVT0kyQmVtWkZmbHZZSzYxV2F0eWNMXzhiNmNlQnRuRVdWRmR3WjV1RG9xc1BvblFQUkxNMnF0TVAxX1VnZDNTTTI?oc=5>) 

---

📌 **FinTech RegTech 2026 Summit Puhong Information Chairman Lin Chuan-guo: RegTech Is Foundational Engineering for Financial Institutions Entering the Quantum Era - iThome**

iThome reported that Puhong Information Chairman Lin Chuan-guo described RegTech as foundational engineering for financial institutions entering the quantum era at the Financial Regulatory Technology 2026 Summit.

**Reference:** [金融監理科技2026 高峰論壇普鴻資訊董事長林群國：監理科技是金融機構跨入量子時代的基礎工程 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE4zbVc4Ty03MDFrOHE2N3NuT2RzbmNISF83NXA1YVJFYnV3VVFBYUFzLTJ3SWpjcVc1SnVUNW8yTWJwY1pNX1hCMklWUQ?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261130-1-1796055708926 -->
