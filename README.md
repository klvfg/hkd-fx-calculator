# HKD FX Calculator — Mobile App / PWA

這是一個可安裝到 iPhone、iPad 或 Android 主畫面的 Progressive Web App（PWA）。支援 HKD 對 JPY、KRW、USD、TWD、RMB、AUD 及 EUR 的換算。

## 使用方法

1. 將整個資料夾上傳到支援 HTTPS 的靜態網站服務，例如 GitHub Pages、Netlify 或 Vercel。
2. 用手機的 Safari（iPhone/iPad）或 Chrome（Android）開啟網站網址。
3. iPhone：按分享 → 加入主畫面。Android：按 Chrome 三點選單 → 安裝 App／加入主畫面。
4. 安裝後會以獨立 App 視窗啟動，不顯示瀏覽器網址列。

## 檔案

- `index.html`：計算器主程式
- `manifest.webmanifest`：App 名稱、圖示、啟動模式
- `sw.js`：Service Worker，快取 App 外殼與已載入的前端依賴
- `app-icon.svg`：iOS/Android 主畫面圖示

注意：瀏覽器的 PWA 安裝功能通常要求 HTTPS；直接以 `file://` 開啟 HTML 不能安裝成 App。即時匯率需要網路，無網路時會使用內建基準匯率。
