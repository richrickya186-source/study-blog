---
title: CI/CD
tags: [devops, cicd]
type: concept
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-14
---

CI/CD 是「持續整合 / 持續交付（部署）」：每次把程式推上去，就自動建置、測試，通過後自動部署，取代人工一步步操作。

- **CI（Continuous Integration）**：每次 push 自動 build + test，及早發現錯誤。
- **CD（Continuous Delivery / Deployment）**：通過測試後自動產出可發佈版本，甚至直接上線。

## Pipeline 的基本組成
觸發條件（trigger）→ 工作（job）→ 步驟（step）→ 產物（artifact）→ 部署（deploy）

## 本 lab 的 pipeline
`git push` → [[concepts/GitHub-Actions]] 觸發 → 安裝 Quartz → [[concepts/靜態網站產生器|產生 HTML]] → 上傳產物 → 部署到 [[concepts/GitHub-Pages]]

相關：[[concepts/DevOps]]
