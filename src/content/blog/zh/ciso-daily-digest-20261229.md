---
title: "CISO 每日摘要：回顧：iPhone 零日漏洞、Halo2Shell、不受審查的人工智慧模型、W3C 入侵、Coinbase 黑客攻擊等 (20261229)"
description: "本週安全報導涵蓋 MobileBackup 中正在被主動利用的 iPhone 零日漏洞、導致企業資金被盜的 Coinbase 平台漏洞利用、暴露憑證與內部數據的 W3C 入侵事件、與 Apache Axis 漏洞相關的 Citrix Endpoint Management 雲端入侵，以及影響 Ubuntu 與 Kali Linux 長達一年的 anacron 後門。"
pubDate: 2026-12-29
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 回顧：iPhone 零日漏洞、Halo2Shell、不受審查的人工智慧模型、W3C 入侵、Coinbase 黑客攻擊等

Apple 已修補一個正在被主動利用的 iPhone 零日漏洞，該漏洞追蹤為 CVE-2026-145459，影響 MobileBackup，在處理惡意製作的 SQLite 資料庫時可能導致任意程式碼執行；Apple 表示該漏洞可能已被用於針對特定個體的精密攻擊，受影響的 iOS 版本為 27.3 之前，並感謝來自 OpenAI 的 Maddie Stone 與 Citizen Lab 的 Bill Marczak 發現該漏洞。

Coinbase 確認在聖誕節發生平台被入侵事件，威脅行為者透過存款處理漏洞進行提款，從而盜取企業資金；區塊鏈分析顯示 40 個錢包中有超過 8600 萬美元的可疑提款，而 Coinbase 指出沒有客戶資金或系統被存取，且該漏洞已修補。

W3C 披露發生於 2026 年 12 月 19 日至 20 日之間的入侵事件，未知行為者利用 Nu HTML Checker 中的一個關鍵遠端程式碼執行漏洞，存取了帳戶密碼雜湊、內部資料庫、電子郵件、機密文件、原始碼、系統設定與內部通信憑證，攻擊者在被盜郵件中搜尋付款、銀行與加密貨幣關鍵字，顯示可能具有財務動機。

### 📌對 CISO 的影響

- **為高風險用戶優先進行緊急 iOS 修補 —** CISO 應加速更新 iOS 與 iPadOS 至修補 CVE-2026-145459 的版本，特別是針對目標個體，因為 Apple 確認 MobileBackup 零日漏洞正遭受精密主動利用。
- **將 Citrix Endpoint Management 憑證視為已暴露 —** 客戶應輪換 API 金鑰、存取權杖、憑證、目錄憑證與透過策略下發的 Wi-Fi 及 VPN 密碼，並自 2026 年 12 月 24 日起檢視已註冊裝置的未識別活動。
- **驗證 Linux 安裝包完整性以針對 anacron —** 運行 Ubuntu 26.10 或 Kali Linux 的 CISO 應驗證 anacron 安裝包來源與完整性，套用可用的補救措施，並評估 root 層級後門存取是否可能已經發生。

