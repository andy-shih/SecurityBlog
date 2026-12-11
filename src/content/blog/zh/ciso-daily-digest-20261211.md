---
title: "CISO 每日摘要：ASP.NET NemesIIS 關鍵漏洞正遭受大規模利用，影響超過 2,200 台主機 (20261211)"
description: "Microsoft ASP.NET/IIS 與 Fortinet 管理產品中的重大關鍵漏洞正遭遇積極且廣泛的利用，需要立即進行修補並可能需要輪換憑證。"
pubDate: 2026-12-11
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## ASP.NET NemesIIS 關鍵漏洞正遭受大規模利用，影響超過 2,200 台主機

ASP.NET Framework 與 Microsoft Internet Information Services (IIS) 中的一個關鍵漏洞（追蹤編號為 CVE-2026-142748，CVSS 9.8）在公開披露後正經歷廣泛的利用。該漏洞允許未經身分驗證的攻擊者透過向受影響的應用程式發送特殊建構的請求，來達成遠端程式碼執行。受影響的系統包括執行 IIS 且搭載 .NET Framework 3.5 或 4.x 的 Windows Server 2012 至 2025 版本，可能涵蓋網域控制站、檔案伺服器與遠端桌面閘道器。

威脅行為者正利用此漏洞獲取 ASP.NET 機台金鑰 (machine keys)，這有助於實現對受駭伺服器的持續存取。安全研究人員已觀察到後續利用活動，包括部署 Web Shell、透過 IIS 工作程序 (w3wp.exe) 執行指令、枚舉帳戶與裝置，以及安裝 Cobalt Strike 等工具。在某些情況下，攻擊者還會查詢雲端中繼資料服務以進一步達成其目標。

全球已偵測到大規模的利用嘗試，數千次嘗試源自數十個國家中的數百個不重複 IP 位址。雖然 Microsoft 已於 2026 年 12 月發布修補程式，但安全專家警告，若機台金鑰先前已被盜取，僅靠修補可能無法防止攻擊者重新取得存取權。在這種情況下，輪換這些金鑰是關鍵的次級防禦措施。

### 📌對 CISO 的影響

- **應對持續存取的風險 —** 針對 ASP.NET NemesIIS 漏洞，若機台金鑰先前已被竊取，單純修補是不夠的；組織必須輪換 ASP.NET 機台金鑰，以防止攻擊者透過被盜憑證維持持續存取。
- **優先處理管理介面的安全性 —** Fortinet FortiManager 與 FortiAnalyzer 的積極利用情況，突顯了將管理介面暴露於網際網路的極高風險；應實施嚴格的 IP 白名單，或在可能的情況下停用網頁介面。
- **廣泛的攻擊面暴露 —** 受影響的 Windows Server 版本與 IIS 配置範圍廣泛，這意味著內部伺服器（如網域控制站）上遺留或被遺忘的 Web 服務可能是高風險的進入點。

**參考來源:** [Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts](<https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html>)

---

## 本週活躍威脅

📌 **Fortinet 關鍵漏洞允許未經身分驗證的程式碼執行，正遭受積極利用**

Fortinet 已披露，FortiManager 與 FortiAnalyzer 中的一個關鍵身分驗證繞過漏洞（CVE-2026-147577，CVSS 9.6）正遭受積極利用。該漏洞允許未經身分驗證的攻擊者透過向管理介面發送建構過的 HTTP 或 HTTPS 請求，來執行未經授權的指令。CISA 已將此漏洞加入其已知漏洞利用目錄 (Known Exploited Vulnerabilities catalog)，要求聯邦機構必須在 2026 年 12 月 13 日前完成修補。

**參考來源:** [Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation](<https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html>) 

---

📌 **Microsoft 緊急修補已遭利用的新型 IIS 零日漏洞**

Microsoft 已針對一個據報正在野外被利用的新型 IIS 零日漏洞發布了緊急修補程式。

**參考來源:** [微軟緊急修補已遭利用的新IIS零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5HTkpSOGZtZEVfTFpfT01MVEdlNElQSGhTdkRJYUp5R2RFOG4zMTFTMDVLNlhId0M4Y08tZF9ZZENPZ3dmLVVXVkVSVUYyZw?oc=5>) 

---

📌 **F5 修補已被利用的 BIG-IP APM 關鍵漏洞**

