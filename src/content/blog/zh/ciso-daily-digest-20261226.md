---
title: "CISO 每日摘要：Adminer 修復嚴重前身驗證 RCE 漏洞，但官方 Docker 映像仍附帶易受攻擊版本 (20261226)"
description: "Adminer 修補了關鍵的前身驗證遠端程式碼執行漏洞，但 Docker 用戶必須重新建立容器，因為官方 latest 標籤仍附帶易受攻擊的 6.3.2 版；Coinbase 報告稱存款處理漏洞導致少量企業現金被竊，且未影響客戶資金；Censys 說明了一場 WordPress 活動，該活動濫用大學防火牆掃描數十萬個網站，並透過外掛程式檔案上傳漏洞入侵六個組織。"
pubDate: 2026-12-26
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Adminer 修復嚴重前身驗證 RCE 漏洞，但官方 Docker 映像仍附帶易受攻擊版本

客戶應將部署的 Adminer 檔案替換為 6.3.4 或更高版本，移除以其他檔名儲存的舊版本，並確認執行容器內的應用程式版本，而不僅依賴拉取操作。在修補前，請使用網路或網頁伺服器控制項限制對登入頁面的存取，封鎖查詢字串中包含 %00 的請求，並考慮在 Adminer 前面加入未經測試的未經身份驗證 HTTP 身份驗證作為選項。更新後，將部署檔案與已知良好副本進行比較，並變更在可能遭竄改安裝期間建立的資料庫登入資訊，因為修補無法逆轉早期的入侵。

### 📌對 CISO 的影響

- **Adminer Docker 映像修補後可能仍易受攻擊 —** 安全團隊應確認容器內執行的 Adminer 版本，而不應假設拉取操作已更新部署，應從 6.3.4 或更高版本重新建立容器，限制登入頁面存取，封鎖 %00 查詢字串，並輪換在可能遭竄改安裝期間建立的資料庫憑證。
- **金融平台可能因內部邏輯漏洞損失企業資金 —** CISO 應檢視存款與信貸處理流程中的授權與狀態驗證缺陷，因為內部漏洞可能在未入侵任何客戶系統的情況下耗盡企業現金。
- **WordPress 外掛程式供應鏈與外露基礎設施增加後門風險 —** CISO 應盤點外露的 WordPress 外掛程式，優先修補檔案上傳組件，監控預期外掛程式目錄之外的網頁後門，並將第三方網路基礎設施（如大學防火牆）視為潛在的攻擊者預備點。

**參考來源:** [Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version](<https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html>)

---

## 本週活躍威脅

📌 **駭客利用 Coinbase 存款處理漏洞盜取企業資金**

Coinbase 披露，駭客利用存款處理漏洞取走交易所少量企業現金，客戶資金未受影響，且未存取任何客戶帳戶或系統。該公司表示該漏洞已修補，並正在追究責任人，但尚未解釋漏洞的使用方式，也未發布技術細節。鏈上分析師報告稱約有 8000 萬至 8600 萬美元的提現，其中大部分已交換為以太幣和 DAI，但 Coinbase 未確認這些轉帳與該漏洞有任何關聯，也未報告追回任何資金。

