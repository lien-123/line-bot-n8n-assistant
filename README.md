# LINE AI 個人行動助理（n8n + Gemini）

本專案是一個 LINE 上的 AI 個人助理，使用者以自然語言對話即可查詢天氣、記帳與建立行程。系統以 n8n 建構自動化流程，由 Google Gemini 擔任 AI Agent，判斷使用者意圖後自動呼叫對應工具。

## 專案資訊

| 項目 | 內容 |
|---|---|
| 類型 | 個人專案（獨立開發） |
| 期間 | 2026 年 3 月 |
| 動機 | 減少查詢資訊、記帳與排程等日常重複操作 |

## 系統架構
```
LINE 使用者
   │  傳送訊息
   ▼
Webhook ──► Edit Fields（取出訊息、replyToken、使用者 ID）
                │
                ▼
           Date & Time（提供目前時間給 AI）
                │
                ▼
           AI Agent（Google Gemini）◄── Simple Memory（依使用者保留對話記憶）
            │      │        │
            ▼      ▼        ▼
   OpenWeatherMap  Google Sheets  Google Calendar
     （天氣）       （記帳）       （建立行程）
                │
                ▼
     HTTP Request ──► LINE Messaging API（回覆使用者）
```

## 功能
| 情境 | 範例訊息 | AI 執行的動作 |
|---|---|---|
| 天氣查詢 | 「明天去台中要帶傘嗎？」 | 查詢天氣，回覆氣溫、體感溫度、降雨機率與穿衣建議；沒說地點時會主動追問 |
| 記帳 | 「午餐吃拉麵 220 元」 | 擷取金額、日期、備註寫入 Google 試算表，並回報記錄結果 |
| 排行程 | 「週五下午三點跟教授開會」 | 在 Google 日曆建立活動 |

## 設計重點
- **Prompt 設計**：在 System Prompt 中定義各工具的觸發時機、輸出格式與缺漏資訊的追問方式
- **多工具 AI Agent**：由 LLM 自行判斷要呼叫哪個工具，不需寫死規則
- **對話記憶**：以 LINE 使用者 ID 作為 session，讓每位使用者有各自的上下文
- **時間感知**：先取得目前時間再交給 AI，讓「明天」、「下週五」等相對時間能正確換算
- **憑證管理**：API 金鑰與帳號憑證統一存放於 n8n Credentials，公開的 `workflow.json` 不含任何金鑰與個人 ID

## 開發過程中的問題與解決
| 問題 | 原因 | 解決方式 |
|---|---|---|
| Webhook 無法接收訊息 | URL 設定錯誤 | 改用正確的 endpoint，並確認服務可對外連線 |
| LINE 沒有回應 | 回傳格式不符合 API 規範 | 依 LINE Messaging API 規範修正 JSON 格式 |

## 未來改進方向
- 以正式資料庫取代 Google Sheets，儲存使用者資料與操作紀錄
- 加入提醒等更多指令
- 強化錯誤處理機制

## 技術棧
n8n · Google Gemini · LINE Messaging API · Google Sheets API · Google Calendar API · OpenWeatherMap API

## 使用方式
1. 在 n8n 匯入 `workflow.json`
2. 設定各節點的憑證：Gemini API、OpenWeatherMap、Google Sheets / Calendar（OAuth2）、LINE Channel Access Token（Header Auth）
3. 將 `<GOOGLE_SHEET_ID>`、`<GOOGLE_CALENDAR_ID>` 換成自己的試算表與日曆
4. 把 Webhook 網址填入 LINE Developers Console 的 Webhook URL
