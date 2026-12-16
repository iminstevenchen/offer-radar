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
Chrome extension ─ background ▶ server.js   (Host, Origin and token checks)
server.js ─▶ companies.js ─▶ public ATS endpoints (only when you press "Check")
```

## Security model

The app is designed to be boring and safe. Every route is guarded, not only the extension routes. Any web page open in the same browser can send requests to `127.0.0.1`, so binding to loopback alone is not enough.

1. **Bind to loopback only.** `server.listen(4173, "127.0.0.1")`. Nothing on your network can reach it.
2. **Check the Host header on every request.** Refuse any `Host` other than `127.0.0.1:4173` or `localhost:4173`. This blocks DNS rebinding, where an attacker's domain is pointed at `127.0.0.1` so the browser treats your API as its own.
3. **Require a custom header on every non-GET request.** The request must carry `x-requested-with: jobapp`, and its `Origin`, if present, must be the app itself. A custom header forces a CORS preflight that other websites cannot pass, so they cannot send cross-site writes.
4. **Guard the extension routes more tightly.** `/api/clip` and `/api/clip/ping` accept extension traffic only when:
   - the `Origin` is the extension's origin, and
   - the `x-jobhub-token` header equals the secret in `data/clip-token.txt`, compared with `crypto.timingSafeEqual` after a length check. The function throws when the two buffers differ in length, so compare lengths first.
5. **Pin the extension Origin.** A pattern such as `^chrome-extension://[a-p]{32}$` accepts any extension ID. Once your extension is loaded, copy its ID from `chrome://extensions` and compare against that exact origin instead. The token still applies on top.
6. **Generate the secret locally** with `crypto.randomBytes` on first run. It never leaves your machine except when you paste it into the extension.
7. **Write files atomically.** Write to a temp file, then rename.
8. **Never trust client paths.** The API accepts data, not file paths.
9. **No outbound calls by default.** Network access happens only when you press Check on the watch list, and only to the career sites you configured.
10. **No auto-send, no auto-submit.** The email dialog copies text or opens `mailto:`. It does not send.

### Guard example

Call it first in the request handler: `const denied = guard(req, token); if (denied) { res.writeHead(denied); return res.end(); }`.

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

## Why zero dependencies

Fewer moving parts means nothing to install, nothing to update and nothing that can quietly change. For a tool that holds a private job search, a small auditable surface is a feature.

## Operating notes

- After replacing `server.js`, stop the old process and start it again. An old process keeps serving the old routes, and the UI will show "not found" for new features.
- Back up the whole `Web/` folder now and then. `applications.json` is the file that matters.
