---
title: Lab07 在部署流程加上 test，擋下格式錯誤的文章（講義 4-1）
date: 2026-12-16
tags: [devops, github-actions, cicd, test, lab]
type: lab
course: devops
created: 2026-12-16
updated: 2026-12-16
---

照老師講義 4-1（動作 54～60），在 build 和 deploy 中間加上 **test** 這一站，規則是「content 底下每一篇 .md 都要有 `title:` 和 `date:`」。再故意推一篇沒有標題的文章，親眼看到 **build 會過、test 擋下來、deploy 不執行**。

> [!info] 成果
> - 流程從兩站變三站：**build → test → deploy**
> - 4 次執行：#8 ✅ 規則上線 → #9 ❌ test 擋下沒標題的文章 → #10 ✅ 補上標題 → #11 ✅ 刪掉練習文章
> - 錯誤訊息直接寫出 `缺 title：content/練習沒標題.md`
> - 網站全程沒有被不合格的版本覆蓋

> [!note] 截圖
> 本篇截圖是我自己操作時截的終端機和 GitHub Actions 畫面。

## 這一節的流程

```
0  其他筆記補上 date（講義沒有，我的筆記需要）
54 首頁補上 date → commit
55 流程檔加上 test 站，deploy 改成 needs: test
56 git diff 檢查修改
57 commit → push                         ← #8 ✅✅✅
58 推一篇沒有 title 的文章                  ← #9 ✅❌⊘
59 test 紅叉，點進 log 看原因
60 補上 title → push                      ← #10 ✅✅✅
   git rm 刪掉練習文章 → push              ← #11 ✅✅✅
```

---

## 動作 0：先檢查現有筆記符不符合規則（講義沒有）

講義只說首頁要補 date，但開始前先用同一條規則把 `content/` 掃過一遍，發現**還有 13 篇缺 `date:`**：

| 檔案 | 原因 |
|---|---|
| `log.md`、`concepts/` 10 篇、`Lab01`、`Setup01` | 早期建立時用的是 `created:`、`updated:`，沒有 `date:` |

如果只照講義補首頁，第一次推送 test 就會紅叉。所以先在這 13 篇的 `created:` 下面補一行 `date:`（填建立日期），單獨存成一筆：

```powershell
git status --short          # 13 行都是 " M"
git commit -am "其他筆記補上 date"
```

> [!tip] 一筆 commit 只做一件事
> 動作 54 也會用 `commit -am`，而 `-a` 會把**所有**已追蹤檔案的修改一起存進去。先把這 13 篇存成獨立的一筆，「首頁補上 date」那一筆才會只有首頁，訊息和內容對得上，以後要 revert 也不會連帶撤掉別的。

> [!tip] 加規則之前，先用規則檢查現有資料
> 新規則上線前，先拿它檢查一次舊資料，才不會一上線就把自己擋住。

---

## 動作 54：替首頁補上日期

```powershell
notepad content\index.md
```

在 frontmatter 加一行：

```yaml
date: 2026-12-16
```

```powershell
git commit -am "首頁補上 date"
```

> [!warning] 一定要頂格寫
> test 用的是 `grep '^date:'`，`^` 代表**行首**。前面多一個空格就抓不到，會被判定缺 date。欄位放在哪一行沒關係，YAML 不在乎順序。

![兩筆 commit，本機比 GitHub 多 2 筆](../attachments/lab07/01-git-log.png)

`main` 在 `1b62057`，`origin/main` 還在 `8614733`：本機領先 2 筆，先不推，等動作 57 跟流程檔一起推。

---

## 動作 55：在流程檔加上 test 這一站

```powershell
notepad .github\workflows\deploy.yml
```

在 build 和 deploy 中間插入：

```yaml
  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: 每篇都要有 title 和 date
        run: |
          find content -name '*.md' | while read -r f; do
            grep -q '^title:' "$f" || { echo "缺 title：$f"; exit 1; }
            grep -q '^date:' "$f" || { echo "缺 date：$f"; exit 1; }
          done
```

deploy 的 `needs` 改成：

```yaml
    needs: test # 原本是 build
```

**test 腳本逐段解釋：**

