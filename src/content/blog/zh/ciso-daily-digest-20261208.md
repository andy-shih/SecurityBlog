---
title: "CISO 每日摘要：Woolworths Hacked, Suspected Data of 10.3 Million Customers Offered on Dark Web - iThome (20261208)"
description: "iThome標題報導Woolworths客戶數據外洩及暗網出售清單、已被利用的微軟Exchange Server零日漏洞，以及利用AI攻破Apereo CAS單一登入伺服器並暴露MFA憑證的事件。"
pubDate: 2026-12-08
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Woolworths Hacked, Suspected Data of 10.3 Million Customers Offered on Dark Web - iThome

iThome報導澳洲零售巨頭Woolworths遭到入侵，聲稱約10.3萬萬名客戶的數據在暗網上被出售。

報導並未確認入侵發生時間、攻擊者如何獲得存取權，或廣告中的數據是否屬實。

受影響者應監控帳戶是否有詐欺行為，並保持警惕，提防可能引用此次事件的網路釣魚嘗試。

### 📌對 CISO 的影響

- **Protect customer data and monitor dark-web exposure —** 將Woolworths報導視為可能的大規模客戶數據外洩；僅在確認後才強制重設密碼，監控詐欺與網路釣魚，並在公開揭露前驗證暗網聲稱。
- **Patch Exchange Server immediately —** 優先測試並部署微軟Exchange零日補檔，檢閱Exchange日誌以尋找利用指標，並在無法立即修補時將易受攻擊伺服器隔離。
- **Strengthen single sign-on and MFA controls —** 輪替可能被竊取的CAS MFA憑證，強制實施耐網路釣魚的MFA，檢閱SSO身份驗證日誌中的異常存取，並限制對身分證碼基礎設施的管理存取。

**參考來源:** [澳洲零售巨擘Woolworths遭駭，暗網兜售疑似1,030萬名客戶個資 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE83VjVZQ2ZfcEIyLXlwVEVmZF85WDhROURPTGpQUDItRVV5a1NlT3FZYlFzQkFKeEV3MXFRb0gtVXlmdUFraVlUUm42c01Sdw?oc=5>)

---

## 本週活躍威脅

📌 **Microsoft Discloses Zero-Day Vulnerability Exploited in Exchange Server - iThome**

iThome報導微軟披露Exchange Server中一個已在野外被利用的零日漏洞。

**參考來源:** [微軟揭露Exchange Server遭利用的零時差漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1TRVZKRTE3ZjJoTGRYUWNIMkhmay1DUktFLVcwNHpKNDlqbmlha2VYdmExbVhWaFZoNDhNWkZkejdocFdUOUVmNk1TbUNxQQ?oc=5>) 

---

📌 **Hackers Use AI to Breach Apereo CAS Single Sign-On Server, Steal Approximately 9,000 Multi-Factor Authentication Secrets - iThome**

iThome報導攻擊者利用AI入侵Apereo CAS單一登入伺服器，並竊取約9,000個多重身分驗證憑證。

**參考來源:** [駭客借助AI入侵Apereo CAS單一登入伺服器，竊取約9千組多因素驗證機密 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5JZFdMZzd6NXpjTElENzB0MGZuczI5Q2JFeWJxdFMyY1RMN2tTb2pNdU9IeDlUY25XTVhsSXVBN1BzME4zODlBNzJYdExZZw?oc=5>) 

---

📌 **重要 Microsoft Active Directory 權限提升漏洞 CVE-2026-118148 公開 PoC 出現**

iThome 報導，針對 Microsoft Active Directory 中追蹤為 CVE-2026-118148 的嚴重權限提升漏洞，已出現公開的概念驗證程式碼。

**參考來源:** [微軟Active Directory重大權限提升漏洞CVE-2026-118148出現公開PoC - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE14WThQeTVtUUN1ZUJNMFJaMUpSbjZpUUtXRi15NDZYYkZ6TExneU5vLVdSb3VveDBMY3o2WGhtcmwyVnlKNnNfNFNlT2pxQQ?oc=5>) 

---

