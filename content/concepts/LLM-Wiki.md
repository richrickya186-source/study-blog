---
title: LLM Wiki
tags: [llm, pkm]
type: concept
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-14
---

LLM Wiki 是 Andrej Karpathy 在 2026 年 4 月提出的知識管理模式：不是每次問問題都讓 LLM 從原始文件重新找答案（RAG），而是讓 LLM **持續維護一份整理好、互相連結的 wiki**，知識會一直累積。

## 三層架構
| 層 | 本 vault 的位置 | 說明 |
|---|---|---|
| Raw sources | `raw/` | 原始資料，只讀 |
| Wiki | `wiki/` | LLM 寫的摘要、概念頁、實作頁 |
| Schema | `CLAUDE.md` | 告訴 LLM 規則與流程 |

再加兩個特別檔：`index.md`（目錄，LLM 先讀它找頁面）與 `log.md`（時間順序的操作紀錄）。

## 三個操作
- **Ingest**：丟一份新資料，LLM 寫摘要並更新相關頁面。
- **Query**：問問題，LLM 先查 index 再讀頁面回答；好答案存回 wiki。
- **Lint**：定期檢查矛盾、孤兒頁、缺漏。

## 以後怎麼「調用」筆記
1. **本機**：用 Claude Code 等 agent 開這個資料夾，它會先讀 `CLAUDE.md`。
2. **網路上**：網站根目錄的 `/llms.txt`（索引）與 `/llms-full.txt`（全文），可以貼給任何 LLM 或讓它抓取。
3. **Claude Project**：把 `llms-full.txt` 上傳到 Project 知識庫。

相關：[[concepts/Obsidian]]、[[labs/Lab01-Obsidian部落格]]
