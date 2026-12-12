---
title: "CISO Daily Digest: Hackers Exploit Critical Vite Flaw to Deploy Havoc via Shellcode Hidden in Battery Chemistry Data (20261212)"
description: "Active exploitation of a critical Vite dev-server flaw is delivering Havoc C2 through steganographic shellcode, while international police disrupted Chaos ransomware and ARTEX-linked attackers hunted ASP.NET machine keys after NemesIIS exploitation."
pubDate: 2026-12-12
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Hackers Exploit Critical Vite Flaw to Deploy Havoc via Shellcode Hidden in Battery Chemistry Data

Threat actors are actively exploiting CVE-2026-140097 in Vite dev servers to execute arbitrary commands and deploy a Rust-based loader that hides shellcode in fake battery-chemistry TSV data. The loader ultimately drops the Havoc Demon C2 implant, which masquerades as Kubernetes API traffic and beacons every 30 seconds over port 443 before preparing deployment of a DLL payload through process hollowing into dllhost.exe.

Exploitation began December 1, 2026, less than 24 hours after the CVE was issued, and has been observed from more than 700 mostly cloud and VPS source IP addresses, including Iran. Activity targets credentials for AI and infrastructure access, including OpenAI, Anthropic, Gemini, Claude, Codex, AWS, GCP, Kubernetes, and GitHub tokens, and attempts root escalation through Docker.

The flaw affects only Vite dev servers explicitly exposed to the network via `--host` or server.host, and patched versions include vite 8.3.7, 8.2.5, 8.1.7, 7.3.8, and 6.4.6, plus vite-plus 1.5.1. CISA added CVE-2026-140097 to its KEV catalog on December 11, 2026, with FCEB fixes due by December 14, 2026.

### 📌CISO Impact

- **Patch exposed Vite dev servers immediately —** Update Vite to patched versions (8.3.7, 8.2.5, 8.1.7, 7.3.8, 6.4.6, or vite-plus 1.5.1) and ensure dev servers are not exposed to the network via `--host` or server.host; CISA KEV requires FCEB fixes by December 14, 2026.
- **Assume compromise on exposed NemesIIS servers and rotate keys —** Install the .NET Framework update for CVE-2026-142748 and the IIS update for CVE-2026-105519, reboot, investigate for webshells and suspicious w3wp.exe child processes, and replace machine keys plus exposed secrets where compromise is suspected because patching alone does not revoke stolen-key access.
- **Monitor for Havoc and ARTEX indicators —** Watch for C2 traffic masquerading as Kubernetes API calls to verify.windows-upgrade\[.\]app, cellbudget.exe, shell.dll loaded into dllhost.exe, and ARTEX-style agentic activity searching for machine keys, Vault tokens, and cloud credentials.

**Reference:** [Hackers Exploit Critical Vite Flaw to Deploy Havoc via Shellcode Hidden in Battery Chemistry Data](<https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html>)

---

## Active Threats This Week

📌 **International Police Take Down Chaos Ransomware, Arrest 4**

Dark Reading reports that international police took down the Chaos ransomware operation and arrested four people; customer impact and practical actions are conditional pending fuller reporting.

**Reference:** [International Police Take Down Chaos Ransomware, Arrest 4](<https://www.darkreading.com/threat-intelligence/police-take-down-chaos-ransomware-arrest-4>) 

---

📌 **NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access**

Microsoft reports attackers used the ARTEX agentic offensive framework alongside CVE-2026-142748 (NemesIIS) to search compromised classic ASP.NET servers for machine keys, database credentials, Vault tokens, and connection strings; patching alone does not remove access gained with stolen keys, and Huntress observed compromises drop from about 145 servers per hour to about 3 per hour by Friday.

**Reference:** [NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access](<https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html>) 

---

📌 **Microsoft Urgently Patches Another 0-day Vulnerability in IIS**

Microsoft has released an emergency patch to address a zero-day vulnerability identified in Internet Information Services (IIS).

**Reference:** [Microsoft экстренно патчит еще одну 0-day-уязвимость в IIS](<https://xakep.ru/2026/12/11/cve-2026-105519>) 

---

📌 **HashiCorp Confirms HCP Terraform Breach Impacted Customers as Service Remains Offline**

HashiCorp has confirmed that a subset of customers were impacted by a breach of its HCP Terraform service, which has remained offline since the unauthorized access was reported. While the company is hardening security before restoring the hosted service, it noted that self-managed and on-premises versions of products like Vault, Terraform, and Consul were not affected. The breach follows a separate incident involving unauthorized access to continuous integration (CI) systems, where automation accounts were used to attempt pushing secret-stealing code to GitHub repositories, though the company stated no successful unauthorized signing of releases was detected.

**Reference:** [HashiCorp Confirms HCP Terraform Breach Impacted Customers as Service Remains Offline](<https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html>) 

---

📌 **Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory**

Microsoft has identified a Windows backdoor named ShadowWraith, attributed to the Storm-2453 cluster—a group assessed with moderate confidence to be a sub-cluster of the Turla espionage group. The malware is designed to receive C# source code from operators and compile or execute it directly in memory, allowing for highly flexible, post-infection behavior. The backdoor utilizes sophisticated communication protections, including AES encryption wrapped with RSA public keys and additional obfuscation layers, to interact with command servers. Current activity is concentrated in Ukraine, with additional targeting observed in Asia and the Middle East.

**Reference:** [Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory](<https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html>) 

---

📌 **Google paid researcher $75,000 for feedback form vulnerabilities**

Google awarded $75,000 to a researcher for vulnerabilities found in feedback forms, according to a headline report from Xakep.

**Reference:** [Google выплатила исследователю 75 000 долларов США за уязвимости в формах обратной связи](<https://xakep.ru/2026/12/11/formbox-flaw>) 

---

📌 **Ledger vulnerability may endanger more than 1200 BTC**

A vulnerability in Ledger may put more than 1200 BTC at risk, according to a headline report from Xakep.

**Reference:** [Уязвимость в Ledger может поставить под угрозу сохранность более 1200 BTC](<https://xakep.ru/2026/12/11/ledger-bitcoin-vulnerability>) 

---

📌 **GitHub Tightens Security For Development Workflows, But Threats Persist**

GitHub has tightened security for development workflows, but threats persist, according to a headline report from Dark Reading.

**Reference:** [GitHub Tightens Security For Development Workflows, But Threats Persist](<https://www.darkreading.com/application-security/github-tightens-development-workflows-threats-persist>) 

Supplemental search context: [Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261212-1-1797091296439 -->
