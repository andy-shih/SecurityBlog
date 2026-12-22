---
title: "CISO 每日摘要：SonicWall SMA 1000 認證繞過漏洞 CVE-2026-152654 與疑似利用嘗試 (20261222)"
description: "三項關鍵基礎設施漏洞正在積極處理中：SonicWall SMA 1000 認證繞過並有疑似利用嘗試、Apple iOS 零日漏洞與針對性間諜軟體行動相關，以及一項 13 年歷史的 OpenWrt 路由器漏洞，可啟用預驗證根層存取。每項漏洞皆影響廣泛部署的網路或端點資產，需要緊急修補或補償控制措施。"
pubDate: 2026-12-22
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## SonicWall SMA 1000 認證繞過漏洞 CVE-2026-152654 與疑似利用嘗試

SonicWall 揭露影響 SMA 1000 系列管理 REST API 的嚴重認證繞過漏洞（CVE-2026-152654，CVSS 9.8），受影響韌體為 SMA 6210、7210 與 8200v 設備上的 12.4.x。未經驗證的攻擊者若可連線至管理介面，即可讀取設備組態並修改安全性設定；若 SSH（TCP 22）也可連線，則可能無需憑證或使用者互動即取得底層 OS 控制權。

SonicWall 指出截至 2026 年 12 月 18 日收到疑似利用嘗試的跡象，但尚未驗證任何確認的客戶遭入侵事件。廠商發布平台修補程式 12.4.3-04052 以修復該缺陷，並敦促立即更新韌體。

對無法立即修補的組織，SonicWall 建議透過上游防火牆或 ACL 將管理介面 TCP 8443 僅限制在受信的系統管理網路，完全封鎖 SSH TCP 22 或僅限特定系統管理員 IP，且不得僅依賴設備本身的 SSH 存取控制，因為成功利用後攻擊者可能修改這些設定。

### 📌對 CISO 的影響

- **優先處理 SonicWall SMA 1000 修補與網路隔離 —** 立即將韌體 12.4.3-04052 應用於所有 SMA 6210、7210 與 8200v 設備。若無法立即修補，請透過上游防火牆規則強制管理介面 TCP 8443 僅限於已知系統管理子網路，並封鎖或嚴格限制 SSH TCP 22，因為設備本身的控制在利用後可能被繞過。
- **跨艦隊部署 Apple iOS/iPadOS/macOS 27.3.1 更新 —** 鑑於 CVE-2026-145459 疑似在針對公民社會的針對性攻擊中被利用，請立即將 27.3.1 更新推廣至所有受管理的 Apple 裝置。優先處理高風險使用者（高層主管、法律、人力資源、出差人員），並透過 MDM 合規性報告驗證安裝情況。
- **稽核並升級 OT 與分支網路中的 OpenWrt 部署 —** 盤點所有 OpenWrt 裝置，特別是營運技術與分支辦公室環境。升級至 25.12.7 或更高版本，或採取緩解措施：透過防火牆將 LuCI/uhttpd 存取僅限於受信的管理網路，在不需要時停用 uhttpd，並僅透過 SSH 管理。請注意，24.10 與更舊版本已終止支援，將不會獲得修補。

**參考來源:** [SonicWall SMA 1000管理API存在重大身分驗證繞過漏洞，已出現嘗試利用活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wTXpwSHRMLTJiLWxxZkNac2lIanJkcU5BUzk3ajlhTnRGM3hFTGxIdVVKdmdkaWZfVGp1VnRTV3JoaWNvbzFGMnRUTDF2UQ?oc=5>)

---

## 本週活躍威脅

📌 **Apple 修補 iPhone 零日漏洞 CVE-2026-145459 疑遭針對性間諜軟體攻擊**

Apple 發布 iOS 27.3.1、iPadOS 27.3.1、macOS Golden Gate 27.3.1 與 Safari 27.3.1，修復三項漏洞，其中包含 MobileBackup 中的 CVE-2026-145459（CVSS 7.0），該漏洞可能透過備份處理期間的惡意構造 SQLite 資料庫允許任意程式碼執行；Apple 指出該漏洞可能已在針對 iOS 27.3 之前版本特定標的個人的極高階攻擊中被利用，發現者分別為 OpenAI 的 Maddie Stone 與 Citizen Lab 的 Bill Marczak，顯示可能涉及僱傭兵間諜軟體活動。

**參考來源:** [Apple Patches iPhone Zero-Day Vulnerability Suspected of Exploitation in Targeted Attacks](<https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html>) 

---

📌 **OpenWrt 修復 13 年歷史的 uhttpd 漏洞，允許預驗證根層命令執行**

OpenWrt 25.12.7 修補 uhttpd 網頁伺服器 /ubus 端點中的嚴重漏洞（GHSA-788h-w5m4-j5xv，CVSS 9.8），該漏洞允許受影響組建上未經驗證的根層命令執行；該缺陷可追溯至 2013 年，被 LuCI 網頁介面使用的 uhttpd-mod-ubus 所含，雖然預設防火牆規則會封鎖來自網際網路的網頁介面存取，但區域網路攻擊者或獲授權存取者仍可利用，且已在某一架構上展示利用程式，其他組建則被認為可能可利用。

**參考來源:** [OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access](<https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html>) 

---

📌 **Ivanti 在攻擊者使用被盗憑證存取 Microsoft 365 後將雲端 IT 服務管理下線**

