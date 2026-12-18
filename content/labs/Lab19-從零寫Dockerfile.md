---
title: Lab19 從零寫出映像檔的打造規範：cxcxc-web（Docker 單元五 5-1）
date: 2026-12-18
tags: [docker, dockerfile, nginx, healthz, multi-stage, expose, lab]
type: lab
course: docker
created: 2026-12-18
updated: 2026-12-18
---

照 Docker 單元五附件《Dockerfile 與 compose 語法講義》5-1（動作 41～44）：小雲自己寫 Dockerfile，做出專門的網站服務 **cxcxc-web**。先用一個 FROM 放 nginx + 自己的設定 + 新文章，發現 nginx 不會轉 Markdown；再加第二個 FROM 用 Node 把部落格建好，只把成品搬進 nginx；最後回頭讀懂 Quartz 附的 Dockerfile，找出它少了 EXPOSE。

> [!info] 成果
> - `web/default.conf`：自動補 `.html`、`/healthz` 直接回 `ok`
> - v1（一個 FROM）：`/healthz` 回 ok，但文章是原封不動的 Markdown
> - v2（兩個 FROM）：`/cloud-ai-big-picture` 是排版好的網頁
> - Quartz 的 Dockerfile 沒寫 **EXPOSE**

> [!warning] 跟講義不同
> 講義動作 43 第一段用 `RUN npm ci`，跟 3-2 的 Dockerfile.site 一樣會因範本鎖定檔不同步而 `EUSAGE` 失敗（見 [[labs/Lab16-映像檔瘦身與建置快取]]）。直接改用修好的寫法：裝 git、`npm install; npx quartz plugin install`。

> [!note] 截圖
> 終端機是我自己的畫面；排版好的文章頁是 Claude 開同一個 8080 網址截的。

## 情境

同事每天手動打開首頁確認網站活著，花時間又會漏看。公司要：**讓程式自動確認網站活著**，新文章也要上線。5-1 先做網站服務 cxcxc-web，5-3 再加每 10 秒檢查一次的 cxcxc-checker。

## 本節流程

```
41 mkdir web → web/default.conf、content/cloud-ai-big-picture.md
42 web/Dockerfile（一個 FROM）→ build cxcxc-web:v1 → curl /healthz、文章
43 web/Dockerfile（兩個 FROM）→ build cxcxc-web:v2 → 瀏覽器看文章
44 cat Dockerfile，對照 Quartz 那份
```

---

## 動作 41：貼上網站設定和一篇新文章

```bash
mkdir web
```

**`web/default.conf`**：

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    location / {
        try_files $uri $uri.html $uri/ =404;
    }
    location = /healthz {
        return 200 "ok\n";
    }
}
```

| 設定 | 意思 | 為什麼 |
|---|---|---|
| `try_files $uri $uri.html ...` | 找不到檔案就補 `.html` 再找 | Quartz 網址不帶 `.html`，不補就 404 |
| `location = /healthz` | 不讀檔，直接回 200 和 `ok` | **健康檢查網址**：監控程式敲這裡，回 200 就是活著，回應快、不增加負擔 |

**`content/cloud-ai-big-picture.md`**：新文章（`---` 中間是標題、`##` 小標、`-` 條列；檔名英文、標題寫在文章裡）。

![web 有 default.conf；content 五個檔，index.md 也在](../attachments/lab19/01-ls-web-content.png)

## 動作 42：寫只有一個 FROM 的 Dockerfile

**`web/Dockerfile`**：

```dockerfile
FROM nginx:alpine
COPY web/default.conf /etc/nginx/conf.d/default.conf
COPY content/cloud-ai-big-picture.md /usr/share/nginx/html/
RUN nginx -t
EXPOSE 80
```

| 行 | 意思 |
|---|---|
| `COPY web/default.conf ...` | 蓋掉 nginx 原廠設定 |
| `RUN nginx -t` | **建置時就檢查設定**，寫錯建置直接失敗，不會等到上線 |
| `EXPOSE 80` | **註明服務在哪個連接埠**，拿到映像檔的人不用猜 |

> [!tip] COPY 路徑從專案最外層算
> Dockerfile 放在 web 裡，但材料是指令最後的 `.`（專案最外層），所以寫 `web/default.conf`，不是 `default.conf`。

```bash
docker build -t cxcxc-web:v1 -f web/Dockerfile .
docker run -d --name cxcxc-web -p 8080:80 cxcxc-web:v1
curl localhost:8080/healthz
curl localhost:8080/cloud-ai-big-picture.md
```

![healthz 回 ok；文章原封不動](../attachments/lab19/02-v1-healthz-md.png)

| 測試 | 結果 |
|---|---|
| `/healthz` | `ok` ✅ |
| `/cloud-ai-big-picture.md` | `---`、`##`、`-` 原封不動：**nginx 只照原樣送檔案，不會轉 Markdown** |

最後一行提示字元黏在文章後面，是因為文章結尾沒有換行。`docker run` 後太快 curl 會 `Connection reset`，等一兩秒。

