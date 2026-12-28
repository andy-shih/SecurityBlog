---
title: "CISO Daily Digest: Casio affected by marketing platform Yotpo breach, over 1.35 million user records possibly exposed in Japan, US and UK online stores (20261228)"
description: "Casio disclosed a supply-chain exposure through breached marketing platform Yotpo affecting over 1.35 million customer records in Japan, the US and the UK; iThome reports Lazarus is distributing the BlindingCan backdoor targeting browser credentials in Japan and the Philippines; and Xakep reports Google specialists found a backdoor in Anacron affecting Debian, Ubuntu and Kali Linux."
pubDate: 2026-12-28
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Casio affected by marketing platform Yotpo breach, over 1.35 million user records possibly exposed in Japan, US and UK online stores

iThome reports that Casio was affected after its marketing and customer engagement platform Yotpo suffered a security breach, potentially exposing more than 1.35 million user records across its Japan, United States and United Kingdom online stores.

Yotpo notified Casio on December 10 that a third party claimed to have obtained its data, and subsequent investigation confirmed unauthorized access to Yotpo data including information for some corporate clients’ online stores.

Casio stated that exposed information may include customer names, email addresses and phone numbers, but that it does not retain consumer credit card information, so there is no payment card exposure risk.

### 📌CISO Impact

- **Assess third-party platform breach exposure —** CISOs should inventory marketing and customer engagement platforms such as Yotpo, request details on what customer data was accessed, and prepare notifications where names, emails or phone numbers may have been exposed.
- **Defend against credential-stealing backdoors —** Security teams should monitor for BlindingCan indicators, enforce browser credential protection, and investigate unusual authentication activity involving users in Japan and the Philippines.
- **Patch and monitor Anacron on Linux systems —** CISOs should identify Debian, Ubuntu and Kali systems using Anacron, apply vendor guidance when available, and watch for anomalous scheduled-task behavior consistent with backdoor activity.

**Reference:** [Casio受行銷平臺Yotpo遭駭事件波及，日、美、英線上商店逾135萬筆用戶資料可能外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5COVJBRlltaUpTLXFWY0c5SlJacFBjR2Z6alVmSnVNUUlHSnJhdENadkY3RV9xc0F3d3J6VFc4RUotZzdXejdNbHQ5U1VwQQ?oc=5>)

---

## Active Threats This Week

📌 **North Korean Lazarus hackers distribute BlindingCan backdoor to steal browser credentials from Japan and Philippines users**

iThome reports that North Korean Lazarus hackers are distributing the BlindingCan backdoor intended to steal browser credentials from users in Japan and the Philippines.

**Reference:** [北韓駭客Lazarus散布後門BlindingCan，意圖竊取日本與菲律賓用戶的瀏覽器憑證 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9uWG9LQkRoSGhGUTBGNHZMRW43WHlpU2M1U1UyR3BkTlpYQjRwVDhIREE0dTM4NjBrMU5Na18yV0tTbVJ2NDl6Rm5nMnFyUQ?oc=5>) 

---

📌 **Google specialists find backdoor in Anacron, infection affects Debian, Ubuntu and Kali Linux**

Xakep reports that Google specialists have found a backdoor in Anacron, with infections affecting Debian, Ubuntu and Kali Linux.

