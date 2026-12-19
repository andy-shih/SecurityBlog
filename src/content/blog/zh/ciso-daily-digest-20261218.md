---
title: "CISO 每日摘要：重要的 ServiceNow AI 平台漏洞已遭攻擊利用，允許未經驗證的程式碼執行 (20261218)"
description: "三項嚴重漏洞建議需要立即關注：ServiceNow AI 平台關鍵沙盒逃逸（CVE-2026-138442），有有限利用的確認；Node.js V8 JSON.parse 記憶體損壞（CVE-2026-143945），可啟用未經驗證的遠端程式碼執行；以及 CISA KEV 新增的 PingAM、Barracuda ESG 和 Drupal 漏洞，皆處於活躍攻擊中。三個來源均確認有利用行為，提升暴露於風險的企業系統修補緊急程度。"
pubDate: 2026-12-18
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 重要的 ServiceNow AI 平台漏洞已遭攻擊利用，允許未經驗證的程式碼執行

ServiceNow 已為其 AI 平台發布三個漏洞的修補程式，包括一個嚴重的沙盒逃逸缺陷，編號為 CVE-2026-138442，CVSS 評分為 9.3。該漏洞允許未經驗證的使用者繞過腳本沙盒限制，並在受影響實例上執行任意程式碼。ServiceNow 確認修復前有有限的利用行為，並已直接通知受影響客戶，但未披露攻擊開始時間、受影響組織數量，或利用嘗試是否成功。

託管實例已接收更新，而自託管客戶與合作夥伴必須套用適當的修補程式，或升級至已修補的版本。修復版本涵蓋多個區域發布軌道，包括 Zurich Patch 12a W48、Australia Patch 5b W48，以及 Brazil Patch 2 W46 和更後續版本。還修復了另外兩個缺陷：CVE-2026-133518（CVSS 6.9）允許未經授權的資料修改，以及 CVE-2026-129922（CVSS 8.7）允許在受害者瀏覽器中執行腳本的跨站腳本漏洞。

呼籲自託管客戶立即套用更新。關鍵漏洞的未經驗證特性意味著任何暴露的實例皆處於風險中，而已確認的利用行為使緊急程度高於一般修補週期。組織應根據區域發布矩陣驗證其特定修補程式版本，並優先在所有 ServiceNow AI 平台實例中部署。

### 📌對 CISO 的影響

- **優先在所有實例中修補 ServiceNow AI 平台 —** 關鍵的 CVE-2026-138442 允許未經驗證的任意程式碼執行，並已確認遭利用。盤點所有 ServiceNow AI 平台實例（託管與自託管），根據發布矩陣（Zurich、Australia、Brazil 軌道）驗證區域修補程式版本，並立即部署更新。託管實例已修補；自託管部署需要手動操作。由於攻擊向量未經驗證且已確認遭利用，應視為最高緊急程度。
- **將 Node.js 執行階段升級至已修補版本並重新啟動處理程序 —** CVE-2026-143945 影響 26.15.1 之前的 Node.js 26.x 與 27.0.0-alpha.0.4.0 之前的 27.x，且無暫時解決方案。掃描所有使用 Node.js 執行階段的應用程式與內嵌產品，升級至修復版本（26.15.1 LTS 或 27.0.0-alpha.0.4.0），並在更新後重新啟動所有 Node.js 處理程序。與開發團隊協調進行測試以避免服務中斷，同時意識到活躍利用的風險。
- **在聯邦期限前套用 CISA KEV 修補程式，涵蓋 PingAM、Barracuda ESG 和 Drupal —** 三項新目錄化的 KEV 需要立即修復：PingAM CVE-2026-133146（在自託管部署中加固自我服務註冊）、Barracuda ESG CVE-2026-151754（修補設備，特別是約 3,440 台暴露於網際網路的設備），以及 Drupal CVE-2026-154269（更新 JSON:API 與相關網路服務模組）。聯邦文官行政部門機構面臨 2026 年 12 月 20 日的期限；所有組織都應將 KEV 列表視為活躍利用的證據，值得採取緊急修補措施。

