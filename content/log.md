---
title: 操作日誌
tags: [log]
type: log
created: 2026-12-14
date: 2026-12-14
updated: 2026-12-14
---

只往下追加。格式：`## [日期] 動作 | 標題`。用 `grep "^## \[" log.md | tail -5` 可看最近 5 筆。

## [2026-12-14] init | 建立 wiki 骨架
建立 `raw/`、`wiki/`、`CLAUDE.md`、GitHub Actions 部署流程，寫入 10 個概念頁與 [[labs/Lab01-Obsidian部落格]]。

## [2026-12-14] lab | Lab01 Git 與 GitHub Actions 自動部署實作
安裝 Git、設定身分、git init/add/commit、建立 GitHub repo、設定 Pages 來源、push，第一次 Actions 部署成功（commit `1f51426`，43 秒）。改寫 [[labs/Lab01-Obsidian部落格]] 為含截圖的完整教學。

## [2026-12-16] lab | Setup01 環境建置
winget 無法使用，改從官方 GitHub 安裝 nvm for Windows 2.0.1，再用 `nvm install lts` 安裝 Node.js。整理換環境（macOS、Linux、無管理員、教室還原、網路限制）的處理方式。見 [[labs/Setup01-環境建置]]。

## [2026-12-16] lab | Lab02 study-blog 建立（講義 1-1）
clone Quartz 5 → 刪 .git/.github → git init → npm i（Node 22.22.0）→ quartz create 複製雲端課程筆記 → raw/wiki 寫進 .gitignore 並驗證 → 第一個 commit `57cfa5d`。改用 study-blog 當 Obsidian vault，加上首頁封面。見 [[labs/Lab02-study-blog建立]]。

## [2026-12-16] lab | Lab03 追蹤修改與撤回（講義 1-2）
raw/content/wiki 各放一份 → 只 add 讀後筆記 → diff 改標籤 → commit -am → 故意存錯 → show 確認 → revert 撤回，錯誤和更正都留在紀錄。見 [[labs/Lab03-追蹤修改與撤回]]。

## [2026-12-16] lab | Lab04 推上 GitHub 與同步（講義 2-1）
建立 GitHub repo study-blog → remote add origin → push 7 筆 → 確認 raw/wiki 沒上去 → 網頁修改 → fetch → pull（fast-forward），本機與 GitHub 皆 8 筆。見 [[labs/Lab04-推上GitHub與同步]]。

## [2026-12-16] lab | Lab05 Actions 自動部署（講義 3-1）
複製 Quartz 官方 GitHub Pages 流程檔（v5→main、npx→node bootstrap-cli）→ commit → 開啟 Pages → push，第一次執行 55 秒成功，網站 richrickya186-source.github.io/study-blog 上線。見 [[labs/Lab05-Actions自動部署]]。

## [2026-12-16] lab | Lab06 從 Actions 紀錄除錯（講義 3-2）
三站筆記 #3 ✅ → 故意少一個引號 #4 ❌（build 失敗、deploy 未執行）→ 從 Build Quartz 紀錄找到 content/練習壞掉.md 第 2 行 → 修好 #5 ✅ → git rm 刪除 #6 ✅。見 [[labs/Lab06-從Actions紀錄除錯]]。

## [2026-12-16] lab | Lab07 部署流程加上 test（講義 4-1）
先補齊 13 篇缺 date 的筆記 → 首頁補 date → 流程檔加 test 站、deploy 改 needs: test → git diff → push #8 ✅ → 沒標題的文章 #9 test ❌ deploy 未執行 → 補 title #10 ✅ → git rm #11 ✅。見 [[labs/Lab07-部署流程加上test]]。

## [2026-12-16] lab | Lab08 branch 與 PR（講義 5-1）
switch -c update-about → 寫關於我 commit `2d8b0c3` → 切回 main 確認沒受影響 → push -u（不觸發部署）→ PR #1 → Files changed 審查 → Merge `4b29e94` → #13 ✅ → pull Fast-forward → branch -d、fetch --prune。見 [[labs/Lab08-branch與PR]]。

