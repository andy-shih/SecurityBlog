---
title: "CISO 每日摘要：駭客利用 Acronis 備份外掛兩個漏洞威脅 Linux 託管伺服器 (20261219)"
description: "CISA 已將兩個正在被主動利用的 Acronis 備份外掛漏洞加入 KEV 目錄；受影響的 Linux 託管客戶應套用修補並檢閱工作階段控制。"
pubDate: 2026-12-19
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 駭客利用 Acronis 備份外掛兩個漏洞威脅 Linux 託管伺服器

CISA 將 Acronis 備份外掛針對 cPanel 與 WHM 於 Linux 上的兩個高危險性且正在被主動利用的漏洞加入已知受洩漏漏洞目錄。CVE-2026-152070 與 CVE-2026-152079 兩者 CVSS 評分均為 8.8，透過不當授權與作業系統指令注入實現本地權限提升，且已於版本 1.9.3 HF5 修補。加拿大網路安全中心確認遭到野外利用，惟未披露利用細節或威脅行為者；自 2026 年 9 月以來，四個外掛漏洞已列入 KEV，且 Acronis 亦在 HF6 釋出另外三個漏洞的修補。

### 📌對 CISO 的影響

- **立即修補 Acronis 備份外掛 —** 將 cPanel/WHM 外掛更新至 1.9.3 HF5 或 HF6；使用 1.9.4 的客戶應降級至 1.9.3 以套用熱修補，並先將 Acronis Cyber Cloud 與保護代理程式更新至 C26.11。
- **考量 KEV 監管期限 —** FCEB 機構必須根據 BOD 26-04 於 2027 年 1 月 1 日前套用修補；其他組織應將 KEV 列出的漏洞視為優先修補目標。
- **檢閱受影響主機的工作階段與憑證 —** 由於利用可能導致本地權限提升，在假設修復完成前，請審計受影響的 Linux 託管伺服器，檢查是否有非預期帳戶、變更的設定與橫向存取。

**參考來源:** [Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers](<https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html>)

---

## 本週活躍威脅

📌 **Google 發現無需多路徑 TCP 即可觸發重大 Linux 核心漏洞的新方式**

Google Project Zero 顯示，CVE-2026-98432，一個存在於核心 4.4 之 Linux 核心 TCP 使用後釋放漏洞，CVSS 評分為 9.8，可透過單一普通 IPv4 TCP 連線觸發，即使停用多路徑 TCP。核心修補自 10 月起已存在於穩定版本，包括 5.10.272、5.15.223、6.1.190、6.6.159、6.12.113、6.18.56 與 7.2.10；紅帽警告，停用 MPTCP 並非完全防護，必須重新開機進入已修補的核心。

**參考來源:** [Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP](<https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html>) 

---

📌 **Apple App Store 上五款偽冒 Meta Muse 應用程式劫持 Facebook 帳戶，即使有雙重驗證**

五款偽冒 Meta Muse 的應用程式伪裝成 AI 工具於 Apple App Store 上架，通過 App Store 審查後，從外部伺服器動態載入真實 Facebook 登入頁面，竊取 Facebook 工作階段，這五款應用程式皆已下架。攻擊者擷取即時工作階段，繞過雙重驗證，取得專頁、廣告帳戶、預算以及連結的 Instagram 與 WhatsApp 存取權；研究人員將此行動與一個擁有越南管理後台的工業化釣魚服務聯繫起來，後端託管於 support-url.fly.dev。

**參考來源:** [Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts Despite 2FA](<https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html>) 

---

📌 **Anthropic 為第三方 Claude 應用程式引入零數據保留**

Anthropic 正透過公測版，將其企業前線防護計畫擴展至以 Claude 建構的第三方應用程式，允許經核准的供應商為合資格客戶提供 Claude Fable 5.2 等先進模型，並實現 Anthropic 零數據保留和自動濫用防護。該計畫先前於 11 月進入公測版，供公司內部使用 Claude，並為不允許 Anthropic 保留提示與回應的組織，提供一種傳統零數據保留的替代方案。AI 程式設計平台 Blitzy 已在私人測試中試用了面向客戶的版本，其 CTO 指出，零數據保留是銀行客戶的要求。Anthropic 說明，EFS 能偵測跨多個請求的模式，這類模式可能是個別評估請求的即時安全分類器所遺漏的。

**參考來源:** [Anthropic Brings Zero Data Retention to Third-Party Claude Apps - Security Boulevard](<https://news.google.com/rss/articles/CBMipAFBVV95cUxPMGYzcWt5TFdsYm9qNnR5c21US2R1Yzl4YUc5ZW9BRzJHZWl0dC1rTTRWbURoRFBaSFczSWl1MnRtXzhhalpFTTNXeE42b1lPajVQeUFPWlpIc2xzNlZTczlaVzE2eXVGek40MjVELThud0VlRkpfWmtnRUFKTnFfRjZwOGppZjBhZFExWDZDUW9ZcW1YQkJFQlFaSDh3UXprMmNUNQ?oc=5>) 

---

📌 **擴展我們對 AI 研究的防護措施**

Anthropic 表示，將針對其下一代 Opus 模型的預訓練研究進行封鎖，並放慢 Claude 在大語言模型研究與開發方面的進步，這些措施旨在防止這些模型在該領域顯著超越 Claude Opus 5.5。針對其他非 LLM 的模型，如財務模型、推薦系統及防詐騙工具之上的程式設計與機器學習工作，並非封鎖對象。這些封鎖可能不完善地標記部分與 LLM 相關的工作，將對使用者可見，並允許使用者在較舊的 Claude 模型上繼續進行被封鎖的工作。

**參考來源:** [Expanding our safeguards on AI research - Anthropic](<https://news.google.com/rss/articles/CBMicEFVX3lxTFBRdXF0N3dOZHpkY3RzWUJxaUVTdVlTVXZXMTQ2Smt4UlVaZ0VkeXQ3LVZZeFVVTHZRRXk4OGNKM2xKSDk1MUxEQ1hCU1ZWVkZHR1ZkcUo0ZW55QWUyU0VfbUN1OXdVT09MXzVXUi1NREc?oc=5>) 

---

📌 **蘋果援引 OpenAI 對 xAI 的防禦，要求駁回反訴**

蘋果已提出動議，要求駁回 OpenAI 在蘋果今年對 OpenAI、兩名前員工及 Jony Ive 的 io Products 提起的訴訟中，提出的商業機密竊盜與不正當競爭反訴。蘋果在 7 月指控被告竊取並使用未發布蘋果產品與技術的機密資訊，以推動 OpenAI 的消費者硬體發展。OpenAI 上個月提起反訴，指控蘋果竊取商業機密、威脅供應商、侵犯前員工隱私，並非法限制員工流動。蘋果先前稱 OpenAI 的反訴是試圖轉移對蘋果訴訟實質的關注，是顯而易見的行為。

**參考來源:** [Apple cites OpenAI’s own defense against xAI in bid to dismiss countersuit - 9to5Mac](<https://news.google.com/rss/articles/CBMiqAFBVV95cUxQUEpmcHlBVHNaYy1tYXM4b0ZrbFUwdEM2eDFTMFFfMG9sdG96R0JCdmRQRnFNaUtQb2JTaEVueC1kMUF5MWxPdS1faEdLbnVUa1BzNmd0enk5eGVCNTJCS2FhMWFYYTQ4N0ROX3psWkNlckN0Uk5lOElvUUlJMVVYRFpaVEU5UWkxeW81MEFWUEdQVGVoUk41UWZJS2M2WGZabmE3TVl4NVI?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261219-1-1797694481099 -->
