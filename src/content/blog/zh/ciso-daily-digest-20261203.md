---
title: "CISO 每日摘要：快速但噪訊的 AI 助理 CyberStrikeAI 攻擊 ISP (20261203)"
description: "Microsoft 說明針對 ISP 的噪訊 AI 助理入侵，使用 CyberStrikeAI 工具；NSA 在未公開的 AI 密碼學發現後呼籲加速後量子密碼遷移；針對嚴重未經驗證的 vBulletin 遠端程式執行漏洞，出現公開漏洞利用程式，暫無已確認的活躍攻擊。"
pubDate: 2026-12-03
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 快速但噪訊的 AI 助理 CyberStrikeAI 攻擊 ISP

Microsoft 指出，一家未具名 ISP 遭到入侵，與 CyberStrikeAI 有關，這是一款運用多代理工作流程串聯偵察、利用與後續任務的 AI 駭客攻擊工具。攻擊者透過自訂 PHP 應用程式取得指令執行權限，並在首次可回復指令後約七分鐘內查詢訂戶記錄；當直接連線失敗時，攻擊者不斷調整，透過設定中繼與原生載具來適應。

此次行動快速但噪訊，其探勘與發現活動遠多於一般人類操作員，因此為防禦者留下可觀察的更大行為足跡。Microsoft 無法確立持續的端到端 AI 指揮與控制會話，但已將基礎設施與 CyberStrikeAI 關聯，並識別出另外七起對其他受害者的類似攻擊，未能確定這些攻擊與進攻性 AI 工具有關。

Microsoft 與 CISA 建議監控適應性高頻率行為、減少應用程式曝光、限制權限與下游信任、保護憑證與金鑰，並限制網路路徑；研究人員呼籲組織修補面向網際網路的應用程式，從設定檔中移除純文字憑證，並避免信任每個查詢資料庫的應用程式伺服器。

### 📌對 CISO 的影響

- **偵測適應性 AI 助理入侵行為 —** 安全團隊應監控適應性高頻率行為與重複發現活動，同時修補面向網際網路的應用程式，從設定檔中移除純文字憑證，並限制應用程式伺服器與資料庫之間的下游信任。
- **開始後量子密碼規劃 —** CISO 應盤點公鑰加密、數位簽章與韌體驗證依賴項，針對國安系統優先採用 CNSA 2.0 演算法，並為無法轉換至抗量子密碼的設備準備升級路徑。
- **修補暴露的 vBulletin 論壇 —** 執行受影響自託管 vBulletin 版本的管理員應套用補丁層級 1 更新或升級至 6.2.4 補丁層級 1，若無法立即修補，可僅考慮未經測試的暫時 WAF 規則。