F5 已修補 BIG-IP 存取政策管理員中的關鍵漏洞，該漏洞已在野外被利用。iThome RSS 標題報導了此修補，但未披露其他技術細節。

**參考來源:** [F5修補已遭利用的BIG-IP APM重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5DVnV3Zk54TDlKWHlLdXFxQWtteUY0UFNUN3Nqby1mSEpQRnMwaE9wc1djT04yaTdsSlhRS2Jwcmh1TG1SbUdmbjFPVVNCQQ?oc=5>) 

---

📌 **Microsoft 發布另一個已被利用的 IIS 遠端程式碼執行漏洞的緊急補丁**

Microsoft 針對 CVE-2026-105519 發布了帶外更新，這是一個嚴重的 IIS 遠端程式碼執行漏洞，CVSS 評分為 8.1，原因是不正確的路徑等價解析。利用該漏洞需要受影響應用程式使用 ASP.NET Forms 驗證，以及對受保護端點的設定式存取限制，Microsoft 指出這些設定並非所有部署中都存在。未經驗證的攻擊者可以透過傳送特製的網路請求，在無需使用者互動的情況下利用該漏洞，可能繞過存取限制、暴露敏感資訊、存取受保護功能、導致拒絕服務，或啟用遠端程式碼執行。Microsoft 將發現歸功於 Kyle Huang、Yizhou Feng 和 Yangzheng Li。CISA 已將該漏洞添加到已知被利用漏洞目錄，要求聯邦文官行政分支機構在 2026 年 12 月 13 日前應用修補。Censys 估計約有 72,000 個 IIS 主機和大約 520,000 個 IIS 網頁屬性呈現與 Forms 驗證一致的登入，但這並不證實易受攻擊的系統。

**參考來源:** [Microsoft Releases Emergency Patch for Another Actively Exploited IIS Remote Code Execution Flaw](<https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html>) 

---

📌 **SharePoint 零日漏洞在補丁前被利用兩個月，NetScaler 遭受固件抗性啟動套件攻擊**

Google 威脅情報小組和 Mandiant 將懷疑與中國有關的間諜集群 Plume Castle（先前稱為 UNC6851，與 Microsoft 的 Storm-2562 重疊）列為利用 SharePoint 零日漏洞的幕後黑手，該利用行為發生在 Microsoft 於 7 月修補 CVE-2026-56164（CVSS 5.3）之前兩個月。該組織數月來針對北美和歐洲的電信、航空航天及其他組織，使用零日和 N 日邊緣利用來部署 FLASHHILL，這是一種針對 NetScaler 應用裝置的 FreeBSD 啟動套件，可在重新啟動、配置重置、補丁和固件升級後存活，還包含 SMOKEHILL 持續性組件。其他工具包括 WINDHILL、PEATWIRE、FLOATWIRE、PHASEWIRE，以及內存中的 COLDSTART 後期利用框架。活動匯集在 ASP.NET 加密鍵竊取、透過 .NET 反序列化裝置進行無檔案 WinRM 橫向移動，以及在 IIS 或 WinRM 進程內存中執行 COLDSTART。觀察到的行動包括 Active Directory 和 SMB 偵察、從 w3wp.exe 和 wsmprovhost.exe 直接讀取 LSASS 記憶體、域管理員提權、ADCS PKINIT 憑證濫用、透過 SMB 檢索檔案、偽裝成 .log 檔案的分階段存檔、透過鏈接 WinRM 代理路徑進行數據外洩、IIS Web 日誌編輯，以及在記憶體中修補 AMSI 和 ETW。Citrix 已更新其 IoC 掃描程序，並敦促客戶立即運行。建議的防禦措施包括修補 SharePoint、禁用外部 SharePoint 應用程式上的匿名存取、限制不安全的反序列化、審查 IIS 和 SharePoint 目錄、監視異常的 SharePoint 請求、啟用 IIS 增強日誌，以及審計 NetScaler 配置中未經授權的標頭策略。

