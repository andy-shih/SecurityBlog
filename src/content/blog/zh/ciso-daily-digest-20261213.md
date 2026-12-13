---
title: "CISO 每日摘要：中國駭客利用尼泊爾西藏水災餌食，透過滲透網路釣魚活動鎖定超過 200 個目標 (20261213)"
description: "StormBamboo 利用尼泊爾西藏救災主題進行標章網路釣魚，向超過 200 個藏族、尼泊爾及國際目標傳送 Sliver 植入程式，並利用遭入侵的尼泊爾與印度政府基礎設施以及檔案巢狀結構繞過 Windows 標記網頁警告。"
pubDate: 2026-12-13
tags: ["cybersecurity","threat-intelligence","ciso-daily"]
author: "Security Solutions Team"
featured: true
---

## 中國駭客利用尼泊爾西藏水災餌食，透過滲透網路釣魚活動鎖定超過 200 個目標

Volexity 觀察到 StormBamboo（一個與中國有關的網路間諜組織，亦稱 Bronze Highland、Daggerfly 及 Evasive Panda）進行標章網路釣魚活動，使用與 2026 年 8 月尼泊爾西藏水災相關的餌食，鎖定藏族組織並傳送 Sliver 植入程式。

攻擊者從尼泊爾 Bagmati 省政府遭入侵的帳戶發送電子郵件，並連結至遭入侵的印度網站（包括 AIIMS Raipur）上存放的惡意 TAR.GZ 檔案，檔案包含 HEADACHE 下載器，會從 blog.tibetanmonasteries.com 下載 Sliver。

2026 年 3 月 26 日至 9 月 2 日期間，StormBamboo 發動至少五波網路釣魚活動，使用遭入侵的印度政府基礎設施與台灣政府電子郵件帳戶，部分信件採用含 OLE 物件的 Word 文件來部署 HEADACHE，並在遭入侵的主機上執行 Sliver。

### 📌對 CISO 的影響

- **強化對災難餌食的網路釣魚防禦 —** 將與災難相關的電子郵件求助視為高風險，並對要求核實傷亡或失蹤人員訊息的訊息，強制執行附件沙盒、URL 隔離與使用者回報。
- **監控受信任入侵鏈 —** 偵測 DLL 側載、OLE 物件執行與檔案解壓縮行為，特別是來自遭入侵的合法政府或教育網域時。
- **驗證 C2 與威脅情報覆蓋 —** 封鎖已知的 Sliver C2 網域，如 blog.tibetanmonasteries.com，並使用關於 StormBamboo、HEADACHE 與相關中國駭客工具的策展情報來擴充威脅搜尋。

**參考來源:** [China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phishing Campaign Targeting Over 200](<https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html>)

---

## 本週活躍威脅



<!-- ciso-revision:ciso-20261213-1-1797175906317 -->