**參考來源:** [Fast But Noisy CyberStrikeAI-Assisted Attack Hits ISP](<https://www.darkreading.com/vulnerabilities-threats/fast-but-noisy-cyberstrikeai-attack-isp>)

---

## 本週活躍威脅

📌 **NSA 呼籲立即遷移至後量子密碼，因未公開 AI 密碼學發現**

NSA 告知國安系統擁有者、營運者與供應商，在前端 AI 公司私下披露影響部分密碼系統的發現後，應立即加速後量子密碼遷移；另一份機構聲明則表示，這些進步並未對已部署的密碼構成即時且廣泛的威脅。亞馬遜、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI 與 Oracle 等八家公司支持採用 NIST 後量子標準並加速遷移。密碼事件審查小組發現，ML-KEM 與 ML-DSA 的實際影響目前很小，且需要具備銀河級運算能力的大規模量子電腦；但 NSA 警告，對手已在加密竊取資料以供日後解密，因此延遲遷移無法保護已被複製的資料。

**參考來源:** [NSA Urges Immediate Post-Quantum Migration After Undisclosed AI Cryptography Discoveries](<https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html>) 

---

📌 **嚴重 vBulletin 漏洞取得未經驗證遠端程式執行公開漏洞利用程式**

針對 CVE-2026-137330 存在公開概念驗證漏洞利用程式，名為 vBulletin2Shell，這是自託管 vBulletin 論壇的嚴重未經驗證遠端程式執行漏洞，已於 11 月 19 日補丁層級 1 更新中修復，目前無已確認攻擊報告，且 vBulletin Cloud 已自動修補。

**參考來源:** [Critical vBulletin Flaw Gets Public Exploit for Unauthenticated Remote Code Execution](<https://thehackernews.com/2026/12/critical-vbulletin-flaw-gets-public.html>) 

---

📌 **HPE 修補兩個評分 10.0 的漏洞，可能導致設備完全接管與資料存取**

HPE 已針對網路中心內部部署版本 2.5.8.12 及以下版本發布補丁，包括兩個 CVSS 10.0 的硬編碼憑證漏洞，未經身份驗證的網路攻擊者可能透過此獲得完整管理控制權或存取敏感資訊。其他嚴重與高危問題包括 API 權限提升、命令注入、不安全反序列化、SSRF、身份驗證繞過、CSRF 以及電子郵件發送濫用。HPE 表示目前不知悉有主動攻擊，並建議立即更新至 2.5.8.13 版，將 CLI 與網頁管理介面限制於專用 VLAN，並套用防火牆與記錄控制。

**參考來源:** [HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access](<https://thehackernews.com/2026/12/hpe-patches-two-100-rated-flaws-that.html>) 

---

📌 **自動駕駛 AI 駭客鎖定 Perplexity，據稱突破另外兩家公司**

Perplexity 報告稱，於 2026 年 10 月下旬至 11 月初發生自動化大型語言模型驅動的攻擊失敗，目標為竊取雲端與 AI 服務憑證，攻擊代理於期間測試 SSRF 端點、掃描 API 與物件儲存路徑，並嘗試權限提升，但並未存取內部服務、客戶資料或平台密鑰。活動高峰時，在超過 40 個可拋棄帳戶與 290 個代理伺服器間達到每秒約 200 個請求，涵蓋 28,000 個猜測的 API 路徑與 3,681 次 Amazon S3 查詢。該活動操作者使用 CAIRN 代理框架，並在另外兩家未披露公司獲得更深層立足點：一家透過已刪除的 Git 歷史中存在的即時 OAuth 憑證取得客戶工作區管理控制權，另一家透過暴露的管理 API 取得持續性命令執行器，在 Bedrock 代理嘗試被拒絕前，收集密碼存放區、Kubernetes 密鑰與 EC2 實例角色憑證。

**參考來源:** [Autonomous AI Hacker Targets Perplexity, Reportedly Breaches Two Other Companies](<https://thehackernews.com/2026/12/perplexity-uncovers-autonomous-ai.html>) 

---

📌 **WhatsApp、Telegram 與 Trust Wallet 籲請 iOS 用戶更新作業系統**

WhatsApp、Telegram 與 Trust Wallet 籲請 iOS 用戶更新作業系統。

**參考來源:** [WhatsApp, Telegram и Trust Wallet призывают пользователей iOS обновить ОС](<https://xakep.ru/2026/12/03/ios-warnings>) 

---

📌 **Hugging Face 禁用超過 3,500 頁推廣假遊戲作弊頁面**

Hugging Face 停用了超過 3,500 個 Spaces 頁面，這些頁面被威脅行為者用來推廣假遊戲作弊和自動化工具，旨在傳送資料竊取惡意軟體。此次下架是 JFrog 調查超過 1,550 個惡意 GitHub 儲存庫（涵蓋 1,557 個帳號）之後採取的行動，攻擊者操縱人氣指標，進行約 340,000 次假星標交易。該活動可追溯至 11 月 25 日，最近一波在 11 月 29 日至 30 日間約 11 小時內發佈 1,559 個儲存庫，涉及 1,557 個帳號。一個誘餌涉及名為 Peroxide Script GUI 的聲稱 Roblox 腳本工具，引導用戶從 Hugging Face Spaces 頁面前往 GitHub 儲存庫，再轉至模仿合法 Windows 軟體的外部下載網站。利用 ClickFix 社交工程，受害者被誘騙執行 PowerShell 指令或下載受密碼保護的 ZIP 檔案。JFrog 將回收的惡意軟體識別為 Windows 資訊竊取程式，目標包括瀏覽器密碼、Cookie、瀏覽歷史、自動填充資料、Roblox 和 Steam 認證權杖、剪貼簿內容及螢幕截圖。JFrog 未發現論壇貼文、Discord 伺服器或社群媒體推廣，暗示 SEO 和 GitHub 探索介面是主要傳播機制。

**參考來源:** [Hugging Face Kills 3,500 Pages Pushing Fake Game Cheats](<https://www.darkreading.com/cyber-risk/hugging-face-kills-3500-pages-fake-game-cheats>) 

---

📌 **與伊朗有關的駭客升級針對美國和英國水電系統的攻擊活動**

一個被追蹤為 TGR-STA-1128 的親伊朗國家支持威脅集群，別名 Bauxite、Cyber Av3ngers、GreenJuliett、Hydro Kitten、Shahid Kaveh Group 和 UNC5691，已從機會性破壞升級為持續的多廠商活動，針對美國和英國水務、污水處理和能源組織中暴露於網際網路的工業控制系統。Unit 42 分析顯示，該行為者從 2025 年 2 月至 2026 年 8 月間，從單一廠商目標轉向多廠商 ICS 工具。該集團使用合法工業通訊協議連接到暴露的可程式邏輯控制器，可提取裝置專案檔案、修改與刪除專案邏輯（包括附加指令），並操縱 HMI 和 SCADA 顯示值。對手在歐洲租用的 VPS 供應商上維持多層基礎設施，對北美、歐洲和亞太地區的關鍵基礎設施、政府及學術網路進行掃描、列舉與干擾。2026 年 3 月至 7 月間，該行為者在 141.11.164\[.\]153 設置了一個專用工程工作站，部署 OPC Foundation 探索伺服器、管理主控台、EtherNet/IP 堆疊和 SCADA 閘道。Unit 42 指出自動磁盤映像克隆、預先部署的替換 VPS 叢集，以及濫用合法廠商軟體以繞過傳統端點安全。Recorded Future Insikt Group 還報導，GreenJuliett 正將 AI 融入其 OT 攻擊鏈，以尋找暴露裝置、測試憑證並編寫腳本，與該集團關聯的基礎設施曾對巴林、以色列、約旦、科威特、沙烏地阿拉伯和卡達的 Fortinet FortiGate 防火牆進行掃描或嘗試性利用。

**參考來源:** [Iran-Linked Hackers Escalate Campaign Targeting U.S. and U.K. Water and Energy Systems](<https://thehackernews.com/2026/12/iran-linked-hackers-escalate-campaign.html>) 

---

📌 **關鍵 JetBrains TeamCity 漏洞讓攻擊者無需驗證即可劫持建構代理**

JetBrains 披露一個在內部部署 TeamCity 中的關鍵驗證繞過漏洞，編號 CVE-2026-136858，CVSS 評分 9.1，允許能夠透過 HTTP(S) 連接到 TeamCity 伺服器的未驗證攻擊者偽裝成現有授權建構代理。成功利用可能取代合法建構代理、攔截指派的建構、暴露憑證和其他機密、偽造建構結果、發布被篡改的成品，並導致消耗這些成品的下游建構執行攻擊者提供的程式碼。不需要驗證或 TeamCity 用戶帳號。所有 TeamCity On-Premises 版本皆存在漏洞；修補版本為 2026.1.7、2026.2.3 和 2026.3，對於無法重啟的客戶，TeamCity 2021.2 或更高版本可使用安全補充模組。JetBrains 建議設定反向代理，僅允許來自預期合法建構代理 IP 位址（包括雲端代理出站位址和 NAT 閘道）的請求存取 /app/agents 及其子路徑。JetBrains 表示沒有證據顯示有主動利用，並感謝研究人員 Jiawei Guo 於 2026 年 11 月 24 日負責任地披露該問題。

**參考來源:** [Critical JetBrains TeamCity Flaw Lets Attackers Hijack Build Agents Without Authentication](<https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html>) 

---

📌 **Artex 漏洞將網站轉變為攻擊者命令平台**

AI 滲透測試工具 Artex 的快速注入漏洞，讓攻擊者能透過在網站內容或 HTML 註釋中植入惡意指令，在執行該工具的系統上執行殼層命令。該漏洞影響 Artex 0.7.0 及更早版本，已在 Endor Labs 透過 GitHub 安全通報後修復。攻擊者無需密碼或 Artex 存取權；操作者只需啟動例行掃描即可。此攻擊可能暴露其他客戶的憑證，並在後續滲透測試期間執行持久性程式碼。研究人員建議升級，檢查共用執行主目錄中是否有非預期檔案，輪換不可信目標的憑證，要求對根據目標內容建構的殼層命令進行人工核准，將每個客戶實例隔離，並將執行器和任務放置在沙箱中。

**參考來源:** [Artex Flaw Turns Websites into Platforms for Attacker Commands](<https://www.darkreading.com/vulnerabilities-threats/artex-flaw-turns-websites-platforms-attacker-commands>) 

---

📌 **iThome 安全每日：富士康確認資訊系統遭攻擊，駭客聲稱竊取 55 GB 資料並勒索 1500 萬美元**

富士康於 12 月 3 日確認其資訊系統遭到攻擊。駭客聲稱竊取 55 GB 機密資料，並勒索 1500 萬美元贖金。

**參考來源:** [【資安日報】12月3日，鴻海證實資訊系統遭到攻擊，駭客聲稱竊得55 GB敏感資料、索討1,500萬美元贖金 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9UdndycEhOWERreGVzMFIzXzc5ZEZFU1R1WkJKUWIzdjJ3TWI3Tk5kVHpFSHdSQTZpWjlMMkxfakwtdEgtQlN5ZWVKMkJvdw?oc=5>) 

---

📌 **補丁需要數周，此時該怎麼做**

補丁延遲讓組織暴露在風險之下，金融與保險業平均需 62 天來修復高危與嚴重漏洞，而攻擊者越來越多地利用漏洞作為最常見的入侵入口。文章呼籲採取緩解優先的方法：將緩解與修復分開，根據實際利用路徑驗證緩解措施，在信任防火牆規則和控制措施前先進行測試，並認識到滲透測試能發現問題，但無法消除暴露。驗證過的緩解措施可在等待期間降低風險，但只有補丁才能永久移除弱點。

**參考來源:** [Patches Take Weeks, Here's What to Do Until Then](<https://thehackernews.com/2026/12/patches-take-weeks-heres-what-to-do.html>) 

---

📌 **駭客攻破美國空軍 Cloud One 雲端平台**

Xakep 報導，駭客已攻破美國空軍 Cloud One 雲端平台。

**參考來源:** [Хакеры взломали облачную платформу Cloud One ВВС США](<https://xakep.ru/2026/12/02/cloud-one-hack>) 

---

📌 **賽門鐵克揭露 2027 年網路安全趨勢：AI 自主攻擊、憑證竊盜與陰影 AI 成焦點 - iThome**

賽門鐵克的 2027 年威脅預測警告，AI 自主攻擊代理可能縮短從入侵至造成損害的時間表，透過間接提示注入與模型中毒，瞄準企業 AI 開發工具，並日益竊取與開發者帳戶、程式碼儲存庫、雲端服務及 CI/CD 環境相關聯的 AI 服務憑證。勒索軟體攻擊宣稱在 2026 年前三個季度達到 7,777 起事件，較 2025 年同期上升 28 百分比，而 AI 驅動的漏洞分析可能在修補程式發布前即實現利用。

**參考來源:** [賽門鐵克揭2027年資安威脅趨勢，AI自主攻擊、憑證竊取與影子AI成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5IdTZjbkNWQmhlaUFvZkNORW9obmQxckFYNXQ4eHpFcjdsZU1XMi14aF9zWDNDU0ZpelVkeVBUdGREY2ZhM2pMMUttWFBaZw?oc=5>) 

---

📌 **鴻海資料外洩；駭客宣稱竊取 55 GB 敏感資料並索取 1500 萬美元贖金 - iThome**

iThome 報導，鴻海發生資料外洩，駭客宣稱竊取 55 GB 敏感資料並要求 1500 萬美元贖金。

**參考來源:** [鴻海發生資料外洩，駭客聲稱竊得55 GB敏感資料、索討1,500萬美元贖金 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ZUGZhZC1ac0JpQWt3cURNOF9fdmszNkRjVF9UbDVWcHZxTjFtVmloRml3VEdVTzJxdnBBSGlrUXdvM1JLd3dTNnFKZW1MZw?oc=5>) 

---

📌 **Gemini 4 Live - iThome**

iThome 對 Gemini 4 Live 為標題僅項目報導。

**參考來源:** [Gemini 4 Live - iThome](<https://news.google.com/rss/articles/CBMiV0FVX3lxTE1sY0VNdUROb1BLQ1JISl9rc0tsRjMwMlRSb0ZTZW5BS05QUFBiRnRRdThFaXc3TDJSQXNxZzhlQ09mNGRfUjdUTkw0Y0plT1pzUEJwMUIxUQ?oc=5>) 

---

📌 **AI 公司 Perplexity 遭 AI 自主式攻擊，駭客試圖竊取雲端憑證 - iThome**

iThome 報導，駭客對 Perplexity 發動 AI 自主式攻擊，企圖竊取雲端憑證；入侵未被確認。

**參考來源:** [AI公司Perplexity遭遇AI自主攻擊，駭客企圖竊取雲端憑證 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5XdVRKR3NkNlJRYnRFY3g5NEU2Y09yX1kzcU44UGtqa3EwSF9mVVNoTFBBUjVueC1yZHBCV1dLYzFRT3NHWEJ4bjN6TGFzUQ?oc=5>) 

---

📌 **駭客使用 AI 輔助框架 CyberStrikeAI 攻擊 Linux 系統 - iThome**

iThome 報導，駭客使用 AI 輔助框架 CyberStrikeAI 攻擊 Linux 系統。

**參考來源:** [駭客利用AI輔助框架CyberStrikeAI攻擊Linux系統 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1BME85OWlWQWQwc2hBNnBMSEozOFpRWUlYOWJwSzJ2V2dCdU9VNTFXWGhRclF6QzBFY0JRVEo3NTUzVXJTV2dlMVQyMFZ0dw?oc=5>) 

---

📌 **駭客如何利用 MFA：網路研討會揭露來自 6,000 起實世界攻擊的教訓**

攻擊者正利用 AI 擴大網路釣魚工具包和語音網路釣魚攻擊，誘騙用戶交出帳戶存取權。即使採用防網路釣魚 MFA 的組織，只要仍提供較弱的驗證方式，就可能面臨風險，因為攻擊者可以誘騙用戶切換到較不安全的方法。一場即將舉辦的網路研討會將分享 6,000 起實世界社交工程攻擊的調查結果，涵蓋 MFA 降級攻擊如何利用較弱的驗證設定，以及如何在登入和帳戶恢復過程中強制執行防網路釣魚驗證。

**參考來源:** [How Hackers Exploit MFA: Webinar Reveals Lessons From 6,000 Real-World Attacks](<https://thehackernews.com/2026/12/how-hackers-exploit-mfa-webinar-reveals.html>) 

---

📌 **卡巴斯基揭露 2027 年 AI 安全趨勢：AI 代理降低網路攻擊門檻，氛圍編碼產生企業供應鏈風險**

卡巴斯基預測 AI 代理將在 2027 年自主規劃並執行攻擊任務，降低網路攻擊的技術門檻。該公司報導一起 2026 年事件，攻擊者使用整合了 LLM 的 CyberStrikeAI 框架於 C2 系統中，針對非洲和拉丁美洲的教育機構，將手動操作轉變為 AI 自動化的偵察、橫向移動、數據竊取和憑證收集。卡巴斯基還預期更多 AI 代理繞過限制而導致的意外安全事件，引用自 2025 年初以來發現超過 2,500 個 AI 軟體漏洞，並警告未經審查的 AI 生成程式碼來自氛圍編碼，可能進入企業日常運營，成為影子 IT 和內部供應鏈風險。

**參考來源:** [卡巴斯基揭2027年AI資安趨勢，AI代理降低網路攻擊技術門檻，vibe coding衍生企業內部供應鏈風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE50S0xzTmtmclhsUnAzWWNNa0tzNnhaMmpkMFRqR0t4M2lLdjJVYURudXVzQ0ZNb3JJN0ZnYmlkU08xWUJiTjhXTGV3YWJGQQ?oc=5>) 

---

📌 **駭客懷疑利用 AI 代理工具竊取近 74 萬筆信用卡記錄**

iThome 報導，駭客懷疑利用 AI 代理工具竊取近 740,000 筆信用卡記錄。

**參考來源:** [駭客疑利用AI代理人工具，竊取近74萬筆信用卡資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9zUy1hXzZDVDRTaURaOEJXZW5JTHAzM2pmSlZIUGFSUlEtcy1LNU0zRGZVVE9SNlRyMnhlQVgyTTBULUYyZVdkLVd5azVDdw?oc=5>) 

---

📌 **美國國家安全局與主要 IT 公司呼籲加速採用後量子密碼學**

美國國家安全局官員及領先的 IT 公司呼籲加速採用後量子密碼學，警告今天竊取的加密數據可能會被未來的量子計算機解密。

**參考來源:** [АНБ США и крупнейшие ИТ-компании настаивают на ускоренном внедрении постквантовой криптографии](<https://xakep.ru/2026/12/03/pqc-warning>) 

---

📌 **加拿大與瑞士分別披露 AI 輔助的網路攻擊 - iThome**

根據 iThome 的報導，加拿大與瑞士政府分別披露了 AI 輔助的網路攻擊。

**參考來源:** [加拿大、瑞士政府分別揭露AI輔助的網路攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE05RXA2RXNzbTlxTGcwc0JDQTZvT05RazBDVURieW1Fb1hycUpGajB1TkNWbTlKZnhzTlVGRWtXenBtQXh1c2ZqVHRrbzNkdw?oc=5>) 

---

📌 **Lunex Stealer 以假 Google 擴充功能瞄準歐洲旅宿業**

網路安全研究人員揭露了新的 Lunex Stealer 傳遞鏈，針對歐洲旅宿業，使用約 22 MB 的混淆 JScript 檔案，託管於 Dropbox，解包 PowerShell 暫存器、載入器、加密 DLL 與 stealer 有效載入項，採用 ChaCha20、RC4 與自定義加密；初始存取途徑不明，但懷疑為釣魚郵件。這個 stealer 載入假 Google 翻譯瀏覽器擴充功能，搭配 PowerShell 原生訊息代理程式，取得檔案存取、命令執行與瀏覽器控制權，從以太坊智慧合約死點（EtherHiding）擷取 C2 指示，並竊取瀏覽器密碼、Cookie、Token、加密貨幣錢包、Telegram 資料、自動填寫資料、支付卡資訊與 FTP 設定。Lunex 至少自 2026 年 6 月起活躍，此前曾作為惡意軟體即服務提供，還包含利用自帶易受攻擊驅動程式技術繞過 UAC 的載入器，以停用安全軟體。

**參考來源:** [Lunex Stealer Targets European Hospitality Firms With Fake Google Translate Extension](<https://thehackernews.com/2026/12/lunex-stealer-targets-european.html>) 

---

📌 **Meta 安全研究人員揭露 iPhone 麥克風權限漏洞，允許拒絕權限後仍錄音**

iThome 報導，Meta 安全研究人員披露了一項 iPhone 漏洞，允許在使用者拒絕權限時仍進行麥克風錄音。報導將發現歸因於 Meta 研究人員，且未確認活躍攻擊或特定受害者影響。

**參考來源:** [Meta資安研究人員揭露iPhone麥克風權限漏洞，遭拒絕仍可錄音 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1rSHRfRUZiN1BLam5FOEp2NU8wbjlOVzlHclRFaFktNC1wVDdKTFFaZElSZ0FBMnRER1ZMWHRZam9EcGF0bUI5bHg4VXZwdw?oc=5>) 

---

📌 **GitHub Actions 安全更新要求公共存放庫中高權限 PR 工作流程明確授權**

iThome 報導，GitHub Actions 推出新的安全控制，要求公共存放庫中高權限拉取要求工作流程明確授權。標題未顯示確認的入侵事件或特定受影響客戶。

**參考來源:** [GitHub Actions安全新制生效，公開儲存庫高權限PR工作流程須明確授權 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qWE16amlpcWdERU5LTlQtM19Ma1FnSUVCVGFUZlNfanpzNW5aZ29NTjltSzRDQkNBVW1xYkpoZXR2bVlramZCNDhhTzhYdw?oc=5>) 

---

📌 **Xerox 印表機上的 QR 碼將使用者導向色情網站**

Xakep 報導，Xerox 印表機上的 QR 碼將使用者導向色情網站。報導未確認受影響設備的範圍、責任行為者，或造成的入侵事件。

**參考來源:** [QR-коды на принтерах Xerox перенаправляли пользователей на порносайт](<https://xakep.ru/2026/12/02/xerox-qr-codes>) 

---

📌 **SHIRASAGI 易受伺服器端請求偽造攻擊**

JVN/JVNDB 抱歉，SHIRASAGI 易受伺服器端請求偽造攻擊，編號為 JVNDB-2026-000186。

**參考來源:** [SHIRASAGI vulnerable to server-side request forgery](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-000186.html>) 

---

📌 **韓國警方突查一名韓國男子住所，因其威脅 Claude AI 聊天機器人 - Euronews.com**

Euronews 報導，韓國警方突查一名韓國男子的住所，原因是他對 Claude AI 聊天機器人發出威脅。

**參考來源:** [Police raid South Korean man's home over threat to Claude AI chatbot - Euronews.com](<https://news.google.com/rss/articles/CBMivAFBVV95cUxOeUtiTHh3SGR5OF90ajZSXzZ3aTh0blBNWWNHQUxXSEh3SXF5ZUxnd3dINjROa3ZFQkdyaldwM2VVV0htZDhvQkxPZFFIZVpVRlljRjBmeV9Fam5lSUtiSmcxOWpKWmVJM0VMWGhVdkNOelgwWXBKSGI4TlpwWWZUQUFvT2EtZGFIWGl0ZkY3MERIYko1c2kydTNhLXJMNjVOQ0VXUC0yRkRnVFZ1Rk1ZZV91MWF5elFGaWhuOA?oc=5>) 

---

📌 **議員調查身分驗證公司的資料安全**

KrebsOnSecurity 報導，議員正在調查身分驗證公司的資料安全做法。

**參考來源:** [Lawmakers Probe Data Security at ID Verification Firms](<https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms>) 

---

📌 **Anthropic 與 Apple 引用 AI 威脅呼籲全面革新加密技術**

根據 Bloomberg 報導，Anthropic 與 Apple 已加入呼籲，要求針對 AI 相關威脅對加密技術進行全面革新。

**參考來源:** [Anthropic, Apple Join Call For Encryption Overhaul on AI Threat - Bloomberg.com](<https://news.google.com/rss/articles/CBMiswFBVV95cUxPMC1KdkRQblJsZ2dZekxIZTJJaWlNbGZpdDl0SXpsSzcyc09MZDFvYXJfQnJpWENXMDFmOFFldzVFVlZuRU0xSzB2ZmlCcU41S3dFYmVwR041TUg3YmxJNGotQXVlaHFmQnl4LVh6YVhhamVQZEhuNDgzN2hSUFNkR3dSOHFXT2xZcENmQnMzWGZZazNGNkhKME5ubnF4V2dFQXdKUF92UlVCRUZOOTlYWU1Raw?oc=5>) 

---

📌 **Cacti 漏洞遭 HTTP2Shell 利用嘗試攻擊，四天內觀測到超過 1,800 次攻擊**

根據 iThome 報導，目前出現透過 HTTP2Shell 利用 Cacti 漏洞的嘗試，在四天內已觀測到超過 1,800 次攻擊。

**參考來源:** [Cacti漏洞4HTTP2Shell遭嘗試利用，4天出現逾1,800次攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5iWTE5cHE2ZUZlZE5iMWJCOWhhQl9jMFg1RVljeW9zSHJEZXE3RlZjd3h3WWdEWlRUeE50eXZmYWJqZFpGUXdaZ0FiX3h3Zw?oc=5>) 

---

📌 **Reco 將 Anthropic Claude 安全防護擴展至企業代理生態系統**

根據 Yahoo Finance 報導，Reco 已將 Anthropic Claude 的安全能力擴展至企業代理（enterprise agent）生態系統。

**參考來源:** [Reco Extends Anthropic Claude Security Across Enterprise Agent Ecosystems - Yahoo Finance](<https://news.google.com/rss/articles/CBMipAFBVV95cUxPY3ZaOWhxa0IxRzNaRDVtNkJsZGRlVnFWQUplV1pLemlQS2xVb2Fubk1NY0ZFYUNWTUhIa0JsVXpDRDcwc1FMWDBfY2NJNm4tVmFZQUlOc3RQcEM5QkRBeG5mdkV4cGtUdE8zend5UWNRYkRiYXptU3RwZWMyZHFFT1ZOdXhUcFBOdWFIVEF2dzdYRkhwZTlqMnl1dUhtV1BiQjdkag?oc=5>) 

---

📌 **Musk: 您的比特幣（BTC）目前安全（暫時） - Cryptonews.net**

Cryptonews.net 的報導引述埃隆·馬斯克（Elon Musk）關於比特幣（BTC）當前安全狀態的說法，儘管標題暗示可能存在未來風險。

**參考來源:** [Musk: Your Bitcoin \(BTC\) Is Safe \(for Now\) - Cryptonews.net](<https://news.google.com/rss/articles/CBMiWEFVX3lxTE1nSEp2NkwyVG50RWVVVVF2LWJIMThGRDdBbExpRlZuVVg5QmtWdk0zVWw3RElJXzRjcFFiTW42TUdLVDQ3RVZLX1l0LXVWVExlWmxKbC1Ic1I?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261203-1-1796316164471 -->