## 動作 43：加上第二個 FROM，把部落格建好再放進來

```bash
docker rm -f cxcxc-web
```

**`web/Dockerfile`**（修過的版本）：

```dockerfile
FROM node:22-slim AS build
RUN apt-get update && apt-get install -y git && rm -rf /var/lib/apt/lists/*
WORKDIR /usr/src/app
COPY package.json package-lock.json* .npmrc* quartz.lock.json* ./
COPY quartz/ ./quartz/
RUN npm install; npx quartz plugin install
COPY . .
RUN npx quartz build

FROM nginx:alpine
COPY web/default.conf /etc/nginx/conf.d/default.conf
COPY --from=build /usr/src/app/public /usr/share/nginx/html
RUN nginx -t
EXPOSE 80
```

| 段落 | 改動 |
|---|---|
| 第一段（新加） | 用 Node 把所有文章建成網頁（`public`） |
| 第二段 | 拿掉「複製 .md」，改成 `COPY --from=build` 只搬建好的網頁 |

| 跟講義不同 | 原因 |
|---|---|
| 加 `RUN apt-get ... git` | 裝 Quartz 外掛要 git |
| COPY 多帶 `.npmrc*`、`quartz.lock.json*`、`quartz/` | 原本的 Dockerfile 安裝前也複製這些 |
| `npm ci` → `npm install; npx quartz plugin install` | 範本鎖定檔不同步，npm ci 會拒絕 |

```bash
docker build -t cxcxc-web:v2 -f web/Dockerfile .
docker run -d --name cxcxc-web -p 8080:80 cxcxc-web:v2
curl localhost:8080/healthz
```

![第一段裝套件全部 CACHED，COPY . . 之後重做](../attachments/lab19/03-build-v2.png)

| 步驟 | 狀態 | 原因 |
|---|---|---|
| `build 2/8`～`6/8` | CACHED | 跟 3-2 的 Dockerfile.site 第一段一樣 |
| `stage-1 2/4` COPY default.conf | CACHED | v1 做過 |
| `build 7/8` COPY . . 之後 | 重做 | 多了新文章、web 資料夾 |
| `transferring context: 17.18MB` | | .dockerignore 擋掉 node_modules |

![8080/cloud-ai-big-picture：排版好的網頁，網址不帶 .html 也打得開](../attachments/lab19/04-article-rendered.png)

| | v1 | v2 |
|---|---|---|
| 放進去的 | 原始 .md | Quartz 建好的網頁 |
| 打開文章 | Markdown 原文 | 排版好的網頁 |
| 映像檔裡有 Node | 沒有 | 沒有（只在第一段用） |

看到 nginx 歡迎頁是瀏覽器舊頁面，Ctrl+Shift+R。

## 動作 44：回頭讀懂 Quartz 附的 Dockerfile

```bash
cat Dockerfile
```

| 比較 | Quartz 的 Dockerfile | web/Dockerfile |
|---|---|---|
| FROM | 兩個 | 兩個 |
| 第一段 | 裝 git、npm install、外掛 | 一樣 |
| 第二段起點 | node:22-slim | nginx:alpine |
| 第二段內容 | 整包專案 + 套件 | 只有 public |
| CMD | `npx quartz build --serve` | 不用寫，nginx 映像檔本來就有 |
| **EXPOSE** | **沒寫** | `EXPOSE 80` |
| 用途 | 寫作版 | 正式上線 |

> [!tip] 讀懂別人的 Dockerfile，判斷少了什麼
> Quartz 那份沒寫 EXPOSE：能跑，但別人得猜 `-p` 右邊接幾號。交接建議：補上 `EXPOSE 8080`。

---

## Dockerfile 語法速查（單元五）

| 語法 | 專案需要什麼 | 寫法 |
|---|---|---|
| `FROM` | 從現成映像檔開始 | `FROM nginx:alpine` |
| `COPY` | 放進設定、文章 | `COPY web/default.conf /etc/nginx/conf.d/default.conf` |
| `RUN` | 建置時執行；設定錯就建置失敗 | `RUN nginx -t` |
| `EXPOSE` | 註明服務的連接埠 | `EXPOSE 80` |
| `WORKDIR` | 之後都在這個資料夾做 | `WORKDIR /usr/src/app` |
| `AS 名稱` | 兩段時幫這段取名 | `FROM node:22-slim AS build` |
| `COPY --from` | 只從建置那段搬成品 | `COPY --from=build /usr/src/app/public /usr/share/nginx/html` |
| `CMD` | 容器啟動時跑的指令 | nginx 本來就有，不用寫 |

```bash
docker build -t cxcxc-web:v2 -f web/Dockerfile .
#           └ 名稱:標籤 ┘ └ 用哪份說明書 ┘ └ 材料（專案最外層）
```

## 相關
- [[labs/Lab16-映像檔瘦身與建置快取]]：npm ci EUSAGE、Dockerfile.site
- [[labs/Lab15-Dockerfile與docker-build]]：第一次讀 Quartz 的 Dockerfile
- 下一節：Lab20 多個服務的地圖（5-2）
