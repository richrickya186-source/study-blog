---
title: ckc102 學習筆記
type: index
created: 2026-12-14
updated: 2026-12-18
date: 2026-12-17
---

![ckc102 學習筆記封面](attachments/cover.svg)

這裡是我在**雲端網路資安就業班**的學習部落格：每學一段就寫一篇，整理成看得懂、找得到、做得出來的筆記。網站本身也是作品：用 [[concepts/Obsidian|Obsidian]] 寫、[[concepts/Git|Git]] 版控、推上 [[concepts/GitHub|GitHub]]，再由 [[concepts/GitHub-Actions|GitHub Actions]] 自動建置上線。

## 從這裡開始

> [!tip] 第一次來？
> - 想知道這個網站怎麼做出來 → [[labs/Lab01-Obsidian部落格|Lab01 自動部署實作]]
> - 想在自己電腦架同樣的環境 → [[labs/Setup01-環境建置|Setup01 環境建置]]
> - 想先搞懂名詞 → [[concepts/DevOps|DevOps]]、[[concepts/CI-CD|CI-CD]]
> - 想認識我 → [[關於我]]

## 學習路線

| 階段 | 主題 | 筆記 | 狀態 |
|---|---|---|---|
| 1 | 環境建置：Git、nvm、Node.js | [[labs/Setup01-環境建置\|Setup01]] | ✅ |
| 2 | Git 基礎與第一次部署 | [[labs/Lab01-Obsidian部落格\|Lab01]] | ✅ |
| 3 | 建立 study-blog 版控部落格（講義 1-1） | [[labs/Lab02-study-blog建立\|Lab02]] | ✅ |
| 4 | 追蹤讀後筆記的每一次修改（講義 1-2） | [[labs/Lab03-追蹤修改與撤回\|Lab03]] | ✅ |
| 5 | 推上 GitHub 遠端儲存庫（講義 2-1） | [[labs/Lab04-推上GitHub與同步\|Lab04]] | ✅ |
| 6 | GitHub Actions 自動建置並上線（講義 3-1） | [[labs/Lab05-Actions自動部署\|Lab05]] | ✅ |
| 7 | 從 Actions 紀錄找出網站沒更新的原因（講義 3-2） | [[labs/Lab06-從Actions紀錄除錯\|Lab06]] | ✅ |
| 8 | 在部署流程加上 test（講義 4-1） | [[labs/Lab07-部署流程加上test\|Lab07]] | ✅ |
| 9 | 用 branch 和 PR 修改部落格（講義 5-1） | [[labs/Lab08-branch與PR\|Lab08]] | ✅ |
| 10 | 不小心推出敏感檔案時的補救（講義 5-2） | [[labs/Lab09-推錯敏感檔案的補救\|Lab09]] | ✅ |
| 11 | 小組共用儲存庫與合併衝突（講義 6-1、6-2） | [[labs/Lab10-小組協作與合併衝突\|Lab10]] | ✅ |
| 12 | Docker：映像檔與容器的經典指令（Docker 講義 1-1） | [[labs/Lab11-Docker映像檔與容器\|Lab11]] | ✅ |
| 13 | Docker：讓別人用瀏覽器看到容器裡的網站（Docker 講義 1-2） | [[labs/Lab12-Docker容器網站與連接埠\|Lab12]] | ✅ |
| 14 | Docker：容器應用的檢測 logs 與 exec（Docker 講義 2-1） | [[labs/Lab13-Docker容器檢測logs與exec\|Lab13]] | ✅ |
| 15 | Docker：換掉容器，資料也要留著（Docker 講義 2-2） | [[labs/Lab14-Docker掛載資料夾volume\|Lab14]] | ✅ |
| 16 | Docker：Dockerfile 與 docker build 打包部落格（Docker 講義 3-1） | [[labs/Lab15-Dockerfile與docker-build\|Lab15]] | ✅ |
| 17 | Docker：映像檔瘦身與建置快取（Docker 講義 3-2） | [[labs/Lab16-映像檔瘦身與建置快取\|Lab16]] | ✅ |
| 18 | Docker：推上 Docker Hub 交付映像檔（Docker 講義 4-1） | [[labs/Lab17-DockerHub交付映像檔\|Lab17]] | ✅ |
| 19 | Docker：用 compose 編排檔管理容器（Docker 講義 4-2） | [[labs/Lab18-Docker-compose編排檔\|Lab18]] | ✅ |
| 20 | Docker：從零寫 Dockerfile 打造 cxcxc-web（單元五 5-1） | [[labs/Lab19-從零寫Dockerfile\|Lab19]] | ✅ |
| 21 | Docker：多個服務的地圖（單元五 5-2，概念） | [[labs/Lab20-多個服務的地圖\|Lab20]] | ✅ |
| 22 | Docker：多服務 compose 與健康檢查（單元五 5-3） | [[labs/Lab21-多服務compose與健康檢查\|Lab21]] | ✅ |
| 23 | Prometheus：開好練習網站，看懂它哪裡可以被監控（Prometheus 講義 1-1） | [[labs/Lab22-Prometheus開好練習網站\|Lab22]] | ✅ |
| 24 | Prometheus：讓網站報出狀態，exporter 轉成 metrics（Prometheus 講義 1-2） | [[labs/Lab23-Prometheus狀態頁與exporter\|Lab23]] | ✅ |
| 25 | Prometheus：每 5 秒抓取，Target health 確認 UP（Prometheus 講義 2-1） | [[labs/Lab24-Prometheus每5秒抓取\|Lab24]] | ✅ |
| 26 | Prometheus：PromQL 查詢、rate 與 Graph（Prometheus 講義 2-2） | [[labs/Lab25-Prometheus查詢與rate畫圖\|Lab25]] | ✅ |
| 27 | Prometheus：網站掛了自動告警 CxcxcWebDown（Prometheus 講義 3-1） | [[labs/Lab26-Prometheus網站掛了自動告警\|Lab26]] | ✅ |
| 28 | Prometheus：流量暴增告警 CxcxcTrafficSpike 與總回顧（Prometheus 講義 3-2） | [[labs/Lab27-Prometheus流量暴增告警\|Lab27]] | ✅ |

