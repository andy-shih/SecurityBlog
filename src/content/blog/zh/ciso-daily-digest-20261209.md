---
title: "CISO 每日摘要：嚴重 vBulletin 漏洞允許任意命令執行 (20261209)"
description: "嚴重 vBulletin 漏洞可能允許任意命令執行，Microsoft 發布超過 1,300 個週二補丁修復，包括兩個主動利用零日漏洞，且 JPCERT/CC 警告針對 JetBrains TeamCity 內部部署版本身分驗證繞過 CVE-2026-136858 觀察到利用嘗試。"
pubDate: 2026-12-09
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 嚴重 vBulletin 漏洞允許任意命令執行

Xakep 報告 vBulletin 存在可啟用任意命令執行的嚴重漏洞。該報告將漏洞識別為嚴重，但在可用的標題證據中未提供進一步技術細節。

執行 vBulletin 的組織應將該漏洞視為潛在可利用，直至廠商確認並發布補丁為止。

管理員應監控 vBulletin 通告，並在發布後立即套用更新。

### 📌對 CISO 的影響

- **優先處理 TeamCity 修補 —** 立即更新 JetBrains TeamCity 內部部署版本，因為 JPCERT/CC 報告針對 CVE-2026-136858 觀察到利用嘗試。
- **加速 12 月週二補丁部署 —** 測試並部署 Microsoft 的 1,300 多個修復程式，優先處理兩個主動利用零日漏洞和關鍵 NemesIIS .Net 缺陷。
- **監控 vBulletin 通告 —** 追蹤 vBulletin 廠商關於所報告任意命令執行漏洞的指導，並在可用時套用修補程式。

