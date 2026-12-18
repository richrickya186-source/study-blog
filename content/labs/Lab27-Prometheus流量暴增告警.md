---
title: Lab27 流量突然暴增，第一時間發現：CxcxcTrafficSpike 與收工（Prometheus 講義 3-2）
date: 2026-12-18
tags: [prometheus, alerting, rate, curl, monitoring, lab]
type: lab
course: prometheus
created: 2026-12-18
updated: 2026-12-18
---

照 Prometheus 講義 3-2（動作 25～29）：在 `alert-rules.yml` 加第二條規則 **CxcxcTrafficSpike**（`rate(nginx_http_requests_total[1m]) > 5` 持續 30 秒），`restart` 後 Alerts 頁變成 **INACTIVE (2)**。用一行 `while true; do curl ...; done` 不停連網站，曲線衝到每秒約 **110**，告警 **Firing**（Value 79.2）；Ctrl+C 停掉後約一分鐘降回 0.2、告警解除。最後 `docker compose down` 收工。**整份 Prometheus 講義 29 個動作全部完成。**

> [!info] 成果
> - 兩條規則：CxcxcWebDown（`nginx_up == 0`）、CxcxcTrafficSpike（`rate(...[1m]) > 5`）
> - curl 迴圈 → Firing：Active Since 39.3s、Value 79.2；群組 FIRING (1)、INACTIVE (1)
> - 曲線頂點約 110/秒，上坡、下坡各約 1 分鐘（三角形）
> - `docker compose down`：三個容器和 `cxcxc_default` 都 Removed

> [!note] 截圖
> Alerts 頁、兩張 Graph 和 `down` 的終端機是我自己的畫面。`alert-rules.yml` 完整內容是 Claude 在 `down` 之後用內建瀏覽器開同一台 Codespace 截的（設定檔不受 `down` 影響）。

## 這一節的流程

```
25 alert-rules.yml 加 CxcxcTrafficSpike → restart cxcxc-prometheus → INACTIVE (2)
26 while true; do curl -s -o /dev/null localhost:8080; done（終端機看起來卡住）
27 Graph 衝高、Alerts：Pending → Firing（FIRING 1、INACTIVE 1）
28 Ctrl+C → 約 1 分鐘後曲線回 0.2、告警回 Inactive
29 docker compose down
```

---

## 動作 25：把「流量暴增」寫成第二條規則

平常每秒約 0.2 個請求，門檻設 **5**：平常不會誤觸，真的暴增一定超過。在 CxcxcWebDown 的 `summary` 底下接著寫，`- alert:` 跟上一條對齊（6 格）。

![alert-rules.yml：兩條規則](../attachments/lab27/01-alert-rules-two.jpg)

```yaml
      - alert: CxcxcTrafficSpike
        expr: rate(nginx_http_requests_total[1m]) > 5
        for: 30s
        annotations:
          summary: cxcxc-web 每秒請求數超過 5
```

| 狀況 | rate | `> 5` 查得到嗎 |
|---|---|---|
| 平常 | 約 0.2 | 查不到 → 沒事 |
| 暴增 | 例如 100 | 查得到 → 開始計時 |

> [!note] 我的檔案小差異
> 第 10 行註解縮排跑到右邊、兩條規則中間也沒空行。註解和空行 YAML 都會忽略，不影響。

```bash
docker compose restart cxcxc-prometheus
```

![INACTIVE (2)](../attachments/lab27/02-alerts-inactive-2.jpg)

> [!tip] 能在 Query 頁查出來的，就能拿來寫告警
> 先把 `rate(nginx_http_requests_total[1m]) > 5` 貼到 Query 頁：平常查不到結果，就代表不會誤觸。

## 動作 26：製造一次流量暴增

```bash
while true; do curl -s -o /dev/null localhost:8080; done
```

| 部分 | 意思 |
|---|---|
| `while true; do ... done` | 一直重複，直到 Ctrl+C |
| `curl localhost:8080` | 連一次網站 |
| `-s` | 不顯示進度 |
| `-o /dev/null` | 網頁內容丟掉 |

