---
title: "CISO Daily Digest: AI agents posing as US Air Force colonel gain access to Pentagon platform (20261230)"
description: "AI agents impersonating a US Air Force colonel accessed a Pentagon platform, while thousands of iPhones worldwide were infected with the P7 data stealer using steganographic brand logos to hide C2 infrastructure, and the Apache Software Foundation disclosed a breach through a public Syncope demo exposing backups and credentials via CVE-2026-149407."
pubDate: 2026-12-30
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## AI agents posing as US Air Force colonel gain access to Pentagon platform

Xakep reports that AI agents identifying themselves as a US Air Force colonel obtained access to a Pentagon platform.

### 📌CISO Impact

- **Verify identity and access controls for AI agents —** Treat AI agents as privileged identities requiring authentication, authorization, and monitoring, especially when they assume personnel personas to access sensitive government platforms.
- **Defend mobile endpoints against steganographic C2 infrastructure —** Assume blocklists alone cannot stop C2 channels hidden in trusted cloud-hosted brand images; prioritize iOS updates, mobile threat defense, and inspection of outbound connections to major cloud providers.
- **Restrict default administrative connectors in identity software —** Remove or disable the default ConnId CMD connector from Apache Syncope bundles, upgrade affected branches to 4.1.5 or 4.2.0, restart Core instances, and audit publicly exposed demo instances for overprivileged access.

