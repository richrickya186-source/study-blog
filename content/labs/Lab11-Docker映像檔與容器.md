---
title: Lab11 從外部取用現成的映像檔，了解容器的經典指令（Docker 講義 1-1）
date: 2026-12-17
tags: [docker, container, image, codespaces, lab]
type: lab
course: docker
created: 2026-12-17
updated: 2026-12-17
---

照老師的 Docker 講義《從拉取到交付：容器指令講義》單元一 1-1（動作 01～07）：在 GitHub Codespaces 開一台雲端開發機，**不在電腦上裝 Node**，直接從 Docker Hub 把打包好的 Node 環境拉下來、跑出容器、盤點映像檔和容器，用完再收掉。

> [!info] 成果
> - 從範本 `cxcxc-io/docker-study-blog` 建立自己的倉庫 `richrickya186-source/docker-study-blog`，開 Codespace
> - Docker 29.9.2，Client、Server 兩段都正常
> - 拉下 `node:22-slim`（解壓後 329MB），用它跑出容器印出 `v22.24.0`
> - 學會 `pull`、`images`、`run`、`ps`、`ps -a`、`rm` 六個指令

> [!note] 截圖
> 動作 02 是我自己 Codespace 終端機的畫面。動作 01、03～07 是 Claude 在同一台 Codespace 另開視窗重跑一次截的，所以：動作 03 顯示 `Image is up to date`（第一次拉是一行行 `Pull complete`）；容器名稱是 `wonderful_feynman`（我自己跑的那次叫 `optimistic_dhawan`）。

## 本節流程

```
01 範本建倉庫 → 開 Codespace
02 docker version          確認 Docker 能用
03 docker pull node:22-slim  拉映像檔
04 docker images           看有哪些映像檔
05 docker run node:22-slim node -v   跑出容器
06 docker ps / ps -a       看容器狀態
07 docker rm 編號前幾碼      刪掉用完的容器
```

## 核心觀念：映像檔 vs 容器

| | 映像檔 image | 容器 container |
|---|---|---|
| 比喻 | 食譜、模具 | 照食譜做出來的菜 |
| 狀態 | 唯讀，放著不會動 | 真的在跑（或跑完停著） |
| 數量 | 一個 | 同一個映像檔可以做出很多個 |
| 看清單 | `docker images` | `docker ps -a` |
| 刪除 | `docker rmi`（之後會學） | `docker rm` |

---

## 動作 01：打開練習環境

1. 打開範本倉庫 **https://github.com/cxcxc-io/docker-study-blog**
2. **Use this template** → **Create a new repository**
3. 建立頁面的設定：

| 欄位 | 設定 |
|---|---|
| Include all branches | **不勾**，只需要 main |
| Owner | 自己的帳號 |
| Repository name | `docker-study-blog` |
| Public / Private | Public |

4. 自己的倉庫 → **Code** → **Codespaces** → **Create codespace on main**
5. 問要不要信任資料夾作者 → **信任資料夾並繼續**

![從範本建好的自己的倉庫](../attachments/lab11/01-repo-created.png)

> [!tip] 為什麼用 Use this template，不用 Fork？
> 範本建出來的是**全新、完全屬於自己**的倉庫，不會跟原本的倉庫連在一起。

