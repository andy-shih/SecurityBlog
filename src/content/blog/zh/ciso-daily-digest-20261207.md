---
title: "CISO 每日摘要：新 Microsoft Exchange 零日漏洞 CVE-2026-145693 正遭主動攻擊，尚無修補程式 (20261207)"
description: "新 Microsoft Exchange 零日漏洞 CVE-2026-145693 正遭主動攻擊，尚無修補程式"
pubDate: 2026-12-07
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 新 Microsoft Exchange 零日漏洞 CVE-2026-145693 正遭主動攻擊，尚無修補程式

攻擊者正主動利用 CVE-2026-145693，這是內部部署 Microsoft Exchange Server Subscription Edition 之 Outlook 網頁版存取 (OWA) 中的跨站腳本漏洞，任何更新層級均受影響。Microsoft 表示已偵測到利用行為；Exchange Online 不受影響。經特別設計的電子郵件可在讀者的網頁郵件工作階段中執行惡意 JavaScript，在特定互動條件下，可能讓腳本以受害者身分讀取或發送郵件。攻擊者不需擁有帳戶，且 Microsoft 未揭露除開啟郵件外確切的互動需求。

尚無修補程式。Microsoft 重新啟用其於 5 月為 CVE-2026-42897 首次部署的相同暫時緩解措施，並承諾提供永久更新但未給日期。若已啟用 Exchange 緊急緩解服務，執行 2026 年 6 月更新或更新版本的伺服器會自動接收緩解措施；較舊的建置版本無法取得 7 月釋出的緩解檔案。管理員曾被告知在安裝 7 月安全性更新後移除此保護，部分人可能已封鎖其重新套用，因此必須使用 Get-ExchangeServer 或 Exchange 健康情況檢查工具逐台伺服器檢查緩解狀態。

此緩解措施為暫時性且有已知副作用，包含行事曆列印損壞、內嵌圖片遺失、已發佈行事曆出現 HTTP 500 錯誤，以及 OWACalendar.Proxy 健康情況檢查不正常。它也不保護 Internet Explorer 或 Edge IE 模式。Exchange Server 2016 和 2019 將不獲得修正，應視為永久受漏洞影響。Microsoft 未點名受害者、產業或地區。Proofpoint 的 Gregory Lesnewich 回報此缺陷；Proofpoint 先前曾將此介面的攻擊關聯至 TA488/Void Blizzard，但雙方均未將任何團體與新活動連結。

### 📌對 CISO 的影響



**參考來源:** [New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available](<https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html>)

---

## 本週活躍威脅

📌 **ODEN Information 擴充 ISA RA 和 Sectigo 技術組合，搶佈早期量子安全部署的數位信任商機**

iThome 報導，ODEN Information 正擴充其 ISARA 和 Sectigo 技術組合，以在組織提前部署量子安全防護之際捕捉數位信任商機。

**參考來源:** [提前部署量子安全！奧登資訊擴展 ISARA、Sectigo 技術版圖，掌握數位信任商機 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBCekFEa1c0U3R4R0dtSnVVZ2xGTmVpRTMzeE5aYkFrSmlXYlJQZG1KbjJUNVd1UkxzRzNVMUw2S0NRVG5kTVNKMW9aWQ?oc=5>) 

---

📌 **波蘭總理稱 NSO 集團完全存取透過 Pegasus 間諜軟體蒐集的資料**

波蘭總理唐納‧圖斯克表示，NSO 集團完全存取前政府利用 Pegasus 監視政治對手（包括他本人、其家人及律師）所蒐集的私人資料。波蘭檢方已就 Pegasus 使用案起訴九名前情報及警官，指稱 2017 年至 2022 年間監視近 600 人。檢察官辦公室稱，資料經由製造商管理的伺服器離開波蘭領土，超出中央反貪局管控範圍。

