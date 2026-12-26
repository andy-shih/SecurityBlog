---
title: "CISO Daily Digest: Adminer fixes critical pre-auth RCE flaw, but official Docker image still ships vulnerable version (20261226)"
description: "Adminer patched a critical pre-auth remote code execution flaw, but Docker users must recreate containers because the official latest tag still ships vulnerable 6.3.2; Coinbase reported a deposit-processing bug theft of a small amount of corporate cash without customer fund impact; and Censys detailed a WordPress campaign that abused a university firewall to scan hundreds of thousands of sites and compromise six organizations through plugin file-upload flaws."
pubDate: 2026-12-26
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Adminer fixes critical pre-auth RCE flaw, but official Docker image still ships vulnerable version

Customers should replace deployed Adminer files with 6.3.4 or later, remove old copies under other filenames, and confirm the application version inside running containers rather than relying on a pull alone. Until patched, restrict access to the login page using network or web-server controls, block requests containing %00 in the query string, and consider unauthenticated HTTP authentication in front of Adminer as an untested option. After updating, compare deployed files against known-good copies and change database logins created during potentially tampered installations because patching does not reverse earlier compromise.

### 📌CISO Impact

- **Adminer Docker images may remain vulnerable after patching —** Security teams should verify the Adminer version running inside containers rather than assuming a pull updated the deployment, recreate containers from 6.3.4 or later, restrict login-page access, block %00 query strings, and rotate database credentials created during potentially tampered installations.
- **Financial platforms can lose corporate funds through internal logic bugs —** CISOs should review deposit and credit processing workflows for authorization and state-validation flaws, because an internal bug can drain corporate cash without any customer system compromise.
- **WordPress plugin supply chain and exposed infrastructure increase shell risk —** CISOs should inventory exposed WordPress plugins, prioritize patching file-upload components, monitor for web shells outside expected plugin directories, and treat third-party network infrastructure such as university firewalls as potential attacker staging points.

**Reference:** [Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version](<https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html>)

---

## Active Threats This Week

📌 **Hackers exploit Coinbase deposit processing bug to steal corporate funds**

Coinbase disclosed that attackers exploited a deposit processing bug to take a small amount of the exchange's corporate cash, while customer funds were not affected and no customer accounts or systems were accessed. The company said the bug has been patched and it is pursuing those responsible, but it has not explained how the bug was used or released technical details. On-chain analysts reported roughly $80 million to $86 million in withdrawals, much of it swapped into ether and DAI, but Coinbase has not confirmed any connection between those transfers and the bug and has not reported recovering any funds.

