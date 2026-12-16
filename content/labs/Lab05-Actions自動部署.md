---
title: Lab05 用 GitHub Actions 讓部落格自動建置並上線（講義 3-1）
date: 2026-12-16
tags: [devops, github-actions, cicd, github-pages, lab]
type: lab
course: devops
created: 2026-12-16
updated: 2026-12-16
---

照老師講義 3-1（動作 36～43），在 study-blog 加入 GitHub Actions 流程檔、開啟 GitHub Pages，從此只要 `git push`，一分鐘內網站就自動更新。這是完整的 [[concepts/CI-CD|CI-CD]]：push 之後的建置和部署都交給雲端自動完成。

> [!info] 成果
> - 網站：https://richrickya186-source.github.io/study-blog/
> - 流程檔：`.github/workflows/deploy.yml`（commit `9a7c581 加上自動部署`）
> - 第一次執行：#1 **Success，55 秒**（build 30 秒、deploy 16 秒）

> [!note] 截圖
> PowerShell 畫面是我自己截的；GitHub 和網站頁面是 Claude 截的實際畫面。

## 這一節的流程

```
36 到 Quartz 官方文件複製流程檔
37 存成 .github/workflows/deploy.yml（改 3 個地方）
38 commit（獨立一筆，先不要 push）
39 GitHub 開啟 Pages（Source 選 GitHub Actions）
40 git push → 觸發流程
41 Actions 頁面看 build、deploy
42 打開網站驗收
43 讀流程檔，對照每一站
```

**現在部落格的運作方式**：
```
Obsidian 寫筆記 → git add / commit → git push → GitHub Actions 建置 → 1 分鐘內網站更新
```

---

## 動作 36：複製官方流程檔

https://quartz.jzhao.xyz/hosting →「GitHub Pages」那段 YAML 範例（開頭 `name: Deploy Quartz site to GitHub Pages`）。

study-blog 裡的 `docs/hosting.md` 就是這份文件的原始檔，內容一樣。

**要改的 3 個地方**

| 位置 | 官方範例 | 改成 | 原因 |
|---|---|---|---|
| `branches:` | `- v5` | `- main` | 範例是 Quartz 作者 v5 分支用的，我的分支叫 main |
| Install Quartz plugins | `npx quartz plugin install` | `node quartz/bootstrap-cli.mjs plugin install` | 見下方 |
| Build Quartz | `npx quartz build` | `node quartz/bootstrap-cli.mjs build` | 同上 |

**為什麼不用 `npx quartz`？**
在 Windows 存檔時，`quartz` 這個啟動檔會失去 Linux 的「可執行」權限標記（就是 Linux 的 `chmod +x`）。Actions 的機器是 Linux，第一次剛好會過，第二次起就會出現 `quartz: Permission denied`。直接用 `node` 執行 `bootstrap-cli.mjs` 就不需要那個標記。

---

## 動作 37：存成流程檔

```powershell
mkdir .github\workflows
notepad .github\workflows\deploy.yml
```

貼上改好的範例，`Ctrl + S` 存檔。

> [!warning] YAML 對縮排很敏感
> 只能用**空白**，不能用 Tab；每一層的空白數要一致。用複製貼上最安全。

1-1 動作 05 刪掉的 `.github` 是 **Quartz 作者**的流程；這次建的是**我自己**的。GitHub 只會讀 `.github/workflows/` 裡的 `.yml`，放錯位置就不會執行。

---

## 動作 38：commit（先不要 push）

```powershell
git add .github/workflows/deploy.yml
git commit -m "加上自動部署"
git log --oneline -3
```

![commit 後本機領先遠端](../attachments/lab05/01-commit-ahead.png)

- 流程檔是一件獨立的事，單獨一筆，以後要撤回不會牽連文章
- `main` 和 `origin/main` 不在同一行 → 本機**領先 1 筆**（2-1 學的 ahead）

> [!warning] 先開 Pages 再 push
> push 的瞬間流程就開始跑；Pages 還沒開的話，最後的 deploy 會因為沒有權限失敗。

---

## 動作 39：開啟 GitHub Pages

repo → Settings → Pages → Build and deployment → **Source** 選 **GitHub Actions**。下面的 Jekyll、Static HTML 範本卡片**不要按**。

| Source | 運作方式 |
|---|---|
| Deploy from a branch | 直接拿分支裡做好的 HTML 當網站 |
| **GitHub Actions** | 由流程檔先建置（Markdown → HTML）再部署 ← 我的 repo 放的是 Markdown，要選這個 |

部署成功後，這一頁會顯示網址：

![Pages 已上線](../attachments/lab05/02-pages-live.jpg)

---

## 動作 40：push，觸發流程

```powershell
git push
```

