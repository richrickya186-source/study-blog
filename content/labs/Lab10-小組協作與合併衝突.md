---
title: Lab10 小組共用儲存庫：各自開 branch、提交 PR、解決合併衝突（講義 6-1、6-2）
date: 2026-12-16
tags: [devops, git, github, branch, pull-request, merge-conflict, team, lab]
type: lab
course: devops
created: 2026-12-16
updated: 2026-12-16
---

照老師講義第 6 章（動作 78～104），和組員在**同一個共用儲存庫**合作：每人開自己的 branch、在〈名錄.md〉加上自己那一行、發 PR 互相審查。組員先合併後，我的 PR 出現**合併衝突**，在自己電腦上把最新的 main 合進來、用記事本解掉衝突，最後兩個人的那一行都留在名錄裡。

> [!info] 成果
> - 共用儲存庫：`milktea0075/team-blog-directory`（組長 zavier）
> - 我的 branch `add-yo` → **PR #2**，zavier 的 `add-zavier` → **PR #1**，互相審查
> - zavier 先合併，我的 PR 出現衝突 → 本機 `git merge origin/main` 解衝突 `c58108f` → PR #2 合併 `8546103`
> - 名錄最後兩行都在，沒有人被蓋掉

> [!note] 截圖
> 終端機和大部分 GitHub 截圖是我自己截的；Ready to merge、Merged 兩張是 Claude 截的 GitHub 畫面。

## 組員與角色

| 角色 | GitHub 帳號 | branch | PR |
|---|---|---|---|
| 組長 + 組員（講義的「組員A」） | milktea0075（zavier） | add-zavier | #1 |
| 我（講義的「小雲」） | richrickya186-source（yo） | add-yo | #2 |
| 另一位組員 | — | add-scott | 進行中 |

講義的 PR 編號和我們組**相反**：講義寫「組員A 的 PR #2、自己的 PR #1」，我們組是 zavier #1、我 #2。

## 整章流程

```
6-1  78～80 組長：開 repo、建名錄.md、加協作者
     81 接受邀請 → 82 clone → 83 看紀錄和 branch
     84 switch -c add-yo → 85 加一行 → 86 commit → 87 push -u
     88 發 PR #2、指定審查者 → 89 自己先看 Files changed
6-2  90 審查 zavier 的 PR #1 並核准
     91～93 收到意見 → 修改 → 推到同一條 branch（PR 自動更新）
     94 zavier 先合併 → 我的 PR 出現衝突
     95 fetch → 96 merge origin/main（CONFLICT）→ 97 記事本解衝突
     98 add → commit -m → 99 push（衝突消失）
     100～101 zavier 審核、合併 → 102 pull → 103 刪 branch → 104 看成果
```

---

## 第一部分：6-1 在小組共用儲存庫各自開 branch、提交 PR（動作 78～89）

### 動作 78～80：組長準備共用儲存庫（組員不用做）

| 動作 | 組長做什麼 |
|---|---|
| 78 | New repository：`team-blog-directory`、Public、勾 README |
| 79 | Add file → Create new file：`名錄.md`，寫兩行表頭 |
| 80 | Settings → Collaborators → Add people，輸入組員的 GitHub 帳號 |

組長建的名錄：

```
# 小組部落格名錄
暱稱｜部落格網址｜學習主題
```

### 動作 81：接受邀請

組長送出邀請後，從**信箱**（GitHub 寄的邀請信）或右上角鈴鐺打開 → **Accept invitation**。邀請 7 天內有效。

![接受邀請後：You now have push access](../attachments/lab10/01-repo-push-access.jpg)

| 畫面 | 意思 |
|---|---|
| `You now have push access to the milktea0075/team-blog-directory repository.` | 拿到推送權限 |
| 看得到 **Settings** 分頁 | 協作者才看得到 |
| `2 Branches`、`Pull requests 1` | 已經有組員開了 branch、發了 PR |

> [!tip] Public 不等於誰都能推
> Public repo 大家都看得到、都能 clone，但**只有協作者能推送**。邀請要**接受**權限才生效。

### 動作 82：把共用儲存庫 clone 到自己電腦

