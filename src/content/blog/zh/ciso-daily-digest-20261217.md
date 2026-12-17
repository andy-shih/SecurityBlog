---
title: "CISO 每日摘要：Cisco 披露 ASA 與 FTD 防火牆中活躍被利用的 CVSS 10.0 VPN RCE 漏洞 (20261217)"
description: "Cisco、Fortinet 與 Drupal 分別披露了防火牆、Web 應用程式防火牆以及內容管理系統中的嚴重活躍被利用漏洞，CISA 已將 Cisco 與 Fortinet 的漏洞加入其已知被利用漏洞目錄；雖然補丁可用，但無法移除已植入的後門或未發現的入侵。"
pubDate: 2026-12-17
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Cisco 披露 ASA 與 FTD 防火牆中活躍被利用的 CVSS 10.0 VPN RCE 漏洞

Cisco 披露了 CVE-2026-131524，這是 Secure Firewall ASA 與 FTD 軟體中的一個 CVSS 10.0 漏洞，當遠端存取 VPN 啟用時，未經驗證的遠端攻擊者可利用此漏洞以 root 權限執行程式碼或導致設備當機。Cisco 於 11 月得知此漏洞遭到活躍利用，但並未識別出攻擊者、受影響組織的數量，以及攻擊所達成的目的。CISA 將該漏洞列入其已知被利用漏洞目錄，並設定聯邦補丁截止日期為週六。

該漏洞位於 VPN Web 伺服器中，並影響 133 個 ASA 版本與 60 個 FTD 版本，受影響設備包括啟用 SSL VPN 或附有客戶端服務的 IKEv2 遠端存取 VPN 的裝置。Cisco 表示，自 9 月 16 日起，定期強化版本中即已提供修補程式，但這些版本並未涵蓋昨日披露的另外四個 VPN 漏洞，因此在 9 月進行補丁的裝置仍可能需要更新版本。標記為「遷移」的發布軌跡必須移至修補建構，且五個漏洞均無法提供緩解方案。

四個伴隨漏洞僅影響互動式驗證使用者的 SSL VPN 部署，例如透過 LDAP、RADIUS 或本地資料庫進行驗證；使用憑證驗證且未啟用 SCEP 註冊的部署則不受這四個漏洞影響。最嚴重的伴隨漏洞 CVE-2026-131525 為 7.4 分的驗證繞過漏洞。Cisco 表示並未察覺這四個未被利用漏洞有公開聲明或惡意使用，且 Secure FMC、Secure Access 以及雲端防火牆產品不受影響。

### 📌對 CISO 的影響

- **修補暴露的 VPN 防火牆並驗證伴隨修補程式 —** 優先更新啟用遠端存取 VPN 的 Cisco ASA 與 FTD 裝置至列出的修補版本或熱修補程式，並檢查已在 9 月補丁的系統，是否仍需針對與 CVE-2026-131524 一同披露的另外四個 VPN 漏洞進行更新。
- **補丁後搜尋持久存在的 FortiWeb 後門 —** 為 CVE-2026-142383 套用 FortiWeb 更新，然後審核系統管理員帳戶、設備配置和儲存的密鑰，因為補丁僅修復漏洞，不會移除已植入的後門帳戶。
- **更新 Drupal JSON:API 模組並評估相依性 —** 安裝修補後的 Drupal 核心版本或 Drupal 10 的單獨補丁，僅在確認相依前端可容忍的情況下移除 JSON:API，並認識 Drupal Steward 無法涵蓋所有利用向量。

**參考來源:** [Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls](<https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html>)

---

## 本週活躍威脅

📌 **駭客利用 FortiWeb 嚴重漏洞植入可在補丁後依然存在的管理員後門**

攻擊者正在積極利用 FortiWeb GUI 中的 CVE-2026-142383，這是一個 CVSS 9.8 路徑遍歷漏洞，可讓遠端未經驗證的攻擊者繞過身份驗證，並以系統管理員身份執行請求。Lava Security 於 2026 年 12 月 15 日首次在蜜罐中檢測到該漏洞被利用；次日，入侵者利用植入的後門帳戶竊取設備配置、恢復儲存的密碼，並存取 WAF 後方的內部應用程式。

**參考來源:** [Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching](<https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html>) 

---

📌 **Drupal 警告核心 JSON:API 嚴重資訊洩漏漏洞遭到活躍利用，可能暴露受限資料**

Drupal 披露了 CVE-2026-154269，這是核心 JSON:API 模組中的嚴重資訊洩漏漏洞，由存取檢查不足所導致，且可在無需身份驗證的情況下被利用。Drupal 12.0.1、11.5.1、11.4.15 以及 Drupal 10 的單獨補丁 10.6.24 已發布修復版本，而不受支援的 Drupal 8、9 以及 11.3.x 和更早分支則不會獲得修補。

**參考來源:** [Drupal Warns of Actively Exploited Critical JSON:API Flaw That Can Expose Restricted Data](<https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html>) 

---

