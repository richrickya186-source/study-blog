---
title: Lab12 讓別人用瀏覽器看到容器內的網路應用（Docker 講義 1-2）
date: 2026-12-17
tags: [docker, container, nginx, port, codespaces, lab]
type: lab
course: docker
created: 2026-12-17
updated: 2026-12-17
---

照 Docker 講義 1-2（動作 08～11）：用 nginx 映像檔在**背景**跑一個網站容器、取名 `web`、把主機的 8080 接到容器的 80，從 Codespaces 的「連接埠」用瀏覽器打開；再練習 `stop` 收工、`start` 原樣開回來，不用重打一長串參數。

> [!info] 成果
> - `docker run -d --name web -p 8080:80 nginx`：自動拉 `nginx:latest`，容器 `0046e461a6d2` 在背景跑
> - 從連接埠分頁打開 8080，看到 **Welcome to nginx!**
> - `docker stop web` → Exited、網頁連不上；`docker start web` → Up、網頁回來
> - 分清楚 `run` 和 `start`、`stop` 和 `rm`

> [!note] 截圖
> 終端機的三張是我自己 Codespace 的畫面；連接埠分頁和 nginx 首頁兩張是 Claude 開同一台 Codespace 截的。

## 本節流程

```
08 docker run -d --name web -p 8080:80 nginx → docker ps   背景跑、接上門
09 連接埠分頁 → 8080 → 在瀏覽器中開啟                       看到網頁
10 docker stop web → docker ps -a                          收工（停下來）
11 docker start web → docker ps                            隔天原樣開回來
```

---

## 動作 08：讓網站在背景一直跑，並接上主機的門

```bash
docker run -d --name web -p 8080:80 nginx
docker ps
```

![nginx 自動拉下來，web 在背景跑](../attachments/lab12/01-docker-run-nginx.png)

| 參數 | 意思 |
|---|---|
| `-d` | **detached，在背景跑**，終端機馬上還給我 |
| `--name web` | 幫容器取名 **web**，之後用名字操作，不用查編號 |
| `-p 8080:80` | **連接埠對應**：主機 8080 → 容器 80 |
| `nginx` | 映像檔，常用的網頁伺服器；沒寫標籤 = `nginx:latest` |

```
外面的瀏覽器 → 主機:8080 ──轉接──→ 容器:80（nginx 在這裡等）
              └ 冒號左邊 ┘         └ 冒號右邊 ┘
```

容器有自己獨立的網路，外面預設連不進去。`-p` 就像在主機牆上開一扇門，接一條管子通到容器裡。**左邊主機、右邊容器**。

| 輸出 | 意思 |
|---|---|
| `Pull complete`、`Downloaded newer image for nginx:latest` | 主機沒有 nginx，**run 會自動先 pull** |
| 一長串 `0046e461a6d2...` | `-d` 背景跑時印出新容器的完整編號 |
| STATUS `Up About a minute` | 正在跑。跟 1-1 的 node 容器不同，nginx 是**一直開著的服務** |
| PORTS `0.0.0.0:8080->80/tcp, [::]:8080->80/tcp` | 門接好了：`0.0.0.0` 是 IPv4 所有網卡，`[::]` 是 IPv6 |

## 動作 09：用瀏覽器打開網站

下方面板 **連接埠** 分頁 → 8080 那一列 → 滑鼠移上去點 **地球圖示「在瀏覽器中開啟」**。

![連接埠分頁：8080 轉發中，可見度 Private](../attachments/lab12/02-ports-8080.png)

![Welcome to nginx!（網址 https://effective-memory-wvgxrv44p6rxcjvq-8080.app.github.dev）](../attachments/lab12/03-welcome-nginx.png)

網址**不是 localhost**，因為 Docker 跑在 GitHub 的雲端機器上，Codespaces 幫忙轉發：

```
我的瀏覽器 → https://effective-memory-...-8080.app.github.dev
          → Codespace 主機:8080 → web 容器:80
```

| 連接埠欄位 | 意思 |
|---|---|
| 轉送位址 | Codespaces 給的轉發網址，結尾 `-8080.app.github.dev` |
| 執行中的處理程序 | `docker-proxy`：Docker 負責把 8080 轉進容器 |
| 可見度 **Private** | 只有登入我自己 GitHub 帳號才看得到 |

> [!tip] 要給同學看
> 連接埠那一列按右鍵 → **連接埠可見度** → Public。練習時維持 Private 比較安全。

## 動作 10：今天先收工

```bash
docker stop web
docker ps -a
```

![stop 後 STATUS 變 Exited，PORTS 空了](../attachments/lab12/04-docker-stop.png)

- `docker stop web` 印出 `web` 就是停好了（nginx 會先收尾，約 1～10 秒）
- STATUS 從 `Up` 變 **`Exited (0)`**，**PORTS 欄變空**：容器停了，門暫時沒在用
- 瀏覽器按 F5 → **連不上**

| 指令 | 比喻 | 容器還在嗎？ |
|---|---|---|
| `docker stop web` | 關機 | ✅ 還在，名字、`-p 8080:80` 設定都留著 |
| `docker rm web` | 把電腦丟掉 | ❌ 不見了，要重打一整串 `docker run` |

> [!note] 兩種「結束」
> 1-1 的 node 容器是**做完事自己結束**；nginx 是**一直開著的服務**，要用 `stop` 叫它停。

## 動作 11：隔天直接開回來

```bash
docker start web
docker ps          # 我打的是 docker ps -a，結果一樣看得到 web
```

![start 後 STATUS 回到 Up，PORTS 回來了](../attachments/lab12/05-docker-start.png)

- STATUS 變回 **`Up 9 seconds`**，PORTS 又出現 `0.0.0.0:8080->80/tcp`
- 瀏覽器 F5 → **Welcome to nginx!** 回來了
- 容器編號還是 `0046e461a6d2`、CREATED 是 12 分鐘前：**同一個容器**重新開機，不是新的

設定是在 `docker run` **建立容器時**就寫進去的，`stop` 沒刪設定，所以 `start` 全部照舊。

| 指令 | 對象 | 做什麼 |
|---|---|---|
| `docker run` | **映像檔** | 每打一次就**做出一個新容器**並啟動 |
| `docker start` | **已存在的容器** | 把停掉的容器重新開起來 |

> [!warning] 想重開卻又打 run
> 再打一次 `docker run -d --name web ...` 會出現 `Conflict. The container name "/web" is already in use`：叫 web 的容器還在（只是停著）。要用 **start**。

---

## 指令速查

| 指令 | 用途 |
|---|---|
| `docker run -d 映像檔` | 在背景跑容器 |
| `docker run --name 名字 ...` | 幫容器取名 |
| `docker run -p 主機:容器 ...` | 把主機連接埠接到容器連接埠 |
| `docker stop 名字` | 停止容器（設定保留） |
| `docker start 名字` | 重新啟動已停止的容器 |

## 1-1 + 1-2 容器生命週期

```
映像檔 ──docker run──▶ Up（在跑）
Up     ──docker stop──▶ Exited（停著，設定還在）
Exited ──docker start─▶ Up
Exited ──docker rm────▶ 刪除了（映像檔還在）
```

## 相關
- [[labs/Lab11-Docker映像檔與容器]]：Docker 講義 1-1，pull、images、run、ps、rm
- 下一節：Lab13 容器應用的檢測（Docker 講義 2-1：logs、exec）
