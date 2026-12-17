---
title: Lab16 映像檔的瘦身與加速：建置快取、.dockerignore、多階段建置（Docker 講義 3-2）
date: 2026-12-17
tags: [docker, dockerfile, build-cache, dockerignore, multi-stage, nginx, troubleshooting, lab]
type: lab
course: docker
created: 2026-12-17
updated: 2026-12-17
---

照 Docker 講義 3-2（動作 22～27）：找出 study-blog:v1 為什麼那麼大，利用**建置快取**讓改文章後的重建變快，用 **.dockerignore** 排除不該送給 Docker 的東西，再寫一份**只放網頁**的多階段 `Dockerfile.site`，做出正式版 study-blog:v2。過程中踩到三個坑，全部記錄下來。

> [!info] 成果
> - v1 **1.53GB / 371MB** → v2 **105MB / 29.4MB**，小了約 93%
> - 改一個字重建：10 步 `CACHED`，只有 `COPY . .` 重做
> - 寫作版（blog，8080，v1）和正式版（site，8081，v2）同時在跑

> [!warning] 踩到的三個坑
> 1. 講義的 `RUN npm ci` 失敗：範本的 package-lock.json 跟 package.json 不同步（`EUSAGE`）
> 2. 8081 顯示 Welcome to nginx：主機的 `content/index.md`（首頁）被誤刪
> 3. `docker build` 最後漏打 `.`，v2 沒有重建

> [!note] 截圖
> 大部分是我自己的畫面。排查時的 content 比對、git status、8081 成功畫面是 Claude 開同一台 Codespace 截的（只用查看指令）。

## 本節流程

```
22 docker images study-blog                    v1 有多大？
23 改一篇文章 → docker build -t study-blog:v1 .  看建置快取
24 新增 .dockerignore                           排除不該送的東西
25 新增 Dockerfile.site                         兩段：Node 建網站 → nginx 只放網頁
26 docker build -f Dockerfile.site -t study-blog:v2 . → images   比大小
27 docker run -d --name site -p 8081:80 study-blog:v2           跑正式版
```

---

## 動作 22：看這一包有多大

```bash
docker images study-blog
```

| 映像檔 | DISK USAGE（解壓） | CONTENT SIZE（下載量） |
|---|---|---|
| node:22-slim（動作 04） | 329MB | 82.6MB |
| **study-blog:v1** | **1.53GB** | **371MB** |

多出來的 1.2GB 幾乎都是 **node_modules**。同事只是要看網站，真正需要的只有 Quartz 建好的 HTML/CSS/JS（`Emitted 167 files to public`）。

## 動作 23：改一篇文章，再建置一次

改 `content/第一篇：Git 的六個動作.md` 一個字，存檔後：

```bash
docker build -t study-blog:v1 .
```

![10 步 CACHED，只有 COPY . . 重做](../attachments/lab16/02-build-cached.png)

**建置快取（build cache）**：Dockerfile **每一行是一層**。Docker 逐層檢查，指令和用到的檔案都沒變就拿上次的結果（`CACHED`）；**某一層變了，這層和後面所有層都重做**。

文章是在最後的 `COPY . .` 才複製進去，所以前面全部 CACHED，最久的 `npm install` 是 **0.0s**。

```
COPY package.json ...   ← 很少變 → 放前面
RUN npm install         ← 最久，能 CACHED 就省最多
COPY . .                ← 文章天天變 → 放最後
```

> [!tip] 越少變動放越前面，越常變動放越後面
> 反過來先 `COPY . .` 再 `npm install`，改一個字就要重跑 npm install。

但 `COPY . .` 還是花了 **17.8s**、`exporting to image` **29.1s**：主機的 `node_modules` 也被搬進去了。`load .dockerignore` 那行 `transferring context: 2B` 代表 .dockerignore 幾乎是空的。

## 動作 24：列出不該包進去的東西

新增最上層檔案 **`.dockerignore`**：

```
node_modules
public
.git
.quartz-cache
```

| 內容 | 為什麼不要 |
|---|---|
| `node_modules` | Dockerfile 會自己 npm install |
| `public` | 容器裡會自己建 |
| `.git` | 跑網站用不到 |
| `.quartz-cache` | 暫存檔 |

寫法跟 `.gitignore` 一樣：`.gitignore` 是不放進 Git，`.dockerignore` 是**不送給 Docker 當 build context**。

