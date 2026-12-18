---
title: DevOps
tags: [devops]
type: concept
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-18
---

DevOps 是讓**開發（Dev）**和**維運（Ops）**一起負責軟體從寫好到上線的文化與做法，核心手段是自動化：把建置、測試、部署寫成可重複執行的流程。

## 重點
- **自動化**：手動步驟寫成腳本或 [[concepts/CI-CD|CI-CD]] pipeline。
- **版本控制一切**：程式碼、設定檔、基礎架構（IaC）都放進 [[concepts/Git]]。
- **小步快跑**：小改動、常部署，出錯容易找、容易回復。
- **回饋迴圈**：監控、日誌、告警，讓問題被快速看見。

## 常見工具鏈
| 階段 | 工具例 |
|---|---|
| 版本控制 | [[concepts/Git]]、[[concepts/GitHub]]、GitLab |
| CI/CD | [[concepts/GitHub-Actions]]、Jenkins、GitLab CI |
| 容器 | [[concepts/Docker]]、Kubernetes |
| IaC | Terraform、Ansible |
| 監控 | [[concepts/Prometheus]]、Grafana |

## 在這個 lab 裡
[[labs/Lab01-Obsidian部落格]] 就是一條最小的 DevOps 流程：寫筆記 → `git push` → Actions 自動建置 → 自動發佈到 [[concepts/GitHub-Pages]]。
