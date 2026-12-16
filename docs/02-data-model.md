# 02. Data model

`applications.json` is a JSON array. One object per row. Required fields: `company`, `role`, `type`, `status`. Everything else is optional.

## Fields

| Field | Meaning |
|---|---|
| `company`, `role` | Text. Put a requisition ID in `role` when you have one. |
| `type` | `Full-time`, `Part-time`, `Internship`, `Co-op`, `New grad`, `PhD`. Add your own if needed. |
| `status` | See pipeline below. |
| `deadline` | `YYYY-MM-DD`, or empty. |
| `location`, `industry` | Text. |
| `source` | Where you found it, for example `LinkedIn (screenshot 2026-12-07)`. |
| `url` | The **real posting URL**. A search-results URL is a placeholder, not a final link. |
| `sponsor` | The visa or sponsorship wording found in the posting. |
| `notes` | Dated notes, for example `[2026-12-08] verified on employer site: ...`. Append, never overwrite. |
| `addedAt` | `YYYY-MM-DD`. |
| `target` | Boolean flag for dream companies. |
| `contact`, `referrals`, `careerFair`, `jobAlert` | Optional networking fields. |
| `checkNote` | Written by the link checker, for example `Unreadable via fetch on 2026-12-06`. |

## Status pipeline

```
Observe → Want to apply → Applied → OA / Assessment → Phone screen → Interview → Final round → Offer
                                   ↘ Rejected · Withdrawn · Ghosted
```

- **Observe** is for anything interesting that is not verified yet. Use it freely.
- Promote to **Want to apply** only after the posting has been verified on the employer's own page.
- **Applied** is set by the person, and only after the external application was truly submitted.

## Deduplication

Two rows are duplicates when their normalized URLs match, or when `company + role` match.

Normalize a URL by lower-casing it and dropping the scheme, `www.`, query string, tracking parameters and trailing slash. For LinkedIn, canonicalize to `linkedin.com/jobs/view/{id}`. The server returns HTTP 409 when you try to add a duplicate.

## Safe edit procedure

Every automated edit follows the same four steps:

1. Copy `applications.json` to `data/backups/applications-before-<reason>-<date>.json`.
2. Read the JSON, change rows in memory, skip duplicates.
3. Write to a temp file and rename it over the original.
4. Run the build step to regenerate `applications-data.js`.

```js
const B = require(process.argv[2] + "/build-tracker.js"), fs = require("fs");
const all = JSON.parse(fs.readFileSync(B.JSON_FILE, "utf8"));
const have = new Set(all.map(B.key));
const rows = [ /* new row objects */ ];
let n = 0;
for (const r of rows) {
  if (have.has(B.key(r))) { console.log("skip duplicate:", r.company, r.role); continue; }
  all.push({ deadline: "", addedAt: "YYYY-MM-DD", ...r }); n++;
}
fs.writeFileSync(B.JSON_FILE + ".tmp", JSON.stringify(all, null, 2));
fs.renameSync(B.JSON_FILE + ".tmp", B.JSON_FILE);
B.build();
console.log("added", n, "total", all.length);
```

A complete fictional example is in [`templates/applications.example.json`](../templates/applications.example.json).
