---
title: "CISO 每日摘要：駭客在 300 個以上付款頁面（包括稅務與社安門戶）植入卡竊取載入程式 (20261225)"
description: "摘要 2026 年 12 月 24 日報導的三起網路安全事件：透過 WebRTC 為基礎的注入，將卡竊取載入程式部署在 300 個以上付款頁面；一個與中國相關的駭客行動劫持 The Intercept 的 Signal 熱線並部署涉及 83 個國家的全球 ADB 僵尸網路；以及 PaperCut 警告正有 AI 生成的零日漏洞利用攻擊針對面向網際網路的 NG/MF 伺服器。"
pubDate: 2026-12-25
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 駭客在 300 個以上付款頁面（包括稅務與社安門戶）植入卡竊取載入程式

駭客在八個國家的 300 個以上付款頁面上部署卡竊取載入程式，目標包括停車罰款、公用事業費用、郡財產稅、社安、監獄電話積分、售票以及家具商店平台等門戶。這次行動代號 PartyLine，擴展自先前稱為 PaperCut 的活動，PaperCut 原先透過共用付款處理器，最初約攻陷 80 個美國報紙結帳頁面。這些載入程式設計為透過 WebRTC 在 UDP 埠 40000 上取得竊取程式，使被盜卡資料得以外洩而不呈現為正常網路請求。部分變種將惡意程式偽裝為 jQuery、Vue、Bootstrap 等合法程式庫，或注入無障礙小工具。已識別多個威脅群組，包括 KghRtc、ChatSDK 與 QuickFetch，其中 ChatSDK 作為 PaperCut、RenCommerce 與 PartyLine 攻擊背後的載入程式。Guardio 報告，PartyLine 載入程式在 2026 年 11 月 10 日至 12 月 18 日期間收到超過 169 萬次請求。當出現如 #cvv 的卡欄位時，載入程式啟動，隨後聯絡伺服器以外洩收集的資料。防護人員被建議搜尋注入程式、監控 WebRTC 連線、檢討託管的腳本、釘選並驗證相依項目、避免寬鬆的 CSP 權限，以及限制動態程式碼執行。

### 📌對 CISO 的影響

- **WebRTC 為基礎的卡竊取風險 —** 將任何開啟 WebRTC 連線的付款頁面視為事件；限制動態程式碼執行並監控未經授權的腳本注入。
- **Signal 熱線遭入侵 —** 審查並輪換遭入侵的指標基礎架構；驗證時區與辦公時間模式以歸屬來源並擾亂協調行動。
- **AI 輔助的零日漏洞利用 —** 在修補應用前，封鎖 NG/MF 伺服器的公共網際網路存取；監控入侵指標，例如非預期的管理員帳戶、被修改的伺服器日誌，以及連向不熟悉位址的外連連線。

**參考來源:** [Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals](<https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html>)

---

## 本週活躍威脅

📌 **ThreatsDay：Signal 熱線被劫持、惡意 AI 模型存儲庫、涉及 83 個國家的僵尸網路及其他 17 則報導**

一個懷疑與中國相關的駭客行動於 2026 年 6 月劫持 The Intercept 的機密 Signal 熱線，利用 Signal 應用程式處理使用者名稱的方式，將熱線使用者名稱與攻擊者控制的帳戶關聯。攻擊者與線人溝通數週，證實於正常中國辦公時間運作，並利用遭入侵的熱線安排存放點並存放帶有 GPS 追蹤的硬碟。MOTT.ADB 僵尸網路包含 83 個國家的 2,720 個獨特 IP 位址，利用 Android 裝置與電視盒上曝露的 ADB 服務來協助進行 DDoS 攻擊。pyxcp 套件的惡意 PyPI 版本散播啟動程式與下載程式，而懷疑詐騙集團領袖 Su Yuanmiao 從日本被引渡至美國。Intel 公開揭露 Etherscape 虛擬機逃逸方法，允許非特權雲端租戶透過乙太網路網路卡驅動程式接管主機核心（CVE-2024-23497，CVSS 9.3）。Yodeck 的數位標識雲端遭到駭入，以向播放器推送惡意軟體，且美國聯邦貿易委員會因兒童隱私違規行為起訴 Roblox。Govee Home Android 應用程式存在嚴重安全漏洞，可能導致未經驗證的遠端帳戶接管。Anaconda 透過遭竊取的開發者金鑰披露構建基礎架構入侵事件。PromptLayer 在客戶 API 金鑰遭竊取後永久關閉。Coinbase 通知客戶透過第三方驗證提供商洩漏 KYC 資料。InstallFix 偽安裝程式利用 Claude Code、Qwen Code 與 Hermes Agent 誘餌部署資訊竊取程式。Oktos 代理 C2 框架在現實世界入侵中被觀察到。Chaos 勒索軟體基礎架構被德國與烏克蘭當局查緝。LastPass 警告一個針對主密碼與 MFA 代碼的網路釣魚活動。惡意 Python 套件 asyn-scan 透過遠端 pickle 載入程式投放 Atila 後門。Hugging Face 模型透過提示詞注入投放 RAT 與 Monero 礦工。Ohey 公開揭露 FrameFinger ClickFix 工具組，使用遠端驗證頁面與手指命令。

