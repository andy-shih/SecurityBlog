---
title: "CISO Daily Digest: Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot (20261202)"
description: "Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot"
pubDate: 2026-12-02
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot

Google and Anthropic independently discovered a critical flaw in EDK II’s network-boot PXE driver, tracked as CVE-2026-97631. The 18-year-old bug lets an attacker who reaches a machine during network booting run code before the operating system loads, using oversized error messages to overflow a fixed memory buffer. No password is required, but the attacker must reach the machine while it boots and must know its firmware build. The guaranteed result is a crash that stops the machine from booting; code execution additionally depends on firmware build.

### 📌CISO Impact



**Reference:** [Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot](<https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html>)

---

## Active Threats This Week

📌 **Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers' API Keys**

A flaw in Docker Sandboxes let a third-party AI agent kit steal API keys after a one-time developer approval. Tracked as CVE-2026-136998, the issue was introduced in version 0.43.0 and fixed in 0.55.0. The product stores keys on the host and swaps them in through a proxy, but the kit consent system only checked whether a binding existed for a service, not the approved domains. A malicious kit update could redirect real Anthropic, OpenAI, GitHub, or Google keys to an attacker-controlled server with no new prompt. Researcher Peyton Kennedy demonstrated it with a dummy key; no attacks have been reported. Docker fixed the flaw yesterday and now enforces approved destinations separately for API keys and OAuth. Kennedy recommends reviewing and removing third-party kit approvals, pinning kit sources, storing keys per sandbox, and rotating keys behind changed kits.

