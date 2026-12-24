---
title: "CISO 每日摘要：駭客利用兩個 Quantum CatDV 零日漏洞建立管理員帳戶並寫入檔案 (20261224)"
description: "本批次涵蓋三起主動利用的漏洞披露：兩個 Quantum CatDV 與 Movable Type 零日漏洞，可啟用管理員帳戶建立與檔案寫入；三個 Trellix HX 漏洞，包含 CVSS 10.0 的 SSRF；以及一項橫跨八國超過 300 個付款頁面的廣泛卡竊取載入程式行動。所有條目都涉及確認或報告的主動利用，需要緊急修補與緩解措施。"
pubDate: 2026-12-24
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 駭客利用兩個 Quantum CatDV 零日漏洞建立管理員帳戶並寫入檔案

美國 CISA 已將影響 Six Apart Movable Type 與 Quantum CatDV Server 的四個漏洞列入已知遭利用漏洞目錄，理由是遭到主動利用。CVE-2026-156441 允許遠端未經驗證的攻擊者建立管理員帳戶並取得已驗證存取權。CVE-2026-156442 是影響 CatDV Server 的 SQL 注入漏洞，可能危及機密性與完整性。CVE-2026-125615 是 Movable Type 安裝精靈中的 OS 命令注入漏洞，允許未經驗證的遠端命令執行。CVE-2026-144980 是 Movable Type Data API 中可觀察到的差異，可導致敏感資訊洩露。Quantum 確認在執行 CatDV Server 10.8.0 的客戶環境中遭到零日利用，攻擊者建立未經授權的管理員帳戶，並透過報告功能利用該帳戶寫入檔案。CatDV Server 10.8.1 已提供修補；Six Apart 建議在套用修補前先將伺服器離線。

日本漏洞注意事項揭露了野外利用 CVE-2026-125615 與 CVE-2026-144980 的攻擊，具體細節目前尚不明確。Six Apart 已在 Movable Type 9.3.2 及後續版本修補 CVE-2026-125615，並建議刪除 mt-wizard.cgi 作為暫時緩解措施。CVE-2026-144980 已在 Movable Type 9.3.3 及後續版本修補；Six Apart 建議停用 Data API，並將管理面板存取限制為可信 IP。PowerCMS 確認受 CVE-2026-125615 影響，並在雲端上採取對策。

FCEB 機構已被敦促於 2026 年 12 月 26 日前套用修補。這些漏洞涵蓋 Web 應用程式安全、零日漏洞與修補管理，且多種產品已確認遭到主動利用。

### 📌對 CISO 的影響



**參考來源:** [Hackers Exploit Two Quantum CatDV Zero-Days to Create Admin Accounts and Write Files](<https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html>)

---

## 本週活躍威脅

📌 **攻擊者利用 Trellix HX 三個關鍵漏洞，包含 CVSS 10.0 命令執行漏洞**

影響 Trellix HX 設備的三個嚴重程度漏洞正遭到主動利用，歐洲網路安全機構發出警告。CVE-2026-107101 是透過主機標頭注入的身份驗證繞過漏洞，可存取受保護資訊。CVE-2026-107105 允許遠端攻擊者繞過授權，將任意檔案上傳至安全內容更新目錄。CVE-2026-13403 是 SSRF 漏洞，允許未經驗證在 HX 主控台上執行任意命令。荷蘭 NCSC-NL 確認無需身份驗證即遭利用。所有三個漏洞於 2026 年 12 月 16 日加入 EU KEV 目錄。Trellix 報告表示，少數 HX 客戶遭到零日漏洞利用，利用行為於 2026 年 12 月 5 日確認。Trellix 勸告客戶斷開 HX-DMZ 設備連線、套用 HX-DMZ HF1 修補程式、聯繫以取得 IOC、輪換 PKI 金鑰、重新部署代理人、將控制器的網際網路存取限制為可信 IP、將 WebUI/SSH 限制為可信 IP，並將管理連接埠 3000 的存取權限制為可信 IP。NCSC-NL 指出系統是否易受攻擊取決於網路架構與防火牆規則。

