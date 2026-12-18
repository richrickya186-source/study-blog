---
title: Docker
date: 2026-12-18
tags: [docker, container, devops]
type: concept
course: docker
created: 2026-12-18
updated: 2026-12-18
---

Docker 把**程式和它需要的整個執行環境**（作業系統檔案、語言版本、套件、設定）打包成一個**映像檔（image）**，在任何裝了 Docker 的機器上都能用同一個映像檔跑出一模一樣的**容器（container）**。解決的就是「在我電腦可以跑，到你那邊就壞掉」。

> [!tip] 一句話比喻
> 映像檔是**食譜**，容器是**照食譜做出來的菜**。同一份食譜可以做很多盤；菜吃完丟掉（刪容器），食譜還在。

## 映像檔 vs 容器

| | 映像檔 image | 容器 container |
|---|---|---|
| 是什麼 | 唯讀的打包檔 | 用映像檔跑起來的執行個體 |
| 狀態 | 放著不會動 | 正在跑（Up）或停著（Exited） |
| 數量 | 一個 | 一個映像檔可以跑出很多個 |
| 清單 | `docker images` | `docker ps -a` |
| 刪除 | `docker rmi` | `docker rm` |
| 實作 | [[labs/Lab11-Docker映像檔與容器\|Lab11]] | [[labs/Lab11-Docker映像檔與容器\|Lab11]]、[[labs/Lab12-Docker容器網站與連接埠\|Lab12]] |

**容器和虛擬機（VM）差在哪？** VM 每台都帶一整個作業系統，開機要幾十秒、佔好幾 GB；容器共用主機的核心，只打包程式需要的檔案，幾秒就啟動。

## 一個容器的一生

```
docker pull  ──▶  映像檔  ──docker run──▶  容器 Up  ──docker stop──▶  Exited
                    ▲                         ▲                         │
               docker build              docker start ◀────────────────┘
              （自己做映像檔）                                docker rm ──▶ 刪掉
```

| 指令 | 做什麼 | 實作 |
|---|---|---|
| `docker pull node:22-slim` | 從 Docker Hub 下載映像檔 | [[labs/Lab11-Docker映像檔與容器\|Lab11]] |
| `docker run -d --name web -p 8080:80 nginx` | 背景跑容器、取名字、接上主機的門 | [[labs/Lab12-Docker容器網站與連接埠\|Lab12]] |
| `docker stop` / `docker start` | 暫停 / 再開**同一個**容器，資料還在 | [[labs/Lab12-Docker容器網站與連接埠\|Lab12]] |
| `docker rm`（`-f` 強制） | 刪掉容器，在裡面改的東西跟著消失 | [[labs/Lab14-Docker掛載資料夾volume\|Lab14]] |
| `docker logs web` | 看容器印出來的紀錄（stdout） | [[labs/Lab13-Docker容器檢測logs與exec\|Lab13]] |
| `docker exec -it web sh` | 進到容器裡面下指令，`exit` 出來容器照樣跑 | [[labs/Lab13-Docker容器檢測logs與exec\|Lab13]] |

> [!warning] run 和 start 不一樣
> `run` 每次都用映像檔**做出一個新容器**；`start` 是把**停著的舊容器**再開起來。一直 `run` 同一個名字會撞名。

## 連接埠：主機的門

`-p 8080:80` = **主機的 8080 → 容器的 80**。容器在自己的小房間裡，外面的瀏覽器要透過主機牆上的門才進得去（[[labs/Lab12-Docker容器網站與連接埠\|Lab12]]）。

| 誰在連 | 網址 | 走哪裡 |
|---|---|---|
| 瀏覽器、主機終端機 | `localhost:8080` | 主機的門 8080 → 容器 80 |
| 同一個 compose 網路裡的另一個容器 | `cxcxc-web`（服務名字，80） | 網路裡直接找，不走主機的門 |

> [!warning] localhost 陷阱
> **每個容器都有自己的 localhost，指的是它自己。** 檢查程式在容器裡打 `localhost:8080`，找到的是自己，結果一直回報網站掛了（假警報）。容器之間要用**服務名字**（[[labs/Lab20-多個服務的地圖\|Lab20]]、[[labs/Lab21-多服務compose與健康檢查\|Lab21]]）。

