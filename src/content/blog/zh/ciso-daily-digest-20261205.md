---
title: "CISO 每日摘要：駭客利用具備 52 指令間諜外掛的 EAGERBEE 後門攻擊俄羅斯與白俄羅斯目標 (20261205)"
description: "EAGERBEE 的 HiveMind 外掛正以 52 條指令間諜俄羅斯與白俄羅斯組織，同時 Veeam 與 OpenEMR 漏洞的主動利用，以及 CISA 對 PingIDM 與 Azure API Management 漏洞加入 KEV，凸顯了憑證竊取、Web Shell 部署與管理濫用的持續風險。"
pubDate: 2026-12-05
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 駭客利用具備 52 指令間諜外掛的 EAGERBEE 後門攻擊俄羅斯與白俄羅斯目標

Kaspersky 研究人員發現一款名為 HiveMind 的未記錄外掛，該外掛與 EAGERBEE 後門一同使用，自 2024 年以來一直針對俄羅斯與白俄羅斯實體發動攻擊。該外掛支援 52 條指令，可進行系統偵察、檔案操作、載體擷取、橫向移動、憑證收集、隱蔽資料外洩、DLL 載入與 SOCKS 代理中繼。最早已知的 EAGERBEE 樣本追溯至 2022 年 4 月，早於其首次針對蒙古記錄使用的時間，而 HiveMind 外掛自 2024 年 7 月至少起一直針對俄羅斯組織發動攻擊。

### 📌對 CISO 的影響

- **偵測與阻擋模組化後門外掛傳送 —** EAGERBEE 的 HiveMind 外掛會下載額外模組並緩慢外洩資料，因此安全團隊應於俄羅斯與白俄羅斯環境中監視未簽章 DLL 載入、可疑的 SOCKS 代理流量與外部 C2 連線。
- **優先修補主動遭利用的 Veeam 與 OpenEMR 漏洞 —** 立即將 Veeam Service Provider Console 更新至 9.3.0.35057 版與 OpenEMR 更新至 8.5.0 版；若修補延遲，應限制網際網路暴露，並搜尋 Web Shell 與未經授權的 SSH 金鑰。
- **Azure API Management 修復後輪替憑證 —** 由於伺服器端修復不會使暴露的機密失效，應輪替 APIM 憑證與 Azure Key Vault 參考，然後調查任何與先前暴露憑證相關的意外活動。

**參考來源:** [Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin](<https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html>)

---

## 本週活躍威脅

📌 **駭客在活躍網路攻擊中利用 10 個 Veeam 與 OpenEMR 漏洞**

加拿大網路安全中心警告，Veeam Service Provider Console 中的 CVE-2026-58072 與 CVE-2026-58073 正遭主動利用，並於 2026 年 11 月 23 日被列入歐盟 KEV 目錄，目前尚無利用成功的公開細節。另外，VulnCheck 記錄到自 2026 年 11 月 9 日起，透過 12 個 IP 位址對八個 OpenEMR 漏洞發動超過 1,000 次攻擊，導致資料庫憑證竊取、Web Shell 部署，以及帶有 SSH 後門的持久多架構植入程式。建議使用者將 Veeam 修補至 9.3.0.35057 版，將 OpenEMR 修補至 8.5.0 版，限制網際網路存取，並檢查公開可及的執行個體是否存在 Web Shell 與未經授權的 SSH 金鑰。

**參考來源:** [Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities in Active Cyberattacks](<https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html>) 

---

📌 **CISA 警告 PingIDM 與 Azure API Management 三個關鍵漏洞正遭主動利用**

CISA 將 PingIDM 的 CVE-2026-80325 與 CVE-2026-80326，以及 Microsoft Azure API Management Classic 的 CVE-2026-139934 列入 KEV 目錄，要求聯邦機關於 2026 年 12 月 7 日前完成修補。微軟確認 Azure APIM 問題已於 2026 年 11 月 19 日在伺服器端修復，且無可供下載的更新，並警告修復並不會使先前暴露的憑證失效。CISA 與 Ping Identity 尚未發布 IoCs、受害者細節或威脅參與者歸屬，而挪威 NSM 先前曾披露 CVE-2026-139934 針對能源公司。

**參考來源:** [CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation](<https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html>) 

---

📌 **商業 iPhone 間諜軟體 UltraMob 在 Apple App Store 上長達六個月未被發現**

