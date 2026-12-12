---
title: "CISO 每日摘要：駭客利用嚴重 Vite 漏洞，將 Havoc 透過隱藏於電池化學資料中的 Shellcode 部署出來 (20261212)"
description: "針對嚴重 Vite 開發伺服器漏洞的積極利用正透過隱寫 Shellcode 傳遞 Havoc C2，國際警方擊敗了 Chaos 勒索軟體，而與 ARTEX 相關的駭客在 NemesIIS 利用行動後搜尋 ASP.NET 機器金鑰。"
pubDate: 2026-12-12
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 駭客利用嚴重 Vite 漏洞，將 Havoc 透過隱藏於電池化學資料中的 Shellcode 部署出來

威脅行動者正在利用 Vite 開發伺服器中的 CVE-2026-140097 執行任意命令，並部署一個以 Rust 為基礎的載具，該載具將 Shellcode 隱藏在偽造的電池化學 TSV 資料中。載具最終會投放 Havoc Demon C2 植入程式，該植入程式偽裝成 Kubernetes API 流量，每 30 秒透過連接埠 443 發送信標，然後準備透過將 DLL 載具進行程序挖空並注入至 dllhost.exe 以進行部署。

利用行動始於 2026 年 12 月 1 日，距離 CVE 發布不到 24 小時，且已從超過 700 個來源 IP 位址觀察到，絕大多數為雲端與 VPS，其中包括伊朗。活動針對 AI 與基礎架構存取憑證，包含 OpenAI、Anthropic、Gemini、Claude、Codex、AWS、GCP、Kubernetes 與 GitHub 權杖，並嘗試透過 Docker 進行 root 權限提升。

該漏洞僅影響透過 `--host` 或 server.host 明確暴露於網路的 Vite 開發伺服器，修補版本包含 vite 8.3.7、8.2.5、8.1.7、7.3.8、6.4.6，以及 vite-plus 1.5.1。CISA 於 2026 年 12 月 11 日將 CVE-2026-140097 加入 KEV 目錄，FCEB 修補期限為 2026 年 12 月 14 日。

### 📌對 CISO 的影響

- **立即修補暴露的 Vite 開發伺服器 —** 將 Vite 更新至修補版本（8.3.7、8.2.5、8.1.7、7.3.8、6.4.6，或 vite-plus 1.5.1），並確保開發伺服器未透過 `--host` 或 server.host 暴露於網路；CISA KEV 要求 FCEB 於 2026 年 12 月 14 日前完成修補。
- **假設暴露的 NemesIIS 伺服器已遭入侵並輪替金鑰 —** 安裝 CVE-2026-142748 的 .NET Framework 更新與 CVE-2026-105519 的 IIS 更新，重新啟動，調查 WebShell 與可疑的 w3wp.exe 子處理程序，並在懷疑遭入侵的情況下替換機器金鑰與暴露的密鑰，因為僅修補無法撤銷被竊取金鑰的存取權。
- **監控 Havoc 與 ARTEX 指標 —** 監視偽裝成 Kubernetes API 呼叫並指向 verify.windows-upgrade\[.\]app 的 C2 流量、cellbudget.exe、載入至 dllhost.exe 的 shell.dll，以及搜尋機器金鑰、Vault 權杖與雲端憑證的 ARTEX 代理式活動。

**參考來源:** [Hackers Exploit Critical Vite Flaw to Deploy Havoc via Shellcode Hidden in Battery Chemistry Data](<https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html>)

---

## 本週活躍威脅

📌 **國際警方擊敗 Chaos 勒索軟體並逮捕 4 人**

Dark Reading 報導，國際警方擊敗了 Chaos 勒索軟體行動並逮捕了四人；客戶影響與實際行動視後續更完整報導而定。

**參考來源:** [International Police Take Down Chaos Ransomware, Arrest 4](<https://www.darkreading.com/threat-intelligence/police-take-down-chaos-ransomware-arrest-4>) 

---

📌 **NemesIIS 駭客使用 ARTEX AI 尋找 ASP.NET 金鑰，該金鑰可能保留修補後的存取權**

Microsoft 報導，攻擊者使用 ARTEX 代理式攻擊框架，結合 CVE-2026-142748（NemesIIS），在遭入侵的傳統 ASP.NET 伺服器上搜尋機器金鑰、資料庫憑證、Vault 權杖與連接字串；僅修補無法移除利用竊取金鑰所獲得的存取權，且 Huntress 觀察到遭入侵伺服器從每小時約 145 台下降至週五約 3 台。

**參考來源:** [NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access](<https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html>) 

---

📌 **Microsoft 緊急修補 IIS 另一個零日漏洞**

Microsoft 已發行緊急修補程式，以處理在 Internet Information Services (IIS) 中發現的零日漏洞。

**參考來源:** [Microsoft экстренно патчит еще одну 0-day-уязвимость в IIS](<https://xakep.ru/2026/12/11/cve-2026-105519>) 

---

📌 **HashiCorp 證實 HCP Terraform 洩漏事件影響客戶，服務仍離線中**

HashiCorp 已確認，部分客戶受到其 HCP Terraform 服務被入侵的影響，該服務自未經授權存取被報告以來一直離線。雖然該公司正在恢復託管服務之前加強安全性，但指出類似 Vault、Terraform 和 Consul 的自我管理和本地版本未受影響。此次洩漏發生在另一起涉及持續整合 (CI) 系統未經授權存取的事件之後，當中自動化帳戶被用來嘗試將竊取密碼的程式碼推送到 GitHub 儲存庫，儘管公司表示未偵測到成功的未經授權發行版簽署。

**參考來源:** [HashiCorp Confirms HCP Terraform Breach Impacted Customers as Service Remains Offline](<https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html>) 

---

📌 **Microsoft 說明 ShadowWraith Windows 後門，可在記憶體中編譯並執行 C#**

Microsoft 已識別出一個名為 ShadowWraith 的 Windows 後門，歸因於 Storm-2453 叢集——該群組被評估為具有中度信心，是 Turla 間諜組織的子叢集。惡意軟體的設計是從操作者接收 C# 原始碼，並直接在記憶體中編譯或執行，從而實現高度靈活的感染後行為。該後門使用複雜的通訊保護機制，包括以 RSA 公鑰包裝的 AES 加密以及其他混淆層，與指令伺服器進行通訊。目前活動集中於烏克蘭，並觀察到亞洲和中東有額外的針對性活動。

**參考來源:** [Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory](<https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html>) 

---

📌 **Google 因回饋表單漏洞向研究人員支付 75,000 美元**

根據 Xakep 的標題報導，Google 已向一名研究人員支付 75,000 美元，以獎勵其發現的回饋表單漏洞。

**參考來源:** [Google выплатила исследователю 75 000 долларов США за уязвимости в формах обратной связи](<https://xakep.ru/2026/12/11/formbox-flaw>) 

---

📌 **Ledger 漏洞可能危及超過 1200 BTC**

根據 Xakep 的標題報導，Ledger 中的一個漏洞可能使超過 1200 BTC 面臨風險。

**參考來源:** [Уязвимость в Ledger может поставить под угрозу сохранность более 1200 BTC](<https://xakep.ru/2026/12/11/ledger-bitcoin-vulnerability>) 

---

📌 **GitHub 加強開發工作流安全性，但威脅依然存在**

根據 Dark Reading 的標題報導，GitHub 已加強開發工作流的安全性，但威脅依然存在。

**參考來源:** [GitHub Tightens Security For Development Workflows, But Threats Persist](<https://www.darkreading.com/application-security/github-tightens-development-workflows-threats-persist>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261212-1-1797091296439 -->
