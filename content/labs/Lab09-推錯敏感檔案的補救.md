---
title: Lab09 不小心推出敏感檔案時的補救（講義 5-2）
date: 2026-12-16
tags: [devops, git, security, gitignore, lab]
type: lab
course: devops
created: 2026-12-16
updated: 2026-12-16
---

照老師講義 5-2（動作 72～77），在練習 branch 上故意推一個「不該公開」的檔案，演練補救流程：**先作廢金鑰 → 再移除檔案 → 加進不公開清單**。最後親眼證明：刪檔、刪 branch 之後，舊紀錄和 commit 網址**還是看得到**。

> [!info] 成果
> - 推錯：`a79f67d` 練習：不該公開 → 補救：`f5cc4c6` 移除練習檔、加進不公開清單
> - `git show HEAD~1` 翻出被刪的檔案內容
> - 本機和 GitHub 的 practice-mistake 都刪掉後，commit 網址仍然打得開
> - 全程在 branch 上做，main 和網站沒有受影響

> [!warning] 這一節最重要的一句話
> **只要推上去過，就當作已經外洩。** 補救順序一定是：
> ① **作廢金鑰** → ② 移除檔案 → ③ 加進不公開清單

> [!note] 截圖
> 終端機截圖是我自己截的；最後一張 commit 頁面是 Claude 截的 GitHub 畫面。

## 這一節的流程

```
72 git switch -c practice-mistake          在 branch 上演練
73 寫 不該公開.md → add → commit → push -u  a79f67d，「推錯」
74 （觀念）先作廢金鑰                      ← 最重要
75 git rm → .gitignore 加一行 → commit → push   f5cc4c6
76 git log、git show HEAD~1                舊紀錄裡還在
77 switch main → branch -D → push --delete 刪 branch，commit 網址還打得開
```

---

## 動作 72：開一條練習 branch

```powershell
git switch -c practice-mistake
git branch
```

![practice-mistake](../attachments/lab09/01-switch-c.png)

