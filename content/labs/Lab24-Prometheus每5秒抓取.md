---
title: Lab24 讓 Prometheus 每 5 秒幫你記下網站狀態：prometheus.yml 與 Target health（Prometheus 講義 2-1）
date: 2026-12-18
tags: [prometheus, monitoring, scrape, docker-compose, lab]
type: lab
course: prometheus
created: 2026-12-18
updated: 2026-12-18
---

照 Prometheus 講義 2-1（動作 11～14）：在 `prometheus` 資料夾新增 **`prometheus.yml`**，寫好「每 5 秒抓一次、抓 `cxcxc-exporter:9113`」；再把 **Prometheus v3.5.0** 加進 compose，把整個資料夾掛到 `/etc/prometheus`。`up -d` 後三個服務都 Up，打開 9090 的 **Status → Target health** 看到 `cxcxc-web` **1 / 1 up**，整條監控路線接通。

> [!info] 成果
> - `prometheus/prometheus.yml`：`scrape_interval: 5s`、`job_name: cxcxc-web`、`targets: ["cxcxc-exporter:9113"]`
> - compose 加 `cxcxc-prometheus`（`9090:9090`、`./prometheus:/etc/prometheus:ro`）
> - `ps`：prometheus 32 秒前新建，web、exporter 沒重建，三個都 Up
> - Target health：Endpoint `http://cxcxc-exporter:9113/metrics`、State **UP**、Last scrape 604ms ago

> [!note] 截圖
> `ps` 和 Target health 是我自己的畫面。`prometheus.yml`、`compose.yaml` 的內容是 Claude 在內建瀏覽器開同一台 Codespace 截的，只開檔看，沒有改動。

## 這一節的流程

```
11 prometheus 資料夾右鍵 → 新增 prometheus.yml（抓誰、多久抓一次）
12 compose 加 cxcxc-prometheus（9090、掛載 ./prometheus）
13 up -d → ps（三個都 Up）
14 連接埠 9090 → Status → Target health → cxcxc-web 1/1 up
```

做完之後：

```
cxcxc-web ──8081──▶ cxcxc-exporter ──9113，每 5 秒──▶ cxcxc-prometheus（9090）
```

---

## 動作 11：把「要抓誰、多久抓一次」寫成設定檔

9113 只有「這一秒」的數字，重新整理舊的就沒了。要讓 Prometheus **定時去抓、連同時間存下來**，得先告訴它抓誰、多久抓一次。寫成文字檔，可以放進 Git、換機器一樣重建。

![prometheus.yml](../attachments/lab24/01-prometheus-yml.jpg)

```yaml
global:
  scrape_interval: 5s
  evaluation_interval: 5s

scrape_configs:
  - job_name: cxcxc-web
    static_configs:
      - targets: ["cxcxc-exporter:9113"]
```

| 設定 | 意思 |
|---|---|
| `scrape_interval: 5s` | **scrape（抓取）**：每 5 秒去目標拿一次數字。實務常見 15 秒，練習調短不用乾等 |
| `evaluation_interval: 5s` | 每 5 秒檢查一次告警規則，單元三才用到 |
| `job_name: cxcxc-web` | 這組目標的名字，抓到的每個數字都貼上 `job="cxcxc-web"` |
| `targets: ["cxcxc-exporter:9113"]` | 去哪抓，用**服務名稱**找 exporter |

> [!tip] targets 不用寫 /metrics
> Prometheus 預設會自動補上 `/metrics`，實際抓的是 `http://cxcxc-exporter:9113/metrics`，就是 [[labs/Lab23-Prometheus狀態頁與exporter|Lab23]] 在瀏覽器看到的那頁。

> [!tip] Pull 模式
> 是 **Prometheus 主動去 exporter 拿**，不是 exporter 推過來。Prometheus 自己掌握節奏，目標掛了拿不到，它立刻就知道。

縮排：`global:`、`scrape_configs:` 頂格；`- job_name:` 2 格；`static_configs:` 4 格；`- targets:` 6 格。

## 動作 12：把 Prometheus 加進 compose

在 cxcxc-exporter 底下加一個服務（前面空兩格）：

![compose.yaml 加上 cxcxc-prometheus](../attachments/lab24/02-compose-prometheus.jpg)

```yaml
  cxcxc-prometheus:
    image: prom/prometheus:v3.5.0
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus:ro
```

| 設定 | 意思 |
|---|---|
| `prom/prometheus:v3.5.0` | 官方映像檔，鎖定版本 |
| `"9090:9090"` | Prometheus 的網頁 |
| `./prometheus:/etc/prometheus:ro` | 整個資料夾唯讀掛進容器 |

