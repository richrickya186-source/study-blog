---
title: Lab22 開好練習網站，看懂它哪裡可以被監控（Prometheus 講義 1-1）
date: 2026-12-18
tags: [prometheus, monitoring, docker-compose, nginx, codespaces, lab]
type: lab
course: prometheus
created: 2026-12-18
updated: 2026-12-18
---

照「雲端必備技能－服務監控的主流路線：Prometheus」跟著打講義 1-1（動作 01～04）：用範本 `cxcxc-io/cxcxc-monitoring-lab` 建自己的 repo、開 Codespace，讀懂 `compose.yaml`，一行 `docker compose up -d` 把公司網站 **cxcxc-web**（nginx）開起來，再從訪客的角度打開 8080 確認看得到首頁。這一節還沒有監控，是先把「要被監控的東西」準備好。

> [!info] 成果
> - 自己的 repo `richrickya186-source/cxcxc-monitoring-lab`，Codespace 開好，看得到 `compose.yaml`、`web`、`prometheus`、`solution`
> - `docker compose up -d` → `cxcxc-cxcxc-web-1` **Up**，PORTS `8080->80`
> - 連接埠分頁 8080 → 瀏覽器看到「cxcxc 雲育鏈」首頁

> [!note] 截圖
> 動作 01 的 Codespace 畫面和動作 03 的終端機是我自己的畫面。範本 repo、信任對話框、compose.yaml、連接埠分頁和首頁，是 Claude 在內建瀏覽器開**同一台 Codespace** 截的，沒有動到容器。

## 整門課要做出來的東西

```
cxcxc-web（nginx，8080 給訪客）
   │  狀態頁 8081/stub_status
   ▼
cxcxc-exporter（轉成 9113/metrics）
   │  每 5 秒抓一次
   ▼
cxcxc-prometheus（9090：查詢、畫圖、告警規則）
```

| 單元 | 做什麼 | 動作 |
|---|---|---|
| 一 | 網站開起來、讓它報出狀態、轉成 Prometheus 格式 | 01～10 |
| 二 | Prometheus 每 5 秒抓、用 PromQL 查和畫圖 | 11～19 |
| 三 | 網站掛了、流量暴增時自動告警 | 20～29 |

**1-1 是第一步：先讓網站跑起來。**

## 本節流程

```
01 Use this template 建 repo → Create codespace → 信任資料夾
02 讀 compose.yaml（不用打字）
03 docker compose up -d → docker compose ps
04 連接埠分頁 8080 → 以瀏覽器開啟
```

---

## 動作 01：開一個大家都一樣的演練環境

網站正式上線前，團隊先找個地方把網站和監控整套演練一遍；每個人環境一模一樣，出問題才能互相對照。

1. 到 `github.com/cxcxc-io/cxcxc-monitoring-lab`，按 **Use this template → Create a new repository**
2. Owner 選自己，Repository name 打 `cxcxc-monitoring-lab`，**Create repository**
3. 新 repo 按 **Code → Codespaces → Create codespace on main**
4. 跳出「您是否信任此資料夾中檔案的作者？」→ **信任資料夾並繼續**

![範本 repo，右上角 Use this template](../attachments/lab22/01-template-repo.jpg)

![信任資料夾的對話框](../attachments/lab22/02-trust-dialog.jpg)

![Codespace 開好：prometheus、solution、web、compose.yaml](../attachments/lab22/03-codespace-ready.png)

| 資料夾/檔案 | 用途 |
|---|---|
| `compose.yaml` | 這組服務的編排檔，之後會一路加上 exporter、Prometheus |
| `web/` | nginx 設定 `default.conf` 和網頁 `html/` |
| `prometheus/` | 之後放 `prometheus.yml`、`alert-rules.yml` |
| `solution/` | 完整版答案，卡住時對照 |

> [!tip] Template 和 Fork 的差別
> Use this template 會建一個**全新、獨立**的 repo，沒有「fork 自別人」的關聯，push 只會到自己的 repo。和 [[labs/Lab11-Docker映像檔與容器|Lab11]] 一樣的開法。

## 動作 02：先搞清楚網站是怎麼被開起來的

要監控網站，先要知道三件事：**跑的是什麼、從哪個門對外、設定放哪裡**，都寫在 `compose.yaml`。這步只讀不打。

![compose.yaml 範本原本的內容](../attachments/lab22/04-compose-yaml.jpg)

```yaml
name: cxcxc                     # ① 專案名稱
services:
  cxcxc-web:                    # ② 服務名稱
    image: nginx:1.30.9-alpine  # ③ 映像檔與版本
    ports:
      - "8080:80"               # ④ 主機 8080 → 容器 80
    volumes:                    # ⑤ 把檔案掛進容器
      - ./web/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./web/html:/usr/share/nginx/html:ro
  # 之後會在這裡加上 cxcxc-exporter、cxcxc-prometheus
```

