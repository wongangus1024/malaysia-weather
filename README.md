# 馬來西亞即時天氣預報 (Malaysia Weather Live)

一個零建置、單一檔案的馬來西亞即時互動式天氣預報網頁，整合馬來西亞政府官方開放氣象資料（MET Malaysia / `data.gov.my`）與即時氣象感測數據。

🌐 **線上瀏覽網址**：[https://wongangus1024.github.io/malaysia-weather/](https://wongangus1024.github.io/malaysia-weather/)

## 核心功能

- **官方 7 天預報與即時警報**：直接串接 [Malaysia's Official Open API (`data.gov.my`)](https://developer.data.gov.my/realtime-api/weather)（MET Malaysia，CC BY 4.0），涵蓋全馬約 440 個市鎮（`Tn`）、縣區（`Ds`）、州屬（`St`）與休閒區（`Rc`），支援早／午／晚三時段詳情展開與即時氣象／地震警報查詢。
- **即時氣象儀表板與 24 小時逐時趨勢**：整合免 API Key 的 [Open-Meteo](https://open-meteo.com/) 提供即時溫度、體感溫度、濕度、風速風向、紫外線指數（UV）、氣壓、能見度、日出日落，以及 Chart.js 平滑 24 小時溫度／降雨機率折線圖與橫向時段卡片。
- **空氣品質指數 (API / AQI)**：串接 Open-Meteo Air Quality API (CAMS)，提供 US AQI／EU AQI 讀數、對照大馬環境局（DOE API）與 US EPA 的 6 段色階條、健康與戶外運動建議、未來 24 小時最佳空氣時段分析，以及 PM2.5、PM10、O₃、NO₂、SO₂、CO 六大污染物明細（並提供 DOE APIMS 官方測站快速連結）。
- **速率限制保護**：遵循 `data.gov.my` 每分鐘 4 次請求限制，採本地 15 分鐘快取與 16 秒手動更新冷卻。
- **雙語城市搜尋與常用收藏**：支援繁／簡體中文、英文與馬來文搜尋（預設吉隆坡），支援 °C / °F 即時切換與 `localStorage` 常用城市持久化。
- **毛玻璃擬態與動態天氣背景**：依即時天氣與馬來西亞時間（MYT, UTC+8）日夜狀態自動平滑切換晴天光暈、飄落雨滴、雷暴微閃、煙霞與星空動畫。

## 資料來源與授權

- 7 天官方預報與警報：**MET Malaysia (Malaysian Meteorological Department)** via `api.data.gov.my`（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）
- 即時氣象感測、逐時預報與空氣品質：**Open-Meteo (CAMS)**（免 API Key）；官方地面空氣測站可參考 [Malaysia DOE APIMS](https://apims.doe.gov.my/)