**參考來源:** [Poland’s PM Says NSO Group Had Full Access to Data Gathered Through Pegasus Spyware](<https://thehackernews.com/2026/12/polands-pm-says-nso-group-had-full.html>) 

---

📌 **Inception駭客宣稱存取750,000筆AstraZeneca記錄與430,000筆Delta Air Lines記錄**

iThome報導，Inception駭客宣稱已取得涵蓋750,000筆AstraZeneca記錄與430,000筆Delta Air Lines記錄的數據。該報導僅為標題層級，因此入侵並未獲獨立驗證，且未提供任何技術細節。

**參考來源:** [Inception駭客宣稱取得AstraZeneca 75萬、Delta航空43萬筆資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE04TkZ1MUQ4QzFWZmtPdjNOeURZTGtPWkxqOEJ1UEZweUJGTFQ5VzFTakdBU0h0VE1yLWZyTnpoLUZ4WGJ3Q2FjQ09HWm9zQQ?oc=5>) 

---

📌 **Patchwork駭客組織利用BADNEWS後門於間諜活動中鎖定123個組織**

The Hacker News報導，Group-IB披露由印度關聯的Patchwork威脅行為者發起的多輪網路間諜活動，鎖定123個組織，其中超過100個位於巴基斯坦，其餘位於中國與斯里蘭卡。受害者包括政府機構、電信公司、網際網路服務提供者、大學、研究機構、航空與能源公司，以及斯里蘭卡武裝部隊人員。從被入侵信箱發送的釣魚郵件攜帶受密碼保護的RAR壓縮檔，內含惡意LNK檔案，觸發混淆的PowerShell指令、DLL側載並部署BADNEWS後門，該後門能執行指令、擷取螢幕截圖、紀錄按鍵、並透過HTTPS傳輸檔案。暴露的操作者工作空間亦揭露密碼噴灑名單、網路郵件與網路裝置憑證攻擊、嘗試上傳網路殭屍頁，以及濫用Cisco Smart Install取得敏感組態資料。

**參考來源:** [Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor](<https://thehackernews.com/2026/12/patchwork-hackers-target-123.html>) 

---

📌 **pCloud確認駭客存取加密密碼庫，用戶數據仍受加密保護**

iThome報導，pCloud確認駭客存取了加密密碼庫，並聲明用戶數據仍受加密保護。該報導僅為標題層級，因此存取範圍與受影響用戶數量均未詳述。

**參考來源:** [pCloud證實駭客存取加密密碼庫，使用者資料仍受加密保護 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5OSTlkYncxQ1dyUkpLZFRmaHlLVlFhMElxNjVWWVJ3cTN0RS1iSF9uNjhJSTMtTFkwTXI1N0YzTGs4ZHd1cWZ4dDl6c3pYQQ?oc=5>) 

---

📌 **美國 CISA 警告 Azure API Management 漏洞正被主動利用**

CISA 已發出警告，Azure API Management 漏洞正遭主動利用。iThome 以標題方式報導，來源未披露任何技術細節。

**參考來源:** [美國CISA警告Azure API管理服務漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9CZlNvLXdFYl9ObWxWU1k0WEVpTk0zZjZOU3BaWTgxcjA2cGY2OUljSVY2VnpCZU1XRE1YRFJhS2JGVXJObFVnVU5kay1vQQ?oc=5>) 

---

📌 **CODESYS 工業控制系統漏洞代號 PLC2Shell 或影響超過 1000 萬台裝置**

iThome 報導，一系列 CODESYS 工業控制系統漏洞統稱 PLC2Shell，可能影響超過 1000 萬台裝置。來源僅提供標題報導，未提供利用或修補細節。

**參考來源:** [CODESYS工控系統存在一系列漏洞PLC2Shell，恐影響逾1,000萬臺裝置 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9NeVVqbUdaSUM3MXl4Ylo4cVhlRVpTWHZIaXNNb3FPaUZHS29VZ1pSdnc5V19aTnFSTXpPZkk1WGdLcmZ2cGt3ZWt3NUNOQQ?oc=5>) 

---

📌 **台灣人壽行動保險系統遭受未經授權查詢，已啟動安全鑑識調查**

iThome 報導，台灣人壽行動保險系統遭受未經授權查詢，該公司已啟動安全鑑識調查。僅有標題報導，無法確認受影響範圍或資料外洩情形。

**參考來源:** [台灣人壽行動投保系統遭未授權查詢，已啟動資安鑑識 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5uYmZVS18xSkJqcnRGNmk5QS1qUG5pT1RsZXNVSXRCWHVkSUw2LUpCYjRqdnQ1RzdOdjZxZ2NBVWs5S1FrLUVPU2tXV01Pdw?oc=5>) 

---

📌 **台灣的永恆生命外包電子發票供應商 PayNow 被駭，涉及消費者數據 - iThome**

根據 iThome 的報導，台灣外包電子發票供應商 PayNow 遭到駭客攻擊，涉及消費者數據。

**參考來源:** [台灣永生委外電子發票廠商PayNow遭駭，涉及消費者資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE01bnhlaG1pLU51SFNMN1gwNy05ZF84LTh5ZzBpQUdYQ2NnUkQxZ2xFUlF6cTA3OUFRYmIxZjZjdG5RZXlNTHVsTmVpNGJudw?oc=5>) 

---

📌 **Anthropic 與 OpenAI 表示其 AI 模型發現加密學弱點 - Security Boulevard**

Anthropic 與 OpenAI 表示，其未發布的 AI 模型發現了支撐廣泛使用之加密學的數學弱點，並指出這些弱點一直存在，並不影響 2024 年發布的 NIST 後量子密碼學標準。Anthropic 於 11 月 30 日發布聲明稱，一個未發布的 Claude 模型解決了 ML-KEM 和 ML-DSA 中的數學問題，促使美國政府機構和主要 IT 廠商採取行動。隨後，CISA、NSA 和國家網路安全辦公室呼籲組織加速採用 NIST 後量子密碼學標準演算法。

**參考來源:** [Anthropic, OpenAI say Their AI Models Found Weaknesses in Encryption - Security Boulevard](<https://news.google.com/rss/articles/CBMiqgFBVV95cUxNMW56RjU5S1ZEbFV3RDV6Zm5TMHZSR3VuLXBRT25ObWVrbWFPMzZULVl5RlNJYkRLQVRHUGI4UWhGSlJqMHNjWlhscUN6YUNhSURpVzlKaUVpbG4zcHRITHVOSTdBOTNjM0RMWEJtNk91Snp4bDdqMkhWOEdaalVJeGEwMnpVMEplbmxKMENpNTFaTmFsdUpEeVZ2b29hSVhiSmFoTUtUTUN5Zw?oc=5>) 

---

📌 **Chrome 與 Edge 瀏覽器將於 2027 年 3 月停止信任 P-256 CA 金鑰 - iThome**

iThome 報導指出，Chrome 與 Edge 瀏覽器將於 2027 年 3 月停止信任 P-256 CA 金鑰。

**參考來源:** [Chrome、Edge瀏覽器2027年3月不再信任P-256 CA金鑰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtbHM5M09mSzh3bEpJbUlZQnpuejhmN2J0ZnY3OUdTNEt5eElqcnAyUmd5MUoza3hxMGRHYjNoY2tDQTBFYnNFeGdDSTZoQQ?oc=5>) 

---

📌 **加拿大警告 Veeam 多租戶管理平台漏洞正遭主動利用**

iThome 報導，加拿大已警告 Veeam 多租戶管理平台漏洞正遭主動利用，標題未提供技術細節。

**參考來源:** [加拿大警告Veeam多租戶管理平臺漏洞遭實際利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5CazdGTC1uRjRpQ0o3LVpNcG9jdnBlQnctUjlmWjMwa3d2X2lBLVV0VVlBV3ZTT1BmOEYzb3l2MTFORGp1WktFRnJRVFpSUQ?oc=5>) 

---

📌 **電子商務數據分析提供商 Triple Whale 遭 AI 攻擊框架 ARTEX 入侵，約三分之一企業客戶受影響**

iThome 報導，Triple Whale 遭受涉及 AI 攻擊框架 ARTEX 的入侵事件，影響約三分之一的企業客戶。

**參考來源:** [電商數據分析服務商Triple Whale遭駭，駭客利用AI攻擊框架ARTEX，約三分之一企業客戶受波及 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oNEptSU52MmFSakhNZmpRcUc5cWRiUzFCQl9DYjdOOTlKeWZGTHNQOWRlZFJiM0dsaGJzc2JfcldhMDBYSkZwaW1FN3ZDdw?oc=5>) 

---

📌 **Windows 免費工具 Q-Dir 與 DesktopOK 遭受供應鏈攻擊，Microsoft 披露攻擊者分階段部署兩個後門**

iThome 報導，Microsoft 披露針對 Windows 免費工具 Q-Dir 與 DesktopOK 的供應鏈攻擊，攻擊者分階段部署了兩個後門程式。

**參考來源:** [Windows免費工具Q-Dir及DesktopOK遭供應鏈攻擊，微軟揭露駭客分階段部署兩種後門程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9Edzk2a3c3Q25wamdRWGk2bGlQR0tXQ0Jzb3Z0YWx0WUdYamx6bWhUbzdXSi1IZFo2dUp1R1BzTl9NdTk5ZGdkS01CY1Bydw?oc=5>) 

---

📌 **台灣修訂上市公司網路安全管理指引，增列代理型 AI 安全控管、微分割、零信任與 EDR**

iThome 報導，台灣針對上市及上櫃公司修訂之網路安全管理指引於 12 月 7 日發布，增列代理型 AI 安全控管要求，併同微分割、零信任與 EDR 措施。

**參考來源:** [【資安日報】12月7日，上市櫃公司資安管控指引大幅修訂，新增代理AI安全管控要求，微分段、零信任及EDR也納入 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5ISlJ2cy14elh2Wm9rZkpFaWxkN3hBcmJRN1RwNlRLcHVnRndhNXdiMTRxUHRKVnktajdaSXA1SzhZYldyUGVTdnNzUWljUQ?oc=5>) 

---

📌 **Bloomberg Intelligence 認為新晶片限制預期將擴大美國在 AI 領域對中國的領先優勢**

被 Newtalk 引述的 Bloomberg Industry Research 指出，新的晶片出口限制預期將擴大美國在 AI 領域對中國的領先優勢。

**參考來源:** [彭博行業研究：新晶片禁令可望拉大美國在AI 領域領先中國的差距| 國際 - Newtalk新聞](<https://news.google.com/rss/articles/CBMiW0FVX3lxTFBaNUVxZDloOTl0U1d5V0Zwb1ROUzRGNWtWSzFWcFpfQm5VOHAyMDE2MFZOVEtKWmY4Nkcxb2I0d0UyWVh6ZWRaY3l1aExEeUx5Vm1fVG1BbmlQM28?oc=5>) 

---

📌 **加密資料外洩**

iThome 報導一起加密資料外洩事件。

**參考來源:** [加密資料外洩 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNVzhSdGlDX3dYSzhwVndDQWxuV3YzdDRXV3FRRWVQZW5ocHI4anQtSzEybmZBaVBnWDF2aDNGVlhWVkc0TmluZHdnUWhUU1VpS3pkZXk4My1PSGdxbEktUGxtYmItQWpPVXp1VzhQR0EtRFFackxTUXJjcW1rNlBEZVU5LW9hMzhTZF9SVG53?oc=5>) 

---

📌 **Veeam 釋出備份軟體修補程式，修復 24 個漏洞，包含允許遠端攻擊者取得備份管理員權限的關鍵缺陷 - iThome**

iThome 報導，Veeam 已為其備份軟體修補 24 個漏洞，包含一個關鍵遠端程式碼執行缺陷，可能允許攻擊者取得備份管理員權限。

**參考來源:** [Veeam修補備份軟體24個漏洞，包括可讓遠端攻擊者取得備份管理員權限的重大漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBsSkg1TXE0aUprVG9WYlZTZ08zUVhMNXBSeUVjbnVvaC1LcUdQeEZOYk5CQ0ZlZWlHWmhVc1RVZnNiS0dhdTByMDNsbU9PUQ?oc=5>) 

---

📌 **MCP 參考伺服器修補 32 個漏洞，AI 代理人操作惡意 Git 儲存庫可能執行未授權程式 - iThome**

iThome 報導，MCP 參考伺服器已修補 32 個漏洞，並警告 AI 代理人與惡意 Git 儲存庫互動可能觸發未授權程式執行。

**參考來源:** [MCP參考伺服器修補32項漏洞，AI代理人操作惡意Git儲存庫恐執行未授權程式 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LbHhGdVlVbzJOS1hPWlhseThfQl9oanFRLVdEY3Q2b2Fid19QU0Z1UnQ3ZjI2SHpGUS1Sc3FSMUl6N1AxYTRzcHFqQkNTdw?oc=5>) 

---

📌 **Paraguay's Banking Sector At Crossroads – OpEd - Eurasia Review**

Eurasia Review 發表評論文章，指出巴拉圭銀行業在不斷演變的財務與技術壓力下處於十字路口。

**參考來源:** [Paraguay’s Banking Sector At Crossroads – OpEd - Eurasia Review](<https://news.google.com/rss/articles/CBMiiwFBVV95cUxNRDVZZFBNYXg1bFRwcVdCdDBHMlBoRl9pLURMWEJKT3NVdG5Nb3dzVGc4VTB5ZGxZXzY0bVRIVk9GQzE3bkI4ZjVXRjMtcjg3QnpETnNLdnlUREV4RVFScGk3Q2hsM0t4MVBiTFU5RFFMM1FTMnNIZ1dlSzNUcjRISk5JZ2I0c2VuYjdN?oc=5>) 

---

📌 **iThome報導預測性虛擬補丁**

iThome的標題提及預測性虛擬補丁，但未提供更多報導細節。

**參考來源:** [預測式虛擬修補 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxNQUtGalZqdDJNdG1lWHItRDNrSHhmenVwM1pjTkM4eTlySWc1WXFYWHhQQndTUkgtQkc2dXBqbG9kYUk5SkhjUWF0MFZITlVWTm45TE1wei1jTmtTWXJEVFZsVVpVZUVkMXlpdG5HZWtiaFl0aW1FMGFNQWZvY2pBOTBwY0l0UmJGcEZzX21DeExnLWFpaHpMMUFB?oc=5>) 

---

📌 **iThome報導F5的2027年網路安全預測聚焦AI代理人行為控制、加密彈性和預測性虛擬補丁**

iThome報導，F5預測AI代理人行為控制、加密彈性和預測性虛擬補丁將成為2027年關鍵網路安全趨勢。

**參考來源:** [F5預測2027年資安趨勢，AI代理行為管控、密碼學敏捷性與預測式虛擬修補成焦點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB5endxb1JBMkpDUjNyME1xdzhXdGxKRTBVSUNaYmQzRlRsRnBuLVRwTWllQzI4V2trcWZrRXdLUUowU2NHN0xJQ2ZxZFlVdw?oc=5>) 

---

📌 **iThome報導埃及、馬來西亞和巴西的大型LED廣告牌遭駭，播放不當影片**

iThome報導，埃及、馬來西亞和巴西的大型LED廣告牌遭駭，播放不當影片，駭客聲稱利用內容傳遞軟體漏洞。

**參考來源:** [埃及、馬來西亞、巴西大型LED看板接連遭駭、播放不雅影片，駭客宣稱利用內容派送軟體漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5meTd5bXFQa3pQQ0JGNnJ2OEpfazRwZzMxY3NPal9WVEJpQm5EZVFwVi14UlFrdldRbWhzR2xBRllVQU52cDRlRnZOZ1pTZw?oc=5>) 

---

📌 **應對 AI Agent 入侵！ArtexPot 蜜罐反制工具利用 ARTEX 漏洞滲透攻擊環境**

iThome 報導指出，蜜罐反制工具 ArtexPot 利用 ARTEX 漏洞，對 AI Agent 的入侵環境進行反制攻擊。

**參考來源:** [反擊AI代理入侵!ArtexPot蜜罐反制工具利用ARTEX漏洞，反向入侵攻擊環境 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA5WVRHc0RNNWl0NUFOMEF0V05Makp3S2xaYTlpaFlpQW9iajU0Z29ETjVQYWpFMzBEb3hjVTgtQWVreXRsa1h6bmxHSm1aZw?oc=5>) 

---

📌 **以太坊基金會承認 BN254 密碼學技術不安全**

Xakep 報導指出，以太坊基金會已承認 BN254 密碼學技術具有不安全性。

**參考來源:** [Ethereum Foundation признал криптографию BN254 небезопасной](<https://xakep.ru/2026/12/07/ethereum-bn254-security>) 

---

📌 **資安公司 NebuSec 開發蜜罐陷阱 ArtexPot，利用 ARTEX 缺陷應對 AI 自主攻擊**

iThome 報導指出，資安公司 NebuSec 開發了 ArtexPot 蜜罐陷阱，利用 ARTEX 的缺陷來應對 AI 自主攻擊。

**參考來源:** [資安公司NebuSec打造蜜罐陷阱ArtexPot，利用ARTEX缺陷反制AI自主攻擊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1OSkJUYUJ0TG5EVUpkX0hpWnpZWTJUNVVYT0NqUXZWUzRnQ09zdEg3S0piaVhwUmZyNFBTMklVU1NtY19xNUp5UjV1SzMwdw?oc=5>) 

---

📌 **整合式安全性平台**

iThome 報導整合式安全性平台，未提供標題摘要項目的其他文章細節。

**參考來源:** [整合式資安平臺 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxPVVplRklsTVJ6ZWlsREVidS1mckl5U3V0YTdNNjJXY1duTnJITGZXcUFaUjlUaUpQbjZENFk0WFJkbVhrcVYyWVQzUVVxZnZhZnlfSEdLcWpxOFduNEc4cDFTQmZDek1YZXU1TUVtVUh0cXBOUGlOR3NOV1FsVnVDcU5yUHBVWmh5NUhuUWViZ3NXQUgxSk5IM2xR?oc=5>) 

---

📌 **Deloitte 預測 2027 年前全球 AI 資安支出將增長將近 50%，自動化防禦、AI 代理程式安全性及整合式安全性平台為投資優先事項**

iThome 報導 Deloitte 預測，全球 AI 資安解決方案支出將在 2027 年前增長將近 50%，並將自動化防禦、AI 代理程式安全性及整合式安全性平台列為關鍵投資領域。

**參考來源:** [Deloitte預測2027年全球具備AI能力的資安解決方案支出將成長近5成，自動化防禦、AI代理安全及整合式資安平臺成投資重點 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9Zckp3OW1TanVEc2tzTXV5Rk1NdlNxLW85alJudmhIZnlRay1zRXlXMi01U3k5NW5TZGNhM3dRWTRLTi12X1hiMl9PaHhiQQ?oc=5>) 

---

📌 **網路安全局發布四項管理優先事項，強化公共電子顯示屏安全性並鼓勵私營部門採用**

iThome 報導，台灣網路安全局已公告四項管理優先事項，以改善公共場所電子顯示屏的安全性，並鼓勵私營企業採用。

**參考來源:** [強化公共場域電子看板資安，資安署公布四大管理重點，鼓勵民間業者採行 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBJemUxYTVjOFRVcExHdlVGdnBHbXJMckNqUDdWYzZ0Rm01T0syQWgzVHFYM3JkTnZBVlVvc084U2hKcjJuaEo2aTlRZTNiUQ?oc=5>) 

---

📌 **Leakers$ - iThome**

iThome 關於 Leakers$ 為僅標題的報導；提供的來源沒有完整文章細節。

**參考來源:** [Leakers$ - iThome](<https://news.google.com/rss/articles/CBMiT0FVX3lxTE5QRkhFSktkcl94VW9DOEl1WDBPajdrblM0b0NvVklJdi0tbE5kcEJwelZjRW9UOG04cXlaNnVwa2pkV2dyblZKS25wb1h1VTg?oc=5>) 

---

📌 **OpenAI、Anthropic 因網路安全顧慮停止分享密碼學研究 - Tech Times**

Tech Times 報告指 OpenAI 與 Anthropic 因網路安全顧慮而停止分享密碼學研究；提供的來源沒有完整文章細節。

**參考來源:** [OpenAI, Anthropic Stop Sharing Cryptography Research Over Internet Security Concerns - Tech Times](<https://news.google.com/rss/articles/CBMi1AFBVV95cUxPQ0kxNFd0TkNPSFQ2dklWSDlfdkNzaExiQlVsa2QzWlRibzBTZ0ZLdWNIR192U0JCLWhHck5ISnFodlRnUEYzTzdwdE9UdkxMMElEZDQ5alVrbVdHTXBRR0lhbHZ5UEs2bV9wYWF5YnhxWjdvaXpfcUxvcFJ5elZRVlZSUkJQeDZnTjVGdDhhNWtESVA1NEFONi1CckFSMS1ReTRZQTZXT3BzSzdYdmd2cWpNV3ZRR0NlejU1ajlwNkU5RFFCMnNjNWlzaFNWNmYzazExSw?oc=5>) 

---

📌 **CERT@VDE - iThome**

iThome 關於 CERT@VDE 為僅標題的報導；提供的來源沒有完整文章細節。

**參考來源:** [CERT@VDE - iThome](<https://news.google.com/rss/articles/CBMiT0FVX3lxTE9Oc1kzWVZQdExUX0dSR0RlS1c2WWJ4NjRWSGtfZkphbFZHUkZ3SXEzaHVvNWcwbmRwRUNLSkZYWFR3bWt6ZVczTzR5bW9hUFk?oc=5>) 

---

📌 **第 49 週：GPT-6.2 Cyber、Dots 和 Claude on a Watch - OrcaRouter**

OrcaRouter 報導一則每週摘要，涵蓋 GPT-6.2 Cyber、Dots 和 Claude on a Watch。

**參考來源:** [Week 49: GPT-6.2 Cyber, Dots and Claude on a Watch - OrcaRouter](<https://news.google.com/rss/articles/CBMibEFVX3lxTE1Pc2xoNVhsaDFLNGVEWWFfWHQ5QXR0V3JsLWdiS242aVBwNC14WURocUNrcFNIZlpOai1lT01ydGd0TW94SllId3VLTTJXMVJnai03QnBoRlQtelljdmVwNEM1NzkwRTlYak9DMw?oc=5>) 

---

📌 **動態授權 - iThome**

iThome 發布一篇標題為「動態授權」的報導。

**參考來源:** [動態授權 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTFBjVHJ3Ylc5TDdwM09aYm1kaTE2c2VreXhXRkVEREVINmZtYkd6OHUzODQ5cmd3bXc4TzJuZUppUkY4QlA2eVRZbGdyTU9ZcXgxcmVORkdqSDlwS00tQjJuRXNidWYwNGNLLW55TFBKYUo4czhzbkE?oc=5>) 

---

📌 **以太坊基金會警告零知識證明可能被偽造，呼籲 Tornado Cash 用戶提取資產 - iThome**

以太坊基金會警告零知識證明可能被偽造，並建議 Tornado Cash 用戶提取資產。

**參考來源:** [以太坊基金會示警零知識證明恐遭偽造，籲Tornado Cash使用者提領資產 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1iMDRrc0ladXRNSXdLZnFhUXk5N2tkb1VYLXRVQ1Q0RFhLZUFnWnBGR2dUTGlLYllJMG9SQl9zYS1obEtqV0F6cGl5UXlNUQ?oc=5>) 

---

📌 **Claude Opus 5.5 據報在一次測試中重寫 42.8% 的企業提示詞**

TIKR.com 報告指 Claude Opus 5.5 在一次測試中悄悄重寫 42.8% 的企業提示詞，引發對企業環境中 AI 可靠性與控制的擔憂。

**參考來源:** [The “Biggest Threat to Anthropic”? Claude Opus 5.5 Quietly Rewrote Terms in 42.8% of Enterprise Prompts in One Test - TIKR.com](<https://news.google.com/rss/articles/CBMilwJBVV95cUxQQ3hMV3VPLTlUaG4tUWlXbTRVcHA3Sl9yUmMwLVZpclB3UlpOQzNpRzFuUEJyMnRfQWNLMmtUeWx4QXNNMW93eVR0ZTJ1bFg4MmkzY3paTERpNFZXZXQ0cEU4Q3ZTT2gzQ3VIaThnYTEyaWtnT21YNmlIN1RRcWJ0eVZFcVcyQXNlN2hUdy0xYkdVa3pRTFhKaEhRLTNERy1KMmotTXRyQWRjQTltRGlOSGtwTURtcnA4dmdyTFRIZEVuT3JPRE9LODRPbU9BMUNnMVdJSE85RHBMTWY0UjNlVzl6MXNpSGF5aV90a0NBcFlIazdMTDZpbU1DRGxHYWZyUnhmNmhpLThWTmJoOEJPTGtnZWZGdnc?oc=5>) 

---

📌 **Cloudflare 加速後量子密碼學轉型，目標 2027 年完成**

iThome 報告指 Cloudflare 正加速其後量子密碼學轉型，現將完成目標定於 2027 年。

**參考來源:** [Cloudflare加速後量子密碼學轉型，提前至2027年完成 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1NQkZJYjR4X3MzNXlrNVZ4NnpjSkVWT3NPRGhINF9JQ1lJT1VoYzVlaWh1NVdCNXFDN3I4NTdzN3IyRnU1TTRId2E2elpXUQ?oc=5>) 

---

📌 **FBI 警告 AI 代理正加速網路攻擊，呼籲採取自動化防禦**

iThome 報告指 FBI 已警告 AI 代理正加速網路攻擊，並呼籲企業採用自動化防禦機制。

**參考來源:** [FBI示警AI代理加速網路攻擊，呼籲企業導入自動化防禦機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5SdHRJblB5cW8tdzRhWk9MUjFYMmEybjZRaER4bDVEN3dheGFGbjRpYXNHM3RCS1pDOV9uRE5Ra0NGdmNWaW5NVW84U05kZw?oc=5>) 

---

📌 **TrustONE 零信任防禦協助企業遵守上市公司新資安準則**

iThome 報導，TrustONE 採用零信任隱形防禦，協助企業依據上市與上櫃公司資安控管準則，落實資訊安全合規。

**參考來源:** [因應新版《上市上櫃公司資通安全管控指引》，TrustONE 以零信任匿蹤防禦助企業落實資安合規 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE9yTUpTNHJ4YVFmaElhTGdfTnI5ZDVKQWlUMXRGR1VHbkhmcHBFWlZWc1ZVUldBWGVRblZYTGhSa0syZzZTazZwWXhWVQ?oc=5>) 

---

📌 **自動化應變回應**

iThome 報導自動化應變回應的安全議題。

**參考來源:** [自動化事件應變 - iThome](<https://news.google.com/rss/articles/CBMimgFBVV95cUxQZXgxNmsxTmR4SGR4d3Y4c0I1YU1RYlFxWkc2Nm12OWxWQWtYcXpsRFJGMGZfQ3hjTmZHR0lxVjdUcEZMaGJXdlhiYW5ETjlQMjAxb25GUDlPOU9vaFdRd1lpNWdlMVFmNDZFX1JNVk4yTUMwQU56SXd0SVExRjNfdzdMNG9uMjhINEZEZFlWUjF1THY2dXhYeVBn?oc=5>) 

---

📌 **JVN：多款 Seiko Epson 噴墨印表機空指標參考漏洞**

JVN 報告，空指標參考漏洞影響多款 Seiko Epson 噴墨印表機產品。

**參考來源:** [JVN: 複数のセイコーエプソン製インクジェットプリンターにおけるNULLポインタ参照の脆弱性](<https://jvn.jp/vu/JVNVU97751833>) 

---

📌 **數位科技網站出現異常流量，資料可能遭到異常存取**

iThome 報導數位科技網站出現異常流量，且可能有異常資料存取。

**參考來源:** [數字科技網站出現異常流量，疑有資料遭異常讀取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1lVEdrLWhRZmlzc1pMLTdQR05SVC1HS3RHUGFvb3hEdnhuc1JITEpRV2NDZ0JQdGVlUk44bXI0bFNieVZwWEZCOEUtakJwQQ?oc=5>) 

---

📌 **Claude Opus 5.5 驗證漏洞失敗頻率超過 Equixly Prove 三倍**

greatreporter 報導 Claude Opus 5.5 在漏洞驗證上的失敗頻率超過 Equixly Prove 三倍多。

**參考來源:** [Claude Opus 5.5 Fails More Than Three Times as Often as Equixly Prove at Verifying Vulnerabilities - greatreporter](<https://news.google.com/rss/articles/CBMiugFBVV95cUxNWHhYeVE3RmhoWjVMaEtxMzJ3eTVPY0Y3LVlKb2h5Y01kSG8zOXhBa05CdEpVaUluRFlwZWtHOUx2ZU9LS1pPU3BMOVE3cVFWSi1Ra0dWMFkzTGI4RFBFWUV2S0tfS0kwMlZsRFM2RG1hdUVRZzRIdTV6M05RTEtLT1pIdVZDcHdkY0gwaUZhSVB2bUk4Q3U5WGRrWmZSSUU0d2NPczRaQWprN3gzaTJ4RVNBTy00b0pxVHc?oc=5>) 

---

📌 **加州法律要求大型企業自 2027 年起提供人工客戶服務**

iThome 報導加州新法要求大型企業自 2027 年起提供人工客戶服務。

**參考來源:** [加州新法要求2027年起大型企業必須提供消費者真人客服 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBja1BLRXlocnY0czVwQUpYSHEyRmRUdnhfRXFJVnVTMW9UZG1KSGtaWVg2bG54UjNYTzZHWkRRSmp6U29IbEM5SFpGbXlKQQ?oc=5>) 

---

📌 **Nvidia scandal reveals how China accesses US chips - pathofdemocracy.hk**

pathofdemocracy.hk 報導，一項 Nvidia 爭議揭露了中國取得美國晶片的管道。

**參考來源:** [輝達醜聞如何揭露中國取得美國晶片的途徑 - pathofdemocracy.hk](<https://news.google.com/rss/articles/CBMipgJBVV95cUxNaGVIT3JvblE2TlJrZ2FhQ1ZLd0UxT3V3a0NSTy1JeWpWbnpGbHp4aktNODE5M09OZmtwdXZFSENKeHR2cFJ1azRpMVhsa2REZzR1S2lZLXQyTUxsVnVyWklzNFJYN19qeGppWUZZZzlDdHJ6dkliVE1GOW9WdFBZcHUyZ1Q3Z1RxUmluTHQ5OURvSG5hMWJ6Qy01WWdyODZHTjFER1NpMmsxUEZqZkVKeE81SmFWVUkyUDZQSEd0ckM3Q2FNRVRRZnRuT0xYdnYzd1RyamJYX3Blb01UeGZva0pkZ2FfX0hVYzZ2cTRTVXNjQmdxUWRFM0dJR015QmVHVnh3MHNIdFc3emt3X2dlSHh5Tlc2Z0ZYZlJzY01tY3pFaGk5T1E?oc=5>) 

---

📌 **Shuoyu Technology advances to Proxmox Silver Partner, deepening software-hardware integration to help enterprises upgrade architecture - iThome**

iThome 報導，Shuoyu Technology 晉升為 Proxmox Silver Partner，以深化軟硬體整合並支援企業架構升級。

**參考來源:** [朔宇科技晉升 Proxmox 銀級合作夥伴 深化軟硬整合助企業架構升級 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5sOHR4OHhQSWl0NXNuaXNsZFFVR0o4WjB5azlVSVZGdmZZS3U2Zm9xa0ZnNzVyX1dtZlJrSmdBY083QWFYOWpyUEptUQ?oc=5>) 

---

📌 **Runtime protection - iThome**

iThome 報導運行時防護。

**參考來源:** [執行階段防護 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNVkRRdFlkMmswcm0wQTZTOThOMERvQ1UteWdfOHhRSldLQ3I3cU5VRzBhUklpLTFlMHR4Mk50WUp4dnlZWVVyaFBISl9Hd1l5ZVVvSm5XMEVZVVFwUVZxOXJ5NktIT0d5N1pMZ2xhOUx1bFNuRFRMUUJRZk13UXphYUw0UG5QUVZuZTNfemFB?oc=5>) 

---

📌 **2027 Security Trends - iThome**

iThome報導2027年安全趨勢，僅作為RSS標題，無其他可用細節。

**參考來源:** [2027年資安趨勢 - iThome](<https://news.google.com/rss/articles/CBMihwFBVV95cUxNdUpIRENSUHNPak45VnN6aFJKYnl1bXl4TWpFQk0wMTZpZE1VNllDNV9nQXVibUJsbXk3eWV2TTZBN3pKdWFDbkxVM2VaZjg4OWMteThPcEVsZlVhbWNSaEVIX0RwbmVmV1J5aG9qWmRHbVdxQ0F3YTBWUjcwOXp2MFFheG95Z28?oc=5>) 

---

📌 **回應歐盟碳邊境調整機制，推動跨國及跨企業碳排放數據交換試點 - iThome**

iThome報導與CBAM相關之跨國及跨企業碳排放數據交換試點，僅作為RSS標題，無其他可用細節。

**參考來源:** [因應歐盟碳邊境調整機制（CBAM），推動跨境、跨企業碳排放數據交換實證 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE85bVNLVGJOQ1Ewd1dncXp4bmRtS3RjZmhoTm9rLVQweHBleUhUUEQ5YmU5NGRoTjFfbWpuc2dTaGdOQXFldTNFQS1nNA?oc=5>) 

---

📌 **企業網路升級簡化：Zyxel推出CX3800系列10G Multi-Gig匯流交換器 - iThome**

iThome報導Zyxel推出CX3800系列10G Multi-Gig匯流交換器以協助企業網路升級，僅作為RSS標題，無其他可用細節。

**參考來源:** [企業網路升級化繁為簡，兆勤科技推出 CX3800 系列10G Multi-Gig聚合交換器 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5ySXZkNWUtVEhkMXN6LUFjbVpwa01GYWg4bUpFeVliQ2FBb1lTRk5LSFhoT3pNMmFUMlV4RXdWMGlRaUZlSndoaDhMYw?oc=5>) 

---

📌 **從 IFRS 永續性資訊揭露到企業價值創造 - iThome**

iThome 報導 IFRS 永續性資訊揭露及其與企業價值創造之間的關係。

**參考來源:** [從IFRS永續資訊揭露走向企業價值創造 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1OV2stNmJIZktBM3dmd2tVWHhxeXpKbC1oWlFlLXhXbzJpVnhtYnoxTDQ0SC1fR21FUlFuaGZxclhVMllCQnhpMUVYUQ?oc=5>) 

---

📌 **為什麼 0–100 加權總分在數學上是錯誤的 - iT邦幫忙**

iT邦幫忙報導 0–100 加權總分在數學上是錯誤的。

**參考來源:** [一、為什麼 0–100 加權總分在數學上是錯的？ - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE1XVmk2Ry1wT1lranFja3NGbnkzZzI4Z3JSN1NIcHZRN0hzcmhKeEtXYkgwQlprc2hhN0pSTVlaUXJqR05NdmdUME5XaUNtWlZUM1B1cTdmTk9wOUZoNXNWaWJtVWxUVXc?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261207-1-1796661876945 -->
