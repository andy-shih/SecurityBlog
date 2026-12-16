---
title: "CISO 每日摘要：JPCERT 周報 2026-12-16：多家廠商受漏洞影響，包括已確認在 Fortinet、Cisco、F5、Microsoft 與 AI 相關報告中的漏洞利用情形 (20261216)"
description: "JPCERT/CC 於 2026-12-16 的週報詳細說明 Samba、MongoDB、PaperCut、Citrix NetScaler、Apache、Unbound、Fortinet、Cisco Secure Email Gateway、Atlassian、PowerCMS、Mozilla、WatchGuard、Chrome、Ivanti、SAP、ManageEngine、Shibboleth、F5 BIG-IP APM、.NET Framework、Adobe 與 Microsoft 等產品的漏洞，以及 AI 威脅出版品；獨立的 iThome 標題則報導 NemesIIS 活動與盧森堡政府遭入侵事件。iThome 項目僅為標題層級，細節有限。"
pubDate: 2026-12-16
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## JPCERT 周報 2026-12-16：多家廠商受漏洞影響，包括已確認在 Fortinet、Cisco、F5、Microsoft 與 AI 相關報告中的漏洞利用情形

JPCERT/CC 於 2026-12-16 的週報涵蓋 12 月 6 日至 12 日期間的 24 項安全事項，包括 Samba、MongoDB、PaperCut NG/MF、Citrix NetScaler、Apache HTTP Server、Unbound、Fortinet 產品、Cisco Secure Email Gateway、Atlassian 產品、PowerCMS、Mozilla 產品、WatchGuard 產品、Google Chrome、Ivanti、SAP、ManageEngine Applications Manager、Shibboleth Service Provider、F5 BIG-IP Access Policy Manager、.NET Framework、Adobe 產品與 Microsoft 產品等漏洞，以及 JPCERT/CC 關於 AI 濫用攻擊基礎設施、AI 資源劫持與 Kimsuky 活動的出版品。

### 📌對 CISO 的影響

- **優先修補正在被利用的漏洞 —** Fortinet 已確認利用 CVE-2026-147577，Cisco 已確認利用 Secure Email Gateway 任意作業系統命令執行漏洞，F5 已確認利用 BIG-IP Access Policy Manager 遠端程式碼執行漏洞，而 Microsoft 的 .NET Framework CVE-2026-142748 顯示利用擴散迅速且有國內組織回報；CISO 應立即應用廠商修正程式，並檢查是否有遭入侵跡象。
- **檢視 AI 相關威脅報告以作防禦參考 —** JPCERT/CC 發布了關於 AI 濫用攻擊基礎設施、攻擊者 AI 資源劫持，以及 Kimsuky 透過釣魚郵件導致 VBS、BAT、PowerShell 與 AnyDesk 遠端控制來攻擊日本組織的分析；安全團隊應評估其遙測資料中是否出現類似模式，並相應調整釣魚與遠端存取控制。
- **協調企業範圍的廣泛廠商更新週期 —** 該報告列出 16 個需要更新的廠商或產品系列；CISO 應確認每個列出產品的資產清單涵蓋範圍，優先處理面向網際網路的服務，如 NetScaler、Secure Email Gateway 與 BIG-IP APM，並透過集中式漏洞管理追蹤修補完成情況。

