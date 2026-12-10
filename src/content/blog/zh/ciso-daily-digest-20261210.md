---
title: "CISO 每日摘要：Linux 漏洞導致 Claude Cowork 沙盒逃逸 (20261210)"
description: "影響 Linux 沙箱、NemesIIS Web 伺服器及 Cisco 電子郵件安全閘道的關鍵漏洞與主動利用情形。"
pubDate: 2026-12-10
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Linux 漏洞導致 Claude Cowork 沙盒逃逸

Linux 作業系統中發現一個漏洞，報告指出該漏洞可在 Claude Cowork 環境中導致沙盒逃逸。該缺陷允許本應與主機系統隔離的進程繞過這些安全邊界。

儘管逃逸的具體機制與 Linux 核心或子系統行為相關，但影響在於可能從受限環境中橫向移動，或未經授權存取底層主機。

安全研究人員正在監控這個漏洞如何促進從沙盒化應用程式到更廣泛系統存取的過程，凸顯了共用 Linux 基礎設施上容器化或沙盒化工作負載的風險。

### 📌對 CISO 的影響

- **電子郵件閘道完整性 —** CVE-2026-131530 的主動利用凸顯了透過電子郵件標頭在 root 層級發生未經驗證遠端程式碼執行的風險。使用 Cisco Secure Email Gateway 的組織必須優先更新 Anti-Spam 引擎，以防止整個系統遭到破壞。
- **沙箱安全可靠性 —** Claude Cowork 中回報的 Linux 沙箱逃逸凸顯，隔離機制並非絕對可靠。防禦者應實施防禦縱深，以緩解容器化或沙箱化進程突破其邊界時的影響。
- **漏洞快速擴散 —** NemesIIS 利用的規模已影響數千個組織，顯示 Web 伺服器漏洞擴散的速度之快。快速修補與資產可視性對於縮小曝光窗口至關重要。

