---
title: Lab06 從 GitHub Actions 紀錄找出網站沒有更新的原因（講義 3-2）
date: 2026-12-16
tags: [devops, github-actions, cicd, debug, lab]
type: lab
course: devops
created: 2026-12-16
updated: 2026-12-16
---

照老師講義 3-2（動作 44～53），故意推一篇 frontmatter 壞掉的文章，讓 GitHub Actions 失敗，練習**看燈號 → 一層一層點開紀錄 → 找到錯誤 → 修好重新部署**。也親眼看到 build 失敗時 deploy 不會執行，網站不會被壞掉的版本蓋掉。

> [!info] 成果
> - 6 次執行：#3 ✅ 對照組 → #4 ❌ 故意寫壞 → #5 ✅ 修好 → #6 ✅ 刪掉練習文章
> - 錯誤訊息精準指出檔案和行號：`content/練習壞掉.md` 的 frontmatter
> - 網站全程沒有壞掉

> [!note] 截圖
> 本篇截圖是 Claude 截的 GitHub Actions 實際畫面。

## 這一節的流程

```
44 寫正常短文「三站筆記」 → 45 push        ← 對照組 #3 ✅
46 看 Actions 燈號 → 47 一層一層點開紀錄
48 故意寫壞（title 少一個引號） → 49 push  ← #4 ❌
50 build 失敗、deploy 沒執行
51 從紀錄找出錯誤
52 補上引號 → commit -am → push           ← #5 ✅
53 git rm 刪掉練習文章 → push              ← #6 ✅
```

![Actions 列表：綠、紅、綠](../attachments/lab06/01-actions-list.jpg)

---

## 動作 44～45：正常推送當對照組

`content/三站筆記.md`：

```markdown
---
title: 推上去之後的三站
date: 2026-12-16
tags: [學習筆記, GitHub]
---

push 之後，雲端會跑 build、deploy……
```

```powershell
git add content/三站筆記.md
git commit -m "新增：三站筆記"
git push
```

執行結果：run #3 ✅，37 秒。

---

## 動作 46：看 Actions 燈號

repo → **Actions**。每一筆 run 的名稱就是 commit 訊息。

| 燈號 | 意思 |
|---|---|
| 🟡 黃色轉圈 | 執行中或排隊中 |
| ✅ 綠勾 | 成功，網站已更新 |
| ❌ 紅叉 | 失敗，**網站沒有更新** |

> [!tip] 看燈號比開網站準
> 瀏覽器可能有快取，看到的是舊版。Actions 的燈號直接告訴你這次 push 有沒有真的上線。

**時間變短了**：#1 55 秒，之後約 40 秒。因為流程檔裡的 `Cache dependencies`、`Cache Quartz plugins` 開始生效，第一次下載的套件存起來，後面不用重抓。

---

## 動作 47：一層一層點開紀錄

```
第 1 層 Actions 列表  → 點 run
第 2 層 run 摘要      → 點左邊 build
第 3 層 步驟列表      → 點 Build Quartz 的 >
第 4 層 步驟紀錄      → 實際輸出
```

成功的 Build Quartz 會印出 `Found ... input files`、`Emitted ... files to public`，和本機 `npx quartz build` 的輸出一樣，因為雲端跑的是同一個指令。

---

## 動作 48～49：故意寫壞並推送

`content/練習壞掉.md`（第 2 行**少一個結尾引號**）：

```markdown
---
title: "壞掉的標題
date: 2026-12-16
---

這篇是練習，等一下會刪掉。
```

```powershell
git add content/練習壞掉.md
git commit -m "練習：壞掉的標題"
git push
```

> [!warning] 用記事本寫
> Obsidian 的屬性面板可能會自動補上引號，用記事本才能確保真的少一個。

**Git 不會檢查文章內容**：add、commit、push 都正常成功。問題要到雲端 build 才會被發現，所以推完一定要看 Actions。

**為什麼少一個引號會壞**：`"` 開頭代表字串開始，YAML 會一直讀到下一個 `"` 才結束；沒有結尾引號，`date:` 那行也被當成標題的一部分。就像程式的括號沒關。

---

## 動作 50：build 失敗，deploy 沒執行

![失敗的 run](../attachments/lab06/02-failed-run.jpg)

| | #4（壞掉） | #3（正常） |
|---|---|---|
| 狀態 | ❌ Failure | ✅ Success |
| build | ❌ 20 秒 | ✅ |
| deploy | ⊘ **灰色斜線：沒有執行** | ✅ |
| Artifacts | **–（沒有）** | github-pages |
| Annotations | `1 error`：`Process completed with exit code 1.` | — |

