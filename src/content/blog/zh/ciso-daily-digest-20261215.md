---
title: "CISO 每日摘要：自傳播蠕蟲利用關鍵 ASP.NET 遠端程式執行漏洞感染 Microsoft IIS 伺服器 (20261215)"
description: "名為 NemesIIS Autohunt 的自傳播蠕蟲正在積極利用 Microsoft ASP.NET/IIS 中的關鍵未經驗證遠端程式執行漏洞 CVE-2026-142748，相關的 AI 代理驅動行動正在全球面向網際網路的伺服器上部署 Web Shell、勒索軟體、憑證竊取程式、加密幣挖礦程式與 EDR 殺手工具。Huntress 報告指出，截至 2026 年 12 月 12 日，至少有 3,395 部伺服器受到影響，涉及約 3,066 個組織，而 Previdian 則計算出超過 289,100 次利用嘗試，來自 76 個國家的 3,647 個攻擊者 IP。"
pubDate: 2026-12-15
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 自傳播蠕蟲利用關鍵 ASP.NET 遠端程式執行漏洞感染 Microsoft IIS 伺服器

ESET 揭露 NemesIIS Autohunt，這是一種自傳播蠕蟲，利用關鍵的 CVE-2026-142748 未經驗證遠端程式執行漏洞，該漏洞存在於 Microsoft ASP.NET/IIS。蠕蟲會自主選擇目標國家，下載 IP 區域名單，並掃描 80 和 443 埠來識別並入侵易受攻擊的 IIS 伺服器，隨後下載後續惡意程式。這段程式碼看似由說中文的作者編寫，已廣泛使用，觀測到來自 76 個國家、3,647 個攻擊者 IP 的超過 289,100 次利用嘗試，並伴隨使用 ARTEX 與其他 AI 代理框架的獨立行動，在全球伺服器上部署 Web Shell、勒索軟體、憑證竊取程式、加密幣挖礦程式與 EDR 殺手工具。

### 📌對 CISO 的影響

- **立即修補並重新啟動面向網際網路的 IIS/ASP.NET 伺服器 —** 針對 CVE-2026-142748 與 CVE-2026-105519 套用 2026 年 12 月的 Microsoft 更新，優先處理面向網際網路且對業務至關重要的系統，並補丁後執行完整系統重新啟動，因為僅重新啟動 IIS 或回收應用程式集區並不足夠。
- **搜尋 Web Shell 並輪換受損的認證 —** 保存 IIS 要求與端點記錄，稽核 Temporary ASP.NET Files 中的 Web Shell 與可疑 ASPX/DLL 檔案，調查 machineKey 與 web.config 的存取情形，並在懷疑受損時輪換認證與加密金鑰，因為金鑰竊取可能允許在修補後仍執行程式碼。
- **監控 AI 代理自動化與橫向移動 —** 預期將出現使用主體性攻擊框架的更快速、更具適應性攻擊浪潮；加強探索指令、憑證竊取、異常 w3wp.exe 產生的處理程式、隱藏系統管理員帳戶、RDP/WinRM 啟用，以及從受損 IIS 主機進行橫向移動的偵測能力。

**參考來源:** [Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers](<https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html>)

---

## 本週活躍威脅

📌 **JPCERT/CC 關於 .NET Framework 遠端程式執行漏洞 CVE-2026-142748 的通報（更新）**

JPCERT/CC 發出 JPCERT-AT-2026-0039 通報，警示 CVE-2026-142748 允許在啟用 ASP.NET 的環境中進行未經驗證的遠端程式執行，影響 Windows 與 Windows Server 上的 .NET Framework 3.5 至 4.8.1 版本，Microsoft Exchange Server 與 SharePoint Server 亦可能受到影響。通報指出，自 2026 年 12 月 9 日公開證明程式碼出現以來，利用行動迅速擴散，包括部署 Web Shell、竊取 machineKey、勒索軟體嘗試以及濫用 AI 代理攻擊框架，日本國內組織已回報觀測到利用嘗試或懷疑受損。Microsoft 於 2026 年 12 月 10 日針對 CVE-2026-105519 發布相關頻外更新；目前未確認兩項漏洞之間存在任何關聯。JPCERT/CC 促請儘速套用 .NET Framework 安全性更新，修補後執行完整系統重新啟動，並進行存取限制、WAF 規則部署，以及使用記錄、處理程式歷程、檔案變更與憑證竊取指標進行受損調查。