**參考來源:** [Linux Bug Enables Sandbox Escape in Claude Cowork](<https://www.darkreading.com/vulnerabilities-threats/linux-bug-sandbox-escape-claude-cowork>)

---

## 本週活躍威脅

📌 **NemesIIS 漏洞攻擊快速擴大，影響超過 2,200 台主機及 2,000 個組織**

NemesIIS 漏洞的利用正在顯著擴大，報告指出超過 2,200 台主機及 2,000 個組織已受影響。

**參考來源:** [NemesIIS漏洞攻擊活動迅速擴大，已波及逾2,200臺主機，逾2,000個組織受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4zR1l3amk3QXFzMHlvc0ZlWFo4SnRhUGZiN1AwVjMwaUEzaE1vV2l3b3hFUm81ajJrRnpNRVREMDV4emlhcXdxcV8zUkN5dw?oc=5>) 

---

📌 **駭客利用 Cisco Secure Email Gateway 漏洞可獲取完整 Root 權限**

攻擊者正在積極利用 Cisco AsyncOS 軟體中 Cisco Secure Email Gateway Anti-Spam 引擎的一個嚴重漏洞。該漏洞編號為 CVE-2026-131530，源於電子郵件標頭解析邏輯保護不足。未經驗證的遠端攻擊者可發送包含 SMTP 標頭中任意程式碼的特製電子郵件，以在底層作業系統上執行 root 權限指令。儘管 CVSS 分數為 6.5，Cisco 仍將其指定為關鍵安全影響等級 (SIR)，因為該漏洞涉及一連串弱點，可實現完整權限提升。該漏洞影響實體與虛擬 Cisco Secure Email Gateway 實例，無論設備如何設定均不例外。Secure Email and Web Manager 與 Secure Web Appliance 未受影響。Cisco 已釋出更新，在所有使用 Anti-Spam 引擎版本 3.13.3-118 或更新版本的受授權並受支援 AsyncOS 軟體發行版本中封鎖攻擊鏈。使用 Cisco Secure Email Cloud Gateway 的客戶已透過標準升級受到保護，而內部部署硬體或虛擬設備的使用者必須確保 Anti-Spam 引擎已更新。值得注意的是，更新引擎不需要完整產品重新啟動，但對於已停用自動更新者，則需要手動介入。

**參考來源:** [Hackers Exploit Cisco Secure Email Gateway Flaw That Can Grant Full Root Access](<https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html>) 

---

📌 **JPCERT/CC 警告 .NET Framework 遠端程式碼執行漏洞 (CVE-2026-142748)**

JPCERT/CC 警告 Microsoft 揭露 CVE-2026-142748，這是一個 .NET Framework 3.5 至 4.8.1 版本中，在啟用 ASP.NET 時存在的經過身分驗證的遠端程式碼執行漏洞。JPCERT/CC 報告指出，自 2026 年 12 月 9 日以來，漏洞利用情況已快速擴大，公開的漏洞利用代碼據稱已被重新用於發起企圖安裝 Web Shell、竊取 ASP.NET machineKey，以及在 IIS 伺服器上部署勒索軟體的攻擊。Microsoft 已發布安全更新；受影響系統應進行修補並重新啟動，並應優先處理面向網際網路的系統。JPCERT/CC 還建議檢查存取記錄、處理執行歷史紀錄及檔案變更，以尋找被入侵的跡象，如果無法排除被入侵的可能性，則應考慮變更 machineKey 和憑證。

**參考來源:** [注意喚起: .NET Frameworkにおけるリモートコード実行が可能な脆弱性（CVE-2026-142748）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260039.html>) 

---

📌 **CrowdStrike 警告 NemesIIS 漏洞利用正在全球擴散，攻擊者竊取 ASP.NET machine keys**

iThome 報導 CrowdStrike 發出警告，NemesIIS 漏洞利用在全球範圍內廣泛發生，攻擊者利用該漏洞竊取 ASP.NET machine keys。

**參考來源:** [CrowdStrike示警NemesIIS漏洞利用肆虐全球，駭客藉此竊取ASP.NET機器金鑰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5hbGlDMmwwV0Z3eEhXS3BvWnFWRXNfNUFQcDhkN2tMMzhsU0lnTXpuMnhtcWZzeDltelJvR0RRell5azc0YUttUHN0VUdwZw?oc=5>) 

---

📌 **血糖監測儀漏洞可能導致致命過量投藥**

Dark Reading 報導，Sibionics 與 Sinocare 的血糖監測儀存在漏洞，可能導致致命過量投藥，兩家廠商雖然加密了通訊，但將加密金鑰硬編碼在應用程式程式碼和感測器韌體中。

**參考來源:** [Glucose Monitor Bugs Could Open Door to Fatal Overdoses](<https://www.darkreading.com/vulnerabilities-threats/glucose-monitor-bugs-fatal-overdoses>) 

---

📌 **駭客利用 Microsoft Exchange 零日漏洞**

俄羅斯新聞媒體 Xakep 報導，駭客正在主動利用 Microsoft Exchange 的零日漏洞。

**參考來源:** [Хакеры эксплуатируют 0-day-уязвимость в Microsoft Exchange](<https://xakep.ru/2026/12/09/exchange-0-day>) 

---

📌 **與俄羅斯有關的 Caspian Raven 駭客針對 36 個實體進行網路間諜攻擊**

Check Point Research 披露了一項與俄羅斯結盟的網路間諜行動，代號 Caspian Raven，針對中亞、高加索、南亞和烏克蘭的能源、國防、政府和航空組織。該行為者自 2026 年 10 月以來已針對哈薩克斯坦、烏茲別克、亞美尼亞、亞塞拜然、格魯吉亞和土耳其。它使用密碼噴灑、帶有惡意 Word VBA 巨集的標準網路釣魚、反向 SSH 隧道、Cloudflare Tunnel、Plink、Omnispray Scanner 和 EWS Mailbox Downloader 來存取 Microsoft Exchange 信箱並分發後續網路釣魚。兩起哈薩克斯坦案例中確認了資料外洩；烏茲別克有三台機器受感染，亞美尼亞有一台電腦遭入侵，但未確認發生資料外洩。該行動還掃描了 Fortinet FortiGate 防火牆、SSL-VPN 閘道、IP 攝影機，並針對巴基斯坦電力市場營運商 VPN、孟加拉國國防組織的 Microsoft 365 帳戶，以及不丹政府 VPN 服務。36 個目標於 2026 年 4 月至 11 月初之間被發現。

**參考來源:** [Russia-Linked Caspian Raven Hackers Target 36 Entities in Cyber Espionage Campaign](<https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html>) 

---

📌 **全球超過 34,000 部 Exchange Server 受零日漏洞威脅暴露，包括台灣的 559 部**

iThome 透過 Google News RSS 報導，全球超過 34,000 部 Exchange Server 受到零日漏洞威脅暴露，其中台灣有 559 部。

**參考來源:** [全球逾3.4萬臺執行個體暴露於Exchange Server零時差漏洞威脅，臺灣也有559臺 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE55VHRHeUJXdW1CclYtSlFoeFV1MGcwU1QtTERrTjhOOUJNclUtS29zWWd5aEE5UXR0dWRrOGt6RFBXNWVVNWxIdEtja1RNUQ?oc=5>) 

---

📌 **PAL CLOSET 電商平台遭入侵，約 960 萬筆會員紀錄外洩**

據報導，由 3COINS 營運的電商平台 PAL CLOSET 已遭受數據外洩，導致約 960 萬筆會員紀錄遭到暴露。

**參考來源:** [3COINS營運商PAL電商平臺PAL CLOSET遭駭，外洩約960萬筆會員資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBCRU9jUVhEOERRTlRIa3ZZVzdZX0M4U0ZGb3kyWnIybnJYSVgzajVKZFFYVU5kU0lwZ3ZuZzZCWUNoajZiNk10dmRFeG1Kdw?oc=5>) 

---

📌 **漏洞警報：Movable Type 中的作業系統指令注入漏洞 (CVE-2026-125615)**

Movable Type 中發現了一個編號為 CVE-2026-125615 的嚴重作業系統指令注入漏洞。Six Apart 報告指出，該漏洞可能允許遠端攻擊者執行任意作業系統指令。目前已觀察到此漏洞在野外被利用的情況。此漏洞影響多個版本，包括 Movable Type 9.3.1 及更早版本、9.0.11 及更早版本、8.8.7 及更早版本，以及 Movable Type Premium 版本 9.3.1、9.0.11 和 2.19 及更早版本。此外，基於 Movable Type 開發的產品 PowerCMS 也受到影響。雖然 Movable Type Cloud 版本已在 2026 年 12 月 1 日的維護期間完成修補，但仍敦促地端軟體使用者更新至最新的安全版本（9.3.2、9.0.12 或 8.8.8），或移除 'mt-wizard.cgi' 檔案作為臨時緩解措施。

**參考來源:** [注意喚起: Movable TypeにおけるOSコマンドインジェクションの脆弱性（CVE-2026-125615）に関する注意喚起  \(更新\)](<https://www.jpcert.or.jp/at/2026/at260036.html>) 

---

📌 **駭客利用偽造 CAPTCHA 將 OpenCode AI 編碼代理工具武器化**

微軟詳細說明了一項名為「ClickFix」的攻擊活動，該活動利用偽造的 reCAPTCHA 提示來誘騙加密貨幣用戶執行惡意的 PowerShell 指令。一旦用戶將指令貼上至 Windows 的「執行」對話框，系統將下載一個安裝程式，並在基於 Chromium 的瀏覽器上安裝惡意的「PDF Viewer」瀏覽器擴充功能。此擴充功能能夠竊取 Cookie、瀏覽紀錄、螢幕截圖和表單數據，同時還能在網頁中注入攻擊者控制的 JavaScript。與此同時，該攻擊會部署一個 PowerShell 任務執行器，利用合法的 OpenCode AI 編碼代理工具。攻擊者透過一個任務 JSON 檔案向本地 AI 代理提供惡意提示，從而允許定期在本地設備上執行未經授權的操作。

**參考來源:** [Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs](<https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html>) 

---

📌 **CISA 警告 NemesIIS 等六個漏洞遭到主動攻擊**

美國網路安全與基礎設施安全局（CISA）發出警告，指出正遭到主動攻擊的六個漏洞中，包括影響 NemesIIS 的漏洞。建議組織檢查系統中這些特定缺陷，以降低未授權存取或服務中斷的風險。

**參考來源:** [美國CISA警告NemesIIS等6個漏洞遭到積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5UOERsRzl2UTd3QU5JQktISlFyYlNJU1JjeHZBblZVS04tMTBYUWpMRGtqaC1HcUVhM2JCbm94d3dqOVpYYUk2M2xnZzBVdw?oc=5>) 

---

📌 **Bitkey 通報影響 8,708 位客戶的數據外洩**

電子錢包製造商 Bitkey 披露了一起涉及 8,708 位客戶資訊的資料外洩事件。該公司在調查客戶數據未授權外露後，報告了此次外洩事件。

**參考來源:** [Производитель кошельков Bitkey сообщил об утечке данных 8 708 клиентов](<https://xakep.ru/2026/12/09/bitkey-data-leak>) 

---

📌 **Fortra 確認 Cobalt Strike 中斷服務是網路攻擊所致**

Fortra 確認，近期影響 Cobalt Strike 的服務中斷是由網路攻擊造成。該事件影響了該工具的可用性或功能，該工具廣泛用於對抗模擬和滲透測試。

**參考來源:** [Fortra Confirms Cobalt Strike Disruption Was a Cyberattack](<https://www.darkreading.com/cyberattacks-data-breaches/fortra-confirms-cobalt-strike-disruption-cyberattack>) 

---

📌 **SANS 警告在防禦 ICS 環境免受 AI 攻擊方面仍有缺口，近 60% 受訪者觀察到適應性惡意程式嘗試規避檢測**

SANS 警告，針對工業控制環境的防禦仍有缺口，難以防禦 AI 攻擊，且近 60% 的受訪者觀察到適應性惡意程式嘗試規避檢測。

**參考來源:** [SANS示警工控環境防禦AI攻擊仍有缺口，近六成受訪者觀測到企圖規避偵測的自適應惡意程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAybDhLLXFfMWNwOE5Fd3g1UnU2UllKSlNzdnZSZWEyd1huNjBrOUJtdFllRFJJV2hfc2lkMGE3dDJYUkIzU0tmcXp4UWNKUQ?oc=5>) 

---

📌 **JPCERT/CC Eyes：攻擊者利用 AI 資源**

JPCERT/CC 報告，自 2026 年 9 月以來，攻擊者濫用被入侵的雲端憑證和伺服器存取權來濫用 AI 服務，包括 Amazon Bedrock 和 Claude Code，導致成本增加，並可能利用被劫持的資源攻擊其他組織。對 330 台攻擊源伺服器的調查發現，設有包含 DeepSeek、AWS、Google、Anthropic、阿里雲、OpenAI、Azure、小米和 StepFun 在內的供應商的 LLM 服務組態，但組態存在本身並不確認實際使用或竊取的憑證。攻擊者也掃描可從網際網路存取的 AI 資源，例如 Ollama、Dolphin、Gradio、Heretic、ComfyUI 和 Open WebUI。JPCERT/CC 未在此類案例中確認 AI 啟用的零日漏洞利用，但敦促組織保護 AI 伺服器暴露、憑證、最小權限權限，並監控異常使用和成本。

**參考來源:** [お知らせ：JPCERT/CC Eyes「攻撃者によるAIリソースの悪用」](<https://blogs.jpcert.or.jp/ja/2026/12/ai_resource_hijacking.html>) 

---

📌 **安全警示：重大 Microsoft ASP.NET 漏洞觸發攻擊浪潮，正視資料偵測超過 45 個組織和 80 部裝置成為目標**

重大 Microsoft ASP.NET 漏洞觸發攻擊浪潮，正視資料偵測到超過 45 個組織和 80 部裝置遭到攻擊嘗試。

**參考來源:** [【資安警訊】Microsoft ASP.NET 重大漏洞爆發攻擊潮！中芯數據偵測逾45 個組織、80 台設備遭攻擊嘗試 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5BZ08tWmM1ck9lTXZzTFJpQ0lqblBpcERMeGE1eEdlVzZWcDdZQzhUTUcydVZYQkRDclpqcWZUa0VIUjFTc0RCcFJFbw?oc=5>) 

---

📌 **HashiCorp 資安事件擴及雲端，HCP Terraform 面臨未授權存取與服務暫停**

iThome 報導，HashiCorp 資安事件已擴及雲端，HCP Terraform 發生未授權存取並導致服務暫停。此為 RSS 僅標題報導；來源未提供技術細節、確認受害數量或服務恢復時間表。使用 HCP Terraform 的組織應將其視為持續中的服務中斷，並監控 HashiCorp 通告以獲取補救指引。

**參考來源:** [HashiCorp資安事件延燒至雲端，HCP Terraform遭未經授權存取並暫停服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1BNGVjeWF3aGVwbjlObld5cXdodThFMnE5ZTNHd3hlbXBmLV9IT2RQM3M5Mk1UN2tJa0lGc2dqdmRUZ1pzS1h2N2RkdHJzQQ?oc=5>) 

---

📌 **Apache 修補關鍵 HTTP/2 漏洞，可能允許使用反向 DNS 查詢的伺服器發生遠端程式執行**

The Hacker News 報導，Apache HTTP Server 版本 2.4.72 修補了一個關鍵 HTTP/2 漏洞，編號為 CVE-2026-137827，該漏洞可能損壞堆積記憶體並導致遠端程式執行。該漏洞影響執行 2.4.17 至 2.4.71 版本、且啟用 HTTP/2 並執行反向 DNS 查詢（例如透過 Require host 或 HostnameLookups On）的伺服器。這兩種行為皆非預設啟用。撰寫時未發現公開漏洞利用程式碼或確認的攻擊事件。Apache 建議升級至 2.4.72，並指出僅停用 HTTP/2 無法替代修補，因為該版本還修補了另外 13 個安全漏洞。

**參考來源:** [Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups](<https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html>) 

---

📌 **JPCERT/CC Eyes：追蹤 AI 濫用攻擊基礎設施揭示長期應對挑戰**

JPCERT/CC 報告，使用 Agentic Offensive Framework 伺服器的攻擊者對全球組織發動高頻率入侵，頻繁切換攻擊向量並在兩至三天內拋棄基礎設施。該活動至少自 2026 年 5 月起被觀察到，涉及多個國家，日本為目標國之一但並非唯一重點。攻擊者利用已知漏洞、管理介面與 API 設定錯誤、暴力破解驗證、WebShell、Mimikatz 與憑證竊取。JPCERT/CC 指出，受害者提供的情報通常在基礎設施已失效後才到達，使得傳統下架方式效果較差。該組織呼籲持有相關 IOC 或確認遭針對的組織直接聯絡 JPCERT/CC。

**參考來源:** [お知らせ：JPCERT/CC Eyes「AI悪用攻撃インフラの追跡から見えた長期的対処の課題について」](<https://blogs.jpcert.or.jp/ja/2026/12/midterm_report_aof_attacks.html>) 

---

📌 **Censys 發現超過 139,000 台不支援之 Exchange 伺服器暴露於公共網路，可能面臨零日漏洞風險**

iThome 報導，Censys 識別出超過 139,000 台不支援且暴露於公共網路的 Exchange 伺服器，可能面臨零日威脅。

**參考來源:** [Censys發現全球逾13.9萬臺已終止支援的舊版Exchange Server暴露於公開網路，可能受零時差漏洞威脅 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5fQnpzaHd0YUtqck8zdEJVQXBYbmMxRWxuTXd6RFE4cWNvVl9KdVVvZVJGeW9jd1VsbkRoX2lGUmR5LTFrNnVNNy02VWpFQQ?oc=5>) 

---

📌 **FBI 警告 NemesIIS 漏洞正遭快速利用，建議無法立即修補的 IIS 伺服器暫時下線**

iThome 報導，FBI 警告 NemesIIS 漏洞正遭快速利用，並建議無法立即修補的 IIS 伺服器暫時下線。

**參考來源:** [FBI示警NemesIIS漏洞遭迅速利用，建議無法即時修補的IIS伺服器暫時下線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1EMVZRZDlmSzQ1N29yYk8wSnFNTG1iWklXZE8tWXNwdDdUTy1zcTJjQjZyQ2hZSk5McVR0TExGYmRPWllfNWRQc3pqdFdkdw?oc=5>) 

---

📌 **Microsoft 發布 Windows 10 延伸安全性更新，強化 PowerShell 遠端管理安全性**

iThome 報導，Microsoft 發布 Windows 10 延伸安全性更新，以強化 PowerShell 遠端管理的安全機制。

**參考來源:** [微軟發布Windows 10延伸安全性更新，強化PowerShell遠端管理安全機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9ZX2hPM2tzUkFrb2RudFFXMUhZVnVZS1JCMzFPRWFKQ0xqY3RNZW1zQUdQS3JJTlRLUnNwS0t1NkVIWnJ5Y3RKdUgwekM1dw?oc=5>) 

---

📌 **G.Skill 網站遭入侵，用於散布惡意軟體**

Xakep 報導，G.Skill 網站遭到入侵，並被用於散布惡意軟體。

**參考來源:** [Сайт G.Skill взломали для распространения малвари](<https://xakep.ru/2026/12/09/g-skill-site-malware>) 

---

📌 **Mirai 僵尸網路出現 10 年，仍在物聯網攻擊中佔據主導地位，針對攝影機的攻擊激增近 15 倍**

iThome 報導，Mirai 僵尸網路在出現十年後，仍持續主導物聯網攻擊，針對網路攝影機的攻擊增加近 15 倍。

**參考來源:** [殭屍網路Mirai問世10年仍主導IoT攻擊，針對網路攝影機的攻擊增至近15倍 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBOdkxnVkpyRGktZk5uSUJrMWhDRDFTUW9UbFhEUTZFcmZSYm5WUWZnQWxPaEF0b203dzJfWkxSVTMwdF9yc3B5TTZsaWdudw?oc=5>) 

---

📌 **Microsoft 修補超過 1,300 個漏洞，為 2026 年最後一個補丁週二**

Xakep 報導，Microsoft 在 2026 年最後一個補丁週二修補超過 1,300 個漏洞。

**參考來源:** [Microsoft исправила более 1300 уязвимостей в рамках последнего «вторника обновлений» 2026 года](<https://xakep.ru/2026/12/10/december-2026-patches>) 

---

📌 **Microsoft 修補 Windows IIS2Bleed 漏洞，研究人員警告可能存在遠端程式碼執行且嚴重性可能被低估 - iThome**

Microsoft 已修補一個稱為 IIS2Bleed 的 Windows 漏洞，研究人員警告該漏洞可能導致遠端程式碼執行，且其嚴重性可能被低估。

**參考來源:** [微軟修補Windows漏洞iis2bleed，研究人員警告恐導致遠端程式碼執行，嚴重程度遭低估 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5uckU2WHk3cHlwTFNBUmZXbG9HdkVWLXJvNXhtWnRmSG1YekphTGk0TWNpN1V1WHhtWHRFUUd5QmhJVnFEQ3Z0dFZ4dWtwQQ?oc=5>) 

---

📌 **駭客工具箱已在您的端點上 —— 本次網路研討會將教導如何發現它**

Bitdefender 與 Cyentia Institute 分析超過 5,500 個組織的 840 萬個安全事件與 29 億次工具執行，發現 84% 的攻擊都使用了「陸地現有資源」（Living-off-the-Land）二進位檔，惟惡意使用僅佔日常合法活動的極小部分。Cyentia Institute 的 Wade Baker 與 Bitdefender 的 Martin Zugec 將在網路研討會上說明如何區分可信 IT 工具的濫用與例行管理，並優先處理高風險行為。

**參考來源:** [The Hacker's Toolkit Is Already on Your Endpoints — This Webinar Shows How to Spot It](<https://thehackernews.com/2026/12/the-hackers-toolkit-is-already-on-your.html>) 

---

📌 **英國央行徵聘主要金融機構 CEO 推動四項復原力優先事項，以 AI 安全威脅與密碼學靈活性為重點 - iThome**

英國央行正與主要金融機構的首席執行官合作，推動四項復原力工作流，並著重 AI 安全威脅與密碼學靈活性。

**參考來源:** [英國央行找來各大金融機構CEO推動四大韌性工作，AI資安威脅和密碼敏捷性都是重點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5wWlJYeG04UUp1XzUxbzY0d1NhcVoxTjBFMHR6LXpmYjdsdFdNVDZoendMQzZCQlBfOGItcEZObmVJbzU3OUdaRXlBUnJtdw?oc=5>) 

---

📌 **'Dolos' AI 攻擊將惡意指令隱藏於圖像中**

Dark Reading 報導，'Dolos' AI 攻擊將惡意指令隱藏於圖像中，可能針對處理視覺輸入的 AI 系統。

**參考來源:** ['Dolos' AI Attack Hides Malicious Instructions Inside Images](<https://www.darkreading.com/cyberattacks-data-breaches/dolos-ai-attack-malicious-instructions-images>) 

---

📌 **JVN：多款聯想平板電腦在 Android 確認啟動功能中使用已知測試金鑰**

JVN 報導，多款聯想平板電腦直接在其 Android 確認啟動功能中使用已知測試金鑰。

**參考來源:** [JVN: 複数のLenovo製タブレットのAndroid Verified Boot機能において既知のテスト用鍵がそのまま使用されている問題](<https://jvn.jp/jp/JVN33436631>) 

---

📌 **衛生福利部揭示醫療安全韌性轉型四大佈局，確保醫院遭駭並離線四週仍能持續運作 - iThome**

iThome 報導，台灣衛生福利部已提出醫療安全韌性轉型四大佈局，以確保醫院在發生網路事件時持續運作。

**參考來源:** [衛福部揭醫療資安韌性轉型4大布局，就算醫院遭駭停機4周、也要能持續營運 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5kcVUzUnd4b1REc25KOVg1eXNnUzYtVnNpYnNyN1RHbmgzSEhPTGRER0ZFdTc4WFYycWZlWS1YTjFZYUxZd0toX1FtQ1V3QQ?oc=5>) 

---

📌 **JVN：KEYENCE KV STUDIO 和 KV REPLAY VIEWER 使用後釋放漏洞**

JVN 指出影響 KEYENCE KV STUDIO 與 KV REPLAY VIEWER 的使用後釋放漏洞。

**參考來源:** [JVN: キーエンス製KV STUDIOおよびKV REPLAY VIEWERにおける解放済みメモリ使用の脆弱性](<https://jvn.jp/vu/JVNVU90818181>) 

---

📌 **JVN：KEYENCE VT STUDIO 多項漏洞**

JVN 指出影響 KEYENCE VT STUDIO 的多項漏洞。

**參考來源:** [JVN: キーエンス製VT STUDIOにおける複数の脆弱性](<https://jvn.jp/vu/JVNVU96566295>) 

---

📌 **JVN：多項 KEYENCE 產品中 XML 外部實體參考（XXE）限制不當漏洞**

JVN 指出影響多項 KEYENCE 產品的 XML 外部實體參考（XXE）限制不當漏洞。

**參考來源:** [JVN: キーエンス製複数製品におけるXML外部エンティティ参照（XXE）の不適切な制限の脆弱性](<https://jvn.jp/vu/JVNVU98062224>) 

---

📌 **Anthropic 更新 Claude 政策以防止在網路安全疑慮下破解加密**

ET Enterprise AI 報導，Anthropic 已更新 Claude 的政策，以防止在網路安全疑慮下破解加密。該報導未提供進一步的技術細節，也未確認任何特定事件。

**參考來源:** [Anthropic updates Claude's policies to prevent breaking encryption amid cybersecurity concerns - ET Enterprise AI](<https://news.google.com/rss/articles/CBMi-wFBVV95cUxNdloybU8tNF9aUmpnWi1lXzZraXN6OVJrRm9adktjdjR0QnJReHV0M3JlbFFzcGV2VUdQdmtCemNNM3p1SERGbHRqUW40cDdReTdtR1FkTm93WnpUcVpYb0hPWXdydlBiNGh4TUdVR1NGRy1INnpodTZxSTJkNTFKb1I4YVpHc1pxT2NLY3lzREE3Mk5WODFMZDdDR09RZlFaSlRoWG5rNXpNQlNCR2JGZGI1ZTl2TUpoTi1aOGhmVi1kVUsteWpuSVVGS01ja1Z2MDd2SlFuWTdQUTR2UkFoNG1HamEwR0FqTzJ2MzFxd0U5YUE2V2hmTHJvMA?oc=5>) 

---

📌 **AI 驅動攻擊導致超過一百萬筆個人紀錄外洩；Hudson Rock 憑證外洩情資識別出潛在攻擊進入點**

iThome 報導一場 AI 驅動的攻擊導致超過一百萬筆個人紀錄外洩，並利用 Hudson Rock 憑證外洩情資來識別潛在的攻擊進入點。該報導未指明確認的受害者、受影響的組織或遭利用的漏洞。

**參考來源:** [AI 網攻逾百萬筆個資外洩，Hudson Rock 憑證外洩情資揪出潛在攻擊入口 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE91WjZlM1hVTUNUeW8tVi1mZ2pBVmpPSG5FRktnWFNtYnlJcnlmQnVkVEZDNHB6VUplanV0ZzlUazh2dW9PN3dNZUNzcw?oc=5>) 

---

📌 **Terraform Cloud**

iThome 發布關於 Terraform Cloud 的報導。由於 RSS 饋送中沒有額外的文章內容，因此無法對報導的事件或公告進行具體細節摘要。

**參考來源:** [Terraform Cloud - iThome](<https://news.google.com/rss/articles/CBMiWkFVX3lxTFBVUDllUHh1Z2I2X0p1NEF2Wnh4aFkwZ3I3WkhqOUxFd3FNdDAtT01mSk1mWXJ4c3gyOVVPT3NaMW5mNFpBMXUwYlM0RUdpR0JMeDJ4dmJXdW1Edw?oc=5>) 

---

📌 **澳洲首度就社群媒體年齡限制裁罰，TikTok 涉嫌未提供調查文件**

澳洲當局已針對社群媒體年齡限制執行，開出首張罰鍰。報導指出，TikTok 可能未配合要求，提供進行中的調查所需之特定文件。

**參考來源:** [澳洲社群媒體年齡限制首度開罰，TikTok疑未依要求提供調查文件 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1BaXJGZVFOLV9KOXlpVFNsVFpsM3dOSHNOQldDZTktcnBFdUtEWUJoTjRGeUxXb0ZGSkx3VVY5QUl2ejZleTVoU1JqR1ZOUQ?oc=5>) 

---

📌 **Smashing Security Podcast #496：路由器製造商是否危害其自身客戶？**

最新一期 Smashing Security 播客，探討關於路由器製造商的擔憂，以及其行為或漏洞是否實質上危害了使用者群。

**參考來源:** [Smashing Security podcast #496: Did a router maker just burgle its own customers?](<https://grahamcluley.com/smashing-security-podcast-496>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261210-1-1796920983742 -->
