---
title: Lab08 用 branch 和 PR 安全地修改自己的部落格（講義 5-1）
date: 2026-12-16
tags: [devops, git, branch, pull-request, github, lab]
type: lab
course: devops
created: 2026-12-16
updated: 2026-12-16
---

照老師講義 5-1（動作 61～71），開一條 **branch** 寫「關於我」，在 branch 上 commit、推上 GitHub，發 **PR（Pull Request）** 自己審查差異，合併進 main 後網站才更新。最後同步本機、清掉用完的 branch。

> [!info] 成果
> - branch `update-about` 上的 commit `2d8b0c3`，透過 **PR #1** 合進 main（合併 commit `4b29e94`）
> - 推 branch 不觸發部署，合併後 **#13** 三站全綠，「關於我」上線
> - 本機和 GitHub 的 update-about 都已刪除，只剩 main

> [!note] 截圖
> 本篇截圖是我自己操作時截的終端機和 GitHub 畫面。

## branch 是什麼

main 一推送，網站就會更新，寫到一半的東西不能放在 main。branch 是**從某一點岔出一條新的線**，在新線上隨便改，main 完全不受影響：

```
main:          ●──●──●       ← 網站維持原樣
                      \
update-about:          ●──●  ← 在這裡寫「關於我」
```

寫好、檢查過，再**合併**回 main，網站才更新。

## 這一節的流程

```
61 git switch -c update-about        開一條新線
62 寫 關於我.md
63 add → commit                       2d8b0c3 只在 update-about 上
64 git switch main → ls               檔案消失，正式版沒被動到
65 git switch update-about → ls       檔案回來
66 git push -u origin update-about    推上去，不觸發部署
67 Compare & pull request             PR #1
68 Files changed                      逐行審查
69 Merge → Delete branch              4b29e94，#13 ✅ 上線
70 git switch main → git pull         本機跟上（Fast-forward）
71 branch -d、fetch --prune           本機、遠端都收乾淨
```

---

## 動作 61：開一條自己的 branch

```powershell
git branch                    # 看有哪些 branch
git switch -c update-about    # 建立並切過去
git branch
```

![開 branch 前後](../attachments/lab08/01-switch-c.png)

| 片段 | 意思 |
|---|---|
| `git switch` | 切到某一條 branch |
| `-c` | create，先建立再切過去 |
| `update-about` | 名稱用英文和連字號，看名字就知道要做什麼 |
| `*` | 你現在在哪一條線上 |

剛開好時，update-about 和 main 指向同一筆 commit（`78e2c8c`），要等 commit 之後才會分開。

---

## 動作 62：寫「關於我」初稿

```powershell
notepad content\關於我.md
```

```markdown
---
title: 關於我
date: 2026-12-16
tags: [介紹]
---

我在學雲端，這裡放我的學習筆記。
目前在準備：AWS SAA
```

> [!warning] title 和 date 不能少
> 4-1 加的 test 會檢查。少了的話，合進 main 時 test 會紅叉，網站不會更新。

![新檔案還沒被追蹤](../attachments/lab08/02-status-new.png)

這時檔案只存在硬碟上，**還沒 commit，還不屬於任何一條 branch**。

---

## 動作 63：在 branch 上存一筆

```powershell
git add content/關於我.md
git commit -m "新增：關於我"
git log --oneline --graph --all -3
```

![只有 update-about 往前走](../attachments/lab08/03-log-graph.png)

| 參數 | 意思 |
|---|---|
| `--graph` | 左邊畫出線條 |
| `--all` | 顯示所有 branch，不只目前這條 |
| `-3` | 只看最新 3 筆 |

| 標籤 | 停在 | 意思 |
|---|---|---|
| `HEAD -> update-about` | `2d8b0c3` | 你在這裡，多了一筆 |
| `main` | `78e2c8c` | 本機 main 沒動 |
| `origin/main`、`origin/HEAD` | `78e2c8c` | 上次同步時 GitHub 的 main |

main 沒有新 commit，所以圖還是一直線。等 main 也往前走，才會看到 Y 字形。

