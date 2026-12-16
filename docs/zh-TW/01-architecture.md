[English](../01-architecture.md) · **繁體中文**

# 01. 架構

Job Hub 是一個本機網頁應用程式，搭配一個 Chrome 擴充功能。它只使用 Node.js 內建模組，並將所有資料以純 JSON 檔案儲存在你的電腦上。

## 元件

| 元件 | 角色 |
|---|---|
| `applications.json` | **唯一資料來源。** 由列物件組成的陣列，每個職缺或學程一列。 |
| `build-tracker.js` | 讀取 JSON、驗證內容、為介面寫出 `applications-data.js`，並匯出輔助函式（`JSON_FILE`、`key(row)`、`build()`）供小型維護腳本使用。 |
| `server.js` | 無相依套件的 `http` 伺服器，位於 `127.0.0.1:4173`。提供介面與一組小型 JSON API。 |
| `app.html` | 以原生 JavaScript 撰寫的單頁介面：流程表格、篩選器、對話框、Companies 分頁。 |
| `companies.js` | 關注清單與 ATS 轉接器（一個接收資料資料夾的工廠函式）。 |
| `extension/` | Chrome Manifest V3 剪藏工具：讀取職缺內容、評分，並儲存到本機伺服器。 |
| `scoring.js` | 選用的每列優先順序分數。 |
| `data/` | 產生的私人檔案：關注清單、配對權杖、聯絡人、備份。 |

## 資料夾結構

```
Web/
  app.html  server.js  build-tracker.js  applications.json  applications-data.js
  scoring.js  companies.js  extension/
  data/
    companies.json          watch list (created on first run)
    clip-token.txt          shared secret for the extension (created on first run)
    referral-contacts.json  optional
    career-fair-contacts.json  optional
    backups/                dated copies of applications.json before each edit
  Start Job Hub.command     launcher (use a .bat or a terminal command on other systems)
```

## 請求流程

```
Browser (UI) ───────────────▶ server.js ──▶ applications.json ──▶ build-tracker.js ──▶ applications-data.js
Chrome extension ─ background ▶ server.js   (Host, Origin and token checks)
server.js ─▶ companies.js ─▶ public ATS endpoints (only when you press "Check")
```

## 安全模型

這個應用程式的設計原則是保守而安全。每一條路由都有防護，而不只是擴充功能的路由。同一個瀏覽器中開啟的任何網頁都可以向 `127.0.0.1` 發送請求，所以只綁定迴路位址並不夠。

1. **只綁定迴路位址。** `server.listen(4173, "127.0.0.1")`。網路上的其他裝置都無法連到它。
2. **每個請求都檢查 Host 標頭。** 拒絕任何不是 `127.0.0.1:4173` 或 `localhost:4173` 的 `Host`。這可以阻擋 DNS 重新綁定攻擊，也就是攻擊者讓自己的網域指向 `127.0.0.1`，使瀏覽器把你的 API 當成同源。
3. **每個非 GET 請求都要求自訂標頭。** 請求必須帶有 `x-requested-with: jobapp`，且若有 `Origin`，必須是應用程式本身。自訂標頭會強制觸發 CORS 預檢請求，其他網站無法通過，因此無法發送跨站寫入請求。
4. **對擴充功能路由施加更嚴格的防護。** `/api/clip` 與 `/api/clip/ping` 只有在以下條件都成立時才接受擴充功能的流量：
   - `Origin` 是擴充功能的來源，且
   - `x-jobhub-token` 標頭等於 `data/clip-token.txt` 中的密鑰，並在檢查長度後以 `crypto.timingSafeEqual` 比對。當兩個緩衝區長度不同時，該函式會拋出例外，所以要先比對長度。
5. **固定擴充功能的 Origin。** 像 `^chrome-extension://[a-p]{32}$` 這樣的樣式會接受任何擴充功能 ID。載入你的擴充功能之後，請從 `chrome://extensions` 複製它的 ID，改為與該確切來源比對。權杖仍然會額外套用。
6. **在本機產生密鑰。** 第一次執行時使用 `crypto.randomBytes` 產生。除了你貼到擴充功能的那一次之外，它不會離開你的機器。
7. **以原子方式寫入檔案。** 先寫入暫存檔，再重新命名。
8. **絕不信任用戶端傳來的路徑。** API 接受資料，而不是檔案路徑。
9. **預設不對外連線。** 只有在你於關注清單按下 Check 時才會連網，而且只連到你設定的職涯網站。
10. **不自動寄送，不自動提交。** 電子郵件對話框只會複製文字或開啟 `mailto:`，不會寄出。

### 防護範例

在請求處理函式的最前面呼叫它：`const denied = guard(req, token); if (denied) { res.writeHead(denied); return res.end(); }`。

```js
const crypto = require("crypto");
const HOSTS = ["127.0.0.1:4173", "localhost:4173"];
const EXT_ORIGIN = "chrome-extension://<your-extension-id>"; // pin it once the extension is loaded

function guard(req, token) { // returns 0 when allowed, otherwise an HTTP status
  if (!HOSTS.includes(req.headers.host)) return 403;
  const origin = req.headers.origin;
  if (req.url.startsWith("/api/clip")) {
    const sent = Buffer.from(req.headers["x-jobhub-token"] || ""), want = Buffer.from(token);
    const tokenOk = sent.length === want.length && crypto.timingSafeEqual(sent, want);
    return origin === EXT_ORIGIN && tokenOk ? 0 : 403;
  }
  if (req.method === "GET") return 0;
  const sameOrigin = !origin || origin === `http://${req.headers.host}`;
  return req.headers["x-requested-with"] === "jobapp" && sameOrigin ? 0 : 403;
}
```

## 為什麼零相依套件

活動零件越少，就沒有東西需要安裝、沒有東西需要更新，也沒有東西會悄悄改變。對於一個存放私人求職資料的工具來說，小而可稽核的攻擊面本身就是優點。

## 操作備註

- 替換 `server.js` 之後，請停止舊的處理程序再重新啟動。舊的處理程序會繼續提供舊的路由，介面就會對新功能顯示「not found」。
- 偶爾備份整個 `Web/` 資料夾。真正重要的檔案是 `applications.json`。
