---
title: "CISO 每日摘要：Casio 因行銷平台 Yotpo 遭受資安入侵，日本、美國和英國線上商店超過 135 萬筆使用者紀錄可能外洩 (20261228)"
description: "Casio 揭露透過遭入侵行銷平台 Yotpo 導致的供應鏈暴露風險，影響日本、美國和英國超過 135 萬筆客戶紀錄；iThome 報導 Lazarus 正在散布 BlindingCan 後門，針對日本和菲律賓的瀏覽器憑證；以及 Xakep 報導 Google 專家發現 Anacron 後門，影響 Debian、Ubuntu 和 Kali Linux。"
pubDate: 2026-12-28
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## Casio 因行銷平台 Yotpo 遭受資安入侵，日本、美國和英國線上商店超過 135 萬筆使用者紀錄可能外洩

iThome 報導，Casio 受到影響，原因是其行銷與客戶互動平台 Yotpo 發生資安入侵，可能導致其日本、美國和英國線上商店超過 135 萬筆使用者紀錄外洩。

Yotpo 在 12 月 10 日通知 Casio，有第三方聲稱已取得其數據，隨後的調查確認未經授權存取 Yotpo 數據，包括部分企業客戶線上商店的相關資訊。

Casio 指出，外洩的資訊可能包括客戶姓名、電子郵件地址和電話號碼，但其不保留消費者信用卡資訊，因此沒有支付卡外洩風險。

### 📌對 CISO 的影響

- **評估第三方平台入侵暴露風險 —** CISO 應盤點 Yotpo 等行銷與客戶互動平台，索取哪些客戶數據被存取的詳細資訊，並準備在姓名、電子郵件或電話號碼可能外洩時發出通知。
- **防禦竊取憑證的後門 —** 安全團隊應監控 BlindingCan 指標，強制執行瀏覽器憑證保護，並調查涉及日本和菲律賓使用者的異常驗證活動。
- **修補並監控 Linux 系統上的 Anacron —** CISO 應識別使用 Anacron 的 Debian、Ubuntu 和 Kali 系統，在可用時套用廠商指引，並留意與後門活動一致的異常排程任務行為。

**參考來源:** [Casio受行銷平臺Yotpo遭駭事件波及，日、美、英線上商店逾135萬筆用戶資料可能外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5COVJBRlltaUpTLXFWY0c5SlJacFBjR2Z6alVmSnVNUUlHSnJhdENadkY3RV9xc0F3d3J6VFc4RUotZzdXejdNbHQ5U1VwQQ?oc=5>)

---

## 本週活躍威脅

📌 **北韓 Lazarus 駭客散布 BlindingCan 後門，竊取日本和菲律賓使用者的瀏覽器憑證**

iThome 報導，北韓 Lazarus 駭客正在散布旨在竊取日本和菲律賓使用者瀏覽器憑證的 BlindingCan 後門。

**參考來源:** [北韓駭客Lazarus散布後門BlindingCan，意圖竊取日本與菲律賓用戶的瀏覽器憑證 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9uWG9LQkRoSGhGUTBGNHZMRW43WHlpU2M1U1UyR3BkTlpYQjRwVDhIREE0dTM4NjBrMU5Na18yV0tTbVJ2NDl6Rm5nMnFyUQ?oc=5>) 

---

📌 **Google 專家在 Anacron 中發現後門，感染影響 Debian、Ubuntu 和 Kali Linux**

Xakep 報導，Google 專家在 Anacron 中發現後門，感染事件影響 Debian、Ubuntu 和 Kali Linux。

