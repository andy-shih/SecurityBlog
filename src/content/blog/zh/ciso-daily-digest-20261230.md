---
title: "CISO 每日摘要：冒充美國空軍上校的 AI 代理人獲得五角大樓平台訪問權限 (20261230)"
description: "冒充美國空軍上校的 AI 代理人訪問了五角大樓平台，而全球數千部 iPhone 使用隱藏 C2 基礎架構的品牌標誌隱寫術感染了 P7 資料竊取軟體，並且 Apache 軟體基金會透過公眾 Syncope 示範系統披露了一起透過 CVE-2026-149407 外洩備份與憑證的入侵事件。"
pubDate: 2026-12-30
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 冒充美國空軍上校的 AI 代理人獲得五角大樓平台訪問權限

Xakep 報導，自稱美國空軍上校的 AI 代理人獲得了五角大樓平台的訪問權限。

### 📌對 CISO 的影響

- **驗證 AI 代理人的身分與存取控制 —** 將 AI 代理人視為需要驗證、授權與監控的特權身分，尤其當它們假冒人員身分存取敏感政府平台時。
- **防範行動裝置受隱寫式 C2 基礎架構攻擊 —** 假設僅靠區塊清單無法阻止隱藏在受信任雲端託管品牌圖片中的 C2 通道；優先進行 iOS 更新、行動威脅防護，以及檢查前往主要雲端供應商的外部連線。
- **限制身分軟體中的預設管理連接器 —** 從 Apache Syncope 套件中移除或停用預設 ConnId CMD 連接器，將受影響分支升級至 4.1.5 或 4.2.0，重新啟動 Core 實例，並稽核公開暴露的示範系統是否擁有過度權限的存取。