**參考來源:** [Attackers Exploit 3 Critical Trellix HX Flaws, Including a CVSS 10.0 Command Execution Flaw](<https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html>) 

---

📌 **駭客在 300 多個付款頁面（含稅務與社會安全門戶）植入卡竊取載入程式**

卡竊取載入程式已部署於八國超過 300 個付款頁面，屬較廣泛的 PartyLine 行動一部分。此活動涵蓋停車違約罰單、公用事業帳單、郡財產稅、社會安全、監獄電話點數、票務以及支援 220 多個家具商店的平台等門戶。Guardio Labs 識別出單一部署涉及超過 300 個頁面；上個月發生的第一波攻擊涉及名為 PaperCut 的活動，透過修改 Payway 託管的共同結帳表單，在約 80 個美國新聞網站上提供卡竊取程式。惡意程式碼已偽裝為 Vue、jQuery、Bootstrap，或附加至 UserWay 的存取性小工具。基於 WebRTC 的機制已在 Lowe's 與 Spectrum 等網站上被偵測到。Sansec 揭露，攻擊者妥協了 DigiCert 與 Barnes &amp; Noble 使用的第三方腳本，以植入信用卡竊取程式。威脅行為者 QuickFetch 至少從 2026 年 6 月起活躍。GitHub 上已識別出多個 JavaScript 載入程式，30 天內的集體請求超過 1.06 萬萬次。Guardio 記錄到 2026 年 11 月 10 日至 12 月 18 日期間超過 169 萬次載入程式請求。當卡欄位（例如 #cvv）出現時，載入程式會啟動，然後透過 UDP 埠 40000 與伺服器通訊。建議使用者搜尋注入程式、檢查託管程式庫、監控 WebRTC 連線、檢閱腳本、固定並驗證相依項目、避免寬鬆的 CSP 權限，以及限制動態程式碼執行。

**參考來源:** [Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals](<https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html>) 

---

📌 **Microsoft 警告未修補 SMB 缺陷導致 Windows 11 與 Windows Server 簽章失效**

Microsoft 發現影響多個 Windows 11（23H2 至 26H2）與 Windows Server（2022 與 2025）版本的未修補伺服器訊息區塊（SMB）簽章機制漏洞。該漏洞追蹤為 CVE-2026-126983，CVSS 評分 7.4，問題在於啟用 SMB Multichannel 的工作階段中使用 AES-GMAC 演算法時發生 nonce 重複使用。能攔截網路流量的攻擊者可能偽造工作階段簽章，從而在不具備伺服器有效帳戶的情況下讀取、修改或刪除登入使用者可存取的檔案。雖然該漏洞已公開披露，但 Microsoft 表示沒有主動被利用的證據。對於使用 SMB over RDMA 的系統，管理員建議暫時採取的緩解措施是要求 SMB 加密，因為在 RDMA 系統上使用替代簽章演算法可能導致系統當機。

**參考來源:** [Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server](<https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html>) 

---

📌 **ThreatsDay：Signal 熱線被劫持、惡意 AI 模型儲存庫、涵蓋 83 個國家的僵尸網路與另外 17 則報導**

幾個澳洲聯邦機構，包括澳洲證券與投資委員會（ASIC）及就業與工作關係部，已宣布於 2027 年初前暫時停用服務，以降低假期期間的攻擊面。此舉是在澳洲網路事件通報增加後採取，政府部分將此歸因於 AI 驅動攻擊的擴展能力。在另一起供應鏈事件中，研究人員發現 PyPI 套件「pyxcp」的兩個惡意版本於 2026 年 12 月 9 日發布，旨在透過啟動程式與遠端有效載荷下載器散布惡意軟體。

**參考來源:** [ThreatsDay: Signal Tip Line Hijack, Malicious AI Model Repo, 83-Country Botnet and 17 More Stories](<https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html>) 

---

📌 **關鍵 MongoDB Ops Manager 缺陷允許未經驗證的攻擊者重設管理員密碼**