這次特別安全，因為：
1. 在 branch 上，推上去**不會觸發部署**（deploy.yml 只看 main）
2. 檔案放在 **repo 最外層**，不在 `content\`，就算合進 main 也不會出現在網站上

---

## 動作 73：故意推一個不該公開的檔案

```powershell
notepad 不該公開.md        # 只寫「這是練習」
git add 不該公開.md
git commit -m "練習：不該公開"
git push -u origin practice-mistake
```

> [!warning] 演練不要放真的金鑰
> 這次真的會推上公開的 GitHub，而且後面會證明刪不乾淨。就算是舊的密碼也不要放。

![推錯了：a79f67d](../attachments/lab09/02-push-mistake.png)

`[practice-mistake a79f67d]`：commit 訊息開頭會標出記在哪條 branch。推完之後，任何人切到這條 branch 都看得到檔案。

---

## 動作 74：假設裡面有金鑰，先作廢

不用打指令，是觀念。假設檔案裡是真的 AWS 金鑰，**第一件事是到發金鑰的服務把它作廢（revoke），換一組新的**。

| 如果先刪檔 | 如果先作廢 |
|---|---|
| 最新版看不到，但**歷史紀錄裡還在** | 別人就算拿到，**金鑰也不能用了** |
| 推上去到刪掉這段時間，可能已經被掃描程式抓走 | 洩漏的東西變成廢物 |

公開 repo 有自動掃描程式專門在找金鑰，可能幾分鐘內就被拿走。

**刪檔只能防止「以後」被看到，作廢才能讓「已經被看到的」失效。**

| 推錯的東西 | 去哪裡作廢 |
|---|---|
| GitHub Personal Access Token | Settings → Developer settings → Personal access tokens → 刪除 |
| AWS Access Key | IAM → 使用者 → Security credentials → **停用（Deactivate）再刪除**，建立新的 |
| GCP 服務帳戶金鑰 | IAM → 服務帳戶 → 金鑰 → 刪除 |
| 密碼 | 到該網站改密碼，用同一組的地方一起改 |

> [!tip] AWS SAA 會考的處置
> AWS 金鑰外洩：停用並刪除那組 key → 建立新 key → 查 **CloudTrail** 看外洩期間有沒有人用它做了什麼。

> [!note] GitHub Secret scanning
> GitHub 會自動偵測已知格式的金鑰（AWS、GitHub token 等）並通知，有些服務商會自動作廢。但不能依賴它，自己要先處理。

---

## 動作 75：移除檔案，加進不公開清單

```powershell
git rm 不該公開.md
notepad .gitignore         # 最後加一行：不該公開.md
git commit -m "移除練習檔、加進不公開清單"
git push
```

`.gitignore` 最後變成：

```
# 只留在我電腦的資料夾
raw/
wiki/
不該公開.md
```

![移除並推送，status 乾淨](../attachments/lab09/03-rm-push.png)

`a79f67d..f5cc4c6`：GitHub 上的 branch 前進了；`git status --short` 空白，代表沒有待處理的東西。

**為什麼不用 `git add .gitignore`？** Quartz 的 `.gitignore` 第一行把自己列進去了，它不會被追蹤，硬要 add 會出現 `The following paths are ignored`。所以這條規則**只在我這台電腦有效**。（一般專案會把 `.gitignore` commit 上去，Quartz 是特例。）

**為什麼要先 `git rm`？**

| 檔案狀態 | `.gitignore` 有沒有用 |
|---|---|
| 還沒被追蹤（`??`） | ✅ Git 當作看不到 |
| **已經 commit 過** | ❌ **沒用**，Git 繼續追蹤 |

`.gitignore` 只擋新檔案，已追蹤的檔案要先 `git rm`。

---

## 動作 76：確認舊紀錄裡還找得到

```powershell
git log --oneline -2
git show HEAD~1
```

講義寫的 `--onelinei-2` 是筆誤，正確是 `--oneline -2`。

![被刪的內容還在紀錄裡](../attachments/lab09/04-show-head1.png)

| 寫法 | 意思 |
|---|---|
| `HEAD` | 目前位置（`f5cc4c6`） |
| `HEAD~1` | 往前 1 筆（`a79f67d`），不用記 hash |

| 輸出 | 意思 |
|---|---|
| `new file mode 100644` | 這筆新增了這個檔案 |
| `index 0000000..a133492` | 內容 hash 從「不存在」變成 `a133492` |
| `--- /dev/null` | Linux 的「什麼都沒有」，表示原本沒這個檔案 |
| `+這是練習` | **內容完整保留** |

`git rm` 只讓**下一筆**沒有這個檔案，不會改寫歷史。真要抹掉得用 `git filter-repo` 改寫全部紀錄再強制推送，很麻煩，而且**別人已經 clone 走的那份永遠刪不掉**。

---

## 動作 77：演練結束，刪掉練習 branch

```powershell
git switch main
git branch -D practice-mistake
git push origin --delete practice-mistake
```

![刪除本機和 GitHub 的 branch](../attachments/lab09/05-delete-branch.png)

| 指令 | 說明 |
|---|---|
| `git branch -D` | **大寫，強制刪除**。這條線沒合併過，小寫 `-d` 會拒絕：`not fully merged` |
| `git push origin --delete 名稱` | 用指令刪 GitHub 上的 branch（5-1 是在 PR 頁按 Delete branch） |

**刪掉 branch 就安全了嗎？** branch 只是標籤，commit 不會馬上消失。打開 `github.com/richrickya186-source/study-blog/commit/a79f67d`：

![branch 刪了，commit 網址還打得開](../attachments/lab09/06-commit-still-open.jpg)

- 黃色警告：**This commit does not belong to any branch on this repository**：沒有 branch 指向它了
- 但 `不該公開.md` 的 `+ 這是練習` 還是清清楚楚
- `1 parent 023871b`：分岔點是推 Lab08 筆記那一筆

GitHub 要過一段時間才會清理這種沒人指向的 commit，而且不保證什麼時候。

---

## 補救動作比較

| 補救動作 | 能防止什麼 | 夠不夠 |
|---|---|---|
| 刪檔（git rm） | 最新版看不到 | ❌ 歷史還在 |
| 刪 branch | branch 列表找不到 | ❌ commit 網址還打得開 |
| 加 .gitignore | 以後不會再推上去 | ❌ 只防未來 |
| **作廢金鑰** | **洩漏的東西變成廢物** | ✅ **唯一真正有效** |

## 這一節的 commit

| commit | 訊息 | 在哪條線 | 現在 |
|---|---|---|---|
| `a79f67d` | 練習：不該公開 | practice-mistake | branch 已刪，網址仍打得開 |
| `f5cc4c6` | 移除練習檔、加進不公開清單 | practice-mistake | branch 已刪 |

兩筆都沒進 main，Actions 沒有執行。

## 指令速查

| 指令 | 用途 |
|---|---|
| `git show HEAD~1` | 看上一筆的內容 |
| `git branch -D 名稱` | 強制刪除沒合併的 branch |
| `git push origin --delete 名稱` | 刪 GitHub 上的 branch |
| `git rm 檔案` + `.gitignore` | 停止追蹤並防止再推 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| 講義 `--onelinei-2` 打不出來 | 筆誤 | `--oneline -2` |
| 只加 `.gitignore`，檔案還是被追蹤 | 只擋新檔案 | 先 `git rm` |
| `branch -d` 拒絕刪除 | 沒合併過 | 確定不要了才用 `-D` |

## 相關
- [[labs/Lab08-branch與PR]]：講義 5-1，branch、push -u、刪 branch
- [[labs/Lab02-study-blog建立]]：講義 1-1，.gitignore 和 raw/wiki 不公開
- [[labs/Lab03-追蹤修改與撤回]]：git show、git rm
- [[concepts/Git]]、[[concepts/GitHub]]
