---
title: "CISO 每日摘要：JPCERT 週報涵蓋包括主動受攻擊的 SonicWall、ServiceNow、Barracuda、Drupal、Oracle、Vite、Cisco 與 AI 代理 .NET 攻擊在內的多個漏洞 (20261223)"
description: "JPCERT 的每週漏洞摘要確認多個企業產品正被主動攻擊，微軟詳細說明 Ivanti 入侵行為者如何通過自建應用程式密碼和憑證在憑證輪換後仍維持對 Microsoft 租用戶的存取，而 Bitdefender 標題報導 Binance 63 億美元的加密貨幣盜竊案源於一次虛假求職面試。"
pubDate: 2026-12-23
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## JPCERT 週報涵蓋包括主動受攻擊的 SonicWall、ServiceNow、Barracuda、Drupal、Oracle、Vite、Cisco 與 AI 代理 .NET 攻擊在內的多個漏洞

JPCERT/CC 於 12 月 23 日發布的週報列出了 12 月 13 日至 19 日期間的 23 項安全事項，涵蓋 Google Chrome、SonicWall、ServiceNow AI 平台、WordPress Meta Box 外掛程式、Yamaha 無線存取點、GroupSession、Hinemos、Barracuda 電子郵件安全閘道、Drupal、NEC 平板電腦、Apache Tomcat、Firefox、Oracle 產品、GitLab、Apple 產品、Cybozu 遠端服務、EC-CUBE 支付模組、Vite、JPRS 憑證重新發行、Node.js V8 JSON.parse 記憶體損壞、PHP、Cisco ASA/FTD 堆積緩衝區溢位，以及 AI 代理 .NET Framework 攻擊案例。多項事項確認正被主動攻擊：可能的 SMA 1000 系列攻擊 (CVE-2026-152654)、ServiceNow CVE-2026-138442 的有限確認攻擊、針對 Meta Box AIO 的觀察到的攻擊嘗試、針對 Barracuda 電子郵件安全閘道和 Drupal 核心的確認攻擊、通過 Oracle XML DB XDB 進行未經身份驗證的遠端作業系統命令執行 (CVE-2026-127507)、確認的 Vite 攻擊 (CVE-2026-140097)，以及針對 Cisco ASA 和 FTD 的確認攻擊 (CVE-2026-131524)。JPCERT 亦發布了一個 AI 代理案例研究，顯示通過 CVE-2026-142748 導致入侵，進而對國內組織實施快速竊取資訊，而 JPRS 已撤銷因序列號不合規而於 11 月 5 日前發行的伺服器憑證，並敦促受影響環境更換並驗證憑證。

### 📌對 CISO 的影響

- **優先修補正在被主動攻擊的企業產品 —** CISO 應將 SonicWall SMA、ServiceNow AI 平台、Barracuda 電子郵件安全閘道、Drupal、Oracle XML DB、Vite 和 Cisco ASA/FTD 視為緊急修補目標，因為 JPCERT 確認或報告了攻擊嘗試，並應驗證修補狀態，而不應假設暴露等於妥協。
- **將 Ivanti 事件回應擴展到憑證輪換之外 —** 安全團隊必須審核自 12 月 17 日以來添加到 Microsoft Entra 應用程式和服務主體的未經授權密碼和憑證，保存即將過期的 Entra ID、Graph 和郵箱審計日誌，並輪換在搜尋的郵箱中發現的任何密碼，因為僅更換被竊取的 Ivanti 憑證無法移除攻擊者添加的存取權。
- **加強身份和郵箱監控以防範 AI 協助攻擊 —** CISO 應監控自動化或代理式攻擊工具行為、異常應用程式憑證添加，以及針對密碼、機密、VPN 和 API 金鑰等術語的郵箱搜尋，同時認識到 AI 代理攻擊可以壓縮入侵和資料竊取時間表。

