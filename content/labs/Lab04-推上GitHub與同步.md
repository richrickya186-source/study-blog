---
title: Lab04 把部落格推上 GitHub，再把遠端修改拉回來（講義 2-1）
date: 2026-12-16
tags: [devops, git, github, lab]
type: lab
course: devops
created: 2026-12-16
updated: 2026-12-16
---

照老師講義 2-1（動作 29～35），把本機的 study-blog 推上 GitHub，再練習「在 GitHub 網頁上改了東西，怎麼同步回電腦」。重點是 **remote、push、fetch、pull**，以及「fetch 之前 status 會說謊」。

> [!info] 成果
> - Repo：https://github.com/richrickya186-source/study-blog
> - 推上去 7 筆紀錄（約 15 MB），在網頁上改了 1 筆，pull 回來後本機和 GitHub 都是 **8 筆**
> - raw/、wiki/ 確認**沒有**被推上去
> - 網站還沒上線：自動部署是下一節 3-1

> [!note] 截圖
> PowerShell 畫面是我自己截的；GitHub 頁面是 Claude 截的實際畫面。

## 這一節的流程

```
29 GitHub 開空的 repo
30 git remote add origin         ← 告訴電腦遠端在哪
31 git push -u origin main       ← 本機 → GitHub
32 在 GitHub 確認（raw/wiki 沒上去）
33 在 GitHub 網頁直接改文章        ← 雲端多一筆，本機不知道
34 git fetch → git status         ← 問遠端有沒有新東西
35 git pull                       ← GitHub → 本機
```

```
        git push
本機 ───────────────▶ GitHub
     ◀───────────────
     git fetch / pull
```

## 和講義不同的地方

| 講義 | 實際 | 原因 |
|---|---|---|
| 推上去五筆紀錄 | **七筆** | 多了 Lab02、Lab03 筆記的 commit |
| 動作 33 把錯字 `Associte` 改成 `Associate` | 幫 SAA 補上全名 `AWS Certified Solutions Architect – Associate` | 我的文章裡沒有那個錯字，改成類似的修改 |
| pull 預期 1 加 1 刪 | **2 加 2 刪** | GitHub 編輯器存檔時幫最後一行補了換行（見動作 35） |

---

## 動作 29：在 GitHub 開空的 repo

https://github.com/new：

| 欄位 | 值 | 原因 |
|---|---|---|
| Repository name | `study-blog` | 要和 `baseUrl: richrickya186-source.github.io/study-blog` 一致 |
| Visibility | Public | 免費帳號的 GitHub Pages 只支援公開 repo |
| README / .gitignore / License | **都不要** | 要空的 repo，否則 GitHub 先多一筆紀錄，第一次 push 會被拒絕 |

> [!warning] 為什麼不用之前的 ckc102-notes repo
> - 兩邊的歷史沒有共同起點，直接 push 會被 `rejected`
> - 硬推（`--force`）會**蓋掉** ckc102-notes 的紀錄，線上網站也會壞
> - `baseUrl` 已經設成 study-blog
>
> 一個帳號可以有很多 repo。ckc102-notes 留著（Lab01 的成果、網站還在），之後可以封存（Archive）。

---

## 動作 30：登記遠端

```powershell
git remote -v
git remote add origin https://github.com/richrickya186-source/study-blog.git
git remote -v
```

![remote 設定](../attachments/lab04/01-remote-add.png)

| 遠端 | 指向 | 用途 |
|---|---|---|
| `origin` | 我的 study-blog | push 用，之後都推到這裡 |
| `upstream` | Quartz 作者的 repo（`npx quartz create` 自動加的） | 只用來拉 Quartz 更新，我沒有權限推上去 |

已經有 origin 的話，改用 `git remote set-url origin <網址>`。

---

## 動作 31：git push

```powershell
git push -u origin main
git log --oneline -3
```

![push 成功](../attachments/lab04/02-push.png)

| 輸出 | 意思 |
|---|---|
| `Enumerating objects: 530` | 要上傳的物件數（commit、檔案內容、資料夾結構） |
| `Delta compression using up to 12 threads` | 壓縮、只傳差異 |
| `Writing objects: 100% ... 14.89 MiB` | 實際上傳約 15 MB |
| `* [new branch] main -> main` | GitHub 上建立了 main ✅ |
| `branch 'main' set up to track 'origin/main'` | `-u` 生效，之後只要 `git push` |
| `(HEAD -> main, origin/main)` | 本機和 GitHub 同步 |

`node_modules`（幾百 MB）被 `.gitignore` 擋住，所以只傳了 15 MB。Lab01 已經授權過 Git Credential Manager，這次沒有跳出登入視窗。

---

## 動作 32：在 GitHub 上確認

![GitHub repo 首頁](../attachments/lab04/03-github-repo.jpg)

| 檢查 | 結果 |
|---|---|
| `content`、`quartz`、`docs` 等 | ✅ 有 |
| `raw/`、`wiki/` | ✅ **沒有**，不公開的內容沒外洩 |
| `node_modules/`、`public/` | ✅ 沒有 |
| Commits 數量 | 7，和本機一致 |

![Commits 列表](../attachments/lab04/04-github-commits.jpg)

> [!tip] 雙重驗證
> 1-1 在本機用測試檔驗證過 `.gitignore`；推上公開 repo 後，再到 GitHub 親眼確認一次。