**參考來源:** [ThreatsDay: Signal Tip Line Hijack, Malicious AI Model Repo, 83-Country Botnet and 17 More Stories](<https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html>) 

---

📌 **PaperCut 警告針對面向網際網路 NG/MF 伺服器的 AI 生成攻擊**

PaperCut 警告，威脅行為者正在透過 AI 生成的多步驟攻擊，積極利用面向網際網路的 NG/MF 列印管理伺服器上的多個零日漏洞。該公司收到安全情報團隊與 Anthropic 安全研究實驗室的機密簡報，並得知面向網際網路伺服器遭到針對性攻擊。PaperCut 表示，已為 Anthropic 與外部專家發現的複雜利用鏈開發了修復方案，安全更新預計於 2026 年 12 月 28 日 UTC 晚上 11 點針對 NG/MF 26.0.8 與 25.0.15 發布。使用版本 26.0.7 與 25.0.14 的客戶也必須升級。在修復套用之前，客戶應封鎖受影響伺服器（包括反向代理）的公共網際網路存取，檢查入侵跡象，並準備升級。入侵指標包括未知管理員、管理員權限的意外變更、可疑掃描動作、遺失或被編輯的 server.log 檔案、無法解釋的服務重新啟動，以及連向不熟悉位址的外連連線。業界發現，自動化機器人在 24 至 48 小時內即可反向工程並將修復方案武器化。PaperCut 指出，無法在技術上將修復方案回溯至版本 24 或更舊版本，建議這些版本的用戶盡快升級至 26。PaperCut Hive、Pocket、Mobility Print 與 Print Deploy 等其他產品不受影響。

**參考來源:** [PaperCut Warns of AI-Generated Attacks Targeting Internet-Facing NG/MF Servers](<https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html>) 

---

📌 **Lazarus 部署重寫版 BLINDINGCAN 並配備可解密 Chrome 與 Edge 密碼的工具**

研究人員發現新一代 BLINDINGCAN（又稱 AIRDRY 或 ZetaNile）後門，由與北韓有關的 Lazarus Group 在 2026 年 11 月入侵日本某台機器時使用。此重寫版保留先前版本的指令集與回應格式，但代碼完全重構，採用 X25519 密鑰協商、ChaCha20 加密、LZMA 壓縮及 libcurl 進行傳輸。惡意軟體與 2020 年以來的「夢想職業」行動有關，透過偽裝成工作機會的網路釣魚文件投遞，功能為全功能遠端存取木馬，可進行系統偵察、檔案管理、記錄按鍵與竊取憑證。惡意軟體以服務形式在「svchost.exe」處理常式內啟動惡意代碼以建立持續性，並利用預置程式透過 HTTPS POST 要求維持 C2 連線並載入核心後門。

**參考來源:** [Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords](<https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html>) 

---

📌 **駭客利用 AI 串連多個漏洞攻擊 PaperCut 列印管理系統**

報導指出，駭客利用人工智慧利用 PaperCut 列印管理系統中的多個漏洞。製造商建議使用者立即封鎖這些系統的外部存取以降低風險。

**參考來源:** [駭客利用AI串連多個漏洞攻擊PaperCut列印管理系統，原廠籲立即封鎖外部存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5nVGYxck5ZWklmUGRGWUhLTG5GODF0WWZkSEM2enY1b05xTGR6b0x6aTRqOU5DSE5tbmpTUzNGVlVxNTBPN2Q5RXg4akpCUQ?oc=5>) 

---

📌 **洩漏的 Adoptium 金鑰用於以變更下載 URL 簽署 Temurin 17 市集清單**

