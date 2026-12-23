---
title: "CISO Daily Digest: JPCERT Weekly Report covers multiple vulnerabilities including actively exploited SonicWall, ServiceNow, Barracuda, Drupal, Oracle, Vite, Cisco and AI-agent .NET attacks (20261223)"
description: "JPCERT's weekly vulnerability roundup confirms active exploitation across several enterprise products, while Microsoft details how Ivanti breach actors maintained Microsoft tenant access through self-created app secrets and certificates even after credential rotation, and Bitdefender headlines a $6.3 billion Binance heist originating from a fake job interview."
pubDate: 2026-12-23
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## JPCERT Weekly Report covers multiple vulnerabilities including actively exploited SonicWall, ServiceNow, Barracuda, Drupal, Oracle, Vite, Cisco and AI-agent .NET attacks

JPCERT/CC's December 23 weekly report lists 23 security items for December 13-19, covering Google Chrome, SonicWall, ServiceNow AI Platform, WordPress Meta Box plugins, Yamaha wireless access points, GroupSession, Hinemos, Barracuda Email Security Gateway, Drupal, NEC tablets, Apache Tomcat, Firefox, Oracle products, GitLab, Apple products, Cybozu Remote Service, EC-CUBE payment modules, Vite, JPRS certificate reissuance, Node.js V8 JSON.parse memory corruption, PHP, Cisco ASA/FTD heap buffer overflow, and an AI-agent .NET Framework exploitation case. Several items confirm active exploitation: possible SMA 1000 series exploitation (CVE-2026-152654), limited confirmed exploitation of ServiceNow CVE-2026-138442, observed exploitation attempts against Meta Box AIO, confirmed attacks on Barracuda Email Security Gateway and Drupal core, unauthenticated remote OS command execution via Oracle XML DB XDB (CVE-2026-127507), confirmed Vite exploitation (CVE-2026-140097), and confirmed attacks against Cisco ASA and FTD (CVE-2026-131524). JPCERT also published an AI-agent case study showing intrusion through CVE-2026-142748 leading to rapid information theft from a domestic organization, while JPRS completed revocation of server certificates issued before November 5 due to serial number non-compliance and urges affected environments to replace and verify certificates.

### 📌CISO Impact

- **Prioritize patching for actively exploited enterprise products —** CISOs should treat SonicWall SMA, ServiceNow AI Platform, Barracuda Email Security Gateway, Drupal, Oracle XML DB, Vite and Cisco ASA/FTD as urgent patch targets because JPCERT confirms or reports exploitation attempts, and validate patch status rather than assuming exposure equals compromise.
- **Extend Ivanti incident response beyond credential rotation —** Security teams must audit Microsoft Entra applications and service principals for unauthorized secrets and certificates added since December 17, preserve expiring Entra ID, Graph and mailbox audit logs, and rotate any secrets found in searched mailboxes because replacement of stolen Ivanti credentials alone does not remove attacker-added access.
- **Strengthen identity and mailbox monitoring against AI-assisted attacks —** CISOs should monitor for automated or agentic offensive tooling behavior, unusual application credential additions, and mailbox searches for password, secret, VPN and API key terms, while recognizing that AI-agent exploitation can compress intrusion and data theft timelines.

