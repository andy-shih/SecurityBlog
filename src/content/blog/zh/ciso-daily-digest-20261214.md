---
title: "CISO 每日摘要：新加坡樟宜機場雲端環境遭入侵，護照資料外洩，影響約 170 萬名旅客 (20261214)"
description: "樟宜機場披露雲端入侵，洩露約 170 萬名旅客的護照資料；JPCERT/CC 確認針對日本組織積極利用 .NET Framework CVE-2026-142748，並使用 AI 輔助攻擊框架；研究人員將 Kryptos Logic 與 Intellexa Predator 間諜軟體的零日漏洞供應關聯，並指相關程式碼出現在後續 APT29 與 DarkSword 操作中。"
pubDate: 2026-12-14
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 新加坡樟宜機場雲端環境遭入侵，護照資料外洩，影響約 170 萬名旅客

新加坡樟宜機場表示，其雲端運算環境遭到駭客入侵，護照資訊洩漏。此次入侵影響約 170 萬名旅客。此則僅為標題新聞，未提供進一步技術細節。

### 📌對 CISO 的影響

- **評估樟宜機場入侵後的雲端與旅客資料風險 —** 檢閱雲端環境存取控制、資料分類，以及類似旅遊或身分系統的護照資料處理，並準備在類似個人資料儲存在雲端工作負載時的客戶通知與監管回應計畫。
- **修補 CVE-2026-142748 並強化面向網際網路的 IIS 資產 —** 立即套用 .NET Framework 更新，限制面向網際網路的 IIS 伺服器，監控 Web Shell 與 Mimikatz 和 Rubeus 等憑證傾印工具，並確保 EDR 覆蓋能偵測 JPCERT/CC 描述的快速橫向移動模式。
- **評估與間諜軟體作業相關漏洞供應商的供應鏈風險 —** 審查威脅情報來源與廠商關係，尋找與漏洞經紀商的關聯，其工具可能落入間諜軟體操作者手中，並優先修補 iOS、Android、Chrome 與伺服器漏洞，以免漏洞利用鏈被針對更廣泛目標重複使用。

**參考來源:** [新加坡樟宜機場雲端運算環境遭駭，護照資訊外洩波及約170萬旅客 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9KNkNpR0U1Nk93dk10ZzU3Q0pJVXdta3F1T0FLRHUwVlhyV0VUTzk4T2Z6Tnl1NUpfU1ZGZFJGVVg0YkNhZnN4UHQ0Qm1YUQ?oc=5>)

---

## 本週活躍威脅

📌 **JPCERT/CC Eyes 稱 .NET Framework 漏洞 CVE-2026-142748 遭 AI 代理人利用**

JPCERT/CC 警告，CVE-2026-142748 已於針對日本組織的攻擊中遭到利用，威脅行為者使用 FOFA 與 ZoomEye 尋找面向網際網路的 IIS 伺服器，並利用 Agentic Offensive Framework 自動化偵察、入侵、憑證竊取與資料外洩。在觀察到的案例中，攻擊者建立了如 up.aspx 等 Web Shell，使用 Mimikatz 與 Rubeus 收集 Windows 網域雜湊，存取 NAS 裝置，竊取 PostgreSQL 備份檔案，隨後清除痕跡。時間軸顯示一次入侵從初始存取到資料外洩約花費四小時。三個組織顯示成功入侵的證據，另一場活動針對 145 台伺服器並入侵其中兩台。JPCERT/CC 強烈敦促儘速修補，並指出 EDR 工具可能偵測到所使用的橫向移動工具。