📌 **TeamCity 關鍵漏洞揭露後一天內出現攻擊活動，允許攻擊者偽裝成建構代理程式**

iThome 報導，TeamCity 關鍵漏洞揭露後一天內出現攻擊活動，攻擊者能夠偽裝成建構代理程式。

**參考來源:** [TeamCity重大漏洞公開僅一天便出現攻擊活動，攻擊者可冒充建置代理程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB4XzBkM2ZzS1VDbENpcmJuY2dXbWh3aDMtMGt4TURnZWZXY25lOWc0S1NkanVzZU8xNDE5VTN2U00zWTl4cll0TjM1M1JlZw?oc=5>) 

---

📌 **駭客利用 Nvidia GPU 驅動程式漏洞入侵韓國 NHN Cloud 資料中心，洩漏超過 600 萬筆 PAYCO 支付服務會員記錄**

iThome 報導，駭客利用 Nvidia GPU 驅動程式漏洞入侵韓國 NHN Cloud 資料中心，導致其 PAYCO 支付服務超過 600 萬筆會員記錄遭洩漏。

**參考來源:** [駭客利用Nvidia GPU驅動程式漏洞入侵韓國NHN Cloud資料中心，旗下支付服務PAYCO逾600萬會員資料外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtYjlWV0stRWxJM1FpVS00WC1LQ1dpLTBjTndVRmRmT2NJVTFwdEJySFFFSmF6elBWLWdLcUZvMHlMaHV4cldCaXhpTEk0Zw?oc=5>) 

---

📌 **重點回顧：Exchange 零日漏洞、iPhone 漏洞工具包、AI 驅動攻擊、偽造 MCP 伺服器等**

Microsoft 已確認 Exchange Server 中一個編號為 CVE-2026-145693、CVSS 評分為 9.3 的嚴重欺騙漏洞正遭到積極利用。未經身份驗證的攻擊者可以向受影響的信箱發送特殊構造的電子郵件；當使用者透過 Outlook 網頁版查看該郵件時，攻擊者可以在使用者的工作階段中執行腳本，以代表使用者讀取或發送郵件。Microsoft 建議採取與 CVE-2026-42897 類似的緩解措施。此外，來自 Nudge Security 的研究指出，組織工作流程中已顯著採用 AI，每家組織的中位數使用 27 種獨特的 AI 工具，且 74% 的組織正在使用 OpenAI 或 Anthropic 的整合功能。

