---
title: Git 常用指令速查
date: 2026-12-17
tags: [git, cheatsheet, devops]
type: concept
course: devops
created: 2026-12-17
updated: 2026-12-17
---

依用途分類的 Git 指令速查表，對照我在講義實作（Lab02～Lab10）裡實際用過的地方。整理時參考 iT 邦幫忙鐵人賽文章〈[\[Git\] 常用指令表](https://ithelp.ithome.com.tw/m/articles/10241407)〉（Eudora），說明和分類由我重寫，並補上實作心得與更正。

> [!note] 符號說明
> `<名稱>` 代表要換成自己的內容，例如 `<branch>` 換成 `add-yo`。
> 「用過」欄空白的，是講義沒用到、但實務常見的指令。

## 設定

| 指令 | 做什麼 | 用過 |
|---|---|---|
| `git config --list` | 列出目前所有設定 | [[labs/Lab01-Obsidian部落格\|Lab01]] |
| `git config --global user.name "<名字>"` | 設定**這台電腦所有 repo** 的作者名稱 | [[labs/Lab01-Obsidian部落格\|Lab01]] |
| `git config --global user.email "<信箱>"` | 設定所有 repo 的作者信箱（我用 GitHub 的 noreply 信箱） | [[labs/Lab01-Obsidian部落格\|Lab01]] |
| `git config --local user.name "<名字>"` | 只設定**目前這個 repo**，會蓋過 global | |

> [!warning] 原文把 local 和 global 寫反了
> `--global` 是**全域**（整台電腦），`--local` 是**單一專案**。設定的優先順序：local > global。

## 建立與複製

| 指令 | 做什麼 | 用過 |
|---|---|---|
| `git init` | 把目前資料夾變成 Git repo（產生隱藏的 `.git`） | [[labs/Lab02-study-blog建立\|Lab02]] |
| `git clone <網址>` | 把遠端 repo 整個複製下來，包含所有歷史 | [[labs/Lab02-study-blog建立\|Lab02]]、[[labs/Lab10-小組協作與合併衝突\|Lab10]] |

> [!warning] 不要在 repo 裡面再 clone
> 先 `cd C:\` 回到外層再 clone，否則會變成 repo 裡套 repo。

## 遠端連結

| 指令 | 做什麼 | 用過 |
|---|---|---|
| `git remote -v` | 看目前連到哪些遠端網址 | [[labs/Lab04-推上GitHub與同步\|Lab04]] |
| `git remote add origin <網址>` | 新增一個叫 origin 的遠端 | [[labs/Lab04-推上GitHub與同步\|Lab04]] |
| `git remote set-url origin <網址>` | 改 origin 的網址（例如 repo 改名） | |
| `git remote remove origin` | 移除這個遠端連結 | |

## 日常存檔與同步

| 指令 | 做什麼 | 用過 |
|---|---|---|
| `git status` / `git status --short` | 看哪些檔案改了、哪些還沒追蹤 | 每一節 |
| `git add <檔案>` / `git add content` | 放進暫存區（新檔案一定要先 add） | 每一節 |
| `git commit -m "<訊息>"` | 存成一筆紀錄 | 每一節 |
| `git commit -am "<訊息>"` | 已追蹤檔案的修改直接 add + commit（**新檔案不會被包進去**） | [[labs/Lab03-追蹤修改與撤回\|Lab03]] |
| `git push` | 推到遠端 | [[labs/Lab04-推上GitHub與同步\|Lab04]] 起 |
| `git push -u origin <branch>` | 第一次推某條 branch，順便綁定，之後只要 `git push` | [[labs/Lab04-推上GitHub與同步\|Lab04]]、[[labs/Lab08-branch與PR\|Lab08]] |
| `git fetch` | 下載遠端最新狀態，**不合併**、不動檔案 | [[labs/Lab04-推上GitHub與同步\|Lab04]]、[[labs/Lab10-小組協作與合併衝突\|Lab10]] |
| `git fetch --prune` | fetch 時順便清掉遠端已刪的 branch 影子 | [[labs/Lab08-branch與PR\|Lab08]] |
| `git pull` | fetch + 合併，把遠端更新拉進來 | [[labs/Lab04-推上GitHub與同步\|Lab04]]、[[labs/Lab08-branch與PR\|Lab08]] |
| `git pull --rebase` | 拉下來時把自己的 commit 接到最新的後面，不產生合併 commit | |
| `git restore --staged <檔案>` | 取消 add，檔案退回「已修改、未暫存」 | |

## 撤回與還原

| 指令 | 做什麼 | 危險度 | 用過 |
|---|---|---|---|
| `git revert <commit>` | 新增一筆「反向修改」來撤回，**歷史保留** | 安全 | [[labs/Lab03-追蹤修改與撤回\|Lab03]] |
| `git restore <檔案>` | 丟掉檔案還沒 commit 的修改，回到上次存檔的樣子（被刪掉的檔案也能救回） | 修改會消失 | |
| `git checkout <檔案>` | 舊寫法，效果同上；新版 Git 建議用 `restore` | 修改會消失 | |
| `git clean -fd` | **刪掉所有未追蹤的檔案和資料夾**（`??` 的那些） | 刪了救不回 | |
| `git rm <檔案>` | 刪檔並放進暫存區 | 安全（歷史還在） | [[labs/Lab07-部署流程加上test\|Lab07]]、[[labs/Lab09-推錯敏感檔案的補救\|Lab09]] |

> [!tip] clean 前先預演
> `git clean -nd` 只列出**會被刪掉的檔案**，不會真的刪。確認清單沒問題，再把 `-n` 換成 `-f`。

## branch 分支

| 指令 | 做什麼 | 用過 |
|---|---|---|
| `git branch` | 列出本機 branch，`*` 是目前位置 | [[labs/Lab08-branch與PR\|Lab08]] |
| `git branch -a` | 本機 **和遠端** 的 branch 一起列（遠端的會顯示 `remotes/origin/...`） | [[labs/Lab10-小組協作與合併衝突\|Lab10]] |
| `git switch -c <新branch>` | 建立新 branch 並切過去 | [[labs/Lab08-branch與PR\|Lab08]]、[[labs/Lab09-推錯敏感檔案的補救\|Lab09]]、[[labs/Lab10-小組協作與合併衝突\|Lab10]] |
| `git switch <branch>` | 切到已存在的 branch | [[labs/Lab08-branch與PR\|Lab08]] |
| `git checkout -b <新branch>` / `git checkout <branch>` | 上面兩個的舊寫法，網路教學很常見 | |
| `git branch <新branch>` | 只建立、不切換 | |
| `git branch <新branch> <commit>` | 從某一筆舊 commit 長出新 branch | |
| `git branch -m <舊名> <新名>` | branch 改名 | |
| `git branch -d <branch>` | 刪除**已合併**的 branch；沒合併會拒絕 | [[labs/Lab08-branch與PR\|Lab08]]、[[labs/Lab10-小組協作與合併衝突\|Lab10]] |
| `git branch -D <branch>` | **強制**刪除，不管有沒有合併 | [[labs/Lab09-推錯敏感檔案的補救\|Lab09]] |
| `git push origin --delete <branch>` | 刪除 GitHub 上的 branch | [[labs/Lab09-推錯敏感檔案的補救\|Lab09]] |

> [!note] 原文的 `git branch -a` 說明
> 原文寫「查詢所有遠端分支」，實際上會**連本機的一起列出來**。只看遠端用 `git branch -r`。

## 合併

| 指令 | 做什麼 | 用過 |
|---|---|---|
| `git merge <branch>` | 把那條 branch 合進目前所在的 branch | [[labs/Lab10-小組協作與合併衝突\|Lab10]]（`git merge origin/main`） |
| `git merge --abort` | 合併到一半後悔，回到合併前 | |
| `git rebase <branch>` | 把目前 branch 的 commit 搬到另一條 branch 最新的後面，歷史變成一直線 | |

> [!warning] rebase 不要用在已經推上去、別人也在用的 branch
> rebase 會**改寫 commit**（hash 會變），別人手上的舊版本就會跟你的對不起來。自己還沒推的 branch 才用。

## reset：把 branch 退回某一版

| 指令 | 退回後，之後的修改去哪 | 危險度 |
|---|---|---|
| `git reset <commit>`（預設 `--mixed`） | 留在**工作目錄**（檔案還在，要重新 add） | 中 |
| `git reset --soft <commit>` | 留在**暫存區**（直接 commit 就能重存） | 低 |
| `git reset --hard <commit>` | **全部丟掉** | 高 |

| 寫法 | 意思 |
|---|---|
| `HEAD~1`、`HEAD^` | 往前 1 筆（[[labs/Lab09-推錯敏感檔案的補救\|Lab09]] 用過 `git show HEAD~1`） |
| `HEAD~5` | 往前 5 筆 |
| `<commit>` | 也可以是 branch 名稱或 commit hash |

> [!tip] revert 和 reset 怎麼選？
> - **已經推上去的** → 用 `revert`：新增一筆撤回，歷史不變，別人不受影響
> - **還沒推、只在自己電腦** → 可以用 `reset`
>
> `reset --hard` 後悔了，用 `git reflog` 找回原本的 commit hash，再 `git reset --hard <hash>`。

## 查詢

| 指令 | 做什麼 | 用過 |
|---|---|---|
| `git --version` | Git 版本 | [[labs/Lab01-Obsidian部落格\|Lab01]] |
| `git log --oneline` | 每筆一行 | 每一節 |
| `git log --oneline --graph --all` | 畫出所有 branch 的線 | [[labs/Lab08-branch與PR\|Lab08]]、[[labs/Lab10-小組協作與合併衝突\|Lab10]] |
| `git log -p <檔案>` | 這個檔案每次改了什麼 | |
| `git diff` | 還沒 add 的修改 | [[labs/Lab03-追蹤修改與撤回\|Lab03]]、[[labs/Lab07-部署流程加上test\|Lab07]] |
| `git show <commit>` | 某一筆的內容和差異 | [[labs/Lab03-追蹤修改與撤回\|Lab03]]、[[labs/Lab09-推錯敏感檔案的補救\|Lab09]] |
| `git blame <檔案>` | 每一行最後是誰、什麼時候改的 | |
| `git reflog` | HEAD 移動過的所有位置，**找回被 reset 掉的 commit** | |
| `git help <指令>` | 看指令說明 | |
| `where.exe git`（PowerShell） | Git 裝在哪（原文的 `which git` 是 Mac/Linux 用的） | |

## 跟原文環境不同的地方

| 原文 | 我的環境 |
|---|---|
| 有一欄 zsh 縮寫（`gst`、`ga`、`gcmsg`） | 那是 Mac/Linux 的 oh-my-zsh 外掛提供的，Windows PowerShell **沒有**，要打完整指令 |
| `git push -u origin master` | 新 repo 預設 branch 是 **main** |
| `rm -rf .git`（移除 Git） | PowerShell 寫法是 `Remove-Item -Recurse -Force .git`，會刪掉**所有版本紀錄**，非常危險 |
| `which git` | PowerShell 用 `where.exe git` |

## 相關
- [[concepts/Git]]：Git 的基本觀念和三個區域
- [[concepts/GitHub]]
- [[labs/Lab10-小組協作與合併衝突]]：fetch、merge、解衝突的完整流程
