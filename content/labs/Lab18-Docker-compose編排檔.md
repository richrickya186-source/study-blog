---
title: Lab18 用編排檔管理容器應用：docker compose（Docker 講義 4-2）
date: 2026-12-17
tags: [docker, docker-compose, yaml, volume, quartz, lab]
type: lab
course: docker
created: 2026-12-17
updated: 2026-12-17
---

照 Docker 講義 4-2（動作 34～40），也是整份講義的最後一節：把一長串 `docker run` 參數寫成 **compose.yaml**，用 `docker compose up -d` 一行開啟寫作版、改文章不用重建、`docker compose down` 一行收工，最後清掉練習用的 nginx 映像檔。**整份講義 40 個動作全部完成。**

> [!info] 成果
> - `compose.yaml`：服務 writer，`build: .`、8080 + 3001、`./content` 掛進容器
> - `up -d` 自動建網路 `docker-study-blog_default`、容器 `docker-study-blog-writer-1`
> - 改文章存檔 → 不用重建，**按 F5** 就是新內容
> - `down` 一行刪掉容器和網路；`docker rmi nginx` 清掉練習用映像檔

> [!note] 截圖
> compose down、docker rmi 是我自己的畫面；compose.yaml 內容和 git status 是 Claude 在 down 之後用查看指令截的。`compose up`、`compose ps` 執行時的畫面沒有截到（容器已經 down 了）。

## 本節流程

```
34 docker rm -f blog site jolly_dhawan → docker ps     收掉手動開的
35 新增 compose.yaml                                    長指令寫成檔案
36 docker compose up -d → docker compose logs -f        照檔案開寫作版
37 改文章存檔 → F5                                       預覽更新，不用重建
38 docker compose ps                                     只看這份 compose 的容器
39 docker compose down → docker ps -a                    一行收工
40 docker images → docker rmi nginx                      清掉練習用映像檔
```

---

## 動作 34：收掉手動開的容器

```bash
docker rm -f blog site jolly_dhawan
docker ps
```

講義只寫 blog 和 site；動作 32 多開了 8082 的 `jolly_dhawan`，一起收。**刪容器不刪映像檔**。

## 動作 35：把一長串指令寫成編排檔

最上層新增 **`compose.yaml`**：

![compose.yaml](../attachments/lab18/01-compose-yaml.png)

```yaml
services:
  writer:
    build: .
    ports:
      - "8080:8080"
      - "3001:3001"
    volumes:
      - ./content:/usr/src/app/content
```

| compose.yaml | 等於指令裡的 | 意思 |
|---|---|---|
| `services:` | | 服務（容器）清單 |
| `writer:` | `--name` | 服務名稱 |
| `build: .` | `docker build .` | 用目前資料夾的 Dockerfile（寫作版）建映像檔 |
| `ports:` | 每行一個 `-p` | 連接埠對應 |
| `volumes:` | `-v` | 掛載；`./` = compose.yaml 所在資料夾，**可以寫相對路徑** |

| 連接埠 | 用途 |
|---|---|
| 8080 | Quartz 預覽網站 |
| 3001 | 通知瀏覽器自動重新整理（WebSocket） |

> [!warning] YAML 縮排
> 只能用**空格**、不能用 Tab，每層多 2 個空格。

## 動作 36：照編排檔開啟寫作版

```bash
docker compose up -d
docker compose logs -f
```

| 指令 | 意思 |
|---|---|
| `docker compose up -d` | 照 compose.yaml 建好、在背景開起來（自動找目前資料夾的 compose.yaml） |
| `docker compose logs -f` | 追蹤這份 compose 管的所有容器紀錄 |

| compose 自動做的 | 名稱規則 |
|---|---|
| 網路 `docker-study-blog_default` | 資料夾名稱_default；同一份 compose 的服務可用服務名稱互連 |
| 容器 `docker-study-blog-writer-1` | 專案-服務-編號 |
| 映像檔 `docker-study-blog-writer` | 專案-服務 |

看到 `Started a Quartz server listening at http://localhost:8080` → Ctrl+C → 連接埠分頁開 8080。

## 動作 37：改文章，預覽自己更新

改 content 裡一篇文章、Ctrl+S → **不用重新建置**，內容就更新了。

```
編輯器存檔 → (volumes) 容器看到新檔 → Quartz 只重建網頁
          → (3001) 通知瀏覽器重新整理
```

| | 正式版 v2（3-2） | 寫作版 compose |
|---|---|---|
| 改文章後 | 要重新 build | 存檔就更新 |
| 文章 | 建置時複製進映像檔 | 掛載主機資料夾 |

### 實際結果：要按 F5 才更新

| 檢查 | 結果 | 代表 |
|---|---|---|
| F5 後內容變了 | ✅ | volumes 掛載成功、Quartz 有自動重建 |
| 畫面自己跳 | ❌ | 通知通道沒接上 |

Quartz 預覽頁通常去連 `localhost:3001` 收通知，但瀏覽器眼中的 localhost 是**我自己的 Windows 電腦**，Quartz 跑在 **GitHub 雲端的 Codespace**。網頁本身走 Codespaces 轉發網址（`...-8080.app.github.dev`）看得到，通知通道沒走那條路。在自己電腦跑 Docker 就不會有這問題。