## 實作紀錄 labs

| 筆記 | 內容 | 日期 |
|---|---|---|
| [[labs/Lab27-Prometheus流量暴增告警\|Lab27 Prometheus 流量暴增告警]] | CxcxcTrafficSpike（rate > 5）、curl 迴圈灌到每秒約 110、Firing Value 79.2、rate 三角形與一分鐘延遲、down 清掉監控資料、Prometheus 講義總回顧 | 2026-12-18 |
| [[labs/Lab26-Prometheus網站掛了自動告警\|Lab26 Prometheus 網站掛了自動告警]] | alert-rules.yml（expr nginx_up == 0、for 30s、annotations）、rule_files 相對路徑、restart vs up -d、Inactive/Pending/Firing、stop 後 Pending 8.8s→Firing 41.7s、start 後馬上解除、告警疲勞 | 2026-12-18 |
| [[labs/Lab25-Prometheus查詢與rate畫圖\|Lab25 Prometheus 查詢與 rate 畫圖]] | PromQL 查 nginx_up、series 與標籤、counter 只說得出總數、rate(...[1m]) 底線 0.2、rate 拿掉原名、Graph 15m、F5 後階梯爬到 0.64、rate 一分鐘延遲、圖表時間是 UTC | 2026-12-18 |
| [[labs/Lab24-Prometheus每5秒抓取\|Lab24 Prometheus 每 5 秒抓取]] | prometheus.yml（scrape_interval、job_name、targets 自動補 /metrics）、pull 模式、compose 加 prom/prometheus:v3.5.0 掛載 /etc/prometheus、三服務 Up、Target health 1/1 UP 與 job/instance 標籤 | 2026-12-18 |
| [[labs/Lab23-Prometheus狀態頁與exporter\|Lab23 Prometheus 狀態頁與 exporter]] | nginx stub_status 開在 8081、改 ports 要 up -d 不能 restart、nginx-prometheus-exporter 與 SCRAPE_URI、up -d 只動該動的、9113/metrics 的 HELP/TYPE/label、nginx_up 與 nginx_http_requests_total（counter）、exporter 自己也算請求 | 2026-12-18 |
| [[labs/Lab22-Prometheus開好練習網站\|Lab22 Prometheus 開好練習網站]] | 範本 cxcxc-monitoring-lab 開 Codespace、整門課的監控路線（nginx→exporter→Prometheus）、compose.yaml 五個設定、compose up -d／ps、命名規則、連接埠轉發 8080 | 2026-12-18 |
| [[labs/Lab21-多服務compose與健康檢查\|Lab21 多服務 compose 與健康檢查]] | compose.cxcxc.yaml（name、container_name、build context/dockerfile、image、command）、localhost 假警報 000、服務名字 200、stop/start 單一服務、down 寬限 10 秒、docker network ls | 2026-12-18 |
| [[labs/Lab20-多個服務的地圖\|Lab20 多個服務的地圖]] | 主機的門 8080、compose 網路 cxcxc_default、容器裡的 localhost 是自己、同網路用服務名字 cxcxc-web 連 80 | 2026-12-18 |
| [[labs/Lab19-從零寫Dockerfile\|Lab19 從零寫 Dockerfile]] | nginx default.conf（補 .html、/healthz）、一個 FROM（RUN nginx -t、EXPOSE）、兩個 FROM 只搬 public、npm ci 改修好寫法、讀懂 Quartz Dockerfile 少了 EXPOSE | 2026-12-18 |
| [[labs/Lab18-Docker-compose編排檔\|Lab18 Docker compose 編排檔]] | compose.yaml（build、ports、volumes）、up -d／logs -f／ps／down、改文章不重建（Codespaces 要 F5）、rmi、.dockerignore 讓 writer 比 v1 小 600MB、Docker 講義總回顧 | 2026-12-17 |
| [[labs/Lab17-DockerHub交付映像檔\|Lab17 Docker Hub 交付映像檔]] | device code 登入、Codespaces 預設 codespacesdev 帳號的坑、tag 不是複製、push 的 Pushed/Mounted、驗證 Public、同事一行 run、logout 與存取權杖 | 2026-12-17 |
| [[labs/Lab16-映像檔瘦身與建置快取\|Lab16 映像檔瘦身與建置快取]] | 建置快取 CACHED、.dockerignore、多階段 Dockerfile.site（1.53GB→105MB）、npm ci EUSAGE、index.md 誤刪用 git restore 救回、漏打 . 與看 image ID 除錯 | 2026-12-17 |
| [[labs/Lab15-Dockerfile與docker-build\|Lab15 Dockerfile 與 docker build]] | 讀懂 Quartz 的兩階段 Dockerfile（FROM AS、RUN、WORKDIR、COPY、COPY --from、CMD）、build -t study-blog:v1 .、run 部落格、logs -f | 2026-12-17 |
| [[labs/Lab14-Docker掛載資料夾volume\|Lab14 Docker 掛載資料夾 volume]] | rm -f 重開後容器內修改消失（可寫層）、主機建 site、-v "$PWD/site" 掛進 nginx、編輯器改檔即時生效、刪容器內容還在 | 2026-12-17 |
| [[labs/Lab13-Docker容器檢測logs與exec\|Lab13 Docker 容器檢測 logs 與 exec]] | docker logs 讀懂請求紀錄與狀態碼、exec -it 進正在跑的容器、run vs exec、echo > 改首頁、exit 不會停容器 | 2026-12-17 |
| [[labs/Lab12-Docker容器網站與連接埠\|Lab12 Docker 容器網站與連接埠]] | run -d --name -p 背景跑 nginx、Codespaces 連接埠轉發與可見度、stop vs rm、start vs run、容器生命週期 | 2026-12-17 |
| [[labs/Lab11-Docker映像檔與容器\|Lab11 Docker 映像檔與容器]] | 範本建倉庫開 Codespace、docker version 主從架構、pull 分層下載、Docker 29 新版 images 欄位、run 容器做完就結束、ps / ps -a、rm | 2026-12-17 |
| [[labs/Lab10-小組協作與合併衝突\|Lab10 小組協作與合併衝突]] | 共用 repo 協作者、各自開 branch 發 PR、Reviewer 審查核准、fetch + merge origin/main 解衝突、刪除標記、結尾換行造成的 diff | 2026-12-16 |
| [[labs/Lab09-推錯敏感檔案的補救\|Lab09 推錯敏感檔案的補救]] | 先作廢金鑰、git rm + .gitignore、git show HEAD~1 舊紀錄還在、branch -D、push --delete、commit 網址仍打得開 | 2026-12-16 |
| [[labs/Lab08-branch與PR\|Lab08 branch 與 PR]] | switch -c 開 branch、切換時檔案跟著變、push -u、PR 審查 Files changed、Merge、pull、branch -d、fetch --prune | 2026-12-16 |
| [[labs/Lab07-部署流程加上test\|Lab07 部署流程加上 test]] | build→test→deploy 三站、grep 檢查 title/date、test 擋下沒標題的文章、git diff 看懂配對 | 2026-12-16 |
| [[labs/Lab06-從Actions紀錄除錯\|Lab06 從 Actions 紀錄除錯]] | 故意寫壞 frontmatter、build 失敗 deploy 不執行、四層路徑找錯誤、修正重新部署、git rm | 2026-12-16 |
| [[labs/Lab05-Actions自動部署\|Lab05 Actions 自動部署]] | 官方流程檔改 3 處、開啟 Pages、push 觸發、build/deploy 兩站、網站驗收 | 2026-12-16 |
| [[labs/Lab04-推上GitHub與同步\|Lab04 推上 GitHub 與同步]] | remote、push、在 GitHub 網頁修改、fetch、pull、fast-forward | 2026-12-16 |
| [[labs/Lab03-追蹤修改與撤回\|Lab03 追蹤修改與撤回]] | git diff、精準 commit、commit -am、git show、git revert 撤回並保留歷史 | 2026-12-16 |
| [[labs/Lab02-study-blog建立\|Lab02 study-blog 建立]] | Quartz 5 範本變成自己的 repo、Node 版本問題、raw/wiki 不公開並驗證 | 2026-12-16 |
| [[labs/Setup01-環境建置\|Setup01 環境建置]] | winget 失敗改用官方安裝檔、nvm 管理 Node 版本、換環境的處理方式 | 2026-12-16 |
| [[labs/Lab01-Obsidian部落格\|Lab01 自動部署實作]] | 安裝 Git、init/add/commit/push、GitHub Pages、Actions 自動建置 | 2026-12-14 |

