---
title: "CISO Daily Digest: Singapore Changi Airport cloud environment breached, passport information exposed affecting about 1.7 million travelers (20261214)"
description: "Changi Airport disclosed a cloud breach exposing passport data for about 1.7 million travelers; JPCERT/CC confirmed active exploitation of .NET Framework CVE-2026-142748 against Japanese organizations using AI-assisted attack frameworks; and researchers tied Kryptos Logic to zero-day exploit supply for Intellexa Predator spyware, with linked code appearing in later APT29 and DarkSword operations."
pubDate: 2026-12-14
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Singapore Changi Airport cloud environment breached, passport information exposed affecting about 1.7 million travelers

Singapore’s Changi Airport says its cloud computing environment was hacked and passport information was leaked. The breach affected approximately 1.7 million travelers. No further technical details were provided in the headline-only report.

### 📌CISO Impact

- **Assess cloud and traveler data exposure after Changi Airport breach —** Review cloud environment access controls, data classification, and passport-data handling for similar travel or identity systems, and prepare customer notification and regulatory response plans if comparable personal data is stored in cloud workloads.
- **Patch CVE-2026-142748 and harden IIS-facing assets —** Apply .NET Framework updates immediately, restrict internet-exposed IIS servers, monitor for web shells and credential-dumping tools such as Mimikatz and Rubeus, and ensure EDR coverage can detect the rapid lateral movement patterns described by JPCERT/CC.
- **Evaluate supply-chain risk from exploit vendors tied to spyware operations —** Scrutinize threat-intelligence feeds and vendor relationships for links to exploit brokers whose tools reach spyware operators, and prioritize patching of iOS, Android, Chrome, and server flaws before exploit chains are reused against broader targets.

**Reference:** [新加坡樟宜機場雲端運算環境遭駭，護照資訊外洩波及約170萬旅客 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9KNkNpR0U1Nk93dk10ZzU3Q0pJVXdta3F1T0FLRHUwVlhyV0VUTzk4T2Z6Tnl1NUpfU1ZGZFJGVVg0YkNhZnN4UHQ0Qm1YUQ?oc=5>)

---

## Active Threats This Week

📌 **JPCERT/CC Eyes reports exploitation of .NET Framework vulnerability CVE-2026-142748 using AI agents**

JPCERT/CC warns that CVE-2026-142748 has been exploited in attacks targeting organizations in Japan, with threat actors using FOFA and ZoomEye to find internet-facing IIS servers and the Agentic Offensive Framework to automate reconnaissance, exploitation, credential theft, and data exfiltration. In observed cases, attackers created web shells such as up.aspx, collected Windows domain hashes using Mimikatz and Rubeus, accessed NAS devices, stole PostgreSQL backup files, and then cleared traces. Timelines show one intrusion moving from initial access to data exfiltration within about four hours. Three organizations showed evidence of successful compromise, with another campaign targeting 145 servers and compromising two. JPCERT/CC urges urgent patching and notes that EDR tools could have detected the lateral movement tools used.

