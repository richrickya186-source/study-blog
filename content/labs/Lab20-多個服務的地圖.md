---
title: Lab20 多個服務的地圖：誰在哪、怎麼找到對方（Docker 單元五 5-2）
date: 2026-12-18
tags: [docker, docker-compose, network, localhost, dns, concept]
type: concept
course: docker
created: 2026-12-18
updated: 2026-12-18
---

Docker 單元五 5-2 是概念小節，不打指令。5-3 要在網站 cxcxc-web 旁邊加一個每 10 秒檢查 `/healthz` 的 cxcxc-checker，動手前先看清楚：兩個服務放上去之後在哪裡、怎麼找到對方。**監控找錯地方就會一直誤報，比沒有監控還麻煩。**

> [!info] 一句話
> **外面進來用主機的門（localhost:8080），容器之間用服務名字（cxcxc-web）。**

![多個服務的地圖](../attachments/lab20/01-service-map.png)

## 四個重點

### 1. 主機和門
整台主機就是 Codespace。瀏覽器和終端機的 `curl localhost:8080` 都從**主機的 8080** 進來，再轉到網站容器的 80（`-p 8080:80`，見 [[labs/Lab12-Docker容器網站與連接埠]]）。

### 2. 網路
同一份編排檔開起來的服務，Docker 會接上**同一個網路**。這組服務取名 `cxcxc`，網路就叫 **`cxcxc_default`**（規則跟 4-2 的 `docker-study-blog_default` 一樣，見 [[labs/Lab18-Docker-compose編排檔]]）。

### 3. localhost 的陷阱
**每個容器都有自己的 localhost，指的是它自己。**

| 誰打 `localhost:8080` | 找到的是 | 結果 |
|---|---|---|
| Codespace 終端機 | 主機自己，主機的 8080 有接到網站 | ✅ |
| checker 容器裡 | **checker 自己**，裡面沒有網站 | ❌ 連不上 |

8080 是主機牆上的門，給外面進來用；**容器跟容器之間不走這扇門**。

### 4. 用名字找
同一個網路上直接寫**服務名字** `cxcxc-web`，Docker 會把名字對到網站容器，連的是容器**自己的 80**：

```
http://cxcxc-web/healthz      ← 80 是 http 預設，可省略
```

## 對照

| | 從外面（瀏覽器、主機終端機） | 從另一個容器（checker） |
|---|---|---|
| 網址 | `localhost:8080` | `cxcxc-web`（:80） |
| 走哪裡 | 主機的門 8080 → 容器 80 | 同一個網路，直接到容器 80 |
| 寫錯會怎樣 | | 寫 `localhost:8080` → 找到自己 → 一直回報連不上（假警報） |

> [!tip] 5-3 會故意先寫錯
> 先用 `localhost:8080`，紀錄全是 000；改成 `http://cxcxc-web/healthz` 變 200。

## 相關
- [[labs/Lab19-從零寫Dockerfile]]：5-1，做出 cxcxc-web 和 /healthz
- 下一節：Lab21 讓多個服務彼此找到對方（5-3）
