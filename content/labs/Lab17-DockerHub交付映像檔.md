---
title: Lab17 交付容器映像檔：Docker Hub、tag、push（Docker 講義 4-1）
date: 2026-12-17
tags: [docker, docker-hub, registry, docker-login, docker-tag, docker-push, security, lab]
type: lab
course: docker
created: 2026-12-17
updated: 2026-12-17
---

照 Docker 講義單元四 4-1（動作 28～33）：註冊 Docker Hub、在 Codespace 登入、幫正式版 v2 取一個帶帳號的名字、推上 Docker Hub，再模擬同事用一行 `docker run` 把部落格跑起來，最後登出。

> [!info] 成果
> - Docker Hub 帳號 **yooodocker**，映像檔 **`yooodocker/study-blog:v2`**（Public）
> - push 的 digest `sha256:52df543c5efb...`，跟本機 v2 的 ID 一致
> - 同事視角：`docker run -d -p 8082:80 yooodocker/study-blog:v2` 跑出部落格（容器名 `jolly_dhawan`）

> [!warning] 踩到的坑：Login Succeeded 但不是我
> Codespaces 預先存了 **codespacesdev** 的登入資料，`docker login` 直接沿用。要先 `docker logout` 再 `docker login`，並用 `docker info | grep -i username` 確認帳號。

> [!note] 截圖
> 登入確認、push/run/logout 是我自己的畫面；docker images 總覽和「沒登入也看得到」的 Docker Hub 頁面是 Claude 截的。`docker push` 每一層的上傳過程已經捲出畫面，沒有截到。

## 本節流程

```
28 註冊 Docker Hub，記下帳號 yooodocker
29 docker login（坑：先 logout 掉 codespacesdev）→ 確認 Username
30 docker tag study-blog:v2 yooodocker/study-blog:v2
31 docker push yooodocker/study-blog:v2 → 網頁確認 Public、Tags 有 v2
32 docker run -d -p 8082:80 yooodocker/study-blog:v2    同事視角
33 docker logout
```

---

## 動作 28：註冊 Docker Hub 帳號

**hub.docker.com** → Sign up（可用 GitHub 帳號），記下 **Username：yooodocker**。

| | GitHub | Docker Hub |
|---|---|---|
| 放什麼 | 程式碼 | 映像檔 |
| 上傳 | `git push` | `docker push` |
| 下載 | `git clone` / `pull` | `docker pull` |

Docker Hub 就是動作 03 `docker pull node:22-slim` 去拿的地方，叫**映像倉庫（registry）**。帳號名稱只能小寫英文和數字，會變成映像檔名稱的一部分。

## 動作 29：在終端機登入

```bash
docker login
```

正常流程是 **device code flow**：終端機給一組一次性代碼 → 自己在瀏覽器開 `https://login.docker.com/activate` 輸入代碼、登入確認 → 終端機出現 `Login Succeeded`。密碼只在 Docker 官方網頁輸入，不經過終端機。

> [!warning] 代碼和網址
> 確認網址是 `login.docker.com`；一次性代碼不要給別人，有效時間內可讓別的機器以你的身分登入。

### 坑：直接 Login Succeeded

```bash
docker info 2>/dev/null | grep -i username
```

![Login Succeeded，但 Username 是 codespacesdev](../attachments/lab17/01-login-codespacesdev.png)

**codespacesdev** 是 GitHub Codespaces 預先幫雲端機器設定的 Docker Hub 帳號，`docker login` 發現已有登入資料就直接沿用。用它推 `yooodocker/...` 會沒有權限。

```bash
docker logout
docker login
docker info 2>/dev/null | grep -i username   # Username: yooodocker
```

> [!tip] Login Succeeded 不代表登入的是你
> 要再確認帳號名稱。

## 動作 30：幫 v2 取一個帶帳號的名字

```bash
docker tag study-blog:v2 yooodocker/study-blog:v2
docker images
```

```
docker.io / yooodocker / study-blog : v2
└ 倉庫網址 ┘  └ 帳號 ┘     └ 名稱 ┘    └標籤┘
```

![兩個名字同一個 ID；三個容器分別在 8080、8081、8082](../attachments/lab17/02-images-tag-and-ps.png)

