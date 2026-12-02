# LINE AI 個人行動助理（n8n + Gemini）

在 LINE 上用自然語言對話，就能**查天氣、記帳、排行程**的 AI 助理。
以 n8n 建構自動化流程，由 Google Gemini 擔任 AI Agent，判斷使用者意圖後自動呼叫對應工具。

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

## 技術棧
n8n · Google Gemini · LINE Messaging API · Google Sheets API · Google Calendar API · OpenWeatherMap API

## 使用方式
1. 在 n8n 匯入 `workflow.json`
2. 設定各節點的憑證：Gemini API、OpenWeatherMap、Google Sheets / Calendar（OAuth2）、LINE Channel Access Token（Header Auth）
3. 將 `<GOOGLE_SHEET_ID>`、`<GOOGLE_CALENDAR_ID>` 換成自己的試算表與日曆
4. 把 Webhook 網址填入 LINE Developers Console 的 Webhook URL
