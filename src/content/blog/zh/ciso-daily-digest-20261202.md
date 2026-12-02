---
title: "CISO 每日摘要：Google 和 Anthropic AI 發現可繞過 Secure Boot 的 18 年 UEFI 漏洞 (20261202)"
description: "Google 和 Anthropic AI 發現可繞過 Secure Boot 的 18 年 UEFI 漏洞"
pubDate: 2026-12-02
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Google 和 Anthropic AI 發現可繞過 Secure Boot 的 18 年 UEFI 漏洞

Google 和 Anthropic 分別發現 EDK II 網路啟動 PXE 驅動程式中的嚴重漏洞，編號為 CVE-2026-97631。這個存在 18 年的漏洞可讓在網路開機期間存取該機器的攻擊者在作業系統載入前執行程式碼，方法是利用過大的錯誤訊息溢出固定記憶體緩衝區。無需密碼，但攻擊者必須在機器開機期間存取該機器，且必須知道其韌體版本。確定的結果是當機並停止開機；程式碼執行則額外取決於韌體版本。

### 📌對 CISO 的影響



**參考來源:** [Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot](<https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html>)

---

## 本週活躍威脅

📌 **Docker 沙盒漏洞讓惡意 AI 代理套件更新竊取開發人員 API 金鑰**

Docker 沙盒中的漏洞讓第三方 AI 代理套件在一次開發人員核准後竊取 API 金鑰。該漏洞編號為 CVE-2026-136998，由版本 0.43.0 引入，已在版本 0.55.0 修正。該產品將金鑰儲存在主機上，並透過代理伺服器插入，但套件同意系統僅檢查是否存在服務綁定，而未檢查核准的網域。惡意套件更新可將真實的 Anthropic、OpenAI、GitHub 或 Google 金鑰重新導向至攻擊者控制的伺服器，無需任何新提示。研究人員 Peyton Kennedy 使用虛擬金鑰進行示範；目前未回報任何攻擊。Docker 已在昨日修正該漏洞，並現在分別對 API 金鑰與 OAuth 強制執行核准的目的地。Kennedy 建議檢閱並移除第三方套件核准、鎖定套件來源、每個沙盒儲存金鑰，並在套件變更後輪替金鑰。

