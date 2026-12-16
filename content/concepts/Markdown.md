---
title: Markdown
tags: [writing]
type: concept
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-14
---

Markdown 是用簡單符號標記格式的純文字語法，本 wiki 每一頁都是 `.md` 檔。純文字的好處：[[concepts/Git]] 好比對、LLM 好讀寫、任何工具都能開。

## 常用語法
```markdown
# 標題一   ## 標題二
**粗體**  *斜體*  `行內程式碼`
- 清單
1. 編號清單
[連結文字](https://example.com)
![圖片](raw/assets/pic.png)
| 表 | 格 |
|---|---|
```

## Obsidian 擴充語法
- `[[頁面名稱]]`：wikilink，連到另一頁
- `[[頁面名稱|顯示文字]]`：換顯示文字
- `> [!note]`、`> [!warning]`：callout 提示框
- 檔案開頭 `---` 包起來的是 **frontmatter**（YAML 格式的屬性）

相關：[[concepts/Obsidian]]