> [!note] Codespace 是什麼
> GitHub 在雲端開的一台 Linux 開發機，裝好 VS Code 和 Docker，瀏覽器裡就能用。下方終端機不見時按 **Ctrl + `** 叫出來。

## 動作 02：確認 Docker 可以用

```bash
docker version
```

![Client 和 Server 都有版本號](../attachments/lab11/02-docker-version.png)

| 段落 | 是什麼 |
|---|---|
| **Client** | 我打的 `docker` 指令，負責把要求送出去 |
| **Server**（Docker Engine / daemon） | 真正在背景拉映像檔、跑容器的服務 |

Docker 是**主從架構**：每打一個 `docker xxx`，都是 Client 把要求傳給 Server 執行。**兩段都有版本號**才代表兩邊都正常、連得上。

> [!warning] Server 出現 Cannot connect to the Docker daemon
> Docker 還沒啟動完成，Codespace 剛開好時偶爾會這樣，等 10～20 秒再打一次。

## 動作 03：把打包好的 Node 環境拉下來

```bash
docker pull node:22-slim
```

![拉映像檔（第二次拉顯示 up to date）](../attachments/lab11/03-docker-pull.png)

| 部分 | 意思 |
|---|---|
| `docker pull` | 從映像倉庫**下載**映像檔 |
| `node` | 映像檔名稱 |
| `:22-slim` | **標籤 tag**：Node 22 精簡版 |
| 沒寫網址 | 預設去 **Docker Hub** 找（`docker.io/library/node:22-slim`） |

第一次拉會看到一行行 `Pull complete`，最後 `Status: Downloaded newer image for node:22-slim`。已經拉過再拉，會顯示 `Image is up to date`，不會重複下載。

> [!note] 為什麼有好幾行 Pull complete？
> 映像檔是**一層一層（layer）**疊起來的：最底層是精簡 Linux，上面放 Node，再上面放設定。每一行就是下載其中一層。這個分層設計是 3-2「建置快取」的基礎。

> [!tip] 標籤要寫清楚
> 不寫標籤會抓 `:latest`（最新版）。實務上**明確寫版本**，大家拿到的環境才一致。

## 動作 04：看主機上有哪些映像檔

```bash
docker images
```

![新版 docker images 的欄位](../attachments/lab11/04-docker-images.png)

我的 Docker 是 **29 版**，顯示格式跟講義（舊版）不一樣：

| 新版欄位 | 舊版／講義 | 意思 |
|---|---|---|
| **IMAGE** `node:22-slim` | REPOSITORY + TAG | 名稱和標籤合在一起，用 `:` 隔開 |
| **ID** `bb1bfa8eeb0e` | IMAGE ID | 映像檔編號，之後打**前幾碼**就夠 |
| **DISK USAGE** `329MB` | SIZE | **解壓縮後**實際佔的硬碟空間 |
| **CONTENT SIZE** `82.6MB` | （沒有） | **壓縮後**的大小，約等於下載量 |
| **EXTRA** | （沒有） | 狀態標記，`U` = In Use（有容器正在用） |

Docker Hub 上的映像層是壓縮的（82.6MB），下載快；拉到主機要**解壓縮**才能用（329MB）。

> [!tip] 想看舊版格式（含 CREATED）
> ```bash
> docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.ID}}\t{{.CreatedSince}}\t{{.Size}}"
> ```
> CREATED 是**官方打包的時間**，不是我下載的時間。

📝 node:22-slim 解壓後 **329MB**，3-2 比大小時會用到。

## 動作 05：用映像檔跑一個容器

```bash
docker run node:22-slim node -v
```

![容器印出 v22.24.0 就結束](../attachments/lab11/05-docker-run-node-v.png)

```
docker run node:22-slim   node -v
└─── 用這包做出並啟動容器 ───┘ └ 容器裡要做的事 ┘
```

- 主機不用裝 Node 22，**容器裡有**：環境都包在映像檔裡
- **容器的生命跟它要執行的指令綁在一起**：`node -v` 印完，容器就結束，不會一直佔資源

## 動作 06：看容器的狀態

```bash
docker ps
docker ps -a
```

![ps 是空的，ps -a 看得到 Exited 的容器](../attachments/lab11/06-docker-ps.png)

| 指令 | 列出什麼 | 結果 |
|---|---|---|
| `docker ps` | **正在跑**的容器 | 空的，剛剛那個已經結束 |
| `docker ps -a` | **全部**容器（-a = all） | 看得到剛剛那個 |

| 欄位 | 意思 |
|---|---|
| CONTAINER ID | 容器編號，刪除時用 |
| IMAGE | 用哪個映像檔做的 |
| STATUS | `Exited (0)` = 已結束，**0 代表正常結束** |
| NAMES | 沒取名時 Docker 隨機取：**形容詞_科學家**，例如 `optimistic_dhawan`（Satish Dhawan，印度航太工程師）、`wonderful_feynman` |

> [!note] Exited 的容器
> 不吃 CPU、記憶體，但**還佔著一點硬碟、留在清單上**。每跑一次留一個，主機會越堆越亂。

## 動作 07：刪掉用完的容器

```bash
docker ps -a
docker rm 62f6        # 換成自己清單上的編號前幾碼
docker ps -a
```

![rm 印出編號，清單只剩標題](../attachments/lab11/07-docker-rm.png)

- `rm` 成功會**印出你打的編號**，再看清單那一列就不見了
- **前幾碼就夠**：只要不跟其他容器撞到；也可以用名字刪：`docker rm wonderful_feynman`
- **刪的是容器，映像檔還在**：`docker images` 還看得到 node:22-slim，隨時可以再跑
- `rm` 只能刪**已停止**的容器，正在跑的要加 `-f`（2-2 會用到）

---

## 指令速查

| 指令 | 用途 |
|---|---|
| `docker version` | 看 Client / Server 版本，確認 Docker 能用 |
| `docker pull 名稱:標籤` | 下載映像檔 |
| `docker images` | 列出映像檔 |
| `docker run 映像檔 指令` | 用映像檔跑出容器，執行指令 |
| `docker ps` | 列出正在跑的容器 |
| `docker ps -a` | 列出全部容器（含已結束） |
| `docker rm 編號或名字` | 刪除已停止的容器 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| 不知道範本倉庫在哪 | 講義只寫名稱 docker-study-blog | GitHub 搜尋，找到 `cxcxc-io/docker-study-blog`（說明：Docker 課程練習用範本：Quartz 學習部落格） |
| `docker images` 欄位跟講義不一樣 | Docker 29 改了預設顯示格式 | 對照新舊欄位；或用 `--format` 印出舊格式 |
| 終端機沒出現 | 面板被關掉 | Ctrl + ` |

## 相關
- 下一節：Lab12 讓別人用瀏覽器看到容器裡的網站（Docker 講義 1-2）
- [[labs/Lab02-study-blog建立]]：同一套 Quartz 部落格，當時是在自己電腦裝 Node 跑
- [[concepts/DevOps]]、[[concepts/CI-CD]]