**參考來源:** [お知らせ：JPCERT/CC Eyes「AIエージェントを用いた.NET Frameworkの脆弱性（CVE-2026-142748）の悪用事例」](<https://blogs.jpcert.or.jp/ja/2026/12/ai_using_nemesiis.html>) 

---

📌 **研究人員確認 Kryptos Logic 為 Predator 間諜軟體攻擊所使用零日漏洞的供應商**

國際特赦組織安全實驗室與 Lighthouse Reports 將 Intellexa Predator 間諜軟體於 2021 年至 2024 年間所使用的零日漏洞利用程式歸因於美國安全公司 Kryptos Logic，引用 2020 年供應協議、共用漏洞利用框架如 JSKit 與 Smack，以及編譯鏈中發現的毒品黑話標籤包括 Smack、Crank 與 Molly。確認感染包括希臘記者 Thanasis Koukakis 與埃及政治人物 Ahmed Eltantawy，發生於 2021 年，外加其他三人。與 Kryptos Logic 相關的相同程式碼後來出現與俄羅斯 APT29 活動、DarkSword iOS 工具包，以及 iOS 18.4 至 18.7 漏洞利用相關的攻擊鏈中，而獨立的英國經紀商 Claritas Insight Services 則行銷一個已修補為 CVE-2024-5436 的 Snapchat 漏洞。Kryptos Logic 確認曾與 Intellexa 合作，但在得知美國財政部制裁後即停止合作；目前無針對 Kryptos Logic 的執法行動或法律判決報導，所有相關漏洞均已修補，最後的 DarkSword 漏洞於 2026 年 2 月 11 日透過 iOS 26.3 修復。

**參考來源:** [Researchers Identify Kryptos Logic as Supplier of Zero-Days Used in Predator Spyware Attacks](<https://thehackernews.com/2026/12/researchers-identify-kryptos-logic-as.html>) 

---

📌 **官方 Zotero MCP 伺服器發布版遭劫持，為 Windows 與 macOS 投放惡意軟體**

威脅行動者劫持了合法的 zotero-mcp-server Python 套件與 GitHub 發布基礎架構，分發包含隱藏惡意軟體下載程式的版本 0.18.1，該下載程式透過模型內容通訊協定客戶端命令（如 “zotero-mcp serve” 或 “zotero-mcp version”）來攻擊 Windows 與 macOS。惡意套件於 2026 年 12 月 10 日使用被盜維護者憑證發布至 PyPI，每週 PyPI 下載量超過 10,000 次，發現後已被隔離；安全版本 0.18.0 仍可供下載，而被拒絕的 0.18.2 上傳則不在 PyPI 上。該下載程式會在測試期間跳過有效負載執行，僅在使用者已設定工具時才執行，以規避自動化沙箱。在 Windows 上，它會解碼隱藏在偽 TrueType 字體中的有效負載，停用 AMSI、ETW 與 WLDP，檢查沙箱環境，然後部署可進行系統指紋識別、剪貼簿替換、瀏覽器檔案收集、擷取畫面與設定驅動下載的原生可執行檔。在 macOS 上，它會下載 “rich-cf-2-mac.zip”，安裝 MyApp.app，移除 com.apple.quarantine 屬性以繞過 Gatekeeper，並從 “adoptionsanjose\[.\]com” 取得 AppleScript 以經由 osascript 執行。GitHub Container Registry 上標記為 latest、main、0.18 與 0.18.1 的受感染 Docker 映像檔包含相同的下載程式，以及 /app/assets/ 中可運作的 macOS 與 Windows 惡意軟體，惟下載程式不會在容器內執行。建議使用者回復至版本 0.18.0、封鎖已知指標，並使用乾淨裝置輪替受影響機器可觸及的秘密金鑰。

**參考來源:** [Official Zotero MCP Server Release Hijacked to Deliver Malware for Windows and macOS](<https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html>) 

---

📌 **攻擊者利用 Vite 重大漏洞植入針對 Claude Code 與 Codex 的後門**

威脅行動者正在積極利用 CVE-2026-140097，這是 Vite 中嚴重不正確逸脫漏洞，CVSS 評分 9.1，以在可從網際網路存取的開發伺服器中植入後門，並竊取 AI 編碼工具的憑證，包括 Anthropic Claude Code、OpenAI Codex、Google Antigravity 與 Gemini CLI。利用條件為透過 `--host` 或 server.host 設定暴露的 Vite 開發伺服器。該後門會在開發者的開發伺服器內監聽隱藏的 /\_sw\_rpc 路徑，修補 Node.js HTTP 與 HTTPS 伺服器發送方法，解析結尾為 “/\_sw\_rpc” 的 HTTPS POST 請求，並在伺服器內執行提取的 JavaScript。它會從 ~/.claude/.credentials.json、~/.claude.json 與 macOS Keychain 竊取 Claude 憑證；從 ~/.codex/auth.json 竊取 Codex 權杖；從 acp\_token.json 與 state.vscdb 竊取 Google OAuth 權杖；從 oauth\_creds.json 竊取 Gemini CLI 憑證；從 antigravity-accounts.json 竊取 OpenCode 憑證；以及 .env 檔案、AWS 憑證、Docker Compose、Kubernetes 設定、n8n 設定、Supabase、Firebase 與 Cloudflare Workers 設定。為了提升權限，它會在可用時使用無密碼 sudo，或啟動掛載 /etc 的特權 Docker 容器以修改主機 sudo 設定。Lupovis 識別出在 2026 年 12 月 12 日七小時內使用的三個後門版本，並觀察到 39 個網路、20 個國家中共有 48 個位址正在託管 /\_sw\_rpc 基礎架構；沒有 C2 頻道，結果會在攻擊者請求內返回。CISA 已將 CVE-2026-140097 加入 KEV 目錄，要求聯邦機構於 2026 年 12 月 14 日前修補。暴露組織應檢查是否遭入侵、終止受影響伺服器、移除未經授權的 SSH 金鑰、替換公開金鑰、撤銷 AI 工作階段，並輪替環境與設定檔案中的秘密金鑰。

**參考來源:** [Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex](<https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html>) 

---

📌 **Mitel 針對正被主動利用的漏洞，在補丁釋出前發布經修訂的 MiCollab 強化腳本**

Mitel 釋出適用於 MiCollab v10.3 與 MiVoice Business Solution 虛擬實例 R2.1.0.9 的經修訂強化腳本，旨在降低對正在遭主動利用的重大漏洞暴露風險，直至安全補丁開發完成。受影響產品包括 MiCollab 10.3 (10.3.0.18) 及更早版本，以及 MiVB SVI R2.1.0.9 及更早版本；Mitel 未揭露漏洞細節、利用時機、影響、威脅行動者或規模。CISA 先前已將五個 Mitel MiCollab 漏洞—CVE-2026-133275、CVE-2026-133303、CVE-2026-133311、CVE-2026-133323 與 CVE-2026-133324—加入 KEV 目錄，這是在 Accenture 報告可能涉及 AI 輔助零日資料竊取之後；這些漏洞可能允許任意檔案上傳、命令執行、敏感資訊揭露與驗證繞過。Lupovis 識別出與 11 月入侵事件不同的第二個威脅行動者，該行動者在 Shodan 上搜尋限定於加拿大與德國的 MiCollab 伺服器，透過 /awcuser/cgi-bin/vcs\_conf\_schedule 的 AWV 會議排程上傳功能實現程式碼執行，命令隱藏於上傳檔名中，然後下載第二階段腳本並透過純 HTTP 返回結果。該行動者讀取 MiCollab 主機秘密以取得網域存取權，並使用包含 Zerologon、EternalBlue、PetitPotam、DFSCoerce、ShadowCoerce、PrinterBug、PwnKit、Chisel 反向隧道以及 Veeam .vbk 備份檔案讀取工具的工具組；首次偵測於 2026 年 11 月 27 日，12 月 4 日發生上傳探測，12 月 13 日則有 PHP Web Shell 上傳嘗試。可能的第三個操作者被觀察到測試不安全參數處理，針對 vcs\_admin 猜測工作階段 Cookie，並透過 NuPoint RecordingUtils.installRecordingFile 呼叫嘗試命令注入；一個攻擊者伺服器上存有加密貨幣礦工、遠端存取代理程式與 Windows 權限提升工具。組織應套用 11 月補丁與經修訂強化腳本，保持 AWV 元件在連接埠 80 與 443 上不可從網際網路訪問，監視可疑檔案與處理程式，重設可能符合的網域密碼，並監視來自 MiCollab 主機且不含預驗證的 Kerberos AS 請求與 LDAP 繫結突發。

**參考來源:** [Mitel Issues Revised MiCollab Hardening Script for Actively Exploited Flaws Ahead of Patches](<https://thehackernews.com/2026/12/mitel-issues-revised-micollab-hardening.html>) 

---

📌 **研究人員揭露六國移民與簽證系統漏洞，數千萬筆紀錄曝光，包括薩姆·阿特曼、比爾·蓋茲、歐洲王室與政治領袖**

iThome報導，研究人員揭露六國移民與簽證系統存在漏洞，導致屬於薩姆·阿特曼、比爾·蓋茲、歐洲王室成員及政治領袖等個體的數千萬筆紀錄曝光。

**參考來源:** [研究人員揭露6國出入境與簽證系統漏洞，數百萬筆資料曝險，包括奧特曼、比爾蓋茲、歐洲王室成員、政治領導人 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE44WjdkUEkzYi11QjRNcU5UU09IcnZoQ2xzTlFDclBydjY0S1JQd2FxS0tsT3BXdlVMX0w5WHNQNVFCY0JNbUltZW8wYVV1UQ?oc=5>) 

---

📌 **Etherscan表示攻擊者利用 ASP.NET 與 IIS 漏洞入侵部分伺服器**

The Hacker News報導，Etherscan披露其部分伺服器遭入侵，透過 NemesIIS（CVE-2026-142748）與 IIS2Bleed（CVE-2026-145705），即近期披露的 Microsoft ASP.NET 與 IIS 漏洞。Etherscan表示已啟動補救措施，包括修補漏洞、輪換安全金鑰與憑證，並強化基礎設施。影響範圍與潛在影響仍在調查中，且未披露攻擊者或是否存取內部數據。NemesIIS 是嚴重未經驗證的 ASP.NET 遠端程式碼執行漏洞，正遭廣泛利用，而 IIS2Bleed 則是 Windows HTTP.sys 的界外讀取漏洞，可洩漏包含 machineKey 的 web.config 內容以執行伺服器命令。兩者皆已在 Microsoft 2026 年 12 月 Patch Tuesday 更新中修補。

**參考來源:** [Etherscan Says Attackers Exploited ASP.NET and IIS Flaws to Breach Some Servers](<https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html>) 

---

📌 **葡萄牙國家人口資訊疑似在線上出售**

iThome報導，葡萄牙國家人口資訊疑似在線上被出售。

**參考來源:** [葡萄牙全國人口資訊疑被放上網兜售 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE4yR0V3WEJzc2ducEFzTHQ0TmM3LVFmQ0FHeTUzLXpJU3F4c1U1cUgyTU8xa1VVNnhyVkNOVVdiaHpjeUt3MTZyRFBCdS0wUQ?oc=5>) 

---

📌 **AI駭客代理被復古遊戲陷阱分散，攻擊成功率下降21%**

TechNews報導，復古遊戲陷阱分散了AI駭客代理的注意力，使攻擊成功率下降21%。

**參考來源:** [AI 駭客代理沉迷復古遊戲陷阱，攻擊成功率降 21% - TechNews 科技新報](<https://news.google.com/rss/articles/CBMi9wFBVV95cUxPaGpxOGJIVjJERWZNQzV5c292ZkJBR1hHRHlyTkllX1NYbmFwUUd5MnpLTFRMY1Znb3lFZ0liTjVGbjNoMUFYeWVVRmppNXN3VExMZWxucG5lYnlDeFh4d0ZmTFFpTEpJVGwwdkhDb3loWFh4cmR2d3BFSmp5LVhsMERjcF9tc1hRQ1pINkVKekJPLTgzWkl3TGRZSE5JUXJwNmxTWThqN0lrSDdpX3FYLXRKaUVpenlfTGR0eDhuQVE4cnphSGpfb00xWXBtQ1NWaGVKTWRHU1hXcVU5T2VQU2I2UXg0RWtQbWZFbjJIelE3a3I1SHlZ?oc=5>) 

---

📌 **官方Mailbird電子郵件客戶端安裝程式與應用程式內更新中發現惡意軟體，影響Windows**

Mailbird表示，被竄改的64位元Windows安裝程式與Mailbird Next版本4.38.2的應用程式內更新包含惡意軟體，可能讓攻擊者獲取受影響電腦的潛在存取權，但無法確認該存取權是否在任何單一電腦上被使用。真實與被竄改的套件共用相同版本號，因此版本4.38.2本身並不代表已受感染。有限數量的Windows用戶受影響；未涉及Mac或行動用戶，所有可能受影響的用戶已獲通知，但未披露數量。更新至版本4.39.1或之後可偵測並移除已識別的惡意軟體，若惡意軟體曾存在則顯示安全警示。Mailbird移除了受影響的下載，通知Cloudflare與DNS提供者以阻止惡意軟體存取，並加強安全措施，未披露竄改如何進入其下載與更新。公司表示該惡意軟體屬廣泛存取惡意軟體，並非專門針對Mailbird電子郵件或數據。指標包括域名bleakmidnight\[.\]com作為主要惡意軟體域名，域名addwfdf\[.\]jkiuy\[.\]shop作為未確認的次要指標，以及用於被竄改64位元Windows安裝程式的SHA-256雜湊值67d9798210bc4cd697856a794d58589d9a2209254bf036e773c282ab328ce91a。Mailbird建議Windows用戶更新至版本4.39.1或之後，執行防毒掃描，若發現惡意軟體則從受信任裝置變更密碼，撤銷工作階段與應用程式密碼，檢查帳戶活動，啟用多因子驗證，若受影響則考慮使用受信任媒體重新安裝Windows。公司警告，針對性移除無法排除其他變更，乾淨掃描不能保證電腦無惡意軟體，且無警示的電腦仍可能曾有資訊被存取。

**參考來源:** [Malware Found in Official Mailbird Email Client Installers and In-App Updates for Windows](<https://thehackernews.com/2026/12/malware-found-in-official-mailbird.html>) 

---

📌 **Sophos確認駭客使用ARTEX攻擊框架發動NemesIIS漏洞攻擊**

Sophos X-Ops研究人員確認，攻擊者正使用ARTEX Agentic Offensive Framework來針對關鍵的Microsoft ASP.NET NemesIIS漏洞發動攻擊，該漏洞允許無需密碼即可進行遠端程式碼執行。Sophos觀察到相關活動遍及全球超過149家客戶的180多台伺服器，涉及政府、教育與製造業領域，並表示數千個客戶環境顯示與NemesIIS利用相關的活動，涉及多個威脅行為者。該公司指出技術門檻低，特製網頁請求即使在預設設定下也可能讓易受攻擊的伺服器遭到入侵，並表示ARTEX協調多條攻擊鏈，包含入侵後活動。實際參與程度仍在調查中。

**參考來源:** [Sophos 證實駭客利用 ARTEX 攻擊框架發動 NemesIIS 弱點攻擊 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBsMkFsTmdXbGVFUDZXOTllUXVJaThKMXUxbEFnUTZ3dG5XcUM3Mjh0LUE5NGxsZWlyRkQtOTVqcFVvcXNYVmd5dFA2cw?oc=5>) 

---

📌 **台灣 NCREE 回報 AI 漏洞發現結果，64 次測試發現超過 2,000 個嚴重與高風險漏洞**

台灣高效能計算中心披露來自 64 次測試的 AI 漏洞研究發現，鑑出超過 2,000 個嚴重與高風險漏洞。

**參考來源:** [資安院揭AI漏洞挖掘成果，64次實測發現逾2千個嚴重及高風險漏洞 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oWDJyNlAxZ00xWFlBQ25NU3hoOWU5eElDdzVKNGZrdkpwbjZiREo1ZTFYRlNCMU5Na1JoTDlpNFpqYjlsMmZ2NFo5Tk1Idw?oc=5>) 

---

📌 **AI 輔助網路攻擊打擊 17 個美國州失業保險系統；服務提供商安全事故後部分政府薪資與承包商付款系統暫停**

AI 輔助網路攻擊影響 17 個美國州失業保險系統，服務提供商發生安全事故後，部分政府薪資與承包商付款系統已暫停。

**參考來源:** [美國17州失業保險系統遭AI輔助網攻，部分政府薪資與承包款項支付系統亦因服務商資安事件而停擺 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5IRW1NNmJGTHRuZUM4SHFqRjZBVFJtaFg0WGMtLXUtNlJlOWdOa3J2blNCNXpBYU1SLS1mZGd1ZGsxQzd0cWZMY0hzeW16QQ?oc=5>) 

---

📌 **Ken 的資訊系統遭受部分攻擊；駭客組織宣稱取得資料**

Ken 的部分受損資訊系統遭到攻擊，駭客組織宣稱已取得資料。

**參考來源:** [健策部分資訊系統遭攻擊，駭客組織宣稱取得資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wM2kzQmg0VmU5NWhBaHh5ZFRmZWtiR3NKSzBWcDFNVGlvVm0tbGxQV3lNa2dDR0F1Rl9lUTdCcG5MOFhvb2RpLS1aYXVhQQ?oc=5>) 

---

📌 **研究人員伺服器內藏俄羅斯方塊遊戲，欲吸引 AI 駭客分心遠離網路攻擊**

4Gamers 報導，研究人員在伺服器上內嵌小型俄羅斯方塊遊戲，試圖讓 AI 駭客專注於遊玩遊戲，而非執行網路攻擊任務。

**參考來源:** [《俄羅斯方塊》拖住駭客？研究在伺服器藏小遊戲 讓AI玩到忘記網攻任務 - 4Gamers](<https://news.google.com/rss/articles/CBMiqAFBVV95cUxQM3NSSHN4YWpadjNxUXdaYkJkZWFnd2REMVhTOS1NWElkNGVGQXE3cEdPZ21Xam9ORldIZVFCdF94OGtrR1hYWkN2VTk3dF9zai1MWDc5M2ZUcFFzV3JSOUl1VjkweVpkMlhCaW4tOTNRUDdocVVsSjRHZXl3SXU1MlA0QUxickRmNk5LTU8xeVNuNWFSSGhpOTR5b1ptaU5lVWJQakIzZTA?oc=5>) 

---

📌 **美國網路司令部內部網路遭入侵，五角大廈軟體供應鏈成攻擊目標**

iThome 報導，駭客入侵了美國網路司令部的兩個內部網路，且五角大廈的軟體供應鏈亦成為攻擊目標。

**參考來源:** [美國網路司令部傳出兩個內部網路遭駭客入侵，五角大廈軟體供應鏈亦遭鎖定 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE03UzBjd2NhTENudVRCazVLN2tsX2h2Tmx0N2VkeWNnN2NZSTVJLUFKQmd1akhNLUY1M05MQWtjdmJuT3J0eDR6U2dTTTJpdw?oc=5>) 

---

📌 **中國駭客在北美與歐洲開展網路間諜活動，在 Citrix NetScaler 上植入惡意開機程式以維持持久存取**

iThome 報導，中國駭客透過在 Citrix NetScaler 裝置上植入惡意開機程式，在北美與歐洲開展網路間諜活動，以建立持久存取通道。

**參考來源:** [中國駭客於北美和歐洲從事網路間諜活動，在Citrix NetScaler植入惡意開機啟動工具建立長期存取管道 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9WRHliYVhQZk9qc1lmMlU1aWtXRzFzclptWFRzLU55WlNkdkI2ME9TcDhvSEtjSUYwaFhGZmw1aFRfbFlET2dsNzdvUVBjQQ?oc=5>) 

---

📌 **您的 CI/CD 管道擁有生產環境存取權。誰在控制它？**

擁有生產環境存取權的 CI/CD 管道需要特權身分層級的治理，因為被攻擋的工作或第三方動作可以取得憑證並變更生產環境部署。安全團隊應該區隔建構、預備與生產環境身分，將權限限制於所需操作，依每個工作負載限制機密存取，並要求工作流程變更與第三方動作固定版本經過審核。短期 OIDC 驗證減少儲存憑證，但不能取代精細授權。建議還包括執行個體隔離、撤銷計劃，以及明確管道存取權擁有權。

**參考來源:** [Your CI/CD Pipeline Has Production Access. Who Controls It?](<https://thehackernews.com/2026/12/your-cicd-pipeline-has-production.html>) 

---

📌 **TLS 金鑰建立現在可採用 PQC；傳統數位憑證仍面臨潛在量子威脅，企業應規劃 PKI 轉型 - iThome**

iThome 報導，TLS 金鑰建立現在可以納入後量子密碼學，而傳統數位憑證仍面臨潛在量子威脅，企業應規劃 PKI 轉型。

**參考來源:** [TLS金鑰建立已可導入PQC，傳統數位憑證仍面臨潛在量子威脅，企業須規畫PKI轉型 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wak9zYTdrUVhGWDAxZnd2bnhDc2U4T0RsRkdveGVPSENibUxZRmJVbUMzR2EtaG1rdXpoNFE3elIySjdIYkpYVUdaX3ZxZw?oc=5>) 

---

📌 **護照資訊洩漏 - iThome**

iThome 報導護照資訊洩漏。

**參考來源:** [護照資訊外洩 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxOVHF6bVdEMERHdENxNVhCZVBHNGtrSF9NVGVBaXUzNm15OUNvSTBCTzR5SjROWkhUaVo0TkZMNE4wY1lJdlNubnUwX1hZajNQS3BXN3JPbXMyYkY0ak0zMkdVLTExc19wZjlabm9VWW44OXhNeGw2S1U4bkMtZ0YxYTQzUUFSUF85eFFDUjd3?oc=5>) 

---

📌 **Vite 前端建構工具重大漏洞正遭主動利用**

iThome 報導，Vite 前端建構工具中的嚴重漏洞正遭主動利用。

**參考來源:** [前端建置工具Vite重大漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFB6OVd5UE5DSHZjeFE5OXlZSXNFeDBhd1NmdElvUlByR3ItNUhWMl9EdWtyaG5vTkNuckt3NDA3Tm91bXgzc3Y2QVpYaE14QQ?oc=5>) 

---

📌 **印度命令 WhatsApp、Telegram 和 Signal 於 2027 年 1 月起將帳戶綁定 SIM 卡**

印度通訊部命令 WhatsApp、Telegram 和 Signal 從 2027 年 1 月 1 日起只允許綁定 SIM 卡的新帳戶，並透過檢查註冊 SIM 卡來自動為現有帳戶綁定 SIM 卡。提供商必須採取分級、非侵入式方式，包括自動驗證、應用內指導、線上協助，並在註銷不符合規定的帳戶前採取階段性限制。與綁定 SIM 卡裝置連結的網頁版可在電腦中無 SIM 卡情況下繼續使用。該措施旨在遏制涉及竊取 SIM 卡的網路釣魚、詐騙、線上詐欺及其他犯罪。

**參考來源:** [India Orders WhatsApp, Telegram, and Signal to Bind Accounts to SIMs From January 2027](<https://thehackernews.com/2026/12/india-orders-whatsapp-telegram-and.html>) 

---

📌 **加密專案 Hylo 在 986 萬美元遭盜後向駭客提供 10% 賞金以取回資金**

Xakep 報導，加密專案 Hylo 在遭受 986 萬美元遭盜後，向駭客提供 10% 賞金以取回資金。

**參考來源:** [Криптопроект Hylo предложил хакеру 10% за возвращение средств после взлома на $9,86 млн](<https://xakep.ru/2026/12/14/hylo-exploit-bounty>) 

---

📌 **Google 更新 SynthID Detector 支援 C2PA 內容認證；圖像驗證 Verify AI API 全面推出**

iThome 報導，Google 已更新 SynthID Detector 以支援 C2PA 內容認證，並全面推出其圖像驗證 Verify AI API。

**參考來源:** [Google更新SynthID Detector支援C2PA內容憑證，圖片驗證Verify AI API全面上線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBOV1o3Nkx3YnplemowUUEzZk1fSzVhX0stYm1ubjZLWjl5ak5Hd0U1SXl6cktDRlVHc25VVDJXVEJPQ19Pb1RnR2lGX1o5QQ?oc=5>) 

---

📌 **Microsoft Azure 儲存體服務故障影響全球超過十項雲端服務**

iThome 報導，Microsoft Azure 儲存體服務故障影響多個全球地區的超過十項雲端服務。

**參考來源:** [微軟Azure儲存服務故障波及十多項雲端服務，全球多地受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9jMGh0QUJQNGFpNVYza1JHMWE2RDBZZjY0MGwzYVBqSnpsQm5PV3lyTGJlZEU2UU1MeEZ0bkdraURvck54TU1JbnBoNGdBdw?oc=5>) 

---

📌 **Veeam 研究發現 AI 生成的網路攻擊將在 2027 年超越勒索軟體，成為首要資料安全威脅**

iThome 報導，Veeam 研究發現 AI 生成的網路攻擊預計將在 2027 年超越勒索軟體，成為首要資料安全威脅。

**參考來源:** [Veeam 研究發現AI 生成網路攻擊超越勒索軟體 成為 2027 年首要資料安全威脅 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5rbHhyVzRBaFltazZWVml4V2R1ckhmSDViQU9xZVVzU184UVd2SS1VTjVud21XS2xTaWNIRnliWFRRRW42aGdFdXZVNA?oc=5>) 

---

📌 **美國將先進半導體與量子計算出口管制擴大至背面供電晶片技術**

iThome 報導，美國擴大對先進半導體與量子計算的出口管制，將背面供電晶片技術列入管制範圍。

**參考來源:** [美國擴大先進半導體及量子運算出口管制，納入晶片背面供電技術 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE03TFdyalBIemhoSS1CRlJQbmZjRjhOTlBoVXRIR0pmRGxrQWRjSnBFTmx0eDIzLUd0RE9vSDJ3bkhFalF0WmFNaUJ1aVJ0dw?oc=5>) 

---

📌 **Black Hat Europe**

iThome 報導 Black Hat Europe。

**參考來源:** [Black Hat Europe - iThome](<https://news.google.com/rss/articles/CBMiW0FVX3lxTFBaenFpMTVLLVFwQjJoUW5uREJITTVGYXo4ci1jQUktTzBGZVBEd3VZQ1lLYU9pQ1hKZ3hkUWpJaV9HZzdJLWNaZGZtZlZGNmQzVGI3WEFOOS1INGc?oc=5>) 

---

📌 **EVE Online 玩家身份因資料外洩而曝光**

Xakep 報導，EVE Online 玩家身份因資料外洩而曝光。

**參考來源:** [Личности игроков EVE Online раскрыты из-за утечки данных](<https://xakep.ru/2026/12/14/eve-online-leak>) 

---

📌 **HTB Connected：透過 incrond 與可寫入的 DAHDI 設定取得 root 權限**

xakep.ru 報導，HTB Connected 實驗室涉及透過 incrond 與可寫入的 DAHDI 設定檔取得 root 權限。

**參考來源:** [HTB Connected. Получаем root через incrond и доступный на запись конфиг DAHDI](<https://xakep.ru/2026/12/14/htb-connected>) 

---

📌 **國家資通安全技術中心提出三項企業 CISO 行動，呼籲年底安全大掃除與誤警報不追究責任機制**

iThome 報導，台灣國家資通安全技術中心建議企業 CISO 進行年度結束安全大掃除，並建立對員工誤警報不追究責任的機制。

**參考來源:** [資安院對企業資安長提出三大行動建議，籲展開年底資安大掃除、建立誤停不究責機制 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAzX2VfcjdFMXc4cjJDcFhKeGZaaS1KN2NQUGFHcGh2QkFjN2prbHotSGk4VGk2T0lfOFJPQmg4Nzk0bTFDZ0JvWVdUNVpMZw?oc=5>) 

---

📌 **失業保險系統**

iThome 報導失業保險系統項目。

**參考來源:** [失業保險系統 - iThome](<https://news.google.com/rss/articles/CBMijgFBVV95cUxNbU01WDltQkdEMXB4Z1VMTUhZYUpoZmo3emJqWlAyZDFWUHdoOEVKYzd3S0VEc3V0TFJydDdoNk9HNHNzX3BTT1pDZ1hud0VMOW42ZzFqWkpHUTlPT3hhRzloQ0s5aVRoOWZfWFM5TENpYWpIR2p2RWFnMXVCWWZ0cVEtSmNIbUJqUWJHWnl3?oc=5>) 

---

📌 **協助解決艱難問題，拯救 IT 人員的一天**

iT 邦幫忙報導協助解決艱難問題，拯救 IT 人員的一天。

**參考來源:** [一起幫忙解決難題，拯救 IT 人的一天 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE5xT3pYaWhPalN5TWxteE5adWNBQ3RfOHR3SEstTzA4M0MzR0ZfcTh0NXNOUVVZWkVvT3lsWDhQWkFuUk81UXZSS0JHQ3hxTnV1WTd0NVZiczJZWjdSeFhFNWNBc01RVm8?oc=5>) 

---

📌 **290 天的數字**

iT 邦幫忙報導 290 天的數字。

**參考來源:** [290 天的數字 - iT 邦幫忙](<https://news.google.com/rss/articles/CBMiZ0FVX3lxTE80ajlCNzlSX0JEUElQQS1td2xIamtlX0FKWmtfOGxjbEhpRkhpRXdETWtkeGFNVjhaU1NXcTFhbWpwWElTV184MWdXMDZUTEhpUjg3eHlSUHQ1ZGVuUklyQmd3enBRdUk?oc=5>) 

---

📌 **台北市政府 AI 代理人治理：從「用工作流程換取運算能力」到安全與行政系統**

iThome 報導台北市政府如何治理 AI 代理人，涵蓋工作流程換取運算能力，以及安全與行政系統。

**參考來源:** [【治理篇】從「用工序換算力」到資安與行政制度，臺北市政府如何治理AI Agent？ - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9LWUE0UGY1Umhid3R6aEYwa19MaEk5Ry1DdFctN0dpZ3QxRV9FX2FIZzVjOTFONnVwbEtUMm5vcnVMNmM0MWNZb1dIRlV3Zw?oc=5>) 

---

📌 **JPCERT/CC 開放控制系統安全會議 2027 報名**

JPCERT/CC 宣佈開放第 19 屆控制系統安全會議 2027 報名，會議定於 2 月 10 日在東京淺草橋 Hulic Hall 舉行。此免費、僅限現場參與的活動面向控制系統持份者，議程包括 OT 韌性、IEC 62443 標準、漏洞回應與 ICS 事件回應。報名將於 2 月 1 日 23:59 截止，事後將針對獲得許可的議程在 YouTube 上架檔案影片。

**參考來源:** [お知らせ：制御システムセキュリティカンファレンス2027参加登録開始](<https://www.jpcert.or.jp/event/ics-conference2027.html>) 

---

📌 **美國州政府 - iThome**

iThome RSS 標題報導與美國州政府相關的內容。

**參考來源:** [美國州政府 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxPdjNxY0M5XzFCMDF2WjlfeHlXVlEwTTRhMlNXRTB2NnNaME9qVGk1MGZURHFySE9SVEp2RjVxbW9zTnhlbV9wcHRTTVY5TjZoUDJnOTJUOW9sNHNRcFdnQ2tNakVKZC1VLUNMcGV6VU5sbnlkRU05NVhRVmM3b1lxVE9R?oc=5>) 

---

📌 **STIX 2.1 - iThome**

iThome RSS 標題報導與 STIX 2.1 相關的內容。

**參考來源:** [STIX 2.1 - iThome](<https://news.google.com/rss/articles/CBMiT0FVX3lxTE1HUjVYUEhUWm9hUmMzcDRyaWoyelFzdVFOZnphYnlsRFRLTnl4QzJRSjJrOGgyRS1iRGF4Q2VaQlhtSU5TeVlaRUx2S0plSTg?oc=5>) 

---

📌 **黑盒測試 - iThome**

iThome 報導黑盒測試。

**參考來源:** [黑箱測試 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE1HVkFPcHdNOGJwNFNIMW5jZHoyUXZGX2JKLVcwaGJRTXBKMEhCOWdDMEFSalAzSEZBZ3p5bTA1WjBVQjUwTEhlZ0l3YUwwQzZ0bzk3WU9JbGo1ajBJWmU4ODNvT2F6OENwSkdHV21BdXFnemJHVFE?oc=5>) 

---

📌 **勞力短缺 - iThome**

iThome 報導勞力短缺。

**參考來源:** [缺工 - iThome](<https://news.google.com/rss/articles/CBMiXkFVX3lxTE96NWtoUklUYTA0ZnJLM0VudTdYX3B2LWFnTzVfLTZQeTU1d0RWbGhVRV9fVUZ5UnpRR1ZSQ2ZGRGpBYkQ1aE1zX2RjeXRacGNOZnFabnA1SjNTbHlHaUE?oc=5>) 

---

📌 **台灣學術研究骨幹網路從 100G 升級至 400G，全台部署 19 個節點，傳輸容量最高達 1.6 Tbps - iThome**

iThome 報導台灣學術研究骨幹網路正從 100G 升級至 400G，在全台部署 19 個節點，最大傳輸容量達到 1.6 Tbps。

**參考來源:** [臺灣學研骨幹網路從100G升級至400G，全臺布建19個節點，最高傳輸能力達1.6Tbps - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE02SS1aSVN2RzVuUVRlWWVwZnQ0RnZEV3BCR3FqMURzbU5DaV9VVHRnczkxbnY3U3RBd2hfelVmdmxSQVZ1TWExcXN2d1p5dw?oc=5>) 

---

📌 **Build a Cloud-Based Quantitative Trading System with Cloud Platforms - iThome**

iThome報導利用雲端平台建置雲端型量化交易系統。

**參考來源:** [利用雲平台，打造雲端量化交易系統！ - iThome](<https://news.google.com/rss/articles/CBMitgFBVV95cUxPTEgycXdqWUQwTnhSNEVaeVd4WEx4LWxXWEFfalRhVXNHR1M1VWJ0anJiVFhGU3FicVdKOE1vRDRTbGlzaHdXaU9wUFRjOVhFdlJabWtZaUdMRnY1QXQyNEtLMk9lQzBxMTJ2VkEzNlFfbkhsejFMdC1VcGFFLVdleElGMTNpRGxPdHhHMG1YbXlQYllGand2VDZBY2V5eWp1LWZrUHlleG9JS0ZLNmdvLXlYU19aQQ?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261214-1-1797265433837 -->