**參考來源:** [⚡ Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Hack and More](<https://thehackernews.com/2026/12/recap-iphone-0-day-halo2shell.html>)

---

## 本週活躍威脅

📌 **Citrix 說黑客在端點管理雲端入侵中竊取客戶數據，敦促輪換憑證**

Citrix 披露，攻擊者利用 CVE-2026-90436（一個已知的 Apache Axis 1.4 漏洞）入侵 Citrix Endpoint Management 雲端伺服器並複製客戶數據，影響部分客戶，但建議所有雲端客戶輪換憑證。

**參考來源:** [Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation](<https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html>) 

---

📌 **Linux 排程工具 anacron 有後門長達一年，影響 Ubuntu 26.10 與 Kali Linux，讓攻擊者取得 root 權限**

iThome 報導，Linux 排程工具 anacron 被植入後門長達一年，影響 Ubuntu 26.10 與 Kali Linux，使攻擊者能取得 root 權限。

**參考來源:** [Linux排程工具anacron遭植入後門長達一年，波及Ubuntu 26.10及Kali Linux，攻擊者可藉此取得root權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBUemNSdmRjZHNfV2RQeHVia1hKYlJ2WlkwQXk3ajhTQlBzSkdwVFU1V2J0eVMzYTU5clN1djRKU1JxTHQ1WXc1blgtOWR0UQ?oc=5>) 

---

📌 **React2Shell 攻擊者竊取 LiteLLM 主鑰並建立具 100 萬美元預算的虛擬鑰匙**

研究人員揭露兩起攻擊行動，透過 SQL 注入與供應鏈入侵破壞 LiteLLM 部署並竊取 AI 提供商憑證。Lupovis 追蹤一起入侵事件，路徑從土耳其一家公司被攻破的 Next.js 前端，穿過其 Kubernetes 叢集，抵達 LiteLLM 主鑰，再連結至透過 CVE-2025-55182 從 172.86.86\[.\]97 源發的假冒虛擬鑰匙，該鑰匙預算為 100 萬美元並用於 LiteLLM\_CredentialsTable。第二起行動利用面向網際網路的 LiteLLM 閘道中一個已修補的 SQL 注入漏洞 CVE-2026-42208，該漏洞來自 15.235.119\[.\]50，且逐字提取加密憑證。Lupovis 還觀察到來自 39.43.191\[.\]75 在 2026 年 12 月 21 日的 MCP 命令執行嘗試，符合活躍被利用的 LiteLLM 命令注入漏洞 CVE-2026-42271。該日期的 Shodan 數據計算出 7,795 台面向網際網路的 LiteLLM 主機，主要位於美國、中國、德國、新加坡、日本和印度。獨立地，Broadcom 報告一項於 2026 年 10 月 10 日至 16 日期間失敗的行動，源自 192.255.229\[.\]92，針對 LiteLLM 代理與 MCP 介面使用 SSRF、MCP 程式碼注入、SQL 注入與 AWS 中繼資料竊取，發出 399 次請求，間隔中位數為 44 分鐘，客戶端名稱為 Mooncrack。

**參考來源:** [React2Shell Attacker Steals LiteLLM Master Key, Creates Virtual Key With $1 Million Budget](<https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html>) 

---

📌 **駭客在九個 AdalFlow 發行版中植入後門，使用可在卸載後倖存的竊取程式**

未知行為者於 2026 年 12 月 24 日的兩個小時內，將九個後門版本的 AdalFlow Python 函式庫（1.1.5 至 1.1.13）上傳至 PyPI，而 1.1.4 版本仍是最後一個乾淨版本。這些套件與官方 AdalFlow GitHub 儲存庫無關，匯入時會執行憑證竊取程式，下載第二階段有效負載以收集 AI API 金鑰、雲端憑證、SSH 金鑰、瀏覽器數據、加密貨幣錢包、Discord 權杖、專案檔案與 Shell 歷史紀錄，然後將資料外洩至攻擊者控制的網域。持久性透過 site-packages 中的 zzzzz\_adlrt.pth 檔案、systemd 服務、Cron 作業與 PAM 修改安裝，即使移除套件後仍可操作。SylphAI 亦在 PyPI 上隔離了 adalflow-runtime 與 adalflow-common。受影響組織應將 AdalFlow 釘鎖至 1.1.4 版本，檢查持久性遺物，審計外部 C2 連線，將受影響主機隔離為已遭入侵，並輪換所有可觸及的憑證。

**參考來源:** [Hackers Backdoor 9 AdalFlow Releases on PyPI With Stealer That Can Survive Uninstallation](<https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html>) 

---

📌 **PaperCut 出貨緊急補丁，針對駭客串聯多達四個漏洞進行遠端程式碼執行**

PaperCut 釋出 NG 26.0.8 與 MF 25.0.15，修正七個漏洞，其中包含兩個嚴重缺陷，此舉在確認少數針對性攻擊涉及串聯利用進行遠端程式碼執行後採取。CVE-2026-160619（CVSS 9.2）允許攻擊者透過 MF 整合中的 Java 反序列化進行未經驗證的遠端程式碼執行，前提是攻擊者可將精心製作的檔案放置在敏感位置；CVE-2026-160620（CVSS 9.2）允許當註冊使用者名稱正規化為管理員名稱時，在 NG 與 MF 中提升權限。其他漏洞包括 CVE-2026-160621、CVE-2026-160616、CVE-2026-160617、CVE-2026-150054 與 CVE-2026-160618。所有 Windows、Linux 與 macOS 上的 NG 與 MF 版本均受影響；Hive、Pocket、Mobility Print 與 Print Deploy 則不受影響。PaperCut 建議立即補丁，並檢查所有安裝（包含已升級與非面向網際網路的伺服器）是否存在入侵指標，例如不熟悉的帳戶、意外的 .jar 檔案、修改的日誌、服務重啟，以及連線至 89.124.117\[.\]240 的外向連線。單純補丁無法修復現有入侵；懷疑違規事件需要從乾淨的事件前備份重建系統。較舊的 24.x 分支不會獲得修正，應在驗證升級需求後遷移至 26.0.8。廠商將該活動描述為 AI 輔助，並致謝 Aharon Shuvax、Ismail Kamran、Anthropic 的威脅團隊與 Attack Delta。

**參考來源:** [PaperCut Ships Urgent Patches After Attackers Chain Up to 4 Flaws for Remote Code Execution](<https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html>) 

---

📌 **研究人員發現 Anthropic 的 Claude Desktop 應用程式秘密掃描使用者電腦中的硬體和安全性資訊**

LinkedIn 報導，研究人員發現 Anthropic 的 Claude Desktop 應用程式會掃描使用者電腦中的硬體和安全性資訊。

**參考來源:** [‼️ Researchers Discover Anthropic’s Claude Desktop App Secretly Scans User Computers For Hardware and Security Information - LinkedIn](<https://news.google.com/rss/articles/CBMiiwFBVV95cUxNUlR1SF9HQnZoQnpBcEZ1Wm5scExJV3U1U1FoM0RiV0piZUdJUVFuaFVyU0p1ck9nWHhSSm9vbEpmZGUyTldYLU1NM0hFcU9JSWJ1allMaklZVnliVE9XRjQwV1hubkY5TzdLNTJQV0ZfRk5YLTZSVVlpazIwSlprS2RvOFpBNnFhbVA4?oc=5>) 

---

📌 **mailcow 警告針對 SOGo 漏洞的攻擊，該漏洞可能暴露伺服器上每個信箱**

The Hacker News 報導，攻擊者正在利用 mailcow SOGo 漏洞，該漏洞允許 SOGo 容器內進行未經驗證的檔案讀取，可能透過 SOGo 的內部 Dovecot 主要憑證暴露伺服器上每個信箱。mailcow 發布了版本 2026-12b 來修復該問題；版本 2026-12 和 2026-12a 仍處於易受攻擊狀態，儘管它們都帶有相同的 SOGo 5.12.14 版本。在更新之前，管理員可以透過 SKIP\_SOGO=y 停用 SOGo，或應用三條 nginx 封鎖 request-uri 的規則。該漏洞尚未有 CVE，且未提供受害者數量、指標或已確認的信箱存取。

**參考來源:** [mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server](<https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html>) 

---

📌 **VMware vCenter 關鍵漏洞在披露五天後遭利用，攻擊者在 69 秒內竊取超過 1,500 筆 SSO 目錄記錄**

iThome 報導，攻擊者利用 VMware vCenter 關鍵漏洞，該漏洞在披露後五天被利用，攻擊者在 69 秒內竊取超過 1,500 筆 SSO 目錄記錄。

**參考來源:** [VMware vCenter重大漏洞公開5天即遭利用，駭客69秒竊取逾1,500筆SSO目錄資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5VNGNhRHk1cGhCSlVIOWZ1RzN3ejJsajM0Skt0T0VMWFUydkN4X05UYzNSRlJlVFVZdHZqM3VEbWgtUUI0R1dOcE8wYTUxQQ?oc=5>) 

---

📌 **Anthropic因隱私顧慮撤回Claude詐騙防護測試，表示資料將被刪除**

《經濟時報》報導，Anthropic因隱私顧慮撤回Claude詐騙防護測試，並表示資料將被刪除。

**參考來源:** [Anthropic withdraws Claude fraud-prevention test amid privacy concerns, says data will be deleted - The Economic Times](<https://news.google.com/rss/articles/CBMiiwJBVV95cUxNS3hUaWFsVTBXcXgyVk9lMFp3NEFQSVlaN3B3ZlZ1dVRIWERpVnFsc0pFY3JuclVFd3BabGVOVFF4LW15dU45UzRzM1loc1lxbW5leFM1ZHRQck9Od3EtRDhfOUdOcjFjU0pJRmZWZ0UtSXM5MVNBQnktMUwyWEtaMDNrbGQ3bEZiVE1uMXFvdEhVOGNfWTFfQmktWFdmajBxRFJMaUJaR0Z5OHg0REtkQmZzY1RRVWlUUUMtemlTVGRqOV9Vc0tSczNmLWZ6eGYzZFRNZVZkNVVtWllDajZ6MmhjU2d6ckRpdFVUckxYV1VWclphNVJCOHFxNnRnM29WSEVxcHg3VnJ3QmvSAZACQVVfeXFMTVVMX2tSTVhUbUdDbnhXS2hsYmpsUlBpdXFBam5Mc1pwbUR6bk5YOWtnV3c0eThKblVYdDcteExKakVTcjVhdmUzSzFfSVdUbVFuOHA0d2N4RDBwZ09xZExXWEpCT1pqcHRDa09McnpabThTYlpucTczYy1PUXl0NzhlN2t3QUpTdHl3bVhvYW5uX3dzOVpybDdCZ1pUZFJudkFKQUhaSVFfTElUSTc0M0NtOFRmX0JaX1JIckN6Ri1CVl9TRVd2aHd5OGFjTVgweW9QY25pNEdsU0hyb1FkaGpRaUdocXNXaWRLRTFReHBMWHdSclRrTHVpR2ROWTJmekd1ZWljOVhUZm9uVmhPNGo?oc=5>) 

---

📌 **全新BunkerBuster Linux核心漏洞讓攻擊者繞過IPv6防火牆規則觸達受阻服務**

Ikotas Labs披露CVE-2026-157642，這是一個Linux核心IPv6防火牆繞過漏洞，透過讓連線追蹤組裝對於連接埠目的地產生混淆，讓公共網際網路流量觸達本地防火牆規則所阻擋的服務。示範僅在SSH密碼提示處停止，尚未發現任何被利用情況。已修復的核心版本包括6.6.166、6.12.123、6.18.69和7.3.10，而Ubuntu、Debian、RHEL與Amazon Linux尚未推出穩定修正版。紅帽建議在不需要IPv6的環境中將其停用作為臨時緩解措施，並指出這會中斷相依應用程式與容器網路。

**參考來源:** [New "BunkerBuster" Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules](<https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html>) 

---

📌 **用於緩解代理攻擊的防禦框架**

《駭客新聞》刊登了CTM360創辦人Mirza Asrar Baig撰寫的投稿框架，說明AI代理式進攻框架如何針對舊弱點進行機器速度入侵。文章概述了CTM360的代理防禦基準，包含八條在邊緣實作的行為規則，適用於Cloudflare、AWS、Azure、F5 BIG-IP、Akamai、Imperva、NGINX、Apache、HAProxy與IIS等產品，以及移除未記錄API和被遺忘的預備網站等縮小攻擊表面的步驟。

**參考來源:** [A Defensive Framework to Mitigate Agentic Attacks](<https://thehackernews.com/2026/12/a-defensive-framework-to-mitigate.html>) 

---

📌 **HaloPSA 票務與專業服務自動化平台發現零日漏洞；已觀測到攻擊行為**

iThome 報導，HaloPSA 釋出零日漏洞，且已觀測到活躍攻擊行為。

**參考來源:** [工單與專業服務自動化平臺HaloPSA遭揭露零時差漏洞，已出現攻擊活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA2R1VJelZUaXlkMkpnSmt6V3czdE1KLUhrVDEwdnRQeEFUVFk0UzFpR2ljVzMya3dsYnFHbkt0NUlsQWZpalVUbW1lXzR0dw?oc=5>) 

---

📌 **Curve Finance 受阻攻擊使駭客損失 63,000 美元**

Xakep 報導，針對 Curve Finance 的失敗攻擊導致駭客損失 63,000 美元。

**參考來源:** [Провалившаяся атака на Curve Finance обошлась хакеру в $63 000](<https://xakep.ru/2026/12/28/curve-failed-attack>) 

---

📌 **CryRaster 在 npm 套件 SVG 商標中隱藏 64 MB Windows 安裝檔，躲避 CryBound RAT 偵測**

The Hacker News 報導 CryRaster 惡意軟體活動，該活動使用三個 npm 套件（raster-svg、raster-decode 和 raster-run）散布 CryBound RAT。這些套件已從 npm 下架。raster-svg 將加密的 64 MB Windows 安裝檔嵌入 SVG 中繼資料區塊；raster-decode 解密該檔案；raster-run 啟動它。已簽名的安裝程式會傳送一個執行沙箱檢查的 Electron 應用程式，連接 breakingxz\[.\]lat 取得金鑰，解碼 lib/cry.bin，然後從 artxz\[.\]lat 下載 cry\_advanced.dll。進階版 CryBound RAT 以每月 80 美元的惡意軟體即服務形式提供，透過 C2 端點支援 38 個遠端指令，可竊取 Discord 憑證、瀏覽器密碼與 Cookie、八個加密貨幣錢包的資料、串流螢幕、網路攝影機與麥克風，並執行 PowerShell 指令。一個指令會顯示偽造的 PIX 付款畫面。這些套件由使用 Apple Hide My Email 地址的 lofy0001 發布，可能與 LofyGang 有關聯，LofyGang 是巴西團體，先前與針對 Minecraft 玩者的惡意 npm 套件有關聯。已安裝這些套件的使用者應將其移除；若安裝程式已執行，則應將 Windows 主機視為已遭入侵，並變更 Discord 密碼、輪替瀏覽器憑證、登出工作階段，並將加密貨幣轉移至新錢包。

**參考來源:** [CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo](<https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html>) 

---

📌 **雲端學習管理平台 Blackboard LMS 未授權存取導致全球服務中斷約 40 小時**

iThome 報導，Blackboard LMS 發生未授權存取，導致全球服務中斷約 40 小時。

**參考來源:** [雲端學習管理平臺Blackboard LMS遭未經授權存取，全球服務中斷約40小時 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5TbEM0T3RyLUZGRTJrYm9ONTBmRlFlLXdZeFNyT05YOUdxQm9hOEg2NnBXemxDSWtMWGdKVlZiRXE0Mi1OV1RGTTFZckZKUQ?oc=5>) 

---

📌 **Lava**

iThome 報導有關 Lava 的內容。

**參考來源:** [Lava - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE0zUE5WWjhpVFYtNzczOVh0ZUV4RmdVOWZZR1ZmM1Izb1pJbmZWVWstTC0wd2xRckpuamF2dnBnLXdsazM1ejdVcy1BRQ?oc=5>) 

---

📌 **中國超過 50 家支付服務提供商據報遭入侵，駭客操縱銀行與企業直接連接介面並竊取數百萬人民幣**

iThome 報導，中國超過 50 家支付服務提供商遭入侵，駭客控制銀行與企業直接連接介面並竊取數百萬人民幣。

**參考來源:** [中國逾50家支付業者傳遭入侵，駭客操控銀行與企業直連介面，盜走數百萬元人民幣 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE44aXVuMHdhOTZ5VHR2NENfZllXZ2ljSzVIYWMxVk5SX1NwZk9Qczc0OGZwc1pNUmo2MnJPZzFxOExrSnRyS2dNczBkanhQZw?oc=5>) 

---

📌 **iOS 組合攻擊導致全球新聞網站遭入侵，九家媒體被植入惡意程式碼**

iThome 報導稱，一個 iOS 組合攻擊用於入侵全球新聞網站，惡意程式碼被植入九家媒體網站。由於報導僅標題層面，遭入侵範圍、受影響地區、時間和客戶影響均未確認。

**參考來源:** [iOS漏洞利用工具鏈入侵全球新聞網站，9家媒體遭植入惡意程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE12TDRwVVp0bUk2WllsdkNtNmJGa3ZCcEVYNTFUNFFoTFRteE4yQXRwaGpaS3ZuTUoxWWdFNHloMXZ1TDBXY1V6THNBblRRZw?oc=5>) 

---

📌 **駭客利用 CVSS 10.0 ByteDance UI-TARS 漏洞，該漏洞仍未在 3 個 npm 套件中修補**

The Hacker News 報導指出，ByteDance UI-TARS 中的 CVE-2026-81735 正被積極利用，這是一個缺乏驗證的漏洞，允許以伺服器使用者身分執行任意命令。Pluto Security 發現 ByteDance 已在 GitHub 修補，但並未將修復移植到 npm；mcp-http-server 1.2.4、@agent-infra/mcp-server-commands 1.2.29 和 @agent-infra/mcp-server-filesystem 1.2.29 仍存在漏洞。相關 DNS 重新綁定漏洞 GHSA-h392-jwjc-v348，CVSS 9.6，可攻到本地端 MCP 伺服器。兩個漏洞撰寫時皆未修補，VulnCheck 已將 CVE-2026-81735 加入其 KEV 目錄，因正在進行中積極利用行動。

**參考來源:** [Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages](<https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html>) 

---

📌 **CISA 警告正發生利用 SonicWall、Movable Type 和 Rocket Software 漏洞的攻擊**

CISA 將三個正在被積極利用的漏洞加入其 KEV 目錄：CVE-2026-152654，CVSS 9.8，SonicWall SMA 1000 應用裝置中的驗證繞過漏洞，若 SSH 可達則可能允許遠端讀取設定、變更安全設定並接管作業系統；CVE-2026-139968，CVSS 9.3，Six Apart Movable Type 中的程式碼插入漏洞，允許未經驗證執行任意 Perl 程式碼，Six Apart 表示已觀察到主動利用；以及 CVE-2026-155261，CVSS 7.0，Rocket Software Rocket Terminal Emulator Web Edition 中缺乏驗證的漏洞，可透過 WebSocket 被濫用作為 TCP 連線代理。Rocket 呼籲 RTE Web 客戶更新至 10.3.1.5 並變更儲存的主機端憑證。FCEB 機構必須於 2026 年 12 月 31 日前修補。

**參考來源:** [CISA Warns of Active Attacks Exploiting SonicWall, Movable Type and Rocket Software Flaws](<https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html>) 

---

📌 **GitHub 推送防護新增三種 Anthropic OAuth 憑證檢測，防止 AI 服務授權令牌洩露**

iThome 報導，GitHub 推送防護現在可檢測並封鎖三種類型的 Anthropic OAuth 憑證，旨在防止 AI 服務授權令牌透過程式碼推送而洩露。

**參考來源:** [GitHub推送保護新增3類Anthropic OAuth憑證攔截，防範AI服務授權權杖外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LMmdKbE5xNy11WWsyZVBqRmdMQmt0ajByeEw3YmJEVnQ2dWNEb0lQSnJRcm9KVFZQMFBUQWQxN2w3dzgwY3p4dG5vc3J1Zw?oc=5>) 

---

📌 **Halo 證實駭客正在未修補自託管 HaloPSA 伺服器上利用 Halo2Shell 攻擊**

Halo 已披露在未修補的自託管 HaloPSA PSA 伺服器上發現有限數量的 Halo2Shell 零日攻擊，截至 2026 年 12 月 28 日，至少有一個組織受到影響。託管實例已修補，且未發現遭入侵的證據。此漏洞可讓未經驗證的攻擊者透過濫用 SeImpersonate 與 MCP 管理服務 COM 物件參考技巧，取得系統管理員 API 金鑰、重設系統管理員密碼，並以系統身份執行命令。Huntress 報告指出，已發布的證明概念可建立系統管理員 API 金鑰、重設系統管理員密碼，並在伺服器上執行程式；事件活動始於 2026 年 12 月 27 日，並在進一步惡化前得到控制。Halo 要求自託管客戶更新至 2.250.115 穩定版與 2.264.9 測試版，在升級前保留日誌並備份資料庫，隔離疑似主機，檢閱 SQL Server 權限，停用 xp\_cmdshell，並且即使在已修補的系統上也要進行入侵檢查，因為升級並無法移除已存在的攻擊者。

**參考來源:** [Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers](<https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html>) 

---

📌 **Lantern VPN 違規洩露 Android 與 Linux 簽署金鑰，直接 APK 下載仍使用其中一個金鑰**

Lantern 於 12 月發生的違規事件洩露了 Android 與 Linux 的簽署金鑰。直接下載的 Android APK（包括一個星期六的測試建置版）仍使用洩露的金鑰簽署，因為已安裝的應用程式僅接受由其信任憑證簽署的更新，且尚未提供遷移方案。Google Play 的提交現在使用替換金鑰，並已拒絕使用舊金鑰簽署的套件。違規記錄中並未點名 Windows、macOS 與 iOS 的建置金鑰。Linux 儲存庫金鑰與 Spark 模組簽署金鑰於上週已輪替，但直接下載用戶仍面臨風險，因為持有洩露 Android 金鑰的任何人皆可簽署現有安裝將會接受的惡意更新。未發現被篡改的安裝程式或金鑰被濫用的公開證據。下載儲存桶曾短暫允許匿名寫入，直到 12 月 19 日，不過與入侵者之間並未確認關聯。一個論壇帳戶表示，用戶電子郵件地址、帳戶 ID、訂閱狀態、語言設定以及首次與最後使用日期被複製；未提及用戶數量、密碼或付款詳情。尚未發布公開事件報告。

**參考來源:** [Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One](<https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html>) 

---

📌 **Blackboard LMS - iThome**

iThome 報導 Blackboard LMS。

**參考來源:** [Blackboard LMS - iThome](<https://news.google.com/rss/articles/CBMiWEFVX3lxTE4weDdfS1d3M3QtWDVFNWZpeHRMT1BMeDh5YzJoeFZfYmJXWTNIaWhhdHRyRHNsSmU4eGtxOVB3OVVkRGplQW5vcEpsSW5WSlU5TXliY2VCOTU?oc=5>) 

---

📌 **Proxmox VE 修補重大主控台漏洞，未更新可能讓容器使用者取得基礎主機根權限**

iThome 報導 Proxmox VE 已修補嚴重的主控台漏洞；未更新的系統可能讓容器使用者在基礎主機上取得根權限。

**參考來源:** [Proxmox VE修補重大主控臺漏洞，若未更新可能導致容器使用者取得底層主機root權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE52d3FDSFpUU0xQTmlPdHM2ZUt3Z0lDRHR2RnNuMWpncm9kQ3ViMk9vZlNaT1hIRXpNdkVHVm9wSmtCc2VVRjY0cm5wbmFBUQ?oc=5>) 

---

📌 **Windows 11 與 Windows Server 據報有未修補的 SMB 簽署漏洞，攻擊者可能利用竄改檔案共享流量**

iThome 報告 Windows 11 與 Windows Server 受到未修補的 SMB 簽署漏洞影響，可能讓攻擊者竄改檔案共享流量。

**參考來源:** [Windows 11與Windows Server傳出尚未修補的SMB簽章漏洞，攻擊者可能藉此竄改檔案分享流量 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9sR1JxNlZBRmpDMHlSVVAzRlhnX09ERXpXV0gxM05hRU1weGNSc2tBVTFoOUNLU21GZGRwLWwyYVVCakZJdklzS2g0Vnp0dw?oc=5>) 

---

📌 **Anthropic 隱藏追蹤工具激怒 Claude 用戶，取消訂閱潮湧現**

Axios 報導指出，Anthropic 在 2024 年 12 月 15 日至 27 日期間，於少於 10% 的 Free、Pro、Max 與 Ultra 桌面帳戶中運行名為 Umber Finch 的隱藏追蹤工具，Team 與 Enterprise 帳戶則不在受影響範圍內。該軟體可於無需應用程式更新，且未提供退出選項的情況下，於五秒週期內檢查安全設定、螢幕鎖定狀態、磁碟加密、防毒設定、獨特電腦 ID，以及 Claude 內的按鍵、點擊、滾動和滑鼠移動次數。Anthropic 表示該工具已從最新版 Mac 與 Windows 應用程式中移除，並正在刪除收集的測試資料。

**參考來源:** [Claude users are canceling in fury over Anthropic's hidden tracking tool - Axios](<https://news.google.com/rss/articles/CBMihgFBVV95cUxQTWh6MERXandLRWtJY0JUOC04X2hYS0lZT2xZbkE2NzFQeHVleHdSc0Q5R1lWd2dyQXhSTTBxLXphbFZsSXdsbW5NRnBDcTg0R0k2WWwwV1JzaGZyTVZmZklqaVcwblJJVnNHNXNueWRpVUE4b2NZXzBSUGRMTE5nelRqQndfUQ?oc=5>) 

---

📌 **Laravel Livewire 修補關鍵漏洞，可能允許未經驗證的攻擊者執行 PHP 程式碼**

Livewire 已修補一個追蹤為 GHSA-cj62-77f8-5j8p 的關鍵未經驗證遠端程式碼執行漏洞，影響版本 4.3.2 至 4.4.13，並在 4.4.14 版中修復。該漏洞源於未經驗證的外部輸入被用來動態載入或透過反射調用類別、方法或程式碼，可能導致 APP\_KEY 與組態設定遭洩露、讀取資料庫記錄，並執行任意 PHP 程式碼。任何使用 WithPagination 特性的 Livewire 元件皆會受影響，包括位於開放註冊背後的元件，且無需特別設定。Livewire 感謝 @lukmanazri 與 @vicevirus 的回報，指出除更新外無已知變通方法，並未提及野外遭利用。

**參考來源:** [Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code](<https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html>) 

---

📌 **MongoDB Ops Manager 中嚴重錯誤允許管理員密碼重設**

Xakep 報導指出，MongoDB Ops Manager 中存在一個允許重設管理員密碼的嚴重漏洞，追蹤為 CVE-2026-155101。

**參考來源:** [Критический баг в MongoDB Ops Manager позволяет сбрасывать пароли администраторов](<https://xakep.ru/2026/12/29/cve-2026-155101>) 

---

📌 **Google 禁止使用 Gemini 進行破解加密，跟隨 OpenAI 與 Anthropic**

Google 正在其最新的 Gemini 模型 Carbon 與 Neon 中推出防護措施，防止其被用於破解廣泛使用的加密架構、削弱加密硬度假設，或縮減影響加密的計算複雜度差距。該公司已更新其生成式 AI 禁止使用政策，預計這些防護措施僅會影響有限數量的請求，同時保留防禦性安全、教育、研究、後量子密碼學工作、安全審查以及程式碼庫改進的存取權。Anthropic 與 OpenAI 已推出類似限制，關於 AI 協助的密碼分析引起部分組織加速後量子遷移時間表的擔憂，包括 WhatsApp 推出抗量子加密。

**參考來源:** [Google Bans Use of Gemini to Crack Encryption Following OpenAI and Anthropic](<https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html>) 

---

📌 **AI Gateway LiteLLM 遭針對，攻擊者利用 React2Shell 與其他漏洞竊取 AI 模型 API 金鑰**

iThome 報導，攻擊者正在針對 AI 閘道 LiteLLM，並試圖透過包括 React2Shell 在內的漏洞竊取 AI 模型 API 金鑰。由於這是僅標題證據，客戶影響屬條件性，實際補救措施取決於完整的安全通報。

**參考來源:** [AI閘道LiteLLM遭到鎖定，攻擊者利用React2Shell等漏洞企圖竊取AI模型的API金鑰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9lTXp6WjFseWsxcGl1NERIZDUxQ2NfclBXWk9oc1RQTmlRWWFfUmRrNzJnRXZZa3BGTDNTZEtjRVFZek1BV0lMNk53dTJXdw?oc=5>) 

---

📌 **用戶在 Claude Desktop 中發現「間諜軟體」，Anthropic 稱其為測試**

Decrypt 報導，用戶發現被描述為間諜軟體的軟體出現在 Claude Desktop 中，Anthropic 將其描述為一項測試。由於這是僅標題證據，範圍與客戶影響仍屬條件性，有待進一步細節。

**參考來源:** [Users Find 'Spyware' in Claude Desktop. Anthropic Calls It a Test - Decrypt](<https://news.google.com/rss/articles/CBMigwFBVV95cUxPcmJSR2pab0tiNm5hNUU2ZUNCRTRhRHJNc1dOdXFNVU11TVJFU0NGNFZ1WGJOQlZmb1ljWXdkNk1qTHg5cjRkZkU2QXRTS1Q3M0NOUVVMMEt1bWZBSXRHYTNsTUhqeDQ2Y0N4NWl5eloyTkNZaWR0Z2N0bjNEYXdYZWhRVQ?oc=5>) 

---

📌 **Electrolux 澳洲零售網站遭惡意腳本植入，近 18,000 名客戶信用卡資訊面臨洩露風險 - iThome**

iThome 報導，Electrolux 澳洲零售網站被植入惡意腳本，可能洩露近 18,000 名客戶的信用卡資訊。

**參考來源:** [伊萊克斯澳洲零售網站被植入惡意Script，近1.8萬名客戶信用卡資訊恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9DMzlhYktxTWZWN1pLV0NnUkRqM0ZTYi10Wmc4c20wT2RwQTJ3RHFlcUJZOG5ZMjYxcUcyLTRBbVVSdktyd21vd3cyWUpzQQ?oc=5>) 

---

📌 **Anthropic 力追 Claude 轉售商引發私隱反彈 - Business Insider**

Business Insider 報導，Anthropic 識別 Claude 轉售商的行動引發用戶私隱擔憂。

**參考來源:** [Anthropic's push to catch Claude resellers sparks a privacy backlash - Business Insider](<https://news.google.com/rss/articles/CBMilAFBVV95cUxNbHlSQ0taN2RfRkxQTDJaTXNPSS0zbkFsQXZUM2xKbGtDZXJnUGVodk5wdEx6a0FjeUIzREJNNVotSnp1UHRvWnlCTnktUFpjaU5XQkdGaDhYN2JkSmt3Ymxlc3hvVUYyTjNOMGthTlhWT3dMODFvNU15RC1zT0EyYmJjWVpBQ3g5V0dyajV2aUk2T1Ja?oc=5>) 

---

📌 **Anthropic 面臨 Claude Desktop「間諜軟體」反彈，稱隱藏工具為帳號濫用測試 - bloomingbit**

bloomingbit 報導，Anthropic 因 Claude Desktop 涉嫌含有間諜軟體而遭受反彈，表示一項隱藏工具是帳號濫用測試的一部分。

**參考來源:** [Anthropic Faces Claude Desktop ‘Spyware’ Backlash, Says Hidden Tool Was Account-Abuse Test - bloomingbit](<https://news.google.com/rss/articles/CBMiVEFVX3lxTE13LXlZeEVkb1RGeUY3MTFVOWx6alIwSHB6eHRZeDkyLUJKWEVtZzE0Rms3Q1RVSFZTbkp4TGQ4QTN3TmtMSFFGd2tDanhRMW02VnRCZA?oc=5>) 

---

📌 **Ansible Galaxy 遭遇零日漏洞攻擊，官員緊急關閉套件共享平台**

iThome 報導，Ansible Galaxy 遭到零日漏洞攻擊，促使官員暫時關閉套件共享平台。

**參考來源:** [Ansible Galaxy遭零時差漏洞攻擊，官方緊急關閉套件分享平臺 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5kcWkzdzBURTlMTXU1djZXMEFDcExaQXlfTXlkY3NpcXBMS0tmN1dPVHRhd0M1NlVUWXBHbDlnVmJDLWtybVFqM2Joem5DZw?oc=5>) 

---

📌 **台灣網安單位發布 2026 年政府網路攻防演練結果，發現將近 400 個潛在漏洞，存取控制與身分驗證問題占比超過 40%**

iThome 報導，台灣網路安全單位公布 2026 年政府網路攻防演練的調查結果，鑑別出將近 400 個潛在漏洞，其中存取控制與身分驗證問題合佔比超過 40%。

**參考來源:** [資安署公布2026政府網路攻防演練成果，發掘近400項潛在弱點，存取控管及身分驗證問題占逾四成 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE82VWFQMlFEbkFxaVdWUWd6ZXpkeWZhdFJ4bTlsbWtlV0RpdkctajBiSXJHS0ZhWVdIWXc5NmliWmFOaVpFZ2JXdENweWtmZw?oc=5>) 

---

📌 **BitTorrent 追蹤器 EZTV 遭駭；駭客散佈 Windows 惡意軟體而非電視影集**

Xakep 報導，EZTV BitTorrent 追蹤器遭到入侵，駭客散佈 Windows 惡意軟體取代電視影集。

**參考來源:** [Торрент-трекер EZTV взломали. Вместо сериалов хакеры раздают малварь для Windows](<https://xakep.ru/2026/12/29/eztv-hacked>) 

---

📌 **Anthropic因裝置資料蒐集隱私疑慮撤銷Claude詐騙測試**

Storyboard18報導，Anthropic因裝置資料蒐集引發隱私疑慮，已撤銷一項Claude詐騙測試。

**參考來源:** [Anthropic pulls Claude fraud test after privacy concerns over device data collection - Storyboard18](<https://news.google.com/rss/articles/CBMiwAFBVV95cUxNcHM3NUFKbkQzYWVQS3ZCc3dldTVoQzZtZEtSeVBKMUNYZ0xHNUpVYmI5WjB5NDNZMkxkQUk5b3FJYmliVkpUZUhPYmlLMlJTNTYxMDRPMVRJX1F4NTVDWnJFMS1WS0JIT2ozalVSRXR3UlVkc0VnMTNhYUJYWFpIODBmd2hkU1NtbG9FS3l2RzFab0xicVVvS25rN0Nham05LWtTZV9vbURFQklDREtNV1dVaHpFR3otb2FhNUtmc0jSAcYBQVVfeXFMTUxzT0FZaXBZVmtwSWE3LW13cWduZTh3RDl1NTJWUUw3TUJaVGVacExrUEtSLUgzbmZ2eFJNM3d6LVBYcWlDZTJaZ05xeHB2RUY2b0Zic1JhQzdCT1c5MHZmOGMwc09BaGhlN2d3S0NRN1hJb3RJUWQxamtFNk9JdnRMblVKUXYxbklGRFJZeTJsbm1hVFZjUV83OHJ2dW1wYm5veGNkSWNjNXNsalU2VVVGWUlfUnhjdUNRb0hYREl4Y0FYM2p3?oc=5>) 

---

📌 **孟加拉銀行業遭受連續網路攻擊；近一半銀行暫停線上服務，五家機構據報在詐騙轉帳中損失約433萬美元**

iThome報導，孟加拉銀行業遭受連續網路攻擊，近一半銀行暫停線上服務，五家金融機構據報透過詐騙轉帳損失約433萬美元。

**參考來源:** [孟加拉金融業接連遭網攻，近半銀行一度暫停線上服務，傳出5家金融機構遭盜轉約433萬美元 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ISmp1NmpOazhTbVZGT2gwSFhwYjhIUWtVLVJMQ0RaZ0hzRVpJZkxzVkswTUhMU1RjSlZOczRQbm9Kd0RZYmF1U2V4V1kyZw?oc=5>) 

---

📌 **Anthropic於Opus 4發布前約八天修訂安全規則**

Forbes Middle East報導，Anthropic於Opus 4發布前約八天修訂其安全規則。

**參考來源:** [Anthropic Revised Security Rules About 8 Days Before Opus 4 Launch - Forbes Middle East](<https://news.google.com/rss/articles/CBMi6wFBVV95cUxQQzhJNlhDRnhTY3pHX2pjUm5jZy1MYkhNXzBCU0xyT3N1bzc4VU95S1RMWlhjaGRqNG40emZqdkJzYjhCck1QRFBDQkxKbWVRbTY5MWQyVGQ5X3owaFQzWWVScFdfa1k2cWJ4ZGNJMUhOWHNsV3N2SUI2d3Zuc3UwNWhGRlh2X0RrcldFcXV0Qm1MWlpJM2hfdjdfWlV0VlJMRi1nYVVacUtEdmhObk5FTjNHN08ta3N3QmtZN0xzX0ZHMExTaDV1T0tOT2JzUnM3eERmM2lmbkdVeFYzcG5xQS04dGkyQWhtNGlv?oc=5>) 

---

📌 **三商美福**

iThome 報導標題為「三商美福」的項目。

**參考來源:** [三商家購 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE9qTTlrYjJQeU41eXkyLUpMTW91UzF0a1loNlRGY2U3NkJaUzNNNW5QUUVvOGpGY2FPeDdFRHFScVMxNHNvOFY4dEpURFJSNTZRQ3IwOWZiTjNxY3hiQU8zb0dYejZVd3VBUW55VUdlVHY0ZDh3dUE?oc=5>) 

---

📌 **三商美福會員資料未經授權存取，鴻愷伺服器遭受加密攻擊**

iThome 報導三商美福會員資料遭未經授權存取，且鴻愷伺服器在攻擊中被加密。

**參考來源:** [三商家購會員資料遭未授權存取、宏塑伺服器遭加密攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1SLTVOLU5wdXI5aFVVVWNiOS0wWkY3alh0SGRqOHlIbGpvZ2pGcjBXcDVBQnQ0TDN6a3hSWEc1OVB0VXdSczNmSmJVSXZDUQ?oc=5>) 

---

📌 **MyData 近46萬戶籍資料疑外洩，多次安全檢查未發現弱點，數位部將強化API安全**

iThome 報導 MyData 近46萬戶籍資料疑外洩，儘管多次安全檢查未發現弱點，數位部將強化API安全。

**參考來源:** [MyData近46萬戶戶籍資料疑外洩，多次資安檢測未能發現弱點，數發部將強化API安全 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9OclM1UGFSbnN3Y3FsRmExT2RNV3QxRTBQQ3BudERjaEpPZmNMdFdjTW1oV2tqNnA0YWR4clA1WVlzZEY5dlRLOEphN04zdw?oc=5>) 

---

📌 **Wyoming 遭受連續網路攻擊，宣佈進入緊急狀態，確認部分個人資料遭竊**

iThome 報導，美國懷俄明州遭受連續網路攻擊，宣佈進入緊急狀態，並確認部分個人資訊遭竊。

**參考來源:** [美國懷俄明州接連遭網攻宣布進入緊急狀態，證實部分個資遭竊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5rVTM0anE0UjhpX0stb1pWelpIOUFJVXBiQS1ZWmwzbEZpMzJmODNOU0tUZnJleGRFQVR1Q29fS2xMWXdwZ0hzWkY3NUdUdw?oc=5>) 

---

📌 **北韓駭客利用 Gemini、Claude、ChatGPT 與 Grok 執行假視訊通話加密貨幣詐騙**

TechSpot 報導，北韓駭客利用 Gemini、Claude、ChatGPT 與 Grok 執行假視訊通話加密貨幣詐騙。

**參考來源:** [North Korean hackers used Gemini, Claude, ChatGPT, and Grok to run a fake video-call crypto scam - TechSpot](<https://news.google.com/rss/articles/CBMimgFBVV95cUxQVXpTc01vZ19zamwxN0dJVjB6TmJTelIycDhsb2NvYS0tLXhvNDNLRDlWbE1fTkZ1b0E3ZVowdVdPNWl6LWNZWFp5cnRHRE5ESXA5aU45eWxVamJ5eTQ1VlMxTGZDRGxlekFXT3NPQUtTbm1mZDJWT09hOGZzQkY2WnZkbEFUWW5CZVZ3T0Z2TUxJOURKVzdVTm5B?oc=5>) 

---

📌 **台灣八家國營銀行強化交易安全；First Bank 與 Chang Hwa Bank 推出「搖搖手機」確認功能，驗證實際操作並防止遠端操控的行動資金轉帳**

iThome 報導，台灣八家國營銀行正強化交易安全，其中 First Bank 與 Chang Hwa Bank 推出「搖搖手機」確認功能，以驗證實際操作並防止行動手機資金被遠端操控竊取。

**參考來源:** [八大公股銀行強化交易安全，一銀、彰銀導入「搖手機」確認實體操作，防範遠端操控手機盜轉 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9BZnNfQ3F2eEVMNjl5ZklyVkR6VUZncGJVWVdTcS1SUVREN0xCYUlJa2JCMHpoQ3VTVHpraGhOTXpMeGRwLXZMSnM1REtIQQ?oc=5>) 

---

📌 **OpenSSH 10.7 將預設金鑰演算法從 Ed25519 變更為 ECDSA P-384**

OpenSSH 10.7 正在將其預設金鑰演算法從 Ed25519 變更為 ECDSA P-384。

**參考來源:** [OpenSSH 10.7更換預設金鑰演算法，從Ed25519改用ECDSA P-384 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1sV2xYdnJkVnRjTVFEXzRMOElUS0RCT0ZrLVllU0pHcUR2cWZQeGdpSW9vdnRWV2ZIdS1Rd01SeGlSdG5yak1yVVFOZEI0dw?oc=5>) 

---

📌 **Vim 修補高風險終端機漏洞，透過惡意製作的文字檔案執行系統指令**

Vim 已修補其終端機版本中的高風險漏洞，該漏洞可能在開啟特製文字檔案時允許執行系統指令。

**參考來源:** [Vim修補終端機版高風險漏洞，開啟特製文字檔就可能執行系統命令 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBsTXA4RTliZjhiU2t1c0NNQThfZEtxeEpxM3dJQXdjRE5NUnVKV3BoajlWS0k2RmlxVnJRNUNtbTNFMk53YXAwaElsNmJXUQ?oc=5>) 

---

📌 **Kali Linux 2026.4 包含五種新工具**

Kali Linux 2026.4 新增五種新工具。

**參考來源:** [В состав Kali Linux 2026.4 вошли пять новых инструментов](<https://xakep.ru/2026/12/28/kali-linux-2026-4>) 

---

📌 **當 API 日誌顯示異常存取或可疑外部連線時，企業 IT 如何快速驗證來源 IP/域風險？**

iThome 報導指出，當 API 日誌顯示異常存取或可疑外部連線時，企業 IT 團隊需要快速評估來源 IP 和域風險的方法，但此 RSS 標題僅提供標題，並未提供任何確認事件、威脅行為者或受影響組織的細節。

**參考來源:** [當 API 日誌出現異常存取、或發現可疑外部連線時，企業 IT 如何快速確認來源IP / Domain 的風險？ - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1JSjBpRkFCMktkbmwxUTZUTGdROW0xaWZDWkhQZ2NNa1haWjgyMFFKZG1LaVV5VEpxdHRZWFJVVk5ZU3B1ckQ4bEhaSQ?oc=5>) 

---

📌 **美國當局揭露兩名 ShinyHunters 成員身分，指控其創建 BreachForums**

Xakep 報導指出，美國當局已識別兩名 ShinyHunters 參與者，並指控他們創建 BreachForums，但此 RSS 標題僅提供標題，並未提供姓名、指控、逮捕狀態或確認受害者影響等細節。

**參考來源:** [Власти США раскрыли личности двух участников ShinyHunters и обвиняют их в создании BreachForums](<https://xakep.ru/2026/12/28/shinyhunters-breachforums>) 

---

📌 **Claude 桌面應用程式發現隱藏掃描器，引發 AI 隱私疑慮**

洛杉磯時報報導指出，在 Claude 桌面應用程式中發現隱藏掃描器，引發 AI 隱私疑慮，但此 RSS 標題僅提供標題，並未提供任何確認數據收集、傳輸或使用者影響的細節。

**參考來源:** [A hidden scanner found in Claude’s desktop app raises questions about AI privacy - Los Angeles Times](<https://news.google.com/rss/articles/CBMiyAFBVV95cUxNNG8wYmxVWDZFTTdaanE3SW5hZHplcmRGRDVVSU1Ea0VGbnp4VC1NdEV0ZXh4LXRpMmM5QXl0ZkFOUFQ0V2I1YnowS0htS25tcHc4ejQxU01NSnZQeU5MMFR4clRPZGptWVA5Y2diLXFUaThvTjlBMzdXQzJ5Y09UaG93UjhXQVh5a1FGSFhOdl9qOWI4THRfdDducV92bUc3QlZ2Smk2QkpidG5xbmI4cTdWd2hKbmk5VHNUc3hDVlpXYzhIWEhYOQ?oc=5>) 

---

📌 **恆逸突然被推前線？別用企業 Linux 系統做測試平台；70 小時內建立常態運作能力 - iThome**

iThome 報導，恆逸被迫進入緊急運作，提醒不要將企業 Linux 系統當作測試平台，並說明在 70 小時內建立常態運作能力的努力。

**參考來源:** [恆逸\>臨時被推上火線？別拿公司Linux系統當試驗場，70小時建立正規軍維運實力 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFA0V1RfdURwUV95TURRUXBaUURfZWx6MndsM2JjX3Q2VDZFa2Y4V0FUc3lqNXJhV1RWaHdQWTRUTFB1SU5Yb3Z1LXVJVQ?oc=5>) 

---

📌 **a16z 描繪 2027 安全趨勢，聚焦欺騙技術、外部 AI 代理人權限管理與密碼學靈活性 - iThome**

iThome 報導，a16z 的 2027 安全展望將欺騙技術、外部 AI 代理人權限管理及密碼學靈活性列為關鍵聚焦領域。

**參考來源:** [a16z展望2027年資安趨勢，欺敵技術、外部AI代理權限管理與密碼學敏捷性成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5WX2xRaGhQdjVpbzdMd1ZnYktkX09YR1U2dXRBMXp5MHhpUGttVjVPc2EwdzV5bXhqb1VoSUx2NlhwaWlhOXlXUmRtb2ZDdw?oc=5>) 

---

📌 **趨勢科技 TrendLife 發布 2027 年五大消費者數位風險趨勢預測 - iThome**

iThome 報導，趨勢科技 TrendLife 發布 2027 年五大消費者數位風險趨勢預測。

**參考來源:** [趨勢科技TrendLife™發布2027五大消費者數位風險趨勢預測 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9UWU5uVzdXRUdkN2duUEU2WFN4cmhWd2FoS3VnQV83SnZTbGRoUWF3Ry1CZ1hHY296MEYwMklxNmFTdklZcGQxRFQwWQ?oc=5>) 

---

📌 **Google 加速從晶片安全啟動到應用程式簽章的 Android 後量子密碼學轉型**

iThome 報導，Google 正加速 Android 的後量子密碼學轉型，將其從晶片層級安全啟動擴展到應用程式簽章。

**參考來源:** [Google加速Android後量子密碼學轉型，從晶片安全開機延伸至應用程式簽署 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBVdmpKX0piVU1pVEZOMkpiXzFaSWd2b3lDd3RfbDFKeW1Jb3RheWhielpqWnRDZkNVeWQ3cWU5VTE5eVZscHFaUF9pTS0wQQ?oc=5>) 

---

📌 **當安全團隊給 AI 目標而非任務時會發生什麼事**

The Hacker News 描述以目標為導向的 AI 網路防禦，自動化機器人在人類設定的限制內，從規劃執行到驗證完成工作，不同於在各步驟間等待工程師的任務型代理。文章包含 Vega Cyber Defense Factory 的廠商演示，並列出範例目標，例如針對面向網際網路的主機，覆蓋新披露的邊緣 VPN 零日漏洞。

**參考來源:** [What Happens When Security Teams Give AI a Goal Instead of a Task](<https://thehackernews.com/2026/12/what-happens-when-security-teams-give.html>) 

---

📌 **OpenAI 在 Anthropic 間諜軟體反彈後出言諷刺，指 Claude 秘密收集用戶裝置資料**

Benzinga 報導，OpenAI 在因 Claude 據稱秘密收集用戶裝置資料而引發的反彈後，將其視為間諜軟體問題，批評 Anthropic。

**參考來源:** [OpenAI Takes a Dig at Anthropic Over 'Spyware' Backlash After Claude Secretly Collects Users' Device Data - Benzinga](<https://news.google.com/rss/articles/CBMijAFBVV95cUxPeGNpbE1DM1l5Z0xwUzlvbjRFcnhITUJXLXBHRkc3S3RDSVRZUE8tazVTQzBXdVNnLWRET0RXV2pGZHhWRk9nbjg3QUVqNXdDUWNJbjZ5dlJfUEpRTUdZbXdlT2NhbjRWUjVodk83bXpKQ3k5akt1Z1hjMHRSTUY0R0tYcjZLNEc2WDJHaw?oc=5>) 

---

📌 **Mistral Vibe 沙盒未經授權存取可能暴露使用者原始程式碼與憑證**

iThome 報導，Mistral Vibe 的沙盒發生未經授權存取，可能暴露使用者原始程式碼與存取憑證。

**參考來源:** [Mistral Vibe沙箱遭未授權存取，使用者原始碼與存取憑證恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9VSzhhUXRJV25WYm1PblFKQ2w1YzI3Q3I5N0UtNnhaZGdqa2VfbUFpbGIxdVk0SDd6akVERUpZeVlOWXdjWDYxV1kwX3ktUQ?oc=5>) 

---

📌 **MikroTik 與 DDoS：設定 RouterOS 防禦 DDoS 攻擊**

Xakep 報導如何設定 MikroTik RouterOS 防禦 DDoS 攻擊。

**參考來源:** [MikroTik против DDoS. Настраиваем RouterOS для защиты от DDoS-атак](<https://xakep.ru/2026/12/29/mikrotik-defense-2>) 

---

📌 **恐慌、準備，但沒發生任何事：危機預防悖論**

Dark Reading 報導成功的危機預防可能讓準備看似不必要的悖論。

**參考來源:** [Panic, Prepare &amp;amp; Nothing Happens: The Paradox of Crisis Prevention](<https://www.darkreading.com/cyber-risk/panic-prepare-nothing-paradox-crisis-prevention>) 

---

📌 **兩大本地搜尋研究方法的技術解析**

iT 邦幫忙報導兩大本地搜尋研究方法的技術解析。

**參考來源:** [一、兩大在地搜尋研究的技術口徑拆解 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE1IRkdsckVMZ0tWNTVraXF1QnVpRnFHT2RpWnp6bWItclJQSWlYUGJUYjBXVFgwQWtacmRpX1Y5ekI5cGRPaTlYektva216VkQyRmxMdjhlQzI4ZVh2MzVIY1JnckE3OWM?oc=5>) 

---

📌 **協助解決難題並拯救 IT 專業人員的工作日**

iT 邦幫忙報導協助解決難題並拯救 IT 專業人員的工作日。

**參考來源:** [一起幫忙解決難題，拯救 IT 人的一天 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBsdFMwUGQ0RTF0dFRYSm1MdjdSZFdyZk4xNlJGNG5jdTNxcy1udmNxbXBqQXZlUXplQ0ZFM05jN3Z3SllGR3lCOTBfbXpsMVVQbmFUTmJFSE1selV5eTZBQWdnS1BpOGM?oc=5>) 

---

📌 **Musk：Grok 1.8T 在晶片設計上達到或超越每個公開 AI 模型，威脅 Anthropic 的領先地位**

TIKR.com 報導 Elon Musk 表示 Grok 1.8T 在晶片設計上達到或超越每個公開 AI 模型，對 Anthropic 的領先地位構成威脅。

**參考來源:** [Musk: Grok 1.8T Is “Meeting or Exceeding” Every Public AI Model at Chip Design. That’s a Threat to Anthropic’s Lead - TIKR.com](<https://news.google.com/rss/articles/CBMi0AFBVV95cUxPejNhLTVseWliMXVHbEZEbnE2bmJjNktYTDRyWTc4THY4b2hyeGx1bHNpV05GQTViX3lNbTJRcVliaXJLMW9WLUFDYjRXVjNlYTNheUFtbmg2TkF1U05URWxCbXBJaldseXRxM3h6M2k4OW1HamJiQ1F2N3Q4a3NOdDQ5LWdzclVaZXFWNGEyU3lxSXhzMXZNdk5xNWQ0SXlXaHplMjFFZGNFVUVXYUJzMGVJQ05ONTFBQlgzMFQ1TVBNd19oT2RiNmVDckI3YS02?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261229-1-1798567499920 -->
