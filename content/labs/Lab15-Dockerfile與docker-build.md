---
title: Lab15 設定容器應用的打造規範：Dockerfile 與 docker build（Docker 講義 3-1）
date: 2026-12-17
tags: [docker, dockerfile, docker-build, quartz, multi-stage, lab]
type: lab
course: docker
created: 2026-12-17
updated: 2026-12-17
---

照 Docker 講義單元三 3-1（動作 19～21）：收掉練習用的 nginx，讀懂 Quartz 附的 **Dockerfile**，用 `docker build` 做出**自己的映像檔** `study-blog:v1`，再用它跑出小雲的部落格。

> [!info] 成果
> - 讀懂 Dockerfile：兩個 `FROM`（**multi-stage**）、`RUN`、`WORKDIR`、`COPY`、`COPY --from`、`CMD`
> - `docker build -t study-blog:v1 .` 建出第一個自己的映像檔
> - `docker run -d --name blog -p 8080:8080 study-blog:v1`，Quartz 在容器裡處理 4 篇文章、產生 167 個檔案，網站上線

> [!note] 截圖
> Dockerfile、logs 結尾和 docker ps 是我自己的畫面。logs 開頭（Started a Quartz server）和部落格首頁是 Claude 開同一台 Codespace 截的。`docker build` 的輸出已經捲出畫面，沒有截到。

## 本節流程

```
19 docker rm -f web → rm -rf site → cat Dockerfile   讓出 8080、讀說明書
20 docker build -t study-blog:v1 .                   照說明書建映像檔
21 docker run -d --name blog -p 8080:8080 study-blog:v1 → logs -f   跑部落格
```

---

## 動作 19：收掉練習用的 nginx，打開 Dockerfile

```bash
docker rm -f web
rm -rf site
cat Dockerfile
```

| 指令 | 意思 |
|---|---|
| `docker rm -f web` | 刪 nginx 容器，**8080 讓出來** |
| `rm -rf site` | 刪主機的 site 資料夾：`-r` 連內容、`-f` 不問 |
| `cat Dockerfile` | 印出 Dockerfile |

> [!warning] rm -rf 要小心
> 不進資源回收筒、不會問。按 Enter 前先看一眼，多一個空格（`rm -rf site /`）都可能出大事。

> [!note] 兩種 rm
> `docker rm` 刪**容器**；Linux 的 `rm` 刪**主機上的檔案**。

![Quartz 附的 Dockerfile：兩個 FROM](../attachments/lab15/01-cat-dockerfile.png)

### Dockerfile 是什麼
「**怎麼做出這個映像檔的食譜**」：一行一步，從哪個環境開始、複製哪些檔案、裝什麼、最後跑什麼。

### 第一階段：準備材料（builder）

| 行 | 意思 |
|---|---|
| `FROM node:22-slim AS builder` | 從 Node 22 精簡版開始，**這個階段取名 builder** |
| `RUN apt-get update && apt-get install -y git && rm -rf /var/lib/apt/lists/*` | 裝 git（裝 Quartz 外掛要用），裝完刪套件清單讓映像檔小一點；`&&` 串成同一層 |
| `WORKDIR /usr/src/app` | 工作目錄，之後都在這裡做，像 `cd`（沒有會自動建） |
| `COPY package.json .` 等五行 | 從**主機**複製檔案進來；`*` = 有就複製、沒有不報錯 |
| `RUN npm install; npx quartz plugin install` | 裝所有套件、Quartz 外掛，最久的一步 |

這階段**只複製套件清單和 quartz 程式，還沒複製文章**：故意的，3-2 建置快取會說明。

### 第二階段：做出成品

| 行 | 意思 |
|---|---|
| `FROM node:22-slim` | **全新乾淨**的 Node 22 重新開始 |
| `WORKDIR /usr/src/app` | 工作目錄 |
| `COPY --from=builder /usr/src/app/ /usr/src/app/` | 從**第一階段**搬裝好套件的資料夾過來；git、apt 那些工具**不會跟來** |
| `COPY . .` | 整個專案（含 content 文章）複製進來 |
| `CMD ["npx", "quartz", "build", "--serve"]` | **容器啟動時**跑：建置部落格並開預覽伺服器（8080） |

