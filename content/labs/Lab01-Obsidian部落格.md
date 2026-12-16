---
title: Lab01 Obsidian 部落格：Git 與 GitHub Actions 自動部署實作
tags: [devops, git, github, cicd, lab]
type: lab
course: devops
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-14
---

這個 lab 把 [[concepts/Obsidian|Obsidian]] 筆記庫推到 [[concepts/GitHub|GitHub]]，再由 [[concepts/GitHub-Actions|GitHub Actions]] 自動轉成 HTML、發佈到 [[concepts/GitHub-Pages|GitHub Pages]]。從安裝 Git 一路做到網站上線，是我第一條完整的 [[concepts/CI-CD|CI-CD]] pipeline。

> [!info] 成果
> - Repo：https://github.com/richrickya186-source/ckc102-notes
> - 網站：https://richrickya186-source.github.io/ckc102-notes/
> - 給 LLM 的索引：https://richrickya186-source.github.io/ckc102-notes/llms.txt
> - 第一次部署：commit `1f51426`，Actions 執行 #1，**43 秒成功**

> [!note] 關於截圖
> 瀏覽器畫面是 GitHub 上的實際截圖。PowerShell 畫面中，`git status`（已暫存）那張是我自己截的，其他幾張是依照我當時貼出的實際輸出重現的終端機圖。

## 架構

```
我在 Obsidian 寫筆記
   │ git add / commit（本機存版本）
   │ git push（上傳）
   ▼
GitHub repo（ckc102-notes）
   │ push 觸發 .github/workflows/deploy.yml
   ▼
GitHub Actions：build job（Quartz 轉 HTML + 產生 llms.txt）
   │ needs: build
   ▼
GitHub Actions：deploy job → GitHub Pages 網站上線
```

| 角色 | 工具 | 在哪裡 |
|---|---|---|
| 寫筆記 | Obsidian | 本機 `Desktop\ckc102\雲端課程` |
| 版本控制 | Git | 本機（指令列） |
| 遠端儲存 | GitHub | 雲端 |
| 自動建置部署 | GitHub Actions + Quartz | 雲端虛擬機 |
| 網站主機 | GitHub Pages | 雲端 |

---

## 步驟 1：在 GitHub 建立 repo

在 GitHub 右上角 **+ → New repository**：

| 欄位 | 填寫 | 原因 |
|---|---|---|
| Repository name | `ckc102-notes` | 會變成網址的一部分 |
| Description | 一句說明（可不填） | 讓別人知道這是什麼 |
| Visibility | **Public** | 免費帳號的 GitHub Pages 只支援公開 repo |
| Add README / .gitignore / license | **全部不勾** | 本機已經有這些檔案，勾了會和本機衝突 |

![建立 repo 的表單](../attachments/lab01/01-new-repo.jpg)

> [!tip] 觀念
> repo（repository，儲存庫）就是「有版本紀錄的資料夾」。GitHub 上的是**遠端 repo**，等一下本機會再建一個**本機 repo**，兩邊透過 push / pull 同步。

---

## 步驟 2：檢查電腦有沒有 Git

```powershell
git --version
```

- 出現版本號 → 已安裝
- 出現紅字「無法辨識 'git' 詞彙」→ 沒安裝（我的情況）

---

## 步驟 3：用 winget 安裝 Git

```powershell
winget install --id Git.Git -e --source winget
```

| 片段 | 意思 |
|---|---|
| `winget` | Windows 內建的套件管理工具（像 Linux 的 `apt`） |
| `--id Git.Git` | 官方 Git for Windows 的套件 ID |
| `-e` | exact，ID 要完全相符，避免裝錯 |
| `--source winget` | 從微軟官方套件庫下載 |

過程中：第一次用 winget 要輸入 `Y` 同意條款；跳出「使用者帳戶控制」按「是」。

> [!tip] 附帶安裝的 Git Credential Manager
> 之後第一次 push 時，它會跳出瀏覽器讓我登入 GitHub，不用自己產生 Token。

---

## 步驟 4：重開 PowerShell，確認安裝成功

**一定要關掉 PowerShell 再重開**：安裝程式更新了系統的 **PATH**（告訴系統去哪些資料夾找指令的清單），舊視窗還在用舊的 PATH。

```powershell
git --version
```

![git --version](../attachments/lab01/t01-git-version.png)

---

## 步驟 5：設定 Git 身分

每個 commit 都會記錄「作者名字 + email」，沒設定 Git 會拒絕 commit。

> [!warning] 隱私
> repo 是 Public，commit 裡的 email 所有人都看得到，所以用 GitHub 的 **noreply email**，不要用私人信箱。
> 位置：GitHub → 頭像 → **Settings → Emails**，最下面 **Keep my email addresses private** 那段文字裡，格式是 `數字ID+帳號@users.noreply.github.com`。
> （這頁有我的私人信箱，所以沒有截圖。）

```powershell
git config --global user.name "richrickya186-source"
git config --global user.email "323104590+richrickya186-source@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global --list
```