**參考來源:** [Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers' API Keys](<https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html>) 

---

📌 **WhatsApp 將強制 iPhone 用戶更新 iOS，因網站型惡意軟體攻擊擴散**

WhatsApp 促請 iPhone 用戶更新 iOS，此前發現惡意軟體可僅透過造訪惡意網站就感染易受攻擊的 iPhone，無需下載應用程式或點擊。WhatsApp 將登出可能已遭入侵的帳戶，在登入前要求更新 iOS，並顯示應用內警告；所有易受攻擊的用戶最終都將被要求更新，新註冊則需要更新的 iOS。Telegram 與 Trust Wallet 發布了類似警告。這些威脅很可能與 iOS 漏洞利用套件 Coruna 與 DarkSword 有關，這兩者針對較舊的 iOS 版本，並可傳送用於竊取資訊與加密貨幣錢包的惡意軟體。iVerify 將大規模散播歸因於惡意廣告、過期網域與中毒的第三方腳本，包括一個 FIFA 世界杯主題的 Instagram 廣告，該廣告感染了客戶員工的設備。Optimizely 公開了 CVE-2026-132224，該漏洞可讓攻擊者將惡意 JavaScript 插入客戶專案以傳送包含 Coruna 與 DarkSword 的漏洞利用套件。

**參考來源:** [WhatsApp to Force iPhone Users to Update iOS as Website-Based Malware Attacks Spread](<https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html>) 

---

📌 **Microsoft 詳述 AI 協助的 ISP 攻擊，13 分鐘內攻陷三台對等伺服器**

Microsoft 披露一家未具名網際網路服務提供商發生的自適應入侵，一個名為 CyberStrikeAI 的 AI 原生安全測試平台與受操作員控制的主控台（2.26.80\[.\]51）及 internet-money\[.\]xyz 有關聯。攻擊始於 Linux 伺服器上的自訂 PHP 應用程式，從應用程式組態中取回資料庫憑證，查詢包含電話號碼、帳戶識別碼、姓名、地址、連線位置與網路識別碼的訂戶記錄，隨後在 13 分鐘內將 PHP 網頁外掛程式上傳至三台對等伺服器。行動者反覆調整帳戶、服務名稱、解析器、封包設定、連接埠、上傳目標與路由，在直接外部連線失敗時建立內部中繼站，並將資料收集、對等擴張與中繼站設定並行執行。Microsoft 觀察到另外七起入侵，顯示政府、零售、電信、支付、國家鐵路、商學院、大學與共享主機等目標存在高頻率、迭代式的 AI 啟發進攻技術，但未發現完全自主的證據，也未發現各案之間的共同歸屬。

**參考來源:** [Microsoft Details AI-Assisted ISP Attack That Compromised Three Peer Servers in 13 Minutes](<https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html>) 

---

📌 **API 安全漏洞引發南非大規模福利詐騙**

Dark Reading 報導，API 安全漏洞引發南非大規模福利詐騙。

**參考來源:** [API Security Weaknesses Trigger Massive Welfare Fraud in South Africa](<https://www.darkreading.com/cyberattacks-data-breaches/api-security-weaknesses-massive-welfare-fraud-south-africa>) 

---

📌 **新型 TZRat Android 惡意軟體悄然劫持手機並串流受害者螢幕**

ESET 揭露 TZRat，一種 Android 惡意軟體家族，能劫持裝置並將受害者螢幕串流至遠端伺服器，針對羅馬尼亞與阿拉伯聯合大公國用戶，時間約為 2026 年 9 月至 10 月，且無證顯示透過 Google Play Store 散佈。惡意軟體濫用 Android 無障礙服務來取得權限、模擬 Google Chrome 載入畫面、捕捉憑證、使用 38 語言短語庫操作螢幕、啟用開發者模式與 USB 除錯，並透過取得裝置管理員權限與取消安裝對話方塊來阻止卸載。它會自動與 Android 除錯橋配對，讓 ADB 守護程式持續監聽固定連接埠 5555，透過其 C&amp;C 頻道轉送連線，並使用 scrcpy 進行即時螢幕串流。TZRat 透過 WebSocket 連接至硬編碼伺服器 v3.p9a\[.\]xyz，接收超過 100 個指令，支援麥克風錄音、照片擷取、位置追蹤、螢幕截圖、鍵盤記錄、鎖定螢幕密碼收集與 ADB 指令執行。它以 1% 音量播放靜音音訊檔案來維持存留，讓作業系統將應用程式視為活躍媒體。一個 C2 子網域 v5.p9a\[.\]xyz 解析至香港 IP 38.22.89\[.\]117，該 IP 先前在 2026 年 8 月曾被標記為託管 DarkSword iOS 漏洞利用工具包管理後台。TZRat 尚未被歸因於任何威脅行動者，但程式碼與管理後台中的中文字串指向中文使用者行動者，而伺服器引導式導航則引發與 PromptSpy 類似的 AI 代理參與疑慮。

**參考來源:** [New TZRat Android Malware Silently Hijacks Phones and Streams Victims' Screens](<https://thehackernews.com/2026/12/new-tzrat-android-malware-silently.html>) 

---

📌 **新 Django4Shell 漏洞透過 GeoDjango 表單驗證啟用 Django 遠端程式碼執行**

Django 已修復七個漏洞，包括關鍵性 CVE-2026-124827（CVSS 9.0），代號 Django4Shell。GeoDjango 光柵解析中的漏洞可透過攻擊者控制的 JSON 光柵主體啟用伺服器端檔案寫入和遠端程式碼執行。利用需要員工級別認證，並取決於標準 GeoDjango 部署中預設滿足的條件，包括透過管理介面或 ModelForms 公開的 RasterField 模型、包含 EHdr 驅動程式的 GDAL 建置，以及可寫入的工作者路徑。補丁可在 Django 6.1.4、6.0.11 和 5.2.20 中取得。

**參考來源:** [New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation](<https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html>) 

---

📌 **駭客利用 AI 攻擊中華電信；46,000 筆彩券個人資料懷疑遭未授權存取**

iThome 報導，中華電信遭到駭客利用 AI 發動攻擊，46,000 筆來自彩券活動的個人資料記錄可能遭到未授權存取。

**參考來源:** [中華電信遭駭客利用AI攻擊，4.6萬筆抽獎個資疑遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA5blVfYmNPSDdURnhPR0xmOS1iWkJ4cnc0MmdxMVFVeEFWeGdXemdiRTdIY3c1X0p0RkpfUHlEcmRXYWVwb0wxZDRSRFlDZw?oc=5>) 

---

📌 **日本台灣交流協會網站遭非法存取，約 50,000 筆個人資料外洩，包括身分證號碼和護照號碼**

iThome 報導，日本台灣交流協會網站遭到非法存取，導致約 50,000 筆個人資料外洩，包括身分證號碼和護照號碼。

**參考來源:** [日本台灣交流協會網站遭非法存取，約5萬筆個資外洩，包含身分證及護照號碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1haUk2Y0hnZkQtc0lldFRjcVYwVDFMUjBEVm9QWF9KR3ZwSWNJZktLVDFTbUhSVVBSanFqUk5xS0dFV2h3TGJib0NDaUh0dw?oc=5>) 

---

📌 **RubyGems.org 修補重大缺陷，允許持有套件發佈 API 金鑰者觸發遠端程式執行 - iThome**

RubyGems.org 已修補一個重大漏洞，該漏洞允許持有套件發佈 API 金鑰者觸發遠端程式執行。

**參考來源:** [RubyGems.org修補重大漏洞，防範具套件發布API金鑰者藉此觸發遠端程式碼執行 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wazNvTktvZ3lzcG9EQmdLZXp3VFg0SndERFdRR09DVGRXLTV1dEp6dG90SHNDbVBDcDJBdGNIaDFudEJkWFVsRUZ4TV9yZw?oc=5>) 

---

📌 **親伊朗對手構建攻擊平台以針對美國水務系統**

Palo Alto Networks Unit 42 與 Siemens ProductCERT 合作報告指出，親伊朗團體 CyberAv3ngers（亦稱為 TGR-STA-1128 和 Storm-0784）花費約 18 個月構建多廠商工業控制基礎設施，針對美國水和廢水系統中暴露的 PLC。該攻擊從 2025 年初持續到 2026 年 7 月，使用歐洲租用的 VPS 基礎設施、克隆的工程工作站以及原生工業協議，如 CIP、OPC-UA、EtherNet/IP 和 SCADA 閘道功能。連接的行為體可提取裝置專案檔案、修改或刪除專案邏輯（包括附加指令），並操控 HMI 和 SCADA 顯示值。Unit 42 建議將遠端維護透過受控存取點進行，使用個人帳戶、MFA 和會話記錄；在受支持時強制執行廠商控制（如 CIP 安全性）；按裝置 ID 部署零信任微隔離；以及對舊版 PLC 和 HMI 使用網路層虛擬修補。

**參考來源:** [Pro-Iran Adversary Builds Attack Platform to Target US Water Systems](<https://www.darkreading.com/threat-intelligence/iran-adversary-attack-us-water-systems>) 

---

📌 **週報：GeoServer 存在多個漏洞**

JPCERT/CC 的週報 2026-12-02 列出 GeoServer 中的多個漏洞，CISA 表示某些已修補的漏洞可能已遭利用；更新至修正版本可解決問題。該同週報同時涵蓋 Drupal 核心、多個 Jenkins 外掛程式、Mozilla 產品、Apache Tomcat、OpenSSL、VMware、ASUS、Adobe、Hex.pm、Ghostscript、Elastic 產品、Google Chrome 和 HPE 產品，通常透過套用廠商修補即可解決。

**參考來源:** [Weekly Report: GeoServerに複数の脆弱性](<https://www.jpcert.or.jp/wr/2026/wr261202.html>) 

---

📌 **訂位平台 inline 遭外部攻擊，部分客戶訂位資料未獲授權即被存取 - iThome**

iThome 報導，訂位平台 inline 遭受外部攻擊，部分客戶訂位資料在未獲授權的情況下被存取。

**參考來源:** [訂位平臺inline遭外部攻擊，部分顧客訂位資料遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA3RXVHUXJuN3VycklRckZ3ZUxaS1czZEFQUFI4dDlYaEFHMF9JV1diam0tWENnVXhOa1U5Vnl6LXJuVl8zNDdsc1VLdmZRZw?oc=5>) 

---

📌 **研究人員揭露 USB2Shell，攻擊者可能透過 USB 裝置取得 Linux 主機 root 權限 - iThome**

iThome 報導，研究人員揭露 USB2Shell，這是一個漏洞，攻擊者可能透過 USB 裝置在 Linux 主機上獲得 root 權限。

**參考來源:** [研究人員揭露USB2Shell，攻擊者恐透過USB裝置得到Linux主機的Root權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5VWmotNU1iSkFLNGxOWVZwN2dJQXlZX3Y0VnZPVm9sTVY0VWNJbnRzanhjU0RwbmlkM0ZkZk1ZN3JuVzhBTGhwRFpBam0tUQ?oc=5>) 

---

📌 **WordPress 快取外掛 WP Rocket 的嚴重漏洞被用於企圖入侵網站 - iThome**

iThome 報導，WordPress 快取外掛 WP Rocket 中的嚴重漏洞已被用於企圖入侵網站。

**參考來源:** [WordPress快取外掛WP Rocket重大漏洞被用於嘗試入侵網站 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5oMDExb2FkMlFtR3AwOUpQcUxYZ0NLVHpFcUhCaFZPbXF5WWRoWVFETS05czB2WEQ3OTVuc0xCRDZwd28yRGtEVG1YZ2p3UQ?oc=5>) 

---

📌 **新的 GitDoor 與 GraphDoor 後門濫用 GitHub 與 SharePoint 隱藏 C2 通訊**

iThome 報導，GitDoor 與 GraphDoor 後門利用 GitHub 與 SharePoint 隱藏命令與控制通訊流量。

**參考來源:** [新型GitDoor、GraphDoor後門濫用GitHub與SharePoint，隱匿C2通訊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5rS21YUFluM1BuRXoyM1FDVmtpWVJKN2xJcjlLcUlCbzB2dEYwVnl1dlcxdFVUTXFjZGFKMDFaSFpQdnVtTmZqcG9lVm9pUQ?oc=5>) 

---

📌 **CISA 警告威脅行動者使用 AI 代理工具攻擊美國政府機關**

iThome 報導，CISA 已警告威脅行動者正利用 AI 代理工具攻擊美國政府機關。

**參考來源:** [CISA警告駭客利用AI代理工具攻擊美國政府機關 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5fTF96NjRFb2RtU3dPazVqVHR1VDVLZEpVRlJqOGJ3VkotRmNmQ1hJVHRyU081WFMzaG1hZS1uRGF5bnVKX3pkNTlEN1dvUQ?oc=5>) 

---

📌 **Cacti 4HTTP2Shell 漏洞遭到利用嘗試，四天內超過 1,800 次攻擊**

iThome 報導，四天內針對 Cacti 4HTTP2Shell 漏洞的利用嘗試超過 1,800 次。

**參考來源:** [Cacti漏洞4HTTP2Shell遭嘗試利用，4天出現逾1,800次攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5iWTE5cHE2ZUZlZE5iMWJCOWhhQl9jMFg1RVljeW9zSHJEZXE3RlZjd3h3WWdEWlRUeE50eXZmYWJqZFpGUXdaZ0FiX3h3Zw?oc=5>) 

---

📌 **日本電力公司 JERA 確認遭駭事件，428 筆紀錄外洩，供電未受影響**

iThome 報導，日本主要發電公司 JERA 確認一起駭客入侵事件，428 筆紀錄遭外洩，但表示供電未受影響。

**參考來源:** [日本大型發電公司JERA證實遭駭客入侵，428筆資料外流但供電未受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9JYkgyTVc3LUZwVlF5dDRUcjBrMWlSZEEzQ1NjYTVZZEJNU1lhVkV0ZlYzanhpdDQzUENCRzNCVFh5cy1JS3ZJdmIwcjcwQQ?oc=5>) 

---

📌 **Erlang/OTP TLS 關鍵漏洞可導致伺服器偽冒，並可能攔截加密流量**

iThome 報導一項嚴重 Erlang/OTP TLS 漏洞，可能讓攻擊者偽冒伺服器，並攔截加密流量。

**參考來源:** [Erlang/OTP TLS重大漏洞可偽冒伺服器，攻擊者可能藉此攔截加密流量 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAySEpVN0hybEUtcW1zVC1LX29QS05ZOTNaU0I0QzF2UzAtZXJsVkxRaVIyVG5GLWNlaVAtUURJYUVnTTEzR25SOWxjZF9SZw?oc=5>) 

---

📌 **懷疑 Westberry 資訊系統遭駭客攻擊，委外安全公司協助調查**

iThome 報導，Westberry 資訊系統遭駭客攻擊的嫌疑，並委託外部網路安全公司協助調查。

**參考來源:** [西柏資訊系統疑遭駭客攻擊，已委外資安公司協助調查 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBydVdVYWMyQi1YMHp6M0ZnTWt4MW8tb3JxUjFQR0R4Vm9aQ1otXzktTWN3NHhVZW1IX1o1aElpUkQzU2oxUEJCVkc5YUpsdw?oc=5>) 

---

📌 **Anthropic 的 AI 量子發現使未來加密備受檢視**

TechTarget 報導，Anthropic 釋出四篇論文與來自內部研究 Claude 模型的數學證明，內容關於 ML-KEM 密鑰封裝與 ML-DSA 數位簽章。密碼學事件檢討小組將這種理論量子攻擊所需規模描述為「星系級」，需要龐大的量子運算能力，且尚未有威脅真實世界系統的可行路徑。Anthropic 表示，這些發現係由 Claude 所發現，並由 AI 模型將其轉譯為 Lean 4 證明檢查軟體，但這些檢查並未證明已部署的加密系統可能被破解。

**參考來源:** [Anthropic’s AI quantum findings put future encryption under scrutiny - TechTarget](<https://news.google.com/rss/articles/CBMiqwFBVV95cUxQOEl6RTFqNW9NSVpwUm43UXY4VkJCZExGMEI1blRsT2xYVklHOVJVWG13bjNGY3dwbTl0dnQ3MFVrcC1oeHk5dUlHLTY3Q1RSVU1HNXUtWTZ3RU42Nm96SWJlNlpGNHhFWDhvOVA4RU52UzVLTXVvM2JaLXI1OFhvQ1BtcnJzM3k4NHRvcGxEaTMxWW5tcFNrTGxvcVo1aFotVFNiNWpTX2ZMR1k?oc=5>) 

---

📌 **RuneScape 資料外洩促使用者變更密碼**

Xakep 報導 RuneScape 發生資料洩漏，並建議使用者變更密碼。此則僅有標題的報導未提供暴露數據、受影響使用者、時間或攻破機制的細節。

**參考來源:** [У RuneScape произошла утечка данных. Пользователей просят сменить пароли](<https://xakep.ru/2026/12/01/runescape>) 

---

📌 **Anthropic 發現加密缺陷，但無立即威脅**

Bloomberg 報導 Anthropic 發現加密缺陷，但沒有立即威脅。此則僅有標題的報導未提供受影響演算法或利用可行性的技術細節。

**參考來源:** [Anthropic Discovers Encryption Flaws Though No Immediate Threat - Bloomberg](<https://news.google.com/rss/articles/CBMirwFBVV95cUxNeG1wbER1NkpHeHpqR25WQ2tHWVRaN1NKbnE4UkI1ZVY5WVdJYnZRNDFpRVk3RkJnWDJqdFdvQUlvSEg4TDdjYzN5UzJnUXhZNllNaUlDekNFR19MWU5kSXBqay1DbW12NDRGV05WcnhrUkpVX0M3OE0za1o3OXVNTThud2ltcEtocG9VX2FXSFlubnlBb1IteThtYWZvNFR2eU5TQnFNU2tuZDZjWGlV?oc=5>) 

---

📌 **CISA 警告駭客正利用 AI Agent 工具攻擊美國政府機構**

iThome 報導，CISA 於 12 月 2 日發出警告，指出駭客正利用 AI Agent 工具攻擊美國政府機構。此為僅限標題之報導；任何客戶影響皆應視為條件性的，並等待完整報導以確定技術範圍。

**參考來源:** [【資安日報】12月2日，CISA警告駭客利用AI代理工具攻擊美國政府機關 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8tdXFxdXhhVnAyd0J0YXZVZmNGMmRBa20wMGpyaENiMHRGMVg2dUNXVy1sVEViUnpOb0J0ck5MSjFrS2l6cnJFbzM5OGNodw?oc=5>) 

---

📌 **Grok 隱私權政策：xAI 收集哪些資料以及誰能查看**

Fello AI 僅限標題之報導概述了 xAI 透過 Grok 收集的內容以及誰可以存取這些內容。任何客戶影響皆應視為條件性的；現有來源中並未包含完整的技術細節。

**參考來源:** [Grok Privacy Policy: What xAI Collects and Who Sees It - Fello AI](<https://news.google.com/rss/articles/CBMiSEFVX3lxTFBKV3daSXF4Q29FNnFxY0ttV2RBTTRzYkw1X2x0VE81RW1yZzFFS1kwRmNXV0tCMlF5VVAxYTBzYzJIdnlqMV9tYw?oc=5>) 

---

📌 **研究人員展示透過重新註冊網域來劫持 Kokoro 模型 Hugging Face 帳戶的方法**

iThome 報導，研究人員展示了一種僅透過重新註冊網域即可劫持 Kokoro 模型 Hugging Face 帳戶的方法。此為僅限標題之報導；尚未有已確認的入侵或實際生產環境中的利用案例報告。

**參考來源:** [研究人員示範劫持Kokoro模型Hugging Face帳號手法，僅需重新註冊網域 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1GNk9KMEVDc25lMTBUVmlab1lXcjBpRU5KV3NaMmxFcVRaTUpjdXl2TWFxSUFYNXpnNDNWNVUzZUM3aVhvaFg4U1FrNU1FQQ?oc=5>) 

---

📌 **Grok Bot 安全：Gen Digital 考慮為 AI 助理提供防毒防護**

SiliconANGLE 報導，Gen Digital 正探索為 AI 助理提供防毒防護，重點放在 Grok Bot 安全。

**參考來源:** [Grok Bot security: Gen Digital eyes antivirus for AI assistants - SiliconANGLE](<https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT0REMDZZeUF6YzREYWhNT1J6NUdWSFRkcHBNN3hrdGJpNHg5TTVhV2Q5MmdNZmRyX0VodEhzR055U1g0MWRsWExMSEF4eWZZODJ6WGN0NHN5NUpXTFg3U0RURXpmQVpSRVVkMTBkaE8zTVpCRkxWSXp3aE0zeG13XzcySUp0bFdwNWdNd3hzaTN3UGE5YWUwOUlLa3k3WExqNlZtemFZQWhfa28?oc=5>) 

---

📌 **韓國警方在 Anthropic 向 FBI 通報 Claude 炸彈威脅後搜查住宅**

MLQ.ai 報導，在 Anthropic 向 FBI 通報透過 Claude 做出的炸彈威脅後，韓國警方搜查了一處住宅。

**參考來源:** [Korean police search home after Anthropic flags Claude bomb threat to FBI - MLQ.ai](<https://news.google.com/rss/articles/CBMimgFBVV95cUxPTmpOOGxfeG5ybUsxZDVqeWFBYmRteDY1aUtIYUJXNzJVaVN4aGFpZHg5eGZfTms3Y0ZMVGJYcFU0bGZyVmpqZ3FCMEhSUWNSX0JyQVcycTNGV21tUGoyU1h4ekJ3VEdLS2V6TVRJVm1NeWpSRDFKaWVIaW9ORl9Mamg4SElfbC1RLXU2cUFsVFpUY2ZnNmdVbXhn?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261202-1-1796228511286 -->
