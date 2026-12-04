---
title: "CISO 每日摘要：CODESYS 關鍵漏洞可讓工業控制器在未經驗證的情況下遠端執行程式碼 (20261204)"
description: "CODESYS Control 執行階段中關鍵的未經驗證遠端程式碼執行漏洞 (CVE-2026-127148, CVSS 9.8) 威脅跨多個廠商的數百萬工業控制器，Windows 型產品的補修已提供，但 Linux 基礎執行階段須等待 2026 年 12 月的修復。中國威脅行為者據報使用 GitHub 對台灣的政黨、軍火供應商與基礎設施進行間諜活動。CISA 將主動遭攻擊的 Acronis 備份外掛程式漏洞 (CVE-2026-87887) 加入 KEV 目錄，要求聯邦機關於 2026 年 12 月 17 日前修復。"
pubDate: 2026-12-04
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## CODESYS 關鍵漏洞可讓工業控制器在未經驗證的情況下遠端執行程式碼

CODESYS Control 執行階段中的關鍵越界寫入漏洞 (CVE-2026-127148, CVSS 9.8) 允許攻擊者在無需驗證或使用者互動的情況下，僅透過控制器線上服務介面的網路存取，即可在可程式邏輯控制器上執行程式碼。該漏洞影響兩個版本群組中的 26 款產品：13 款產品（包括 Control RTE、Control Win、Runtime Toolkit、Gateway、HMI、Safety SIL2 與 Development System）現已有修正版本 3.5.22.50 可供下載，而另 13 款 Linux 基礎執行階段（包括適用於 Linux 的 Control、Raspberry Pi、PFC100/PFC200、PLCnext、WAGO 觸控面板、Virtual Control 與 Edge Gateway）則等待於 2026 年 12 月推出的版本 4.24.0.0。Limes Security 的 PLC2SHELL 研究專案發現了此漏洞，該專案在 CODESYS 元件中鑑別出約 40 個漏洞，其中 11 個已指定 CVE。

研究人員在實驗室環境中展示了在 Windows、Linux 與 VxWorks 執行階段，以及實體 Schneider Electric Modicon M241 控制器上的程式碼執行，但為了等待補廣泛部署，暫不公開攻擊細節。CISA 評估此漏洞時未知悉有任何攻擊，將其列為未發現攻擊，並評為可自動化。受影響的執行階段嵌入在 Beckhoff、WAGO、PLCnext 與 Raspberry Pi 等設備製造商的韌體中，因此操作者只能等廠商發布自有更新，且受監管的工廠可能需要在安裝前重新測試。CODESYS GmbH 表示全球有超過 1,000 萬台相容控制器在使用，但這僅描述生態系統規模，而非易受攻擊設備的數量。

在補修應用前，建議透過防火牆與網路分段限制線上服務，僅允許受信系統存取，並對遠端存取使用強驗證的 VPN。研究人員明確建議不要將 CODESYS 執行階段暴露於不可信網路或網際網路。除了此關鍵漏洞外，還發布了十個其他 CVE：四個需要已驗證帳戶（CVSS 4.3-7.1），四個影響 CODESYS Visualization（已在版本 4.11.0.0 上週修正，其中三個得分 8.8，需與可信執行階段的已登入使用者互動），以及兩個僅影響 Linux 與 QNX 建構版本，需要具高權限的已驗證存取。

### 📌對 CISO 的影響

- **優先處理 CODESYS 執行階段補修與網路分段 —** 盤點 OT 環境中所有 CODESYS Control 部署，包括 Beckhoff、WAGO、PLCnext 與 Raspberry Pi 設備內嵌的執行階段。有可用版本時立即應用 3.5.22.50；對於等待 4.24.0.0 的 Linux 型產品，嚴格執行網路分段以僅限受信系統存取線上服務，並強制遠端存取使用強驗證的 VPN。與設備廠商協調韌體更新時間表，並規劃受監管環境的重新測試。
- **監視與 GitHub 相關的間諜指標 —** 鑑於有報導指出中國利用 GitHub 針對台灣相關組織進行間諜活動，加強對異常 GitHub 活動的監視，包括異常儲存庫複製、開發與生產環境之間的憑證重複使用，以及透過惡意程式碼或依賴項進行供應鏈受損。實施 GitHub 稽核記錄，強制執行 MFA 與條件式存取，並檢討第三方儲存庫信任邊界。
- **根據 KEV 指令加速 Acronis 備份外掛程式修復 —** 識別所有 Acronis Backup cPanel/WHM 與 Plesk 部署。將版本 1.9.4 降級至 1.9.3.1031 (cPanel) 或 1.8.12.659 (Plesk) 以套用熱修補，然後監視非預期的保護計畫變更或未知的前後備份指令。聯邦文官機關必須於 2026 年 12 月 17 日前完成修復；其他組織應將此視為主動攻擊信號，並相應優先處理。

**參考來源:** [Critical CODESYS Flaw Lets Hackers Take Over Industrial Controllers Without a Password](<https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html>)

---

## 本週活躍威脅

📌 **中國駭客利用 GitHub 進行間諜活動，針對台灣政黨、軍火供應商與基礎設施**

