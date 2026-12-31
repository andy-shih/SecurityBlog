---
title: "CISO Daily Digest: CISA Adds 8 Exploited Vulnerabilities to KEV, Including Trellix, PaperCut, and VMware vCenter (20261231)"
description: "This report covers recent critical vulnerability developments, including CISA's KEV updates, an AI-assisted exploitation campaign against HaloPSA, and mass exploitation of Citrix NetScaler authentication bypass flaws."
pubDate: 2026-12-31
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## CISA Adds 8 Exploited Vulnerabilities to KEV, Including Trellix, PaperCut, and VMware vCenter

The Cybersecurity and Infrastructure Security Agency (CISA) has updated its Known Exploited Vulnerabilities (KEV) catalog to include eight new vulnerabilities that are currently being actively leveraged by threat actors. The additions encompass critical software components from multiple vendors, including Trellix, PaperCut, and VMware vCenter.

### 📌CISO Impact

- **Prioritize Patching for KEV-listed Assets —** Immediate attention should be given to any Trellix, PaperCut, or VMware vCenter instances, as CISA's KEV designation indicates these vulnerabilities are being actively exploited in the wild.
- **Monitor API and Authentication Endpoints —** The HaloPSA and Citrix incidents highlight the risk of unauthenticated API abuse; organizations should audit anonymous API endpoints and ensure strict authorization controls are enforced for all administrative functions.
- **Evaluate AI-Driven Threat Capabilities —** The use of AI agent harnesses to automate reconnaissance and exploitation suggests a shift toward faster, highly organized attack cycles that can bypass traditional detection windows.

**Reference:** [CISA新增8項已遭利用漏洞至KEV，涵蓋Trellix、PaperCut與VMware vCenter - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5PT2h1Zy1OOGVOcG5pTU1Sd2pzWE5NQmF3aExlSzByZFFRekhSNlJwRUR5ZVZZZThhZDA0VEEtOUdxZl83RDVBa1ZJUEZZQQ?oc=5>)

---

## Active Threats This Week

📌 **AI-Assisted Hackers Abused HaloPSA Ticket API Weeks Before Halo2Shell Disclosure**

Threat intelligence researchers identified an AI-assisted operation using an agent harness named Numa to abuse HaloPSA's anonymous ticket-creation functionality. This activity occurred approximately 24 days before the public disclosure of the 'Halo2Shell' exploit chain, which includes CVE-2026-160777 (CVSS v4: 9.3). The exploit chain allows unauthenticated attackers to obtain administrator access via the API and subsequently execute commands on the Windows server by leveraging the stored email feature and email template preview. In addition to the primary exploit, Halo has identified a similar authorization flaw in the anonymous '/api/kbarticle/vote' endpoint, tracked as CVE-2026-160778 (CVSS v4: 9.2). This vulnerability could allow unauthenticated users to perform privileged actions through a lack of proper authorization checks. The observed operations involved a Russian-speaking operator utilizing an 'Operator agent' to attack targets and an 'Analyst agent' to verify results. The attackers used anonymous POST requests to the '/api/Tickets' endpoint to facilitate their unauthorized access.

**Reference:** [AI-Assisted Hackers Abused HaloPSA Ticket API Weeks Before Halo2Shell Disclosure](<https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html>) 

---

📌 **Hacker Exploits Critical Citrix NetScaler Flaw to Obtain 94 Unauthorized Sessions in 8 Seconds**

A mass exploitation campaign targeted thousands of Citrix NetScaler endpoints by leveraging CVE-2026-19490 (CVSS: 9.3), an authentication bypass vulnerability patched in August 2026. During a single eight-second scanning window, an attacker successfully obtained valid session cookies from 94 of the 9,337 endpoints tested. The operator was observed attempting to plant root payloads and testing whether certain gateways could be used to relay requests to external websites via clientless VPN configurations.

**Reference:** [Hacker Exploits Critical Citrix NetScaler Flaw to Obtain 94 Unauthorized Sessions in 8 Seconds](<https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html>) 

---

📌 **NSA, CISA Urge Immediate Action on 3 Cryptographic Systems After AI Discoveries**