## 資料要留著：掛載 -v

容器是**拋棄式**的，在容器裡改的東西存在它的可寫層，`rm` 就沒了。重要資料要放在主機上，再**掛進**容器：

```
docker run -v "$PWD/site":/usr/share/nginx/html nginx
```

掛載不是複製，是**直接指向**主機的資料夾：主機改檔案，容器馬上看到，容器砍掉重開資料也還在（[[labs/Lab14-Docker掛載資料夾volume\|Lab14]]）。

## 自己做映像檔：Dockerfile

Dockerfile 是**做映像檔的食譜**，`docker build -t 名字:版本 .` 照著做（最後的 `.` 是「專案在這裡」，漏打就不會建置）。

| 指令 | 意思 |
|---|---|
| `FROM node:22-slim` | 從哪個現成映像檔開始 |
| `WORKDIR /app` | 之後的指令在哪個資料夾做 |
| `COPY . .` | 把專案檔案複製進去 |
| `RUN npm ci` | 建置時執行的指令（裝套件等） |
| `EXPOSE 80` | 說明這個容器用哪個 port（只是說明，不會真的開門） |
| `CMD [...]` | 容器啟動時要跑的程式 |

**多階段建置（multi-stage）**：寫兩個 `FROM`，第一階段用完整工具建置，第二階段只把成品 `COPY --from` 過來。部落格映像檔從 **1.53GB 瘦到 105MB**（[[labs/Lab15-Dockerfile與docker-build\|Lab15]]、[[labs/Lab16-映像檔瘦身與建置快取\|Lab16]]、[[labs/Lab19-從零寫Dockerfile\|Lab19]]）。

**建置快取**：每一行是一層，沒變的層直接用 `CACHED`。所以**越少變動的放越前面**（先 COPY package.json、裝套件，最後才 COPY 文章），改一篇文章只要重做最後一層。`.dockerignore` 排除 node_modules、.git 等不需要的檔案。

## 交付：Docker Hub

Docker Hub 是放映像檔的公開倉庫，就像 GitHub 之於程式碼（[[labs/Lab17-DockerHub交付映像檔\|Lab17]]）：

```
docker tag study-blog:v2 帳號/study-blog:v2   ← 貼上「帳號/」才推得上去
docker push 帳號/study-blog:v2
docker run 帳號/study-blog:v2                  ← 同事一行就跑起來
```

> [!warning] Login Succeeded 不代表是你
> Codespaces 可能預先存了別的帳號，先 `docker logout` 再 `docker login`，用 `docker info | grep -i username` 確認。

## 多個容器一起管：docker compose

一長串 `docker run` 參數寫成 `compose.yaml`，一行開、一行關（[[labs/Lab18-Docker-compose編排檔\|Lab18]]、[[labs/Lab21-多服務compose與健康檢查\|Lab21]]）：

| 指令 | 做什麼 |
|---|---|
| `docker compose up -d` | 照編排檔建網路、建容器（改了設定會重建有變的那個） |
| `docker compose ps` | 看這組服務的狀態 |
| `docker compose logs 服務名` | 看某個服務的紀錄 |
| `docker compose restart 服務名` | 重開同一個容器（**不會**套用 ports 的修改） |
| `docker compose down` | 刪掉這組的容器和網路 |

同一份編排檔的服務會在同一個網路（`專案名_default`），彼此用服務名字找得到。

> [!tip] 比喻
> `docker run` 是一道一道點菜；compose 是**套餐菜單**，寫好一次，每次照單上菜、一起收桌。

## 在這門課的位置

[[concepts/DevOps]] 工具鏈裡負責**打包與執行**：程式在 [[concepts/Git]] 管版本，Docker 把它打包成到哪都能跑的映像檔，[[concepts/Prometheus]] 再監控跑起來的容器。

## 相關
- [[concepts/Prometheus]]：監控 Docker 跑起來的網站
- [[concepts/DevOps]]、[[concepts/CI-CD]]
- 實作：[[labs/Lab11-Docker映像檔與容器]] ～ [[labs/Lab21-多服務compose與健康檢查]]
