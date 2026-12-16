---
title: Lab02 study-blog 建立：用 Quartz 5 開始自己的版控部落格（講義 1-1）
date: 2026-12-16
tags: [devops, git, quartz, nodejs, lab]
type: lab
course: devops
created: 2026-12-16
updated: 2026-12-16
---

照老師講義〈親手打造會自動上線的學習部落格〉1-1（動作 01～17），把 Quartz 範本複製成自己的部落格 `C:\study-blog`。實際做的時候遇到不少講義沒寫的狀況（Quartz 已經更新到 v5、Node 版本不符、選項按太快），這篇把指令、原因和解法都記下來。

> [!info] 成果
> - 位置：`C:\study-blog`（同時也是 Obsidian vault）
> - 第一個 commit：`57cfa5d 建立學習部落格：網站、首頁、不公開清單`
> - 網址（之後部署用）：`richrickya186-source.github.io/study-blog`
> - 工具：Git 2.56.1、Node.js 22.22.0、npm 10.9.4、Quartz 5

> [!note] 截圖
> 本篇截圖都是我實際操作的 PowerShell / Obsidian 畫面。

## 講義和實際不一樣的地方

| 實際遇到 | 講義 | 怎麼處理 |
|---|---|---|
| Quartz 已是 **v5**，設定檔是 `quartz.config.yaml` | 沒提版本 | 改用 `.yaml` 檔，找 `quartz.config.ts` 會找不到 |
| `npm i` 出現 `Node.js v22.22.0 is not installed` | 沒提到 | 專案用 `.node-version` 指定版本 → `nvm install 22.22.0` |
| `npx quartz create` 按太快沒選到 | 用方向鍵選 | 改用參數一行指定（非互動式） |
| 內容用 `-X copy` 搬入雲端課程的筆記 | 選 Empty Quartz | 一次性搬家，之後改在 study-blog 寫 |
| 動作 10 第一篇文章 | 要寫 | 先跳過，之後補 |

## 兩種部落格架構比較

我現在有兩個部落格，目標一樣，架構不同：

| | [[labs/Lab01-Obsidian部落格\|ckc102-notes]]（Lab01） | study-blog（本篇） |
|---|---|---|
| Quartz 在哪 | 雲端：Actions 每次建置時下載 | **本機**：clone 在 repo 裡 |
| repo 內容 | 只有筆記 | Quartz 程式碼 + 筆記 |
| 本機預覽 | 不行 | ✅ `npx quartz build --serve` |
| 改網站外觀 | 改 workflow 的 `sed` | 直接改 `quartz.config.yaml` |
| 適合 | 只想寫筆記、自動發佈 | 想客製化、本機先看效果 |

---

## 動作 01～02：確認工具、Git 簽名

```powershell
git --version
node -v
npm -v
git config --global --list
```

Git 簽名在 [[labs/Lab01-Obsidian部落格|Lab01]] 步驟 5 已經做過（user.name、noreply email、`core.quotepath false`、`init.defaultBranch main`），確認還在就好。教室電腦可能被還原，每次上課先檢查。

---

## 動作 03：clone Quartz 範本

```powershell
cd C:\
git clone https://github.com/jackyzha0/quartz.git study-blog
cd study-blog
```

| 指令 | 意思 |
|---|---|
| `git clone <網址> study-blog` | 把 GitHub 上的 repo **連同版本紀錄**整個複製下來，資料夾取名 study-blog |

**`git init` vs `git clone`**：init 是從零建立新 repo；clone 是複製一個已經存在的 repo。

> [!warning] 路徑不要有中文
> 講義規定一律放 `C:\study-blog`。Windows 使用者名稱是中文的話，放桌面、下載也可能出問題。

---

## 動作 04～05：清掉範本的舊紀錄和自動化

先確認目前狀態：

```powershell
Test-Path .git
Test-Path .github
```

![兩個都還在](../attachments/lab02/01-test-path.png)

兩個都是 `True` → 只做了 clone。接著刪掉：

```powershell
Remove-Item -Recurse -Force .git
Remove-Item -Recurse -Force .github
```

| | `.git` | `.github` |
|---|---|---|
| 是什麼 | Git 的**版本紀錄資料庫** | GitHub 的**自動化設定**（workflows） |
| 誰用 | Git（本機） | GitHub（雲端） |
| 為什麼刪 | 清掉 Quartz 作者幾千筆紀錄，從我的第一筆開始 | 推上 GitHub 後，作者的 workflow 會在我的 repo 亂跑 |

`-Recurse`：連裡面的東西一起刪；`-Force`：連隱藏資料夾也刪。

---

## 動作 06：建立自己的 repo

```powershell
git init -b main
git log
```

![init 兩次](../attachments/lab02/02-git-init-twice.png)

| 輸出 | 意思 |
|---|---|
| `Initialized empty Git repository` | 第一次 init：**新建** repo ✅ |
| `fatal: ... does not have any commits yet` | 還沒有 commit，正常 ✅ |
| `Reinitialized existing Git repository` | 我又打了一次 init：只會重新整理，不會刪東西，無害 |
| `warning: re-init: ignored --initial-branch=main` | 分支已經是 main，所以 `-b` 被忽略 |

