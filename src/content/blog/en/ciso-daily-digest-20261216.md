---
title: "CISO Daily Digest: JPCERT Weekly Report 2026-12-16: Multiple vendors affected by vulnerabilities, including confirmed exploitation in Fortinet, Cisco, F5, Microsoft, and AI-related reports (20261216)"
description: "JPCERT/CC's 2026-12-16 weekly report details vulnerabilities across Samba, MongoDB, PaperCut, Citrix NetScaler, Apache, Unbound, Fortinet, Cisco Secure Email Gateway, Atlassian, PowerCMS, Mozilla, WatchGuard, Chrome, Ivanti, SAP, ManageEngine, Shibboleth, F5 BIG-IP APM, .NET Framework, Adobe, and Microsoft, alongside AI threat publications; separate iThome headlines cover NemesIIS activity and a Luxembourg government compromise. iThome items are headline-only with limited detail."
pubDate: 2026-12-16
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## JPCERT Weekly Report 2026-12-16: Multiple vendors affected by vulnerabilities, including confirmed exploitation in Fortinet, Cisco, F5, Microsoft, and AI-related reports

JPCERT/CC's Weekly Report for 2026-12-16 covers 24 security items from December 6–12, including vulnerabilities in Samba, MongoDB, PaperCut NG/MF, Citrix NetScaler, Apache HTTP Server, Unbound, Fortinet products, Cisco Secure Email Gateway, Atlassian products, PowerCMS, Mozilla products, WatchGuard products, Google Chrome, Ivanti, SAP, ManageEngine Applications Manager, Shibboleth Service Provider, F5 BIG-IP Access Policy Manager, .NET Framework, Adobe products, and Microsoft products, plus JPCERT/CC publications on AI-abuse attack infrastructure, AI resource hijacking, and Kimsuky activity.

### 📌CISO Impact

- **Prioritize patching of actively exploited vulnerabilities —** Fortinet confirmed exploitation of CVE-2026-147577, Cisco confirmed exploitation of Secure Email Gateway arbitrary OS command execution, F5 confirmed exploitation of BIG-IP Access Policy Manager remote code execution, and Microsoft's .NET Framework CVE-2026-142748 shows rapid exploitation expansion with domestic organizational reporting; CISOs should apply vendor fixes immediately and verify for signs of compromise.
- **Review AI-related threat reports for defensive context —** JPCERT/CC published analyses on AI-abuse attack infrastructure, attacker AI resource hijacking, and Kimsuky targeting Japanese organizations with phishing emails leading to VBS, BAT, PowerShell, and AnyDesk remote control; security teams should assess whether similar patterns appear in their telemetry and adjust phishing and remote-access controls accordingly.
- **Coordinate broad vendor update cycle across the enterprise —** The report lists 16 vendor or product families requiring updates; CISOs should confirm asset inventory coverage for each listed product, prioritize internet-facing services such as NetScaler, Secure Email Gateway, and BIG-IP APM, and track patch completion through central vulnerability management.

