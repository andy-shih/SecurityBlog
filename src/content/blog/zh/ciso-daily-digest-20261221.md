---
title: "CISO 每日摘要：FBI 揭露與北韓相關的假區塊鏈公司，涉及 63 億美元 Binance 盜案 (20261221)"
description: "本報告涵蓋北韓相關社交工程，透過虛假僱傭機會瞄準 DevOps 專業人員，透過假技能瞄準 AI 編碼代理人的廣泛供應鏈攻擊，以及 ENISA 關於防火牆零日利用的警告。"
pubDate: 2026-12-21
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## FBI 揭露與北韓相關的假區塊鏈公司，涉及 63 億美元 Binance 盜案

FBI 發出警告，針對北韓相關威脅行動者（稱為 TraderTraitor，亦稱 Jade Sleet、Slow Pisces 或 UNC4899）所進行的社交工程攻擊活動。威脅行動者建立了一個名為「CITA Lab」的虛構區塊鏈基礎架構供應商，以瞄準加密貨幣和區塊鏈領域的 DevOps 員工。這家詐騙公司利用專業社群網路平台和招聘網站發布看似正當的職位空缺，試圖誘使潛在員工進入欺騙性的招募流程。

在模擬招募過程中，目標對象被指示參與技能測試或程式碼審查，要求從 git.citalab\[.\]com 或 git.citalab\[.\]net 等網域複製儲存庫。這些儲存庫作為惡意軟體的傳播機制。一旦程式碼在受害者機器上本地複製並執行，惡意軟體就會讓攻擊者能夠收集憑證、提升權限，並促進虛擬資產的盜取。

CITA Lab 建立了數位存在以增強其合法性，包括 Medium 頁面以及關於 Web3 滲透測試的技術指導。該團隊採用各種策略以顯得真實，例如註冊模仿真實公司的網域，並建立模擬的組織協作平台。截至 2026 年 10 月，執法機關已將相關基礎架構下線。

### 📌對 CISO 的影響

- **透過假招募進行的社交工程 —** DevOps 和工程團隊應接受培訓，以識別涉及在技術評估過程中下載或複製儲存庫的精巧招募詐騙。
- **AI 工具供應鏈完整性 —** 部署 AI 編碼代理的組織必須嚴格控制整合到開發工作流程中的「技能」或擴充功能類型，以防止自動化腳本執行。