**Reference:** [Weekly Report: Google Chromeに複数の脆弱性](<https://www.jpcert.or.jp/wr/2026/wr261223.html>)

---

## Active Threats This Week

📌 **Hackers behind Ivanti breach signed into Microsoft tenants using app secrets they created**

Attackers who stole Ivanti cloud service desk credentials added their own client secrets and certificates to other Microsoft applications and service principals in affected tenants between December 18 and 21, Microsoft said, meaning credential rotation alone may not remove attacker access; Microsoft matched sign-in key IDs to newly added secrets, most attempts failed but additions succeeded in multiple tenants, and in some environments Storm-3429 retrieved storage account keys and AKS administrator credentials, though no subsequent use of those keys was reported; attackers searched mailboxes via Microsoft Graph for credential-related terms and retrieved full message bodies, so rotating app credentials does not protect already-read secrets; Nomios observed shared mailbox searches and read-only requests but no unauthorized additions, while Obsidian recorded four successful sign-ins across three organizations in about a minute before all compromised applications were disabled; Microsoft advises preserving Entra ID sign-in, audit, Graph and mailbox logs from December 17, reviewing applications for unauthorized secrets and certificates, replacing supplied credentials and rotating any mailbox-stored secrets, noting free-tier logs expire after seven days.

**Reference:** [Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created](<https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html>) 

---

📌 **The job interview that led to Binance's $6.3 billion crypto heist**

Bitdefender reports that a fake job interview led to Binance's $6.3 billion cryptocurrency heist, attributed to headline coverage only with no additional technical details provided in the source excerpt.

**Reference:** [The job interview that led to Binance’s $6.3 billion crypto heist](<https://www.bitdefender.com/en-us/blog/hotforsecurity/job-interview-binances-6-3-billion-crypto-heist>) 

---

📌 **Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins**

The attacker who broke into Scylla Cloud returned on Saturday using stolen credentials that ScyllaDB had already deleted from its Jenkins build server, according to incident response firm NebuSec. The services that issued those credentials still accepted them. The initial intrusion last week occurred through an internet-facing internal tool with a server-side request forgery flaw, allowing the attacker to obtain a Jenkins administrator token and decrypt credentials stored on the build server. The attacker read data in database clusters belonging to 11 customers. ScyllaDB declared the incident on Friday after unexpected security group entries appeared in a customer cloud account, then rotated credentials, blocked attacker addresses, took its control plane offline to rotate secrets, and removed the attacker's firewall rules within 21 minutes of starting containment. On Saturday at 03:39 UTC, responders assessed that containment measures had blocked further unauthorized access through known entry points, though host-level analysis was still running. The last confirmed access in reviewed records occurred at 18:52 UTC that evening, more than 15 hours later. Neither company reported customer data access during the return. During the first wave, the attacker added firewall rules to access clusters, read data on some, and network measurements showed data leaving a small number. The credentials read included database passwords, cloud role credentials, production configuration, and a login provider key. The attacker also opened sessions in customer AWS accounts through cross-account roles and tampered with test branches in company code repositories, but branch protections were bypassed and the malicious pull request was stopped or reverted before release. ScyllaDB scanned its published release files and found none changed during the incident window. The company reported the incident to the FBI and the Israeli National Cyber Directorate.

**Reference:** [Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins](<https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html>) 

---

📌 **Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials**

Researchers disclosed a software supply chain attack targeting PyMilvus, the official Python SDK for Zilliz's open-source Milvus vector database. Version 3.0.6 of the PyPI package shipped with a credential stealer through the project's own release pipeline and was live on the package repository for about 30 minutes on December 22, 2026, before removal. The latest safe version is 3.0.5. The attack was traced to a single GitHub commit made by sre-ci-robot, the project's GitHub automation account, abusing the existing release workflow to publish the malicious package through PyPI's Trusted Publishing mechanism. The commit added over 160 lines to pymilvus/\_\_init\_\_.py under the guise of a module initialization update. The credential stealer executes automatically upon import and targets cloud credentials, source control tokens, environment variables, and authentication material for AI developer tools including Claude Code, Gemini CLI, OpenCode, and OpenClaw. It was designed to send captured data over an unencrypted HTTP connection to 131.162.125\[.\]176:8080, but an implementation error prevented exfiltration. SafeDep stated the published version should not leak any data. Organizations using PyMilvus are advised to check dependency manifests and installed package inventories for affected versions, remove the compromised release, pin to version 3.0.5, rebuild impacted environments using clean package caches, remove malicious artifacts, revoke and rotate potentially exposed credentials, and review logs for suspicious activity.

**Reference:** [Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials](<https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html>) 

---

📌 **Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes**

The World Wide Web Consortium reset every account password after an attacker broke into its network through its public HTML validator and copied its store of hashed account passwords. The attacker got in late last week and moved through internal systems for 32 hours before being cut off. The attacker also read or copied several staff and board mailboxes, and member records, internal documents, and source code were within reach. The flaw is in the Nu HTML Checker, the open-source software behind the validator, whose maintainers released a fix today and told anyone running the checker as a web service to upgrade and check their own servers for signs of attack. The flaw lets anyone who can send requests to a checker running as a web service run commands on the server with no login or user interaction needed. Maintainers rate it critical with a CVSS score of 9.8. It is tracked as GHSA-h42g-x9f9-rgvr and has no CVE identifier. The fix is in version 26.12.22. Running commands requires a Saxon build that allows Java extension calls: Saxon 9.1 bundled in vnu.jar, vnu.war, the npm package, and the Docker image does, as do Saxon-PE and Saxon-EE editions. The Maven artifact comes with Saxon-HE, which refuses those calls, so an attacker there can read files but not run commands. The attacker used the flaw to run commands on the validator's servers, then moved deeper with SSH keys and system passwords found along the way, including credentials the configuration and backup systems rely on. That gave read access to many servers, its configuration management system, and source code repositories. An alert about an access token the organization had not created led to discovery the next day, and the attacker's access was cut off that same day. The copied directory stores account credentials, and the organization has not said how many password hashes it held. Passwords are not stored in plain text, but hashes can be attacked offline. The attacker searched stolen mail for payment, banking, and cryptocurrency terms, which the organization takes as a sign of financial motive. The organization has found no evidence to date that this information has been misused. Everything the attacker could read is treated as exposed: internal databases holding member and participant records, internal documents and support tickets, source code, configuration, and credentials servers use to communicate securely. The organization verified its specifications and published documents were unchanged and found no evidence the attacker sent email from its systems. Every account holder needs a new password through the account recovery page and should change it on any other service where it was reused. Users should confirm urgent payment or new bank detail requests through a trusted channel and watch for phishing quoting real conversations; the organization never asks for a password by email. The attack spread because a single compromised public service could reach too much of the internal network, and because some long-standing credentials gave broad access. Every credential its systems use is being replaced, from database passwords to TLS certificates, and affected servers have been cleaned or rebuilt. The organization plans to isolate services that process content from the internet, harden backup and configuration systems, move secrets into a dedicated secrets manager, and add alerting that catches unusual activity within minutes. The validator and five other checking services remain offline.

**Reference:** [Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes](<https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html>) 

---

📌 **Deloitte U.S. Employee Payroll Records Breached, Personal and Compensation Information of Nearly 390,000 People Leaked**

iThome reports that Deloitte's U.S. employee payroll records were breached, exposing personal and compensation information for nearly 390,000 individuals.

**Reference:** [Deloitte美國員工薪資紀錄遭駭，近39萬人個資與薪酬資訊外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1LaW9UR25SOUtmcDdVWUZWMG1maVFLQlhrWDBKbmt1aUVJVmk3elRfV1U5M0txOHFlV0piUTRoSVRrNm5sQW5FV054TTNmdw?oc=5>) 

---

📌 **Zero-Click RCE Chain Opens Devices to Takeover via Google Messages**

Dark Reading reports that a zero-click remote code execution chain targeting Google Messages can open devices to takeover.

**Reference:** [Zero-Click RCE Chain Opens Devices to Takeover via Google Messages](<https://www.darkreading.com/mobile-security/zero-click-rce-chain-devices-takeover-google-messages>) 

---

📌 **W3C Website Hacked for 32 Hours, Account Password Hashes, Internal Emails, and Source Code Leaked**

iThome reports that the W3C website was compromised for 32 hours, resulting in the leak of account password hashes, internal emails, and source code.

**Reference:** [W3C網站遭駭客入侵達32小時，帳號密碼雜湊值、內部郵件及原始碼外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBTbmVfNHhXTmNDcUpjQ01xdUJBM0FBUW5HUml6SV9ON3YxSDJveDBETkNTVDQ5ZFVObXVTUHFoQ1daSDlqcTRUX0lpeF9pQQ?oc=5>) 

---

📌 **Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets**

Nine news sites across the U.A.E., Turkey, Argentina, Venezuela, Nigeria, and Georgia served Coruna and DarkSword iOS exploit chains, with Khaleej Times carrying hidden iframes to an iOS exploit kit router from November 28 to December 10, 2026. iVerify reported at least 19 news outlets across nine countries were affected when including sites hit by the November Optimizely supply-chain attack. Attackers injected tampered JavaScript through a CDN, serving a nine-language "open in Safari" dialog to iPhone users on Chrome, then routing vulnerable devices running iOS 18.7.2 or earlier to DarkSword while iOS 26 and later received nothing. The final JavaScript stealer targets iCloud Keychain, messages, mail, notes, contacts, call history, location, Safari data, Wi-Fi passwords, iCloud Drive files, hidden photos, and cryptocurrency wallets including OKX, Bitget, Solflare, Cake, Stack, and Bitbill. iVerify attributed the activity with moderate confidence to a financially motivated, primarily Chinese-speaking ecosystem sharing one kit, noting the loader is widespread across Chinese-language scam sites. Kaspersky disclosed a separate early December campaign using Coruna and DarkSword to target cryptocurrency wallets and hijack Instagram and Telegram accounts, with malicious web content capable of triggering infection on load without user interaction. DarkSword on iOS 18 escalates through the GPU process and media playback daemon to kernel access and SpringBoard, then performs assisted key recovery and exfiltration before deleting crash evidence. Some malware builds are unfinished with broken initialization routines, indicating active modification and deployment of partially completed code. VirusTotal data shows the kits reach victims via compromised WordPress sites, gambling mirrors across 320-plus hosts, "Verify" pages, and router sites, with fake CDNs also serving Windows loaders. As many as 1,167 websites loaded the delivery service in the 90 days leading up to December 20, 2026, alongside 25 ordinary organizations and customer-run bait sites.

**Reference:** [Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets](<https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html>) 

---

📌 **New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA**

ZeroBEC disclosed the Demon Cookies adversary-in-the-middle phishing kit after identifying a December 11, 2026 campaign disguised as an Adobe Sign request with a funding agreement PDF and a payment-reminder calendar invitation. Both links led to noacss\[.\]pk, where a fake Adobe sign-in page collected an email and displayed a locally generated nine-digit verification code rather than one issued by Microsoft. After the fake document challenge, victims were redirected to a Microsoft 365 lookalike login page at 98oiukjq.f1maimigp\[.\]com, with av.f1maimigp\[.\]com as a fallback, to facilitate account takeover. ZeroBEC found source-code overlap with DEBULL JavaScript and two nearly consecutive Microsoft 365 sign-ins for the same compromised account, the second from a France-based IP address (94.154.32\[.\]198) that also hosts Demon Cookies v3.5.9's admin panel on port 8443. Six additional panels were identified in Turkey, Germany, the Netherlands, Romania, Spain, and Singapore; the Flask and Werkzeug panel included a six-digit operator authenticator prompt and a design brief suggesting AI-assisted development. The disclosure coincides with ZeroBEC's NovaTokens PhaaS platform, which uses AI-related lures for free Anthropic Claude tokens and offers Microsoft OAuth device-code phishing or AiTM-style Google Workspace sign-in, with observed Microsoft Graph and Exchange reconnaissance and device registration after one successful sign-in. Separately, urlscan reported a cloaked phishing kit targeting about 40 U.K. and U.S. banks that serves content only after operator approval, hiding behind proof-of-work checks and decoy pages such as a CS:GO fan page or parked-domain notice. Approved visitors were asked for username and password, mobile number, OTP, SSN, card details, and ATM PIN, then shown a confirmation reference also sent to the panel. Infrastructure at sip.refund\[.\]ac staged a Telegram Mini App browser-based softphone and JuggedSMS, while a linked Telegram bot sells $350 access keys for automated fraud-alert call campaigns with live transfers, indicating likely use during live vishing calls.

**Reference:** [New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA](<https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html>) 

---

📌 **IKEA customer data exposed across multiple European countries and Singapore after third-party IT service provider breach**

iThome reported that IKEA customer data in multiple European countries and Singapore was exposed following a breach of a third-party IT service provider, affecting up to millions of customers.

**Reference:** [IKEA因第三方IT服務供應商被駭，歐洲多國及新加坡等地上百萬名客戶資料外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1vM2ZqLUJmbElreDltXzhpaDBzYmdBTXd4TEdMQ0toWkFnU0dnU2xOeFY3U2RPei1VbjBPODhQdXdoOHNIdFhYTjY2cVotQQ?oc=5>) 

---

📌 **UK tax authority awaited data centre move, left WebLogic vulnerability unpatched; 8.5 million contact records stolen**

iThome reports that a UK tax authority suffered theft of 8.5 million contact records after failing to patch a WebLogic vulnerability while waiting for a data centre migration.

**Reference:** [英國稅務機關等候資料中心搬遷未修補WebLogic漏洞，850萬筆聯絡紀錄遭竊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45N2cxbkpYM21iaHlBWExWSUxGbEFPdFM5a3lMTTlPQl9SN3JUTEN1OVhlMURDOG9ubGFWbEppUGNhRHhwRjViVlNscW55Zw?oc=5>) 

---

📌 **Redis confirms stolen credentials were used to gain unauthorized access after breach**

The Hacker News reports that credentials exposed in last week's breach of Redis's development systems were used to gain unauthorized access. Redis has restricted the access it found and continues to see attempts to use the exposed credentials, but has identified no additional affected customers. The breach began on December 13 when an attacker accessed a software test-results service using a compromised access key and read stored credentials. On December 14, the attacker used compromised GitHub tokens to plant malicious workflows in Redis repositories, exposing a limited number of credentials, and retrieved 8.4 MB of backup data from 26 entry-level customer databases bought through third-party services. Redis found no access to systems running customer databases, no production database was affected, and its software releases were not modified, replaced, or published. Affected database owners were contacted. Redis advises users installing Redis Open Source from packages.redis.io to remove the old signing key and configure the replacement before the next install or update, and recommends Redis Cloud accounts enable multi-factor authentication or single sign-on with a unique password.

**Reference:** [Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access After Breach](<https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html>) 

---

📌 **DNSSEC flaw let attackers trick major DNS resolvers into authenticating forged answers**

The Hacker News reports that a DNSSEC validation flaw allowed BIND, Knot Resolver, PowerDNS Recursor, and Unbound to return forged addresses for nonexistent names marked as authenticated. An attacker needed only a DNSSEC-signed domain they controlled to make a vulnerable resolver serve forged answers for nonexistent parent-zone names without intercepted traffic or stolen keys. All four projects shipped fixes on July 22. CVE-2026-11721 covers BIND versions 9.11.0 through 9.18.50, 9.20.0 through 9.20.24, 9.21.0 through 9.21.23, and Supported Preview Edition 9.20.26, 9.21.24 and 9.20.26-S1. CVE-2026-44690 covers Unbound 1.7.0 through 1.25.1 when aggressive-nsec is enabled, fixed in 1.25.2 with a vendor patch for 1.25.1. CVE-2026-52688 covers PowerDNS Recursor up to and including 5.2.11, 5.3.8 and 5.4.3, fixed in 5.2.12, 5.3.9 and 5.4.4. Knot Resolver has no CVE identifier; version 6.2.0 was vulnerable, with corrections in 5.7.7 and 6.4.1. ISC says it is not aware of any active exploits, and no attacks were reported. PowerDNS scored the flaw 7.5 out of 10 and lists risk of system compromise as none.

**Reference:** [DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers](<https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html>) 

---

📌 **PHP developers patch two critical RCE vulnerabilities in Apache mod\_php**

Xakep reports that PHP developers have fixed two critical remote code execution vulnerabilities in Apache mod\_php.

**Reference:** [Разработчики PHP исправили две критические RCE-уязвимости в Apache mod\_php](<https://xakep.ru/2026/12/22/php-patches>) 

---

📌 **Kaspersky says iPhone cryptocurrency wallet owners are attacked via iOS vulnerabilities**

Xakep reports Kaspersky's finding that iPhone cryptocurrency wallet owners are being targeted through iOS vulnerabilities.

**Reference:** [Kaspersky: владельцев криптокошельков на iPhone атакуют через уязвимости iOS](<https://xakep.ru/2026/12/22/kaspersky-ios-attacks>) 

---

📌 **Alleged ShinyHunters Members, BreachForums Founders Indicted**

Dark Reading reports that two French nationals will face trial for allegedly playing key roles in ShinyHunters' extortion schemes and running the BreachForums cybercrime marketplace.

**Reference:** [Alleged ShinyHunters Members, BreachForums Founders Indicted](<https://www.darkreading.com/cyberattacks-data-breaches/alleged-shinyhunters-hackers-breachforums-founders-indicted>) 

---

📌 **OWASP recommends immediately deprecating P-256 and updating TLS, JWT and Passkey security development guidance**

iThome reports that OWASP recommends immediately deprecating the P-256 elliptic curve and updating security development guidance for TLS, JWT and Passkey implementations.

**Reference:** [OWASP建議立即淘汰P-256，更新TLS、JWT及Passkey安全開發指引 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBtU0dvUlhYdHA0ZjltaC1CUHlVYktjdG1rZ3pkTjdvRDhQNGR5ZVBWQVc0NUlKVy13eWhieFIybVVVXzdqanFXc2tteTZlUQ?oc=5>) 

---

📌 **OpenWrt releases update patching web server component vulnerability present for 13 years**

iThome reports that OpenWrt has released an update addressing a major vulnerability in its web server component that existed for 13 years.

**Reference:** [OpenWrt發布更新，修補存在13年的網頁伺服器元件重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBoSS0ybS1QSnJSS0ZGX1lmbzNWTlJCcW1nRmpXX3RmQnZqYkNXNUJDa0ZVRTJFQVVWNlBvWW1VNjdmTzNfclByMVRGZV81QQ?oc=5>) 

---

📌 **Vulnerability in 1Password extension could lead to password vault data leakage**

Xakep reports that a vulnerability in the 1Password extension could potentially result in data leakage from the password vault.

**Reference:** [Уязвимость в расширении 1Password могла привести к утечке данных из хранилища паролей](<https://xakep.ru/2026/12/23/1password-side-channel>) 

---

📌 **548 Linux Kernel CVEs Land in One Day, Led by 14-Year-Old Local Kernel Memory Read Vulnerability**

The Linux kernel project announced 548 CVEs in one day following its stable-release CVE assignment process, with no reported exploitation for the highlighted flaws. A 14-year-old TUN driver vulnerability, CVE-2026-146388, lets an unprivileged local user read kernel memory if the system permits namespace and virtual network device creation; fixes reached stable branches including 7.4 and 7.3.10, though Debian security kernels for versions 12 and 13 remain exposed. An older TAP flaw, CVE-2026-146391, requires network administrator rights inside a namespace and is harder to exploit. CVE-2026-157425 affects the iSCSI target and lets any reachable client crash the kernel without credentials during login negotiation, while CVE-2026-157519 lets an unprivileged user infer kernel memory contents through perf event counts. Administrators should update to the latest stable kernel branch, restrict iSCSI portal access to authorized hosts until patched, and track distributor advisories for backported fixes and follow-up locking patches.

**Reference:** [548 Linux Kernel CVEs Land in One Day, Led by 14-Year-Old Local Kernel Memory Read Vulnerability](<https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html>) 

---

📌 **WhatsApp Begins Rolling Out Hybrid Post-Quantum Encryption for One-on-One Chats**

Meta has begun rolling out hybrid post-quantum protection for WhatsApp one-on-one chat encryption on mobile and web, pairing existing encryption with quantum-resistant methods to protect recorded conversations from future decryption. The rollout covers one-to-one messages first, with broader service and platform support expected in the first half of 2027, though Meta provided no user-facing setting, app version, or way to confirm coverage for a specific chat. The company cited AI-assisted cryptanalysis reducing estimated security margins of current encryption standards, while government agencies said the advances do not yet present an immediate and widespread threat. Meta selected ML-KEM for key establishment and ML-DSA for signatures, aligned with a company-wide end-of-2027 protection deadline similar to Microsoft's revised timeline.

**Reference:** [WhatsApp Begins Rolling Out Hybrid Post-Quantum Encryption for One-on-One Chats](<https://thehackernews.com/2026/12/whatsapp-begins-rolling-out-hybrid-post.html>) 

---

📌 **Apache Tomcat Patches 17 Vulnerabilities Including Critical Flaws Involving Cluster Communication and Denial of Service**

iThome reports that Apache Tomcat patched 17 vulnerabilities, including critical issues involving cluster communication and denial of service. No further details were provided in the headline-only source.

**Reference:** [Apache Tomcat修補17個漏洞，包含涉及叢集通訊及服務阻斷問題的重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1YR1EtZjVucTJLaFZzYzBWNVpKWV9WeVBoTkFKWGdqc0pEVGlpTmtGbk1FQndPcFE3elVtNWtfaW91Q0JyNHAxcUVYVmNoUQ?oc=5>) 

---

📌 **LastPass warns of LimoLane phishing attack targeting users**

LastPass has warned users about the LimoLane phishing campaign, in which attackers forge account security notifications to intercept passwords and two-factor authentication codes in real time.

**Reference:** [LastPass警告鎖定其用戶的網釣攻擊LimoLane，駭客偽造帳號安全通知，企圖即時攔截密碼與雙因素驗證碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE14NEhHSXNZekY2Wmk0Z1RjV05WV0xqOG8wM09LQlpNWmE1WUMwY1FWeW9uUTRDNW1sbmtjSjczWmdKaVBOZ0xZczZ6MkF3QQ?oc=5>) 

---

📌 **Why Helpdesk Verification Has to Work Both Ways**

The Hacker News reports that helpdesk impersonation is a growing social-engineering tactic in which attackers pose as IT support and trick employees into granting remote access or downloading malicious payloads. A September 2026 Microsoft Threat Intelligence campaign used Teams external collaboration to deliver a JavaScript-based backdoor, followed by movement toward domain controllers and certificate authorities. Google has tracked similar ShinyHunters-linked attacks using voice calls and fake sign-in pages to capture SSO credentials and MFA codes. Meta disclosed in June 2026 that attackers exploited a verification flaw in its AI assistant for Instagram to link a new email address and obtain password reset codes. The article urges mutual verification across phone, Teams, tickets and chatbots, using enrolled authenticators and binding high-risk actions such as password resets, MFA enrollment, remote sessions and privilege changes to verified identity on both sides.

**Reference:** [Why Helpdesk Verification Has to Work Both Ways](<https://thehackernews.com/2026/12/why-helpdesk-verification-has-to-work.html>) 

---

📌 **Poland's regulator urges banks to retain at least 10% of after-tax net profit for cybersecurity**

Poland's Financial Supervision Authority (KNF) has published 2027 dividend policy guidance recommending that banks retain at least 10% of their 2026 after-tax net profit as a cybersecurity funding reserve. The guidance applies to commercial banks, cooperative banks, insurers, reinsurers, investment fund managers, pension fund managers and securities brokers. KNF cited rapidly advancing AI models as increasing the scale, speed and sophistication of ICT risks, and urged institutions to tie dividend decisions to rising cybersecurity risk and retain sufficient funds for digital resilience. Cooperative banks face the same 10% recommendation, while other financial firms are expected to explain whether planned 2027 cybersecurity spending matches their risk exposure, without a fixed minimum ratio. KNF chairman Jacek Jastrzębski noted individual banks may already have sufficient resources or may need more due to technical debt. The policy does not specify how loss-making banks should build the reserve.

**Reference:** [為確保銀行有足夠資金因應資安風險，波蘭監理機關建議保留稅後淨利10%以上，作為資安支出準備 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBVTWMyeE9pV2NoY1Zxb1BGLWZ2VkxqVlNaU3ZtSEszVmpLYzVrOHdWRmZZN1pSYTJHd1lINTNNUVlpalhSeE50VUtOY1Ezdw?oc=5>) 

---

📌 **Wiper RandReaper disguises itself as CHKDSK work**

Xakep reports that wiper malware RandReaper masquerades as CHKDSK disk-checking activity.

**Reference:** [Вайпер RandReaper маскируется под работу CHKDSK](<https://xakep.ru/2026/12/22/randreaper>) 

---

📌 **Intel reveals product platform post-quantum cryptography roadmap, Xeon 6 already has post-quantum protection, targeting full integration by 2030**

iThome reports Intel’s PQC rollout covers product platforms, with Xeon 6 already implementing post-quantum protection and full integration planned by 2030.

**Reference:** [Intel揭露產品平臺PQC發展布局，Xeon 6已導入後量子防護、預定於2030年完成全面整合目標 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9uRWtldk00dWhHNlBwZkZ3OFlMc3RMeEVFRURNa3ZyX0VXR0QtdTNCVy1IYU1CNlMycXk0bXNqVDlfNWE0U2NSRC1kdXVtZw?oc=5>) 

---

📌 **Korea state-owned hydro-nuclear power company hit by cyberattack, personal data of about 17,000 employees leaked**

iThome reports a cyberattack against Korea’s state-owned hydro-nuclear power company exposed personal data of approximately 17,000 employees.

**Reference:** [韓國國營水力核能發電公司遭網路攻擊，約1.7萬名員工個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1mRlBHSDR5WnRib2pHOGRIWkc0UllzRXF5c280Z0g3N29HTFlWSG82Qm9MU0Q3V0dReUdlQnczRVk4T0RPUHRSSTkxVDJiZw?oc=5>) 

---

📌 **Green Industry - iThome**

iThome reports under the Green Industry headline. The RSS source provides a headline only, with no full article text available for summarization.

**Reference:** [綠領 - iThome](<https://news.google.com/rss/articles/CBMiXkFVX3lxTE9SV3BSZ21qQWFpYzhzWnJJcEJkT3pFOC00eV9IcWNJRUlYdEYwZUpfSXZmdzQzRVJ6SlNnOG02b3hXMUg5TUNfb1FEdm1mUXV1RmMydDhtSGsyUnZwRVE?oc=5>) 

---

📌 **Eurostar and Spanish National Railway Hit by Consecutive Cyberattacks, Passenger Personal Data May Be Exposed - iThome**

iThome reports that Eurostar and Spain’s national railway were hit by consecutive cyberattacks, with passenger personal data potentially exposed. The RSS source provides a headline only, with no full article text available to confirm the scope, affected systems, or number of records impacted.

**Reference:** [歐洲之星、西班牙國鐵接連遭駭，旅客個資恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5sb3VJS1Rfd0Z1NFd0bWdVQ2FlY0ZJTFpZaHZSUlNRVTJxRkpoYWI2cFpfYkpmVHpKWXJXcXB1WWsyOU1JVnIzbW5URkRvZw?oc=5>) 

---

📌 **Microsoft CEO Nadella Urges AI Security Defenses to Be Priced by Compute Cost to Reduce Enterprise Protection Spending - iThome**

iThome reports that Microsoft CEO Satya Nadella called for AI security defenses to be priced according to compute cost, aiming to lower enterprise protection expenditures. The RSS source provides a headline only, with no full article text available for additional details.

**Reference:** [微軟執行長Nadella籲AI資安防禦改按運算成本計價，降低企業防護支出 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0xNVNCeXotWkc5T2dnN0hESUhFblhtaFBWX1lWRHlEdHhWZnBuN0J5ZjhsZnpSYjhINXNoVkhjOWNqbEhiQTRobzRiS2Fsdw?oc=5>) 

---

📌 **DeepSeek tops AI attack-defense test attack ranking; OpenAI and Anthropic decline attacks but lead top three defenses - TechOrange**

TechOrange reports that DeepSeek ranked first for attacks in an AI attack-defense test, while OpenAI and Anthropic declined to conduct attacks but placed among the top three for defense.

**Reference:** [DeepSeek 奪 AI 攻防測試攻擊榜首！OpenAI、Anthropic 拒絕攻擊，卻包辦防禦前三 - TechOrange 科技報橘](<https://news.google.com/rss/articles/CBMid0FVX3lxTE5Ia3ZnUVd6MUp2Snh2bUF6ZVV0WUxySXpNa0l2bmFyaFFvRmdIWHQxcGJOVXhwbWh2TnZHUGd1ZHRaSHlhYk80ZFUwckN1WnNJRmxiZlNoT1diVzZ6c0dWRTZoQWFlc3U3M0UyZ0tpU3BWVFMtcWNn?oc=5>) 

---

📌 **South Korea to conduct cybersecurity inspections of semiconductor and national core technology industries amid AI cyberattack threats - iThome**

iThome reports that South Korea plans cybersecurity inspections targeting national core technology industries such as semiconductors in response to AI cyberattack threats, with major partner vendors included.

**Reference:** [因應AI網攻威脅，韓國政府將針對半導體等國家核心技術產業展開資安檢查，主要合作廠商也納入範圍 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wRk5waVpmb0hSUFQ5bmRRNVNBTnU1N01fVTVtb2hyNXFNakpCY2JqNDBTM3ctd1daSFJSZzdZaWNhNGg2Y2ZxdUpzcGx2Zw?oc=5>) 

---

📌 **Roskomnadzor proposes expanding list of audited resources - Xakep**

Xakep reports that Roskomnadzor has proposed expanding the list of resources subject to auditing.

**Reference:** [В Роскомнадзоре предлагают расширить список проверяемых ресурсов](<https://xakep.ru/2026/12/23/rkn-monitoring>) 

---

📌 **Is Grok Safe in 2026? Privacy, Kids, Agents and Deepfakes - Fello AI**

Fello AI headline coverage examines whether Grok is safe in 2026, focusing on privacy, child safety, AI agents, and deepfake risks.

**Reference:** [Is Grok Safe in 2026? Privacy, Kids, Agents and Deepfakes - Fello AI](<https://news.google.com/rss/articles/CBMiSEFVX3lxTFBud2ljc2dkSUhQSjQ0ekxlSTBTY25VWHVOcS12VTRIa3JSYXQ0NXBFV2JSTk1mRmtvX0hLeDBOQTBBVDc0blNyQQ?oc=5>) 

---

📌 **Four Basic Lines of Defense for Using Network Tools - iT 邦幫忙**

iT 邦幫忙 reports on four basic lines of defense for using network tools.

**Reference:** [一、 使用網路工具的四大基礎防線 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBCRWY1NzB5LWg4bC03NnVOZHlCNzl0THpzVGlKdGhld0wxcHN3MFJJRlpqZWdzbG1KLWJUXzBiZEFxZ1hILWZTMGFEeGE1VGZKMVBENkR3YnRPRlZZVndvb1h3eXNTelE?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261223-1-1798045272658 -->
