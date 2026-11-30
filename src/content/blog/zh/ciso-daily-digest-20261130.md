---
title: "CISO 每日摘要：美國 CISA 警告 GeoServer 與 Drupal 漏洞正遭主動利用 (20261130)"
description: "美國 CISA 警告 GeoServer 與 Drupal 漏洞遭主動利用；美國官員確認空軍 Cloud One 入侵，可能影響軍事戰術、人員及後勤數據；幣安相關駭客轉移另外 3550 萬美元的 ETH。"
pubDate: 2026-11-30
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 美國 CISA 警告 GeoServer 與 Drupal 漏洞正遭主動利用

iThome 報導，美國 CISA 警告 GeoServer 與 Drupal 漏洞正遭主動利用，引用 RSS 標題。

受影響組織應檢視公告細節，並盡快套用 GeoServer 與 Drupal 廠商修補程式。

資安團隊應優先評估曝險，並驗證已知利用活動是否影響其部署。

### 📌對 CISO 的影響

- **修補遭主動利用的 GeoServer 與 Drupal 漏洞 —** 優先檢視 CISA 公告，識別暴露的 GeoServer 與 Drupal 執行個體，並立即套用廠商修補程式。
- **評估空軍 Cloud One 入侵曝險 —** 評估雲端租戶隔離、身分識別與記錄控制，並調查類似軍事或承包商工作負載是否顯示入侵跡象。
- **監視加密貨幣盜竊後續活動 —** 追蹤另外 3550 萬美元的 ETH 轉移，檢視交易所提款控制，並準備在偵測到相關錢包時啟動客戶通知與凍結程序。

**參考來源:** [美國CISA警告GeoServer與Drupal漏洞遭到積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5Ka3ZQbnNaV0RQS1lZd1NHNWNGSEJQVnZWTGhPa1lsSVlrZFB4MW5mMXpEUjhBeFkzdlA5MEh0XzVlRGxJSnZyN2lURVlKZw?oc=5>)

---

## 本週活躍威脅

📌 **美國官員確認空軍 Cloud One 平台遭入侵，可能暴露軍事戰術、人員及後勤數據**

iThome 報導，美國官員確認空軍 Cloud One 雲端平台遭入侵，可能危及軍事戰術、人員及後勤數據。

**參考來源:** [美國官員證實空軍雲端平臺Cloud One遭駭，可能危及軍事戰術、人員與後勤資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8xc0RXODgtdHhhS0NJanExYW84R1hNVzdjbUlaNVVNVHVRZHFBNkM1dDNscHFKZ3I3UVZJdDlNU1d5N2JkdE82RzBfVmtWQQ?oc=5>) 

---

📌 **幣安駭客轉移另外 3550 萬美元的 ETH**

Xakep 報導，與幣安入侵事件相關的駭客轉移了另外 3550 萬美元的 ETH。