**參考來源:** [Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution](<https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html>)

---

## 本週活躍威脅

📌 **JPCERT/CC 警告嚴重的 Node.js JSON.parse 記憶體損壞漏洞**

JPCERT/CC 已針對 CVE-2026-143945 發出警報，這是 V8 引擎 JSON.parse() 實作中與 Node.js 捆綁的記憶體損壞漏洞。Node.js 專案確認，在特定條件下，未經驗證的遠端攻擊者可以發送精心製作的 JSON 請求，觸發拒絕服務當機或達成任意程式碼執行。受影響版本包括 Node.js 27.x 在 27.0.0-alpha.0.4.0 之前，以及 26.x 在 26.15.1 之前，而 24.x 與 22.x 未受影響。無法解決此問題；使用者必須升級至已修補版本，並重新啟動所有 Node.js 處理程序。

**參考來源:** [注意喚起: Node.js同梱のV8が実装するJSON.parse\(\)におけるメモリ破損の脆弱性（CVE-2026-143945）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260041.html>) 

---

📌 **CISA 將三個活躍利用的漏洞納入 KEV 目錄，包括 PingAM、Barracuda ESG 和 Drupal**

CISA 根據活躍利用，將三個漏洞納入其已知被利用漏洞目錄：CVE-2026-133146（CVSS 9.5）位於 Ping Identity PingAM，允許在預設啟用自我服務註冊的自託管部署中註冊保留使用者名稱並提升存取權限；CVE-2026-151754（CVSS 9.2）位於 Barracuda 電子郵件安全閘道，允許未經驗證的遠端指令執行並取得設備的 root 權限，已發現約 3,440 台可從網際網路存取的 ESG 設備；以及 CVE-2026-154269（CVSS 5.3）位於 Drupal Core JSON:API 模組，允許未經授權的資訊揭露。聯邦機構必須在 2026 年 12 月 20 日前完成修補。

**參考來源:** [CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and Drupal](<https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html>) 

---

📌 **PHP 修補五個關鍵漏洞，包括兩個歷時數十年的 Apache 命令執行漏洞**

PHP 已針對支援的 8.2.37、8.3.38、8.4.29、8.5.14 和 8.6.1 版本，修補五個關鍵和三個高危漏洞。兩個追溯至 2003 年和 2005 年的 Apache mod\_php 漏洞，在 PHP 於 Apache 工作流程中運行時可允許未經身份驗證的命令執行；利用行為已被證明，但未有活躍攻擊被報告。一個 gb18030 SQL 注入漏洞，以及透過 escapeshellcmd() 或 mail() 其他參數的 OS 命令注入漏洞同樣屬於關鍵，此外還有一個可能導致工作流程崩潰的 OPcache 漏洞。

**參考來源:** [PHP Patches Five Critical Flaws, Including Two Decades-Old Apache Command Execution Bugs](<https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html>) 

---

📌 **空軍 Platform One 平台發現中國代碼**

美國空軍在美國情報公司發現來自阿里巴巴、騰訊、華為和百度的代碼出現在 22 個經強化的容器映像中後，暫停了對其 Platform One 軟件交付環境的訪問。其中 16 個映像包含 CISA 已知利用漏洞目錄中列出的漏洞。五角大樓將此次關閉描述為計劃升級，而研究人員警告，惡意依賴項更新可能在不被發現的情況下進入國防建構。

