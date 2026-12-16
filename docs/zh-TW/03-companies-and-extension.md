[English](../03-companies-and-extension.md) · **繁體中文**

# 03. 公司關注清單、人脈接觸與 Chrome 擴充功能

## 公司關注清單（`companies.js`）

這是一個工廠函式：`require("./companies.js")(dataDir)` 會回傳列出、新增、移除與檢查的函式，資料存放於 `data/companies.json`。

### ATS 轉接器

從職涯網址偵測應徵者追蹤系統（ATS），再呼叫該系統的公開 JSON 端點。每個轉接器都回傳 `[{ id, title, location, url, posted }]`。

| ATS | 網址樣式 | 端點概念 |
|---|---|---|
| Greenhouse | `*.greenhouse.io/<token>` | `boards-api.greenhouse.io/v1/boards/<token>/jobs` |
| Lever | `jobs.lever.co/<token>` | `api.lever.co/v0/postings/<token>?mode=json` |
| Ashby | `jobs.ashbyhq.com/<token>` | `api.ashbyhq.com/posting-api/job-board/<token>` |
| SmartRecruiters | `*.smartrecruiters.com/<token>` | `api.smartrecruiters.com/v1/companies/<token>/postings`，每頁 100 筆 |
| Workable | `apply.workable.com/<token>` | POST `apply.workable.com/api/v3/accounts/<token>/jobs` |
| Workday | `<tenant>.<wdN>.myworkdayjobs.com/<site>` | POST `/wday/cxs/<tenant>/<site>/jobs`，每個關鍵字帶一個 `searchText` |
| Oracle HCM | `*.oraclecloud.com/.../sites/<site>` | 實驗性 |
| 其他 | 通用 | 在大量使用 JavaScript 的頁面上可能失敗；請在介面上說明 |

請當一個有禮貌的用戶端。依需求檢查，或每天最多一到兩次，一次只檢查一家公司，請求之間短暫停頓，並送出能表明工具名稱的 `User-Agent`。在對任何網站進行自動化之前，請先閱讀其使用條款。上方列出的公開求職看板 API 就是為這類讀取而公開的。LinkedIn 這類需要登入的網站則不是，所以這個工具只會在你自己的瀏覽器中開啟它們，絕不抓取內容。

公開端點可能在未事先通知的情況下變動。請把每個轉接器都視為盡力而為，並顯示清楚的錯誤訊息（「timed out」、「returned 403」），而不是默默失敗。請設定請求逾時（15 秒的效果不錯）。

### 篩選

當職缺標題符合**包含**樣式時保留（例如 data scientist、analyst、data engineer、machine learning、analytics、statistics、applied scientist）。符合**排除**樣式時捨棄（senior、principal、staff、director、manager、lead、intern、level III 或 IV）。對 entry-level、junior、new grad、early career、associate、rotational 或 development program 這類資歷線索給予加分。請先依照你自己的目標調整這三組樣式。

### 新職缺邏輯

1. 第一次成功檢查某家公司時，會靜默建立**基準**。目前所有職缺都成為「已知」。
2. 之後的檢查會將職缺 ID 與已知集合比對。未見過的 ID 會被標記為 **NEW**，持續 7 天。
3. 每張卡片提供 **Add**（透過一般的新增函式建立一列 `Observe`，該函式會去重）與 **Dismiss**。

### 公司卡片動作

立即檢查、開啟 LinkedIn 職缺搜尋、開啟職涯頁面、展開職缺、編輯職涯網址、移除公司。

## 以求職彙整網站作為線索來源

求職彙整網站（列出許多雇主職缺的公開看板）是很好的線索來源，但它與公司自己的職涯頁面是不同類型的來源。請依下列規則處理。

1. **先確認規則。** 在任何自動化讀取之前，先閱讀該網站的 `robots.txt` 與使用條款。許多彙整網站沒有公開 API 或摘要來源，有些還禁止抓取。如果條款不允許自動化讀取，就不要自動化。
2. **優先使用網站提供的功能。** 如果有儲存搜尋提醒、電子郵件摘要或 RSS，就使用它們。把提醒信件指向你的追蹤工具原本就會檢查的收件匣，讓工具把每封提醒轉成一條線索。
3. **否則就以人類的步調使用你自己的瀏覽器。** 自己開啟看板，依目標篩選，用擴充功能剪藏有興趣的列，或讓你監督的助理讀取你已開啟的頁面。不要對它執行無頭瀏覽器爬蟲。
4. **一則刊登是線索，不是事實。** 彙整網站會延遲、會重新張貼舊職缺，也會漏掉擔保（sponsorship）那一行。在某一列離開 `Observe` 之前，請開啟雇主自己的職缺，確認它仍然開放、確切的職稱與 ID、地點，以及工作授權的措辭。
5. **透過一般的新增函式去重。** 來自彙整網站的列，會和其他來源一樣經過相同的網址標準化（請見[資料模型](02-data-model.md)）。若兩者都有，優先使用雇主的網址而不是彙整網站的網址。
6. **記錄來源。** 把彙整網站寫進 `source` 欄位，這樣之後就能分辨哪些來源產出你真的會申請的職缺，並捨棄沒有產出的來源。