**流程檔的 `needs: build` 在保護網站**：build 沒成功，deploy 不會開始。網站停在 #3 的版本，壞掉的文章沒有被發佈。這就是 CI/CD 的保護機制：壞東西擋在 build 這一關。

repo 首頁的檔案列表上，最新 commit 旁邊也會出現 ❌。

---

## 動作 51：從紀錄找出錯誤

```
Actions → 練習：壞掉的標題 #4 → build → 展開有紅叉的 Build Quartz
```
（捷徑：run 摘要下方的 **Annotations** 點 `build` 直接跳過去）

![Build Quartz 的錯誤紀錄](../attachments/lab06/03-failed-log.jpg)

```
Found 21 input files from `content`          ← 多了練習壞掉.md
 ERROR
Failed to process markdown `content/練習壞掉.md`: Invalid frontmatter: deficient indentation (3:1)
 2 | title: "壞掉的標題
 3 | date: 2026-12-16
-----^
 This is a problem in the file's content: fix it and build again.
Error: Process completed with exit code 1.
```

| 這一行 | 告訴我什麼 |
|---|---|
| `content/練習壞掉.md` | **哪個檔案** |
| `Invalid frontmatter` | 錯在 frontmatter（`---` 之間） |
| `(3:1)`、`-----^` | YAML 讀到第 3 行第 1 個字才發現不對 |
| `2 \| title: "壞掉的標題` | 真正原因在第 2 行：引號沒關 |
| `exit code 1` | 程式回報失敗（0 成功、非 0 失敗），Actions 打紅叉 |

> [!tip] 除錯技巧：看報錯位置的前一行
> 引號、括號沒關時，程式會一路讀下去，到後面才發現不對。所以錯誤指的位置往往在**真正出錯處的下一行**。

錯誤訊息和我在本機 `node quartz/bootstrap-cli.mjs build` 測試時一模一樣：**本機能先跑一次 build，就能在 push 前抓到錯**（4-1 加上 test 就是在做這件事）。

---

## 動作 52：修正後重新推送

`title: "壞掉的標題"`（補上結尾引號）

```powershell
git commit -am "修好引號"
git push
```

`-am` 可用，因為檔案已被追蹤。執行結果：run #5 ✅，50 秒。

```
看到紅叉 → 一層一層點開紀錄 → 找到錯誤訊息 → 修正 → commit → push → 確認變回綠勾
```

修好後部署成功，練習文章就**出現在網站上了**，所以還要刪掉。

---

## 動作 53：git rm 刪掉練習文章

```powershell
git rm content/練習壞掉.md
git commit -m "刪掉練習文章"
git push
```

| 做法 | 結果 |
|---|---|
| 檔案總管／Obsidian 刪除 | 檔案不見，但還要 `git add` 才會記錄刪除 |
| **`git rm`** | 刪除檔案 + 把刪除放進暫存區，一步完成 |

執行結果：run #6 ✅，49 秒，網站上的「壞掉的標題」消失。

**刪除不代表紀錄消失**：`263c596`（寫壞）、`5e1dfdd`（修好）、`f7ad41b`（刪掉）都還在，`git show 263c596` 隨時看得到當初的內容。

---

## 這一節的 commit 與執行

| commit | 訊息 | run | 結果 |
|---|---|---|---|
| `7fc1dd9` | 新增：三站筆記 | #3 | ✅ 37s |
| `263c596` | 練習：壞掉的標題 | #4 | ❌ 24s |
| `5e1dfdd` | 修好引號 | #5 | ✅ 50s |
| `f7ad41b` | 刪掉練習文章 | #6 | ✅ 49s |

## 指令速查

| 指令 | 用途 |
|---|---|
| `git commit -am "訊息"` | 已追蹤檔案的修改直接 commit |
| `git rm <檔案>` | 刪除檔案並記錄刪除 |
| `git show <commit>` | 看某一筆的內容（刪掉的檔案也看得到） |
| `node quartz/bootstrap-cli.mjs build` | 本機先 build，push 前抓錯 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| Actions 紅叉，網站沒更新 | build 失敗，`needs: build` 讓 deploy 不執行 | 照四層路徑找錯誤紀錄 |
| 錯誤指第 3 行，但第 3 行看起來沒錯 | 第 2 行引號沒關，YAML 讀到第 3 行才發現 | 看報錯位置的前一行 |
| 修好後練習文章出現在網站 | 部署成功了 | `git rm` 刪掉再 push |

## 相關
- [[labs/Lab05-Actions自動部署]]：講義 3-1，流程檔和 `needs: build`
- [[labs/Lab03-追蹤修改與撤回]]：`commit -am`、`git show`
- [[concepts/GitHub-Actions]]、[[concepts/CI-CD]]
