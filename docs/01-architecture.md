# 01. Architecture

Job Hub is a local web application with a companion Chrome extension. It uses Node.js built-ins only and stores everything in plain JSON files on your computer.

## Components

| Component | Role |
|---|---|
| `applications.json` | **Single source of truth.** An array of row objects, one per job or program. |
| `build-tracker.js` | Reads the JSON, validates it, writes `applications-data.js` for the UI, and exports helpers (`JSON_FILE`, `key(row)`, `build()`) for small maintenance scripts. |
| `server.js` | Dependency-free `http` server on `127.0.0.1:4173`. Serves the UI and a small JSON API. |
| `app.html` | Single-page UI in vanilla JavaScript: pipeline table, filters, dialogs, Companies tab. |
| `companies.js` | Watch list and ATS adapters (a factory that takes a data directory). |
| `extension/` | Chrome Manifest V3 clipper: reads a posting, scores it, saves it to the local server. |
| `scoring.js` | Optional priority score per row. |
| `data/` | Generated and private files: watch list, pairing token, contacts, backups. |

## Folder layout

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

## Request flow

```
Browser (UI) ───────────────▶ server.js ──▶ applications.json ──▶ build-tracker.js ──▶ applications-data.js
Chrome extension ─ background ▶ server.js   (token + origin check)
server.js ─▶ companies.js ─▶ public ATS endpoints (only when you press "Check")
```

## Security model

The app is designed to be boring and safe.

1. **Bind to loopback only.** `server.listen(4173, "127.0.0.1")`. Nothing on your network can reach it.
2. **Guard the extension routes.** Only `/api/clip` and `/api/clip/ping` accept extension traffic, and only when:
   - the `Origin` matches `^chrome-extension://[a-p]{32}$`, and
   - the `x-jobhub-token` header equals the secret in `data/clip-token.txt`, compared with `crypto.timingSafeEqual`.
3. **Generate the secret locally** with `crypto.randomBytes` on first run. It never leaves your machine except when you paste it into the extension.
4. **Write files atomically.** Write to a temp file, then rename.
5. **Never trust client paths.** The API accepts data, not file paths.
6. **No outbound calls by default.** Network access happens only when you press Check on the watch list, and only to the career sites you configured.
7. **No auto-send, no auto-submit.** The email dialog copies text or opens `mailto:`. It does not send.

## Why zero dependencies

Fewer moving parts means nothing to install, nothing to update and nothing that can quietly change. For a tool that holds a private job search, a small auditable surface is a feature.

## Operating notes

- After replacing `server.js`, stop the old process and start it again. An old process keeps serving the old routes, and the UI will show "not found" for new features.
- Back up the whole `Web/` folder now and then. `applications.json` is the file that matters.
