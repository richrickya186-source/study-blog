---
title: GitHub Actions
tags: [devops, cicd, github]
type: concept
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-14
---

GitHub Actions 是 [[concepts/GitHub]] 內建的 [[concepts/CI-CD]] 服務：在 repo 的 `.github/workflows/` 放一份 YAML，符合條件（例如 push）時 GitHub 就開一台虛擬機照著跑。

## 結構
```yaml
name: 名稱
on:                 # 觸發條件
  push:
    branches: [main]
jobs:
  build:            # 一個 job = 一台 runner
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4   # 用別人寫好的 action
      - run: echo hello             # 直接跑指令
```

## 名詞
| 名詞 | 意思 |
|---|---|
| workflow | 一份 YAML 檔，一條自動化流程 |
| job | 在同一台 runner 上執行的一組步驟；job 之間可用 `needs` 排順序 |
| step | `uses`（套用 action）或 `run`（執行 shell 指令） |
| runner | 執行工作的虛擬機 |
| artifact | job 產出、可傳給下一個 job 的檔案 |

## 除錯
到 repo 的 **Actions** 分頁，點失敗的那次執行，展開紅色叉叉的 step 看 log。

本 lab 的 workflow：`.github/workflows/deploy.yml`，見 [[labs/Lab01-Obsidian部落格]]。
