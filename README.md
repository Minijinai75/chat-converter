# Chat-to-ST Converter 對話紀錄轉換器

把 Gemini、ChatGPT 或任何純文字對話紀錄轉成 SillyTavern 的 `.jsonl` 聊天檔，讓搬家玩家帶走舊對話。

## 使用方式

1. 用瀏覽器打開 `chat-converter.html`
2. 拖放 / 選擇對話 TXT 檔，或直接貼上文字
3. 工具自動偵測說話者，確認角色分配
4. 填寫角色名稱與使用者名稱
5. 下載 `.jsonl` 檔
6. 在 SillyTavern 中選擇角色 → 匯入聊天 → 選擇下載的 `.jsonl`

## 支援的輸入格式

通用解析器，不綁定單一格式。能自動辨識以下模式：

| 來源 | User 標記 | AI 標記 |
|------|-----------|---------|
| Gemini 備份小精靈 | `你：` | `{name}(GEMINI)：` |
| 通用聊天紀錄 | `USER:` / `User:` / `Human:` | `AI:` / `Assistant:` / `ChatGPT:` |
| 自訂 | 任何 `{名稱}：` 或 `{name}:` 模式 | 同左 |

偵測失敗時可手動指定哪個是使用者、哪個是角色。

## 輸出格式

SillyTavern 原生 `.jsonl` 聊天檔。第一行是 metadata header，後續每行是一則訊息：

```jsonl
{"chat_metadata":{},"user_name":"unused","character_name":"unused"}
{"name":"User","is_user":true,"send_date":"2026-01-01T00:00:00.000Z","mes":"訊息內容","extra":{}}
{"name":"Character","is_user":false,"send_date":"2026-01-01T00:00:00.001Z","mes":"回覆內容","extra":{}}
```

透過 ST 內建的「匯入聊天」功能匯入（角色頁 → 管理聊天 → 匯入）。

## 技術細節

- 單一 HTML 檔，零外部依賴
- 行動優先設計（手機可用）
- 品牌風格與 stpreset-viewer 工具箱統一

## 開發紀錄

- 26/06/17 — 專案建立，Phase 1 獨立網頁工具開發中