| 指令 | 什麼時候執行 |
|---|---|
| `FROM`、`RUN`、`COPY`、`WORKDIR` | **建映像檔時**（`docker build`） |
| `CMD` | **容器啟動時**（`docker run`） |

> [!tip] multi-stage build
> 兩個 `FROM` 叫多階段建置：最後的映像檔只留第二階段的東西，建置工具留在第一階段。講義寫的是「一個 FROM」的簡化版，這份範本其實已經用了兩階段。動作 25 會自己寫一份。

## 動作 20：照 Dockerfile 建出映像檔

```bash
docker build -t study-blog:v1 .
```

| 部分 | 意思 |
|---|---|
| `docker build` | 照 Dockerfile 建映像檔 |
| `-t study-blog:v1` | tag：名稱 study-blog、標籤 v1 |
| **`.`** | **build context**：用目前資料夾當材料，`COPY` 從這裡拿檔案。**不能漏打** |

一步一步往下跑，每步標 `[builder 3/8]`、`[stage-1 2/4]`，對應 Dockerfile 的一行。第一次要幾分鐘，主要卡在 `npm install`。最後 `naming to docker.io/library/study-blog:v1` 就建好了。

## 動作 21：用自己的映像檔跑部落格

```bash
docker run -d --name blog -p 8080:8080 study-blog:v1
docker logs -f blog
```

| 部分 | 意思 |
|---|---|
| `--name blog` | 容器取名 blog |
| `-p 8080:8080` | 主機 8080 → 容器 **8080**（Quartz 聽 8080，不是 nginx 的 80） |
| `study-blog:v1` | **自己建的**映像檔 |
| `logs -f` | **follow**：持續追蹤，有新訊息一直印 |

![Quartz 在容器裡建置完成，開始提供網站](../attachments/lab15/03-logs-server-started.png)

| 紀錄 | 意思 |
|---|---|
| `Quartz v5.5.0` | Quartz 版本 |
| `Found 4 input files from content` | content 裡找到 4 個 Markdown 檔（首頁和三篇文章） |
| `Emitted 167 files to public` | 產生 167 個網站檔案 |
| `Started a Quartz server listening at http://localhost:8080` | **網站準備好了** |
| `[200] /`、`[200] /static/...` | 每個網頁、CSS、JS 的請求，200 成功 |

![Ctrl+C 離開紀錄，blog 還是 Up](../attachments/lab15/04-logs-tail-ps.png)

最後三行 `[200] /%E7%AC%AC...` 是**中文網址被編碼**後的樣子，就是三篇文章的網址。`^C` 是我按了 Ctrl+C。

> [!note] Ctrl+C 只停止「看」
> `logs -f` 是在旁邊看，Ctrl+C 結束的是「看」，**容器照樣跑**：`docker ps` 是 `Up About a minute`。

連接埠分頁開 8080：

![小雲的學習部落格，從自己的映像檔跑出來](../attachments/lab15/05-blog-home.png)

> [!tip] 主機 8080 被佔用
> 改 `-p 9090:8080`，從主機 9090 進來，容器裡還是 8080。

---

## Dockerfile 指令速查

| 指令 | 用途 |
|---|---|
| `FROM 映像檔 [AS 名字]` | 從哪個映像檔開始；可幫階段取名 |
| `RUN 指令` | 建置時執行（裝套件） |
| `WORKDIR 路徑` | 設定工作目錄 |
| `COPY 來源 目的地` | 從主機複製檔案進映像檔 |
| `COPY --from=階段 來源 目的地` | 從前一個階段複製 |
| `CMD ["程式", "參數"]` | 容器啟動時執行 |

## 指令速查

| 指令 | 用途 |
|---|---|
| `docker build -t 名稱:標籤 .` | 照 Dockerfile 建映像檔 |
| `docker logs -f 名字` | 持續追蹤紀錄（Ctrl+C 離開） |
| `rm -rf 資料夾` | 刪主機資料夾（小心） |

## 相關
- [[labs/Lab14-Docker掛載資料夾volume]]：Docker 講義 2-2，-v 掛載
- [[labs/Lab02-study-blog建立]]：同一套 Quartz，當時在自己電腦裝 Node 跑，現在全部包進映像檔
- 下一節：Lab16 映像檔的瘦身與加速（Docker 講義 3-2：快取、.dockerignore、多階段建置）