| 看到的 | 意思 |
|---|---|
| `study-blog:v2` 和 `yooodocker/study-blog:v2` ID 都是 `52df543c5efb` | `tag` **不是複製**，同一個映像檔多一個名字，不多佔空間 |
| 兩行都有 `U` | site 和 jolly_dhawan 正在用 |
| blog 的 IMAGE 是 `b4e85ac37aa7` | blog 用的是動作 23 重建前的舊 v1，名字已被新 v1 拿走，只剩 ID |

## 動作 31：推上 Docker Hub

```bash
docker push yooodocker/study-blog:v2
```

| 狀態 | 意思 |
|---|---|
| `Pushed` | 新的層，真的上傳了（部落格網頁那層） |
| `Mounted from library/nginx` | Docker Hub 上已有的 nginx:alpine 層，**借用不重傳** |
| `v2: digest: sha256:52df543c5efb...` | 這次推上去的映像檔指紋 |

分層的好處：共用的層全世界只要一份，只上傳自己多出來的部分。

**網頁確認**：沒有登入的瀏覽器打開 `https://hub.docker.com/r/yooodocker/study-blog`：

![陌生人（右上角 Sign in）也看得到，Recent tags 有 v2](../attachments/lab17/03-dockerhub-public-page.png)

**沒登入看得到 = Public**。自己登入後可在 Repositories 清單或倉庫的 Settings → Visibility settings 看到 Public／Private。

> [!warning] push 時自動建立的倉庫預設 Public
> 任何人都拉得到。映像檔裡如果有密碼、金鑰、公司程式碼，要改 Private，或推之前確認裡面沒有不該公開的東西。

## 動作 32：同事一行指令跑起來

```bash
docker run -d -p 8082:80 yooodocker/study-blog:v2
```

- 講義寫 8080，但 8080（blog）、8081（site）都在用，改 **8082**
- 我的主機已經有這包，所以沒下載；**同事的主機沒有，Docker 會自動從 Docker Hub 拉**
- 沒寫 `--name`，隨機取名 **jolly_dhawan**（又是 Dhawan）

> [!tip] 真的模擬空白電腦
> 先 `docker rmi yooodocker/study-blog:v2` 刪掉名字再 run，就會看到從 Docker Hub 下載。

同事不用裝 Node、不用 npm install，**一行 `docker run` 跑出一樣的網站**。

## 動作 33：練習完登出

```bash
docker logout
docker info 2>/dev/null | grep -i username   # 沒有輸出 = 已登出
```

![push 完成、同事 run、logout、確認沒有 username](../attachments/lab17/04-push-run-logout.png)

登入後通行證（token）存在 `~/.docker/config.json` 這類地方，留著就能以我的身分推映像檔。**用完就登出。**

| | 密碼 | 存取權杖（Access Token） |
|---|---|---|
| 權限 | 整個帳號 | 可限制（只讀、只推） |
| 外洩 | 改密碼、所有地方重登 | **刪掉那個權杖再建新的** |
| 適合 | 人登入網頁 | CI/CD、腳本 |

> [!warning] 權杖貼出去了
> 馬上到 Docker Hub 刪掉再重建。跟 [[labs/Lab09-推錯敏感檔案的補救]] 同一個觀念：**先作廢金鑰**。

---

## 指令速查

| 指令 | 用途 |
|---|---|
| `docker login` / `docker logout` | 登入／登出 Docker Hub |
| `docker info 2>/dev/null \| grep -i username` | 確認目前登入的帳號 |
| `docker tag 原名 帳號/名稱:標籤` | 幫映像檔多取一個名字 |
| `docker push 帳號/名稱:標籤` | 推上 Docker Hub |
| `docker run 帳號/名稱:標籤` | 本機沒有會自動 pull |

## 遇到的問題

| 問題 | 原因 | 解法 |
|---|---|---|
| `docker login` 直接成功，沒問帳號 | Codespaces 預設存了 codespacesdev 的登入 | `docker logout` 再 `docker login`，用 `docker info` 確認 |
| 講義的 8080 撞到 | blog、site 都還在跑 | 同事視角改用 8082 |

## 相關
- [[labs/Lab16-映像檔瘦身與建置快取]]：Docker 講義 3-2，做出 v2
- [[labs/Lab09-推錯敏感檔案的補救]]：金鑰外洩先作廢
- 下一節：Lab18 用編排檔管理容器應用（Docker 講義 4-2：compose.yaml）
