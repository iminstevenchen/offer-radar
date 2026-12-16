# 06. Build guide

Build in small steps and test each one before starting the next. This order keeps every step demonstrable.

## Step 1: Data and build script

Create `build-tracker.js` and an `applications.json` with three fictional rows (use [`templates/applications.example.json`](../templates/applications.example.json)). Validate statuses and types, and generate `applications-data.js`. Export `JSON_FILE`, `key(row)` and `build()`.

**Done when:** running the script regenerates the data file and rejects an invalid status.

## Step 2: Server and launcher

Create `server.js` (built-ins only) serving `app.html` and the applications API on `127.0.0.1:4173`. Add a one-click launcher. Implement `addApp` with URL normalization and a 409 on duplicates.

**Done when:** you can add, edit and list rows through the API, a duplicate add is refused, a request with a wrong `Host` header or a cross-site `Origin` is refused, and two URLs that differ only by a job-ID parameter (for example `gh_jid`) are **not** treated as duplicates.

## Step 3: Pipeline UI

Build `app.html`: table, status and type filters, text search, deadline sort, inline status change, notes, and an add/edit dialog.

**Done when:** you can run a full fake application from Observe to Offer in the browser.

## Step 4: Watch list, first adapters

Create `companies.js` with Greenhouse, Lever and Ashby (simple public JSON). Implement baseline and NEW logic and the per-company error messages. Test against real public boards.

**Done when:** the first check baselines a company, and a simulated new posting shows as NEW.

## Step 5: More adapters

Add Workday, SmartRecruiters, Workable and Oracle. Record sample responses as fixtures.

**Done when:** each adapter passes its fixture test.

## Step 6: Companies tab and outreach

Add the Companies tab, LinkedIn search links, the contacts merge endpoint and the draft-email dialog (copy and `mailto:` only).

**Done when:** a contact button prefills a draft and nothing is ever sent by the app.

## Step 7: Extension

Build the extractor and assessor first and test them on saved pages. Then add the floating button and panel, the background relay, the pairing token and the guarded `/api/clip` route.

**Done when:** saving a job from a real posting creates a row, and a request without the token is rejected.

## Step 8: Standing instructions

Put [`templates/claude-project-instructions.md`](../templates/claude-project-instructions.md) into your assistant's project settings so every session follows the same rules.

## Kickoff prompt

Paste [`templates/kickoff-prompt.md`](../templates/kickoff-prompt.md) into your assistant at the start, then give it one step at a time.

## Common pitfalls

- Starting with the UI before the data model is stable.
- Treating search-result links as final posting URLs.
- Forgetting to restart the server after replacing `server.js`.
- Trusting a heuristic verdict instead of reading the posting.
- Guarding only the extension routes. Every route needs the Host check, and every non-GET route needs the custom header and an Origin check.
- Dropping the whole query string when normalizing URLs. Greenhouse, iCIMS and Taleo keep the job ID there, so different jobs get merged.
- Committing personal data. Use the `.gitignore` provided.
