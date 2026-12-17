---
title: Lab14 換掉容器，資料也要留著：-v 掛載資料夾（Docker 講義 2-2）
date: 2026-12-17
tags: [docker, container, nginx, volume, bind-mount, lab]
type: lab
course: docker
created: 2026-12-17
updated: 2026-12-17
---

照 Docker 講義 2-2（動作 15～18）：先證明**容器刪掉，裡面改過的東西就不見**；再把網站內容放在主機的 `site` 資料夾，用 `-v` 掛進 nginx 容器。之後在編輯器改檔案，網頁馬上跟著變；容器刪掉重開，內容還在。

> [!info] 成果
> - `docker rm -f web` 重開 → 施工中不見，變回 Welcome to nginx
> - 主機建 `site/index.html`，`-v "$PWD/site":/usr/share/nginx/html` 掛進容器 → **Hello from site folder**
> - 編輯器改成 **Hello again**，不重開容器就生效；`rm -f` 再重開，Hello again 還在

> [!note] 截圖
> 全部是我自己 Codespace 和 Chrome 的畫面。動作 15 的 Welcome 頁沿用 Lab12 那張（畫面一樣）。

## 本節流程

```
15 docker rm -f web → docker run ...          施工中不見了
16 mkdir site → echo > site/index.html → ls   內容放到主機上
17 docker rm -f web → docker run ... -v ...    把 site 掛進容器
18 編輯器改 site/index.html → F5               網頁跟著變；rm -f 重開也還在
```

---

## 動作 15：刪掉重開，看看首頁還在不在

```bash
docker rm -f web
docker run -d --name web -p 8080:80 nginx
```

![rm -f 刪掉 web，用一樣的指令重開](../attachments/lab14/01-rm-f-rerun.png)

| 指令 | 意思 |
|---|---|
| `docker rm -f web` | **強制刪除**：web 還在跑，一般 `rm` 會被拒絕；`-f`（force）先停再刪 |
| `docker run ...` | 跟動作 08 一模一樣 |

- 新容器編號 `b30197da6e7d...`，跟舊的 `0046e461a6d2` 不同：是**全新的容器**
- 這次沒有下載，nginx 映像檔已經在主機上
- 瀏覽器 F5，**施工中不見了**：

![又變回 Welcome to nginx!](../attachments/lab14/01b-back-to-welcome.png)

```
nginx 映像檔（唯讀，永遠是原廠 Welcome 頁）
   │ docker run
   ▼
舊容器 = 映像檔 ＋ 可寫層 ← 施工中改在這一層
   ✕ docker rm：可寫層跟著容器被刪
新容器 = 從映像檔重新開始 → 又是 Welcome 頁
```

> [!warning] 結論
> 容器是**拋棄式**的，在容器裡改的東西存在那個容器的**可寫層**。**重要資料不能只放在容器裡。**

## 動作 16：在主機上準備網站內容

```bash
mkdir site
echo "<h1>Hello from site folder</h1>" > site/index.html
ls site
```

![主機上建 site 資料夾和首頁](../attachments/lab14/02-mkdir-site.png)

![檔案總管多了 site/index.html，U = Untracked（Git 還沒追蹤的新檔）](../attachments/lab14/04-explorer-site.png)

| | 動作 14 | 動作 16 |
|---|---|---|
| 提示字元 | `#`（在容器裡） | `$`（在主機上） |
| 檔案在哪 | 容器的可寫層 | **Codespace 主機的資料夾** |
| 刪容器之後 | ❌ 不見 | ✅ 還在 |

這時網頁**還不會變**：nginx 容器不知道主機有這個資料夾。

## 動作 17：把 site 資料夾接進容器

```bash
docker rm -f web
docker run -d --name web -p 8080:80 -v "$PWD/site":/usr/share/nginx/html nginx
```

![加上 -v 重開 web](../attachments/lab14/03-run-with-volume.png)

```
-v  "$PWD/site"  :  /usr/share/nginx/html
    └ 主機資料夾 ┘     └── 容器裡的位置 ──┘
```

| 部分 | 意思 |
|---|---|
| `-v` | volume，**掛載**。跟 `-p` 一樣**左邊主機、右邊容器** |
| `$PWD` | 目前所在的資料夾，這裡是 `/workspaces/docker-study-blog` |
| `"$PWD/site"` | `-v` 左邊**要寫完整路徑**，用 `$PWD` 組出來；加雙引號防路徑有空白 |
| `/usr/share/nginx/html` | nginx 放網頁的資料夾（動作 13 看過） |

瀏覽器 F5 → **Hello from site folder**。

```
主機 /workspaces/docker-study-blog/site/index.html
                ║ 同一份檔案
容器 /usr/share/nginx/html/index.html
```

> [!note] 掛載不是複製
> 容器裡的資料夾**直接指向**主機的 site，映像檔原本的 Welcome 頁被「蓋住」。驗證：`docker exec web cat /usr/share/nginx/html/index.html`。

## 動作 18：改外面的檔案，網頁跟著變

1. 檔案總管點開 `site/index.html`
2. 改成 `<h1>Hello again</h1>`，**Ctrl + S**
3. 瀏覽器 F5

![不用重開容器，網頁直接變 Hello again](../attachments/lab14/05-hello-again.png)

**加碼驗證**：再 `docker rm -f web` + 同一行 `docker run ... -v ...` 重開（新容器 `9f9d941976cc...`），F5 **還是 Hello again**。

| | 動作 15（沒掛載） | 動作 18（有掛載） |
|---|---|---|
| 改的位置 | 容器的可寫層 | **主機的 site 資料夾** |
| `rm -f` 再重開 | ❌ 變回 Welcome | ✅ Hello again 還在 |
| 原因 | 可寫層跟著容器被刪 | **檔案本來就不在容器裡** |

> [!tip] 開發時最常用的方式
> **程式碼放主機、用編輯器改，容器只負責跑**。4-2 的 compose 會用同樣方法，讓部落格文章一存檔、預覽就更新。

---

## 指令速查

| 指令 | 用途 |
|---|---|
| `docker rm -f 名字` | 強制刪除容器（在跑也刪） |
| `docker run -v 主機路徑:容器路徑 ...` | 把主機資料夾掛進容器 |
| `$PWD` | 目前所在資料夾的完整路徑 |
| `mkdir 資料夾` | 建資料夾 |

## 目前學過的 run 參數

| 參數 | 作用 | 方向 |
|---|---|---|
| `-d` | 背景跑 | |
| `--name` | 取名 | |
| `-p 8080:80` | 接連接埠 | 主機:容器 |
| `-v 主機:容器` | 掛資料夾 | 主機:容器 |

## 相關
- [[labs/Lab13-Docker容器檢測logs與exec]]：Docker 講義 2-1，logs、exec、在容器裡改首頁（就是動作 15 不見的那頁）
- 下一節：Lab15 設定容器應用的打造規範（Docker 講義 3-1：Dockerfile、docker build）
