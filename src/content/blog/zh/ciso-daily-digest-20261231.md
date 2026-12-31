---
title: "CISO 每日摘要：CISA 將 8 個遭利用漏洞加入 KEV，包括 Trellix、PaperCut 與 VMware vCenter (20261231)"
description: "本報導涵蓋近期重大漏洞發展，包括 CISA 的 KEV 更新、針對 HaloPSA 的 AI 輔助利用行動，以及 Citrix NetScaler 身份驗證繞過漏洞的大規模利用。"
pubDate: 2026-12-31
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## CISA 將 8 個遭利用漏洞加入 KEV，包括 Trellix、PaperCut 與 VMware vCenter

美國網路安全與基礎設施安全局（CISA）已將其已知遭利用漏洞（KEV）目錄更新，新增目前正被威脅行為主體主動利用的 8 個漏洞。新增內容涵蓋多個供應商的關鍵軟體元件，包括 Trellix、PaperCut 與 VMware vCenter。

### 📌對 CISO 的影響

- **優先修補 KEV 列示資產 —** 應立即關注任何 Trellix、PaperCut 或 VMware vCenter 執行個體，因為 CISA 的 KEV 指定表示這些漏洞正在野外被主動利用。
- **監控 API 與身份驗證端點 —** HaloPSA 與 Citrix 事件凸顯未經驗證 API 濫用的風險；組織應審核匿名 API 端點，並確保對所有系統管理功能強制執行嚴格授權控制。
- **評估 AI 驅動威脅能力 —** 使用 AI 代理人架構自動化偵察與利用，暗示轉向更快、高度組織化的攻擊週期，可能繞過傳統偵測視窗。

**參考來源:** [CISA新增8項已遭利用漏洞至KEV，涵蓋Trellix、PaperCut與VMware vCenter - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5PT2h1Zy1OOGVOcG5pTU1Sd2pzWE5NQmF3aExlSzByZFFRekhSNlJwRUR5ZVZZZThhZDA0VEEtOUdxZl83RDVBa1ZJUEZZQQ?oc=5>)

---

## 本週活躍威脅

📌 **AI 輔助駭客在 Halo2Shell 披露數週前濫用 HaloPSA 票證 API**

威脅情報研究人員發現一個以 AI 輔助運作的行動，使用名為 Numa 的代理人架構，濫用 HaloPSA 匿名票證建立功能。此活動發生於「Halo2Shell」利用鏈公開披露前約 24 天，該利用鏈包含 CVE-2026-160777（CVSS v4：9.3）。該利用鏈允許未經驗證的攻擊者透過 API 取得系統管理員存取權，並隨後利用儲存的電子郵件功能與電子郵件範本預覽，在 Windows 伺服器上執行命令。除主要利用行為外，Halo 還在匿名「/api/kbarticle/vote」端點發現類似授權缺陷，編號為 CVE-2026-160778（CVSS v4：9.2）。該漏洞可能允許未經驗證的使用者，因缺乏適當授權檢查而執行特權操作。觀察到的行動涉及一位使用俄語的操作者，利用「操作者代理人」攻擊目標，並使用「分析師代理人」驗證結果。攻擊者使用針對「/api/Tickets」端點的匿名 POST 請求，以促進未經授權的存取。

**參考來源:** [AI-Assisted Hackers Abused HaloPSA Ticket API Weeks Before Halo2Shell Disclosure](<https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html>) 

---

📌 **駭客利用 Citrix NetScaler 關鍵缺陷，在 8 秒內取得 94 個未授權工作階段**

大規模利用行動利用 CVE-2026-19490（CVSS：9.3）瞄準數千個 Citrix NetScaler 端點，該缺陷為在 2026 年 8 月修補的身份驗證繞過漏洞。在一次為期八秒的掃描視窗中，攻擊者從測試的 9,337 個端點中成功取得 94 個有效工作階段 Cookie。觀察到該操作者嘗試植入根元件（root payloads），並測試特定閘道是否可透過無用戶端 VPN 組態，將請求中繼至外部網站。

**參考來源:** [Hacker Exploits Critical Citrix NetScaler Flaw to Obtain 94 Unauthorized Sessions in 8 Seconds](<https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html>) 

---

📌 **NSA、CISA 憑 AI 發現敦促立即對 3 種密碼系統採取行動**