![.dockerignore、Dockerfile.site 放在最上層；U = 新檔，M = 改過](../attachments/lab16/03-explorer-new-files.png)

## 動作 25：寫只放網頁的正式版說明書

講義的 `Dockerfile.site`：

```dockerfile
FROM node:22-slim AS build
WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npx quartz build
FROM nginx:alpine
COPY --from=build /usr/src/app/public /usr/share/nginx/html
```

- 第一段（build）：用 Node 把網站建成 `public`
- 第二段：`nginx:alpine`（超小 Linux）只拿 `public`，放到 nginx 網頁資料夾
- 不用 `CMD`：nginx 映像檔本來就會在 80 送網頁

| 檔案 | 用途 | 內容 |
|---|---|---|
| `Dockerfile` | 寫作版 | Node + 套件 + 預覽伺服器（8080） |
| `Dockerfile.site` | 正式版 | nginx + 建好的網頁（80） |

## 動作 26：建置正式版，比大小

```bash
docker build -f Dockerfile.site -t study-blog:v2 .
docker images study-blog
```

`-f` 指定用哪份說明書，不寫預設找 `Dockerfile`。

### 坑 1：npm ci 失敗

![Docker 指出 Dockerfile.site 第 4 行 RUN npm ci 失敗](../attachments/lab16/04-build-v2-npm-ci-error.png)

畫面上一大串 `npm error [--global-style] ...` 是 npm 的**用法說明**，真正原因被擠到上面。用 grep 只挑錯誤行：

```bash
docker build -f Dockerfile.site -t study-blog:v2 . 2>&1 | grep -m 15 "npm error"
```

![EUSAGE：package.json 和 package-lock.json 不同步](../attachments/lab16/05-npm-ci-eusage.png)

| 訊息 | 意思 |
|---|---|
| `code EUSAGE` | 用法錯誤 |
| `npm ci can only install packages when your package.json and package-lock.json ... are in sync` | **npm ci 只能在兩個檔一致時安裝** |
| `Missing: shiki@4.6.1 from lock file` | package.json 要的套件鎖定檔裡沒有 |

| | `npm install` | `npm ci` |
|---|---|---|
| 鎖定檔對不上 | 自己補上，繼續裝 | **直接拒絕** |
| 適合 | 開發時 | 建置／CI（版本完全照鎖定檔） |

範本倉庫的 package-lock.json 本來就沒同步，不是我打錯。**修正**：第一段照抄原本 Dockerfile 確定能成功的步驟，第二段不動：

![修正後的 Dockerfile.site](../attachments/lab16/11-dockerfile-site-fixed.png)

| 改動 | 原因 |
|---|---|
| 加 `RUN apt-get ... git` | 裝 Quartz 外掛要 git |
| COPY 多帶 `.npmrc*`、`quartz.lock.json*`、`quartz/` | 原本 Dockerfile 安裝前也複製這些 |
| `npm ci` → `npm install; npx quartz plugin install` | 容忍鎖定檔不同步，並裝外掛 |
| 第二段不變 | 瘦身效果一樣 |

> [!tip] npm ci 還是好習慣
> 前提是先在主機 `npm install`、把更新後的 package-lock.json commit 進去。這次不改範本的鎖定檔。

![v1 1.53GB vs v2 105MB](../attachments/lab16/06-images-v1-v2.png)

| 映像檔 | DISK USAGE | CONTENT SIZE | 內容 |
|---|---|---|---|
| study-blog:v1 | 1.53GB | 371MB | Node + node_modules + 原始檔 |
| **study-blog:v2** | **105MB** | **29.4MB** | nginx + 建好的網頁 |
| 差距 | **-93%（約 1/15）** | **-92%（約 1/13）** | |

v1 的 EXTRA 沒有 `U`：動作 23 重建 v1 產生了新映像檔（`9d2646b8d243`），blog 容器還在用改文章前的舊 v1。

## 動作 27：跑正式版看看

```bash
docker run -d --name site -p 8081:80 study-blog:v2
```

主機 8080 給 blog 了，正式版用 **8081**；容器裡是 nginx，所以 **80**。

### 坑 2：8081 是 Welcome to nginx

![8081 顯示 nginx 歡迎頁，不是部落格](../attachments/lab16/07-site-8081-welcome.png)

排查（只用查看指令）：

