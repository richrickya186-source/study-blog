---
title: Lab25 一眼看出網站現在有多忙：PromQL 查詢、rate 與 Graph（Prometheus 講義 2-2）
date: 2026-12-18
tags: [prometheus, promql, rate, monitoring, lab]
type: lab
course: prometheus
created: 2026-12-18
updated: 2026-12-18
---

照 Prometheus 講義 2-2（動作 15～19）：在 Prometheus 的 **Query** 頁用 PromQL 問兩個問題。先查 `nginx_up` 確認網站活著；再看累計數 `nginx_http_requests_total`，發現它只說得出「總共」；改用 **`rate(nginx_http_requests_total[1m])`** 換算成每秒請求數（底線約 0.2），切到 **Graph** 看成一條平線，最後自己在 8080 狂按 F5，看曲線衝到約 0.64。**單元二完成。**

> [!info] 成果
> - `nginx_up{instance="cxcxc-exporter:9113", job="cxcxc-web"}` = **1**，Result series: 1
> - `nginx_http_requests_total` 兩次 Execute：122 → 134
> - `rate(nginx_http_requests_total[1m])` = **0.2000145…**
> - Graph 15m：0.2 平線 → 按 F5 十幾次後階梯式爬到約 **0.64**

> [!note] 截圖
> `nginx_up`、rate 的 Table 和兩張 Graph 是我自己的畫面。動作 16 那張是 Claude 事後在內建瀏覽器打開同一個 Prometheus 截的，所以數字是 223，不是我當時看到的 122／134。

## 這一節的流程

```
15 Query 頁查 nginx_up → 1
16 查 nginx_http_requests_total → 122，再 Execute → 134（只會增加）
17 查 rate(nginx_http_requests_total[1m]) → 約 0.2
18 Table 切 Graph、時間範圍調 15m → 0.2 平線
19 8080 連按 F5 十幾次 → Execute → 曲線跳到約 0.64，一分鐘後慢慢降回
```

---

## 動作 15：問第一個問題，網站現在活著嗎？

上方選單 **Query** → 查詢框打 `nginx_up` → **Execute**。

![nginx_up = 1](../attachments/lab25/01-query-nginx-up.jpg)

| 部分 | 意思 |
|---|---|
| `nginx_up` | 問的名稱 |
| `{instance=..., job=...}` | 2-1 Target health 看到的兩個標籤，抓的時候自動貼上 |
| `1` | 網站活著 |
| Result series: 1 | 查到 1 條資料；**名稱 + 一組標籤 = 一條 series** |

> [!tip] 標籤用來分辨是誰的數字
> 現在只監控一個網站，所以只有一行。監控十個網站時，同一個查詢會出現十行，靠 `job`、`instance` 分辨。

這種「打名稱就查出來」的寫法就是 **PromQL** 最基本的用法；單元三的告警 `nginx_up == 0` 用的也是同一套。

## 動作 16：問第二個問題，網站現在多忙？先看累計數

```
nginx_http_requests_total
```

![累計請求數（Claude 事後截的，數字是 223）](../attachments/lab25/02-requests-total.jpg)

我當時兩次 Execute：**122 → 134**，中間多了 12 個。

這個數字只說得出「**總共**來過多少」，說不出「**現在**忙不忙」：

| 時間 | 累計數 | 一分鐘內增加 | 忙不忙 |
|---|---|---|---|
| 9:00 → 9:01 | 1000 → 1012 | 12 | 很閒 |
| 21:00 → 21:01 | 50000 → 53000 | 3000 | 很忙 |

光看 50000 看不出什麼，要看**變化的速度**。這就是 counter 的特性（[[labs/Lab23-Prometheus狀態頁與exporter|Lab23]]）。

## 動作 17：換算成每秒請求數

```
rate(nginx_http_requests_total[1m])
```

![rate 約 0.2](../attachments/lab25/03-rate-table.jpg)

| 部分 | 意思 |
|---|---|
| `[1m]` | 取最近 1 分鐘的資料（每 5 秒一筆，約 12 筆） |
| `rate(...)` | （最後一筆 − 第一筆）÷ 經過的秒數 = **平均每秒增加多少** |

| 看到 | 意思 |
|---|---|
| `0.20001454651247363` | 沒人逛網站時的**底線** |
| 開頭只有 `{instance=..., job=...}` | `rate()` 算出來的意思變了（每秒請求數），Prometheus 把原本的名稱拿掉 |
| 不是剛好 0.2 | 抓取間隔不會精準 5.000 秒，有幾毫秒誤差 |

```
Prometheus 每 5 秒抓 exporter → exporter 讀一次狀態頁 → nginx 算一個請求
一分鐘 12 次 ÷ 60 秒 = 0.2 個/秒
```