```powershell
cd C:\
git clone https://github.com/milktea0075/team-blog-directory.git
cd team-blog-directory
```

![clone 到 C:\team-blog-directory](../attachments/lab10/02-clone.png)

> [!warning] 先離開 study-blog 再 clone
> 在 `C:\study-blog` 裡 clone，會變成 repo 裡套 repo。現在電腦有兩個 repo：
> - `C:\study-blog`：origin 指向**我的** GitHub
> - `C:\team-blog-directory`：origin 指向**組長的** GitHub
>
> 打 git 指令前先看提示字元在哪個資料夾。

### 動作 83：看看有幾筆紀錄、幾條 branch

```powershell
git log --oneline
git branch -a
```

![紀錄和所有 branch](../attachments/lab10/03-log-branch-a.png)

| 輸出 | 意思 |
|---|---|
| `79792af Initial commit` | 建 repo 勾 README 自動產生 |
| `6daef1d 新增名錄.md` | 組長建的名錄 |
| `* main` | 本機只有 main（clone 只自動建 main） |
| `remotes/origin/add-zavier` | GitHub 上 zavier 的 branch，本機只記得位置 |

`-a` = all，連 GitHub 上的 branch 一起列。

### 動作 84：開自己的 branch

組內約定：**誰都不直接改 main**。

```powershell
git switch -c add-yo
git branch
```

![開 add-yo](../attachments/lab10/04-switch-add-yo.png)

branch 名稱用英文：`add-暱稱`。

### 動作 85：加上自己那一行

```powershell
notepad 名錄.md
```

在最後加：

```
yo｜https://richrickya186-source.github.io/study-blog/｜雲端證照
```

- 分隔線是**全形** `｜`，跟表頭一致，從表頭複製最保險
- **只加一行**，不動前面的表頭

```powershell
git diff
```

![只多了自己那一行](../attachments/lab10/05-diff-add-line.png)

`@@ -1,2 +1,3 @@`：舊版 2 行、新版 3 行；前兩行開頭是空格，沒動。

### 動作 86：在自己的 branch 上存一筆

```powershell
git add 名錄.md
git commit -m "加入名錄：yo"
git log --oneline --graph --all
```

![Y 字形：兩人從同一點分出去](../attachments/lab10/06-graph-y.png)

```
* 3ddbf56 (HEAD -> add-yo) 加入名錄：yo
| * 21351f7 (origin/add-zavier) 加入名錄：ZAVIER
|/
* 6daef1d (origin/main, main) 新增名錄.md
```

兩人都從 `6daef1d` 分出去、都在**表頭下面加一行**，main 還沒動。這就是等一下衝突的伏筆。

### 動作 87：推送自己的 branch

```powershell
git push -u origin add-yo
```

![推到組長的 repo](../attachments/lab10/07-push-u.png)

網址是 `milktea0075/team-blog-directory/pull/new/add-yo`：origin 是組長的 repo，我以協作者身分推上去。

### 動作 88：發 PR，指定組員審查

```
Compare & pull request → base: main ← compare: add-yo → 標題、說明 → Create pull request
→ 右側 Reviewers 齒輪 → 選組員
```