**參考來源:** [Weekly Report: Google Chromeに複数の脆弱性](<https://www.jpcert.or.jp/wr/2026/wr261223.html>)

---

## 本週活躍威脅

📌 **幕後黑客駭入 Ivanti 後，使用自建應用程式密碼登入 Microsoft 租用戶**

微軟表示，竊取 Ivanti 雲端服務台憑證的攻擊者在 12 月 18 日至 21 日期間，將他們自己的用戶端密碼和憑證添加到受影響租用戶中的其他 Microsoft 應用程式和服務主體，這意味僅輪換憑證可能無法移除攻擊者存取權；微軟將登入金鑰 ID 與新添加的密碼相匹配，大多數嘗試失敗但多個租用戶中的添加成功，在一些環境中，Storm-3429 檢索了儲存帳戶金鑰和 AKS 系統管理員憑證，儘管未報告這些金鑰的隨後使用；攻擊者透過 Microsoft Graph 搜尋郵箱中的憑證相關術語並檢索了完整消息內容，因此輪換應用程式憑證無法保護已被讀取的機密；Nomios 觀察到共享郵箱搜尋和唯讀請求但未發現未經授權的添加，而 Obsidian 記錄了三個組織中約一分鐘內的四次成功登入，隨後所有受損應用程式均被禁用；微軟建議保留從 12 月 17 日開始的 Entra ID 登入、審計、Graph 和郵箱日誌，審核未經授權的密碼和憑證，更換供應的憑證並輪換郵箱中儲存的任何機密，並指出免費層日誌在七天後過期。

**參考來源:** [Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created](<https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html>) 

---

📌 **導致 Binance 63 億美元加密貨幣盜竊案的求職面試**

Bitdefender 報告稱，一次虛假求職面試導致了 Binance 63 億美元的加密貨幣盜竊案，該事件歸因於僅有標題報導，來源摘錄中未提供其他技術細節。

**參考來源:** [The job interview that led to Binance’s $6.3 billion crypto heist](<https://www.bitdefender.com/en-us/blog/hotforsecurity/job-interview-binances-6-3-billion-crypto-heist>) 

---

📌 **Scylla 攻擊者利用 ScyllaDB 已從 Jenkins 刪除的被盜憑證再次入侵**

據事件回應公司 NebuSec 表示，入侵 Scylla Cloud 的攻擊者於週六使用 ScyllaDB 已從其 Jenkins 建構伺服器刪除的被盜憑證返回。頒發該等憑證的服務仍然接受它們。上週初次入侵是透過一個面向網際網路的內部工具，該工具具有伺服端請求偽造漏洞，使攻擊者能夠取得 Jenkins 管理員權杖並解密儲存在建構伺服器上的憑證。攻擊者讀取了 11 個客戶資料庫叢集中的資料。ScyllaDB 於週五宣佈此事件，此前客戶雲端帳戶中出現非預期的安全性群組項目，隨後其輪替憑證、封鎖攻擊者位址、將控制平面下線以輪替密鑰，並在開始遏制後 21 分鐘內移除了攻擊者的防火牆規則。週六協調世界時間 03:39，應變人員評估遏制措施已透過已知入口點阻止進一步未授權存取，儘管主機層級分析仍在進行中。經審查記錄中的最後一次確認存取發生於當晚 18:52，超過 15 小時後。兩家公司均未報告回歸期間有客戶資料存取情況。第一波攻擊期間，攻擊者新增防火牆規則以存取叢集，讀取其中部分叢集的資料，網路測量顯示少量叢集有資料外洩。被讀取的憑證包括資料庫密碼、雲端角色憑證、生產組態以及登入提供者金鑰。攻擊者亦透過跨帳戶角色在客戶 AWS 帳戶中開啟工作階段，並篡改公司程式庫中的測試分支，但分支保護被繞過，惡意拉取請求在發布前已被停止或回復。ScyllaDB 掃描其發布的發行檔案，發現事件期間未有任何變更。該公司已向美國聯邦調查局及以色列國家網路總局報告此事件。

**參考來源:** [Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins](<https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html>) 

---

📌 **駭客濫用 PyMilvus 發行管道攻擊雲端與 AI 開發人員憑證**

研究人員披露一項針對 PyMilvus 的軟體供應鏈攻擊，PyMilvus 是 Zilliz 開源 Milvus 向量資料庫的官方 Python SDK。PyPI 套件版本 3.0.6 透過該項目自有的發行管道攜帶一個憑證竊取程式，並於 2026 年 12 月 22 日在套件儲存庫上線約 30 分鐘後被移除。最新安全版本為 3.0.5。該攻擊追蹤至 srei-ci-robot（該項目的 GitHub 自動化帳戶）所進行的單次 GitHub 提交，該帳戶濫用現有發行工作流程，透過 PyPI 受信發佈機制發布惡意套件。該提交在 pymilvus/\_\_init\_\_.py 中新增超過 160 行程式碼，偽裝成模組初始化更新。憑證竊取程式於匯入時自動執行，並針對雲端憑證、原始碼控制權杖、環境變數以及 AI 開發工具（包括 Claude Code、Gemini CLI、OpenCode 與 OpenClaw）的驗證資料。其設計為透過未加密的 HTTP 連線將捕獲資料傳送至 131.162.125\[.\]176:8080，但實作錯誤導致外洩失敗。SafeDep 表示，發布版本不應洩漏任何資料。使用 PyMilvus 的組織建議檢查依賴項清單及已安裝套件清單，移除遭妥協版本，鎖定版本 3.0.5，使用乾淨套件快取重建受影響環境，移除惡意成品，撤銷並輪替可能遭洩漏的憑證，並檢視記錄中的可疑活動。

**參考來源:** [Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials](<https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html>) 

---

📌 **駭客透過關鍵 HTML 驗證程式漏洞入侵 W3C，竊取帳戶密碼雜湊值**

萬維網聯盟在駭客透過其公開 HTML 驗證程式入侵其網路並複製其儲存的雜湊帳戶密碼後，重設了所有帳戶密碼。攻擊者於上週末潛入，並在被切斷前於內部系統中活動 32 小時。攻擊者亦讀取或複製了數個員工與董事會郵件信箱，而會員記錄、內部文件及原始碼均在其可及範圍內。該漏洞位於 Nu HTML Checker（驗證程式背後的開源軟體），其維護人員今天發布修補程式，並告訴任何以網路服務方式運行該檢查器的人進行升級，並檢查其伺服器是否有攻擊跡象。該漏洞允許任何能向以網路服務方式運行的檢查器發送請求的人，無需登入或使用者互動即可在伺服器上執行命令。維護人員將其評為嚴重，CVSS 評分為 9.8。該漏洞追蹤為 GHSA-h42g-x9f9-rgvr，並無 CVE 識別碼。修補程式包含於版本 26.12.22。執行命令需要允許 Java 擴充功能呼叫的 Saxon 建置：Saxon 9.1（內含於 vnu.jar、vnu.war、npm 套件與 Docker 映像）符合此條件，Saxon-PE 與 Saxon-EE 版本亦同。Maven 成品附帶 Saxon-HE，後者拒絕該等呼叫，因此該處的攻擊者只能讀取檔案而無法執行命令。攻擊者利用該漏洞在驗證程式伺服器上執行命令，隨後透過沿途發現的 SSH 金鑰與系統密碼（包括組態與備份系統所依賴的憑證）進一步深入。這使其可對許多伺服器、其組態管理系統以及原始碼庫取得讀取存取權。關於組織未曾建立的存取權杖的警示導致次日發現，攻擊者存取權於同日被切斷。被複製的目錄儲存帳戶憑證，組織未說明其持有多少密碼雜湊值。密碼並未以純文字儲存，但雜湊值可離線攻擊。攻擊者在被盜郵件中搜尋付款、銀行與加密貨幣詞彙，組織將其視為財務動機的跡象。至目前為止，組織未發現此資訊被濫用的證據。攻擊者能讀取的一切均視為已暴露：儲存會員與參與者記錄的內部資料庫、內部文件與支援票證、原始碼、組態，以及伺服器用於安全通訊的憑證。組織已驗證其規格與發布文件未遭變更，並未發現攻擊者從其系統發送電子郵件的證據。每位帳戶持有者都需透過帳戶恢復頁面設定新密碼，並應在任何重複使用該密碼的服務上變更。使用者應透過可靠管道確認緊急付款或新銀行細節請求，並警惕引用真實對話的網路釣魚；組織絕不會透過電子郵件索取密碼。攻擊擴散的原因在於單一受損的公開服務可觸及內部網路過大部分，且部分長期存續的憑證授予過於廣泛的存取權。其系統使用的每個憑證均正在替換，從資料庫密碼到 TLS 憑證，受影響伺服器已被清理或重建。組織計劃隔離處理網際網路內容的服務、強化備份與組態系統、將密鑰移入專用密鑰管理器，並新增能在數分鐘內捕捉異常活動的警示。驗證程式與其他五個檢查服務仍保持離線。

**參考來源:** [Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes](<https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html>) 

---

📌 **Deloitte U.S. Employee Payroll Records Breached, Personal and Compensation Information of Nearly 390,000 People Leaked**

iThome報導，Deloitte 的美國員工薪資記錄遭到入侵，暴露近 390,000 名個人的個人資訊與薪酬資訊。

**參考來源:** [Deloitte美國員工薪資紀錄遭駭，近39萬人個資與薪酬資訊外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1LaW9UR25SOUtmcDdVWUZWMG1maVFLQlhrWDBKbmt1aUVJVmk3elRfV1U5M0txOHFlV0piUTRoSVRrNm5sQW5FV054TTNmdw?oc=5>) 

---

📌 **Zero-Click RCE Chain Opens Devices to Takeover via Google Messages**

Dark Reading報導，一個針對 Google Messages 的零點擊遠端程式碼執行鏈，可能導致設備遭到接管。

**參考來源:** [Zero-Click RCE Chain Opens Devices to Takeover via Google Messages](<https://www.darkreading.com/mobile-security/zero-click-rce-chain-devices-takeover-google-messages>) 

---

📌 **W3C Website Hacked for 32 Hours, Account Password Hashes, Internal Emails, and Source Code Leaked**

iThome報導，W3C 網站被入侵 32 小時，導致帳戶密碼雜湊、內部電子郵件與原始碼外洩。

**參考來源:** [W3C網站遭駭客入侵達32小時，帳號密碼雜湊值、內部郵件及原始碼外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBTbmVfNHhXTmNDcUpjQ01xdUJBM0FBUW5HUml6SV9ON3YxSDJveDBETkNTVDQ5ZFVObXVTUHFoQ1daSDlqcTRUX0lpeF9pQQ?oc=5>) 

---

📌 **駭客在新聞網站部署 DarkSword，竊取 iPhone 密碼、訊息與加密貨幣錢包**

阿聯酋、土耳其、阿根廷、委內瑞拉、奈及利亞與喬治亞的九家新聞網站提供了 Coruna 與 DarkSword iOS 漏洞利用鏈，當中開卷報（Khaleej Times）從 2026 年 11 月 28 日至 12 月 10 日，在網頁中隱藏連結至 iOS 漏洞利用工具包路由器的 iframe。iVerify 指出，若將 11 月 Optimizely 供應鏈攻擊所波及的網站納入考量，至少 19 家跨九國新聞媒體受影響。攻擊者透過 CDN 注入遭竄改的 JavaScript，向在 Chrome 上瀏覽的 iPhone 使用者顯示九種語言的「在 Safari 中開啟」對話框，隨後將運行 iOS 18.7.2 或更早版本的易受攻擊設備導向 DarkSword，而運行 iOS 26 及更新版本的設備則不會收到任何內容。最終的 JavaScript 竊取工具瞄準 iCloud Keychain、訊息、電子郵件、便箋、聯絡人、通話紀錄、位置資訊、Safari 資料、Wi-Fi 密碼、iCloud Drive 檔案、隱藏照片，以及包含 OKX、Bitget、Solflare、Cake、Stack 與 Bitbill 在內的加密貨幣錢包。iVerify 以中度置信度將該活動歸因於一個以財務動機為主、主要為中文使用者、共享同一工具包的生態系統，並指出該載入程式在中文詐騙網站上廣泛存在。卡巴斯基（Kaspersky）披露了 12 月初另一個分開的活動，利用 Coruna 與 DarkSword 瞄準加密貨幣錢包並劫持 Instagram 與 Telegram 帳戶，惡意網頁內容可在載入時即觸發感染，無需使用者互動。DarkSword 在 iOS 18 上透過 GPU 虲程序與媒體播放駭程序提升權限至核心存取與 SpringBoard，隨後執行協助式金鑰恢復並竊取資料，然後刪除崩潰證據。部分惡意軟體組建尚未完成且初始化常式損壞，顯示正在積極修改並部署部分完成的程式碼。VirusTotal 資料顯示，這些工具包透過遭入侵的 WordPress 網站、超過 320 個主機的賭博鏡像站、「驗證」頁面以及路由器站點觸及受害者，並且偽造的 CDN 也提供 Windows 載入程式。在 2026 年 12 月 20 日前 90 天內，多達 1,167 個網站載入了投遞服務，此外還有 25 家普通組織與客戶運作的誘餌網站。

**參考來源:** [Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets](<https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html>) 

---

📌 **新款 Demon Cookies 釣魚工具包可繞過 MFA 進行 Microsoft 365 帳戶接管**

ZeroBEC 在識別出一個 2026 年 12 月 11 日偽裝成 Adobe Sign 請求的行銷活動後，披露了 Demon Cookies 中間人釣魚工具包；該活動內含資金協定 PDF 與付款提醒行事曆邀請。兩個連結皆指向 noacss\[.\]pk，其中偽造的 Adobe 登入頁面收集電子郵件，並顯示由本機產生的九位驗證碼，而非由 Microsoft 發出的驗證碼。在偽造文件挑戰之後，受害者被導向位於 98oiukjq.f1maimigp\[.\]com 的 Microsoft 365 偽造登入頁面，以 av.f1maimigp\[.\]com 作為備援，以促進帳戶接管。ZeroBEC 發現與 DEBULL JavaScript 的原始程式碼重疊，以及同一個被入侵帳戶的兩個幾乎連續的 Microsoft 365 登入記錄，第二個登入來自法國 IP 地址（94.154.32\[.\]198），該地址也在連接埠 8443 上託管 Demon Cookies v3.5.9 的管理後台。在土耳其、德國、荷蘭、羅馬尼亞、西班牙與新加坡共識別出六個額外的管理後台；該 Flask 與 Werkzeug 後台包含六位數運算者身份驗證提示與一份設計簡報，顯示可能採用 AI 輔助開發。該披露與 ZeroBEC 的 NovaTokens PhaaS 平台同時發生，該平台利用與 AI 相關的誘餌提供免費 Anthropic Claude 權杖，並提供 Microsoft OAuth 裝置代碼釣魚或類中間人 Google Workspace 登入，並觀察到一次成功登入後出現 Microsoft Graph 與 Exchange 偵察以及裝置註冊。此外，urlscan 報告一個針對約 40 家英國與美國銀行的隱蔽釣魚工具包，該工具包僅在運算者批准後才提供內容，並隱藏於工作量驗證檢查與誘餌頁面之後，例如 CS:GO 粉絲頁面或停用域名通知。經核准的訪客被要求提供用戶名與密碼、手機號碼、OTP、社會安全號碼、卡片資訊與 ATM 密碼，隨後顯示一個同時也發送至後台的確認參考號碼。位於 sip.refund\[.\]ac 的基礎架構託管了以 Telegram Mini App 為基礎的瀏覽器式軟電話與 JuggedSMS，而連結的 Telegram 機器人出售價值 350 美元的存取金鑰，用於自動化詐騙警報通話行銷活動並進行即時轉接，顯示可能用於即時語音釣魚通話。

**參考來源:** [New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA](<https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html>) 

---

📌 **IKEA 客戶資料在多個歐洲國家及新加坡曝光，原因是第三方 IT 服務提供商遭入侵**

iThome 報導，IKEA 在多個歐洲國家及新加坡的客戶資料，因第三方 IT 服務提供商遭入侵而曝光，最多影響數百萬名客戶。

**參考來源:** [IKEA因第三方IT服務供應商被駭，歐洲多國及新加坡等地上百萬名客戶資料外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1vM2ZqLUJmbElreDltXzhpaDBzYmdBTXd4TEdMQ0toWkFnU0dnU2xOeFY3U2RPei1VbjBPODhQdXdoOHNIdFhYTjY2cVotQQ?oc=5>) 

---

📌 **英國稅務機關等待數據中心遷移，WebLogic 漏洞未修補；850 萬筆聯絡記錄被竊**

iThome 報導，一家英國稅務機關因等待數據中心遷移而未修補 WebLogic 漏洞，導致 850 萬筆聯絡記錄被竊。

**參考來源:** [英國稅務機關等候資料中心搬遷未修補WebLogic漏洞，850萬筆聯絡紀錄遭竊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45N2cxbkpYM21iaHlBWExWSUxGbEFPdFM5a3lMTTlPQl9SN3JUTEN1OVhlMURDOG9ubGFWbEppUGNhRHhwRjViVlNscW55Zw?oc=5>) 

---

📌 **Redis 確認被竊取的憑證用於未經授權存取後續入侵**

The Hacker News 報導，Redis 開發系統上週入侵事件中洩露的憑證，被用來取得未經授權的存取。Redis 已限制其發現的存取，並持續發現使用洩露憑證的嘗試，但未發現其他受影響客戶。入侵始於 12 月 13 日，攻擊者使用被 compromises 的存取金鑰存取軟體測試結果服務，並讀取儲存的憑證。12 月 14 日，攻擊者使用被 compromises 的 GitHub 權杖在 Redis 儲存庫中植入惡意工作流程，洩露有限數量的憑證，並透過第三方服務從 26 個入門級客戶資料庫中擷取 8.4 MB 的備份資料。Redis 發現未存取運行客戶資料庫的系統，未影響任何生產資料庫，且其軟體發佈未被修改、替換或發布。已聯絡受影響的資料庫擁有者。Redis 建議從 packages.redis.io 安裝 Redis Open Source 的使用者，移除舊簽章金鑰並在下一次安裝或更新前設定替換金鑰，並建議 Redis Cloud 帳戶啟用多因素驗證或單一登入並使用唯一密碼。

**參考來源:** [Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access After Breach](<https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html>) 

---

📌 **DNSSEC 缺陷讓攻擊者誘騙主要 DNS 解析程式驗證偽造回答**

The Hacker News 報導，DNSSEC 驗證缺陷允許 BIND、Knot Resolver、PowerDNS Recursor 和 Unbound 為不存在的名稱傳回標記為已驗證的偽造位址。攻擊者僅需控制一個 DNSSEC 簽名網域，即可讓易受影響的解析程式為不存在的父網域名稱提供偽造回答，無需攔截流量或竊取金鑰。所有四個專案於 7 月 22 日發布修復程式。CVE-2026-11721 涵蓋 BIND 版本 9.11.0 至 9.18.50、9.20.0 至 9.20.24、9.21.0 至 9.21.23，以及受支持預覽版本 9.20.26、9.21.24 和 9.20.26-S1。CVE-2026-44690 涵蓋啟用 aggressive-nsec 的 Unbound 1.7.0 至 1.25.1，於 1.25.2 修復，並有適用於 1.25.1 的廠商補丁。CVE-2026-52688 涵蓋 PowerDNS Recursor 5.2.11 及以下版本、5.3.8 和 5.4.3，於 5.2.12、5.3.9 和 5.4.4 修復。Knot Resolver 沒有 CVE 識別號碼；6.2.0 版易受影響，修復在 5.7.7 和 6.4.1 中。ISC 表示不知悉任何主動利用，且未有攻擊報告。PowerDNS 將該缺陷評為 10 分中的 7.5 分，並列出系統受損風險為無。

**參考來源:** [DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers](<https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html>) 

---

📌 **PHP 開發人員修補 Apache mod\_php 中兩個關鍵 RCE 漏洞**

Xakep 報導，PHP 開發人員已修補 Apache mod\_php 中的兩個關鍵遠端程式碼執行漏洞。

**參考來源:** [Разработчики PHP исправили две критические RCE-уязвимости в Apache mod\_php](<https://xakep.ru/2026/12/22/php-patches>) 

---

📌 **Kaspersky 表示 iPhone 加密貨幣錢包擁有人透過 iOS 漏洞遭受攻擊**

Xakep 報導 Kaspersky 的發現，即 iPhone 加密貨幣錢包擁有人正透過 iOS 漏洞成為攻擊目標。

**參考來源:** [Kaspersky: владельцев криптокошельков на iPhone атакуют через уязвимости iOS](<https://xakep.ru/2026/12/22/kaspersky-ios-attacks>) 

---

📌 **據稱 ShinyHunters 成員、BreachForums 創辦人被起訴**

Dark Reading 報導，兩名法國國民將因據稱在 ShinyHunters 的敲詐勒索計劃中擔任關鍵角色以及經營 BreachForums 網路犯罪市場而受審。

**參考來源:** [Alleged ShinyHunters Members, BreachForums Founders Indicted](<https://www.darkreading.com/cyberattacks-data-breaches/alleged-shinyhunters-hackers-breachforums-founders-indicted>) 

---

📌 **OWASP 建議立即廢止 P-256，並更新 TLS、JWT 與 Passkey 安全開發指南**

iThome 報導，OWASP 建議立即廢止 P-256 橢圓曲線，並更新 TLS、JWT 與 Passkey 實作的安全開發指南。

**參考來源:** [OWASP建議立即淘汰P-256，更新TLS、JWT及Passkey安全開發指引 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBtU0dvUlhYdHA0ZjltaC1CUHlVYktjdG1rZ3pkTjdvRDhQNGR5ZVBWQVc0NUlKVy13eWhieFIybVVVXzdqanFXc2tteTZlUQ?oc=5>) 

---

📌 **OpenWrt 發布更新，修補存在 13 年之久的 Web 伺服器元件漏洞**

iThome 報導，OpenWrt 已發布更新，針對其 Web 伺服器元件中存在 13 年之久的重大漏洞進行修補。

**參考來源:** [OpenWrt發布更新，修補存在13年的網頁伺服器元件重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBoSS0ybS1QSnJSS0ZGX1lmbzNWTlJCcW1nRmpXX3RmQnZqYkNXNUJDa0ZVRTJFQVVWNlBvWW1VNjdmTzNfclByMVRGZV81QQ?oc=5>) 

---

📌 **1Password 擴充功能漏洞可能導致密碼保險庫資料外洩**

Xakep 報導，1Password 擴充功能中的漏洞可能導致密碼保險庫資料外洩。

**參考來源:** [Уязвимость в расширении 1Password могла привести к утечке данных из хранилища паролей](<https://xakep.ru/2026/12/23/1password-side-channel>) 

---

📌 **一天內發現 548 個 Linux 核心漏洞 CVE，以 14 年前本地核心記憶體讀取漏洞為首**

Linux 核心專案在穩定版 CVE 指派流程後於一天內公布 548 個 CVE，目前尚無針對所強調漏洞的利用報告。一個歷時 14 年的 TUN 驅動程式漏洞 CVE-2026-146388，若系統允許建立名稱空間與虛擬網路裝置，非特權本地使用者即可讀取核心記憶體；修補程式已導入包含 7.4 與 7.3.10 在內的穩定分支，但 Debian 12 與 13 版的安全性核心仍處於暴露狀態。舊版 TAP 漏洞 CVE-2026-146391 需要在名稱空間內具備網路管理員權限，且較難利用。CVE-2026-157425 影響 iSCSI 目標，任何可連線的客戶端可在登入協商期間不需憑證即導致核心當機；CVE-2026-157519 則讓非特權使用者透過 perf 事件計數推測核心記憶體內容。系統管理員應更新至最新穩定核心分支，在修補前將 iSCSI 入口網站存取限制為授權主機，並追蹤廠商通報以獲取回溯修補程式與後續鎖定修補程式。

**參考來源:** [548 Linux Kernel CVEs Land in One Day, Led by 14-Year-Old Local Kernel Memory Read Vulnerability](<https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html>) 

---

📌 **WhatsApp 開始為一對一聊天推出混合式後量子加密**

Meta 已開始為 WhatsApp 行動裝置與網頁版的一對一聊天加密推出混合式後量子防護，將現有加密與抗量子計算方法相結合，以防止錄製對話在未來被解密。推出範圍首先涵蓋一對一訊息，更廣泛的服務與平台支援預計將於 2027 年上半年提供，不過 Meta 未提供使用者設定、應用程式版本，也無法確認特定聊天的覆蓋情況。該公司引用 AI 輔助密碼分析降低了目前加密標準的預估安全餘量；而政府機構則表示，這些進步尚未構成即時且廣泛的威脅。Meta 選擇 ML-KEM 進行金鑰建立，並選擇 ML-DSA 進行簽署，與該公司於 2027 年底前完成防護的全公司期限相符，類似於 Microsoft 修訂後的時間表。

**參考來源:** [WhatsApp Begins Rolling Out Hybrid Post-Quantum Encryption for One-on-One Chats](<https://thehackernews.com/2026/12/whatsapp-begins-rolling-out-hybrid-post.html>) 

---

📌 **Apache Tomcat 修補 17 個漏洞，包含與叢集通訊及阻斷服務相關的重大漏洞**

iThome 報導 Apache Tomcat 已修補 17 個漏洞，包含與叢集通訊及阻斷服務相關的重大問題。標題僅來源未提供進一步細節。

**參考來源:** [Apache Tomcat修補17個漏洞，包含涉及叢集通訊及服務阻斷問題的重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1YR1EtZjVucTJLaFZzYzBWNVpKWV9WeVBoTkFKWGdqc0pEVGlpTmtGbk1FQndPcFE3elVtNWtfaW91Q0JyNHAxcUVYVmNoUQ?oc=5>) 

---

📌 **LastPass 警告 LimoLane 釣魚攻擊鎖定使用者**

LastPass 警告使用者，針對 LimoLane 釣魚活動，攻擊者偽造帳戶安全通知，以即時攔截密碼和雙重驗證碼。

**參考來源:** [LastPass警告鎖定其用戶的網釣攻擊LimoLane，駭客偽造帳號安全通知，企圖即時攔截密碼與雙因素驗證碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE14NEhHSXNZekY2Wmk0Z1RjV05WV0xqOG8wM09LQlpNWmE1WUMwY1FWeW9uUTRDNW1sbmtjSjczWmdKaVBOZ0xZczZ6MkF3QQ?oc=5>) 

---

📌 **為何服務台驗證必須雙向運作**

《駭客新聞》報導，服務台冒充是日益增長的社交工程手法，攻擊者冒充 IT 支援人員，誘騙員工授予遠端存取或下載惡意程式負載。2026 年 9 月微軟威脅情報活動利用 Teams 外部協作傳送 JavaScript-based 後門，隨後向網域控制站和憑證機構移動。Google 追蹤到與 ShinyHunters 相關的類似攻擊，使用語音通話和假登入頁面，攔截 SSO 憑證和 MFA 代碼。Meta 於 2026 年 6 月披露，攻擊者利用其 Instagram AI 助理的驗證漏洞，連結新的電子郵件地址並獲取密碼重設代碼。文章敦促在電話、Teams、票證和聊天機器人之間實施雙向驗證，使用已註冊的驗證器，並將高風險操作（如密碼重設、MFA 註冊、遠端工作階段和權限變更）綁定至雙方已驗證的身分。

**參考來源:** [Why Helpdesk Verification Has to Work Both Ways](<https://thehackernews.com/2026/12/why-helpdesk-verification-has-to-work.html>) 

---

📌 **波蘭監管機構敦促銀行將稅後淨利至少 10% 撥作網路安全基金**

波蘭金融監督管理局（KNF）發布 2027 年股利政策指引，建議銀行將 2026 年稅後淨利至少 10% 留作網路安全資金備用。指引適用於商業銀行、合作銀行、保險公司、再保險公司、投資基金經理、退休基金經理及證券經紀商。KNF 指出，快速發展的 AI 模型提升了 ICT 風險的規模、速度與複雜度，並敦促機構將股利決策與不断攀升的網路安全風險連結，並保留足夠資金用於數位韌性。合作銀行面臨相同 10% 建議，其他金融機構預期須說明預計 2027 年網路安全支出是否與其風險敞口相符，但不設固定最低比例。KNF 主席 Jacek Jastrzębski 表示，個別銀行可能已有足夠資源，或因技術債而需要更多資金。政策未說明虧損銀行應如何建立備用資金。

**參考來源:** [為確保銀行有足夠資金因應資安風險，波蘭監理機關建議保留稅後淨利10%以上，作為資安支出準備 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBVTWMyeE9pV2NoY1Zxb1BGLWZ2VkxqVlNaU3ZtSEszVmpLYzVrOHdWRmZZN1pSYTJHd1lINTNNUVlpalhSeE50VUtOY1Ezdw?oc=5>) 

---

📌 **Wiper RandReaper 偽裝成 CHKDSK 工作**

Xakep 報導，擦除軟體 RandReaper 偽裝成 CHKDSK 磁碟檢查活動。

**參考來源:** [Вайпер RandReaper маскируется под работу CHKDSK](<https://xakep.ru/2026/12/22/randreaper>) 

---

📌 **Intel 揭露產品平台後量子密碼路線圖，Xeon 6 已具後量子防護，目標 2030 年完成全面整合**

iThome 報導，Intel 的後量子密碼推廣涵蓋產品平台，Xeon 6 已實作後量子防護，並預計於 2030 年完成全面整合。

**參考來源:** [Intel揭露產品平臺PQC發展布局，Xeon 6已導入後量子防護、預定於2030年完成全面整合目標 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9uRWtldk00dWhHNlBwZkZ3OFlMc3RMeEVFRURNa3ZyX0VXR0QtdTNCVy1IYU1CNlMycXk0bXNqVDlfNWE0U2NSRC1kdXVtZw?oc=5>) 

---

📌 **韓國國營水電核電公司遭受網路攻擊，約 17,000 名員工個人資料外洩**

iThome 報導，針對韓國國營水電核電公司的網路攻擊，洩露約 17,000 名員工的個人資料。

**參考來源:** [韓國國營水力核能發電公司遭網路攻擊，約1.7萬名員工個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1mRlBHSDR5WnRib2pHOGRIWkc0UllzRXF5c280Z0g3N29HTFlWSG82Qm9MU0Q3V0dReUdlQnczRVk4T0RPUHRSSTkxVDJiZw?oc=5>) 

---

📌 **Green Industry - iThome**

iThome報導Green Industry標題。RSS來源僅提供標題，無完整文章內容可供摘要。

**參考來源:** [綠領 - iThome](<https://news.google.com/rss/articles/CBMiXkFVX3lxTE9SV3BSZ21qQWFpYzhzWnJJcEJkT3pFOC00eV9IcWNJRUlYdEYwZUpfSXZmdzQzRVJ6SlNnOG02b3hXMUg5TUNfb1FEdm1mUXV1RmMydDhtSGsyUnZwRVE?oc=5>) 

---

📌 **Eurostar和西班牙國鐵接連遭受網路攻擊，乘客個人資料可能外洩 - iThome**

iThome報導，Eurostar和西班牙國家鐵路接連遭受網路攻擊，乘客個人資料可能外洩。RSS來源僅提供標題，無完整文章內容可確認受影響範圍、受影響系統或受影響記錄數量。

**參考來源:** [歐洲之星、西班牙國鐵接連遭駭，旅客個資恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5sb3VJS1Rfd0Z1NFd0bWdVQ2FlY0ZJTFpZaHZSUlNRVTJxRkpoYWI2cFpfYkpmVHpKWXJXcXB1WWsyOU1JVnIzbW5URkRvZw?oc=5>) 

---

📌 **微軟CEO納德拉呼籲以計算成本定價AI安全防禦以降低企業防護支出 - iThome**

iThome報導，微軟CEO奈德拉呼籲AI安全防禦應依計算成本定價，旨在降低企業防護支出。RSS來源僅提供標題，無完整文章內容可提供更多細節。

**參考來源:** [微軟執行長Nadella籲AI資安防禦改按運算成本計價，降低企業防護支出 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0xNVNCeXotWkc5T2dnN0hESUhFblhtaFBWX1lWRHlEdHhWZnBuN0J5ZjhsZnpSYjhINXNoVkhjOWNqbEhiQTRobzRiS2Fsdw?oc=5>) 

---

📌 **DeepSeek 踞 AI 攻防測試攻擊榜首；OpenAI 與 Anthropic 拒絕攻擊但進入防禦前三 - TechOrange**

TechOrange 報導，DeepSeek 在一項 AI 攻防測試的攻擊環節排名第一，而 OpenAI 與 Anthropic 拒絕進行攻擊，但防禦能力躋身前三。

**參考來源:** [DeepSeek 奪 AI 攻防測試攻擊榜首！OpenAI、Anthropic 拒絕攻擊，卻包辦防禦前三 - TechOrange 科技報橘](<https://news.google.com/rss/articles/CBMid0FVX3lxTE5Ia3ZnUVd6MUp2Snh2bUF6ZVV0WUxySXpNa0l2bmFyaFFvRmdIWHQxcGJOVXhwbWh2TnZHUGd1ZHRaSHlhYk80ZFUwckN1WnNJRmxiZlNoT1diVzZ6c0dWRTZoQWFlc3U3M0UyZ0tpU3BWVFMtcWNn?oc=5>) 

---

📌 **南韓將針對半導體與國家核心技術產業進行資安檢查，因應 AI 網路攻擊威脅 - iThome**

iThome 報導，南韓計畫針對半導體等國家核心技術產業進行資安檢查，以因應 AI 網路攻擊威脅，主要合作廠商將納入檢查範圍。

**參考來源:** [因應AI網攻威脅，韓國政府將針對半導體等國家核心技術產業展開資安檢查，主要合作廠商也納入範圍 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wRk5waVpmb0hSUFQ5bmRRNVNBTnU1N01fVTVtb2hyNXFNakpCY2JqNDBTM3ctd1daSFJSZzdZaWNhNGg2Y2ZxdUpzcGx2Zw?oc=5>) 

---

📌 **俄羅斯通信監督局提出擴大被審計資源清單 - Xakep**

Xakep 報導，俄羅斯通信監督局已提出擴大需接受審計資源清單的建議。

**參考來源:** [В Роскомнадзоре предлагают расширить список проверяемых ресурсов](<https://xakep.ru/2026/12/23/rkn-monitoring>) 

---

📌 **Is Grok Safe in 2026? Privacy, Kids, Agents and Deepfakes - Fello AI**

Fello AI headline coverage examines whether Grok is safe in 2026, focusing on privacy, child safety, AI agents, and deepfake risks.

**參考來源:** [Is Grok Safe in 2026? Privacy, Kids, Agents and Deepfakes - Fello AI](<https://news.google.com/rss/articles/CBMiSEFVX3lxTFBud2ljc2dkSUhQSjQ0ekxlSTBTY25VWHVOcS12VTRIa3JSYXQ0NXBFV2JSTk1mRmtvX0hLeDBOQTBBVDc0blNyQQ?oc=5>) 

---

📌 **Four Basic Lines of Defense for Using Network Tools - iT 邦幫忙**

iT 邦幫忙 reports on four basic lines of defense for using network tools.

**參考來源:** [一、 使用網路工具的四大基礎防線 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBCRWY1NzB5LWg4bC03NnVOZHlCNzl0THpzVGlKdGhld0wxcHN3MFJJRlpqZWdzbG1KLWJUXzBiZEFxZ1hILWZTMGFEeGE1VGZKMVBENkR3YnRPRlZZVndvb1h3eXNTelE?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261223-1-1798045272658 -->