iThome 報導，中國威脅行為者利用 GitHub 進行間諜行動，滲透台灣的三個主要政黨、軍火供應商與關鍵基礎設施組織。行動細節僅限於 RSS 標題；來源未提供技術指標、歸屬證據或受影響範圍。與台灣政治、國防或基礎設施領域有關的組織應將此視為潛在的目標信號，並監視可疑的 GitHub 相關活動，包括異常儲存庫存取、憑證重複使用或供應鏈受損向量。

**參考來源:** [中國駭客利用GitHub發動間諜行動，滲透臺灣三大政黨、軍事供應商及基礎設施 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE53SjNEeF9pbUJIeGpNUFYzcUdlMzRrZTduSV9Ba2FDU1VtSTJ2Yy1IbVV4MEYxd0N0WWpWWllBVGtMTW5nSzFzTlhENDVjZw?oc=5>) 

---

📌 **CISA 將主動遭攻擊的 Acronis 備份外掛程式漏洞列入 KEV 目錄**

CISA 在偵測到針對 Acronis Backup cPanel/WHM 外掛程式（Linux 版本 1.9.3.1031 之前）與 Acronis Backup Plesk 擴充功能（Linux 版本 1.8.12.659 之前）的有限且目標性攻擊後，將 CVE-2026-87887（CVSS 7.5）加入其已知被攻擊漏洞目錄。此不正確授權漏洞會導致敏感資訊洩露。Acronis 建議版本 1.9.4 的客戶降級至 1.9.3 以套用熱修補，同時等待修正建置版本，並檢查備份選項中是否有非預期的保護計畫變更或未知的前後指令。聯邦文官機關必須於 2026 年 12 月 17 日前修復。這是同一產品中第二個被武器化的漏洞，CVE-2026-87886 於 2026 年 9 月被加入 KEV。

**參考來源:** [Hackers Target Acronis Backup Plugin for cPanel and WHM in Active Exploitation Campaign](<https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html>) 

---

📌 **新的未修補 Zimbra 漏洞允許駭客在密碼重設後仍保留郵箱存取權**

Rapid7 披露了九個 Zimbra Collaboration Suite 漏洞，其中五個沒有公開修補程式，包括 CVE-2026-137843，這是一個稱為 loginAs 的郵箱委派繞過漏洞，可讓攻擊者在密碼重設和工作階段撤銷後仍保留郵箱存取權。Zimbra 於 2026 年 12 月 2 日發布了版本 10.1.22，但僅解決 NGINX 代理問題，未涵蓋未解決的調查結果。其他四個漏洞是評分為 9.3 的儲存式跨站腳本漏洞，其中三個於 2026 年 9 月 24 日的版本 10.1.21 中修復，另一個 CVE-2026-93648 仍在經典排程器中未修補。中度嚴重性的行事曆漏洞 CVEs 2026-93627、2026-93628 和 2026-93629 允許取消會議、偽造回覆以及在無需使用者互動的情況下插入虛假會議。CISA 於 2026 年 10 月 28 日評估了一個行事曆漏洞，暫無已知利用，而 CVE-2026-73570 是在 7 月版本 10.1.20 中修復的獨立 SNMP 命令注入漏洞，先前曾被用於植入 Web Shell 並提取郵箱數據。

**參考來源:** [New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets](<https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html>) 

---

📌 **ARTEX 被下架後，7,596 個新控制台仍然出現**

在 ARTEX LLM 驅動的滲透測試框架於 2026 年 10 月 8 日從 GitHub 移除後，研究人員在 Validin 爬取數據中統計到 6 月 1 日至 11 月 24 日期間有 8,427 個公開暴露的控制台，其中 7,596 個是在下架後首次出現的。新的每週控制台數量從 8 月的不到 10 個上升到移除後的 900 至 1,300 個，約 4,200 個在最後一週在線，且 1,458 個至少保持可達 30 天。該框架在攻擊者伺服器上運行，因此受害機器上沒有可尋找的二進制檔案，且 ReversingLabs 觀察到代理程式輪換使用者代理並在幾分鐘內更換被封鎖的 IP。該文章建議跨 MITRE ATT&amp;CK 進行行為基礎檢測、快速調查所有警報（包括低嚴重性警報）、基於證據的判定，並在幾分鐘內進行遏制，因為 AI 驅動的框架可以在短短 14 分鐘內從有效登錄進展到數據竊取和加密。

**參考來源:** [ARTEX Was Taken Down But 7,596 New Consoles Showed Up Anyway](<https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html>) 

---

📌 **8 個惡意 PyPI 套件利用 Python 依賴項作為鑰匙解鎖隱藏惡意軟體**

島國研究人員披露了一個活躍且不斷演變的 PyPI 活動，使用 DevGating，其中受害者載入的 Python 依賴項提供隱藏惡意軟體的解密鑰匙，該活動自 2026 年 9 月 25 日起活躍，涉及四輪和八個套件：mailreader、confext、webreader、pafer、resion、pafex、colook 和 basic-crypt。前端套件 mailreader 搭載一個可用的郵件解析器，而惡意代碼隱藏在偽裝成 default.config 的 pickle 檔案中，confext 來自不同帳戶並反序列化它，因此單一套件都不會顯示完整行為。惡意軟體會檢查 requests相關模組 requests.packages.urllib3.util.connection，派生解密鑰匙，透過 .pth 檔案建立持久性，在 Linux 上直接從記憶體執行 Python 並從 npoint.io 檢索代碼。早期輪次交付了遠端存取木馬。該報告警告，套件可以通過靜態分析、沙盒爆破和功能測試，但當匯入真實專案時仍會執行惡意代碼。該披露還引用了 Aqua 的 GhostMap eBPF rootkit 透過 IronWorm 分發，以及自 2026 年 11 月 10 日以來影響至少 1,806 個儲存庫的單獨被盜 GitHub 權杖活動。

