# 03. Companies watch list, outreach and Chrome extension

## Companies watch list (`companies.js`)

A factory: `require("./companies.js")(dataDir)` returns list, add, remove and check functions backed by `data/companies.json`.

### ATS adapters

Detect the applicant tracking system from the careers URL, then call that system's public JSON endpoint. Every adapter returns `[{ id, title, location, url, posted }]`.

| ATS | URL pattern | Endpoint idea |
|---|---|---|
| Greenhouse | `*.greenhouse.io/<token>` | `boards-api.greenhouse.io/v1/boards/<token>/jobs` |
| Lever | `jobs.lever.co/<token>` | `api.lever.co/v0/postings/<token>?mode=json` |
| Ashby | `jobs.ashbyhq.com/<token>` | `api.ashbyhq.com/posting-api/job-board/<token>` |
| SmartRecruiters | `*.smartrecruiters.com/<token>` | `api.smartrecruiters.com/v1/companies/<token>/postings`, paged by 100 |
| Workable | `apply.workable.com/<token>` | POST `apply.workable.com/api/v3/accounts/<token>/jobs` |
| Workday | `<tenant>.<wdN>.myworkdayjobs.com/<site>` | POST `/wday/cxs/<tenant>/<site>/jobs` with a `searchText` per keyword |
| Oracle HCM | `*.oraclecloud.com/.../sites/<site>` | experimental |
| Other | generic | may fail on JavaScript-heavy pages; say so in the UI |

Be a polite client. Check on demand, or at most once or twice a day, one company at a time with a short pause between requests, and send a `User-Agent` that names the tool. Read each site's terms of use before you automate against it. The public job-board APIs listed above are published for this kind of reading. Signed-in sites such as LinkedIn are not, so the tool only opens them in your own browser and never scrapes them.

Public endpoints can change without notice. Treat every adapter as best-effort and show clear errors ("timed out", "returned 403") instead of failing silently. Use a request timeout (15 seconds worked well).

### Filtering

Keep a posting when its title matches an **include** pattern (for example data scientist, analyst, data engineer, machine learning, analytics, statistics, applied scientist). Drop it when it matches an **exclude** pattern (senior, principal, staff, director, manager, lead, intern, level III or IV). Give a boost to level cues such as entry-level, junior, new grad, early career, associate, rotational or development program. Tune these three patterns to your own targets first.

### New-posting logic

1. The first successful check of a company is a silent **baseline**. All current postings become "known".
2. Later checks compare posting IDs against the known set. Unseen IDs are flagged **NEW** for 7 days.
3. Each card offers **Add** (creates an `Observe` row through the normal add function, which dedupes) and **Dismiss**.

### Company card actions

Check now, open the LinkedIn jobs search, open the careers page, expand postings, edit the careers URL, remove the company.

## Job aggregators as a lead source

A job aggregator (a public board that lists postings from many employers) is a good source of leads, but it is a different kind of source from a company's own careers page. Treat it with these rules.

1. **Check the rules first.** Read the site's `robots.txt` and terms of use before any automated read. Many aggregators publish no API or feed, and some forbid scraping. If the terms do not allow automated reading, do not automate it.
2. **Prefer what the site offers.** Use its saved-search alerts, email digests or RSS if it has them. Point the alert emails at the inbox your tracker already checks, and let the tool turn each alert into a lead.
3. **Otherwise use your own browser at human pace.** Open the board yourself, filter by your targets, and clip the interesting rows with the extension, or let an assistant you supervise read the page you have open. Do not run a headless crawler against it.
4. **A listing is a lead, not a fact.** Aggregators lag, repost old jobs and drop the sponsorship line. Before a row leaves `Observe`, open the employer's own posting and confirm that it is still open, the exact title and ID, the location, and the work-authorization wording.
5. **Dedupe through the normal add function.** Rows from an aggregator go through the same URL normalization as everything else (see [data model](02-data-model.md)). Prefer the employer's URL over the aggregator's URL when you have both.
6. **Record the source.** Put the aggregator in the `source` field so that you can later tell which sources produce jobs you actually apply to, and drop the ones that do not.

## Outreach

Each company card also helps with networking, without sending anything.

- **LinkedIn people-search links** opened in your own signed-in browser: first-degree connections, second-degree connections, alumni of your school, and recruiters. LinkedIn changes its URL parameters from time to time, so test the links when you build them.
- **Known contacts** from two optional private files (see [`templates/referral-contacts.example.json`](../templates/referral-contacts.example.json)). One button per contact prefills the draft dialog.
- **Draft-email dialog.** Templates with placeholders for company, role, contact, how you know them and one specific reason you like the team. Buttons: Copy and Open in mail (`mailto:`). It never sends.

Whether you actually have connections at a company requires your signed-in LinkedIn, so that check is done in your browser (by you, or by an assistant you supervise) and the result is then written into your contacts file.

## Chrome extension (Manifest V3)

Files: `manifest.json`, `extract.js`, `content.js`, `background.js`, `popup.html`, `popup.js`, and icons.

### Extraction (`extract.js`)

`jhExtract()` reads the current page in this order:

1. JSON-LD `JobPosting` data.
2. Site-specific fallbacks for the career sites you use most.
3. Open Graph tags, the first `h1`, then the page title.

It returns title, company, location, URL, a description, up to 20,000 characters of full text, the sentences that mention sponsorship, and a `noSponsor` flag. Detect sponsorship wording by running the pattern over the **full text**, not only over long sentences, and add the matched context to the list of quoted lines.

### Assessment (`jhAssess`)

Returns a level and a list of reasons.

| Level | Typical triggers |
|---|---|
| Red | wording that excludes sponsorship or OPT; closed posting; senior, staff or principal titles; "5+ years" |
| Yellow | "3 to 4 years"; ambiguous work-authorization wording |
| Green | entry-level cues |

This is a keyword heuristic and is labelled as one in the UI. Always read the posting.

### Page integration

- `jhLooksLikeJob()` decides whether the page is a job page, so the floating button does not appear everywhere.
- `content.js` renders a shadow-DOM "+ Job Hub" button and a small panel with the verdict, editable fields and Save.
- `background.js` relays the save to `POST http://127.0.0.1:4173/api/clip` with the `x-jobhub-token` header. Content scripts do not call the server directly, because of CORS and the origin guard.
- `popup.html` and `popup.js` show the same verdict and form from the toolbar, plus a field to paste the pairing token (kept in `chrome.storage.local`).

### Install (once)

1. Open `chrome://extensions` and turn on Developer mode.
2. Choose **Load unpacked** and select the `extension/` folder.
3. Open the popup and paste the token shown in the Job Hub's Companies tab.

Request host access only for `http://127.0.0.1:4173/*`, plus `activeTab`, `scripting` and `storage`.

### Testing approach

Test the extractor and assessor against saved HTML fixtures of real job pages using a DOM simulator such as jsdom, and test each ATS adapter with recorded JSON responses. Keep fixtures free of personal data.