**Reference:** [Weekly Report: Sambaに複数の脆弱性](<https://www.jpcert.or.jp/wr/2026/wr261216.html>)

---

## Active Threats This Week

📌 **NemesIIS Autohunt - iThome**

iThome reports on NemesIIS Autohunt; headline-only coverage with no additional technical details available.

**Reference:** [NemesIIS Autohunt - iThome](<https://news.google.com/rss/articles/CBMiXEFVX3lxTE1paUgzN0VfVVFQVzdudWU5dWxSUVZaV01IN0lmWG9vUVVjZG1mRmpsdDJhMVVDU0lweDRVRDdWQnpLc3NRM3hfa0p2VzN4R0VCZEUyZnp4ekN6eGhM?oc=5>) 

---

📌 **Luxembourg government discloses NemesIIS vulnerability attack; hackers intrude multiple servers and penetrate internal government network - iThome**

iThome reports that the Luxembourg government disclosed a NemesIIS vulnerability attack in which hackers intruded multiple servers and penetrated the government's internal network; no further technical specifics are provided in the headline.

**Reference:** [盧森堡政府揭露遭NemesIIS漏洞攻擊，駭客入侵多臺伺服器並滲透政府內部網路 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5LR3piY3k3U0dTVF8ycWhEci1RUjM4LVp0RW1PcnU0VHFHWlFmTFV2RG5pVURIZ2thVURndWNYWW51c0hId2tNVmNENGR5dw?oc=5>) 

---

📌 **24-Year-Old Oracle24Shell Database Flaw Lets Attackers Run Server Commands Without a Login**

Oracle fixed CVE-2026-127507 in its monthly security update. The flaw in XML DB lets attackers with network access to the database run operating-system commands as the Oracle OS account without authentication or user interaction. Xint discovered the flaw while preparing for Pwn2Own and says the vulnerable code has existed since Oracle Database 9.2.0.1 in 2002. Affected versions include 19.3 to 19.32, 21.3 to 21.24, and 23.4.0 to 23.26.3. Fixed releases are 19.33 or later, 23.26.4 or later, and the December update for 21c. Xint is not aware of any active exploitation, and a U.S. government assessment records none.

**Reference:** [24-Year-Old Oracle24Shell Database Flaw Lets Attackers Run Server Commands Without a Login](<https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html>) 

---

📌 **New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy Disk Data**

ESET reports an Iran-aligned activity cluster it calls Rusty Boots targeted an Israeli construction and device manufacturing company with defense-industry ties in late March 2026. The attackers used RandReaper, a Rust-based UEFI wiper, to overwrite block devices with random data from the RDRAND instruction or, on legacy BIOS systems, rewrite the disk and MBR with zeros. The wiper is unsigned and blocked by UEFI Secure Boot, with no known bypass, and its exact delivery method remains unknown. ESET says the operation appears unsophisticated but could still achieve destructive results under the right circumstances.

**Reference:** [New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy Disk Data](<https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html>) 

---

📌 **Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses**

Apple's iOS 27.3 reintroduced the iCloud Private Relay IP-address leak first fixed in iOS 26.6.1 and macOS 26.6.2 in August 2026. Researchers Talal Haj Bakry and Tommy Mysk call it a regression affecting WebTransport in WebKit, tracked as CVE-2026-65352 with CVSS 4.3. A website may determine a user's real IP address even with Private Relay enabled. Until an official patch, enabling Lockdown Mode disables WebTransport and mitigates the leak.

**Reference:** [Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses](<https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html>) 

---

📌 **Suspected AI Agent Exploits Citrix NetScaler Vulnerabilities**

Reports indicate a suspected AI agent may be leveraging Citrix NetScaler vulnerabilities to conduct rapid attacks. The activity reportedly achieved reconnaissance, configuration theft, and shell establishment within a six-hour window.

**Reference:** [疑似AI代理利用Citrix NetScaler漏洞發動攻擊，6小時內完成偵察、組態竊取及建立Shell - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9rZFltUVk1VE9tTWt4M2tWZzF3enROVjhza0pQUkJwQXZVOWJZRDJXNlFnMU1iZmpHU2pLRjVsRDRaSWl3cW0xdlBpMk5ydw?oc=5>) 

---

📌 **Hackers Compromised 4,300 Internal GitHub Repositories in May 2026**

A reported compromise in May 2026 resulted in the unauthorized access of 4,300 internal GitHub repositories by threat actors.

**Reference:** [В мае 2026 года хакеры скомпрометировали 4300 внутренних репозиториев GitHub](<https://xakep.ru/2026/12/16/github-postmortem>) 

---

📌 **Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs**

Researchers identified a supply chain attack targeting the 'bex-co/bex' repository that exfiltrates secrets via GitHub Actions build logs. Malicious commits, pushed under a maintainer's identity without review, modified CI scripts to harvest credentials and patched the repository's log redactor to allow stolen data to bypass masking. The attack utilized three stages: one involving outbound connections to a remote server, a second that printed encoded secrets directly into public build logs to avoid network detection, and a third that used the organization's GitHub App to push secret-dumping workflows on temporary branches.

**Reference:** [Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs](<https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html>) 

---

📌 **CISA Warns VMware vCenter and OnlyOffice Workspace Vulnerabilities Are Actively Exploited**

U.S. CISA has warned that vulnerabilities in VMware vCenter and OnlyOffice Workspace are under active exploitation.

**Reference:** [美國CISA警告VMware vCenter與OnlyOffice Workspace漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBQcmRkd2pzeUZVSTVFUUd4RTJrMi0ycFF2cXBrU0FWNHh0d1NQX0NuV20yX0cyLVQzT3BIWnk5eEs1ZUxkcUZEWk1YNnVOQQ?oc=5>) 

---

📌 **GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images**

GitLab has patched CVE-2026-151084, a critical Image::ExifTool vulnerability affecting versions 13.20 before 13.68 that could enable arbitrary Perl code execution through specially crafted image metadata. The fix is included in GitLab CE/EE versions 19.6.4, 19.5.11, and 19.4.13 and has been remediated on GitLab.com.

**Reference:** [GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images](<https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html>) 

---

📌 **Google Updates Chrome 159, Patches 236 Vulnerabilities**

Google has released Chrome 159 to address 236 vulnerabilities.

**Reference:** [Google更新Chrome 159，修補236個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8xT2doWXh0Q1gyQVFDNXg3T0dvaHB6TXphRVh1ZC1fQndiZDNhdFdSVVhET3QxSFRJWTJ1RW11bEhEcE56QnlpR1d5TUp5Zw?oc=5>) 

---

📌 **Over 30 S3-Compatible Storage Products Affected by PickBucket Vulnerability, Upload Links Could Be Abused to Steal Private Files**

iThome reports that a PickBucket vulnerability affects more than 30 S3-compatible storage products, where upload links may be abused to steal private files. This is headline-only coverage, so no further technical details are confirmed.

**Reference:** [逾30款S3相容儲存產品存在PickBucket漏洞，上傳連結恐遭濫用竊取私有檔案 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBiRGQwbTZabmhPbWx2OGhJajg2SGhTcW5UTTM5SWIyN1paVnhaVU5tVVFMQm9TN3VGNnF1SnFWT3pYaTZONVlxSW12Y3Vxdw?oc=5>) 

---

📌 **Hackers Exploit CVSS 10.0 SAP NetWeaver Flaw to Target Privileged Accounts**

Threat actors are actively exploiting CVE-2026-120017 (CVSS 10.0), an authentication bypass in the SAML 2.0 Service Provider of SAP NetWeaver AS ABAP and ABAP Platform. Onapsis detected exploitation activity in the second week of December 2026, roughly a month after SAP patched the flaw. The vulnerability stems from missing signature verification on incoming assertions, allowing an unauthenticated attacker with access to the Assertion Consumer Service or an ICF service with SAML 2.0 logon enabled, plus an existing user name, to forge a SAML authentication response and impersonate any ABAP user, including DDIC and SAP\*, potentially leading to full system compromise. Observed requests used automated, purpose-built user agents. Onapsis urges organizations to check for bursts of SAML POST requests to ACS or ICF endpoints, review audit logs for successful logons by privileged accounts, and look for new users, role changes, and unexpected RFC or web service calls.

**Reference:** [Hackers Exploit CVSS 10.0 SAP NetWeaver Flaw to Target Privileged Accounts](<https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html>) 

---

📌 **Rebuild the Planet**

Chainguard co-founder and CEO Dan Lorenc argues that vulnerability discovery and patching cannot keep pace with software supply chain risks, citing widespread silent fixes and backport limitations. He describes Chainguard's effort to build safe-by-design software components, including memory-safe replacements such as challoc, pcre3, libxml3, and Tessera, intended to eliminate whole classes of bugs rather than patch individual CVEs.

**Reference:** [Rebuild the planet](<https://thehackernews.com/2026/12/rebuild-planet.html>) 

---

📌 **Flawed Signatures Let Researchers Recover 678 Bitcoin Taproot Private Keys That Held 103 BTC**

Researchers recovered 678 Bitcoin Taproot private keys controlling roughly 102.83 BTC after identifying a predictable nonce pattern in nearly 310 million Taproot signatures. Ledger separately disclosed a firmware flaw in versions older than 2.6.0 whose random-number function returned values with the same six-bit zero suffix, though neither report confirms the keys originated from Ledger devices. Users who sent Bitcoin from affected Taproot accounts should update to version 2.6.0 and move funds to a new recovery phrase or different account, since updating alone does not protect previously exposed keys.

**Reference:** [Flawed Signatures Let Researchers Recover 678 Bitcoin Taproot Private Keys That Held 103 BTC](<https://thehackernews.com/2026/12/flawed-signatures-let-researchers.html>) 

---

📌 **'SoftSeal' Flaw Let Hackers Spoof 100+ Brands via Microsoft 365**

Dark Reading reports that a SoftSeal flaw enabled attackers to spoof more than 100 brands through Microsoft 365. Impact details were not included in the headline-only source; customers should treat brand impersonation via Microsoft 365 as a potential phishing vector pending full disclosure.

**Reference:** ['SoftSeal' Flaw Let Hackers Spoof 100+ Brands via Microsoft 365](<https://www.darkreading.com/perimeter/softseal-flaw-hackers-spoof-100-brands-microsoft-365>) 

---

📌 **Apple Releases iOS and iPadOS 27.3, Patches 137 Vulnerabilities**

iThome reports that Apple released iOS and iPadOS 27.3, addressing 137 vulnerabilities. No specific vulnerability details or exploitation status were provided in the headline-only source; customers should apply the update once available and review Apple's security advisories for affected components.

**Reference:** [Apple發布iOS與iPadOS 27.3版，修補137個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5ZMG9YTVFTckJwUUZKRmVoX2Z3ZzFFTExfUWVHLWtuTExjSTNSRGlTRVdncUQyN0NkeU1UaVBLczZNc0lZQ2Z4VFhpVlVwQQ?oc=5>) 

---

📌 **Countershift - iThome**

iThome reports a story headlined Countershift.

**Reference:** [Countershift - iThome](<https://news.google.com/rss/articles/CBMiVkFVX3lxTFBjZWtESlJ6M21ydHhOMWtPZXJnRHBySEZubm56UFA5dVRGZEN4d01FS2dGeHNoLVNoMXUxQUk5b2hBY1lBZG04Ym5xZXFEdlVZWEZTNjRR?oc=5>) 

---

📌 **Trend Micro discloses attack exploiting NemesIIS vulnerability, partner portal credentials exposed**

iThome reports that Trend Micro disclosed an attack exploiting the NemesIIS vulnerability, with credentials for its partner portal exposed.

**Reference:** [趨勢科技揭露遭遇利用NemesIIS漏洞的攻擊，合作夥伴入口網站帳密外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA1X2hUTUVWNnM2dm5UNWFlS3o1bEJyMDFYclhxS1ZCeENrY0VhbEdsYWlZeHcxSFV5VDJwY2tNdEdnTVFrdEdPYzQ3bTh3QQ?oc=5>) 

---

📌 **Suspected ransomware attack at Paris Bizet Hospital forces cancellation of about 150 surgeries, paper-based fallback activated**

iThome reports that Paris Bizet Hospital in France is suspected of suffering a ransomware attack, forcing about 150 surgeries to be canceled and prompting the hospital to switch to paper-based operations.

**Reference:** [法國巴黎Bizet醫院疑遭勒索軟體攻擊，約150臺手術被迫取消，院方啟動紙本替代作業 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAyYXlpTkFUWm9GUzR4WUllN19Wb2g0OFp5Y09zdjJ6ZTgtLW9VLVFBa3RXMkhocGVWYzlPNl82dml4SjFiWmZEaUJfTjB2dw?oc=5>) 

---

📌 **Singapore government parking management system exploited via ARTEX attack, exposing login configuration and API authorization flaws, with full AI penetration testing planned**

iThome reports that attackers exploited Singapore's government parking management system through an ARTEX attack, exposing deficiencies in login configuration and API authorization; authorities plan to introduce AI penetration testing across the board.

**Reference:** [新加坡政府停車管理系統遭人利用ARTEX攻擊，揭露登入設定與API授權兩大缺失，未來將全面導入AI滲透測試 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8ybDlwNVRZbDA1VUhHX29mcjZzR0ZaUEhDeVNQVlh5ZzN2UXIzaFg1YnFHeWw0dzcwY1I0a01QS0cwQTl3d2wzOWY2YmlOUQ?oc=5>) 

---

📌 **Multiple government agencies including NASA breached by hackers using AI tools through NemesIIS vulnerability**

iThome reports that multiple government agencies, including NASA, were breached by hackers using AI tools, with the NemesIIS vulnerability serving as the entry point.

**Reference:** [包含NASA在內的多個政府機關遭駭客利用AI工具入侵，破口是NemesIIS漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9xd3BSazg0eHgzR1psNnMwZ0puamJfUi1ORE9yS1RScndLdjM0aWpDRDJBYXg5b1pJS2c0VDVZbUlack14cjdHMWtDTXl3QQ?oc=5>) 

---

📌 **Agentic Attack on German Engine Diagnostics Rapidly Infects Supply Chain**

Dark Reading reports that an agentic attack targeting German engine diagnostics rapidly spread through the supply chain.

**Reference:** [Agentic Attack on German Engine Diagnostics Rapidly Infects Supply Chain](<https://www.darkreading.com/cyber-risk/agentic-attack-german-engine-diagnostics-supply-chain>) 

---

📌 **Critical Fortinet RCE vulnerability already being exploited in attacks**

Xakep reports a critical remote code execution vulnerability in Fortinet products is actively being exploited. The headline indicates CVE-2026-147577, but no further technical details, affected products, patches, or customer impact are provided in the available source.

**Reference:** [Критическая RCE-уязвимость в продуктах Fortinet уже используется в атаках](<https://xakep.ru/2026/12/15/cve-2026-147577>) 

---

📌 **CSBC API website accessed without authorization; external connections suspended**

iThome reports that unauthorized access to CSBC's API website led to an emergency suspension of external connections. No further details about the attacker, data exposure, or remediation timeline are available from the headline.

**Reference:** [台船API網站遭駭客未經授權存取，緊急暫停對外連線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE84YWtua0V4NnNyOHdISVE0SUZSeHF4eXhBcnY2VktZOFBNRV9FRWpMQnBOek1SUFV2U1pyUS1RVDlmNzlpQXhweWZGdlNHUQ?oc=5>) 

---

📌 **Law enforcement seizes control of ransomware group Chaos websites**

Xakep reports that law enforcement agencies have taken control of websites operated by the Chaos ransomware group. No additional details on arrests, infrastructure, or impact on victims are provided in the available source.

**Reference:** [Правоохранители захватили контроль над сайтами вымогательской группировки Chaos](<https://xakep.ru/2026/12/16/checkmate>) 

---

📌 **Kryptos Logic's Ties to Intellexa Reveals Scope of Spyware Ecosystem**

Reporting indicates that connections between Kryptos Logic and the Intellexa ecosystem have highlighted the broader scale of specialized spyware operations.

**Reference:** [Kryptos Logic's Ties to Intellexa Reveals Scope of Spyware Ecosystem](<https://www.darkreading.com/threat-intelligence/kryptos-logics-ties-intellexa-reveals-scope-spyware-ecosystem>) 

---

📌 **White House Mandates Federal Agencies to Audit External IT and OT Systems Within 30 Days Amid AI-Driven Threat Concerns**

In response to increasing cyber threats amplified by artificial intelligence, the White House has directed U.S. federal civilian agencies to complete an inventory of their external-facing IT and OT systems within a 30-day period.

**Reference:** [因應AI助長網路攻擊威脅，美國白宮要求聯邦文職機關30天內盤點對外IT及OT系統 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBJUjg0dkQ4a3Y0Y1lvbURtS0g1MUttenRzcV9TVHpQZnZ2MkVna0tmUllZZmhYbktibkhsMjdybGpGcGQzZWRMQllJa1MtQQ?oc=5>) 

---

📌 **Researchers Publicize iOS Sandbox Escape Zero-Day Vulnerability Due to Delayed Apple Patching**

Security researchers have disclosed a zero-day vulnerability capable of escaping the iOS sandbox, following delays in Apple's remediation efforts.

**Reference:** [蘋果遲未修補，研究人員公開iOS沙箱逃逸零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5tU3lrM0VXd1hDYWdCRmh5WUNqZnZheTg3b1BjZ1A0dUVvRDNJdG1pRElkb3ZCVXJkaVI3QWRxUm4zaDV1QUl1V1RIN0V5dw?oc=5>) 

---

📌 **16 malicious Open VSX extensions impersonating Solidity tools spread trojans via Ethereum smart contracts**

iThome reports that 16 malicious Open VSX extensions impersonate Solidity tools and distribute trojans through Ethereum smart contracts.

**Reference:** [16個Open VSX惡意延伸套件假冒Solidity工具，利用以太坊智慧合約散布木馬 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5NMlItR1FRNmFUTzFPalhheWdpTWh1MFRCUUhVVDFBb014NWRTTVF2OWd4amRkbmtwMGM3SWNISGR5TEZpek82SmIzU3RPdw?oc=5>) 

---

📌 **Cloudflare shuts down 1.1.1.1 in Belgium due to requirement to block pirate sites**

Xakep reports that Cloudflare is ceasing 1.1.1.1 operations in Belgium after being required to block pirate sites.

**Reference:** [Cloudflare прекращает работу 1.1.1.1 в Бельгии из-за требования блокировать пиратские сайты](<https://xakep.ru/2026/12/16/cloudflare-belgium>) 

---

📌 **Oracle releases December routine update patching over 280 security vulnerabilities**

iThome reports that Oracle's December routine update patches more than 280 security vulnerabilities.

**Reference:** [Oracle發布12月例行更新，修補逾280個資安漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA4a1dXODMtLXlNRHNGM2M5R3R4NE9tbnJIRGpvTXlUeFc0cjRrWWpYU2JsY3Y4MGRCaHN1ek1wcENpbTFQdHBFR3ExdVJMUQ?oc=5>) 

---

📌 **NIST updates privacy framework to make privacy easier**

Dark Reading reports that NIST has updated its privacy framework to help organizations manage privacy risks more effectively.

**Reference:** [Privacy Is Hard. NIST Updates Framework to Make It Easier](<https://www.darkreading.com/data-privacy/privacy-hard-nist-update-framework-help>) 

---

📌 **JVN updates Apache Tomcat vulnerabilities**

JVN reports an update concerning Apache Tomcat vulnerabilities dated December 15, 2026.

**Reference:** [JVN: Apache Tomcatの脆弱性に関するアップデート（2026年12月15日）](<https://jvn.jp/vu/JVNVU92029921>) 

---

📌 **JVN reports CISA ICS and ICS Medical Advisory**

JVN reports a CISA ICS Advisory and ICS Medical Advisory dated December 15, 2026.

**Reference:** [JVN: CISA ICS Advisory / ICS Medical Advisory（2026年12月15日）](<https://jvn.jp/vu/JVNVU92950774>) 

---

📌 **GOVCERT.LU reports via iThome**

GOVCERT.LU has provided information via iThome regarding recent cybersecurity developments.

**Reference:** [GOVCERT.LU - iThome](<https://news.google.com/rss/articles/CBMiUkFVX3lxTE9pNm1MQmFRenNyYWNTRWZQYXRIbDN3ZmpLdmVwekJIYTZtOEE5Rkk0Wm9FV1ZtODVYVlpsaWxzMzVmZUZqeWZNYUlpaktMcHh0T0E?oc=5>) 

---

📌 **Multiple Vulnerabilities in HiRDB**

Several vulnerabilities have been identified within the HiRDB database management system.

**Reference:** [Multiple Vulnerabilities in HiRDB](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047495.html>) 

---

📌 **Multiple Vulnerabilities in HiRDB**

Additional vulnerabilities have been reported affecting the HiRDB database management system.

**Reference:** [Multiple Vulnerabilities in HiRDB](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047496.html>) 

---

📌 **iThome Security Alert**

iThome published a security alert headline. No article details were provided beyond the headline.

**Reference:** [資安快訊 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTFBrOWI2bWdScGkzdkN3U2FPVzdWUFhVdzZHNjd4all4dmxyOHpoNC1pNGJ0a0twTTBRWThmWEZBWjBLN01WXzI1Um9UT1ZSeVpmVUUyQ0dfajZXLTRBbGhEZ0dTNDRZbTlCTEgxbS1mMVlIRUpUNlE?oc=5>) 

---

📌 **Trojan that can do everything and gamer hackers backdoor: Five unusual malware samples from Solar 4RAYS investigations**

Xakep reported on Solar 4RAYS investigations highlighting five unusual malware samples, including an all-capable trojan and a backdoor attributed to gamer hackers.

**Reference:** [Троян, который умеет все, и бэкдор от хакеров-геймеров. Пять необычных вредоносов из расследований Solar 4RAYS](<https://xakep.ru/2026/12/16/4rays>) 

---

📌 **Anthropic tip leads to arrest over Claude threat to San Antonio synagogue - MLQ.ai**

MLQ.ai reported that an Anthropic tip led to an arrest over a Claude-related threat targeting a San Antonio synagogue.

**Reference:** [Anthropic tip leads to arrest over Claude threat to San Antonio synagogue - MLQ.ai](<https://news.google.com/rss/articles/CBMimgFBVV95cUxQLUtoNTF0R1RicGgwdkdkWWxYNm9GVWVDaTlHTTQzc2ZFX0hFMVptTnV6X0F1N3VlX0ZrZVNheVItVEVUQms2OWplcVh2bzFNZkJkUG95VVE4Y2xqVVNWUjVLa3BBdW56aDFvTDBsWGxEUm5EYWZKUUhFSGs1aFZUSk0wNkZJWTRZZ1lxd0dubENzNVRDYjd5Nk1B?oc=5>) 

---

📌 **Security guidelines from iThome**

iThome reports on security guidelines without providing further details in the headline.

**Reference:** [資安指引 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTFBUelN2NVlZQl92bmJiVURkUGp3NTRQcVRkdEp0S0JaUHBsakNfak15OF9HWnFHNkJEODVKRWxiZERlOER4ZVQzaGtHUnFWTWRqQzZMWVFqMUxZcHZpQUJIZUVEU0tqeW5HcTdyY0UtS25kSk9SOGc?oc=5>) 

---

📌 **AI Attack Tools are Making Margin Calls on Tech Debt**

Krebs on Security reports that AI attack tools are increasing pressure on organizations' technical debt.

**Reference:** [AI Attack Tools are Making Margin Calls on Tech Debt](<https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt>) 

---

📌 **Taiwan Futures Exchange revises futures merchants' security inspection mechanism, strengthening three security protection requirements**

iThome reports that the Taiwan Futures Exchange has revised its security inspection mechanism for futures merchants and strengthened three security protection requirements.

**Reference:** [臺灣期交所修訂期貨商資安檢查機制，強化三項資安防護要求 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1GMVZxSkFubDgxZlA4NkpSWFdJcTJpZDVRX1ZOaFlPRFN0ank0S2hscWxHbnZqT0JtZ0s3Ynl6SUFxRmtaSkpLV3JmdmxHZw?oc=5>) 

---

📌 **JVN: OS Command Injection Vulnerability in Multiple Versions of SmartOS**

JVN reports an OS command injection vulnerability affecting multiple versions of SmartOS. Full advisory details were not included in the headline-only source.

**Reference:** [JVN: SmartOSの複数のバージョンにおけるOSコマンドインジェクションの脆弱性](<https://jvn.jp/vu/JVNVU91150771>) 

---

📌 **JVN: Multiple Vulnerabilities Affecting ADTRAN and SmartRouters in SmartOS**

JVN reports multiple vulnerabilities affecting ADTRAN and SmartRouters in SmartOS. Full advisory details were not included in the headline-only source.

**Reference:** [JVN: SmartOSにおけるADTRANおよびSmartRGルーターに影響を与える複数の脆弱性](<https://jvn.jp/vu/JVNVU91554235>) 

---

📌 **JVN: Heap-Based Buffer Overflow Vulnerability in MediaTek WiFi AP Driver**

JVN reports a heap-based buffer overflow vulnerability in the MediaTek WiFi AP driver. Full advisory details were not included in the headline-only source.

**Reference:** [JVN: MediaTek WiFi APドライバにおけるヒープベースのバッファオーバーフローの脆弱性](<https://jvn.jp/vu/JVNVU90965513>) 

---

📌 **Operation Winter SHIELD - iThome**

iThome reports on Operation Winter SHIELD.

**Reference:** [Operation Winter SHIELD - iThome](<https://news.google.com/rss/articles/CBMiZEFVX3lxTE1Hcl9CdkRIOEJmeDVvRGtidG9aUHFIMWlGWDBUMFVjSWtoQUpTcFRwd2RQalhFUzFXOXJKNHdXejBYUDc4X0pLSE1SdHN4Y0FBY1puSHRPTGYzdk1MYnR5ODBhYkE?oc=5>) 

---

📌 **Pre-signature upload link - iThome**

iThome reports on pre-signature upload links.

**Reference:** [預簽章上傳連結 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxOajMwQTVOdl8zTlVTYVk3SU55SjBYckZ1aHhFVWVrSEU2ZXItYTRuSkI1bzllVmx3TDdGbEpBTFRxUUNFQkp3WC1ycGRyek9INC1SSkVaSWItTVpGNDJtN3Y3RzB3Vk1GMHhKdG42aUxxSHRCMjdUMldzX0Rwb3g3ZU5YU3JPSHNjbGFOSE13QnZIc1JiTXJkd093?oc=5>) 

---

📌 **North America proposes stronger power industry supply chain security rules, requiring ongoing risk assessment after equipment deployment - iThome**

iThome reports that North America is considering stronger cybersecurity regulations for the power industry supply chain, requiring continued risk assessment even after equipment is deployed.

**Reference:** [北美擬強化電力產業供應鏈資安規範，設備部署後仍須定期評估風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5LTHMtS1NCeW9kbXR0bHRuRjkwMVZodnhEaUduWHl5MTd1bnJsUUxzNm4yWEQzNl9xZmJVbUo1R1RvOFJybkZ1Z0lSM29UQQ?oc=5>) 

---

📌 **Vulnerability in JP1/File Transmission Server/FTP**

A vulnerability has been reported in the JP1/File Transmission Server/FTP component. The specific nature and impact of this flaw are not detailed in the headline.

**Reference:** [Vulnerability in JP1/File Transmission Server/FTP](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047500.html>) 

---

📌 **Vulnerability in JP1/File Transmission Server/FTP**

A vulnerability has been reported in the JP1/File Transmission Server/FTP component. The specific nature and impact of this flaw are not detailed in the headline.

**Reference:** [Vulnerability in JP1/File Transmission Server/FTP](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047501.html>) 

---

📌 **Multiple Vulnerabilities in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management**

Multiple vulnerabilities have been identified affecting JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager, and JP1/Integrated Management. The technical details regarding these flaws remain undisclosed in the initial report.

**Reference:** [Multiple Vulnerabilities in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047502.html>) 

---

📌 **OS Command Injection Vulnerability in HiRDB**

JVN reports an OS Command Injection vulnerability in HiRDB. RSS headline only; no additional technical details are available.

**Reference:** [OS Command Injection Vulnerability in HiRDB](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047494.html>) 

---

📌 **EU Considering Common Authentication Mechanism for AI Agents to Prepare Government Digital Services - iThome**

iThome reports that the EU is studying a common identity authentication mechanism for AI agents for government digital services. RSS headline only; no additional details are available.

**Reference:** [歐盟研議AI代理人共通身分驗證機制，為政府數位服務做好迎接AI代理人的準備 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBXU0taSUxiOW5XeDBhaHNmaE5fNV9BRjBHUXlwbmNZRGs2ZEZFSE9EN2VHLVhpOEVaaHFrdzZTaEN4RDVtcTcyeTlGNVVPdw?oc=5>) 

---

📌 **ISC2 Survey Finds AI Can Accelerate Security Incident Handling but Increases Manual Verification Burden - iThome**

iThome reports on an ISC2 survey finding that AI accelerates security incident handling while increasing manual verification burden. RSS headline only; no additional details are available.

**Reference:** [ISC2調查揭AI雖能加速資安事件處理，卻也增加人工驗證負擔 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4yVmhxUVY4ZHI3Q19SczVLS05oRXBtb1VSRDlOaVZ1VHZYdGhWTDdLZHpGYWFsR280U3pzM0N5WEZuLUJvUlE4QXNKcnBqdw?oc=5>) 

---

📌 **Vulnerability in JP1/IT Desktop Management 2**

Hitachi JP1/IT Desktop Management 2 is reported as affected by a vulnerability, according to JVN database headline coverage.

**Reference:** [Vulnerability in JP1/IT Desktop Management 2](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047512.html>) 

---

📌 **Vulnerability in JP1/Automatic Job Management System 3 - View**

Hitachi JP1/Automatic Job Management System 3 View is reported as affected by a vulnerability, according to JVN database headline coverage.

**Reference:** [Vulnerability in JP1/Automatic Job Management System 3 - View](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047513.html>) 

---

📌 **Vulnerability in JP1 Products**

Hitachi JP1 products are reported as affected by a vulnerability, according to JVN database headline coverage.

**Reference:** [Vulnerability in JP1 Products](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047514.html>) 

---

📌 **Multiple Vulnerabilities in HiRDB**

JVN/JVN iPedia reports multiple vulnerabilities in HiRDB. Full advisory details are not included in the headline-only source.

**Reference:** [Multiple Vulnerabilities in HiRDB](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047493.html>) 

---

📌 **Security Protection Gap - iThome**

iThome reports on a security protection gap. Full article details are not included in the headline-only source.

**Reference:** [資安防護落差 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNNWNsV2hIUEhDU2V6ZnpDQ3BKdzdPakc4eURXY3FPNGJ1RHBjTjEta1dldmk2UFV2bW5SaGFlQ2NLOGtBQTFZYkp5dnB3bzlpajFrV2FmVmRmNTJxOXZTSmxUZ0tOWHFlYWkzRVRYYWJUbmlSam5McjFvTl9PUk1Eb3I5Z1dkM0J3ZTFuQmFR?oc=5>) 

<!-- ciso-revision:ciso-20261216-1-1797445531707 -->