**Reference:** [Hackers Exploit Coinbase Deposit Processing Bug to Steal Corporate Funds](<https://thehackernews.com/2026/12/hackers-exploit-coinbase-deposit.html>) 

---

📌 **Attacker abuses university's firewall in WordPress campaign that scanned over 351,000 sites**

Censys disclosed that a threat actor used an OPNsense firewall on an Indonesian university network as infrastructure to scan more than 351,000 WordPress sites targeting the Contact Form 7 Drag and Drop Multiple File Upload plugin, plus 54,029 sites for Forminator and 24,995 for File Manager, with the goal of exploiting file-upload weaknesses and deploying the Alfa Team web shell for persistent access. The campaign referenced 14 vulnerabilities disclosed in 2026 and several unlisted flaws, sending unauthenticated requests to public plugin endpoints and placing web shell copies outside plugin-cleaned directories to survive cleanup. The attackers confirmed shells on six sites tied to five organizations, including a DNA testing company, a workplace consulting firm, a science communication project, a software company with two demo sites, and one Ukrainian site, while build paths and a December 22, 2026 archive suggest possible Iran Standard Time activity; researchers noted AI-assisted hallmarks in some tooling but did not attribute the campaign to a specific group.

**Reference:** [Attacker Abuses University’s Firewall in WordPress Campaign That Scanned Over 351,000 Sites](<https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html>) 

---

📌 **INTERPOL-Led Cyber Fraud Operation Seizes $142 Million, Identifies 5,760 Suspects**

A global law enforcement initiative known as Operation HAECHI-VII, coordinated by INTERPOL, has identified 5,760 suspects and seized approximately $142 million in assets during a five-month period between July and November 2026. The operation targeted diverse cyber-enabled financial crimes, including Business Email Compromise (BEC), investment fraud, romance scams, voice phishing, and money laundering. Authorities blocked roughly 163,000 bank accounts and froze 50 virtual asset wallets, recovering $132 million in government-backed currency and $8 million in virtual assets. Specific successes included the recovery of $13 million following a BEC scam targeting a Singaporean company and the seizure of stablecoins in Palau linked to scam centers. Additionally, Meta assisted by disabling over 222,000 user accounts and 11,000 ad accounts involved in promoting fraudulent content.

**Reference:** [INTERPOL-Led Cyber Fraud Operation Seizes $142 Million, Identifies 5,760 Suspects](<https://thehackernews.com/2026/12/interpol-led-cyber-fraud-operation.html>) 

---

📌 **Malware Distributed via Keychron Manufacturer Website**

Reports indicate that malware has been distributed through the official website of the keyboard manufacturer Keychron.

**Reference:** [Через сайт производителя клавиатур Keychron распространялась малварь](<https://xakep.ru/2026/12/25/keychron-malware>) 

---

📌 **Nexi Breach Exposes Card Data From About 42,000 Transactions, Including Some CVVs**

Italian payments group Nexi disclosed that unauthorized access to its systems, detected on December 10, 2026, allowed attackers to harvest sensitive payment transaction data. The breach impacted an estimated 42,000 transactions, representing approximately 0.0001% of the group's annual transaction volume. Stolen information included card details, with a limited number of instances involving Card Verification Value (CVV) numbers and customer contact details. Nexi stated that strong payment authentication protocols, such as biometrics and smartphone app notifications, mitigate the risk of unauthorized transactions using this data alone. The company has implemented containment measures, intensified monitoring, and notified relevant authorities and affected customers.

**Reference:** [Nexi Breach Exposes Card Data From About 42,000 Transactions, Including Some CVVs](<https://thehackernews.com/2026/12/nexi-breach-exposes-card-data-from.html>) 

---

📌 **Australia takes online services offline during holidays to prevent attacks**

Australian organizations are reportedly taking online services offline during the holiday period to prevent cyberattacks, according to RSS headline reporting from Xakep.

**Reference:** [В Австралии останавливают работу онлайн-сервисов на время праздников, чтобы предотвратить атаки](<https://xakep.ru/2026/12/25/au-services-offline>) 

---

📌 **Four quarterly issues of Hacker magazine at New Year price**

Xakep reports that four quarterly issues of Hacker magazine are being offered at a New Year price.

**Reference:** [Четыре ежеквартальных выпуска «Хакера» по новогодней цене](<https://xakep.ru/2026/12/25/quarterly-bundle>) 

---

📌 **SpaceX reportedly set to buy $250 billion of Nvidia chips in 2027 - Pasquale Pillitteri**

A Google News RSS headline reports that SpaceX is reportedly set to buy $250 billion of Nvidia chips in 2027, attributed to Pasquale Pillitteri.

**Reference:** [SpaceX reportedly set to buy $250 billion of Nvidia chips in 2027 - Pasquale Pillitteri](<https://news.google.com/rss/articles/CBMilgFBVV95cUxPTHJuVHRiR1daLXdMQ1AwTWthS1FDVDBkMGN2bks5SDRuT192M1ltZXUxSlo1aTlYVEhGUWMzVVFkVElSWTlTVHpSb3F1bC1xX3ZVS2tsQ1ZqZGV3a0MtWUFoQmR6bTFRUktSRTlFRWRkdlF4LTUxZGhxajZwVXBxVURMc29qcmdmY3R2LUpUTXJGcXA5ZWc?oc=5>) 

---

📌 **New Server Arrival: Is the Data Center Ready? CDCP Information Room Professional International Certification Class - iThome**

iThome reports on a CDCP information room professional international certification class addressing readiness after new server arrivals.

**Reference:** [恆逸\>新伺服器到貨之後，機房準備好了嗎？-CDCP資訊機房專業人員國際認證班 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1LajJ2SWgzQWIxYnAtXzZLSWR3S1N5QkFfUm8wUVp4NTM2bWEtV1pQVXY5dGs2OWw4THBtMW84TTJuM2VXV3NRNGE1Yw?oc=5>) 

<!-- ciso-revision:ciso-20261226-1-1798301018135 -->