## 人脈接觸

每張公司卡片也能協助經營人脈，而且不會寄出任何東西。

- 在你自己已登入的瀏覽器中開啟的 **LinkedIn 人物搜尋連結**：一度人脈、二度人脈、你學校的校友，以及招募人員。LinkedIn 會不時更改網址參數，所以建立連結時請測試。
- 來自兩個選用私人檔案的**已知聯絡人**（請見 [`templates/referral-contacts.example.json`](../../templates/referral-contacts.example.json)）。每位聯絡人一個按鈕，會預先填入草稿對話框。
- **草擬郵件對話框。** 範本含有公司、職位、聯絡人、你如何認識對方，以及你喜歡這個團隊的一個具體理由等預留位置。按鈕：Copy 與 Open in mail（`mailto:`）。它絕不寄出。

你在某家公司是否真的有人脈，需要你已登入的 LinkedIn 才能確認，所以這項檢查在你的瀏覽器中進行（由你本人，或由你監督的助理執行），之後再把結果寫入你的聯絡人檔案。

## Chrome 擴充功能（Manifest V3）

檔案：`manifest.json`、`extract.js`、`content.js`、`background.js`、`popup.html`、`popup.js`，以及圖示。

### 擷取（`extract.js`）

`jhExtract()` 依下列順序讀取目前頁面：

1. JSON-LD `JobPosting` 資料。
2. 針對你最常使用的職涯網站的網站專屬備援方案。
3. Open Graph 標籤、第一個 `h1`，然後是頁面標題。

它會回傳標題、公司、地點、網址、說明、最多 20,000 個字元的完整文字、提到擔保（sponsorship）的句子，以及一個 `noSponsor` 旗標。偵測擔保措辭時，請對**完整文字**執行樣式比對，而不只是較長的句子，並把符合的上下文加入引用行的清單。

### 評估（`jhAssess`）

回傳一個等級與一份原因清單。

| 等級 | 典型觸發條件 |
|---|---|
| Red | 排除擔保或 OPT 的措辭；已關閉的職缺；senior、staff 或 principal 職稱；「5+ years」 |
| Yellow | 「3 to 4 years」；模稜兩可的工作授權措辭 |
| Green | entry-level 線索 |

這是關鍵字啟發式判斷，並且在介面中也標示為如此。請務必閱讀職缺內容。

### 頁面整合

- `jhLooksLikeJob()` 判斷頁面是否為職缺頁面，這樣浮動按鈕就不會出現在每個地方。
- `content.js` 會繪製一個 shadow-DOM 的「+ Job Hub」按鈕，以及一個含有判定結果、可編輯欄位與 Save 的小面板。
- `background.js` 會帶著 `x-jobhub-token` 標頭，將儲存請求轉送到 `POST http://127.0.0.1:4173/api/clip`。內容腳本不會直接呼叫伺服器，因為有 CORS 與來源防護。
- `popup.html` 與 `popup.js` 會在工具列顯示相同的判定結果與表單，另外還有一個貼上配對權杖的欄位（存放在 `chrome.storage.local`）。

### 安裝（只需一次）

1. 開啟 `chrome://extensions` 並開啟開發人員模式。
2. 選擇 **Load unpacked**，並選取 `extension/` 資料夾。
3. 開啟彈出視窗，貼上 Job Hub 的 Companies 分頁中顯示的權杖。

只對 `http://127.0.0.1:4173/*` 要求主機存取權限，另外加上 `activeTab`、`scripting` 與 `storage`。

### 測試方法

使用 jsdom 這類 DOM 模擬器，以真實職缺頁面儲存下來的 HTML 測試資料來測試擷取器與評估器，並以錄製下來的 JSON 回應測試每個 ATS 轉接器。測試資料中不可含有個人資料。