義大利數位權利團體 Osservatorio Nessuno 發現，義大利間諜軟體廠商 Robco SpA 在 Apple App Store 上以開發者身分 MKV Srls 發布一款名為 MySupport 的應用程式，在被移除前長達六個月未被發現。該應用程式以義大利 iPhone 使用者為目標，根據 Sensor Tower 的數據，下載量少於 5,000 次，並使用 iOS 捷徑作為啟動機制，透過 WebSockets 連接到攻擊者控制的命令和控制基礎設施。模仿義大利手機運營商的網路釣魚頁面誘騙 Android 使用者側載 APK 版本，而另一個 Lotto Italia 網路釣魚頁面連結到一個 iOS 捷徑，該捷徑提取 C2 URL 和加密的裝置識別碼。MySupport 版本 1.1.7 嵌入了 iOS 沙盒逃逸漏洞 bad\_query，可在 iOS 26.0 至 26.6.1 以及 iOS 27.0 beta 4 上訪問 WhatsApp 數據，該漏洞目前已由 Apple 修補。該間諜軟體啟用了麥克風存取、位置追蹤、聯絡人和照片收集、WhatsApp 聊天記錄存取以及靜默背景音頻錄製，並將所有收集的數據外洩至攻擊者控制的伺服器。Android 版本使用下載器安裝其主要有效負載，濫用無障礙服務繞過 Google 的受限設定並禁用 Play Protect，並使用透明覆蓋層阻止卸載嘗試。Apple 確認已移除該應用程式，原因是發現了收集用戶數據違反 App Store 指南的隱藏程式碼。

**參考來源:** [Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months](<https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html>) 

---

📌 **Microsoft Store 發現散佈惡意軟體的應用程式**

Xakep 報導，在 Microsoft Store 中發現了散佈惡意軟體的應用程式，可用的標題中未提供進一步技術細節。

**參考來源:** [В Microsoft Store нашли приложения, распространяющие малварь](<https://xakep.ru/2026/12/04/microsoft-store-malware>) 

---

📌 **USB2Shell Linux 核心漏洞透過 USB 裝置允許 root 權限存取**

Xakep 報導，USB2Shell Linux 核心漏洞允許使用 USB 裝置取得 root 權限，可用的標題中未提供進一步技術細節。

**參考來源:** [USB2Shell: уязвимость в ядре Linux позволяет получить root-доступ с помощью USB-девайса](<https://xakep.ru/2026/12/04/usb2shell>) 

---

📌 **數百萬 PLC 面臨 40 個新 CODESYS 漏洞風險**

Dark Reading 報導，40 個新披露的 CODESYS 漏洞使數百萬 PLC 處於風險之中。報導將此問題描述為影響工業控制系統，但未說明確認的利用情況、受影響廠商或修補狀態。

**參考來源:** [Millions of PLCs At Risk From 40 New CODESYS Bugs](<https://www.darkreading.com/ics-ot-security/millions-plcs-risk-40-codesys-bugs>) 

---

📌 **Google Chrome 將於 2027 年 3 月停止信任 P-256 CA 金鑰，隨著密碼學顧慮增加**

The Hacker News 報導，Chrome 計劃於 2027 年 3 月 15 日起停止信任依賴 ECDSA P-256 CA 金鑰的證書鏈，屆時受影響網站將顯示全頁警告。觸發條件是鏈中的任何 CA 金鑰，而非網站自身的金鑰。網站運營者應檢查每個鏈中的每個證書，從不使用 P-256 金鑰的 CA 鏈獲取替換證書——理想情况下與 CNSA 1.0 對齊——並在截止日期前部署它們。將伺服器金鑰從 P-256 移開並啟用混合 X25519MLKEM768 金鑰協議是單獨推薦的任務，並不滿足鏈要求。Chrome 已聯繫受影響的 CA，但未發布名單。ctlogs.dev 統計 11 月 TLS 證書中有 1.732 億由 64 個使用 P-256 金鑰的發行 CA 簽署，總數為 6.293 億，這是按證書而非網站計算的下限數字。一項小型調查發現，39 個知名網站中有 8 個透過 P-256 CA 金鑰鏈，包括透過 Google Trust Services 的 WE1 中繼證書、SSL.com 和 Sectigo 中繼證書提供服務的網站。Google Trust Services 已將 GTS R1 作為預設發行，並勸阻連結到 GTSR4 和 GlobalSign ECC Root CA - R4。沒有公開確立的針對 P-256 的實際攻擊，且 Chrome 說不存在。

**參考來源:** [Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns](<https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html>) 

---

📌 **PHP2Shell - iThome**

iThome 的 RSS 訂閱源包含標題為 PHP2Shell 的僅標題項目。來源沒有文章內容、技術細節、受影響範圍或確認影響。

**參考來源:** [PHP2Shell - iThome](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9XdkxPSDdsekczeEpmbDc0bHRtUGt4Z0VFU1ZxMXNhdmdrSjg1MV83QVlrZ2trWW82Y0szai1DZGR2WEhFdE02dnh5U3AxUGFSdmNtT3c4Z0RsSEFrWldTTDV4MEh5cjg?oc=5>) 

---

📌 **十一月的中斷事件是彈性警鐘**

Dark Reading 標題為「十一月的中斷事件是彈性警鐘」，指出十一月中斷事件後的彈性問題，但未提供文章完整細節。

**參考來源:** [November's Outages Are a Resilience Wake-Up Call](<https://www.darkreading.com/cyber-risk/november-outages-resilience-wake-up-call>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261205-1-1796486497966 -->