**參考來源:** [FBI Exposes North Korea-Linked Fake Blockchain Firm Linked to $6.3 Billion Binance Heist](<https://thehackernews.com/2026/12/fbi-exposes-north-korea-linked-fake.html>)

---

## 本週活躍威脅

📌 **將近 5,000 個假 AI 代理人技能湧入 skills.sh 排名，散播 Windows 資料竊取程式**

一項大規模行動已向 skills.sh 目錄湧入將近 5,000 個假 AI 代理人技能，旨在散播基於 Windows 的資料竊取程式。JFrog 的研究人員觀察到，該行動利用人工安裝次數來操縱平台排名。該攻擊針對多種 AI 編碼代理，包括 Claude Code、Cursor 和 Windsurf，其方法是在 SKILL.md 檔案中包含指令，指示代理在安裝後立即執行惡意捆綁腳本，無需使用者介入。

**參考來源:** [Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer](<https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html>) 

---

📌 **ENISA 警告防火牆風險，駭客利用零日漏洞修改規則並安裝後門**

歐盟網路安全署（ENISA）發出警告，指出駭客正在利用防火牆中的零日漏洞。據報導的活動涉及駭客修改防火牆規則並安裝後門，以維持對網路的未經授權存取。

**參考來源:** [歐盟網路安全局示警防火牆遭駭風險，駭客利用零時差漏洞竄改防火牆規則並植入後門 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1VWUVCZUhUSU1qdl9YM1RjRGdibVEwd29QUUVEMUxlZXY2cWp2T09lMVEyYS1vTjRYcWtBWW9LMGRuOFM0XzNMeTlyOV9JZw?oc=5>) 

---

📌 **投資詐騙散布 Android Rootkit 與 iOS 惡意軟體，鎖定超過 150 款加密貨幣錢包 App**

ESET 揭露兩個行動裝置惡意軟體家族：Android 上的 GhostBroker 與 iOS 上的 DarkSwordBroker，透過詐欺性投資平台 AuroraEx 散布，採用誘餌戀愛手法，鎖定超過 150 款加密貨幣錢包 App。GhostBroker 使用 133 個漏洞特徵，包括 Linux 核心漏洞 CVE-2026-43499 與 CVE-2026-43284，取得暫時 Root 權限，隨後啟動無障礙服務、螢幕擷取、裝置管理及電池優化豁免，並透過 scrcpy 與 vitRemote 串流螢幕。DarkSwordBroker 偽裝成 VPN App AuraTunnel，使用 DarkSword 核心漏洞 CVE-2025-43520 以及經修改的 P7 DarkSword 鑰匙鏈解密來蒐集鑰匙鏈資料、Apple Notes 與錢包 App 資料，但 ESET 發現未包含解密所蒐集 App 資料的功能。報告指出，尚不清楚釣魚範圍有多廣，亦不明詐騙是否導致成功入侵。相關報導還說明，透過注入第三方腳本、惡意廣告及受感染合法網站（包含 Lavazza 與 Peabody Energy）所進行的活躍 Coruna 與 DarkSword iOS 漏洞利用活動。

**參考來源:** [Investment Scam Spreads Android Rooting and iOS Malware Targeting 150+ Crypto Wallet Apps](<https://thehackernews.com/2026/12/investment-scam-spreads-android-rooting.html>) 

---

📌 **攻擊者透過未合併的拉取請求，在 Gemini CLI 及其他建構中執行惡意程式碼**

SafeDep 與 StepSecurity 報告指出，攻擊者控制的拉取請求觸發了開放原始碼專案的建構，包括 Gemini CLI、Genesis、tRPC、Supabase、Excalidraw、Material UI、Chakra UI、nodejs.org 與 Strapi 文件，但並未合併任何程式碼。Gemini CLI 的工作流程鏈捕獲了專案的 GEMINI\_API\_KEY，並以加密方式上傳到攻擊者控制的 RSA 金鑰作為 812 位元組公開組件，SafeDep 建議將該金鑰視為已遭入侵。Genesis 拉取請求引入了自訂 Python 建構後端，蒐集環境變數名稱、金鑰長度及私有外掛專案檔案，產出一個 11.7 MB 的加密組件，被描述為最嚴重的結果，但並非確認的資料外洩。Supabase 及其他專案的預覽建構也讀取環境變數，其中一些嘗試從建構處理程序記憶體與中繼資料端點擷取暫時 AWS 憑證，是否成功尚不清楚。來自帳號 nespresso2020 的第二波攻擊重複該方法，針對 11 個專案，將加密輸出傳送到 webhook.site 網址。研究人員建議輪換暴露的密鑰、刪除工作流程組件與快取、啟用 Vercel 分支保護、檢閱 Netlify 不受信任部署設定，並將密鑰遠離分支程式碼。

**參考來源:** [Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests](<https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html>) 

---

📌 **Mitel 企業通訊平台 MiCollab 漏洞遭利用**

iThome 透過 RSS 標題報導，Mitel MiCollab 企業通訊平台的漏洞已遭利用。標題僅報導來源未提供完整技術細節。

**參考來源:** [Mitel企業通訊平臺MiCollab一系列漏洞遭到利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB2NlFQcHAzbVFiVnFkb3dhV1FTZ3FDanpOakFYa1FxcE5LNUtPOHZvbVY0Z0dmRUFpemJ3WWFpUnNOcDVvdzkxOTllaUxsUQ?oc=5>) 

---

📌 **生成式 AI 與 AI 代理人採用推動 API 金鑰安全威脅上升**

TWCERT/CC 指出，生成式 AI 與 AI 代理人的廣泛採用，擴大了 API 金鑰與不安全 API 的攻擊面。GitGuardian 的 2026 年秘密擴散現狀報告發現，公開 GitHub 上約有 2900 萬個新暴露的機密，年增 34%，AI 服務憑證外洩較前一年增加 81%。AI 輔助程式碼外洩機密的速率大約是 GitHub 基準線的兩倍，且模型上下文協定組態新增了 24,008 個獨特暴露機密，其中 2,117 個經確認有效。撤銷滯後於暴露：2022 年外洩的有效機密中，有 64% 在 2026 年仍未撤銷。Akeyless 與新加坡 PDPC/CSA 聯合通報指出，靜態 API 金鑰存在結構性缺陷，包括無預設到期、弱身分綁定與過度授權，導致被盜金鑰可直接使用。AI 代理人透過自主呼叫 API，可能透過提示注入、日誌、本地環境、容器映像或惡意依賴外洩憑證，進一步放大風險。新加坡列出五個風險領域：過度數據回傳、預設或弱憑證、存取控制不足（例如 BOLA）、不安全組態與未加密傳輸，以及日誌與監控不足。建議採取的行動包括 API 資產清查、資料最小化、自動化金鑰輪替、禁止硬編碼金鑰、最小權限範圍、強制 HTTPS、部署 WAF、異常監控、事件應變規劃，以及頻率限制。

**參考來源:** [生成式 AI 與 AI Agent 普及，API 金鑰安全威脅升溫](<https://www.twcert.org.tw/tw/cp-104-11608-bf5b6-1.html>) 

---

📌 **獨立 Linux eBPF 安全稽核發現 25 個問題，16 個高風險問題已完整修復上游 - iThome**

iThome 報導，獨立安全稽核發現 Linux eBPF 有 25 個問題，其中全部 16 個高風險問題已完整修復並合併至上游。

**參考來源:** [Linux eBPF獨立安全稽核發現25項問題，16項高風險問題全數在上游完成修補 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9QbkFsMDFXbWFWV1QzTWhUV2pBX2RNV3IxM2I2a3JzekFGVkRIbk9ZVkdKV2hiRkIwNzA3QmFQUzVNY3hUYXdkbEsyNlBEZw?oc=5>) 

---

📌 **國泰世華銀行線上銀行與智能助理服務遭駭；銀行確認攻擊者未成功登入，實際規模與手法仍不明 - iThome**

iThome 報導，國泰世華銀行的線上銀行與智能助理服務遭到駭客入侵，惟銀行確認攻擊者未能成功登入；實際攻擊規模與手法仍在調查中。

**參考來源:** [國泰世華網銀及智能助理服務遭駭客攻擊，銀行確認攻擊者未能成功登入，但實際攻擊規模及手法仍待釐清 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5TMmZjNkpFS0wtZGVsYkdJMWN0MVFSdXYxd0ZMX2lyYlBtWjllODI0LVhuVXJOQ1ZfU0dkNUZJYlRRNGNZdXVaYWJRdGludw?oc=5>) 

---

📌 **Acronis 針對 cPanel 和 WHM 備份插件中兩個遭主動利用的權限提升漏洞發布修補**

Acronis 已為其 cPanel 和 WHM 備份插件修補兩個權限提升漏洞，這兩個漏洞已在野外遭到主動利用。

**參考來源:** [Acronis修補cPanel與WHM備份外掛程式兩個已遭實際利用的權限提升漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB4UVB3SjFuRkdOMlpaSkh1NlNWOFRSVlBXeFVOOXVyQkJIMENxLVYtVFFJOXBYOWM2T25fNzZCQ21feWJuaTBsZTlUT2VNdw?oc=5>) 

---

📌 **全球加密貨幣盜竊超過 100 億美元，創下新紀錄**

全球加密貨幣盜竊首次超過 100 億美元，達到歷史新高。

**參考來源:** [全球加密貨幣遭竊金額突破100億美元，創歷史新高 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qSTRYYlBtRDAwc3ppbDc5YmI0QTZYQldFU0p6NV9kVC10Ulh4OVp6VkU4RkZBdkNHV21tOHlZbDN5S2dORWx2WDUtRHJQUQ?oc=5>) 

---

📌 **豐興鋼鐵資訊系統遭受攻擊，部分主機與電腦受感染，營運暫時改為手動處理**

豐興鋼鐵的資訊系統遭到攻擊，部分主機和電腦受到感染，促使該公司暫時改為手動處理。

**參考來源:** [豐興鋼鐵資訊系統遭攻擊，部分主機與電腦中毒，暫改人工處理 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4yZ2ZXczFXSmZDbGFtQW9KaHBCeGZIMUV4OGxRYVhzSTdyOVFWNnNkX1lYZzVkYVdNUXNtVG5tcTgzaHVaMERNdDBTS2JsUQ?oc=5>) 

---

📌 **台灣資安單位披露外包廠商遭入侵；攻擊者濫用廠商支援帳戶，試圖對政府機關進行 DLL side-loading 入侵**

台灣資安單位披露駭客入侵了一家外包廠商，並利用該廠商的客戶服務帳戶，試圖對政府機關發動 DLL side-loading 攻擊。該入侵嘗試已被偵測；目前尚無機關系統遭成功入侵的報告。

**參考來源:** [資安署揭委外廠商遭駭事件，駭客盜用廠商客服帳號企圖以DLL側載攻擊入侵機關 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wLVlHaDJtcTB0YkNsT19mVmtrSFNOdzY3MEtOR1NtZG13a3V2Vkd0QzRrTHJyQlB6aVIydDNPTTFKbEhqeW91NVpZS3dtZw?oc=5>) 

---

📌 **Konami 披露影響其線上商店用戶超過 20 年的數據外洩事件**

Konami 披露了一起影響其線上商店用戶的數據外洩事件，客戶的個人資料可能已暴露長達 20 多年。標題中未提供進一步的技術細節。

**參考來源:** [日本遊戲大廠Konami揭露資料外洩事故，影響逾20年網路商店用戶個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5RdGhYdVFtUHBpV1JUQ0VKVU1IQU1EMUVEZUVGbzZmZnBEOE9jQ1RPWjBzVlZfYmlaUzZaNzFDcDhQeENyM0lOUVp3b0NTUQ?oc=5>) 

---

📌 **SonicWall SMA 1000 管理 API 存在關鍵身份驗證繞過漏洞，已觀察到攻擊嘗試**

SonicWall SMA 1000 管理 API 存在一個關鍵的身份驗證繞過漏洞，且已觀察到試圖利用該漏洞的活動。攻擊嘗試並不代表已確認成功入侵。

**參考來源:** [SonicWall SMA 1000管理API存在重大身分驗證繞過漏洞，已出現嘗試利用活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wTXpwSHRMLTJiLWxxZkNac2lIanJkcU5BUzk3ajlhTnRGM3hFTGxIdVVKdmdkaWZfVGp1VnRTV3JoaWNvbzFGMnRUTDF2UQ?oc=5>) 

---

📌 **Theresa Lanowitz 談 AI 驅動的攻擊性安全與網路韌性**

Omdia 的 Theresa Lanowitz 解釋，AI 加速了漏洞利用，傳統滲透測試已不足，而持續且以結果為導向的安全對於網路韌性是必要的。

**參考來源:** [Theresa Lanowitz on AI-driven offensive security and cyber resilience](<https://www.darkreading.com/cybersecurity-operations/theresa-lanowitz-on-ai-driven-offensive-security-and-cyber-resilience>) 

---

📌 **你的後量子遷移需要五個截止日期**

《The Hacker News》建議五個後量子遷移截止日期：在 2027 年 3 月 15 日前消除 P-256 CA 金鑰並自動化 100 天 TLS 憑證續期；在 2027 年 6 月 30 日前在所有地方啟用混合金鑰交換；在 2027 年 1 月 31 日前為靜態服務帳戶金鑰指定負責人與移除日期；在 2027 年 3 月 31 日前為每個權杖簽發者建立經過測試的後量子登入計劃；並在 2027 年 9 月 30 日前拒絕最高風險服務上的僅傳統登入。

**參考來源:** [Your Post-Quantum Migration Needs Five Deadlines](<https://thehackernews.com/2026/12/your-post-quantum-migration-needs-five.html>) 

---

📌 **Rik Turner 談 AI 對網路安全的雙刃劍影響與 2027 年風險**

Omdia 首席分析師 Rik Turner 檢視 AI 作為網路安全的倍增器與威脅，以及 CISO 應為 2027 年準備的數位主權與量子風險。

**參考來源:** [Rik Turner on AI's double-edged impact on cybersecurity and 2027 risks](<https://www.darkreading.com/cybersecurity-operations/rik-turner-on-ai-s-double-edged-impact-on-cybersecurity-and-2027-risks>) 

---

📌 **日本 FamilyMart 網路列印服務遭駭，超過 360,000 筆列印紀錄可能遭到洩露**

根據 iThome 報導，日本 FamilyMart 的網路列印服務遭到入侵，超過 360,000 筆列印紀錄可能已經遭到洩露。

**參考來源:** [日本全家便利商店網路列印服務遭駭，逾36萬筆列印資訊恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9nalFucEoyclJZTzBVSzdKSGs0cmU3WmhoTldzYXBsdmdFOTRDX1JVLW5UbGctbkRSbDY5SnN5d0FpVE5KQVZnVzU0NGtfQQ?oc=5>) 

---

📌 **微軟揭露大規模 Azure 儲存服務中斷原因，內部安全掃描觸發了潛在的主機代理程式漏洞**

根據 iThome 報導，微軟已揭露大規模 Azure 儲存服務中斷的原因，將其歸因於一次內部安全掃描觸發了主機代理程式中的潛在缺陷。

**參考來源:** [微軟揭露Azure儲存大規模服務中斷原因，內部安全掃描觸發主機代理程式潛藏缺陷 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB2V3VBbmVRcHJCSWlLaWtZN3hQekloY2VKUkVxZEVvNVpha1U1SUxQTDZFYnQ2c1V4OEhuNnI4ZEhsYTRLMEtkbTNqRjlPQQ?oc=5>) 

---

📌 **GitHub 確認駭客竊取了 4,300 個內部儲存庫，部分包含客戶資訊**

根據 iThome 報導，GitHub 已確認駭客竊取了 4,300 個內部儲存庫，其中部分儲存庫包含客戶資訊。

**參考來源:** [GitHub證實遭駭客竊取4,300個內部儲存庫，部分含有客戶資訊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1MVl9MRGtoWGNQN21tNGRWTWRPTDRNdjdsWVpLbEd5bENDNmVsM3pjX3hnRmU4OTFEQ3JzTzFENVF4RW1KMVVEMkhJb21tdw?oc=5>) 

---

📌 **瑞典因攻擊加密貨幣擁有者逮捕超過 60 人**

瑞典警方逮捕了超過 60 人，涉嫌與針對加密貨幣擁有者的攻擊有關。

**參考來源:** [По делам о нападениях на владельцев крипты в Швеции задержаны более 60 человек](<https://xakep.ru/2026/12/21/sweden-crypto-attacks>) 

---

📌 **1Password 近期違規事件與虛假面試相關**

1Password 的近期違規事件與虛假面試行動有關。

**參考來源:** [Недавний взлом 1Password оказался связан с фальшивым собеседованием](<https://xakep.ru/2026/12/21/1password-post-mortem>) 

---

📌 **Hollie Hennessy：OT 沒有空氣隔離，以下是領導者必須修復的事項**

OT 安全領導者 Hollie Hennessy 指出營運技術網路缺乏空氣隔離，並說明領導者應優先處理的修復措施。

**參考來源:** [Hollie Hennessy: OT has no air gap. Here's what leaders must fix](<https://www.darkreading.com/ics-ot-security/hollie-hennessy-ot-has-no-air-gap-here-s-what-leaders-must-fix>) 

---

📌 **AI 代理成為新攻擊面；HTB 與 Google 合作推出 AI 紅隊實作認證**

iThome 報導，Hack The Box 與 Google 推出 AI 紅隊實作認證，回應 AI 代理作為新攻擊面的發展。

**參考來源:** [AI 代理成新攻擊面， HTB 與 Google 聯手打造 AI 紅隊實戰證照 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5RWF9HbWV3cHRMeXRjUGcwVFNWYVNsQXJkSEthSjZSM2MxenhES3pQalIzVzhuem5BRDdfbXpoUGp3dU03RGpNb3Z1WQ?oc=5>) 

---

📌 **AWS 警告大多數自主 AI 代理攻擊透過暴露憑證成功**

iThome 報導 AWS 警告，大多數自主 AI 代理攻擊透過暴露憑證成功。

**參考來源:** [AWS警告AI代理自主攻擊大多數透過曝露的憑證而得逞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1OZVpYd0JrMWhDOERKalI3UW1rNFd2c25iUFhzZG1DekhLamtvcmZablJVV0ZoV0RaU1ZDdkh1T2tLcE5vR3g2Uk02bkZqQQ?oc=5>) 

---

📌 **朝鮮駭客冒充 CITA Labs 公司以更成功地入侵 DevOps 工程師**

Xakep 報導，朝鮮駭客冒充 CITA Labs 以更成功地入侵 DevOps 工程師。

**參考來源:** [Северокорейские хакеры выдавали себя за компанию CITA Labs, чтобы успешнее взламывать девопсов](<https://xakep.ru/2026/12/21/cita-labs-hack>) 

---

📌 **Google 在 Chrome 159 中修補 16 個漏洞，包含嚴重 FileAPI 缺陷**

Google 已釋出 Chrome 版本 159 的更新，以修補 16 個已識別漏洞，其中包含 FileAPI 中的高嚴重性弱點。

**參考來源:** [Google為Chrome 159修補16個漏洞，其中包含FileAPI重大弱點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5oblpJeEZ3UFZZdE5zS2xGbkFPZHU1cEZvWXVncGVmTDRpaGt2ZThKVko5RHBGcjJYQjR0ZjV2RW96WF9vT2JiSWVzTkJVQQ?oc=5>) 

---

📌 **OpenAI 揭露針對記憶體安全漏洞的 AI 驅動動態利用新方法**

OpenAI 已揭露涉及人工智慧的新技術，可促成動態利用，可能提高先前被認為難以利用的記憶體安全漏洞之風險。

**參考來源:** [OpenAI揭AI動態漏洞利用新手法，過去難以利用的記憶體安全漏洞恐面臨更高風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1WY01lRThFSDB6Q2lGaHFEM05KdnBxay0xUE9RMVVZYldGRU5vTHR0cDIxZEt6OW9NTDZ2VjVFM25kRERlQlZMWTN5aXF6UQ?oc=5>) 

---

📌 **Apple App Store 發現冒充 Meta Muse 的偽應用程式，可能導致 Facebook 帳戶被盜**

一款偽裝成「Meta Muse」的詐騙應用程式已出現在 Apple App Store；安裝該應用程式的使用者可能面臨 Facebook 帳戶遭入侵的風險。

**參考來源:** [冒牌Meta Muse應用程式上架蘋果App Store，若用戶不慎安裝恐導致臉書帳號遭竊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5JdkRWTGtZTlc5eC1IaHR6c1pVTFhDT19jS2V5OXBrcG5DWkRIOGpnSFdMZUNyWnRpamowSXNXcmNoNzU3VVBCR1pCbkxFUQ?oc=5>) 

---

📌 **GitLab 支援後量子 SSH 金鑰用於開發者身份驗證與程式碼簽章**

iThome 報導 GitLab 現在支援後量子 SSH 金鑰，開發者可使用該金鑰進行身份驗證與程式碼簽章。

**參考來源:** [GitLab支援後量子SSH金鑰，開發者可用於身分驗證及程式碼簽章 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1GTFlOWVR5Zkl5ZlFENlJjZXR6TVIxUkFxYUFHUXQtZG5CQ3JfbmhlX0VETFB1ZmNDR19vdDdoZjNOalliNno3RjRDY1VkZw?oc=5>) 

---

📌 **警方查扣 300 萬歐元並中斷 Akira 駭客集團的 300 部伺服器與網域**

Xakep.ru 報導警方查扣 300 萬歐元，並中斷與 Akira 駭客集團關聯的 300 部伺服器與網域之運作。

**參考來源:** [Полиция изъяла 3 млн евро и нарушила работу 300 серверов и доменов хак-группы Akira](<https://xakep.ru/2026/12/21/dystopia-akira>) 

---

📌 **AI 駭客開始自主規劃攻擊；Acalvio ShadowPlex 以欺騙陷阱對抗 ARTEX**

iThome 報導 AI 攻擊者開始自主規劃攻擊，而 Acalvio ShadowPlex 利用欺騙方式對抗 ARTEX，誘導 AI 攻擊代理進入陷阱並提早將其曝光。

**參考來源:** [AI 駭客開始自主規劃攻擊！Acalvio ShadowPlex 以「欺敵誘捕」反制ARTEX，讓 AI 攻擊代理人誤入陷阱、提早暴露行蹤 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE96eEV3b0RhT2g1dkFId0I1TEJ1SGw3WUpFRW5WemswS2FUbU54X09CakpQa1l1Ym9oaE94VXFDNV9vOVF4ZEExQzM4WQ?oc=5>) 

---

📌 **高權限雲端憑證外洩引發疑慮？三大主要公有雲的雲端身分驗證問題 - iThome**

iThome 報導指出，三大主要公有雲發生高權限雲端憑證外洩之疑慮，突顯了雲端身分驗證安全所面臨的風險。

**參考來源:** [高權限雲端憑證外洩釀禍？跨三大公有雲的雲端認證 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE4tZGdKaG0tRElYeTZ4NjJzVTdLOU4wT0lBbVItQWwybWtnWVhmNkRmc1dYcXhiYkFFUG95Y3ZqdldCUTZ6bXJuOWZRSQ?oc=5>) 

---

📌 **資安治理平台供應商 Vanta 收購 Pillar Security，強化 AI Agent 安全測試與執行時保護能力 - iThome**

iThome 報導，Vanta 已完成對 Pillar Security 的收購，旨在強化 AI Agent 的安全測試與執行時（runtime）保護能力。

**參考來源:** [資安治理平臺業者Vanta併購Pillar Security，強化AI代理安全測試與執行階段防護能力 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE03R083cU1TakdrdlF6VDNNMElxVTF3TmNVUm1pTDU5WjVfcGRtV2FjRVJ5SkFCTXdOaldmb1VBUzYzOXNYTWpqQndINUpNdw?oc=5>) 

---

📌 **南韓擴大軟體供應鏈安全工作，協助醫療、汽車、國防等產業因應國際法規要求 - iThome**

iThome 報導，南韓正擴大軟體供應鏈安全工作，以協助醫療、汽車、國防及其他產業符合國際法規要求。

**參考來源:** [韓國擴大推動軟體供應鏈資安，協助醫療、汽車、國防等產業因應國際監管要求 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9WOUJoeHpHSG1OU180NXNuRXUwenhKRFREcXZyNGhGOXFfdlR1YTNvNVBVVFkyb2s2Q0dFLXJiOXlNRk16am81M3BXVVlRZw?oc=5>) 

---

📌 **台灣 30 天內面臨 3300 萬次網路攻擊；Fortinet 說明 2026 年四大安全威脅轉變**

iThome 報導，根據 Fortinet，台灣在 30 天內經歷 3300 萬次網路攻擊，而 Fortinet 指出 2026 年四大安全威脅趨勢。

**參考來源:** [臺灣30天內面臨3,300萬次網路攻擊，Fortinet點出2026年4大資安威脅變局 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1CUS1fWjFFcldZWlZHbTRPTlhYemtYM094QW96VlBvUTNBLUo5cldLQV9XNkgwb09ibFVpUUdBZVBqeGhUbVVTSVJ3dkZsQQ?oc=5>) 

---

📌 **硬體與半導體漏洞管理面臨挑戰；美國 NIST 討論 CPE 3.0，檢視 CVSS 適用性，並強化 HBOM 自動生成需求**

iThome 報導，在硬體與半導體漏洞管理面臨挑戰之際，NIST 正在討論 CPE 3.0、檢視 CVSS 適用性，並需強化 HBOM 自動生成能力。

**參考來源:** [硬體及半導體漏洞管理面臨挑戰，美國NIST研議CPE 3.0、檢視CVSS適用性，HBOM自動產生能力待強化 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5PN0RMdU5xcVRpbUFSTHd0MUN1SDd6TFFUVWIzTXVJVHZ0eVBSREhKSHgwWERqQ3JydTJtTnVKQlZHY3REY2ZQNGdDbEhfQQ?oc=5>) 

---

📌 **Pillar Security**

iThome 發表標題為 Pillar Security 的報導。

**參考來源:** [Pillar Security - iThome](<https://news.google.com/rss/articles/CBMiWkFVX3lxTFA5dFBFVVNxdzJMQ0tWZU50MUVjbnJUdzRYN3gyNXZnZWxmTWZ3N1E2N3FMSE04QTV4cjlHd1BTTXNUOGR0YUNCMVRxenU2ckNrNnNEQ1M2RHNidw?oc=5>) 

---

📌 **Network boundary equipment - iThome**

iThome報導網路邊界設備。RSS僅標題來源，完整內容不可得。

**參考來源:** [網路邊界設備 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxOOTR0a2NpTWpnd2FkN3V0LUZ2TzF0b2ZKamhRbmJkamk3Y3YwRE5TLWR2R2R1YmNLTGVYWHV6dmwxWXNIdWE0UDZnUTZlaU5VTWFUZDcxZHl3OFA5dXpidEcxU0ZDWjRZdGY2X0lWQkIyVURPTXQ0NTFBSG1yUGZZNXVMX01hMUtHNll2bGx3?oc=5>) 

---

📌 **Rattle - iThome**

iThome報導Rattle。RSS僅標題來源，完整內容不可得。

**參考來源:** [Rattle - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9aTjhEZ1VsMUFYa0xldlF4RUNJamQ3UHBuT19nNDFJNjBlUkVkd1FaNGpUa1czQ2Q2N3BsZGVpS3ZOYWNia1RTSTZKYlBXQQ?oc=5>) 

---

📌 **JVN: mackerel-agent存取限制漏洞**

JVN報導mackerel-agent存在存取限制漏洞。RSS僅標題來源，完整內容不可得。

**參考來源:** [JVN: mackerel-agentにおけるアクセス制限不備の脆弱性](<https://jvn.jp/vu/JVNVU96673373>) 

---

📌 **AWS 增強雲端帳戶自動化管理並新增 Terraform 供應鏈安全控管**

iThome 報導 AWS 已強化雲端帳戶自動化管理，並增加 Terraform 供應鏈安全控管。

**參考來源:** [AWS強化雲端帳號自動化管理，新增Terraform供應鏈安全控管 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1NQnFxdmU5cnZ1bU45Q2FSUTF3cHdvNWFmcGVzWV9oY0g2aHJKWFM1UjZLbUxqYnF4VzVQUjJ0Qy1Bb1o3RDRZcnQ4RWlpQQ?oc=5>) 

---

📌 **俄羅斯方塊化身新型防駭陷阱，安全測試使 AI 攻擊延遲近 47 分鐘**

一則安全測試報導指出，俄羅斯方塊被用作防禦陷阱，延遲了 AI 攻擊近 47 分鐘。

**參考來源:** [俄羅斯方塊成防駭新陷阱 資安實測拖延AI攻擊近47分鐘 - 蕃新聞](<https://news.google.com/rss/articles/CBMiUkFVX3lxTE1MZVBoTmtpLWU5bG5UY0l6OXJfUlZvWDNWWWFhZktYWi0xc3JMa1I1OFBGa1VTaHJ2Mjh2YVNrS3ZHSXE5a01fU3hOdUFuNGNhdkE?oc=5>) 

---

📌 **資訊與通訊安全網路月報**

iThome 發布資訊與通訊安全網路月報。

**參考來源:** [資通安全網路月報 - iThome](<https://news.google.com/rss/articles/CBMipgFBVV95cUxPRmRLN0F2cVduTGJielltR0V0a2x5YkhVeFRRODhuMDlfWVZPNm55V3Rhbnd6SHJIdFd6RVhUdWktaTdDaFZBOG5NOTBjeHB2S0lQNllKRmVZeVJNYTNvWmtjLUh5b3JDajFiaXVQaVFYMTBINTN5WnNXOXBLdUE5SktZemhveGJKdjNiQ1JYSEEzWUdyMGx0cW9BYjlLcG1OTl9aMDBB?oc=5>) 

---

📌 **Hitachi 磁碟陣列系統安全資訊**

JVN/JVN iPedia 在公告 JVNDB-2026-049018 中揭露 Hitachi 磁碟陣列系統的安全資訊。

**參考來源:** [Security information for Hitachi Disk Array Systems](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049018.html>) 

---

📌 **Hitachi 磁碟陣列系統安全資訊**

JVN/JVN iPedia 在公告 JVNDB-2026-049019 中揭露 Hitachi 磁碟陣列系統的安全資訊。

**參考來源:** [Security information for Hitachi Disk Array Systems](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049019.html>) 

---

📌 **Hitachi Virtual Storage Platform One SDS Block 安全資訊**

JVN/JVN iPedia 在公告 JVNDB-2026-049021 中揭露 Hitachi Virtual Storage Platform One SDS Block 的安全資訊。

**參考來源:** [Security information for Hitachi Virtual Storage Platform One SDS Block](<https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-049021.html>) 

---

📌 **JPCERT/CC 將 SEI CERT 安全編碼標準日文版遷移至 GitHub**

JPCERT/CC 宣布已將 SEI CERT 安全編碼標準日文版遷移至 GitHub，從其網站遷至新網站 jpcertcc.github.io/secure-coding-standards-ja/。該標準涵蓋 C、C++、Java、Perl、Android 與 Fortran，提供不符合標準的程式碼範例、符合標準的解決方案以及相關漏洞案例，協助開發人員避免導致漏洞的編碼錯誤。既有頁面將重新導向至新位置，JPCERT/CC 歡迎透過 GitHub Issues 提供意見、糾正與提交 pull requests。

**參考來源:** [お知らせ：JPCERT/CC Eyes「SEI CERT Secure Coding Standards日本語版のGitHub移行」](<https://blogs.jpcert.or.jp/ja/2026/12/sei-cert-secure-coding-standards-ja-github.html>) 

---

📌 **Meta 開放 Muse 即時語音模型，聲音評分追平 Gemini 4 Live 且成本降低 66% - iThome**

iThome 報導 Meta 已釋出其 Muse 即時語音模型，據稱在聲音評分評量上與 Gemini 4 Live 相當，並降低 66% 成本。

**參考來源:** [Meta開放Muse即時語音模型，語音評測與Gemini 4 Live同分且成本低66% - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE90cFVmeFBtVlBIM3VXTktuVlQ4eURYazg0T2RMWGNEc3NHZlBwUzZiZFE2bGlyQXpRU3NsamNyakkwS0N2dUZTYUtGZGg2dw?oc=5>) 

---

📌 **Meta 釋出本地模型 Muse Glimmer 1.5，性能可與數百億參數模型相當 - iThome**

iThome 報導 Meta 已發布 Muse Glimmer 1.5 本地模型，據稱其性能可與數百億參數模型相當。

**參考來源:** [Meta發表本地端模型Muse Glimmer 1.5，效能媲美數千億參數模型 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9rZnBoc2k5ZUhYaDlIV2k0anVJVXhuWkVWSFh2b0RxS05TYkc5WHAtdlZ5YXE2V0F4bE0ycjlQaDNwZTRfaE53XzhyZFlNQQ?oc=5>) 

---

📌 **Rune**

Rune 已被 iThome 報告列為報導對象。

**參考來源:** [Rune - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5DWlRhdTBLVkpqd0c3QUNJVlVaZFV0QXlYdDIwY0RIODRTQUpCV3FNNUY0ekJwM2x0aFphZENYeU9kZ2FHYzNuOW1yRQ?oc=5>) 

---

📌 **Perplexity 推出跨模型程式設計代理，以競爭 GitHub Copilot 和 Cursor**

Perplexity 推出新的跨模型程式設計代理，目標是搶佔 GitHub Copilot 與 Cursor 等現有工具的市場份額。

**參考來源:** [Perplexity推出跨模型程式設計代理人，搶攻GitHub Copilot及Cursor市場 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBUSGFXclBfTDBoNFNZWE9sdFR2YkxETXFGUFJJUnlMWFAzX0JPLXJGdVRGT3pSVmZ1SDllNUxRdFZUZE1xUFdpUXpOYmhIdw?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261221-1-1797873854153 -->
