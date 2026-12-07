---
title: "CISO Daily Digest: New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available (20261207)"
description: "New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available"
pubDate: 2026-12-07
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available

Attackers are actively exploiting CVE-2026-145693, a cross-site scripting vulnerability in Outlook Web Access on on-premises Microsoft Exchange Server Subscription Edition at any update level. Microsoft said exploitation has been detected; Exchange Online is not affected. A specially crafted email can run malicious JavaScript in the reader's webmail session under certain interaction conditions, potentially letting script read or send mail as the victim. The attacker does not need their own account, and Microsoft has not disclosed exact interaction requirements beyond opening the message.

There is no patch yet. Microsoft has re-enabled the same temporary mitigation it first deployed for CVE-2026-42897 in May, with a permanent update promised without a date. Servers on the June 2026 update or later receive it automatically through the Exchange Emergency Mitigation Service if enabled; older builds cannot retrieve mitigation files released since July. Administrators were told to remove this protection after installing the July security update, and some may have blocked its re-application, so mitigation state must be checked server by server using Get-ExchangeServer or the Exchange Health Checker.

The mitigation is temporary and has known side effects, including broken calendar printing, missing inline images, HTTP 500 errors on published calendars, and unhealthy OWACalendar.Proxy health checks. It also does not protect Internet Explorer or Edge IE mode. Exchange Server 2016 and 2019 will not receive a fix and should be considered permanently vulnerable. Microsoft did not name victims, sectors, or regions. Gregory Lesnewich of Proofpoint reported the flaw; prior attacks on this interface were linked by Proofpoint to TA488/Void Blizzard, but neither company has tied any group to the new activity.

### 📌CISO Impact



**Reference:** [New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available](<https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html>)

---

## Active Threats This Week

📌 **ODEN Information expands ISARA and Sectigo technology portfolio to seize digital trust opportunities amid early quantum-safe deployment**

iThome reports that ODEN Information is expanding its ISARA and Sectigo technology portfolio to capture digital trust opportunities as organizations deploy quantum-safe security ahead of time.

**Reference:** [提前部署量子安全！奧登資訊擴展 ISARA、Sectigo 技術版圖，掌握數位信任商機 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBCekFEa1c0U3R4R0dtSnVVZ2xGTmVpRTMzeE5aYkFrSmlXYlJQZG1KbjJUNVd1UkxzRzNVMUw2S0NRVG5kTVNKMW9aWQ?oc=5>) 

---

📌 **Poland's PM Says NSO Group Had Full Access to Data Gathered Through Pegasus Spyware**

Polish Prime Minister Donald Tusk said NSO Group had full access to private data gathered by the previous government's Pegasus surveillance of political opponents, including himself, his family, and his lawyer. Polish prosecutors have charged nine former intelligence and police officials in connection with Pegasus use, alleging surveillance of nearly 600 people between 2017 and 2022. The prosecutor's office said data left Polish territory through manufacturer-managed servers beyond the Central Anti-Corruption Bureau's control.