**參考來源:** [Взломавшие Binance хакеры перевели еще $35,5 млн в ETH](<https://xakep.ru/2026/11/30/binance-hacker-eth>) 

---

📌 **Linux 核心 NFS 伺服器漏洞 NFS2Root 允許未經驗證的遠端根存取權**

iThome 報導，Linux 核心 NFS 伺服器存在一個 12 年的漏洞，稱為 NFS2Root，允許未經驗證的遠端攻擊者獲得 root 權限。

**參考來源:** [Linux核心NFS伺服器爆出12年漏洞NFS2Root，未經驗證可遠端取得Root權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1Ja19GMmk0SGxQaWtXVVhDa1lJV2FyUDlUdHhCOWppRjNXWnIxSXhzbkFmNUNpbjBKcG03MzdUdTZyZlFuV3gzaXZSN1ZrQQ?oc=5>) 

---

📌 **嚴重 RabbitMQ OAuth2 漏洞可能在無需憑證的情況下授予管理員存取權**

The Hacker News 報導，嚴重的 RabbitMQ 管理外掛程式 OAuth2 漏洞，允許任何可連接到管理連接埠的人在管理與 OAuth2 外掛程式均已啟用並設定了用戶端金鑰時，在無需憑證的情況下鑄造特權權杖。已於 11 月 16 日推送修正版本 4.4.1 與 4.3.8，該漏洞追蹤為 GHSA-cfvg-5q96-8mhm，CVE 尚未發布，嚴重程度為 CVSS 9.1（Critical）。一位研究人員在 RabbitMQ 4.4.0 上演示了權杖鑄造、管理員權限確認、持久管理員帳戶建立以及 AMQP 登入。臨時緩解措施包括移除 management.oauth\_client\_secret 設定，或在管理連接埠前放置驗證，雖然移除金鑰可能會中斷身分提供者流程。修補不會移除透過該漏洞已建立的管理員帳戶。迄今尚未報告任何攻擊。

**參考來源:** [Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials](<https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html>) 

---

📌 **超過 2,300 台日誌收集器缺乏驗證，攻擊者可能偽造日誌以誤導 AI 安全調查**

iThome 報導，Brava Security 發現超過 2,300 台跨越至少 1,197 個組織的日誌收集器允許未經驗證的寫入存取。研究人員演示，添加 10 筆偽造的 Windows 事件記錄導致三款開源 AI 安全運營工具完全遺漏可疑登入活動。

**參考來源:** [逾2,300個日誌收集器缺乏身分驗證，攻擊者恐藉偽造日誌誤導AI資安調查 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBHWG1icTBhdWd0eDlQcjU4WWl0MTdrUTkxenY2Sy1jN1pZbWpEVmhHZkFCQ2k1akRiVzQyWS11RHJybTF5QnJGOW40ZFd1QQ?oc=5>) 

---

📌 **Erlang/OTP TLS 重大缺陷可能使攻擊者偽裝伺服器並攔截加密流量**

Erlang/Open Telecom Platform (OTP) TLS 用戶端實作中存在一個關鍵漏洞，追蹤編號為 CVE-2026-124286，CVSS 分數為 9.1，允許攻擊者在 TLS 1.2 握手期間繞過身分驗證。如果攻擊者處於中間人（adversary-in-the-middle）位置，他們可以透過發送未簽署的 ServerKeyExchange 訊息來偽裝成合法的 HTTPS/TLS 伺服器，導致用戶端錯誤地接受該連線為已驗證狀態。此缺陷會影響作為 TLS 用戶端的 Erlang 應用程式，並可能導致加密流量被攔截與竄改。為了降低風險，維護者建議升級至已修復的版本（OTP 29.0.3、28.5.0.9 或 27.3.4.14），或將用戶端限制在不受此漏洞影響的 TLS 1.3。

**參考來源:** [Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic](<https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html>) 

---

📌 **Android 惡意軟體針對 182 家銀行，並利用 AI 尋找資產最多的受害者**

研究人員發現了一款名為 Godfather Tech 的商用 Android 惡意軟體工具包，旨在進行遠端裝置接管與金融詐騙。該惡意軟體具備偽裝 56 個國家 182 家銀行以及 38 個加密貨幣或支付平台的能力。值得注意的是，該工具包利用了一項人工智慧輔助的分析功能，將受害者的簡訊內容發送至大型語言模型 (LLM)，以評估其財務狀況並優先針對高資產目標。其他惡意功能還包括即時螢幕串流、透過偽造覆蓋層（overlays）竊取憑證、攔截雙重身分驗證 (2FA) 驗證碼，以及使用光學字元辨識 (OCR) 來掃描敏感文件與銀行卡。

**參考來源:** [Android Malware Targets 182 Banks and Uses AI to Find Victims With the Most Money](<https://thehackernews.com/2026/11/android-malware-targets-182-banks-and.html>) 

---

📌 **據報 SAP GitHub 儲存庫遭入侵，攻擊者疑似使用 AI 工具**

報告指出 SAP 的一個 GitHub 儲存庫可能已遭到入侵，且有懷疑認為攻擊者利用了 AI 工具來協助此次入侵。

**參考來源:** [SAP驚傳GitHub儲存庫被入侵，攻擊者疑借助AI工具得逞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9Vd1doMzZ6MjZwWDIyVXlxR0c4OExlUlM0dHBKRFZJVkpaZlBZTlh4Y2RvQ0RKMmxqci1td2k1RV90ak1yakpabmUzZXV6UQ?oc=5>) 

---

📌 **Mandiant 警示 ASP.NET 防 CSRF 程式庫漏洞已遭利用，可能允許未經驗證的遠端程式碼執行**

Mandiant 表示，ASP.NET 防 CSRF 程式庫中存在一個嚴重漏洞正遭利用，攻擊者可能因此達成未經驗證的遠端程式碼執行。

**參考來源:** [Mandiant示警ASP.NET防CSRF函式庫重大漏洞遭利用，駭客可未經驗證遠端執行程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBiTVV6TWZXMXFUUkM5b20zYXh6bGNsa3ZhWklBZlAtWFVRYUNVVVdvZFVCY3JDWS1DNDZjVW5hNkFYQlgzVWZ4UGZEeUtGQQ?oc=5>) 

---

📌 **RubyGems 關鍵性缺陷本可讓任意 Gem 發布者在註冊表上執行程式碼**

RubyGems.org 註冊表存在一個關鍵性缺陷，編號為 GHSA-7h7w-m82c-x2xg（CVSS 9.0），允許擁有推送功能 API 金鑰的帳戶透過 YAML 標籤將攻擊者控制的正規運算式注入 Gem 中繼資料。測試中，維護人員將其與 Ruby 正規運算式編譯器中的記憶體損壞錯誤串聯，達成遠端程式碼執行。雖然 10 月 5 日至 11 月 4 日期間的生產環境遙測顯示沒有直接利用證據，但註冊表指出日誌保留期限有限，無法排除更早的嘗試。註冊表已實施修補，包括拒絕帶有正規運算式標籤欄位的結構驗證以及受限的 YAML 載入器。Gem 使用者無需採取行動，但自託管 RubyGems.org 軟體的運營者應更新至包含修補程式的最新提交。

**參考來源:** [Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry](<https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html>) 

---

📌 **朝鮮駭客攻破超過 7,600 個 GitHub 儲存庫**

報導指出，朝鮮駭客已成功攻破 GitHub 上超過 7,600 個儲存庫。

**參考來源:** [Северокорейские хакеры заразили более 7600 репозиториев на GitHub](<https://xakep.ru/2026/11/30/polinrider>) 

---

📌 **開源電子政務平台 DIGIT 在十國使用，曝重大漏洞 - iThome**

iThome 報導開源電子政務平台 DIGIT 存在重大漏洞，該平台已在十國採用。

**參考來源:** [10國採用的開源電子政務平臺DIGIT爆重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1haUxCMGJWQUVHdEpqTXZoWW9XcFZzM09FYXVxRFNsLVRQZzFnYWFRaFlFTzJMN0RjZ0Z3dGEtWFkyeXpXMU1KX3ZMbmZvQQ?oc=5>) 

---

📌 **Google Calendar 邀請隱藏網路釣魚攻擊；多重身份驗證仍無法防止帳戶被劫持**

TWCERT/CC 報導 Material Security 的 Operation CloudFire 調查，發現攻擊者自 2026 年 8 月中旬以來利用 Google Calendar 邀請，透過即時反向代理竊取已完成多重身份驗證的 Google 工作階段。Material Security 在一個月內攔截 68,676 封惡意訊息並下架 897 個相關網域，數字僅涵蓋同意的客戶，而非實際受害者數量。活動有所減緩，但威脅尚未確認完全結束。邀請使用語音信箱、招標文件、法院通知或逾期付款誘餌，有時來自先前聯絡過的帳戶。連結經由 Google 重新導向服務、Google Drive 分享網址或 Intuit 通知連結轉送，可能繞過僅檢查首個網域聲譽的系統。經過 Cloudflare Turnstile 驗證後，JavaScript 在瀏覽器記憶體中建構登入頁面，以降低靜態掃描偵測。Material Security 將該工具組命名為 Nyasher，使用隱藏欄位認證竊取和反向代理工作階段攔截，轉送簡訊代碼、驗證器代碼和行動核准提示，竊取網路工作階段 Cookie，涉及 MITRE ATT&amp;CK T1539，可能存取 Gmail、Drive 或 OAuth 第三方應用程式數據。該行動分析了 2,112 個惡意 URL、8,570 個遭入侵的寄件者位址，跨 6,354 個根網域；部分惡意頁面在通報後收到 Cloudflare 網路釣魚警告。誘餌後轉為 Google Drive 分享邀請，隨後減少。研究人員發現一個未啟動的 Microsoft 365 攻擊分支，但無證據證實針對該服務的攻擊。至 2026 年 11 月 6 日，公開數據未披露實際被入侵帳戶數量、數據外洩範圍或攻擊者身份。TWCERT/CC 建議審核 Calendar 邀請和重新導向連結，為管理員與高風險帳戶部署抗網路釣魚多重身份驗證，如 FIDO2 安全金鑰或通行密鑰，監控登入異常與 OAuth 授權變更，撤銷可疑工作階段與存取權，並比對 IOC 網域，包括 biddingselection\[.\]com、gcheckonline\[.\]live、voicenotemail\[.\]sbs、hostvipxfl\[.\]com、world-invitedocument\[.\]com、kinihunmeta\[.\]help、sommiedo\[.\]site、zyellop\[.\]online 和 burswel\[.\]sbs。

**參考來源:** [Google行事曆邀請暗藏釣魚攻擊，多因子驗證仍難防帳號劫持](<https://www.twcert.org.tw/tw/cp-104-11504-5a391-1.html>) 

---

📌 **MITRE 評估八大企業 IT 技術類別的 PQC 成熟度；僅兩類別正式整合後量子數位簽章 - iThome**

iThome 報導 MITRE 評估八大企業 IT 技術類別的後量子密碼成熟度，發現僅兩類別正式整合後量子數位簽章。

**參考來源:** [MITRE評估8類企業IT技術的PQC成熟度，僅2類已正式整合抗量子數位簽章 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45UGJTLXBEZW9TX0pjZnlWTk40NEJvX2k3VGpoSnRLbnN3MkxCQUZYR1FCQnBVODJvTUVTcGt3c3ZHdEpPbm5fc3VxcjFJQQ?oc=5>) 

---

📌 **Microsoft 將從 Windows Server 2028 移除 WSUS 伺服器角色、VBScript 和 WMIC**

iThome 報導，Microsoft 計劃從 Windows Server 2028 移除 Windows Server Update Services 伺服器角色、VBScript 和 WMIC。

**參考來源:** [微軟將移除Windows Server 2028的WSUS伺服器角色、VBScript與WMIC - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5aV2wxN2lXOUpUOC1CaF81cUp6Q1JPWGNUTjdIQ3l6ZE8wZldHTXgyOFRZbk5oQkk1UElMa2hLZHFEa0NfbVQ4eFdmQ3pPQQ?oc=5>) 

---

📌 **旺品外包訂位系統遭異常存取，11 位客戶歷史訂位記錄受影響**

iThome 報導，旺品外包訂位系統發生異常存取，影響 11 位客戶的歷史訂位記錄。

**參考來源:** [王品委外訂位系統遭異常存取，11名顧客歷史訂位記錄受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1TM1o0d2JES2E0bzRqNXJJbEh0cW8tRGtuWWkxQ3NBSTR5cEJsbC05LXY4Nl9CNjF0SGNLejdMckZVZ2t0NGJIY1ZYWUtpQQ?oc=5>) 

---

📌 **安全日報 11 月 30 日：New Balance 第三方服務供應商遭入侵，約 374 萬筆會員記錄可能受影響**

iThome 報導，New Balance 第三方服務供應商遭入侵，可能影響 374 萬筆會員個人資料記錄。

**參考來源:** [【資安日報】11月30日，New Balance第三方服務廠商遭入侵，374萬筆會員個資恐受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LUS1sSVpsb2pKdzdTUkhodjFCclhSQTZNdkozUnZaa2E3X3dWalF3TkUtVV83RWY4dnpRQlo0QUphdVF5cFB2a3B0QWRpdw?oc=5>) 

---

📌 **PyPI 增加四項新套件來源異常警示，協助識別 Python 供應鏈攻擊指標**

iThome 報導，PyPI 增加了四項新套件來源異常警示，以協助偵測 Python 供應鏈攻擊的跡象。

**參考來源:** [PyPI新增4種套件來源異常警告，協助辨識Python供應鏈攻擊跡象 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5sWTJvNmY5UXBQRkd3R3BCaFhpdUNKeGtSYlQ0X1A4eTRJOEVNRWY5QkpVQlVuSEpRUWRJNXYwSmdZdDN1WnlqSnhXdi11UQ?oc=5>) 

---

📌 **JVN：Siemens 產品更新 (2026 年 11 月)**

JVN 報告 Siemens 產品於 2026 年 11 月的更新。

**參考來源:** [JVN: Siemens製品に対するアップデート（2026年11月）](<https://jvn.jp/vu/JVNVU98354779>) 

---

📌 **Anshin 會員資訊遭未授權存取，信用卡與身分證號碼確認未受影響**

iThome 報告 Anshin 會員資料遭未授權存取，並確認信用卡與國民身分證號碼未受影響。

**參考來源:** [安心會員資料遭未經授權存取，確認信用卡及身分證字號未受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBUMFpFbHoxMzJlTVJCdjJXSG85YlBaTWJLa0RZd25CWHBJbEdUNzMyejZGYno5UmlQelJONFFOMlFRdm4talk0VEtiNTFSZw?oc=5>) 

---

📌 **偽造日誌 - iThome**

iThome報導偽造日誌。

**參考來源:** [偽造日誌 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE0xUUxhRGtkbTFCMUpGVnVzTEF2STV2emFWVUlFbEYycHRLU3NZamFoRnNfX3h3Mzc5bXVxZ054cFE4SHVPRHZQZ1JTNjcwLThJOEszdk93TzRDVVU4TGxSb19nb19NcEVPaVItaWdvRmtNdWtoS2c?oc=5>) 

---

📌 **異常轉帳與涉疑個資外洩：企業 IT 首先可檢查的事項 - iThome**

iThome報導，企業 IT 團隊應調查異常轉帳與涉疑個資外洩。

**參考來源:** [異常轉帳與疑似個資外洩，企業 IT 可以先查什麼？ - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9IWEcyRTJBTURSWVl4N0JLQ0FlS0Z6dVZyMXZjZjVEYVItV3Jlc2xlMzA2YzlUSklpNTE3cXRzM2RTbkhEQXgtZ0Qwcw?oc=5>) 

---

📌 **Linux 加密貨幣惡意軟體 SANSAR 將 GPU 使用率偽裝為 0% 以隱藏挖礦活動 - iThome**

iThome報導，Linux 加密貨幣惡意軟體 SANSAR 將 GPU 使用率偽裝為 0% 以隱藏挖礦活動。

**參考來源:** [Linux挖礦惡意軟體SANSAR可將GPU使用率偽裝為0%，藉此隱藏挖礦活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5XUk4yZ1ZQWDdXQTZHN1UxMFFFUElTc1BDdEctVDNUV1prVDdxcFp6bHhSWDI2V2JCYkRveVFHT2FqeUw0SzB0bmd2YUdsQQ?oc=5>) 

---

📌 **日誌收集器**

iThome 報導關於日誌收集器服務的內容。

**參考來源:** [日誌收集器 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxPSWFZODlBbEozYjRoeTdVQi0yQ3dBNThZb2ZzYjFtTTU0bnJUMlhadlBZQUhPOVFJMnd3bWZLekpjTURXdmVWMEF6UXZLOERjcGk1TVY3S3NadnpsVGFhUk1zS1dUaEtXRWRGRHo1UDVEQzNjbFpOdnRvTnNLejBoem13?oc=5>) 

---

📌 **Anthropic 工程師因關於密碼學的模糊貼文引發大規模 AI 資安恐慌**

《紐約郵報》報導，一名 Anthropic 工程師發布了一則關於密碼學的模糊社群媒體貼文，已引起 AI 資安社群的顯著關注。

**參考來源:** [Anthropic engineer sparks massive AI cybersecurity panic with vague post about cryptography - New York Post](<https://news.google.com/rss/articles/CBMitwFBVV95cUxPVG9RQnlnaGMxS1NBM01RWU1DNmxURGhJdkFWQUNNQ1NXWTVvV1NWc21xZHFDRF90MU5ILUFFeGxnLU5jOUU0aEtxM1ZkQUZzd3NsQWd1YWVFcXFQNkZISldCeFlnRXpicDU0YTZycDdLMGFYUWhwMHZiMU5aRWVvTGhFdXhJb192VlRkYlpqRXdwTUVGSmRuMTc0Slh4M1lmazhJM2FIN1B4Y1lUd3RtdFZ3c0dPRUk?oc=5>) 

---

📌 **後量子數位簽章**

iThome 報導關於後量子數位簽章的內容。

**參考來源:** [抗量子數位簽章 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxOXzMxTFA2aVJyZlNMeDEtTGoyV2EtOVRVVXZ3V1hpaWJHNjI4WjhxamVMR2JSNS1nMWZtNDBjcWFyNkJyVloyYVdyMEx2OWYtd09pZ09RMm5iaFIwXzNZNktiWEVEMDRHdVc4TFFMVGxsQ2FTWUI5c1pWU0MyMmdLdkd4UUcxQnR4NXpCQ2NDS2w0aXJhWlBDNmxn?oc=5>) 

---

📌 **Brava Security - iThome**

Brava Security 曾由 iThome RSS 標題報導。

**參考來源:** [Brava Security - iThome](<https://news.google.com/rss/articles/CBMiWEFVX3lxTFBhMlBrbWd5Qkk2YVJ1SGtVT0kyQmVtWkZmbHZZSzYxV2F0eWNMXzhiNmNlQnRuRVdWRmR3WjV1RG9xc1BvblFQUkxNMnF0TVAxX1VnZDNTTTI?oc=5>) 

---

📌 **FinTech RegTech 2026 Summit Puhong Information Chairman Lin Chuan-guo: RegTech Is Foundational Engineering for Financial Institutions Entering the Quantum Era - iThome**

iThome 報導，普鴻資訊董事長林全國於金融監理科技 2026 峰會上描述 RegTech 為進入量子時代金融機構的基礎工程。

**參考來源:** [金融監理科技2026 高峰論壇普鴻資訊董事長林群國：監理科技是金融機構跨入量子時代的基礎工程 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE4zbVc4Ty03MDFrOHE2N3NuT2RzbmNISF83NXA1YVJFYnV3VVFBYUFzLTJ3SWpjcVc1SnVUNW8yTWJwY1pNX1hCMklWUQ?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261130-1-1796055708926 -->
