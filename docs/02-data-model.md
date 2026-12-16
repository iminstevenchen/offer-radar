# 02. Data model

`applications.json` is a JSON array. One object per row. Required fields: `company`, `role`, `type`, `status`. Everything else is optional. A JSON Schema for the file is in [`templates/applications.schema.json`](../templates/applications.schema.json).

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
| `history` | Optional. Status changes over time: `[{ "status": "Applied", "date": "YYYY-MM-DD" }]`. See [Status history](#status-history). |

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

Normalize a URL like this:

1. Lower-case it and drop the scheme, `www.` and any trailing slash.
2. Remove **tracking** parameters only: `utm_*`, `trk`, `ref`, `source`, `src`, `gh_src`, `lever*`, `fbclid`, `gclid`, `mc_*`, `sid` and `session`. Keep every other query parameter and sort the ones that remain, so parameter order does not matter.
3. For LinkedIn, canonicalize to `linkedin.com/jobs/view/{id}`, taking the ID from the path or from the `currentJobId` parameter.

Do not drop the whole query string. Several applicant-tracking systems keep the job ID in the query: Greenhouse uses `gh_jid`, and iCIMS and Taleo do the same. If you drop the query, `...?gh_jid=111` and `...?gh_jid=222` become one URL, and a different job is rejected as a duplicate.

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

The server returns HTTP 409 when you try to add a duplicate.

## Safe edit procedure

Every automated edit follows the same four steps:

1. Copy `applications.json` to `data/backups/applications-before-<reason>-<date>-<timestamp>.json`. Create the folder first if it does not exist.
2. Read the JSON, change rows in memory, skip duplicates.
3. Write to a temp file and rename it over the original.
4. Run the build step to regenerate `applications-data.js`.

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

## Status history

`history` is optional. Append one entry each time `status` changes and never edit old entries:

```json
"history": [
  { "status": "Want to apply", "date": "2026-01-02" },
  { "status": "Applied", "date": "2026-01-04" },
  { "status": "Phone screen", "date": "2026-01-15" }
]
```

It turns the tracker into data you can analyze:

- **Response rate:** rows that moved past Applied, divided by rows that reached Applied.
- **Days to first reply:** the date of the first entry after Applied minus the Applied date.
- **Best sources:** which `source` values lead to a phone screen or interview.
- **A clear Ghosted rule:** mark a role Ghosted when it has sat in Applied with no reply for a fixed number of days, for example 21. Pick your number once and apply it the same way every time, so the response rate stays honest.

A complete fictional example is in [`templates/applications.example.json`](../templates/applications.example.json).