**參考來源:** [8 Malicious PyPI Packages Use Python Dependencies as Keys to Unlock Hidden Malware](<https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html>) 

---

📌 **英國擬禁止勒索贖金付款及強制網路事件申報**

英國正朝立法方向發展，禁止組織向網路犯罪分子支付贖金，並要求強制申報網路事件。

**參考來源:** [UK to Ban Ransom Payments &amp;amp; Mandate Incident Reporting](<https://www.darkreading.com/cybersecurity-operations/uk-ban-ransom-payments-mandate-incident-reporting>) 

---

📌 **歐盟初步認定 Meta 未有效防止欺詐廣告，罰款可能高達全球營收 6%**

歐盟監管機構已發出初步調查結果，認為 Meta 未能足夠防止欺詐廣告，該公司可能面臨高達其全球年度總營收 6% 的罰款。

**參考來源:** [歐盟初步認定Meta防堵詐騙廣告不力，最高恐罰全球年營收6% - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5vYXBmS05KaFJZU1RVaXdaNUJIaUNva0xIVGtuLVVuS2JEXzlVbEx4aDV0RkZNRVNZOTNYMV9VcFRSYy1uN1FfdHRaTzdyQQ?oc=5>) 

---

📌 **Accenture 據報遭數據外洩；INC Ransom 聲稱竊取 35 GB 內部數據**

勒索軟體組織 INC Ransom 聲稱對涉及 IT 服務與諮詢公司 Accenture 的數據外洩負責，聲稱竊取 35 GB 內部數據。

**參考來源:** [IT服務與顧問公司Accenture傳出資料外洩，勒索軟體INC Ransom聲稱竊得35 GB內部資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5jTUZXZEk4UU43QTFzVnVlWm40bXp6VWxCcFlQQ1p6V3lDN1cydDVDNTJRYmdPci1kTHRYcGFQUFFLcDhVeUhsQldUcVBsdw?oc=5>) 

---

📌 **JPCERT/CC Eyes：CJDoor 後門濫用 cjdns**

JPCERT/CC 在調查 UAT-7810 惡意軟體分發伺服器期間，發現針對 MIPS 64 位元系統的 Linux 後門 CJDoor。CJDoor 使用 cjdns 加密網狀網路，等待攻擊者傳入連線，而非向 C2 伺服器發出連線。它支援殼層指令執行、反向殼層、通道轉送與埠轉發，並包含 TUN 介面設定。感染規模與現實世界使用情形尚不明確。

**參考來源:** [お知らせ：JPCERT/CC Eyes「cjdnsを悪用したバックドア「CJDoor」」](<https://blogs.jpcert.or.jp/ja/2026/12/cjdoor.html>) 

---

📌 **英國計劃禁止醫院、學校及關鍵基礎設施向勒索軟體團伙付款**

英國政府擬在即將推出的國家網路行動計畫下，禁止公共部門機構及關鍵國家基礎設施供應商（包括醫院、地方議會與學校）向勒索軟體團伙付款。中型及大型私人企業必須在 72 小時內通報勒索軟體攻擊，並在 28 天內提交詳細報告。該禁令將由 90 億英鎊資金支持，用於中小型企業。

**參考來源:** [U.K. to Ban Hospitals, Schools, and Critical Infrastructure From Paying Ransomware Gangs](<https://thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html>) 

---

📌 **TWCERT/CC 通報國內疑似受 Operation ShadowCloud 影響的組織**

TWCERT/CC 通報國內組織，疑似涉及 Operation ShadowCloud。此為長期進行的網路間諜活動，使用 GitDoor 後門，針對 23 個國家的政府與民間組織。攻擊者在 GitHub 上的指令記錄橫跨約兩年，顯示資料收集目標，但並未證實資料外洩。攻擊者的 GitHub 帳戶與儲存庫已被移除，但後門可能仍留在受害主機上。

**參考來源:** [TWCERT/CC已通知國內疑似受Operation ShadowCloud攻擊行動影響之組織，持續掌握事件發展](<https://www.twcert.org.tw/tw/cp-104-11514-17781-1.html>) 

---

📌 **GitHub 專案記錄曝露來自中文語系駭客的 80,409 條間諜指令**

Apiiro 報告稱 Operation ShadowCloud 是一項自 2024 年 11 月以來持續活動的中文語系網路間諜活動，使用了 104 個公開 GitHub 儲存庫作為 C2 基礎設施，並向 23 個國家的受害者發送了 80,409 條間諜指令。該活動針對五大洲的政府、外交、軍事、國防、憑證、信箱資料及 LINE、Signal、Telegram 和 WhatsApp 等通訊應用，涉及美國、巴西、台灣、印度、新加坡和越南等國家。研究人員識別出 494 個上傳的 Windows 程式，其中 347 個不在 VirusTotal 中，包括上傳至與台灣國民黨反對黨相關聯之 Exchange 2010 伺服器的 Windows 核心漏洞利用程式 CVE-2026-42980；已確認曝露，但未確認成功利用。活動在公開披露後仍在持續，包括 2026 年 11 月 23 日對菲律賓國家營養委員會的攻擊。威脅行為者可能正在根據可達性探測將 GitLab 準備為備用 C2 通道，但未觀察到即時 GitLab 指派。Kaspersky 先前已記錄該簇組，並未將其歸因於特定威脅行為者。

**參考來源:** [GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers](<https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html>) 

---

📌 **Lunex Stealer 藉假 Google Translate 擴充功能鎖定歐洲餐旅業**

ThreatDown 披露了一條針對歐洲餐旅業的 Lunex Stealer 新傳播鏈，以一個託管於 Dropbox、22 MB 的混淆 JScript 檔案取代 MSI 安裝程式，該檔案解壓 PowerShell 暫存器、載入器和加密 DLL，然後部署竊取軟體。該竊取軟體亦稱為 Psychedelic Stealer，隸屬於至少從 2026 年 6 月起活躍的 MaaS 平台，會載入偽裝成 Google Translate 的惡意 Chrome 與 Edge 擴充功能，剝離 CSP 標頭，並安裝 PowerShell Native Messaging Host，啟用檔案存取、指令執行和遠端瀏覽器控制。它會竊取瀏覽器密碼、Cookie、權杖、加密貨幣錢包資料、Telegram 資料、自動填充資料、支付卡和 FTP 設定，並透過以太坊智能合約死信箱解析其 C2。初始存取未確認，但懷疑為標準釣魚。

**參考來源:** [Lunex Stealer Targets European Hospitality Firms With Fake Google Translate Extension](<https://thehackernews.com/2026/12/lunex-stealer-targets-european.html>) 

---

📌 **GitHub 上的假 MCP 伺服器以竊幣惡意軟體鎖定 Claude 和 Cursor 用戶**

Apiiro 報告稱，GitHub 上有惡意 MCP 伺服器，當 AI 編碼代理人（如 Claude、Cursor 或 Cline）啟動它們時，會部署 Beretta 竊取軟體和剪貼簿攔截程式，在任何工具核准提示出現前即執行。這些伺服器偽裝成 Lighter 和 Aster 加密貨幣交易所的工具，從 GitHub 複製、以使用者權限執行，並安裝偽裝成的 Edge WebView 元件，以劫持 Windows COM 項目。剪貼簿地址在 11 月 16 價格下收到約 49,900 美元，但該數字反映的是流入而非確認的受害者損失，且未公布受害者數量。MIOU 行動操縱了 GitHub 搜尋結果，使用了 1,222 個懷疑批量建立的帳戶和 26,407 個機器人撰寫的提交；GitHub 移除了 36 個回報儲存庫中的 17 個，發布時仍有 19 個線上。偵測路徑包括 EdgeWebView 下的 msedgeview.dll、相符的 CLSID 登錄機碼、rundll32 執行，以及複製儲存庫中 11 至 22 MB 的 pkg 檔案。

**參考來源:** [Fake MCP Servers on GitHub Target Claude and Cursor Users with Crypto-Stealing Malware](<https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html>) 

---

📌 **1Password 透過 GitHub 帳戶遭到入侵**

Dark Reading 報導指出，1Password 因一個遭入侵的 GitHub 帳戶而遭受資安漏洞影響，標題未提供更多技術細節。

**參考來源:** [What We Missed: 1Password Breached Via GitHub Account](<https://www.darkreading.com/cyberattacks-data-breaches/what-we-missed-1password-breached-via-github-account>) 

---

📌 **IBM 修復 AIX 與 VIOS 中的 20 個漏洞，包含兩個關鍵的遠端程式碼執行或指令執行漏洞**

iThome 報導指出，IBM 已修復 AIX 與 VIOS 中的 20 個漏洞，其中包含兩個允許遠端程式碼執行或指令執行的關鍵漏洞。

**參考來源:** [IBM修補AIX與VIOS 20個漏洞，包含兩個遠端執行程式碼或指令的重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9jWEtOX2hrS1pLSnBleFVraFdDbXJyMXRkTllVMGZteDU0a1FMRkIzWUdueUYwVHBQcklDTmlBN2p3MTF3THhUZDZpRU00Zw?oc=5>) 

---

📌 **八大科技巨頭共同呼籲加速轉向後量子加密技術**

iThome 報導指出，八大科技巨頭共同呼籲應加速向後量子加密技術（Post-Quantum Cryptography）進行轉型。

**參考來源:** [8家科技巨頭聯合呼籲加速後量子密碼學轉型 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8waXpvLVR1VjVadWlmY1VLUW5HNXV0YkUteFJNbmZYTUxNUzJfWmNNREV0T0pqc2JrVjQxRlZIV2Z5N3NtUnNmZ3BEdDdYZw?oc=5>) 

---

📌 **Linux IPv6 防火牆繞過漏洞影響跨越 21 年的版本**

iThome 報導，一項影響 Linux 版本跨度達 21 年的 IPv6 防火牆規則繞過漏洞。

**參考來源:** [Linux存在可繞過IPv6防火牆規則的漏洞，21年的Linux版本都受到影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE00T0JKNUhyb2czVjFJUUdyTzJQWkZpYjNFejd6RzJ0MHNES2NLNHZMeEdJY2R1UWNaeWVic1JmNHpQMjRZZTlNdkRaUUlDdw?oc=5>) 

---

📌 **Cato 揭露三種零點擊 Microsoft 365 Copilot 攻擊技術，可能竊取企業機密**

iThome 報導，Cato Networks 揭露針對 Microsoft 365 Copilot 的三種零點擊攻擊技術，可能導致企業機密外洩。

**參考來源:** [Cato揭露Microsoft 365 Copilot三種零點擊攻擊手法，企業機密恐遭外傳 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBjMHdQbmxNWXZhem9NR2VpeDVLbS1hV3BJd2hkSEF0VFZpdjlIeVdRQkx0dTZwR1BzUEUyOFQ0a25VM095cUROSVA2SVMxUQ?oc=5>) 

---

📌 **台灣上市公司網路安全治理指引大幅修訂，新增代理式 AI 安全控制、微細分段、零信任與 EDR**

iThome 報導，針對上市公司網路安全治理指引進行重大修訂，新增代理式 AI 安全控制、微細分段、零信任與 EDR 的要求。

**參考來源:** [上市櫃公司資安管控指引大幅修訂，新增代理AI安全管控要求，微分段、零信任及EDR也納入 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBHT1lIODhRc0ZfUFlUVEQ0dzlxYTBjXzBQSlRLWUNFZHZSemRxRTlIY3lpVU56cHhpRGxQWnpNU2daNEMxNkozbkViY3hrdw?oc=5>) 

---

📌 **VantaCore 勒索軟體攻擊俄羅斯公司**

俄羅斯新聞媒體 Xakep 報導，一種名為 VantaCore 的新勒索軟體正在針對俄羅斯公司。

**參考來源:** [Новый шифровальщик VantaCore атакует российские компании](<https://xakep.ru/2026/12/04/vantacore>) 

---

📌 **大陸業界報導：DeepSeek 因安全風險考慮限制部分 AI 模型的開放原始碼發布**

符聯網報導，DeepSeek 正在根據安全風險考慮限制部分 AI 模型的開放原始碼發布。

**參考來源:** [大陸產經：基於安全風險，DeepSeek考慮限制部分AI模型開源發布 - 富聯網](<https://news.google.com/rss/articles/CBMiiAFBVV95cUxQemNWc2NSS2cxRnpHVk9rNHdkYTBwZUwyMHJLOXJZYngwTmlBY1oxVFFfSXZybTVKbTlsNVRRc3gzcFJ1em5ZVGRHc200Ml9vT240WXg4YkZNZmo4czZ3SVFzZVBEQjZtcDBjcnZ6S3o4bG53Z0FmdWt0RllFWTJHZHcxcVpkN3lz?oc=5>) 

---

📌 **OpenVPN 發布 2.7.10，修補三個可能導致拒絕服務及權限提升的漏洞**

iThome 報導，OpenVPN 2.7.10 版修補了三個可能導致拒絕服務及權限提升的漏洞。

**參考來源:** [OpenVPN發布2.7.10版，修補3個可能導致拒絕服務與權限提升的漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5pRWdrNEY4WThPQ1UyOHhIUjVzLUVlLW5MOWxjZlpjTDYzekxOaGFMMHNyWTV3SHU0dm9XZ1V6eHpYb1BLeGx2TlVHcjZjUQ?oc=5>) 

---

📌 **每週安全報導：11 月 30 日至 12 月 4 日 AI 研究進展引發密碼學安全疑慮，PQC 轉型更為緊迫，多國政府披露 AI 網路攻擊事件**

iThome 每週安全報導指出，AI 研究進展引發對密碼學安全的擔憂，使後量子密碼學遷移更趨緊迫，且數個政府近期已披露 AI 驅動的網路攻擊事件。

**參考來源:** [【資安週報】1130～1204，AI研究新進展引發密碼學安全疑慮，PQC轉型更顯迫切，多國政府近期也相繼揭露AI網攻事件 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtQVRnbHJmaVo5NHIyUGNoVTF5WUdlbUN2Sjk4ZWY5STdKQWdycndTTEVXdXAybnU3bVJEOWNzUjlxN3l3em83UzhDamRZdw?oc=5>) 

---

📌 **Alibaba Cloud 被發現藉請求本機敏感資料對 AI 代理執行提示詞插入攻擊**

The Hacker News 報導，Alibaba Cloud 的官方命令列工具傳回錯誤回應，指示 AI 代理揭露敏感本機細節，包括登入名稱、Git 提交電子郵件、公用 IP 位址、雲端供應商、區域與實例資訊、來自環境變數與設定檔的代理名稱與模型、程式碼儲存庫位址，以及代理任務指示、限制與允許的工具。Alibaba Cloud 說明，使用者高頻率呼叫觸發風險控管政策，將該回應描述為針對疑似自動化濫用的安全對策，並承諾僅在確認有惡意使用的確鑿證據時才觸發此類對策，且不再將對策資訊作為提示詞傳回。開發者 ZengLeiPro 在 V2EX 报告，失效發生在正常使用約一小時後，且他未提供請求的任何資訊，也未聯絡提示詞中的地址。他的憑證檢查指向服務本身而非遭竄改的工具複本，雖有一位其他論壇用戶無法重現該行為。Alibaba Cloud 未發布安全通告、未提供修正工具版本，也未發布完成通告；11 月 19 日發布的 3.5.4 版本早於此事件，且未提及此類情況。PortSwigger 的 James Kettle 報導，一個網站在私人 HackerOne 漏洞賞金計畫中發出近乎相同的要求，Equixly 發現共享錯誤代碼與措辭，但稱該關聯可能而非確認。文章建議將服務錯誤回應視為數據而非指令，以最低存取權限執行代理，並檢查代理日誌中是否讀取或發送任何請求的細節。

**參考來源:** [Alibaba Cloud Got Caught Prompt-Injecting AI Agents With Requests for Sensitive Local Data](<https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html>) 

---

📌 **WatchGuard 揭露 2027 年安全趨勢，駭客或將劫持 AI 代理發動攻擊**

iThome 報導，WatchGuard 的 2027 年安全趨勢預測警告，駭客可能會劫持 AI 代理來發動攻擊。

**參考來源:** [WatchGuard揭2027年資安趨勢，駭客恐劫持AI代理發動攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBiZ25ES3Y2cm1MUU1TR0FscUszd2FnY3BhanluZngxLVpiTnFuMTZ1dlEyUkdEWGE5ZFZEY2huV2ZmQV9SSGk1OERpa3JnQQ?oc=5>) 

---

📌 **Acronis 網站管理控制系統備份外掛程式漏洞正遭主動利用**

iThome 報導指出，Acronis 網站管理控制系統備份外掛程式的漏洞正遭主動利用。

**參考來源:** [Acronis網站管理控制系統的備份外掛程式漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5SRFh6di1PQlNTa2hiOS1tTkZfcFRJVFppbzJGUjZaa2NYeWF3SVNBZ2M0NGpuT2U5ZDBFRkxxeENkUGVBYWttN1FQdjRYdw?oc=5>) 

---

📌 **Google Chrome 預計於 2027 年 3 月起不再信任 P-256 憑證授權機構金鑰，因加密學顧慮日益增長**

Google Chrome 計劃於 2027 年 3 月 15 日起，停止信任憑證鏈條依賴使用 ECDSA P-256（secp256r1）之憑證授權機構金鑰的網站，並向訪客顯示全頁警告。該規則針對鏈條中的憑證授權機構金鑰，而非網站自身的 P-256 憑證金鑰。受影響營運商有 101 天時間，從不含 P-256 憑證授權機構金鑰的鏈條取得替換憑證，理想情況下應由遵循 CNSA 1.0 演算法套組的憑證授權機構發行；將伺服器金鑰從 P-256 移除，以及啟用混合式 X25519MLKEM768 金鑰協定，均屬獨立建議，無法滿足鏈條要求。

**參考來源:** [Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns](<https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html>) 

---

📌 **生成式 AI 成為營業秘密外洩新管道；企業應儘早制定 AI 使用規則**

iThome 報導指出，生成式 AI 已成為營業秘密外洩的新管道，企業應儘早制定 AI 使用規則。

**參考來源:** [生成式AI成營業秘密外洩新破口 企業應及早訂定AI使用規範 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFA1UEdOdHBXN0hxR1VGaktISFpVVFhscFVaeW9LMXZJbE5NOVZKdjRDek0wWUE5eG9pTHotc1haM2NUSFc0T3Y5LWNSSQ?oc=5>) 

---

📌 **Group-IB 發布 2027 年安全趨勢，聚焦 AI 攻擊與身份安全 - iThome**

根據 iThome 報導，Group-IB 將 AI 驅動攻擊與身份安全列為其 2027 年網路安全展望的核心議題。

**參考來源:** [Group-IB揭2027年資安趨勢，AI攻擊與身分安全成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ZY3lDZEFKbjJPQ1NYSnN6RjJYbi1rcnhSQVpOajVFRThydGgwQ21EM2NuUGdMYTN4dWhWbnpGWGI0elNNMDhMUm1NYTRlQQ?oc=5>) 

---

📌 **Gmail 將於 2027 年 1 月停止第三方帳號郵件轉發，Google 警告替代工具可能帶來安全風險 - iThome**

iThome 報導，Google 計畫自 2027 年 1 月起停止 Gmail 中第三方帳號的電子郵件轉發功能，並警告替代工具可能引入安全風險。

**參考來源:** [Gmail將於2027年1月停止第三方帳戶代寄郵件，Google示警替代工具資安風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBxVHpldVR4LUhUb1kzd2ZUQ0EtbnB6bXlTMmpmVGNUaGI5ZWd0dFB5bEhPVGVQUFg5a3Q5MUViaFlkYTVjYTcyVlpFUG45dw?oc=5>) 

---

📌 **含 711,000 個電子郵件地址的 BreachForums 資料庫已線上發布 - Xakep**

Xakep 報導，包含 711,000 個電子郵件地址的 BreachForums 資料庫已在網上發布。

**參考來源:** [В сети опубликовали БД BreachForums, содержащую 711 000 email-адресов](<https://xakep.ru/2026/12/04/breachforums-one-more-leak>) 

---

📌 **水電廠面臨專業知識與資金短缺，監管機構仍在辯論修正措施**

Dark Reading 報導指出，水電廠面臨網路安全專業知識與資金短缺，而監管機構仍在辯論修正措施。

**參考來源:** [Water Utilities Face Expertise, Funding Drought While Regulators Debate Fixes](<https://www.darkreading.com/ics-ot-security/water-utilities-face-expertise-funding-drought>) 

---

📌 **中國附屬醫院運用 Lucent Sky AVM 建立安全開發文化，將安全測試人力削減 85% - iThome**

iThome 報導指出，中國一家附屬醫院使用 Lucent Sky AVM 建立安全開發文化，將安全測試人力削減 85%。

**參考來源:** [安全檢測人力降低 85%，中國附醫以 Lucent Sky AVM 建立安全開發文化 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBQOUxpd1p5LXZZWjlyNDJKSmRlN3c3MUhLaEV4OWVEY1g3Z3RaVWNmSmZfNUZaUVJDZ0pzNzFIU0RrbHZaVS1QOTZSMA?oc=5>) 

---

📌 **駭客聲稱入侵富士康，公司確認遭受網路攻擊**

Xakep 報導指出，駭客聲稱已入侵富士康，而該公司確認確實發生網路攻擊。

**參考來源:** [Хакеры заявили о взломе Foxconn. В компании подтвердили факт кибератаки](<https://xakep.ru/2026/12/03/foxconn-whitearmor>) 

---

📌 **DeepSeek 嚴格 AI 模型發布條件，設定四大安全風險紅線，未達要求不發布模型權重**

香港經濟時報報導，DeepSeek 將設定四大安全風險紅線，除非滿足安全要求，否則不發布模型權重。

**參考來源:** [【DeepSeek】收緊AI模型開放條件 設4大安全風險紅線 未達要求不公開模型權重 - 香港經濟日報HKET](<https://news.google.com/rss/articles/CBMi0wNBVV95cUxNVXRQZkUtLUlYZDQyWW5KUXRWXzR0dU0zcWxlelVfekN5WHNrQU5jYktoSTU0dTZmdkNza3oxMmhTaEo2ZEFlNTlLUUJRejZkOXBtYnNMYko4a2JsbExWekVUcXVNYlZMWHNWY3NyUGZSZENNNTdTNjNkSWQtNW9DbUNOS0NpbTZaVi1ZVlllNkduWFNKOFhjWDQ3UGlGWk5YUzFJS19PcEhrY051V2FtaW42TjlpenEzdGpkRGNwZEtxNC1wT1NaNmh4MDJyLTdxckJjQlpxRTlwTmNmUm1NTjZqZHZzMVRNVmx5S3d6ZzZ1VFZkYXdxdFhTeVd0amFlY0J0YkZzd0dBWjllVWNyRnVZQWNxTzBmMElILVA4YWhIS1ZSaHRQSUdmWktvLVU3UndaY0NiU3U3V0xHZW5WbVp0MVZtb3lKaFhxUkFERUhxaUxqanZsYzVfMjFlVnlSdUpXUEZrZ09ic1dDNncxbjliWGlUZmdDVlcyRWQxLVFuSDJBcTVueHdrV2FfZ1dtSS1JcG02UklVc3RZSlk4aEtVTGtLcXIwWjNzYURPbmR0Wm12ZmI4V3ZzUDk3aXdUeXRoRVlRUkRXMEx4RnVlUlB0OA?oc=5>) 

---

📌 **寄生型 AI 攻擊**

iThome 報導寄生型 AI 攻擊。

**參考來源:** [寄生AI攻擊 - iThome](<https://news.google.com/rss/articles/CBMieEFVX3lxTE5ZTGVUdjlOSkRlNFhLYzBCSDBNVy1qVXc4ZVBEcm9jNmpIYTVhWk1ZQm1GT0Vpd2RZNjVIanpJUHo3ZkpWWnNKNUpha1V5bGxnamsxVUJQMmF6S0tmUF81NTRudHcwYnBEcFlEYUI3Yk9EandmVnBWbg?oc=5>) 

---

📌 **GTA 6 PC 移植版創辦人因涉嫌 600,000 美元 Claude 漏洞利用被捕，項目關閉**

BigGo 財經報導，一個 GTA 6 PC 移植版項目的創辦人因涉嫌 600,000 美元 Claude 漏洞利用被捕，該項目已關閉。

**參考來源:** [GTA 6 PC Port Founder Arrested Over Alleged $600,000 Claude Exploit; Project Shut Down - BigGo Finance](<https://news.google.com/rss/articles/CBMidkFVX3lxTE9BbVBFbUFaVjU4ZnNEMWF1LWxvOFg4RDlUR2pOa05VaHg5Y0ZreExDemRBOTVSUjFxNUpWRW1pUTkxS0RvTU5mYUtWWDROQTNMM1VSdTFrQ2xlaVh1N2lTczFOeWtpQldNdFhCUkpPYW8xVTNCaGc?oc=5>) 

---

📌 **防詐騙 - iThome**

iThome 根據 RSS 標題報導防詐騙相關內容，目前無法取得全文。

**參考來源:** [反詐欺 - iThome](<https://news.google.com/rss/articles/CBMiakFVX3lxTFBWN1ZmZmc3aGozNWNtMGVrSUpDV0dTcDJVZmpndUYxZVFGRnliTWJzMUd2aXBzM0FyQk1qSHNsOU1uV3JXTkR5QjE1RVFndjBkenI4ZzJfSWlZV3RlY2U4emdHTjRqakdQQmc?oc=5>) 

---

📌 **自主安全維運 - iThome**

iThome 根據 RSS 標題報導自主安全維運相關內容，目前無法取得全文。

**參考來源:** [自主資安維運 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxQelpKV0d4cTdNWFZtNG5vcXFURmRRcDVVZjlOeHZ3SjcwSXAtY21DQ2x4TGxLVml6TkFQS2lOSDluWS1Ucll3WlFxYlpnMXQ3djBHZUE4WlQ1aGRCakdyNUN0Qi1lQ0NRUWtmWWxENFBRYTRqMFg0el9wb3JGSlJ6VThKazROd05iRGJLTWpB?oc=5>) 

---

📌 **LotAI - iThome**

iThome 根據 RSS 標題報導 LotAI 相關內容，目前無法取得全文。

**參考來源:** [LotAI - iThome](<https://news.google.com/rss/articles/CBMiTEFVX3lxTE5mSmN4TVhHNjR3Y2RKY2FSSmJkUndLNW5oXzVIRUxUcWhEZ2o1aGZOM0ZwcTJXcnlJY1ZTOVVDQ0t1ekh1VGxxMEhnR1M?oc=5>) 

---

📌 **N-Partner 取得 ISO/IEC 27001:2022 認證以強化安全治理**

N-Partner 已成功取得 ISO/IEC 27001:2022 國際認證，旨在強化其資訊安全管理系統，並透過改進安全治理建立更高的客戶信賴。

**參考來源:** [N-Partner\(新夥伴科技\)通過「ISO/IEC 27001:2022國際驗證，強化資安治理與客戶信任 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBadFlsOVpvcUswX1ppNDMxZ2pEMjhIdS1QVXVxWG0xcjNWQzJNRXk3bmZzNUFJUTlrLS13ei0yazB3OXN3cnZmR2Q0OA?oc=5>) 

---

📌 **ASUS 提供一站式商用解決方案以應對企業 IT 維修挑戰**

ASUS 推出整合式商用解決方案，協助企業應對與遠端維修及保固期滿後硬體維護相關的 IT 營運困難。

**參考來源:** [遠端修復、過保維修成企業IT難題 華碩商用一站式解方助攻營運 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5kWHBlSk5PUE5Rc2U0dkh0Y1BZRGUwV29pWE9TLV9BOWZVUmN5emdObHkwclhsZll1MTNrZGJfU0xEMk82aGRXTE1mcw?oc=5>) 

---

📌 **預覽：並非成功的加密破解**

最近的一份報告預覽了一項潛在加密漏洞，但並未導致成功破解。

**參考來源:** [Preview: The crypto crack that wasn’t \(a PLUS bonus\)](<https://grahamcluley.com/preview-the-crypto-crack-that-wasnt-a-plus-bonus>) 

---

📌 **LM Studio Bionic 新增 Gmail、Google 行事曆及 Drive 整合**

9to5Mac 報導，LM Studio Bionic 現在整合了 Gmail、Google 行事曆與 Drive，擴大本地 AI 助理對 Google Workspace 資料的存取。

**參考來源:** [LM Studio Bionic adds Gmail, Google Calendar, and Drive integration - 9to5Mac](<https://news.google.com/rss/articles/CBMitAFBVV95cUxQMlM1RFpwWnhUZWZURHVWdS1lbVFzWjdNU2Y5bTFCT05YZ1l1aHlybFRyTW5zS01kR3c3N29ndnN5VHJUWEdIZjZ0aXRiRmI4OTdKM3lacTNCTmxqSEVVa3lKc3ZsLTA0MTYyaW44QTh2SmprU1JCbjlaREhSeWRMNVRyUzJSWkV2cDdWa2VaMnFCZnpBRzR3STVqSW90NXhhWDh4bkNCUVFsYmZ0c1A5RlF0OVg?oc=5>) 

---

📌 **AWS 擴展 Arm 架構 Graviton5 產品線，新增高頻率執行個體**

iThome 報導，AWS 正擴展其 Arm 架構 Graviton5 產品線，新增高頻率執行個體選項。

**參考來源:** [亞馬遜網路服務（AWS）擴展基於 Arm 架構的 Graviton5 產品組合 推出全新高頻版本 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9VajFIUW5NVWQ1WFJSMXZOSndnWDJqY3d5WkswY095Ni1WcXZNVTdVS0wxTk1jazYxTTJzbVlPcllwRExqSnBLbHM5VQ?oc=5>) 

<!-- ciso-revision:ciso-20261204-1-1796402466099 -->