> [!tip] 我在動作 16 其實已經手算過
> 122 → 134 多了 12，如果兩次隔一分鐘，就是 12 ÷ 60 = 0.2。`rate()` 就是讓 Prometheus 自動做這個計算。

> [!tip] [1m] 可以換
> `[5m]` 曲線平滑但反應慢；`[30s]` 反應快但數字會跳。

## 動作 18：畫成圖，看出變化

Table 切 **Graph** → 左上時間範圍按「−」調到 **15m**。

![Graph：0.2 平線](../attachments/lab25/04-rate-graph-flat.jpg)

| 圖上 | 意思 |
|---|---|
| 左邊空白 | Prometheus 還沒開，沒資料 |
| 一條斜線爬上來 | 剛開起來不滿 1 分鐘，`[1m]` 的資料不夠，前幾筆偏低 |
| 0.20 平線 | 底線 |
| 平線上的小起伏 | Y 軸從 0.04 到 0.22，刻度很細，幾毫秒誤差被放大 |

Table 只顯示最新一筆，Graph 才看得到歷史。**把每 5 秒的數字連同時間存下來**，就是 Prometheus 作為時間序列資料庫的本業。

## 動作 19：自己製造一點流量，看曲線跳起來

8080 首頁連按 F5 十幾次 → 回 Prometheus 按 Execute。

![曲線從 0.2 階梯式爬到約 0.64](../attachments/lab25/05-rate-graph-spike.jpg)

| 圖上 | 意思 |
|---|---|
| 最右邊一階一階往上 | 每 5 秒抓一次，每抓一次跳一階 |
| 爬到約 0.64 | 扣掉底線 0.2，多了 0.44/秒 × 60 ≈ 我按的 26 個請求 |
| 時間軸 07:40、07:50 | 圖表預設 **UTC**，台灣要 +8（07:50 = 15:50） |

| 時間 | 最近 1 分鐘裡有什麼 | rate |
|---|---|---|
| 按 F5 前 | 監控的 12 次 | 0.2 |
| 剛按完 | 12 次 + 我按的 | 往上跳 |
| 一分鐘後 | 我按的滑出視窗 | 回到 0.2 |

> [!warning] rate 有約一分鐘的延遲
> 流量退了，曲線（和單元三的流量告警）不會馬上回來，大約要一分鐘。

---

## 執行紀錄

| 動作 | 查詢 | 結果 |
|---|---|---|
| 15 | `nginx_up` | 1 |
| 16 | `nginx_http_requests_total` | 122 → 134 |
| 17 | `rate(nginx_http_requests_total[1m])` | 0.2000145… |
| 18 | 同上，Graph 15m | 0.2 平線 |
| 19 | 同上，按 F5 後 | 爬到約 0.64 |

## PromQL 速查

| 查詢 | 回答什麼 |
|---|---|
| `nginx_up` | 網站活著嗎（1／0） |
| `nginx_http_requests_total` | 總共收過多少請求 |
| `rate(nginx_http_requests_total[1m])` | 最近 1 分鐘平均每秒幾個請求 |
| `nginx_up == 0` | （單元三）網站掛了才會有結果 |
| `rate(...[1m]) > 5` | （單元三）每秒超過 5 個才會有結果 |

## 名詞

| 名詞 | 意思 |
|---|---|
| PromQL | Prometheus 的查詢語言 |
| series | 一個名稱 + 一組標籤 = 一條時間序列 |
| `[1m]` | 範圍選擇：最近 1 分鐘的資料 |
| `rate()` | counter 的每秒平均增加量 |
| 時間序列資料庫 | 把數字連同時間一起存的資料庫 |

## 遇到的問題

| 狀況 | 原因 | 解法 |
|---|---|---|
| rate 結果沒有名稱 | rate 改變了數字的意思，Prometheus 拿掉原名 | 正常，看標籤分辨 |
| 圖一開頭是斜線 | Prometheus 剛啟動，不滿 1 分鐘資料 | 正常，之後就平了 |
| 圖的時間對不上 | 預設 UTC | 台灣時間 +8 |
| 按完 F5 曲線沒馬上降 | rate 看最近 1 分鐘平均 | 等約一分鐘 |

## 單元二回顧

| 節 | Lab | 學到的 |
|---|---|---|
| 2-1 | [[labs/Lab24-Prometheus每5秒抓取\|Lab24]] | prometheus.yml、pull 模式、Target health |
| 2-2 | Lab25（本篇） | PromQL、counter 要用 rate、Graph |

## 相關

- 上一節：[[labs/Lab24-Prometheus每5秒抓取|Lab24 每 5 秒抓取]]
- counter 是什麼：[[labs/Lab23-Prometheus狀態頁與exporter|Lab23]]
- 下一節：3-1 寫 `alert-rules.yml`，網站掛了自動告警