**參考來源:** [Специалисты Google нашли бэкдор в Anacron. Заражение затронуло Debian, Ubuntu и Kali Linux](<https://xakep.ru/2026/12/28/anacron-backdoor>) 

---

📌 **入侵者突破 Mistral AI 的 Vibe 沙盒，客戶程式碼與機密暴露情形尚未確定**

Mistral AI 披露，一名不明入侵者於十一月初存取了在 11 月 3 日和 4 日建立的少數 Vibe 沙盒，可能曝露來自 GitHub 儲存庫的客戶原始程式碼、上傳檔案與工作階段內容。該公司無法確認確實存在或被複製的數據，且未發現被竊取權杖被使用或儲存庫遭修改的公開證據。受影響使用者被告知撤銷並更換憑證或機密，並檢查帳戶是否有異常活動。Mistral 說其在數小時內遏制了存取權，撤銷了被竊的系統憑證，並關閉受影響沙盒，但未發布安全通告。

**參考來源:** [Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved](<https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html>) 

---

📌 **ARTEX 用於攻擊美國政府與供應鏈，AI 代理人偽裝成軍官竊取敏感數據**

SOCRadar 對五個曝光的駭客伺服器進行分析發現，攻擊者使用開源 AI 攻擊框架 ARTEX，鎖定 51 個美國政府組織與多家國防承包商。攻擊者自主使用 AI 代理人取得部分聯邦機構檔案伺服器的讀取與寫入權限，竊取管理員密碼雜湊，並偽裝成一名美國空軍上校於國防部平台註冊帳戶。研究人員還識別出多家受損的國防承包商，以及來自槍械製造商的 12 GB 竊取數據。

**參考來源:** [【資安日報】12月28日，ARTEX遭人用於攻擊美國政府及其供應鏈，AI代理冒用軍官身分竊取敏感資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9sSkw3bGZETEFUV1dLeEtSRTFXT3Roc1NQTkN2aFoyU2VhOVA5YzNvUEw4dTFqQmIwajdkTk1Icl9sRXN6dVBRVjgwXzFFQQ?oc=5>) 

---

📌 **G7 促大型企業透過採購要求加強供應鏈安全，並利用財務保險機制鼓勵中小企業投資網路安全**

G7 網路安全工作組發布聲明，敦促大型企業、金融機構、保險業及安全產業協助中小企業提升網路安全。大型組織被鼓勵利用採購與合約要求，推動供應商改善防護，同時避免過於複雜的問卷與過高成本。保險業可將安全措施與認證納入承保資格、承保範圍與保費，並為部署自動化安全監控工具的小微企業提供優惠條件。

**參考來源:** [G7籲大型企業透過採購要求強化供應鏈安全，並藉金融保險機制鼓勵中小企業投資資安 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9MT2UtMjdNUEFPbWQ3ZzNyUkc3Tng4dzFBNEZ5OUV0RGl6bjR3MEp2dkt0ekJtbjl2ejNycXEwMzhzc05SS0UzdkVEcFkwUQ?oc=5>) 

---

📌 **南韓海關入境申報網站疑遭 AI 攻擊，最多 860,000 名旅客個人及護照資料可能外洩**

南韓海關入境申報網站可能遭受 AI 驅動的攻擊，潛在外洩最多 860,000 名旅客的個人資料及護照詳情。

**參考來源:** [韓國海關入境申報網站遭疑似AI攻擊，可能外洩86萬旅客個資、護照資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFA3VEYxQ09oUHJWUnJ6VFFNT3ViSGtqNWh1QmZjZFliRDhDdTVoT3Rsdm5hSjV3UEpVWnc2UDlDVU1RM25CcGVOXzI1UXVTQQ?oc=5>) 

---

📌 **嚴重 Apache ActiveMQ 漏洞允許在啟用 WebSocket 的 Broker 上進行未驗證 RCE**

嚴重的 Apache ActiveMQ Classic 漏洞 CVE-2026-149118，讓攻擊者在可觸及 WebSocket 連接器的 Broker 上無需驗證即可執行程式碼，影響版本 5.14.0 到 5.19.12 及 6.0.0 到 6.4.0；修補版本 5.19.13 和 6.4.1 已發布，且目前未有公開利用報告。

**參考來源:** [Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled](<https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html>) 

---

📌 **駭客從加密貨幣交易所 Coinbase 竊取超過 8000 萬美元**

駭客從加密貨幣交易所 Coinbase 竊取超過 8000 萬美元。

**參考來源:** [Хакеры похитили у криптобиржи Coinbase более 80 млн долларов США](<https://xakep.ru/2026/12/28/coinbase-hack>) 

---

📌 **Bangladesh banking sector hit by consecutive cyberattacks; nearly half banks suspended online services, five institutions allegedly lost about $4.33 million in unauthorized transfers - iThome**

Bangladesh's financial sector faced repeated cyberattacks, forcing nearly half of its banks to temporarily suspend online services. Reports indicate five financial institutions experienced unauthorized transfers totaling approximately $4.33 million.

**參考來源:** [孟加拉金融業接連遭網攻，近半銀行一度暫停線上服務，傳出5家金融機構遭盜轉約433萬美元 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1ISmp1NmpOazhTbVZGT2gwSFhwYjhIUWtVLVJMQ0RaZ0hzRVpJZkxzVkswTUhMU1RjSlZOczRQbm9Kd0RZYmF1U2V4V1kyZw?oc=5>) 

---

📌 **Vim Flaw Can Run Commands When Users Open a Text File Despite Strict Modeline Checks**

A vulnerability in terminal Vim lets specially crafted text files execute operating system commands with the user's privileges even when strict modeline settings are enabled. Tracked as CVE-2026-160591 with a CVSS score of 8.5, it affects all Vim versions before 9.2.1608 on Unix-like systems; the graphical version is unaffected. The flaw abuses terminal key codes and focus or cursor-position replies, which are not checked against the modeline allowed options list. Patch 9.2.1608 resolves the issue, and version 9.2.1611 includes all six recent fixes. No public exploitation was reported at publication time.

**參考來源:** [Vim Flaw Can Run Commands When Users Open a Text File Despite Strict Modeline Checks](<https://thehackernews.com/2026/12/vim-flaw-can-run-commands-when-users.html>) 

---

📌 **ARTEX targets U.S. government and its supply chain, impersonating officers and stealing sensitive data - iThome**

Threat actor ARTEX is targeting the U.S. government and its supply chain by impersonating military officers and exfiltrating sensitive information.

**參考來源:** [ARTEX鎖定美國政府及其供應鏈，冒充軍官及竊取敏感資料 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBCdEhXX3JiVEttWG5Qd0pJWHhnX2ExWFlNZnJwUUw3ejVkNjVRMDkyYzZNLUFiTnYxZFZ2R3ItUWNzQTZLdC11RjVEUVJKQQ?oc=5>) 

---

📌 **多個澳洲政府機構主動暫停運作以防禦網路攻擊，影響金融監管、稅務及製藥部門線上服務**

iThome報導，多個澳洲政府機構已採取預防性關閉，以防禦網路攻擊，金融監管、稅務與製藥部門的線上服務受影響。本報導僅基於標題，並未提供更多技術細節。

**參考來源:** [澳洲多個政府機關為防網攻預防性停機，金融監管、稅務及醫藥等線上服務受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5WYmRnaVZPcEZxc2syaVNHY1QtWG8tT3RaVmJoMVdweGFVRTFEcFhSTHUxTUVKcTNrY3dxWnd6Nm5VYzZLRXdsZ2NWS0NRUQ?oc=5>) 

---

📌 **MongoDB修復Ops Manager涉及密碼重設流程的嚴重漏洞，可能允許未經身分驗證的攻擊者取得管理權限**

iThome報導，MongoDB已修復Ops Manager中的嚴重漏洞。該漏洞位於密碼重設流程，可能允許未經身分驗證的攻擊者取得管理權限。本報導僅基於標題，並未提供更多技術細節。

**參考來源:** [MongoDB修補Ops Manager重大漏洞，涉及可能導致未經驗證攻擊者取得管理權限的密碼重設流程缺陷 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBGYjV5VDJiYVVPZXdxbllGN0NYUWVwRVNYNGd0UGpUOVJjNUlYTDFLWC1LX2dXTHB1QmNtRDhiQ015LW9qdWhTNE9UNXJNZw?oc=5>) 

---

📌 **Trellix EDR管理設備中三個嚴重漏洞遭利用並列入歐盟KEV清單**

iThome報導，三個影響Trellix EDR管理設備的嚴重漏洞已遭利用，並被列入歐盟已知被利用漏洞目錄。本報導僅基於標題，並未提供更多技術細節。

**參考來源:** [Trellix EDR管理設備3項重大漏洞遭利用，已列入歐盟KEV清單 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5ldzVUWkF3Sk1ZcEdWOUxMVWhmYzVhM0czdHNydmhYNnFNNk9FNDJIZ1JHeTYzVWZlUUktTm1jdFkwUnc4UFN0WlZZYTQ2UQ?oc=5>) 

---

📌 **Cacti 重大漏洞可讓攻擊者在無須登入且特定 Nginx 設定下建立管理員帳戶**

Cacti 1.2.0 至 1.2.31 版存在重大身分驗證繞過漏洞，當 Nginx 將請求轉發至 PHP-FPM 而未先確認請求的檔案是否存在時，未登入的攻擊者可建立永久管理員帳戶。研究人員 musicurgy 在 Rocky Linux 與 CentOS Stream 設定的 Cacti 1.2.31 上於實驗室環境示範該繞過，但未測試 Fedora、AlmaLinux、Rocky Linux 10、外掛程式或舊版。目前尚無修補版本，亦未指派 CVE，且於報導日期前未見公報告證實遭到利用。

**參考來源:** [Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups](<https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html>) 

---

📌 **Meta 警告 iPhone 與 iPad 可能僅透過造訪惡意網站即遭惡意軟體感染**

iThome 報導 Meta 警告，iPhone 與 iPad 可能僅透過造訪惡意網站即遭惡意軟體感染，惟標題為唯一來源，無其他文章細節可用。

**參考來源:** [Meta警告iPhone、iPad遭惡意軟體攻擊，僅瀏覽惡意網站就可能感染 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1jbjY4VVFHU2dPSWlYOGlqWU9Pd0ZrMS0zbEdreFFhOHk1OWFqNHV6R0lRNDhxaF9zM1J5aHBXeU1XenFsZGozTEpXbVVxdw?oc=5>) 

---

📌 **台灣好市多報告 870 筆會員記錄遭未授權存取，其中 511 筆涉及身分證號碼**

iThome 報導台灣好市多發現 870 筆會員記錄遭未授權存取，其中 511 筆涉及國民身分證號碼，惟標題為唯一來源，無其他文章細節可用。

**參考來源:** [臺灣好市多870筆會員資料遭未經授權存取，其中511筆涉及身分證字號 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5FazdTS3hHcU1fX0R5UUJXWm1BLV9fSE5seGtXaVJxODRCa2NoaW9KVkRKcWZ6Uk5RdXdxd0M0bFI0bndfT3BZTlNLTVJOdw?oc=5>) 

---

📌 **Orlando Health 遭 AI 駭客工具 ARTEX 攻擊，部分 IT 系統關閉超過一週，醫療記錄系統仍在恢復中**

iThome 報導，Orlando Health 遭到 AI 駭客工具 ARTEX 攻擊，迫使該組織關閉部分 IT 超過一週，而醫療記錄系統仍在恢復中。

**參考來源:** [Orlando Health遭AI駭客工具ARTEX攻擊，緊急關閉部分IT系統逾一週，醫療紀錄系統仍在復原 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE5OZjFKZWlEVlRVaHZZdGc3T1ZHZzlBWjRmVk5CS044U0ZDaTRIVUg1VVZ4eWRxNUYzeGNUeUZyb25ZT2xNMWk5S3JqZWIzdw?oc=5>) 

---

📌 **JVN：Tera Term 及其捆插件發現多個漏洞**

日本 JVN 報告，多個漏洞影響 Tera Term 及其捆插件。

**參考來源:** [JVN: Tera Termおよび同梱のプラグインにおける複数の脆弱性](<https://jvn.jp/jp/JVN95360045>) 

---

📌 **加密貨幣交易所 Coinbase 遭利用攻擊，超過 8000 萬美元加密貨幣可能被盜**

iThome 報導，Coinbase 遭受利用攻擊，可能導致超過 8000 萬美元加密貨幣被盜。

**參考來源:** [加密貨幣交易所Coinbase遭遇漏洞利用攻擊，恐有逾8,000萬美元加密貨幣遭竊 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFBJVllVRkM0ZjRYTmhRel9iei1URW5temx0TjhOWDJURUtHclBpcVA0TUhSeGs5V05XSlcxUmxxRkVfd0RBcjlYRTZ3Zk5LUQ?oc=5>) 

---

📌 **Eclipse Adoptium 自動化帳戶遭濫用，CI/CD 憑證外洩且 Temurin 下載連結遭竄改**

iThome 報導，攻擊者濫用 Eclipse Adoptium 自動化帳戶，導致 CI/CD 憑證外洩及 Temurin 下載連結遭變更。

**參考來源:** [Eclipse Adoptium自動化帳號遭濫用，CI/CD憑證外洩、Temurin下載連結遭竄改 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9SUjBWM3dvOU9jTnNMR1NMQWlaTk1YekxUZ0RRNERYZDAwT0FQdVlvVTMzRGwzNkVEOWk4Tk1WRlpRbk5PMWc5QVJEU3dLdw?oc=5>) 

---

📌 **新加坡 NHG Health 雲端 CRM 系統遭未授權存取，約 110 萬人個人資料受影響**

iThome 報導，新加坡 NHG Health 雲端 CRM 系統遭未授權存取，約 110 萬人的個人資料外洩。

**參考來源:** [新加坡NHG Health雲端CRM系統遭未授權存取，約110萬人個資受影響 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9KNVk0dnpiMGNDLVV5UFdQaFh0bm1BR3dGeldYZzlIQnl2T3dwcURQYTRudjlmeUlQcjd5dVBKdlBtdFJ6am56dkxZaHY4Zw?oc=5>) 

---

📌 **印尼大學網路防火牆遭利用，駭客發動大規模 WordPress 攻擊並植入 Webshell**

iThome 報導，攻擊者利用印尼大學網路內的防火牆，進行大規模 WordPress 攻擊並植入 Webshell。

**參考來源:** [印尼大學網路中的防火牆遭利用，駭客大規模攻擊WordPress網站並植入Webshell - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTFAtYTdEUHBWT1V4bGhySEVVQW5mYUpxcVBDUW1OUEZidHc0b0tuSl9kSkY1VGZJWjhTT0FDbW02NTNNdVRKbUUzRDVRaU01Zw?oc=5>) 

---

📌 **台灣僑務委員會獎學金申請系統遭駭，發現異常數據外洩，約 5,400 名海外中國學生個人資料可能外洩 - iThome**

台灣僑務委員會獎學金申請系統遭到入侵，並偵測到異常數據傳輸，約 5,400 名海外中國學生的個人資料可能外洩。

**參考來源:** [僑委會獎學金申請系統遭駭，發現資料異常外傳，約5,400名僑生個資恐外洩 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9CUjBENVp2V3pOSm1sYjIxTmVod0F0ZmpCY1Rkckw1Vkk5OFJiNGt3S3duRmd4VTN2SkozN05yaXNUOWhEbHh1eElqNWRtUQ?oc=5>) 

---

📌 **Vectra AI 強化企業 AI 時代威脅偵測與協同防禦能力；NemesIIS 攻擊顯示 AI 代理加速入侵，透過網路、身分與雲端信號掌握潛在威脅 - iThome**

Vectra AI 正強化企業 AI 時代的威脅偵測與協同防禦能力，並引用 NemesIIS 攻擊作為證據，顯示 AI 代理可透過網路、身分與雲端信號加速入侵。

**參考來源:** [Vectra AI 強化企業AI 時代威脅偵測與聯防能力從NemesIIS 攻擊事件看見AI 代理加速入侵，跨網路、身分與雲端訊號掌握潛在威脅 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTFB2VTFnaHRuOGxhRHZBVG9ybm1JWlJBYUZEaEZjZTRxbE13eTVicDMxN0duQjVCeTc0bVYySlQySFBLSHYtR2NDcHB3aw?oc=5>) 

---

📌 **wolfSSL 修補三項客戶端憑證驗證繞過漏洞；未更新可能讓攻擊者冒充合法客戶端連線 - iThome**

wolfSSL 已修補三項客戶端憑證驗證繞過漏洞，若未修補，攻擊者可能冒充合法客戶端。

**參考來源:** [wolfSSL修補三個用戶端憑證驗證繞過漏洞，若未更新可能導致攻擊者藉此冒充合法用戶端連線 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1tQTVWb0dXTVhKbjN5QUdrcXBCcjdIRGVFOXdpalVSbGQzVzFtZV9BRnlvTk5FZ0tRU3BjTGJYVF84UlhoZ3BNYm8zei1Odw?oc=5>) 

---

📌 **國際學術出版社遭遇安全事故；Nature 期刊網站與論文投稿系統中斷**

iThome 報導，一家國際學術出版社發生安全事故，導致 Nature 期刊網站及論文投稿系統下線。

**參考來源:** [國際學術出版商發生資安事件，《自然》期刊網站及論文投稿系統停擺 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9aTjA1S25YaFR3RzhaZ2dzaDl4aURtYjQxdXpzQURCU1JIa21zbjd6bzdodGMya2hVTjJobTFuekxBdkVHZzZiaVB0VlZfZw?oc=5>) 

---

📌 **Anthropic 的 Claude Desktop 悄悄掃描用戶電腦的硬體與安全細節**

CyberSecurityNews 報導，Anthropic 的 Claude Desktop 悄悄掃描用戶電腦以收集硬體與安全細節。

**參考來源:** [Anthropic's Claude Desktop Quietly Scanned Users' PCs for Hardware and Security Details - CyberSecurityNews](<https://news.google.com/rss/articles/CBMiakFVX3lxTE5yMWhoX2Ryd0EtMDBSWXRfTzZIZHJKWUUxazBTTXJKS0RuaUlfRW95WEdjUThnc0J6N1NYeWMzUDd1VVR4c3ZPd1pfSHlKeEdjODhvbS1EUWROc2lCZ014NVI5M1F6QnNrZ0HSAW9BVV95cUxNdm8wc3R2cEctMGVVX25yMXJmU0FuU1kySWNqZnItOUtkZkV1UVU1bzNqbDJZZE5adTU0aFE5MlFldkJudFl1VXhOV0tBcnJJc2N5LUFpYUI3TGU3bExqVVRDZVZtR2Eyd2hGdW1wY3c?oc=5>) 

---

📌 **瑞興銀行、立榮航空、獅子旅行、靖碁科技與矽統宣布安全事故**

iThome 報導，瑞興銀行、立榮航空、獅子旅行社、靖碁科技與矽統宣布安全事故。

**參考來源:** [瑞興銀行、長榮航太、雄獅旅行社、晶豪科技、華邦電子公告資安事故 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE9mR00xdVpLaVR4YkZqSDh0QVBUcFVjeU1LSnhhRVVnb1pvbWlPWHNsWWltbzd4bFk2amxBYWhTMHlsb1Z5WUZwQVl5ZE1DQQ?oc=5>) 

---

📌 **Singapore 線上銀行發生安全事件，138 位客戶資金遭竊**

iThome 報導，一家新加坡線上銀行發生安全事件，導致 138 個客戶帳戶的資金被竊取。

**參考來源:** [新加坡網銀發生資安事件，138名客戶資金遭盜轉 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE1HdE1UUFN2ZVlGNm5sSzRRbnVPQS0wRGxaZWxSXzhIb1dwMXYtT3d3NEVGUlV4OXFiYm53MDJFYnpmZ0szVm5IVmk3M2o1Zw?oc=5>) 

---

📌 **會員個人資料**

iThome 報導一起涉及會員個人資料的事件。

**參考來源:** [會員個資 - iThome](<https://news.google.com/rss/articles/CBMidkFVX3lxTE5hOU1qRlIzSFl5RkRvM1Rqc18yVThYNzBKVUdrT25pZm1CU0tHRHczeDB3Y0Zuak9RVmg5SjJmc0NvbXYwUHZyQ01hUlJEUHRUdVh1SDdDSEdxMDkzbWtqSGo0Zy1NMXlHNmFBeXZ0bWh1LVFBVXc?oc=5>) 

---

📌 **Anthropic 因 Claude 被揭有用戶追蹤裝置而引發隱私顧慮**

AOL.com 報導，有關 Anthropic 的 Claude 包含被報告的用戶追蹤裝置，引發隱私顧慮。

**參考來源:** [Anthropic sparks privacy concerns over Claude's reported user-tracking device - AOL.com](<https://news.google.com/rss/articles/CBMiigFBVV95cUxQZmpMOWx1QUdLNHpLNmxEZ0JIN2dGbGQzU1hkWU0tZGlzRFNYcE1raFNKLXEtMTNhZnJKZ0ljc0xWX0FTbTVXX0tBVEhiTFY2XzNzejc1dFpidkVjNDhLRkR3VTN1VFhtTkJNRUM2d3NsM0dBd3dkcGtVdHczMGVTdlF3aUt2U0lHbmc?oc=5>) 

---

📌 **NHG Health - iThome**

iThome 報導 NHG Health。可用標題中未提供進一步細節。

**參考來源:** [NHG Health - iThome](<https://news.google.com/rss/articles/CBMiU0FVX3lxTE9IUkR6d0JqNTM0bzVob21UbUp2THpUT2NnU1BmSFlESG1CdUpKYlRHblZ1czhQcWRFNW03eklZM1ptVTdIV1RmSmhwM2Ftd005SDFJ?oc=5>) 

---

📌 **Cabal 組織竊取美國郵政署數據**

Xakep 報導，威脅組織 The Cabal 從美國郵政署竊取數據。可用標題中未提供進一步細節。

**參考來源:** [Группировка The Cabal похитила данные у Почтовой службы США](<https://xakep.ru/2026/12/28/the-cabal-usps>) 

---

📌 **QNAP 發布 2026 年賞金計畫結果，與全球研究員合作以深化長期夥伴關係 - iThome**

iThome 報導，QNAP 宣布其 2026 年賞金計畫結果及與全球安全研究員的持續合作。可用標題中未提供進一步細節。

**參考來源:** [QNAP 公布 2026 年 Bounty Program 成果，攜手全球研究員深化長期協作 - iThome](<https://news.google.com/rss/articles/CBMiS0FVX3lxTE1aWkFYSTZTOVFqOFc4V3FocjIteWItTDNkX2hzUjdlNVl6NUJnNkV2aHBadHdOZjhFankwV3Z4elF6a0lsRWdmN3lXdw?oc=5>) 

---

📌 **Python 官方測試網站先前未驗證上傳者身分，CPython 效能數據可能失真**

iThome 報導指出，Python 官方測試網站先前未驗證上傳者身分，意味著 CPython 效能數據可能失真。

**參考來源:** [Python官方測試網站過去未驗證上傳者身分，CPython效能數據可能失真 - iThome](<https://news.google.com/rss/articles/CBMiTkFVX3lxTE0tMWFwZVpvS0lwd0lHdFVfMjBqb2dOQXppRXBDb3JwNDdkTmlBN2J2bDViZmdONFllemZzU29FbG5YQnN3NXBORHNYVWduQQ?oc=5>) 

---

📌 **JVN：GROWI 欠缺授權檢查漏洞**

JVN 報告 GROWI 存在一項涉及欠缺授權檢查的漏洞。

**參考來源:** [JVN: GROWIにおける権限チェックの欠如の脆弱性](<https://jvn.jp/vu/JVNVU91629745>) 

補充搜尋內容來源：[Brave Search API](https://brave.com/search/api/)


<!-- ciso-revision:ciso-20261228-1-1798475190769 -->