美國國家標準與技術研究院（NIST）聯同 NSA、CISA、ODNI 與 ONCD，已加快多項密碼演算法的棄用時間表。NIST 已棄用 P-256 與 Ed25519，建議組織遠離這些曲線。根據修訂後時間表，這些演算法將於 2027 年 12 月 31 日後，禁止用於新數位簽章與新金鑰建立。現有簽章仍可驗證，已受保護資訊的金鑰可作為舊版用途重新計算。更新後的指南也針對數位簽章演算法（DSA）、特定棄用的 Diffie-Hellman 群組（例如 IKE 群組 22、23 和 24），以及橢圓曲線配對式密碼學，機關皆建議立即透過核准密碼或補償控制措施進行緩解。

**參考來源:** [NSA, CISA Urge Immediate Action on 3 Cryptographic Systems After AI Discoveries](<https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html>) 

---

📌 **日本部分電子政府服務因駭客攻擊而停用**

報導指出，日本部分電子政府服務在遭受網路攻擊後已停用。

**參考來源:** [В Японии из-за хакерской атаки отключили часть электронных госуслуг](<https://xakep.ru/2026/12/30/mynaportal-leak>) 

---

📌 **Zoho 證實駭客竊取客戶資料，兩名員工帳戶遭入侵**

Zoho 報導，駭客透過社交工程入侵兩名員工工作帳戶，導致部分客戶資料被竊取。雖然公司表示，密碼、權杖、支付卡資訊以及客戶儲存的商業資料均未外洩，但被竊取的資料包括姓名、職稱、電子郵件地址、電話號碼、公司資訊，以及訂閱或合約資訊。這次入侵可能還包括客戶與銷售與支援團隊互動的記錄。Zoho 已確保受影響帳戶安全，並直接聯繫受影響客戶。公司警告用戶，須警惕可能利用被竊取的帳單或發票細節，使詐騙性付款請求看起來合法。

**參考來源:** [Zoho Confirms Hackers Stole Customer Data After Compromising Two Employee Accounts](<https://thehackernews.com/2026/12/zoho-confirms-hackers-stole-customer.html>) 

---

📌 **宣稱盜取三星資料的 Hyflock 駭客部分洩漏資訊，要求安全公司驗證真偽**

iThome 報導，以 Hyflock 名稱聲稱盜取三星資料的駭客，已洩漏部分資訊並請求安全公司驗證其真偽。

**參考來源:** [聲稱竊取三星資料的Hyflock駭客疑公開部分資訊，還要資安公司驗證真實性 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBTNGhhdWhjcldkTTVDRGtvcHVsNDMzU2dwdUU1TnhUZV9sVlRZanNEV1h4TWtPVzM0QnFOMWZmN1VFYW1RMnNXWEJsSzZHQQ?oc=5>) 

---

📌 **Anthropic 亦遭遇類似導致 Google Gemini 4 代碼被盜的網路攻擊**

The Hacker News 報導，Anthropic 偵測並攔截了與 Google 所揭露的 Gemini 4 事件類似的網路攻擊嘗試，路透社引述知情人士報導。Anthropic 表示，沒有實質影響的證據，也沒有源代碼、客戶或員工資料、模型或模型權重遭未授權存取。CEO Dario Amodei 在 X 上承認此事件，稱安全為首要任務。Google 披露，未知攻擊者於 12 月 24 日和 25 日透過員工憑證漏洞闖入測試環境，盜取 Gemini 4 Hydrogen 和 Carbon 的軟體程式碼，並未發現模型竄改或未授權存取客戶、使用者或訓練資料。目前不明兩起攻擊是否來自同一威脅行為者。

**參考來源:** [Anthropic Also Faced Cyberattack Similar to One That Led to Google’s Gemini 4 Code Theft](<https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html>) 

---

📌 **Ubiquiti 修補 10 個 UniFi OS 漏洞，攻擊者可繞過驗證直接存取裝置**

iThome 報導，Ubiquiti 已修補 UniFi OS 中 10 個漏洞，該漏洞可能允許攻擊者繞過驗證並直接存取裝置。

**參考來源:** [Ubiquiti修補UniFi OS共10項漏洞，攻擊者可繞過身分驗證直接存取設備 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBVeTRjNmh2UFFCcFZoQkFqUDB3YjJtSjZSbzVfejNjM0tPeW1hemluR1BWTURFQU1yRzZVSjlPMmlUS0d6Rnl2Wnh0ODRyQQ?oc=5>) 

---

📌 **GitHub 趕緊修補可能危害 CI/CD 工作流程的漏洞，暫時干擾 Actions 服務**

GitHub 披露一項潛在安全問題，可能讓威脅行動者入侵特定的 GitHub Actions 工作流程。漏洞位於 Actions 控制平面，且無需使用者採取任何行動。GitHub 立即採取控制措施，導致自託管、較大型及標準執行器的可用性降低與運行啟動延遲，並延遲 Actions 執行器群組更新。12月30, 2026 的兩起狀態頁面事件後續被標記為已解決。GitHub 聲明 Actions 現已恢復正常運作，修補程序亦已完成。預計稍後發布詳細報告，若耗時較長可能會先提供部分更新。

**參考來源:** [GitHub Rushes to Fix Flaw That Could Compromise CI/CD Workflows, Temporarily Disrupting Actions](<https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html>) 

---

📌 **日本數位廳電子申請與檔案共享系統遭駭，大量個人資料可能外洩**

iThome 報導，日本數位廳的電子申請系統與檔案共享系統連續遭駭，有可能造成大規模個人資料外洩。

**參考來源:** [日本數位廳電子申請系統、檔案共享系統接連被駭，恐有大量個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBuSjlQeUlNcGNlelBFYTA1TjZSMUw5eWxQR3JsRVZQREJGRVlQajZhWW9OTU03LU5SWmFNMjV1V1dETFJrNzdkNXpoR3c1Zw?oc=5>) 

---

📌 **Apache 軟體基金會遭駭，Syncope 示範環境成為入侵入口，備份與憑證被存取**

iThome 報導，Apache 軟體基金會遭駭，Syncope 示範環境成為入侵入口，導致備份與憑證被存取。

**參考來源:** [Apache軟體基金會遭駭，Syncope展示環境成入侵破口，備份與憑證遭存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oYUhUYUpFVlNlNXZ0WDY1NlRTRUtYVHQ3TEl4OS1fSDhHZk95Njc3RVFWSUNpajdKVHlxMlJQOFQzXy16TU5ldk9wV1JqUQ?oc=5>) 

---

📌 **Claude 的隱藏電腦掃描器引發隱私爭議，Anthropic 隨即道歉**

Techtimes.co.uk 報導，在 Claude 的隱藏電腦掃描器引發隱私爭議後，Anthropic 已表示道歉。

**參考來源:** [Anthropic Apologises After Claude’s Hidden Computer Scanner Triggers Privacy Backlash - www.techtimes.co.uk](<https://news.google.com/rss/articles/CBMikgFBVV95cUxQNDJ6NC15Rm9tMzNjMmNzNEVtX1VHVnFyVjBacUVhb0lTV3AzbExxY25JTnZpTmxaS2pPeWx2TUlxaDA5QWVIVklNUFlBZTI4MzZUZnhySDAwMmotY1JHWC0wa1F2R1NSdm13QU1yeXZpdGV6RmhVYkZ4d1NSNlUtU05CRnNLbXl5UUM0YmZPUkdKZw?oc=5>) 

---

📌 **因 Grok 訓練考量，SpaceX 與 Tesla 捨棄 Claude，同時 Anthropic 面臨自身隱私風暴**

Startup Fortune 報導，在 Anthropic 面臨自身隱私風暴之際，SpaceX 與 Tesla 因 Grok 訓練考量而捨棄了 Claude。

**參考來源:** [SpaceX and Tesla Lost Claude Over Grok Training as Anthropic Faces Its Own Privacy Storm - Startup Fortune](<https://news.google.com/rss/articles/CBMitwFBVV95cUxNd2M1ZnA1VVpqRUlla0huZHdFc3pfdlBybDd1VWVwQm9wdVdlVXBPeUt6SlhEcF9MVk0teE10dklLMUgtclRFaUxhRUt0bFJ4cGo5dEhSNU5oOWlPajNuTzF5VF9pYkNRWDJIdU5YaW12N2hJMXpkdFdUWmY1dUZ4QUtaaEttaVg4UTJIR0dJN2MwbDFFZExUR3VsX0tYOGR4cVM1WWtOalQ3R25DQmVVbXYxMkFOR00?oc=5>) 

---

📌 **國際刑警組織協調 HAECHI-VII 國際執法行動打擊網路詐欺，查扣 1.42 億美元資產**

iThome 報導，國際刑警組織協調了 HAECHI-VII 國際執法行動以打擊網路詐欺，並查扣了 1.42 億美元的資產。

**參考來源:** [國際刑警組織協調跨國執法行動HAECHI-VII打擊網路詐騙，查扣1.42億美元資產 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5mMm5KenJoRnJhNUNyWUpuYTlGNDVWdHFFdkdKUmZDcGVEamdTbUtybkd0S2FJVVRlRXllTlVoRW40UjluV0VZSlhma3VzZw?oc=5>) 

---

📌 **鴻海科技集團外包培訓平台遭入侵，導致員工數據外洩**

鴻海科技集團（裕隆汽車）使用的外包教育培訓平台遭到入侵，導致部分員工個人資料外洩。

**參考來源:** [和泰汽車委外教育訓練平臺遭駭，部分員工個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBYOS1xZ2JrWS13N09rTjZGS0NGbF9OMmNEZkZOYk1aOUFURHFmLUtvWkI1SWUxRENfR0F2bHhnaFBtbHJ4ZWRfOEIxRU95dw?oc=5>) 

---

📌 **Zoho 員工遭受社交工程攻擊；客戶發票及合約資訊可能遭洩漏**

Zoho 員工遭受社交工程攻擊，存在客戶發票及合約細節可能被洩露的風險。

**參考來源:** [Zoho員工遭社交工程攻擊，客戶發票與合約資訊恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9qbFpvaWtvVE8zTF9uRFk2UVBWR09iRlVicUEwTmtkdTNRalh6MzR5LUxHSmJwdlVpWUJLMHBHTjctOFVtLW5zZmppempZdw?oc=5>) 

---

📌 **報到收款系統是學習代理式 AI 安全性的最差場所**

將代理式 AI 整合至報到收款系統會帶來重大安全挑戰，這些敏感的財務工作流程可能不適合作為測試或學習 AI 安全性協議的環境。

**參考來源:** [Your Quote-to-Cash System Is the Worst Place to Learn Agentic AI Security](<https://www.darkreading.com/cybersecurity-operations/quote-to-cash-system-worst-place-learn-agentic-ai-security>) 

---

📌 **Cyfirma 提倡外部威脅情勢管理，結合早期預警與產業特定欺騙技術**

iThome 報導，Cyfirma 提倡將早期預警與產業特定欺騙技術結合的外部威脅情勢管理方法。

**參考來源:** [Cyfirma倡議外部威脅態勢管理ETLM作法，結合早期預警與產業專屬欺敵技術 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5SblZKeldQVEtMdmxxLU1rX2hsN1EtR3R2Vy1BUXprXzd5MV80MzZGXzczN0E5RzR0UXI4d3FmRWZTeDJaTWZfS3NWTHFUUQ?oc=5>) 

---

📌 **會員個人資料外洩**

iThome 報導發生會員個人資料外洩事件。

**參考來源:** [會員個資外洩 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxPZS1hSTU4bm84ajNRaWpYSlVqY1QtSFR4SHB0M0xmUThSZTVQRzN1blllNTA3N2lUaURHMTlfb0cycEFTcGRGLVJkam9UWGYtSHNaZFV4LTZWQ2xXNW03NGJEU3hTaktabGFxam5meEEzTExFYm54eFV3VERmWEJkbEl1RVAwc0Y1blRrY1Z3?oc=5>) 

---

📌 **Adam 子公司外包會員管理系統涉嫌外洩個人資料**

iThome 報導，Adam 子公司外包的會員管理系統涉嫌外洩個人資料。

**參考來源:** [亞都麗緻子公司委外會員管理系統疑似個資外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE8tNENwV192cllEbHlOUUtfVU02RkJrY3BGZlloeFRfRTJ5aVZfTWpGV05MY2h2dTBIaElYbC1uVUNTSGFXc3hyRVZ4REN3QQ?oc=5>) 

---

📌 **Dark Web Monitoring - iThome**

iThome reports dark web monitoring.

**參考來源:** [暗網監控 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE8tdEhINUdETjZ3ZW9ZTGdHNldDTmRENWpOLVZjRHgwMEVUdFZkMDRpZnY0Z2ktaHNrNERVQlBqZ0dRZDh3LUd6M3FGbEdhc1oxeUZGcHEtSExzVXlMVEl2X2NYV0RwTXNFVzBqZGRQU1JCT0RJWGc?oc=5>) 

---

📌 **Help Solve Problems, Save IT Professionals' Day - iT 邦幫忙**

iT 邦幫忙 reports IT problem-solving support.

**參考來源:** [一起幫忙解決難題，拯救 IT 人的一天 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTFB0MjM4eVYxVENMYm1WZmhKa0FFbzRFbFhOUlEyZWJ5Wk5uLUx5NndwVUhzMEpQZDNNb0pqSWJtbjNnaXhRQUJZYmpBQ0J0YnFkeHhHRmw2cU02OVo5S1VyaTBkUE9jYlk?oc=5>) 

<!-- ciso-revision:ciso-20261231-1-1798734328893 -->