這次的 push 帶有 `.github/workflows/deploy.yml`，GitHub 收到後發現 `on: push: branches: main` 符合，立刻開一台 Ubuntu 機器開始跑。終端機馬上結束，但雲端還要跑大約 1 分鐘。

---

## 動作 41：看 Actions

repo → **Actions** → 「加上自動部署 #1」。

![執行摘要](../attachments/lab05/03-run-summary.jpg)

| 項目 | 結果 |
|---|---|
| 觸發 | push，commit `9a7c581` |
| 狀態 | Success |
| 總時間 | 55 秒 |
| build / deploy | 30 秒 / 16 秒 |
| Artifacts | github-pages，3.78 MB（build 做好的網站打包檔，交給 deploy） |

中間的連線代表 `needs: build`：**build 成功才會 deploy**，壞掉的網站不會被發佈。

點 build 看每一站：

![build 的每一站](../attachments/lab05/04-build-steps.jpg)

| 站 | 做什麼 | 對應本機 |
|---|---|---|
| Run actions/checkout | 把 repo 下載到雲端機器 | （本機本來就有） |
| Run actions/setup-node | 安裝 Node.js 24 | `nvm install` |
| Cache dependencies / Cache Quartz plugins | 快取套件，第二次之後比較快 | — |
| Install Dependencies | `npm ci` 安裝套件（7 秒） | `npm i` |
| Install Quartz plugins | 安裝外掛（例如 Excalidraw） | `npx quartz create` 時自動裝 |
| Build Quartz | content/ → HTML，輸出到 public/（5 秒） | `npx quartz build` |
| Upload artifact | 把 public/ 打包交給 deploy | — |
| Post ... | 收尾：存快取 | — |

---

## 動作 42：打開網站驗收

https://richrickya186-source.github.io/study-blog/

![網站首頁](../attachments/lab05/05-site-home.jpg)

| 檢查 | 結果 |
|---|---|
| 首頁、封面圖 | ✅ |
| 網頁標題「ckc102 學習筆記」、介面中文 | ✅（`pageTitle`、`locale: zh-TW` 生效） |
| 內部連結 | ✅ 首頁 34 個連結都能點 |
| 截圖顯示 | ✅ |
| **左側「探索」沒有 raw、wiki** | ✅ 只有 concepts、labs、操作日誌、讀後筆記 |
| 別人看得到 | 用手機（不登入）打開同一個網址驗證 |

> [!tip] 用陌生人的身份驗收
> 自己的電腦可能有登入狀態或快取。用手機、不登入 GitHub 打開，看得到才代表真的公開上線。

---

## 動作 43：讀流程檔

```powershell
notepad .github\workflows\deploy.yml
```
只看不改，關掉時選「不要儲存」。

```
觸發：push 到 main
  ↓
build（ubuntu-latest）
  checkout → setup-node → cache ×2 → npm ci → plugin install → build → upload artifact
  ↓ needs: build
deploy
  deploy-pages → 網站上線
```

| 區塊 | 意思 |
|---|---|
| `on: push: branches: - main` | 什麼時候跑 |
| `permissions` | `contents: read` 讀 repo、`pages: write` 寫入 Pages、`id-token: write` 向 Pages 證明身分 |
| `concurrency: group: "pages"` | 同時只跑一個部署 |
| `jobs: build / deploy` | Actions 頁面的兩個方塊 |
| `runs-on: ubuntu-latest` | 在 Linux 上跑（所以才有權限標記的問題） |
| `needs: build` | deploy 等 build 完成 |
| `environment: github-pages` | 部署目標環境，`url` 會顯示在 Actions 的 deploy 方塊上 |

---

## 和 Lab01（ckc102-notes）的流程比較

| | Lab01 ckc102-notes | Lab05 study-blog |
|---|---|---|
| 流程檔來源 | Claude 寫的 | Quartz 官方範例 + 自己改 3 處 |
| Quartz 在哪 | 每次建置時從 GitHub 下載 | 已經在 repo 裡 |
| 建置指令 | `npx quartz build` | `node quartz/bootstrap-cli.mjs build` |
| 額外功能 | check job（檢查斷鏈）、產生 llms.txt | 快取（cache）、外掛安裝 |
| Node 版本 | 22 | 24 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| 官方範例的 `npx quartz` 第二次會失敗 | Windows 存檔遺失 Linux 執行權限 | 改用 `node quartz/bootstrap-cli.mjs` |
| 官方範例觸發分支是 v5 | 範例給 Quartz 作者用 | 改成 main |
| 先 push 再開 Pages 會失敗 | deploy 沒有權限 | 先開 Pages 再 push |

## 相關
- [[labs/Lab04-推上GitHub與同步]]：講義 2-1，repo 和 push
- [[labs/Lab01-Obsidian部落格]]：另一種 Actions 部署方式
- [[concepts/GitHub-Actions]]、[[concepts/GitHub-Pages]]、[[concepts/CI-CD]]
