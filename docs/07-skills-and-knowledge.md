# 07. Skills and knowledge behind the project

This page maps each part of Job Hub to the skills it exercises and the knowledge those skills rest on. It describes what the project involves, so you can see what you would practise by building it.

| Area | Skills applied | Knowledge behind it |
|---|---|---|
| **Data modeling** | Designing a flat, auditable schema; defining a status pipeline; choosing dedupe keys; append-only notes | Relational and tabular data modeling, normalization, data quality and entity resolution |
| **Backend and API design** | Building a REST-style JSON API with Node's `http`; atomic file writes; clear error responses; status codes such as 409 for conflicts | HTTP semantics, CORS, file-system atomicity, idempotent operations |
| **Security engineering** | Loopback-only binding; origin allow-listing for the extension; shared-secret pairing; constant-time comparison; least-privilege extension permissions | Threat modeling for local tools, browser extension security, secure token handling |
| **Integration work** | Reading public applicant-tracking-system endpoints (Greenhouse, Lever, Ashby, SmartRecruiters, Workable, Workday, Oracle HCM); pagination; timeouts; graceful failure | REST and JSON, POST-based search APIs, rate and error handling, defensive parsing |
| **Rule-based text analysis** | Extracting structured data (JSON-LD `JobPosting`) with fallbacks; regular-expression classification of titles and sponsorship language; red / yellow / green scoring | Text processing and NLP fundamentals, information extraction, precision and recall trade-offs of keyword heuristics |
| **Browser extension development** | Manifest V3 service worker, content scripts, message passing, shadow-DOM UI, `chrome.storage` | Web platform APIs, DOM, extension architecture and permissions |
| **Front-end development** | Single-page UI in vanilla JavaScript: tables, filters, dialogs, event delegation | JavaScript, HTML and CSS, state handling without a framework |
| **Testing and verification** | Fixture-based tests with a DOM simulator; recorded API responses; checking work against sources; arithmetic and timezone checks | Test design, reproducibility, evidence-based verification |
| **Human-in-the-loop automation** | Writing standing instructions; defining stop points (no auto-submit, no auto-send); logging evidence; reviewing AI output at every step | Responsible AI-assisted development, prompt and workflow design, risk-based approval gates |
| **Privacy by design** | Local-first storage; keeping personal files out of version control; scrubbed examples | Data minimization, privacy risk of personal records |
| **Technical writing** | Architecture notes, runbooks, handoff guides, changelogs | Documentation structure, audience-focused writing |

## How I work

- **Model the data first.** A clean schema makes every later feature simpler.
- **Prefer simple tools.** Built-in libraries before packages, plain files before databases.
- **Automate the repeatable, supervise the consequential.** Repetitive checks are automated. Anything that sends, submits or signs requires a person.
- **Write rules down.** Rules in a document can be reviewed, shared and improved. Rules in someone's head cannot.
- **Label uncertainty.** Heuristics are called heuristics, and unverified facts are marked unverified.

## Background

My formal training is in data science (Master of Science in Data Science, Vanderbilt University), including statistics, machine learning, data engineering and natural language processing. Job Hub applies that training to a practical problem: structured data, text classification and careful evaluation, wrapped in a small, secure application.

## Tools used to build it

Node.js, vanilla JavaScript, Chrome Manifest V3, JSON, regular expressions, a DOM simulator for tests, and an AI coding assistant (Claude) used under the review and approval rules described in [workflows](04-workflows.md).