## [2026-12-16] lab | Lab09 推錯敏感檔案的補救（講義 5-2）
switch -c practice-mistake → 推 不該公開.md `a79f67d` → 觀念：先作廢金鑰 → git rm + .gitignore `f5cc4c6` → git show HEAD~1 內容還在 → branch -D、push --delete → commit 網址仍打得開（不屬於任何 branch）。見 [[labs/Lab09-推錯敏感檔案的補救]]。

## [2026-12-16] lab | Lab10 小組協作與合併衝突（講義 6-1、6-2）
接受 milktea0075/team-blog-directory 協作邀請 → clone → switch -c add-yo → 名錄加一行 → push -u → PR #2 指定審查者 → 核准 zavier 的 PR #1 → 主題寫具體推同一條 branch → zavier 先合併，PR #2 衝突 → fetch、merge origin/main、記事本刪標記兩行都留 `c58108f` → push → 組長合併 `8546103` → pull、branch -d、fetch --prune。講義 104 個動作全部完成。見 [[labs/Lab10-小組協作與合併衝突]]。

## [2026-12-17] ingest | Git 常用指令速查
參考 iT 邦幫忙〈[Git] 常用指令表〉整理成速查筆記，依設定、遠端、日常同步、撤回、branch、合併、reset、查詢分類，標出各指令在哪個 Lab 用過，並更正原文 local/global 寫反、branch -a 說明，補上 Windows PowerShell 的差異。見 [[concepts/Git-指令速查]]。

## [2026-12-17] lab | Lab11 Docker 映像檔與容器（Docker 講義 1-1）
從範本 cxcxc-io/docker-study-blog 建立自己的倉庫 → 開 Codespace → docker version（29.9.2，Client/Server 正常）→ pull node:22-slim（解壓 329MB、壓縮 82.6MB）→ images（新版欄位對照）→ run 印出 v22.24.0 → ps / ps -a 看到 Exited (0) → rm 刪容器，映像檔還在。見 [[labs/Lab11-Docker映像檔與容器]]。

## [2026-12-17] lab | Lab12 Docker 容器網站與連接埠（Docker 講義 1-2）
docker run -d --name web -p 8080:80 nginx（自動拉 nginx:latest，容器 0046e461a6d2）→ 連接埠分頁開 8080 看到 Welcome to nginx! → stop web（Exited、PORTS 清空、網頁連不上）→ start web（Up、設定照舊、網頁回來）。見 [[labs/Lab12-Docker容器網站與連接埠]]。

## [2026-12-17] lab | Lab13 Docker 容器檢測 logs 與 exec（Docker 講義 2-1）
docker logs web（看到 stop/start 紀錄與 GET / 200，連 User-Agent 都看得出是誰）→ exec -it web sh 進容器 → ls /usr/share/nginx/html（50x.html、index.html）→ cat 首頁 → echo 改成 Blog under construction → exit，容器照樣 Up。見 [[labs/Lab13-Docker容器檢測logs與exec]]。

## [2026-12-17] lab | Lab14 Docker 掛載資料夾 volume（Docker 講義 2-2）
rm -f web 重開 → 施工中不見（容器可寫層被刪）→ 主機 mkdir site、echo 首頁 → run -v "$PWD/site":/usr/share/nginx/html → Hello from site folder → 編輯器改 Hello again 不重開就生效 → rm -f 再重開仍是 Hello again。見 [[labs/Lab14-Docker掛載資料夾volume]]。

