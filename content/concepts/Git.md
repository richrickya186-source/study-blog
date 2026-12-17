---
title: Git
tags: [devops, git]
type: concept
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-17
---

Git 是分散式版本控制系統，記錄檔案的每一次修改（commit），可以回到任何舊版本、開分支平行開發，再合併回來。

## 三個區域
工作目錄 →（`git add`）→ 暫存區 staging →（`git commit`）→ 本機儲存庫 →（`git push`）→ 遠端（[[concepts/GitHub]]）

## 常用指令
完整的分類速查表（含 reset、rebase、reflog 等進階指令）見 [[concepts/Git-指令速查]]。

```bash
git init                      # 把目前資料夾變成 Git 儲存庫
git status                    # 看哪些檔案改了
git add .                     # 全部加入暫存區
git commit -m "說明這次改了什麼"
git branch -M main            # 主分支命名為 main
git remote add origin https://github.com/帳號/repo.git
git push -u origin main       # 第一次推送，之後只要 git push
git pull                      # 拉回遠端的更新
git log --oneline             # 看提交歷史
```

## .gitignore
列出「不要進版本控制」的檔案，例如 Obsidian 的 `workspace.json`（每次開關都會變，只會製造雜訊）。

## 相關
- [[concepts/Git-指令速查]]：依用途分類的指令表
- [[concepts/GitHub]]、[[concepts/DevOps]]
