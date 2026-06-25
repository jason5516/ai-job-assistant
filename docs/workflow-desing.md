# Workflow Design

## Sprint 1: JD Analyzer

### Goal

使用 n8n 和 MiniMax 將資料散亂的 JD 經過 AI 整理重點後輸出成 json 格式。

### Workflow

Webhook  
→ 驗證b污辱 
→ 使用 MiniMax 分析 JD 
→ Parse AI JSON Output  
→ Normalize JD Data  
→ 回傳 API 結果

### Nodes

| Node | Purpose |
|---|---|
| Webhook | 接收 POST request 的 job_description |
| IF | 驗證 job_description 是否為空 |
| LLM | 使用 MiniMax-M2.7，執行 job_description 資料的統整並輸出成 json 檔格式 |
| Code: Parse JSON | Converts AI 回覆 to JSON，並確保 API response 格式正確 |