## [2026-12-17] lab | Lab15 Dockerfile 與 docker build（Docker 講義 3-1）
rm -f web、rm -rf site 讓出 8080 → 讀 Quartz 附的兩階段 Dockerfile（builder 裝 git 和套件、第二階段 COPY --from + COPY . . + CMD quartz build --serve）→ docker build -t study-blog:v1 . → run -d --name blog -p 8080:8080 → logs -f 看到 Started a Quartz server，小雲的學習部落格上線。見 [[labs/Lab15-Dockerfile與docker-build]]。

## [2026-12-17] lab | Lab16 映像檔瘦身與建置快取（Docker 講義 3-2）
v1 1.53GB/371MB → 改文章重建 10 步 CACHED → 新增 .dockerignore → Dockerfile.site 兩階段（node 建網站 → nginx:alpine 只放 public）→ npm ci 因鎖定檔不同步 EUSAGE，改成 npm install + quartz plugin install → v2 105MB/29.4MB → 8081 是 Welcome to nginx，查出 content/index.md 被誤刪，git restore 救回 → 漏打 . 沒重建（ID 沒變）→ 補上後 v2 52df543c5efb，8081 正式版上線。見 [[labs/Lab16-映像檔瘦身與建置快取]]。

## [2026-12-17] lab | Lab17 Docker Hub 交付映像檔（Docker 講義 4-1）
註冊 Docker Hub（yooodocker）→ docker login 直接成功但 Username 是 codespacesdev → logout 後用 device code 登入 yooodocker → tag study-blog:v2 yooodocker/study-blog:v2（同一個 ID）→ push（digest 52df543c5efb）→ 沒登入的瀏覽器確認 Public → run -p 8082:80 模擬同事 → logout。見 [[labs/Lab17-DockerHub交付映像檔]]。

## [2026-12-17] lab | Lab18 Docker compose 編排檔（Docker 講義 4-2）
rm -f blog site jolly_dhawan → 新增 compose.yaml（writer：build .、8080+3001、./content 掛載）→ compose up -d、logs -f → 改文章存檔，F5 後更新（Codespaces 的 3001 通知沒接上）→ compose ps → compose down 刪容器和網路 → rmi nginx。writer 939MB 比 v1 1.53GB 小，是 .dockerignore 的效果。Docker 講義 40 個動作全部完成。見 [[labs/Lab18-Docker-compose編排檔]]。

## [2026-12-18] lab | Lab19 從零寫 Dockerfile（Docker 單元五 5-1）
mkdir web、web/default.conf（補 .html、/healthz）、新文章 cloud-ai-big-picture.md → web/Dockerfile 一個 FROM，cxcxc-web:v1 的 /healthz 回 ok 但文章是 Markdown 原文 → 兩個 FROM（第一段用修好的 npm install 寫法），v2 文章排版好 → cat Dockerfile 對照，Quartz 那份少了 EXPOSE。見 [[labs/Lab19-從零寫Dockerfile]]。

## [2026-12-18] concept | Lab20 多個服務的地圖（Docker 單元五 5-2）
概念小節：瀏覽器從主機 8080 進網站容器 80；同一份編排檔的服務接在 cxcxc_default；容器裡的 localhost 是自己；容器之間用服務名字 http://cxcxc-web/healthz。見 [[labs/Lab20-多個服務的地圖]]。

## [2026-12-18] lab | Lab21 多服務 compose 與健康檢查（Docker 單元五 5-3）
compose.cxcxc.yaml 放 cxcxc-web 和 cxcxc-checker → up -d、ps → checker 打 localhost:8080 全是 000（假警報）→ 改 http://cxcxc-web/healthz 變 200、network ls 看到 cxcxc_default → stop cxcxc-web 變 000、start 回 200 → down（checker 等 10.2 秒）。單元五 41～50 全部完成。見 [[labs/Lab21-多服務compose與健康檢查]]。

