---
title: Obsidian
tags: [tools, pkm]
type: concept
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-14
---

Obsidian 是筆記軟體，「資料庫」就是電腦上的一個資料夾（vault），每則筆記都是 [[concepts/Markdown]] 檔。因為是普通檔案，可以直接用 [[concepts/Git]] 做版本控制、讓 LLM 直接讀寫。

## 好用功能
- **雙向連結**：`[[頁面]]`，對方頁面的 Backlinks 會顯示誰連到它。
- **Graph view**：看所有筆記的連結關係，找出孤兒頁。
- **Templates**（核心外掛）：插入 `templates/` 裡的範本。
- **Properties**：編輯 frontmatter。

## 建議設定（本 vault）
- 設定 → 檔案與連結 → **新附件的預設位置**：`raw/assets`
- 設定 → 檔案與連結 → **內部連結類型**：「相對於 vault 根目錄的路徑」或「盡可能短」皆可
- 設定 → 核心外掛 → **範本** → 範本資料夾：`templates`
- 社群外掛（選用）：**Obsidian Git**，可在 Obsidian 裡直接 commit / push

在 [[concepts/LLM-Wiki]] 裡，Obsidian 是「IDE」：LLM 改檔案，我在 Obsidian 即時看結果。
