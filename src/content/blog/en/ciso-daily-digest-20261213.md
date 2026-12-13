---
title: "CISO Daily Digest: China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phishing Campaign Targeting Over 200 (20261213)"
description: "StormBamboo exploited Nepal-Tibet flood relief themes in spear-phishing emails to deliver the Sliver implant to more than 200 Tibetan, Nepalese, and international targets, using compromised Nepal and Indian government infrastructure and archive nesting to bypass Windows Mark of the Web warnings."
pubDate: 2026-12-13
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phishing Campaign Targeting Over 200

Volexity has observed StormBamboo, a China-nexus cyber espionage group also tracked as Bronze Highland, Daggerfly, and Evasive Panda, conducting spear-phishing campaigns that use lures related to the August 2026 Nepal-Tibet floods to target Tibetan organizations and deliver the Sliver implant.

Attackers sent emails from a compromised Bagmati Provincial Government account in Nepal and linked to malicious TAR.GZ archives hosted on compromised Indian websites, including AIIMS Raipur, containing the HEADACHE dropper that downloads Sliver from blog.tibetanmonasteries.com.

Between March 26 and September 2, StormBamboo ran at least five phishing campaigns using compromised Indian government infrastructure and Taiwanese government email accounts, with some messages employing Word documents containing OLE objects to deploy HEADACHE and execute Sliver on compromised hosts.

### 📌CISO Impact

- **Strengthen phishing defenses against disaster lures —** Treat disaster-related email appeals as high-risk and enforce attachment sandboxing, URL isolation, and user reporting for messages requesting verification of casualties or missing persons.
- **Monitor trusted compromise chains —** Detect DLL sideloading, OLE object execution, and archive extraction behaviors, especially when files originate from compromised legitimate government or educational domains.
- **Validate C2 and threat intelligence coverage —** Block known Sliver C2 domains such as blog.tibetanmonasteries.com and enrich hunting with curated intelligence on StormBamboo, HEADACHE, and related China-linked tooling.

**Reference:** [China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phishing Campaign Targeting Over 200](<https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html>)

---

## Active Threats This Week



<!-- ciso-revision:ciso-20261213-1-1797175906317 -->