![PR #2 建好，但忘了指定審查者](../attachments/lab10/08-pr2-no-reviewer.jpg)

第一次建好時 Reviewers 是 `No reviewers`。**PR 建好之後還是可以補**：點 Reviewers 齒輪選人即可。

![補上審查者 milktea0075](../attachments/lab10/09-pr2-reviewer.jpg)

| 畫面 | 意思 |
|---|---|
| Reviewers：milktea0075 + 🟡 | 等待審查 |
| `Approvals 1 pending` | 1 個核准還沒回來 |
| **Ready to merge**、Merge 按鈕可以按 | 組長沒設分支保護規則 |

> [!warning] 綠色 Merge 按鈕不代表可以按
> 組內約定是**等審查者核准、由組長合併**。真正的團隊會到 Settings → Branches 設**分支保護規則**，規定至少 1 人核准，按鈕在核准前是灰的。

> [!note] Reviewer 的作用
> 被指定的人會收到通知；PR 頁顯示誰還沒審、誰核准了。**不能指定自己**，GitHub 不允許自己核准自己的 PR。

### 動作 89：送審前自己先看一次

PR 頁 → **Files changed**：確認只動了 `名錄.md`、只有一行綠色 `+`、表頭沒被改。

<!-- PDF-SPLIT -->

## 第二部分：6-2 審查組員的 PR，並解決合併衝突（動作 90～104）

### 動作 90：審查組員的 PR 並核准

zavier 的 PR #1 → **Files changed** 逐行看 → **Submit review**（舊介面叫 Review changes）→ **Approve** → 送出。

![核准 zavier 的 PR #1](../attachments/lab10/10-approve-zavier.jpg)

| 審查選項 | 意思 |
|---|---|
| Comment | 只留言，不表態 |
| **Approve** | 核准，可以合併 |
| Request changes | 要求修改，改好才能合併 |

**逐行留意見**：Files changed 裡滑鼠移到某一行，左邊出現藍色 `+`，點下去就能針對那一行留言。

這時才發現 PR #1 標題下寫的是 `milktea0075 opened`：**zavier 就是組長**，組長自己也當組員。

> [!warning] 不要幫別人按 Merge
> 協作者看得到別人 PR 的 Merge 按鈕，但合併是 PR 作者或組長的事，而且這章順序很重要：zavier 先合併。

### 動作 91～93：收到意見、修改、推到同一條 branch

![zavier 直接核准](../attachments/lab10/11-zavier-approved.jpg)

zavier 覺得沒問題直接核准，沒有照講義留「主題太籠統」的意見。但講義要練的重點還是值得做：**PR 發出去後要改，只要推到同一條 branch，PR 就會自動更新**。

```powershell
notepad 名錄.md    # 主題改成「雲端證照 AWS SAA」
git commit -am "主題寫具體"
git push
```

![改一行 = 1 insertion、1 deletion](../attachments/lab10/12-push-same-branch.png)

| 輸出 | 意思 |
|---|---|
| `1 insertion(+), 1 deletion(-)` | Git 以**行**為單位，一行改幾個字也算整行換掉 |
| `3ddbf56..b21b2d5 add-yo -> add-yo` | GitHub 上的 add-yo 前進 |

PR 不是某一筆 commit 的快照，而是「**add-yo 這條線 vs main**」，所以 branch 前進，PR 的 Commits 從 1 變 2。

### 動作 94：組員先合併，我的 PR 出現衝突

zavier 合併 PR #1 後，main 的第 3 行變成 ZAVIER；我的 branch 第 3 行是 yo。**兩人改到同一個地方**，Git 不知道聽誰的：

![PR #2：Merge conflicts](../attachments/lab10/13-pr2-conflicts.jpg)

| 畫面 | 意思 |
|---|---|
| 紅色 ✕ **Merge conflicts** | 有衝突，不能合併 |
| Merge pull request 變灰 | 按不下去 |
| Files with merge conflicts：名錄.md | 衝突在哪個檔案 |

> [!tip] 先不要按 Resolve conflicts
> 網頁版可以解簡單的衝突，但講義練的是**在自己電腦上解**，比較通用，衝突複雜時網頁版也不能用。

### 動作 95：把最新的 main 拿回來

```powershell
git fetch
git status
```

![fetch 後 main 前進了](../attachments/lab10/14-fetch-status.png)

| 輸出 | 意思 |
|---|---|
| `* [new branch] add-scott` | 組裡還有第三人 scott |
| `6daef1d..1cc8303 main -> origin/main` | **main 前進了** |
| `up to date with 'origin/add-yo'` | 比的是 add-yo，不是 main；add-yo 本身確實是最新的 |

`fetch` **只下載、不合併**：更新 `origin/main` 這個影子，檔案和 branch 都不動。電腦不會自己去問 GitHub，沒 fetch 前它記得的都是舊消息。

### 動作 96：把最新的 main 合進自己的 branch

衝突要在**自己的 branch** 上解，才不會動到 main。

```powershell
git merge origin/main
git status
```

![CONFLICT：Git 在等我決定](../attachments/lab10/15-merge-conflict.png)

| 輸出 | 意思 |
|---|---|
| `CONFLICT (content): Merge conflict in 名錄.md` | 內容衝突，**正常的** |
| `You have unmerged paths` | 合併做到一半 |
| `both modified: 名錄.md` | 兩邊都改了 |
| `use "git add <file>..." to mark resolution` | 解完用 add 標記 |
| `git merge --abort` | **後悔鍵**：放棄這次合併，回到合併前 |

### 動作 97：用記事本解衝突

```powershell
notepad 名錄.md
```

Git 把兩個版本都放進檔案，用標記隔開：

```
# 小組部落格名錄
暱稱｜部落格網址｜學習主題
<<<<<<< HEAD
yo｜https://richrickya186-source.github.io/study-blog/｜雲端證照 AWS SAA
=======
ZAVIER｜https://milktea0075.github.io/study-blog/｜網工班 DevOps
>>>>>>> origin/main
```

| 標記 | 意思 |
|---|---|
| `<<<<<<< HEAD` | 以下是**我目前所在 branch**（add-yo）的版本 |
| `=======` | 分隔線 |
| `>>>>>>> origin/main` | 以上是 **origin/main** 的版本 |

**兩個人的那一行都對，都該留**：兩行都留、刪掉三行標記。

```
# 小組部落格名錄
暱稱｜部落格網址｜學習主題
yo｜https://richrickya186-source.github.io/study-blog/｜雲端證照 AWS SAA
ZAVIER｜https://milktea0075.github.io/study-blog/｜網工班 DevOps
```

**第一次解完留下了兩個空行**：

![+1,6：多了兩個空行（++）](../attachments/lab10/16-diff-blank-lines.png)

合併中的 `git diff` 是**雙欄格式**（`diff --cc`）：第 1 欄跟我的版本比、第 2 欄跟對方的版本比。`@@@ ... +1,6 @@@` 解完 6 行，最下面兩個 `++` 是兩邊都沒有的空行，刪標記時留下的。

刪掉空行後：

![+1,4：正好 4 行](../attachments/lab10/17-diff-clean.png)

> [!note] 為什麼內容沒變也出現紅綠一對？
> **檔案最後一行有沒有換行**也算差異。yo 原本是最後一行、後面沒換行，現在後面接了 ZAVIER，多了換行；ZAVIER 則相反。文字一字不差。

> [!warning] 解衝突最常見的錯誤
> - 漏刪標記，`<<<<<<<` 被 commit 進去
> - 只留自己的，把對方的那一行刪掉

### 動作 98：存一筆，告訴 Git 衝突解決了

```powershell
git add 名錄.md
git commit -m "解決衝突：兩行都留"
git log --oneline --graph -5
```

![合併 commit c58108f 有兩個上一筆](../attachments/lab10/18-add-commit-graph.png)

- 合併中的 `git add` = 「這個檔案的衝突處理好了」
- `c58108f` 有**兩個上一筆**：我的 `b21b2d5` 和 main 的 `1cc8303`，把最新的 main 帶進 add-yo
- `HEAD -> add-yo` 在 `c58108f`，`origin/add-yo` 還在 `b21b2d5`：GitHub 還沒拿到

> [!warning] commit 一定要帶 -m
> 合併中只打 `git commit` 會進入 **Vim** 編輯器。出不來時：按 `Esc`，打 `:wq`，按 `Enter`。

### 動作 99：推上去，衝突消失

```powershell
git push
```

![推送合併 commit](../attachments/lab10/19-push-resolved.png)

![PR #2：Ready to merge](../attachments/lab10/20-ready-to-merge.jpg)

衝突警告消失、Commits 變 3。Files changed 是 **`+2 -1`**：yo 那一行 `+1`，ZAVIER 那一行因為結尾換行不同算 `-1 +1`。

### 動作 100～101：組員審過解法、合併

我改了內容又解了衝突，要請 zavier **再審一次**：第一次核准的是舊版本，而解衝突最容易出錯。

組長 zavier 合併了 PR #2：

![PR #2 Merged](../attachments/lab10/21-merged.jpg)

- 紫色 **Merged**，合併 commit `8546103`
- 出現 **Restore branch**：遠端的 add-yo 已經刪掉

> [!note] 組內約定
> 沒有規定一定要核准才能合併，這是約定：搭檔看過、按了核准，組長才按合併。

### 動作 102～103：同步本機、刪掉用完的 branch

```powershell
git switch main
git pull                     # Fast-forward，main 跳到 8546103
git branch -d add-yo
git fetch --prune
git branch -a
```

![本機收乾淨](../attachments/lab10/22-cleanup.png)

| 結果 | 說明 |
|---|---|
| `Deleted branch add-yo (was c58108f)` | 已合併，小寫 `-d` 刪得掉 |
| `- [deleted] origin/add-yo` | 清掉遠端已刪的影子 |
| `remotes/origin/add-zavier` **還在** | zavier 合併時沒按 Delete branch，GitHub 上還有，`--prune` 不會清 |
| `remotes/origin/add-scott` | scott 的 PR 還沒合併 |

### 動作 104：看全組的成果

```powershell
git log --oneline --graph
Get-Content 名錄.md -Encoding UTF8
```

![整個合作過程和最終名錄](../attachments/lab10/23-final.png)

```
*   8546103 (HEAD -> main) Merge pull request #2 from .../add-yo   ← 組長合併我的 PR
|\
| *   c58108f 解決衝突：兩行都留                                    ← 我解的衝突
| |\
| |/
|/|
* |   1cc8303 Merge pull request #1 from .../add-zavier             ← zavier 的 PR 先合併
|\ \
| * | 21351f7 加入名錄：ZAVIER
|/ /
| * b21b2d5 主題寫具體
| * 3ddbf56 加入名錄：yo
|/
* 6daef1d 新增名錄.md                                              ← 大家分岔的起點
```

`Get-Content` 是 PowerShell 的顯示檔案（同 Linux `cat`），**要加 `-Encoding UTF8`**，否則中文亂碼。最終名錄兩個人的那一行都在。

---

## 整章的 commit

| commit | 訊息 | 誰 | 在哪 |
|---|---|---|---|
| `79792af` | Initial commit | 組長 | main |
| `6daef1d` | 新增名錄.md | 組長 | main |
| `21351f7` | 加入名錄：ZAVIER | zavier | add-zavier |
| `3ddbf56` | 加入名錄：yo | 我 | add-yo |
| `b21b2d5` | 主題寫具體 | 我 | add-yo |
| `1cc8303` | Merge pull request #1 | 組長合併 | main |
| `c58108f` | 解決衝突：兩行都留 | 我 | add-yo |
| `8546103` | Merge pull request #2 | 組長合併 | main |

## 指令速查

| 指令 | 用途 |
|---|---|
| `git clone 網址` | 複製共用 repo |
| `git branch -a` | 列出本機和遠端所有 branch |
| `git log --oneline --graph --all` | 畫出所有 branch 的線 |
| `git fetch` | 下載最新狀態，不合併 |
| `git merge origin/main` | 把最新的 main 合進目前 branch |
| `git merge --abort` | 放棄合併，回到合併前 |
| `git add 檔案`（合併中） | 標記衝突已解決 |
| `git commit -m "訊息"` | 合併中一定要帶 -m，避免進入 Vim |
| `Get-Content 檔案 -Encoding UTF8` | PowerShell 顯示 UTF-8 檔案 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| PR 建好沒有審查者 | 建立時沒選 Reviewers | PR 頁 Reviewers 齒輪補選 |
| 組員直接核准，沒有留意見 | 和講義情境不同 | 自己把主題寫具體，照樣練 91～93 |
| 解完衝突多了兩個空行 | 刪標記時留下空行 | 刪掉，`+1,6` 變 `+1,4` |
| 內容沒變卻出現紅綠一對、`+2 -1` | 檔案結尾換行不同 | 不影響內容；團隊常規定檔案結尾要有換行 |
| prune 後 `origin/add-zavier` 還在 | zavier 沒刪遠端 branch | 提醒他按 Delete branch |

## 相關
- [[labs/Lab08-branch與PR]]：講義 5-1，自己一個人的 branch 和 PR
- [[labs/Lab09-推錯敏感檔案的補救]]：講義 5-2，branch -D、push --delete
- [[labs/Lab04-推上GitHub與同步]]：講義 2-1，clone、fetch、pull
- [[concepts/Git]]、[[concepts/GitHub]]
