# Offer Radar

**Offer Radar is a blueprint for building your own private, local-first job-application command center, with a Chrome clipper, a company watch list and an AI-assisted workflow.**

![version](https://img.shields.io/badge/version-1.0.1-blue) ![last updated](https://img.shields.io/badge/last%20updated-2026--12--16-informational) ![license](https://img.shields.io/badge/license-MIT-green) ![stack](https://img.shields.io/badge/stack-Node.js%20%7C%20Chrome%20MV3%20%7C%20vanilla%20JS-lightgrey)

| | |
|---|---|
| **Author** | Steven Chen ([@iminstevenchen](https://github.com/iminstevenchen)) |
| **Version** | 1.0.1 |
| **Last updated** | 2026-12-16 |
| **Copyright** | © 2026 Steven Chen |
| **License** | MIT (see [LICENSE](LICENSE)) |

---

## Why this exists

A serious job search is a data-management problem. In one season I was tracking more than a hundred roles across LinkedIn, school portals, company career sites, recruiter emails and career-fair notes. Spreadsheets drifted out of date, deadlines slipped, and I kept spending time on postings that turned out to exclude visa sponsorship.

I built Job Hub to fix three things:

1. **One source of truth** for every application, deadline and status.
2. **Less manual checking.** A watch list that looks at company career sites for new postings, and a browser extension that reads a posting and tells me whether it is worth my time.
3. **Safer decisions.** Every screening step records where a fact came from, and nothing is ever submitted or emailed without a human pressing the final button.

This repository, **Offer Radar**, is the **design guide** for that system, which I call Job Hub. It explains the architecture, the data model and the workflows in enough detail that you (or an AI coding assistant working with you) can build your own version.

> **Scope note.** This repository documents the design and how to rebuild it. It does not include my personal data, my contacts or my private implementation. You create your own data (see [Make it yours](docs/05-make-it-yours.md)).

## Who it is for

- **New graduates and graduate students** running a high-volume search who need structure.
- **International students (F-1 / OPT / STEM OPT)** who must screen for sponsorship and E-Verify early. The screening rules are optional and easy to edit or remove.
- **Career-center staff and peer mentors** who want a reference workflow to share.
- **Developers who want a practical example** of a zero-dependency Node app, a Manifest V3 extension and human-in-the-loop AI automation.

It is **not** an auto-apply bot, and it will not become one. If you want a tool that submits applications for you, this is the wrong project.

## How it helps

| Problem | What the system does |
|---|---|
| Rows scattered across tabs and notes | One `applications.json` with a clear status pipeline and deadlines |
| New postings missed | Watch list reads public ATS endpoints (Greenhouse, Lever, Ashby, Workday and more); first check is a baseline, later checks flag **NEW** for 7 days |
| Wasted time on ineligible roles | Extension gives a red / yellow / green verdict and quotes the sponsorship sentence it found |
| Stale or fake links | Workflow requires verifying each posting on the employer's own page and recording the real URL, requisition ID and date |
| Awkward outreach | Per-company LinkedIn search links, a contacts list and a draft-email dialog that **never sends** |
| Lost history | Dated notes, automatic backups before every edit |
| Privacy worries | Server binds to `127.0.0.1`; the extension needs a shared secret; no cloud, no accounts |

## What is inside

```
offer-radar/
├── README.md                     you are here
├── LICENSE                       MIT, © 2026 Steven Chen
├── CHANGELOG.md                  dated release notes
├── CONTRIBUTING.md               how to send feedback or recommendations
├── docs/
│   ├── 01-architecture.md        components, folder layout, security model
│   ├── 02-data-model.md          schema, statuses, dedupe rules
│   ├── 03-companies-and-extension.md   ATS adapters, watch logic, outreach, Chrome extension
│   ├── 04-workflows.md          the repeatable AI-assisted workflows and guardrails
│   ├── 05-make-it-yours.md      what you must personalise yourself
│   ├── 06-build-guide.md        step-by-step build order and a kickoff prompt
│   └── 07-skills-and-knowledge.md   skills used and the knowledge behind them
└── templates/
    ├── applications.example.json
    ├── referral-contacts.example.json
    ├── claude-project-instructions.md
    └── kickoff-prompt.md
```

## Quick start

1. Read [Architecture](docs/01-architecture.md) and [Data model](docs/02-data-model.md) (10 minutes).
2. Copy `templates/applications.example.json` into your own project folder as `applications.json`.
3. Open your AI coding assistant in that folder and paste [templates/kickoff-prompt.md](templates/kickoff-prompt.md).
4. Follow [docs/06-build-guide.md](docs/06-build-guide.md) one step at a time, testing after each.
5. Complete [docs/05-make-it-yours.md](docs/05-make-it-yours.md) with your own targets, rules and contacts.

Requirements: Node.js 18+, Google Chrome, and an AI coding assistant with access to a project folder. Optional connectors (email, calendar, browser) speed up the workflows but are not needed to run the app.

## Design principles

- **Zero dependencies.** Node built-ins only (`http`, `fs`, `crypto`). Nothing to install, nothing to audit.
- **Local-first.** Your data stays on your machine.
- **Human in the loop.** The system prepares; you submit, send and sign.
- **Reversible by default.** Back up, edit, rebuild, in that order, every time.
- **Evidence over guesses.** Heuristic verdicts are labelled as heuristics, and every verified fact is dated and sourced in the row's notes.

## About the author

I'm Steven Chen, a graduate student in the Master of Science in Data Science program at Vanderbilt University. I built Job Hub as a working tool for my own job search and then documented the design so others can reuse the approach. The project reflects how I like to work: model the data first, automate the boring parts, keep a person in charge of consequential actions, and write down the rules so they are repeatable.

I designed the system and its rules, and I built it using AI-assisted development (Claude), reviewing and testing the output at each step. The workflows in this guide describe that collaboration honestly, including where the AI must stop and ask.

See [Skills and knowledge](docs/07-skills-and-knowledge.md) for the specific skills this project draws on.

## Feedback and recommendations

I welcome suggestions, corrections and ideas.

- **Open an issue** in this repository for bugs, unclear sections or feature requests.
- **Email me** at **chenimin1006@gmail.com** for private feedback or recommendations.
- Please do **not** send personal documents, résumés or credentials in an issue or email.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## Disclaimer

This guide is general information, not legal or immigration advice. Work-authorization rules (OPT, STEM OPT, H-1B, E-Verify) change and depend on your situation. Confirm them with your school's international student office and the employer. Review sites and third-party data used in the workflows can be incomplete or out of date. Verify before you rely on them.

## License and copyright

Copyright © 2026 Steven Chen. Released under the [MIT License](LICENSE). You may use, copy, modify and share this material, provided the copyright notice and license text are kept.