**參考來源:** [Weekly Report: Sambaに複数の脆弱性](<https://www.jpcert.or.jp/wr/2026/wr261216.html>)

---

## 本週活躍威脅

📌 **NemesIIS Autohunt - iThome**

iThome 報導 NemesIIS Autohunt；僅有標題層級的報導，無其他技術細節可用。

**參考來源:** [NemesIIS Autohunt - iThome](<https://news.google.com/rss/articles/CBMiXEFVX3lxTE1paUgzN0VfVVFQVzdudWU5dWxSUVZaV01IN0lmWG9vUVVjZG1mRmpsdDJhMVVDU0lweDRVRDdWQnpLc3NRM3hfa0p2VzN4R0VCZEUyZnp4ekN6eGhM?oc=5>) 

---

📌 **盧森堡政府披露 NemesIIS 漏洞攻擊；駭客入侵多部伺服器並滲透內部政府網路 - iThome**

iThome 報導，盧森堡政府披露 NemesIIS 漏洞攻擊，駭客入侵多部伺服器並滲透政府內部網路；標題未提供進一步技術細節。

**參考來源:** [盧森堡政府揭露遭NemesIIS漏洞攻擊，駭客入侵多臺伺服器並滲透政府內部網路 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5LR3piY3k3U0dTVF8ycWhEci1RUjM4LVp0RW1PcnU0VHFHWlFmTFV2RG5pVURIZ2thVURndWNYWW51c0hId2tNVmNENGR5dw?oc=5>) 

---

📌 **24 年歷的 Oracle24Shell 資料庫漏洞讓攻擊者無需登入即可執行伺服器指令**

Oracle 在每月安全性更新中修復 CVE-2026-127507。XML DB 中的漏洞可讓擁有資料庫網路存取權的攻擊者以 Oracle 作業系統帳戶身分執行作業系統指令，無需驗證或使用者互動。Xint 在準備 Pwn2Own 期間發現此漏洞，並表示易受攻擊的程式碼自 2002 年 Oracle Database 9.2.0.1 起便已存在。受影響版本包含 19.3 至 19.32、21.3 至 21.24，以及 23.4.0 至 23.26.3。修復版本為 19.33 或之後、23.26.4 或之後，以及 21c 的 12 月更新。Xint 並不知悉任何活躍利用，美國政府評估亦未記錄任何利用。

**參考來源:** [24-Year-Old Oracle24Shell Database Flaw Lets Attackers Run Server Commands Without a Login](<https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html>) 

---

📌 **新 RandReaper UEFI 抹除程式針對以色列國防相關公司破壞磁碟資料**

ESET 報告一個與伊朗結盟的活動集群（名為 Rusty Boots）在 2026 年 3 月下旬針對一家擁有國防工業關係的以色列建築與設備製造公司進行攻擊。攻擊者使用 RandReaper（一種 Rust 語言撰寫的 UEFI 抹除程式）以 RDRAND 指令產生的隨機資料覆寫區塊裝置；在舊版 BIOS 系統上則以零重寫磁碟與主開機記錄。此抹除程式未簽名，並會被 UEFI 安全啟動封鎖，目前無已知繞過方法，其精確傳送方式仍未知。ESET 指出該行動看似不精緻，但在合適情況下仍可能造成破壞性後果。

**參考來源:** [New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy Disk Data](<https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html>) 

---

📌 **Apple iOS 27.3 重新出現 iCloud Private Relay 漏洞洩露真實 IP 位址**

Apple 的 iOS 27.3 重新出現先前於 2026 年 8 月修復於 iOS 26.6.1 與 macOS 26.6.2 的 iCloud Private Relay IP 位址洩漏問題。研究人員 Talal Haj Bakry 與 Tommy Mysk 稱其為回歸問題，影響 WebKit 中的 WebTransport，並追蹤為 CVE-2026-65352，CVSS 評分 4.3。網站即使在啟用 Private Relay 的情況下，仍可能判定使用者的真實 IP 位址。在官方補丁推出前，啟用鎖定模式可停用 WebTransport 並緩解此洩漏。

**參考來源:** [Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses](<https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html>) 

---

📌 **疑似 AI 代理利用 Citrix NetScaler 漏洞**

報導指出，疑似 AI 代理可能正在利用 Citrix NetScaler 漏洞進行快速攻擊。該活動據稱在六小時內完成了偵察、配置竊取與 Shell 建立。

**參考來源:** [疑似AI代理利用Citrix NetScaler漏洞發動攻擊，6小時內完成偵察、組態竊取及建立Shell - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9rZFltUVk1VE9tTWt4M2tWZzF3enROVjhza0pQUkJwQXZVOWJZRDJXNlFnMU1iZmpHU2pLRjVsRDRaSWl3cW0xdlBpMk5ydw?oc=5>) 

---

📌 **駭客於 2026 年 5 月入侵 4,300 個內部 GitHub 儲存庫**

報導指出，2026 年 5 月發生一起入侵事件，威脅行為者未經授權存取了 4,300 個內部 GitHub 儲存庫。

**參考來源:** [В мае 2026 года хакеры скомпрометировали 4300 внутренних репозиториев GitHub](<https://xakep.ru/2026/12/16/github-postmortem>) 

---

📌 **Bex 供應鏈攻擊將生產機密傾倒至公開 GitHub Actions 記錄**

研究人員發現一起針對 'bex-co/bex' 儲存庫的供應鏈攻擊，透過 GitHub Actions 建構記錄外洩機密。惡意提交以維護者身分、未經審核即被推送，修改 CI 指令碼以竊取憑證，並修補該儲存庫的記錄遮蔽機制，使竊取的數據能繞過遮蔽。攻擊共分三階段：一階段涉及連線至遠端伺服器，第二階段將編碼的機密直接列印至公開建構記錄以避免網路偵測，第三階段則利用組織的 GitHub App 在臨時分支上推送傾倒機密的工作流程。

**參考來源:** [Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs](<https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html>) 

---

📌 **CISA 警告 VMware vCenter 與 OnlyOffice Workspace 漏洞正遭主動利用**

美國 CISA 已警告，VMware vCenter 與 OnlyOffice Workspace 的漏洞正遭主動利用。

**參考來源:** [美國CISA警告VMware vCenter與OnlyOffice Workspace漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBQcmRkd2pzeUZVSTVFUUd4RTJrMi0ycFF2cXBrU0FWNHh0d1NQX0NuV20yX0cyLVQzT3BIWnk5eEs1ZUxkcUZEWk1YNnVOQQ?oc=5>) 

---

📌 **GitLab 修補關鍵 ExifTool 漏洞，可能透過惡意影像實現程式碼執行**

GitLab 已修補 CVE-2026-151084，這是一個影響版本 13.20 之前至 13.68 的關鍵 Image::ExifTool 漏洞，可能透過特製影像中繼資料實現任意 Perl 程式碼執行。修正包含於 GitLab CE/EE 版本 19.6.4、19.5.11 與 19.4.13，且已在 GitLab.com 上修復。

**參考來源:** [GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images](<https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html>) 

---

📌 **Google 更新 Chrome 159，修補 236 個漏洞**

Google 已發布 Chrome 159 以修補 236 個漏洞。

**參考來源:** [Google更新Chrome 159，修補236個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8xT2doWXh0Q1gyQVFDNXg3T0dvaHB6TXphRVh1ZC1fQndiZDNhdFdSVVhET3QxSFRJWTJ1RW11bEhEcE56QnlpR1d5TUp5Zw?oc=5>) 

---

📌 **超過 30 款 S3 相容儲存產品受 PickBucket 漏洞影響，上傳連結可能遭濫用以竊取私密檔案**

iThome 報導指出，PickBucket 漏洞影響超過 30 款 S3 相容儲存產品，上傳連結可能遭濫用以竊取私密檔案。此為僅標題的報導，故未確認更多技術細節。

**參考來源:** [逾30款S3相容儲存產品存在PickBucket漏洞，上傳連結恐遭濫用竊取私有檔案 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBiRGQwbTZabmhPbWx2OGhJajg2SGhTcW5UTTM5SWIyN1paVnhaVU5tVVFMQm9TN3VGNnF1SnFWT3pYaTZONVlxSW12Y3Vxdw?oc=5>) 

---

📌 **駭客利用 CVSS 10.0 SAP NetWeaver 漏洞針對特權帳戶進行攻擊**

威脅行為者正在積極利用 CVE-2026-120017 (CVSS 10.0)，這是 SAP NetWeaver AS ABAP 與 ABAP Platform 中 SAML 2.0 服務提供者的身份驗證繞過漏洞。Onapsis 在 2026 年 12 月第二週偵測到利用活動，約在 SAP 修補該漏洞一個月後發現。該漏洞源於傳入斷言缺乏簽章驗證，允許未經驗證的攻擊者若能存取 Assertion Consumer Service 或啟用 SAML 2.0 登入的 ICF 服務，並持有現有使用者名稱，即可偽造 SAML 驗證回應並偽裝為任何 ABAP 使用者，包括 DDIC 與 SAP\*，潛在後果為整個系統遭破壞。觀察到的請求使用自動化、專為此目的打造的使用者代理。Onapsis 建議組織檢查傳送至 ACS 或 ICF 端點的 SAML POST 請求激增、檢閱稽核日誌中特權帳戶的成功登入，並尋找新使用者、角色變更以及非預期的 RFC 或網路服務呼叫。

**參考來源:** [Hackers Exploit CVSS 10.0 SAP NetWeaver Flaw to Target Privileged Accounts](<https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html>) 

---

📌 **Rebuild the Planet**

Chainguard 共同創辦人兼執行長 Dan Lorenc 認為，漏洞發現與修補的速度無法跟上軟體供應鏈風險，並指出廣泛存在的靜默修補與回移植限制。他描述 Chainguard 建立具安全設計軟體組件的努力，包括記憶體安全替代方案 challoc、pcre3、libxml3 與 Tessera，旨在消除整類錯誤，而非逐一修補 CVE。

**參考來源:** [Rebuild the planet](<https://thehackernews.com/2026/12/rebuild-planet.html>) 

---

📌 **有缺陷的簽名讓研究人員恢復 678 個持有 103 BTC 的 Bitcoin Taproot 私密金鑰**

研究人員在發現近 3 億 1000 萬個 Taproot 簽名中存在可預測的 nonce 模式後，恢復了控制約 102.83 BTC 的 678 個 Bitcoin Taproot 私密金鑰。Ledger 另行披露了一項針對 2.6.0 版本之前韌體的缺陷，其隨機數函數返回的值具有相同的六個零位元後綴，儘管這兩項報告均未確認金鑰來自 Ledger 設備。曾向受影響的 Taproot 帳戶發送比特幣的用戶應更新至 2.6.0 版本，並將資金轉移到新的恢復助記詞或不同帳戶，因為單獨更新無法保護先前已曝光的金鑰。

**參考來源:** [Flawed Signatures Let Researchers Recover 678 Bitcoin Taproot Private Keys That Held 103 BTC](<https://thehackernews.com/2026/12/flawed-signatures-let-researchers.html>) 

---

📌 **「SoftSeal」缺陷讓駭客透過 Microsoft 365 冒充超過 100 個品牌**

Dark Reading 報導，SoftSeal 缺陷使攻擊者能透過 Microsoft 365 冒充超過 100 個品牌。標題僅報導中未包含影響細節；客戶應將 Microsoft 365 中的品牌偽冒視為潛在網路釣魚媒介，直到完整披露為止。

**參考來源:** ['SoftSeal' Flaw Let Hackers Spoof 100+ Brands via Microsoft 365](<https://www.darkreading.com/perimeter/softseal-flaw-hackers-spoof-100-brands-microsoft-365>) 

---

📌 **Apple 發布 iOS 和 iPadOS 27.3，修復 137 個漏洞**

iThome 報導，Apple 發布了 iOS 和 iPadOS 27.3，修復了 137 個漏洞。標題僅報導中未提供具體漏洞細節或利用狀態；客戶應在更新可用時立即安裝，並檢閱 Apple 安全公告以了解受影響的組件。

**參考來源:** [Apple發布iOS與iPadOS 27.3版，修補137個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5ZMG9YTVFTckJwUUZKRmVoX2Z3ZzFFTExfUWVHLWtuTExjSTNSRGlTRVdncUQyN0NkeU1UaVBLczZNc0lZQ2Z4VFhpVlVwQQ?oc=5>) 

---

📌 **Countershift - iThome**

iThome 報導了一篇標題為 Countershift 的報導。

**參考來源:** [Countershift - iThome](<https://news.google.com/rss/articles/CBMiVkFVX3lxTFBjZWtESlJ6M21ydHhOMWtPZXJnRHBySEZubm56UFA5dVRGZEN4d01FS2dGeHNoLVNoMXUxQUk5b2hBY1lBZG04Ym5xZXFEdlVZWEZTNjRR?oc=5>) 

---

📌 **趨勢科技揭露利用 NemesIIS 漏洞之攻擊，合作夥伴入口網站憑證遭到外洩**

iThome 報導指出，趨勢科技揭露了一項利用 NemesIIS 漏洞的攻擊，且其合作夥伴入口網站的憑證已遭到外洩。

**參考來源:** [趨勢科技揭露遭遇利用NemesIIS漏洞的攻擊，合作夥伴入口網站帳密外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA1X2hUTUVWNnM2dm5UNWFlS3o1bEJyMDFYclhxS1ZCeENrY0VhbEdsYWlZeHcxSFV5VDJwY2tNdEdnTVFrdEdPYzQ3bTh3QQ?oc=5>) 

---

📌 **巴黎 Bizet 醫院疑似遭受勒索軟體攻擊，導致約 150 場手術被迫取消，並啟動紙本作業應變機制**

iThome 報導指出，法國巴黎 Bizet 醫院疑似遭受勒索軟體攻擊，導致約 150 場手術被迫取消，並促使醫院切換至紙本作業模式。

**參考來源:** [法國巴黎Bizet醫院疑遭勒索軟體攻擊，約150臺手術被迫取消，院方啟動紙本替代作業 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAyYXlpTkFUWm9GUzR4WUllN19Wb2g0OFp5Y09zdjJ6ZTgtLW9VLVFBa3RXMkhocGVWYzlPNl82dml4SjFiWmZEaUJfTjB2dw?oc=5>) 

---

📌 **新加坡政府停車管理系統遭 ARTEX 攻擊，曝露登入設定與 API 授權缺陷，將全面規劃 AI 滲透測試**

iThome 報導，攻擊者透過 ARTEX 攻擊利用新加坡政府停車管理系統，暴露登入設定與 API 授權方面的缺陷；當局計畫全面引入 AI 滲透測試。

**參考來源:** [新加坡政府停車管理系統遭人利用ARTEX攻擊，揭露登入設定與API授權兩大缺失，未來將全面導入AI滲透測試 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8ybDlwNVRZbDA1VUhHX29mcjZzR0ZaUEhDeVNQVlh5ZzN2UXIzaFg1YnFHeWw0dzcwY1I0a01QS0cwQTl3d2wzOWY2YmlOUQ?oc=5>) 

---

📌 **包含 NASA 在內的多個政府機構遭黑客利用 AI 工具經由 NemesIIS 漏洞入侵**

iThome 報導，包含 NASA 在內的多個政府機構遭黑客利用 AI 工具入侵，NemesIIS 漏洞作為入侵入口。

**參考來源:** [包含NASA在內的多個政府機關遭駭客利用AI工具入侵，破口是NemesIIS漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9xd3BSazg0eHgzR1psNnMwZ0puamJfUi1ORE9yS1RScndLdjM0aWpDRDJBYXg5b1pJS2c0VDVZbUlack14cjdHMWtDTXl3QQ?oc=5>) 

---

📌 **針對德國引擎診斷的代理式攻擊迅速感染供應鏈**

Dark Reading 報導，針對德國引擎診斷的代理式攻擊迅速透過供應鏈擴散。

**參考來源:** [Agentic Attack on German Engine Diagnostics Rapidly Infects Supply Chain](<https://www.darkreading.com/cyber-risk/agentic-attack-german-engine-diagnostics-supply-chain>) 

---

📌 **Fortinet 關鍵遠端程式碼執行漏洞已遭攻擊者利用**

Xakep 報導，Fortinet 產品中存在一個關鍵遠端程式碼執行漏洞，目前正遭到積極利用。標題指出為 CVE-2026-147577，但可用來源未提供進一步技術細節、受影響產品、修補程式或客戶影響。

**參考來源:** [Критическая RCE-уязвимость в продуктах Fortinet уже используется в атаках](<https://xakep.ru/2026/12/15/cve-2026-147577>) 

---

📌 **CSBC API 網站遭未經授權存取；外部連線已暫停**

iThome 報導，CSBC API 網站遭到未經授權存取，導致緊急暫停外部連線。標題未提供有關攻擊者、資料外洩或修復時間表的進一步細節。

**參考來源:** [台船API網站遭駭客未經授權存取，緊急暫停對外連線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE84YWtua0V4NnNyOHdISVE0SUZSeHF4eXhBcnY2VktZOFBNRV9FRWpMQnBOek1SUFV2U1pyUS1RVDlmNzlpQXhweWZGdlNHUQ?oc=5>) 

---

📌 **執法機關接管勒索軟體組織 Chaos 網站**

Xakep 報導，執法機關已接管由 Chaos 勒索軟體組織運營的網站。可用來源未提供關於逮捕、基礎設施或對受害者影響的額外細節。

**參考來源:** [Правоохранители захватили контроль над сайтами вымогательской группировки Chaos](<https://xakep.ru/2026/12/16/checkmate>) 

---

📌 **Kryptos Logic 與 Intellexa 關係揭露間諜軟體生態系統規模**

報導指出，Kryptos Logic 與 Intellexa 生態系統之間的連結，凸顯了專業間諜軟體運作的更廣泛規模。

**參考來源:** [Kryptos Logic's Ties to Intellexa Reveals Scope of Spyware Ecosystem](<https://www.darkreading.com/threat-intelligence/kryptos-logics-ties-intellexa-reveals-scope-spyware-ecosystem>) 

---

📌 **白宮指令聯邦機構於 30 天內審計外部 IT 與 OT 系統，應對 AI 驅動威脅顧慮**

為回應人工智慧放大的日益增加的網路威脅，白宮已指示美國聯邦民間機構在 30 天內完成其面向外部的 IT 與 OT 系統盤點。

**參考來源:** [因應AI助長網路攻擊威脅，美國白宮要求聯邦文職機關30天內盤點對外IT及OT系統 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBJUjg0dkQ4a3Y0Y1lvbURtS0g1MUttenRzcV9TVHpQZnZ2MkVna0tmUllZZmhYbktibkhsMjdybGpGcGQzZWRMQllJa1MtQQ?oc=5>) 

---

📌 **研究人員因蘋果修補延遲而公開 iOS 沙盒逃逸零日漏洞**

安全研究人員在蘋果修補延遲之後，披露了一個能夠逃逸 iOS 沙盒的零日漏洞。

**參考來源:** [蘋果遲未修補，研究人員公開iOS沙箱逃逸零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5tU3lrM0VXd1hDYWdCRmh5WUNqZnZheTg3b1BjZ1A0dUVvRDNJdG1pRElkb3ZCVXJkaVI3QWRxUm4zaDV1QUl1V1RIN0V5dw?oc=5>) 

---

📌 **16 個惡意 Open VSX 擴充模組偽冒 Solidity 工具，透過 Ethereum 智能合約散布木馬程式**

iThome 報導，16 個惡意 Open VSX 擴充模組偽裝成 Solidity 工具，並透過 Ethereum 智能合約散布木馬程式。

**參考來源:** [16個Open VSX惡意延伸套件假冒Solidity工具，利用以太坊智慧合約散布木馬 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5NMlItR1FRNmFUTzFPalhheWdpTWh1MFRCUUhVVDFBb014NWRTTVF2OWd4amRkbmtwMGM3SWNISGR5TEZpek82SmIzU3RPdw?oc=5>) 

---

📌 **Cloudflare 因被要求封鎖盜版網站，在比利時停止 1.1.1.1 服務**

Xakep 報導，Cloudflare 在被要求封鎖盜版網站後，停止在比利時的 1.1.1.1 營運。

**參考來源:** [Cloudflare прекращает работу 1.1.1.1 в Бельгии из-за требования блокировать пиратские сайты](<https://xakep.ru/2026/12/16/cloudflare-belgium>) 

---

📌 **Oracle 釋出 12 月例行更新，修補超過 280 個安全性漏洞**

iThome 報導，Oracle 的 12 月例行更新修補超過 280 個安全性漏洞。

**參考來源:** [Oracle發布12月例行更新，修補逾280個資安漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA4a1dXODMtLXlNRHNGM2M5R3R4NE9tbnJIRGpvTXlUeFc0cjRrWWpYU2JsY3Y4MGRCaHN1ek1wcENpbTFQdHBFR3ExdVJMUQ?oc=5>) 

---

📌 **NIST 更新隱私架構 讓隱私管理更簡便**

Dark Reading 報導，NIST 已更新其隱私架構，協助組織更有效管理隱私風險。

**參考來源:** [Privacy Is Hard. NIST Updates Framework to Make It Easier](<https://www.darkreading.com/data-privacy/privacy-hard-nist-update-framework-help>) 

---

📌 **JVN 更新 Apache Tomcat 漏洞**

JVN 報告關於 Apache Tomcat 漏洞的更新，日期為 2026 年 12 月 15 日。

**參考來源:** [JVN: Apache Tomcatの脆弱性に関するアップデート（2026年12月15日）](<https://jvn.jp/vu/JVNVU92029921>) 

---

📌 **JVN 報告 CISA ICS 與 ICS 醫療通報**

JVN 報告 CISA ICS 通報與 ICS 醫療通報，日期為 2026 年 12 月 15 日。

**參考來源:** [JVN: CISA ICS Advisory / ICS Medical Advisory（2026年12月15日）](<https://jvn.jp/vu/JVNVU92950774>) 

---

📌 **GOVCERT.LU 經由 iThome 報告**

GOVCERT.LU 已透過 iThome 提供近期網路安全發展的相關資訊。

**參考來源:** [GOVCERT.LU - iThome](<https://news.google.com/rss/articles/CBMiUkFVX3lxTE9pNm1MQmFRenNyYWNTRWZQYXRIbDN3ZmpLdmVwekJIYTZtOEE5Rkk0Wm9FV1ZtODVYVlpsaWxzMzVmZUZqeWZNYUlpaktMcHh0T0E?oc=5>) 

---

📌 **HiRDB 多個漏洞**

HiRDB 資料庫管理系統中已識別出數個漏洞。

**參考來源:** [Multiple Vulnerabilities in HiRDB](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047495.html>) 

---

📌 **HiRDB 多個漏洞**

有其他漏洞被報告影響 HiRDB 資料庫管理系統。

**參考來源:** [Multiple Vulnerabilities in HiRDB](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047496.html>) 

---

📌 **iThome 安全警報**

iThome 發布一則安全警報標題。除標題外，未提供文章詳情。

**參考來源:** [資安快訊 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTFBrOWI2bWdScGkzdkN3U2FPVzdWUFhVdzZHNjd4all4dmxyOHpoNC1pNGJ0a0twTTBRWThmWEZBWjBLN01WXzI1Um9UT1ZSeVpmVUUyQ0dfajZXLTRBbGhEZ0dTNDRZbTlCTEgxbS1mMVlIRUpUNlE?oc=5>) 

---

📌 **無所不能的木馬與駭客玩家後門：Solar 4RAYS 調查中的五款異常惡意軟體樣本**

Xakep 報導 Solar 4RAYS 調查中的五款異常惡意軟體樣本，包括一款功能齊全的木馬，以及一款歸咎於遊戲駭客的後門。

**參考來源:** [Троян, который умеет все, и бэкдор от хакеров-геймеров. Пять необычных вредоносов из расследований Solar 4RAYS](<https://xakep.ru/2026/12/16/4rays>) 

---

📌 **Anthropic 提報導致逮捕涉及針對聖安東尼奧猶太會堂的 Claude 威脅 - MLQ.ai**

MLQ.ai 報導，Anthropi 提報導致逮捕一名涉及針對聖安東尼奧猶太會堂的 Claude 相關威脅者。

**參考來源:** [Anthropic tip leads to arrest over Claude threat to San Antonio synagogue - MLQ.ai](<https://news.google.com/rss/articles/CBMimgFBVV95cUxQLUtoNTF0R1RicGgwdkdkWWxYNm9GVWVDaTlHTTQzc2ZFX0hFMVptTnV6X0F1N3VlX0ZrZVNheVItVEVUQms2OWplcVh2bzFNZkJkUG95VVE4Y2xqVVNWUjVLa3BBdW56aDFvTDBsWGxEUm5EYWZKUUhFSGs1aFZUSk0wNkZJWTRZZ1lxd0dubENzNVRDYjd5Nk1B?oc=5>) 

---

📌 **iThome 安全指南**

iThome 報導安全指南，但標題未提供進一步細節。

**參考來源:** [資安指引 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTFBUelN2NVlZQl92bmJiVURkUGp3NTRQcVRkdEp0S0JaUHBsakNfak15OF9HWnFHNkJEODVKRWxiZERlOER4ZVQzaGtHUnFWTWRqQzZMWVFqMUxZcHZpQUJIZUVEU0tqeW5HcTdyY0UtS25kSk9SOGc?oc=5>) 

---

📌 **AI 攻擊工具對技術債務發出追繳通知**

Krebs on Security 報導，AI 攻擊工具正增加組織的技術債務壓力。

**參考來源:** [AI Attack Tools are Making Margin Calls on Tech Debt](<https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt>) 

---

📌 **臺灣期貨交易所修訂期貨商安全檢查機制，強化三項安全防護要求**

iThome 報導，臺灣期貨交易所已修訂期貨商安全檢查機制，並強化三項安全防護要求。

**參考來源:** [臺灣期交所修訂期貨商資安檢查機制，強化三項資安防護要求 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1GMVZxSkFubDgxZlA4NkpSWFdJcTJpZDVRX1ZOaFlPRFN0ank0S2hscWxHbnZqT0JtZ0s3Ynl6SUFxRmtaSkpLV3JmdmxHZw?oc=5>) 

---

📌 **JVN：多個版本 SmartOS 作業系統命令注入漏洞**

JVN 指出 SmartOS 多個版本受到作業系統命令注入漏洞影響。完整的公告細節未包含在僅為標題的來源中。

**參考來源:** [JVN: SmartOSの複数のバージョンにおけるOSコマンドインジェクションの脆弱性](<https://jvn.jp/vu/JVNVU91150771>) 

---

📌 **JVN：影響 SmartOS 中 ADTRAN 與 SmartRouter 的多個漏洞**

JVN 指出影響 SmartOS 中 ADTRAN 與 SmartRouter 的多個漏洞。完整的公告細節未包含在僅為標題的來源中。

**參考來源:** [JVN: SmartOSにおけるADTRANおよびSmartRGルーターに影響を与える複数の脆弱性](<https://jvn.jp/vu/JVNVU91554235>) 

---

📌 **JVN：MediaTek WiFi AP 驅動程式堆積式緩衝區溢位漏洞**

JVN 指出 MediaTek WiFi AP 驅動程式存在堆積式緩衝區溢位漏洞。完整的公告細節未包含在僅為標題的來源中。

**參考來源:** [JVN: MediaTek WiFi APドライバにおけるヒープベースのバッファオーバーフローの脆弱性](<https://jvn.jp/vu/JVNVU90965513>) 

---

📌 **Operation Winter SHIELD - iThome**

iThome 報導關於 Operation Winter SHIELD 的相關資訊。

**參考來源:** [Operation Winter SHIELD - iThome](<https://news.google.com/rss/articles/CBMiZEFVX3lxTE1Hcl9CdkRIOEJmeDVvRGtidG9aUHFIMWlGWDBUMFVjSWtoQUpTcFRwd2RQalhFUzFXOXJKNHdXejBYUDc4X0pLSE1SdHN4Y0FBY1puSHRPTGYzdk1MYnR5ODBhYkE?oc=5>) 

---

📌 **Pre-signature upload link - iThome**

iThome 報導關於預簽名上傳連結（pre-signature upload links）的相關資訊。

**參考來源:** [預簽章上傳連結 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxOajMwQTVOdl8zTlVTYVk3SU55SjBYckZ1aHhFVWVrSEU2ZXItYTRuSkI1bzllVmx3TDdGbEpBTFRxUUNFQkp3WC1ycGRyek9INC1SSkVaSWItTVpGNDJtN3Y3RzB3Vk1GMHhKdG42aUxxSHRCMjdUMldzX0Rwb3g3ZU5YU3JPSHNjbGFOSE13QnZIc1JiTXJkd093?oc=5>) 

---

📌 **北美提議強化電力產業供應鏈安全規則，要求設備部署後須進行持續性風險評估 - iThome**

iThome 報導北美正考慮針對電力產業供應鏈制定更嚴格的網路安全法規，要求在設備部署後仍須進行持續性的風險評估。

**參考來源:** [北美擬強化電力產業供應鏈資安規範，設備部署後仍須定期評估風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5LTHMtS1NCeW9kbXR0bHRuRjkwMVZodnhEaUduWHl5MTd1bnJsUUxzNm4yWEQzNl9xZmJVbUo1R1RvOFJybkZ1Z0lSM29UQQ?oc=5>) 

---

📌 **JP1/File Transmission Server/FTP 元件漏洞**

JP1/File Transmission Server/FTP 元件回報有漏洞。標題未詳細說明此缺陷的具體性質與影響。

**參考來源:** [Vulnerability in JP1/File Transmission Server/FTP](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047500.html>) 

---

📌 **JP1/File Transmission Server/FTP 元件漏洞**

JP1/File Transmission Server/FTP 元件回報有漏洞。標題未詳細說明此缺陷的具體性質與影響。

**參考來源:** [Vulnerability in JP1/File Transmission Server/FTP](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047501.html>) 

---

📌 **JP1/Integrated Management 3 - Manager、JP1/Integrated Management 2 - Manager 及 JP1/Integrated Management 多項漏洞**

JP1/Integrated Management 3 - Manager、JP1/Integrated Management 2 - Manager 及 JP1/Integrated Management 受到多項漏洞影響。初始報告未揭露這些缺陷的技術細節。

**參考來源:** [Multiple Vulnerabilities in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047502.html>) 

---

📌 **HiRDB 作業系統指令注入漏洞**

JVN 報告 HiRDB 存在作業系統指令注入漏洞。僅為 RSS 標題；無法獲得其他技術細節。

**參考來源:** [OS Command Injection Vulnerability in HiRDB](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047494.html>) 

---

📌 **歐盟正考慮為 AI 代理人建立通用認證機制，以準備政府數位服務 - iThome**

iThome 報導，歐盟正在研究為 AI 代理人建立通用身份認證機制，用於政府數位服務。僅為 RSS 標題；無法獲得其他細節。

**參考來源:** [歐盟研議AI代理人共通身分驗證機制，為政府數位服務做好迎接AI代理人的準備 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBXU0taSUxiOW5XeDBhaHNmaE5fNV9BRjBHUXlwbmNZRGs2ZEZFSE9EN2VHLVhpOEVaaHFrdzZTaEN4RDVtcTcyeTlGNVVPdw?oc=5>) 

---

📌 **ISC2 調查發現 AI 可加速安全事件處理，但增加人工驗證負擔 - iThome**

iThome 報導關於 ISC2 調查發現，AI 能加速安全事件處理，但同時增加人工驗證負擔。僅為 RSS 標題；無法獲得其他細節。

**參考來源:** [ISC2調查揭AI雖能加速資安事件處理，卻也增加人工驗證負擔 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4yVmhxUVY4ZHI3Q19SczVLS05oRXBtb1VSRDlOaVZ1VHZYdGhWTDdLZHpGYWFsR280U3pzM0N5WEZuLUJvUlE4QXNKcnBqdw?oc=5>) 

---

📌 **JP1/IT Desktop Management 2 漏洞**

據 JVN 資料庫頭條報導，Hitachi JP1/IT Desktop Management 2 受到漏洞影響。

**參考來源:** [Vulnerability in JP1/IT Desktop Management 2](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047512.html>) 

---

📌 **JP1/Automatic Job Management System 3 - View 漏洞**

據 JVN 資料庫頭條報導，Hitachi JP1/Automatic Job Management System 3 View 受到漏洞影響。

**參考來源:** [Vulnerability in JP1/Automatic Job Management System 3 - View](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047513.html>) 

---

📌 **JP1 產品漏洞**

據 JVN 資料庫頭條報導，Hitachi JP1 產品受到漏洞影響。

**參考來源:** [Vulnerability in JP1 Products](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047514.html>) 

---

📌 **HiRDB 多個漏洞**

JVN/JVN iPedia 報告 HiRDB 存在多個漏洞。僅限標題的來源未包含完整警示細節。

**參考來源:** [Multiple Vulnerabilities in HiRDB](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-047493.html>) 

---

📌 **安全防護缺口 - iThome**

iThome 報導安全防護缺口。僅限標題的來源未包含完整文章細節。

**參考來源:** [資安防護落差 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNNWNsV2hIUEhDU2V6ZnpDQ3BKdzdPakc4eURXY3FPNGJ1RHBjTjEta1dldmk2UFV2bW5SaGFlQ2NLOGtBQTFZYkp5dnB3bzlpajFrV2FmVmRmNTJxOXZTSmxUZ0tOWHFlYWkzRVRYYWJUbmlSam5McjFvTl9PUk1Eb3I5Z1dkM0J3ZTFuQmFR?oc=5>) 

<!-- ciso-revision:ciso-20261216-1-1797445531707 -->