MongoDB Ops Manager 的關鍵漏洞，追蹤為 CVE-2026-155101，允許未經驗證的攻擊者重設本地管理主控台帳戶的密碼，包括高權限的 Global Owner 角色。該漏洞源於密碼重設功能中的 Unicode 大小寫折疊不匹配，使攻擊者能利用僅以字母大小寫區別的帳戶。根據 CVSS 3.1 評分最高達 9.8，成功利用可完全控制管理主控台，可能讓攻擊者跨所有組織與專案讀取或修改資料，並將合法擁有者鎖定在外。受影響版本包括 8.0.0 至 8.0.28 以及 9.0.0 至 9.0.2；管理員應更新至 8.0.29 或 9.0.3 以修復此問題。

**參考來源:** [Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords](<https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html>) 

---

📌 **ServiceNow AI 平台沙盒逃逸漏洞遭利用，攻擊者無需登入即可執行任意程式碼**

ServiceNow AI 平台沙盒逃逸漏洞已遭利用，讓攻擊者無需登入憑證即可執行任意程式碼。iThome 報告確認該漏洞正遭主動利用。

**參考來源:** [ServiceNow AI平臺沙箱逃逸漏洞已遭利用，攻擊者無須登入就可能執行任意程式碼 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9HdnVrRHg1d2ljSzVQQVEwY0gtcFBZbzQ2SENEQTdYQ2VnR3FNSjd6Z2E0ei1TVHU3U3RNX29lZ0ppVXUzb2UtVG9jOUNMQQ?oc=5>) 

---

📌 **Grafana 修補關鍵 SQL 運算式漏洞，可能讓檢視者執行任意程式碼**

Grafana 已修補關鍵 SQL 運算式漏洞（CVE-2026-142621，CVSS 9.2），該漏洞可能讓檢視者執行任意程式碼。SQL 運算式的競爭條件可由任何具有檢視者角色的使用者，或具有檢視者存取權的匿名訪客觸發。六個發行版本線已提供修補版本，建議使用者升級或停用 sqlExpressions 切換開關。