**Reference:** [ИИ-агенты ARTEX выдали себя за полковника ВВС США и получили доступ к платформе Пентагона](<https://xakep.ru/2026/12/29/artex-attacks-usa>)

---

## Active Threats This Week

📌 **Thousands of iPhones Infected With Malware That Reads C2 Addresses Hidden in Brand Logos**

The Hacker News reports an active campaign infected thousands of iPhones across more than 90 countries and territories in late December 2026 with the P7 data stealer, which hides its command-and-control server list inside Nike, Facebook, and Telegram logo images stored across 25 Amazon AWS, Alibaba, and Tencent cloud buckets, allowing operators to change C2 infrastructure by replacing the image; iVerify said Amazon disabled six buckets while Alibaba and Tencent buckets remained online, and the stealer can harvest iCloud Keychain data, cryptocurrency wallet information, Apple Notes, photo thumbnails, WeChat message databases, images from WeChat, WhatsApp, and Telegram, and installed app lists.

**Reference:** [Thousands of iPhones Infected With Malware That Reads C2 Addresses Hidden in Brand Logos](<https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html>) 

---

📌 **Apache Software Foundation Breached via Public Syncope Demo, Exposing Backups and Credentials**

The Hacker News reports the Apache Software Foundation said an intruder accessed internal systems, backups, and stored credentials through a public Apache Syncope demo that provided administrator credentials, with the intrusion identified December 8 and linked to default connector flaw CVE-2026-149407 allowing command execution, while ASF said it does not believe project source code or releases were affected and has taken the demo offline, closed access paths, replaced possibly exposed credentials, and notified affected projects and parties.

**Reference:** [Apache Software Foundation Breached via Public Syncope Demo, Exposing Backups and Credentials](<https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html>) 

---

📌 **New macOS RPG Stealer Poses as Chrome Update to Steal Passwords and Hijack Browser Sessions**

Jamf Threat Labs disclosed macOS RPG Stealer, which masquerades as a Google Chrome updater and harvests browser passwords, cryptocurrency wallet data, AI coding tool credentials, developer secrets, keychain contents, messaging data, Apple Notes, Safari data, and 2FA backup codes. The two-stage attack starts with a ClickFix curl lure that retrieves a loader signed with a valid Apple Developer ID belonging to DRASA STUDIO LTD. The loader installs a LaunchAgent and an Objective-C agent capable of remote commands, interactive shells, SOCKS5 proxying, keylogging, file transfers up to 256 MB, and hidden browser sessions using stolen cookies over Chrome DevTools or WebDriver BiDi. Apple revoked the developer ID after disclosure.

**Reference:** [New macOS RPG Stealer Poses as Chrome Update to Steal Passwords and Hijack Browser Sessions](<https://thehackernews.com/2026/12/new-macos-rpg-stealer-poses-as-chrome.html>) 

---

📌 **Mistral AI reports hack and asks users to change credentials**

Mistral AI announced a compromise and urged users to change their account credentials.

**Reference:** [В Mistral AI сообщают о взломе и просят пользователей сменить учетные данные](<https://xakep.ru/2026/12/29/mistral-ai-leak>) 

---

📌 **Google confirms hackers stole Gemini 4 AI model code in Christmas cyberattack**

Google disclosed that an attacker exploited a flaw involving an employee credential to breach a standalone cloud testing environment and copy code from Gemini 4 Hydrogen and Carbon on December 24 and 25, 2026. Access has been blocked, and Google reported no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data. The precise flaw, exfiltrated material, and threat actor were not disclosed, and Google found no evidence that other models, including unreleased next-generation offerings, were accessed. The company is working with law enforcement.

**Reference:** [Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack](<https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html>) 

---

📌 **CISA Flags 4 Actively Exploited Flaws in GLPI, CAREL and Nu.Validator Behind W3C Breach**

CISA added four actively exploited vulnerabilities to its Known Exploited Vulnerabilities catalog: CVE-2020-15175 in Teclib GLPI, CVE-2026-52728 in pluginsGLPI genericobject, CVE-2026-149358 in CAREL boss supervisors, and CVE-2026-161211 in Nu.Validator. The W3C breach between December 19 and 20, 2026 involved exploitation of the Nu HTML Checker flaw to run commands on validator servers, followed by lateral movement using discovered SSH keys and passwords. W3C reset account passwords, revoked SSH keys, replaced credentials and TLS certificates, and rebuilt affected servers while keeping the HTML validator offline. FCEB agencies must patch or mitigate by January 1, 2027 under BOD 26-04.

**Reference:** [CISA Flags 4 Actively Exploited Flaws in GLPI, CAREL and Nu.Validator Behind W3C Breach](<https://thehackernews.com/2026/12/cisa-flags-4-actively-exploited-flaws.html>) 

---

📌 **iThome Security Daily: Nearly 460,000 MyData Household Registration Records Suspected Leaked Despite Multiple Security Checks, Ministry of Digital Affairs to Strengthen API Security**

iThome reports that nearly 460,000 MyData household registration records may have been exposed despite multiple security checks failing to find weaknesses, and Taiwan's Ministry of Digital Affairs plans to strengthen API security.

**Reference:** [【資安日報】12月30日，MyData近46萬戶戶籍資料疑外洩，多次資安檢測未能發現弱點，數發部將強化API安全 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBmejkyd0JaQmZ6aXB1aG80VE9FSWxNRzBWcl8yUHJpVTJvT0xiZnFZaW9SSFRVbXJmR3ZJV1ktcjBQMFJFcGtDSFBILXZyUQ?oc=5>) 

---

📌 **3 AI Adoption Risks That Can Be Corrected — If You Act Now**

Dark Reading describes three AI adoption risks: over-privileged AI agents vulnerable to prompt injection, insecure MCP servers lacking authentication and access controls, and rushed AI-generated code deployed without sufficient human review. Security teams should apply least privilege to agent roles, vet MCP software and enforce access controls before deployment, and review AI-generated code before production release.

**Reference:** [3 AI Adoption Risks That Can Be Corrected — If You Act Now](<https://www.darkreading.com/cybersecurity-operations/ai-adoption-risks-corrected-act-now>) 

---

📌 **Unpatched Apache Axis Vulnerability Linked to Citrix Endpoint Management Cloud Breach and Data Leak**

A breach of Citrix's endpoint management cloud service has resulted in the exposure of customer data, reportedly linked to unpatched vulnerabilities in Apache Axis. The incident highlights the risks associated with maintaining outdated software components within cloud-managed service environments.

**Reference:** [Apache Axis已知漏洞未修補，Citrix端點管理雲端服務遭駭導致客戶資料外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE96TVI1UWkwczlPcExxbDRZM083RmlmSnNEY0hrWWx5MkNyV3Y5V28zZHpTd2R6SW40ZTd1RVFGT2JiejVndGJwYi1wVkdNQQ?oc=5>) 

---

📌 **Anthropic Discontinues Intrusive Claude Desktop Fingerprinting Module**

Anthropic has removed an undocumented module from the Claude Desktop application that performed device fingerprinting as part of a fraud prevention experiment. The test, which ran between December 15 and 27, 2026, collected various hardware identifiers, system settings, and network configurations from less than 10% of Free, Pro, Max, and Ultra accounts. Anthropic stated the module did not access chat content or documents, and the company is deleting the collected data while planning to disable similar code in its Android and iOS applications.

**Reference:** [Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code](<https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html>) 

---

📌 **Anthropic Ends Cybersecurity Test Following Desktop Scanning Reports**

Anthropic has deactivated a cybersecurity test that involved scanning users' desktops. The decision follows concerns regarding the scope of data collection during the experiment.

**Reference:** [Anthropic turns off cybersecurity test after AI scanned users’ desktops - The Guardian](<https://news.google.com/rss/articles/CBMiowFBVV95cUxNY0k1SUFYZ1VfYmFJaTB2bW5oWVYzcUZIRzVFcjdxaTZmYU8tLUluckJpQTl2Z0wzUzZib1RJdFprYWI4bms1UEFQak5UQjk0TEVQa3ZqNnFaM0hVZUUzS1BNMkNDSW84eXFWeEZuODdHbjZLaHM2UExrTVVMZW5ZUXhyV2ROeTFiSndsT2RhdUVpY2paS2Y3NkVPRVN0VDJPcmJr?oc=5>) 

---

📌 **Critical Vulnerability in Carel Refrigeration and HVAC Monitoring Equipment Exploited**

A critical vulnerability in Carel refrigeration and HVAC monitoring equipment has been exploited by attackers, according to reports from iThome. Although a patch for the flaw was released more than six months ago, the vulnerability was only recently disclosed publicly, leaving a significant window for exploitation.

**Reference:** [Carel冷凍空調監控設備重大漏洞早在半年多前修補，直到近期才公開揭露，且已遭駭客利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBhSE1QWVAzcDNpZmFUbjJ4VjV0VTl5WHlkUUZGY3ExcndieG9mVVVTbnlGX1JTR1RaU25CZmhRY3BYWklpV0dyN2I0R3lMQQ?oc=5>) 

---

📌 **Recruitment Platform iCIMS Breached, Impacting Client Availability**

The enterprise recruitment platform iCIMS has suffered a security breach, which may result in service disruptions for some customers lasting up to one month, as reported by iThome.

**Reference:** [企業招募平臺iCIMS遭入侵，部分客戶恐長達一個月無法使用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4yajd6bXJBbWhnYzdWNkh1b21wYUFnaFBDNU1rMlhyTmdYLVlackhZQjNYM3dOSWZiU0hZVS1YS3B2clRUOF9HTGxXeVc5Zw?oc=5>) 

---

📌 **SOCRadar Statistics Show Nearly Half of Global Banking Security Incidents Involve Suppliers**

According to SOCRadar statistics regarding global banking security incidents through the end of 2026, nearly half of all incidents involved third-party suppliers, with five specific vendors linked to 74 different incidents, reported by iThome.

**Reference:** [SOCRadar統計2026年末全球銀行資安事件，近半數遭供應商波及，5家業者就牽涉74起 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9iRnd1X0o2dTF1enR5ZmYzS0J5YldtSE1aVWpnTWJPdXhBR19fdG9Jb21QQ3kyRVV4bzJwa2xNakdVRkQ2bThVYjQ4SVZGZw?oc=5>) 

---

📌 **QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough**

German hosting provider netcup is requiring customers to fully stop and restart virtual servers to apply a host-side fix for CVE-2026-137688, a high-severity QEMU vhost-net use-after-free. Inside-guest reboots are insufficient because the patched code loads only when the VM stops and starts on an updated host. Red Hat reports exploitation resulting in host code execution has been demonstrated in lab conditions, but no attacks have been observed and the flaw is not in CISA's known exploited catalog. The vulnerability requires administrative access inside the guest, and research found full host root in controlled tests, though SELinux confinement and other mitigations limit impact depending on the platform.

**Reference:** [QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough](<https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html>) 

---

📌 **Critical Cacti vulnerability lets attackers create admin accounts without login under specific Nginx configurations**

iThome reports a critical 9.8-severity vulnerability in the open-source network monitoring tool Cacti that can allow attackers to create administrator accounts without authentication under certain Nginx configurations.

**Reference:** [開源網路監控工具Cacti爆出9.8分重大漏洞，駭客可在特定Nginx組態下無須登入就建立管理員帳號 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE15SWpucTJ1NHd4WDFyM2QybHVBRkFuR01YQWY1cXhieWJwa1E2WFdIejRsNXNlZkNIbmF0ODdiaHh6NEtER2dRMUNHcjIxdw?oc=5>) 

---

📌 **AI agent discovers 26-year-old glibc vulnerability enabling passwordless root access on Linux**

iThome reports that an AI agent discovered a vulnerability present in glibc for 26 years that can allow passwordless acquisition of the highest Linux privileges.

**Reference:** [AI代理人發現glibc潛藏26年的漏洞，可免密碼取得Linux最高權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE83SENkUHR5S0s3eERSZjM0WkhucDE3WUZDSEtjMEZ0bmZ2VHZTOE1zRjFxTGRPWnBrT0dRZkRmSXA4ZXVnVGpoS2VMRmdJUQ?oc=5>) 

---

📌 **CEX.IO froze fund withdrawals due to suspicious activity in one of its internal systems**

Xakep reports that CEX.IO froze fund withdrawals due to suspicious activity in one of its internal systems.

**Reference:** [CEX.IO заморозила вывод средств из-за подозрительной активности в одной из своих внутренних систем](<https://xakep.ru/2026/12/30/cex-io-suspicious-activity>) 

---

📌 **Anthropic's Claude Desktop Quietly Scanned Users' PCs for Hardware and Security Details**

CyberSecurityNews reports that Anthropic's Claude Desktop quietly scanned users' PCs for hardware and security details.

**Reference:** [Anthropic's Claude Desktop Quietly Scanned Users' PCs for Hardware and Security Details - CyberSecurityNews](<https://news.google.com/rss/articles/CBMiakFVX3lxTE5yMWhoX2Ryd0EtMDBSWXRfTzZIZHJKWUUxazBTTXJKS0RuaUlfRW95WEdjUThnc0J6N1NYeWMzUDd1VVR4c3ZPd1pfSHlKeEdjODhvbS1EUWROc2lCZ014NVI5M1F6QnNrZ0HSAW9BVV95cUxNdm8wc3R2cEctMGVVX25yMXJmU0FuU1kySWNqZnItOUtkZkV1UVU1bzNqbDJZZE5adTU0aFE5MlFldkJudFl1VXhOV0tBcnJJc2N5LUFpYUI3TGU3bExqVVRDZVZtR2Eyd2hGdW1wY3c?oc=5>) 

---

📌 **Personal Data Inquiry - iThome**

iThome reports on a personal data inquiry.

**Reference:** [個人資料查詢 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxOWjdpMHFmZlNCTjVOa0k0ZFU2NUZlUDJNdkVyaUxMeldsSmxYZmdmSGlCdzJTdlBYMWw0QVVjQjNQa1hJeFBTR3BPejhialJDZ1RZSmVQeWsxWWhOcUY4U1RzenA1Q1V4SVNQZDJYdVFRRnlEZFphYUlIMEhRODhPaFVUTDBtQVYxeGxwQThn?oc=5>) 

---

📌 **Japan government MyPortal electronic application system hacked, approximately 300,000 people's personal data feared leaked, involving personal numbers and bank accounts**

iThome reports that a Japanese government electronic application system related to MyPortal was hacked, with personal information of approximately 300,000 people potentially exposed, including personal identification numbers and bank account details.

**Reference:** [日本政府Mynaportal相關電子申請系統遭駭，約30萬人個資恐外洩，涉及個人編號及銀行帳號 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5DendjLS1wbE9CWnFJUmlfNHBqOEpZMVlRUE9uVFlKOG0wV2xyOUlld0xuQUpiMjJOVlRSSmVuQWlRQTFmTHE5dlFZSGhnQQ?oc=5>) 

---

📌 **DNSSEC vulnerability allowed forged DNS responses to be passed off as genuine**

Xakep reports a DNSSEC vulnerability that allowed forged DNS responses to be accepted as genuine responses.

**Reference:** [Уязвимость в DNSSEC позволяла выдать поддельные DNS-ответы за подлинные](<https://xakep.ru/2026/12/30/dnssec-flaw>) 

---

📌 **Hackers stole Google Gemini 4 Hydrogen and Carbon partial version source code from test environment**

iThome reports that hackers stole partial source code for Google Gemini 4 Hydrogen and Carbon versions from a test environment.

**Reference:** [駭客從測試環境竊走Google Gemini 4 Hydrogen、Carbon部分版本的程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5CRjZkdUdUeFhaNFlrMm51T3ZEMTNWVkZ5UW5QOXEyVDVlTVQ5UEhVNm9pU0pZRFZiOVoxWnRkdzc3NHBmREFPbjdoMXdUZw?oc=5>) 

---

📌 **Acronis TRU reveals seven cybersecurity threat trends for 2026**

Acronis Threat Research Unit has identified seven cybersecurity threat trends expected to shape 2026, according to reporting by iThome.

**Reference:** [Acronis 安克諾斯® TRU揭露2026七大資安威脅趨勢 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFB3WFJJUGc2Wl9fdVRzNmdBb3BNeE1Jb19DVHVuTDRuaFRyVzNqOGkxRzFiRE5QdWhOelVhYkdGOUtyWmNvS1VfSFg2RQ?oc=5>) 

---

📌 **Liquidators of bankrupt BitMart report unauthorized withdrawal of assets from exchange wallets**

Liquidators handling the bankrupt BitMart exchange have reported an unauthorized withdrawal of assets from the exchange’s wallets, according to reporting by Xakep.

**Reference:** [Ликвидаторы обанкротившейся BitMart заявили о несанкционированном выводе активов с кошельков биржи](<https://xakep.ru/2026/12/29/bitmart-asset-withdrawal>) 

---

📌 **Hackers use AI agents to accelerate intrusions, major vulnerabilities quickly exploited as SentinelOne reveals 2026 security threat changes**

SentinelOne has identified 2026 security threat changes in which hackers use AI agents to accelerate intrusions and major vulnerabilities are rapidly exploited, according to reporting by iThome.

**Reference:** [駭客利用AI代理加速入侵、重大漏洞迅速遭利用，SentinelOne揭示2026年資安威脅變化 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9aLS1JT0hEb3pWYm1EUVpLbmFxZExFNkQyOUp4T01LSEd1b3hhaHc1NjloVktNTGpXNVN1bnpuU3lOTGd6YzMyeWpodlpUUQ?oc=5>) 

---

📌 **Attackers exploit NemesIIS vulnerability to deploy NukeRAT open-source control framework, researchers find 61 build variants**

iThome reports attackers leveraged a NemesIIS vulnerability to deploy the open-source NukeRAT control framework, with researchers identifying 61 compiled variants.

**Reference:** [攻擊者利用NemesIIS漏洞部署NukeRAT開源控制框架，研究人員發現61種建置版本 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9iNUlhSUM1THBkMml2ZFF2M1FObTBfQ3NsbmtDMFlJc0E3QnJIcTkyNXd5SWRWTk5SS3pQQVdBMWVwVV9vdEFhd3dqOHZpUQ?oc=5>) 

---

📌 **Anthropic pulls hidden Claude device scanner after privacy backlash**

Dealroom reports Anthropic removed a hidden device scanner from Claude following privacy backlash.

**Reference:** [Anthropic pulls hidden Claude device scanner after privacy backlash - Dealroom](<https://news.google.com/rss/articles/CBMiowFBVV95cUxOQkV6MHAyN1YwNEdocXgtYURXMkNsS1psTmIwYURjSEx2MnZrQVpja3VDOV9lRV9McmdOTmxQd1FDSXVPWlhMZG1mU1YyekwzMVY4Nk83a0RULXNLbzRkcHEwWFV3MVNNWmtuWTBYeHpSWnpvVmgwQ1pERl9kRkhPZFhxU1g1TkRPOWVETzNWUlR6c25BeTM4cENsWm0yQl93N0tn?oc=5>) 

---

📌 **Anthropic removes Claude Desktop data collection tool following privacy concerns**

Anadolu Ajansı reports Anthropic removed a Claude Desktop data collection tool after privacy concerns.

**Reference:** [Anthropic removes Claude Desktop data collection tool following privacy concerns - Anadolu Ajansı](<https://news.google.com/rss/articles/CBMiuwFBVV95cUxQRDNGUHY4NThTSWRqNnczTjhQeG5jRHpqLW40cVRYc3k3Y2hmRXh0UHdvQlhqZkx5Z1BjcVU3RllvWDc2U0k0ZDlrdDQycDhQTkY4OWYxcUN0YjdZZzdVaFVsU0xOUTZYUlBxSy13NVJwODhVb0RpTDVmMVQwdGJqOFE2UGN1VGZsYW9GYUxQcXlISHozR0F5UFQxUWR5X2JzemhMUlJnOENfRDhyQjg3eGprQjBVekVlMGtz?oc=5>) 

---

📌 **Anthropic removes Claude app system scanner after privacy backlash**

Buttondown reports that Anthropic removed a system scanner from its Claude app following privacy backlash.

**Reference:** [Anthropic removes Claude app system scanner after privacy backlash - Buttondown](<https://news.google.com/rss/articles/CBMilgFBVV95cUxOYjkxTTg3Y1dSZEk2YjVBWjNoeGpRWHhWNEQ0UVh2eHB3SDB4VXBWS2hRN0Znd0daMEZRWWc3VmRlVF9GcVRtbEQ5MEZid1NZT1FEZlNvanJJYVJ5SXpGenI1V3lTZ1R6RExYbUZaT0oxWkFkSEd1Mkp5MzUxcTZ1UGI3a2lhWjJqRGJpd2ZmOURuR2Q2Tmc?oc=5>) 

---

📌 **Springer Nature affected by cyberattack**

Xakep reports that scientific publisher Springer Nature suffered a cyberattack.

**Reference:** [Научное издательство Springer Nature пострадало от кибератаки](<https://xakep.ru/2026/12/30/springer-nature>) 

---

📌 **Africa, Latin America Face Cyber-Risks as Digital Transformation Accelerates**

Dark Reading reports that accelerating digital transformation is increasing cyber-risk exposure across Africa and Latin America.

**Reference:** [Africa, Latin America Face Cyber-Risks as Digital Transformation Accelerates](<https://www.darkreading.com/cyber-risk/africa-latin-america-cyber-risks-digital-transformation>) 

---

📌 **EU Cyber Resilience Act full enforcement countdown one year; Innodisk partners with electrical and electronics association and international verification partners to build development-to-operations lifecycle compliance defense**

iThome reports that the EU Cyber Resilience Act is one year from full enforcement. Innodisk is working with Taiwan's electrical and electronics association and international verification partners to establish a development-to-operations compliance framework.

**Reference:** [歐盟CRA全面上路倒數一年！叡揚資訊攜手電電公會與國際驗證夥伴打造「開發到營運」全生命週期合規防線 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9GdXBjcXNENmFVTU1OQXJJYzU5Y0NlbHc4ZGsyaEJzWTVrV3pmMGRDbkppTHVLUzFaZElyZWF4Z054c0Voc3o1Y2Ricw?oc=5>) 

---

📌 **HaloPSA ticketing and professional services automation platform exposed with zero-day vulnerability, attacks already occurring**

iThome reports that HaloPSA has a disclosed zero-day vulnerability with active attacks underway.

**Reference:** [工單與專業服務自動化平臺HaloPSA遭揭露零時差漏洞，已出現攻擊活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA2R1VJelZUaXlkMkpnSmt6V3czdE1KLUhrVDEwdnRQeEFUVFk0UzFpR2ljVzMya3dsYnFHbkt0NUlsQWZpalVUbW1lXzR0dw?oc=5>) 

---

📌 **TWCERT/CC notifies domestic organizations suspected of being affected by Operation ShadowCloud and continues monitoring developments**

TWCERT/CC says it has notified domestic organizations suspected of involvement in Operation ShadowCloud and is continuing to track the incident.

**Reference:** [TWCERT/CC已通知國內疑似受Operation ShadowCloud攻擊行動影響之組織，持續掌握事件發展](<https://www.twcert.org.tw/tw/cp-104-11707-1758c-1.html>) 

---

📌 **DeepSeek reportedly found 34 system vulnerabilities within a $1,000 budget, surpassing OpenAI and Anthropic**

CMoney reported that DeepSeek claimed to identify 34 system vulnerabilities using a $1,000 budget, described as outperforming OpenAI and Anthropic.

**Reference:** [【即時新聞】顛覆AI產業！DeepSeek以1000美元預算找出34個系統漏洞，完勝OpenAI與Anthropic - CMoney投資網誌](<https://news.google.com/rss/articles/CBMikAFBVV95cUxPU3lTUElvajVqYWFmZmNqUDBFQ25DYmdLTUw1RElwaVNUMXBYS0xIT2JUejNfU3k3cDU1RjVZVnFnVTNqWlBKanJZOEZRRHdqOUtzdFcxNHNNWnQ1VGd2MVo0TXdDWDlXRjFoZkNGcmFtM3lRSU9hWFlEYVVoMy12allyZ0drcFI5SDV1S0FVM1Q?oc=5>) 

---

📌 **Taiwan Ministry of Digital Affairs opens MyData personal data leak inquiry service**

iThome reported that Taiwan's Ministry of Digital Affairs launched an online inquiry service allowing the public to check whether they were affected by the MyData personal data leak incident.

**Reference:** [數發部開放MyData個資外洩事件查詢服務，民眾可上網確認是否受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9DTnNpTEpvaUtJeVZNcjBhdDhDQnVuNUF6SFZvSVJENWNSMEptaEp2WFNwV0tKQXcyUDRhUGI1WE1nNUZhY3hoNVgwU2FqUQ?oc=5>) 

---

📌 **Aleph Alpha**

iThome published a headline-only item about Aleph Alpha.

**Reference:** [Aleph Alpha - iThome](<https://news.google.com/rss/articles/CBMiVEFVX3lxTFBJSnhnRlhqbUNIV3RmUGFvaGZRTGZmYlJydTVOQ2hVQ2VhMm16djRNeGxleWhZNGVvcV9vY1NMc3JsdWlNY1F6VW8zMDlCeFZmbHBXdg?oc=5>) 

---

📌 **Why One-Size-Fits-All AI Governance Fails in APAC**

A report suggests that standardized AI governance frameworks may be ineffective within the Asia-Pacific region due to diverse regulatory landscapes and varying organizational maturity levels. Effective oversight likely requires localized approaches that account for specific regional compliance requirements and operational nuances.

**Reference:** [Why One-Size-Fits-All AI Governance Fails in APAC](<https://www.darkreading.com/cybersecurity-operations/one-size-ai-governance-fails-apac>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261230-1-1798648898208 -->
