<div align="center">

# 📡 Offer Radar

### Track every role. Screen every posting. Apply on your terms.

A blueprint for building your own private, local-first job-search command center, with a Chrome clipper, a company watch list and human-in-the-loop AI workflows.

![version](https://img.shields.io/badge/version-1.1.0-blue) ![last updated](https://img.shields.io/badge/last%20updated-2026--12--16-informational) ![license](https://img.shields.io/badge/license-MIT-green) ![stack](https://img.shields.io/badge/stack-Node.js%20%7C%20Chrome%20MV3%20%7C%20vanilla%20JS-lightgrey) ![deps](https://img.shields.io/badge/dependencies-0-brightgreen) ![local](https://img.shields.io/badge/data-100%25%20local-success)

[**Why**](#-why-this-exists) · [**How it works**](#-how-it-works) · [**Features**](#-features) · [**Quick start**](#-quick-start) · [**Docs**](#-whats-inside) · [**Feedback**](#-feedback-and-recommendations)

</div>

---

| | |
|---|---|
| **Author** | Steven Chen ([@iminstevenchen](https://github.com/iminstevenchen)) |
| **Version** | 1.1.0 |
| **Last updated** | 2026-12-16 |
| **Copyright** | © 2026 Steven Chen |
| **License** | MIT (see [LICENSE](LICENSE)) |

## 🎯 Why this exists

A serious job search is a data-management problem. In one season I tracked more than a hundred roles across LinkedIn, school portals, company career sites, recruiter emails and career-fair notes. Spreadsheets drifted out of date, deadlines slipped, and I kept spending hours on postings that quietly excluded visa sponsorship.

I built the system to fix three things:

1. **One source of truth** for every application, deadline and status.
2. **Less manual checking.** A watch list scans company career sites for new postings, and a browser extension reads a posting and tells me whether it is worth my time.
3. **Safer decisions.** Every screening step records where a fact came from, and nothing is submitted or sent without a human pressing the final button.

This repository documents the design so you, or an AI coding assistant working with you, can build your own version.

> **Scope note.** This is a design guide. It does not include my personal data, my contacts or my private implementation. You create your own data (see [Make it yours](docs/05-make-it-yours.md)).

## 🧭 How it works

```mermaid
flowchart LR
    A[Find a role<br/>LinkedIn, school portal,<br/>career site, email] --> B{Screen it}
    B -->|Chrome clipper<br/>red / yellow / green| C[Observe]
    B -->|Watch list<br/>NEW postings| C
    C -->|Verify on the<br/>employer's own page| D[Want to apply]
    D -->|You submit| E[Applied]
    E --> F[OA / Phone screen]
    F --> G[Interview]
    G --> H[Final round]
    H --> I[Offer]
    E -.-> X[Rejected / Withdrawn / Ghosted]
    F -.-> X
    G -.-> X
```

```mermaid
flowchart TB
    subgraph Your computer
        UI[app.html<br/>single-page UI] <--> S[server.js<br/>127.0.0.1:4173]
        EXT[Chrome extension<br/>token + origin guard] --> S
        S <--> J[(applications.json<br/>source of truth)]
        S --> W[companies.js<br/>ATS adapters]
        J --> B[backups/]
    end
    W -. only when you press Check .-> ATS[Public career-site APIs]
    AI[AI assistant<br/>edits data, drafts replies] <--> J
    YOU((You)) ==> |decide, submit, send| UI
```

## ✨ Features

| | Feature | What it does |
|---|---|---|
| 📋 | **Pipeline tracker** | One row per role, a clear status pipeline, deadlines, dated notes and automatic backups. |
| 📡 | **Company watch list** | Reads public applicant-tracking-system endpoints (Greenhouse, Lever, Ashby, SmartRecruiters, Workable, Workday, Oracle). The first check is a baseline, later checks flag **NEW** for 7 days. |
| 🧩 | **Chrome clipper** | Reads the posting you are on, quotes the sponsorship sentence it finds, gives a red, yellow or green verdict and saves the job with one click. |
| 🤝 | **Outreach helpers** | LinkedIn people-search links per company, a contacts list and a draft-email dialog that never sends. |
| 🛡️ | **Safe by design** | Binds to `127.0.0.1`, pairs the extension with a secret token, writes files atomically and backs up before every edit. |
| 🤖 | **AI-assisted workflows** | Repeatable procedures for screenshot triage, posting verification, inbox review and company research, with hard stop points. |

### What it is not

It is not an auto-apply bot and it will not become one. The system prepares, you decide.

## 🚀 Quick start

1. Read [Architecture](docs/01-architecture.md) and [Data model](docs/02-data-model.md) (about 10 minutes).
2. Copy `templates/applications.example.json` into your own project folder as `applications.json`.
3. Open your AI coding assistant in that folder and paste [`templates/kickoff-prompt.md`](templates/kickoff-prompt.md).
4. Follow [`docs/06-build-guide.md`](docs/06-build-guide.md) one step at a time, testing after each.
5. Complete [`docs/05-make-it-yours.md`](docs/05-make-it-yours.md) with your own targets, rules and contacts.

Requirements: Node.js 18+, Google Chrome, and an AI coding assistant with access to a project folder. Email, calendar and browser connectors speed up the workflows but the app runs without them.

## 👥 Who it is for

- **New graduates and graduate students** running a high-volume search who need structure.
- **International students (F-1, OPT, STEM OPT)** who must screen for sponsorship and E-Verify early. The screening rules are optional and easy to edit or remove.
- **Career-center staff and peer mentors** who want a reference workflow to share.
- **Developers** who want a practical example of a zero-dependency Node app, a Manifest V3 extension and human-in-the-loop AI automation.

## 💡 How it helps

| Problem | What the system does |
|---|---|
| Rows scattered across tabs and notes | One `applications.json` with a status pipeline and deadlines |
| New postings missed | Watch list scans public ATS endpoints and flags what is new |
| Time lost on ineligible roles | Verdict plus the exact sponsorship sentence, quoted |
| Stale or fake links | Workflow requires the employer's own page, real URL, requisition ID and date |
| Awkward outreach | Search links, a contacts list and drafts that are never sent for you |
| Lost history | Dated, append-only notes and backups before every edit |
| Privacy worries | Loopback-only server, secret-paired extension, no cloud, no accounts |

## 🗂️ What's inside

```
offer-radar/
├── README.md                          you are here
├── LICENSE                            MIT, © 2026 Steven Chen
├── CHANGELOG.md                       dated release notes
├── CONTRIBUTING.md                    how to send feedback or recommendations
├── docs/
│   ├── 01-architecture.md             components, folder layout, security model
│   ├── 02-data-model.md               schema, statuses, dedupe rules
│   ├── 03-companies-and-extension.md  ATS adapters, watch logic, outreach, extension
│   ├── 04-workflows.md                AI-assisted workflows and guardrails
│   ├── 05-make-it-yours.md            what you must personalise yourself
│   ├── 06-build-guide.md              step-by-step build order
│   └── 07-skills-and-knowledge.md     skills used and the knowledge behind them
└── templates/
    ├── applications.example.json
    ├── referral-contacts.example.json
    ├── claude-project-instructions.md
    └── kickoff-prompt.md
```

## 🧱 Design principles

- **Zero dependencies.** Node built-ins only (`http`, `fs`, `crypto`). Nothing to install, nothing to audit.
- **Local-first.** Your data stays on your machine.
- **Human in the loop.** The system prepares. You submit, send and sign.
- **Reversible by default.** Back up, edit, rebuild, in that order, every time.
- **Evidence over guesses.** Heuristics are labelled as heuristics, and every verified fact is dated and sourced.

<details>
<summary><b>Skills this project exercises</b> (full map in <a href="docs/07-skills-and-knowledge.md">docs/07</a>)</summary>

<br>

Data modeling · REST API design · security engineering for local tools · integration with public ATS APIs · rule-based text analysis · Chrome Manifest V3 · vanilla JavaScript UI · fixture-based testing · human-in-the-loop AI automation · privacy by design · technical writing

</details>

## 👤 About the author

I'm Steven Chen, a graduate student in the Master of Science in Data Science program at Vanderbilt University. I built this system as a working tool for my own job search, then documented the design so others can reuse the approach. I like to model the data first, automate the boring parts, keep a person in charge of consequential actions and write the rules down so they are repeatable.

I designed the system and its rules, and I built it with AI-assisted development (Claude), reviewing and testing the output at each step. The workflows in this guide describe that collaboration honestly, including where the AI must stop and ask.

## 📬 Feedback and recommendations

I welcome suggestions, corrections and ideas.

- **Open an issue** for bugs, unclear sections or feature requests.
- **Email me** at **chenimin1006@gmail.com** for private feedback or recommendations.
- Please do **not** send personal documents, résumés or credentials in an issue or email.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## ⚠️ Disclaimer

This guide is general information, not legal or immigration advice. Work-authorization rules (OPT, STEM OPT, H-1B, E-Verify) change and depend on your situation. Confirm them with your school's international student office and the employer. Review sites and third-party data used in the workflows can be incomplete or out of date. Verify before you rely on them.

## 📄 License and copyright

Copyright © 2026 Steven Chen. Released under the [MIT License](LICENSE). You may use, copy, modify and share this material, provided the copyright notice and license text are kept.