---

## 動作 64～65：切換 branch，檔案跟著變

```powershell
git switch main
ls content          # 沒有 關於我.md
git switch update-about
ls content          # 關於我.md 回來了
```

![在 main：沒有關於我.md](../attachments/lab08/04-ls-main.png)

![切回 update-about：檔案回來](../attachments/lab08/05-ls-branch.png)

**`git switch` 會把整個資料夾換成那條線的版本**。檔案沒有被刪，它存在 `2d8b0c3` 裡，切回去就出現。Obsidian 的檔案列表也會跟著變，因為它只顯示資料夾裡實際有的檔案。

| 指令 | 什麼時候用 |
|---|---|
| `git switch -c 名稱` | 開一條**新的** branch |
| `git switch 名稱` | 切到**已經存在**的 branch |

**檔案大小從 139 變 132**：記事本存的是 Windows 換行（CRLF），Git 重新產生檔案時用 repo 裡的 Linux 換行（LF），7 行各少 1 個字元。內容沒變。時間變成切換的那一刻，因為檔案被重新寫出來。

> [!warning] 切換前先 commit
> 有還沒 commit 的修改時切換 branch，可能被 Git 擋下或被帶到另一條線，容易搞混。

---

## 動作 66：把 branch 推上遠端

```powershell
git push -u origin update-about
```

![第一次推 branch](../attachments/lab08/06-push-u.png)

| 輸出 | 意思 |
|---|---|
| `Create a pull request ... visiting:` + 網址 | GitHub 提醒可以發 PR |
| `* [new branch] update-about -> update-about` | GitHub 上新建了這條 branch |
| `set up to track 'origin/update-about'` | `-u` 的效果：本機與 GitHub 綁在一起，之後只要 `git push` |
| `Writing objects: 100% (4/4), 523 bytes` | 只送新的部分 |

> [!tip] 推 branch 不會更新網站
> deploy.yml 寫的是 `on: push: branches: [main]`，只有 push 到 main 才部署。推 update-about 時 Actions 完全沒動。

---

## 動作 67：發 PR，申請合進 main

**PR（Pull Request）= 請求把我這條線合進 main。** 合併前有一個地方可以說明這次改了什麼、逐行檢查，團隊裡還能讓別人審查。

```
repo 首頁黃色提示 → Compare & pull request
→ 確認 base: main ← compare: update-about
→ 標題、說明 → Create pull request
```

`base ← compare`：把右邊合進左邊，方向不能選反。