Eclipse Adoptium 機器人帳戶被用來短暫將 Eclipse Temurin 17 Linux 版本的市集下載連結指向外部網路主機。這個變更的清單出現約四分鐘，包含可針對該項目市集簽署金鑰驗證的新簽名，原因是公有 GitHub 日誌中洩漏了 CI 金鑰。雖然清單的下載 URL 被改為外部 HTTP 位址，官方檔案名稱與 SHA-256 雜湊值未變，因此執行雜湊驗證的用戶端會拒絕該檔案。尚未確認市集是否實際將變更後的清單提供給使用者，研究人員也未發現實際 Temurin 發行檔案有任何變更。Eclipse Adoptium 已輪換所有受影響金鑰，並下載其下載 API 以驗證建置系統與發行版本。

**參考來源:** [Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL](<https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html>) 

---

📌 **Apple 修復已被用於攻擊的 0-day 漏洞**

Apple 已修復一個已被用於攻擊的 0-day 漏洞。公告證實該漏洞正被積極利用，且修復程式已關閉了受利用的途徑。來源中未發布關於該漏洞或攻擊向量的進一步技術細節。

**參考來源:** [Apple патчит 0-day-уязвимость, уже применявшуюся в атаках](<https://xakep.ru/2026/12/25/cve-2026-145459>) 

---

📌 **iOS 憑證缺陷可能讓附近的攻擊者無需點擊即可強制 iPhone 開啟 AirDrop PDF**

iOS 中的一個憑證缺陷允許附近的攻擊者透過 AirDrop 偽裝成 iPhone 使用者，並推送一個無需使用者互動即可開啟的檔案，即使是在設定為僅接收聯絡人檔案的裝置上也是如此。此缺陷編號為 CVE-2026-114015，已在 iOS 27.3.1 及舊裝置的相關更新中修復。該漏洞源於 Apple BoringSSL 中一個特定版本的錯誤，導致憑證解析失敗時被靜默捨棄，進而允許偽造的身分通過驗證。Apple 的修復方法是將解析失敗設為致命錯誤。雖然此更新關閉了透過憑證缺陷進行冒充的途徑，但並未關閉所有基於 AirDrop 的入侵路徑，包括那些依賴已遭竊取的裝置私鑰的路徑。研究公司在執行 iOS 27.3 和 27.2.1 的 iPhone 上演示了此攻擊，並確認「鎖定模式」（Lockdown Mode）能阻擋自動接受。建議的緩解措施是安裝更新，並在未修補的裝置上將 AirDrop 切換為「關閉接收」。目前尚未出現使用此技術進行攻擊的公開報告，且尚未發布完整攻擊鏈的獨立重現結果。

**參考來源:** [iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap](<https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html>) 

---

📌 **研究人員發現 3 個 wolfSSL 用戶端憑證繞過漏洞，皆已修復且無 CVE 可供追蹤**

一名安全研究人員在 nginx 伺服器中發現了三個繞過 wolfSSL 用戶端憑證驗證 (mTLS) 的漏洞。其中兩個已在 wolfSSL 5.9.4（9 月 25 日）中修復，另一個在 5.9.6 中修復。這些缺陷允許本應無法通過憑證驗證的用戶端成功通過。報告指出，這三種行為均未分配專門的 CVE，且供應商的安全政策不對公開修復進行追溯性的 CVE 發布。受影響的服務應更新至 wolfSSL 5.9.6 或包含所有三個修復版本的版本。必須重新建置靜態連結 wolfSSL 的應用程式和容器映像檔，並重啟服務以退出舊的工作程序。標準的 5.9.4 版本仍帶有一個信任缺陷。使用 wolfSSL 進行用戶端憑證檢查的服務應根據部署記錄確認程式庫版本與建置版本。

**參考來源:** [Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track](<https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html>) 

---

📌 **Google 發現 Linux 後門隱藏在 Ubuntu 與 Debian 附帶的 Anacron 套件中**

Google 安全研究員 Charlie Schaezlein 披露 Debian 的 anacron 套件存在後門，影響版本 2.3-46 到 2.3-53，包含 Ubuntu 26.10 中的 2.3-50ubuntu1，編號 CVE-2026-159651，CVSS 評分 7.0。惡意程式碼於 2025 年 12 月 16 日的提交中被加入，偽裝成 readtab.c 中雜湊檢查的錯誤修復。這使得能夠建立符合硬編碼 SHA-256 雜湊之特定 /tmp 內容的攻擊者，可以 root 權限執行 4 KB 有效載荷，疑似為任意程式碼執行的傳送程式。Debian 已在版本 2.3-53.1 中恢復程式碼，而確切有效載荷功能仍不清楚。

**參考來源:** [Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian](<https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html>) 

---

📌 **台灣 NISC 發布企業產品安全漏洞管理電子書，包含八個模擬案例並揭露三個管理缺口**

台灣國家資通安全研究院 (NISC) 在訪查 30 家國內公司後，發布關於企業產品安全漏洞管理的電子書，發現 73% 沒有文件化的漏洞處理程序，58% 沒有正式的披露流程，38% 沒有定義事件回應團隊責任。指南涵蓋 PSIRT 建置、SBOM 管理、供應鏈協作、歐盟網路韌性法案回報，以及八個模擬案例，協助企業改善漏洞管理。

**參考來源:** [資安院發布企業產品資安漏洞管理實務電子書，收錄8大模擬案例，揭企業漏洞管理三大缺口 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5xX0ZlVkN0TW81aFFzd2NBMTJrajFuZXZEdlNacE1CS1pwVGhWRGU5N0ZaSzRqT24zY0l0cXRuNEstQWVkWXNHMDBZR3RTdw?oc=5>) 

---

📌 **駭客入侵 W3C，組織重設所有密碼**

駭客入侵 W3C，該組織正回應此次入侵重設所有使用者密碼。

**參考來源:** [Хакеры взломали W3C. Организация сбрасывает все пароли](<https://xakep.ru/2026/12/24/w3c-leak>) 

---

📌 **Microsoft 警告 Windows SMB 存在未修補漏洞**

Microsoft 警告 Windows SMB 存在未修補漏洞。

**參考來源:** [В Microsoft предупредили о неисправленной уязвимости в Windows SMB](<https://xakep.ru/2026/12/25/cve-2026-126983>) 

---

📌 **Arctic Wolf 計畫收購 RAD Security，擴展 AI 安全控管**

Arctic Wolf 計畫收購 AI 安全新創 RAD Security，並將其 AgentKeeper 技術整合至 Aurora 平台，用於管理 AI 工具與代理，包括 MCP 伺服器，並為 Claude Code、Codex 與 Cursor 等工具提供執行階段保護。該交易預計於 2027 年 1 月完成，須經監管機構核准，未披露財務條款。

**參考來源:** [Arctic Wolf將併購RAD Security，擴大AI安全布局，強化企業AI工具與代理的使用管控能力 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE14VlNtMl9tNzlNNGc3M3JKNk1tMkFUZ3hXVk1qWHg0NDdLcFcwY252c294Nmd1eGxJU2dpaHc4NGhoRlV0YU1BS1c1WkRMdw?oc=5>) 

---

📌 **美國公布 2026 年網路策略，利用超級智能與私營業界強化網路作戰**

美國已公布 2026 年網路策略，依賴超級智能與私營部門合作來強化網路作戰。

**參考來源:** [美國公布2026年網路戰略，將借助超級智慧以及民間企業強化網路作戰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBReDlGT1RYcHZ0QnNwbXpKYnQyQlI5c1ZSV1hpQm9TS3RYR1U0RUtHSlNoYjB5SG50emtDNmNjU2ZsR2kwNDdzQzRWUGVxdw?oc=5>) 

---

📌 **Google 發布 AI 代理行為多層監督架構，將攻擊成功率降至原先四分之一 - iThome**

Google 宣布針對 AI 代理行為建立多層監督架構，將攻擊成功率降至先前水平的四分之一。該僅供新聞標題的報導將架構描述為改善 AI 代理安全監督，但未披露具體攻擊向量、受影響產品或確認的漏洞利用事件。

**參考來源:** [Google公布AI代理人行為的多層次監督架構，攻擊成功率降至原本的四分之一 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5fWjAzTzFMWHZOV25IeXBBSmpSY0tVRE15dENIODVRMXBuTllraDVxYlpPa05PME5PVlJUVHpNRDlNd09FMEZUYmxqZWYtZw?oc=5>) 

---

📌 **德國少年嫌疑人涉嫌利用 AI 建立暗網市場 - Xakep**

德國當局懷疑一名少年利用 AI 建立暗網市場。該僅供新聞標題的報導未確認該市場的運作狀態、用戶基礎、非法活動，或是否發生任何成功入侵或交易。

**參考來源:** [В Германии подростка подозревают в создании даркнет-маркетплейса с помощью ИИ](<https://xakep.ru/2026/12/25/prime-market>) 

---

📌 **Hitachi Replication Manager 多個漏洞**

JVN 報告 Windows 版 Hitachi Replication Manager 存在多個漏洞，包括 CVSS 7.5 高危的 CVE-2026-140449，以及 CVSS 9.1 至 9.8 危急的 CVE-2026-140450 至 CVE-2026-140457。受影響版本涵蓋發行版本 07-31 至 08-88，以及 9.0.0 至 9.0.2。所有列出的缺陷均具有網路攻擊向量、低複雜度、不需要權限，也不需要使用者互動，影響範圍從機密性高度損失到機密性、完整性與可用性的完全影響。Hitachi 建議 hitachi-sec-2026-1151 包含官方對策。

**參考來源:** [Multiple Vulnerabilities in Hitachi Replication Manager](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049706.html>) 

---

📌 **Anthropic 運用 AI 掃描開源軟體達兩個月，協助修補超過 4,300 個高危及極危漏洞**

iThome 報導，Anthropic 在兩個月內運用 AI 掃描開源軟體，協助修補超過 4,300 個高危及極危漏洞。

**參考來源:** [Anthropic以AI掃描開源軟體兩個月，協助修補逾4,300個高風險與重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA2d3JrLVlpc1FEUjJzZmhwa3l2ZTJhcUs5QmtVNkVIcm5MMTc2bkpsdGVyUjlaUHRQNzh6aVBCVC00RjEzN1pFeDhzdXlYdw?oc=5>) 

---

📌 **JP1/IT Desktop Management 2 - 智慧裝置管理員存在多個漏洞**

JVN 指出 Hitachi JP1/IT Desktop Management 2 - 智慧裝置管理員存在多個漏洞，包含 CVE-2026-56818、CVE-2026-59902、CVE-2026-59903、CVE-2026-73507、CVE-2026-73508、CVE-2026-75595 和 CVE-2026-75596，CVSS 分數介於中度至嚴重 9.1；受影響版本包括 Windows 11-10-06 至 11-10-08 以及 12-00-03 至 12-00-11。

**參考來源:** [Multiple Vulnerabilities in JP1/IT Desktop Management 2 - Smart Device Manager](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049705.html>) 

---

📌 **網路安全無趣論：為什麼基礎仍承擔主要工作**

Dark Reading 報導，當乏味而必要的例行流程成為人們最容易執行的事情時，安全文化發揮最佳效果，強調基礎網路安全實踐勝過新奇事物。

**參考來源:** [The Case for Boring Cybersecurity: Why the Basics Still Do the Heavy Lifting](<https://www.darkreading.com/cybersecurity-operations/boring-cybersecurity-basics-still-do-heavy-lifting>) 

---

📌 **Cosminexus 多項漏洞**

Cosminexus 發現多項漏洞，影響 Linux、Windows、AIX 與 HP-UX 平台的開發套件、應用伺服器及相關元件。CVSS 評分介於中度至高度嚴重性，並指定 CVE-2026-114939 與 CVE-2026-114940。受影響產品包括日本電氣 Cosminexus Java 開發套件、uCosminexus 應用執行環境、uCosminexus 應用伺服器及主要伺服器基礎，涵蓋多個版本。漏洞可能允許遠端網路攻擊，且無需使用者互動。請參閱廠商資訊以獲取官方因應措施。

**參考來源:** [Multiple Vulnerabilities in Cosminexus](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049702.html>) 

---

📌 **Linux 版 Hitachi 磁碟區複寫驅動程式多項漏洞**

Linux 版 Hitachi 磁碟區複寫驅動程式發現多項漏洞，CVSS 評分最高達 7.3（高）。CVE-2026-86570、CVE-2026-86571 與 CVE-2026-86572 涉及本機攻擊向量。所需權限從低至低，攻擊複雜度從低至高。該驅動程式用於 Linux 系統上的磁碟區複寫。請參閱廠商資訊以獲取官方因應措施。

**參考來源:** [Multiple Vulnerabilities in Hitachi Volume Replication Driver for Linux](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049703.html>) 

---

📌 **Cosminexus HTTP Server 漏洞**

Cosminexus HTTP Server 元件發現漏洞，若 SSL 已停用則不適用。該漏洞影響 Linux、Windows、AIX 與 HP-UX 的多個平台版本，CVSS 評分 5.3（中度）且 CVE-2026-35189。影響包含低可用性。受影響產品涵蓋 Cosminexus HTTP Server 及相關應用伺服器和平台元件，跨越眾多版本範圍。

**參考來源:** [Vulnerability in Cosminexus](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049708.html>) 

---

📌 **從偵察到利用網站漏洞的 Web 滲透測試**

Xakep 報告一個涵蓋從偵察到網站漏洞利用的 Web 滲透測試資源。

**參考來源:** [«Пентест WEB»: от разведки до эксплуатации веб-уязвимостей](<https://xakep.ru/2026/12/25/pentest-web-2>) 

---

📌 **Cosminexus 多重漏洞**

JVN iPedia 報告 Hitachi Cosminexus 產品中存在多重漏洞，CVSS 分數從低至中，且 CVE-2026-83374 為中度 5.9。該通告列出受影響的 Java 開發套件、XML 處理器、應用程式伺服器、應用程式執行階段、用戶端、開發者、主伺服器基礎、服務架構師與服務平台產品的版本，並參照 Hitachi 通告 hitachi-sec-2026-1149 進行因應措施。

**參考來源:** [Multiple Vulnerabilities in Cosminexus](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049707.html>) 

---

📌 **Cosminexus 漏洞**

JVN iPedia 報告 Cosminexus HTTP Server 與 Hitachi Web Server 中的一個中度漏洞，追蹤代號 CVE-2026-79768，CVSS 為 5.3。受影響版本涵蓋 AIX、HP-UX、Linux 與 Windows 系統上的 Cosminexus HTTP Server、Hitachi 應用程式伺服器與 Web Server、uCosminexus 應用程式伺服器與主伺服器基礎、服務架構師、服務平台與 Java 程式設計環境。Hitachi 通告 hitachi-sec-2026-1156 提供因應措施。

**參考來源:** [Vulnerability in Cosminexus](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049704.html>) 

---

📌 **荷蘭法院下令 Meta 立即停止銷售智慧眼鏡**

iThome 報導，荷蘭法院命令 Meta 立即停止銷售其智慧眼鏡。

**參考來源:** [荷蘭法院下令Meta立即停售智慧眼鏡 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5ZNmtWejVrMlk4OXVLdGY1aVFMZkdsVzVCM0tuRjVQUHJtLXZ4Q2R4N2kxSXlsbkZvVUg2NWJlUlJkTzBjZUxwMmcwb0N5QQ?oc=5>) 

---

📌 **安全監督代理**

iThome 報導安全監督代理。

**參考來源:** [Security Oversight Agent - iThome](<https://news.google.com/rss/articles/CBMiZkFVX3lxTE5Bbmh1bTlvWmFjQ3VURGJHOVlKLUJWR0ZVNjRRUnU0anhDYV8yQXhtd0l6aldIajk1MHJxRUJWQVRnVWRCNWZLM0JDZDVvR1o4cDE3Vi1qWUhiZUNrVEY3V2NvZDVJZw?oc=5>) 

---

📌 **OSS 掃描器**

iThome 報導 OSS 掃描器。

**參考來源:** [OSS Scanner - iThome](<https://news.google.com/rss/articles/CBMiVEFVX3lxTE5pZ2hwOTVmMy1QbnhPQ2FXby11bGZETkp2RDE4VWpEazB1dkJfTEdEbWk5dE13cWIzTnB0QlJsWHlpMHJJSjlHSlZjajhsMW9YNEd0TQ?oc=5>) 

---

📌 **Anthropic 的 Claude 指出比特幣擬議量子安全升級的缺口**

BitKE 報告指出，Anthropic 的 Claude 已找出比特幣擬議量子安全升級的缺口。

**參考來源:** [AI | Anthropic’s Claude Flags Gaps in Bitcoin’s Proposed Quantum Security Upgrade - BitKE](<https://news.google.com/rss/articles/CBMiiwFBVV95cUxPN29VY2xnNWt1Ym9RRnNnTi1QOC1sYko0UHNvYTlZV201b3l4N1BkVVlPTGEwOVd1Z0Y5YTkyYVFMU1N4ckFQbGZndmVZYXFiS0Z2dmhhMlNxNTZibHVuRjBpVHJuN1BCZ0dVOTZKcXBMZTY5aUEwWEVpaXlPUHNwQ2pVVVUxdlhHSXlv?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261225-1-1798216068214 -->
