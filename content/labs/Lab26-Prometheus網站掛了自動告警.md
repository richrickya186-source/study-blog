---
title: Lab26 網站掛了，不用等客訴就知道：告警規則 CxcxcWebDown（Prometheus 講義 3-1）
date: 2026-12-18
tags: [prometheus, alerting, alert-rules, monitoring, lab]
type: lab
course: prometheus
created: 2026-12-18
updated: 2026-12-18
---

照 Prometheus 講義 3-1（動作 20～24）：在 `prometheus` 資料夾新增 **`alert-rules.yml`**，寫一條 **CxcxcWebDown**（`nginx_up == 0` 持續 30 秒）；在 `prometheus.yml` 加 `rule_files` 告訴 Prometheus 規則在哪，`restart` 讓它重讀。Alerts 頁看到 **Inactive** 後，把網站 `stop` 掉，看著告警 **Pending → Firing**；再 `start` 回來，告警馬上回到 **Inactive**。

> [!info] 成果
> - `alert-rules.yml`：`expr: nginx_up == 0`、`for: 30s`、summary「cxcxc-web 網站沒有回應」
> - `prometheus.yml` 加 `rule_files: - alert-rules.yml`，`docker compose restart cxcxc-prometheus`
> - `stop cxcxc-web` → Pending（Active Since 8.82s）→ Firing（41.697s）
> - `start cxcxc-web` → 回到 INACTIVE (1)

> [!note] 截圖
> restart 的終端機和四張 Alerts 頁是我自己的畫面。`alert-rules.yml`、`prometheus.yml` 的內容是 Claude 在內建瀏覽器開同一台 Codespace 截的，只開檔看。`stop`／`start` 的終端機輸出沒有截到。

## 這一節的流程

```
20 prometheus 資料夾新增 alert-rules.yml（CxcxcWebDown）
21 prometheus.yml 加 rule_files → restart cxcxc-prometheus
22 Alerts 頁：cxcxc-web 群組 INACTIVE (1)
23 stop cxcxc-web → Pending（黃）→ 約 40 秒 Firing（紅）
24 start cxcxc-web → 約 10 秒內回 Inactive
```

```
網站正常 ── stop ──▶ nginx_up = 0 ──▶ Pending（等 30 秒）──▶ Firing
   ▲                                                         │
   └──────────── start ◀── nginx_up = 1 ◀── 馬上回 Inactive ◀──┘
```

---

## 動作 20：把「網站掛了」寫成一條規則

要讓 Prometheus 自己判斷，先講清楚「怎樣算掛了」：exporter 讀不到狀態頁，`nginx_up` 變 0。只閃一下就喊，大家很快就不理告警，所以要**持續 30 秒**才算數。

![alert-rules.yml](../attachments/lab26/01-alert-rules-yml.jpg)

```yaml
groups:
  - name: cxcxc-web
    rules:
      - alert: CxcxcWebDown
        expr: nginx_up == 0
        for: 30s
        annotations:
          summary: cxcxc-web 網站沒有回應
```

| 設定 | 意思 |
|---|---|
| `groups` → `name` | 規則要放在群組裡，這組叫 cxcxc-web |
| `alert` | 告警名稱 |
| `expr` | 條件，就是 Query 頁的寫法：**查得到結果 = 條件成立** |
| `for: 30s` | 條件連續成立 30 秒才喊出來 |
| `annotations.summary` | 喊出來時附的一句話 |

| 網站狀態 | `nginx_up` | `nginx_up == 0` 查得到嗎 | 告警 |
|---|---|---|---|
| 正常 | 1 | 查不到 | 沒事 |
| 掛了 | 0 | 查得到 | 開始計時 |

縮排：`groups:` 頂格、`- name:` 2 格、`rules:` 4 格、`- alert:` 6 格、`expr`／`for`／`annotations` 8 格、`summary` 10 格。

> [!tip] 為什麼要 for: 30s — 告警疲勞
> 網路偶爾卡一下，某一次讀不到，`nginx_up` 會短暫變 0。這種一閃而過的也告警，半夜一直被吵醒，大家就不看告警了。

## 動作 21：讓 Prometheus 讀到這條規則

`prometheus.yml` 的 `global` 和 `scrape_configs` 之間加上：

![prometheus.yml 加上 rule_files](../attachments/lab26/02-prometheus-yml-rule-files.jpg)

```yaml
rule_files:
  - alert-rules.yml
```

相對路徑從 `prometheus.yml` 所在的資料夾找，也就是容器裡的 `/etc/prometheus/`。2-1 已經把整個資料夾掛進去，所以不用改 compose。

```bash
docker compose restart cxcxc-prometheus
```

![restart 停在 Restarting](../attachments/lab26/03-restart-prometheus.png)

| 看到 | 意思 |
|---|---|
| `restart 0/1`、`Restarting`，沒有 Started | 終端機進度畫面沒更新完；下一步 Alerts 頁讀得到規則，證明有重啟成功 |

| 改了什麼 | 用什麼 |
|---|---|
| compose 的 ports 等容器設定 | `up -d`（重建容器，[[labs/Lab23-Prometheus狀態頁與exporter\|Lab23]]） |
| 掛進去的設定檔內容 | `restart`（重新讀就好） |

