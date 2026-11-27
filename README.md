# 龍潭國小 iPad 電量監控站

桃園市龍潭區龍潭國民小學資訊組使用的全校 iPad 電量自動監控系統。每 15 分鐘自動從 Jamf Pro 讀取全校 iPad 電量，標示出可能「充電線沒插好或壞掉」的平板，打開網頁即可確認巡車清單。

- 龍潭國小正式網站：https://komogi-debug.github.io/ipad-battery-monitor/
- 改編自石門國小阿凱老師開源專案：https://github.com/cagoooo/ipad-battery-monitor
- 開源授權：MIT（保留 [`LICENSE`](LICENSE) 原作者標示）
- 零主機、零費用：GitHub Actions 抓資料，GitHub Pages 放網頁，Google Apps Script 當鬧鐘

## 龍潭國小充電車配置

命名規則為 `LTES-車號-格號`（例如 `LTES-01-01` 代表第一車 01 號），設定於 [`config.json`](config.json)：

| 充電車 | Jamf 前綴代號 | 目前台數 | 備註 |
|---|---|---|---|
| 第一車 | `LTES-01` | 31 台 | `LTES-01-01` ～ `LTES-01-31` |
| 第二車 | `LTES-02` | 31 台 | `LTES-02-01` ～ `LTES-02-31` |
| 第三車 | `LTES-03` | 31 台 | `LTES-03-01` ～ `LTES-03-31` |
| 第四車 | `LTES-04` | 31 台 | `LTES-04-01` ～ `LTES-04-31` |
| 第五車 | `LTES-05` | 31 台 | 原 15 號報廢，由 `LTES-09-30` 遞補（系統自動對應至第五車 15 號） |
| 第六車 | `LTES-06` | 31 台 | `LTES-06-01` ～ `LTES-06-31` |
| 第七車 | `LTES-07` | 32 台 | `LTES-07-01` ～ `LTES-07-32` |
| 第八車 | `LTES-08` | 32 台 | `LTES-08-01` ～ `LTES-08-32` |
| 第九車 | `LTES-09` | 29 台 | `LTES-09-01` ～ `LTES-09-29`（原 30 號移至第五車 15 號） |

> **調度覆寫規則（`overrides`）**：`config.json` 已設定將 `LTES-09-30` 自動顯示在**第五車 15 號**並加上調度備註。
> - 若原報廢機 `LTES-05-15` 尚未從 Jamf 移除，第五車會暫時看到兩格 15 號（舊機顯示「很久沒回報」），從 Jamf 移除報廢機即可。
> - 若未來在 Jamf 將遞補機直接改名為 `LTES-05-15`，系統仍會自動正確歸類在第五車 15 號。
> - 日後如有其他報廢遞補或跨車調度，直接修改 `config.json` 的 `overrides` 即可。

## 功能一覽

1. **每 15 分鐘**自動從 Jamf 讀取全校平板電量與回報時間。
2. **每小時**可選用自動請平板回報最新電量。
3. 依門檻標出異常平板，提供「今天要去檢查的平板」清單、「充電車格子圖」與 A4 **列印巡車單**（`Ctrl+P`）。
4. 支援 Google Chat 聊天室異常推播（選用）。

| 標記 | 預設條件（可在 `config.json` 調整） |
|---|---|
| 電量危險 | 低於 20% |
| 電量偏低 | 20–49% |
| 半夜沒充飽 | 學生車平板在 0:00–7:30 回報時不到 80%，且之後未回升到 80% |
| 連續低電量 | 最新回報與至少 2 小時前的回報皆低於 50% 且未回升 |
| 很久沒回報 | 超過 72 小時未回報電量 |

## 上線設定步驟

### 步驟 1：建立 GitHub 專案並上傳程式碼

在 `komogi-debug` 帳號下建立公開專案（建議名稱 `ipad-battery-monitor`），將本資料夾內的檔案推送至 `main` 分支。

### 步驟 2：設定 GitHub Secrets 與 Variables

進入專案的 **Settings → Secrets and variables → Actions**：

**Secrets 分頁**：

| 名稱 | 填寫內容 |
|---|---|
| `JAMF_URL` | Jamf 網址，例如 `https://xxxx.jamfcloud.com`（結尾不要加 `/`） |
| `JAMF_CLIENT_ID` / `JAMF_CLIENT_SECRET` | 建議：Jamf 唯讀 API 用戶端 ID 與密碼（優先使用） |
| `JAMF_USER` / `JAMF_PASSWORD` | 無 API 用戶端時填學校 Jamf 管理帳密 |
| `GCHAT_WEBHOOK` | 選填：Google Chat 聊天室 Webhook 網址 |

**Variables 分頁（選用）**：

| 名稱 | 填寫內容 |
|---|---|
| `JAMF_SEND_UPDATE_INVENTORY` | 填 `1` 可定期請平板主動回報最新電量 |
| `JAMF_UPDATE_INTERVAL_MIN` | 回報指令間隔分鐘數，預設 `60` |

### 步驟 3：啟用 GitHub Pages 並執行第一次抓取

1. 到 **Settings → Pages**，將 **Source** 設為 **GitHub Actions**。
2. 到 **Actions** 分頁 → 選擇「**iPad 電量監控（每 15 分鐘）**」→ 按 **Run workflow**。
3. 執行完成出現綠色勾勾後，即可開啟：https://komogi-debug.github.io/ipad-battery-monitor/

### 步驟 4（建議）：設定 Google Apps Script 每 15 分鐘定時觸發

GitHub 內建 cron 排程偶爾延遲，建議設定 Google Apps Script 鬧鐘：

1. 至 GitHub 頭像 → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**：
   - Repository access：**Only select repositories** → 選擇 `ipad-battery-monitor`
   - Permissions：**Actions** 設為 **Read and write**
2. 到 https://script.google.com 新增專案，貼上 [`gas/Code.gs`](gas/Code.gs) 內容（已預先設為 `komogi-debug/ipad-battery-monitor`）。
3. 左側齒輪「專案設定」→「指令碼屬性」→ 新增 `GITHUB_TOKEN`，值貼上剛產生的金鑰。
4. 回到編輯器，上方函式選 `setup` → 執行並授權完成。

## 隱私與安全

- 帳密只存於 GitHub Secrets 與 Apps Script 指令碼屬性，程式碼中不含任何機密。
- 頁面只顯示裝置名稱、使用者名稱、機型、電量與回報時間，不顯示序號、IP、UDID。
- 電量歷史紀錄只保留 14 天。

## 授權與致謝

本專案以 MIT License 釋出（詳見 [`LICENSE`](LICENSE)），感謝桃園市龍潭區石門國民小學 [阿凱老師](https://cagoooo.github.io/Akai/) 製作並開源原版系統。