## 概念卡 concepts

**DevOps 與流程**
- [[concepts/DevOps]]：開發與維運合作，用自動化把軟體穩定送上線
- [[concepts/CI-CD]]：push 之後自動測試、自動發佈

**Git 與 GitHub**
- [[concepts/Git]]：分散式版本控制，記錄每次修改
- [[concepts/GitHub]]：放 Git 儲存庫的雲端平台
- [[concepts/GitHub-Actions]]：GitHub 內建的 CI/CD，用 YAML 寫 workflow
- [[concepts/GitHub-Pages]]：GitHub 免費的靜態網站託管

**容器與監控**
- [[concepts/Docker]]：把程式和執行環境打包成映像檔，到哪都跑出一樣的容器
- [[concepts/Prometheus]]：每幾秒抓一次服務的數字，查詢、畫圖、自動告警

**寫作與網站工具**
- [[concepts/Markdown]]：純文字標記語言，所有筆記的格式
- [[concepts/Obsidian]]：以本機 Markdown 資料夾為資料庫的筆記軟體
- [[concepts/靜態網站產生器]]：把 Markdown 轉成 HTML 的工具（本站用 Quartz）
- [[concepts/LLM-Wiki]]：讓 LLM 幫忙整理、查詢筆記的知識管理方式

## 這個網站怎麼運作

```
Obsidian 寫在 content/ ──git push──▶ GitHub ──Actions──▶ Quartz 建置 ──▶ 網站上線
raw/（原始素材）、wiki/（概念卡草稿）只留在自己電腦，不公開
```

---

[[log|操作日誌]] · 工具：Obsidian、Git、Node.js、Quartz 5、GitHub Pages