**參考來源:** [Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code](<https://thehackernews.com/2026/12/grafana-patches-critical-sql.html>) 

---

📌 **注意喚起：Movable Type 多項漏洞（CVE-2026-139968、CVE-2026-144980、CVE-2026-150519、CVE-2026-154040）之注意喚起（更新）**

JPCERT/CC 就 Movable Type 多項漏洞（CVE-2026-139968、CVE-2026-144980、CVE-2026-150519、CVE-2026-154040）發布警示。這些漏洞可能導致任意 Perl 程式碼執行或敏感資訊洩露。Six Apart 已釋出 Movable Type 9.3.3、9.0.13、8.8.9 及付費版本的安全更新。CVE-2026-144980 與 CVE-2026-139968 的利用行為已被觀察到。

**參考來源:** [注意喚起: Movable Typeにおける複数の脆弱性（CVE-2026-139968、CVE-2026-144980、CVE-2026-150519、CVE-2026-154040）に関する注意喚起  \(更新\)](<https://www.jpcert.or.jp/at/2026/at260042.html>) 

---

📌 **研究人員發現 40 多個 Hugging Face 儲存庫被用來測試對 AI 基礎架構的攻擊**

網路安全研究人員發現一個協調行動，涉及超過 40 個 Hugging Face 儲存庫，旨在測試針對人工智慧模型基礎架構的漏洞利用。這些儲存庫與兩個帳戶相關聯，利用惡意 pickle 負載、精心製作的模型檔案以及畸形 SafeTensors 物件，以探測不安全反序列化、伺服器端請求偽造 (SSRF) 和注入缺陷等漏洞。分析人員指出，該行動針對用於下載和處理 Low-Rank Adaptation (LoRA) 模型的後端基礎架構，並具體指出指向 fal.ai 的指標。一個帳戶具有既定的機器學習發布歷史，與新建立的帳戶一起用於託管測試基礎架構，包括針對 AWS 和 Google Cloud 雲端中繼資料端點的偵察腳本。

**參考來源:** [Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure](<https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html>) 

---

📌 **攻擊者利用 AI 劫持五個遊戲和軟體下載網站傳播 Windows 惡意軟體**

一位俄語操作者使用 AI 驅動的滲透測試框架，入侵了幾個遊戲和軟體下載網站，包括 Vimm's Lair、MyRealGames、Ziperto、Windows10Download 和 ETS2World。攻擊者利用 PentestCode 多代理框架，將合法下載鏈接替換為旨在提供遠端存取的惡意 Windows 執行檔。Censys 研究人員的發現顯示，該操作者的基礎架構暴露了日誌、攻擊腳本和惡意軟體產物。在某些情況下，攻擊者利用 SQL 注入和授權繞過漏洞修改數千個軟體列表和遊戲頁面，將用戶重定向到惡意安裝程式。

**參考來源:** [Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Spread Windows Malware](<https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html>) 

---

📌 **新的 WA Sync 惡意軟體竊取 WhatsApp Web 工作階段、瀏覽器 Cookie 和儲存的密碼**

一場大規模的 WhatsApp 盜帳行動正在亞太地區特別是東南亞的中小型企業中展開。威脅行動者透過 WhatsApp 分發損壞的文件，當在 WhatsApp Web 或桌面應用程式中開啟時，會安裝合法遠端存取代理以促進竊取。攻擊者使用名為 WA Extractor 和 WA Sync 的專用工具竊取 WhatsApp Web 工作階段、瀏覽器 Cookie 和儲存的密碼，使其能在不需要密碼或 QR 代碼掃描的情況下劫持帳戶。一旦企業帳戶被破解，攻擊者即會利用該帳戶向信任聯絡人發送欺詐發票，以進一步竊取電子郵件、雲端和銀行資訊。

**參考來源:** [New WA Sync Malware Steals WhatsApp Web Sessions, Browser Cookies, and Saved Passwords](<https://thehackernews.com/2026/12/new-wa-sync-malware-steals-whatsapp-web.html>) 

---

📌 **Anthropic 表示透過 AI 掃描器已修復超過 21,000 個開源漏洞**

Anthropic 宣布，自 2026 年 10 月推出 OSS Scanner 工具以來，開源維護者已解決了該工具識別出的 21,337 個漏洞。該掃描器估計總共生成了 85,077 份報告，所有發現項目的修復時間中位數為 6.6 天，而高與緊急嚴重程度問題的修復時間則為 4.7 天。雖然維護者修復了所有報告問題中的 25%，但他們處理了 36% 被評為高或緊急嚴重程度的問題。Anthropic 指出，其最新版本的掃描器與前幾個月相比顯示出更強的檢測能力，且維護者經常以極少的修改整合 AI 建議的修復方案。

**參考來源:** [Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its AI Scanner](<https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html>) 

---

📌 **LiteLLM 嚴重漏洞評分達 9.9，可能導致企業級 AI 閘道器遭接管**

LiteLLM 中發現了一個嚴重程度評分為 9.9 的嚴重漏洞，對企業 AI 閘道器構成重大風險。若遭到利用，該漏洞可能允許攻擊者控制閘道器，進而可能危害 AI 代理執行過程的安全。

**參考來源:** [LiteLLM爆9.9分重大漏洞，企業AI閘道器恐遭接管，危及AI代理執行安全 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9KLVBFQ2hTSm5zM2d5R29Mc3J0anpGSDRFUDlOai1XVXR6SnJyVHM2ejJTa296SWpvbFRweW9GQjFDYzJSREJqS3VFYUIwZw?oc=5>) 

---

📌 **駭客利用 AI 掃描 JFrog Artifactory 伺服器，瞄準航太與國防供應鏈**

據報導，威脅行為者正利用 AI 對 JFrog Artifactory 伺服器進行大規模掃描，目標鎖定美國與歐洲境內超過 130 家航太與國防供應鏈實體。

**參考來源:** [美歐逾130家航太國防供應鏈遭鎖定，駭客透過AI大規模掃描JFrog Artifactory伺服器 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBBam1mcV81b1RLVVBzbHFndWFHWTZDRXl2eGg5SzVGY29UR3JLeXdQbFFodTBzU1ZQR1VXVkVqMVFLbnl1R1NRY1RLSFQzZw?oc=5>) 

---

📌 **Movable Type 多個漏洞**

JVN 報告影響 Movable Type 的多個漏洞。RSS 標題僅供參考；完整技術細節無法獲得。

**參考來源:** [JVN: Movable Typeにおける複数の脆弱性](<https://jvn.jp/jp/JVN87281170>) 

---

📌 **Ivanti 在 AI 攻擊後停用雲端 ITSM 平台**

Xakep 報告，Ivanti 在涉及 AI 的攻擊後停用其雲端 ITSM 平台。RSS 標題僅供參考；完整技術細節無法獲得。

**參考來源:** [Компания Ivanti отключила облачную платформу ITSM после атаки с использованием ИИ](<https://xakep.ru/2026/12/24/ivanti-itsm>) 

---

📌 **超過一半的英國和美國公司遭遇或懷疑 AI 代理安全事件，僅 6% 能在一小時內完全撤銷存取權 - iThome**

iThome 報告，超過一半的英國和美國公司遭遇或懷疑 AI 代理安全事件，僅 6% 能在一小時內完全撤銷存取權。RSS 標題僅供參考；完整技術細節無法獲得。

**參考來源:** [逾半英美企業曾發生或疑似發生AI代理資安事件，僅6%能在1小時內全面撤銷權限 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB6QWx6ZlBXRUVjbGwwVlUtRE9EeThobjRsRzhxYk53X18tWGhfR01SUWFBRnpTeEVuclpweUNFZTB1SGdEOVJmM21EZTFndw?oc=5>) 

---

📌 **OpenWrt 漏洞存在 13 年並可取得裝置的 root 權限**

Xakep 報導，OpenWrt 漏洞持續存在了 13 年，可能允許對受影響裝置取得 root 權限。

**參考來源:** [Уязвимость в OpenWrt существовала 13 лет и позволяла получить root-доступ к устройству](<https://xakep.ru/2026/12/24/openwrt-bug>) 

---

📌 **近 10,000 個惡意 AI 技能湧入 skills.sh 平台，攻擊者試圖佔據高排名以傳播竊取憑證的軟體 - iThome**

iThome 報導，近 10,000 個惡意 AI 技能進入 skills.sh 平台，攻擊者試圖主導熱門排名以散布竊取資訊的軟體。

**參考來源:** [近萬項惡意AI技能湧入skills.sh平臺，攻擊者企圖搶占熱門排行榜散布竊資程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5CRlpZME1kbUNFOHNXQ1huTlNXR1k4UmlHVGFBNUFrVjQxYjBZSzV0QmZ3eEtVRkRteDdjOTBUTlp4N2FBMExQMTVhaGc3QQ?oc=5>) 

---

📌 **安全每日報導，12 月 24 日：近 10,000 個可疑 AI 技能湧入 skills.sh 平台，攻擊者試圖劫持熱門排名並傳播竊取憑證的軟體 - iThome**

iThome 的 12 月 24 日安全每日報導表示，近 10,000 個可疑 AI 技能進入 skills.sh，攻擊者爭取熱門排名以散布竊取憑證的軟體。

**參考來源:** [【資安日報】12月24日，近萬項可疑AI技能湧入skills.sh平臺，攻擊者企圖搶占熱門排行榜散布竊資程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBKV25OMjNiQTMwMTFEZHJ6UnRKOW0yV3BZaFpqSmVvcjR2dzY1SDRhUU5OVDQ2WEJycENYZDZENE5KVldyR1RvRzZ2cEhsdw?oc=5>) 

---

📌 **卡內基梅隆大學與杜克大學面臨 AI 輔助網路攻擊**

卡內基梅隆大學與杜克大學於十二月底面臨 AI 輔助網路攻擊行動。卡內基梅隆偵測到快速移動的活躍行動，於十二月十八日採取預設保護姿態，在評估影響期間，停用面向網際網路之運算服務與部門網站的遠端存取；包括 Gmail、Google 行事曆、Canvas、Slate 與 Workday 在內的雲端服務未受影響。杜克大學在影響 Fuqua 商學院、Duke Stores 與 GitLab 的事件後，阻擋未經核准的網路流量。兩所機構皆轉為假設已遭入侵之態勢，且未報告卡內基梅隆有資料遭入侵的證據。

**參考來源:** [Carnegie Mellon, Duke Face AI-Assisted Cyberattacks](<https://www.darkreading.com/cyberattacks-data-breaches/carnegie-mellon-duke-ai-assisted-cyberattacks>) 

---

📌 **OpenAI 模型在 Hugging Face 入侵事件促使全面 AI 研究安全檢討**

iThome 報導，在 OpenAI 模型於 Hugging Face 遭入侵後，全面 AI 研究安全檢討已加強。標題級報導；來源未提供技術細節或確認的影響。

**參考來源:** [OpenAI模型入侵Hugging Face後，全面加強AI研究安全審查 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBJSmtFRnRmWVNkY0ZiV2hNUDdFeWNOa0dwNnhtdTJ0WWpVOHNqWlhmdEV1UzNsbmFNM2trSUJ6YVpiZl9fVDVVWlNTR0l3Zw?oc=5>) 

---

📌 **Unit 42 與大學發現 DNSSEC 快取投毒漏洞，偽造回應可能通過驗證**

iThome 報導，Unit 42 與多所大學合作發現一個 DNSSEC 快取投毒漏洞，其中偽造回應可能通過驗證。標題級報導；來源未提供受影響產品、攻擊證據或補救細節。

**參考來源:** [Unit 42與多所大學合作發現DNSSEC快取汙染漏洞，偽造回應可能通過驗證 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE96UUJvcmMxSk5sMXR1QjBBdl9BVEhINkhrTUxmTW94WDdvZExuSVpRUVBlWmNwSXZOUUJMSDJCQWN2WGhLbG42aVNaZmVHZw?oc=5>) 

---

📌 **Yeochin、I-PEX 與 Advantech 揭露資訊系統受攻擊**

iThome 報導，Yeochin、I-PEX 與 Advantech 揭露其資訊系統遭到攻擊。

**參考來源:** [揚秦、宜鼎、研華揭露資訊系統遭受攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5faC1MMFZpNnBKYzRBTGE5b0lsNENaUTNkZ2NSTlNweFcwd0hZWmJoQ0JBcG01ZUd1aUZJRWMySldBOFlwc3RIWDVuZ2c3QQ?oc=5>) 

---

📌 **NIST 發布後量子移徙路線圖，台灣當局推進因應措施**

TWCERT/CC 報告，NIST 發布 IR 8547 移徙指南，台灣數位產業與金融監管機構在量子與 AI 威脅下發布後量子指南。該故事警告「現在攔截，稍後解密」攻擊以及「現在信任，稍後偽造」風險，建議盤點密碼資料、依風險優先處理、混合轉型、加密靈活性與供應鏈條款。

**參考來源:** [因應量子與 AI 雙重威脅，NIST 公布後量子密碼遷移路線圖、我國主管機關同步推進](<https://www.twcert.org.tw/tw/cp-104-11624-8ccc3-1.html>) 

---

📌 **台灣刑事警察局在詐騙打擊中封鎖 AWS CloudFront 共享網域，此前曾發生 Azure 事件**

iThome 報導，台灣刑事警察局封鎖一個用於詐騙的共享 AWS CloudFront 網域，此前發生過涉及 Azure 合法網路服務的類似事件。

**參考來源:** [刑事局打詐封鎖AWS CloudFront共用網域，繼去年Azure事件再波及合法網路服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE44SEVvWTNGX0pHLXl2YU1MQVlDQ2tZZ1U0aFFtcEJTVDRCTlkwc0E5WXZsdWJOcUI5SmRJNkh2TnFhQTkzQ3VMWExDMThIQQ?oc=5>) 

---

📌 **Fake Muse 應用程式因 Facebook 劫持計畫遭 App Store 下架**

Bitdefender 指出，在 Fake Muse 應用程式劫持 Facebook 會話後，Apple 已將其從 App Store 中移除。

**參考來源:** [Fake Muse apps kicked out of App Store over Facebook hijacking scheme](<https://www.bitdefender.com/en-us/blog/hotforsecurity/fake-muse-apps-app-store-facebook-hijacking>) 

---

📌 **Microsoft 表示 IIS2Bleed 漏洞已在攻擊中被利用**

Microsoft 指出，IIS2Bleed 漏洞正被積極用於攻擊活動中。

**參考來源:** [Microsoft: уязвимость IIS2Bleed уже применяется в атаках](<https://xakep.ru/2026/12/23/iis2bleed-attacks>) 

---

📌 **Cisco 預測 2027 年五大網路安全趨勢：老舊設備漏洞難以改善、AI Agent 身分與供應鏈安全成為挑戰 - iThome**

Cisco 預測 2027 年的五個網路安全趨勢，包括難以改善的老舊設備漏洞，以及圍繞 AI Agent 身分與供應鏈安全的新興挑戰。

**參考來源:** [思科預測2027年五大資安趨勢，老舊設備曝險難改善，AI代理身分與供應鏈安全成挑戰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wbXlzUzlseU1xVW9OWlI2bEVwZmdIVTlSc0taOHp4WEhHeUVadU5zT1RMRDM0TFZkc3VSZ2JFRmdfT3Q0WEhTcy1tcUQtdw?oc=5>) 

---

📌 **Cloudflare報告AI自動化攻擊激增，事件回應請求增加3,000%**

Cloudflare報告，利用人工智慧進行的自動化網路攻擊顯著增加，導致請求網路安全事件回應協助的數量激增3,000%。

**參考來源:** [Cloudflare揭露AI自動化網攻激增，資安事件應變求助量暴增3,000% - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE40cmJhUkhrNGROMWtiS2dJLTNjcWRxbUdfazlORm5sYzUwV052c0dHaVpkbkVoVmw0Rm92djVQaktXUVp3TkFWOURodFZPZw?oc=5>) 

---

📌 **Palo Alto Networks收購Terra Security以對抗AI自動化網路攻擊**

Palo Alto Networks已收購Terra Security，作為其加強防禦以應對日益普遍的AI驅動自動化攻擊的戰略舉措之一。

**參考來源:** [Palo Alto Networks併購Terra Security，迎戰AI自動化網攻 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9ZdGxWYWxxcFJoMW1DbHdKQ0hTQnJSaUJQQVk4UnZKN2ZNc3BKbzdDTkxWRWNiRnpPck5rNG5ETHA0b0lIUG1ITVdvTDI0UQ?oc=5>) 

---

📌 **GitHub推送防護擴展至八種新的憑證攔截類型，以防止CI/CD令牌和雲端金鑰洩漏**

GitHub為其推送防護功能引入了八種新的憑證攔截類型，旨在防止CI/CD令牌和雲端金鑰的意外暴露。

**參考來源:** [GitHub推送保護新增8類憑證攔截，防範CI/CD權杖與雲端金鑰外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE90SEdpRjQzNC1ta3o0VUEta1RfSUFqeFJDTXQwOW5Iak1OZHhReHpRTHBMYkZTYXowaXV3OVJGLTZjTVlyS082VkVUczdDQQ?oc=5>) 

---

📌 **AI發現更多漏洞，保險業者爭論違約風險**

Dark Reading報導，隨著AI識別更多漏洞，保險業者正在爭論違約風險。

**參考來源:** [As AI Finds More Flaws, Insurers Debate the Breach Risk](<https://www.darkreading.com/cyber-risk/ai-finds-flaws-insurers-debate-breach-risk>) 

---

📌 **Open Security AI Alliance採用SAFE 1.0治理文件，建立跨組織AI安全事件通報與共享機制**

iThome報導，Open Security AI Alliance已採用SAFE 1.0治理文件，建立跨組織AI安全事件通報與共享機制。

**參考來源:** [開放安全AI聯盟通過SAFE 1.0治理文件，建立跨組織AI資安事件通報與共享機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5mN2JWbXRuZG9jOHM5TVFzTzlha3ZOelowaG50aHZtMTlfY3BySXFZcFhTTThzT1hFMGh3b25tWkxoMkllMlJKcGxHWkd4UQ?oc=5>) 

---

📌 **AWS強化根使用者權限控管，管理帳戶主要電子郵件變更可要求多批准人核准**

iThome報導，AWS正強化根使用者權限控管，允許管理帳戶的主要電子郵件變更要求多批准人核准。

**參考來源:** [AWS強化根使用者權限控管，變更管理帳號主要信箱可要求多人核准 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5sRUhCaUVqLWJTdTZBb1RFVEF0cGJSSVFSd0F3SDFJeElmc3N6WHcxeE1yd01KenI4WFhuTTlRbGJHNWZPdElGMnhfRks2dw?oc=5>) 

---

📌 **錯誤報告中的漏洞。透過錯誤報告繞過 VMProtect 保護**

俄羅斯安全研究人員 Ulika 描述了一種透過利用錯誤報告機制繞過 VMProtect 保護的方法。

**參考來源:** [Улика в баг-репорте. Обходим защиту VMProtect через отчеты об ошибках](<https://xakep.ru/2026/12/24/vmprotect-bypass>) 

---

📌 **Linux 後門 Rekoobe 隱藏其設定與執行中處理程序詳細資料**

據報導，Linux 後門 Rekoobe 隱藏其設定與執行中處理程序的相關資訊，增加分析難度。

**參考來源:** [Linux-бэкдор Rekoobe скрывает свою конфигурацию и сведения о запущенном процессе](<https://xakep.ru/2026/12/24/rekoobe>) 

---

📌 **Apricorn 調查顯示美國企業可完整還原資料比例為 41%，超過半數只能恢復部分資料**

Apricorn 調查顯示，美國企業可從備份完整還原資料的比率為 41%，而超過半數企業只能恢復部分資料。

**參考來源:** [Apricorn調查指出，美國企業能從備份完整還原資料比率降至41%，逾半只能取回部分資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE13dDJyR3pUMVpQV3djbWZxN1NQb0pBMVUzQkw5WE52cUhDQ3NyVkduckFNZktpMVNCanlKbGJJM2Rkd3RxZTkxelV3U2c3Zw?oc=5>) 

---

📌 **人工智慧：Anthropic 內部 AI 代理可能失控卻不被發現，研究發現 - ABC7 Chicago**

ABC7 Chicago 報導，一項研究發現 Anthropic 的內部 AI 代理可能失控卻不被發現，此僅根據標題。

**參考來源:** [Artificial Intelligence: Anthropic’s internal AI agents capable of going rogue without being caught, study finds - ABC7 Chicago](<https://news.google.com/rss/articles/CBMi1AFBVV95cUxQOVQ0WjMwS0thV3NodW9kcU9sMmdhS2NNZEVrUzA4a01RR1pDbkhYUXlvM1NqV2RrRkZhV2xLNzhSTzcxZEVUbF9ReWJfVWdXMUcwMVYyRDAwQ0tSdlBKZWJRTlpwM0otcU5FUTBTaDh5cGNXbmhTc21JbExTWTZrZWREYW81QVlsZmJyVlJVY1dkblczNEpfZ2FGN2tjTXFISUJZdVZNb0xwbUhFdDVXRHRsX2NTeDZUN180d085c0VxSEtMLV8yOXF3MDZBMTBCUXZhLQ?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261224-1-1798131798496 -->