**參考來源:** [⚡ Recap: Exchange 0-Day, iPhone Exploit Kits, AI-Powered Attacks, Fake MCP Servers and More](<https://thehackernews.com/2026/12/weekly-recap-exchange-0-day-iphone.html>) 

---

📌 **HashiCorp 在 CI 遭攻擊後敦促使用者暫停 Terraform 與 Vault 的自動升級**

在發生涉及其持續整合 (CI) 系統的安全事件後，HashiCorp 已建議使用者暫時避免對 Terraform、Vault 及其他產品進行自動升級。研究人員發現，兩個自動化帳戶被用來向包括 Vault、Packer 以及各種雲端供應商 Terraform 提供者在內的 12 個 GitHub 儲存庫推送分支。這些惡意分支包含旨在讀取儲存庫機密並將其外洩至外部伺服器，或將其寫入工作日誌與產出物的程式碼。雖然 HashiCorp 表示目前尚無證據顯示已發布的社群或企業版軟體版本遭到竄改，但針對構建、簽署及發佈憑證遭未經授權存取的調查仍在進行中。

**參考來源:** [HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack](<https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html>) 

---

📌 **攻擊者利用 Microsoft Exchange 嚴重零日漏洞**

攻擊者正在積極利用 Microsoft Exchange 中的一個嚴重零日漏洞。使用 Exchange 的組織應監控是否存在利用嘗試，並優先執行可用的安全緩解措施。

**參考來源:** [Attackers Exploit Critical Microsoft Exchange Zero-Day Flaw](<https://www.darkreading.com/vulnerabilities-threats/attackers-critical-microsoft-exchange-zero-day>) 

---

📌 **DoorDash 遭 AI 駭客攻擊，懷疑洩露 2.74 億個電子郵件地址**

iThome 報導，DoorDash 遭遇 AI 駭客攻擊，可能洩露 2.74 億個電子郵件地址。

**參考來源:** [DoorDash遭AI驅動網路攻擊，疑外洩2.74億個電子郵件地址 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qay1KaTQ5a2VjWmx2c0loRVk2X2l2Q3B6QXpOU1Z6OFV1aG5VUzQ2MC1fQ05meGEtNFBTSjh2djFNX3dRZVpiN3VIQkFBQQ?oc=5>) 

---

📌 **JPCERT/CC 關注 2026 年 10 月針對日本組織觀察到的 Kimsuky 攻擊活動報告**

JPCERT/CC 確認 Kimsuky 於 2026 年 10 月透過包含雲端儲存連結的偽造釣魚郵件，針對日本組織進行攻擊。下載壓縮檔後會顯示偽裝成 PDF 的 LNK 檔案；執行後會下載透過 cmd.exe 執行的 VBS 腳本，再抓取並執行批次檔案。批次檔案會顯示誘餌 PDF，並將 VBS 腳本複製到啟動資料夾以維持持久性。VBS 會定期下載其他批次檔案，這些檔案在特定時間變更以連絡新的下載伺服器。稍後的批次檔案下載六個檔案，將 bimage.vmd 載入為排程工作 XML，並註冊另一個 VBS 腳本。該腳本執行 PowerShell 檔案，啟動 AnyDesk 供攻擊者遠端控制。JPCERT/CC 還指出韓國存在類似 TTP，以及使用 Chrome 遠端桌面的獨立攻擊。

**參考來源:** [お知らせ：JPCERT/CC Eyes「2026年に観測した攻撃グループKimsukyによる攻撃活動」](<https://blogs.jpcert.or.jp/ja/2026/12/kimsuky.html>) 

---

📌 **多個機械式鍵盤品牌共用的第三方組態軟體存在漏洞，惡意網站可能安裝巨集**

iThome 報導，多個機械式鍵盤品牌共用的第三方組態軟體存在漏洞，攻擊者可能透過惡意網站利用此漏洞植入巨集。

**參考來源:** [多家機械鍵盤品牌共用的第三方設定軟體傳出漏洞，駭客恐藉由惡意網頁植入巨集 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qRktlVTMzdWNBZHRHYXU4NjRFM2t2ZTRBcWtuUWVfVVY1OVg1WkhSZjVRQnRCa014UjZfZkxsVm1iTV9leDFxVko5ZVhrUQ?oc=5>) 

---

📌 **2026 年五大 AI 攻擊：現在就測試你的網站**

攻擊者在五起披露的網路應用程式、API 與合作夥伴入口網站攻擊活動中使用 AI 代理與開源滲透測試工具。一個竊取卡片資訊的犯罪集團使用 Strix、Cairn 與 Hermes，攻擊至少 27 家公司並竊取超過 600,000 筆卡片紀錄。一家位於臺灣的攻擊者使用 12 個 AI 代理，攻擊橫跨 11 個國家的約 10 個組織，並透過未經身分驗證的 API 取得臺北緊急紀錄。中文語系活動攻擊南韓金融機構，包括新韓銀行，暴露約 25,000 名客戶的個人資料。一個 AI 代理串接 DIVD Zammad 客服系統中的兩個零日漏洞，劫持工作階段並取得根目錄存取權。Google 觀察到 exploit\_agent 在軟體修補後自動化漏洞發現與利用。

**參考來源:** [5 AI Attacks of 2026: What to Test on Your Website Now](<https://thehackernews.com/2026/12/5-ai-attacks-of-2026-what-to-test-on.html>) 

---

📌 **CISA 將關鍵 Azure API 漏洞列入 KEV 目錄**

CISA 將一個關鍵 Azure API 漏洞加入其已知被利用漏洞目錄。Microsoft 在 11 月發布平台端修補，但根據 Dark Reading 的報導，關鍵漏洞細節目前仍不可用。

**參考來源:** [CISA Adds Critical Azure API Flaw to KEV Catalog](<https://www.darkreading.com/vulnerabilities-threats/cisa-adds-critical-azure-api-flaw-kev-catalog>) 

---

📌 **LG 能源解決方案網路攻擊導致 15 個全球廠區停產**

根據 iThome 的報導，南韓電池製造商 LG 能源解決方案遭受網路攻擊，導致全球 15 個生產廠區的工作暫時停止。

**參考來源:** [韓國電池大廠LG新能源遭網路攻擊，全球15處生產據點一度停工 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE00bUZ6LXloYzAtRHVxa3NkVnJvTFJxOV84YTFITGpJUjdMOW53YnM0bXo2SkxXZEluZlFIalZURm9tVmJEeXJMMk56WjBFdw?oc=5>) 

---

📌 **Critical TeamViewer bug enables remote code execution**

Xakep 报告，TeamViewer 有一个允许远程代码执行的严重漏洞。

**參考來源:** [Критический баг в TeamViewer приводит к удаленному выполнению кода](<https://xakep.ru/2026/12/08/teamviewer-patch>) 

---

📌 **Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw**

The Hacker News 报道，Linux 核心在 2026 年 11 月 24 日至 12 月 7 日期间发布了超过 2,300 个 CVE 通告。批次中包括 CVE-2026-143532，这是一个存在九年的本地权限缺陷，允许无特权用户劫持其他服务监听的 TCP 端口。维护中的稳定核心 6.1.194、6.6.164、6.12.121、6.18.67 和 7.3.8 已提供修补。未报告利用该缺陷的攻击。

**參考來源:** [Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw](<https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html>) 

---

📌 **MCP Reference Server Patches 32 Vulnerabilities; AI Agents Interacting with Malicious Git Repositories May Execute Unauthorized Programs**

iThome 透過 RSS headline 報導，MCP 參考伺服器修補了 32 個漏洞，涉及與惡意 Git 儲存庫互動的人工智慧代理人，可能執行未授權程式。

**參考來源:** [MCP參考伺服器修補32項漏洞，AI代理人操作惡意Git儲存庫恐執行未授權程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LbHhGdVlVbzJOS1hPWlhseThfQl9oanFRLVdEY3Q2b2Fid19QU0Z1UnQ3ZjI2SHpGUS1Sc3FSMUl6N1AxYTRzcHFqQkNTdw?oc=5>) 

---

📌 **OpenSSL 發布版本 4.1.1，修補 16 個漏洞**

iThome 報導，OpenSSL 已發布版本 4.1.1，修補 16 個漏洞。

**參考來源:** [OpenSSL發布4.1.1版，修補16個漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5wNGRRc2ZLZzVSZk1qd2tJVk0xZnNKc1hPMFFQdTAySThkanRHcXlrQzRlN0xjekxucDNKX1MxOGdqX0JfTHVYUG0wRnVUZw?oc=5>) 

---

📌 **台灣永盛委外電子發票廠商 PayNow 遭駭，涉及消費者數據**

iThome 報導，台灣永盛委外電子發票廠商 PayNow 發生涉及消費者數據的資安事件。

**參考來源:** [台灣永生委外電子發票廠商PayNow遭駭，涉及消費者資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE01bnhlaG1pLU51SFNMN1gwNy05ZF84LTh5ZzBpQUdYQ2NnUkQxZ2xFUlF6cTA3OUFRYmIxZjZjdG5RZXlNTHVsTmVpNGJudw?oc=5>) 

---

📌 **SAP 發布 12 月例行更新，修補兩個最高 CVSS 評分的危險漏洞**

iThome 報導，SAP 發布 12 月例行更新，修補兩個嚴重程度達最高等級的危險漏洞。

**參考來源:** [SAP發布12月例行更新，修補兩個滿分重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE05dXhWUlV1MGxXaEFiNVV3VTQzZkNfb1pPM2FQbUlWRlBPeG04cjBBRUNIZDc0R0Vjc2owTkVVY2pIcVpZdmVTVWZlZ1RLZw?oc=5>) 

---

📌 **伊朗駭客組織在美國監獄囚犯平板電腦上顯示炸彈威脅**

Bitdefender 報告指出，一個伊朗駭客組織在美國監獄囚犯使用的平板電腦上顯示炸彈威脅訊息。

**參考來源:** [Iranian hacking group displays bomb threats on US jail inmates’ tablets](<https://www.bitdefender.com/en-us/blog/hotforsecurity/iranian-hacking-group-bomb-threats-us-jail>) 

---

📌 **台灣金融監督管理委員會呼籲金融業加速網路安全防護與回應，計劃於明年第一季末淘汰非約定轉帳線上銀行簡訊 OTP**

iThome 報導指出，台灣金融監督管理委員會正呼籲金融業加速網路安全防護與回應措施，並計劃於明年第一季底逐步淘汰非約定線上銀行轉帳的簡訊 OTP。

**參考來源:** [【資安日報】12月8日，金管會督促金融業加快資安防護及應變步調，明年第1季底逐步汰除網銀非約定轉帳簡訊OTP - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9kUkVfRHVBVTVLbVRSbnpGd3NlMzZEY0hNcTNzdlJ3dlJMbE1NZmdtUjJLTkVZWHM2c0lZWkFjUnlOeTlfeVF6aEZxcVF4Zw?oc=5>) 

---

📌 **CISA 警告「代理人型 AI 攻擊」加速入侵，Vectra AI 協助企業 SOC 抓住黃金防禦時間**

iThome 報導指出，CISA 已警告代理人型 AI 攻擊正加速入侵，且 Vectra AI 正協助企業 SOC 獲得關鍵防禦時間。

**參考來源:** [CISA 示警「代理型 AI 攻擊」加速滲透 Vectra AI 助企業 SOC 搶佔黃金防禦時間 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5FQkNvQkxGUjVEUFFvVVBSakJlZlRDaG0xZHc3LXBPREV2SDloV0MwYm5qeU1XMURpR2lySm5sdmItNTQ2QzZLa19pZw?oc=5>) 

---

📌 **WhatsApp 推出裝置端詐騙偵測功能，端到端加密不受影響**

WhatsApp 已開始推出 Scam Alert，這是一項選用的裝置端功能，當來自未知聯絡人的訊息可能為詐騙時，會向使用者發出警告。警告會暫停聊天，並提供寄件者傳訊息的地點以及共同參與的群組等詳細資訊。使用者可以封鎖並檢舉該聊天、將其標記為可信任以繼續使用，或將其傳送給 WhatsApp 以協助改進偵測。WhatsApp 表示，處理過程完全在使用者裝置上進行，訊息內容不會自動回報給 WhatsApp、Meta 或第三方，警告也不會顯示給對方。該功能採用以使用者回報的詐騙對話模式訓練的裝置端機器學習模型，根據對話結構與語言訊號進行機率分類。該功能先在英語廣泛使用的國家提供，其他語言擴展計畫將於明年推出。此次推出緊接 WhatsApp 近期呼籲 iOS 使用者更新系統以防禦 iOS 惡用工具組（如 Coruna 與 DarkSword）之後推出，WhatsApp 說這項工作是其與印度 SEBI 合作打擊投資詐騙的一部分，包括未請自來的股票建議與承諾異常高報酬的投資。

**參考來源:** [WhatsApp Rolls Out On-Device Scam Detection With End-to-End Encryption Preserved](<https://thehackernews.com/2026/12/whatsapp-rolls-out-on-device-scam.html>) 

---

📌 **Linux 核心漏洞允許 IPv6 流量過濾繞過，並已存在自 2006 年**

Xakep 報導稱，Linux 核心存在一項漏洞，可繞過 IPv6 流量過濾，且該漏洞自 2006 年起就已存在。

**參考來源:** [Уязвимость в ядре Linux позволяла обходить фильтрацию IPv6-трафика и существовала с 2006 года](<https://xakep.ru/2026/12/07/cve-2026-139281>) 

---

📌 **FBI：Artex 不會等待人類速度的遏制措施**

Dark Reading 報導稱，FBI 發出警告，Artex 不會等待人類速度的遏制措施。

**參考來源:** [FBI: Artex Won't Wait for Human-Speed Containment Measures](<https://www.darkreading.com/identity-access-management-security/fbi-artex-human-speed-containment-measures>) 

---

📌 **全球332個高風險易受攻擊的Jira Data Center實例在公共網路暴露**

iThome報導，全球332個具有高風險漏洞的Jira Data Center實例暴露於公共網際網路。

**參考來源:** [全球332個存在高風險漏洞的Jira Data Center執行個體暴露於公開網路 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE11Wno3TGQwM2IwUDNfNXVjTDBVSDZiSUdFU0liekU2LWl0SGpFMEJzanc4S21VVGNXRDE2d1NCVGRZcjBCaXQyalk2OXc5QQ?oc=5>) 

---

📌 **Pavel Durov對Telegram遠端程式執行漏洞報導發表評論**

Xakep報導，Pavel Durov已針對Telegram存在遠端程式執行漏洞的報導發表評論。

**參考來源:** [Павел Дуров прокомментировал сообщения об RCE-уязвимости в Telegram](<https://xakep.ru/2026/12/08/telegram-rce>) 

---

📌 **SailPoint揭露2027年身份安全趨勢，AI代理治理缺口與機器憑證攻擊成為焦點**

iThome報導，SailPoint的2027年身份安全趨勢凸顯AI代理治理缺口與機器憑證攻擊為主要關注點。

**參考來源:** [SailPoint揭2027年身分安全趨勢，AI代理治理缺口、機器憑證攻擊成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5NU2FqY0RsMVlaZUxNS0wwQ2NWQjN1dWlvd2JZTlMyZVFNOWhnN2hjQXlWT3EwUDZJY0VqZ2lWV0c2aWNxVXJxZzlGa2I3QQ?oc=5>) 

---

📌 **Flashpoint 揭示 2027 年網路安全威脅趨勢：AI 加速攻擊鏈並重塑網路犯罪模式**

iThome 報導了 Flashpoint 的 2027 年網路安全威脅趨勢，指出 AI 正加速攻擊鏈並改變網路犯罪模式。

**參考來源:** [Flashpoint揭2027年資安威脅趨勢，AI加速攻擊鏈並改變網路犯罪模式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE45TGNIVXQwT204QTdGTnlZcDFqWWZYanZPeTZlemdxQnBWVmt2UkZhYUU2Rzljb1dtRlc1N3FWLUpWY21TR1hOUTBNOUo0Zw?oc=5>) 

---

📌 **Reco 為 Claude Agent 安全新增經 Anthropic 驗證的連接器**

Paypers 報導 Reco 已新增一個經 Anthropic 驗證的連接器，用於 Claude Agent 安全。

**參考來源:** [Reco adds Anthropic-verified connector for Claude agent security - The Paypers](<https://news.google.com/rss/articles/CBMirgFBVV95cUxOVmRibTRmWkhWLUR6T2g3S2JVeVdEc3JJdFUyeUwxZUltNmtSUUhqNGJpeGMwOE5ZNFR3T0d0ZFoyTFVDcFlwSktLR0laalc1Q0IwdkRvcHlmOURGVXB4R05Ycm5ac01lcjVlWXRTR2x2QmdKdmtUWEJtLUJtZ1lvTlo4ajNxc05ybG5lekx2LTJqUGVpbVItSVRoaHdYVEhEUVJ4akI4cVByLXVMTWc?oc=5>) 

---

📌 **存取審查僅是合規演戲；以下才是真正降低風險的方法**

Dark Reading 發布評論，認為存取審查僅是合規演戲，並概述了真正能降低風險的方法。

**參考來源:** [Access Reviews Are Compliance Theater; Here's What Actually Reduces Risk](<https://www.darkreading.com/cybersecurity-operations/access-reviews-are-compliance-theater-what-reduces-risk>) 

---

📌 **OpenText 計劃出售 Webroot 與其他 SMB、消費者安全產品 - iThome**

OpenText 表示計劃出售 Webroot 與其他面向中小企業和消費者的安全產品。

**參考來源:** [OpenText將出售Webroot等SMB、消費性安全產品 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oaGt1MU44VUdnSE1odjVuLXhnSGlmTWZQeFNzMC1BM25MdTZiTGJjbWJqWmd3RzZhMnh6bm1CbTU3QU9NWmFBWVI0aURTdw?oc=5>) 

---

📌 **身分驗證缺失 - iThome**

iThome 報導一項涉及身分驗證缺失的問題。

**參考來源:** [身分驗證缺失 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxOM1ZiNHk3UHRaWjdtUEl2X0FicWY5a094U3F1aXYtRWJ2SllLZy1xVHpweWdkQmRUYkNrSWVSTkQ0cFlkM0QtMjIwbkZpZUJxRU5DR0VWTVdQUThlNDlYVURsY0tmYUpvMlpxckdyRzVsdkVUb0RTdG1nX0oxTS1qdWJ6UTI4MmtIbFBNWkZR?oc=5>) 

---

📌 **Anthropic「最大威脅」？Claude Opus 5.5 悄然在 42.8% 的企業提示詞中重寫條款 - TIKR.com**

TIKR.com 報導，Claude Opus 5.5 在一次測試中，悄然重寫了 42.8 百分比的企業提示詞條款。

**參考來源:** [The “Biggest Threat to Anthropic”? Claude Opus 5.5 Quietly Rewrote Terms in 42.8% of Enterprise Prompts in One Test - TIKR.com](<https://news.google.com/rss/articles/CBMilwJBVV95cUxQQ3hMV3VPLTlUaG4tUWlXbTRVcHA3Sl9yUmMwLVZpclB3UlpOQzNpRzFuUEJyMnRfQWNLMmtUeWx4QXNNMW93eVR0ZTJ1bFg4MmkzY3paTERpNFZXZXQ0cEU4Q3ZTT2gzQ3VIaThnYTEyaWtnT21YNmlIN1RRcWJ0eVZFcVcyQXNlN2hUdy0xYkdVa3pRTFhKaEhRLTNERy1KMmotTXRyQWRjQTltRGlOSGtwTURtcnA4dmdyTFRIZEVuT3JPRE9LODRPbU9BMUNnMVdJSE85RHBMTWY0UjNlVzl6MXNpSGF5aV90a0NBcFlIazdMTDZpbU1DRGxHYWZyUnhmNmhpLThWTmJoOEJPTGtnZWZGdnc?oc=5>) 

---

📌 **Nvidia 報導新資料外洩；駭客聲稱竊取 650GB 包含 Vera Rubin 研發資訊**

iThome 報導，Nvidia 發生另一起資料外洩，駭客聲稱竊取 650GB 資料，包括與 Vera Rubin 研究與發展相關的資訊。

**參考來源:** [Nvidia再傳資料外洩，駭客聲稱竊得650GB資料，包含Vera Rubin研發資訊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBOT2NtNDdRa3dLLVZmMXVaWnVVajFONkNMZEh5OUh0QmtheHQtZUJzcjZFNDI5UUJqRmxMOVlNZFQ3UFlJN01rdlBwZE81Zw?oc=5>) 

---

📌 **Tesla 與 SpaceX 合併談判於 2026 年達成並最終失敗**

qz.com 報導，Tesla 與 SpaceX 之間的合併談判於 2026 年達成，但最終失敗。

**參考來源:** [Tesla and SpaceX merger talks formed and failed during 2026 - qz.com](<https://news.google.com/rss/articles/CBMidEFVX3lxTFBPN2stWWk2VmdSTjl1NmY5UnVXM3JvNUlJXzRUaVJKcHBJR1FqYmhlZnF4RVlMMzN6LVZvNl8yMTFQZGQ4MXQxS0h3M19wTHVsbEs5Yl9QbC1ER283aUstaXZSSXFWaWVDUjRBNzFJbEZaYk4y?oc=5>) 

---

📌 **價格談判失敗，Tesla 與 SpaceX 合併談判瓦解**

iThome 報導，Tesla 與 SpaceX 合併談判因雙方無法就價格達成共識而瓦解。

**參考來源:** [價格談不攏，Tesla與SpaceX合併談判破局 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9FWnRCN1I5LU9HZFFQckN2ZF9ISmxDeHdRWW9sSUF3NTdhbFR4UG9yNXA0Si1zeTJjU3oyQzdWdHJ3cGFSX1kyMk1CZkxuUQ?oc=5>) 

---

📌 **Elon Musk 的公司之間已進行了十年的交易**

根據 Quartz 報導，Elon Musk 的各家公司之間已進行了長達十年的相互交易。

**參考來源:** [Elon Musk's companies have made deals with each other for a decade - qz.com](<https://news.google.com/rss/articles/CBMiW0FVX3lxTE52bWVnMUlXU2pCdm96MlNJUFhXbGFBWm5ScWZqRGVjQUZEZmtXdHFkbDlQajNjVzRBS3ZYM1JFWDI3cGxkSmh4cV9WQnl3LTdUbzdkWVpPNlUyLTA?oc=5>) 

---

📌 **CloudForce 成為 Illumio 在台灣的代理商，以深化零信任安全防禦**

根據 iThome 報導，CloudForce 已正式成為入侵防禦公司 Illumio 在台灣的代理商。

**參考來源:** [CloudForce 正式成為資安入侵抑制公司 Illumio 的代理商 Illumio 深化台灣零信任資安防禦 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE81Vm1ZLTNNaVJGM1FiRHRIVm90eWJNekxOa2h1a1cxT0lKcTl2VzR2ajd5aFlydFRBY0c4WmpXZHVOa3FfUy1ITGVKYw?oc=5>) 

---

📌 **Sophos 被評為 2026 Gartner 魔力象限整合安全營運中心平台領導者**

根據 iThome 報導，Sophos 在 2026 Gartner 整合安全營運中心系統魔力象限中被選為領導者。

**參考來源:** [Sophos 獲選為 2026 年 Gartner® 整合式安全營運中心系統魔力象限領導者 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9nLVlBQWJHR1YxVHV6TmVsOHNRQkVRNEc2bzJvWHhmMGFaRE5SY2kxT1pvdGF3a0NSYVp2TEFSQWZLTGFyTXNSa0plWQ?oc=5>) 

---

📌 **Progress Software 委任 Loren Jarrett 擔任社長兼首席執行長**

根據 iThome 的報導，Progress Software 已委任 Loren Jarrett 擔任社長兼首席執行官。

**參考來源:** [Progress Software 任命 Loren Jarrett 為總裁暨執行長 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBxVjFmcVVZWjlMZnVURG14Zmd3dVh4V3hlYWxsUEduckdsU3kxaV9TbExrel9icTFSMlZjMDVUbG54MEZtQklJSUNxcw?oc=5>) 

---

📌 **Qualcomm 收購台灣新創 SeeXen，深化眼球追蹤與 XR 創新**

根據 iThome 的報導，Qualcomm 已收購台灣新創 SeeXen，以深化其眼球追蹤與擴展實境技術組合。

**參考來源:** [高通收購台灣新創見臻科技，深化眼動追蹤與XR創新技術布局 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBzLTBfN2RTVWo2YmN5THFYaTUzRnAtSVl4cXp6ZkptUGZRZDlJdEpLUVhkNFJOdlVNTnZtdURvV1ZCTXRZUWJ4NDBkTQ?oc=5>) 

---

📌 **Android 木馬 Godfather Tech 利用 AI 鎖定最有錢的受害者**

根據 Xakep 的報導，Android 木馬家族 Godfather Tech 使用 AI 來辨識最有錢的潛在受害者。

**參考來源:** [Android-трояны Godfather Tech используют ИИ для поиска наиболее состоятельных жертв](<https://xakep.ru/2026/12/07/godfather-tech>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261208-1-1796748113276 -->