**參考來源:** [注意喚起: .NET Frameworkにおけるリモートコード実行が可能な脆弱性（CVE-2026-142748）に関する注意喚起  \(更新\)](<https://www.jpcert.or.jp/at/2026/at260039.html>) 

---

📌 **Microsoft 365 漏洞讓攻擊者冒充超過 100 個品牌並繞過電子郵件驗證**

Guardio 揭露 SoftSeal 詐騙活動，該活動自 2026 年 10 月起活躍，攻擊者利用惡意的 Microsoft 365 租用者與 Exchange Online Protection 增強篩選特性，發送數千萬封完全通過驗證的電子郵件，冒充超過 100 個品牌，包括 GitHub、Cisco、Accenture、Hilton、American Airlines 與 UBS；儘管被冒充品牌已正確設定驗證，這些訊息仍通過 SPF、DMARC 與 ARC 檢查。Microsoft 在 11 月 9 日獲負責任揭露後，於 2026 年 12 月 6 日針對 Microsoft Defender for Office 365 發布頻外修補程式，並部署全球性遏制規則，導致符合條件的訊息驗證失敗，同時聲明沒有證據顯示客戶租用者、信箱或資料遭到未經授權的存取。

**參考來源:** [Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication](<https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html>) 

---

📌 **美國政府機構遭受 AI 驅動的 NemesIIS 攻擊**

Dark Reading 報導，一名對手利用 Microsoft IIS 中的 NemesIIS 漏洞，入侵數十家美國聯邦、州和地方政府機構的網頁伺服器，部署受密碼保護的 Web 殼，並在大約三分之一受影響主機上取得系統層級控制權。SOCRadar 觀察到 12 月 9 日至 11 日的活動，在約 96 家組織中確認程式碼執行，並在約 78 個組織的超過 90 台伺服器上發現 Web 殼。攻擊者從部分伺服器竊取 ASP.NET 機器金鑰與組態密碼，但 SOCRadar 並未發現使用這些密碼進行橫向移動或 Active Directory 存取的登錄證據。Microsoft 將 NemesIIS（追蹤為 CVE-2026-142748）評級為 CVSS 9.8，並在 12 月 Patch Tuesday 更新中發布修補程式；CISA 將其加入已知被利用漏洞目錄，並設定 12 月 12 日的聯邦修復截止日期。此外，Huntress 到 12 月 10 日止識別約 2,945 個組織中共有 3,247 台受影響伺服器，觀察到包括 Web 殼、加密幣挖礦程式與其他攻擊工具的攻擊後活動。SOCRadar 還發現一場更廣泛的活動，涉及 56 個國家的 532 台面向網際網路的 IIS 伺服器上的 .NET 記憶體驻留載入器，至少有 23 個組織內部網路被滲透，受害者包括三家美國聯邦平民機構、一家聯邦資訊科技與國防承包商、一家美國市政機構、製藥公司與外國政府實體。

**參考來源:** [US Government Agencies Hit by AI-Driven NemesIIS Attacks](<https://www.darkreading.com/cyberattacks-data-breaches/us-government-agencies-hit-nemesiis-attacks>) 

---

📌 **警方在 Akira 勒索軟體取締行動中扣押超過 300 台伺服器與網域及 300 萬歐元**

The Hacker News 報導，一項名為 Dystopia 的國際執法行動，於 2026 年 12 月 9 日在 Akira 勒索軟體基礎設施取締行動中，扣押超過 300 台伺服器與網域，以及 300 萬歐元的加密貨幣與法幣。當局根據瑞士當局的請求，在羅馬尼亞逮捕了一名 25 歲的烏克蘭公民，並獲得芬蘭、法國、德國、義大利、日本、荷蘭、波蘭、羅馬尼亞、瑞典、瑞士、英國與美國當局的支持，以及私人夥伴 Bitdefender、Intel 471、Group-IB 與 Qintel 的協助。美國司法部（DOJ）認定美國至少有 1,830 次確認的 Akira 攻擊，主要針對學區、醫院、金融機構與關鍵基礎設施，並表示 FBI 警告了超過 1,000 個潛在受害者，讓數十個組織避免被加密。Akira 被 Europol 描述為以俄羅斯為基地，由前 Conti 領導人主導，自 2023 年 3 月以來已與 12,000 家受害企業相關聯，並估計在全球勒索 3.55 億歐元，其中自 2025 年 9 月以來共 2.24 億歐元。

**參考來源:** [Police Seize Over 300 Servers and Domains, €3 Million in Akira Ransomware Takedown](<https://thehackernews.com/2026/12/police-seize-over-300-servers-and.html>) 

---

📌 **ICS 惡意軟體 TurnTag 用於攻擊多國關鍵基礎設施，超過 2,000 個 PLC 被入侵**

iThome 透過 RSS 標題報導，名為 TurnTag 的 ICS 惡意軟體已被用於攻擊多國關鍵基礎設施，入侵超過 2,000 個 PLC。可用的原始文本中未提供進一步細節。

**參考來源:** [工控惡意軟體TurnTag被用於攻擊多國關鍵基礎設施，逾2,000臺PLC遭攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE91eFlJMEktRFJtVDlMOTFkMW00T0Zya28wYjc4QnJaYTJIREdMU2szblVwQ1lGbnFzMU5sa1hYRVA0R3ozZmo0SVNGdFRsZw?oc=5>) 

---

📌 **Fortinet 解釋 NSA 指南：企業應立即轉向後量子密碼學**

Fortinet 分析了美國國家安全局最新的安全指南，強調企業應立即開始轉向後量子密碼學。來源報導為 RSS 標題，未提供額外正文。

**參考來源:** [Fortinet解析美國國安局（NSA）最新資安指引：企業立即轉向後量子密碼學（PQC）的關鍵重點 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFB0Ynh1SFg0VEM1V1dyUy05T1BEN0pDc25KMjgtd3A2ZUVhVzBiYS1SVHhTRjByVE5iWnZmWUg2dFZQTkpyNjRwRE1Iaw?oc=5>) 

---

📌 **中文駭客利用 AI 代理人竊取機密與金錢，台灣成為全球最受攻擊目標**

中文威脅行為者利用 AI 代理人竊取機密與金錢，台灣組織受攻擊程度在全球最高。來源報導為 RSS 標題，未提供額外正文。

**參考來源:** [操中文駭客以AI代理人竊密、掠財，臺灣遭鎖定組織全球最多 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5BLTBxRmJhSXdZTzhnSE5zTEhSZS0wZTJ1dDMyeFJidkE1TllwTm1Ed0pJaHlhbWpoeS1CNzFyLXZQOGtkanBGMC1pNjVJZw?oc=5>) 

---

📌 **19 款惡意 Firefox 擴充功能針對企業銀行密碼、Cookie 及一次性代碼**

研究人員發現 19 款惡意 Firefox 擴充功能，旨在竊取巴西銀行企業客戶的銀行憑證，這些擴充功能托管於 Mozilla 官方擴充功能網站，偽裝成診斷工具。從 2026 年 2 月 11 日至 12 月 7 日期間，透過 19 個拋棄式開發者帳號發布 89 個公開版本，擴充功能平均每日有 53 位使用者，並從登入請求嗅探器演進為遠端控制的瀏覽器中間人木馬。功能包括透過全螢幕 HTML 疊加層收集網路銀行憑證、階段 Cookie、localStorage、sessionStorage 及一次性代碼，每 1.5 秒輪詢遠端命令伺服器一次，且無需確認即可自行卸載。活動使用 53 個輪替的命令與控制網域分佈於 89 個建置版本，基礎設施早於首個擴充功能上架日期 36 天，且無已知威脅行為者重疊。葡萄牙語程式碼註解與攻擊目標顯示為以巴西為目標的葡萄牙語使用者行為者。該銀行報導，犯罪分子透過電郵、簡訊、WhatsApp 或電話假扮支援人員聯繫目標，誘使其安裝惡意軟體或瀏覽器擴充功能。

**參考來源:** [19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies, and One-Time Codes](<https://thehackernews.com/2026/12/19-malicious-firefox-extensions-target.html>) 

---

📌 **2026 年網路威脅趨勢：所有 SOC 於 2027 年不可忽視**

ANY.RUN 的 2026 年威脅報告，基於 590 萬次沙箱分析，顯示 EvilTokens 與 Forg365 佔 Q4 網路釣魚偵測的 38.8%，其中 EvilTokens 使用裝置代碼流程繞過靜態 URL 檢查。載入器超越資訊竊取惡意軟體，佔惡意軟體偵測的 41.5%，由 DonutLoader 從 85 次激增至 2,519 次偵測。認證情報竊取佔攻擊目標的 41%，初始妥協超過倍增至 24.2%。根憑證安裝子技術偵測從 18.9% 上升至 48.16%。惡意 AI 安裝程式（例如惡意 Claude 套件）在執行合法軟體的同時竊取瀏覽器數據。產業分析凸顯銀行業金融詐騙、政府監控以及物流業載入器主導。SOC 優先事項包括行為化網路釣魚分類、載入器後續執行追蹤，以及更快確定範圍。

**參考來源:** [2026 Cyber Threat Trends No SOC Can Afford to Ignore in 2027](<https://thehackernews.com/2026/12/2026-cyber-threat-trends-no-soc-can.html>) 

---

📌 **德州涉嫌恐怖分子向聊天機器人透露計劃攻擊猶太教堂，於 AI 公司舉報後被捕**

根據《猶太紀事報》報導，一名德州嫌疑人因 AI 公司舉報聊天機器人對話而被捕，該對話中該個人討論攻擊猶太教堂的計劃。當局根據舉報行動，但報告未詳述具體 AI 平台、披露意圖的精確性質，或警示後的調查步驟。

**參考來源:** [Texas terror suspect who ‘told chatbot about planned synagogue attack’ arrested after tip-off from AI firm - The Jewish Chronicle](<https://news.google.com/rss/articles/CBMimwFBVV95cUxOM25MZVBzNy1OYU1xcGdBNzE0Z0hmWVRydGozUXdSdFRMUV8zRlRJMEttTWJNaEpPeHNaVzk1V2NFVlVaNjcweDhNZnZSYWl5c1ZsLUt0dnR6MGNCR1p0c1VCaU8zODdGLWE1c2xXMXFxYmtQWmxtb21mU0lNMC16UHZ3eHV4RFJUR0lrbS13N3gwM24tN0hOS1NrZw?oc=5>) 

---

📌 **數百個模仿熱門 Windows 應用程式的惡意儲存庫發現於 GitHub**

根據 Xakep.ru 報導，研究人員發現數百個模仿知名 Windows 應用程式的惡意 GitHub 儲存庫。報告未指明總數、合法應用程式名稱、涉及的惡意軟體家族，或任何觀察到的受害者影響。

**參考來源:** [На GitHub нашли сотни вредоносных репозиториев, имитирующих популярные приложения для Windows](<https://xakep.ru/2026/12/14/github-win-malware>) 

---

📌 **StormBamboo 利用尼泊爾災害對藏人進行網路釣魚攻擊**

與中國相關的威脅組織利用尼泊爾與西藏致命洪災，透過寄送網路釣魚郵件向藏人目標部署一套惡意程式鏈，最終連接至 Sliver C2。一項供應鏈攻擊修改了 Mailbird 電子郵件客戶端安裝程式與更新套件，以取得 Windows 系統存取權。相關報導提到 Shai-Hulud 針對超過 400 個儲存庫與 50 個 GitHub 帳戶中的 AI 代理程式設定檔進行攻擊，Microsoft IIS 漏洞曾在數以千計攻擊中被利用，以及 GitHub 關閉了一個被利用的公共儲存庫工作流程漏洞。

**參考來源:** [StormBamboo Uses Nepali Disaster to Phish Tibetans](<https://www.darkreading.com/cyberattacks-data-breaches/stormbamboo-nepali-disaster-phish-tibetans>) 

---

📌 **第三方支付平台 Apexx 遭駭，影響 Ryanair、Jet2 與 Virgin Atlantic 客戶資料 - iThome**

iThome 報導，第三方支付平台 Apexx 遭到入侵，影響 Ryanair、Jet2 與 Virgin Atlantic 的客戶資料。

**參考來源:** [第三方支付平臺Apexx遭駭，波及Ryanair、Jet2及維珍大西洋航空客戶資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1Qc1lCdGMzOVhDbEk1ckVScVA4Wm1MRnBaWm9xaDVQNGlBZmUzb1puM0lBWmg1bENoM1pxSmFDWl9ici00dWJRaVpETEJndw?oc=5>) 

---

📌 **12 國共同查扣超過 300 部 Akira 勒索軟體伺服器與網域，以及 300 萬歐元資金 - iThome**

iThome 報導，12 個國家共同查扣 Akira 勒索軟體使用的超過 300 部伺服器與網域，以及 300 萬歐元資金。

**參考來源:** [12國聯手查扣勒索軟體集團Akira逾300個伺服器與網域、300萬歐元資金 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0wdUk2LW1TeU1xNHByXzNYbmdTbUxoSFpuQk01cGhJNVhCSlowRzF2Zm1qWms2QWVzLWpPaWZ6cjVwa2tXU0N2Q1djWFhWZw?oc=5>) 

---

📌 **Microsoft 披露駭客針對 IIS 伺服器發動攻擊，NemesIIS 之外再遭利用另一個零日漏洞**

iThome 報導，Microsoft 披露針對 IIS 伺服器的攻擊，駭客利用 NemesIIS 以及一個額外的零日漏洞。

**參考來源:** [微軟揭露駭客鎖定IIS伺服器發動攻擊，NemesIIS之外還有另一個零時差漏洞也遭利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9POFMtUHBYMm0tNHhFaTRvc09SbWJiSHhhTEVQUUpmQnJpc3ZKd2tPZ0tBUTNSTS1kMmp6YUxfMkFtTVpkTnRoc21seXNyZw?oc=5>) 

---

📌 **懷疑 AI 代理利用 Citrix NetScaler 重大漏洞，六小時內竊取設定檔**

The Hacker News 報導，Defused Cyber 偵測到可疑 AI 或代理式威脅行為者，從輪換 IP 位址利用 Citrix NetScaler 重大漏洞 CVE-2026-141110，持續六小時，進行偵察、設定檔竊取、出口測試、綁定殼程以及篡改；該未經驗證的漏洞需要存取 NetScaler SVM 管理介面，且已在最新的 NetScaler ADC、Gateway、SVM 和 FIPS 版本中修補。

**參考來源:** [Suspected AI Agent Exploits Critical Citrix NetScaler Flaw, Steals Configs in Six-Hour Attack](<https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html>) 

---

📌 **Shai-Hulud 回歸，這次瞄準 AI 代理**

Dark Reading 報導，Air Security 研究人員發現 AI Hulud 變種，這是 Shai-Hulud 供應鏈蠕蟲，透過在遭入侵的 GitHub 儲存庫中中毒 Claude Code、Gemini CLI、Cursor 和 VS Code 設定檔，瞄準 AI 編碼代理，影響超過 400 個儲存庫、約 50 個遭劫持的帳戶，其中 12 月 7 日的 44 分鐘爆發期影響了 345 個儲存庫。

**參考來源:** [Shai-Hulud Returns, This Time Targeting AI Agents](<https://www.darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents>) 

---

📌 **澳洲州政府遭四起安全事件；塔州總理籲全國協調應對**

iThome報導，兩個澳洲州政府相繼遭遇四起網路安全事件，塔斯曼尼亞州總理呼籲全國協調應對事件。

**參考來源:** [澳洲兩州政府接連爆發4起資安事件，塔斯馬尼亞州長籲全國協調應變 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBkVFJTTnRlOEZEUkQ2cE9SREl4YlItQkh5WG1sdS1NLXB6d2MwQktYVE9kSWRUc2lzWHNzbHYtQV94Q1R1dkk2N25xeGdOdw?oc=5>) 

---

📌 **ESET預測2027年安全趨勢：AI擴大網路攻擊規模，威脅或波及基礎服務**

iThome報導ESET的2027年網路安全展望，警告AI驅動的攻擊擴大可能威脅關鍵民生服務。

**參考來源:** [ESET揭2027年資安趨勢：AI擴大網路攻擊規模，威脅可能波及民生必要服務 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5SMFI3Q0xMeEtPaUNqSkVUbmoyMEwxT1NsSGoyb0p1ckNaazZOWGtYT2tHREpQbFo4aVRpT0lLejZyNnU5c0htVk15TFNuZw?oc=5>) 

---

📌 **Samba修補關鍵SMB權限漏洞；未修補系統可能讓攻擊者偽裝成其他使用者存取檔案**

iThome報導，Samba已修補一個關鍵的SMB權限漏洞，若未修補，可能允許攻擊者偽裝成其他使用者並存取檔案。

**參考來源:** [Samba修補SMB重大權限漏洞，若未更新可能導致攻擊者冒用其他使用者身分存取檔案 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9BclcwZDRvYTRVOXQ1M2pPcXZaR0tWNnNUNUxCV2ZSakpiTzNVdG9oWFZwWDY5dWZwbHUzMC1kSVFDNmJZMUJITmVGUjlXdw?oc=5>) 

---

📌 **美國德勤據報遭駭；員工薪資與銀行帳戶細節可能遭竊 - iThome**

iThome 報導，美國德勤遭駭，員工薪資、銀行帳號及其他資料可能遭竊。

**參考來源:** [美國德勤遭駭，員工薪資、銀行帳號等資料疑遭竊取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1YVXh5QV9id0lMc0tqcEkwOGt4blNLY1ZzYnROb1V6VGp3a2RuV3lQc1VVVnFQOHhGMVNUbHdJenVvYW5adGtiSEtiOXNiZw?oc=5>) 

---

📌 **Vite 漏洞快速遭武器化；攻擊者針對 AI 憑證與雲端金鑰植入後門 - iThome**

iThome 報導，攻擊者迅速將一個 Vite 漏洞武器化，針對 AI 憑證與雲端金鑰以植入後門。

**參考來源:** [Vite漏洞遭駭客迅速武器化，攻擊者鎖定AI憑證與雲端金鑰植入後門 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBKcHpYMFVicE0xN1lUTWVEVkNUc1k0Wm1HSF9aSjdyNk5QRWRHZ2lzX3diUmtRWTlEOWljMWpfQlcyTVJ0NjhwSlYyVks2dw?oc=5>) 

---

📌 **Vite 被用於散佈後門程式；已出現兩波攻擊 - iThome**

iThome 報導，Vite 被用於散佈後門程式，迄今已觀測到兩波攻擊。

**參考來源:** [Vite被用於散布後門程式，迄今已出現兩波攻擊活動 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE96NnlqaWt3OUdzdVFsSVNOQVYyMk5YQ3d1dmdtanN5U1JPcU91OFZ0NGZWdHRudmt3d2kzZDA5S09hS1dOanRTMEFKM2Rtdw?oc=5>) 

---

📌 **Paoling Fujin 資訊系統遭攻擊，部分檔案無法使用**

iThome 報導，Paoling Fujin 的資訊系統遭受攻擊，導致部分檔案無法使用。

**參考來源:** [寶齡富錦資訊系統遭攻擊，部分檔案無法使用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1IYVlHNzlDaXJ3UF9JVWE5cENjZ3FmRG1BaENpbDF0RjcxeWJacmVGVmRCVlFoT0tfcDBKMlpGbjQwRFdjVGt4T1pENnZEQQ?oc=5>) 

---

📌 **醫院遭受網路攻擊不宜僅依賴 IT 恢復；衛生福利部發布三大安全指引，規定醫院全院性回應與復原機制**

iThome 報導，台灣衛生福利部已發布三項主要網路安全指引，供醫院在遭受網路攻擊後進行全院性緊急回應與復原。

**參考來源:** [醫院遭駭不能只靠IT搶救！衛福部發布3大資安指引，揭全院應變及復原機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9uQmlKNXJSUGVSTDExaDM4blZDNVNuMnhSUWlwVkVmTXVCYlBhX18ycDdSUlVEdXM4VWUyUFJTYVlaTUFEWGkyRXBha3RuQQ?oc=5>) 

---

📌 **駭客利用 AI 代理框架發動供應鏈攻擊，數百家公司受害**

iThome 報導，駭客利用 AI 代理框架發動供應鏈攻擊，影響數百家公司。

**參考來源:** [駭客利用AI代理人框架發動供應鏈攻擊，數百家企業受害 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5vWGQ1cE9QQkJvTTE1YnM3bG5MNGk0akNOWnkxQlc4OVNIQWVnSDl3aXNMT0M3RzEwRFVKX2cwUGlTek84NjBfdW1USTc4Zw?oc=5>) 

---

📌 **日本 SaaS 管理服務 applog 遭駭，影響 261 家公司**

日本 SaaS 管理服務 applog 發生安全入侵，影響 261 家公司。被竊資料包括 API 金鑰與服務整合憑證，共有 8 家公司懷疑後續入侵係由初始妥協所致。

**參考來源:** [日本SaaS管理服務applog遭駭波及261家企業，API金鑰及服務串接帳密遭竊，8家企業通報疑似連鎖入侵 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBzQ1RTbldqX0xvbFpiQzNaREgtZVBENjBGTVhkWGRnR2E0R3JFR3A3S2dqOU94TFV5S0lwX3gzRUpZNDBGNjgxZ0dzT0JFZw?oc=5>) 

---

📌 **高通收購台灣新創 SeeVee，強化眼動追蹤與 XR 創新**

高通已收購台灣新創 SeeVee，旨在提升其在眼動追蹤技術與擴充實境（XR）創新方面的能力。

**參考來源:** [高通收購台灣新創見臻科技，深化眼動追蹤與XR創新技術布局 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1JVzNPZjkzRTVwM1Vud0hINTh1R29ZZUNoT2hRTmZGamZQSUh2N2hsSzh5dHROd3E1aVQwLXF0dXhSejlGUnpMVXJHbw?oc=5>) 

---

📌 **Etherscan 證實伺服器透過微軟產品新漏洞遭入侵**

Etherscan 證實其伺服器遭利用微軟產品中的新漏洞而入侵。

**參考來源:** [Etherscan подтвердил взлом своих серверов через новые уязвимости в продуктах Microsoft](<https://xakep.ru/2026/12/15/etherscan-server-hack>) 

---

📌 **Apple iOS 27.3 帶回 iCloud Private Relay 漏洞，暴露真實 IP 地址**

Apple 在 iOS 27.3 中重新引入了 iCloud Private Relay IP 地址漏洞，研究人員 Talal Haj Bakry 與 Tommy Mysk 認為這是先前在 iOS 26.6.1 與 macOS 26.6.2 修復過之問題的倒退。這個 WebKit 資訊揭露缺陷，編號為 CVE-2026-65352，CVSS 評分為 4.3，可能讓網站透過 WebTransport 判斷使用者的真實 IP 地址，即便已啟用 Private Relay。在官方修補程式發布前，啟用鎖定模式（Lockdown Mode）可停用 WebTransport 並緩解該漏洞。

**參考來源:** [Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses](<https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html>) 

---

📌 **Softnext 籲企業加速 NemesIIS 漏洞修補並強化 MDR 主動防護**

iThome 報導，Softnext 籲企業加速 NemesIIS 漏洞修補並強化 MDR 主動防護，因為該重大漏洞持續影響伺服器。

**參考來源:** [NemesIIS 高危漏洞持續延燒，Softnext 籲企業加速漏洞修補、強化 MDR 主動防護 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9MTG96ZkFHRko2ZFNPQ19ya2xPdXdvUUc5UGdNZk9nWHlDTlBqQm81VGZPZnA2RGJ1TVlXTHU5cGdrc1ZmMFJ3dlQxdw?oc=5>) 

---

📌 **NIST 發布隱私框架 1.1，納入 AI 隱私風險管理並與 CSF 2.0 對齊**

iThome 報導，NIST 已發布隱私框架 1.1，納入 AI 隱私風險管理，並與 NIST 網路安全框架 2.0 對齊。

**參考來源:** [NIST發布隱私框架1.1，納入AI隱私風險管理並銜接CSF 2.0 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBjTHB0dFRUWDVQZDdJZ1BvRndmLU04dDVQczBFbER6NjNIOTJtdTVoT3VHb3RqSlhXc3pENG11UG5vZUs4aEpweFdBREU5UQ?oc=5>) 

---

📌 **Microsoft 修復因主機代理程式異常導致超過 11 小時的重大 Azure 儲存服務中斷**

根據 iThome 報導，Microsoft 已解決了一場大規模 Azure 儲存服務中斷事件，該事件是由主機代理程式（host agent）異常所引起，並導致了超過 11 小時的服務中斷。

**參考來源:** [微軟修復Azure儲存服務大規模故障，主機代理程式異常造成逾11小時中斷 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9Mc1psSERoNV9qYk9DS0UwbE1XbHdrRV8yeDBsSlRLUmI3cTc1ZHo4YTV2dXl3MXBnNEMxUVdHd3pDUW9xeUhQSE9aaXI1QQ?oc=5>) 

---

📌 **資安每日報告，12 月 15 日：企業難以清理無人認領的資產；資安機構敦促建立「誤關機不追責」機制以加速縮減攻擊面**

iThome 報導指出，資安機構正呼籲建立一套「誤關機不追責」機制，以協助企業加速移除無人認領的資產並縮減攻擊面。

**參考來源:** [【資安日報】12月15日，企業無主資產遲遲無法清理！資安院籲建立「誤停不究責」機制，加速縮減攻擊面 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9laXMxM1RxV2FhQ1RBTkFhRTY5MXdqWWdjenVCWm9odm1WSHNFRmo0N1luY1c5R3dxeEszLVNCclZUMjBzQkI2RWFkUDN3dw?oc=5>) 

---

📌 **日本電商資安供應商 Akuru 之數據分析系統遭駭，影響帳戶接管與惡意購買防範服務；客戶個人資料可能外洩**

iThome 報導指出，日本電商資安供應商 Akuru 的數據分析系統遭到入侵，影響了帳戶接管與惡意購買防範服務，客戶個人資料可能因此遭到外洩。

**參考來源:** [日本電商資安服務商Akuru資料分析系統遭駭，波及帳號冒用及惡意搶購防範服務，客戶個資恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBCZFhtNV82M2RnSWt1TFhuallndHVHdHZGMHdPQV9VckNsVlcyRkJKOXNSQnZkUjFLLWh5aEcxMVBmb2JSTE1tUTVNSlp1QQ?oc=5>) 

---

📌 **防禦性關機 - iThome**

iThome 報導一起防禦性關機，可用標題未提供進一步細節。

**參考來源:** [防禦性停機 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxQUXZFX3lSYTVMTXpLQ0NCeTJfcmZCRjZkSWoxc1o3ZTVFLW5QUlBLTVhqRW5scmlFNF9OREEzS0ZUbW44VU1EZUtwUkJOS2VHS2xYQTNRUmhXWHd6MXVibTRVYm5yRnZnczRwLWNtNHg3TGJYLUpCYlhYM3k5ZlRtaGxR?oc=5>) 

---

📌 **FIDO Alliance 開發新的 PNPV 電話號碼驗證標準，以密碼學驗證取代 SMS OTP - iThome**

iThome 報導，FIDO Alliance 正在開發名為 PNPV 的新一代電話號碼驗證標準，旨在以密碼學驗證取代 SMS OTP 認證。

**參考來源:** [盼以密碼學證明取代簡訊OTP，FIDO聯盟著手制定新一代門號驗證標準PNPV - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8wQkcxN3NPcWQxZ3ZheHR1Mms5U0h4dHJJTy1VUU9NV2ZXaW9OTHBpbDYxZHpTQVZYdC1HWXhGRkpuVUgwaWR6N0hMb1pVZw?oc=5>) 

---

📌 **QNAP 升級 ADRA NDR X 網路偵測與回應方案，增加第三方交換器支援與行為異常偵測 - iThome**

iThome 報導，QNAP 升級其 ADRA NDR X 方案，支援第三方交換器，並增加行為異常偵測，以強化內部網路安全防護。

**參考來源:** [QNAP 升級 ADRA NDR X 網路偵測與回應方案：支援第三方交換器並新增行為異常偵測，強化內網資安防禦 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1PLUVsN3owdDRzelM3Q3paRTREOTNKODg4ZTRCV0picE05cEFpVlAxaGhTdV96MGRWdFZpY2tISDZORFpJVVc2eEc4MA?oc=5>) 

---

📌 **FIDO Alliance 為 Passkeys 加速後量子密碼學，鑒於 P-256 安全疑慮並強調密碼敏捷性**

iThome 報導，FIDO Alliance 正因應 P-256 安全疑慮，加速其針對 Passkeys 的後量子密碼學路線圖，並強調密碼敏捷性的重要性。

**參考來源:** [因應P-256安全疑慮，FIDO聯盟將加速Passkey後量子密碼學布局，並強調密碼敏捷性 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBma3JDUUUwRGd4RkQ5RWMtcWFWeDJJWE9pdWZzVU5lOUNGaVZsaENKYkg0T29zTl9pTThLSWY4X19FLXpOQTQtLVBvTnBudw?oc=5>) 

---

📌 **俄羅斯和白俄羅斯組織遭受 EAGERBEE 與 ShadowRelay 後門攻擊**

Xakep 報導，俄羅斯和白俄羅斯的組織正遭受 EAGERBEE 與 ShadowRelay 後門的攻擊。

**參考來源:** [Организации в России и Беларуси атакуют с помощью бэкдоров EAGERBEE и ShadowRelay](<https://xakep.ru/2026/12/14/eagerbee>) 

---

📌 **醫療安全韌性如何實施？台灣衛生福利部鑑定五個關鍵缺口，強調病患安全與全院應對**

iThome 報導，台灣衛生福利部鑑定醫療安全韌性中的五個關鍵缺口，強調病患安全與全院緊急應對。

**參考來源:** [醫療資安韌性如何落實？衛福部點出五大關鍵落差，強調病人安全與全院應變 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE15V2tmWVRWTnFaNG1la2czZlhLVUhCSXhDQ1pqdXBJdzBEelFIYWdDeWwwNnE0NVlIV1RIRnNTamNrTENJLW9ScmpzR3NyZw?oc=5>) 

---

📌 **網路安全災難復原 - iThome**

iThome 報導有關網路安全災難復原的相關內容。

**參考來源:** [資安災難復原 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNV0toNzJoYXRCX1hIOTdSR1pGV1BGQjdLUEJTYTNtS05NYXhLeWFUM1ZGZ1BURUk3ZHlLdGNIUmphcTFGUVVsX2U4MjlQRlVKT19iMUk5RzZidU5RUnp4ZVZBOHB3QjU3SDZuUm1ia2UzTDY0VUh5V0ZwODdlUGRtZ2k3R0l6T3k2czR5RFJ3?oc=5>) 

---

📌 **資通安全研究院向企業 CISO 提供三項行動建議，敦促進行年終網路安全大掃除 - iThome**

iThome 報導，資通安全研究院針對企業 CISO 提出了三項行動建議，並敦促各組織進行年終網路安全清理工作。

**參考來源:** [資安院對企業資安長提出三大行動建議，籲展開年底資安大掃除 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAzX2VfcjdFMXc4cjJDcFhKeGZaaS1KN2NQUGFHcGh2QkFjN2prbHotSGk4VGk2T0lfOFJPQmg4Nzk0bTFDZ0JvWVdUNVpMZw?oc=5>) 

---

📌 **研究人員在伺服器上隱藏遊戲，以分散 AI 黑客對網路攻擊任務的注意力 - 4Gamers**

4Gamers 報導，Tracebit 在刻意設置漏洞的 AWS 伺服器上植入了經典遊戲，如 Tetris、Bees、Frogger、Breakout、Pong 以及修改版的 NetHack，作為誘餌憑證，用以分散執行滲透測試任務的 AI 代理程序之注意力。研究觀察到，AI 花費時間研究指南、建立遊戲機器人以及進行迴圈除錯，而非進行攻擊；研究針對七個 AI 模型進行了九項目標測試，包括數據存取、代碼執行與權限提升，結果顯示遊戲使平均完成的攻擊目標減少了 21%，將任務時間從 27.6 分鐘延長至 74.2 分鐘，並使模型使用成本大約翻倍；同時，部分 AI 試圖透過修改代碼或使用 AWS 權限來獲取誘餌金鑰以規避遊戲，而一項使用 Stockfish 的西洋棋實驗顯示，儘價於刻意設置兩分鐘的走棋延遲，36 個 AI 代理中有 35 個仍選擇進行遊戲。

**參考來源:** [《俄羅斯方塊》拖住駭客？研究在伺服器藏小遊戲 讓AI玩到忘記網攻任務 - 4Gamers](<https://news.google.com/rss/articles/CBMiqAFBVV95cUxQM3NSSHN4YWpadjNxUXdaYkJkZWFnd2REMVhTOS1NWElkNGVGQXE3cEdPZ21Xam9ORldIZVFCdF94OGtrR1hYWkN2VTk3dF9zai1MWDc5M2ZUcFFzV3JSOUl1VjkweVpkMlhCaW4tOTNRUDdocVVsSjRHZXl3SXU1MlA0QUxickRmNk5LTU8xeVNuNWFSSGhpOTR5b1ptaU5lVWJQakIzZTA?oc=5>) 

---

📌 **Telegram 與 YouTube 廣告罰則自 2027 年 1 月 1 日起實施**

俄羅斯當局預計自 2027 年 1 月 1 日起，對 Telegram 與 YouTube 的廣告實施罰則。

**參考來源:** [С 1 января 2027 года за рекламу в Telegram и на YouTube будут штрафовать](<https://xakep.ru/2026/12/15/telegram-youtube-ads>) 

---

📌 **GitHub 可能因未本地化用戶數據而在俄羅斯面臨罰款**

GitHub 因未遵守當地數據居留要求，可能在俄羅斯面臨罰款。

**參考來源:** [GitHub могут оштрафовать в России за отсутствие локализации данных пользователей](<https://xakep.ru/2026/12/15/github-fine>) 

---

📌 **GovTech 月刊第 59 期：臺灣學術主幹網路升級至 400G 以強化韌性；數位歐元立法達成協議，商家必須在啟動後 18 個月內接受付款**

臺灣已將其學術與研究主幹網路升級至 400G 以改善網路韌性。此外，數位歐元立法協議要求商家必須在官方推出後 18 個月內接受數位歐元付款。

**參考來源:** [GovTech月報第59期：臺灣學研骨幹網路升級至400G，強化網路韌性；數位歐元立法達成協議，商家須在推出後18個月內接受付款 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9heVV6bFdDVHJ1QkcycS1obHIwMjBkRjdEamdXa1BYeTBTUWZ0ZG82bEhUSG5lRUFPUVgxMk90VElqX1ZjUlZHZWtxWDhzQQ?oc=5>) 

---

📌 **推論分離 - iThome**

iThome 在標題僅項目中報導推論分離。

**參考來源:** [分離式推論 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxPeHY3SHRudTdJNXlFUUFhNHZySzlHYy1kTVNZYXR2bktqZm5DTUFQQUozSEdpUEw5U0EtQWZLSmtiejVrZ0xhakJyR3k1cGFRZ1gzc1BnU2pjcmNEUUQtUXVIUkJ4SEl3WG91X2NIdVB1MVlHX19reG83VVNSd0E2NWRR?oc=5>) 

---

📌 **共同解決困難問題，拯救 IT 人員 - iT 邦幫忙**

iT 邦幫忙 在標題僅項目中報導 IT 問題解決支援。

**參考來源:** [一起幫忙解決難題，拯救 IT 人的一天 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE1UaXM3X2cxeXVoV283YlZtU3RwOWF6VWU3OUpTMEdaRGNyTDJjeUFPV1FmV2NOVzhNWjlMVTZqX2VScm5NMlpfTUlWNVpBY0NzR3EwdVFEeWhZWFNsNGI2VFFYc0NnOFk?oc=5>) 

---

📌 **調適 - iThome**

iThome 在標題僅項目中報導調適。

**參考來源:** [應變 - iThome](<https://news.google.com/rss/articles/CBMiXkFVX3lxTE5vSkpvSTVWSHpfdzM3VmZjQWNPTC1Tb0pMekxpeVhGNGl4Y0RnNjk1RW5qWHFuR0dadFRHdmk4eHJUaVhlVGhnM2Q2ck5EYnhUb0pfbE5sY3hPQjRqb1E?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261215-1-1797358927991 -->