## [2026-12-18] lab | Lab22 Prometheus 開好練習網站（Prometheus 講義 1-1）
從範本 cxcxc-io/cxcxc-monitoring-lab 建自己的 repo → 開 Codespace、信任資料夾 → 讀 compose.yaml（name、服務名、nginx:1.30.9-alpine、8080:80、volumes :ro）→ docker compose up -d（Network cxcxc_default、cxcxc-cxcxc-web-1 Started）→ ps Up、8080->80 → 連接埠 8080 看到 cxcxc 雲育鏈首頁。見 [[labs/Lab22-Prometheus開好練習網站]]。

## [2026-12-18] lab | Lab23 Prometheus 狀態頁與 exporter（Prometheus 講義 1-2）
default.conf 加 8081 /stub_status、compose ports 加 8081:8081 → up -d 重建網站 → stub_status 看到 Active 4、6 6 6，F5 一直加（counter）→ compose 加 cxcxc-exporter（SCRAPE_URI=http://cxcxc-web:8081/stub_status、9113）→ up -d：網站 Running、exporter Started → 9113/metrics：nginx_up 1、nginx_http_requests_total 9 → 8080 按 5 次 F5 後 16。見 [[labs/Lab23-Prometheus狀態頁與exporter]]。

## [2026-12-18] lab | Lab24 Prometheus 每 5 秒抓取（Prometheus 講義 2-1）
新增 prometheus/prometheus.yml（scrape_interval 5s、job_name cxcxc-web、targets cxcxc-exporter:9113）→ compose 加 cxcxc-prometheus（v3.5.0、9090、./prometheus:/etc/prometheus:ro）→ up -d，三個容器 Up（web、exporter 沒重建）→ 9090 Status → Target health：cxcxc-web 1/1 up、Endpoint 自動補 /metrics、State UP。見 [[labs/Lab24-Prometheus每5秒抓取]]。

## [2026-12-18] lab | Lab25 Prometheus 查詢與 rate 畫圖（Prometheus 講義 2-2）
Query 查 nginx_up = 1（Result series 1）→ nginx_http_requests_total 122 → 134（只會增加）→ rate(nginx_http_requests_total[1m]) = 0.2000145（每 5 秒抓一次的底線，結果拿掉原名）→ Graph 15m 0.2 平線 → 8080 連按 F5 後階梯爬到約 0.64。單元二完成。見 [[labs/Lab25-Prometheus查詢與rate畫圖]]。

## [2026-12-18] lab | Lab26 Prometheus 網站掛了自動告警（Prometheus 講義 3-1）
新增 prometheus/alert-rules.yml（CxcxcWebDown：nginx_up == 0、for 30s）→ prometheus.yml 加 rule_files → restart cxcxc-prometheus → Alerts 頁 INACTIVE (1) → stop cxcxc-web：Pending（8.82s）→ Firing（41.697s）→ start cxcxc-web：回 Inactive。見 [[labs/Lab26-Prometheus網站掛了自動告警]]。

## [2026-12-18] lab | Lab27 Prometheus 流量暴增告警（Prometheus 講義 3-2）
alert-rules.yml 加 CxcxcTrafficSpike（rate(nginx_http_requests_total[1m]) > 5、for 30s）→ restart → INACTIVE (2) → while true curl localhost:8080 → 曲線衝到約 110/秒，Firing（Value 79.2）→ Ctrl+C，約 1 分鐘回 0.2、INACTIVE (2) → docker compose down。Prometheus 講義 29 個動作全部完成。見 [[labs/Lab27-Prometheus流量暴增告警]]。

## [2026-12-18] concept | Docker、Prometheus 概念卡
整理 Lab11～Lab27：Docker（映像檔與容器、生命週期、連接埠與 localhost 陷阱、-v 掛載、Dockerfile 與多階段建置、Docker Hub、compose）；Prometheus（架構、exporter、pull 模式、Gauge 與 Counter、label、PromQL 與 rate、告警規則與 for）。首頁概念卡新增「容器與監控」，DevOps 工具鏈加上連結。見 [[concepts/Docker]]、[[concepts/Prometheus]]。
