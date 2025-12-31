# 影片播放 + 剪輯（本機執行）

這是一個純前端工具：使用者在瀏覽器中選擇本機影片檔，輸入起訖時間後剪輯並下載片段（輸出為 `.webm`）。

## 特性
- ✅ 全程本機執行（不會上傳影片）
- ✅ 不需要安裝任何軟體
- ✅ 建議使用 Chrome / Edge（需要 `captureStream` 與 `MediaRecorder`）

## GitHub Pages 部署
1. 建立一個 GitHub repository（例如 `video-trim-tool`）
2. 把本專案的 `index.html` 放在 repo 根目錄（root）
3. 到 GitHub → **Settings** → **Pages**
4. **Build and deployment**：
   - Source 選 **Deploy from a branch**
   - Branch 選 `main`（或 `master`） / folder 選 `/ (root)`
5. 儲存後，等 GitHub 顯示你的 Pages 網址（例如 `https://<user>.github.io/<repo>/`）

## 使用方式
1. 打開頁面
2. 選擇影片檔案
3. 輸入起始/結束時間（mm:ss）
4. 按「剪輯並下載」

> 注意：此工具是「錄製播放器輸出」的方式產生片段，因此輸出會是 `.webm`，畫質/碼率依瀏覽器支援而定。