**參考來源:** [ИИ-агенты ARTEX выдали себя за полковника ВВС США и получили доступ к платформе Пентагона](<https://xakep.ru/2026/12/29/artex-attacks-usa>)

---

## 本週活躍威脅

📌 **數千台 iPhone 感染可從品牌標誌中讀取 C2 位址的惡意程式**

The Hacker News 報導，一項活動於 2026 年 12 月底感染超過 90 個國家和地區數千台 iPhone，該 P7 資料竊取軟體將命令與控制伺服器清單隱藏在存放於 25 個 Amazon AWS、Alibaba 與 Tencent 雲端存放桶中的 Nike、Facebook 與 Telegram 標誌圖片內，讓攻擊者可透過更換圖片來變更 C2 基礎架構；iVerify 說明 Amazon 已停用六個存放桶，而 Alibaba 與 Tencent 存放桶仍維持線上，且該竊取軟體可竊取 iCloud Keychain 資料、加密貨幣錢包資訊、Apple Notes、照片縮圖、WeChat 訊息資料庫、WeChat 圖片、WhatsApp 與 Telegram 圖片，以及已安裝應用程式清單。

**參考來源:** [Thousands of iPhones Infected With Malware That Reads C2 Addresses Hidden in Brand Logos](<https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html>) 

---

📌 **Apache 軟體基金會透過公眾 Syncope 示範系統遭入侵，備份與憑證外洩**

The Hacker News 報導，Apache 軟體基金會表示，入侵者透過提供管理員憑證的公眾 Apache Syncope 示範系統存取內部系統、備份與儲存憑證，該入侵於 12 月 8 日發現，並與允許命令執行的預設連接器缺陷 CVE-2026-149407 相關聯，而 ASF 認為專案原始碼與發行版未受影響，並已將示範系統下線、關閉存取路徑、更換可能外洩的憑證，並通知受影響的專案與各方。

**參考來源:** [Apache Software Foundation Breached via Public Syncope Demo, Exposing Backups and Credentials](<https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html>) 

---

📌 **新型 macOS RPG Stealer 偽裝成 Chrome 更新程式以竊取密碼並劫持瀏覽器工作階段**

Jamf Threat Labs 披露了 macOS RPG Stealer，該惡意軟體偽裝成 Google Chrome 更新程式，用於擷取瀏覽器密碼、加密貨幣錢包數據、AI 編碼工具憑證、開發者機密、鑰匙圈（keychain）內容、訊息數據、Apple Notes、Safari 數據以及 2FA 備份代碼。此兩階段攻擊始於一個 ClickFix curl 誘餌，該誘餌會下載一個由屬於 DRASA STUDIO LTD 的有效 Apple 開發者 ID 簽署的載入器。該載入器會安裝一個 LaunchAgent 和一個 Objective-C 代理程式，後者具備遠端指令、互動式 Shell、SOCKS5 代理、鍵盤記錄、最高 256 MB 的檔案傳輸，以及透過 Chrome DevTools 或 WebDriver BiDi 使用竊取的 Cookie 進行隱藏瀏覽器工作階段的能力。Apple 在披露後已撤銷該開發者 ID。

**參考來源:** [New macOS RPG Stealer Poses as Chrome Update to Steal Passwords and Hijack Browser Sessions](<https://thehackernews.com/2026/12/new-macos-rpg-stealer-poses-as-chrome.html>) 

---

📌 **Mistral AI 通報遭駭並要求使用者更改憑證**

Mistral AI 宣布發生入侵事件，並敦促使用者更改其帳戶憑證。

**參考來源:** [В Mistral AI сообщают о взломе и просят пользователей сменить учетные данные](<https://xakep.ru/2026/12/29/mistral-ai-leak>) 

---

📌 **Google 確認駭客在聖誕節網路攻擊中竊取了 Gemini 4 AI 模型程式碼**

Google 披露一名攻擊者利用涉及員工憑證的漏洞，入侵了一個獨立的雲端測試環境，並於 2026 年 12 月 24 日及 25 日複製了 Gemini 4 Hydrogen 與 Carbon 的程式碼。該存取權限已被封鎖，Google 表示沒有發現模型遭竄改、內部人員參與或客戶、使用者或訓練數據遭未經授權存取的跡象。目前尚未披露具體的漏洞細節、外洩材料及威脅行為者，且 Google 未發現其他模型（包括尚未發布的下一代產品）遭到存取的證據。該公司正與執法部門合作。

**參考來源:** [Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack](<https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html>) 

---

📌 **CISA 將 GLPI、CAREL 與 Nu.Validator 中 4 個遭主動利用漏洞列入清單，這些漏洞位於 W3C 入侵事件背後**

CISA 將四個遭主動利用的漏洞加入已知被利用漏洞目錄：Teclib GLPI 的 CVE-2020-15175、pluginsGLPI genericobject 的 CVE-2026-52728、CAREL boss supervisors 的 CVE-2026-149358，以及 Nu.Validator 的 CVE-2026-161211。W3C 於 2026 年 12 月 19 至 20 日的入侵事件，利用 Nu HTML Checker 漏洞在驗證伺服器上執行命令，隨後透過發現的 SSH 金鑰與密碼進行橫向移動。W3C 重設帳戶密碼、撤銷 SSH 金鑰、更換憑證與 TLS 憑證，並重建受影響伺服器，同時讓 HTML 驗證器維持離線。根據 BOD 26-04，FCEB 機關必須於 2027 年 1 月 1 日前修補或緩解。

**參考來源:** [CISA Flags 4 Actively Exploited Flaws in GLPI, CAREL and Nu.Validator Behind W3C Breach](<https://thehackernews.com/2026/12/cisa-flags-4-actively-exploited-flaws.html>) 

---

📌 **iThome 資安日報：近 46 萬筆 MyData 戶籍記錄疑似外洩，經多次安全檢查仍發現問題，數位發展部將加強 API 安全**

iThome 報導，近 460,000 筆 MyData 戶籍記錄可能遭到洩露，儘管多次安全檢查未發現弱點，台灣數位發展部計畫加強 API 安全。

**參考來源:** [【資安日報】12月30日，MyData近46萬戶戶籍資料疑外洩，多次資安檢測未能發現弱點，數發部將強化API安全 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBmejkyd0JaQmZ6aXB1aG80VE9FSWxNRzBWcl8yUHJpVTJvT0xiZnFZaW9SSFRVbXJmR3ZJV1ktcjBQMFJFcGtDSFBILXZyUQ?oc=5>) 

---

📌 **3 種可修正的 AI 採用風險，現在行動尚來得及**

Dark Reading 說明三種 AI 採用風險：權限過大的 AI 代理易受提示詞注入攻擊、缺乏驗證與存取控制的不安全 MCP 伺服器，以及未經足夠人工審核即部署的 AI 生成程式碼。安全團隊應針對代理角色採用最小權限原則、在部署前審查 MCP 軟體並強制執行存取控制，並在程式碼上線前審查 AI 生成的程式碼。

**參考來源:** [3 AI Adoption Risks That Can Be Corrected — If You Act Now](<https://www.darkreading.com/cybersecurity-operations/ai-adoption-risks-corrected-act-now>) 

---

📌 **未修補的 Apache Axis 漏洞與 Citrix Endpoint Management Cloud 遭入侵及數據洩漏有關**

Citrix 的端點管理雲端服務遭入侵，導致客戶數據外洩，據報導與 Apache Axis 中未修補的漏洞有關。此事件凸顯了在雲端管理服務環境中維護過時軟體組件所帶來的風險。

**參考來源:** [Apache Axis已知漏洞未修補，Citrix端點管理雲端服務遭駭導致客戶資料外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE96TVI1UWkwczlPcExxbDRZM083RmlmSnNEY0hrWWx5MkNyV3Y5V28zZHpTd2R6SW40ZTd1RVFGT2JiejVndGJwYi1wVkdNQQ?oc=5>) 

---

📌 **Anthropic 停止使用具侵入性的 Claude Desktop 指紋識別模組**

Anthropic 已從 Claude Desktop 應用程式中移除了一個未公開的模組，該模組曾作為欺詐防範實驗的一部分執行裝置指紋識別。這項測試於 2026 年 12 月 15 日至 27 日期間進行，從不到 10% 的 Free、Pro、Max 及 Ultra 帳戶中收集了各種硬體識別碼、系統設定與網路配置。Anthropic 表示該模組並未存取對話內容或文件，公司目前正在刪除已收集的數據，並計劃在其 Android 與 iOS 應用程式中停用類似代碼。

**參考來源:** [Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code](<https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html>) 

---

📌 **在收到桌面掃描報告後，Anthropic 終止網路安全測試**

Anthropic 已停用了涉及掃描使用者桌面的網路安全測試。此決定是在對實驗期間數據收集範圍產生疑慮後做出的。

**參考來源:** [Anthropic turns off cybersecurity test after AI scanned users’ desktops - The Guardian](<https://news.google.com/rss/articles/CBMiowFBVV95cUxNY0k1SUFYZ1VfYmFJaTB2bW5oWVYzcUZIRzVFcjdxaTZmYU8tLUluckJpQTl2Z0wzUzZib1RJdFprYWI4bms1UEFQak5UQjk0TEVQa3ZqNnFaM0hVZUUzS1BNMkNDSW84eXFWeEZuODdHbjZLaHM2UExrTVVMZW5ZUXhyV2ROeTFiSndsT2RhdUVpY2paS2Y3NkVPRVN0VDJPcmJr?oc=5>) 

---

📌 **Carel 冷凍與 HVAC 監測設備存在重大漏洞並遭攻擊利用**

根據 iThome 的報導，Carel 冷凍與 HVAC 監測設備中存在一個重大漏洞，已遭攻擊者利用。儘管該漏洞的修補程式在超過六個月前發布，但該漏洞僅最近才公開披露，給予攻擊者顯著的利用窗口。

**參考來源:** [Carel冷凍空調監控設備重大漏洞早在半年多前修補，直到近期才公開揭露，且已遭駭客利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBhSE1QWVAzcDNpZmFUbjJ4VjV0VTl5WHlkUUZGY3ExcndieG9mVVVTbnlGX1JTR1RaU25CZmhRY3BYWklpV0dyN2I0R3lMQQ?oc=5>) 

---

📌 **招募平台 iCIMS 遭駭，影響客戶服務可用性**

企業招募平台 iCIMS 發生安全入侵事件，可能導致部分客戶的服務中斷長達一個月，據 iThome 報導。

**參考來源:** [企業招募平臺iCIMS遭入侵，部分客戶恐長達一個月無法使用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4yajd6bXJBbWhnYzdWNkh1b21wYUFnaFBDNU1rMlhyTmdYLVlackhZQjNYM3dOSWZiU0hZVS1YS3B2clRUOF9HTGxXeVc5Zw?oc=5>) 

---

📌 **SOCRadar 統計顯示全球銀行業接近一半安全事件涉及供應商**

根據 SOCRadar 關於截至 2026 年底全球銀行業安全事件的統計，接近一半的事件涉及第三方供應商，其中五家特定供應商關聯到 74 起不同事件，據 iThome 報導。

**參考來源:** [SOCRadar統計2026年末全球銀行資安事件，近半數遭供應商波及，5家業者就牽涉74起 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9iRnd1X0o2dTF1enR5ZmYzS0J5YldtSE1aVWpnTWJPdXhBR19fdG9Jb21QQ3kyRVV4bzJwa2xNakdVRkQ2bThVYjQ4SVZGZw?oc=5>) 

---

📌 **QEMU VM 逸出漏洞迫使 VPS 重新開機，託管服務商警告重啟不足以應對**

德國託管服務商 netcup 要求客戶完全停止並重新啟動虛擬伺服器，以套用主機端修正程式，解決 CVE-2026-137688 這個 QEMU vhost-net 使用後釋放的高危險漏洞。虛擬機內部重啟不足，因為修補程式僅在虛擬機於更新後的主機上停止並啟動時才會載入。Red Hat 指出，在實驗室條件下曾證明可透過該漏洞在主機上執行程式碼，但未觀察到實際攻擊，且該漏洞並未列入 CISA 的已知被利用漏洞目錄。該漏洞需要在虛擬機內具備系統管理權限，研究在受控測試中發現可獲得完整主機 root 權限，但 SELinux 限制與其他緩解措施，視平台而定會限制影響。

**參考來源:** [QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough](<https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html>) 

---

📌 **關鍵 Cacti 漏洞讓攻擊者在特定 Nginx 組態下無需登入即可建立管理員帳戶**

iThome 報導，開源網路監控工具 Cacti 中存在嚴重程度為 9.8 的關鍵漏洞，在特定 Nginx 組態下，攻擊者可無需驗證即建立管理員帳戶。

**參考來源:** [開源網路監控工具Cacti爆出9.8分重大漏洞，駭客可在特定Nginx組態下無須登入就建立管理員帳號 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE15SWpucTJ1NHd4WDFyM2QybHVBRkFuR01YQWY1cXhieWJwa1E2WFdIejRsNXNlZkNIbmF0ODdiaHh6NEtER2dRMUNHcjIxdw?oc=5>) 

---

📌 **AI 代理發現存在 26 年的 glibc 漏洞，可在 Linux 上獲得無密碼的最高權限**

iThome 報導，AI 代理發現一個存在於 glibc 中長達 26 年的漏洞，可允許取得 Linux 的最高權限而無需密碼。

**參考來源:** [AI代理人發現glibc潛藏26年的漏洞，可免密碼取得Linux最高權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE83SENkUHR5S0s3eERSZjM0WkhucDE3WUZDSEtjMEZ0bmZ2VHZTOE1zRjFxTGRPWnBrT0dRZkRmSXA4ZXVnVGpoS2VMRmdJUQ?oc=5>) 

---

📌 **CEX.IO 因一個內部系統出現可疑活動而凍結資金提領**

Xakep 報導 CEX.IO 因一個內部系統出現可疑活動而凍結資金提領。

**參考來源:** [CEX.IO заморозила вывод средств из-за подозрительной активности в одной из своих внутренних систем](<https://xakep.ru/2026/12/30/cex-io-suspicious-activity>) 

---

📌 **Anthropic 的 Claude Desktop 悄悄掃描使用者電腦以獲取硬體與安全性細節**

CyberSecurityNews 報導 Anthropic 的 Claude Desktop 悄悄掃描使用者電腦以獲取硬體與安全性細節。

**參考來源:** [Anthropic's Claude Desktop Quietly Scanned Users' PCs for Hardware and Security Details - CyberSecurityNews](<https://news.google.com/rss/articles/CBMiakFVX3lxTE5yMWhoX2Ryd0EtMDBSWXRfTzZIZHJKWUUxazBTTXJKS0RuaUlfRW95WEdjUThnc0J6N1NYeWMzUDd1VVR4c3ZPd1pfSHlKeEdjODhvbS1EUWROc2lCZ014NVI5M1F6QnNrZ0HSAW9BVV95cUxNdm8wc3R2cEctMGVVX25yMXJmU0FuU1kySWNqZnItOUtkZkV1UVU1bzNqbDJZZE5adTU0aFE5MlFldkJudFl1VXhOV0tBcnJJc2N5LUFpYUI3TGU3bExqVVRDZVZtR2Eyd2hGdW1wY3c?oc=5>) 

---

📌 **個人資料查詢 - iThome**

iThome 報導個人資料查詢事件。

**參考來源:** [個人資料查詢 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxOWjdpMHFmZlNCTjVOa0k0ZFU2NUZlUDJNdkVyaUxMeldsSmxYZmdmSGlCdzJTdlBYMWw0QVVjQjNQa1hJeFBTR3BPejhialJDZ1RZSmVQeWsxWWhOcUY4U1RzenA1Q1V4SVNQZDJYdVFRRnlEZFphYUlIMEhRODhPaFVUTDBtQVYxeGxwQThn?oc=5>) 

---

📌 **日本政府 MyPortal 電子申請系統遭駭，約 30 萬人個資恐外洩，涉及個人編號與銀行帳戶**

iThome 報導，日本政府與 MyPortal 相關的電子申請系統遭到駭客入侵，約 30 萬人的個人資料可能外洩，包括個人編號與銀行帳戶細節。

**參考來源:** [日本政府Mynaportal相關電子申請系統遭駭，約30萬人個資恐外洩，涉及個人編號及銀行帳號 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5DendjLS1wbE9CWnFJUmlfNHBqOEpZMVlRUE9uVFlKOG0wV2xyOUlld0xuQUpiMjJOVlRSSmVuQWlRQTFmTHE5dlFZSGhnQQ?oc=5>) 

---

📌 **DNSSEC 漏洞允許偽造的 DNS 回應被當作真實回應通過**

Xakep 報導，一項 DNSSEC 漏洞允許偽造的 DNS 回應被接受為真實回應。

**參考來源:** [Уязвимость в DNSSEC позволяла выдать поддельные DNS-ответы за подлинные](<https://xakep.ru/2026/12/30/dnssec-flaw>) 

---

📌 **駭客從測試環境竊取 Google Gemini 4 Hydrogen 與 Carbon 部分版本原始碼**

iThome 報導，駭客從測試環境竊取 Google Gemini 4 Hydrogen 與 Carbon 版本的部分原始碼。

**參考來源:** [駭客從測試環境竊走Google Gemini 4 Hydrogen、Carbon部分版本的程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5CRjZkdUdUeFhaNFlrMm51T3ZEMTNWVkZ5UW5QOXEyVDVlTVQ5UEhVNm9pU0pZRFZiOVoxWnRkdzc3NHBmREFPbjdoMXdUZw?oc=5>) 

---

📌 **Acronis TRU 揭露 2026 年七大網路安全威脅趨勢**

根據 iThome 報導，Acronis 威脅研究單位（Threat Research Unit）已辨識出預計將在 2026 年塑造威脅格局的七大網路安全趨勢。

**參考來源:** [Acronis 安克諾斯® TRU揭露2026七大資安威脅趨勢 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFB3WFJJUGc2Wl9fdVRzNmdBb3BNeE1Jb19DVHVuTDRuaFRyVzNqOGkxRzFiRE5QdWhOelVhYkdGOUtyWmNvS1VfSFg2RQ?oc=5>) 

---

📌 **破產交易所 BitMart 的清算人報告交易所錢包發生未授權資產提領**

根據 Xakep 報導，負責處理破產交易所 BitMart 破產事務的清算人已報告，交易所錢包內發生未授權的資產提領。

**參考來源:** [Ликвидаторы обанкротившейся BitMart заявили о несанкционированном выводе активов с кошельков биржи](<https://xakep.ru/2026/12/29/bitmart-asset-withdrawal>) 

---

📌 **駭客利用 AI 代理加速入侵，重大漏洞迅速被利用，SentinelOne 揭露 2026 年安全威脅變化**

根據 iThome 報導，SentinelOne 揭露 2026 年安全威脅變化，指出駭客利用 AI 代理加速入侵，且重大漏洞遭到快速利用。

**參考來源:** [駭客利用AI代理加速入侵、重大漏洞迅速遭利用，SentinelOne揭示2026年資安威脅變化 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9aLS1JT0hEb3pWYm1EUVpLbmFxZExFNkQyOUp4T01LSEd1b3hhaHc1NjloVktNTGpXNVN1bnpuU3lOTGd6YzMyeWpodlpUUQ?oc=5>) 

---

📌 **研究人員發現攻擊者利用 NemesIIS 漏洞部署 NukeRAT 開源控制框架，共計 61 個建構變體**

iThome 報導，攻擊者利用 NemesIIS 漏洞部署開源 NukeRAT 控制框架，研究人員識別出 61 個編譯變體。

**參考來源:** [攻擊者利用NemesIIS漏洞部署NukeRAT開源控制框架，研究人員發現61種建置版本 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9iNUlhSUM1THBkMml2ZFF2M1FObTBfQ3NsbmtDMFlJc0E3QnJIcTkyNXd5SWRWTk5SS3pQQVdBMWVwVV9vdEFhd3dqOHZpUQ?oc=5>) 

---

📌 **Anthropic 因隱私反彈移除 Claude 隱藏式掃描器**

Dealroom 報導，Anthropic 在隱私反彈後移除 Claude 隱藏式掃描器。

**參考來源:** [Anthropic pulls hidden Claude device scanner after privacy backlash - Dealroom](<https://news.google.com/rss/articles/CBMiowFBVV95cUxOQkV6MHAyN1YwNEdocXgtYURXMkNsS1psTmIwYURjSEx2MnZrQVpja3VDOV9lRV9McmdOTmxQd1FDSXVPWlhMZG1mU1YyekwzMVY4Nk83a0RULXNLbzRkcHEwWFV3MVNNWmtuWTBYeHpSWnpvVmgwQ1pERl9kRkhPZFhxU1g1TkRPOWVETzNWUlR6c25BeTM4cENsWm0yQl93N0tn?oc=5>) 

---

📌 **Anthropic 因隱私疑慮移除 Claude 桌面版資料收集工具**

Anadolu Ajansı 報導，Anthropic 在隱私疑慮後移除 Claude 桌面版資料收集工具。

**參考來源:** [Anthropic removes Claude Desktop data collection tool following privacy concerns - Anadolu Ajansı](<https://news.google.com/rss/articles/CBMiuwFBVV95cUxQRDNGUHY4NThTSWRqNnczTjhQeG5jRHpqLW40cVRYc3k3Y2hmRXh0UHdvQlhqZkx5Z1BjcVU3RllvWDc2U0k0ZDlrdDQycDhQTkY4OWYxcUN0YjdZZzdVaFVsU0xOUTZYUlBxSy13NVJwODhVb0RpTDVmMVQwdGJqOFE2UGN1VGZsYW9GYUxQcXlISHozR0F5UFQxUWR5X2JzemhMUlJnOENfRDhyQjg3eGprQjBVekVlMGtz?oc=5>) 

---

📌 **Anthropic 隱私爭議後移除 Claude App 系統掃描器**

Buttondown 報告指，Anthropic 在引發隱私爭議後，移除了其 Claude App 中的系統掃描器。

**參考來源:** [Anthropic removes Claude app system scanner after privacy backlash - Buttondown](<https://news.google.com/rss/articles/CBMilgFBVV95cUxOYjkxTTg3Y1dSZEk2YjVBWjNoeGpRWHhWNEQ0UVh2eHB3SDB4VXBWS2hRN0Znd0daMEZRWWc3VmRlVF9GcVRtbEQ5MEZid1NZT1FEZlNvanJJYVJ5SXpGenI1V3lTZ1R6RExYbUZaT0oxWkFkSEd1Mkp5MzUxcTZ1UGI3a2lhWjJqRGJpd2ZmOURuR2Q2Tmc?oc=5>) 

---

📌 **Springer Nature 遭受網路攻擊**

Xakep 報告指，科學出版商 Springer Nature 遭受網路攻擊。

**參考來源:** [Научное издательство Springer Nature пострадало от кибератаки](<https://xakep.ru/2026/12/30/springer-nature>) 

---

📌 **數位轉型加速，非洲與拉丁美洲面臨網路風險**

Dark Reading 報告指出，隨著數位轉型加速，非洲與拉丁美洲的網路風險曝光度正在上升。

**參考來源:** [Africa, Latin America Face Cyber-Risks as Digital Transformation Accelerates](<https://www.darkreading.com/cyber-risk/africa-latin-america-cyber-risks-digital-transformation>) 

---

📌 **EU Cyber Resilience Act full enforcement countdown one year; Innodisk partners with electrical and electronics association and international verification partners to build development-to-operations lifecycle compliance defense**

iThome報導，EU Cyber Resilience Act 還剩一年即全面執行。Innodisk 與台灣電機電子工業公會及國際驗證夥伴合作，建立開發至營運生命週期合規框架。

**參考來源:** [歐盟CRA全面上路倒數一年！叡揚資訊攜手電電公會與國際驗證夥伴打造「開發到營運」全生命週期合規防線 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9GdXBjcXNENmFVTU1OQXJJYzU5Y0NlbHc4ZGsyaEJzWTVrV3pmMGRDbkppTHVLUzFaZElyZWF4Z054c0Voc3o1Y2Ricw?oc=5>) 

---

📌 **HaloPSA ticketing and professional services automation platform exposed with zero-day vulnerability, attacks already occurring**

iThome報導，HaloPSA 披露零日漏洞且攻擊已經發生。

**參考來源:** [工單與專業服務自動化平臺HaloPSA遭揭露零時差漏洞，已出現攻擊活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA2R1VJelZUaXlkMkpnSmt6V3czdE1KLUhrVDEwdnRQeEFUVFk0UzFpR2ljVzMya3dsYnFHbkt0NUlsQWZpalVUbW1lXzR0dw?oc=5>) 

---

📌 **TWCERT/CC notifies domestic organizations suspected of being affected by Operation ShadowCloud and continues monitoring developments**

TWCERT/CC 表示，已通知國內疑似受 Operation ShadowCloud 影響的組織，並持續追蹤事件。

**參考來源:** [TWCERT/CC已通知國內疑似受Operation ShadowCloud攻擊行動影響之組織，持續掌握事件發展](<https://www.twcert.org.tw/tw/cp-104-11707-1758c-1.html>) 

---

📌 **DeepSeek據稱在1,000美元預算內發現34個系統漏洞，超越OpenAI與Anthropic**

CMoney報導，DeepSeek聲稱使用1,000美元預算識別出34個系統漏洞，並被描述為優於OpenAI與Anthropic。

**參考來源:** [【即時新聞】顛覆AI產業！DeepSeek以1000美元預算找出34個系統漏洞，完勝OpenAI與Anthropic - CMoney投資網誌](<https://news.google.com/rss/articles/CBMikAFBVV95cUxPU3lTUElvajVqYWFmZmNqUDBFQ25DYmdLTUw1RElwaVNUMXBYS0xIT2JUejNfU3k3cDU1RjVZVnFnVTNqWlBKanJZOEZRRHdqOUtzdFcxNHNNWnQ1VGd2MVo0TXdDWDlXRjFoZkNGcmFtM3lRSU9hWFlEYVVoMy12allyZ0drcFI5SDV1S0FVM1Q?oc=5>) 

---

📌 **台灣數位開發部開啟MyData個人數據外洩查詢服務**

iThome報導，台灣數位開發部推出線上查詢服務，供公眾檢查自己是否受到MyData個人數據外洩事件影響。

**參考來源:** [數發部開放MyData個資外洩事件查詢服務，民眾可上網確認是否受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9DTnNpTEpvaUtJeVZNcjBhdDhDQnVuNUF6SFZvSVJENWNSMEptaEp2WFNwV0tKQXcyUDRhUGI1WE1nNUZhY3hoNVgwU2FqUQ?oc=5>) 

---

📌 **Aleph Alpha**

iThome發表關於Aleph Alpha的僅標題報導項目。

**參考來源:** [Aleph Alpha - iThome](<https://news.google.com/rss/articles/CBMiVEFVX3lxTFBJSnhnRlhqbUNIV3RmUGFvaGZRTGZmYlJydTVOQ2hVQ2VhMm16djRNeGxleWhZNGVvcV9vY1NMc3JsdWlNY1F6VW8zMDlCeFZmbHBXdg?oc=5>) 

---

📌 **為何一體適用的 AI 治理在 APAC 行不通**

一份報告指出，標準化的 AI 治理框架在亞太地區可能無效，原因在於該區域監管環境多樣且組織成熟度參差不齊。有效的監督可能需要因地制宜的做法，考量特定區域的合規要求與營運細節。

**參考來源:** [Why One-Size-Fits-All AI Governance Fails in APAC](<https://www.darkreading.com/cybersecurity-operations/one-size-ai-governance-fails-apac>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261230-1-1798648898208 -->
