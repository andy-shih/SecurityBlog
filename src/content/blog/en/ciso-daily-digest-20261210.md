---
title: "CISO Daily Digest: Linux Bug Enables Sandbox Escape in Claude Cowork (20261210)"
description: "Critical vulnerabilities and active exploitations affecting Linux sandboxing, NemesIIS web servers, and Cisco email security gateways."
pubDate: 2026-12-10
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Linux Bug Enables Sandbox Escape in Claude Cowork

A vulnerability in the Linux operating system has been reported to allow for sandbox escapes within the Claude Cowork environment. The flaw enables processes that are intended to be isolated from the host system to bypass these security boundaries.

While the specific mechanism of the escape is linked to Linux kernel or subsystem behavior, the impact allows for potential lateral movement or unauthorized access to the underlying host from within the restricted environment.

Security researchers are monitoring how this bug facilitates the transition from a sandboxed application to broader system access, highlighting the risks of containerized or sandboxed workloads on shared Linux infrastructure.

### 📌CISO Impact

- **Email Gateway Integrity —** The active exploitation of CVE-2026-131530 highlights the risk of unauthenticated remote code execution at the root level via email headers. Organizations using Cisco Secure Email Gateway must prioritize updating the Anti-Spam engine to prevent total system compromise.
- **Sandbox Security Reliability —** The reported Linux sandbox escape in Claude Cowork underscores that isolation mechanisms are not infallible. Defenders should implement defense-in-depth to mitigate the impact if a containerized or sandboxed process breaches its boundary.
- **Rapid Vulnerability Proliferation —** The scale of the NemesIIS exploitation, impacting thousands of organizations, demonstrates the speed at which web server vulnerabilities can spread. Rapid patching and asset visibility are essential to minimize the window of exposure.

