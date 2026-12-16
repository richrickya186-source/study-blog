---
title: Setup01 環境建置：Git、nvm、Node.js
tags: [devops, setup, git, nodejs, nvm, windows]
type: lab
course: devops
created: 2026-12-16
date: 2026-12-16
updated: 2026-12-16
---

在 Windows 上準備 DevOps 課程需要的開發環境：**Git**（版本控制）、**nvm**（Node 版本管理）、**Node.js + npm**（執行 JavaScript 與安裝套件）。也整理了換到其他電腦、作業系統或受限環境時該怎麼處理。

> [!info] 環境總覽（TMP-214 教室電腦）
> | 工具 | 版本 | 安裝方式 |
> |---|---|---|
> | Windows PowerShell | 5.1 | 系統內建 |
> | Git for Windows | 2.56.1 | winget（2026-12-14，見 [[labs/Lab01-Obsidian部落格]]） |
> | nvm for Windows | 2.0.1 | 官方 GitHub 安裝檔 |
> | Node.js / npm | LTS 版 | `nvm install lts` |

> [!note] 關於截圖
> PowerShell 錯誤畫面是我自己截的；GitHub 下載頁、下載資料夾是 Claude 截的實際畫面。

## 為什麼要用 nvm 裝 Node.js

| 名稱 | 是什麼 | 比喻 |
|---|---|---|
| **Node.js** | 讓 JavaScript 在電腦上（不只瀏覽器）執行的環境 | 像 Python 直譯器 |
| **npm** | Node 附帶的套件管理工具 | 像 `apt`、`pip` |
| **nvm** | 安裝、切換多個 Node 版本的工具 | 版本切換器 |

不同專案需要不同 Node 版本（例：網站的 Quartz 在 GitHub Actions 用 Node 22）。用 nvm 一行就能切換，不用反覆解除安裝。這就是 DevOps 講的**環境一致性**：本機環境盡量和雲端 pipeline 一樣，避免「我電腦上明明可以跑」。

> [!warning] Windows 要用 nvm-windows
> 原版 nvm（nvm-sh）只支援 Linux / macOS。Windows 用另一個專案 **nvm for Windows**，指令大致相同。

---

## 步驟 1：先檢查現況

```powershell
node -v
nvm version
```

兩個都「無法辨識」→ 都沒裝，可以直接開始。

> [!warning] 已經有 Node.js 的話
> 要先到「設定 → 應用程式」解除安裝舊的 Node.js，再裝 nvm。否則兩者會搶 `node` 指令，版本錯亂。

---

## 步驟 2：嘗試用 winget 安裝 → 失敗

```powershell
winget install --id CoreyButler.NVMforWindows -e --source winget
```

![winget 無法辨識](../attachments/setup01/01-winget-fail.png)

**注意看錯誤的是 `winget` 本身，不是 nvm**：安裝指令根本沒執行，所以 `nvm` 當然也找不到。

**原因分析**

| 線索 | 意思 |
|---|---|
| 標題列「**系統管理員**: Windows PowerShell」 | 這次是用「以系統管理員身分執行」開的 |
| 路徑 `C:\WINDOWS\system32` | 管理員視窗的預設位置（一般視窗是 `C:\Users\TMP-214`） |

winget 是**每個使用者各自安裝**的（隨 Microsoft Store 的「應用程式安裝程式」安裝），在某些電腦上管理員視窗找不到它。這次改回一般視窗也一樣不行，代表這台電腦目前這個帳號不能用 winget，所以改用下一步的官方安裝檔。

> [!tip] 學到的判斷方法
> 錯誤訊息「無法辨識 'XXX'」時，先看 **XXX 是哪個指令**。是第一個字（工具本身）找不到，還是工具找不到要裝的東西？方向完全不同。

---

## 步驟 3：改從官方 GitHub 下載安裝檔

nvm for Windows 的官方 repo 已從 `coreybutler/nvm-windows` 搬到 **`nvm-windows/nvm`**。到 Releases 頁面找標示 **Latest** 的版本：

![nvm 2.0.1 release](../attachments/setup01/02-nvm-release.jpg)

v2.0.1 的重點：**Authenticode 簽章**（確認是官方發行、沒被竄改），以及 **per-user 安裝**（裝在自己的使用者資料夾，通常不需要管理員權限，適合教室和公司電腦）。

往下捲到 **Assets** 選檔案：

![Assets 檔案列表](../attachments/setup01/03-nvm-assets.jpg)

| 檔名 | 用途 | 選哪個 |
|---|---|---|
| `nvm-2.0.1-x64-setup.exe` | 一般 Intel / AMD 電腦的安裝檔 | ✅ 這個 |
| `nvm-2.0.1-arm64-setup.exe` | ARM 處理器電腦（例如 Snapdragon 筆電） | ARM 電腦才選 |
| `*-sync.exe` | 從原始碼自己編譯時才需要 | ❌ 不用 |
| Source code | 原始碼 | ❌ 不用 |

