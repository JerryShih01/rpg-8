# TSGH Pharmacy RPG

這是一個基於 React + Vite 的公藥查核 RPG 遊戲。

## 部署說明 (GitHub + Vercel)

本專案已設定為支援 Vercel 靜態網站部署。由於 Vercel 的標準部署為靜態網站或 Serverless Functions，本遊戲已內建 **LocalStorage 備援機制**，即使沒有後端資料庫，遊戲進度與數據也會儲存在使用者的瀏覽器中。

### 步驟 1: 推送到 GitHub

1.  在 GitHub 上建立一個新的 Repository。
2.  將本專案推送到該 Repository：
    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    git branch -M main
    git remote add origin <你的 GitHub Repository URL>
    git push -u origin main
    ```

### 步驟 2: 在 Vercel 上部署

1.  前往 [Vercel Dashboard](https://vercel.com/dashboard)。
2.  點擊 **"Add New..."** -> **"Project"**。
3.  選擇並匯入你剛剛建立的 GitHub Repository。
4.  在 **"Configure Project"** 頁面：
    *   **Framework Preset**: 選擇 `Vite`。
    *   **Root Directory**: 保持預設 (`./`)。
    *   **Build Command**: 保持預設 (`vite build`)。
    *   **Output Directory**: 保持預設 (`dist`)。
    *   **Install Command**: 保持預設 (`npm install`)。
5.  點擊 **"Deploy"**。

### 注意事項

*   **資料儲存**：在 Vercel 上部署時，遊戲會自動切換到「客戶端模式」，所有遊戲進度（使用者、徽章、測驗成績）都會儲存在瀏覽器的 `localStorage` 中。
*   **管理員後台**：管理員後台的「匯出 CSV」功能在 Vercel 上會匯出**當前瀏覽器**中儲存的遊戲數據。
*   **環境變數**：本專案目前不需要額外的環境變數即可運作。若未來需要整合 Gemini API，請在 Vercel 的 Settings -> Environment Variables 中設定 `GEMINI_API_KEY`。

## 本地開發

若要在本地開發並使用完整的 SQLite 資料庫功能：

1.  安裝依賴：
    ```bash
    npm install
    ```
2.  啟動開發伺服器（包含後端 API）：
    ```bash
    npm run dev
    ```
3.  開啟瀏覽器訪問 `http://localhost:3000`。