**Reference:** [Linux Bug Enables Sandbox Escape in Claude Cowork](<https://www.darkreading.com/vulnerabilities-threats/linux-bug-sandbox-escape-claude-cowork>)

---

## Active Threats This Week

📌 **NemesIIS Vulnerability Attacks Rapidly Expanding, Affecting Over 2,200 Hosts and 2,000 Organizations**

Exploitation of the NemesIIS vulnerability is expanding significantly, with reports indicating that more than 2,200 hosts and 2,000 organizations have already been impacted.

**Reference:** [NemesIIS漏洞攻擊活動迅速擴大，已波及逾2,200臺主機，逾2,000個組織受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4zR1l3amk3QXFzMHlvc0ZlWFo4SnRhUGZiN1AwVjMwaUEzaE1vV2l3b3hFUm81ajJrRnpNRVREMDV4emlhcXdxcV8zUkN5dw?oc=5>) 

---

📌 **Hackers Exploit Cisco Secure Email Gateway Flaw That Can Grant Full Root Access**

Attackers are actively exploiting a critical vulnerability in the Anti-Spam engine of Cisco AsyncOS Software for Cisco Secure Email Gateway. Tracked as CVE-2026-131530, the flaw stems from insufficient protections in the email header parsing logic. An unauthenticated, remote attacker can send a specially crafted email containing arbitrary code in SMTP headers to execute commands with root privileges on the underlying operating system. Although the CVSS score is 6.5, Cisco has assigned a Critical Security Impact Rating (SIR) because the vulnerability involves a chain of weaknesses that enables full privilege escalation. The flaw affects both physical and virtual instances of the Cisco Secure Email Gateway, regardless of how the device is configured. Secure Email and Web Manager and Secure Web Appliance are not affected. Cisco has released updates to block the attack chain in all licensed and supported AsyncOS Software releases using Anti-Spam engine version 3.13.3-118 or later. While customers using Cisco Secure Email Cloud Gateway are already protected through standard upgrades, users of on-premises hardware or virtual appliances must ensure the Anti-Spam engine is updated. Notably, updating the engine does not require a full product restart, but manual intervention is necessary for those who have disabled automatic updates.

**Reference:** [Hackers Exploit Cisco Secure Email Gateway Flaw That Can Grant Full Root Access](<https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html>) 

---

📌 **JPCERT/CC warns of .NET Framework remote code execution vulnerability (CVE-2026-142748)**

JPCERT/CC warns that Microsoft disclosed CVE-2026-142748, an authenticated remote code execution vulnerability in .NET Framework versions 3.5 through 4.8.1 when ASP.NET is enabled. JPCERT/CC reports that exploitation has rapidly expanded since December 9, 2026, with public exploit code reportedly repurposed for attacks attempting web shell installation, ASP.NET machineKey theft, and ransomware deployment on IIS servers. Microsoft published security updates; affected systems should be patched and rebooted, with internet-facing systems prioritized. JPCERT/CC also advises checking access logs, process execution history, and file changes for signs of compromise, and considering machineKey and credential changes if compromise cannot be ruled out.

**Reference:** [注意喚起: .NET Frameworkにおけるリモートコード実行が可能な脆弱性（CVE-2026-142748）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260039.html>) 

---

📌 **CrowdStrike warns NemesIIS exploitation is spreading globally as attackers steal ASP.NET machine keys**

iThome reports CrowdStrike issued a warning about widespread NemesIIS exploitation globally, with attackers using the vulnerability to steal ASP.NET machine keys.

**Reference:** [CrowdStrike示警NemesIIS漏洞利用肆虐全球，駭客藉此竊取ASP.NET機器金鑰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5hbGlDMmwwV0Z3eEhXS3BvWnFWRXNfNUFQcDhkN2tMMzhsU0lnTXpuMnhtcWZzeDltelJvR0RRell5azc0YUttUHN0VUdwZw?oc=5>) 

---

📌 **Glucose monitor bugs could open door to fatal overdoses**

Dark Reading reports vulnerabilities in glucose monitors from Sibionics and Sinocare could enable fatal overdoses, noting both vendors encrypted communications but left encryption keys hardcoded in application code and sensor firmware.

**Reference:** [Glucose Monitor Bugs Could Open Door to Fatal Overdoses](<https://www.darkreading.com/vulnerabilities-threats/glucose-monitor-bugs-fatal-overdoses>) 

---

📌 **Hackers exploit Microsoft Exchange zero-day vulnerability**

Russian news outlet Xakep reports that hackers are actively exploiting a zero-day vulnerability in Microsoft Exchange.

**Reference:** [Хакеры эксплуатируют 0-day-уязвимость в Microsoft Exchange](<https://xakep.ru/2026/12/09/exchange-0-day>) 

---

📌 **Russia-Linked Caspian Raven Hackers Target 36 Entities in Cyber Espionage Campaign**

Check Point Research disclosed a Russia-aligned cyber espionage campaign tracked as Caspian Raven targeting energy, defense, government, and aviation organizations across Central Asia, the Caucasus, South Asia, and Ukraine. The actor has targeted Kazakhstan, Uzbekistan, Armenia, Azerbaijan, Georgia, and Türkiye since October 2026. It uses password spraying, spear-phishing with malicious Word VBA macros, reverse SSH tunnels, Cloudflare Tunnel, Plink, Omnispray Scanner, and EWS Mailbox Downloader to access Microsoft Exchange mailboxes and distribute follow-on phishing. Confirmed data exfiltration was detected in two cases in Kazakhstan; three machines were infected in Uzbekistan and one computer was compromised in Armenia without established exfiltration. The campaign also scanned Fortinet FortiGate firewalls, SSL-VPN gateways, IP cameras, and targeted a Pakistan power market operator VPN, a Bangladeshi defense organization’s Microsoft 365 accounts, and Bhutan government VPN services. Thirty-six targets were discovered between April and early November 2026.

**Reference:** [Russia-Linked Caspian Raven Hackers Target 36 Entities in Cyber Espionage Campaign](<https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html>) 

---

📌 **Over 34,000 Exchange Server Instances Globally Exposed to Zero-Day Vulnerability Threat, Including 559 in Taiwan**

iThome reports via Google News RSS that more than 34,000 Exchange Server instances worldwide are exposed to a zero-day vulnerability threat, with 559 instances in Taiwan.

**Reference:** [全球逾3.4萬臺執行個體暴露於Exchange Server零時差漏洞威脅，臺灣也有559臺 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE55VHRHeUJXdW1CclYtSlFoeFV1MGcwU1QtTERrTjhOOUJNclUtS29zWWd5aEE5UXR0dWRrOGt6RFBXNWVVNWxIdEtja1RNUQ?oc=5>) 

---

📌 **PAL CLOSET E-commerce Platform Breached, Leaking Approximately 9.6 Million Member Records**

The e-commerce platform PAL CLOSET, operated by 3COINS, has reportedly suffered a data breach resulting in the exposure of approximately 9.6 million member records.

**Reference:** [3COINS營運商PAL電商平臺PAL CLOSET遭駭，外洩約960萬筆會員資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBCRU9jUVhEOERRTlRIa3ZZVzdZX0M4U0ZGb3kyWnIybnJYSVgzajVKZFFYVU5kU0lwZ3ZuZzZCWUNoajZiNk10dmRFeG1Kdw?oc=5>) 

---

📌 **Vulnerability Alert: OS Command Injection in Movable Type (CVE-2026-125615)**

A critical OS command injection vulnerability, identified as CVE-2026-125615, has been disclosed in Movable Type. Six Apart reported that the flaw could allow a remote attacker to execute arbitrary OS commands. Exploitation of this vulnerability has already been observed in the wild. The vulnerability affects various versions including Movable Type 9.3.1 and earlier, 9.0.11 and earlier, 8.8.7 and earlier, and Movable Type Premium versions 9.3.1, 9.0.11, and 2.19 and earlier. Additionally, PowerCMS, a product based on Movable Type, is also impacted. While the Movable Type Cloud version was patched during maintenance on December 1, 2026, users of on-premises software are urged to update to the latest security releases (9.3.2, 9.0.12, or 8.8.8) or remove the 'mt-wizard.cgi' file as a temporary mitigation.

**Reference:** [注意喚起: Movable TypeにおけるOSコマンドインジェクションの脆弱性（CVE-2026-125615）に関する注意喚起  \(更新\)](<https://www.jpcert.or.jp/at/2026/at260036.html>) 

---

📌 **Hackers Use Fake CAPTCHAs to Weaponize OpenCode AI Coding Agent**

Microsoft has detailed a 'ClickFix' campaign that utilizes fake reCAPTCHA prompts to trick cryptocurrency users into executing malicious PowerShell commands. Once a user pastes the command into the Windows Run dialog, an installer is downloaded that installs a malicious 'PDF Viewer' browser extension on Chromium-based browsers. This extension is capable of stealing cookies, browsing history, screenshots, and form data, while also injecting attacker-controlled JavaScript into web pages. Concurrently, the attack deploys a PowerShell task runner that leverages the legitimate OpenCode AI coding agent. The attacker provides malicious prompts to the local AI agent via a tasking JSON file, allowing for the execution of unauthorized local device operations on a periodic basis.

**Reference:** [Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs](<https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html>) 

---

📌 **CISA Warns of Active Exploitation of Six Vulnerabilities Including NemesIIS**

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has issued a warning regarding the active exploitation of six vulnerabilities, including those affecting NemesIIS. Organizations are advised to review their systems for these specific flaws to mitigate potential unauthorized access or service disruption.

**Reference:** [美國CISA警告NemesIIS等6個漏洞遭到積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5UOERsRzl2UTd3QU5JQktISlFyYlNJU1JjeHZBblZVS04tMTBYUWpMRGtqaC1HcUVhM2JCbm94d3dqOVpYYUk2M2xnZzBVdw?oc=5>) 

---

📌 **Bitkey Reports Data Leak Affecting 8,708 Customers**

Wallet manufacturer Bitkey has disclosed a data breach involving the information of 8,708 clients. The company reported the leak following an investigation into the unauthorized exposure of customer data.

**Reference:** [Производитель кошельков Bitkey сообщил об утечке данных 8 708 клиентов](<https://xakep.ru/2026/12/09/bitkey-data-leak>) 

---

📌 **Fortra Confirms Cobalt Strike Disruption Was the Result of a Cyberattack**

Fortra has confirmed that the recent disruption affecting Cobalt Strike was caused by a cyberattack. The incident impacted the availability or functionality of the tool, which is widely used for adversary simulation and penetration testing.

**Reference:** [Fortra Confirms Cobalt Strike Disruption Was a Cyberattack](<https://www.darkreading.com/cyberattacks-data-breaches/fortra-confirms-cobalt-strike-disruption-cyberattack>) 

---

📌 **SANS warns of gaps defending ICS environments against AI attacks, nearly 60% of respondents observe adaptive malware attempting to evade detection**

SANS warns that defenses for industrial control environments still have gaps against AI attacks, with nearly 60% of respondents observing adaptive malware attempting to evade detection.

**Reference:** [SANS示警工控環境防禦AI攻擊仍有缺口，近六成受訪者觀測到企圖規避偵測的自適應惡意程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAybDhLLXFfMWNwOE5Fd3g1UnU2UllKSlNzdnZSZWEyd1huNjBrOUJtdFllRFJJV2hfc2lkMGE3dDJYUkIzU0tmcXp4UWNKUQ?oc=5>) 

---

📌 **JPCERT/CC Eyes: Attacker exploitation of AI resources**

JPCERT/CC reports that since September 2026 attackers have abused compromised cloud credentials and server access to misuse AI services, including Amazon Bedrock and Claude Code, driving costs and potentially using hijacked resources to attack other organizations. Investigation of 330 attack-source servers found LLM service configurations for providers including DeepSeek, AWS, Google, Anthropic, Alibaba Cloud, OpenAI, Azure, Xiaomi, and StepFun, though configuration presence alone does not confirm actual use or stolen credentials. Attackers also scanned internet-accessible AI resources such as Ollama, Dolphin, Gradio, Heretic, ComfyUI, and Open WebUI. JPCERT/CC has not confirmed AI-enabled zero-day exploitation in these cases but urges organizations to secure AI server exposure, credentials, least-privilege permissions, and monitoring for abnormal usage and costs.

**Reference:** [お知らせ：JPCERT/CC Eyes「攻撃者によるAIリソースの悪用」](<https://blogs.jpcert.or.jp/ja/2026/12/ai_resource_hijacking.html>) 

---

📌 **Security Alert: Major Microsoft ASP.NET vulnerability triggers attack wave; Chen Xin Data detects over 45 organizations and 80 devices targeted**

A major Microsoft ASP.NET vulnerability has triggered an attack wave, with Chen Xin Data detecting attack attempts against more than 45 organizations and 80 devices.

**Reference:** [【資安警訊】Microsoft ASP.NET 重大漏洞爆發攻擊潮！中芯數據偵測逾45 個組織、80 台設備遭攻擊嘗試 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5BZ08tWmM1ck9lTXZzTFJpQ0lqblBpcERMeGE1eEdlVzZWcDdZQzhUTUcydVZYQkRDclpqcWZUa0VIUjFTc0RCcFJFbw?oc=5>) 

---

📌 **HashiCorp Security Incident Extends to Cloud as HCP Terraform Faces Unauthorized Access and Service Suspension**

iThome reports that the HashiCorp security incident has extended to the cloud, with unauthorized access to HCP Terraform leading to a service suspension. This is RSS headline-only coverage; no technical details, confirmed victim count, or service restoration timeline were provided in the source. Organizations using HCP Terraform should treat this as an active disruption and monitor HashiCorp advisories for remediation guidance.

**Reference:** [HashiCorp資安事件延燒至雲端，HCP Terraform遭未經授權存取並暫停服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1BNGVjeWF3aGVwbjlObld5cXdodThFMnE5ZTNHd3hlbXBmLV9IT2RQM3M5Mk1UN2tJa0lGc2dqdmRUZ1pzS1h2N2RkdHJzQQ?oc=5>) 

---

📌 **Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups**

The Hacker News reports that Apache HTTP Server version 2.4.72 fixes a critical HTTP/2 vulnerability, tracked as CVE-2026-137827, which can corrupt heap memory and potentially lead to remote code execution. The flaw affects servers running versions 2.4.17 through 2.4.71 that have HTTP/2 enabled and perform reverse DNS lookups, such as through Require host or HostnameLookups On. Neither behavior is enabled by default. No public exploit code or confirmed attacks were reported at the time of writing. Apache recommends upgrading to 2.4.72 and notes that disabling HTTP/2 alone does not substitute for the patch because the release addresses 13 other security flaws.

**Reference:** [Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups](<https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html>) 

---

📌 **JPCERT/CC Eyes: Long-Term Response Challenges Revealed by Tracking AI Abuse Attack Infrastructure**

JPCERT/CC reports that attackers using Agentic Offensive Framework servers conduct high-tempo intrusions against organizations worldwide, frequently switching attack vectors and abandoning infrastructure within two to three days. The activity has been observed since at least May 2026 across multiple countries, with Japan among the targets but not the sole focus. Attackers exploit known vulnerabilities, misconfigured management interfaces and APIs, brute-force authentication, webshells, Mimikatz, and credential theft. JPCERT/CC notes that victim-reported intelligence often arrives after the infrastructure is already inactive, making traditional takedown approaches less effective. The organization requests that organizations with relevant IOCs or confirmed targeting contact JPCERT/CC directly.

**Reference:** [お知らせ：JPCERT/CC Eyes「AI悪用攻撃インフラの追跡から見えた長期的対処の課題について」](<https://blogs.jpcert.or.jp/ja/2026/12/midterm_report_aof_attacks.html>) 

---

📌 **Censys finds more than 139,000 end-of-support Exchange servers exposed to public internet, potentially at risk from zero-day vulnerabilities**

iThome reports that Censys identified over 139,000 unsupported Exchange servers exposed on the public internet, making them potentially vulnerable to zero-day threats.

**Reference:** [Censys發現全球逾13.9萬臺已終止支援的舊版Exchange Server暴露於公開網路，可能受零時差漏洞威脅 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5fQnpzaHd0YUtqck8zdEJVQXBYbmMxRWxuTXd6RFE4cWNvVl9KdVVvZVJGeW9jd1VsbkRoX2lGUmR5LTFrNnVNNy02VWpFQQ?oc=5>) 

---

📌 **FBI warns NemesIIS vulnerability being rapidly exploited, recommends temporarily taking offline IIS servers that cannot be patched immediately**

iThome reports that the FBI warned the NemesIIS vulnerability is being quickly exploited and advised IIS servers unable to be patched immediately to be temporarily taken offline.

**Reference:** [FBI示警NemesIIS漏洞遭迅速利用，建議無法即時修補的IIS伺服器暫時下線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1EMVZRZDlmSzQ1N29yYk8wSnFNTG1iWklXZE8tWXNwdDdUTy1zcTJjQjZyQ2hZSk5McVR0TExGYmRPWllfNWRQc3pqdFdkdw?oc=5>) 

---

📌 **Microsoft releases Windows 10 Extended Security Updates, strengthening PowerShell remote management security**

iThome reports that Microsoft released Windows 10 Extended Security Updates to strengthen security mechanisms for PowerShell remote management.

**Reference:** [微軟發布Windows 10延伸安全性更新，強化PowerShell遠端管理安全機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9ZX2hPM2tzUkFrb2RudFFXMUhZVnVZS1JCMzFPRWFKQ0xqY3RNZW1zQUdQS3JJTlRLUnNwS0t1NkVIWnJ5Y3RKdUgwekM1dw?oc=5>) 

---

📌 **G.Skill website compromised to spread malware**

Xakep reports that the G.Skill website was compromised and used to distribute malware.

**Reference:** [Сайт G.Skill взломали для распространения малвари](<https://xakep.ru/2026/12/09/g-skill-site-malware>) 

---

📌 **Mirai botnet marks 10 years and remains dominant in IoT attacks, with camera-targeted attacks rising nearly 15-fold**

iThome reports that the Mirai botnet continues to dominate IoT attacks a decade after its emergence, with attacks targeting network cameras increasing nearly 15 times.

**Reference:** [殭屍網路Mirai問世10年仍主導IoT攻擊，針對網路攝影機的攻擊增至近15倍 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBOdkxnVkpyRGktZk5uSUJrMWhDRDFTUW9UbFhEUTZFcmZSYm5WUWZnQWxPaEF0b203dzJfWkxSVTMwdF9yc3B5TTZsaWdudw?oc=5>) 

---

📌 **Microsoft fixes more than 1,300 vulnerabilities in final Patch Tuesday of 2026**

Xakep reports that Microsoft addressed over 1,300 vulnerabilities during the last Patch Tuesday of 2026.

**Reference:** [Microsoft исправила более 1300 уязвимостей в рамках последнего «вторника обновлений» 2026 года](<https://xakep.ru/2026/12/10/december-2026-patches>) 

---

📌 **Microsoft patches Windows IIS2Bleed vulnerability, researchers warn of potential remote code execution and underestimated severity - iThome**

Microsoft has patched a Windows vulnerability tracked as IIS2Bleed, which researchers warn could lead to remote code execution and whose severity may have been underestimated.

**Reference:** [微軟修補Windows漏洞iis2bleed，研究人員警告恐導致遠端程式碼執行，嚴重程度遭低估 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5uckU2WHk3cHlwTFNBUmZXbG9HdkVWLXJvNXhtWnRmSG1YekphTGk0TWNpN1V1WHhtWHRFUUd5QmhJVnFEQ3Z0dFZ4dWtwQQ?oc=5>) 

---

📌 **The Hacker's Toolkit Is Already on Your Endpoints — This Webinar Shows How to Spot It**

Bitdefender and Cyentia Institute analyzed 8.4 million security events and 2.9 billion tool executions across more than 5,500 organizations, finding living-off-the-land binaries in 84% of attacks while malicious use remains a small fraction of everyday legitimate activity. A webinar featuring Wade Baker of Cyentia Institute and Martin Zugec of Bitdefender will cover how to distinguish trusted IT tool abuse from routine administration and prioritize high-risk behaviors.

**Reference:** [The Hacker's Toolkit Is Already on Your Endpoints — This Webinar Shows How to Spot It](<https://thehackernews.com/2026/12/the-hackers-toolkit-is-already-on-your.html>) 

---

📌 **Bank of England enlists major financial institution CEOs to drive four resilience priorities, with AI security threats and cryptographic agility as key focuses - iThome**

The Bank of England is working with chief executives of major financial institutions on four resilience workstreams, emphasizing AI security threats and cryptographic agility.

**Reference:** [英國央行找來各大金融機構CEO推動四大韌性工作，AI資安威脅和密碼敏捷性都是重點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5wWlJYeG04UUp1XzUxbzY0d1NhcVoxTjBFMHR6LXpmYjdsdFdNVDZoendMQzZCQlBfOGItcEZObmVJbzU3OUdaRXlBUnJtdw?oc=5>) 

---

📌 **'Dolos' AI Attack Hides Malicious Instructions Inside Images**

Dark Reading reports that the 'Dolos' AI attack conceals malicious instructions inside images, potentially targeting AI systems that process visual inputs.

**Reference:** ['Dolos' AI Attack Hides Malicious Instructions Inside Images](<https://www.darkreading.com/cyberattacks-data-breaches/dolos-ai-attack-malicious-instructions-images>) 

---

📌 **JVN: Multiple Lenovo tablets use known test keys in Android Verified Boot functionality**

JVN reports that multiple Lenovo tablets use known test keys directly in their Android Verified Boot functionality.

**Reference:** [JVN: 複数のLenovo製タブレットのAndroid Verified Boot機能において既知のテスト用鍵がそのまま使用されている問題](<https://jvn.jp/jp/JVN33436631>) 

---

📌 **Ministry of Health and Welfare unveils four major layouts for healthcare security resilience transformation, ensuring continuous hospital operations even if hacked and offline for four weeks - iThome**

iThome reports that Taiwan's Ministry of Health and Welfare has outlined four major layouts for healthcare security resilience transformation to keep hospitals operating during cyber incidents.

**Reference:** [衛福部揭醫療資安韌性轉型4大布局，就算醫院遭駭停機4周、也要能持續營運 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5kcVUzUnd4b1REc25KOVg1eXNnUzYtVnNpYnNyN1RHbmgzSEhPTGRER0ZFdTc4WFYycWZlWS1YTjFZYUxZd0toX1FtQ1V3QQ?oc=5>) 

---

📌 **JVN: Use-after-free vulnerability in KEYENCE KV STUDIO and KV REPLAY VIEWER**

JVN reports a use-after-free vulnerability affecting KEYENCE KV STUDIO and KV REPLAY VIEWER.

**Reference:** [JVN: キーエンス製KV STUDIOおよびKV REPLAY VIEWERにおける解放済みメモリ使用の脆弱性](<https://jvn.jp/vu/JVNVU90818181>) 

---

📌 **JVN: Multiple vulnerabilities in KEYENCE VT STUDIO**

JVN reports multiple vulnerabilities affecting KEYENCE VT STUDIO.

**Reference:** [JVN: キーエンス製VT STUDIOにおける複数の脆弱性](<https://jvn.jp/vu/JVNVU96566295>) 

---

📌 **JVN: Improper restriction of XML external entity reference (XXE) vulnerability in multiple KEYENCE products**

JVN reports an improper restriction of XML external entity reference (XXE) vulnerability affecting multiple KEYENCE products.

**Reference:** [JVN: キーエンス製複数製品におけるXML外部エンティティ参照（XXE）の不適切な制限の脆弱性](<https://jvn.jp/vu/JVNVU98062224>) 

---

📌 **Anthropic updates Claude's policies to prevent breaking encryption amid cybersecurity concerns**

ET Enterprise AI reports that Anthropic has updated Claude's policies to prevent breaking encryption amid cybersecurity concerns. The report does not provide further technical details or confirm any specific incident.

**Reference:** [Anthropic updates Claude's policies to prevent breaking encryption amid cybersecurity concerns - ET Enterprise AI](<https://news.google.com/rss/articles/CBMi-wFBVV95cUxNdloybU8tNF9aUmpnWi1lXzZraXN6OVJrRm9adktjdjR0QnJReHV0M3JlbFFzcGV2VUdQdmtCemNNM3p1SERGbHRqUW40cDdReTdtR1FkTm93WnpUcVpYb0hPWXdydlBiNGh4TUdVR1NGRy1INnpodTZxSTJkNTFKb1I4YVpHc1pxT2NLY3lzREE3Mk5WODFMZDdDR09RZlFaSlRoWG5rNXpNQlNCR2JGZGI1ZTl2TUpoTi1aOGhmVi1kVUsteWpuSVVGS01ja1Z2MDd2SlFuWTdQUTR2UkFoNG1HamEwR0FqTzJ2MzFxd0U5YUE2V2hmTHJvMA?oc=5>) 

---

📌 **AI-driven attack exposes over one million personal records; Hudson Rock credential-leak intelligence identifies potential attack entry points**

iThome reports an AI-driven attack exposing more than one million personal records, with Hudson Rock credential-leak intelligence used to identify potential attack entry points. The report does not identify confirmed victims, affected organizations, or exploited vulnerabilities.

**Reference:** [AI 網攻逾百萬筆個資外洩，Hudson Rock 憑證外洩情資揪出潛在攻擊入口 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE91WjZlM1hVTUNUeW8tVi1mZ2pBVmpPSG5FRktnWFNtYnlJcnlmQnVkVEZDNHB6VUplanV0ZzlUazh2dW9PN3dNZUNzcw?oc=5>) 

---

📌 **Terraform Cloud**

iThome publishes a story on Terraform Cloud. No additional article text is available in the RSS feed, so specific details about the reported incident or advisory cannot be summarized.

**Reference:** [Terraform Cloud - iThome](<https://news.google.com/rss/articles/CBMiWkFVX3lxTFBVUDllUHh1Z2I2X0p1NEF2Wnh4aFkwZ3I3WkhqOUxFd3FNdDAtT01mSk1mWXJ4c3gyOVVPT3NaMW5mNFpBMXUwYlM0RUdpR0JMeDJ4dmJXdW1Edw?oc=5>) 

---

📌 **Australia Issues First Penalty Regarding Social Media Age Limits, TikTok Suspected of Failing to Provide Investigative Documents**

Australian authorities have issued their first fine related to social media age limit enforcement. Reports indicate TikTok may have failed to comply with requests to provide specific documents necessary for an ongoing investigation.

**Reference:** [澳洲社群媒體年齡限制首度開罰，TikTok疑未依要求提供調查文件 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1BaXJGZVFOLV9KOXlpVFNsVFpsM3dOSHNOQldDZTktcnBFdUtEWUJoTjRGeUxXb0ZGSkx3VVY5QUl2ejZleTVoU1JqR1ZOUQ?oc=5>) 

---

📌 **Smashing Security Podcast #496: Did a Router Manufacturer Compromise Its Own Customers?**

The latest Smashing Security podcast discusses concerns regarding a router manufacturer and whether its actions or vulnerabilities effectively compromised its user base.

**Reference:** [Smashing Security podcast #496: Did a router maker just burgle its own customers?](<https://grahamcluley.com/smashing-security-podcast-496>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261210-1-1796920983742 -->