| 設定 | 作用 |
|---|---|
| `user.name` / `user.email` | commit 的作者資訊，GitHub 用 email 對應帳號 |
| `init.defaultBranch main` | 新 repo 的主分支叫 `main`，和 GitHub 一致 |
| `--global` | 這台電腦、這個 Windows 使用者的所有 repo 都套用 |

![git config 結果](../attachments/lab01/t02-git-config.png)

---

## 步驟 6：進入筆記資料夾，把 workflow 放到正確位置

```powershell
cd "$HOME\Desktop\ckc102\雲端課程"
New-Item -ItemType Directory -Force .github\workflows | Out-Null
Move-Item scripts\deploy.yml .github\workflows\deploy.yml
Get-ChildItem .github\workflows
```

- `cd`：切換資料夾；路徑有中文要加雙引號；`$HOME` = `C:\Users\TMP-214`
- GitHub **只認 `.github/workflows/`** 裡的 `.yml` 檔，放別的地方不會自動執行
- 以 `.` 開頭的資料夾是「設定用」的隱藏資料夾，Obsidian 不會顯示，這是正常的

---

## 步驟 7：`git init`，開始用 Git 管理這個資料夾

```powershell
git init
git status
```

`git init` 會建立隱藏的 **`.git`** 資料夾，那是 Git 的資料庫，所有版本紀錄都在裡面。**絕對不要手動刪改。**

![git status：Untracked](../attachments/lab01/t03-git-status-untracked.png)

| 輸出 | 意思 |
|---|---|
| `On branch main` | 在 main 分支（步驟 5 的設定生效） |
| `No commits yet` | 還沒有任何版本 |
| `Untracked files`（紅字） | Git 看到了這些檔案，但還沒開始追蹤 |
| `"\346\255\241..."` | 中文檔名 `歡迎.md` 被 Git 編碼顯示 |

修正中文檔名顯示：
```powershell
git config --global core.quotepath false
```

---

## 步驟 8：`git add`，把檔案放進暫存區

```powershell
git add .
git status
```

```
工作目錄 ──git add──▶ 暫存區 ──git commit──▶ 版本紀錄
（改了的檔案）       （準備要存的）         （正式存檔）
```

先 add 再 commit，是為了可以**挑選**這次要記錄哪些修改（像寄包裹：add = 裝箱，commit = 封箱寄出）。

![git status：Changes to be committed](../attachments/lab01/t04-git-status-staged.png)

檢查重點：
- ✅ 有 `.github/workflows/deploy.yml`
- ✅ **沒有** `.obsidian/workspace.json`，代表 `.gitignore` 生效（它記錄視窗位置，每次開 Obsidian 都會變，不該進版控）
- ✅ 中文檔名正常顯示
- `.obsidian/` 其他 4 個設定檔有加入：換電腦 clone 下來 Obsidian 設定會一樣，而且沒有機密

`warning: LF will be replaced by CRLF`：Windows 和 Linux 換行符號不同的提醒，可以忽略。

---

## 步驟 9：`git commit`，建立第一個版本

```powershell
git commit -m "init: LLM wiki 骨架"
git log --oneline
```

![git log](../attachments/lab01/t05-git-log.png)

| 輸出 | 意思 |
|---|---|
| `1f51426` | 這個版本的 ID（hash），可以用它回到這個版本 |
| `HEAD -> main` | 我現在在 main 分支的最新版本 |

commit 訊息慣例：`類型: 說明`，例如 `init:`、`ingest:`、`lab:`、`fix:`。

> [!note] 到這裡都還只在本機，GitHub 上的 repo 還是空的。

---

## 步驟 10：把 GitHub Pages 的來源設成 GitHub Actions

Repo → **Settings → Pages → Build and deployment → Source** 選 **GitHub Actions**。

![Pages 來源選單](../attachments/lab01/05-pages-source-menu.jpg)

| 選項 | 運作方式 |
|---|---|
| Deploy from a branch | 直接拿分支裡做好的 HTML 當網站 |
| **GitHub Actions** | 由 workflow 先建置（Markdown → HTML）再部署 ← 我們要的 |

**為什麼要在 push 之前設定**：push 之後 workflow 會立刻執行，最後一步 `deploy-pages` 需要 repo 允許 Actions 部署 Pages。workflow 裡寫了 `permissions: pages: write`，repo 這邊也要開放，兩邊都同意才能部署。

部署完成後，這頁會顯示網站網址：

![Pages 已上線](../attachments/lab01/06-pages-live.jpg)

---

## 步驟 11：連接遠端並 push

```powershell
git remote add origin https://github.com/richrickya186-source/ckc102-notes.git
git remote -v
git push -u origin main
```

| 指令 | 意思 |
|---|---|
| `git remote add origin <網址>` | 新增一個叫 `origin` 的遠端（像通訊錄暱稱） |
| `git remote -v` | 列出遠端，會有 fetch（下載）和 push（上傳）兩行 |
| `git push -u origin main` | 把本機 main 推到 origin 的 main；`-u` 記住對應，之後只打 `git push` |

第一次 push 會跳出 Git Credential Manager → **Sign in with your browser** → **Authorize**。