## 動作 38：看編排檔開的容器狀態

```bash
docker compose ps
```

| 欄位 | 內容 |
|---|---|
| NAME | `docker-study-blog-writer-1` |
| IMAGE | `docker-study-blog-writer` |
| SERVICE | `writer` |
| PORTS | 3001、8080 |

| 指令 | 列出 |
|---|---|
| `docker ps` | 主機上所有正在跑的容器 |
| `docker compose ps` | **只列這份 compose.yaml 管的** |

## 動作 39：一行收工

```bash
docker compose down
docker ps -a
```

![down 2/2：容器和網路都刪了，ps -a 是空的](../attachments/lab18/05-compose-down.png)

| down 做了 | 手動要打 |
|---|---|
| 停止容器 | `docker stop docker-study-blog-writer-1` |
| 刪除容器 | `docker rm docker-study-blog-writer-1` |
| 刪除網路 | `docker network rm docker-study-blog_default` |

| down 之後 | |
|---|---|
| 容器、網路 | ❌ 刪了 |
| 映像檔 `docker-study-blog-writer` | ✅ 還在，下次 up 不用重建 |
| content 文章 | ✅ 還在（本來就在主機） |

```
早上  docker compose up -d    開工
寫作  改文章存檔、F5           預覽更新
晚上  docker compose down     收工
```

## 動作 40：清掉練習用的映像檔

```bash
docker images
docker rmi nginx
```

![rmi 刪掉 nginx:latest](../attachments/lab18/06-rmi-nginx.png)

| 指令 | 刪什麼 |
|---|---|
| `docker rm` | 容器（動作 07） |
| `docker rmi` | 映像檔（動作 40） |

- `Untagged: nginx:latest` + `Deleted: sha256:de707b...`：沒有容器在用，順利刪除
- 還有容器在用的映像檔刪不掉，會提示先刪容器
- `study-blog:v2` 用的是 `nginx:alpine`，跟 `nginx:latest` 不同，不受影響

### 最後的映像檔

| IMAGE | DISK USAGE | 說明 |
|---|---|---|
| `docker-study-blog-writer:latest` | **939MB** | compose 建的寫作版 |
| `node:22-slim` | 329MB | 基底 |
| `study-blog:v1` | 1.53GB | 寫作版（3-1） |
| `study-blog:v2`、`yooodocker/study-blog:v2` | 105MB | 正式版（同一個 ID） |

> [!tip] 同一份 Dockerfile，writer 比 v1 小 600MB
> writer 和 v1 都用寫作版 Dockerfile，但 writer 是在 **3-2 加了 .dockerignore 之後**才建的：`COPY . .` 不再把主機的 node_modules 搬進去。**.dockerignore 的效果在這裡看得最清楚。**

---

## 收尾：還沒 commit 的檔案

![git status --short](../attachments/lab18/07-git-status-short.png)

| 狀態 | 檔案 |
|---|---|
| `M` | 第一篇文章（3-2、4-2 改過） |
| `??` | `.dockerignore`、`Dockerfile.site`、`compose.yaml` |

講義沒要求 commit；要推回 GitHub 時再 `git add`、`git commit`、`git push`。

## 指令速查

| 指令 | 用途 |
|---|---|
| `docker compose up -d` | 照 compose.yaml 建置並在背景啟動 |
| `docker compose logs -f` | 追蹤 compose 服務的紀錄 |
| `docker compose ps` | 只列這份 compose 的容器 |
| `docker compose down` | 停止並刪除容器和網路 |
| `docker rm -f 名字1 名字2 ...` | 一次刪多個容器 |
| `docker rmi 映像檔` | 刪映像檔 |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| 改文章後畫面不會自己跳 | Codespaces 環境下，預覽頁連的 localhost:3001 是自己電腦，不是 Codespace | 手動 F5；內容已更新 |
| 多一個 jolly_dhawan 容器 | 動作 32 用 8082 模擬同事 | 動作 34 一起 `rm -f` |

## 整份講義回顧（Lab11～Lab18）

| 節 | Lab | 學到的 |
|---|---|---|
| 1-1 | [[labs/Lab11-Docker映像檔與容器]] | pull、images、run、ps、rm |
| 1-2 | [[labs/Lab12-Docker容器網站與連接埠]] | -d、--name、-p、stop、start |
| 2-1 | [[labs/Lab13-Docker容器檢測logs與exec]] | logs、exec |
| 2-2 | [[labs/Lab14-Docker掛載資料夾volume]] | 可寫層、-v 掛載 |
| 3-1 | [[labs/Lab15-Dockerfile與docker-build]] | Dockerfile、build |
| 3-2 | [[labs/Lab16-映像檔瘦身與建置快取]] | 快取、.dockerignore、多階段、除錯 |
| 4-1 | [[labs/Lab17-DockerHub交付映像檔]] | login、tag、push |
| 4-2 | Lab18（本篇） | compose up／ps／down、rmi |