> [!tip] 怎麼判斷舊 `.git` 有沒有刪乾淨
> **第一次** init 就出現 `Reinitialized` → 舊的 `.git` 還在，作者的紀錄沒清掉。

---

## 動作 07：安裝套件（遇到 Node 版本問題）

```powershell
npm i
```

**第一次失敗**：
```
Node.js v22.22.0 is not installed or cannot be found.
```

**原因**：Quartz 根目錄有 `.node-version` 檔，寫著 `v22.22.0`，指定這個專案要用的 Node 版本。nvm 2.x 會自動讀它，但我之前 `nvm install lts` 裝的是別的版本。

**解法**：
```powershell
Get-Content .node-version
nvm install 22.22.0
nvm use 22.22.0
npm i
```

![npm i 成功](../attachments/lab02/03-npm-i.png)

| 輸出 | 意思 |
|---|---|
| `added 345 packages ... in 60s` | 照 `package.json` 下載了 345 個套件到 `node_modules/` |
| `found 0 vulnerabilities` | npm 內建的**安全檢查**（npm audit）：沒有已知漏洞 |
| `New major version of npm available! 10.9.4 -> 12.2.3` | **先不要升級**：能跑就不要冒險跳大版本 |

| 檔案 | 是什麼 | 比喻 |
|---|---|---|
| `package.json` | 套件**清單** | 購物清單 |
| `node_modules/` | 實際下載的套件（幾百 MB，不放進 Git） | 買回來的東西 |

**`npm` vs `npx`**：`npm` 安裝套件；`npx` 執行套件提供的指令（例如 `npx quartz create`）。

---

## 動作 08：設定網站（按太快選錯 → 用參數重做）

講義用 `npx quartz create` 搭配方向鍵選三題，我按太快沒選到。想檢查設定時：

![找不到 quartz.config.ts](../attachments/lab02/04-config-ts-missing.png)

**原因**：Quartz 5 的設定檔已經改成 **`quartz.config.yaml`**，不是舊版的 `.ts`。

**解法**：把三題答案直接寫成參數，順便把雲端課程的筆記複製進來：

```powershell
npx quartz create -t obsidian -X copy -s "$HOME\Desktop\ckc102\雲端課程\wiki" -b richrickya186-source.github.io/study-blog
```

| 參數 | 對應講義的題目 | 意思 |
|---|---|---|
| `-t obsidian` | 第 1 題 | Obsidian 範本，連結方式自動設為 `shortest`（Obsidian 預設的「盡可能短」） |
| `-X copy` | 第 2 題 | 複製現有資料夾當 `content`（講義選 `new` = Empty Quartz） |
| `-s "..."` | — | 要複製的來源資料夾 |
| `-b ...` | 第 3 題 | 網址：`帳號.github.io/repo名稱` |

![筆記已複製、網址正確](../attachments/lab02/05-content-copied.png)

> [!tip] 互動式 vs 非互動式
> 方向鍵選單是**互動式**；把答案寫進參數是**非互動式**。腳本和 CI 不能幫你按方向鍵，所以自動化一定要用參數。

之後再改兩行設定（`quartz.config.yaml`）：
```yaml
pageTitle: ckc102 學習筆記
locale: zh-TW
```

---

## 動作 09：本機預覽

```powershell
npx quartz build --serve
```

瀏覽器開 `http://localhost:8080`，看完回終端機按 `Ctrl + C`。

- `localhost`：這台電腦自己（`127.0.0.1`）
- `8080`：伺服器等待連線的 **port**
- 終端機會停住不動，因為伺服器正在運作，這是正常的

---

## 補充：把 study-blog 開成 Obsidian vault

Obsidian 左下角 vault 名稱 →「管理儲存庫」→「打開資料夾作為儲存庫」→ `C:\study-blog`。

**設定 → 檔案與連結**：

| 設定 | 值 | 原因 |
|---|---|---|
| 排除的檔案 | `node_modules/`、`quartz/`、`docs/`、`public/` | 不讓上千個程式檔塞滿搜尋和關係圖 |
| 新附件的預設位置 | `content/attachments` | 圖片放在 content 才會上網站 |
| 新內部連結格式 | 盡可能短 | 對應 Quartz 的 `shortest` |

![排除的檔案](../attachments/lab02/06-obsidian-excluded.png)

`.obsidian/` 已經在 Quartz 的 `.gitignore` 裡，Obsidian 的個人設定不會被 commit。

---

## 動作 11～13：建立不公開的 raw、wiki

```powershell
mkdir raw
mkdir wiki
notepad .gitignore
```

在 `.gitignore` 最後加上：
```
# 只留在我電腦的資料夾
raw/
wiki/
```

| 資料夾 | 放什麼 | 公開 |
|---|---|---|
| `content/` | 自己寫的文章 | ✅ |
| `raw/` | 別人的原始素材（有著作權） | ❌ |
| `wiki/` | 自己的概念卡草稿 | ❌ |

