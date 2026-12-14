# DeVops 部落格 — LLM Wiki 規則

這個專案是一個用 Obsidian 寫作、Quartz 轉成網頁、GitHub Pages 發佈的課程部落格。
**作者專注寫文章；LLM 負責整理（標籤、連結、目錄、審稿）。**

## 資料夾

| 路徑 | 用途 | 是否發佈 |
|---|---|---|
| `content/` | Obsidian vault，所有文章都在這裡 | 是 |
| `content/index.md` | 首頁與文章目錄 | 是 |
| `content/posts/` | 作者寫的文章 | 是 |
| `content/tags/` | 每個標籤的說明頁（檔名 = 標籤名） | 是 |
| `content/templates/` | Obsidian 文章範本 | 否（已在 Quartz 設定忽略） |
| `raw/` | 老師講義、參考資料、審稿紀錄 | 否 |
| `raw/reviews/` | LLM 審稿報告（每篇一份） | 否 |

其餘（`quartz/`、`quartz.config.ts`、`quartz.layout.ts`、`package.json`）是 Quartz 本體，**除非作者要求，不要修改**。

## 文章格式

每篇文章放在 `content/posts/`，檔名用英文小寫加連字號（如 `first-class-notes.md`），標題用中文寫在 frontmatter：

```yaml
---
title: 第一堂課心得
date: 2026-12-14
tags:
  - 課程
  - 筆記
description: 一句話摘要（會顯示在預覽與搜尋結果）
draft: false
---
```

- `draft: true` 的文章不會發佈。
- 內文用一個 `#` 以外的標題起頭（`##` 開始），因為 `title` 已經是 H1。
- 文章間用 Obsidian 雙向連結：`[[first-class-notes|第一堂課心得]]`。
- 圖片放 `content/attachments/`，用 `![[圖片.png]]` 引用。

## 標籤規則（受控詞表）

只使用下列標籤；需要新標籤時，先問作者，同意後同時建立 `content/tags/<標籤>.md`。

- `課程` — 上課內容與心得
- `筆記` — 學習筆記
- `工具` — Obsidian、Quartz、Git、GitHub 等
- `作業` — 作業與繳交相關
- `想法` — 個人想法與反思

規則：每篇 1–4 個標籤；不用同義詞（不要同時有「課程」和「上課」）；不用英文大小寫混用。

## LLM 可以做的事

1. **標籤檢查**：找出不在詞表內、重複、拼寫不一致的標籤，列出建議，經作者同意才改。
2. **補連結**：找出文章間應該互相連結的地方，用 `[[ ]]` 補上；列出新增了哪些。
3. **維護目錄**：更新 `content/index.md` 的文章清單（依日期新到舊）。
4. **審稿**：讀文章後，把意見寫成 `raw/reviews/<檔名>-review.md`，包含：錯字與語病、結構與邏輯、可補充處、可連結處。**不直接改作者的文章內容。**
5. **檢查發佈**：確認 frontmatter 完整、連結沒有斷、`draft` 狀態正確。

## LLM 不可以做的事

- 不改寫作者的觀點與文字，除非作者明確要求。
- 不刪除文章或標籤頁。
- 不在 `content/` 以外建立會被發佈的檔案。
- 不憑空加入作者沒寫過的經歷或事實。

## 常用指令

```
npx quartz build --serve     # 本機預覽 http://localhost:8080
npx quartz sync              # 提交並推送到 GitHub（會觸發自動部署）
```