Ivanti 於 2026 年 12 月 20 日暫停其雲端託管的 IT 服務管理（ITSM）服務，此前攻擊者存取客戶共享的整合憑證資料庫，並利用其登入 Microsoft 365 環境。這些憑證屬於將託管服務台連接至客戶電子郵件和目錄系統的應用程式整合，可讓攻擊者在無需使用者密碼或多因素驗證的情況下以應用程式身分進行驗證。安全夥伴 Nomios 從 12 月 19 日起偵測到濫用情況，觀察到與 Ivanti 整合相關的 Microsoft Entra 應用程式出現成功和失敗的登入，隨後是針對現有應用程式權限內目錄資料的 Microsoft Graph 要求。Ivanti 報告稱僅少數客戶可能受影響，並已直接聯繫他們；資料是否遭到外洩尚未確認。暫停服務是在包含全球 VPN 中斷和區域環境鎖定在內的四天中斷期間之後進行。Microsoft 將此行動追蹤為 Storm-3429，指出攻擊者使用應用程式憑證進行偵察、信箱搜尋和持續存取，並評估使用代理人驅動的 AI 進攻框架。Ivanti 和 Nomios 建議客戶清查並輪換所有共享整合密鑰，從 12 月 17 日開始搜尋異常應用程式登入和 Graph 活動，將應用程式權限縮減為最低必要權限，保留日誌，並考慮針對香港、中國和新加坡等懷疑來源地區進行地理圍欄，以及封鎖列出的惡意 IP 地址。

**參考來源:** [Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365](<https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html>) 

---

📌 **ClickDimensions 在駭客跨 18 個租戶濫用應用程式密鑰後將平台下線**

Marketing automation platform ClickDimensions 於 2026 年 12 月 22 日下線其服務，此前 Huntress 偵測到客戶應用程式密鑰在 18 個 Microsoft 365 或 Google Workspace 租戶中遭到未經授權的濫用。攻擊者使用被盗的用戶端密鑰以服務主體身分進行驗證，並獲取 Dataverse、Azure Resource Manager 和 Microsoft Graph 的存取權杖。在一個租戶中，攻擊者還 compromises 應用程式擁有者的僅密碼身分，並跨三個應用程式新增六個新密鑰。Huntress 已代表受影響客戶撤銷偵測到的密鑰。ClickDimensions 指示線上客戶從 Microsoft Entra ID 中的 Click 應用程式註冊移除用戶端密鑰，而不要建立替換項，並指示內部部署客戶變更相關服務帳戶密碼。指標包括 IP 範圍 38.179.74.0/24、149.126.93.0/24 和 154.64.155.0/24，以及 User-Agent 字串 Python-urllib/3.12 和 python-requests/2.34.2。Huntress 建議檢查受影響應用程式登入活動，查看未識別的帳戶、權限或密鑰，並保護應用程式擁有者帳戶，包括多因素驗證。

**參考來源:** [ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants](<https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html>) 

---

📌 **回顧：WeChat 零點擊、Microsoft 365 冒充、Redis 攻擊、AI 密碼猜測等更多內容**

The Hacker News 針對 2026 年 12 月 21 日的每週回顧涵蓋了多種威脅，包括允許攻擊者偽裝超過 100 個受信品牌並長達數月繞過電子郵件驗證的 Microsoft 365 漏洞 SoftSeal；針對透過好友請求攻擊 WeChat Android 的補丁零點擊 RCE 攻擊鏈 BADFRIEND，歸因於 Candiru，且可能使用 AI 協助；源自虛假工作面試、 compromises 開發人員個人設備並透過 SSH 轉移以竊取 GitHub CLI OAuth 權杖和有限客戶數據的 1Password 違規事件；Cisco 的 ASA/FTD VPN 主動利用 RCE（CVE-2026-131524，CVSS 10.0），於 9 月修補但於 12 月披露；德國聯邦資訊安全局（BSI）沉降 Keenadu Android 惡意軟體基礎設施以警告超過 22 萬台受感染設備；官方 Mailbird Windows 安裝程式版本 4.38.2 中發現惡意軟體；以及 Redis 建構系統遭到破壞，導致套件簽署金鑰輪換，並從 26 個入門級資料庫竊取 8.4 MB 備份資料，且未修改軟體。回顧還注意到該週的大量 CVE 清單、12 月 20 日的 Thread 平台下線、影響 11 個客戶的 ScyllaDB 憑證竊取、透過惡意拉取請求竊取 CI 密鑰的 GitHub Actions 供應鏈攻擊、Akamai Guardicore 有限未授權存取、使用 CyberArmor 加固的 BTMOB Android 惡意軟體，以及 GitHub、GitLab 和 Hugging Face 的後量子 SSH 金鑰輪換、Binance 與 Microsoft 加速 PQC 時間表、Kimsuky 以 LNK 檔案針對日本組織進行釣魚攻擊、Contagious Interview 活動按鍵記錄器基礎設施曝光、委內瑞拉 ATM 錢包套現判刑、FinCEN 身份相關 BSA 報告統計、英國 ICO 記錄網路安全事件報告，以及 ReliaQuest 發現代理人驅動的進攻框架如 ARTEX 在 2026 年 9 月至 11 月間導致三分之一的關鍵事件。