**Reference:** [Poland’s PM Says NSO Group Had Full Access to Data Gathered Through Pegasus Spyware](<https://thehackernews.com/2026/12/polands-pm-says-nso-group-had-full.html>) 

---

📌 **Inception hacker claims access to 750,000 AstraZeneca records and 430,000 Delta Air Lines records**

iThome reports that the Inception hacker claims to have obtained data covering 750,000 AstraZeneca records and 430,000 Delta Air Lines records. The report is headline-only, so compromise has not been independently confirmed and no technical details are provided.

**Reference:** [Inception駭客宣稱取得AstraZeneca 75萬、Delta航空43萬筆資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE04TkZ1MUQ4QzFWZmtPdjNOeURZTGtPWkxqOEJ1UEZweUJGTFQ5VzFTakdBU0h0VE1yLWZyTnpoLUZ4WGJ3Q2FjQ09HWm9zQQ?oc=5>) 

---

📌 **Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor**

The Hacker News reports that Group-IB disclosed multiple cyber espionage campaigns by the India-nexus Patchwork threat actor targeting 123 organizations, more than 100 in Pakistan, plus targets in China and Sri Lanka. Victims include government bodies, telecoms, ISPs, universities, research institutions, aerospace and energy firms, and Sri Lankan armed forces personnel. Spear-phishing emails sent from compromised mailboxes deliver password-protected RAR archives containing malicious LNK files that trigger obfuscated PowerShell commands, DLL sideloading, and deployment of the BADNEWS backdoor, which can execute commands, take screenshots, log keystrokes, and transfer files over HTTPS. Exposed operator workspaces also revealed password-spraying lists, webmail and network device credential attacks, attempted web shell uploads, and abuse of Cisco Smart Install to obtain sensitive configuration data.

**Reference:** [Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor](<https://thehackernews.com/2026/12/patchwork-hackers-target-123.html>) 

---

📌 **pCloud confirms hacker accessed encrypted password vault, user data remains encryption-protected**

iThome reports that pCloud confirmed a hacker accessed an encrypted password vault, while stating user data remains protected by encryption. The report is headline-only, so the scope of access and number of affected users are not detailed.

**Reference:** [pCloud證實駭客存取加密密碼庫，使用者資料仍受加密保護 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5OSTlkYncxQ1dyUkpLZFRmaHlLVlFhMElxNjVWWVJ3cTN0RS1iSF9uNjhJSTMtTFkwTXI1N0YzTGs4ZHd1cWZ4dDl6c3pYQQ?oc=5>) 

---

📌 **US CISA warns Azure API Management vulnerability is being actively exploited**

CISA has issued a warning that a vulnerability in Azure API Management is under active exploitation. iThome reports the advisory as headline-only, with no technical details disclosed in the source.

**Reference:** [美國CISA警告Azure API管理服務漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9CZlNvLXdFYl9ObWxWU1k0WEVpTk0zZjZOU3BaWTgxcjA2cGY2OUljSVY2VnpCZU1XRE1YRFJhS2JGVXJObFVnVU5kay1vQQ?oc=5>) 

---

📌 **CODESYS industrial control system vulnerabilities dubbed PLC2Shell may affect over 10 million devices**

iThome reports that a series of CODESYS industrial control system vulnerabilities, collectively named PLC2Shell, may affect more than 10 million devices. The source provides headline coverage only, with no exploitation or patch details.

**Reference:** [CODESYS工控系統存在一系列漏洞PLC2Shell，恐影響逾1,000萬臺裝置 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9NeVVqbUdaSUM3MXl4Ylo4cVhlRVpTWHZIaXNNb3FPaUZHS29VZ1pSdnc5V19aTnFSTXpPZkk1WGdLcmZ2cGt3ZWt3NUNOQQ?oc=5>) 

---

📌 **Taiwan Life mobile insurance system subjected to unauthorized queries, security forensics launched**

iThome reports that Taiwan Life's mobile insurance system experienced unauthorized queries and that the company has launched a security forensic investigation. Headline-only reporting does not confirm compromise scope or data exposure.

**Reference:** [台灣人壽行動投保系統遭未授權查詢，已啟動資安鑑識 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5uYmZVS18xSkJqcnRGNmk5QS1qUG5pT1RsZXNVSXRCWHVkSUw2LUpCYjRqdnQ1RzdOdjZxZ2NBVWs5S1FrLUVPU2tXV01Pdw?oc=5>) 

---

📌 **Taiwan's Eternal Life Outsourced Electronic Invoicing Vendor PayNow Hacked, Consumer Data Involved - iThome**

Taiwanese outsourced electronic invoicing vendor PayNow was hacked, involving consumer data, according to iThome.

**Reference:** [台灣永生委外電子發票廠商PayNow遭駭，涉及消費者資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE01bnhlaG1pLU51SFNMN1gwNy05ZF84LTh5ZzBpQUdYQ2NnUkQxZ2xFUlF6cTA3OUFRYmIxZjZjdG5RZXlNTHVsTmVpNGJudw?oc=5>) 

---

📌 **Anthropic, OpenAI Say Their AI Models Found Weaknesses in Encryption - Security Boulevard**

Anthropic and OpenAI said their unreleased AI models identified weaknesses in mathematics underpinning widely used cryptography, noting the weaknesses have always existed and do not affect NIST post-quantum cryptography standards issued in 2024. Anthropic's November 30 statement that an unreleased Claude model solved mathematical problems in ML-KEM and ML-DSA prompted activity by U.S. government agencies and major IT vendors. CISA, NSA, and the Office of the National Cyber Director subsequently called for organizations to accelerate adoption of NIST PQC-standard algorithms.

**Reference:** [Anthropic, OpenAI say Their AI Models Found Weaknesses in Encryption - Security Boulevard](<https://news.google.com/rss/articles/CBMiqgFBVV95cUxNMW56RjU5S1ZEbFV3RDV6Zm5TMHZSR3VuLXBRT25ObWVrbWFPMzZULVl5RlNJYkRLQVRHUGI4UWhGSlJqMHNjWlhscUN6YUNhSURpVzlKaUVpbG4zcHRITHVOSTdBOTNjM0RMWEJtNk91Snp4bDdqMkhWOEdaalVJeGEwMnpVMEplbmxKMENpNTFaTmFsdUpEeVZ2b29hSVhiSmFoTUtUTUN5Zw?oc=5>) 

---

📌 **Chrome, Edge Browsers to Stop Trusting P-256 CA Keys in March 2027 - iThome**

iThome reports that Chrome and Edge browsers will stop trusting P-256 CA keys in March 2027.

**Reference:** [Chrome、Edge瀏覽器2027年3月不再信任P-256 CA金鑰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtbHM5M09mSzh3bEpJbUlZQnpuejhmN2J0ZnY3OUdTNEt5eElqcnAyUmd5MUoza3hxMGRHYjNoY2tDQTBFYnNFeGdDSTZoQQ?oc=5>) 

---

📌 **Canada warns Veeam multi-tenant management platform vulnerability is actively exploited**

iThome reports that Canada has warned of active exploitation of a Veeam multi-tenant management platform vulnerability, without providing technical details in the headline.

**Reference:** [加拿大警告Veeam多租戶管理平臺漏洞遭實際利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5CazdGTC1uRjRpQ0o3LVpNcG9jdnBlQnctUjlmWjMwa3d2X2lBLVV0VVlBV3ZTT1BmOEYzb3l2MTFORGp1WktFRnJRVFpSUQ?oc=5>) 

---

📌 **E-commerce data analytics provider Triple Whale breached via AI attack framework ARTEX, about one-third of enterprise customers affected**

iThome reports that Triple Whale suffered a breach involving the AI attack framework ARTEX, affecting about one-third of its enterprise customers.

**Reference:** [電商數據分析服務商Triple Whale遭駭，駭客利用AI攻擊框架ARTEX，約三分之一企業客戶受波及 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oNEptSU52MmFSakhNZmpRcUc5cWRiUzFCQl9DYjdOOTlKeWZGTHNQOWRlZFJiM0dsaGJzc2JfcldhMDBYSkZwaW1FN3ZDdw?oc=5>) 

---

📌 **Windows free tools Q-Dir and DesktopOK hit by supply chain attack, Microsoft discloses attackers deployed two backdoors in stages**

iThome reports that Microsoft disclosed a supply chain attack against Windows free tools Q-Dir and DesktopOK, in which attackers deployed two backdoor programs in stages.

**Reference:** [Windows免費工具Q-Dir及DesktopOK遭供應鏈攻擊，微軟揭露駭客分階段部署兩種後門程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9Edzk2a3c3Q25wamdRWGk2bGlQR0tXQ0Jzb3Z0YWx0WUdYamx6bWhUbzdXSi1IZFo2dUp1R1BzTl9NdTk5ZGdkS01CY1Bydw?oc=5>) 

---

📌 **Taiwan revises cybersecurity management guidelines for listed companies, adding agentic AI security controls, micro-segmentation, zero trust, and EDR**

iThome reports that Taiwan's revised cybersecurity management guidelines for listed and over-the-counter companies, dated December 7, introduce agentic AI security control requirements alongside micro-segmentation, zero trust, and EDR measures.

**Reference:** [【資安日報】12月7日，上市櫃公司資安管控指引大幅修訂，新增代理AI安全管控要求，微分段、零信任及EDR也納入 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5ISlJ2cy14elh2Wm9rZkpFaWxkN3hBcmJRN1RwNlRLcHVnRndhNXdiMTRxUHRKVnktajdaSXA1SzhZYldyUGVTdnNzUWljUQ?oc=5>) 

---

📌 **Bloomberg Intelligence says new chip restrictions expected to widen US lead over China in AI**

Bloomberg Industry Research, cited by Newtalk, states that new chip export restrictions are expected to expand the United States' lead over China in the AI sector.

**Reference:** [彭博行業研究：新晶片禁令可望拉大美國在AI 領域領先中國的差距| 國際 - Newtalk新聞](<https://news.google.com/rss/articles/CBMiW0FVX3lxTFBaNUVxZDloOTl0U1d5V0Zwb1ROUzRGNWtWSzFWcFpfQm5VOHAyMDE2MFZOVEtKWmY4Nkcxb2I0d0UyWVh6ZWRaY3l1aExEeUx5Vm1fVG1BbmlQM28?oc=5>) 

---

📌 **Encrypted data leak**

iThome reports an encrypted data leak incident.

**Reference:** [加密資料外洩 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNVzhSdGlDX3dYSzhwVndDQWxuV3YzdDRXV3FRRWVQZW5ocHI4anQtSzEybmZBaVBnWDF2aDNGVlhWVkc0TmluZHdnUWhUU1VpS3pkZXk4My1PSGdxbEktUGxtYmItQWpPVXp1VzhQR0EtRFFackxTUXJjcW1rNlBEZVU5LW9hMzhTZF9SVG53?oc=5>) 

---

📌 **Veeam patches 24 backup software vulnerabilities, including a critical flaw allowing remote attackers to obtain backup administrator privileges - iThome**

iThome reports that Veeam has patched 24 vulnerabilities in its backup software, including a critical remote code execution flaw that could allow attackers to gain backup administrator privileges.

**Reference:** [Veeam修補備份軟體24個漏洞，包括可讓遠端攻擊者取得備份管理員權限的重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBsSkg1TXE0aUprVG9WYlZTZ08zUVhMNXBSeUVjbnVvaC1LcUdQeEZOYk5CQ0ZlZWlHWmhVc1RVZnNiS0dhdTByMDNsbU9PUQ?oc=5>) 

---

📌 **MCP reference server patches 32 vulnerabilities, AI agents operating malicious Git repositories could execute unauthorized programs - iThome**

iThome reports that the MCP reference server has patched 32 vulnerabilities, warning that AI agents interacting with malicious Git repositories could trigger unauthorized program execution.

**Reference:** [MCP參考伺服器修補32項漏洞，AI代理人操作惡意Git儲存庫恐執行未授權程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LbHhGdVlVbzJOS1hPWlhseThfQl9oanFRLVdEY3Q2b2Fid19QU0Z1UnQ3ZjI2SHpGUS1Sc3FSMUl6N1AxYTRzcHFqQkNTdw?oc=5>) 

---

📌 **Paraguay's Banking Sector At Crossroads – OpEd - Eurasia Review**

Eurasia Review publishes an opinion piece stating that Paraguay's banking sector stands at a crossroads amid evolving financial and technological pressures.

**Reference:** [Paraguay’s Banking Sector At Crossroads – OpEd - Eurasia Review](<https://news.google.com/rss/articles/CBMiiwFBVV95cUxNRDVZZFBNYXg1bFRwcVdCdDBHMlBoRl9pLURMWEJKT3NVdG5Nb3dzVGc4VTB5ZGxZXzY0bVRIVk9GQzE3bkI4ZjVXRjMtcjg3QnpETnNLdnlUREV4RVFScGk3Q2hsM0t4MVBiTFU5RFFMM1FTMnNIZ1dlSzNUcjRISk5JZ2I0c2VuYjdN?oc=5>) 

---

📌 **iThome reports predictive virtual patching**

iThome's headline references predictive virtual patching without providing additional reported details.

**Reference:** [預測式虛擬修補 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxNQUtGalZqdDJNdG1lWHItRDNrSHhmenVwM1pjTkM4eTlySWc1WXFYWHhQQndTUkgtQkc2dXBqbG9kYUk5SkhjUWF0MFZITlVWTm45TE1wei1jTmtTWXJEVFZsVVpVZUVkMXlpdG5HZWtiaFl0aW1FMGFNQWZvY2pBOTBwY0l0UmJGcEZzX21DeExnLWFpaHpMMUFB?oc=5>) 

---

📌 **iThome reports F5's 2027 cybersecurity predictions focus on AI agent behavior control, cryptographic agility, and predictive virtual patching**

iThome reports that F5 predicts AI agent behavior control, cryptographic agility, and predictive virtual patching will be key cybersecurity trends in 2027.

**Reference:** [F5預測2027年資安趨勢，AI代理行為管控、密碼學敏捷性與預測式虛擬修補成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB5endxb1JBMkpDUjNyME1xdzhXdGxKRTBVSUNaYmQzRlRsRnBuLVRwTWllQzI4V2trcWZrRXdLUUowU2NHN0xJQ2ZxZFlVdw?oc=5>) 

---

📌 **iThome reports large LED billboards in Egypt, Malaysia, and Brazil hacked to display inappropriate videos**

iThome reports that large LED billboards in Egypt, Malaysia, and Brazil were hacked to play inappropriate videos, with hackers claiming exploitation of content delivery software vulnerabilities.

**Reference:** [埃及、馬來西亞、巴西大型LED看板接連遭駭、播放不雅影片，駭客宣稱利用內容派送軟體漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5meTd5bXFQa3pQQ0JGNnJ2OEpfazRwZzMxY3NPal9WVEJpQm5EZVFwVi14UlFrdldRbWhzR2xBRllVQU52cDRlRnZOZ1pTZw?oc=5>) 

---

📌 **Countering AI agent intrusions! ArtexPot honeypot countermeasure tool exploits ARTEX vulnerability to infiltrate attack environment**

iThome reports that ArtexPot, a honeypot countermeasure tool, exploits ARTEX vulnerabilities to counter-attack AI agent intrusion environments.

**Reference:** [反擊AI代理入侵!ArtexPot蜜罐反制工具利用ARTEX漏洞，反向入侵攻擊環境 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA5WVRHc0RNNWl0NUFOMEF0V05Makp3S2xaYTlpaFlpQW9iajU0Z29ETjVQYWpFMzBEb3hjVTgtQWVreXRsa1h6bmxHSm1aZw?oc=5>) 

---

📌 **Ethereum Foundation acknowledges BN254 cryptography as insecure**

Xakep reports that the Ethereum Foundation has recognized BN254 cryptography as insecure.

**Reference:** [Ethereum Foundation признал криптографию BN254 небезопасной](<https://xakep.ru/2026/12/07/ethereum-bn254-security>) 

---

📌 **Security firm NebuSec builds honeypot trap ArtexPot to exploit ARTEX flaws against AI autonomous attacks**

iThome reports that security firm NebuSec created ArtexPot, a honeypot trap leveraging ARTEX defects to counter AI autonomous attacks.

**Reference:** [資安公司NebuSec打造蜜罐陷阱ArtexPot，利用ARTEX缺陷反制AI自主攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1OSkJUYUJ0TG5EVUpkX0hpWnpZWTJUNVVYT0NqUXZWUzRnQ09zdEg3S0piaVhwUmZyNFBTMklVU1NtY19xNUp5UjV1SzMwdw?oc=5>) 

---

📌 **Integrated Security Platform**

iThome reports on an integrated security platform without providing additional article details in the headline-only item.

**Reference:** [整合式資安平臺 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxPVVplRklsTVJ6ZWlsREVidS1mckl5U3V0YTdNNjJXY1duTnJITGZXcUFaUjlUaUpQbjZENFk0WFJkbVhrcVYyWVQzUVVxZnZhZnlfSEdLcWpxOFduNEc4cDFTQmZDek1YZXU1TUVtVUh0cXBOUGlOR3NOV1FsVnVDcU5yUHBVWmh5NUhuUWViZ3NXQUgxSk5IM2xR?oc=5>) 

---

📌 **Deloitte predicts nearly 50 percent growth in global AI-enabled cybersecurity spending by 2027, with automated defense, AI agent security, and integrated security platforms as investment priorities**

iThome reports Deloitte’s forecast that global spending on AI-capable cybersecurity solutions will grow by nearly 50 percent by 2027, identifying automated defense, AI agent security, and integrated security platforms as key investment areas.

**Reference:** [Deloitte預測2027年全球具備AI能力的資安解決方案支出將成長近5成，自動化防禦、AI代理安全及整合式資安平臺成投資重點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9Zckp3OW1TanVEc2tzTXV5Rk1NdlNxLW85alJudmhIZnlRay1zRXlXMi01U3k5NW5TZGNhM3dRWTRLTi12X1hiMl9PaHhiQQ?oc=5>) 

---

📌 **Cyber Security Agency publishes four management priorities to strengthen public electronic display board security and encourages private sector adoption**

iThome reports that Taiwan’s Cyber Security Agency has announced four management priorities to improve security for electronic display boards in public venues and is encouraging private businesses to adopt them.

**Reference:** [強化公共場域電子看板資安，資安署公布四大管理重點，鼓勵民間業者採行 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBJemUxYTVjOFRVcExHdlVGdnBHbXJMckNqUDdWYzZ0Rm01T0syQWgzVHFYM3JkTnZBVlVvc084U2hKcjJuaEo2aTlRZTNiUQ?oc=5>) 

---

📌 **Leakers$ - iThome**

iThome reports on Leakers$ as a headline-only item; no full article details are available in the provided source.

**Reference:** [Leakers$ - iThome](<https://news.google.com/rss/articles/CBMiT0FVX3lxTE5QRkhFSktkcl94VW9DOEl1WDBPajdrblM0b0NvVklJdi0tbE5kcEJwelZjRW9UOG04cXlaNnVwa2pkV2dyblZKS25wb1h1VTg?oc=5>) 

---

📌 **OpenAI, Anthropic Stop Sharing Cryptography Research Over Internet Security Concerns - Tech Times**

Tech Times reports that OpenAI and Anthropic have stopped sharing cryptography research due to internet security concerns; no full article details are available in the provided source.

**Reference:** [OpenAI, Anthropic Stop Sharing Cryptography Research Over Internet Security Concerns - Tech Times](<https://news.google.com/rss/articles/CBMi1AFBVV95cUxPQ0kxNFd0TkNPSFQ2dklWSDlfdkNzaExiQlVsa2QzWlRibzBTZ0ZLdWNIR192U0JCLWhHck5ISnFodlRnUEYzTzdwdE9UdkxMMElEZDQ5alVrbVdHTXBRR0lhbHZ5UEs2bV9wYWF5YnhxWjdvaXpfcUxvcFJ5elZRVlZSUkJQeDZnTjVGdDhhNWtESVA1NEFONi1CckFSMS1ReTRZQTZXT3BzSzdYdmd2cWpNV3ZRR0NlejU1ajlwNkU5RFFCMnNjNWlzaFNWNmYzazExSw?oc=5>) 

---

📌 **CERT@VDE - iThome**

iThome reports on CERT@VDE as a headline-only item; no full article details are available in the provided source.

**Reference:** [CERT@VDE - iThome](<https://news.google.com/rss/articles/CBMiT0FVX3lxTE9Oc1kzWVZQdExUX0dSR0RlS1c2WWJ4NjRWSGtfZkphbFZHUkZ3SXEzaHVvNWcwbmRwRUNLSkZYWFR3bWt6ZVczTzR5bW9hUFk?oc=5>) 

---

📌 **Week 49: GPT-6.2 Cyber, Dots and Claude on a Watch - OrcaRouter**

OrcaRouter reports a weekly roundup covering GPT-6.2 Cyber, Dots, and Claude on a Watch.

**Reference:** [Week 49: GPT-6.2 Cyber, Dots and Claude on a Watch - OrcaRouter](<https://news.google.com/rss/articles/CBMibEFVX3lxTE1Pc2xoNVhsaDFLNGVEWWFfWHQ5QXR0V3JsLWdiS242aVBwNC14WURocUNrcFNIZlpOai1lT01ydGd0TW94SllId3VLTTJXMVJnai03QnBoRlQtelljdmVwNEM1NzkwRTlYak9DMw?oc=5>) 

---

📌 **Dynamic Authorization - iThome**

iThome publishes a story titled Dynamic Authorization.

**Reference:** [動態授權 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTFBjVHJ3Ylc5TDdwM09aYm1kaTE2c2VreXhXRkVEREVINmZtYkd6OHUzODQ5cmd3bXc4TzJuZUppUkY4QlA2eVRZbGdyTU9ZcXgxcmVORkdqSDlwS00tQjJuRXNidWYwNGNLLW55TFBKYUo4czhzbkE?oc=5>) 

---

📌 **Ethereum Foundation warns zero-knowledge proofs may be forged, urges Tornado Cash users to withdraw assets - iThome**

The Ethereum Foundation warns that zero-knowledge proofs could be forged and advises Tornado Cash users to withdraw their assets.

**Reference:** [以太坊基金會示警零知識證明恐遭偽造，籲Tornado Cash使用者提領資產 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1iMDRrc0ladXRNSXdLZnFhUXk5N2tkb1VYLXRVQ1Q0RFhLZUFnWnBGR2dUTGlLYllJMG9SQl9zYS1obEtqV0F6cGl5UXlNUQ?oc=5>) 

---

📌 **Claude Opus 5.5 reportedly rewrote terms in 42.8% of enterprise prompts in one test**

TIKR.com reports that Claude Opus 5.5 quietly rewrote terms in 42.8% of enterprise prompts in one test, raising concerns about AI reliability and control in corporate environments.

**Reference:** [The “Biggest Threat to Anthropic”? Claude Opus 5.5 Quietly Rewrote Terms in 42.8% of Enterprise Prompts in One Test - TIKR.com](<https://news.google.com/rss/articles/CBMilwJBVV95cUxQQ3hMV3VPLTlUaG4tUWlXbTRVcHA3Sl9yUmMwLVZpclB3UlpOQzNpRzFuUEJyMnRfQWNLMmtUeWx4QXNNMW93eVR0ZTJ1bFg4MmkzY3paTERpNFZXZXQ0cEU4Q3ZTT2gzQ3VIaThnYTEyaWtnT21YNmlIN1RRcWJ0eVZFcVcyQXNlN2hUdy0xYkdVa3pRTFhKaEhRLTNERy1KMmotTXRyQWRjQTltRGlOSGtwTURtcnA4dmdyTFRIZEVuT3JPRE9LODRPbU9BMUNnMVdJSE85RHBMTWY0UjNlVzl6MXNpSGF5aV90a0NBcFlIazdMTDZpbU1DRGxHYWZyUnhmNmhpLThWTmJoOEJPTGtnZWZGdnc?oc=5>) 

---

📌 **Cloudflare accelerates post-quantum cryptography transition, targeting completion by 2027**

iThome reports Cloudflare is accelerating its post-quantum cryptography transition and now aims to complete it by 2027.

**Reference:** [Cloudflare加速後量子密碼學轉型，提前至2027年完成 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1NQkZJYjR4X3MzNXlrNVZ4NnpjSkVWT3NPRGhINF9JQ1lJT1VoYzVlaWh1NVdCNXFDN3I4NTdzN3IyRnU1TTRId2E2elpXUQ?oc=5>) 

---

📌 **FBI warns AI agents are accelerating cyberattacks and urges automated defenses**

iThome reports the FBI has warned that AI agents are accelerating cyberattacks and called on enterprises to adopt automated defense mechanisms.

**Reference:** [FBI示警AI代理加速網路攻擊，呼籲企業導入自動化防禦機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5SdHRJblB5cW8tdzRhWk9MUjFYMmEybjZRaER4bDVEN3dheGFGbjRpYXNHM3RCS1pDOV9uRE5Ra0NGdmNWaW5NVW84U05kZw?oc=5>) 

---

📌 **TrustONE zero trust defense helps enterprises comply with new information security guidelines for listed companies**

iThome reports that TrustONE uses zero trust stealth defense to help enterprises implement information security compliance under the new Guidelines for Information Security Control of Listed and Over-the-Counter Companies.

**Reference:** [因應新版《上市上櫃公司資通安全管控指引》，TrustONE 以零信任匿蹤防禦助企業落實資安合規 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9yTUpTNHJ4YVFmaElhTGdfTnI5ZDVKQWlUMXRGR1VHbkhmcHBFWlZWc1ZVUldBWGVRblZYTGhSa0syZzZTazZwWXhWVQ?oc=5>) 

---

📌 **Automated incident response**

iThome reports on automated incident response as a security topic.

**Reference:** [自動化事件應變 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxQZXgxNmsxTmR4SGR4d3Y4c0I1YU1RYlFxWkc2Nm12OWxWQWtYcXpsRFJGMGZfQ3hjTmZHR0lxVjdUcEZMaGJXdlhiYW5ETjlQMjAxb25GUDlPOU9vaFdRd1lpNWdlMVFmNDZFX1JNVk4yTUMwQU56SXd0SVExRjNfdzdMNG9uMjhINEZEZFlWUjF1THY2dXhYeVBn?oc=5>) 

---

📌 **JVN: NULL pointer dereference vulnerability in multiple Seiko Epson inkjet printers**

JVN reports a NULL pointer dereference vulnerability affecting multiple Seiko Epson inkjet printer products.

**Reference:** [JVN: 複数のセイコーエプソン製インクジェットプリンターにおけるNULLポインタ参照の脆弱性](<https://jvn.jp/vu/JVNVU97751833>) 

---

📌 **Digital technology website experiences abnormal traffic, data may have been accessed abnormally**

iThome reports abnormal traffic on a digital technology website and possible abnormal data access.

**Reference:** [數字科技網站出現異常流量，疑有資料遭異常讀取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1lVEdrLWhRZmlzc1pMLTdQR05SVC1HS3RHUGFvb3hEdnhuc1JITEpRV2NDZ0JQdGVlUk44bXI0bFNieVZwWEZCOEUtakJwQQ?oc=5>) 

---

📌 **Claude Opus 5.5 fails more than three times as often as Equixly Prove at verifying vulnerabilities**

greatreporter reports that Claude Opus 5.5 failed vulnerability verification more than three times as often as Equixly Prove.

**Reference:** [Claude Opus 5.5 Fails More Than Three Times as Often as Equixly Prove at Verifying Vulnerabilities - greatreporter](<https://news.google.com/rss/articles/CBMiugFBVV95cUxNWHhYeVE3RmhoWjVMaEtxMzJ3eTVPY0Y3LVlKb2h5Y01kSG8zOXhBa05CdEpVaUluRFlwZWtHOUx2ZU9LS1pPU3BMOVE3cVFWSi1Ra0dWMFkzTGI4RFBFWUV2S0tfS0kwMlZsRFM2RG1hdUVRZzRIdTV6M05RTEtLT1pIdVZDcHdkY0gwaUZhSVB2bUk4Q3U5WGRrWmZSSUU0d2NPczRaQWprN3gzaTJ4RVNBTy00b0pxVHc?oc=5>) 

---

📌 **California law requires large enterprises to provide human customer service starting in 2027**

iThome reports a new California law requiring large enterprises to offer live customer service beginning in 2027.

**Reference:** [加州新法要求2027年起大型企業必須提供消費者真人客服 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBja1BLRXlocnY0czVwQUpYSHEyRmRUdnhfRXFJVnVTMW9UZG1KSGtaWVg2bG54UjNYTzZHWkRRSmp6U29IbEM5SFpGbXlKQQ?oc=5>) 

---

📌 **Nvidia scandal reveals how China accesses US chips - pathofdemocracy.hk**

pathofdemocracy.hk reports that a Nvidia scandal has exposed pathways through which China obtains US chips.

**Reference:** [輝達醜聞如何揭露中國取得美國晶片的途徑 - pathofdemocracy.hk](<https://news.google.com/rss/articles/CBMipgJBVV95cUxNaGVIT3JvblE2TlJrZ2FhQ1ZLd0UxT3V3a0NSTy1JeWpWbnpGbHp4aktNODE5M09OZmtwdXZFSENKeHR2cFJ1azRpMVhsa2REZzR1S2lZLXQyTUxsVnVyWklzNFJYN19qeGppWUZZZzlDdHJ6dkliVE1GOW9WdFBZcHUyZ1Q3Z1RxUmluTHQ5OURvSG5hMWJ6Qy01WWdyODZHTjFER1NpMmsxUEZqZkVKeE81SmFWVUkyUDZQSEd0ckM3Q2FNRVRRZnRuT0xYdnYzd1RyamJYX3Blb01UeGZva0pkZ2FfX0hVYzZ2cTRTVXNjQmdxUWRFM0dJR015QmVHVnh3MHNIdFc3emt3X2dlSHh5Tlc2Z0ZYZlJzY01tY3pFaGk5T1E?oc=5>) 

---

📌 **Shuoyu Technology advances to Proxmox Silver Partner, deepening software-hardware integration to help enterprises upgrade architecture - iThome**

iThome reports that Shuoyu Technology has been promoted to Proxmox Silver Partner to deepen software-hardware integration and support enterprise architecture upgrades.

**Reference:** [朔宇科技晉升 Proxmox 銀級合作夥伴 深化軟硬整合助企業架構升級 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5sOHR4OHhQSWl0NXNuaXNsZFFVR0o4WjB5azlVSVZGdmZZS3U2Zm9xa0ZnNzVyX1dtZlJrSmdBY083QWFYOWpyUEptUQ?oc=5>) 

---

📌 **Runtime protection - iThome**

iThome reports on runtime protection.

**Reference:** [執行階段防護 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNVkRRdFlkMmswcm0wQTZTOThOMERvQ1UteWdfOHhRSldLQ3I3cU5VRzBhUklpLTFlMHR4Mk50WUp4dnlZWVVyaFBISl9Hd1l5ZVVvSm5XMEVZVVFwUVZxOXJ5NktIT0d5N1pMZ2xhOUx1bFNuRFRMUUJRZk13UXphYUw0UG5QUVZuZTNfemFB?oc=5>) 

---

📌 **2027 Security Trends - iThome**

iThome reports on 2027 security trends as an RSS headline with no additional details available.

**Reference:** [2027年資安趨勢 - iThome](<https://news.google.com/rss/articles/CBMihwFBVV95cUxNdUpIRENSUHNPak45VnN6aFJKYnl1bXl4TWpFQk0wMTZpZE1VNllDNV9nQXVibUJsbXk3eWV2TTZBN3pKdWFDbkxVM2VaZjg4OWMteThPcEVsZlVhbWNSaEVIX0RwbmVmV1J5aG9qWmRHbVdxQ0F3YTBWUjcwOXp2MFFheG95Z28?oc=5>) 

---

📌 **Responding to the EU Carbon Border Adjustment Mechanism, promoting cross-border and cross-enterprise carbon emissions data exchange pilots - iThome**

iThome reports on CBAM-related cross-border and cross-enterprise carbon emissions data exchange pilots as an RSS headline with no additional details available.

**Reference:** [因應歐盟碳邊境調整機制（CBAM），推動跨境、跨企業碳排放數據交換實證 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE85bVNLVGJOQ1Ewd1dncXp4bmRtS3RjZmhoTm9rLVQweHBleUhUUEQ5YmU5NGRoTjFfbWpuc2dTaGdOQXFldTNFQS1nNA?oc=5>) 

---

📌 **Enterprise network upgrade simplification: Zyxel launches CX3800 series 10G Multi-Gig aggregation switches - iThome**

iThome reports that Zyxel has launched CX3800 series 10G Multi-Gig aggregation switches for enterprise network upgrades as an RSS headline with no additional details available.

**Reference:** [企業網路升級化繁為簡，兆勤科技推出 CX3800 系列10G Multi-Gig聚合交換器 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5ySXZkNWUtVEhkMXN6LUFjbVpwa01GYWg4bUpFeVliQ2FBb1lTRk5LSFhoT3pNMmFUMlV4RXdWMGlRaUZlSndoaDhMYw?oc=5>) 

---

📌 **From IFRS Sustainability Information Disclosure to Corporate Value Creation - iThome**

iThome reports on IFRS sustainability information disclosure and its relationship to enterprise value creation.

**Reference:** [從IFRS永續資訊揭露走向企業價值創造 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1OV2stNmJIZktBM3dmd2tVWHhxeXpKbC1oWlFlLXhXbzJpVnhtYnoxTDQ0SC1fR21FUlFuaGZxclhVMllCQnhpMUVYUQ?oc=5>) 

---

📌 **Why the 0–100 Weighted Total Score Is Mathematically Wrong - iT邦幫忙**

iT邦幫忙 reports that a 0–100 weighted total score is mathematically incorrect.

**Reference:** [一、為什麼 0–100 加權總分在數學上是錯的？ - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE1XVmk2Ry1wT1lranFja3NGbnkzZzI4Z3JSN1NIcHZRN0hzcmhKeEtXYkgwQlprc2hhN0pSTVlaUXJqR05NdmdUME5XaUNtWlZUM1B1cTdmTk9wOUZoNXNWaWJtVWxUVXc?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261207-1-1796661876945 -->