**參考來源:** [Критическая уязвимость в vBulletin позволяет выполнять произвольные команды](<https://xakep.ru/2026/12/08/vbulletin-bug>)

---

## 本週活躍威脅

📌 **Microsoft 結束 2026 年，提供 1,300 多個週二補丁修復**

Dark Reading 報告 Microsoft 在 2026 年 12 月發布超過 1,300 個安全更新，這是第二大的週二補丁，包括兩個主動利用零日漏洞和一個關鍵 .Net 缺陷的修補程式，該缺陷被稱為 NemesIIS。

**參考來源:** [Microsoft Closes 2026 With 1,300+ Patch Tuesday Fixes](<https://www.darkreading.com/vulnerabilities-threats/microsoft-2026-1300-patch-tuesday-fixes>) 

---

📌 **每週報告：JetBrains TeamCity 內部部署版本的身分驗證繞過漏洞**

JPCERT/CC 週報 2026-12-09 指出 JetBrains TeamCity 內部部署版本存在身分驗證繞過漏洞，編號為 CVE-2026-136858，且 JPCERT/CC 確認觀察到利用嘗試；更新至修補版本可解決此問題。

**參考來源:** [Weekly Report: JetBrains TeamCity（オンプレミス版）に認証回避の脆弱性](<https://www.jpcert.or.jp/wr/2026/wr261209.html>) 

---

📌 **JPCERT/CC發布2026年12月微軟安全更新通告**

JPCERT/CC於2026年12月9日發布JPCERT-AT-2026-0037，警告微軟發布了可修正遭利用進行遠端程式碼執行或權限提升之漏洞的安全更新。通告凸顯了CVE-2026-139934（Azure API管理權限提升漏洞）以及CVE-2026-145693（微軟Exchange Server權偽漏洞，該漏洞修正程式預計未來發行）；JPCERT/CC敦促組織透過Windows Update或Microsoft Update Catalog套用微軟更新，並檢討尚未修正之Exchange問題的緩解措施。

**參考來源:** [注意喚起: 2026年12月マイクロソフトセキュリティ更新プログラムに関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260037.html>) 

---

📌 **微軟修補創紀錄的1,329個安全缺陷，駭客正積極利用其中兩個**

微軟2026年12月修補星期二修補了Windows、Office、SQL Server、開發者工具、SharePoint以及197個非微軟元件中的創紀錄1,329個安全缺陷，總計1,526個修補，包括560個權限提升、390個遠端程式碼執行及220個資訊洩露漏洞。兩個公開已知且正遭積極利用的漏洞——CVE-2026-139934（CVSS 9.8，Azure API管理）與CVE-2026-145693（CVSS 9.3，Exchange Server）——已被加入CISA已知被利用漏洞目錄，聯邦緩解截止日期分別為12月7日及12月10日。其他著名缺陷包括CVE-2026-135312（Windows Narrator鎖定畫面權限繞過）、CVE-2026-20961（Microsoft Entra Connect Sync同步劫持，可完全接管雲端租戶）、CVE-2026-142748（NemesIIS未經驗證的IIS遠端程式碼執行）以及CVE-2026-145705（IIS2Bleed HTTP.sys資訊洩露）。Tenable報告稱，2026年微軟漏洞修補數量近6,500個，較2025年增加474%。

**參考來源:** [Microsoft Patches Record 1,329 Security Flaws as Hackers Actively Exploit Two of Them](<https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html>) 

---

📌 **嚴重ASP.NET NemesIIS漏洞揭露數小時內即出現利用嘗試**

CVE-2026-142748（別名NemesIIS，CVSS 9.8）是運行 .NET Framework 之IIS上的傳統ASP.NET中未經驗證的遠端程式碼執行漏洞，微軟於2026年12月進行了修補；.NET 5+及 .NET Core不受影響。Previdian於揭露後數小時內觀察到16個攻擊者IP對其感測器進行了126次利用嘗試，嘗試透過HTTP回應中的標記驗證程式碼執行；未確認有成功利用情形。watchTowr與Defused Cyber也報告了野外利用嘗試，包括針對SharePoint及Exchange蜜罐，部分重用公開的概念驗證程式碼，另部分使用替代路徑遍歷形式。VulnCheck數據顯示，至少有2,200,000台面向網際網路的IIS、ASP.NET、Exchange或SharePoint主機可能面臨風險，組織被敦促盡快修補面向網際網路的IIS伺服器、重新啟動它們，並在無法立即修補時套用緩解措施。

**參考來源:** [Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure](<https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html>) 

---

📌 **駭客毒害 WordPress 外掛程式通知摘要，植入隱藏管理員帳戶**

研究人員發現了一項針對 ExtendThemes 生態系統的軟體供應鏈攻擊，攻擊者毒化了八款 WordPress 外掛程式所使用的遠端通知摘要，以執行惡意 JavaScript。威脅行為者並未直接修改 WordPress.org 上的外掛程式原始碼，而是入侵了供應商控制、負責將促銷通知傳送至 WordPress 儀表板的 REST API 端點。當已登入的使用者檢視這些通知時，注入的腳本可能濫用管理員權限，建立非法管理員帳戶、安裝未經授權的外掛程式，並將憑證外洩至命令與控制伺服器。受影響的外掛程式包括 Kubio AI Page Builder、Colibri Page Builder、Mesmerize Companion、One Page Express Companion、Materialis Companion、SiteLeads、iConvert Email Marketer 以及 iConvert Promoter。WordPress 外掛程式團隊已暫時停用其中六款外掛程式的下載，以待審查，並針對部分外掛程式（例如 Kubio 2.9.5.1 版）已發布修補程式。

**參考來源:** [Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts](<https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html>) 

---

📌 **IIS2Bleed：研究人員將評分 7.5 的 Windows 漏洞轉化為 IIS 伺服器上的未經身分驗證遠端程式碼執行**

Windows HTTP.sys 驅動程式中的一個漏洞（編號 CVE-2026-145705）可被利用來洩漏伺服器記憶體，並在 IIS 伺服器上達成未經身分驗證的遠端程式碼執行（RCE）。研究人員在實驗室環境中展示，透過利用驅動程式處理多個 HTTP/2 或 HTTP/3 範圍要求的方式，攻擊者可導致驅動程式讀取檔案尾端之後的記憶體。此記憶體洩漏可能揭露 ASP.NET 加密機密金鑰、web.config 檔案以及資料庫密碼等敏感資料。研究人員利用這些洩漏的密鑰，成功以應用程式集區帳戶達成 RCE。雖然 Microsoft 將該漏洞評為 7.5 分（資訊洩露），但研究人員建議在預設設定下將其視為嚴重的 RCE。該漏洞影響任何透過驅動程式使用 HTTP/2 或 HTTP/3 的 Windows 服務，最近的 Microsoft 安全更新中已發布補丁程式。

**參考來源:** [IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers](<https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html>) 

---

📌 **研究人員串鏈四項 gVisor 漏洞，跳脫容器沙盒並取得主機根目錄權限**

Google gVisor 沙盒中的四項漏洞串鏈後，惡意容器映像檔可跳脫沙盒並在主機上以根目錄權限執行程式碼。這些漏洞由 Xint 的研究人員發現，位於 Sentry 應用程式核心，具體而言為 systrap 與 DirectFS 元件。透過利用這些漏洞，研究人員展示容器可在不需要特別設定的情況下，存取主機根磁碟的讀寫權限。此漏洞串鏈影響 gVisor 從 2026 年 10 月 22 日到 2026 年 11 月 11 日的版本。目前尚未有主動攻擊被報告，亦未指派公開 CVE，但研究人員建議管理非受信任容器的操作者更新至 release-20261130.0 或更新版本以降低風險。

**參考來源:** [Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root](<https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html>) 

---

📌 **Anthropic 禁止將 Claude 用於開發密碼攻擊**

Unite.AI 報導，Anthropic 已禁止將 Claude 用於開發密碼攻擊，根據可用標題。因為完整文章細節無法獲得，任何客戶影響或建議行動都須等待進一步報導後才能確定。

**參考來源:** [Anthropic Bans Claude Use for Developing Cryptographic Attacks - Unite.AI](<https://news.google.com/rss/articles/CBMijAFBVV95cUxPb3dlWEpoczdNVGpJQmd1YkdKOGNobE5rakZFNkdZMmlYeUoxcXU2Ny1rdm1nVXpuU0ZoRGxzRnBCMEQ1WklUdnViZ0d1VzZSU2laOHhZVXNFWnhKanFYNFJwZHE4VTE2V2xUdVVwQnRuV0c3ODR6RlpMSVh1YjlGMW9ZbDhNWmg3M292cQ?oc=5>) 

---

📌 **不安全、隨意編碼的 MCP 伺服器正危及 AI 生態系**

Dark Reading 報導 Pluto Security 稽核發現廣泛使用的 MCP 伺服器專案及 Microsoft、Google 與 AWS 等廠商特定實作中有超過 100 個漏洞，其中 39 個缺陷被指派 CVE。研究強調 DNS 重綁是最常見的漏洞，影響超過一半被分析的 MCP 伺服器，可能讓攻擊者存取基礎架構、操縱代理人，並進行間接提示注入攻擊。Pluto Security 建議企業在部署前仔細審核 MCP 軟體並實施治理與安全控制，而非直接從網路下載並部署 MCP 伺服器。

**參考來源:** [Insecure, Vibe-Coded MCP Servers Are Jeopardizing the AI Ecosystem](<https://www.darkreading.com/vulnerabilities-threats/insecure-vibe-coded-mcp-servers-jeopardizing-ai-ecosystem>) 

---

📌 **JPCERT/CC 關於 Adobe Acrobat 和 Reader 漏洞 (APSB26-204) 的警示**

JPCERT/CC 於 2026 年 12 月 9 日發布 JPCERT-AT-2026-0038，警告 Adobe Acrobat 與 Acrobat Reader 的漏洞可能允許任意程式碼執行，前提是使用者開啟惡意 PDF 內容。受影響產品包括 Windows 與 macOS 上的 Adobe Acrobat Continuous 與 Reader Continuous 26.003.22182 及更早版本，以及 Adobe Acrobat 2024 Classic 24.001.30429 及更早版本。JPCERT/CC 建議更新至 Acrobat Continuous 26.003.22210、Reader Continuous 26.003.22210，以及 Acrobat 2024 Classic 24.001.30529。

**參考來源:** [注意喚起: Adobe AcrobatおよびReaderの脆弱性（APSB26-204）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260038.html>) 

---

📌 **Fortra 遭受 AI 驅動攻擊，暫停 Cobalt Strike 下載並撤銷授權**

iThome 報導，Fortra 遭遇 AI 驅動的網路攻擊，並回應暫停 Cobalt Strike 下載服務與撤銷授權金鑰。

**參考來源:** [Fortra遭遇AI驅動的攻擊事件，緊急停用Cobalt Strike下載服務並撤銷授權金鑰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA4Tk4wcDR0YXhKaHhJSkV3RGpGV1VjcWJKczZISEpIX3Y1WGtkbFNoRUs0QU5GcWhrTFJmc1NKYU1XT0dnYUdWQjlNUmNMZw?oc=5>) 

---

📌 **Fortra 因網路攻擊撤銷所有 Cobalt Strike 授權金鑰**

Xakep 報導，Fortra 在網路攻擊後撤銷所有 Cobalt Strike 授權金鑰。

**參考來源:** [Компания Fortra отозвала все лицензионные ключи Cobalt Strike из-за кибератаки](<https://xakep.ru/2026/12/09/fortra-hacked>) 

---

📌 **Microsoft 發布 12 月例行更新，揭露 1,329 個漏洞，包括四個零日漏洞**

iThome 報導，Microsoft 發布 12 月例行更新，揭露 1,329 個漏洞，包括四個零日漏洞。

**參考來源:** [微軟發布12月例行更新，揭露1,329個漏洞，包括4個零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ELUo2M2hocFo0ZDVhdmhab3h2QmhmZ2NQYmtPVVNLQnRpZEstbS14NC1tMEFpMWpianQzb014QTBhRnBzOXhnemlRMUlWQQ?oc=5>) 

---

📌 **南韓、新加坡、香港在金融洩露事件後加快行動**

威脅行動者在數天內攻擊三個亞洲金融中心，促使監管機構呼籲銀行和消費者加強安全防護。

**參考來源:** [South Korea, Singapore, Hong Kong Scramble Following Financial Breaches](<https://www.darkreading.com/cyberattacks-data-breaches/south-korea-singapore-hong-kong-scramble-financial-breaches>) 

---

📌 **Dell 修補容器儲存模組的 14 個漏洞，包括兩個 CVSS 9.9 級重大缺陷**

Dell 已修補容器儲存模組中的 14 個漏洞，其中兩個被評為 CVSS 9.9 級重大漏洞。

**參考來源:** [Dell修補Container Storage Modules 14個漏洞，含兩個CVSS 9.9分重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9uVUNEcGR2SWMxOGdqQTllczJ4dlU5UWpsWjRkYXBVSmFfYzVlTGptVmdhTGNCTDFuNmFYQmhWdFlPYWs3eHVTZXlnNmdMdw?oc=5>) 

---

📌 **Anthropic 禁止使用 Claude AI 開發針對廣泛使用密碼學的新攻擊**

Anthropic 更新 Claude 使用政策，禁止使用其模型開發針對廣泛使用密碼學的新穎或改進的破解方法，包括攻擊現行演算法、後量子取代方案，或安全通訊協議設計。這些防護措施已在 Claude Opus 5.5、Fable 5.2 和 Mythos 5.2 上啟用，預計影響不到 0.006% 的 Opus 工作階段。該公司表示，仍會允許在應用程式中新增加密、發現實作缺陷，以及修復過時的密碼套件。

**參考來源:** [Anthropic Bans Use of Claude AI to Develop New Attacks on Widely Used Cryptography](<https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html>) 

---

📌 **Google 釋出 Chrome 159 修復 273 個漏洞**

Google 已發行 Chrome 159 版本，其中包含針對 273 個已識別漏洞的修復。

**參考來源:** [Google發布Chrome 159，修補273個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9qeS1uNDIxd1Ztcm40aEJCU1VMbGpRbGhjLWpramtJaXoxeEUzLVdwa0FZb1NxOVZ5MVJOX29rQjMwM3JrYnJCZkRqRTltdw?oc=5>) 

---

📌 **Ivanti、SAP 與 WatchGuard 修補關鍵漏洞，包括三個無需登入即可利用的 CVSS 10.0 漏洞**

Ivanti、SAP 和 WatchGuard 已釋出若干關鍵漏洞的補丁，其中包括三個 CVSS 評分為 10.0、無需驗證即可利用的漏洞。Ivanti IT Service Management (ITSM) 中的一個關鍵漏洞，編號 CVE-2026-126124，允許遠端攻擊者透過不可信數據反序列化執行程式碼；雲端託管執行個體已於 11 月補丁，而內部部署版本則需要 2026 年 11 月安全補丁。此外，Ivanti Virtual Traffic Manager 受到 CVE-2026-141275 的影響，該漏洞允許管理員驗證繞過，以及 CVE-2026-142393，該漏洞允許管理員執行作業系統命令。SAP 公開了 Commerce Cloud (CVE-2026-120171) 和 BTP Kyma 部署中的漏洞，這些漏洞允許在特定配置下未授權讀取或修改受保護數據。雖然 Ivanti 和 WatchGuard 表示這些特定漏洞沒有主動利用的證據，但攻擊者先前已利用 Ivanti 產品中類似的繞過攻擊。

**參考來源:** [Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login](<https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html>) 

---

📌 **Mirai 的 IoT/OT 威脅主導地位揭露持續的安全缺口**

Mirai 僵尸網路在 IoT 與 OT 環境中持續主導，凸顯這些領域的持續安全缺口。

**參考來源:** [Mirai's IoT/OT Threat Dominance Exposes Persistent Security Gaps](<https://www.darkreading.com/ics-ot-security/mirais-iot-ot-threat-dominance-security-gaps>) 

---

📌 **聯合國難民署懇求駭客不要釋放 140,000 人的健康數據**

聯合國難民署已要求駭客不要釋放 140,000 人的健康數據。

**參考來源:** [UN refugee agency pleads with hackers not to release health data of 140,000 people](<https://www.bitdefender.com/en-us/blog/hotforsecurity/un-refugee-hackers-release-health-data-140-000-people>) 

---

📌 **大規模 GitHub 資訊竊取者活動偽造合法性長達數月**

根據 Dark Reading 報導，Socket 發現了一場 Mops Stealer 活動，橫跨超過 350 個帳戶中的 3,500 多個 GitHub 儲存庫，使用偽造的遊戲模組、作弊器、破解軟體、AI 工具、模擬器和加密貨幣交易機器人作為誘餌。受害者會下載一個受密碼保護的壓縮檔，並執行一個從攻擊者 C2 伺服器擷取竊取程式的 EXE 程式 stub。Mops 可以奪取瀏覽器憑證、加密貨幣錢包、擴充功能數據、Steam、Epic Games 和 Rockstar Social Club 等遊戲帳戶，以及開發者和管理員帳戶，同時能規避分析並在虛擬機器中自我禁用。惡意帳戶於 6 月至 9 月間註冊，大多數儲存庫於 11 月 24 日至 25 日建立，且儲存庫之間的 fork 次數超過 3,400 次。GitHub 已對該活動中的帳戶做出回應，並移除許多惡意儲存庫。Socket 建議，星標 (stars)、forks 和最近的提交 (commits) 並非可靠的合法性信號。

**參考來源:** [Massive GitHub Infostealer Campaign Faked Legitimacy for Months](<https://www.darkreading.com/application-security/github-infostealer-campaign-faked-legitimacy-months>) 

---

📌 **Woolworths 安全事件擴大，暫停澳洲與紐西蘭的線上購物服務**

根據 iThome 報導，Woolworths 的安全事件已經擴大，澳洲與紐西蘭的線上購物服務已被暫停。

**參考來源:** [Woolworths資安事件擴大，暫停澳洲及紐西蘭線上購物服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE41VTBtWU5Nc2lPTXBKcVdkMWlYQk1QMEh0RU03VUE2M1FhSzRNN2M1UXZncmhlV2pvaTRNODFWcUY0RG1BN1lRNUFuTGNoUQ?oc=5>) 

---

📌 **發現加密弱點後，Anthropic 強化 Claude 安全防護**

Analytics India Magazine 報導，Anthropic 在發現一項加密弱點後，強化了 Claude 的安全防護。

**參考來源:** [After Identifying Cryptographic Weakness, Anthropic Tightens Guardrails Around Claude - Analytics India Magazine](<https://news.google.com/rss/articles/CBMirwFBVV95cUxNX0NIWG9wUE5YTnV1b28xRXFDTUYwaDRYSmhuMlI3a3NyOEV3VExtQl9Cb1pRUzJ6b3FCWE5IeVhNZnphdldwaDMwY3hOUGp3d0NjSlQwQmFqQnV4ZG90bXF2U0wzUjdBU0I0MVFUSTB6cHQ2eDROTGVzNUhBSDVSR0tTTm56MVViVUc3a2VULTlnTTdYVko0VjRFR3o4RW9ndl9NN0hqZGIyNXlSV3BZ?oc=5>) 

---

📌 **Mozilla 發布 Firefox 162，修復 114 個漏洞**

iThome 報導，Mozilla 已發布 Firefox 162，修復 114 個漏洞。

**參考來源:** [Mozilla發布Firefox 162，修補114個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE80dFJ0bC02dHM0YTdSS3pXeVJlRTBwWHpOTlE1R0pXVjhoNWNzZFpfM01oREtYdHhxanZRUVRFYWg1Q1Ixdkt3TlR0U2E3UQ?oc=5>) 

---

📌 **據報導 Nestlé 遭到入侵；勒索軟體駭客宣稱竊取近 100 萬筆員工記錄**

iThome 報導，Nestlé 似乎遭到入侵，勒索軟體駭客宣稱已竊取近一百萬筆員工記錄。

**參考來源:** [雀巢傳出遭到入侵，勒索軟體駭客聲稱竊得近100萬筆員工紀錄 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4zdDJrUGdpSTFrV185UjNmRy1aR2VkeGJTek9FOGVJYUwwLUhUNjROalpXdzhVZmw0RmRWR0JIU1lnU0NmLWtiS2dTSXNRQQ?oc=5>) 

---

📌 **Red Hat AI 3.6 強化 AI 代理安全控制，推出沙盒與跨叢集模型服務**

iThome 報導，Red Hat AI 3.6 藉由引入沙盒功能與跨叢集模型服務，強化 AI 代理安全管理。

**參考來源:** [Red Hat AI 3.6強化AI代理人安全控管，引進沙箱及跨叢集模型服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9RZzBOTk9tc19mYjIxQjBSUXFySWpWbVZ3LUlFLVFZRTNOWllFVjNJWWxwR0QwU2ROeWpQbVlxeXlMMnZDV3B2Q2l3US1xQQ?oc=5>) 

---

📌 **Security Daily：12 月 9 日，南韓雲端運算公司 NHN Cloud 遭攻擊，駭客疑利用 Nvidia 驅動程式漏洞**

iThome 報導，南韓雲端運算公司 NHN Cloud 據報於 12 月 9 日遭到入侵，駭客疑似利用 Nvidia 驅動程式漏洞。

**參考來源:** [【資安日報】12月9日，韓國雲端運算公司NHN Cloud被入侵，駭客疑似利用Nvidia驅動程式弱點得逞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE10aU5QQXA5dXo4a2ZPYXNKTUNMQlBFUEpHZF9idzdnVnRHX2RHYlJOSDUwUVloUnZlNkpXRzVJXzdVRXV3QUY2QUlUX1pMZw?oc=5>) 

---

📌 **Claude AI 代碼破解：Anthropic 因 NSA 警告禁止密碼攻擊 - Malay Mail**

Malay Mail 報導，Anthropic 因應 NSA 警告，禁止對 Claude AI 進行密碼攻擊。

**參考來源:** [Claude AI code breaking: Anthropic prohibits cryptographic attacks amid NSA warnings - Malay Mail](<https://news.google.com/rss/articles/CBMi1AFBVV95cUxQbGN1TU42ak94U3BlWnRIekdHbWtNQWJheWZfanQyYlZLczk0c2FlS1RKT3VtVTR0NlBjM3FybmFrRTZjYWppRWZRYXo4ZVF6Mkt3ODk3bVZZOUFqNnp6eFpfSWUwdVd6TmptMUlaQnpqd21IdEt1Y2pxTng0MXFRSXVpMm11ZFBVWTEtQ2VXeGk3c01XS0kzaUpVeWFTdmQ5aWRqOG9qSkUyZXl4NnlSRUdTTnBQMkczN1liSTlxQ3VubkZidUlBVGVsTHpCR2dQYklSQdIB2gFBVV95cUxOdkJSc2N6ZDY4blVTcGVtaF9sNEpUemlsSG9PMXlsb3N1WWh2Y1hWeTRhOUJXM3BuVDZDbmo3QncxdGN5SGZTQkgtb05SYzlWZHctVVhoYjJrYldJUElUQVRhdjFCNEl1NjlpUzgzdklkNnpOS2swWWFra3ZuSFRXUE1HQjdUR2daU0luTXU5WWJlcUxzSkZxVXF2V2lLbHdBV0dzV2N4VlJTb281dkIta3RxXzA3NFRhN1NkcEJaelBOTnJnS3B0Q3U3RzJwVjNyNWlOY09YVDhPZw?oc=5>) 

---

📌 **Anthropic 禁止 Claude 破解網際網路加密，因 AI 在破解安全程式碼方面能力過強**

India Today 報導，Anthropic 已限制 Claude 破解網際網路加密，因 AI 在安全程式碼分析方面能力不斷提升。

**參考來源:** [Anthropic bans Claude from cracking internet encryption as AI gets too good at breaking security codes - India Today](<https://news.google.com/rss/articles/CBMi_gFBVV95cUxNSXk0ZkRER25xNkpXR2NrakZLU2JMajNxQjlKR0Z6d0JibjdnQ0VUckFGQU9DUzJ6Z1UzTWZQNy1vaXMyZjduNUNvLTFrd2xCVFZkNWZZYTctcC1MLTdfQUVNWGZPWlJvQndRTld1Wm1QWkRHUThZZnZIOHVkYlVwSmR4X2x4MUtZRkxnWnhQUGQzMmZLck56bDZ0VWJlWTlqdEVnRENNUnVuV0hMZ0YwU3pVWDZId21hSFZJd2V0WUluXzFLVF9MTHlaZUZSWFJzdWRtMFY0R3IybzNZUElzTXI2ZFQyaDVnUWlDbzFEY2pYY01CVmtZSExqdEtLZ9IBgwJBVV95cUxQMm9faTdUa0hOUTlFVlhRa1p6RFVHbkNVSUtvZnBCX0EzdnAxWWVCdk5FTnpJbFdITE9CT3Q1bnJQekdOUGttazhxcHlXOGdrVE84OXNDTGF6U2ZiZ0ViWi1NalNERnVEYUdBcVZzd25zbl8xYWJxaDJ4MFhaWjQtZ0lQT3VlcUJ1VHMzS01raDR2b3NrQVF0OURYOEl0ZGVoUEx2VG5BeXVHWElKNjhtSmcwSC1LN3Q2X01UWjlmSW5kN2pzdmdzTUR5c0ZxNU1VeHBnZW1faWdHY1Q4ZnBQUjBGbVVKemFpc3oybEJWWWIwd2k1aDc4elNmdjJsNDN5Vy1R?oc=5>) 

---

📌 **歐盟網路安全機構 ENISA 成為 CVE 計畫第三個頂級根權威機構，與美國 CISA 與 MITRE 並列**

iThome 報導，ENISA 已加入 CISA 與 MITRE，成為 CVE 計畫的頂級根權威機構。

**參考來源:** [歐盟網路安全局ENISA成為CVE計畫第三個頂層根機構，與美國CISA、MITRE並列 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5uZkhtV0JUOUZNRy1jSXhtSVhERlY3Q1ZDVmxfRGZEWGhzd3VJN1ZSWGhscE9FT2FsNWIyQmFKNjlwV0pYWEhvVk1WLU4zUQ?oc=5>) 

---

📌 **Anthropic 限制 Claude 尋找加密新弱點的能力**

Security Affairs 報導，Anthropic 已限制 Claude 識別加密新弱點的能力。

**參考來源:** [Anthropic Limits Claude’s Ability to Find New Weaknesses in Encryption - Security Affairs](<https://news.google.com/rss/articles/CBMiuAFBVV95cUxPcUF2NnAyYkZYc2ZuZVN6TE1YRjZmeTMyeW1lQ0lGUGZ3LW43NDNyeTV1VDh2cjZwblkxMzJtelJ0bjJrZkhDVDdtV0RHcnVYUXFTa253NEV3bnQycFdqNnRBU0ZNMXBSQzNGSEpGYU5JRU1selVTNkpCaDZQY3VCQVhOb0d1d0ZSNV9jM2ZSMEVLRVhHNGcxSlNNVHJZZnhMX2tKQkphM2VyZnEwY1BPU09fclFGRjJV0gG-AUFVX3lxTE9LUE0zNGRFZndzMnpKNEFsb1VDVXhjWVpMblhDakN5MERlMUNkR1UwZWlYNDVXLVYwdjV4eGtSVU9pclc2MEtTUXN4VXVoYVltamQzMG11UHExSzVKUXNWTlJoaWd6RE9TV2FaU21wNnk2MzVia0M0Uy1BNFlxSVMwN3F2cnM1M0lBNVA3cUdwZVg2Z25WdWdJb0F1SFBGdkFLeVNJTzdLb0dKQjR1QzhXSGNGaXJidW5FTU43d2c?oc=5>) 

---

📌 **DoorDash 送餐服務用戶資料遭竊**

Xakep 報導，俄語標題顯示 DoorDash 送餐服務的用戶資料遭竊。

**參考來源:** [У сервиса доставки DoorDash похитили данные пользователей](<https://xakep.ru/2026/12/08/doordash-leak>) 

---

📌 **可信身份傳遞 - iThome**

iThome 報導可信身份傳遞，基於中文標題。

**參考來源:** [可信身分傳遞 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNVG1vdnd0R1RsMjB3eGJZQXNwaWtnWHRKbTgtX3otc1MyM29YUHRnVEVzbFBtbVo3MXBMVFc0ZnNpS0NuV0tuNzl3TENycW9KUEN6SEZndm1nQVhiSHpqalkwRms0YjhuZHNOZV9zZ2c3cWFrRmpFc2ZuUmY5c0ZCVlRYMlRrRzBPdFdPWVVB?oc=5>) 

---

📌 **Nvidia 為 CUDA-Quantum 量子運算開發平台修補關鍵命令插入漏洞 - iThome**

iThome 報導 Nvidia 已為其 CUDA-Quantum 量子運算開發平台修補一個關鍵命令插入漏洞，基於中文標題。

**參考來源:** [Nvidia修補量子運算開發平臺CUDA-Quantum重大指令注入漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA2QXAzd1l2d3NmcDNuTHQ0S1ZlWmhxbnBmYjNkaFl1Y0lOc1RfYUdPRl92bEZFSU1zZjBvcEVWRVN4blREckQtYlJndlFXdw?oc=5>) 

---

📌 **Deep Trust - iThome**

iThome報導深度信任。

**參考來源:** [縱深信任 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE9MeHRqZ3lfSjBhQ2dnR25YMzRsczlZWlZaNjBFQm5FY0pobnRpdmZraEFLdDBFX2dRamptNEFBZ21VSjh6RGs2MzZuVC15eXJNSks2dEJqT1NVV3BZa2lGcnoyRHZLbXZBZWpYVW5LT0ljWXNKV2c?oc=5>) 

---

📌 **Anthropic因安全顧慮限制Claude AI模型測試網路加密 - Moneycontrol.com**

Moneycontrol報導，Anthropic因安全顧慮，限制其Claude AI模型測試網路加密。

**參考來源:** [Anthropic restricts Claude AI models from testing internet encryption over security concerns - Moneycontrol.com](<https://news.google.com/rss/articles/CBMi6gFBVV95cUxOakhLUm5kQ0M5bFRpUGJZODBOUFdFbDRhdXRzdU51RW05UzRfSGZfOFk5R09PeU9wMXgwMXF0bnVDVmN2TkVGVW4yZTgyYVlSWlc4Sy1zNDhHR2hBV2VudmdCQzkzVlZnaWd6YVNab0N2d1RicXlYY1N3WGloTkt5OGc4M24wOUl0c25ZWldBQXdsUVFULXlTTWtLdWJhUndwcFlJc3ZJZXRtMWo1bEFOYmdINTZSMTdDSms1bzFwLTA1MWtyQWR0RmxuSzU4S0ZQdUM4WnBqSUlzXzE4amw5dG9HVk9tMTlYRXfSAe8BQVVfeXFMTmxja21zNmo5d1pCSTBxdXVnX2ZvRmZRVm00RGg3UElON0U2NWpMVjhtSWlHM29NLUVHc1piX1RfTW0zNUpnTWtSWnZJXzhaa1NmbXNoX1U1NGhMaWo4RGtwSWdOTHFJV2M0dmhLazVEYXh6eTV3S2xRYVlxM3p4dGJxeklrWkp5cTQweUtrRGExdHloV25vcU1QUms0V1dKY29vV1RUMFQ3d25BZ0M2c3FQdUdLMnkyUjlrRFlMUWRBWEtjblFoY2N1RDJvYnVnYTZyN29HNXlKRG54amxNVXpPLWdrZ01LUktSTWpwRGM?oc=5>) 

---

📌 **駭客透過俄羅斯組織自身監控系統監視其268天**

Xakep報導，駭客透過一個俄羅斯組織自身的監控系統監視該組織268天。

**參考來源:** [Хакеры следили за российской организацией через ее собственную систему мониторинга 268 дней](<https://xakep.ru/2026/12/09/dark-poll>) 

---

📌 **準備就緒，立即修復！從 Outlook 中斷事件及其他中獲得的教訓**

最近涉及 Microsoft Outlook 的服務中斷凸顯了網路安全運營團隊快速修復策略的關鍵重要性。

**參考來源:** [Ready, Set, Remediate! Lessons From the Outlook Outage &amp;amp; Beyond](<https://www.darkreading.com/cybersecurity-operations/lessons-outlook-outage-remediate-fast>) 

---

📌 **Anthropic 收緊 Claude 安全防護以防止對加密技術的攻擊**

Anthropic 已為其 Claude AI 模型實施增強的安全防護，以減輕潛在利用系統進行加密攻擊的嘗試。

**參考來源:** [Anthropic Tightens Claude Safeguards to Prevent Attacks on Cryptography - PYMNTS.com](<https://news.google.com/rss/articles/CBMiyAFBVV95cUxPSUdQYWhzMldpdzJfSXI0cm9JV2MzQ1lDYkJzMkNROFZoMmhFclpBcTdPWWZTbjh5UzZYUGxsWXdLenhvZDhkMlNlalNQelJtcHo4ZC1wbnZWbDQ3S3htS19OTzBKOUV0akwwelp5dWFPTmt5QUlWS05Dc1pVcUFqSTc5cGNaVlVNSFNfUWVfeFpxbTVCUWM4NjdYOV91eVNkSXJGLXRZc1g2Vkx0T3h5X0lqSXcycklWLTVoZ3l1bFIzeEVwc2czeA?oc=5>) 

---

📌 **AWS CloudTrail**

透過 iThome 的報導討論 AWS CloudTrail，這是用於監控和審計 Amazon Web Services 環境中帳戶活動的服務。

**參考來源:** [AWS CloudTrail - iThome](<https://news.google.com/rss/articles/CBMiWEFVX3lxTE9tdDhFOVNrUXZzcllyQTNnVG9BU29UZHAtQkxFM0Z0SnJSNnJNN3RIbjBCVFhocVF0RmNucFpHLV9Jcl9fUS1MYkpDWFJRVXFtMTVTdlNfN1I?oc=5>) 

---

📌 **Gemini 4 Carbon 與 3.8 Flash API 定價將分別於 12 月及 2027 年 1 月恢復原價 - iThome**

iThome 報導，Gemini 4 Carbon 將於 12 月恢復 API 原價，接著是 2027 年 1 月的 Gemini 3.8 Flash。

**參考來源:** [Gemini 4 Carbon、3.8 Flash分別於12月及2027年1月恢復API原價 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45QmVrd0VrQ3l0R0EwUFdlc1NMWGd3SDl2TkJvOFhXVmc5MkJaaExIWnJTdlNZSUtMMUY5bnRJX0RDbnVjYjdqN3RWUGZ0QQ?oc=5>) 

---

📌 **Anthropic 測試讓 Claude 代理人擁有自己的憑證 - Help Net Security**

Help Net Security 報導，Anthropic 正在測試讓 Claude 代理人使用其自身憑證的功能。

**參考來源:** [Anthropic tests giving Claude agents their own credentials - Help Net Security](<https://news.google.com/rss/articles/CBMilwFBVV95cUxPRE5LTHQxdzQyckZvYllGaktOZ2ZjdGNMR00zcXJxenl2VURKTVlSMEg1TnJFdTNUSXF6bFBVZFFuc3RmRjJYaFlrbXZjdXUzX3EwQkJla3Z3NTdNUk82WFZ1Qm9xVXdFWF8xVk1QSmJuTDREOUNFbkZfbU9nNkIxQkd0LVZ0M2txdEkyeVVFOEN5SDZHdlBF?oc=5>) 

---

📌 **多個機械式鍵盤品牌共用的第三方組態軟體存在漏洞；攻擊者可透過惡意網站植入巨集 - iThome**

iThome 報導，數個機械式鍵盤品牌共用的第三方組態軟體存在漏洞，攻擊者可能透過惡意網頁植入巨集。

**參考來源:** [多家機械鍵盤品牌共用的第三方設定軟體傳出漏洞，駭客恐藉由惡意網頁植入巨集 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qRktlVTMzdWNBZHRHYXU4NjRFM2t2ZTRBcWtuUWVfVVY1OVg1WkhSZjVRQnRCa014UjZfZkxsVm1iTV9leDFxVko5ZVhrUQ?oc=5>) 

---

📌 **AWS 擴充受信任身分傳遞機制，強化人類與非人類身分的存取授權與稽核**

iThome 報導，AWS 已擴充其受信任身分傳遞機制，以強化對人類與非人類身分的存取授權與稽核。

**參考來源:** [AWS擴大可信身分傳遞機制，強化人類與非人類身分的存取授權及稽核 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9zLW8wcUZ0UWVWNnJ4UFNTWHBrMDdUYXRRM3ppSEo0bGE5RUF1blhPcVdNUVBhTGRLUzE2V25USjFiV3ZNZkFFMHc2bTFMdw?oc=5>) 

---

📌 **JVN：PowerCMS 作業系統指令注入漏洞**

JVN 報告 PowerCMS 中存在作業系統指令注入漏洞。

**參考來源:** [JVN: PowerCMSにおけるOSコマンドインジェクションの脆弱性](<https://jvn.jp/jp/JVN47533099>) 

---

📌 **比特幣開發人員為後量子時代可能發生的密碼學攻擊網路攻擊做準備**

Xakep 報導，比特幣開發人員正為後量子時代可能發生的密碼學攻擊導致的網路攻擊做準備。

**參考來源:** [Разработчики BTC подготовились к атакам на сеть в случае атак на криптографию в постквантовой эре](<https://xakep.ru/2026/12/09/bitcoin-quantum-signatures>) 

---

📌 **2027 年 AI 滲透測試的 5 大預測**

由 AI 驅動的漏洞發現速度正迅速提升，這使得滲透測試的重心正在從單純的漏洞數量統計，轉向驗證實際的可利用性與攻擊路徑。隨著漏洞發現與利用之間的緩衝時間縮短，預期組織將轉向持續測試模型——由基礎設施變更或新的雲端部署觸發——而非年度檢查點。此外，由於提示注入（prompt injection）與數據洩露等風險，AI 工作負載與 MLOps 基礎設施正成為主要的測試目標；同時，對於自主測試工具中「人機協同（human-in-the-loop）」能力的需求，正成為確保生產環境安全的標準採購要求。

**參考來源:** [The Top 5 Predictions for AI Penetration Testing in 2027](<https://thehackernews.com/2026/12/the-top-5-predictions-for-ai.html>) 

---

📌 **AI 加密技術突破：Anthropic 限制 Claude 使用，同時 Chrome 與 Edge 正準備進行安全轉型**

報告指出，安全格局可能發生變化，涉及 Anthropic 的 Claude 限制以及 Chrome 與 Edge 瀏覽器即將進行的安全更新。

**參考來源:** [AI Cryptography Breakthrough: Anthropic Restricts Claude as Chrome and Edge Prepare for Security Shift - Brave New Coin](<https://news.google.com/rss/articles/CBMi0AFBVV95cUxNVkF2UEJfOXlNQmxxVXJQZXIxYXhvYWJPaWU4QjZWX3BiQ0trWGR4cEZKTTE4Zm41WGRoTnRGaEdERmJlTk8tV252RHotMlg1S1hjTkhSNG9nVnpVUHEwMldHTGZydnVZNlg4UGc5dlFtdXJTUzAtZE9ZeEJCQVQ0OGppaEhEVUZxTWhHSEpjMUNhUUZ4azk4V21Kc3dpSjRKbERLb3lhQXNuM2dodVo3MkFuaEp3Qmt0VVdxdWZGaEdtU042VklidGQ1NVRVUng3?oc=5>) 

---

📌 **JVN：Apache OpenOffice 安裝程式的 DLL 載入漏洞**

一份報告指出 Apache OpenOffice 安裝程式存在不當的 DLL 載入漏洞。

**參考來源:** [JVN: Apache OpenOfficeのインストーラにおけるDLL読み込みに関する脆弱性](<https://jvn.jp/jp/JVN72414978>) 

---

📌 **OpenShell**

iThome 報導關於 OpenShell 的消息。

**參考來源:** [OpenShell - iThome](<https://news.google.com/rss/articles/CBMiUkFVX3lxTFBTaW5pci1nQVk0Qi1CRDhkSlV5T2JTc3doT0lTUUIzcFFLelUyNXZraTI3TUN2ZlpRT2JHekIwVzgySlFZdmFxb20zMDFtcWQ2Y3c?oc=5>) 

---

📌 **Google 將在 Gemini 4 Argon 發布僅兩個月後終止該服務，引發使用者不滿**

Google 已宣布在 Gemini 4 Argon 發布僅兩個月後將終止該服務，此舉導致使用者感到不滿。

**參考來源:** [Google將終止才推出2個月的Gemini 4 Argon，引發用戶不滿 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1hQ3d4cklvam5qd3JfRWFGMl8yNkVuYTlxVjFuaDFBYkhqMTg2bzZ6eGJZX05lNDRYQk1iVG9qMFlRZTRjdTdsRk5JSVBydw?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261209-1-1796836956026 -->