> [!tip] 怎麼知道自己是 x64 還是 arm64
> ```powershell
> $env:PROCESSOR_ARCHITECTURE
> ```
> 顯示 `AMD64` → 選 x64；顯示 `ARM64` → 選 arm64。

下載後在「下載」資料夾：

![下載資料夾](../attachments/setup01/04-downloads.jpg)

> [!warning] 不要同時裝 Node 官方安裝檔
> 下載資料夾裡另一個 `node-v26.15.0-x64` 是 Node.js 的官方安裝檔。**用 nvm 管理就不要再執行它**，否則會有兩份 Node 搶 `node` 指令。可以刪掉。

---

## 步驟 4：執行安裝檔

1. 點兩下 `nvm-2.0.1-x64-setup`。
2. 出現 **SmartScreen**（「Windows 已保護您的電腦」）→「其他資訊」→「仍要執行」；或「使用者帳戶控制」→「是」。這是 Windows 對下載檔案的提醒，官方簽章的檔案可以放心執行。
3. 全部用**預設值**，一路「Next」→「Install」→「Finish」。

---

## 步驟 5：重開 PowerShell，確認 nvm

**關掉所有 PowerShell / 終端機視窗**（所有分頁），重新開一個**一般**（非管理員）的 PowerShell：

```powershell
nvm version
```

出現版本號（`2.0.1`）就成功了。

> [!tip] 為什麼一定要重開
> 安裝程式更新了 **PATH**（系統找指令的資料夾清單）。已開著的視窗、以及 Windows Terminal 的新分頁，都還在用舊的 PATH。

---

## 步驟 6：用 nvm 安裝 Node.js

```powershell
nvm install lts
nvm use lts
node -v
npm -v
```

| 指令 | 作用 |
|---|---|
| `nvm install lts` | 下載最新的 **LTS**（長期支援）版 Node.js |
| `nvm use lts` | 切換成這個版本（把 `NVM_SYMLINK` 捷徑指過去） |
| `node -v` | 顯示 Node 版本 → 有版本號就成功 |
| `npm -v` | npm 跟著 Node 一起裝好 |

**LTS 是什麼**：Node 偶數版（20、22、24…）會進入「長期支援」，維護約 3 年，最穩定，上課和正式專案都選它。奇數版是新功能嘗鮮版，壽命短。

> [!info] 我的實際結果
> - Quartz 專案用 **Node.js v22.22.0**（搭配 npm 10.9.4），詳見 [[labs/Lab02-study-blog建立]]。
> - 我先用 `nvm install lts` 裝了 LTS 版，但 Quartz 的 `.node-version` 指定 v22.22.0，所以又裝了這個版本。兩個版本並存，用 `nvm use` 切換。

> [!warning] 專案指定的版本和已安裝的不同
> 進到 Quartz 資料夾執行 `npm i` 時出現：
> ```
> Node.js v22.22.0 is not installed or cannot be found.
> ```
> 原因是專案根目錄的 `.node-version` 寫著 `v22.22.0`，nvm 2.x 會自動讀取並嘗試切換。解法：
> ```powershell
> Get-Content .node-version
> nvm install 22.22.0
> nvm use 22.22.0
> ```

> [!warning] `nvm use` 出現權限錯誤
> 只有這一行用「以系統管理員身分執行」的 PowerShell 再跑一次。

---

## 步驟 7：確認 Git 設定還在

這台教室電腦可能被**還原**過（winget 突然不能用就是警訊），Git 設定可能一起不見了：

```powershell
git --version
git config --global --list
```

應該看到：
```
user.name=richrickya186-source
user.email=323104590+richrickya186-source@users.noreply.github.com
init.defaultbranch=main
core.quotepath=false
```

不見了就照 [[labs/Lab01-Obsidian部落格]] 步驟 5 重新設定（講義的「動作 02：在紀錄上簽名」就是這一步）。

---

## nvm 常用指令

| 指令 | 用途 |
|---|---|
| `nvm version` | nvm 自己的版本 |
| `nvm list` | 已安裝的 Node 版本（`*` 是正在用的） |
| `nvm list available` | 可以下載的版本 |
| `nvm install lts` / `nvm install 22` | 安裝 LTS / 指定大版本 |
| `nvm use 22` | 切換版本 |
| `nvm uninstall 20` | 移除某個版本 |
| `nvm --help` | 查看所有指令（v2 有新功能，以這裡為準） |

---

## 換環境時怎麼處理

### 先判斷你在哪種環境

