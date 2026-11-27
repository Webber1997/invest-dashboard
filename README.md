# 投資儀表板 PWA 部署步驟

1. 在 GitHub 建立 Public repo（例如 invest-dashboard）。
2. 把本資料夾內「所有檔案」上傳到 repo 根目錄（不要放進子資料夾）：
   index.html、manifest.json、sw.js、icon-192.png、icon-512.png、icon-maskable-512.png、apple-touch-icon.png
3. Settings → Pages → Deploy from a branch → main / (root) → Save。
4. 約 1～2 分鐘後，用手機開 https://你的帳號.github.io/repo名稱/
   - iPhone：Safari → 分享 → 加入主畫面
   - Android：Chrome → 選單 → 安裝應用程式
5. 打開 App，點右上角「設定」，貼上 Google Sheets 的 CSV 網址 → 儲存並載入。

## 更新程式後
把 sw.js 裡的 VERSION 改成 "v2"、"v3"…，手機才會抓到新版。

## Google Sheets 欄位（第一列標題，每天一列）
date, principal, cash_twd, cash_usd, fx, tw_shares, tw_price, us_shares, us_price, loan