| # | 設定 | 意思 | 跟之後監控的關係 |
|---|---|---|---|
| ① | `name: cxcxc` | 容器、網路名稱都帶 cxcxc 前綴 | exporter、Prometheus 加進同一組，同一個網路裡**用名字就找得到**，不用查 IP |
| ② | `cxcxc-web` | 服務名稱 | exporter 之後用 `http://cxcxc-web:8081` 找網站 |
| ③ | `nginx:1.30.9-alpine` | 鎖定版本，alpine 是輕量版 | 出事查得到是哪一版 |
| ④ | `"8080:80"` | **左主機、右容器** | 1-2 會再開 `8081` 給監控讀狀態頁 |
| ⑤ | `volumes` + `:ro` | 設定檔留在自己手上，唯讀掛進去 | 改 `default.conf` **不用重做映像檔**，重啟就生效 |

> [!question] 自我測驗
> 把 `"8080:80"` 改成 `"3000:80"`，訪客要從哪個 port 連？nginx 要改設定嗎？
> **答：** 從 **3000** 連；nginx 不用改，容器裡還是聽 80。主機那側開哪個門，容器不會知道。

## 動作 03：讓網站真的跑起來

網站要先真的在跑，才有東西可以監控；開完要**確認它在跑**，不能只看指令有沒有報錯。

```bash
docker compose up -d
docker compose ps
```

| 指令 | 做什麼 |
|---|---|
| `docker compose up -d` | 照 compose.yaml 建網路、建容器、開起來；`-d` 背景跑，終端機還給你 |
| `docker compose ps` | 列出這個專案的容器與狀態 |

![up -d：Pulled、Created、Started；ps：Up、8080->80](../attachments/lab22/05-compose-up-ps.png)

| 看到 | 意思 |
|---|---|
| `Image nginx:1.30.9-alpine Pulled 4.6s` | 第一次下載映像檔 |
| `Network cxcxc_default Created` | compose 幫這組服務建的網路，名稱 = 專案名 + `_default` |
| `Container cxcxc-cxcxc-web-1 Started` | 容器名稱 = **專案名-服務名-編號** |
| STATUS `Up 6 seconds` | 真的在跑 |
| PORTS `0.0.0.0:8080->80/tcp, [::]:8080->80/tcp` | 主機所有 IPv4（`0.0.0.0`）和 IPv6（`[::]`）的 8080 都轉到容器 80，所以出現兩次 |

## 動作 04：從訪客的角度打開網站

容器 Up ≠ 訪客看得到。站在訪客的位置確認一次。

1. 右下角跳「連接埠 8080 上執行的應用程式可供使用」→ **以瀏覽器開啟**
2. 沒看到通知：下方 **連接埠** 分頁 → 8080 那一列 → **地球圖示**

![連接埠分頁只有 8080，可見度 Private](../attachments/lab22/06b-ports-crop.jpg)

![cxcxc 雲育鏈首頁](../attachments/lab22/07-cxcxc-homepage.jpg)

網址不是 `localhost:8080`，而是 `xxxx-8080.app.github.dev`：Codespace 是 GitHub 雲端的機器，GitHub 把它的 8080 轉到這個網址，瀏覽器才連得到。可見度 **Private**，只有登入自己帳號才看得到。

> [!tip] 連接埠分頁是監控路線的進度表
> 現在只有 **8080**；1-2 結束會有 8080、8081、9113；單元二再加 9090。

---

## 指令速查（1-1）

| 指令 | 做什麼 |
|---|---|
| `docker compose up -d` | 照 compose.yaml 背景開起來 |
| `docker compose ps` | 看這組服務的容器狀態 |

## 命名規則

| 東西 | 規則 | 例子 |
|---|---|---|
| 網路 | 專案名`_default` | `cxcxc_default` |
| 容器 | 專案名-服務名-編號 | `cxcxc-cxcxc-web-1` |
| Codespaces 轉發網址 | codespace 名-port.app.github.dev | `…-8080.app.github.dev` |

## 常見地雷

| 遇到 | 原因與解法 |
|---|---|
| `up -d` 說找不到 compose 檔 | 終端機不在 `/workspaces/cxcxc-monitoring-lab`，先 `cd` 過去 |
| 打開 8080 一直轉圈 | 先 `docker compose ps` 確認 STATUS 是 Up、PORTS 有 8080 |
| 網址是一長串不是 localhost | 正常，Codespaces 的連接埠轉發 |

## 下一步

1-2（動作 05～10）：nginx 多開 **8081 /stub_status** 狀態頁 → 加 **nginx-prometheus-exporter** 轉成 `/metrics` → 認得 `nginx_up` 和 `nginx_http_requests_total`。
