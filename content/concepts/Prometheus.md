---
title: Prometheus
date: 2026-12-18
tags: [prometheus, monitoring, devops]
type: concept
course: prometheus
created: 2026-12-18
updated: 2026-12-18
---

Prometheus 是開源的**監控系統**：定時去各個服務**抓數字**（活著嗎、收了多少請求、用了多少記憶體），連同時間存起來，讓你用 **PromQL** 查詢、畫圖，並在數字不對勁時**自動告警**。目的是「網站出事，不用等客人抱怨才知道」。

> [!tip] 一句話比喻
> Prometheus 像**每 5 秒巡房一次的護理師**：到每張病床（服務）看儀器上的數字、記在病歷（時間序列資料庫）上；數字異常持續一段時間，就按鈴通知醫生（告警）。

## 這門課做出來的架構

```
cxcxc-web（nginx，8080 給訪客）
   │  8081/stub_status：nginx 自己的原始狀態
   ▼
cxcxc-exporter（翻譯成 Prometheus 格式，9113/metrics）
   │  每 5 秒來抓一次（pull）
   ▼
cxcxc-prometheus（9090：存資料、PromQL 查詢、畫圖、告警規則）
```

三個都是 [[concepts/Docker]] 容器，用同一份 compose 開起來，彼此用服務名字找（[[labs/Lab22-Prometheus開好練習網站\|Lab22]]～[[labs/Lab24-Prometheus每5秒抓取\|Lab24]]）。

## 核心觀念

### 1. Exporter：翻譯員

nginx 的 `stub_status` 只會吐幾行原始數字，Prometheus 看不懂。**exporter** 負責讀原始資料、轉成 Prometheus 格式，放在 `/metrics` 給它抓（[[labs/Lab23-Prometheus狀態頁與exporter\|Lab23]]）。

```
nginx_up 1
nginx_http_requests_total 16
```

每種服務都有對應的 exporter：node-exporter（主機 CPU、記憶體）、mysqld-exporter（資料庫）……

### 2. Pull 模式：Prometheus 自己去拿

不是服務把數字推過來，而是 **Prometheus 主動去抓**。好處是節奏由 Prometheus 掌握，而且目標掛了拿不到，它立刻就知道（[[labs/Lab24-Prometheus每5秒抓取\|Lab24]]）。

`prometheus.yml` 寫「抓誰、多久抓一次」：

```yaml
global:
  scrape_interval: 5s        # 多久抓一次
  evaluation_interval: 5s    # 多久檢查一次告警規則
scrape_configs:
  - job_name: cxcxc-web
    static_configs:
      - targets: ["cxcxc-exporter:9113"]   # 自動補上 /metrics
```

到 **Status → Target health** 看到 State **UP**，就代表抓得到。

### 3. 指標的兩種類型

| 類型 | 特性 | 例子 | 怎麼看 |
|---|---|---|---|
| **Gauge**（儀表） | 會上會下，看當下的值 | `nginx_up`（1 活著、0 掛了） | 直接看數字 |
| **Counter**（計數器） | 只會一直往上加 | `nginx_http_requests_total` | 看「增加得多快」，要用 `rate()` |

> [!tip] 比喻
> Gauge 是**車速表**，看一眼就知道現在多快；Counter 是**里程表**，數字本身沒意義（122、134……），要看「每分鐘多跑了幾公里」才知道現在多忙。

### 4. Label：分辨是誰的數字

```
nginx_up{instance="cxcxc-exporter:9113", job="cxcxc-web"} 1
```

大括號裡是標籤。現在只監控一個網站所以只有一行；監控十個網站時同一個查詢會出現十行，靠 `job`、`instance` 分辨（[[labs/Lab25-Prometheus查詢與rate畫圖\|Lab25]]）。

### 5. PromQL 與 rate

| 查詢 | 回答的問題 |
|---|---|
| `nginx_up` | 網站現在活著嗎？ |
| `nginx_http_requests_total` | 開機到現在總共收了幾個請求？ |
| `rate(nginx_http_requests_total[1m])` | **最近 1 分鐘平均每秒幾個請求**，也就是現在多忙 |

`rate(...[1m])` = （1 分鐘內增加的數量）÷ 60 秒。切到 **Graph** 就能看到曲線，按 F5 狂刷，曲線會爬上去（[[labs/Lab25-Prometheus查詢與rate畫圖\|Lab25]]）。

### 6. 告警規則

規則寫在 `alert-rules.yml`，`prometheus.yml` 用 `rule_files` 讀進來（[[labs/Lab26-Prometheus網站掛了自動告警\|Lab26]]、[[labs/Lab27-Prometheus流量暴增告警\|Lab27]]）：

```yaml
groups:
  - name: cxcxc-web
    rules:
      - alert: CxcxcWebDown
        expr: nginx_up == 0
        for: 30s
        annotations:
          summary: cxcxc-web 網站沒有回應
      - alert: CxcxcTrafficSpike
        expr: rate(nginx_http_requests_total[1m]) > 5
        for: 30s
        annotations:
          summary: cxcxc-web 每秒請求數超過 5
```

告警的三個狀態：

```
Inactive（正常）──條件成立──▶ Pending（觀察中）──持續超過 for──▶ Firing（發出告警）
      ▲                                                              │
      └──────────────────────── 條件解除 ───────────────────────────┘
```

> [!warning] 為什麼要 for：告警疲勞
> 網路偶爾卡一下，`nginx_up` 會短暫變 0。一閃而過也告警的話，半夜一直被吵醒，大家就不看告警了。`for: 30s` 是「持續 30 秒才算數」。假警報比沒警報更誤事（[[labs/Lab21-多服務compose與健康檢查\|Lab21]] 的 localhost 陷阱也是一樣的道理）。

> [!tip] 能查出來的就能拿來告警
> 先把條件（例如 `rate(...) > 5`）貼到 Query 頁：平常查不到結果，代表不會誤觸；製造狀況時查得到，代表抓得到。

## 踩過的坑

| 狀況 | 原因 | 解法 |
|---|---|---|
| 改了 compose 的 ports，8081 沒出現 | `restart` 只是重開同一個容器，ports 在**建立容器**時就決定 | 用 `docker compose up -d` 重建 |
| restart Prometheus 後一直重啟 | 設定檔 YAML 寫錯 | `docker compose ps` 確認 Up，不是就看 `docker compose logs cxcxc-prometheus` |
| 請求數比自己按的多 | exporter 每次讀狀態頁也算一個請求 | 正常 |

## 延伸（這門課還沒做到）

| 工具 | 做什麼 |
|---|---|
| **Grafana** | 把 Prometheus 的資料做成漂亮的儀表板 |
| **Alertmanager** | 接收 Firing 的告警，寄信、傳 Slack / LINE，處理重複和靜音 |

## 在這門課的位置

[[concepts/DevOps]] 的**回饋迴圈**：程式用 [[concepts/Git]] 管、[[concepts/Docker]] 打包上線之後，靠 Prometheus 知道它在正式環境過得好不好，出事第一時間發現。

## 相關
- [[concepts/Docker]]：Prometheus、exporter、網站都跑在容器裡
- [[concepts/DevOps]]
- 實作：[[labs/Lab22-Prometheus開好練習網站]] ～ [[labs/Lab27-Prometheus流量暴增告警]]
