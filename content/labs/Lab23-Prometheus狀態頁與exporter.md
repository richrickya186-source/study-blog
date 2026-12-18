---
title: Lab23 讓網站自己報出「活著嗎、收了多少請求」：stub_status 與 exporter（Prometheus 講義 1-2）
date: 2026-12-18
tags: [prometheus, monitoring, nginx, exporter, docker-compose, lab]
type: lab
course: prometheus
created: 2026-12-18
updated: 2026-12-18
---

照 Prometheus 講義 1-2（動作 05～10）：讓 nginx 多開一個只給內部看的 **8081 `/stub_status`** 狀態頁，再在 compose 加上 **nginx-prometheus-exporter**，用環境變數 `SCRAPE_URI` 告訴它狀態頁在哪，把 nginx 的格式翻譯成 Prometheus 讀得懂的 **9113/metrics**。最後找出之後一路要用的兩個名稱：`nginx_up` 和 `nginx_http_requests_total`，並確認請求數會跟著訪客變動。

> [!info] 成果
> - 8081 `/stub_status` 看到四行原始數字（`6 6 6`）
> - `up -d` 加 exporter：網站 **Running**（沒重建）、exporter **Started**
> - 9113/metrics：`nginx_up 1`、`nginx_http_requests_total 9`
> - 8080 按 5 次 F5 後，請求數 9 → **16**（多的是 exporter 自己讀狀態頁）

> [!note] 截圖
> 四張終端機和網頁結果（動作 05、06、08、09）是我自己的畫面。`default.conf`、`compose.yaml` 改完的內容和連接埠分頁，是 Claude 在內建瀏覽器開同一台 Codespace 截的，只開檔看，沒有改動。

## 這一節的流程

```
05 default.conf 加 8081 server 區塊 → compose ports 加 8081:8081 → up -d → ps
06 連接埠 8081 → 網址補 /stub_status → 看四行原始數字，F5 數字變大
07 compose 加 cxcxc-exporter（SCRAPE_URI=http://cxcxc-web:8081/stub_status、9113）
08 up -d → ps（網站 Running、exporter Started）
09 連接埠 9113 → /metrics → 找 nginx_up、nginx_http_requests_total
10 8080 按 F5 → 回 /metrics 看請求數變大
```

做完之後的路線：

```
cxcxc-web（8080 訪客、8081 狀態頁）
   │  exporter 用 http://cxcxc-web:8081/stub_status 讀
   ▼
cxcxc-exporter（9113/metrics）  ← 2-1 讓 Prometheus 來這裡抓
```

---

## 動作 05：讓網站開一個只給內部看的狀態頁

nginx 內建 `stub_status` 可以報出連線數和請求數，但這些數字不該給訪客看，所以開在另一個 port **8081**。

**`web/default.conf`**：把最下面那行註解換成第二個 `server` 區塊。

![default.conf：80 給訪客、8081 給內部](../attachments/lab23/01-default-conf.jpg)

```nginx
server {
    listen 8081;
    location /stub_status {
        stub_status;
    }
}
```

| 區塊 | 聽哪個 port | 做什麼 |
|---|---|---|
| 第一個 `server` | 80 | 送出 `html/` 裡的網頁給訪客 |
| 第二個 `server` | 8081 | 有人連 `/stub_status` 就回傳狀態數字 |

**`compose.yaml`**：`ports` 底下多一行 `- "8081:8081"`（跟 `"8080:80"` 的 `-` 對齊）。

```bash
docker compose up -d
docker compose ps
```

![PORTS 多了 8081->8081](../attachments/lab23/03-up-8081.png)

| 看到 | 意思 |
|---|---|
| `Container cxcxc-cxcxc-web-1 Started` | 容器被重建後開起來（新版 compose 輸出精簡，只顯示最後狀態，沒有寫 Recreated） |
| CREATED `10 seconds ago` | 證明是剛重建的新容器 |
| PORTS `8081->8081`、`8080->80` | 兩個門都開了 |

> [!warning] 改了 ports 要用 up -d，不能用 restart
> port 對應在**建立容器**時就決定了。`restart` 只是關掉同一個容器再開，8081 不會出現；`up -d` 發現 compose 改了，才會重建容器。`default.conf` 也是在重建時順便生效。

> [!tip] 正式環境為什麼可以不開 8081 到主機
> exporter 跟網站在同一個 compose 網路，直接用 `cxcxc-web:8081` 就連得到，不經過主機的門。這裡開出來，只是為了讓自己在瀏覽器看原始內容。

