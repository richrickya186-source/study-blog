---
title: GitHub Pages
tags: [devops, github, web]
type: concept
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-14
---

GitHub Pages 是 [[concepts/GitHub]] 提供的免費靜態網站託管：只能放 HTML/CSS/JS 這類靜態檔，不能跑後端程式，所以要先用[[concepts/靜態網站產生器]]把 [[concepts/Markdown]] 轉成 HTML。

## 網址
`https://<帳號>.github.io/<repo名稱>/`

## 啟用方式（本 lab）
Repo → **Settings → Pages → Build and deployment → Source** 選 **GitHub Actions**，之後由 [[concepts/GitHub-Actions]] 部署。

> [!question] 待確認
> 改完要等 Actions 跑完（約 1–2 分鐘）網站才會更新。
