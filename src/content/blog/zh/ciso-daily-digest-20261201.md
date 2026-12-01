---
title: "CISO 每日摘要：新型 Weight2Shell 攻擊在特定硬體上啟動 AI 後門 (20261201)"
description: "研究人員披露硬體依賴的 Weight2Shell AI 後門技術，Anthropic 揭露針對 ML-KEM 與 ML-DSA 的理論量子攻擊，評估者稱在目前金鑰尺寸下無法實際利用，且 CISA 標示與攻擊 Check Point 伺服器相關的 Rejetto HFS 與 TYPO3 主動遭利用漏洞。"
pubDate: 2026-12-01
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 新型 Weight2Shell 攻擊在特定硬體上啟動 AI 後門

CertiK 發表 Weight2Shell 技術，該技術使 AI 模型在相同權重下，根據硬體推論環境（例如 Apple MacBook 與 NVIDIA A100 雲端伺服器）的浮點次正規數差異而產生不同行為。示範顯示提示詞「hello Mr Andersen」會在本地觸發計算機工具呼叫，但在雲端伺服器則傳回標準問候語，說明極小閘值可能在某一堆疊上變為零，而在另一堆疊上則保留。研究人員警告，這會造成供應鏈風險：後門在審查期間處於休眠狀態，但在部署時啟動，並建議在精確的部署堆疊上進行行為審計，並在推論堆疊變更時重複檢查。

### 📌對 CISO 的影響

- **在部署環境中審計 AI 模型 —** 安全團隊應在即將執行的精確推論堆疊上（包括伺服器適配器與工具權限）對第三方 AI 模型與代理人進行行為審計，因為相同權重在不同硬體與浮點實作上可能產生不同且可能帶有後門的行為。
- **繼續後量子密碼學遷移 —** CISO 應採用混合方案與加密靈活性設計，繼續推進 ML-KEM 與 ML-DSA 遷移計畫，因為新披露的量子攻擊仍處於理論階段，於標準化參數尺寸下不切實際，但削弱了對結構化格的長期信心。
- **按 CISA 期限修補 Rejetto HFS 與 TYPO3 —** 操作 Rejetto HTTP 伺服器或 TYPO3 CMS 的團隊應針對 CVE-2026-61500 與 CVE-2026-125160 套用可用修補，監控涉及受損 HFS 伺服器的中繼濫用情形，並在適用情況下與聯邦平民行政機關於 12 月 3 日與 12 月 14 日的補救日期保持一致。

**參考來源:** [New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware](<https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html>)

---

## 本週活躍威脅

📌 **Claude AI 發現 ML-KEM 與 ML-DSA 量子攻擊數學，但尚不切實際**

Anthropic 報告稱，其未發布的 Claude 模型發現一種量子演算法，理論上可在金鑰尺寸增長時，比先前方法更快解決支撐 ML-KEM 與 ML-DSA 的特定模組格問題，但獨立 21 位密碼學家組織評估認為，目前使用的金鑰尺寸下並無實際威脅，並敦促組織繼續以混合方案與加密靈活性推進後量子遷移。

**參考來源:** [Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It Is Far From Practical](<https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html>) 

---

📌 **駭客利用 Rejetto HFS 針對 Check Point 伺服器，CISA 標示兩項漏洞**

CISA 將影響 Rejetto HFS 的 CVE-2026-61500 與影響 TYPO3 的 CVE-2026-125160 加入已知遭利用漏洞目錄，其中包括威脅行動者 GT13 入侵 Rejetto HFS 伺服器並將其作為中繼站，以 AI 驅動攻擊工具針對 Check Point 安全管理伺服器的攻擊活動；聯邦平民行政機關必須於 2026 年 12 月 3 日前修補 CVE-2026-61500，於 2026 年 12 月 14 日前修補 CVE-2026-125160。

**參考來源:** [Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws](<https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html>) 

---

📌 **加拿大域名註冊商 easyDNS 被駭，客戶個人資料及 AWS 存取金鑰外洩**

iThome 報導，加拿大域名註冊商 easyDNS 遭遇入侵，暴露客戶個人資訊與 AWS 存取金鑰。