| 要確認的事 | 怎麼查 |
|---|---|
| 作業系統 | Windows / macOS / Linux |
| CPU 架構 | Windows：`$env:PROCESSOR_ARCHITECTURE`；macOS / Linux：`uname -m`（`x86_64` 或 `arm64`/`aarch64`） |
| 有沒有管理員權限 | 能不能「以系統管理員身分執行」、安裝時會不會被擋 |
| 會不會被還原 | 教室電腦重開機後，昨天裝的軟體還在嗎？ |
| 網路限制 | 公司或學校網路可能要 proxy、擋特定網站 |

### Windows：依權限選安裝方式

| 情況 | 做法 |
|---|---|
| winget 能用 | `winget install --id <套件ID> -e --source winget` 最快 |
| winget 不能用（這次） | 官方網站或 GitHub Releases 下載安裝檔 |
| 沒有管理員權限 | 選 **per-user** 安裝（nvm 2.x 就是）；或用 **Scoop**（不需管理員的套件管理工具） |
| 只想要 Node、不切版本 | Node 官網的 LTS 安裝檔也可以，但**不要和 nvm 混用** |

### macOS

1. 先裝 **Homebrew**（macOS 的套件管理工具）。
2. Git：`brew install git`（或裝 Xcode Command Line Tools 時內建）。
3. nvm：用原版 **nvm-sh**，到 GitHub `nvm-sh/nvm` 的 README 複製最新的安裝指令（`curl ... | bash`），裝完重開終端機。
4. Node：`nvm install --lts` → `nvm use --lts`（注意 nvm-sh 是 `--lts`，nvm-windows 是 `lts`）。

### Linux（例如課程的 Ubuntu VM）

| 工具 | 指令 |
|---|---|
| Git | `sudo apt update && sudo apt install git` |
| nvm | 同 macOS，用 nvm-sh 的官方安裝指令 |
| Node | `nvm install --lts` |

> [!warning] Linux 不建議用 `apt install nodejs`
> 套件庫裡的 Node 版本通常很舊，裝出來可能跑不動新工具。

### 教室電腦會被還原

- 每次上課前跑一次「**環境檢查**」（見下方），缺什麼補什麼。
- 安裝檔和這份筆記放在雲端或隨身碟，重裝只要幾分鐘。
- 筆記一定要 `git push`：本機被還原，GitHub 上的版本還在，`git clone` 就拿得回來。
- 也可以用雲端開發環境（例如 GitHub Codespaces），不受教室電腦影響。

### 公司 / 學校網路有限制

| 症狀 | 可能原因 | 做法 |
|---|---|---|
| `nvm install` 下載失敗 | 擋 nodejs.org 或需要 proxy | 問 IT proxy 位址；nvm 和 npm 都可以設定 proxy |
| `npm install` 很慢或逾時 | 同上 | `npm config set proxy http://代理位址:埠號` |
| GitHub 連不上 | 防火牆 | 問 IT，或改用手機網路測試是不是網路問題 |

### 專案要求特定 Node 版本

- 專案根目錄常有 **`.nvmrc`** 檔（裡面寫例如 `22`），代表專案指定的版本。
- nvm-sh：在該資料夾打 `nvm use` 就會讀取它；nvm-windows 2.x：也會自動讀取專案的 `.node-version`，指定的版本沒裝就會報錯（我在 Quartz 遇到過，見 [[labs/Lab02-study-blog建立]]），先 `nvm install` 該版本。
- 想和 GitHub Actions 一致，就用 workflow 裡 `node-version` 寫的版本。

---

## 環境檢查（每次換電腦先跑一次）

```powershell
git --version
git config --global --list
nvm version
nvm list
node -v
npm -v
$env:PROCESSOR_ARCHITECTURE
```

## 版本衝突排查

`node -v` 版本不對、或裝了卻說找不到時：

```powershell
where.exe node
Get-Command node | Select-Object Source
```

會列出系統實際用的是哪個 `node.exe`。如果出現 `C:\Program Files\nodejs\` 而不是 nvm 的路徑，代表電腦上另外裝了官方 Node，要先解除安裝。

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| `winget` 無法辨識 | 管理員視窗找不到 per-user 的 winget；或這個帳號不能用 winget | 改用官方安裝檔 |
| `nvm` 無法辨識 | 安裝沒完成，或 PowerShell 沒完全重開 | 把安裝視窗按到 Finish，關掉所有終端機重開 |
| 下載頁找不到 nvm | 官方 repo 搬家了 | 新位置 `github.com/nvm-windows/nvm` |
| 同時有 nvm 和 Node 安裝檔 | — | 只用 nvm，刪掉 Node 安裝檔 |
| `Node.js v22.22.0 is not installed` | 專案的 `.node-version` 指定了沒安裝的版本 | `nvm install 22.22.0` → `nvm use 22.22.0` |

## 相關
- [[labs/Lab01-Obsidian部落格]]：Git 安裝與設定、第一次部署
- [[concepts/DevOps]]、[[concepts/GitHub-Actions]]、[[concepts/靜態網站產生器]]