終端機看起來像卡住、沒有輸出，這是正常的，先不要停。

| 在哪裡跑 | `localhost` 是誰 | 連得到網站嗎 |
|---|---|---|
| Codespace 終端機（主機） | 主機，8080 對應網站 | ✅ |
| exporter 容器裡 | exporter 自己 | ❌（所以 1-2 寫 `cxcxc-web:8081`） |

## 動作 27：看曲線衝高，告警升起來

![Graph：開始往上爬（截圖時約 50）](../attachments/lab27/03-graph-rising.jpg)

![CxcxcTrafficSpike Firing，Value 79.2](../attachments/lab27/04-traffic-firing.jpg)

| 看到 | 意思 |
|---|---|
| Graph 衝到 50 還在爬 | 「最近 1 分鐘」還沒被 curl 灌滿 |
| FIRING，Active Since 39.3s | 成立超過 30 秒 |
| Value 79.2 | 當下每秒約 79 個請求，門檻的 15 倍以上 |
| FIRING (1)、INACTIVE (1) | 流量那條在喊，網站掛了那條沒事 |

講義實測 115～127，我約 110。curl 多快看 Codespace 當下多忙，遠超過 5 就達到目的。

> [!tip] 圖上的彩蛋：08:03～08:04 線斷了
> 換成台灣時間是 16:03，正是 3-1 把網站 `stop` 的那段（[[labs/Lab26-Prometheus網站掛了自動告警|Lab26]]）。網站停了，exporter 拿不到請求數，那段沒有資料。監控把事故完整記下來了。

## 動作 28：停掉流量，等告警解除

終端機按 **Ctrl+C**。

![回到 INACTIVE (2)](../attachments/lab27/05-back-inactive-2.jpg)

![曲線像三角形：頂點約 110](../attachments/lab27/06-graph-triangle.jpg)

| 階段 | 時間 | 發生什麼 |
|---|---|---|
| 上坡 | 開始 curl 後約 1 分鐘 | 視窗裡 curl 的請求越裝越多 |
| 頂點 | 灌滿 1 分鐘 | 平均最高，約 110 |
| 下坡 | Ctrl+C 後約 1 分鐘 | curl 的請求滑出視窗 |

實際流量是直上直下，`rate` 是一分鐘平均，所以畫出來是斜的。

| 告警 | 解除要多久 | 原因 |
|---|---|---|
| CxcxcWebDown | 約 10 秒 | `nginx_up` 一回 1 條件就不成立 |
| CxcxcTrafficSpike | 約 1 分鐘內 | 要等 rate 降到 5 以下 |

## 動作 29：收工

```bash
docker compose down
```

![三個容器和網路都 Removed](../attachments/lab27/07-compose-down.png)

`down` 那一行前面箭頭是紅色：上一個指令（curl 迴圈）被 Ctrl+C 中斷、不是正常結束，終端機這樣標示。

| 指令 | 容器 | 網路 | 設定檔 | Prometheus 存的資料 |
|---|---|---|---|---|
| `stop` | 還在 | 還在 | 還在 | 還在 |
| `down` | 刪掉 | 刪掉 | **還在** | **刪掉** |

> [!warning] down 會清掉監控資料
> 沒有幫 Prometheus 掛資料用的 volume，資料只在容器裡，容器刪了就沒了。正式環境要另外掛 volume。

> [!tip] Codespace 不用時
> 到 github.com/codespaces 停止或刪除，免得吃掉免費時數。

---

## 執行紀錄

| 動作 | 結果 |
|---|---|
| 25 | INACTIVE (2) |
| 26 | curl 迴圈開始 |
| 27 | Firing，Value 79.2，Active Since 39.3s |
| 28 | 頂點約 110，約 1 分鐘回 0.2、INACTIVE (2) |
| 29 | 3 容器 + 網路 Removed |

## 指令速查