The U.S. National Institute of Standards and Technology (NIST), alongside the NSA, CISA, ODNI, and the ONCD, has accelerated the deprecation schedule for several cryptographic algorithms. NIST has deprecated P-256 and Ed25519, advising organizations to transition away from these curves. Following a revised schedule, these algorithms will be disallowed for new digital signatures and new key establishment after December 31, 2027. Existing signatures may still be verified, and keys for already protected information may be recomputed as legacy use. The updated guidance also targets the Digital Signature Algorithm (DSA), certain deprecated Diffie-Hellman groups (such as IKE groups 22, 23, and 24), and elliptic-curve pairing-based cryptography, all of which the agencies recommend mitigating immediately through approved cryptography or compensating controls.

**Reference:** [NSA, CISA Urge Immediate Action on 3 Cryptographic Systems After AI Discoveries](<https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html>) 

---

📌 **Part of Japan's Electronic Government Services Disabled Due to Hacker Attack**

Reports indicate that a portion of Japan's electronic government services has been taken offline following a cyberattack.

**Reference:** [В Японии из-за хакерской атаки отключили часть электронных госуслуг](<https://xakep.ru/2026/12/30/mynaportal-leak>) 

---

📌 **Zoho Confirms Hackers Stole Customer Data After Compromising Two Employee Accounts**

Zoho reported that attackers used social engineering to compromise two employee work accounts, leading to the theft of certain customer data. While the company stated that passwords, tokens, payment card information, and customer-stored business data were not exposed, the stolen information includes names, job titles, email addresses, phone numbers, company details, and subscription or contract information. The breach also potentially included records of customer interactions with sales and support teams. Zoho has secured the affected accounts and is contacting impacted customers directly. The company warned users to remain vigilant against fraudulent payment requests that might leverage the stolen billing or invoice details to appear legitimate.

**Reference:** [Zoho Confirms Hackers Stole Customer Data After Compromising Two Employee Accounts](<https://thehackernews.com/2026/12/zoho-confirms-hackers-stole-customer.html>) 

---

📌 **Hyflock hackers who claim to have stolen Samsung data partially release information and ask security firms to verify authenticity**

iThome reports that hackers claiming to have stolen Samsung data under the Hyflock name have disclosed partial information and requested security companies verify its authenticity.

**Reference:** [聲稱竊取三星資料的Hyflock駭客疑公開部分資訊，還要資安公司驗證真實性 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBTNGhhdWhjcldkTTVDRGtvcHVsNDMzU2dwdUU1TnhUZV9sVlRZanNEV1h4TWtPVzM0QnFOMWZmN1VFYW1RMnNXWEJsSzZHQQ?oc=5>) 

---

📌 **Anthropic also faced cyberattack similar to one that led to Google's Gemini 4 code theft**

The Hacker News reports Anthropic detected and blocked cyberattack attempts similar to Google's disclosed Gemini 4 incident, with Reuters citing a person familiar with the matter. Anthropic says there is no evidence of material impact and no source code, customer or employee data, models, or model weights were accessed without authorization. CEO Dario Amodei acknowledged the incident on X, calling security a top priority. Google disclosed that an unknown attacker stole software code from Gemini 4 Hydrogen and Carbon after breaching a testing environment using an employee credential flaw on December 24 and 25, with no signs of model tampering or unauthorized access to customer, user, or training data. It is unclear whether the same threat actor is behind both attacks.

**Reference:** [Anthropic Also Faced Cyberattack Similar to One That Led to Google’s Gemini 4 Code Theft](<https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html>) 

---

📌 **Ubiquiti patches 10 UniFi OS vulnerabilities, attackers can bypass authentication to directly access devices**

iThome reports Ubiquiti has patched 10 vulnerabilities in UniFi OS that could allow attackers to bypass authentication and directly access devices.

**Reference:** [Ubiquiti修補UniFi OS共10項漏洞，攻擊者可繞過身分驗證直接存取設備 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBVeTRjNmh2UFFCcFZoQkFqUDB3YjJtSjZSbzVfejNjM0tPeW1hemluR1BWTURFQU1yRzZVSjlPMmlUS0d6Rnl2Wnh0ODRyQQ?oc=5>) 

---

📌 **GitHub Rushes to Fix Flaw That Could Compromise CI/CD Workflows, Temporarily Disrupting Actions**

GitHub disclosed a potential security issue that could have allowed a threat actor to compromise certain GitHub Actions workflows. The flaw was located in the Actions control plane and required no user action. GitHub took immediate containment action, causing reduced availability and run start delays for self-hosted, larger, and standard runners, along with delays in Actions runner group updates. Two status-page incidents from December 30, 2026 were later marked resolved. GitHub stated that Actions is now operating normally and the patching process is complete. A detailed report is planned for a later date, with a partial update possible if it takes longer.

**Reference:** [GitHub Rushes to Fix Flaw That Could Compromise CI/CD Workflows, Temporarily Disrupting Actions](<https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html>) 

---

📌 **Japan Digital Agency Electronic Application and File Sharing Systems Hacked, Large Amount of Personal Data Possibly Leaked**

iThome reports that Japan's Digital Agency electronic application system and file sharing system were consecutively hacked, with a possibility of a large-scale personal data leak.

**Reference:** [日本數位廳電子申請系統、檔案共享系統接連被駭，恐有大量個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBuSjlQeUlNcGNlelBFYTA1TjZSMUw5eWxQR3JsRVZQREJGRVlQajZhWW9OTU03LU5SWmFNMjV1V1dETFJrNzdkNXpoR3c1Zw?oc=5>) 

---

📌 **Apache Software Foundation Hacked, Syncope Demonstration Environment Served as Entry Point, Backups and Credentials Accessed**

iThome reports that the Apache Software Foundation was hacked, with the Syncope demonstration environment serving as the intrusion entry point, resulting in access to backups and credentials.

**Reference:** [Apache軟體基金會遭駭，Syncope展示環境成入侵破口，備份與憑證遭存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oYUhUYUpFVlNlNXZ0WDY1NlRTRUtYVHQ3TEl4OS1fSDhHZk95Njc3RVFWSUNpajdKVHlxMlJQOFQzXy16TU5ldk9wV1JqUQ?oc=5>) 

---

📌 **Anthropic Apologises After Claude’s Hidden Computer Scanner Triggers Privacy Backlash**

Techtimes.co.uk reports Anthropic apologized after Claude's hidden computer scanner triggered a privacy backlash.

**Reference:** [Anthropic Apologises After Claude’s Hidden Computer Scanner Triggers Privacy Backlash - www.techtimes.co.uk](<https://news.google.com/rss/articles/CBMikgFBVV95cUxQNDJ6NC15Rm9tMzNjMmNzNEVtX1VHVnFyVjBacUVhb0lTV3AzbExxY25JTnZpTmxaS2pPeWx2TUlxaDA5QWVIVklNUFlBZTI4MzZUZnhySDAwMmotY1JHWC0wa1F2R1NSdm13QU1yeXZpdGV6RmhVYkZ4d1NSNlUtU05CRnNLbXl5UUM0YmZPUkdKZw?oc=5>) 

---

📌 **SpaceX and Tesla Lost Claude Over Grok Training as Anthropic Faces Its Own Privacy Storm**

Startup Fortune reports SpaceX and Tesla lost Claude over Grok training as Anthropic faces its own privacy storm.

**Reference:** [SpaceX and Tesla Lost Claude Over Grok Training as Anthropic Faces Its Own Privacy Storm - Startup Fortune](<https://news.google.com/rss/articles/CBMitwFBVV95cUxNd2M1ZnA1VVpqRUlla0huZHdFc3pfdlBybDd1VWVwQm9wdVdlVXBPeUt6SlhEcF9MVk0teE10dklLMUgtclRFaUxhRUt0bFJ4cGo5dEhSNU5oOWlPajNuTzF5VF9pYkNRWDJIdU5YaW12N2hJMXpkdFdUWmY1dUZ4QUtaaEttaVg4UTJIR0dJN2MwbDFFZExUR3VsX0tYOGR4cVM1WWtOalQ3R25DQmVVbXYxMkFOR00?oc=5>) 

---

📌 **Interpol Coordinates International Law Enforcement Operation HAECHI-VII to Combat Online Fraud, Seizes $142 Million in Assets**

iThome reports Interpol coordinated international law enforcement operation HAECHI-VII to combat online fraud, seizing $142 million in assets.

**Reference:** [國際刑警組織協調跨國執法行動HAECHI-VII打擊網路詐騙，查扣1.42億美元資產 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5mMm5KenJoRnJhNUNyWUpuYTlGNDVWdHFFdkdKUmZDcGVEamdTbUtybkd0S2FJVVRlRXllTlVoRW40UjluV0VZSlhma3VzZw?oc=5>) 

---

📌 **Hon Hai Technology Group Outsourced Training Platform Breached, Leading to Employee Data Leak**

A breach of an outsourced educational training platform used by Hon Hai Technology Group (Yulon Motor) has resulted in the leakage of some employee personal information.

**Reference:** [和泰汽車委外教育訓練平臺遭駭，部分員工個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBYOS1xZ2JrWS13N09rTjZGS0NGbF9OMmNEZkZOYk1aOUFURHFmLUtvWkI1SWUxRENfR0F2bHhnaFBtbHJ4ZWRfOEIxRU95dw?oc=5>) 

---

📌 **Zoho Employees Targeted by Social Engineering Attack; Client Invoices and Contract Information Potentially Compromised**

Zoho employees have been targeted in a social engineering attack, creating a risk that client invoices and contract details may have been exposed.

**Reference:** [Zoho員工遭社交工程攻擊，客戶發票與合約資訊恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9qbFpvaWtvVE8zTF9uRFk2UVBWR09iRlVicUEwTmtkdTNRalh6MzR5LUxHSmJwdlVpWUJLMHBHTjctOFVtLW5zZmppempZdw?oc=5>) 

---

📌 **Your Quote-to-Cash System Is the Worst Place to Learn Agentic AI Security**

The integration of agentic AI within Quote-to-Cash systems presents significant security challenges, as these sensitive financial workflows may not be suitable environments for testing or learning AI security protocols.

**Reference:** [Your Quote-to-Cash System Is the Worst Place to Learn Agentic AI Security](<https://www.darkreading.com/cybersecurity-operations/quote-to-cash-system-worst-place-learn-agentic-ai-security>) 

---

📌 **Cyfirma advocates external threat landscape management with early warning and industry-specific deception**

iThome reports that Cyfirma advocates an External Threat Landscape Management approach combining early warning with industry-specific deception techniques.

**Reference:** [Cyfirma倡議外部威脅態勢管理ETLM作法，結合早期預警與產業專屬欺敵技術 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5SblZKeldQVEtMdmxxLU1rX2hsN1EtR3R2Vy1BUXprXzd5MV80MzZGXzczN0E5RzR0UXI4d3FmRWZTeDJaTWZfS3NWTHFUUQ?oc=5>) 

---

📌 **Member personal data leaked**

iThome reports a member personal data leak.

**Reference:** [會員個資外洩 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxPZS1hSTU4bm84ajNRaWpYSlVqY1QtSFR4SHB0M0xmUThSZTVQRzN1blllNTA3N2lUaURHMTlfb0cycEFTcGRGLVJkam9UWGYtSHNaZFV4LTZWQ2xXNW03NGJEU3hTaktabGFxam5meEEzTExFYm54eFV3VERmWEJkbEl1RVAwc0Y1blRrY1Z3?oc=5>) 

---

📌 **Adam's subsidiary outsourced membership management system suspected of personal data leak**

iThome reports that an outsourced membership management system at an Adam subsidiary is suspected of leaking personal data.

**Reference:** [亞都麗緻子公司委外會員管理系統疑似個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8tNENwV192cllEbHlOUUtfVU02RkJrY3BGZlloeFRfRTJ5aVZfTWpGV05MY2h2dTBIaElYbC1uVUNTSGFXc3hyRVZ4REN3QQ?oc=5>) 

---

📌 **Dark Web Monitoring - iThome**

iThome reports dark web monitoring.

**Reference:** [暗網監控 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE8tdEhINUdETjZ3ZW9ZTGdHNldDTmRENWpOLVZjRHgwMEVUdFZkMDRpZnY0Z2ktaHNrNERVQlBqZ0dRZDh3LUd6M3FGbEdhc1oxeUZGcHEtSExzVXlMVEl2X2NYV0RwTXNFVzBqZGRQU1JCT0RJWGc?oc=5>) 

---

📌 **Help Solve Problems, Save IT Professionals' Day - iT 邦幫忙**

iT 邦幫忙 reports IT problem-solving support.

**Reference:** [一起幫忙解決難題，拯救 IT 人的一天 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTFB0MjM4eVYxVENMYm1WZmhKa0FFbzRFbFhOUlEyZWJ5Wk5uLUx5NndwVUhzMEpQZDNNb0pqSWJtbjNnaXhRQUJZYmpBQ0J0YnFkeHhHRmw2cU02OVo5S1VyaTBkUE9jYlk?oc=5>) 

<!-- ciso-revision:ciso-20261231-1-1798734328893 -->