**參考來源:** [Hackers Exploit Coinbase Deposit Processing Bug to Steal Corporate Funds](<https://thehackernews.com/2026/12/hackers-exploit-coinbase-deposit.html>) 

---

📌 **攻擊者濫用大學防火牆進行 WordPress 活動，掃描超過 351,000 個網站**

Censys 披露，一名威脅行為者利用印尼大學網路上的 OPNsense 防火牆作為基礎設施，掃描超過 351,000 個 WordPress 網站，瞄準 Contact Form 7 Drag and Drop Multiple File Upload 外掛程式，此外還掃描 54,029 個網站的 Forminator 與 24,995 個網站的 File Manager，目標是利用檔案上傳弱點並部署 Alfa Team 網頁後門以維持存取權。該活動引用了 2026 年披露的 14 個漏洞以及數個未列出的缺陷，向公用外掛程式端點發送未經身份驗證的請求，並將網頁後門副本放置於外掛程式清理目錄之外，以躲過清理。駭客確認在六個網站上取得後門，涉及五個組織，包括一家 DNA 測試公司、一家職場諮詢公司、一個科學傳播項目、一家擁有兩個示範網站的軟體公司，以及一個烏克蘭網站；構建路徑和 2026 年 12 月 22 日的檔案暗示可能出現伊朗標準時間活動；研究人員注意到部分工具有 AI 協助的跡象，但並未將該活動歸因於特定組織。

**參考來源:** [Attacker Abuses University’s Firewall in WordPress Campaign That Scanned Over 351,000 Sites](<https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html>) 

---

📌 **國際刑警組織領導網路詐騙行動扣押1.42億美元，鎖定5,760名嫌犯**

一項由國際刑警組織協調的全球執法行動「海尺運動第七期」，在2026年7月至11月的五個月期間，鎖定5,760名嫌犯並扣押約1.42億美元資產。此行動針對各類網路協助的金融犯罪，包括商業電子郵件詐騙（BEC）、投資詐騙、戀愛詐騙、語音網路釣魚與洗錢。當局封鎖約163,000個銀行帳戶並凍結50個虛擬資產錢包，追回1.32億美元法定貨幣與800萬美元虛擬資產。具體戰果包括：在針對新加坡公司的商業電子郵件詐騙案後追回1,300萬美元，以及在帛琉扣押與詐騙中心相關的穩定幣。此外，Meta協助停用超過222,000個用戶帳戶與11,000個廣告帳戶，這些帳戶涉及推廣詐騙內容。

**參考來源:** [INTERPOL-Led Cyber Fraud Operation Seizes $142 Million, Identifies 5,760 Suspects](<https://thehackernews.com/2026/12/interpol-led-cyber-fraud-operation.html>) 

---

📌 **惡意程式透過Keychron製造商官方網站散布**

報導指出，惡意程式已透過鍵盤製造商Keychron的官方網站散布。

**參考來源:** [Через сайт производителя клавиатур Keychron распространялась малварь](<https://xakep.ru/2026/12/25/keychron-malware>) 

---

📌 **Nexi資安洩漏暴露約42,000筆交易的卡片資料，包含部分CVV碼**

意大利支付集團Nexi披露，其系統於2026年12月10日遭到未經授權的存取，駭客竊取敏感支付交易資料。此次資安洩漏影響約42,000筆交易，佔該集團年度交易量的約0.0001%。被竊取的資料包含卡片資訊，少數案例涉及卡片驗證碼（CVV）與客戶聯絡資訊。Nexi表示，強大的支付驗證協議，例如生物特徵辨識與智慧手機應用程式通知，可降低僅憑此資料即可進行未經授權交易的風險。該公司已實施遏制措施，強化監控，並通知相關主管機關與受影響的客戶。

**參考來源:** [Nexi Breach Exposes Card Data From About 42,000 Transactions, Including Some CVVs](<https://thehackernews.com/2026/12/nexi-breach-exposes-card-data-from.html>) 

---

📌 **澳洲假期期間將線上服務下線以防禦攻擊**

根據 Xakep 的 RSS 標題報導，澳洲組織在假期期間將線上服務下線，以防止網路攻擊。

**參考來源:** [В Австралии останавливают работу онлайн-сервисов на время праздников, чтобы предотвратить атаки](<https://xakep.ru/2026/12/25/au-services-offline>) 

---

📌 **四份 Hacker 季刊以新年價格發售**

Xakep 報導，四份 Hacker 季刊以新年價格發售。

**參考來源:** [Четыре ежеквартальных выпуска «Хакера» по новогодней цене](<https://xakep.ru/2026/12/25/quarterly-bundle>) 

---

📌 **SpaceX 擬於 2027 年採購 2,500 億美元 Nvidia 晶片 - Pasquale Pillitteri**

Google News RSS 標題報導，SpaceX 擬於 2027 年採購 2,500 億美元 Nvidia 晶片，歸因於 Pasquale Pillitteri。

**參考來源:** [SpaceX reportedly set to buy $250 billion of Nvidia chips in 2027 - Pasquale Pillitteri](<https://news.google.com/rss/articles/CBMilgFBVV95cUxPTHJuVHRiR1daLXdMQ1AwTWthS1FDVDBkMGN2bks5SDRuT192M1ltZXUxSlo1aTlYVEhGUWMzVVFkVElSWTlTVHpSb3F1bC1xX3ZVS2tsQ1ZqZGV3a0MtWUFoQmR6bTFRUktSRTlFRWRkdlF4LTUxZGhxajZwVXBxVURMc29qcmdmY3R2LUpUTXJGcXA5ZWc?oc=5>) 

---

📌 **新伺服器抵達：數據中心是否準備就緒？iThome CDCP 機房專業國際認證課程**

iThome 報導 CDCP 機房專業國際認證課程，針對新伺服器抵達後的數據中心準備情況進行探討。

**參考來源:** [恆逸\>新伺服器到貨之後，機房準備好了嗎？-CDCP資訊機房專業人員國際認證班 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1LajJ2SWgzQWIxYnAtXzZLSWR3S1N5QkFfUm8wUVp4NTM2bWEtV1pQVXY5dGs2OWw4THBtMW84TTJuM2VXV3NRNGE1Yw?oc=5>) 

<!-- ciso-revision:ciso-20261226-1-1798301018135 -->
