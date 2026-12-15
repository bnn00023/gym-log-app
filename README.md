# 三天重訓日誌（app）

一週三天的全身重訓課表＋訓練紀錄 PWA，可安裝在 Android 手機上。

**App 網址**：https://bnn00023.github.io/gym-log-app/

## 安裝到 Android

1. 用 Chrome 打開上面的網址
2. 右上角「⋮」→「安裝應用程式」（或「加到主畫面」）

## 功能

- 逐組填重量（kg／lb 擇一，自動換算）與次數；按 ✓ 或「開始休息」開始組間倒數
- 依上次成績建議重量（每組都達次數上限 → 加一小格）
- 週期：第 1～2 週適應期、正式期、每 7 週一次減量週
- 可自選訓練日期補記
- 紀錄每次都自動 commit 到私人 repo（`data/sessions/<id>.json`、`data/settings.json`）

## GitHub 同步

app 用 fine-grained personal access token 透過 GitHub Contents API 寫入紀錄 repo。token 只存在手機瀏覽器的 localStorage，不在這個 repo 裡。建立方式寫在 app「課表」頁最下面。

這個 repo 只放程式，**不放任何訓練紀錄**。