| 片段 | 意思 |
|---|---|
| `find content -name '*.md'` | 找出 content 底下所有 .md |
| `\| while read -r f; do ... done` | 一篇一篇拿出來，檔名放進 `$f` |
| `grep -q '^title:' "$f"` | 檢查有沒有一行以 `title:` 開頭；`-q` 表示不印出來，只回傳有沒有找到 |
| `\|\| { ... }` | 前面失敗（沒找到）才執行大括號裡的 |
| `echo "缺 title：$f"` | 印出哪一篇、缺什麼，方便看 log 找原因 |
| `exit 1` | 回傳非 0，Actions 判定這一步**失敗** |

**縮排規則（YAML 用空格決定層級）：**

| 這一行 | 空格數 | 原因 |
|---|---|---|
| `test:` | 2 | 和 `build:`、`deploy:` 同一層，都是 jobs 底下的一站 |
| `needs:`、`runs-on:`、`steps:` | 4 | 屬於 test 的設定 |
| `- uses:`、`- name:` | 6 | steps 裡的每一步 |
| `find`、`done` | 10 | `run: \|` 底下的指令 |

只能用空格，不能用 Tab。

**test 為什麼要自己 checkout？** 每一站（job）都在**一台全新的機器**上跑，build 那台機器上的檔案，test 這台看不到，所以要再 checkout 一次把 repo 抓下來。

---

## 動作 56：推送前先看差異

```powershell
git diff
```

![git diff 看流程檔的修改](../attachments/lab07/02-git-diff.png)

**diff 長得跟我做的不一樣？** 我是「插入一段 test、改一行 needs」，Git 卻顯示「`- deploy:` `+ test:`」，`needs: build` 還被當成沒動。

這是因為 Git 只逐行比對，找**最少改動**的配對方式：舊檔 deploy 底下有 `needs: build`，新檔 test 底下剛好也有一行一模一樣的，Git 就把它們配成一對。描述方式不同，**最後的檔案內容一樣**。

> [!tip] 看 diff 看結果，不要被配對方式騙
> 重點是確認最後的結果：順序 build → test → deploy、deploy 的 needs 是 test。

**`CRLF will be replaced by LF`**：記事本用 Windows 換行（CRLF），Git 在 repo 裡統一存成 Linux 換行（LF）。只是提醒，不是錯誤。

---

## 動作 57：存一筆紀錄並推送

```powershell
git commit -am "加上 test 站"
git push
```

一次推了 3 筆（其他筆記補 date、首頁補 date、加上 test 站）。