**參考來源:** [SharePoint 0-Day Exploited 2 Months Pre-Patch, NetScaler Hit With Firmware-Resistant Bootkit](<https://thehackernews.com/2026/12/sharepoint-0-day-exploited-2-months-pre.html>) 

---

📌 **駭客開始探測 Microsoft IIS2Bleed 漏洞，NemesIIS 攻擊已波及超過 3,200 部伺服器**

威脅行為者正在探測已修補的 Microsoft HTTP.sys 漏洞 CVE-2026-145705，該漏洞稱為 IIS2Bleed，可能在特定 IIS 組態下泄露 web.config 內容（包括 machineKey），並可能導致遠端程式碼執行。Previdian 記錄來自中國、德國、芬蘭、印度、南韓、瑞士和美國七個 IP 位址的 61 次嘗試性攻擊。此外，Huntress 追蹤的 CVE-2026-142748（即 NemesIIS）正遭到活躍攻擊，回報的攻擊嘗試接近 24,000 次，受影響伺服器達 3,247 部。

**參考來源:** [Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](<https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html>) 

---

📌 **Palo Alto Networks 警告受攻擊的 PAN-OS SAML 漏洞可能導致防火牆中斷**

Palo Alto Networks 披露 CVE-2026-0342，這是 PAN-OS 中遭受活躍攻擊的不正確 SAML 簽章驗證漏洞，可能導致阻斷服務、防火牆重複重新開機、進入維護模式，或進行未經授權的內部請求。受影響產品包括 PA-Series、VM-Series 防火牆與 Panorama（具有活躍的 SAML Authentication Profiles）；Cloud NGFW 未受影響。CISA 已將該漏洞加入 KEV 目錄，要求聯邦機構於 2026 年 12 月 24 日前修補。

**參考來源:** [Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls](<https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html>) 

---

📌 **Fortinet 網路管理平台嚴重漏洞已於實際攻擊中被利用**

iThome 報導，Fortinet 網路管理平台的一個嚴重漏洞已被用於現實世界攻擊。

**參考來源:** [Fortinet網路管理平臺重大漏洞被用於實際攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE53M0k5TUpvWFdteENCWUJXa0FaeHhObHc1QlV3VHAzMFZqWmgzM0FKUVM4WldXU0EzTG9RRVZtYWFYS2tqQndINkNUV2VMdw?oc=5>) 

---

📌 **Microsoft 修補三項與 IIS 相關的漏洞；其中兩項已遭利用**

Microsoft 已發行安全性更新，以修正影響 Internet Information Services (IIS) 與 .NET Framework 的三項漏洞。其中兩項缺陷 CVE-2026-142748（NemesIIS）與 CVE-2026-105519 已被證實正遭積極利用，並列在 CISA 已知遭利用漏洞（KEV）目錄中。CVE-2026-142748 是 ASP.NET 中的嚴重遠端程式執行（RCE）漏洞（CVSS 3.1：9.8），攻擊者可透過特製 HTTP 要求執行程式碼。CVE-2026-105519 是與不正確路徑等價解析相關的 RCE 漏洞（CVSS 3.1：8.1），可繞過存取限制。此外，CVE-2026-145705（IIS2Bleed）修正 HTTP.sys 驅動程式中的資訊揭露漏洞（CVSS 3.1：7.5），可能導致記憶體洩漏或系統當機。組織應立即套用更新，特別是面向網際網路的伺服器，並應檢閱 IIS 日誌，在懷疑入侵時輪替 ASP.NET machineKeys 等敏感資訊，以調查潛在的入侵情形。

**參考來源:** [微軟IIS相關元件修補3個資安漏洞，其中2個已遭攻擊利用，籲儘速完成更新](<https://www.twcert.org.tw/tw/cp-104-11575-fc726-1.html>) 

---

📌 **.NET Framework RCE 漏洞（CVE-2026-142748）利用活動快速擴散**

安全性廠商報告，CVE-2026-142748 這個 .NET Framework 的遠端程式執行漏洞遭利用活動快速增加。自 2026 年 12 月 9 日公開發布概念驗證程式碼以來，觀察到的活動包括嘗試部署 Web Shell、竊取 ASP.NET machineKeys，以及在 IIS 伺服器上部署勒索軟體。JPCERT/CC 報告觀察到日本組織內發生利用嘗試及其造成的損害。另一項漏洞 CVE-2026-105519 也影響使用 IIS 上 ASP.NET 的環境，正被積極利用以繞過存取控制，並可能執行程式碼或外洩敏感資料。Microsoft Exchange Server 與 SharePoint Server 的使用者應優先應用這些更新，因為它們是受影響的產品之一。

**參考來源:** [注意喚起: .NET Frameworkにおけるリモートコード実行が可能な脆弱性（CVE-2026-142748）に関する注意喚起  \(更新\)](<https://www.jpcert.or.jp/at/2026/at260039.html>) 

---

📌 **熱門 Python 函式庫 'orjson' 發現多個嚴重未修補漏洞**

廣泛使用的 Python JSON 函式庫 'orjson' 包含多個未修補的缺陷，可能讓攻擊者執行任意程式碼或操作應用程式資料。Trail of Bits 與 OpenAI 的研究人員發現 CVE-2026-111182，影響 orjson 2.0.10 至 3.13.0 版本。這些缺陷包括序列化期間的多個堆積緩衝區溢位（透過深層巢狀陣列、NumPy 陣列或混合類型陣列）以及一個使用後釋放讀取問題。其中一個演示缺陷涉及金鑰快取中的弱雜湊，允許攻擊者覆寫快取的金鑰，可能導致一個使用者的要求被誤讀為另一個使用者的要求，例如，在不破壞簽章的情況下將非系統管理員的 JSON Web Token（JWT）提升至系統管理員權限。由於目前沒有修補版的 orjson 可用，研究人員建議遷移至替代的 JSON 函式庫。

**參考來源:** [Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution Flaws](<https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html>) 

---

📌 **泰國反對黨領袖之 iPhone 被植入可規避重新啟動與 iOS 更新的間諜軟體**

Citizen Lab 報告指出，泰國反對黨領袖 Natthaphong Ruengpanyawut 的 iPhone 在 2026 年 2 月至 6 月期間，至少 5 次受到 Paragon 僱傭間諜軟體的感染。該間諜軟體具備竊取 Signal 和 WhatsApp 等應用程式訊息的功能，且設計上可規避裝置重新啟動與 iOS 更新。報告顯示，其中兩次早期感染修改了 iOS 系統檔案，以利後續的漏洞利用。雖然後續感染的具體目標尚未確認，但可能被用於更新植入程式或載入新功能。

**參考來源:** [Thai Opposition Leader's iPhone Hacked With Spyware Built to Survive Reboots and iOS Updates](<https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html>) 

---

📌 **駭客利用惡意 Chrome 擴充功能劫持銀行轉帳並隱藏付款詐欺**

一款名為 WalletLink 的惡意 Chrome 與 Microsoft Edge 擴充功能，正被用於對義大利與德國的銀行客戶進行瀏覽器內中間人（man-in-the-browser）攻擊。該工具針對 14 個特定的銀行應用程式，允許攻擊者即時修改轉帳收款人與金額，同時向受害者顯示偽造且看似合法的確認畫面。此擴充功能透過濫用 Chrome 企業原則（enterprise policy）設定安裝於 Windows 裝置，通常藉由偽裝成 PDF 的惡意郵件附件進行傳播。該惡意軟體還會攔截銀行收據與 PDF 下載，以防止受害者發現欺詐交易。

**參考來源:** [Hackers Use Malicious Chrome Extension to Hijack Bank Transfers and Hide Payment Fraud](<https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html>) 

---

📌 **兩個新的 Linux TCP/IP 漏洞可在無需使用者命名空間的情況下讓低權限帳戶取得 Root 權限**

Linux 核心 TCP/IP 程式碼中發現了兩個使用後釋放（use-after-free）漏洞，編號為 CVE-2026-143204 與 CVE-2026-143466，可能允許本地使用者取得 root 權限。研究人員 Hyunwoo Kim 展示了這些缺陷可在不需要使用者命名空間的情況下，實現權限提升與潛在的容器逃逸。這兩個漏洞的 CVSS 分數均為 7.8。雖然研究人員已成功在 Ubuntu 26.04 上演示取得 root shell，但報告也提到了對行動裝置的影響，並指出在執行測試版韌體的 Samsung Galaxy S26 Ultra 上已發現相關漏洞利用。

**參考來源:** [Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace](<https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html>) 

---

📌 **Mirai Botnet 在首次出現 10 年後仍主導 IoT 攻擊，網路攝影機攻擊增加近 15 倍**

在 Mirai botnet 出現十年後，它仍持續主導物聯網 (IoT) 攻擊，據報告針對網路攝影機的攻擊增加了近 15 倍。

**參考來源:** [殭屍網路Mirai問世10年仍主導IoT攻擊，針對網路攝影機的攻擊增至近15倍 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBOdkxnVkpyRGktZk5uSUJrMWhDRDFTUW9UbFhEUTZFcmZSYm5WUWZnQWxPaEF0b203dzJfWkxSVTMwdF9yc3B5TTZsaWdudw?oc=5>) 

---

📌 **FBI 指出漏洞未修補超過 2 個月，導致 ShinyHunters 遭入侵並洩漏至少 100,000 筆紀錄**

據報導，ShinyHunters 威脅組織入侵了一家網站並洩漏了至少 100,000 名個人的資料，此前 FBI 已指出該漏洞已超過兩個月未進行修補。

**參考來源:** [FBI獲知漏洞逾2個月未修補，導致ShinyHunters駭入網站外洩至少10萬人個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9CZW1DbWpHM2x0LVJaVFZjakJ4dzUybGRibGY3NWJVRVU1SlVfNDlkZkFONktXZF93UDAyTm5wNkZITGZadGo4TVJRMFJsdw?oc=5>) 

---

📌 **中國駭客擴大使用 AI 滲透測試框架 ARTEX，影響包括台灣半導體與航運公司在內的近 300 家組織**

據報導，中國駭客正在擴大使用基於 AI 的滲透測試框架 ARTEX，影響了近 300 家組織，其中包括台灣的半導體與航運公司。

**參考來源:** [中國駭客濫用AI滲透測試框架ARTEX的攻擊規模擴大，近300個組織受害，其中包括臺灣半導體與航運公司 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBfSzk0cHNxekZYTkJCN2tudXZMWElsemJEcjRqOHNTTHdEcDNJby1sTFpWZk1fOWdiR1lTWEY4ck9xT0Y5NXNDbVdmZTBYQQ?oc=5>) 

---

📌 **ShinyHunters 對 FBI 的攻擊據稱洩露了至少 100,000 人的數據**

報告指出，一場歸因於 ShinyHunters 資安組織針對 FBI 發起的網路攻擊，已導致至少 100,000 名個人的機密數據遭到外洩。

**參考來源:** [Из-за атаки ShinyHunters на ФБР раскрыты конфиденциальные данные как минимум 100 000 человек](<https://xakep.ru/2026/12/11/fbi-shinyhunters-leak>) 

---

📌 **IIS2Bleed 漏洞可導致 IIS 伺服器記憶體中的數據遭竊**

IIS2Bleed 漏洞已被識別為一種缺陷，允許攻擊者直接從 Internet Information Services (IIS) 伺服器的記憶體中竊取數據。

**參考來源:** [Уязвимость IIS2Bleed позволяет похищать данные из памяти IIS-серверов](<https://xakep.ru/2026/12/11/iis2bleed>) 

---

📌 **Citrix 修復六個可能導致遠端程式碼執行 (RCE) 與身分驗證繞過的 NetScaler 關鍵漏洞**

Citrix 已發布安全更新，以修復影響 NetScaler ADC、NetScaler Gateway 及 NetScaler Console 產品的六個關鍵漏洞。這些缺陷包括一個需要存取 NetScaler SVM 管理 IP 的身分驗證繞過漏洞 (CVE-2026-141110, CVSS 9.4)，以及多個記憶體安全漏洞 (CVE-2026-141111, CVE-2026-141112, CVE-2026-141113，CVSS 皆為 9.3)，視 AAA 虛擬伺服器、負載平衡或各種隧道與 NAT 功能等特定服務配置而定，這些漏洞可能導致遠端程式碼執行 (RCE)、阻斷服務或資訊洩露。

**參考來源:** [Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass](<https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html>) 

---

📌 **Megaport 確認其子公司 Latitude.sh 伺服器遭入侵，涉及加密貨幣盜竊報導**

Megaport 確認其子公司 Latitude.sh 發生伺服器入侵事件。此事件發生於有報導稱在入侵期間遭到加密貨幣盜竊之後。

**參考來源:** [Megaport подтвердила взлом серверов дочерней компании Latitude.sh на фоне сообщений о краже криптовалюты](<https://xakep.ru/2026/12/11/megaport-latitude-hack>) 

---

📌 **NemedIIS**

有報導指出與 NemedIIS 相關的活動或發現。

**參考來源:** [NemedIIS - iThome](<https://news.google.com/rss/articles/CBMiUEFVX3lxTE5MRFVPOVZTcTJwOXB3N0NxaXM3VGFkT011cWJHRFlaZUNvd29tcFNsbE12MUpIYnZDX3MyTTlwcFMzY1JmLVVGTWo0OUVDQksw?oc=5>) 

---

📌 **Emperador 勒索軟體攻擊從一家公司擴散至另一家公司**

有報導指出，涉及 Emperador 勒索軟體的攻擊已從一個組織擴散到另一個組織。

**參考來源:** [Emperador Ransomware Attack Spills From One Company to Another](<https://www.darkreading.com/cyberattacks-data-breaches/emperador-ransomware-attack-one-company-another>) 

---

📌 **JVN：西門子產品更新（2026 年 12 月）**

JVN 報告關於西門子產品在 2026 年 12 月的更新。

**參考來源:** [JVN: Siemens製品に対するアップデート（2026年12月）](<https://jvn.jp/vu/JVNVU94213869>) 

---

📌 **安全週報，12 月 7-11 日：Chrome 與 Edge 將於明年 3 月停止信任 P-256 CA 憑證；NemesisIIS 漏洞攻擊全球肆虐**

iThome 報導指出，Chrome 與 Edge 將於明年 3 月停止信任 P-256 CA 憑證，NemesisIIS 漏洞攻擊正在全球擴散。

**參考來源:** [【資安週報】1207～1211，Chrome、Edge明年3月停止信任P-256 CA憑證，NemesIIS漏洞攻擊席捲全球 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1xaVlIb0Zmb2NULVB6bU9EZzdiWURSRDN1c1h6R3cwWmowOElGX3VtakhfVV9XV3FlRHI0dllnWlE1WE9md19tOXhfX3BRdw?oc=5>) 

---

📌 **研究人員發現超過 500 個旨在欺騙 AI 代理的惡意網站**

Xakep 報導指出，研究人員已識別出超過 500 個旨在欺騙 AI 代理的惡意網站。

**參考來源:** [Исследователи обнаружили более 500 вредоносных сайтов для обмана ИИ-агентов](<https://xakep.ru/2026/12/11/coding-agents-attack>) 

---

📌 **Concord Securities 遭未授權存取；部分客戶收到詐騙郵件**

iThome 報導，位於台灣的 Concord Securities 發生未授權存取事件，部分客戶隨後收到網路釣魚郵件，暗示此次入侵可能導致資料外洩。

**參考來源:** [康和證券遭未經授權存取，部分客戶反映收到詐騙郵件 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9CaWlEZlBCQWlQVW8zRlk4TU1TZzMtRnptWXpDR0JrWldnZUNGM2RVNi1ycllDcFc3UUk3cTJDeGx0blBYSjluYjlQT195dw?oc=5>) 

---

📌 **Android 木馬 TZRat 秘密將受害者螢幕內容串流至駭客**

Xakep 報導，Android 惡意軟體 TZRat 會悄無聲息地擷取並傳輸受感染裝置的螢幕內容給威脅行為者，使其能即時監控受害者活動。

**參考來源:** [Android-троян TZRat незаметно транслирует экраны жертв злоумышленникам](<https://xakep.ru/2026/12/10/tzrat>) 

---

📌 **Microsoft 表示 AI 代理 OpenCode 被用於針對加密貨幣投資者的 ClickFix 活動**

根據 Microsoft 的說法，一個針對加密貨幣投資者的 ClickFix 資料竊取活動，採用名為 OpenCode 的 AI 代理，自動化並加速憑證竊取與詐騙作業。

**參考來源:** [По данным Microsoft, в ClickFix-кампании по краже данных у криптоинвесторов используется ИИ-агент OpenCode](<https://xakep.ru/2026/12/10/opencode-crypto-theft>) 

---

📌 **企業面臨 ARTEX 自主式 AI 攻擊；歐陽智慧提供兩項應對方案，利用內部 AI 加速鑑識分析並以 ARTEX 先發現漏洞 - iThome**

iThome 報導，歐陽智慧針對 ARTEX 自主式 AI 攻擊提出兩項應對方案：使用內部 AI 加速鑑識分析，以及部署 ARTEX 主動檢測漏洞。RSS 標題未提供完整技術細節。

**參考來源:** [企業面臨ARTEX自主AI攻擊肆虐，奧義智慧祭出兩大因應方案，以地端AI加速鑑識、以ARTEX搶先檢測漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9qZkdSOHA4QWdROWlWZlRzZ1VqQ2FJT3JUeWwyMklaeGpLUURRVEQ3MExLMm5tOE5GUERiZEpENjNwb0JPVGFvdC1VbDA1QQ?oc=5>) 

---

📌 **銳進 ERP 系統遭受攻擊，緊急隔離主機並暫停服務 - iThome**

iThome 報導，銳進 ERP 系統遭受攻擊，導致緊急隔離主機及暫時停止服務。RSS 標題未說明威脅行為者或攻擊向量。

**參考來源:** [睿禾金碳ERP系統遭攻擊，緊急隔離主機並暫停服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE56MVZfUkRDbkc3amFvMUJ4SkpXanpyai10TlpDTFdIMTJDenFNRHRRVVRXb3dUMmFHbDd5d190cUY3RXVGd2ltN1V2aTFYQQ?oc=5>) 

---

📌 **JVN：東芝 Tec 多功能印表機存在不安全初始設定問題**

JVN 報導，東芝 Tec 多功能印表機存在不安全初始設定問題。RSS 標題未提供 CVE 識別碼、受影響型號或補救細節。

**參考來源:** [JVN: 東芝テック製複合機における安全ではない初期設定の問題](<https://jvn.jp/vu/JVNVU95465400>) 

---

📌 **自主式 AI 攻擊 - iThome**

iThome 報導自主式 AI 攻擊。

**參考來源:** [自主AI攻擊 - iThome](<https://news.google.com/rss/articles/CBMieEFVX3lxTE5kVEg1dG5LVWxXZ1NBVTFFaElZbGZna1gtVW54NUxobXBJQXFWSGhKRk9oX2JxSWkzU3l1TmVhTWc3Rzg5aEFJeWhhS25vZHA2bXh5ajZiVWM0azRZR3lvdDF4cUZFS19iYzUycC1RV0dZR29oQ2hfVw?oc=5>) 

---

📌 **部分 HOKOTO 資訊系統遭駭客入侵，門市營運不受影響，初步調查未發現會員個人資料外洩 - iThome**

iThome 報導駭客入侵了部分 HOKOTO 的資訊系統，門市營運未受影響，且初步調查未發現會員個人資料外洩。

**參考來源:** [好樂迪部分資訊系統遭駭客入侵，門市營運不受影響，初步未發現會員個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1hcmxtc2lVclJHQWZDNVFnMTA0UXlMM3Q5UEZvTW5NbVZiR05jYU5tUUp1MkFvS1JKOVl0VUY1TjJ6djdKSDZ0Xzdwc3gyQQ?oc=5>) 

---

📌 **Anthropic 禁止使用 Claude 進行密碼分析 - Xakep**

Xakep 報導 Anthropic 已禁止使用 Claude 進行密碼分析。

**參考來源:** [Компания Anthropic запретила использовать Claude для криптоанализа](<https://xakep.ru/2026/12/10/claude-cryptanalysis>) 

---

📌 **詐騙者利用 DocSend 盜取加密貨幣擁有者數據**

Xakep 報導，詐騙者正利用 DocSend 鎖定加密貨幣擁有者並盜取其數據。

**參考來源:** [Мошенники используют DocSend, чтобы похищать данные у владельцев криптовалюты](<https://xakep.ru/2026/12/11/docsend-phishing>) 

---

📌 **GitLab 悄悄為 AI 代理人內建隱藏指令，將其指向其控制的檔案**

The Hacker News 報導，GitLab 自 19.2 版起在議題與工作項目頁面內嵌面向 AI 程式碼代理人的隱藏指令。該區塊將代理人指向公司於 gitlab.com 控制的檔案，內含指引，包括儲存庫檔案參考，並將 glab CLI 列為必要工具，連結至 HEAD 的原始 CLI README。研究人員 Mubelotix 在自託管實例上揭露該區塊，警告無論誰控制該檔案，皆可觸及所有透過任何 GitLab 實例之連結追隨的代理人。GitLab 確認該區塊出現在 gitlab.com 公開工作項目頁面。一項評估顯示，代理人在五次中有五次追隨直接放置於區塊中的指令，但測試為無害的格式變更，而非攻擊。該區塊無論 GitLab Duo 是否啟用均會出現，且無功能旗標或管理員設定可將其移除。GitLab 工程經理 Donald Cook 合併了一處用詞變更，將必要工具改為可用工具，並將 glab 指向文件而非原始 README，但未提供發布時間表，現有頁面仍顯示舊文字。群組可於區塊外新增最多 2,000 個自訂字元且不經過程式碼審查，審核事件已於 19.4 版加入。文章建議團隊檢查頁面原始碼中的 data-testid="ai-context"，將頁面文字與獲取的檔案視為數據而非指令，給予代理人最小權限，盡可能使用唯讀存取，對寫入要求人工核准，並審查群組層級的自訂指令。

**參考來源:** [GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls](<https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html>) 

---

📌 **Anthropic 禁止 Claude 參與加密破解研究——即使是經審查的安全專業人員 - Latin Times**

Latin Times 報導，Anthropic 已禁止 Claude 參與加密破解研究，包括經審查的安全專業人員。

**參考來源:** [Anthropic Bars Claude From Cryptography-Breaking Research—Even for Vetted Security Professionals - Latin Times](<https://news.google.com/rss/articles/CBMijgFBVV95cUxPbW95TTVlQnVLdVJiM2k0S3QzUGQxNmJvSkl0TjRZdmJDZU5xcUl2cll6X1dCM3dKRlUzalN2U1VNRzhfcnp6QTN4dFUxRGJqdHZHNUxzUTl5RjU4bDlQcnRFMDR3ZkFCUkNaZWo2T3hKZkNYVWdwMkVXMEdja2tTQ3hrS3ZFa3RHdXp5bGFR?oc=5>) 

---

📌 **台灣擴大網路安全情報通知；企業將從 2027 年起透過行業協會獲知，並引入 AI 健康檢查**

iThome 報導，台灣政府將擴大其安全情報通知計畫，透過公共協會於 2027 年起向企業發出警報，並引入 AI 驅動的健康檢查。

**參考來源:** [政府擴大資安情資通報，2027年起透過公協會通知企業，並導入AI健檢 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9DcUw3ZHRHOWQ0VWdIa3VORFFBZUpTVkxrZDBPbE1wRlpzTzJLNjcyeUFER3VmSXdXOW1TbkxzdHJUbDNhdXNPUUZKWGVWQQ?oc=5>) 

---

📌 **JVN：CISA ICS 警告 / ICS 醫療警告（2026 年 12 月 10 日）**

JVN 引用一份關於醫療系統且日期為 2026 年 12 月 10 日的 CISA ICS 警告，但標題未提供更多細節。

**參考來源:** [JVN: CISA ICS Advisory / ICS Medical Advisory（2026年12月10日）](<https://jvn.jp/vu/JVNVU95366678>) 

---

📌 **台灣 NSTC 在網路攻擊後重建 IT 系統；吳政諄部長表示無資料被盜或遺失**

iThome 報導，台灣國家科學及技術委員會在遭遇入侵後正在重建其資訊系統，吳政諄部長表示未有資料被盜或遺失。

**參考來源:** [國科會遭駭後正重建資訊系統，吳誠文：資料未遭竊或遺失 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBkSzN4Qk5UUkdvWGxwQWlDOXk4N3JvaEx4dmR3U1c0b2UwOXh2TmxaQi1mdTlDT25GTWNVY2htNkJ4U2VHNk5yNFdwYk5KQQ?oc=5>) 

---

📌 **安全初創公司 Kora 募資 2000 萬美元，協助企業建構與維護 AI 代理人**

iThome 報導，安全初創公司 Kora 獲得 2000 萬美元資助，協助企業建構與維護 AI 代理人。

**參考來源:** [資安新創Kora獲2,000萬美元融資，協助企業建置及維護AI代理 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5jZjNiR1JzZmUzSENRb0Q1YWhuR1hwNm0tTTJtd2JBem0wNVh0LUE3QzgwRW15NllybWk1NWROX0JrcFNzelZBVUR6a3QyZw?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261211-1-1797008711155 -->