**怎麼確認 push 成功**
1. 輸出有 `* [new branch] main -> main`
2. `git status` 顯示 `Your branch is up to date with 'origin/main'.`
3. `git log --oneline` 出現 **`origin/main`**
4. GitHub repo 頁面看得到檔案：

![repo 已收到檔案](../attachments/lab01/07-repo-pushed.jpg)

---

## 步驟 12：觀察 GitHub Actions 自動建置

Repo → **Actions** 分頁：

![Actions 執行列表](../attachments/lab01/08-actions-list.jpg)

點進去看執行摘要：

![執行摘要](../attachments/lab01/09-run-summary.jpg)

| 欄位 | 結果 | 意思 |
|---|---|---|
| Triggered via push | `1f51426` | 由這次 push 觸發 |
| Status | Success | 全部 job 成功 |
| Total duration | 43s | 從開機器到網站上線 |
| Artifacts | 1（github-pages，444 KB） | build 產出的網站包，交給 deploy |

**兩個 job**：
- **build**（24s）：開 Ubuntu 虛擬機 → 取出筆記 → 取出 Quartz → 安裝 → 設定網站 → 只放 `wiki/` → 建置 HTML → 產生 llms.txt → 打包
- **deploy**（11s）：把 artifact 發佈到 Pages
- 中間連線代表 `needs: build`：**build 失敗就不會部署**，壞掉的網站不會上線

點 **build** 可以看每個 step（名稱就是 `deploy.yml` 裡寫的中文）：

![build 步驟（上）](../attachments/lab01/10-build-steps-1.jpg)
![build 步驟（下）](../attachments/lab01/11-build-steps-2.jpg)

> [!warning] 黃色 warning：Node.js 20 is deprecated
> 官方 action（`checkout@v4` 等）是用 Node.js 20 寫的，GitHub 正在淘汰這個版本，目前先自動改用 Node 24 執行。**現在沒有影響**，將來這些 action 出新版時，把 `@v4` 升級就好。warning ≠ error。

> [!tip] 失敗時怎麼查
> Actions → 點紅色叉叉的執行 → 點失敗的 job → 展開紅色的 step 看 log。

---

## 步驟 13：驗收網站

網站首頁（`wiki/index.md` 轉成的）：

![網站首頁](../attachments/lab01/12-site-home.jpg)

給 LLM 讀的索引 `/llms.txt`：

![llms.txt](../attachments/lab01/13-llms-txt.jpg)

---

## 指令速查

| 指令 | 用途 |
|---|---|
| `git --version` | 查 Git 版本／是否安裝 |
| `git config --global user.name "..."` | 設定作者名字 |
| `git config --global user.email "..."` | 設定作者 email |
| `git config --global --list` | 列出全域設定 |
| `git init` | 把資料夾變成 Git repo |
| `git status` | 看目前狀態（最常用） |
| `git add .` | 全部加入暫存區 |
| `git commit -m "訊息"` | 建立版本 |
| `git log --oneline` | 看版本歷史 |
| `git remote add origin <網址>` | 設定遠端 |
| `git push -u origin main` | 第一次推送 |
| `git push` | 之後的推送 |
| `git pull` | 拉回遠端更新（換電腦時先做） |

## 日常更新流程

```powershell
cd "$HOME\Desktop\ckc102\雲端課程"
git status                       # 看改了什麼
git add .
git commit -m "lab: 新增 XXX 筆記"
git push                         # 約 1 分鐘後網站自動更新
```

## 觀念整理

- **Git ≠ GitHub**：Git 是本機的版本控制工具；GitHub 是放 Git repo 的雲端平台。
- **三個區域**：工作目錄 → 暫存區 → 版本紀錄，然後 push 到遠端。
- **CI/CD**：我只負責 push，建置和部署由 pipeline 自動完成，這就是 [[concepts/DevOps|DevOps]] 的核心：把手動流程自動化。
- **只有 `wiki/` 會上網站**，但整個 repo（含 `raw/`）是公開的，機密資料都不能放進來。

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| `git` 無法辨識 | 沒安裝 Git | `winget install --id Git.Git -e --source winget` |
| 裝好後還是無法辨識 | 舊視窗的 PATH 沒更新 | 關掉 PowerShell 重開 |
| 找不到 noreply email | 在 Emails 頁最下方隱私設定的說明文字裡 | Settings → Emails → Keep my email addresses private |
| 中文檔名變成 `\346\255...` | Git 預設會把非 ASCII 字元編碼顯示 | `git config --global core.quotepath false` |
| 不確定 push 成功沒 | — | `git status` 看到 `up to date with 'origin/main'` |

> [!warning] 共用電腦（TMP-214）
> `--global` 設定和 GitHub 登入授權都存在這個 Windows 帳號底下。課程結束前要清除：刪掉 Git 設定，以及 Windows「認證管理員」裡的 `git:https://github.com` 認證。

## 相關
- [[concepts/Git]]、[[concepts/GitHub]]、[[concepts/GitHub-Actions]]、[[concepts/GitHub-Pages]]
- [[concepts/CI-CD]]、[[concepts/DevOps]]、[[concepts/靜態網站產生器]]、[[concepts/LLM-Wiki]]