![#8 三站全綠](../attachments/lab07/03-run8-pass.jpg)

| 站 | 時間 | 說明 |
|---|---|---|
| build | 22s | 安裝套件、產生網站 |
| test | 7s | 只 checkout 和跑檢查，不用裝 Node，所以很快 |
| deploy | 11s | 發佈，底下出現網址 |

中間的連線就是 `needs` 畫出來的關係：前一站綠了，下一站才開始。

---

## 動作 58：推一篇沒有標題的文章試試

綠燈只證明好文章過得了，還要證明壞文章**擋得住**。

```powershell
notepad content\練習沒標題.md
```

```markdown
---
date: 2026-12-16
---

這篇沒有標題。
```

```powershell
git add content/練習沒標題.md
git commit -m "練習：沒有標題"
git push
```

新檔案還沒被追蹤（`??`），所以要先 `git add`，不能直接 `commit -am`。

---

## 動作 59：test 失敗，deploy 沒有執行

![#9 build 綠、test 紅叉、deploy 沒執行](../attachments/lab07/04-run9-fail.jpg)

| 站 | 狀態 | 意思 |
|---|---|---|
| build | ✅ 21s | 網站**做得出來** |
| test | ❌ 4s | **不符合我們的規則** |
| deploy | ⊘ 0s | 被跳過，沒有執行 |

點左邊 **test** → 展開紅叉的「每篇都要有 title 和 date」：

![test 的 log](../attachments/lab07/05-test-log.jpg)

```
1 ▶ Run find content -name '*.md' | while read -r f; do
7 缺 title：content/練習沒標題.md
8 Error: Process completed with exit code 1.
```

| 行 | 意思 |
|---|---|
| 1 | 開始跑腳本（點 ▶ 可展開，所以行號直接跳到 7） |
| 7 | 我們的 `echo`：**哪一篇、缺什麼** |
| 8 | 腳本 `exit 1`，Actions 判定失敗 |

**和 3-2（Lab06）的紅叉比較：**

| | 3-2 #4 | 4-1 #9 |
|---|---|---|
| 壞在哪 | 引號沒關，**YAML 壞掉** | 少 title，**格式正確** |
| 誰擋下來 | build（Quartz 讀不懂） | **test（我們自訂的規則）** |
| build | ❌ | ✅ |
| Artifacts | 沒有 | 有，但**沒有發佈** |

> [!tip] build 和 test 擋的是不同東西
> - **build**：工具做不做得出來
> - **test**：符不符合**我們自己定的規則**
>
> 沒有標題的文章，Quartz 照樣做得出網站（會用檔名當標題）。如果沒有 test，這篇就會直接上線。

> [!note] 腳本遇到第一篇就停
> `exit 1` 會直接結束，後面的檔案不會繼續檢查。同時有兩篇壞掉時，一次只看得到一篇，修好再推才會看到下一篇。

---

## 動作 60：補上標題，再收掉練習文章

```markdown
---
title: 補上的標題
date: 2026-12-16
---
```

```powershell
git commit -am "補上標題"
git push
```

檔案上一步已經 add 過，所以可以用 `-am`。

![#10 補上標題，三站全綠](../attachments/lab07/06-run10-pass.jpg)

這次 build 36 秒，比較久是 GitHub 機器速度不穩，和修改無關。

練習結束，把文章刪掉：

```powershell
git rm content/練習沒標題.md
git commit -m "刪掉練習文章"
git push
```

`git rm` = 刪檔 + 放進暫存區，`git status --short` 會顯示 `D`。

![#11 刪掉練習文章，三站全綠](../attachments/lab07/07-run11-pass.jpg)

---

## 這一節的 commit 與執行

| commit | 訊息 | run | build | test | deploy |
|---|---|---|---|---|---|
| `62d3cc9` | 其他筆記補上 date | — | | | |
| `1b62057` | 首頁補上 date | — | | | |
| `9f166d3` | 加上 test 站 | #8 | ✅ 22s | ✅ 7s | ✅ 11s |
| `3e66a67` | 練習：沒有標題 | #9 | ✅ 21s | ❌ 4s | ⊘ |
| `e95bc61` | 補上標題 | #10 | ✅ 36s | ✅ 3s | ✅ 10s |
| `a7be245` | 刪掉練習文章 | #11 | ✅ 22s | ✅ 5s | ✅ 10s |

前 3 筆一起推，所以只觸發一次（#8）。

## 指令速查

| 指令 | 用途 |
|---|---|
| `git diff` | commit 前看改了什麼 |
| `git commit -am "訊息"` | 已追蹤檔案的修改直接 commit |
| `git add <新檔>` | 新檔案要先 add |
| `git rm <檔案>` | 刪檔並記錄刪除 |
| `grep -q '^title:' 檔案` | 檢查檔案有沒有以 `title:` 開頭的行 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| 現有 13 篇筆記缺 `date:` | 早期用 `created:`/`updated:` | 規則上線前先掃一遍，補上 date 獨立 commit |
| diff 顯示 `- deploy:` `+ test:` | Git 把相同的 `needs: build` 配成一對 | 看最後結果，不看配對方式 |
| `CRLF will be replaced by LF` | Windows 和 Linux 換行符號不同 | 只是提醒，可忽略 |
| #9 test 紅叉 | 練習文章沒有 title | 看 log 找到檔案，補上 title |

> [!warning] 之後寫新筆記
> content 底下每一篇都**一定要有 `title:` 和 `date:`**，而且頂格寫。忘了加，push 後 test 會紅叉，網站不會更新。

## 相關
- [[labs/Lab06-從Actions紀錄除錯]]：講義 3-2，build 失敗時 deploy 不執行
- [[labs/Lab05-Actions自動部署]]：講義 3-1，流程檔和 `needs`
- [[labs/Lab03-追蹤修改與撤回]]：`commit -am`、`git diff`
- [[concepts/GitHub-Actions]]、[[concepts/CI-CD]]