📌 **Cisco Secure Firewall ASA 和 FTD 堆積緩衝區溢位漏洞 (CVE-2026-131524)**

JPCERT/CC 警告 Cisco Secure Firewall ASA 和 FTD VPN Web 伺服器存在以堆積為基礎的緩衝區溢位漏洞 (CVE-2026-131524)。Cisco 報告在 2026 年 11 月發現該漏洞遭到利用。未經身份驗證的遠端攻擊者可發送惡意的 HTTP 請求，導致阻斷服務或在啟用具有客戶端服務的 IKEv2 遠端存取 VPN 或 SSL VPN 時以 root 權限執行任意程式碼。受影響版本包括 ASA 9.16、9.18、9.19、9.20、9.22、9.23、9.24，以及 FTD 7.0、7.2、7.3、7.4、7.6、7.7、10.0 系列。修補程式已於 2026 年 9 月 16 日的安全加固版本發布；Cisco 同時建議更新至修復其他於 2026 年 12 月 16 日披露的 SSL VPN 漏洞的版本。無可用因應措施。組織應盡快套用修補程式，並使用適用的鑑識指南調查可能的入侵情況。

**參考來源:** [注意喚起: Cisco Secure Firewall ASAおよびSecure FTDにおけるヒープベースのバッファーオーバーフローの脆弱性（CVE-2026-131524）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260040.html>) 

---

📌 **Redis 工程師 GitHub 帳戶遭入侵，九個存放庫被注入竊密工作流程，套件簽章金鑰可能洩露**

iThome 報導，一名 Redis 工程師的 GitHub 帳戶遭入侵，且在九個存放庫中植入了竊密工作流程，套件簽章金鑰可能遭到洩露。

**參考來源:** [Redis工程師GitHub帳號遭盜用，9個儲存庫遭植入竊密工作流程，套件簽章私鑰恐暴露 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1zNGtmS0hadm9EUEw5UEU1WXk2M2lsZkYydzQ0TFIzWlRxVTRUVFUyV0I2VnozSDgtdDExUlZ5dmdjbUJETWs0OHRjVzdudw?oc=5>) 

---

📌 **德國透過後門本身向 Keenadu 感染的 Android 裝置發送安全警示**

德國聯邦資訊安全局 (BSI) 正在直接向感染 Keenadu 後門的 Android 裝置顯示警示，該後門預裝在低價平板電腦的韌體中。該機構根據《BSI 法》第 16 條將受感染裝置的命令與控制流量重新導向至其自身伺服器，並利用惡意軟體顯示警示。警示以德語或英語顯示，開頭為「Potential malware has been detected on this device!」，且無法在 15 秒內關閉；狀態欄提醒將保留，並在裝置仍被感染期間每至少八小時重複出現一次。該行動始於 5 月，並已獲得聯邦資料保護專員批准。不會存取裝置上的任何資料。Kaspersky 於 2 月披露的 Keenadu 為懷疑的供應鏈韌體植入，在 Zygote 內執行，使攻擊者幾乎擁有裝置的不受限制控制權，主要用於廣告欺詐和搜尋重新導向。Kaspersky 遙測顯示，該惡意軟體在 2026 年前十個月發現於超過 220,000 部裝置；Sophos 截至 3 月 4 日統計，近 40 個國家約 50 款機型中有超過 500 部裝置受到攻擊。警示不會清除感染；出廠重設和防毒軟體無法移除韌體中駐留的惡意軟體。受影響用戶應停用連線、避免進行敏感輸入、檢查是否有乾淨韌體、從另一台裝置變更憑證，並重新安裝乾淨韌體或更換裝置。

**參考來源:** [Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself](<https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html>) 

---

📌 **Oracle 修補關鍵資料庫漏洞 Oracle24Shell，影響過去 24 年至現在的所有版本**

iThome 報導 Oracle 修補了名為 Oracle24Shell 的關鍵資料庫漏洞，影響跨越 24 年直至目前的所有資料庫版本。

**參考來源:** [Oracle修補資料庫重大漏洞Oracle24Shell，影響24年前至今的所有版本 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE83RUUyZ2ExVXJ1MVRvZzVUQUh3QlRzMUdQTGxGZnRDMW9IaE1hRFdRMDZaeFR4OGpUckxhTkVpdWlCeXJ0ZEp0UFpXSkg2QQ?oc=5>) 

---

📌 **阿聯酋、沙烏地阿拉伯機構遭受雇傭駭客攻擊**

Dark Reading 報導，威脅組織 TA393（又稱 Bahamut）針對沙烏地阿拉伯與阿聯酋的政府、投資與能源組織，以及其諮詢公司、律師事務所與合作夥伴，進行了有針對性的網路釣魚攻擊，目的是竊取憑證與存取權，而非部署惡意軟體。

