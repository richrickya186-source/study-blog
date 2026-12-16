---
title: Lab03 用 Git 追蹤每一次修改：diff、精準 commit、revert（講義 1-2）
date: 2026-12-16
tags: [devops, git, lab]
type: lab
course: devops
created: 2026-12-16
updated: 2026-12-16
---

照老師講義 1-2（動作 18～28），用一篇讀後筆記練習 Git 的三個核心技能：**提交前先比對差異**、**一次修改存成一筆**、**存錯了安全撤回又保留歷史**。

> [!info] 成果
> - 讀後筆記：[[SAA和ACE差在哪]]
> - 這一節新增 4 筆 commit：`4d5fb77` → `8a6decc` → `6bfa9e4` → `3cebf14`
> - 所有紀錄都還只在本機 `C:\study-blog`，下一節才推上 GitHub

> [!note] 截圖
> 本篇截圖都是我實際操作的 PowerShell 畫面。

## 這一節的流程

```
18 原文剪存到 raw/      ─┐
19 讀後筆記寫到 content/ ├─ 一次動三個資料夾
20 概念卡寫到 wiki/     ─┘
21 git status：確認只有 content 會被存
22 git add 指定檔名 → commit           ← 新增文章
23 改標籤 → git diff 比對              
24 git commit -am                      ← 修正標籤
25 故意加一行 → commit                 ← 存錯
26 git log / git show：確認錯在哪
27 git revert                          ← 撤回
28 git log / git show：確認紀錄都還在
```

---

## 動作 18～20：三個資料夾各放一份

| 動作 | 檔案 | 內容 | 公開 |
|---|---|---|---|
| 18 | `raw/雲端證照該考哪張.md` | 〈雲端證照該考哪張？〉原文 + 網址 | ❌ |
| 19 | `content/SAA和ACE差在哪.md` | 用**自己的話**寫的讀後筆記 | ✅ |
| 20 | `wiki/AWS SAA.md`、`wiki/Google Cloud ACE.md` | 一句話概念卡 | ❌ |

三份檔案串成一條線，每一張卡都追得回出處：

```
raw/雲端證照該考哪張.md      ← 原文（別人的作品）
        ↓ 讀完寫心得
content/SAA和ACE差在哪.md    ← 讀後筆記（公開）
        ↓ 拆出名詞
wiki/AWS SAA.md              ← 概念卡（給自己和 AI 查）
```

**概念卡格式**：`#` 名詞 → 考什麼（一句話）→ 出處 `[[讀後筆記]]` → 原文路徑。

**讀後筆記的 frontmatter**：
```yaml
---
title: SAA 和 ACE 差在哪：我的讀後筆記
date: 2026-12-16
tags: [證照, AWS, GoogleCloud]
---
```
冒號後面空一格、日期用 `YYYY-MM-DD` 半形數字。

> [!warning] 和講義不同的地方
> 講義的延伸閱讀連到 `[[我的學習部落格會怎麼運作]]`（動作 10），我跳過了那篇，連過去會是斷鏈，所以先改連 [[Lab02-study-blog建立]]。

---

## 動作 21：存之前先看 Git 看到什麼

```powershell
git status
```

![只看得到讀後筆記](../attachments/lab03/01-status-only-content.png)

動了三個資料夾，Git **只看到 content 的那一篇**：raw、wiki 被 1-1 寫的 `.gitignore` 擋住了。

> [!tip] commit 前一定先 `git status`
> 很多人把密碼檔、大檔案推上 GitHub，都是因為沒看就 `git add .`。

---

## 動作 22：只把讀後筆記存成一筆

```powershell
git add content/SAA和ACE差在哪.md
git commit -m "新增：SAA 和 ACE 差在哪"
```

![指定檔名 add 再 commit](../attachments/lab03/02-add-one-file.png)

| 寫法 | 加入什麼 |
|---|---|
| `git add .` | 所有沒被擋住的修改 |
| `git add 檔名` | 只加這一個 |

**原則：一個 commit 只做一件事。** 精準地 add，以後才能精準地撤回。中文檔名打一半按 `Tab` 會自動補完。

---

## 動作 23：改標籤，用 git diff 比對

把 `tags: [證照, ...]` 改成 `tags: [雲端證照, ...]`，然後：

```powershell
git diff
```

![git diff 只有一組增刪](../attachments/lab03/03-git-diff.png)

| 符號 | 意思 |
|---|---|
| `--- a/...` | 改之前（上一次 commit） |
| `+++ b/...` | 改之後（現在的檔案） |
| `-` 紅色 | 刪掉的行 |
| `+` 綠色 | 新增的行 |
| `@@ -1,7 +1,7 @@` | 改動位置：從第 1 行開始的 7 行 |
| `index 0ed0f50..09e3d06` | 檔案改前、改後的內容 hash |

Git **以「行」為單位**比對，所以改一個詞也會顯示成「刪一整行、加一整行」。

> [!warning] Obsidian 要用原始碼模式改 frontmatter
> 用「屬性」面板改，Obsidian 可能把 `tags: [a, b]` 重寫成多行清單格式，diff 會冒出一堆改動，看不出你只改了一個詞。

畫面停在 `:` 或 `(END)`：空白鍵往下、`q` 離開（`git log`、`git show` 也一樣）。

---

## 動作 24：commit -am 把修正存成獨立一筆

```powershell
git commit -am "修正標籤：雲端證照"
git log --oneline
```

![commit -am](../attachments/lab03/04-commit-am.png)

| 參數 | 意思 |
|---|---|
| `-a` | 把**已追蹤**且有修改的檔案自動加入暫存區 |
| `-m` | commit 訊息 |

