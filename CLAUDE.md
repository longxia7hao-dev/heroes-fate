# Heroes' Fate — 開工必讀（任何 AI／任何裝置）

這份檔案會在每個 session 自動載入，所以**不管是 Mac 終端機、桌面版、手機端還是雲端 session，看到的規則都一樣**。

## 這個專案在哪、怎麼上線

- **GitHub**：`longxia7hao-dev/heroes-fate`（公開）。本機開發目錄 `/Users/longxia7hao/Heroes_Fate`。
- **正式網址**：<https://longxia7hao-dev.github.io/heroes-fate/> —— **push 到 `main` 就自動上線**，不需要任何機器開著。這是睿哥手機遊玩與驗收的入口。
- **收工要 `git push`**，不然手機看不到你的改動。改完 → commit → push → 等約 1 分鐘 Pages 重建 → 手機下拉重載。
- **repo 是程式碼的事實來源。** 雲端 session 動工前先 `git pull`；本機動工前也先 `git pull`，避免兩邊各改一份。
- **版本控制只收遊戲實際在用的素材**（約 73MB）。舊高碼率原片與已停用的 `assets/anim` 由 `.gitignore` 排除，只留在本機與 Google Drive。**別把它們加回來。**
- **雲端 session 做不到的事**：讀 Google Drive 素材夾 —— 那個要在本機做。純 JS／CSS／HTML 的修改在雲端完全沒問題。
- **ffmpeg 在雲端可以用**（這條 2026-08-15 更正，舊版寫「做不到」是錯的）：`pip install imageio-ffmpeg` 會帶一份**靜態 ffmpeg 7.0.2**，H.264／AAC 都能解能編。已用它做過：抽影片音軌做音效（v1.22／v1.32）、把 18MB 的原片壓成行動版（v1.36）。

## 動工前的閱讀順序

0. **`BRAIN.md`** ← **共用腦**。把 137 條日誌濃縮成「還會咬人的東西」：
   踩過的地雷、雲端測不到什麼、工具速查。**先讀這份，通常就夠了。**
1. **`PROJECT_NOTES.md`** ← **目前狀態的單一事實來源**。「目前狀態」＋「變更日誌」最上面那一條就是最新進度。有衝突時**以這份為準**。
2. `/Users/longxia7hao/Heroes_Fate_GDD/GDD.md` — 企劃書（若在雲端 session 看不到此路徑，跳過）。

## 收工後一定要做

更新 `PROJECT_NOTES.md` 的「目前狀態」與「變更日誌」（在日誌最上方新增一條，格式照既有的：`日期｜誰｜**版本與標題**：①…②…`）。這是 Claude Code 與 Codex 共用的交接介面，不寫下一個接手的人就會重複踩坑。

## 專案鐵則

1. **公平**：結果必須「先 RNG 定案，再播演出」（seed-first）。`js/rng.js` 的 `seedRun()` 在任何演出開始前就決定好一切。
2. **改 `js/rng.js` 前先問睿哥**。改完務必在日誌記下新的 SHA-256（`shasum -a 256 js/rng.js`）。目前基準：`9ab55a96f19f162c1380a06cc7b3f2d496fb088aa393d570afeef7ef662f021a`
3. 一局**只有一位勝利者**（2026-08-12 已移除「雙重命運」卡）。
4. 不需輸入名字（玩家 N · 角色名）；同局角色不可重複。
5. 純靜態 HTML/CSS/JS，**無 build、無框架**。不要引入打包工具或前端框架。
6. **影片絕對不要走 Service Worker。** `sw.js` 裡有一整套 range-aware 的影片快取
   （存完整 200、自己切 206），在 Chromium 上驗證完全正常 —— 但 **2026-09-05 在睿哥的
   iPhone 上，選角卡片整個不翻面、待機影片完全不出現**（翻牌是綁在 `playing` 事件上的，
   影片沒變成可播就永遠停在卡背）。關掉之後立刻恢復，睿哥親自確認。
   iOS Safari 讓 `<video>` 走 SW 一向不可靠，而**雲端 session 沒有 Safari 可以驗證**。
   `VIDEO_CACHE = false` 是刻意的，**不要因為「看起來能加速」就打開**；真要重開，
   必須先在真的 iPhone 上跑過選角翻牌。

## 工具已經不在了（2026-12-28 收尾）

專案收尾時整個 `tools/` 都刪掉了（睿哥決定）。**那 18 支腳本沒有消失，只是不在工作目錄裡** ——
它們留在 git 歷史，要用隨時拿得回來：

```bash
git show 62e030f:tools/gen_asset_versions.py > tools/gen_asset_versions.py    # 單獨取一支
git checkout 62e030f -- tools/                                               # 整個資料夾還原
```

（`62e030f` ＝ v1.114，是最後一個還有 `tools/` 的 commit；`git log --oneline --diff-filter=D -- tools/` 也查得到。）

被刪掉的裡面，**這四支是收工流程真正會用到的**，要改版前先還原：

| 腳本 | 做什麼 | 不跑會怎樣 |
|---|---|---|
| `gen_asset_versions.py` | 重算 `js/assetVersions.js` 逐檔雜湊，並更新 index.html 的 `?v=` | 換了素材，手機還是拿快取裡的舊檔 |
| `sync_build.py` | 把版本印記同步到 `build.txt` | 玩家收不到「有新版本」提示 |
| `sync_posters.py` | poster 對齊現行影片（`--check` 可比對） | 影片首幀跳格，分享卡可能畫到閉眼那張 |
| `recompress_videos.py` | 整批重壓影片 | —— |

