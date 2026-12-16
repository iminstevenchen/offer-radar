[English](../06-build-guide.md) · **繁體中文**

# 06. 建置指南

分小步驟建置，並在開始下一步之前測試每一步。這個順序能讓每一步都可以展示。

## 步驟 1：資料與建置腳本

建立 `build-tracker.js` 與一個含有三列虛構資料的 `applications.json`（使用 [`templates/applications.example.json`](../../templates/applications.example.json)）。驗證狀態與類型，並產生 `applications-data.js`。匯出 `JSON_FILE`、`key(row)` 與 `build()`。

**完成標準：** 執行腳本會重新產生資料檔，並拒絕無效的狀態。

## 步驟 2：伺服器與啟動器

建立 `server.js`（只使用內建模組），在 `127.0.0.1:4173` 提供 `app.html` 與申請 API。加入一鍵啟動器。實作 `addApp`，包含網址標準化，以及對重複項目回傳 409。

**完成標準：** 你可以透過 API 新增、編輯與列出各列；新增重複項目會被拒絕；`Host` 標頭錯誤或跨站 `Origin` 的請求會被拒絕；而且只差在職缺 ID 參數的兩個網址（例如 `gh_jid`）**不會**被視為重複。

## 步驟 3：流程介面

建置 `app.html`：表格、狀態與類型篩選器、文字搜尋、依截止日排序、行內狀態變更、備註，以及新增/編輯對話框。

**完成標準：** 你可以在瀏覽器中走完一個完整的模擬申請，從 Observe 到 Offer。

## 步驟 4：關注清單與第一批轉接器

建立 `companies.js`，包含 Greenhouse、Lever 與 Ashby（簡單的公開 JSON）。實作基準與 NEW 邏輯，以及各公司的錯誤訊息。以真實的公開看板進行測試。

**完成標準：** 第一次檢查會為某家公司建立基準，而模擬出的新職缺會顯示為 NEW。

## 步驟 5：更多轉接器

加入 Workday、SmartRecruiters、Workable 與 Oracle。將範例回應錄製為測試資料。

**完成標準：** 每個轉接器都通過它的測試資料測試。

## 步驟 6：Companies 分頁與人脈接觸

加入 Companies 分頁、LinkedIn 搜尋連結、聯絡人合併端點，以及草擬郵件對話框（只有複製與 `mailto:`）。

**完成標準：** 按下聯絡人按鈕會預先填入草稿，而且應用程式絕不會寄出任何東西。

## 步驟 7：擴充功能

先建置擷取器與評估器，並用儲存下來的頁面測試。然後加入浮動按鈕與面板、背景轉送、配對權杖，以及有防護的 `/api/clip` 路由。

**完成標準：** 從真實職缺儲存一筆職缺會建立一列，而沒有權杖的請求會被拒絕。

## 步驟 8：常駐指示

將 [`templates/claude-project-instructions.md`](../../templates/claude-project-instructions.md) 放入助理的專案設定，讓每個工作階段都遵循相同的規則。

## 啟動提示詞

一開始先把 [`templates/kickoff-prompt.md`](../../templates/kickoff-prompt.md) 貼給你的助理，然後一次只交給它一個步驟。

## 常見陷阱

- 在資料模型穩定之前就先做介面。
- 把搜尋結果的連結當成最終的職缺網址。
- 替換 `server.js` 之後忘了重新啟動伺服器。
- 相信啟發式判斷的結果，而不是閱讀職缺內容。
- 只防護擴充功能的路由。每一條路由都需要 Host 檢查，而每一條非 GET 路由都需要自訂標頭與 Origin 檢查。
- 標準化網址時丟掉整段查詢字串。Greenhouse、iCIMS 與 Taleo 把職缺 ID 放在那裡，所以不同的職缺會被合併。
- 提交個人資料。請使用附帶的 `.gitignore`。
