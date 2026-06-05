# 電子借據與還款系統 V04 PWA

## GitHub Pages 上傳方式

1. 建立一個 GitHub Repository。
2. 將本資料夾內的檔案全部上傳到 Repository 根目錄：
   - index.html
   - manifest.json
   - service-worker.js
   - icons/icon-192.png
   - icons/icon-512.png
3. 到 Repository Settings → Pages。
4. Source 選擇 `Deploy from a branch`。
5. Branch 選擇 `main`，資料夾選擇 `/root`，按 Save。
6. 等待 GitHub Pages 產生網址後，用手機 Safari / Chrome 開啟。
7. iPhone：分享 → 加入主畫面。Android：瀏覽器選單 → 安裝應用程式。

## 注意

此版本維持外部 CDN，不是完全離線版。首次載入與外部資源仍需要網路。Service Worker 會快取已載入資源，提高再次開啟穩定性。