其餘 14 支是一次性的產圖／產音效／測試工具（`gen_ui_art`、`gen_sfx_v2`、`generate_audio`、
`cut_ui_frames`、`slow_server`、`test_audio_cleanup.cjs`、`test_pick_runtime.cjs` 等），
同樣在歷史裡。**`test_audio_cleanup.cjs` 是唯一的回歸測試**，動到 `audioDirector.js` 前值得還原來跑。

## 怎麼跑起來

```bash
cd /Users/longxia7hao/Heroes_Fate && python3 -m http.server 8888 --bind 0.0.0.0
```

`http://127.0.0.1:8888/index.html`，改碼後**強制重新整理**（Cmd+Shift+R）。這只是本機預覽；**要讓睿哥手機看到，一定要 push**（見上方）。

注意：本機的 `python3 -m http.server` 對 Range 請求會回 200 而不是 206，這是 iOS Safari 音訊曾經播不出來的根因（見 v1.2.1）。GitHub Pages 正確回 206，所以**手機測試優先用 Pages 網址**，本機 server 只用來看未 push 的改動。

## 三個最常踩的坑

1. **改了檔案但手機看到舊的** → 快取版本沒 +1。三層都要顧：
   - 改 JS／CSS → `index.html` 裡對應的 `?v=N` +1
   - 換影片 → `js/videoPlayer.js` 的 `MEDIA_VERSION` +1（改 manifest 則另加 `MANIFEST_VERSION`）
   - 換素材（影片／圖／音檔）→ 重算 `js/assetVersions.js` 的逐檔雜湊表（**產生它的 `tools/` 已於 v1.115 移除，見下方「工具已經不在了」**；`ART_VERSION`／`MEDIA_VERSION` 只是查不到時的退路）

   **但最陰的一層是 `index.html` 自己**：頂端那三個 `<meta http-equiv="Cache-Control">`／`Pragma`／`Expires`
   **對瀏覽器的 HTTP 快取完全沒有作用**（只有真的 HTTP header 算數），而 GitHub Pages 給 HTML 的是
   `max-age=600`；更要命的是**分頁只要一直開著不重新整理，`index.html` 根本不會再被抓一次**，
   於是上面所有 `?v=` 的努力全部白費。2026-08-13～14 為此誤判過三次。

   現在有兩道防線，**改版時兩件事都要做**：
   **還有一層是 CSS 自己的 `url()`**：`css/ornate.css` 的框與按鈕素材（`assets/ui/*.webp`）
   走的是 CSS，**吃不到 `HF_ASSET_V` 那張逐檔雜湊表**（那是 JS 讀的）。換這幾張圖時要
   **手動把 CSS 裡的 `?v=` +1**，只 +ornate.css 自己的版本沒有用。

   - 更新 `index.html` 的 `.build-stamp`（首頁最下面那行版本印記，**看得到才是新版**）
   - **手動把同一行字寫進 `build.txt`**（兩邊必須一字不差）——
     `game.js` 會以 `no-store` 抓它跟頁面比對，不一樣就跳「有新版本 · 點一下更新」。
     **忘了改，玩家就永遠收不到更新提示。**
2. **換了影片就要重製 poster**（`assets/videos/poster/{attack,victory,final}/`、`poster/boss/arrival.jpg`）。切入層在影片載入前顯示的是 poster 首幀，忘了重製就會「先閃一張舊角色圖」。
   **`recompress_videos.py` 整批重壓也算換影片** —— 2026-09-11 那次沒重製，45 張 poster 全部停在舊編碼，
   其中三支剛好是**閉眼**，還被「分享結果」卡片畫成主圖（`poster/victory/<id>.jpg` 就是那張卡的立繪）。
   換影片後要用 ffmpeg 重抽首幀（參數必須一致）：
   `ffmpeg -y -ss 0.1 -i <影片> -frames:v 1 -vf scale=400:-2 -q:v 4 <poster>`。
   重製完別忘了**載它的那行要有版本號**：走 `artUrl()` 吃 `HF_ASSET_V`，寫死 `?v=2` 或裸路徑都會讓手機從快取拿到舊圖。
3. **演出流程有 early return，加新段落要看清楚位置**。`presentBossRaid()` 曾因為 `if (isDoom) { … return; }` 排在播 final 之前，導致命運審判模式整段最後一擊從來沒播過。加新 ACT 前先確認它在所有 return 之前。

## 雲端 session 測不到的三件事（別把「Chromium 上沒問題」當成沒問題）

1. **H.264 解碼**：headless Chromium 完全解不了，所有 `.mp4` 都是 `ERR_FAILED`。
   要驗影片行為就用 ffmpeg 轉一支 VP9/WebM 當替身。
2. **Range 請求**：本機 `python3 -m http.server` 對 Range 回 **200 不是 206**，
   GitHub Pages 回 206。**快取／Range 相關的東西一定要用會回 206 的伺服器測**
   （`scratchpad/pages_like.py` 那類）。2026-09-05 就因為這個誤判「只抓一次」，
   實際上線是邊播邊多抓一整支。
3. **安全區 `env(safe-area-inset-*)`**：headless 沒有瀏海，全部是 0。
   版面問題查不出來時，把 `inset: 59px 8.8px 34px` 之類的值灌進去模擬 iPhone。

## 驗證方式

用瀏覽器工具開 360×640，注入 log 記錄 `#stage` 的 `dataset.act` 與切入層 video 的 `currentSrc`，靠截圖推進被節流的動畫，最後讀 log ＋ 確認 console error 為 0。設定裡的「命運卡」「命運一擊」是**按設定視窗「關閉」時才寫回** `state.opts`，用程式勾選 checkbox 不會生效。