> [!note] GitHub 上也沒有 .gitignore
> Quartz 的 `.gitignore` 第一行忽略了自己，所以從來沒被 commit。別人 clone 時拿不到這份規則，但在我電腦上照常生效。

repo 首頁顯示的 README 是 Quartz 作者原本的說明，之後可以換成自己的。

---

## 動作 33：在 GitHub 網頁直接修改

`content/SAA和ACE差在哪.md` → 鉛筆 ✏️ → 修改 → Commit changes（Commit directly to the main branch），訊息 `修正：補上 SAA 全名`。

![網頁修改的 diff](../attachments/lab04/05-web-edit-diff.jpg)

注意 GitHub 顯示**兩處**修改：第 8 行補全名，第 14 行（原文網址）也被標成改過，內容看起來卻一樣，原因在動作 35。

這時雲端多了一筆，本機還不知道：
```
GitHub：  … ─ 7736a13 ─ 1a67fcd   ← 8 筆
本機：    … ─ 7736a13              ← 7 筆
```

> [!warning] 同一行不要兩邊同時改
> 本機也改了同一行的話，pull 時會**衝突**（講義 6-2 會教怎麼解）。

---

## 動作 34：git fetch

```powershell
git status
git fetch
git status
git log --oneline -3 origin/main
git diff main origin/main
```

![fetch 前後的 status](../attachments/lab04/06-fetch.png)

| 時間點 | `git status` 說 | 真相 |
|---|---|---|
| fetch **之前** | `up to date with 'origin/main'` | ❌ 其實落後了 |
| fetch **之後** | `behind 'origin/main' by 1 commit, and can be fast-forwarded` | ✅ 正確 |

**為什麼 fetch 之前會說謊？** `origin/main` 是電腦**上次和 GitHub 溝通時**記下的狀態，`git status` 只拿這份舊資料比，不會自己上網問。就像手機沒開網路，通訊軟體說「沒有新訊息」。

| 輸出 | 意思 |
|---|---|
| `7736a13..1a67fcd main -> origin/main` | 遠端 main 從 7736a13 前進到 1a67fcd |
| `1a67fcd (origin/main, origin/HEAD)` | 網頁上做的那一筆 |
| `7736a13 (HEAD -> main)` | 本機還停在這裡 |

`git fetch` 只下載紀錄、**不動檔案**；`git log origin/main`、`git diff main origin/main` 可以在拉下來之前先看遠端改了什麼。

| status 訊息 | 意思 | 要做 |
|---|---|---|
| `ahead of 'origin/main' by N` | 本機領先 | `git push` |
| `behind 'origin/main' by N` | 本機落後 | `git pull` |
| `up to date` | 一樣（前提是**先 fetch**） | — |

---

## 動作 35：git pull

```powershell
git pull
git log --oneline -1
```

![pull 結果](../attachments/lab04/07-pull.png)

`git pull` = `git fetch` + `git merge`。

| 輸出 | 意思 |
|---|---|
| `Updating 7736a13..1a67fcd` | 本機 main 更新到 1a67fcd |
| `Fast-forward` | **快轉**：本機沒有新 commit，只要把指標往前移，不用真的合併 |
| `2 insertions(+), 2 deletions(-)` | 見下方說明 |
| `1a67fcd (HEAD -> main, origin/main, origin/HEAD)` | 同步完成 |

**為什麼是 2 加 2 刪，不是 1 加 1 刪？**
1-2 學過，我的文章最後一行沒有換行（`\ No newline at end of file`）。**GitHub 網頁編輯器存檔時會自動補上檔尾換行**，所以最後一行也算被改了：

| 改動 | 加 | 刪 |
|---|---|---|
| 第 8 行補 SAA 全名 | 1 | 1 |
| 第 14 行補上換行 | 1 | 1 |

Obsidian 存檔不補換行、GitHub 會補，不同編輯器習慣不同。看到「只改一行卻顯示兩行」，先懷疑換行符號。

---

## 指令速查

| 指令 | 用途 |
|---|---|
| `git remote -v` | 列出遠端 |
| `git remote add origin <網址>` | 新增遠端 |
| `git remote set-url origin <網址>` | 改遠端網址 |
| `git push -u origin main` | 第一次推送並記住對應 |
| `git push` | 之後的推送 |
| `git fetch` | 下載遠端紀錄，不動檔案 |
| `git log origin/main` | 看遠端的紀錄 |
| `git diff main origin/main` | 比對本機和遠端 |
| `git pull` | fetch + merge，把遠端修改拉回來 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| 要用新 repo 還是舊的 ckc102-notes | 兩邊歷史不同、baseUrl 不同 | 建新的 study-blog，舊的保留 |
| `git remote -v` 多一個 upstream | `npx quartz create` 自動加的 | 留著，只推 origin |
| 網頁改了東西，status 還說 up to date | 沒先 fetch，用的是舊資料 | 先 `git fetch` 再看 status |
| pull 顯示 2 加 2 刪 | GitHub 編輯器補了檔尾換行 | 內容只改一處，不用處理 |

## 相關
- [[labs/Lab03-追蹤修改與撤回]]：講義 1-2，`\ No newline at end of file` 的由來
- [[labs/Lab02-study-blog建立]]：講義 1-1，`.gitignore` 驗證
- [[labs/Lab01-Obsidian部落格]]：第一次 remote 和 push
- [[concepts/Git]]、[[concepts/GitHub]]
