# TSV 資料檔讀取程式
## 專案簡介
本專案為一個使用 C# Windows Forms 開發的資料處理公用程式。主要展示如何讀取以 Tab 鍵分隔的 TSV 格式文字檔，並將資料結構化呈現在視窗介面中。

程式內部建立自訂單字類別來管理資料，透過多欄位的 `ListView` 清單檢視控制項完整顯示單字、音標、音檔路徑與解釋。同時加入防閃爍重繪技術、狀態列即時回報功能，以及關閉程式前的安全防護確認機制，提升整體操作體驗。

## 執行說明
1. **載入檔案**：
   * 點擊上方選單列 `File` -> `Open`。
   * 在開啟檔案對話方塊中，將右下角副檔名篩選器切換為 **`Text files (*.txt)`**，選取專案目錄下的 `WordCards.txt`。
2. **檢視與操作**：
   * 檔案成功載入後，畫面中央的清單會顯示所有單字資訊，左下角狀態列會顯示總載入數量。
   * 點選 `Help` -> `About` 可開啟關於視窗查看組件與開發資訊。
   * 點擊 `File` -> `Exit` 關閉程式，系統會彈出「確定要離開嗎？」的防呆確認視窗。

## 截圖畫面
<img width="1058" height="615" alt="image" src="https://github.com/user-attachments/assets/738b12d3-e770-4090-9b7b-53b59017a1d9" />
<br>
<img width="540" height="364" alt="image" src="https://github.com/user-attachments/assets/87b3f140-7c1e-4e6d-9631-0d809e585ab4" />