![PR #1 建立完成](../attachments/lab08/07-pr-list.jpg)

綠色圖示 = Open（還沒合併），編號 #1 和 Issues 共用同一組數字。

---

## 動作 68：自己審查修改的差異

PR 頁 → **Files changed**（網頁版的 `git diff`）

![Files changed](../attachments/lab08/08-files-changed.jpg)

| 畫面 | 意思 |
|---|---|
| `@@ -0,0 +1,8 @@` | 舊版 0 行（原本沒這個檔案），新版從第 1 行開始共 8 行 |
| 整片綠色、`+` | 每一行都是新增的 |
| `+8` | 8 行（空行也算一行） |
| `Viewed` 勾選框 | 看完一個檔案就勾，檔案多時知道看到哪 |

審查重點：title、date 有沒有寫對；內容是不是要公開的；**有沒有混進不該公開的東西**（5-2 練習）。

---

## 動作 69：合併 PR，刪掉遠端 branch

```
Conversation 分頁往下捲 → Merge pull request → Confirm merge → Delete branch
```

- 合併後 PR 從綠色 **Open** 變紫色 **Merged**
- **Delete branch** 只刪標籤，commit 都已經在 main 裡；刪錯可以 Restore branch

合併 = main 多一筆 commit = push 到 main，所以 Actions 自動開始跑：

![#13 合併觸發部署，三站全綠](../attachments/lab08/09-run13.jpg)

標題 `Merge pull request #1 from richrickya186-source/update-about`，commit `4b29e94` 在 **main**。

---

## 動作 70：回到 main，拉下最新版本

合併是在 GitHub 上做的，本機 main 還停在 `78e2c8c`。

```powershell
git switch main
git pull
```

![pull：Fast-forward](../attachments/lab08/10-pull.png)

| 輸出 | 意思 |
|---|---|
| `Total 1`、`(1/1)` | 只下載 1 個物件 |
| `78e2c8c..4b29e94 main -> origin/main` | origin/main 更新 |
| `Fast-forward` | 本機 main 直接往前移 |
| `create mode 100644 content/關於我.md` | 新檔案，100644 = 一般檔案 |

**只下載 1 個**：`2d8b0c3` 是我在本機做的，本來就有，只缺 GitHub 那一筆合併 commit。

> [!tip] switch 時的 up to date 不一定對
> 切到 main 時 Git 說 `up to date with 'origin/main'`，是拿上次同步記住的 origin/main 比較。要 fetch 或 pull 之後才知道 GitHub 有新東西。

---

## 動作 71：刪掉用完的 branch

```powershell
git branch -d update-about
git fetch --prune
git log --oneline --graph -4
```

講義寫的 `git log --oneliner--graph` 是筆誤，正確是 `--oneline --graph`。

![本機收乾淨，看到分岔再合起來](../attachments/lab08/11-cleanup.png)

| 指令 | 作用 |
|---|---|
| `git branch -d` | 刪本機 branch；**還沒合併會拒絕**，避免弄丟東西 |
| `git branch -D` | 強制刪除，不檢查（少用） |
| `git fetch --prune` | 清掉 GitHub 已經刪掉的 `origin/update-about` 影子 |

**怎麼讀這張圖：**

```
*   4b29e94 (HEAD -> main, ...) Merge pull request #1   ← 合併 commit，有兩個上一筆
|\
| * 2d8b0c3 新增：關於我                                  ← update-about 的那筆
|/
* 78e2c8c lab: Lab07 ...                                ← 分岔起點
```

> [!note] 為什麼明明可以 fast-forward，GitHub 還是做了合併 commit？
> GitHub 的 Merge pull request 預設一定會產生合併 commit，把「這裡合併了一個 PR」記在歷史裡。本機 `git pull` 的 Fast-forward 是另一件事：本機 main 只是往前移到 `4b29e94`。

---

## 這一節的 commit 與執行

| commit | 訊息 | 在哪條線 | Actions |
|---|---|---|---|
| `2d8b0c3` | 新增：關於我 | update-about | 推 branch **不觸發** |
| `4b29e94` | Merge pull request #1 from …/update-about | main | #13 ✅ build 15s · test 6s · deploy 10s |

## 指令速查

| 指令 | 用途 |
|---|---|
| `git branch` | 列出本機 branch，`*` 是目前位置 |
| `git switch -c 名稱` | 建立並切到新 branch |
| `git switch 名稱` | 切到已存在的 branch |
| `git push -u origin 名稱` | 第一次推 branch，綁定遠端 |
| `git log --oneline --graph --all` | 畫出所有 branch 的線 |
| `git branch -d 名稱` | 刪除已合併的本機 branch |
| `git fetch --prune` | 清掉遠端已刪除的追蹤紀錄 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| 切回 main，關於我.md 不見 | switch 會換成那條線的檔案 | 正常，切回 branch 就回來 |
| 檔案大小 139 變 132 | CRLF 變 LF | 內容沒變，可忽略 |
| Files changed 頁找不到 Merge 按鈕 | 按鈕在 Conversation 分頁 | 回 Conversation 往下捲 |
| 講義 `--oneliner--graph` 打不出來 | 筆誤 | `--oneline --graph` |

## 相關
- [[關於我]]：這次 PR 新增的頁面
- [[labs/Lab07-部署流程加上test]]：講義 4-1，test 檢查 title 和 date
- [[labs/Lab04-推上GitHub與同步]]：講義 2-1，push -u、fetch、pull、Fast-forward
- [[concepts/Git]]、[[concepts/GitHub]]