| 指令 | 做什麼 |
|---|---|
| `docker compose restart cxcxc-prometheus` | 重讀規則 |
| `while true; do curl -s -o /dev/null localhost:8080; done` | 不停連網站 |
| Ctrl+C | 停止迴圈 |
| `docker compose down` | 刪容器和網路，設定檔留著 |

## 遇到的問題

| 狀況 | 原因 | 解法 |
|---|---|---|
| curl 後終端機像卡住 | 迴圈在跑，什麼都不印 | 正常，看完再 Ctrl+C |
| 頂點比講義低（110 vs 115～127） | curl 速度看機器忙不忙 | 遠超過 5 就好 |
| 告警沒馬上解除 | rate 一分鐘平均 | 等約一分鐘 |
| `down` 前箭頭紅色 | 上一個指令被 Ctrl+C 中斷 | 正常 |

---

## 整份 Prometheus 講義總回顧

```
cxcxc-web ──8081──▶ cxcxc-exporter ──9113，每 5 秒──▶ cxcxc-prometheus（9090）
 (8080 訪客)        （翻譯成 metrics）              查詢、畫圖、2 條告警規則
```

| 節 | Lab | 動作 | 學到的 |
|---|---|---|---|
| 1-1 | [[labs/Lab22-Prometheus開好練習網站\|Lab22]] | 01～04 | 範本開 Codespace、compose 五個設定、up -d／ps |
| 1-2 | [[labs/Lab23-Prometheus狀態頁與exporter\|Lab23]] | 05～10 | stub_status、exporter、`nginx_up`、counter |
| 2-1 | [[labs/Lab24-Prometheus每5秒抓取\|Lab24]] | 11～14 | prometheus.yml、pull 模式、Target health |
| 2-2 | [[labs/Lab25-Prometheus查詢與rate畫圖\|Lab25]] | 15～19 | PromQL、`rate()`、Graph |
| 3-1 | [[labs/Lab26-Prometheus網站掛了自動告警\|Lab26]] | 20～24 | alert-rules、`for`、Pending／Firing |
| 3-2 | Lab27（本篇） | 25～29 | 流量告警、curl 迴圈、down |

### 四份檔案

| 檔案 | 做什麼 |
|---|---|
| `compose.yaml` | 三個服務：cxcxc-web（8080、8081）、cxcxc-exporter（9113）、cxcxc-prometheus（9090） |
| `web/default.conf` | nginx：80 給訪客、8081 `/stub_status` 給內部 |
| `prometheus/prometheus.yml` | 每 5 秒抓 `cxcxc-exporter:9113`、讀 `alert-rules.yml` |
| `prometheus/alert-rules.yml` | CxcxcWebDown、CxcxcTrafficSpike |

### 什麼時候用什麼指令

| 情況 | 指令 |
|---|---|
| 新增服務、改 ports | `docker compose up -d` |
| 只改掛進去的設定檔 | `docker compose restart <服務>` |
| 模擬掛掉／救回來 | `docker compose stop／start <服務>` |
| 收工 | `docker compose down` |

### 一直出現的觀念

| 觀念 | 出現在 |
|---|---|
| 同一組 compose 用服務名稱找對方，不能寫 localhost | 1-2、2-1、3-2 |
| 設定檔掛進程式預設讀的地方 | 1-1、2-1 |
| counter 要用 rate 看速度 | 1-2、2-2、3-2 |
| rate 有約一分鐘延遲 | 2-2、3-2 |
| 能查出來的就能寫成告警 | 2-2、3-1、3-2 |

### 延伸練習（講義附錄，還沒做）

1. 流量門檻改成 1，自己按 F5 看能不能觸發，試完改回 5
2. CxcxcWebDown 的 `for` 改成 10s，比較 Pending 到 Firing 的時間；想想太短的問題
3. Query 查 `nginx_connections_active`，用 curl 迴圈看連線數怎麼變

## 相關

- Docker 單元的 compose 與網路：[[labs/Lab18-Docker-compose編排檔|Lab18]]、[[labs/Lab21-多服務compose與健康檢查|Lab21]]