**Reference:** [お知らせ：JPCERT/CC Eyes「AIエージェントを用いた.NET Frameworkの脆弱性（CVE-2026-142748）の悪用事例」](<https://blogs.jpcert.or.jp/ja/2026/12/ai_using_nemesiis.html>) 

---

📌 **Researchers identify Kryptos Logic as supplier of zero-days used in Predator spyware attacks**

Amnesty International’s Security Lab and Lighthouse Reports attribute zero-day exploits used by Intellexa’s Predator spyware from 2021 to 2024 to U.S. security firm Kryptos Logic, citing a 2020 supply agreement, shared exploit frameworks such as JSKit and Smack, and drug-slang labels including Smack, Crank, and Molly found in compiled chains. Confirmed infections include Greek journalist Thanasis Koukakis and Egyptian politician Ahmed Eltantawy in 2021, plus three others. The same Kryptos Logic-linked code later appeared in chains tied to Russian APT29 activity, the DarkSword iOS kit, and exploits for iOS 18.4 through 18.7, while a separate UK broker, Claritas Insight Services, marketed a Snapchat exploit fixed as CVE-2024-5436. Kryptos Logic confirms it worked with Intellexa but says it stopped after learning of U.S. Treasury sanctions; no enforcement action or legal finding against Kryptos Logic is reported, and all named flaws have been patched, with the last DarkSword flaw closed in iOS 26.3 on February 11, 2026.

**Reference:** [Researchers Identify Kryptos Logic as Supplier of Zero-Days Used in Predator Spyware Attacks](<https://thehackernews.com/2026/12/researchers-identify-kryptos-logic-as.html>) 

---

📌 **Official Zotero MCP Server Release Hijacked to Deliver Malware for Windows and macOS**

Threat actors hijacked the legitimate zotero-mcp-server Python package and GitHub release infrastructure to distribute version 0.18.1, which contains a hidden malware downloader targeting Windows and macOS through Model Context Protocol client commands such as “zotero-mcp serve” or “zotero-mcp version.” The malicious package was published on December 10, 2026 using stolen maintainer credentials, has more than 10,000 weekly PyPI downloads, and was quarantined after discovery; safe version 0.18.0 remains available while a rejected 0.18.2 upload is not on PyPI. The downloader evades automated sandboxes by skipping payload execution during tests and only running when a user has configured the tool. On Windows it decodes a payload hidden in a fake TrueType font, disables AMSI, ETW and WLDP, checks for sandboxing, then deploys a native executable capable of fingerprinting systems, clipboard substitution, browser-file collection, screenshots and configuration-driven downloads. On macOS it retrieves “rich-cf-2-mac.zip,” installs MyApp.app, removes the com.apple.quarantine attribute to bypass Gatekeeper, and fetches AppleScript from “adoptionsanjose\[.\]com” for execution with osascript. Compromised Docker images on GitHub Container Registry tagged latest, main, 0.18 and 0.18.1 contain the same downloader and working macOS and Windows malware in /app/assets/, though the dropper does not run inside containers. Users are advised to revert to version 0.18.0, block known indicators, and rotate secrets reachable from affected machines using a clean device.

**Reference:** [Official Zotero MCP Server Release Hijacked to Deliver Malware for Windows and macOS](<https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html>) 

---

📌 **Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex**

Threat actors are actively exploiting CVE-2026-140097, a critical improper-escaping vulnerability in Vite rated 9.1 CVSS, to implant backdoors in internet-reachable development servers and steal credentials for AI coding tools including Anthropic Claude Code, OpenAI Codex, Google Antigravity and Gemini CLI. Exploitation requires Vite dev servers exposed via `--host` or server.host configuration. The implant listens on a hidden /\_sw\_rpc path inside the developer’s dev server, patches Node.js HTTP and HTTPS server emit methods, parses HTTPS POST requests ending in “/\_sw\_rpc,” and executes extracted JavaScript within the server. It targets Claude credentials in ~/.claude/.credentials.json, ~/.claude.json and macOS Keychain; Codex tokens in ~/.codex/auth.json; Google OAuth tokens in acp\_token.json and state.vscdb; Gemini CLI oauth\_creds.json; OpenCode antigravity-accounts.json; plus .env files, AWS credentials, Docker Compose, Kubernetes configs, n8n config, Supabase, Firebase and Cloudflare Workers settings. For privilege escalation it uses passwordless sudo when available or starts a privileged Docker container mounting /etc to modify host sudo configuration. Lupovis identified three implant versions used over seven hours on December 12, 2026, and observed 48 addresses across 39 networks in 20 countries hosting the /\_sw\_rpc infrastructure; there is no C2 channel, with results returned inside attacker requests. CISA has added CVE-2026-140097 to its KEV catalog, requiring federal patching by December 14, 2026. Exposed organizations should check for compromise, terminate affected servers, remove unauthorized SSH keys, replace public keys, revoke AI sessions, and rotate environment and config-file secrets.

**Reference:** [Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex](<https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html>) 

---

📌 **Mitel Issues Revised MiCollab Hardening Script for Actively Exploited Flaws Ahead of Patches**

Mitel released an updated hardening script for MiCollab v10.3 and MiVoice Business Solution Virtual Instance R2.1.0.9 to reduce exposure to actively exploited critical flaws while security patches are developed. Affected products include MiCollab 10.3 (10.3.0.18) and earlier, and MiVB SVI R2.1.0.9 and earlier; Mitel did not disclose vulnerability details, exploit timing, impact, threat actors or scale. CISA previously added five Mitel MiCollab vulnerabilities—CVE-2026-133275, CVE-2026-133303, CVE-2026-133311, CVE-2026-133323 and CVE-2026-133324—to its KEV catalog after Accenture reported possible AI-assisted zero-day data theft; these flaws can allow arbitrary file upload, command execution, sensitive information disclosure and authentication bypass. Lupovis identified a second threat actor distinct from the November intrusions, searching Shodan for MiCollab servers limited to Canada and Germany, achieving code execution through the AWV conference scheduling upload at /awcuser/cgi-bin/vcs\_conf\_schedule with commands hidden in uploaded filenames, then pulling a second-stage script and returning results over plain HTTP. The actor reads MiCollab host secrets to obtain domain access and uses a toolkit including Zerologon, EternalBlue, PetitPotam, DFSCoerce, ShadowCoerce, PrinterBug, PwnKit, a Chisel reverse tunnel, and Veeam .vbk backup-reading tools; first detected November 27, 2026, with an upload probe on December 4 and PHP web-shell upload attempts on December 13. A possible third operator was observed testing unsafe parameter handling, guessing session cookies against vcs\_admin, and attempting command injection through a NuPoint RecordingUtils.installRecordingFile call; one attacker server held a cryptocurrency miner, remote-access agent and Windows privilege-escalation tools. Organizations should apply the November patches and revised hardening script, keep AWV components unreachable from the internet on ports 80 and 443, monitor for suspicious files and processes, reset potentially matching domain passwords, and watch for Kerberos AS requests without pre-authentication and LDAP bind bursts from MiCollab hosts.

**Reference:** [Mitel Issues Revised MiCollab Hardening Script for Actively Exploited Flaws Ahead of Patches](<https://thehackernews.com/2026/12/mitel-issues-revised-micollab-hardening.html>) 

---

📌 **Researchers expose vulnerabilities in immigration and visa systems in six countries, millions of records exposed, including Sam Altman, Bill Gates, European royals, political leaders**

iThome reports that researchers disclosed vulnerabilities in immigration and visa systems across six countries, exposing millions of records belonging to individuals including Sam Altman, Bill Gates, European royal family members, and political leaders.

**Reference:** [研究人員揭露6國出入境與簽證系統漏洞，數百萬筆資料曝險，包括奧特曼、比爾蓋茲、歐洲王室成員、政治領導人 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE44WjdkUEkzYi11QjRNcU5UU09IcnZoQ2xzTlFDclBydjY0S1JQd2FxS0tsT3BXdlVMX0w5WHNQNVFCY0JNbUltZW8wYVV1UQ?oc=5>) 

---

📌 **Etherscan says attackers exploited ASP.NET and IIS flaws to breach some servers**

The Hacker News reports that Etherscan disclosed some of its servers were compromised through NemesIIS (CVE-2026-142748) and IIS2Bleed (CVE-2026-145705), recently disclosed Microsoft ASP.NET and IIS vulnerabilities. Etherscan said it initiated remediation including patching, rotating security keys and credentials, and hardening infrastructure. The scope and potential impact remain under investigation, and it did not disclose the attacker or whether internal data was accessed. NemesIIS is a critical unauthenticated ASP.NET remote code execution flaw under widespread exploitation, while IIS2Bleed is an out-of-bounds read in Windows HTTP.sys that can leak web.config contents including machineKey for server command execution. Both were patched in Microsoft's December 2026 Patch Tuesday updates.

**Reference:** [Etherscan Says Attackers Exploited ASP.NET and IIS Flaws to Breach Some Servers](<https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html>) 

---

📌 **Portugal's national population information suspected of being posted online for sale**

iThome reports that Portugal's national population information is suspected of being offered for sale online.

**Reference:** [葡萄牙全國人口資訊疑被放上網兜售 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4yR0V3WEJzc2ducEFzTHQ0TmM3LVFmQ0FHeTUzLXpJU3F4c1U1cUgyTU8xa1VVNnhyVkNOVVdiaHpjeUt3MTZyRFBCdS0wUQ?oc=5>) 

---

📌 **AI hacker agents distracted by retro-game traps, attack success rate drops 21%**

TechNews reports that retro-game traps distracted AI hacker agents, reducing attack success rates by 21 percent.

**Reference:** [AI 駭客代理沉迷復古遊戲陷阱，攻擊成功率降 21% - TechNews 科技新報](<https://news.google.com/rss/articles/CBMi9wFBVV95cUxPaGpxOGJIVjJERWZNQzV5c292ZkJBR1hHRHlyTkllX1NYbmFwUUd5MnpLTFRMY1Znb3lFZ0liTjVGbjNoMUFYeWVVRmppNXN3VExMZWxucG5lYnlDeFh4d0ZmTFFpTEpJVGwwdkhDb3loWFh4cmR2d3BFSmp5LVhsMERjcF9tc1hRQ1pINkVKekJPLTgzWkl3TGRZSE5JUXJwNmxTWThqN0lrSDdpX3FYLXRKaUVpenlfTGR0eDhuQVE4cnphSGpfb00xWXBtQ1NWaGVKTWRHU1hXcVU5T2VQU2I2UXg0RWtQbWZFbjJIelE3a3I1SHlZ?oc=5>) 

---

📌 **Malware found in official Mailbird email client installers and in-app updates for Windows**

Mailbird said tampered 64-bit Windows installers and in-app updates for Mailbird Next version 4.38.2 contained malware that could give an attacker potential access to an affected computer, though it cannot confirm whether that access was used on any individual computer. Genuine and tampered packages share the same version number, so version 4.38.2 alone does not indicate infection. A limited number of Windows users were affected; no Mac or mobile users were involved, and all potentially affected users have been informed without a count being disclosed. Updating to version 4.39.1 or later detects and removes the identified malware and shows a security alert if it was present. Mailbird removed affected downloads, informed Cloudflare and DNS providers to block access to the malware, and added security measures without disclosing how the tampering entered its downloads and updates. The company said the malware was broad access malware and not specifically targeting Mailbird email or data. Indicators include the domain bleakmidnight\[.\]com as the primary malware domain, the domain addwfdf\[.\]jkiuy\[.\]shop as an unconfirmed secondary indicator, and the SHA-256 hash 67d9798210bc4cd697856a794d58589d9a2209254bf036e773c282ab328ce91a for the tampered 64-bit Windows installer. Mailbird advises Windows users to update to 4.39.1 or later, run antivirus scans, change passwords from a trusted device if malware was found, revoke sessions and app passwords, review account activity, enable multifactor authentication, and consider reinstalling Windows from trusted media if affected. The company warns that targeted removal cannot rule out other changes, a clean scan does not guarantee a computer is malware-free, and a computer with no alert could still have had information accessed.

**Reference:** [Malware Found in Official Mailbird Email Client Installers and In-App Updates for Windows](<https://thehackernews.com/2026/12/malware-found-in-official-mailbird.html>) 

---

📌 **Sophos confirms hackers use ARTEX attack framework to launch NemesIIS vulnerability attacks**

Sophos X-Ops researchers confirmed that attackers are using the ARTEX Agentic Offensive Framework to target the critical Microsoft ASP.NET NemesIIS vulnerability, which allows remote code execution without a password. Sophos observed related activity across more than 180 servers at 149 customers globally spanning government, education, and manufacturing sectors, and said thousands of customer environments show NemesIIS exploitation-related activity involving multiple threat actors. The company described low technical barriers, noting specially crafted web requests could compromise vulnerable servers even with default settings, and said ARTEX coordinates multiple attack chains including post-compromise activity. The extent of actual involvement remains under investigation.

**Reference:** [Sophos 證實駭客利用 ARTEX 攻擊框架發動 NemesIIS 弱點攻擊 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBsMkFsTmdXbGVFUDZXOTllUXVJaThKMXUxbEFnUTZ3dG5XcUM3Mjh0LUE5NGxsZWlyRkQtOTVqcFVvcXNYVmd5dFA2cw?oc=5>) 

---

📌 **Taiwan NCREE reports AI vulnerability discovery results with over 2,000 severe and high-risk flaws found in 64 tests**

Taiwan’s National Center for High-Performance Computing disclosed AI vulnerability research findings from 64 tests identifying more than 2,000 severe and high-risk vulnerabilities.

**Reference:** [資安院揭AI漏洞挖掘成果，64次實測發現逾2千個嚴重及高風險漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oWDJyNlAxZ00xWFlBQ25NU3hoOWU5eElDdzVKNGZrdkpwbjZiREo1ZTFYRlNCMU5Na1JoTDlpNFpqYjlsMmZ2NFo5Tk1Idw?oc=5>) 

---

📌 **AI-assisted cyberattack hits unemployment insurance systems in 17 U.S. states; some government payroll and contractor payment systems halted after service provider security incident**

AI-assisted cyberattacks affected unemployment insurance systems across 17 U.S. states, with some government payroll and contractor payment systems suspended following a service provider security incident.

**Reference:** [美國17州失業保險系統遭AI輔助網攻，部分政府薪資與承包款項支付系統亦因服務商資安事件而停擺 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5IRW1NNmJGTHRuZUM4SHFqRjZBVFJtaFg0WGMtLXUtNlJlOWdOa3J2blNCNXpBYU1SLS1mZGd1ZGsxQzd0cWZMY0hzeW16QQ?oc=5>) 

---

📌 **Ken’s information systems partially attacked; hacker group claims data obtained**

Ken’s partially compromised information systems were attacked, and a hacker group claimed to have obtained data.

**Reference:** [健策部分資訊系統遭攻擊，駭客組織宣稱取得資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wM2kzQmg0VmU5NWhBaHh5ZFRmZWtiR3NKSzBWcDFNVGlvVm0tbGxQV3lNa2dDR0F1Rl9lUTdCcG5MOFhvb2RpLS1aYXVhQQ?oc=5>) 

---

📌 **Researchers Hide Tetris Game on Servers to Distract AI Hackers from Cyberattacks**

4Gamers reports that researchers embedded a small Tetris game on servers to distract AI-driven attackers, causing AI agents to focus on playing the game rather than executing network attack tasks.

**Reference:** [《俄羅斯方塊》拖住駭客？研究在伺服器藏小遊戲 讓AI玩到忘記網攻任務 - 4Gamers](<https://news.google.com/rss/articles/CBMiqAFBVV95cUxQM3NSSHN4YWpadjNxUXdaYkJkZWFnd2REMVhTOS1NWElkNGVGQXE3cEdPZ21Xam9ORldIZVFCdF94OGtrR1hYWkN2VTk3dF9zai1MWDc5M2ZUcFFzV3JSOUl1VjkweVpkMlhCaW4tOTNRUDdocVVsSjRHZXl3SXU1MlA0QUxickRmNk5LTU8xeVNuNWFSSGhpOTR5b1ptaU5lVWJQakIzZTA?oc=5>) 

---

📌 **US Cyber Command Internal Networks Breached, Pentagon Software Supply Chain Targeted**

iThome reports that hackers intruded into two internal US Cyber Command networks and that Pentagon software supply chains were also targeted.

**Reference:** [美國網路司令部傳出兩個內部網路遭駭客入侵，五角大廈軟體供應鏈亦遭鎖定 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE03UzBjd2NhTENudVRCazVLN2tsX2h2Tmx0N2VkeWNnN2NZSTVJLUFKQmd1akhNLUY1M05MQWtjdmJuT3J0eDR6U2dTTTJpdw?oc=5>) 

---

📌 **Chinese Hackers Conduct Cyber Espionage Across North America and Europe, Planting Malicious Bootloader on Citrix NetScaler for Persistent Access**

iThome reports that Chinese hackers engaged in cyber espionage across North America and Europe by implanting a malicious bootloader on Citrix NetScaler devices to establish persistent access channels.

**Reference:** [中國駭客於北美和歐洲從事網路間諜活動，在Citrix NetScaler植入惡意開機啟動工具建立長期存取管道 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9WRHliYVhQZk9qc1lmMlU1aWtXRzFzclptWFRzLU55WlNkdkI2ME9TcDhvSEtjSUYwaFhGZmw1aFRfbFlET2dsNzdvUVBjQQ?oc=5>) 

---

📌 **Your CI/CD Pipeline Has Production Access. Who Controls It?**

CI/CD pipelines with production access require privileged-identity-level governance because compromised jobs or third-party actions can retrieve credentials and alter production deployments. Security teams should separate build, staging, and production identities, limit permissions to required operations, restrict secret access per workload, and require review for workflow changes and pinned third-party action versions. Short-lived OIDC authentication reduces stored credentials but does not replace narrow authorization. Runner isolation, revocation plans, and clear ownership of pipeline access are also recommended.

**Reference:** [Your CI/CD Pipeline Has Production Access. Who Controls It?](<https://thehackernews.com/2026/12/your-cicd-pipeline-has-production.html>) 

---

📌 **TLS key establishment can now adopt PQC; traditional digital certificates still face potential quantum threats, enterprises should plan PKI transformation - iThome**

iThome reports that TLS key establishment can now incorporate post-quantum cryptography, while traditional digital certificates remain exposed to potential quantum threats and enterprises should plan PKI transformation.

**Reference:** [TLS金鑰建立已可導入PQC，傳統數位憑證仍面臨潛在量子威脅，企業須規畫PKI轉型 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wak9zYTdrUVhGWDAxZnd2bnhDc2U4T0RsRkdveGVPSENibUxZRmJVbUMzR2EtaG1rdXpoNFE3elIySjdIYkpYVUdaX3ZxZw?oc=5>) 

---

📌 **Passport information leak - iThome**

iThome reports a passport information leak.

**Reference:** [護照資訊外洩 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxOVHF6bVdEMERHdENxNVhCZVBHNGtrSF9NVGVBaXUzNm15OUNvSTBCTzR5SjROWkhUaVo0TkZMNE4wY1lJdlNubnUwX1hZajNQS3BXN3JPbXMyYkY0ak0zMkdVLTExc19wZjlabm9VWW44OXhNeGw2S1U4bkMtZ0YxYTQzUUFSUF85eFFDUjd3?oc=5>) 

---

📌 **Major Vite frontend build tool vulnerability actively exploited**

iThome reports that a critical vulnerability in the Vite frontend build tool is being actively exploited.

**Reference:** [前端建置工具Vite重大漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB6OVd5UE5DSHZjeFE5OXlZSXNFeDBhd1NmdElvUlByR3ItNUhWMl9EdWtyaG5vTkNuckt3NDA3Tm91bXgzc3Y2QVpYaE14QQ?oc=5>) 

---

📌 **India orders WhatsApp, Telegram, and Signal to bind accounts to SIMs from January 2027**

India's Ministry of Communications has ordered WhatsApp, Telegram, and Signal to allow new accounts only with SIM binding starting January 1, 2027, and to automatically SIM-bind existing accounts by checking for the registered SIM. Providers must use a graded, non-intrusive approach with automated verification, in-app guidance, online assistance, and phased restrictions before logging out non-compliant accounts. Web versions linked to a SIM-based device may continue without a SIM present in the computer. The measure aims to curb phishing, scams, online fraud, and other crimes involving stolen SIM cards.

**Reference:** [India Orders WhatsApp, Telegram, and Signal to Bind Accounts to SIMs From January 2027](<https://thehackernews.com/2026/12/india-orders-whatsapp-telegram-and.html>) 

---

📌 **Crypto project Hylo offers hacker 10% bounty for returning funds after $9.86 million exploit**

Xakep reports that crypto project Hylo has offered a hacker a 10% bounty for returning funds following a $9.86 million exploit.

**Reference:** [Криптопроект Hylo предложил хакеру 10% за возвращение средств после взлома на $9,86 млн](<https://xakep.ru/2026/12/14/hylo-exploit-bounty>) 

---

📌 **Google updates SynthID Detector to support C2PA content credentials; image verification Verify AI API fully launched**

iThome reports that Google has updated SynthID Detector to support C2PA content credentials and fully launched its image verification Verify AI API.

**Reference:** [Google更新SynthID Detector支援C2PA內容憑證，圖片驗證Verify AI API全面上線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBOV1o3Nkx3YnplemowUUEzZk1fSzVhX0stYm1ubjZLWjl5ak5Hd0U1SXl6cktDRlVHc25VVDJXVEJPQ19Pb1RnR2lGX1o5QQ?oc=5>) 

---

📌 **Microsoft Azure storage service failure affects more than ten cloud services globally**

iThome reports that a Microsoft Azure storage service failure affected more than ten cloud services across multiple global regions.

**Reference:** [微軟Azure儲存服務故障波及十多項雲端服務，全球多地受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9jMGh0QUJQNGFpNVYza1JHMWE2RDBZZjY0MGwzYVBqSnpsQm5PV3lyTGJlZEU2UU1MeEZ0bkdraURvck54TU1JbnBoNGdBdw?oc=5>) 

---

📌 **Veeam research finds AI-generated cyberattacks surpass ransomware as top data security threat by 2027**

iThome reports that Veeam research found AI-generated cyberattacks are expected to surpass ransomware as the top data security threat by 2027.

**Reference:** [Veeam 研究發現AI 生成網路攻擊超越勒索軟體 成為 2027 年首要資料安全威脅 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5rbHhyVzRBaFltazZWVml4V2R1ckhmSDViQU9xZVVzU184UVd2SS1VTjVud21XS2xTaWNIRnliWFRRRW42aGdFdXZVNA?oc=5>) 

---

📌 **United States expands export controls on advanced semiconductors and quantum computing to include backside power delivery chip technology**

iThome reports that the United States has broadened export controls on advanced semiconductors and quantum computing, adding backside power delivery chip technology to the restricted scope.

**Reference:** [美國擴大先進半導體及量子運算出口管制，納入晶片背面供電技術 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE03TFdyalBIemhoSS1CRlJQbmZjRjhOTlBoVXRIR0pmRGxrQWRjSnBFTmx0eDIzLUd0RE9vSDJ3bkhFalF0WmFNaUJ1aVJ0dw?oc=5>) 

---

📌 **Black Hat Europe**

iThome reports on Black Hat Europe.

**Reference:** [Black Hat Europe - iThome](<https://news.google.com/rss/articles/CBMiW0FVX3lxTFBaenFpMTVLLVFwQjJoUW5uREJITTVGYXo4ci1jQUktTzBGZVBEd3VZQ1lLYU9pQ1hKZ3hkUWpJaV9HZzdJLWNaZGZtZlZGNmQzVGI3WEFOOS1INGc?oc=5>) 

---

📌 **EVE Online player identities exposed due to data leak**

Xakep reports that EVE Online player identities were exposed due to a data leak.

**Reference:** [Личности игроков EVE Online раскрыты из-за утечки данных](<https://xakep.ru/2026/12/14/eve-online-leak>) 

---

📌 **HTB Connected: gaining root via incrond and writable DAHDI configuration**

xakep.ru reports that the HTB Connected lab involves gaining root access through incrond and a writable DAHDI configuration file.

**Reference:** [HTB Connected. Получаем root через incrond и доступный на запись конфиг DAHDI](<https://xakep.ru/2026/12/14/htb-connected>) 

---

📌 **National Information and Communications Security Technical Center proposes three actions for enterprise CISOs, urging year-end security cleanup and no-blame mechanism for false alarms**

iThome reports that Taiwan's National Information and Communications Security Technical Center advises enterprise CISOs to conduct year-end security cleanup and establish a mechanism that does not penalize staff for false alarm incidents.

**Reference:** [資安院對企業資安長提出三大行動建議，籲展開年底資安大掃除、建立誤停不究責機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAzX2VfcjdFMXc4cjJDcFhKeGZaaS1KN2NQUGFHcGh2QkFjN2prbHotSGk4VGk2T0lfOFJPQmg4Nzk0bTFDZ0JvWVdUNVpMZw?oc=5>) 

---

📌 **Unemployment insurance system**

iThome reports on an unemployment insurance system.

**Reference:** [失業保險系統 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNbU01WDltQkdEMXB4Z1VMTUhZYUpoZmo3emJqWlAyZDFWUHdoOEVKYzd3S0VEc3V0TFJydDdoNk9HNHNzX3BTT1pDZ1hud0VMOW42ZzFqWkpHUTlPT3hhRzloQ0s5aVRoOWZfWFM5TENpYWpIR2p2RWFnMXVCWWZ0cVEtSmNIbUJqUWJHWnl3?oc=5>) 

---

📌 **Helping solve tough problems, saving IT staff's day**

iT 邦幫忙 reports on helping resolve difficult problems and saving IT personnel's day.

**Reference:** [一起幫忙解決難題，拯救 IT 人的一天 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE5xT3pYaWhPalN5TWxteE5adWNBQ3RfOHR3SEstTzA4M0MzR0ZfcTh0NXNOUVVZWkVvT3lsWDhQWkFuUk81UXZSS0JHQ3hxTnV1WTd0NVZiczJZWjdSeFhFNWNBc01RVm8?oc=5>) 

---

📌 **The number 290 days**

iT 邦幫忙 reports on the figure of 290 days.

**Reference:** [290 天的數字 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE80ajlCNzlSX0JEUElQQS1td2xIamtlX0FKWmtfOGxjbEhpRkhpRXdETWtkeGFNVjhaU1NXcTFhbWpwWElTV184MWdXMDZUTEhpUjg3eHlSUHQ1ZGVuUklyQmd3enBRdUk?oc=5>) 

---

📌 **Taipei City Government AI Agent governance: from "work process in exchange for computing power" to security and administrative systems**

iThome reports on how the Taipei City Government governs AI agents, spanning work process in exchange for computing power through security and administrative systems.

**Reference:** [【治理篇】從「用工序換算力」到資安與行政制度，臺北市政府如何治理AI Agent？ - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LWUE0UGY1Umhid3R6aEYwa19MaEk5Ry1DdFctN0dpZ3QxRV9FX2FIZzVjOTFONnVwbEtUMm5vcnVMNmM0MWNZb1dIRlV3Zw?oc=5>) 

---

📌 **JPCERT/CC Opens Registration for Control System Security Conference 2027**

JPCERT/CC announced registration for the 19th Control System Security Conference 2027, scheduled for February 10 at Asakusabashi Hulic Hall in Tokyo. The free, venue-only event targets control system stakeholders and includes sessions on OT resilience, IEC 62443 standards, vulnerability response, and ICS incident response. Registration closes February 1 at 23:59, with archive videos planned for permitted sessions on YouTube afterward.

**Reference:** [お知らせ：制御システムセキュリティカンファレンス2027参加登録開始](<https://www.jpcert.or.jp/event/ics-conference2027.html>) 

---

📌 **US State Governments - iThome**

iThome RSS headline reports coverage related to US state governments.

**Reference:** [美國州政府 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxPdjNxY0M5XzFCMDF2WjlfeHlXVlEwTTRhMlNXRTB2NnNaME9qVGk1MGZURHFySE9SVEp2RjVxbW9zTnhlbV9wcHRTTVY5TjZoUDJnOTJUOW9sNHNRcFdnQ2tNakVKZC1VLUNMcGV6VU5sbnlkRU05NVhRVmM3b1lxVE9R?oc=5>) 

---

📌 **STIX 2.1 - iThome**

iThome RSS headline reports coverage related to STIX 2.1.

**Reference:** [STIX 2.1 - iThome](<https://news.google.com/rss/articles/CBMiT0FVX3lxTE1HUjVYUEhUWm9hUmMzcDRyaWoyelFzdVFOZnphYnlsRFRLTnl4QzJRSjJrOGgyRS1iRGF4Q2VaQlhtSU5TeVlaRUx2S0plSTg?oc=5>) 

---

📌 **Black-box testing - iThome**

iThome reports on black-box testing.

**Reference:** [黑箱測試 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE1HVkFPcHdNOGJwNFNIMW5jZHoyUXZGX2JKLVcwaGJRTXBKMEhCOWdDMEFSalAzSEZBZ3p5bTA1WjBVQjUwTEhlZ0l3YUwwQzZ0bzk3WU9JbGo1ajBJWmU4ODNvT2F6OENwSkdHV21BdXFnemJHVFE?oc=5>) 

---

📌 **Labor shortage - iThome**

iThome reports on labor shortages.

**Reference:** [缺工 - iThome](<https://news.google.com/rss/articles/CBMiXkFVX3lxTE96NWtoUklUYTA0ZnJLM0VudTdYX3B2LWFnTzVfLTZQeTU1d0RWbGhVRV9fVUZ5UnpRR1ZSQ2ZGRGpBYkQ1aE1zX2RjeXRacGNOZnFabnA1SjNTbHlHaUE?oc=5>) 

---

📌 **Taiwan Academic Research Backbone Network upgrades from 100G to 400G, deploying 19 nodes island-wide with up to 1.6 Tbps transmission capacity - iThome**

iThome reports that Taiwan's academic research backbone network is upgrading from 100G to 400G, with 19 nodes deployed across Taiwan and maximum transmission capacity reaching 1.6 Tbps.

**Reference:** [臺灣學研骨幹網路從100G升級至400G，全臺布建19個節點，最高傳輸能力達1.6Tbps - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE02SS1aSVN2RzVuUVRlWWVwZnQ0RnZEV3BCR3FqMURzbU5DaV9VVHRnczkxbnY3U3RBd2hfelVmdmxSQVZ1TWExcXN2d1p5dw?oc=5>) 

---

📌 **Build a Cloud-Based Quantitative Trading System with Cloud Platforms - iThome**

iThome reports on building a cloud-based quantitative trading system using cloud platforms.

**Reference:** [利用雲平台，打造雲端量化交易系統！ - iThome](<https://news.google.com/rss/articles/CBMitgFBVV95cUxPTEgycXdqWUQwTnhSNEVaeVd4WEx4LWxXWEFfalRhVXNHR1M1VWJ0anJiVFhGU3FicVdKOE1vRDRTbGlzaHdXaU9wUFRjOVhFdlJabWtZaUdMRnY1QXQyNEtLMk9lQzBxMTJ2VkEzNlFfbkhsejFMdC1VcGFFLVdleElGMTNpRGxPdHhHMG1YbXlQYllGand2VDZBY2V5eWp1LWZrUHlleG9JS0ZLNmdvLXlYU19aQQ?oc=5>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261214-1-1797265433837 -->