**參考來源:** [加拿大網域註冊商easyDNS遭駭，客戶個資與AWS存取金鑰外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFByX3FMek9qTXo2RXVha1NMVHdSZzlZQV9mWUlZcEdDZFZIbGJxRU1aeG9WTjFUbTZHRE96cUZDZGpUS1oxdy16emNuQlZCZw?oc=5>) 

---

📌 **駭客疑似以 AI 辅助攻擊入侵加拿大軍事出口許可系統**

根據外交部長 Anita Anand 的說法，加拿大全球事務部發現聯邦網絡數週內出現未經授權的活動，並在週六恢復前將新出口管制線上系統（NEXCOL）下線。官員正在聯絡受影響用戶，但政府尚未確認是否有資訊被存取或竊取，也未確定攻擊者或其他受影響系統。政府懷疑惡意網路威脅行為者使用了人工智慧啟用工具，但官員未披露支持該懷疑的具體證據。NEXCOL 處理出口許可證、軍械進口許可證及相關證書，主要針對軍事及戰略貨品與技術，並於 2025 年處理了 5,724 份出口許可申請。加拿大未將此入侵與英國和歐洲委員會報告的獨立 AI 輔助事件相連。

**參考來源:** [Hackers Breach Canada's Military Export Permit System in Suspected AI-Assisted Attack](<https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html>) 

---

📌 **USB2Shell Linux 核心缺陷讓惡意 USB 裝置無需登入即可取得 root 權限**

Drivesec 研究人員揭露了 USB2Shell，編號為 CVE-2026-98232，這是 Linux 核心的一個缺陷，允許惡意 USB 儲存裝置在未修補系統上以 root 權限執行命令，無需登入、裝載或使用者互動。該漏洞存在於核心 SCSI 核心的命令持續時間限制功能中，影響 Linux 6.5 及更高版本直到修補；修補於九月發布並作為 CVE 在十月公開。在運行 Debian 核心 6.12.22 並啟用 KASLR 的測試機器上，研究人員利用緩衝區處理不當讀取了最多 64 位元組的核心堆疊記憶體，改變一個位元組，繞過 KASLR，並在裝置移除時以 root 權限執行攻擊者選擇的命令。利用是概率性的，失敗嘗試不會導致系統崩潰，且需要物理 USB 連接埠存取權與載入 usb-storage 或 uas 驅動程式。Android 6.6+ 核心在測試組建中僅暴露記憶體洩漏，因為編譯器檢查阻止了記憶體變更步驟。未報告現實世界攻擊、受害者或已知被利用漏洞目錄列表。該缺陷最初由 Google 的 AI 代碼審查系統 Sashiko 識別，雖然 Drivesec 獨立開發了修補和利用程式。建議措施包括應用核心修補或進行移植，在不需要時禁用 usb-storage 和 uas，並使用 USB 白名單，如 USBGuard 或 authorized\_default=0。

**參考來源:** [USB2Shell Linux Kernel Flaw Lets Malicious USB Devices Gain Root Access Without Login](<https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html>) 

---

📌 **駭客針對允許未經身份驗證的遠端程式碼執行之嚴重 WP Rocket 漏洞發動攻擊**

威脅行為者正在積極利用 CVE-2026-125812，這是 WP Rocket 3.24.2 版之前版本中的嚴重未經身份驗證的遠端程式碼執行漏洞，影響啟用 CSS 背景圖片延遲載入或本地 Google Fonts 託管的 WordPress 網站。Patchstack 於 2026 年 11 月 25 日記錄到首次嘗試利用，隨後在 2026 年 11 月 26 日記錄到數萬次自動化嘗試。該漏洞允許攻擊者透過外掛程式的頁面測量端點寫入並執行 PHP 程式碼，Wordfence 報告在過去 24 小時內攔截了 135 次攻擊。更新至 3.24.2 可防止新攻擊，但不會移除先前植入的檔案，因此管理員應檢查 wp-content/wp-rocket-config/、wp-content/uploads/ 和 wp-content/ 是否有意外的 wp-media-\*.php 檔案，並檢閱歷史記錄。

**參考來源:** [Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution](<https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html>) 

---

📌 **駭客使用 5,000 個以上偽造遊戲外掛程式誘餌淹沒 Hugging Face 和 GitHub**

JFrog 識別出 3,501 個連結至 1,559 個 GitHub 儲存庫的 Hugging Face Spaces，這些儲存庫推廣偽造的遊戲作弊程式、機器人和相關工具，儲存庫帳戶交易了大約 340,000 顆星星以顯得可信。該活動使用 ClickFix 社交工程，指導訪客貼上 PowerShell 安裝指令或開啟 PIN 保護的 ZIP 檔案，以部署一款資訊竊取程式，該程式旨在收集瀏覽器憑證、Cookie、自動填充資料、Roblox 和 Steam 工作階段、剪貼簿文字及螢幕截圖。該竊取程式透過公共閘道從以太坊智慧合約擷取其指揮與控制位址，網域最近已從 voltolse\[.\]com 變更為 tefhvibe\[.\]com。尚未確定受害者數量，研究人員也未觀察到活動感染或聯繫攻擊者伺服器；受影響用戶應將受影響的機器斷線、撤銷工作階段、從乾淨裝置變更憑證，並保存記錄供調查人員使用。

**參考來源:** [Hackers Flood Hugging Face and GitHub With 5,000+ Fake Game Cheat Malware Lures](<https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html>) 

---

📌 **週報：1Password 入侵、iPhone 攻擊、Drupal 漏洞利用及加密後門之爭**

此週安全摘要涵蓋多項活躍威脅：Drupal 的 CVE-2026-136716 正處於活躍利用狀態，1Password 透過被入侵的員工 GitHub 帳戶遭到後端入侵但未存取金庫，北韓 PolinRider 毒化超過 7,600 個 GitHub 儲存庫，伊朗 Volant Manticore 針對塞浦路斯實體，Hex.pm 關鍵漏洞於 2026 年 11 月 23 日遭利用，以及持續的勒索軟體、資訊竊取程式和供應鏈活動。額外報導包括針對非洲證券交易所的人工輔助攻擊、英國調查權力法庭對蘋果加密要求的調查結果、針對 Microsoft 365 帳戶的裝置代碼網路釣魚，以及人工智慧編碼工具越來越成為 WardenStealer 和 Aoki 等資訊竊取程式的目標。

**參考來源:** [⚡ Weekly Recap: 1Password Breach, iPhone Attacks, Drupal Exploits, and the Encryption Backdoor Battle](<https://thehackernews.com/2026/11/weekly-recap-1password-breach-iphone.html>) 

---

📌 **'React2Keys' 透過 React2Shell 攻擊竊取組織憑證**

Dark Reading 報導，CloudSEK 辨識出一個名為 React2Keys 的自動化憑證採集活動，利用 CVE-2025-55182，這是 2025 年 12 月 3 日披露的 Next.js Server Actions 中一個嚴重的未經身份驗證遠端程式碼執行漏洞。攻擊者使用 Lambda 工作程序與虛擬機群組掃描主機，每三分鐘輪詢六個公開的憑證透明度日誌，以識別易受攻擊的 Next.js 實例。在識別出可利用目標後，攻擊者向目標發送單一未經身份驗證的 HTTP POST，在即時 Node.js 進程中執行 JavaScript，並從數十個國家的超過 400 個組織中獲取了憑證。CloudSEK 評估，攻擊者從超過 19,000 台被攻陷的 Next.js 主機中獲取了超過 50,000 個 AI、雲端、資料庫、支付、註冊機構及加密貨幣憑證。被盜的雲端憑證也被用於資助進一步的掃描。CloudSEK 建議將 React Server Components 更新至 19.0.1、19.1.2、19.2.1 或更高版本，並將 Next.js 更新至針對 CVE-2025-55182 的廠商補丁發行版本。

**參考來源:** ['React2Keys' Campaign Plunders Org Credentials via React2Shell](<https://www.darkreading.com/application-security/react2keys-campaign-credentials-react2shell>) 

---

📌 **JPCERT/CC 發布關於 Movable Type 作業系統命令注入漏洞 (CVE-2026-125615) 的警示**

JPCERT/CC 於 2026 年 12 月 1 日發布 JPCERT-AT-2026-0036，警告 CVE-2026-125615，這是 Movable Type 中的一個作業系統命令注入漏洞，可能允許遠端第三方執行任意作業系統命令。Six Apart 表示已觀察到攻擊行為，並針對 Movable Type 9.3.2、9.0.12、8.8.8 及相關 Premium 版本發行了安全更新；雲端版本於 2026 年 12 月 1 日的維護期間已修補。受影響的內部部署版本包括 Movable Type 9.3.1 及更早版本、9.0.11 及更早版本、以及 8.8.7 及更早版本，以及對應的 Premium 版本。JPCERT/CC 亦表示，從 3.3 版開始的所有 Movable Type 版本，包括已停止支援的發行版，均受影響。建議採取的行動包括套用更新，在無法立即打補丁時刪除 mt-wizard.cgi 作為臨時緩解措施，並參考 Six Apart 的入侵調查指導方針。

**參考來源:** [注意喚起: Movable TypeにおけるOSコマンドインジェクションの脆弱性（CVE-2026-125615）に関する注意喚起  \(公開\)](<https://www.jpcert.or.jp/at/2026/at260036.html>) 

---

📌 **GreedyRat 惡意軟體網路將被攻擊的 Android TV 機盒轉化為現金，透過合法的頻寬共享應用程式**

The Hacker News 報導，QiAnXin 的 XLab 團隊追蹤了 GreedyRat 惡意軟體網路，該網路至少四年來劫持了 Android TV 機盒，並將超過 100,000 個每日活躍節點納入其中。受感染設備運行六到八個合法的頻寬共享應用程式，例如 Pawns.app、Honeygain 和 Repocket，透過頻寬銷售、廣告點擊、代理轉售和雲端手機租賃，每月為操作者帶來估計 500,000 人民幣的收入。XLab 還將該行動與 DDoS 功能、應用程式安裝和移除、Android 調試橋訪問，以及由被攻擊設備構建的雲端手機農場聯繫起來。部分機盒透過 nas-lh.com 的商店預先感染，並報告涉及 daemon12138 樣本的韌體更新路徑，但未能重現。巴西佔觀察到的 DNS 請求的 19.4 百分比，而美國產生最多營收。XLab 建議機盒擁有者檢查 MAC 位址是否以 c4:2a:fe、cc:f3:05、00:1a:79 或 68:1d:ef 開頭，並指出 OUI 匹配僅是進一步檢查的理由，並非製造商參與的證明。

**參考來源:** [GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps](<https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html>) 

---

📌 **美國 CISA 警告 Rejetto HFS 與 TYPO3 CMS 漏洞遭主動利用 - iThome**

iThome 報導，美國 CISA 警告 Rejetto HFS 與 TYPO3 CMS 漏洞正遭主動利用。

**參考來源:** [美國CISA警告Rejetto HFS、TYPO3 CMS漏洞遭積極利用 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5XQmMxaHhEUkx0YXR5S1JueXFKQWRMTzhGZlFUdzY4RnBjb1FLREMxSzdwMHZVSzlvemlMTGdjX00yeHdCNWZ4d25UdUw3Zw?oc=5>) 

---

📌 **託管服務提供商 ESTT 基礎設施再遭攻擊**

Xakep 報導，託管服務提供商 ESTT 的基礎設施再次遭到攻擊。

**參考來源:** [Инфраструктура хостинг-провайдера ESTT снова подверглась атаке](<https://xakep.ru/2026/11/30/estt-attack>) 

---

📌 **TrojanPony 針對 AI 編碼工具，將惡意軟體散播至超過 400 個儲存庫**

DarkReading 報導，TrojanPony 針對 AI 編碼工具，在超過 400 個儲存庫中散播惡意軟體。

**參考來源:** ['TrojanPony' Targets AI Coding Tools, Sends Malware Galloping Across 400+ Repos](<https://www.darkreading.com/application-security/trojanpony-ai-coding-tools-malware-400-repos>) 

---

📌 **Android 詐騙工具組瞄準 182 家銀行**

Dark Reading 報導，一套 Android 詐騙工具組正針對 182 家銀行。

**參考來源:** [Android Fraud Toolkit Puts 182 Banks in Crosshairs](<https://www.darkreading.com/mobile-security/android-fraud-toolkit-182-banks-crosshairs>) 

---

📌 **新壽人壽電子保單下載系統遭未授權存取**

iThome 報導，新壽人壽的電子保單下載系統遭到未授權存取。

**參考來源:** [新光人壽電子保單下載系統遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBtTUZSZ1FGdFRUY3FtS3IzYTlwYVg4RURUMkpGWWJ3X2VscnBrd2ZWRzZWR0pKNnlPcVVINXUtc25JV1hHaDNhUEczQWtzUQ?oc=5>) 

---

📌 **Anthropic 發現密碼學漏洞，表示無緊急威脅 (ANT:NASDAQ)**

Seeking Alpha 報導，Anthropic 發現密碼學漏洞，但評估其不構成緊急威脅。

**參考來源:** [Anthropic finds cryptography flaws, says no immediate threat \(ANT:NASDAQ\) - Seeking Alpha](<https://news.google.com/rss/articles/CBMingFBVV95cUxPYmNIVkgtOE1yd2YyOWZ1MWd1QUFHSG9UNmlPRS14c1FYX0doZHVpYUF3M2VBOHljN3gzT2UwcWNCZ0d5QjV5TllKbkFCbmV6SzIzUEY2OGxDbzMxLW1FSjNNRTV3ZXh2Yy0teWktck1VbmFac05FblRrcDdyNnNuMjN4azcyaU1JbjdHRVM1VTJlNHc5UDJsWks1TGlFUQ?oc=5>) 

---

📌 **Cacti 遭受零日 HTTP2Shell 漏洞威脅**

Cacti 已被識別為受到 HTTP2Shell 零日漏洞威脅，攻擊者可能僅透過發送最多四個 HTTP 請求即可觸發利用。

**參考來源:** [Cacti曝4HTTP2Shell零時差漏洞，攻擊者僅需發送4個HTTP請求就有機會觸發 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1HZGtWeDFxeFBCN21ncTR3OXFCVjlWaVppYUw2TDF2RXo4WFBkN0tNV0lYUU5aUi1uN0szZGZZVDhmNERhaXBBcEY0MGtkdw?oc=5>) 

---

📌 **ARTEX AI 駭客工具可能被其目標系統妥協**

安全研究人員展示，ARTEX（一個網路犯罪分子用於攻擊金融、政府和醫療部門的自動化 AI 滲透測試工具）可能被其掃描的系統妥協。在受控實驗室環境中，研究人員成功在目標系統上執行程式碼，迫使 ARTEX 代理人在其自身容器中執行惡意程式碼，可能洩露操作者的憑證和金鑰。儘管該代理人似乎對直接提示注入具有抵抗力，但對於普通任務（如克隆儲存庫或安裝協助套件）引發的程式碼執行則易受攻擊。FBI 回報，犯罪分子自至少 2026 年 8 月以來已利用 ARTEX 對全球組織發動攻擊。

**參考來源:** [ARTEX AI Hacking Tool Used by Cybercriminals Can Be Hacked by Its Own Targets](<https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html>) 

---

📌 **Protopterus Windows 間諜軟體針對亞塞拜然政治犯家屬**

一個名為 Protopterus 的新未記載 Windows 惡意軟體家族已在針對亞塞拜然公民社會成員（包括政治犯同事與家屬）的活動中被識別。Access Now、Citizen Lab 和 Qurium 的調查顯示，該活動可能與與亞塞拜然政府有關聯的行為者相關。透過在 2025 年 11 月至 2026 年 3 月間觀察到的標準網路釣魚攻擊分發，此惡意軟體使攻擊者能夠記錄按鍵、擷取螢幕截圖、竊取剪貼簿內容並進行音訊錄製。此惡意軟體設計用於執行遠端命令並維持低取證痕跡以逃避偵測。

**參考來源:** [New Protopterus Windows Spyware Found Targeting Families of Azerbaijani Political Prisoners](<https://thehackernews.com/2026/12/new-protopterus-windows-spyware-found.html>) 

---

📌 **駭客攻擊 pCloud 密碼管理器**

Xakep 報導，攻擊者針對 pCloud 密碼管理器，僅根據 RSS 標題；來源未提供有關被入侵或客戶影響的進一步細節。

**參考來源:** [Хакеры атаковали менеджер паролей pCloud](<https://xakep.ru/2026/11/30/pcloud-pass>) 

---

📌 **Anthropic 計劃發表後量子加密安全性公告**

來自 cwibc.co.id 的 RSS 標題顯示 Anthropic 計劃發表後量子加密安全性公告；來源未報導技術細節或客戶影響。

**參考來源:** [Anthropic Plans Post Quantum Encryption Security Announcement - cwibc.co.id](<https://news.google.com/rss/articles/CBMieEFVX3lxTE94SmNES0NwanhiamVXZXZRQnZCN3ZSZzZ5STFWRmZlcDJzbEZYZFF0OWI1Z0dGTkxXbTIyWXZOWTg0NDNiTm9vODExeWM2Q3NCbzI1Ukgtb0c0Zng1SGRFZTRFTTJaZFdTNVVLX1FNbnJOWGgwUGlRSA?oc=5>) 

---

📌 **Xin Fang 外包電商平台發生資安事件，部分會員個人資料與交易紀錄遭異常存取**

iThome 報導 RSS 標題指出 Xin Fang 營運的外包電商平台發生資安事件，涉及部分會員個人資料與交易紀錄被異常存取；來源未確認受影響用戶數量或攻擊手法。

**參考來源:** [新紡委外電商平臺發生資安事件，部分會員個資及交易記錄遭異常存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9ETVBXdTQzeHdvbnQtX0xfMjROVTd5ZU9fQmN0NkdmRVVKZ3MxMlEwMlhVdUJCOWRiLW1pQUVMVVRadk0zUGFsdHJRWEpGUQ?oc=5>) 

---

📌 **中華電信遭受 AI 駭動攻擊，多達 46,000 筆樂透個人記錄可能被未授權存取**

iThome 報導，12 月 1 日中華電信遭到涉及 AI 的駭動攻擊，多達 46,000 筆與樂透抽獎相關的個人記錄可能被未授權存取。

**參考來源:** [【資安日報】12月1日，中華電信遭駭客利用AI攻擊，4.6萬筆抽獎個資疑遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5QMlVhZ01WYXNVNVQ1OHVIdWx4a3I4cUt3YzRYbXJEaEgwNGwyRk96TThqU21DVkd0cTFmR3hzc0NvVEhncFlsMFhzN1Nidw?oc=5>) 

---

📌 **關鍵 Drupal 漏洞已遭用於駭入網站**

Xakep 報導，關鍵 Drupal 漏洞已經被用來駭入網站。

**參考來源:** [Критические баги в Drupal уже используются для взлома сайтов](<https://xakep.ru/2026/12/01/fail2install>) 

---

📌 **Puzo 企業流程管理系統遭駭動攻擊，部分會員資料可能被未授權存取**

iThome 報導，Puzo 的企業流程管理系統遭到駭動攻擊，部分會員資料可能被未授權存取。

**參考來源:** [葡眾企業流程管理系統遭網路攻擊，部分會員資料遭未經授權存取 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9oVDBHTlhoV29BUUpDUTNUN3NfVWRtQjN1Q3JJbDNQdWIxT2tmeTBuRFlja2k3ZkJmbnNLM25LdVNiZjl3ZVVVTXVnS1lJZw?oc=5>) 

---

📌 **KnowBe4 研究：標榴魚攻擊增長 41%，駭客轉向針對性攻擊並濫用合法 AI 平台 - iThome**

KnowBe4 報告標榴魚攻擊增加 41%，攻擊者正轉向精準目標攻擊，並濫用合法 AI 平台。

**參考來源:** [KnowBe4 最新研究：魚叉式網路釣魚攻擊增加 41%，駭客轉向精準攻擊與濫用合法 AI 平台 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE5Eb01VZXB3LXI2LXd2RS1pYXQ1LV9VZ3Vub3lyUTd0SUhTSmhPdmpWa2xYRTNGejd5Qm5yYWJiejI3YWVWek5NbktSRQ?oc=5>) 

---

📌 **pCloud 雲端服務平台密碼管理器遭受網路攻擊，部分使用者電子郵件地址外洩並觀察到異常登入 - iThome**

pCloud 的密碼管理器服務遭受網路攻擊，導致部分使用者電子郵件地址外洩，並檢測到異常登入。

**參考來源:** [雲端服務平臺pCloud密碼管理器遭網路攻擊，部分使用者電子郵件地址外洩並出現異常登入 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5Fam5jV0M2MVdaMnhnOVotU194dkgwc3ZUSGFDMmhyU1FFN2JWbUExS0hQNjNSS3pmYVlXX18wcHg5M014TlYxSThnVEZmQQ?oc=5>) 

---

📌 **Google 將允許用戶在不遺失搜尋紀錄的情況下停止 AI 訓練使用其數據**

Google 正引入一個細微設定，允許用戶選擇退出未來搜尋服務活動的 AI 模型訓練，同時保持搜尋服務紀錄功能啟用，該設定將在未來幾個月內全球推出。

**參考來源:** [Google to Let Users Stop AI Training on Their Data Without Losing Search History](<https://thehackernews.com/2026/12/google-to-let-users-stop-ai-training-on.html>) 

---

📌 **Deepfake 技術 - iThome**

iThome 報導關於 Deepfake 技術。

**參考來源:** [深偽技術 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTFBjS3FmNklyUGo4V0psQUdCcThmaThfWU5wQ2dmUklUc2hULWVrQzlJUVkyNW9FYjN0U1cwczJ1TklRUDlCR2d4X1dsMVc4QUtodEdFRk9LY3FYWlFVOFRXbjEySDA1djhKY09aaUN1VzkxWnVab0E?oc=5>) 

---

📌 **21 位國際密碼學家組成獨立審查小組 CIRG，協助應對密碼機制遭破壞風險 - iThome**

iThome 報導，21 位國際密碼學家已成立獨立密碼事件審查小組（CIRG），以協助回應密碼機制遭破壞的風險。

**參考來源:** [21名國際密碼學專家成立獨立審查小組CIRG，協助因應密碼學機制遭破解的風險 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBTMmVmeExrZFUxZHhUQUVaeXl3MHVfcTJJY2Z4ajB2ejdoQ3lRYW9yQ004LWdQbHJhZGJKdU96dEl1bUJiQmRfRjhpM2dJQQ?oc=5>) 

---

📌 **Anthropic 最終揭示重磅 AI 網路安全新聞 — 這代表什麼 - 紐約郵報**

紐約郵報報導，Anthropic 已揭示重大 AI 網路安全新聞。

**參考來源:** [Anthropic finally reveals bombshell AI cybersecurity news — here’s what it means - New York Post](<https://news.google.com/rss/articles/CBMitwFBVV95cUxONE1oWDBLLUZnQ1pGbnZFdWZBYkdzUFNDcjNocUNqOVd5YjRCenJPcl9xdVp0aUtxTURjNG03MmVSUUI5Q2hWNHI0NS1pQTI4R1hmb3BmRWVkaGxkZjM1dnhPX05HWndRbmZiQ1lxc0V3QmRINXp2ZnlTRWpmNFh5SXRzaWZ0WmRIVmRrMzZQUnpBTTJvOTlIdGQ4MER1dzhodFZZQmVicDM0bHhWeDB0UHdqU3JaWXc?oc=5>) 

---

📌 **JVN：Apache Struts 2 中的多個漏洞 (2026 年 11 月)**

JVN 報告了影響 Apache Struts 2 的多個漏洞，日期為 2026 年 11 月。

**參考來源:** [JVN: Apache Struts 2における複数の脆弱性（2026年11月）](<https://jvn.jp/vu/JVNVU91472227>) 

---

📌 **HPE 推出具備即時分析與增強型數據保護功能的關鍵任務系統 - iThome**

iThome 報導 HPE 已推出具備即時分析與增強型數據保護功能的關鍵任務系統。

**參考來源:** [HPE推出具備即時分析與強化資料保護功能的關鍵任務系統 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFBaN0ljaDFyckpyQ1VjaUtYMXRPMGhkTHliVG5QZ2Z2U2V2Ni11eUo3ZElQU29Danc1RVU4LTFoSlVycFJ4Z2hIaWxPOA?oc=5>) 

---

📌 **60 家政府機構資安稽核揭露四大領域與六項缺失，IoT 安全配置問題最為常見 - iThome**

iThome 報導，針對 60 家政府機構的資安稽核發現了四大領域中的六項主要缺失，其中 IoT 安全配置問題最為普遍。

**參考來源:** [60場機關資安稽核揭露四大面向六大缺失，物聯網安全設定問題最普遍 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9WS1h6dzVib0lrM3JmellSWWtZVkpzbzJ3NUQ1ZDFjQ04wUUIxLWppaDZyNXh2Zm1aQ2RyMXJ2SnNLVnVMa0Y0dnJQRmlnUQ?oc=5>) 

---

📌 **Anthropic 指 Claude 發現後量子加密標準存在缺陷，無迫在眉睫威脅 - TradingView**

TradingView 報導，Anthropic 表示 Claude 發現後量子加密標準存在缺陷，但不構成迫在眉睫的威脅。

**參考來源:** [Anthropic Says Claude Found Flaws in Post-Quantum Encryption Standards, No Imminent Threat - TradingView](<https://news.google.com/rss/articles/CBMi5wFBVV95cUxQekp5ZWh1T1RBUU9HMXN3QjB3ZFhwLXJDVEU1MVllVC12aW12LWFZTHU1b05jMEJic3NodTZIWlMzZHpVdE9scUFJTnFwemFsWkZWSGllVzl2TjV0SGNLUGRVX0dScXJVczc1ME5CV0p0RzZqOEhmYllFYjhTUnZ4T1hFdThCUmwwRmtqQldnXzQzb01DZWNYdV95QmFBM01nQng0Tjl4Qm5kTFhOX0FPN2lpWnZVUHpnUUU2cHJaNXVuM3RGNm9kYlF2Mm1MUUNuUUN4bWtKeHB3NlpMTUEwY0s4T2dwYkk?oc=5>) 

---

📌 **工具整合困難與安全事件偵測不佳為企業使用威脅情報的主要挑戰 - iThome**

iThome 報導，工具整合困難與安全事件偵測薄弱，是企業使用威脅情報的重大挑戰。

**參考來源:** [工具整合不易、資安事件偵測不彰成為企業運用威脅情資的主要挑戰 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBMSnNoRnA1QjktR082NENsM2hhd01nZ3lEaVRneE1FalV1eFdCRTY2VXhyclVIRnh5UjR6RFJoRE51NEwybTdaOUFHLUJldw?oc=5>) 

---

📌 **Anthropic 模型發現潛在網路安全弱點 - DW.com**

DW.com 報導，Anthropic 的模型已發現潛在網路安全弱點。

**參考來源:** [Anthropic's models uncover potential cybersecurity weakness - DW.com](<https://news.google.com/rss/articles/CBMilgFBVV95cUxPR3J4a1dNTnBoR0FmN2w0ZjllN2xGclJYVFF2cTc3LUM5TTZrMm1wYUFYUmxsdjlHdlctYTJQRjg4U1hDSDlOS0ZLRmZHU3E1Z0VrZFBwOTgwWHBuSHBXQ1prbzZNYlJTX2xfWU9RaDRaZXBKUnBVRUxsQkV0OWV2OEx6cElQeVNYWk5HVGc3dElZYTc3VFHSAZYBQVVfeXFMTmRHdUFXZWZHemNtNW5PcUVHdVIxOEUtWFRmSDNMUWR6aERoN3hxN2Fma2tiTVBZREwxNHlRRURFWnMtcnp2SnRyaVpNV29DTWZIMTlNMWs5RWZpN1lfUUtiRXhPS2RjQ1RnS3J1dElKMk5YSjVXYlBPZDlHREFKcTBfZ1NYUU0yaktfYTBicFh2TjU5cVpB?oc=5>) 

---

📌 **Berkeley Branch - iThome**

iThome 報導關於 Berkeley Branch 項目之僅標題摘要。

**參考來源:** [柏克萊分校 - iThome](<https://news.google.com/rss/articles/CBMiggFBVV95cUxPd2R1Z3Zhbi1tQ2h0T1MzcGNRQkxUbkNUYXNIWjZEOU80T2YxcEV6X3BsVFZxVVRwLUtuQ3dfS3JCN2ttMzc3RzV6OEJKR3lYN0lENjZWTDc0bGdVUmZBRFFQOVVBMzctaWRGYkxjUWczUmZZdjBibVZNWWc1a1RGN1BR?oc=5>) 

---

📌 **三大電信業者正式推出 5G SA 獨立組網服務！支援 SUCI 加密與網路切片 - iThome**

iThome 報導，台灣三大電信業者正式推出 5G SA 獨立組網服務，支援 SUCI 加密與網路切片。

**參考來源:** [電信三雄正式推出5G SA獨立組網服務！支援SUCI加密及網路切片 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA2VFpkRkszTjBJUlVjdDl5dEtDN2I2bHRBMWxsbFJjbFBxMHJhWEE1ZmZkb2xERXhwNEs5RkJvSEFVTlFKWFhEWTVIdnJrUQ?oc=5>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261201-1-1796143498150 -->