![主機 content 只剩三篇，blog 容器裡有 index.md；site 的 index.html 是 896 bytes 的原廠頁](../attachments/lab16/08-content-compare.png)

![git status：deleted: content/index.md](../attachments/lab16/09-git-status-deleted.png)

| 檢查 | 結果 |
|---|---|
| site 的 `index.html` | 896 bytes = nginx 原廠歡迎頁 |
| blog 容器的 `content/` | 有 `index.md` + 三篇（05:36 第一次建 v1 時複製的） |
| 主機的 `content/` | **只剩三篇** |
| `git status` | **`deleted: content/index.md`**（約 15:17 被刪，動作 24 前後在檔案總管誤操作） |

原因鏈：首頁 `index.md` 不見 → Quartz 沒產生 `index.html` → `COPY --from` 是**合併**進 nginx 資料夾、不是取代 → nginx 原廠 `index.html` 留著被當首頁。

**修正**：

```bash
git restore content/index.md
ls content
```

`git restore` 從最後一次 commit 把檔案還原回來。

### 坑 3：漏打最後的點

重建時打成 `docker build -f Dockerfile.site -t study-blog:v2`，少了 `.`：

![requires 1 argument：少了 PATH](../attachments/lab16/10-build-missing-dot.png)

| 訊息 | 意思 |
|---|---|
| `'docker buildx build' requires 1 argument` | 少一個必填參數 |
| `Usage: ... [OPTIONS] PATH \| URL \| -` | 那個參數就是 **PATH**（build context） |

`-f`、`-t` 是選項，**最後的 `.` 才是必填的 PATH**。新版 Docker 的 build 交給 buildx（BuildKit）做，所以顯示 `docker buildx build`。

第一次修完 8081 還是 Welcome，就是因為 build 沒跑成功、**v2 的 ID 一直是 `40e579463e24`**。

> [!tip] 「明明修了怎麼還是一樣？」先看 image ID
> ID 沒變 = 映像檔沒換，容器怎麼重開都是舊內容。

補上點重建，v2 變成 **`52df543c5efb`**，再換掉 site 容器：

![v2 有新 ID](../attachments/lab16/12-images-v2-rebuilt.png)

```bash
docker build -f Dockerfile.site -t study-blog:v2 .
docker rm -f site
docker run -d --name site -p 8081:80 study-blog:v2
```

![8081 正式版：小雲的學習部落格](../attachments/lab16/13-site-8081-blog.png)

| 連接埠 | 容器 | 映像檔 | 用途 |
|---|---|---|---|
| 8080 | blog | study-blog:v1（舊） | 寫作版，Node 預覽 |
| 8081 | site | study-blog:v2 | 正式版，nginx 送成品 |

正式版是**建好的成品**，改文章不會自己更新，要重新 build。

---

## 指令速查

| 指令 | 用途 |
|---|---|
| `docker images 名稱` | 只列某個映像檔 |
| `docker build -f 檔名 -t 名稱:標籤 .` | 指定 Dockerfile 建置 |
| `指令 2>&1 \| grep -m 15 "關鍵字"` | 合併錯誤輸出，只挑前 15 行關鍵字 |
| `git restore 檔案` | 從最後一次 commit 還原檔案 |
| `docker rmi 名稱:標籤` | 刪映像檔（標籤） |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| `RUN npm ci` 失敗，EUSAGE | 範本 package-lock.json 與 package.json 不同步 | 第一段改成跟原本 Dockerfile 一樣：裝 git、`npm install; npx quartz plugin install` |
| 錯誤訊息被一大串用法說明擠掉 | npm 先印原因再印 usage | `2>&1 \| grep -m 15 "npm error"` |
| 8081 是 Welcome to nginx | 主機 `content/index.md` 被誤刪，沒有首頁；COPY 是合併 | `git restore content/index.md` 後重建 |
| 修完還是一樣 | build 漏打 `.`，v2 沒重建（ID 沒變） | 補上 `.`；先看 image ID 有沒有變 |

## 相關
- [[labs/Lab15-Dockerfile與docker-build]]：Docker 講義 3-1，原本的兩階段 Dockerfile
- [[labs/Lab03-追蹤修改與撤回]]：Git 的另一種撤回方式（revert）
- 下一節：Lab17 交付容器映像檔（Docker 講義 4-1：Docker Hub、tag、push）
