---
title: Lab21 讓多個服務彼此找到對方：compose.cxcxc.yaml 與健康檢查（Docker 單元五 5-3）
date: 2026-12-18
tags: [docker, docker-compose, network, healthz, monitoring, lab]
type: lab
course: docker
created: 2026-12-18
updated: 2026-12-18
---

照 Docker 單元五 5-3（動作 45～50）：把網站 **cxcxc-web** 和每 10 秒檢查一次的 **cxcxc-checker** 寫進同一份 `compose.cxcxc.yaml`，一起開、一起收。先故意把檢查網址寫成 `localhost:8080`，紀錄全是 `000`（假警報）；改成服務名字 `http://cxcxc-web/healthz` 變 `200`；再停掉網站，checker 十幾秒內就回報 `000`，恢復後又回到 `200`。**單元五 41～50 全部完成。**

> [!info] 成果
> - 一份編排檔兩個服務：`name: cxcxc`、`container_name`、`build`（context + dockerfile）、`image`、`command`
> - `localhost:8080` → 000；`cxcxc-web` → 200
> - stop／start 單一服務：200 ×8 → 000 ×8 → 200 ×5
> - `down` 收掉兩個容器和 `cxcxc_default`，寫作版 compose.yaml 不受影響

> [!note] 截圖
> 全部是我自己 Codespace 的畫面。

## 本節流程

```
45 docker rm -f cxcxc-web → 新增 compose.cxcxc.yaml（網址故意寫 localhost:8080）
46 compose -f compose.cxcxc.yaml up -d → ps
47 logs cxcxc-checker → 全是 000（假警報）
48 網址改 http://cxcxc-web/healthz → up -d → logs 200 → docker network ls
49 stop cxcxc-web → 000 → start cxcxc-web → 200
50 compose -f compose.cxcxc.yaml down → docker ps -a
```

---

## 動作 45：寫一份放兩個服務的編排檔

```bash
docker rm -f cxcxc-web      # 5-1 手動開的，不收會撞名
```

**`compose.cxcxc.yaml`**（寫作版 `compose.yaml` 不動）：

```yaml
name: cxcxc
services:
  cxcxc-web:
    container_name: cxcxc-web
    build:
      context: .
      dockerfile: web/Dockerfile
    ports:
      - "8080:80"
  cxcxc-checker:
    container_name: cxcxc-checker
    image: curlimages/curl
    command: sh -c 'while true; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/healthz; sleep 10; done'
```

| 欄位 | 意思 | 等於 |
|---|---|---|
| `name: cxcxc` | 專案名稱，網路叫 `cxcxc_default` | |
| `container_name` | 容器直接叫這個名字，不是 `cxcxc-cxcxc-web-1` | `--name` |
| `build.context: .` | 材料 | build 最後的 `.` |
| `build.dockerfile` | 用哪份說明書 | `-f web/Dockerfile` |
| `image: curlimages/curl` | 直接用現成映像檔，不建置 | |
| `command` | 容器啟動後一直做的事，蓋掉原本 CMD | |
| `ports` | 主機門接容器門 | `-p` |

```
sh -c '  while true; do
           curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/healthz
           sleep 10
         done'
```
每 10 秒敲一次 `/healthz`，只印狀態碼：`200` 成功、`000` 根本連不上。網址**故意先寫 localhost:8080**。

## 動作 46：照編排檔一起開起來

```bash
docker compose -f compose.cxcxc.yaml up -d
docker compose -f compose.cxcxc.yaml ps
```

`-f` 指定用哪份編排檔；**不加就會用寫作版 compose.yaml**，之後每個指令都要加。

![兩個服務都 Up；checker 沒有 PORTS](../attachments/lab21/02-compose-ps.png)

| 容器 | IMAGE | 來源 |
|---|---|---|
| cxcxc-checker | `curlimages/curl` | `image:` 現成的 |
| cxcxc-web | `cxcxc-cxcxc-web` | `build:` 自建，自動取名「專案名-服務名」 |

checker 沒有 PORTS：它只往外敲網站，不用讓別人連進來。

## 動作 47：看檢查服務的紀錄

```bash
docker compose -f compose.cxcxc.yaml logs cxcxc-checker
```

![全是 000](../attachments/lab21/03-logs-000.png)

**全是 000，連續 11 輪（約 110 秒）回報連不上，但網站一直好好的。**

| 誰打 `localhost:8080/healthz` | 結果 |
|---|---|
| Codespace 終端機 | 主機的 8080 → 網站，`ok` |
| checker 容器裡 | localhost = checker 自己，裡面沒網站 → `000` |

> [!warning] 假警報最誤事
> 網站好好的、監控一直說掛了，真掛的時候反而沒人信。見 [[labs/Lab20-多個服務的地圖]] 的 localhost 陷阱。

## 動作 48：改用服務名字找網站

`command` 裡 `http://localhost:8080/healthz` → **`http://cxcxc-web/healthz`**：

| 改動 | 原因 |
|---|---|
| `localhost` → `cxcxc-web` | 服務名字，Docker 在 `cxcxc_default` 找到網站容器 |
| 拿掉 `:8080` | 容器之間不走主機的門，直接連容器自己的 80（http 預設，可省略） |