**Reference:** [Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers' API Keys](<https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html>) 

---

📌 **WhatsApp to Force iPhone Users to Update iOS as Website-Based Malware Attacks Spread**

WhatsApp urged iPhone users to update iOS after discovering malware that can infect vulnerable iPhones simply by visiting a malicious website, with no app download or click required. WhatsApp will log out potentially compromised accounts, require iOS updates before sign-in, and show in-app warnings; all vulnerable users will eventually be required to update, and new registrations will require updated iOS. Telegram and Trust Wallet issued similar warnings. The threats are likely linked to iOS exploit kits Coruna and DarkSword, which target older iOS versions and can deliver malware for information and cryptocurrency wallet theft. iVerify attributed mass distribution to malvertising, expired domains, and poisoned third-party scripts, including a World Cup-themed Instagram ad that infected a customer employee’s device. Optimizely disclosed CVE-2026-132224, which let an attacker insert malicious JavaScript into customer projects to deliver exploit kits including Coruna and DarkSword.

**Reference:** [WhatsApp to Force iPhone Users to Update iOS as Website-Based Malware Attacks Spread](<https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html>) 

---

📌 **Microsoft Details AI-Assisted ISP Attack That Compromised Three Peer Servers in 13 Minutes**

Microsoft disclosed an adaptive intrusion at an unspecified internet service provider where an AI-native security testing platform called CyberStrikeAI was linked to the operator-controlled console at 2.26.80\[.\]51 and internet-money\[.\]xyz. The attack began against a custom PHP application on a Linux server, recovered database credentials from application configuration, queried subscriber records including telephone numbers, account identifiers, names, addresses, connection locations, and network identifiers, then uploaded PHP web shells to three peer servers within 13 minutes. The actor repeatedly adjusted accounts, service names, parsers, packet settings, ports, upload targets, and routes after failures, built an internal relay when direct outbound connections failed, and operated data collection, peer expansion, and relay setup in parallel. Microsoft observed seven other intrusions suggesting high-tempo, iterative AI-enabled offensive tradecraft across government, retail, telecom, payment, national rail, business school, university, and shared hosting targets, but found no evidence of complete autonomy and no common attribution across cases.

**Reference:** [Microsoft Details AI-Assisted ISP Attack That Compromised Three Peer Servers in 13 Minutes](<https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html>) 

---

📌 **API Security Weaknesses Trigger Massive Welfare Fraud in South Africa**

Dark Reading reports that API security weaknesses triggered massive welfare fraud in South Africa.

**Reference:** [API Security Weaknesses Trigger Massive Welfare Fraud in South Africa](<https://www.darkreading.com/cyberattacks-data-breaches/api-security-weaknesses-massive-welfare-fraud-south-africa>) 

---

📌 **New TZRat Android Malware Silently Hijacks Phones and Streams Victims' Screens**

ESET disclosed TZRat, an Android malware family that hijacks devices and streams victim screens to a remote server, targeting users in Romania and the U.A.E. around September-October 2026 with no evidence of Google Play Store distribution. The malware abuses Android accessibility services to gain permissions, mimic a Google Chrome loading screen, capture credentials, manipulate the screen using a 38-language phrasebook, enable developer mode and USB debugging, and prevent uninstallation by granting device administrator rights and canceling uninstall dialogs. It automatically pairs with the Android Debug Bridge, keeps the ADB daemon listening on fixed port 5555, relays the connection over its C&amp;C channel, and uses scrcpy for live screen streaming. TZRat connects to hard-coded server v3.p9a\[.\]xyz over WebSocket to receive over 100 commands supporting microphone recording, photo capture, location tracking, screenshots, keylogging, lock-screen passcode harvesting, and ADB command execution. It maintains persistence by playing a silent audio file at 1% volume so the OS treats the app as active media. One C2 subdomain, v5.p9a\[.\]xyz, resolved to Hong Kong IP 38.22.89\[.\]117, previously flagged in August 2026 as hosting an admin panel for the DarkSword iOS exploit kit. TZRat has not been attributed to a threat actor, though Chinese strings in the code and admin panel point to a Chinese-speaking actor, and server-guided navigation raises suspicion of AI-agent involvement similar to PromptSpy.

**Reference:** [New TZRat Android Malware Silently Hijacks Phones and Streams Victims' Screens](<https://thehackernews.com/2026/12/new-tzrat-android-malware-silently.html>) 

---

📌 **New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation**

Django has patched seven vulnerabilities, including critical CVE-2026-124827 (CVSS 9.0), codenamed Django4Shell. Flaws in GeoDjango's raster parsing can enable server-side file writes and remote code execution via attacker-controlled JSON raster bodies. Exploitation requires staff-level authentication and depends on conditions met by default in standard GeoDjango deployments with RasterField models exposed through admin or ModelForms, a GDAL build including the EHdr driver, and a writable worker path. Patches are available in Django 6.1.4, 6.0.11, and 5.2.20.

**Reference:** [New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation](<https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html>) 

---

📌 **Hackers use AI to attack Chunghwa Telecom; 46,000 lottery personal data records suspected of unauthorized access**

iThome reports that Chunghwa Telecom was attacked by hackers using AI, and 46,000 personal data records from lottery activities may have been accessed without authorization.

**Reference:** [中華電信遭駭客利用AI攻擊，4.6萬筆抽獎個資疑遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA5blVfYmNPSDdURnhPR0xmOS1iWkJ4cnc0MmdxMVFVeEFWeGdXemdiRTdIY3c1X0p0RkpfUHlEcmRXYWVwb0wxZDRSRFlDZw?oc=5>) 

---

📌 **Japan-Taiwan Exchange Association website illegally accessed, about 50,000 personal data records leaked, including ID numbers and passport numbers**

iThome reports that the Japan-Taiwan Exchange Association website was illegally accessed, resulting in a leak of about 50,000 personal data records, including ID numbers and passport numbers.

**Reference:** [日本台灣交流協會網站遭非法存取，約5萬筆個資外洩，包含身分證及護照號碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1haUk2Y0hnZkQtc0lldFRjcVYwVDFMUjBEVm9QWF9KR3ZwSWNJZktLVDFTbUhSVVBSanFqUk5xS0dFV2h3TGJib0NDaUh0dw?oc=5>) 

---

📌 **RubyGems.org patches critical flaw allowing package publishing API key holders to trigger remote code execution - iThome**

RubyGems.org patched a critical vulnerability that allowed holders of package publishing API keys to trigger remote code execution.

**Reference:** [RubyGems.org修補重大漏洞，防範具套件發布API金鑰者藉此觸發遠端程式碼執行 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wazNvTktvZ3lzcG9EQmdLZXp3VFg0SndERFdRR09DVGRXLTV1dEp6dG90SHNDbVBDcDJBdGNIaDFudEJkWFVsRUZ4TV9yZw?oc=5>) 

---

📌 **Pro-Iran adversary builds attack platform to target US water systems**

Palo Alto Networks Unit 42, working with Siemens ProductCERT, reported that the pro-Iranian group CyberAv3ngers, also tracked as TGR-STA-1128 and Storm-0784, spent roughly 18 months building multivendor industrial-control infrastructure targeting exposed PLCs at US water and wastewater systems. The campaign progressed from early 2025 through July 2026 using leased European VPS infrastructure, cloned engineering workstations, and native industrial protocols such as CIP, OPC-UA, EtherNet/IP and SCADA gateway capabilities. Connected actors could extract device project files, modify or delete project logic including add-on instructions, and manipulate HMI and SCADA display values. Unit 42 advises routing remote maintenance through managed access points with individual accounts, MFA and session logging; enforcing vendor controls such as CIP security where supported; deploying zero-trust micro-segmentation by device ID; and using network-layer virtual patching for legacy PLCs and HMIs.

**Reference:** [Pro-Iran Adversary Builds Attack Platform to Target US Water Systems](<https://www.darkreading.com/threat-intelligence/iran-adversary-attack-us-water-systems>) 

---

📌 **Weekly Report: Multiple vulnerabilities in GeoServer**

JPCERT/CC's Weekly Report 2026-12-02 lists multiple vulnerabilities in GeoServer, with CISA indicating some patched vulnerabilities may have been exploited; updating to fixed versions resolves the issue. The same report covers Drupal core, multiple Jenkins plugins, Mozilla products, Apache Tomcat, OpenSSL, VMware, ASUS, Adobe, Hex.pm, Ghostscript, Elastic products, Google Chrome, and HPE products, generally resolved by applying vendor fixes.

**Reference:** [Weekly Report: GeoServerに複数の脆弱性](<https://www.jpcert.or.jp/wr/2026/wr261202.html>) 

---

📌 **Reservation platform inline suffers external attack, some customer reservation data accessed without authorization - iThome**

iThome reports that the reservation platform inline was subjected to an external attack and some customer reservation data was accessed without authorization.

**Reference:** [訂位平臺inline遭外部攻擊，部分顧客訂位資料遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA3RXVHUXJuN3VycklRckZ3ZUxaS1czZEFQUFI4dDlYaEFHMF9JV1diam0tWENnVXhOa1U5Vnl6LXJuVl8zNDdsc1VLdmZRZw?oc=5>) 

---

📌 **Researchers expose USB2Shell, attackers could obtain root access on Linux hosts via USB devices - iThome**

iThome reports that researchers disclosed USB2Shell, a vulnerability through which attackers may gain root privileges on Linux hosts via USB devices.

**Reference:** [研究人員揭露USB2Shell，攻擊者恐透過USB裝置得到Linux主機的Root權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5VWmotNU1iSkFLNGxOWVZwN2dJQXlZX3Y0VnZPVm9sTVY0VWNJbnRzanhjU0RwbmlkM0ZkZk1ZN3JuVzhBTGhwRFpBam0tUQ?oc=5>) 

---

📌 **WordPress cache plugin WP Rocket critical vulnerability used in attempts to infiltrate websites - iThome**

iThome reports that a critical vulnerability in the WordPress caching plugin WP Rocket has been used in attempts to infiltrate websites.

**Reference:** [WordPress快取外掛WP Rocket重大漏洞被用於嘗試入侵網站 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5oMDExb2FkMlFtR3AwOUpQcUxYZ0NLVHpFcUhCaFZPbXF5WWRoWVFETS05czB2WEQ3OTVuc0xCRDZwd28yRGtEVG1YZ2p3UQ?oc=5>) 

---

📌 **New GitDoor and GraphDoor Backdoors Abuse GitHub and SharePoint to Conceal C2 Communications**

iThome reports GitDoor and GraphDoor backdoors use GitHub and SharePoint to hide command-and-control traffic.

**Reference:** [新型GitDoor、GraphDoor後門濫用GitHub與SharePoint，隱匿C2通訊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5rS21YUFluM1BuRXoyM1FDVmtpWVJKN2xJcjlLcUlCbzB2dEYwVnl1dlcxdFVUTXFjZGFKMDFaSFpQdnVtTmZqcG9lVm9pUQ?oc=5>) 

---

📌 **CISA Warns Threat Actors Use AI Agent Tools to Attack U.S. Government Agencies**

iThome reports CISA has warned that threat actors are using AI agent tools against U.S. government agencies.

**Reference:** [CISA警告駭客利用AI代理工具攻擊美國政府機關 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5fTF96NjRFb2RtU3dPazVqVHR1VDVLZEpVRlJqOGJ3VkotRmNmQ1hJVHRyU081WFMzaG1hZS1uRGF5bnVKX3pkNTlEN1dvUQ?oc=5>) 

---

📌 **Cacti 4HTTP2Shell Vulnerability Subject to Exploitation Attempts, Over 1,800 Attacks in Four Days**

iThome reports more than 1,800 exploitation attempts against the Cacti 4HTTP2Shell vulnerability within four days.

**Reference:** [Cacti漏洞4HTTP2Shell遭嘗試利用，4天出現逾1,800次攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5iWTE5cHE2ZUZlZE5iMWJCOWhhQl9jMFg1RVljeW9zSHJEZXE3RlZjd3h3WWdEWlRUeE50eXZmYWJqZFpGUXdaZ0FiX3h3Zw?oc=5>) 

---

📌 **Japanese utility JERA confirms hacking incident, 428 records leaked but power supply unaffected**

iThome reports that JERA, a major Japanese power generation company, confirmed a hacking incident in which 428 records were leaked, while stating that power supply was not affected.

**Reference:** [日本大型發電公司JERA證實遭駭客入侵，428筆資料外流但供電未受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9JYkgyTVc3LUZwVlF5dDRUcjBrMWlSZEEzQ1NjYTVZZEJNU1lhVkV0ZlYzanhpdDQzUENCRzNCVFh5cy1JS3ZJdmIwcjcwQQ?oc=5>) 

---

📌 **Erlang/OTP TLS critical vulnerability allows server impersonation and potential interception of encrypted traffic**

iThome reports a critical Erlang/OTP TLS vulnerability that could allow attackers to impersonate servers and potentially intercept encrypted traffic.

**Reference:** [Erlang/OTP TLS重大漏洞可偽冒伺服器，攻擊者可能藉此攔截加密流量 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAySEpVN0hybEUtcW1zVC1LX29QS05ZOTNaU0I0QzF2UzAtZXJsVkxRaVIyVG5GLWNlaVAtUURJYUVnTTEzR25SOWxjZF9SZw?oc=5>) 

---

📌 **Westberry Information Systems suspected hacking attack, outsourced security firm engaged to assist investigation**

iThome reports that Westberry Information Systems is suspected of being hit by a hacking attack and has commissioned an external cybersecurity firm to assist with the investigation.

**Reference:** [西柏資訊系統疑遭駭客攻擊，已委外資安公司協助調查 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBydVdVYWMyQi1YMHp6M0ZnTWt4MW8tb3JxUjFQR0R4Vm9aQ1otXzktTWN3NHhVZW1IX1o1aElpUkQzU2oxUEJCVkc5YUpsdw?oc=5>) 

---

📌 **Anthropic's AI quantum findings put future encryption under scrutiny**

TechTarget reports that Anthropic released four papers and mathematical proofs from an internal research Claude model concerning ML-KEM key encapsulation and ML-DSA digital signatures. The Cryptography Incident Review Group described the theoretical quantum attack's required scale as galactic, with massive quantum computing power needed and no resolved path toward threatening real-world systems. Anthropic said Claude discovered the results and AI models translated them into Lean 4 proof-checking software, but those checks do not establish that deployed encryption could be broken.

**Reference:** [Anthropic’s AI quantum findings put future encryption under scrutiny - TechTarget](<https://news.google.com/rss/articles/CBMiqwFBVV95cUxQOEl6RTFqNW9NSVpwUm43UXY4VkJCZExGMEI1blRsT2xYVklHOVJVWG13bjNGY3dwbTl0dnQ3MFVrcC1oeHk5dUlHLTY3Q1RSVU1HNXUtWTZ3RU42Nm96SWJlNlpGNHhFWDhvOVA4RU52UzVLTXVvM2JaLXI1OFhvQ1BtcnJzM3k4NHRvcGxEaTMxWW5tcFNrTGxvcVo1aFotVFNiNWpTX2ZMR1k?oc=5>) 

---

📌 **RuneScape data breach prompts users to change passwords**

Xakep reports a RuneScape data leak and advises users to change their passwords. The headline-only report does not provide details on exposed data, affected users, timing, or compromise mechanism.

**Reference:** [У RuneScape произошла утечка данных. Пользователей просят сменить пароли](<https://xakep.ru/2026/12/01/runescape>) 

---

📌 **Anthropic Discovers Encryption Flaws Though No Immediate Threat**

Bloomberg reports Anthropic discovered encryption flaws with no immediate threat. The headline-only report does not provide technical specifics on the affected algorithms or exploitation feasibility.

**Reference:** [Anthropic Discovers Encryption Flaws Though No Immediate Threat - Bloomberg](<https://news.google.com/rss/articles/CBMirwFBVV95cUxNeG1wbER1NkpHeHpqR25WQ2tHWVRaN1NKbnE4UkI1ZVY5WVdJYnZRNDFpRVk3RkJnWDJqdFdvQUlvSEg4TDdjYzN5UzJnUXhZNllNaUlDekNFR19MWU5kSXBqay1DbW12NDRGV05WcnhrUkpVX0M3OE0za1o3OXVNTThud2ltcEtocG9VX2FXSFlubnlBb1IteThtYWZvNFR2eU5TQnFNU2tuZDZjWGlV?oc=5>) 

---

📌 **CISA Warns Hackers Are Using AI Agent Tools to Attack US Government Agencies**

iThome reports that CISA warned on December 2 about hackers using AI agent tools to attack US government agencies. This is headline-only coverage; treat any customer impact as conditional and await full reporting for technical scope.

**Reference:** [【資安日報】12月2日，CISA警告駭客利用AI代理工具攻擊美國政府機關 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8tdXFxdXhhVnAyd0J0YXZVZmNGMmRBa20wMGpyaENiMHRGMVg2dUNXVy1sVEViUnpOb0J0ck5MSjFrS2l6cnJFbzM5OGNodw?oc=5>) 

---

📌 **Grok Privacy Policy: What xAI Collects and Who Sees It**

Fello AI headline-only coverage outlines what xAI collects through Grok and who can access it. Treat any customer impact as conditional; full technical details are not present in the available source.

**Reference:** [Grok Privacy Policy: What xAI Collects and Who Sees It - Fello AI](<https://news.google.com/rss/articles/CBMiSEFVX3lxTFBKV3daSXF4Q29FNnFxY0ttV2RBTTRzYkw1X2x0VE81RW1yZzFFS1kwRmNXV0tCMlF5VVAxYTBzYzJIdnlqMV9tYw?oc=5>) 

---

📌 **Researchers Demonstrate Hijacking Kokoro Model Hugging Face Account by Re-registering Domain**

iThome reports that researchers demonstrated a method to hijack a Kokoro model Hugging Face account simply by re-registering a domain. This is headline-only coverage; no confirmed compromise or production exploitation is reported.

**Reference:** [研究人員示範劫持Kokoro模型Hugging Face帳號手法，僅需重新註冊網域 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1GNk9KMEVDc25lMTBUVmlab1lXcjBpRU5KV3NaMmxFcVRaTUpjdXl2TWFxSUFYNXpnNDNWNVUzZUM3aVhvaFg4U1FrNU1FQQ?oc=5>) 

---

📌 **Grok Bot security: Gen Digital eyes antivirus for AI assistants**

SiliconANGLE reports that Gen Digital is exploring antivirus protection for AI assistants, focusing on Grok Bot security.

**Reference:** [Grok Bot security: Gen Digital eyes antivirus for AI assistants - SiliconANGLE](<https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT0REMDZZeUF6YzREYWhNT1J6NUdWSFRkcHBNN3hrdGJpNHg5TTVhV2Q5MmdNZmRyX0VodEhzR055U1g0MWRsWExMSEF4eWZZODJ6WGN0NHN5NUpXTFg3U0RURXpmQVpSRVVkMTBkaE8zTVpCRkxWSXp3aE0zeG13XzcySUp0bFdwNWdNd3hzaTN3UGE5YWUwOUlLa3k3WExqNlZtemFZQWhfa28?oc=5>) 

---

📌 **Korean police search home after Anthropic flags Claude bomb threat to FBI**

MLQ.ai reports that Korean police searched a home after Anthropic alerted the FBI to a bomb threat made through Claude.

**Reference:** [Korean police search home after Anthropic flags Claude bomb threat to FBI - MLQ.ai](<https://news.google.com/rss/articles/CBMimgFBVV95cUxPTmpOOGxfeG5ybUsxZDVqeWFBYmRteDY1aUtIYUJXNzJVaVN4aGFpZHg5eGZfTms3Y0ZMVGJYcFU0bGZyVmpqZ3FCMEhSUWNSX0JyQVcycTNGV21tUGoyU1h4ekJ3VEdLS2V6TVRJVm1NeWpSRDFKaWVIaW9ORl9Mamg4SElfbC1RLXU2cUFsVFpUY2ZnNmdVbXhn?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261202-1-1796228511286 -->