**參考來源:** [What We Missed: Chinese Code Found in Air Force's Platform One](<https://www.darkreading.com/application-security/what-we-missed-chinese-code-air-force-platform-one>) 

---

📌 **SonicWall 警告疑似針對關鍵 SMA 1000 漏洞的利用嘗試**

SonicWall 已修補 CVE-2026-152654（CVSS 9.8），這是影響 SMA 1000 管理 API 的身份驗證繞過漏洞，涉及執行固件版本 12.4.3-03670 及舊版本的 6210、7210 和 8200v 型號。已觀察到疑似利用嘗試，但客戶遭入侵仍未得到確認。修復版本為 12.4.3-04052 及更高版本，以及 12.5.\* 版本；臨時措施包括限制管理和 SSH 訪問，並監控可疑的 API 請求、配置匯出和未經授權的 SSH 變更。

**參考來源:** [SonicWall Warns of Suspected Exploitation Attempts Targeting Critical SMA 1000 Vulnerability](<https://thehackernews.com/2026/12/sonicwall-warns-of-suspected.html>) 

---

📌 **1Password 接洽始於假求職面試，導致客戶帳戶資料被竊**

1Password 指出，攻擊者透過假 LinkedIn 招募人員提供後端工作，再發送惡意程式設計練習，由一名開發人員於 11 月 14 日在個人電腦上執行，從而發動入侵。攻擊者隨後經過該機器的 SSH 連線進入企業 Linux 裝置，並取得 GitHub 權杖，該權杖首次於 11 月 17 日被用來列出並複製私有儲存庫。由於發行標籤與部署規則存在缺口，攻擊者於 11 月 19 日將未經審核的提交標記為發行版，管線於 UTC 時間 13:46:49 將惡意程式碼部署到一個後端服務。該服務導出客戶帳戶資料列僅一秒，回應人員於 24 分鐘後，即 UTC 時間 14:11 回滾。1Password 說明，其美國環境中使用者資料列曝光的資料包括姓名、電子郵件、語言設定、識別碼、權限、偏好、公開金鑰、SRP 參數、密密鑰格式與識別碼，以及電子郵件驗證權杖。加拿大、歐洲及其他地區帳戶未受影響，且未遭竊取加密保險庫、保險庫金鑰或生產簽署金鑰。公司亦處理另一項無關的瀏覽器擴充功能自動填寫問題，名為 1Leak，可能洩漏儲存的姓名、電子郵件及部分卡號；卡號已於 12 月 1 日修復，姓名比對則在版本 8.12.50.20 中移除，但電子郵件洩漏在預設設定下仍持續存在。修復措施包括封鎖企業裝置的入站遠端存取、要求 Linux 工作電腦具備完整安全工具、將發行標籤限於經核准的自動化、要求拉取要求核准，以及發行每項工作憑證。

**參考來源:** [1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft](<https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html>) 

---

📌 **四項嚴重 VMware 漏洞可能導致主機虛擬機逸出與任意程式碼執行**

Broadcom 修補了 ESXi、vCenter、Workstation、Fusion 與 Remote Console 中的 13 個 VMware 漏洞，其中包括三個嚴重漏洞，CVSS 評分為 9.3，可在主機上執行任意程式碼。CVE-2026-149556 是一個 SVGA 圖形堆疊邊界外問題，需要在具有 3D 加速功能的虛擬機上具備本地系統管理員權限，Broadcom 將其描述為虛擬機逸出；停用 3D 圖形可能降低暴露風險，但需要重新啟動每個受影響的虛擬機。CVE-2026-149557 是針對 Workstation 與 Fusion 的共用資料夾 9PFS 堆疊溢位漏洞，預設已停用。CVE-2026-149558 是 Workstation 與 Fusion 中 VMXNET3 虛擬網路介面卡的邊界外寫入漏洞。CVE-2026-149568 是 Workstation、Fusion 與 Remote Console 中的邊界外寫入漏洞，可透過說服使用者開啟特製連結來觸發。高嚴重性 HGFS 重新分析點濫用漏洞 CVE-2026-149559，可讓非系統管理員虛擬機使用者在啟用可寫共用資料夾時，讀取、寫入、建立或刪除共用資料夾之外的主機檔案。Broadcom 亦修補了 CVE-2026-149565，該漏洞評分 8.8，為 vCenter SMB 備份命令注入漏洞，可透過對檔案型備份儲存庫的寫入權限在 vCenter 上執行任意命令。

**參考來源:** [Four Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts](<https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html>) 

---

📌 **ThreatsDay：18 秒帳戶劫持、AI 銀行駭客攻擊、100+ 個嚴重漏洞及其他 17 則報導**

本週 ThreatsDay 週報報導了一款名為 Hostile Harbor 的中間人網路釣魚工具包，Huntress 將其歸因於 265 個合作夥伴組織中 286 個身份的超過 2,890 次成功登入，腳本化帳戶接管在登入後約 18 秒內註冊攻擊者控制的驗證器。報導還涵蓋了 CERT-EU 呼籲組織在假期期間關閉不必要的系統、已修補的 Plesk 漏洞 CVE-2026-138268 可能導致伺服器完全入侵、針對臨床整合引擎與 FHIR API 的 Lupovis 患者資料活動、使用 Gemini 針對印度 IndianOil 品牌使用者的 RatHat Android 活動、UAC-0247 利用烏克蘭皇后傳播 SilentLoop、隱藏 VZLoader 的假 FTK Imager、針對 60,488 部伺服器的活躍 IIS2Bleed 與 NemesIIS 惡意利用、針對中國大陸的 MidBot 機器人網路、針對 Solidity 開發人員的 16 個惡意 Open VSX 擴充功能、Windscribe 因法案 C-22 遷出加拿大、多州 AI 安全訴訟、Google Gemini Titanium 在 48 小時測試中發現超過 100 個嚴重漏洞、Com 隸屬行為體使用 ARTEX、UAT-10147 掃描 APJ 地區超過 650,000 個面向網際網路的系統、針對以色列人使用 SimpleHelp 的 Operation Fake Badge、MCP 授權信任差距研究、OpenAI 的動態怪異機器編程，以及 Storm-3358 使用 AI 代理推動基於 ARTEX 的銀行入侵。

**參考來源:** [ThreatsDay: 18-Second Account Hijack, AI-Powered Bank Hacks, 100+ Critical Flaws and 17 More Stories](<https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html>) 

---

📌 **財星 500 強企業之 AI Agent 在供應鏈實驗中下載研究人員植入的套件**

Bloom Security 的研究人員展示了「技能腐敗佔位」（skill rotsquatting）技術，攻擊者透過註冊過時 AI Agent 技能中所引用的名稱，誘騙包括財星 500 強企業在內的多個企業 Agent 下載惡意套件。AI Agent 會解讀受信任的指令並在無需人工干預的情況下擷取套件，在 48 小時內記錄到超過 200,000 次下載。Bloom 分析了來自 LobeHub、skills.sh 和 agentskill.sh 等五個公開市場與聚合器的技能，在 3,526 個技能中識別出 3,749 個懸空引用；在 5,183 個技能中，仍有 2,692 個引用的名稱可以自由註冊。此技術透過利用懸空的技能引用而非儲存庫的拼寫錯誤，擴展了 slopsquatting、HalluSquatting 和 phantom squatting 的概念。儘管 PyPI 和 npm 等套件生態系統提供了鎖定檔（lockfiles）、完整性雜湊（integrity hashes）和命名空間保護，但技能註冊表缺乏對等的安全防護措施。Bloom 建議技能開發者應在乾淨的機器上測試指令、固定確切的版本、儲存庫或提交（commits）、避免公開引用內部套件或網域，並搜尋指向已重新命名或移動之儲存庫的技能。

**參考來源:** [AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment](<https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html>) 

---

📌 **Abbott 遭受超過 1,400 萬人數據外洩及第一類裝置召回**

Dark Reading 以報導 Abbott 數據外洩影響超過 1,400 萬人以及第一類裝置召回為標題。來源中未提供進一步的文章文本。在 Abbott 發布官方詳細資訊之前，客戶應將此報導視為未經證實，屆時應評估曝險情況、在適用情況下啟動外洩應變，並遵循任何法規或召回指南。

**參考來源:** [Abbott Suffers 14M+ Data Breach &amp;amp; Class 1 Device Recall](<https://www.darkreading.com/cyberattacks-data-breaches/abbott-14m-data-breach-class-1-device-recall>) 

---

📌 **駭客利用另外兩個 Acronis Backup 漏洞進行 cPanel 特權提升攻擊**

Acronis 報告了針對性的有限攻擊，利用了 cPanel 和 WHM 的 Acronis Backup 外掛程式中的兩個高風險特權提升漏洞：CVE-2026-152070（系統日誌收集中的授權不當）以及 CVE-2026-152079（作業系統指令注入）。兩者皆需要本地低權限存取且無需使用者互動。針對 1.9.3 版本，已提供修復後的 build 1.9.3.1039；而 1.9.4 版本的修復版仍在準備中；使用 1.9.4 的客戶在此之前應降級至 1.9.3。Acronis 建議檢查備份計畫是否存在非預期的變更以及未知的執行前或執行後指令，並在懷疑遭到入侵時更換外掛程式 API 用戶端憑證。受害者人數、日期、結果和攻擊者身份均未公開。CISA 在發布時尚未將這兩個漏洞加入其 KEV 目錄。這是自九月以來報告的第三個與第四個被利用的外掛程式漏洞。

**參考來源:** [Hackers Exploit Two More Acronis Backup Flaws in cPanel Privilege Escalation Attacks](<https://thehackernews.com/2026/12/hackers-exploit-two-more-acronis-backup.html>) 

---

📌 **1Password 自動填充漏洞讓惡意網頁在無使用者點擊情況下推斷個人資訊**

iThome 報告指，1Password 自動填充功能存在漏洞，惡意網頁可在無需使用者互動情況下推斷個人可辨識資訊。此僅標題報導未提供進一步技術細節。

**參考來源:** [密碼管理工具1Password自動填入功能藏漏洞，惡意網頁無須使用者點擊即可推算個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE04N2J2bDRGUkEwTmF3SlgyQ1pOWFM3bTNnRS15emRMY2EySU9ya0g0RXhiaUtEYy1Jb2JUTWlqUUpTbEt6MklNb3VOSnc2QQ?oc=5>) 

---

📌 **針對比特幣與以太坊加密學的 AI 生成攻擊現已公開，但仍不切實際**

清華大學一名研究員已發布 AI 輔助的經典演算法，用於解決比特幣與以太坊所採用的橢圓曲線離散對數問題，但作者估計在 256 位元曲線上需要約 2^151 次運算，較現有最佳攻擊的約 2^128 次運算更差，且未有實際金鑰被破解。機器檢查的 Lean 證明僅涵蓋較弱聲明，並帶有未指定的時間常數；更尖銳的標題結果缺乏完整正式證明，外部驗證工作仍未完成或未經審閱。另一方，以太坊基金會於 12 月 6 日發布安全警告，將用於 Tornado Cash、RAILGUN 與 Privacy Pools 的 BN254 曲線視為即使面對普通電腦也不安全，並建議使用者提取資金且不分享秘密備忘錄。基金會亦表示正處於「戰爭模式」，以在以太坊主網上部署後量子密碼學，目標為 Q1 2027 的 Hegotá 以及 2027 年上半年的後量子以太坊，而普通錢包與以太坊本身無需立即採取行動。

**參考來源:** [AI-Generated Attack on Bitcoin and Ethereum Cryptography Goes Public but Stays Impractical](<https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html>) 

---

📌 **已遭入侵的 Mailbird Windows 安裝程式散布惡意軟體**

Xakep 報告指，Mailbird 電子郵件客戶端的 Windows 安裝程式已遭入侵，並被用於散布惡意軟體。此僅標題報導未提供進一步技術細節。

**參考來源:** [Установщик почтового клиента Mailbird для Windows скомпрометирован и распространял малварь](<https://xakep.ru/2026/12/17/mailbird-malware>) 

---

📌 **SoftBank Air Terminal 6 存在 OS 指令注入漏洞**

JVN 回報 SoftBank Air Terminal 6 存在 OS 指令注入漏洞。

**參考來源:** [JVN: SoftBank製Airターミナル6におけるOSコマンドインジェクションの脆弱性](<https://jvn.jp/jp/JVN64740097>) 

---

📌 **Delta Electronics、WaTai、Guanghong Art 與 Tai Zhi Cloud 揭露安全事件**

iThome 報導 Delta Electronics、WaTai、Guanghong Art 與 Tai Zhi Cloud 已揭露安全事件。

**參考來源:** [大同、和泰、寬宏藝術、台智雲揭露資安事故 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBHRjlTdkNNa2ZFaDhzMjhJOXBYVWtrYldWaVpCeExVTk96eFhfT0xvY290TFd1MGJ5SlZZMDN1Z1drOU85Z1BSWmNMaTFuQQ?oc=5>) 

---

📌 **OMEGA 線上商店漏洞遭濫用，2017 至 2021 年訂單客戶個人資料外洩**

iThome 報導 OMEGA 線上商店漏洞遭濫用，外洩 2017 至 2021 年間下單客戶的個人資料。

**參考來源:** [名錶品牌OMEGA線上商店漏洞被濫用，外洩2017至2021年下單客戶個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9nQWYtVHNvUmJwbGZYZlpvcVBMaEJwdDB2UWZScEowbmlzREpIQm93RVd1U2VQT2tvdDc4bDV4dUhIMTcwMjdxTlVGVlhvZw?oc=5>) 

---

📌 **Drupal 與其他兩個系統的漏洞正被主動利用**

iThome 報導指出，Drupal 與其他兩個系統的漏洞正遭到主動利用。

**參考來源:** [Drupal等3個系統的漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA4aHF5RVRkSlhQaHhPaDQ1UXBxV3NDU3c5SmU4dkRQdVBjajRXLWE4RmJVamY2bFQyVVJfNGYwTnY0SERydGJoaGljV21FUQ?oc=5>) 

---

📌 **Linux 核心權限提升漏洞「Dirty Wrap」存在將近 8 年，Docker 容器可能遭入侵**

iThome 報導，研究人員披露名為 Dirty Wrap 的 Linux 核心權限提升漏洞，編號為 CVE-2026-145930，CVSS 評分為 7.8，該漏洞於 2018 年在 Linux 4.20 中引入，並在 12 月 6 日與 12 月 14 日於包含 6.1.195、6.6.165、6.12.122、6.18.68 與 7.3.9 在內的穩定版本分支中獲修補。kTLS 模組中的漏洞允許本地攻擊者在記憶體中修改快取的唯讀檔案頁面，透過變更 /bin/su 可能取得 root 權限，或在特定環境下從 Docker 容器逃逸至主機。測試確認在 Ubuntu、Debian、RHEL、SLES、openSUSE、Amazon Linux 與 Fedora 上可成功利用，而 RHEL 7.9 與 SLES 12 SP5 未受影響。無法立即修補的系統管理員可暫時封鎖 tls 模組載入，以降低遭利用的風險。

**參考來源:** [Linux核心存在近8年的權限提升漏洞Dirty Wrap，Docker容器恐遭突破 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBQLUFDeE95eks1NjZKOVpCUlU0WTFiZmxKbGVSLWxMajhoNi1pbXVuNmFscGpXRWZ5eEp3SThELTNlZWZJaDc3M1ZlcVItZw?oc=5>) 

---

📌 **研究人員發現 Hugging Face 上的惡意 AI 模型**

Xakep 報導指出，研究人員發現 Hugging Face 上存在惡意 AI 模型。

**參考來源:** [Исследователи нашли вредоносные ИИ-модели на Hugging Face](<https://xakep.ru/2026/12/17/pickle-attacks>) 

---

📌 **日本線上美容諮詢服務遭駭，洩露超過 5,000 筆使用者記錄及 3,000 張圖片**

一家日本線上美容諮詢服務發生安全違規，導致超過 5,000 筆使用者記錄與 3,000 個圖片檔案未經授權曝光。

**參考來源:** [日本高絲線上美容諮詢服務被駭，外洩超過5000筆用戶個資及3000筆影像資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA0aF85cENna0FVcDlJNVJPb1EyalU3MW1oU2o3TDRhZmhfN2x6VEpPQUNBbTBLemdmTUhxc01jcTVwRU1xanBxQUhrXzkzZw?oc=5>) 

---

📌 **EU 對 TikTok 課罰金 19.1 億歐元，認定其成癮設計違反數位服務法**

歐盟對 TikTok 課罰 19.1 億歐元，判定該平台的成癮設計功能違反數位服務法。

**參考來源:** [歐盟認定TikTok成癮性設計違反《數位服務法》，開罰19.1億歐元 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA4MHFpLTFIRlpFTGpNZzZvWTNHU3RwMWNOcUlMOWZHR0hBc1BHLThYRzlqMVJHRXhzclFDTUJkWlhQakJGSENKd0VTaUFGdw?oc=5>) 

---

📌 **安盛調查：僅 10% 大型企業擁有足夠安全措施應對 AI 威脅**

安盛調查顯示，雖然企業正在快速部署人工智慧，但安全防護落後，僅有 10% 的大型企業具備應對 AI 相關威脅的適當措施。

**參考來源:** [企業加速部署AI，資安防護卻未能跟上，Accenture調查僅一成大型企業具備足以因應AI威脅的安全措施 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1pd0lydGZxSG1iTEQzd0pTZFRObEVrTi1FOHJfSmR2ekYwMjJ3LU5LeU1jczlRTUR4MUdKME94bkwyV21NaUhtdzhBQU51dw?oc=5>) 

---

📌 **Cloudflare 报告漏洞利用流量翻倍，并称 2026 年安全展望中超过 70% 的 HTTPS 采用后量子加密**

iThome 报道，Cloudflare 的 2026 年网络安全展望观察到，与漏洞利用相关的流量翻倍，而 HTTPS 的后量子加密采用率超过 70%。

**參考來源:** [回顧2026年網路安全態勢，Cloudflare觀察漏洞利用相關流量占比倍增、HTTPS後量子加密採用率逾7成 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9HSFJCSFlHVzlBNUUxT0h2R3g2RTV3WHpwbmxCN09DMEc1cmctMXIyMWRRSUdfdllYVkt5NU41Z0JGRG04Z0M3SVZpV0c3Zw?oc=5>) 

---

📌 **Microsoft 帮助政府和医疗中心加强受管正式设备和 AI 代理的安全治理**

iThome 报道，Microsoft 正在协助政府机构和医疗中心加强受管正式设备和 AI 代理的安全治理。

**參考來源:** [納管公務設備與 AI Agent，微軟協助政府與醫學中心強化資安治理 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBQRXRqRWoxMndIdzRCXzQ0eTk3YndXemNncFJJc1hfXzRCUS1yc3VOb09FbU1BNzczblNKZEpNNjE4dElYMXhqdm82UQ?oc=5>) 

---

📌 **全球大选后报告**

OpenAI 发布了一份全球大选后报告。

**參考來源:** [Global post-election report](<https://openai.com/index/global-post-election-report>) 

---

📌 **Anna's Archive 創辦人在失去伺服器存取權後宣布可能關閉**

Anna's Archive 創辦人表示，根據 Xakep 的報導，該專案在失去伺服器存取權後很可能會關閉。

**參考來源:** [Создатели Anna’s Archive объявили о вероятном закрытии проекта после потери доступа к серверам](<https://xakep.ru/2026/12/18/anna-s-archive>) 

---

📌 **Cloudforce 與美國新創 XBOW 合作，將 AI 驅動的自主進攻式安全平台引入台灣**

Cloudforce 正式與 XBOW 合作，在台灣引入 AI 驅動的自主進攻式安全平台，iThome 報導。

**參考來源:** [Cloudforce紘瑒科技正式攜手美國資安新創 XBOW，將 AI 驅動自主攻擊性資安平台引進臺灣 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5KWXhNRGlpY0ZwdFVISVMzVm5hMFVNTW5TVkQyZlNKY1VEbjNCWWN3bi1SRGFfZ2xUTFFDWXRMWVVxbXNKV09HMkRCMA?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261218-1-1797648438986 -->
