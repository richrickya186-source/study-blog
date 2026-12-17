---
title: Lab13 容器應用的檢測：logs 與 exec（Docker 講義 2-1）
date: 2026-12-17
tags: [docker, container, nginx, logs, exec, lab]
type: lab
course: docker
created: 2026-12-17
updated: 2026-12-17
---

照 Docker 講義單元二 2-1（動作 12～14）：網站出狀況時，先用 `docker logs` 看**請求有沒有進來**，再用 `docker exec` **進到正在跑的容器裡**看網站送出的檔案，最後直接在容器裡把首頁改成「施工中」。

> [!info] 成果
> - `docker logs web`：看到 nginx 啟動、停止、重開的紀錄，以及每次網頁請求的 `GET / ... 200`
> - `docker exec -it web sh` 進容器，`/usr/share/nginx/html` 裡有 `50x.html`、`index.html`
> - 用 `echo ... >` 把首頁改成 **Blog under construction**，`exit` 後容器繼續跑

> [!note] 截圖
> 動作 13 的 cat 結尾、動作 14 的 echo/exit 和施工中網頁是我自己的畫面。`docker logs` 和 `exec + ls` 兩張是 Claude 開同一台 Codespace 另開終端機重打的（唯讀指令，沒有改到東西）。

## 本節流程

```
12 docker logs web                         請求有沒有進來？
13 docker exec -it web sh → ls → cat        進容器看網頁檔案
14 echo "<h1>...</h1>" > index.html → exit  直接改首頁，離開容器
```

---

## 動作 12：看容器留下的紀錄

```bash
docker logs web
```

![docker logs：nginx 停止、重開，以及兩次網頁請求](../attachments/lab13/01-docker-logs.png)

紀錄裡看得到這個容器的整段經歷：

| 時間（UTC） | 紀錄 | 發生什麼事 |
|---|---|---|
| 06:13:49 | `worker process ... exited`、`exit` | 動作 10 `docker stop web` |
| 06:16:15 | `Configuration complete; ready for start up`、`start worker processes` | 動作 11 `docker start web` |
| 06:20:41 | `GET / HTTP/1.1" 200 896 ... Claude/19.28495.1` | Claude 內建瀏覽器開網站截圖 |
| 06:30:59 | `GET / HTTP/1.1" 200 33 ... Chrome/158` | 我用 Chrome 看施工中頁面 |

UTC + 8 = 台灣時間，06:13 就是 14:13。

**一行請求拆開來看：**

| 部分 | 意思 |
|---|---|
| `172.17.0.1` | 從 Docker 內部網路閘道進來（主機轉進容器） |
| `[17/Dec/2026:06:30:59 +0000]` | 時間 |
| `"GET / HTTP/1.1"` | 要求首頁 `/` |
| **`200`** | **HTTP 狀態碼，成功** |
| `896` / `33` | 回傳的 bytes：原本 nginx 首頁 896，施工中頁面只有 33 |
| `"Mozilla/5.0 ... Chrome/158"` | User-Agent：用什麼瀏覽器來的，連 Claude 的瀏覽器都看得出來 |

> [!note] 紀錄從哪來
> 容器裡的程式把訊息印到**標準輸出（stdout）**，Docker 就幫忙收起來；`docker logs` 把收起來的印出來。容器 stop 再 start，舊紀錄還在。

> [!tip] 看到 `GET /favicon.ico ... 404`
> 瀏覽器自動要網站小圖示，nginx 預設沒有，回 404 找不到，正常。

## 動作 13：進到容器裡看首頁檔案

```bash
docker exec -it web sh
ls /usr/share/nginx/html
cat /usr/share/nginx/html/index.html
```

![exec 進容器，提示字元變成 #，ls 看到兩個檔案](../attachments/lab13/02-exec-ls.png)

| 部分 | 意思 |
|---|---|
| `docker exec` | 在**已經在跑**的容器裡執行指令 |
| `-i` | interactive，可以輸入 |
| `-t` | 配一個終端機（tty），畫面才正常 |
| `web` | 進哪個容器 |
| `sh` | 開一個 shell |

- 提示字元變成 **`#`**：現在在容器裡，root 身分
- `ls`：**`50x.html`**（出錯頁）、**`index.html`**（首頁）
- `cat`：印出的 HTML 有 `<h1>Welcome to nginx!</h1>`，就是瀏覽器看到的那一頁

| 指令 | 對象 | 做什麼 |
|---|---|---|
| `docker run` | 映像檔 | 做出**新容器**並啟動 |
| `docker exec` | **正在跑**的容器 | 在裡面**多執行一個指令** |

`/usr/share/nginx/html` 是 nginx 放網頁的預設資料夾，2-2 會把自己的資料夾掛到這裡。

## 動作 14：先放一頁施工中

```bash
echo "<h1>Blog under construction</h1>" > /usr/share/nginx/html/index.html
exit
```

![cat 的結尾、在容器裡 echo 改首頁、exit 回主機](../attachments/lab13/03-cat-echo-exit.png)

| 部分 | 意思 |
|---|---|
| `echo "..."` | 印出文字 |
| `>` | **重新導向**：寫進檔案，**整個覆蓋**原本內容 |
| `exit` | 離開容器的 shell，回到 Codespace 主機 |

- `echo` 沒有輸出：文字都寫進檔案了
- `exit` 後提示字元變回 `@richrickya186-source ➜ ...$`
- 瀏覽器 F5：

![施工中頁面](../attachments/lab13/04-under-construction.png)

> [!note] exit 只關掉自己開的 sh
> 容器的主程式是 **nginx**，不是 exec 進去的 `sh`。`exit` 關的是 sh，容器照樣 `Up`（`docker ps` 確認：Up 17 minutes）。

> [!tip] 先用英文
> nginx 預設沒宣告中文編碼，中文可能變亂碼。

> [!warning] 伏筆
> 這次是**直接改容器裡的檔案**。2-2 會看到：容器刪掉重開，這個修改就不見了。

---

## 指令速查

| 指令 | 用途 |
|---|---|
| `docker logs 名字` | 看容器的紀錄（stdout） |
| `docker exec -it 名字 sh` | 進到正在跑的容器開 shell |
| `exit` | 離開容器的 shell（容器繼續跑） |
| `echo "文字" > 檔案` | 把文字寫進檔案（覆蓋） |
| `cat 檔案` | 印出檔案內容 |

## 排查網站的順序

```
網站打不開？
1. docker ps         容器有在跑嗎？PORTS 有接好嗎？
2. docker logs 名字   請求有進來嗎？狀態碼是 200 / 404 / 500？
3. docker exec 進去   檔案對不對？
```

## 相關
- [[labs/Lab12-Docker容器網站與連接埠]]：Docker 講義 1-2，run -d -p、stop、start
- 下一節：Lab14 換掉容器，資料也要留著（Docker 講義 2-2：volume 掛載）
