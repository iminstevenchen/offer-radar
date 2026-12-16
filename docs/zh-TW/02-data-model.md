[English](../02-data-model.md) · **繁體中文**

# 02. 資料模型

`applications.json` 是一個 JSON 陣列，每一列一個物件。必要欄位：`company`、`role`、`type`、`status`。其餘皆為選填。此檔案的 JSON Schema 位於 [`templates/applications.schema.json`](../../templates/applications.schema.json)。

## 欄位

| 欄位 | 意義 |
|---|---|
| `company`, `role` | 文字。若有職缺編號（requisition ID），請放在 `role` 中。 |
| `type` | `Full-time`、`Part-time`、`Internship`、`Co-op`、`New grad`、`PhD`。需要時可自行新增。 |
| `status` | 請見下方流程。 |
| `deadline` | `YYYY-MM-DD`，或留空。 |
| `location`, `industry` | 文字。 |
| `source` | 你在哪裡找到的，例如 `LinkedIn (screenshot 2026-12-07)`。 |
| `url` | **真正的職缺網址**。搜尋結果的網址只是暫代，不是最終連結。 |
| `sponsor` | 在職缺中找到的簽證或擔保（sponsorship）相關措辭。 |
| `notes` | 附日期的備註，例如 `[2026-12-08] verified on employer site: ...`。只能附加，不可覆寫。 |
| `addedAt` | `YYYY-MM-DD`。 |
| `target` | 布林旗標，標示夢想公司。 |
| `contact`, `referrals`, `careerFair`, `jobAlert` | 選填的人脈欄位。 |
| `checkNote` | 由連結檢查工具寫入，例如 `Unreadable via fetch on 2026-12-06`。 |
| `history` | 選填。狀態隨時間的變化：`[{ "status": "Applied", "date": "YYYY-MM-DD" }]`。請見[狀態歷程](#狀態歷程)。 |

## 狀態流程

```
Observe → Want to apply → Applied → OA / Assessment → Phone screen → Interview → Final round → Offer
                                   ↘ Rejected · Withdrawn · Ghosted
```

- **Observe** 用於任何有興趣但尚未驗證的項目。可以放心多用。
- 只有在職缺已於雇主自己的頁面上驗證之後，才升級為 **Want to apply**。
- **Applied** 由本人設定，而且只有在外部申請真正提交之後才能設定。

## 去重

當兩列的標準化網址相同，或 `company + role` 相同時，視為重複。

標準化網址的方法如下：

1. 轉為小寫，並移除協定、`www.` 與結尾的斜線。
2. **只**移除追蹤參數：`utm_*`、`trk`、`ref`、`source`、`src`、`gh_src`、`lever*`、`fbclid`、`gclid`、`mc_*`、`sid` 與 `session`。保留其他所有查詢參數，並將剩下的參數排序，讓參數順序不影響結果。
3. LinkedIn 網址要正規化為 `linkedin.com/jobs/view/{id}`，ID 取自路徑或 `currentJobId` 參數。

不要整段丟掉查詢字串。有些應徵者追蹤系統會把職缺 ID 放在查詢字串中：Greenhouse 使用 `gh_jid`，iCIMS 與 Taleo 也是如此。如果丟掉查詢字串，`...?gh_jid=111` 與 `...?gh_jid=222` 就會變成同一個網址，不同的職缺就會被當成重複而遭拒絕。

```js
const TRACKING = /^(utm_|trk|lever|mc_|session)|^(ref|source|src|gh_src|fbclid|gclid|sid)$/i;

function normalizeUrl(raw) {
  const u = new URL(raw);
  const host = u.hostname.replace(/^www\./, "").toLowerCase();
  if (host === "linkedin.com") {
    const id = u.searchParams.get("currentJobId") || (u.pathname.match(/\/jobs\/view\/(?:[^/]*-)?(\d+)/) || [])[1];
    if (id) return `linkedin.com/jobs/view/${id}`;
  }
  const kept = [...u.searchParams].filter(([k]) => !TRACKING.test(k)).sort(([a], [b]) => a.localeCompare(b));
  const query = new URLSearchParams(kept).toString();
  return host + u.pathname.toLowerCase().replace(/\/$/, "") + (query ? "?" + query : "");
}
```

當你嘗試新增重複項目時，伺服器會回傳 HTTP 409。

## 安全編輯程序

每一次自動化編輯都遵循相同的四個步驟：

1. 將 `applications.json` 複製到 `data/backups/applications-before-<reason>-<date>-<timestamp>.json`。若資料夾不存在，請先建立。
2. 讀取 JSON，在記憶體中修改各列，並略過重複項目。
3. 寫入暫存檔，再重新命名覆蓋原檔。
4. 執行建置步驟，重新產生 `applications-data.js`。

```js
const B = require(process.argv[2] + "/build-tracker.js"), fs = require("fs"), path = require("path");
const today = new Date().toISOString().slice(0, 10);
const backups = path.join(path.dirname(B.JSON_FILE), "data", "backups");
fs.mkdirSync(backups, { recursive: true });
fs.copyFileSync(B.JSON_FILE, path.join(backups, `applications-before-add-rows-${today}-${Date.now()}.json`));
const all = JSON.parse(fs.readFileSync(B.JSON_FILE, "utf8"));
const have = new Set(all.map(B.key));
const rows = [ /* new row objects */ ];
let n = 0;
for (const r of rows) {
  if (have.has(B.key(r))) { console.log("skip duplicate:", r.company, r.role); continue; }
  all.push({ deadline: "", addedAt: today, ...r }); have.add(B.key(r)); n++;
}
fs.writeFileSync(B.JSON_FILE + ".tmp", JSON.stringify(all, null, 2));
fs.renameSync(B.JSON_FILE + ".tmp", B.JSON_FILE);
B.build();
console.log("added", n, "total", all.length);
```

## 狀態歷程

`history` 為選填。每次 `status` 改變時附加一筆記錄，且絕不修改舊的記錄：

```json
"history": [
  { "status": "Want to apply", "date": "2026-01-02" },
  { "status": "Applied", "date": "2026-01-04" },
  { "status": "Phone screen", "date": "2026-01-15" }
]
```

它能讓追蹤表變成可以分析的資料：

- **回覆率：** 進展超過 Applied 的列數，除以曾到達 Applied 的列數。
- **首次回覆所需天數：** Applied 之後第一筆記錄的日期，減去 Applied 的日期。
- **最佳來源：** 哪些 `source` 的值會帶來電話面試或面試。
- **明確的 Ghosted 規則：** 當一個職缺在 Applied 狀態停留固定天數（例如 21 天）仍沒有回覆時，就標記為 Ghosted。只要決定一次天數，之後每次都以相同方式套用，回覆率才會保持可信。

完整的虛構範例位於 [`templates/applications.example.json`](../../templates/applications.example.json)。