## 動作 06：親眼看看網站交出來的原始數字

連接埠分頁 8081 → 地球圖示 → 網址補上 `/stub_status`。

![stub_status 四行原始數字](../attachments/lab23/04-stub-status.png)

| 那一行 | 我的值 | 意思 |
|---|---|---|
| `Active connections` | 4 | **現在**開著的連線 |
| `accepts handled requests` | `6 6 6` | 從 nginx 開起來到現在：接受的連線、處理的連線、**收到的請求總數**（第三個） |
| `Reading / Writing / Waiting` | 0 / 1 / 3 | 正在讀請求 / 正在回傳（我按 F5 那次）/ 閒著等下一個請求 |

**按 F5，第三個數字一直往上加**。這種只增不減、記「總共發生過幾次」的數字叫**計數器（Counter）**，只有 nginx 重啟才歸零。

> [!tip] 只有我一個人，為什麼有 4 條連線？
> 瀏覽器和 Codespaces 的轉發會用 **keep-alive**：連線用完先不關，留著給下一次請求，比較快。那 3 條 `Waiting` 就是這種先留著的連線。

## 動作 07：找一個服務，把狀態轉成 Prometheus 要的格式

Prometheus 看不懂 nginx 那四行。nginx 官方有現成的轉換工具 **nginx-prometheus-exporter**。在 `compose.yaml` 最下面加一個服務（前面空兩格，跟 `cxcxc-web` 對齊）：

![compose.yaml：8081 和 cxcxc-exporter 都加好了](../attachments/lab23/02-compose-8081-exporter.jpg)

```yaml
  cxcxc-exporter:
    image: nginx/nginx-prometheus-exporter:1.5.1
    environment:
      SCRAPE_URI: http://cxcxc-web:8081/stub_status
    ports:
      - "9113:9113"
    depends_on:
      - cxcxc-web
```

| 設定 | 意思 |
|---|---|
| `image` | nginx 官方的轉換工具，鎖定 1.5.1 |
| `environment` → `SCRAPE_URI` | **環境變數**：容器啟動時交給它的設定。同一個映像檔換個網址就能讀別的網站。官方範例是寫在啟動參數 `--nginx.scrape-uri`，效果一樣 |
| `http://cxcxc-web:8081/...` | 用**服務名稱**找網站，不用查 IP |
| `"9113:9113"` | exporter 的標準 port，開出來看結果 |
| `depends_on` | 先開網站，再開 exporter |

> [!warning] 不能寫 localhost:8081
> 在 exporter 容器裡，`localhost` 是它**自己**，裡面沒有 nginx。和 [[labs/Lab20-多個服務的地圖|Lab20]] 的 localhost 陷阱一樣。

> [!note] 縮排檢查
> 我請 Claude 幫忙看過：第 17 行註解多縮了幾格，但 YAML 會忽略 `#` 註解，不影響。其餘 `cxcxc-exporter:` 2 格、底下 4 格、`SCRAPE_URI` 和清單 6 格，都正確。

## 動作 08：把 exporter 開起來，網站不受影響

```bash
docker compose up -d
docker compose ps
```

![網站 Running、exporter Started](../attachments/lab23/05-up-exporter.png)

| 看到 | 意思 |
|---|---|
| `Image nginx/nginx-prometheus-exporter:1.5.1 Pulled 3.7s` | 下載 exporter 映像檔 |
| `Container cxcxc-cxcxc-web-1 Running 0.0s` | **網站沒有重建**，訪客不受影響 |
| `Container cxcxc-cxcxc-exporter-1 Started` | 新服務開起來 |
| exporter CREATED `4 seconds ago`、網站 `6 minutes ago` | 網站還是動作 05 那個容器 |

> [!tip] up -d 只動該動的
> 新加的服務 → 建立；有改到的 → 重建；沒改到的 → 保持 Running。所以加監控不用把網站停下來。

## 動作 09：對照轉換前後，找出我們要的兩個數字

連接埠 9113 → 地球圖示 → 網址補上 `/metrics`，用 Ctrl+F 找。

![9113/metrics：nginx_http_requests_total 9、nginx_up 1](../attachments/lab23/06-metrics.png)

