---
title: GitHub
tags: [devops, git]
type: concept
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-14
---

GitHub 是放 [[concepts/Git]] 儲存庫（repository）的雲端平台，除了存程式碼，還內建 [[concepts/GitHub-Actions]]（CI/CD）與 [[concepts/GitHub-Pages]]（網站託管）。

## 本 lab 用到的功能
- **Repository**：存放整個 [[concepts/Obsidian]] vault。
- **Actions**：push 後自動把 `wiki/` 轉成 HTML。
- **Pages**：把產生的 HTML 公開成 `https://帳號.github.io/repo/`。

> [!warning] 公開 repo 注意
> 免費帳號的 GitHub Pages 需要 public repo，裡面的東西任何人都看得到，不要放密碼、金鑰、公司內部資料。

## 登入
從命令列 push 時，密碼要用 **Personal Access Token**，或安裝 GitHub Desktop / Git Credential Manager 用瀏覽器登入。