**參考來源:** [⚡ Recap: WeChat 0-Click, Microsoft 365 Spoofing, Redis Hack, AI Passcode Guessing and More](<https://thehackernews.com/2026/12/recap-wechat-0-click-microsoft-365.html>) 

---

📌 **1Password 違規凸顯假面試的危險**

Dark Reading 报道，1Password 披露一起源于假求职面试的十一月違規事件，威胁行为者伪装成招聘人员，诱骗一名开发者在个人电脑上下载恶意编程挑战代码库。恶意软件使攻击者能够通过 SSH 向一台部署部分安全工具的公司 Linux 设备进行横向移动，获取 GitHub CLI OAuth 令牌，访问源代码，并推送恶意代码，将后端服务部署到生产环境。攻击者窃取客户姓名、电子邮件地址、内部标识符、账户元数据和验证令牌，但未窃取保险库数据或密码。1Password 当天检测并回滚了受损服务，并轮换了凭据。

**參考來源:** [1Password Breach Illustrates the Dangers of Fake Interviews](<https://www.darkreading.com/cyberattacks-data-breaches/1password-breach-dangers-fake-interviews>) 

---

📌 **印度国有银行被攻陷，超过 9 亿卢比被非法转移，警方调查指向 OTP 和交易审批机制**

iThome 通过 RSS 标题报道，印度国有银行遭到攻击，超过 9 亿卢比被非法转移，警方正在调查 OTP 和交易审批机制。可用来源未提供更多详情。

**參考來源:** [印度國營銀行遭駭，逾9億盧比遭非法移轉，警方調查指向OTP及交易核准機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5EakczMVczNGZRb1lqdjZSbV82WnFNcGF3OTZ4R09UZnphSVJ6a0dEa3l3azZYdWZiWTNKR0lGWTdHcUNhWGNqc0RTZ3lqdw?oc=5>) 

---

📌 **Microsoft 将 Ivanti 凭证滥用关联至涉嫌 AI 辅助的 Storm-3429 攻击活动**

The Hacker News 报道，Microsoft 披露一场自 2026 年 12 月 19 日起针对 Ivanti 服务主体和 Entra ID 应用程序集成的 AI 辅助攻击活动，代号 Storm-3429。该活动涉及未经授权使用应用程序凭据访问 Microsoft Graph、进行侦察、搜索邮箱并建立持久访问权限。Ivanti 在香港、中国和新加坡出现可疑登录后，将其云端 IT 服务下线，并停止了 VPN、BIDS 和匿名用户服务。Ivanti 表示少数客户可能受到影响，并建议跨电子邮件、协作、身份及数十个其他类别轮换凭据。Microsoft 促请组织审查服务主体登录，调查未经授权的凭据添加，并轮换暴露的秘密。

**參考來源:** [Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign](<https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html>) 

---

📌 **Apple 發行作業系統更新 27.3.1，修補針對 iPhone 用戶遭主動利用的零日漏洞**

Apple 已發行作業系統更新 27.3.1，修補一項正遭針對 iPhone 用戶的攻擊主動利用的零日漏洞。

**參考來源:** [蘋果發布作業系統更新27.3.1，修補被用於攻擊iPhone用戶的零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5hY3N0OEZ0REtFNDcwa2hKa1RrUUVBVnp5RWQzZ2hQLUZOYldITl8wUzdVOWVBdVRlZjV3TjRraEtKbUlyUGFFX0cxTlhVZw?oc=5>) 

---

📌 **美國宣判 ShinyHunters 起訴書，指控涉及對超過 60 家公司的駭客攻擊**

美國司法部宣判起訴書，指控法國國民 Adel Zohair El Mainy 與 Rafael Lenoir 為 ShinyHunters 成員，共謀詐騙與電信詐騙，涉及於 2020 年至 2021 年間竊取超過 60 家公司的數據。El Mainy 另被指控加重身份竊取，並被指控向至少 30 名受害者勒索超過 3 億美元、收取超過 690 萬美元，以及與 Lenoir 於 2023 年至 2025 年間運營 BreachForums。

**參考來源:** [U.S. Unseals ShinyHunters Indictment Over Alleged Hacks of More Than 60 Companies](<https://thehackernews.com/2026/12/us-unseals-shinyhunters-indictment-over.html>) 

---

📌 **與中國相關的 ARTEX 運動鎖定美國半導體與媒體企業，濫用特權憑證滲透企業**

iThome 報導，一項與中國相關的 ARTEX 運動鎖定美國半導體與媒體組織，利用遭盜取的高特權憑證滲透企業網路。

**參考來源:** [中國背景的ARTEX攻擊行動鎖定美國半導體與媒體機構，濫用高權限帳密滲透企業 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBERlh3LV9FNll6SkxiR2Z2ZXBiWFJuNzh3cGpmMV91LVpyVkkweWdRX1NJeVNJN0dCakFGdzJiR0lXa29qY09Nd3duTmJPZw?oc=5>) 

---

📌 **疑似 ShinyHunters 嫌犯涉嫌謀害前 Google 研究員及前組員**

荷蘭檢方指控，疑似 ShinyHunters 駭客 Pepijn van der Stap 提供報酬並分享目標資訊，試圖讓 Google 研究員 Austin Larsen 與前 ShinyHunters 成員 Adel E. 被殺害。逮捕日期為 9 月 15 日，並於 9 月 29 日對外公開。van der Stap 否認指控，其律師稱相關說法屬於無稽之談。警方亦將其與 ShinyHunters 基礎設施關聯，並查獲價值兩百萬歐元的加密貨幣。

**參考來源:** [ShinyHunters Suspect Accused of Plotting to Kill Former Google Researcher and Ex-Group Member](<https://thehackernews.com/2026/12/shinyhunters-suspect-accused-of.html>) 

---

📌 **豬屠宰詐騙新增行動惡意軟體以竊取加密貨幣與鑰匙鏈**

Dark Reading 報導，豬屠宰詐騙現已加入設計用於竊取加密貨幣與鑰匙鏈資料的行動惡意軟體。

**參考來源:** [Pig Butchering Scam Adds Mobile Malware to Steal Crypto, Keychains](<https://www.darkreading.com/mobile-security/pig-butchering-scam-mobile-malware-crypto-keychains>) 

---

📌 **涉嫌 ShinyHunters 成員被起訴，謀殺僱兇細節浮出水面**

Krebs on Security 報導，涉嫌 ShinyHunters 成員在謀殺僱兇細節浮出之際被起訴。

**參考來源:** [Alleged ShinyHunters Members Indicted as Murder-for-Hire Details Emerge](<https://krebsonsecurity.com/2026/12/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge>) 

---

📌 **700 家法國超市冷凍系統遭駭；歐盟制裁伊朗網軍與三名軍事人員 - iThome**

iThome 標題報導，駭客入侵法國 700 家超市的冷藏與冷凍系統，並指出歐盟已制裁一支伊朗網路軍與三名軍事人員。

**參考來源:** [法國700家超市冷凍、冷藏系統遭駭，歐盟制裁伊朗網軍及3名軍方人員 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBfc0lXQ2J5dXdPQkx1TlZpNWpnV1BkbGRUVUxlZ3NmLW9PblBfamFNaDBCREd6SXE1SlF4VEVSYXdnX3NrZUVsUG9lem5PZw?oc=5>) 

---

📌 **Akamai 子公司 Guardicore 技術環境遭未授權存取；客戶已獲通知，調查正在進行 - iThome**

iThome 標題報導，Guardicore 的技術環境發生未經授權的存取，Akamai 已通知客戶並展開調查。

**參考來源:** [Akamai旗下Guardicore技術環境遭未經授權存取，已通知客戶並展開調查 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5MNmFQbXNhV0lGelF5VW5GR2pYaGdjbWEyM3RTV0x1TktTUHdSeV90TGhpLXdtWDNrSFhqckJXQlEyLTE1SGFaTG9TVm5XQQ?oc=5>) 

---

📌 **Microsoft Digital Defense Report 2026 - iThome**

iThome 標題參考微軟的 2026 年數位防禦報告。

**參考來源:** [微軟數位防禦報告2026 - iThome](<https://news.google.com/rss/articles/CBMiqwFBVV95cUxPMUFMd1oxX1AycWV5bjRHQlA5N0xJOXZSVEtBZHhaUE1TeTZKMXlJb3BOaDJvQjZGS1dieFFaVkdxYjFUZHNVbnNldndRQU9vdWw1S3JpVU5INGp3YVdHMG9pY2xFSWU0Sl9Ea2pIQTN4QUFIdXVrS21jOTJYZy03N0psUFJJTVREZmQweGUzbkQ0clZUOU1hQU9oTUNDeXJzeWJJa0dBZHNSdEE?oc=5>) 

---

📌 **Rolex確認早於12月遭駭，多國客戶數據可能外洩**

Rolex確認於12月初發現入侵事件，並表示多國客戶數據可能外洩。

**參考來源:** [Rolex證實12月上旬發現遭駭，疑外洩多國客戶資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8tbHZFblpuSC1ENWdZZU1VWXNubW94YTBCSHJ1dEl5azZfZ2FmRUF3VlZnU1o0QXlRNDNiSmxHdUxYaTE5YmE0TmRkQUhTZw?oc=5>) 

---

📌 **雀巢確認遭駭，超過100萬帳戶可能涉入侵**

雀巢確認發生安全入侵，並表示超過100萬個帳戶的數據可能外洩。

**參考來源:** [雀巢證實遭駭，外洩資料可能涉及逾百萬個帳號 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5CM2FuV0NVbHNKSXBydGRxVnpzSjBzLTh2SzlDQ1M1aldFTFk0TzV3RjVTVm5SUk1FNEs1cFdPTkRlYklLdzczbXdvcGk0Zw?oc=5>) 

---

📌 **Dogecoin橋接損失約500萬美元，駭客釋出兩百塞底頓個假幣**

Dogecoin橋接遭駭，攻擊者釋出兩百塞底頓個假幣，導致約500萬美元損失。

**參考來源:** [Мост Dogecoin потерял около $5 млн: хакер выпустил 2 септиллиона поддельных DOGE](<https://xakep.ru/2026/12/22/dogecoin-bridge-hack>) 

---

📌 **Advantech、UOB 證券、東吳與雅歌皆披露安全事故**

iThome 報導，Advantech、UOB 證券、東吳與雅歌皆已披露安全事故。

**參考來源:** [展碁國際、美好證券、同致、國巨揭露資安事故 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8yUG9ZX2lNSkhySkhlOWd2WG84cVJPM29OTGtEQjI1UllIamtYQWNUN2RUeDJIWHNvZDRoaEg3c1pPbUcwamg4V2xYM2huUQ?oc=5>) 

---

📌 **警示：Movable Type 多個漏洞 (CVE-2026-139968, CVE-2026-144980, CVE-2026-150519, CVE-2026-154040)**

JPCERT/CC 警告，Movable Type 存在多個漏洞，可能導致任意 Perl 程式碼執行或敏感資訊外洩。Six Apart 已發現 CVE-2026-144980 被利用。受影響版本包括 Movable Type 9.3.2 及更早版本、9.0.12 及更早版本，以及 8.8.8 及更早版本，含 Premium 版本；雲端版本已於 2026 年 12 月 22 日維修期間修補。修補版本為 9.3.3、9.0.13 和 8.8.9。建議緩解措施包括停用 Data API，並限制對 mt.cgi 和 mt-data-api.cgi 的存取。

**參考來源:** [注意喚起: Movable Typeにおける複数の脆弱性（CVE-2026-139968、CVE-2026-144980、CVE-2026-150519、CVE-2026-154040）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260042.html>) 

---

📌 **ARTEX 攻擊活動據稱與中國利益相關，針對美國半導體與媒體組織，濫用高權限憑證滲透企業**

iThome 報導，據稱與中國利益相關的 ARTEX 攻擊活動，藉由濫用高權限憑證滲透企業，針對美國半導體與媒體組織。

**參考來源:** [疑似與中國利益一致的ARTEX攻擊行動鎖定美國半導體與媒體機構，濫用高權限帳密滲透企業 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBhUVFFbUV0NTRsMkhlZTFELTN6WmdsaGt0eTNUeENWenBRd0tGZ2toaVdCMkZ5clFSR1NVUVZST1B2aTNFbGh5WnRvMWFmZw?oc=5>) 

---

📌 **Samba 重大漏洞可讓未經身分驗證者存取敏感資料或執行任意程式碼**

iThome 報導，一項於 12 月 22 日披露的 Samba 重大漏洞可能讓攻擊者無需帳戶即可取得敏感資料或執行任意程式碼。

**參考來源:** [【資安日報】12月22日，Samba存在重大漏洞，攻擊者無須帳號就可能取得敏感資料或執行任意程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE91V0ppcEROZzh5Wi1DTWpLUnRKVUk4bHdqTTNJTkJTVXROSzdsZy1hYlVFTDU1Yno1MXRQY05fNUZVTHRiSk9Ua1FFc3VyUQ?oc=5>) 

---

📌 **Anthropic 與 OpenAI 推出具備更強進攻式網路能力的新 AI 模型**

Anthropic 發表 Claude Opus 5.6 與 Sonnet 5.6，更新網路安全分類器，OpenAI 則推出 GPT-6.2 Cyber，用於漏洞利用發現、弱點識別與紅隊測試，並宣稱該模型在 ExploitBench PLUS 案例中實現針對 Chrome 的任意程式碼執行比例達 82.7%，並協助發現一個在野 iOS 零日漏洞，編號為 CVE-2026-145459。

**參考來源:** [Anthropic and OpenAI Launch New AI Models With Stronger Offensive Cyber Capabilities](<https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html>) 

---

📌 **Palo Alto Networks 收購 Clutch Security，擴充身分安全與 AI 代理人存取控制**

iThome 報導，Palo Alto Networks 收購 Clutch Security，以強化身分安全與 AI 代理人的身分識別和存取權限管理。

**參考來源:** [Palo Alto Networks併購Clutch Security，擴大身分安全布局，強化AI代理的身分識別及存取權限控管 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBFSXMtVnMwTHh1LVpfZHpVZTZNY0pSNlY0aXVMMjNadzNXbzhRWmMwWll0dUVnZk5McHRqZ1VmbTFVNGpiYUFpX0UzTVROdw?oc=5>) 

---

📌 **Microsoft Threat Intelligence - iThome**

iThome報導 Microsoft Threat Intelligence 相關內容。由於 RSS 摘要未擷取到完整文章內容，無法總結具體發現、威脅行為者或受影響產業。

**參考來源:** [Microsoft Threat Intelligence - iThome](<https://news.google.com/rss/articles/CBMibEFVX3lxTE00bnZkaEVibVlYcUNGc3lrMm9SUkZKZVNPQkMzSllqejhsa0s3WTlCWlpBcHNrS1JDSk5qOENseXp2NURBVzllRzBaSVlEUXE5WVFjQ2dXaUprbjdta0YzNkxBX3Q4TTBRNm44Rg?oc=5>) 

---

📌 **Tophant 的 MopMonk 安全 LLM 使 ExploitGym 得分提升 58%**

上海拓瀚科技披露 MopMonk-DS-1.0-Preview，這是一個以 DeepSeek-V4.1-Flash 為基礎建置的領域特定 LLM，專供合規進攻式安全任務使用。該模型在 ExploitGym 端到端利用基準測試中達到 24.3% 的通過率（869 個目標中 211 個），較基礎模型的 15.3% 相對提升 58%。其表現優於專業對手 VDM-Dawn（18.4%）與 GLM-5.3（15.0%，以及 Anthropic 的 Claude Opus 5（22.0%），但專有前沿模型如 Gemini 4 Carbon（54.8%）與 GPT-6.1 Sol（35.1%）仍然領先。訓練採用兩階段流程：先以 2411 億個 token 進行持續預訓練，其中 31% 為策展網路安全內容，接著以經過驗證的 54 億個 token 代理軌跡進行監控微調，這些軌跡來自容器化利用執行。團隊強調該模型為閉源，透過受控推理端點部署，並設有會話審計、token 預算與頻率限制，且僅在隔離環境中對已修補漏洞進行評估。兩個基礎漏洞（第二個路徑遍歷漏洞與一個記憶體損壞漏洞）在當前版本中仍未修補，但利用鏈依賴 Google 已在 Google Messages 組建 328483063 與 329290063 修補的入口點檔名遍歷漏洞。

**參考來源:** [Tophant's MopMonk Security LLM Lifts DeepSeek Score by 58% on ExploitGym](<https://thehackernews.com/2026/12/tophants-mopmonk-security-llm-lifts.html>) 

---

📌 **研究人員將 RCS 附件缺陷串接為 Google Messages 零點擊程式碼執行**

安全研究人員 Gabriele Digregorio 在 Android 上的 Google Messages 中展示了透過 RCS 附件實現零點擊原生程式碼執行的串接攻擊。利用始於附件檔名中的路徑遍歷（../ 逃離預設資料夾），讓攻擊者能植入偽造的垃圾郵件分類器設定檔。當應用程式重新啟動時，來自未儲存聯絡人的傳入簡訊會觸發垃圾郵件檢查，該檢查透過應用程式的 TinyScheme 解譯器與一個堆積記憶體損壞漏洞載入植入的檔案，從而在 Google Messages 處理程序中達成程式碼執行。該串接攻擊已在 Pixel 9 Pro XL 上驗證；可靠性受限於堆積條件與組建特定位址，但失敗嘗試可重複，且植入的檔案會持續存在，直到使用者清除應用程式資料為止。Google 於 2026 年 9 月 23 日透過其 Mobile Vulnerability Reward Program 接受該報告，於 11 月 19 日發放 5000 美元新穎性獎金，並透過將檔名縮短為最後一個元件（組建 328483063）以及拒絕被濫用的 TinyScheme 與 TensorFlow Lite 組件格式（組建 329290063）來緩解入口點。兩個基礎漏洞（第二個路徑遍歷與記憶體損壞漏洞）仍存在於當前版本，但由於入口點已關閉而無法再被觸達。修補透過 Play Store 應用程式更新發布；未指派 CVE，且未有實際世界利用案例報告。

**參考來源:** [Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages](<https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html>) 

---

📌 **美國司法部緊急通訊系統可能遭到入侵；員工電話與簡訊數據疑似遭存取**

報告指出，美國司法部的緊急通訊系統可能成為網路攻擊的目標，目前懷疑員工的電話號碼與簡訊內容數據遭未經授權的存取。

**參考來源:** [美國司法部緊急通訊系統傳出遭駭，員工電話及簡訊資料疑遭存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5lcTlUQndLclktUmhtcElDNldzT2RmZVN1WXBWRkxFOFhuZXNDSWVUYWdIV0ZCZElWa3B0X3Z4aUtaaGhHV08tbjRPZkFLUQ?oc=5>) 

---

📌 **Samba 重大漏洞可能允許未經身分驗證存取敏感數據或執行任意程式碼**

Samba 已發現一項重大漏洞，攻擊者可能無需任何使用者憑證，即可存取敏感資訊或執行任意程式碼。

**參考來源:** [Samba存在重大漏洞，攻擊者無須帳號就可能取得敏感資料或執行任意程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0xeFFqY2ZhZjZWTkpwU20yaVk5cy1PRm5PaUZOWVNoTkhOYm5YVnVxWHIyX2hHOG9WYi10SVdXR2EteXMtRlgzU20zdE1jZw?oc=5>) 

---

📌 **ARTEX 黑客將入侵流程標準化並量化憑證竊取成功率；敦促組織優先進行快速憑證撤銷**

據報導，ARTEX 威脅行為者組織已將其網路入侵工作流程專業化，並實施量化憑證竊取有效性的方法，這凸顯了企業需要專注於提高憑證撤銷的速度。

**參考來源:** [ARTEX駭客將網路入侵流程化，甚至量化管理憑證竊取成效，企業須關注憑證撤銷速度 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9mVDhqOG1QdHZwdjVoZHI4RHBUMTlhdHFwSTVQT01UbDlQZTk4eXQwV3NaY0RScjFUal9scGI5MGo1SGNpdmtFRlByWE5Vdw?oc=5>) 

---

📌 **印度銀行披露肯尼亞分行及烏干達子公司行動銀行安全事件；肯尼亞核心銀行系統預防性暫停**

印度銀行披露接連發生的安全事件，影響其肯尼亞分行和烏干達子公司的行動銀行，肯尼亞分行的核心銀行系統已作為預防措施暫停。該報導為 RSS 僅標題訊息，因此進一步技術細節未經確認。

**參考來源:** [印度國營銀行Bank of India接連揭露肯亞分行及烏干達子公司行動銀行資安事故，肯亞分行核心銀行系統也預防性暫停運作 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5sc3pJR25jVXlPaHpNV3hqR2g3MjNYbkliYXJjVG1KUFlITjE1R0dIN1RDcW1BZWw5NV9aTlh2SVZweWtpVG9aNkFqSlNPZw?oc=5>) 

---

📌 **兩家波蘭能源公司遭受網路攻擊；Orlen 暫停油庫出貨，Tauron 客戶數據疑遭外洩**

波蘭兩家能源公司 Orlen 與 Tauron 遭到網路攻擊。Orlen 暫時暫停油庫出貨，而 Tauron 則面臨客戶個人數據疑似外洩的情況。該報導為 RSS 僅標題訊息，因此進一步細節未經確認。

**參考來源:** [兩家波蘭能源業者遭網攻，Orlen一度中斷油庫出貨，Tauron傳客戶個資疑外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtYm9LbVQwaVdsVVJNVmdOTmp5TWtHWllydUthcklqYk1lU2lTMWtkd2tFeGVzdmg4LWZJYUtuRktUUnVqUUtMN2hIS05aQQ?oc=5>) 

---

📌 **懷疑 Silver Fox 駭客以 Telegram 網路釣魚攻擊白俄羅斯，使用 ValleyRAT**

卡巴斯基觀察到懷疑 Silver Fox 活動於 2026 年 10 月以包含惡意 Windows 捷徑檔案的 ZIP 封存檔 Telegram 網路釣魚訊息，攻擊白俄羅斯，該惡意檔案透過多階段 PowerShell 與植入鏈鏈結部署 ValleyRAT。該攻擊者被中度可信歸因，先前主要聚焦亞洲國家與俄羅斯，顯示可能擴大受害範圍。ValleyRAT 可收集敏感資料、執行指令、擷取模組、擷取螢幕截圖，並刪除 Telegram、QQ 與瀏覽器資料。卡巴斯基亦發現中國主機上存在類似感染鏈且未使用 Telegram 網路釣魚，Palo Alto Networks Unit 42 偵測到在 2026 年 12 月 8 日至 9 日間透過網路訊息傳送 ISO 磁碟映像檔的多主機入侵事件，很可能透過 Polygon 智能合約預備區、Salsa20 解密與 DoH 輪替傳送 ValleyRAT。

**參考來源:** [Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks](<https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html>) 

---

📌 **法國 ANSSI 建議轉向後量子密碼學，ECC 至少 384 位元，RSA 至少 3072 位元**

法國 ANSSI 已提出後量子密碼學轉型指引，建議 ECC 使用至少 384 位元金鑰、RSA 使用至少 3072 位元金鑰，並計畫修訂其主要密碼學指引。

**參考來源:** [法國ANSSI提出PQC轉型過渡建議，ECC至少採用384位元、RSA至少3072位元，將修訂主要密碼學指引 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0ydXYyNU03R2UtVzBodlpUZi1yQnNCaEZuUzhDajhRMGtqcmVLem1GSF9HQ0o4U2VuMmI4WnVYZnU3eHNCdmFLX19IbkRiZw?oc=5>) 

---

📌 **日本警告年末新年假期安全風險，建議若無法及時修補漏洞可預先暫停非必要系統**

日本政府警告年末與新年假期的安全風險，建議組織若無法及時修補漏洞，可考慮預先暫停非必要系統運作。

**參考來源:** [日本政府示警年末年初長假資安風險，若無法及時因應漏洞，可預防性暫停非必要系統運作 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1IaWZPb3o3Vm5qcTR3ZUpyMm5EdWRvUFh3dFQ4Nk5qeTVCVVQ5bldnODZqMzVuVE9wRGljMjBvTUlyT3dwMkY2bjhLZjVWdw?oc=5>) 

---

📌 **俄羅斯駭客因提供攻擊美國與歐洲能源設施被判監超過 8 年**

一名俄羅斯駭客因提供針對美國與歐洲能源設施的網路攻擊，被判監超過 8 年。

**參考來源:** [Russian hacker jailed for over 8 years after offering to sell attacks on US and European energy facilities](<https://www.bitdefender.com/en-us/blog/hotforsecurity/russian-energy-hacker-jailed-8-years>) 

---

📌 **Linux Dirty Wrap 漏洞可導致 root 權限提升**

Xakep 報告指 Linux 漏洞 Dirty Wrap 可允許 root 權限提升。

**參考來源:** [Linux-уязвимость Dirty Wrap позволяет получить root-права](<https://xakep.ru/2026/12/22/dirty-wrap>) 

---

📌 **Frontier AI keeps getting better at prioritizing attack paths: What Tenable learned testing Anthropic's Claude Opus 5.6 - Security Boulevard**

Security Boulevard 報告 Tenable 的測試顯示，前沿 AI 模型如 Claude Opus 5.6 日益優先處理攻擊路徑。

**參考來源:** [Frontier AI keeps getting better at prioritizing attack paths: What Tenable learned testing Anthropic's Claude Opus 5.6 - Security Boulevard](<https://news.google.com/rss/articles/CBMi7AFBVV95cUxPb2JmdExOWXRKazBBTEY2ZHMtaUN5TTNaeW5hTlN0RFFiLWhpaGRSdUVNMXk2X0Q5djU5RXNaOExJNGRrS2ZyU094aWRwMktrTzFMV3dzRTV0TGZHR0ltdUdyYmJxZUVjOUNIWG0wdW42bVVfYWtXeGpwdW1yMTEwSUFiV1ViYktUbllDc3hyU3JxZFFWQ05XbFdfb2RJdkJGR3M3ai1vaTNiWkhjUi02RDB5UEw0V3hfVjAya1doUkVfQmdpSFhlSkpnOGVUM0J4NXEzS2xOQVFMa2pIbWQtcTBiak5sdDlxclBwbA?oc=5>) 

---

📌 **舊漏洞攻擊持續存在，SQL 注入仍被利用，層級式實作挑戰強化 Web 應用防禦 - iThome**

iThome 報告指舊漏洞的持續利用和 SQL 注入的繼續使用，並伴隨一項層級式實作挑戰以強化 Web 應用防禦。

**參考來源:** [舊漏洞攻擊不減、SQL 注入仍遭利用，關卡式實戰挑戰補強 Web 應用程式防線 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE91NzJ0WFl5ZmVLM2pOa2VTaF85M3hJeVV1dVhrMnM2dUtQZy1HTUJCS0JCajBJdk1nWVNQNkJ3MVRUeG1IZ2V1WGM3QQ?oc=5>) 

---

📌 **TongZhi - iThome**

iThome 報導 TongZhi。

**參考來源:** [同致 - iThome](<https://news.google.com/rss/articles/CBMiXkFVX3lxTFBXNl9pM3cyY05JQmZQWUNHSjUwcXBPYVJQS0VxYXlRR3pkWDhZRjVtd3ZZQmNpSE1JTmJvUldkbHV0OVU3YmNKWG9IeTFzdmNVNm1DWXc2MExOdlB2QXc?oc=5>) 

---

📌 **波蘭頒布新盈餘分配指引，鼓勵銀行增加網路安全投資，建議每年淨利至少 10% 撥作網路安全支出 - iThome**

iThome 報導，波蘭已頒布新的盈餘分配指引，敦促銀行至少保留每年淨利的 10% 作為網路安全支出的準備金。

**參考來源:** [為促使銀行加大資安投資，波蘭祭出盈餘分配新指引，建議保留至少年度淨利10%作為資安支出準備 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBVTWMyeE9pV2NoY1Zxb1BGLWZ2VkxqVlNaU3ZtSEszVmpLYzVrOHdWRmZZN1pSYTJHd1lINTNNUVlpalhSeE50VUtOY1Ezdw?oc=5>) 

---

📌 **超過 9100 個技能於 skills.sh 上散播 Windows 竊取程式**

Xakep 報導，超過 9100 個偽造技能於 skills.sh 上散發 Windows 竊取程式。

**參考來源:** [Более 9100 фальшивых скиллов на skills.sh распространяют стилер для Windows](<https://xakep.ru/2026/12/22/fake-skills>) 

---

📌 **Check Point 認出 AI 加速的漏洞利用、AI 代理人治理缺口及資料篡改風險，列入 2027 年網路安全威脅展望 - iThome**

iThome 報導 Check Point 針對 2027 年網路安全威脅趨勢的分析，強調 AI 加速的漏洞利用、AI 代理人治理缺口以及資料篡改風險。

**參考來源:** [分析2027年資安威脅發展趨勢，Check Point點出AI加速漏洞利用、AI代理治理缺口與資料竄改風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5TYjBOR05RMjVFT2xVbkZtZDFpNlk0X2tUZk44QW52ZXQtU21QNnI0QlZXZnVPa2FxdXVlaXJ6OFFkZzNUSkVvR1JibjVRZw?oc=5>) 

---

📌 **量化防禦指標 - iThome**

iThome 報告量化防禦指標。

**參考來源:** [量化防禦指標 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxQSXhPNGxobTE3ZmNWRHVnd2ZBNEFxR0x2XzV5S2FEZlBZb2I5aWVaOHdRV3hWdWNObHRXalE5bUpMaUM3WWlzNDJwd0EzelA0bEN3eG1ETV9nZmdfRGd3QmJDLUY2S0ZiMEdWYnBMV1lES21fanZRRFFXYVZ1eUctVEdTTVRLQmNoMlVnb1l3?oc=5>) 

---

📌 **AI 加劇網路裝置安全威脅；Sophos 將裝置完整性監控 (AIM) 技術開放給 Linux 裝置製造商 - iThome**

iThome 報導，隨著 AI 加劇網路裝置安全威脅，Sophos 正將其開放式裝置完整性監控 (AIM) 技術提供給 Linux 裝置製造商。

**參考來源:** [AI 加劇網路設備資安威脅，Sophos 開放設備完整性監控 \(AIM\) 技術予 Linux 設備製造商 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE82ak1PQkItcFFDNDk4Q2hfNFhicGVoQ1J1cjZuVWJyNTNVWVRLeFpMZDlqcFlJMFVsTElJQzYwNG1ZeE8za2RRVjhxOA?oc=5>) 

---

📌 **鴻美科技成為創維科技 DC Keeper 風險治理平台經銷商，強化企業安全與數位治理**

台灣經銷商鴻美科技開始代表創維科技的 DC Keeper 風險治理平台，旨在深化企業網路安全與數位治理部署。

**參考來源:** [紘瑒科技正式代理創唯科技 DC Keeper 風險治理平台深化企業資安與數位治理布局 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5NLTJuWjAyLTRxZ0Y4elFJdzdxeHFRNkVyclpIdTdQMjlkQXZlQ1p0OUY3UEhBOXZ0U084UTNFM0xVTDJ6TFlmN0Jzbw?oc=5>) 

---

📌 **將「十四天」拆解為可評估條件**

iT 邦幫忙報導一則關於十四天期間的分析，將其拆解為可判斷與評估的條件。

**參考來源:** [先把「十四天」拆成可以判斷的條件 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBsOGJ2Q0U4bzRaY2VYUUttejMweU1JSGk0dmUtbl9GNG5JeFFKRkQzaDY1MDRWak1qSEJfeEtpVTRzMFZfd1FaU2xPQkk1UXRBalI1VHZrei1WNjhqd1JRaDRVTk50RWc?oc=5>) 

---

📌 **企業選擇電子發票增值中心的八個檢查點**

iThome 說明企業在選擇電子發票增值中心時應評估的八個檢查點。

**參考來源:** [企業選電子發票加值中心，先看這 8 個檢查點 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1qLVJMbVE2REJ1Yld0UV9uMF9OeGNQUVFEZnFlZGd4aEtabVI0ckE0VnFYOV91SmVHNVJlX3pQMGZTSlpwSUVYVElsRQ?oc=5>) 

---

📌 **Wisdom Cyber Security 與 GlobalWafers 推出 Palo Alto Networks XDR**

Wisdom Cyber Security 已與 GlobalWafers 合作，部署 Palo Alto Networks Extended Detection and Response (XDR) 解決方案。

**參考來源:** [智慧資安科技攜手鉅晶國際 推出 Palo Alto Networks XDR - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFAxSl9JZnpnSkxmR1FVRVM5SlEtdFVIaHo1UHdhNXVSTG9wRTVLalNPWE9IM0NiY3FnY1gtLUNEc0VBQng1ZEtPT3N1QQ?oc=5>) 

---

📌 **Anthropic 對 Claude 5.6 模型實施新的使用限制，涵蓋生物、網路安全與 AI 研究**

Anthropic 已針對其 Claude 5.6 模型與生物製劑、網路安全及 AI 研究相關查詢推出新限制。

**參考來源:** [Anthropic ships Claude 5.6 models with new limits on bio, cyber, and AI research - Dealroom](<https://news.google.com/rss/articles/CBMisgFBVV95cUxQTks5OVRSeWRxdXY1N0FZeGN0RlQxSFRPc2lVeW1mcmxzdDFDNXpoNU5XZXBHd2hyV2RSX0dZa3hkbWRtYVZlWUdZT1RsZDBfMlZNLTNWMFF3aUhFRmEyMlpYNzI0WWNOOFVNb3QzcnN0ME5LU25JUWd3Nmc0Z1BaVl9fVXcteHNTZW1CeXRYVXl2REVJYzZ6Z1prbjRhVVNfZFBMTjRocGZsSVFJSzZoNkxR?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261222-1-1797959154002 -->
