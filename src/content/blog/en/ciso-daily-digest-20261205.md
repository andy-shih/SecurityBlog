---
title: "CISO Daily Digest: Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin (20261205)"
description: "EAGERBEE's HiveMind plugin is actively spying on Russian and Belarusian organizations with 52 commands, while active exploitation of Veeam and OpenEMR vulnerabilities and CISA's KEV additions for PingIDM and Azure API Management flaws highlight ongoing credential theft, web shell deployment, and administrative abuse risks."
pubDate: 2026-12-05
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin

Kaspersky researchers have uncovered an undocumented plugin called HiveMind used with the EAGERBEE backdoor in attacks targeting Russian and Belarusian entities since 2024. The plugin supports 52 commands enabling system reconnaissance, file operations, payload retrieval, lateral movement, certificate collection, stealthy exfiltration, DLL loading, and SOCKS proxy relaying. Earliest known EAGERBEE samples date to April 2022, preceding its first documented use against Mongolia, and the HiveMind plugin has been active against Russian organizations since at least July 2024.

### 📌CISO Impact

- **Detect and block modular backdoor plugin delivery —** EAGERBEE's HiveMind plugin downloads additional modules and exfiltrates data slowly, so security teams should monitor unsigned DLL loading, suspicious SOCKS proxy traffic, and outbound C2 connections in Russian and Belarusian environments.
- **Prioritize patching for actively exploited Veeam and OpenEMR flaws —** Apply Veeam Service Provider Console 9.3.0.35057 and OpenEMR 8.5.0 immediately; where patching is delayed, restrict internet exposure and hunt for web shells and unauthorized SSH keys.
- **Rotate credentials after Azure API Management remediation —** Because server-side fixes do not invalidate exposed secrets, rotate APIM credentials and Azure Key Vault references, then investigate any unexpected activity tied to previously exposed credentials.

**Reference:** [Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin](<https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html>)

---

## Active Threats This Week

📌 **Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities in Active Cyberattacks**

The Canadian Centre for Cyber Security warns that CVE-2026-58072 and CVE-2026-58073 in Veeam Service Provider Console are under active exploitation and were added to the EU KEV catalogue on November 23, 2026, with no public details on exploitation success. Separately, VulnCheck recorded over 1,000 attacks exploiting eight OpenEMR flaws from November 9, 2026, across 12 IP addresses, resulting in database credential theft, web shell deployment, and persistent multi-architecture implants with SSH backdoors. Users are advised to patch Veeam to version 9.3.0.35057 and OpenEMR to version 8.5.0, restrict internet access, and check publicly accessible instances for web shells and unauthorized SSH keys.

**Reference:** [Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities in Active Cyberattacks](<https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html>) 

---

📌 **CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation**

CISA added CVE-2026-80325 and CVE-2026-80326 for PingIDM and CVE-2026-139934 for Microsoft Azure API Management Classic to its KEV catalog, requiring federal patching by December 7, 2026. Microsoft confirmed the Azure APIM issue was remediated server-side on November 19, 2026, with no downloadable update, and warned that remediation does not invalidate previously exposed credentials. CISA and Ping Identity have not released IoCs, victim details, or threat actor attribution, while Norway's NSM previously disclosed CVE-2026-139934 targeting energy companies.

**Reference:** [CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation](<https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html>) 

---

📌 **Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months**

Italian digital rights group Osservatorio Nessuno found that Italian spyware vendor Robco SpA published an app called MySupport on Apple's App Store under the developer identity MKV Srls, where it remained undetected for six months before removal. Targeting iPhone users in Italy, the app had fewer than 5,000 downloads according to Sensor Tower and used an iOS Shortcut as an activation mechanism that connected to attacker-controlled command-and-control infrastructure over WebSockets. Phishing pages mimicking Italian mobile operators lured Android users into sideloading an APK version, while a separate Lotto Italia phishing page linked to an iOS Shortcut that extracted a C2 URL and encrypted device identifier. Version 1.1.7 of MySupport embedded the iOS sandbox escape bad\_query to access WhatsApp data on iOS 26.0 through 26.6.1 and iOS 27.0 beta 4, and the exploit has since been patched by Apple. The spyware enabled microphone access, location tracking, contact and photo gathering, WhatsApp chat access, and silent background audio recording, exfiltrating all collected data to an attacker-controlled server. The Android variant used a dropper to install its main payload, abused accessibility services to bypass Google's Restricted Settings and disable Play Protect, and used a transparent overlay to block uninstallation attempts. Apple confirmed it removed the app after finding hidden code that gathered user data in violation of App Store guidelines.