```bash
docker compose -f compose.cxcxc.yaml up -d
docker compose -f compose.cxcxc.yaml logs cxcxc-checker
docker network ls
```

![web Running、checker Started；200；cxcxc_default](../attachments/lab21/04-fixed-200-network.png)

| 看到 | 意思 |
|---|---|
| `cxcxc-web Running`、`cxcxc-checker Started` | 再 up 一次，**只重開改到的服務**，網站沒中斷 |
| logs 只有一行 `200` | checker 被重建，logs 只印現在這個容器的紀錄，舊的 000 跟舊容器一起刪了 |

| `docker network ls` | 是什麼 |
|---|---|
| `bridge` | 內建預設網路，`docker run` 開的容器都在這 |
| **`cxcxc_default`** | compose 為 cxcxc 建的，兩個服務都在這 |
| `host` | 直接用主機網路 |
| `none` | 不接網路 |

> [!tip] 用名字互找是自訂網路才有的
> compose 建的網路可以用服務名字找對方；預設的 `bridge` 不行。所以「同一份編排檔」是關鍵。

## 動作 49：網站停掉，檢查服務馬上知道

```bash
docker compose -f compose.cxcxc.yaml stop cxcxc-web
# 等十幾秒
docker compose -f compose.cxcxc.yaml logs cxcxc-checker
docker compose -f compose.cxcxc.yaml start cxcxc-web
# 等十幾秒
docker compose -f compose.cxcxc.yaml logs cxcxc-checker
```

`stop`／`start` 後面接服務名字，**只動那一個**，checker 照樣跑。

![200 ×8 → 000 ×8 → 200 ×5](../attachments/lab21/05-stop-start-logs.png)

```
200 × 8   網站正常
000 × 8   stop：網站停了約 80 秒，checker 下一輪就發現
200 × 5   start：恢復，checker 也馬上看到
```

**網站一停，十幾秒內就看得出來，不用等同事發現。** 這就是監控最基本的樣子：定時敲健康檢查網址 → 記錄狀態 → 異常時通知人。

## 動作 50：一行收工

```bash
docker compose -f compose.cxcxc.yaml down
docker ps -a
```

![checker 10.2s、web 0.2s、網路一起刪掉](../attachments/lab21/06-compose-down.png)

**checker 要 10.2 秒**：`down` 先送停止訊號請容器自己收尾，checker 的 `while true` + `sleep 10` 不理訊號，Docker 等滿 10 秒寬限時間才強制停掉。web 的 nginx 會正常結束，只要 0.2 秒。

| | 寫作版 | cxcxc 這組 |
|---|---|---|
| 編排檔 | `compose.yaml` | `compose.cxcxc.yaml` |
| 指令 | `docker compose up -d` | `docker compose -f compose.cxcxc.yaml up -d` |
| 網路 | `docker-study-blog_default` | `cxcxc_default` |

---

## compose 語法速查（單元五）

| 欄位 | 寫法 |
|---|---|
| `name` | `name: cxcxc` |
| `services` | 底下列 cxcxc-web、cxcxc-checker |
| `container_name` | `container_name: cxcxc-web` |
| `build` | `context: .`、`dockerfile: web/Dockerfile` |
| `image` | `image: curlimages/curl` |
| `command` | `command: sh -c '...'` |
| `ports` | `- "8080:80"` |

| 指令 | 做什麼 |
|---|---|
| `docker compose -f 檔 up -d` | 背景一起開；改了再 up 只重開改到的 |
| `docker compose -f 檔 ps` | 列出這份編排檔的容器 |
| `docker compose -f 檔 logs 服務` | 只看某個服務的紀錄 |
| `docker compose -f 檔 stop／start 服務` | 只停／啟動某個服務 |
| `docker compose -f 檔 down` | 收掉全部容器和網路 |
| `docker network ls` | 列出網路 |

## 常見地雷

| 遇到 | 原因與解法 |
|---|---|
| compose 開的不是 cxcxc 這組 | 忘了 `-f compose.cxcxc.yaml` |
| 檢查紀錄一直是 000 | 網址寫成 localhost 或主機的 8080；要寫 `http://cxcxc-web/healthz` |
| 改了編排檔，紀錄還是舊的 | 存檔後再 `up -d`，等十幾秒再看 logs |
| docker run 說 cxcxc-web 已被用 | 前一個容器還在，`docker rm -f cxcxc-web` |

## 單元五回顧

| 節 | Lab | 學到的 |
|---|---|---|
| 5-1 | [[labs/Lab19-從零寫Dockerfile]] | 自己寫 Dockerfile：RUN nginx -t、EXPOSE、兩個 FROM |
| 5-2 | [[labs/Lab20-多個服務的地圖]] | 主機的門、compose 網路、localhost 陷阱、用名字找 |
| 5-3 | Lab21（本篇） | 多服務編排檔、健康檢查、假警報、單一服務 stop／start |

## 收尾：還沒 commit 的檔案

`web/default.conf`、`web/Dockerfile`、`compose.cxcxc.yaml`、`content/cloud-ai-big-picture.md`，加上單元一～四留下的 `.dockerignore`、`Dockerfile.site`、`compose.yaml` 和改過的第一篇文章。