**Reference:** [Специалисты Google нашли бэкдор в Anacron. Заражение затронуло Debian, Ubuntu и Kali Linux](<https://xakep.ru/2026/12/28/anacron-backdoor>) 

---

📌 **Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved**

Mistral AI disclosed that an unidentified intruder accessed a limited number of Vibe sandboxes created on November 3 and 4 during early November, potentially exposing customer source code from GitHub repositories, uploaded files, and session content. The company cannot confirm exactly what data was present or copied and found no public evidence that a stolen token was used or a repository changed. Affected users were told to revoke and replace credentials or secrets and check accounts for unusual activity. Mistral said it contained access within hours, revoked stolen system credentials, and shut down affected sandboxes, but did not publish an advisory.

**Reference:** [Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved](<https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html>) 

---

📌 **ARTEX Used to Attack U.S. Government and Supply Chain, AI Agent Impersonates Officer to Steal Sensitive Data**

SOCRadar analysis of five exposed hacker servers found attackers using the open-source AI attack framework ARTEX to target 51 U.S. government organizations and multiple defense contractors. Attackers autonomously used AI agents to gain read and write access to some federal agency file servers, steal administrator password hashes, and impersonate a U.S. Air Force colonel to register accounts on Defense Department platforms. Researchers also identified multiple compromised defense contractors and 12 GB of stolen data from a firearms manufacturer.

**Reference:** [【資安日報】12月28日，ARTEX遭人用於攻擊美國政府及其供應鏈，AI代理冒用軍官身分竊取敏感資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9sSkw3bGZETEFUV1dLeEtSRTFXT3Roc1NQTkN2aFoyU2VhOVA5YzNvUEw4dTFqQmIwajdkTk1Icl9sRXN6dVBRVjgwXzFFQQ?oc=5>) 

---

📌 **G7 Urges Large Enterprises to Strengthen Supply Chain Security Through Procurement Requirements and Use Financial Insurance Mechanisms to Encourage SME Investment in Cybersecurity**

The G7 Cyber Working Group released a statement urging large enterprises, financial institutions, insurers, and the security industry to help small and medium enterprises improve cybersecurity. Large organizations are encouraged to use procurement and contract requirements to push suppliers to improve protections while avoiding overly complex questionnaires and excessive costs. Insurers may factor security measures and certifications into coverage eligibility, scope, and premiums, and offer favorable terms to small and micro enterprises deploying automated security monitoring tools.

**Reference:** [G7籲大型企業透過採購要求強化供應鏈安全，並藉金融保險機制鼓勵中小企業投資資安 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9MT2UtMjdNUEFPbWQ3ZzNyUkc3Tng4dzFBNEZ5OUV0RGl6bjR3MEp2dkt0ekJtbjl2ejNycXEwMzhzc05SS0UzdkVEcFkwUQ?oc=5>) 

---

📌 **South Korea Customs entry declaration website suspected of AI attack, up to 860,000 travelers' personal and passport data possibly exposed**

South Korean customs entry declaration website may have been hit by an AI-driven attack, potentially exposing personal data and passport details of up to 860,000 travelers.

**Reference:** [韓國海關入境申報網站遭疑似AI攻擊，可能外洩86萬旅客個資、護照資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA3VEYxQ09oUHJWUnJ6VFFNT3ViSGtqNWh1QmZjZFliRDhDdTVoT3Rsdm5hSjV3UEpVWnc2UDlDVU1RM25CcGVOXzI1UXVTQQ?oc=5>) 

---

📌 **Critical Apache ActiveMQ flaw allows unauthenticated RCE on brokers with WebSockets enabled**

A critical Apache ActiveMQ Classic vulnerability, CVE-2026-149118, lets attackers run code without authentication on brokers with reachable WebSocket connectors, affecting versions 5.14.0 through 5.19.12 and 6.0.0 through 6.4.0; fixed releases 5.19.13 and 6.4.1 are available, and no public exploitation has been reported.

**Reference:** [Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled](<https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html>) 

---

📌 **Hackers stole more than $80 million from crypto exchange Coinbase**

Hackers stole more than $80 million from cryptocurrency exchange Coinbase.

**Reference:** [Хакеры похитили у криптобиржи Coinbase более 80 млн долларов США](<https://xakep.ru/2026/12/28/coinbase-hack>) 

---

📌 **Bangladesh banking sector hit by consecutive cyberattacks; nearly half banks suspended online services, five institutions allegedly lost about $4.33 million in unauthorized transfers - iThome**

Bangladesh's financial sector faced repeated cyberattacks, forcing nearly half of its banks to temporarily suspend online services. Reports indicate five financial institutions experienced unauthorized transfers totaling approximately $4.33 million.

**Reference:** [孟加拉金融業接連遭網攻，近半銀行一度暫停線上服務，傳出5家金融機構遭盜轉約433萬美元 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ISmp1NmpOazhTbVZGT2gwSFhwYjhIUWtVLVJMQ0RaZ0hzRVpJZkxzVkswTUhMU1RjSlZOczRQbm9Kd0RZYmF1U2V4V1kyZw?oc=5>) 

---

📌 **Vim Flaw Can Run Commands When Users Open a Text File Despite Strict Modeline Checks**

A vulnerability in terminal Vim lets specially crafted text files execute operating system commands with the user's privileges even when strict modeline settings are enabled. Tracked as CVE-2026-160591 with a CVSS score of 8.5, it affects all Vim versions before 9.2.1608 on Unix-like systems; the graphical version is unaffected. The flaw abuses terminal key codes and focus or cursor-position replies, which are not checked against the modeline allowed options list. Patch 9.2.1608 resolves the issue, and version 9.2.1611 includes all six recent fixes. No public exploitation was reported at publication time.

**Reference:** [Vim Flaw Can Run Commands When Users Open a Text File Despite Strict Modeline Checks](<https://thehackernews.com/2026/12/vim-flaw-can-run-commands-when-users.html>) 

---

📌 **ARTEX targets U.S. government and its supply chain, impersonating officers and stealing sensitive data - iThome**

Threat actor ARTEX is targeting the U.S. government and its supply chain by impersonating military officers and exfiltrating sensitive information.

**Reference:** [ARTEX鎖定美國政府及其供應鏈，冒充軍官及竊取敏感資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBCdEhXX3JiVEttWG5Qd0pJWHhnX2ExWFlNZnJwUUw3ejVkNjVRMDkyYzZNLUFiTnYxZFZ2R3ItUWNzQTZLdC11RjVEUVJKQQ?oc=5>) 

---

📌 **Multiple Australian government agencies suspend operations proactively to guard against cyberattacks, affecting online services for financial regulation, tax and pharmaceutical sectors**

iThome reports that multiple Australian government agencies have taken preventive shutdowns to protect against cyberattacks, with online services in financial regulation, taxation and pharmaceuticals affected. The report is based on a headline only, and no further technical details are provided.

**Reference:** [澳洲多個政府機關為防網攻預防性停機，金融監管、稅務及醫藥等線上服務受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5WYmRnaVZPcEZxc2syaVNHY1QtWG8tT3RaVmJoMVdweGFVRTFEcFhSTHUxTUVKcTNrY3dxWnd6Nm5VYzZLRXdsZ2NWS0NRUQ?oc=5>) 

---

📌 **MongoDB patches critical Ops Manager vulnerability involving password reset flow that could allow unauthenticated attackers to obtain administrative privileges**

iThome reports that MongoDB has patched a critical vulnerability in Ops Manager. The flaw lies in the password reset process and could allow unauthenticated attackers to gain administrative access. The report is based on a headline only, and no further technical details are provided.

**Reference:** [MongoDB修補Ops Manager重大漏洞，涉及可能導致未經驗證攻擊者取得管理權限的密碼重設流程缺陷 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBGYjV5VDJiYVVPZXdxbllGN0NYUWVwRVNYNGd0UGpUOVJjNUlYTDFLWC1LX2dXTHB1QmNtRDhiQ015LW9qdWhTNE9UNXJNZw?oc=5>) 

---

📌 **Three critical vulnerabilities in Trellix EDR management appliances exploited and added to EU KEV list**

iThome reports that three critical vulnerabilities affecting Trellix EDR management appliances have been exploited and included in the European Union's Known Exploited Vulnerabilities catalog. The report is based on a headline only, and no further technical details are provided.

**Reference:** [Trellix EDR管理設備3項重大漏洞遭利用，已列入歐盟KEV清單 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5ldzVUWkF3Sk1ZcEdWOUxMVWhmYzVhM0czdHNydmhYNnFNNk9FNDJIZ1JHeTYzVWZlUUktTm1jdFkwUnc4UFN0WlZZYTQ2UQ?oc=5>) 

---

📌 **Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups**

A critical authentication bypass in Cacti versions 1.2.0 through 1.2.31 allows attackers with no login to create permanent administrator accounts when nginx forwards requests to PHP-FPM without first checking that the requested file exists. Researcher musicurgy demonstrated the bypass in lab tests on Cacti 1.2.31 using Rocky Linux and CentOS Stream configurations, but did not test Fedora, AlmaLinux, Rocky Linux 10, plugins, or older releases. No fixed release exists yet, no CVE has been assigned, and public reports show no confirmed exploitation as of the reporting date.

**Reference:** [Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups](<https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html>) 

---

📌 **Meta warns iPhone and iPad malware infection possible just by visiting malicious website**

iThome reports that Meta has warned that iPhones and iPads can be infected by malware simply by visiting malicious websites, though no further article details are available in the headline-only source.

**Reference:** [Meta警告iPhone、iPad遭惡意軟體攻擊，僅瀏覽惡意網站就可能感染 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1jbjY4VVFHU2dPSWlYOGlqWU9Pd0ZrMS0zbEdreFFhOHk1OWFqNHV6R0lRNDhxaF9zM1J5aHBXeU1XenFsZGozTEpXbVVxdw?oc=5>) 

---

📌 **Taiwan Costco reports 870 member records accessed without authorization, 511 involving ID numbers**

iThome reports that Costco Taiwan detected unauthorized access to 870 member records, with 511 of those records involving national ID numbers, though no further article details are available in the headline-only source.

**Reference:** [臺灣好市多870筆會員資料遭未經授權存取，其中511筆涉及身分證字號 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5FazdTS3hHcU1fX0R5UUJXWm1BLV9fSE5seGtXaVJxODRCa2NoaW9KVkRKcWZ6Uk5RdXdxd0M0bFI0bndfT3BZTlNLTVJOdw?oc=5>) 

---

📌 **Orlando Health hit by AI hacker tool ARTEX, parts of IT systems shut down for over a week, medical records systems still recovering**

iThome reports that Orlando Health was attacked using the AI hacker tool ARTEX, forcing the organization to shut down parts of its IT systems for more than a week while medical record systems remain under recovery.

**Reference:** [Orlando Health遭AI駭客工具ARTEX攻擊，緊急關閉部分IT系統逾一週，醫療紀錄系統仍在復原 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5OZjFKZWlEVlRVaHZZdGc3T1ZHZzlBWjRmVk5CS044U0ZDaTRIVUg1VVZ4eWRxNUYzeGNUeUZyb25ZT2xNMWk5S3JqZWIzdw?oc=5>) 

---

📌 **JVN: Multiple vulnerabilities in Tera Term and bundled plugins**

Japan's JVN reports multiple vulnerabilities affecting Tera Term and its bundled plugins.

**Reference:** [JVN: Tera Termおよび同梱のプラグインにおける複数の脆弱性](<https://jvn.jp/jp/JVN95360045>) 

---

📌 **Cryptocurrency exchange Coinbase hit by exploit attack, more than $80 million in cryptocurrency may have been stolen**

iThome reports that Coinbase suffered an exploit attack potentially resulting in the theft of more than $80 million in cryptocurrency.

**Reference:** [加密貨幣交易所Coinbase遭遇漏洞利用攻擊，恐有逾8,000萬美元加密貨幣遭竊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBJVllVRkM0ZjRYTmhRel9iei1URW5temx0TjhOWDJURUtHclBpcVA0TUhSeGs5V05XSlcxUmxxRkVfd0RBcjlYRTZ3Zk5LUQ?oc=5>) 

---

📌 **Eclipse Adoptium automated account abused, CI/CD credentials leaked and Temurin download links tampered**

iThome reports that attackers abused an Eclipse Adoptium automated account, resulting in leaked CI/CD credentials and altered Temurin download links.

**Reference:** [Eclipse Adoptium自動化帳號遭濫用，CI/CD憑證外洩、Temurin下載連結遭竄改 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9SUjBWM3dvOU9jTnNMR1NMQWlaTk1YekxUZ0RRNERYZDAwT0FQdVlvVTMzRGwzNkVEOWk4Tk1WRlpRbk5PMWc5QVJEU3dLdw?oc=5>) 

---

📌 **Singapore NHG Health cloud CRM system accessed without authorization, about 1.1 million people's personal data affected**

iThome reports that unauthorized access to Singapore NHG Health's cloud CRM system exposed personal data of approximately 1.1 million people.

**Reference:** [新加坡NHG Health雲端CRM系統遭未授權存取，約110萬人個資受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9KNVk0dnpiMGNDLVV5UFdQaFh0bm1BR3dGeldYZzlIQnl2T3dwcURQYTRudjlmeUlQcjd5dVBKdlBtdFJ6am56dkxZaHY4Zw?oc=5>) 

---

📌 **Firewall in Indonesian university network exploited, hackers launch large-scale WordPress attacks and implant webshells**

iThome reports that attackers exploited a firewall within an Indonesian university network to conduct large-scale WordPress attacks and implant webshells.

**Reference:** [印尼大學網路中的防火牆遭利用，駭客大規模攻擊WordPress網站並植入Webshell - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtYTdEUHBWT1V4bGhySEVVQW5mYUpxcVBDUW1OUEZidHc0b0tuSl9kSkY1VGZJWjhTT0FDbW02NTNNdVRKbUUzRDVRaU01Zw?oc=5>) 

---

📌 **Taiwan Overseas Community Affairs Council scholarship application system hacked, abnormal data exfiltration found, personal information of about 5,400 overseas Chinese students may have been leaked - iThome**

Taiwan’s Overseas Community Affairs Council scholarship application system was compromised, and abnormal data transfers were detected, with the personal information of approximately 5,400 overseas Chinese students potentially exposed.

**Reference:** [僑委會獎學金申請系統遭駭，發現資料異常外傳，約5,400名僑生個資恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9CUjBENVp2V3pOSm1sYjIxTmVod0F0ZmpCY1Rkckw1Vkk5OFJiNGt3S3duRmd4VTN2SkozN05yaXNUOWhEbHh1eElqNWRtUQ?oc=5>) 

---

📌 **Vectra AI strengthens enterprise AI-era threat detection and coordinated defense capabilities; NemesIIS attack shows AI agents accelerating intrusions, mastering potential threats through network, identity and cloud signals - iThome**

Vectra AI is strengthening enterprise threat detection and coordinated defense for the AI era, citing the NemesIIS attack as evidence that AI agents can accelerate intrusions across network, identity and cloud signals.

**Reference:** [Vectra AI 強化企業AI 時代威脅偵測與聯防能力從NemesIIS 攻擊事件看見AI 代理加速入侵，跨網路、身分與雲端訊號掌握潛在威脅 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFB2VTFnaHRuOGxhRHZBVG9ybm1JWlJBYUZEaEZjZTRxbE13eTVicDMxN0duQjVCeTc0bVYySlQySFBLSHYtR2NDcHB3aw?oc=5>) 

---

📌 **wolfSSL patches three client certificate verification bypass vulnerabilities; failure to update may allow attackers to impersonate legitimate client connections - iThome**

wolfSSL has patched three client certificate verification bypass vulnerabilities that could allow attackers to impersonate legitimate clients if left unpatched.

**Reference:** [wolfSSL修補三個用戶端憑證驗證繞過漏洞，若未更新可能導致攻擊者藉此冒充合法用戶端連線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1tQTVWb0dXTVhKbjN5QUdrcXBCcjdIRGVFOXdpalVSbGQzVzFtZV9BRnlvTk5FZ0tRU3BjTGJYVF84UlhoZ3BNYm8zei1Odw?oc=5>) 

---

📌 **International academic publisher suffers security incident; Nature journal website and paper submission system disrupted**

iThome reports an international academic publisher experienced a security incident, causing the Nature journal website and paper submission system to go offline.

**Reference:** [國際學術出版商發生資安事件，《自然》期刊網站及論文投稿系統停擺 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9aTjA1S25YaFR3RzhaZ2dzaDl4aURtYjQxdXpzQURCU1JIa21zbjd6bzdodGMya2hVTjJobTFuekxBdkVHZzZiaVB0VlZfZw?oc=5>) 

---

📌 **Anthropic's Claude Desktop quietly scanned users' PCs for hardware and security details**

CyberSecurityNews reports that Anthropic's Claude Desktop quietly scanned users' PCs to collect hardware and security details.

**Reference:** [Anthropic's Claude Desktop Quietly Scanned Users' PCs for Hardware and Security Details - CyberSecurityNews](<https://news.google.com/rss/articles/CBMiakFVX3lxTE5yMWhoX2Ryd0EtMDBSWXRfTzZIZHJKWUUxazBTTXJKS0RuaUlfRW95WEdjUThnc0J6N1NYeWMzUDd1VVR4c3ZPd1pfSHlKeEdjODhvbS1EUWROc2lCZ014NVI5M1F6QnNrZ0HSAW9BVV95cUxNdm8wc3R2cEctMGVVX25yMXJmU0FuU1kySWNqZnItOUtkZkV1UVU1bzNqbDJZZE5adTU0aFE5MlFldkJudFl1VXhOV0tBcnJJc2N5LUFpYUI3TGU3bExqVVRDZVZtR2Eyd2hGdW1wY3c?oc=5>) 

---

📌 **Rui Hsing Bank, Eva Aerospace, Lions Travel, Ching Hao Technology, and Wafer Works announce security incidents**

iThome reports that Rui Hsing Bank, Eva Aerospace, Lions Travel Agency, Ching Hao Technology, and Wafer Works announced security incidents.

**Reference:** [瑞興銀行、長榮航太、雄獅旅行社、晶豪科技、華邦電子公告資安事故 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9mR00xdVpLaVR4YkZqSDh0QVBUcFVjeU1LSnhhRVVnb1pvbWlPWHNsWWltbzd4bFk2amxBYWhTMHlsb1Z5WUZwQVl5ZE1DQQ?oc=5>) 

---

📌 **Singapore online bank hit by security incident, 138 customers' funds stolen**

iThome reports a security incident at a Singapore online bank resulted in funds being stolen from 138 customer accounts.

**Reference:** [新加坡網銀發生資安事件，138名客戶資金遭盜轉 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1HdE1UUFN2ZVlGNm5sSzRRbnVPQS0wRGxaZWxSXzhIb1dwMXYtT3d3NEVGUlV4OXFiYm53MDJFYnpmZ0szVm5IVmk3M2o1Zw?oc=5>) 

---

📌 **Member personal data**

iThome reports on an incident involving member personal data.

**Reference:** [會員個資 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE5hOU1qRlIzSFl5RkRvM1Rqc18yVThYNzBKVUdrT25pZm1CU0tHRHczeDB3Y0Zuak9RVmg5SjJmc0NvbXYwUHZyQ01hUlJEUHRUdVh1SDdDSEdxMDkzbWtqSGo0Zy1NMXlHNmFBeXZ0bWh1LVFBVXc?oc=5>) 

---

📌 **Anthropic sparks privacy concerns over Claude's reported user-tracking device**

AOL.com reports privacy concerns related to a reported user-tracking device in Anthropic's Claude.

**Reference:** [Anthropic sparks privacy concerns over Claude's reported user-tracking device - AOL.com](<https://news.google.com/rss/articles/CBMiigFBVV95cUxQZmpMOWx1QUdLNHpLNmxEZ0JIN2dGbGQzU1hkWU0tZGlzRFNYcE1raFNKLXEtMTNhZnJKZ0ljc0xWX0FTbTVXX0tBVEhiTFY2XzNzejc1dFpidkVjNDhLRkR3VTN1VFhtTkJNRUM2d3NsM0dBd3dkcGtVdHczMGVTdlF3aUt2U0lHbmc?oc=5>) 

---

📌 **NHG Health - iThome**

iThome reports on NHG Health. No further details are provided in the available headline.

**Reference:** [NHG Health - iThome](<https://news.google.com/rss/articles/CBMiU0FVX3lxTE9IUkR6d0JqNTM0bzVob21UbUp2THpUT2NnU1BmSFlESG1CdUpKYlRHblZ1czhQcWRFNW03eklZM1ptVTdIV1RmSmhwM2Ftd005SDFJ?oc=5>) 

---

📌 **The Cabal group stole data from United States Postal Service**

Xakep reports that threat group The Cabal stole data from the United States Postal Service. No further details are provided in the available headline.

**Reference:** [Группировка The Cabal похитила данные у Почтовой службы США](<https://xakep.ru/2026/12/28/the-cabal-usps>) 

---

📌 **QNAP Publishes 2026 Bounty Program Results, Collaborating with Global Researchers to Deepen Long-Term Partnership - iThome**

iThome reports that QNAP announced results from its 2026 Bounty Program and ongoing collaboration with global security researchers. No further details are provided in the available headline.

**Reference:** [QNAP 公布 2026 年 Bounty Program 成果，攜手全球研究員深化長期協作 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1aWkFYSTZTOVFqOFc4V3FocjIteWItTDNkX2hzUjdlNVl6NUJnNkV2aHBadHdOZjhFankwV3Z4elF6a0lsRWdmN3lXdw?oc=5>) 

---

📌 **Python official test website previously did not verify uploader identity, CPython performance data may be distorted**

iThome reports that Python's official test website did not previously verify uploader identity, meaning CPython performance data could be distorted.

**Reference:** [Python官方測試網站過去未驗證上傳者身分，CPython效能數據可能失真 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0tMWFwZVpvS0lwd0lHdFVfMjBqb2dOQXppRXBDb3JwNDdkTmlBN2J2bDViZmdONFllemZzU29FbG5YQnN3NXBORHNYVWduQQ?oc=5>) 

---

📌 **JVN: GROWI lacks authorization check vulnerability**

JVN reports a vulnerability in GROWI involving a missing authorization check.

**Reference:** [JVN: GROWIにおける権限チェックの欠如の脆弱性](<https://jvn.jp/vu/JVNVU91629745>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261228-1-1798475190769 -->