> [!warning] 名字一樣、用途不同
> 雲端課程的 `wiki/` 是**公開**的整理好筆記；講義的 `wiki/` 是**不公開**的草稿。

> [!warning] 不公開 = 沒有備份
> `raw`、`wiki` 不會上 GitHub，只有本機一份。教室電腦可能被還原，重要素材要另外備份。

Quartz 的 `.gitignore` 第一行寫了 `.gitignore` 自己，所以這個檔案的修改不會出現在 `git status`，但規則照樣有效。

---

## 動作 14：驗證不公開清單

```powershell
echo 測試 > raw/測試不公開.md
git status
```

**我犯的錯**：先跑了 `git status`，才建立測試檔。

![順序錯了](../attachments/lab02/07-status-before-test.png)

這樣不算驗證：**Git 不追蹤空資料夾**，空的 `raw` 本來就不會出現。建好測試檔後再跑一次：

![測試檔建好後，清單裡還是沒有 raw](../attachments/lab02/08-status-after-test.png)

清單裡**沒有 `raw/`** → `.gitignore` 確實擋住了 ✅

> [!tip] 驗證的觀念
> 就像測試防火牆：要真的送封包過去，看會不會被擋，不能只看規則寫了沒。**改了設定就要驗證，而且順序要對。**

---

## 動作 15：加入暫存區並檢查

```powershell
git add .
git status --short | Select-String "raw|wiki|content/index|node_modules"
```

上千個檔案看不完，用 `Select-String` 只挑關鍵字（`|` 管線：把前一個指令的輸出交給下一個）。

![檢查結果](../attachments/lab02/09-status-check.png)

| 行 | 判斷 |
|---|---|
| `content/index.md` | ✅ 我的首頁 |
| `content/concepts/LLM-Wiki.md`、`docs/features/wikilinks.md` | 檔名含 wiki，不是 `wiki/` 資料夾 |
| `docs/plugins/CrawlLinks.md`、`ObsidianPluginExcalidraw.md` | **誤判**：Cr**awl**、Excali**draw** 裡有「raw」 |
| 沒有 `raw/`、`wiki/`、`node_modules/` 開頭的 | ✅ 都被擋住了 |

**更精準的寫法**：比對行首 `Select-String "^A  (raw|wiki)/"`，`^` 是正規表示式的「行首」。

**`git status --short` 的代號**：

| 代號 | 意思 |
|---|---|
| `A` | Added，已加入暫存區 |
| `M` | Modified，修改過 |
| `D` | Deleted，刪除 |
| `??` | Untracked，未追蹤 |

---

## 動作 16～17：第一個 commit

```powershell
git commit -m "建立學習部落格：網站、首頁、不公開清單"
git log --oneline
git status
```

![第一個 commit](../attachments/lab02/10-first-commit.png)

- `git log` **只有一行** → 作者的紀錄清乾淨了，從我的第一筆開始
- `working tree clean` → 全部存好了
- commit 訊息照實際內容寫（講義寫「第一篇」，但我還沒寫，所以改成「首頁」）

---

## 指令速查

| 指令 | 用途 |
|---|---|
| `git clone <網址> <資料夾>` | 複製遠端 repo |
| `Test-Path <路徑>` | 檢查檔案/資料夾在不在 |
| `Remove-Item -Recurse -Force <路徑>` | 刪除資料夾（含隱藏） |
| `Get-Content <檔案>` | 看檔案內容（像 `cat`） |
| `Select-String -Path <檔案> -Pattern <字>` | 在檔案裡搜尋（像 `grep`） |
| `npm i` | 照 package.json 安裝套件 |
| `npx quartz create -t ... -X ... -b ...` | 非互動式設定 Quartz |
| `npx quartz build --serve` | 本機建置並預覽 |
| `git status --short` | 精簡版狀態 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| `Node.js v22.22.0 is not installed` | `.node-version` 指定版本，nvm 自動讀取 | `nvm install 22.22.0` → `nvm use 22.22.0` |
| 找不到 `quartz.config.ts` | Quartz 5 改用 `quartz.config.yaml` | 改看 `.yaml` |
| `npx quartz create` 選錯 | 按太快 | 用 `-t -X -s -b` 參數重跑 |
| 第二次 init 出現 `Reinitialized` | 重複執行 | 無害 |
| 驗證 `.gitignore` 時看不出效果 | 先跑 status 才建測試檔；Git 不追蹤空資料夾 | 先放測試檔再 `git status` |
| `Select-String` 比對到不相關的檔 | 關鍵字出現在別的檔名裡 | 用 `^` 比對行首 |

## 相關
- [[labs/Setup01-環境建置]]：Git、nvm、Node.js 安裝
- [[labs/Lab01-Obsidian部落格]]：另一種架構（Quartz 放在 Actions）
- [[concepts/Git]]、[[concepts/靜態網站產生器]]、[[concepts/Obsidian]]