> [!warning] `-a` 不會加入新檔案
> 只處理 Git 已經認識的檔案；全新的（Untracked）還是要先 `git add`。

分成獨立一筆，翻紀錄才看得出「先寫文章、後改標籤」，退回標籤也不會連文章一起退。

---

## 動作 25：故意存一筆錯的

在文章最後另起一行加上「測試用，等一下拿掉」：

```powershell
git commit -am "測試：加一行"
```

![2 insertions 1 deletion](../attachments/lab03/05-test-commit.png)

**預期是 `1 insertion`，實際卻是 `2 insertions(+), 1 deletion(-)`**，原因在下一步揭曉。

---

## 動作 26：撤回前，先確認錯在哪

```powershell
git log --oneline -3
git show HEAD
Get-Content content\SAA和ACE差在哪.md -Tail 3 -Encoding UTF8
```

![確認錯誤](../attachments/lab03/06-show-before-revert.png)

| 看到的 | 意思 |
|---|---|
| `6bfa9e4 (HEAD -> main) 測試：加一行` | 錯的就是最新這筆 |
| `Author: ...@users.noreply.github.com` | Lab01 設定的隱藏信箱有生效 |
| `\ No newline at end of file`（第一個） | 原本最後一行**沒有換行符號** |
| 原文網址出現一次 `-`、一次 `+`，內容一樣 | 只是被補上了換行 |
| `+測試用，等一下拿掉` | 真正新增的內容 |
| `Get-Content -Tail 3` | 確認那一行真的在檔案裡（`-Encoding UTF8` 中文才不會亂碼） |

**解開動作 25 的謎**：在「沒有換行的最後一行」後面另起新行，等於幫那一行補換行 → Git 判定那行被改了（-1 +1），加上新的一行（+1），合計 2 加 1 刪。Obsidian 存檔時檔尾不會自動加換行，所以新的最後一行也沒有換行。

| 指令 | 看什麼 |
|---|---|
| `git diff` | **還沒 commit** 的修改 |
| `git show HEAD` | **已經 commit** 的最新一筆改了什麼 |

撤回前確認三件事：**哪一筆**、**改了什麼**、**現在檔案的狀態**。

---

## 動作 27：git revert 撤回

```powershell
git revert HEAD --no-edit
Get-Content content\SAA和ACE差在哪.md -Tail 3 -Encoding UTF8
```

![revert 結果](../attachments/lab03/07-revert.png)

- 新增一筆 `Revert "測試：加一行"`，內容剛好相反：`1 insertion(+), 2 deletions(-)`
- `--no-edit`：直接用預設訊息，不開編輯器
- 檔案最後一行回到原文網址

| | `git revert` | `git reset`（之後會學） |
|---|---|---|
| 做法 | **新增**一筆反向 commit | **刪掉**紀錄、回到過去 |
| 錯的那筆 | 還在 | 消失 |
| 推上 GitHub 後 | ✅ 安全 | ⚠️ 會和別人的紀錄衝突 |

> [!tip] 像會計帳本
> 記錯了不能撕掉那頁，要再記一筆「沖銷」。帳對了，錯誤和更正的過程都留得下來。

---

## 動作 28：確認舊紀錄還在

```powershell
git log --oneline -3
git show HEAD
```

![revert 那一筆的內容](../attachments/lab03/08-show-revert.png)

- `This reverts commit 6bfa9e4...`：Git 自動記下撤回的是哪一筆
- `-測試用，等一下拿掉`：這一筆把那行刪掉
- 和動作 26 的 `git show` 對照，`+`／`-` 剛好互換

> [!info] 用 hash 證明檔案完全恢復
> revert 後的檔案 hash 是 `10e5943..`**`09e3d06`**；動作 23 改完標籤時也是 `0ed0f50..`**`09e3d06`**。
> **hash 一樣 = 內容一個字都不差。** Git 用內容算 hash，這也是它能確保資料沒被竄改的原理（資安的完整性驗證）。

---

## 這一節的 commit 紀錄

```
3cebf14 Revert "測試：加一行"        ← 撤回
6bfa9e4 測試：加一行                 ← 故意存錯（還留著）
8a6decc 修正標籤：雲端證照           ← commit -am
4d5fb77 新增：SAA 和 ACE 差在哪      ← add 指定檔名
24cf836 lab: Lab02 筆記
57cfa5d 建立學習部落格
```

## 指令速查

| 指令 | 用途 |
|---|---|
| `git status` | commit 前確認會存到什麼 |
| `git add <檔名>` | 只加入指定檔案 |
| `git diff` | 看還沒 commit 的修改 |
| `git commit -am "訊息"` | 已追蹤檔案的 add + commit |
| `git log --oneline -3` | 最近 3 筆紀錄 |
| `git show HEAD` | 最新一筆改了什麼 |
| `git revert HEAD --no-edit` | 新增一筆反向 commit 撤回最新一筆 |
| `Get-Content <檔> -Tail 3 -Encoding UTF8` | 看檔案最後 3 行（像 `tail -n 3`） |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| 加一行卻顯示 `2 insertions, 1 deletion` | 原本最後一行沒有換行符號，加新行等於改了舊行 | 用 `git show` 看 `\ No newline at end of file` 確認，內容其實只多一行 |
| 用屬性面板改 frontmatter，diff 一大堆 | Obsidian 重寫了格式 | 切原始碼模式直接改文字 |
| 延伸閱讀連到的動作 10 文章不存在 | 跳過了動作 10 | 先改連 Lab02，之後補寫再改回 |

## 相關
- [[labs/Lab02-study-blog建立]]：講義 1-1，`.gitignore` 和第一個 commit
- [[labs/Lab01-Obsidian部落格]]：Git 基本操作第一次練習
- [[concepts/Git]]