重啟只是重讀設定，不會觸發告警，之前抓到的數字也還在。

> [!warning] restart 後要確認
> 設定檔格式錯，Prometheus 會一直重啟。`docker compose ps` 看是不是 Up，不是就 `docker compose logs cxcxc-prometheus`。

## 動作 22：確認規則在，而且現在沒事

Prometheus 上方選單 **Alerts**。

![Alerts：cxcxc-web INACTIVE (1)](../attachments/lab26/04-alerts-inactive.jpg)

| 看到 | 意思 |
|---|---|
| **cxcxc-web** `/etc/prometheus/alert-rules.yml` | 讀到規則檔 |
| **INACTIVE (1)** | 1 條規則，目前沒事（正常該有的樣子） |
| `nginx_up == 0`、`for: 30s`、summary | 我寫的內容 |

| 狀態 | 顏色 | 意思 |
|---|---|---|
| Inactive | 綠 | 規則在，條件不成立 |
| Pending | 黃 | 條件成立，正在等滿 `for` |
| Firing | 紅 | 持續滿 `for`，正式喊出來 |

## 動作 23：模擬網站掛掉，看告警一步步升起來

```bash
docker compose stop cxcxc-web
```

Alerts 頁每隔幾秒 F5。

![Pending：Active Since 8.82s](../attachments/lab26/05-alerts-pending.jpg)

![Firing：Active Since 41.697s](../attachments/lab26/06-alerts-firing.jpg)

| 欄位 | Pending 時 | Firing 時 | 意思 |
|---|---|---|---|
| State | PENDING | FIRING | |
| Active Since | 8.82s | 41.697s | 從**條件第一次成立**開始算，超過 30 秒就 Firing |
| Value | 0 | 0 | 觸發時 `nginx_up` 的值 |
| `alertname="CxcxcWebDown"` | | | 自動加上的標籤，就是規則名稱 |
| `instance`、`job` | | | 從 `nginx_up` 帶過來，告訴你**是哪個網站掛了** |

**為什麼不是一停就 Pending？** Prometheus 每 5 秒抓一次 → 抓到 `nginx_up 0` → 每 5 秒檢查一次規則 → 才發現條件成立，會延遲幾秒。

> [!tip] 一條規則管所有網站
> 監控很多網站時，CxcxcWebDown 會為每個掛掉的網站各列一行，靠 `instance`／`job` 分辨，不用每個網站各寫一條。

> [!warning] 告警喊了，還是要有人處理
> 停掉的網站不會自己回來。監控讓你比使用者先知道，修還是要人修。

## 動作 24：把網站救回來，告警自己解除

```bash
docker compose start cxcxc-web
```

![回到 INACTIVE (1)](../attachments/lab26/07-alerts-back-inactive.jpg)

`nginx_up` 回到 1 → 條件不成立 → 約 10 秒內回 **Inactive**，Alert labels 那一列消失。

| 方向 | 要等多久 |
|---|---|
| 正常 → Firing | 條件成立後再等 `for: 30s` |
| Firing → 正常 | 條件不成立就解除，只看 5 秒的抓取／檢查間隔 |

`stop`／`start` 只停只開，容器和設定都保留（[[labs/Lab12-Docker容器網站與連接埠|Lab12]]）。

---

## 執行紀錄

| 動作 | 結果 |
|---|---|
| 20 | 新增 `alert-rules.yml` |
| 21 | `rule_files` + restart |
| 22 | INACTIVE (1) |
| 23 | Pending 8.82s → Firing 41.697s |
| 24 | 回 INACTIVE (1) |

## 指令速查

| 指令／頁面 | 做什麼 |
|---|---|
| `docker compose restart cxcxc-prometheus` | 重讀 `prometheus.yml`、規則檔 |
| `docker compose stop cxcxc-web` | 只停網站（模擬掛掉） |
| `docker compose start cxcxc-web` | 原樣開回來 |
| 9090 → Alerts | 看每條規則的狀態 |

## 名詞

| 名詞 | 意思 |
|---|---|
| alerting rule | 條件 + 等待時間，條件成立夠久就告警 |
| `expr` | PromQL 條件，查得到結果就成立 |
| `for` | 條件要連續成立多久才 Firing |
| annotations | 告警附帶的說明文字 |
| Inactive／Pending／Firing | 告警的三種狀態 |
| 告警疲勞 | 誤報太多，大家不再理告警 |

## 遇到的問題

| 狀況 | 原因 | 解法 |
|---|---|---|
| restart 只顯示 Restarting，沒有 Started | 終端機進度畫面沒更新完 | `docker compose ps` 確認 Up，或直接看 Alerts 頁有沒有讀到規則 |
| Alerts 頁什麼都沒有 | 沒讀到規則 | 檢查 `rule_files` 縮排和檔名 |

## 相關

- 上一節：[[labs/Lab25-Prometheus查詢與rate畫圖|Lab25 查詢與 rate 畫圖]]（`expr` 就是 PromQL）
- 抓取設定：[[labs/Lab24-Prometheus每5秒抓取|Lab24]]
- 下一節：3-2 第二條規則 CxcxcTrafficSpike（`rate(...[1m]) > 5`），curl 迴圈灌流量