| 為什麼 | 答案 |
|---|---|
| 為什麼掛到 `/etc/prometheus`？ | Prometheus 啟動時預設讀 `/etc/prometheus/prometheus.yml` |
| 為什麼掛整個資料夾？ | 單元三要在同一個資料夾加 `alert-rules.yml`，不用再改 compose |
| 為什麼要跟 exporter 同一組？ | 同一個 compose 網路，才能用 `cxcxc-exporter` 這個名字找到 |

> [!tip] 設定留在自己手上、掛進程式預設讀的地方
> 和 [[labs/Lab22-Prometheus開好練習網站|Lab22]] 的 nginx `default.conf` 同一招。改設定只要重啟，不用重做映像檔。

## 動作 13：開起來，三個服務都在跑

```bash
docker compose up -d
docker compose ps
```

![三個容器都 Up](../attachments/lab24/03-compose-ps-3.png)

| 容器 | CREATED | 說明 |
|---|---|---|
| `cxcxc-cxcxc-prometheus-1` | 32 seconds ago | 新建，PORTS `9090->9090`，穩定 Up 26 秒 |
| `cxcxc-cxcxc-exporter-1` | 14 minutes ago | 動作 08 那個，沒重建 |
| `cxcxc-cxcxc-web-1` | 21 minutes ago | 動作 05 那個，沒重建 |

Prometheus 沒有一直重啟（Restarting），代表讀得懂 `prometheus.yml`。

> [!warning] Prometheus 一直 Restarting
> 多半是 `prometheus.yml` 縮排或格式錯。`docker compose logs cxcxc-prometheus` 會寫出哪一行有問題。

## 動作 14：確認 Prometheus 真的抓到了

連接埠 9090 → 地球圖示（第一次會先出現 *Connecting to the forwarded port*）→ 上方 **Status → Target health**。

![Target health：cxcxc-web 1/1 up](../attachments/lab24/04-target-health.jpg)

| 看到 | 意思 |
|---|---|
| **cxcxc-web 1 / 1 up**（綠燈） | `job_name` 這組 1 個目標，1 個正常 |
| Endpoint `http://cxcxc-exporter:9113/metrics` | `/metrics` 是自動補的 |
| `instance="cxcxc-exporter:9113"` | Prometheus 自動加的標籤，就是 targets 的位址 |
| `job="cxcxc-web"` | `prometheus.yml` 的 `job_name` |
| Last scrape **604ms ago** | 不到 1 秒前剛抓過，每 5 秒一次 |
| **2ms** | 這次抓取花的時間 |
| State **UP** | 連得上、抓得到 |

> [!warning] 如果是 DOWN
> 這頁會寫出原因：`no such host` → 名字打錯；`connection refused` → port 錯。先檢查 `targets`。

Prometheus 網頁只有英文介面，這門課只用三個選單：**Query**、**Alerts**、**Status**。

---

## 執行紀錄

| 動作 | 結果 |
|---|---|
| 11 | 新增 `prometheus/prometheus.yml` |
| 12 | compose 加 `cxcxc-prometheus` |
| 13 | prometheus Started，三個容器 Up |
| 14 | Target health `cxcxc-web` 1/1 up、UP |

## 指令速查

| 指令／頁面 | 做什麼 |
|---|---|
| `docker compose up -d` | 只開新加的 Prometheus，其他不動 |
| `docker compose ps` | 確認三個都 Up |
| `docker compose logs cxcxc-prometheus` | Prometheus 起不來時看錯誤 |
| 9090 → Status → Target health | 看每個目標是 UP 還是 DOWN |

## 名詞

| 名詞 | 意思 |
|---|---|
| scrape | Prometheus 去目標拿 metrics 的動作 |
| scrape_interval | 多久抓一次 |
| job | 一組目標的名字，變成 `job` 標籤 |
| target／instance | 被抓的位址，變成 `instance` 標籤 |
| pull 模式 | Prometheus 主動去拿，不是目標推過來 |

## 相關

- 上一節：[[labs/Lab23-Prometheus狀態頁與exporter|Lab23 狀態頁與 exporter]]
- 1-1：[[labs/Lab22-Prometheus開好練習網站|Lab22 開好練習網站]]
- 下一節：2-2 在 Query 頁查 `nginx_up`、用 `rate(nginx_http_requests_total[1m])` 算每秒請求數、畫成圖