**Reference:** [Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months](<https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html>) 

---

📌 **Malware-distributing apps found in Microsoft Store**

Xakep reports that malware-distributing applications were found in Microsoft Store, with no further technical details provided in the available headline.

**Reference:** [В Microsoft Store нашли приложения, распространяющие малварь](<https://xakep.ru/2026/12/04/microsoft-store-malware>) 

---

📌 **USB2Shell Linux kernel vulnerability allows root access via USB device**

Xakep reports on the USB2Shell Linux kernel vulnerability that allows root access using a USB device, with no further technical details provided in the available headline.

**Reference:** [USB2Shell: уязвимость в ядре Linux позволяет получить root-доступ с помощью USB-девайса](<https://xakep.ru/2026/12/04/usb2shell>) 

---

📌 **Millions of PLCs At Risk From 40 New CODESYS Bugs**

Dark Reading reports that 40 newly disclosed vulnerabilities in CODESYS put millions of PLCs at risk. The report frames the issue as affecting industrial control systems but does not specify confirmed exploitation, affected vendors, or remediation status.

**Reference:** [Millions of PLCs At Risk From 40 New CODESYS Bugs](<https://www.darkreading.com/ics-ot-security/millions-plcs-risk-40-codesys-bugs>) 

---

📌 **Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns**

The Hacker News reports that Chrome plans to stop trusting certificate chains relying on ECDSA P-256 CA keys starting March 15, 2027, after which affected sites will show full-page warnings. The trigger is the CA key anywhere in the chain, not the site's own key. Site operators should check every certificate in each chain, obtain replacements from a CA chain without P-256 keys—ideally aligned with CNSA 1.0—and deploy them before the deadline. Moving server keys off P-256 and enabling hybrid X25519MLKEM768 key agreement are separate, recommended tasks that do not satisfy the chain requirement. Chrome has contacted affected CAs but has not published a list. ctlogs.dev counted 173.2 million of 629.3 million November TLS certificates signed by 64 issuing CAs using P-256 keys, a lower-bound figure counting certificates rather than sites. A small survey found eight of 39 well-known sites chaining through a P-256 CA key, including sites served via Google Trust Services' WE1 intermediate, SSL.com, and Sectigo intermediates. Google Trust Services has already moved to GTS R1 as default issuance and discourages chains to GTSR4 and GlobalSign ECC Root CA - R4. No practical attack on P-256 is publicly established, and Chrome claims none exists.

**Reference:** [Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns](<https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html>) 

---

📌 **PHP2Shell - iThome**

iThome's RSS feed carries a headline-only item titled PHP2Shell. No article body, technical details, affected scope, or confirmed impact is available from the source.

**Reference:** [PHP2Shell - iThome](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9XdkxPSDdsekczeEpmbDc0bHRtUGt4Z0VFU1ZxMXNhdmdrSjg1MV83QVlrZ2trWW82Y0szai1DZGR2WEhFdE02dnh5U3AxUGFSdmNtT3c4Z0RsSEFrWldTTDV4MEh5cjg?oc=5>) 

---

📌 **November's Outages Are a Resilience Wake-Up Call**

Dark Reading headlined 'November's Outages Are a Resilience Wake-Up Call,' highlighting resilience concerns following November outages without providing full article details.

**Reference:** [November's Outages Are a Resilience Wake-Up Call](<https://www.darkreading.com/cyber-risk/november-outages-resilience-wake-up-call>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261205-1-1796486497966 -->