**參考來源:** [UAE, Saudi Institutions Targeted by Hackers for Hire](<https://www.darkreading.com/cyberattacks-data-breaches/uae-saudi-institutions-hackers-hire>) 

---

📌 **PHP 管理員準備迎接 12 月 17 日的關鍵安全釋出**

The Hacker News 報導，PHP 基金會發佈公告，預定於 2026 年 12 月 17 日 UTC 時間下午 2:00 至 2:30 之間發行關鍵安全更新，修復所有受支援 PHP 版本的關鍵漏洞，利用這些漏洞需要非預設或不常見的設定。

**參考來源:** [To Me, My PHP Admins! Get Ready for a Critical Security Release Coming December 17](<https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html>) 

---

📌 **北韓駭客於 2026 年竊取 74 億美元加密貨幣**

Xakep 報導，北韓駭客於 2026 年竊取 74 億美元加密貨幣，此資訊僅來自標題 RSS 項目。可用摘要未提供進一步技術細節、受害者分類或歸屬方法論。該數字應被視為待完整文章驗證的歸屬聲明。

**參考來源:** [Хакеры из КНДР в 2026 году украли 7,4 млрд долларов в криптовалюте](<https://xakep.ru/2026/12/16/north-korea-crypto-thefts>) 

---

📌 **Operation Fake Badge 針對以色列人進行遠端系統接管**

Dark Reading 報導，代號 Operation Fake Badge 的網路釣魚活動以偽造警察誘餌以及合法的遠端監控與管理（RMM）工具作為負載，鎖定以色列公民。攻擊設計旨在與正常企業營運混淆，導致偵測困難。報導內容僅基於標題與補充摘錄；提供的證據中並無完整文章細節。

**參考來源:** ['Operation Fake Badge' Targets Israelis for Remote System Takeover](<https://www.darkreading.com/cyberattacks-data-breaches/operation-fake-badge-targets-israelis-remote-system-takeover>) 

---

📌 **駭客入侵 Julia 程式語言 CI 系統，竊取 AWS 金鑰與 PyPI 代幣**

駭客攻陷 Julia 程式語言的持續整合系統，並外洩活絡秘密，包括四個 AWS IAM 存取金鑰、兩個 PyPI 發佈代幣、一個 SSH 部署金鑰、一個 Cloudflare R2 存取金鑰以及一個套件伺服器 HLL 金鑰。入侵源於重複使用先前於五月事件中曝光的密封金鑰；該金鑰曾被重複用於系統範圍的秘密，並透過 SciML 基準儲存庫再次洩漏。CloudTrail 記錄顯示每個 AWS 金鑰每次 API 呼叫嘗試 154–205 次，大部分針對 AWS Bedrock 推論，幾乎全部因權限受限而失敗。PyPI 代幣從未被使用，且產品完整性檢查未發現遭竄改的發行版。該項目已撤銷所有受洩露憑證、輪換簽署金鑰，並建議使用者升級至 Julia 1.13.5 或 1.10.14。記錄缺口意味著無法排除套件伺服器存取記錄被外洩。威脅行為者似乎與先前的 AI 助理 CI 活動為同一組，防禦者則使用 AI 工具來對憑證曝光進行對應。

**參考來源:** [Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens](<https://thehackernews.com/2026/12/hackers-breach-julia-programming.html>) 

---

📌 **駭客利用重大 Microsoft 漏洞入侵法國財政總署，部分資訊服務預防性下線**

iThome 報導指出，法國財政總署在攻擊者利用一個重大 Microsoft 漏洞後遭到入侵，部分資訊服務被預防性下線。

**參考來源:** [法國財政部國庫總署遭駭，攻擊者利用微軟重大漏洞入侵，部分資訊服務已預防性下線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBXbFYzdDZHZEh1cnVYTXNLNWNOUmRKMS1DM0NSbnkxeUF0RlJtZDZCYlRmOURuODdaT0Z4ZmVfaENLNkFWLU9iSXkwTjBzdw?oc=5>) 

---

📌 **駭客利用 AI 輔助攻擊工具入侵美國司法部緊急警報系統**

駭客入侵了一個用於聯絡聯邦人員的美國舊版司法部緊急警報系統，複製據信包含電話號碼和文字通訊的資料庫檔案；該系統已在淘汰過程中並已下線。該入侵與利用 Microsoft IIS 伺服器上的嚴重 NemesIIS 漏洞 CVE-2026-142748 的攻擊有關，由 Gambit Security 發現，因為攻擊者在運行 ARTEX（一個 AI 輔助攻擊工具）的伺服器上留下日誌。研究人員表示，攻擊者在 12 月 10 日複製檔案，並利用 AI 研究弱點並識別其他目標；司法部入侵所使用的精確漏洞尚未公開識別。該部門確認了事件，稱未發生重大服務中斷，並表示此事正在調查中。

**參考來源:** [Hackers Breach U.S. Justice Department Emergency Alert System Using AI-Assisted Attack Tools](<https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html>) 

---

📌 **駭客利用 Barracuda 嚴重漏洞劫持郵件安全閘道並刪除日誌**

Barracuda 披露了 CVE-2026-151754 的利用情況，這是一個影響 Email Security Gateway 設備的嚴重命令注入漏洞，可在無需登入的情況下獲得遠端 root 權限、安裝持久性檔案並刪除日誌。所有早於 9.4.0.033 的 ESG 韌體版本均受影響；支持分支可獲得補丁，而 9.1.x 及更早版本必須升級至 9.4.0.033。Barracuda 表示，打補丁可防止新攻擊但無法移除現有惡意檔案，客戶應檢查是否有意外檔案、排程任務或日誌缺口。

**參考來源:** [Hackers Exploit Critical Barracuda Flaw to Hijack Email Security Gateways and Erase Logs](<https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html>) 

---

📌 **駭客濫用 jsDelivr 與 Lowe's CDN 部署 WebRTC 支付卡偷刷程式**

研究人員披露了一項基於 WebRTC 的偷刷程式活動，涉及八個網站，該活動濫用了 jsDelivr CDN，傳送偽裝成 Vue、jQuery 和 Bootstrap 的惡意 JavaScript。載入器會在 UDP 連接埠 40000 開啟 WebRTC 數據通道，並使用 eval 執行遠端提供的程式碼。Reflectiz 將此活動歸因於 PaperCut 背後的同一攻擊者，PaperCut 透過共用支付處理器結帳表單，以約 80 個美國報紙網站為目標。在最新活動中，六個區域網站透過頁腳聯絡圖片將腳本注入其自身 HTML，當圖片載入時從 cdn.jsdelivr.net 載入 vue.global.prod.js。jsDelivr 的公開統計顯示，30 天內九個檔案共有 240,383 次請求，但受影響購物者的數量不明。Guardio 確認有三個載入器檔案仍從兩個 GitHub 帳戶在即時支付門戶上提供服務，PaperCut 至少從 11 月 10 日起活躍。與此同時，Report URI 發現 Lowe's 自有 CDN 上的一個 JavaScript 檔案於 2026 年 12 月 15 日被修改，以在 lowes.com 上部署偷刷程式。該攻擊使用 topadi\[.\]com 上的載入器來抓取偷刷程式，該網域僅對來自 Lowe's 網頁的請求返回腳本。Report URI 評估惡意檔案在恢復前流傳了約九個半小時，某些 CDN 邊緣伺服器提供該檔案的時間更長。修改的具體方法尚未識別。此前，Report URI 披露了一個在超過 60 家 Magento 商店上運作的 Magecart 工具包，該工具包修改內容安全政策以在無違規情況下運行偷刷程式，並用虛假版本替換結帳表單。Reflectiz 還發現 UserWay 無障礙小工具於 cdn.userway.org/widget.js 被附加了惡意程式碼，該程式碼會從 Amazon S3 儲存桶載入外部腳本，傳送針對九個網站（八個位於美國，一個位於以色列）的 WebRTC 偷刷程式。BuiltWay 的BuiltWith 評估估計約有 300,000 個即時網站正在使用 UserWay；受影響網站數量不明。載荷在出現付款元素或付款按鈕之前保持休眠狀態，然後透過 WebRTC 連接到攻擊者控制的伺服器以抓取並運行 JavaScript。

**參考來源:** [Hackers Abuse jsDelivr and Lowe's CDNs to Deploy WebRTC Payment Card Skimmers](<https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html>) 

---

📌 **新的 Pendlock Rust 後門僅在攻擊者批准的電腦上運行以規避檢測**

Bitdefender 披露了 Pendlock，一種於 2026 年 10 月以來在英國和義大利組織中的兩起入侵事件中被檢測到的 Rust 後門。暫存程式會指紋識別主機並保持待定狀態，直到運營者批准，然後接收一個鎖定至所報告電腦名稱的重新加密植入物，導致其他機器上的副本立即退出。這種環境密鑰化技術能擊敗沙箱和雜湊式檢測。Pendlock 是 OpsAgent 的 Rust 重寫版本，OpsAgent 是一個與勒索組織 AuditTeam 相關聯的 C++ 遠端存取木馬，Kaspersky 說該組織從 2026 年 1 月開始針對俄羅斯、義大利、菲律賓、香港、塞內加爾、芬蘭和中國的數十個組織。AuditTeam 的勒索信要求支付審計和諮詢費以獲取漏洞報告。在英國，端點安全阻止了 Pendlock，而較早的義大利受害者則導致發現一個較舊的 C++ 版本以及一個名為 Orion 的基於 Go 的 Linux 遠端存取木馬，兩者共享相同的基礎設施。載入器會旁載一個 DLL，該 DLL 在隱藏的掛起 msiexec.exe 進程中解密並運行 Pendlock 暫存程式，關鍵材料源自 Active Directory DNS 網域名稱。C2 為請求的主機構建植入物，並在其加密配置中嵌入電腦名稱雜湊，只有在數值匹配時才繼續。Bitdefender 報告稱，英國的啟動命令來自內部 AhsayCBS 備份系統，但未發現供應商涉及的證據。懷疑的入侵途徑是修補過的 Ahsay 漏洞 CVE-2026-105133 和 CVE-2026-105134，這兩個漏洞先前已被武器化以實現身份驗證繞過和命令執行。Pendlock 支援 40 個命令，用於互動式 Shell、檔案管理、螢幕擷圖、鍵盤記錄、剪貼簿竊取、進程列舉、程式碼注入、憑證竊取，以及 .NET 程式和 Windows 執行檔的記憶體內執行，並支持離線主機的對等控制。它會盲化 ETW，使用 ntdll 核心呼叫，不安裝持續性，並反射式載入植入物以避免磁碟痕跡。歸因和財務動機仍不明確，兩名受害者上均未發現勒索軟體或勒索信。

**參考來源:** [New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection](<https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html>) 

---

📌 **CISA 命令美國聯邦機構於三天內修補 Linux 核心漏洞並進行鑑識分析**

iThome 報導，CISA 要求美國聯邦機構於三天內修補一個遭針對的 Linux 核心漏洞並進行鑑識分析。該來源僅提供了標題，因此具體漏洞細節、受影響產品、攻擊證據以及受影響機構範圍無法得知。

**參考來源:** [Linux核心漏洞遭鎖定，CISA要求美國聯邦機關3天內修補並鑑識 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE54NDBJbTlCUVY1UXRYYkNZQ3JLS0Z4OXBEcFltZ3R4c0NFOHYyazl5Njk4Q3dteElNU0pfOUVQeUlvcWZ5U01rVVZ0bTh5QQ?oc=5>) 

---

📌 **宏碁資訊管理之售票系統個資外洩，瑞奧服務後端遭外部攻擊**

iThome 報導宏碁資訊管理之售票系統發生個人資料外洩，並有外部攻擊針對瑞奧服務後端。

**參考來源:** [宏碁資訊代管的售票系統個資外洩、瑞奧服務後臺遭外部攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wRmRDR2gtdTJJajRBSm1EWjE0TC1sT2k1RlowVVE5LWx1eHZvVU51Z1l1dnNJbXZCSWRSc2ozWkFmNjhvSDA5RVBWYVJiQQ?oc=5>) 

---

📌 **RandReaper**

iThome 報導 RandReaper。

**參考來源:** [RandReaper - iThome](<https://news.google.com/rss/articles/CBMiU0FVX3lxTE9hakVub1VWVUhKcmZmQVppaEh3MVNzQldiejRnSHRKbDVUN1I2LXRJREZQcTdrbkhtZDlVTjN4VlZlUG5sN3Bvc1FiRXgzd0JPN1ZN?oc=5>) 

---

📌 **懷疑黑客駭客組織以針對性認證網路釣魚攻擊海灣戰略產業**

Proofpoint 披露從事間諜動機的組織 TA393，評估為可能的駭客駭客組織，在 2025 年 11 月至 2026 年 9 月期間，針對阿拉伯聯合大公國與沙烏地阿拉伯的政府、投資及能源組織，以及與其合作的諮詢公司、律師事務所與諮詢機構進行攻擊。該活動與 Bahamut 有重疊，但根據 TTP 與基礎設施與 Bitter/TA397 不同。低音量認證網路釣魚冒充區域服務與媒體品牌，使用地緣政治誘餌、具備地理圍欄與瀏覽器指紋辨識的 EvilGinx 認證頁面、用於蘋果帳戶的簡訊驗證誘餌，以及 Signal 裝置配對 QR 代碼。超過三分之一的活動為良性的對話開場白，用於維護關係。

**參考來源:** [Suspected Hack-for-Hire Group Targets Gulf Strategic Sectors With Targeted Credential Phishing](<https://thehackernews.com/2026/12/suspected-hack-for-hire-group-targets.html>) 

---

📌 **Planet IC IT 服務供應商遭 ARTEX 攻擊，影響多個地方政府網站，至少一市政府改用備用網站超過三週**

iThome 報導，台灣 IT 服務供應商 Planet IC 遭 ARTEX 攻擊，影響多個地方政府網站，至少一市政府依賴備用網站超過三週。

**參考來源:** [德國IT服務商Planet IC遭ARTEX攻擊，波及多個地方政府網站，有市政府逾3週仍仰賴替代網站 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE42bDROdmdSOG9Jay1YUmZoLWtfZTQ2dGY0ZUd1YU9ocHRyTkFadXR3NnlqNWp6ZURhcUZVR2JnMGlaeC1uaW80TW1SYnhqZw?oc=5>) 

---

📌 **以色列國防相關企業遭攻擊者使用 RandReaper 惡意軟體嘗試於 UEFI 啟動階段抹除磁碟資料**

iThome 報導，攻擊者針對以色列國防相關企業，並嘗試於 UEFI 啟動階段使用 RandReaper 惡意軟體刪除磁碟資料。

**參考來源:** [以色列國防相關企業遭攻擊，駭客企圖在UEFI開機階段以惡意程式RandReaper抹除磁碟資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBWX1dqbWxWRFRsbnBRTE5FeXNyMDd6am9qczJndmUydXZVS2lkRWRRbm1RMDRObUsxN21ZQ3NkRWdlcTFxTTVTMUxFeXhNUQ?oc=5>) 

---

📌 **駭客使用代理框架 ARTEX 自動化攻擊 NemesIIS**

Xakep 報導，駭客正使用代理框架 ARTEX 自動化攻擊 NemesIIS。

**參考來源:** [Для автоматизации атак на NemesIIS хакеры применяют агентный фреймворк ARTEX](<https://xakep.ru/2026/12/16/nemesiis-artex>) 

---

📌 **Microsoft 365 電子郵件驗證漏洞被利用，冒充超過 100 個品牌**

據報道，攻擊者正在利用 Microsoft 365 電子郵件驗證中的漏洞，繞過發件人身分驗證，從而冒充超過 100 個不同品牌。

**參考來源:** [Microsoft 365郵件驗證漏洞遭濫用，攻擊者繞過寄件者身分驗證並冒用逾百個品牌 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wSDVqbGo1cVlMcExNbHEtNC12ODROMGZhV21LX3ZyOVhVTkc2Uk1pVF9yMXdlbDEyb3hOTzVyT0h1X251aXp4eFoteEdhUQ?oc=5>) 

---

📌 **JVN：Mitsubishi Electric GX Works3 身分驗證繞過漏洞**

根據 JVN 報告，Mitsubishi Electric 的 GX Works3 軟體中發現涉及身分驗證繞過的漏洞。

**參考來源:** [JVN: 三菱電機製GX Works3における認証回避の脆弱性](<https://jvn.jp/vu/JVNVU91053774>) 

---

📌 **Dirty Wrap：Linux 核心長期存在的權限提升漏洞可能導致 Docker 容器脫出**

存在於 Linux 核心近八年的「Dirty Wrap」權限提升漏洞，可能導致 Docker 容器脫出。

**參考來源:** [Linux核心存在近8年的權限提升漏洞Dirty Wrap，Docker容器恐遭突破 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBQLUFDeE95eks1NjZKOVpCUlU0WTFiZmxKbGVSLWxMajhoNi1pbXVuNmFscGpXRWZ5eEp3SThELTNlZWZJaDc3M1ZlcVItZw?oc=5>) 

---

📌 **媒體報導：駭客入侵美國網路司令部並攻擊五角大廈**

俄羅斯媒體 Xakep 報導，駭客入侵美國網路司令部並攻擊五角大廈，該報導基於媒體報導，RSS 項目中未提供進一步技術細節。

**參考來源:** [СМИ: злоумышленники взломали Киберкомандование США и атаковали Пентагон](<https://xakep.ru/2026/12/17/uscybercom-attack>) 

---

📌 **攻擊者以機器速度行動：2027 年網路安全七大預測**

The Hacker News 發表 Ed Skoudis 關於 2027 年的七項預測，包括持續的人工智慧滲透測試、連同個別漏洞一同評估攻擊路徑、風險降低時間指標、董事會層級決策權、網路安全預算上升、初級網路安全學徒制式微，以及來自自動人工智慧代理蜂群的廣泛事件。文章將這些視為預測而非確定性，並敦促組織立即透過桌上演練、更快的防禦決策，以及將漏洞發現轉化為有意義的風險降低來開始準備。

**參考來源:** [When Attackers Move at Machine Speed: 7 Predictions for Cybersecurity in 2027](<https://thehackernews.com/2026/12/when-attackers-move-at-machine-speed-7.html>) 

---

📌 **日本 Pizza Hut 付款 API 漏洞暴露超過 407 萬筆記錄，包括超過 14,000 筆記錄的部分信用卡資訊**

iThome 報導，日本 Pizza Hut 的付款 API 漏洞導致超過 407 萬筆記錄外洩，其中超過 14,000 筆記錄涉及部分信用卡資訊。

**參考來源:** [日本必勝客支付API漏洞釀逾407萬筆資料外洩，逾1.4萬筆涉及信用卡部分資訊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBPckxlU0lYUEtfTGxkY3ducUZKUzdjREdhZ1dTcmNUbktLc1lQam9vaFBEWnI5ZWk3bXhMM0p0M3kzOVF3ZUt4Ui03ZEt4Zw?oc=5>) 

---

📌 **Yamaha 無線局部區域網路存取點受多個漏洞影響**

JVN 報告 Yamaha 無線局部區域網路存取點存在多個漏洞。詳細內容取自日本漏洞資料庫的標題。

**參考來源:** [JVN: ヤマハ製無線LANアクセスポイントにおける複数の脆弱性](<https://jvn.jp/jp/JVN33903110>) 

---

📌 **AhnLab 揭露 2027 年安全威脅：AI 代理與自動化漏洞攻擊為主要風險，籲加強 IT/OT 防護與威脅偵測**

iThome 報導 AhnLab 揭露 2027 年安全威脅，將 AI 代理與自動化漏洞攻擊列為主要風險，並強調亟待加強 IT/OT 防護與威脅偵測。

**參考來源:** [AhnLab揭露2027年資安威脅AI Agent、自動化漏洞攻擊成主要風險強化IT／OT防護與威脅偵測刻不容緩 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBWdU9PRmNPN2dVNkpFSERUNG9LLVJZdGQ5TkN4eS1nZnFEakR3SVdjVVJTa2s2N182Qkl0QXptUFkyblJsWjlNbHZDRQ?oc=5>) 

---

📌 **假冒 PC 版 GTA VI 竊取使用者加密貨幣與密碼**

Xakep 報導，假冒 PC 版 GTA VI 正在竊取使用者的加密貨幣與密碼。

**參考來源:** [Фейковые ПК-версии GTA VI крадут у юзеров криптовалюту и пароли](<https://xakep.ru/2026/12/17/gta-vi-malware>) 

---

📌 **隱私難以維護，NIST 更新框架以簡化流程**

Dark Reading 報導，NIST 已更新其隱私框架，協助組織管理因快速採用 AI 而加劇的資料隱私風險。

**參考來源:** [Privacy Is Hard. NIST Updates Framework to Make It Easier](<https://www.darkreading.com/data-privacy/privacy-hard-nist-update-framework-help>) 

---

📌 **英國資安管理專員揭露重大醫療個資外洩事件中的四項重大安全失敗；受害組織在被駭前已知相關問題**

iThome 報導，英國資訊專員辦公室揭露了導致重大醫療個資外洩事件的四項安全缺失，並指出受影響組織在遭到攻擊前已知悉相關問題。

**參考來源:** [英國ICO揭重大醫療個資外洩事故的四大資安缺失，受害機構遭駭前就已得知相關問題 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBlSXlEdERZak9PdXppRHdGUWhwZllEeGt1SlFFU0xVQnZ1a0xHUTVESnhSLWhEd2plSWN3MVJaQWRaWkl6ZmdHNEhoMzFjdw?oc=5>) 

---

📌 **PHP 預計於 12 月 17 日晚間發布重大安全更新**

iThome 報導，PHP 宣布將於 12 月 17 日晚間發布重大安全更新。

**參考來源:** [PHP預告將於12月17日夜間發布重大安全更新 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5vTU95d1Vrc2dhMHJ6THdLakpUckd3V0pVNWFlejdpb1lnSUg4RGJ2bEdpZGlmQ2Q5U1VEeUVabFZmZXFFMTVtZGlYWGJOZw?oc=5>) 

---

📌 **Meta 與台灣刑事調查局及國際夥伴合作，打擊跨境詐騙，切斷緬甸 40 個詐騙園區的非法網路連線**

Meta 與台灣刑事調查局及國際夥伴合作，透過切斷緬甸 40 個詐騙園區的非法網路連線，來擾亂跨境詐騙。

**參考來源:** [Meta攜手臺灣刑事警察局及國際夥伴打擊跨國詐騙，切斷緬甸40處詐騙園區非法網路連線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1tUndsWmRqcUstSEdUS2g1LUNsYWNaN1pDMnUyY1FqRF9hNjJhbDNQT093OHJqTXZhZHdiVXJDdUZoRnlUX3RTYVk2NlN1UQ?oc=5>) 

---

📌 **Akamai 揭露 2026 年安全洞察與 2027 年五項防禦重點：對抗機器速度攻擊，重塑企業安全防禦**

Akamai 發布其 2026 年安全展望與針對 2027 年的五項防禦重點，旨在對抗機器速度攻擊並強化企業安全態勢。

**參考來源:** [Akamai 揭示 2026 年資安洞察與 2027 年五大防禦重點：迎戰機器速度攻擊，重塑企業資安防線 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5tX0x6U0JmYk1aOFFxZHZ1bGJzWFhXc1hMYm4xM3g5MU5xRmdGV3c1LVF3WkFvTzl0S3NsalJCaldzREg3eGhDMG1idw?oc=5>) 

---

📌 **Leonardo 預訂系統被駭，高層主管被判刑**

Leonardo 預訂系統遭入侵，導致該公司高層主管被判刑。

**參考來源:** [Взлом системы бронирования Leonardo обернулся тюремными сроками для топ-менеджеров](<https://xakep.ru/2026/12/17/leonardo-breach>) 

---

📌 **企業應加快後量子密碼部署，因應量子計算時代**

iThome 報導，企業應加快後量子密碼部署，以應對量子計算帶來的風險。

**參考來源:** [迎戰量子運算時代 企業應加速後量子密碼佈局 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1BRWdfM043M2MyMVJJS1M4MW11X0pDbTlKdUMzVkE2Qm9ZWERCaVlvT3lXN3RMaHY4MU5xbDVQZXF2N3ZCVE45dkJDZw?oc=5>) 

---

📌 **2026.44.25.7 (FSD 15.1.2) 官方 Tesla 版本說明**

Not a Tesla App 發布官方 Tesla 軟體更新版本說明，版本為 2026.44.25.7，亦稱為 FSD 15.1.2。

**參考來源:** [2026.44.25.7 \(FSD 15.1.2\) Official Tesla Release Notes - Software Updates - Not a Tesla App](<https://news.google.com/rss/articles/CBMihwFBVV95cUxQWmhFMHhFM29RYVh1V3pod1A4VWtxak92Slp1MGE0X0c1MkRrSThZWHFZN2Q0OXdjSVRGR0ZwYno2MGxwaFVpQ2lkTW41MGZ4a2I4TldNRnpnMlVUZWZNWlZUbko2QWNCSUtLSWgzMmEzSmZiTmJVR2xWZ2hMVE9LVHRCaHN1ams?oc=5>) 

---

📌 **個人資料外洩激增，Whoscall 稱詐騙來簡訊與簡訊上升 93%**

iThome 報導 Whoscall 數據顯示，在個人資料反復外洩情況下，詐騙電話和簡訊上升 93%。

**參考來源:** [個資外洩連環爆！Whoscall：詐騙電話與簡訊增加 93% - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5hQTUtTnQwdjljRGRENEdia3FKZFBxbUtRN3ExR2VMN1hsS0VKVVZXUVNaaE9WbTZIY0tMTkdGdFpFaDY1MXpvRkVtNA?oc=5>) 

---

📌 **保險業的網路安全挑戰因一連串攻擊而惡化**

Dark Reading 報導，Allstate 和 MetLife 等保險公司，是 AI 能力攻擊者為了竊取敏感數據及利用複雜業務互連關係的有價值目標。

**參考來源:** [Insurance Sector's Cybersecurity Challenges Spiral Amid Spate of Attacks](<https://www.darkreading.com/cyber-risk/insurance-sector-cybersecurity-challenges-attacks>) 

---

📌 **JVN：GroupSession 存在多項漏洞**

JVN 報導，影響 GroupSession 的多項漏洞。

**參考來源:** [JVN: GroupSessionにおける複数の脆弱性](<https://jvn.jp/jp/JVN10589590>) 

---

📌 **SentinelOne 預測 AI 代理將於 2027 年改變網路攻擊方法與目標，呼籲企業強化威脅情報驗證與營運復原力**

iThome 報導 SentinelOne 的預測，AI 代理將於 2027 年改變網路攻擊方法與目標，企業需要強化威脅情報驗證與營運復原力。

**參考來源:** [AI代理改變網路攻擊方式與目標，SentinelOne預測2027年企業須強化威脅情報驗證與營運韌性 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9SR1ZuNjhvUm52X09tX1NCTWF1cTMxT0xoeWEwbmpWMEZTRUlFUFpDU0Q0TE1mNFl4YjVlV3NZU2NFSlAzeEJlZks3c0VBQQ?oc=5>) 

---

📌 **IBM 估計量子業務十年內年營收潛力達 300 億美元，擴展後量子密碼產品與諮詢服務 - iThome**

根據 iThome，IBM 預計其量子業務十年內可產生每年 300 億美元的營收，並計劃擴展後量子密碼產品與諮詢服務。

**參考來源:** [IBM估量子業務10年內年營收潛力達300億美元，將擴大PQC產品與顧問服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45YzZ5eGxoVlZCa0ZwMVhnRVRXTkZ1VmZTZUZPY05nd2RRcW1YcEllcG1KaUZoVlNNNi13ZGlzTkZXN3p1TkRiZlI3d3Jvdw?oc=5>) 

---

📌 **用於管理 AI 代理的隱藏提示在 GitLab 被發現 - Xakep**

Xakep 報告指，用於管理 AI 代理的隱藏提示在 GitLab 被發現。

**參考來源:** [На GitLab обнаружили скрытые промпты для управления ИИ-агентами](<https://xakep.ru/2026/12/17/gitlab-prompts>) 

---

📌 **JVN：西門子產品更新（2026 年 12 月）**

JVN 於 2026 年 12 月發布了西門子產品的安全更新。

**參考來源:** [JVN: Siemens製品に対するアップデート（2026年12月）](<https://jvn.jp/vu/JVNVU94213869>) 

---

📌 **這位 Neuralink 病患透過腦機介面以意念移動床鋪，得益於意外的協助因素**

一名 Neuralink 病患利用腦機介面移動了床鋪，報導指出有意外的協助因素。

**參考來源:** [This Neuralink patient moved his bed with his mind, thanks to an unexpected helper - Teslarati](<https://news.google.com/rss/articles/CBMirAFBVV95cUxPeVljOUtqRFNTbXZ6ZzhEZGNKLUVqTTA3NmpFMUVOSDViNTFqZVFJYlBJWWZxVlkwMVdNYm8zZldBdGNtMS1ITFJ6UjNQU0dkbDlJaGVIaGoyYUZHcWVCN0drM0RPTmpNdHlERzZYd04zV0tsb1BaRlZlOTJVV2NSNW9EMWpwTXdDQkRySXRaXzJ1NjkxcGo2TGczc1BYdlRIRm9fZU1kamY1S05J?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261217-1-1797534082902 -->