| 格式 | 意思 |
|---|---|
| `# HELP 名稱 說明` | 這個名稱是什麼 |
| `# TYPE 名稱 counter／gauge` | `counter` 只會往上加；`gauge` 會上下變動 |
| `名稱 數字` | 真正的資料 |
| `名稱{key="value",...} 數字` | 大括號是**標籤（label）**，附加資訊。單元二會看到 `job="cxcxc-web"` |

| 名稱 | 我的值 | 意思 | 從哪來 |
|---|---|---|---|
| **`nginx_up`** | 1 | exporter 讀得到狀態頁 = 1，讀不到 = 0 → **網站活著嗎** | exporter 自己判斷 |
| **`nginx_http_requests_total`** | 9 | 累計請求數（counter） | 8081 那頁的**第三個數字** |

其他像 `nginx_connections_active`、`nginx_connections_waiting` 也是那四行換了名字；`go_`、`process_` 開頭的是 exporter 這個程式自己的狀態，這次用不到。

**為什麼是 9 不是 6？** 看完 8081 之後我又按了 F5，而且每打開一次 `/metrics`，exporter 就去讀一次狀態頁，這也算一個請求。

## 動作 10：確認數字會跟著訪客變動

8080 首頁按 5 次 F5 → 回 9113/metrics 按 F5：**9 → 16**。

| 多出來的 7 個 | 次數 |
|---|---|
| 8080 按 F5 | 5 |
| 這次打開 `/metrics`，exporter 去讀狀態頁 | 1 |
| 其他（例如瀏覽器自動要 `/favicon.ico`） | 約 1 |

> [!tip] 沒人逛網站，數字也會自己長
> exporter 每讀一次狀態頁就算一次請求。2-1 接上 Prometheus 後它每 5 秒抓一次，所以沒人時每分鐘也會多 12 個，2-2 用 `rate()` 算出來約 **0.2 個/秒** 就是這樣來的。

![連接埠分頁：8080、8081、9113](../attachments/lab23/07-ports-3.jpg)

1-1 結束時連接埠只有 8080，現在三個：**8080 訪客、8081 狀態頁、9113 metrics**。單元二會再加 9090。

---

## 執行紀錄

| 動作 | 結果 |
|---|---|
| 05 | 網站重建，PORTS 多 `8081->8081` |
| 06 | `/stub_status`：Active 4、`6 6 6` |
| 08 | exporter Started，網站 Running（沒重建） |
| 09 | `nginx_up 1`、`nginx_http_requests_total 9` |
| 10 | F5 五次後 9 → 16 |

## 指令速查

| 指令／網址 | 做什麼 |
|---|---|
| `docker compose up -d` | 新服務建立、改到的重建、沒改的不動 |
| `docker compose ps` | 看兩個容器的狀態和 PORTS |
| `…-8081.app.github.dev/stub_status` | nginx 原始狀態 |
| `…-9113.app.github.dev/metrics` | exporter 轉好的 Prometheus 格式 |

## 名詞

| 名詞 | 意思 |
|---|---|
| stub_status | nginx 內建的簡易狀態頁模組 |
| exporter | 把某個軟體的狀態翻譯成 Prometheus 格式的小服務 |
| metrics | 一行一個「名稱 數字」的監控資料 |
| counter | 只增不減的累計數（例：`nginx_http_requests_total`） |
| gauge | 會上下變動的當下值（例：`nginx_up`、`nginx_connections_active`） |
| label | 大括號裡的附加資訊，用來分辨同名數字是誰的 |

## 遇到的問題

| 狀況 | 原因 | 解法 |
|---|---|---|
| `up -d` 只顯示 Started，沒有講義說的 Recreated | 新版 compose 輸出精簡 | 看 `ps` 的 CREATED 是不是剛剛，就知道有沒有重建 |
| 打開 8081 首頁是 404 | 8081 只設定了 `/stub_status` | 網址補上 `/stub_status` |
| `/metrics` 的請求數比按的次數多 | exporter 讀狀態頁、瀏覽器要 favicon 也算請求 | 正常，這正是 2-2 沒人時約 0.2/秒的原因 |

## 相關

- 上一節：[[labs/Lab22-Prometheus開好練習網站|Lab22 開好練習網站]]
- localhost 陷阱、用服務名字找：[[labs/Lab20-多個服務的地圖|Lab20]]、[[labs/Lab21-多服務compose與健康檢查|Lab21]]
- 下一節：2-1 寫 `prometheus.yml`，讓 Prometheus 每 5 秒來 `cxcxc-exporter:9113` 抓
