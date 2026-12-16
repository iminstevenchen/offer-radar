# Changelog

All notable changes to this guide are recorded here. Dates are `YYYY-MM-DD`.

## [1.5.0] - 2026-12-16

### Added
- Traditional Chinese (Taiwan) edition: `README.zh-TW.md` and `docs/zh-TW/` (all seven docs), with a language switch link at the top of the English README.

## [1.4.1] - 2026-12-16

### Added
- Workflows: "Audit checklist for ranking and filters" (seven logic checks for priority, top picks, sorting and progress).

## [1.4.0] - 2026-12-16

### Added
- Docs: "Job aggregators as a lead source" in the companies guide. It covers checking robots.txt and terms first, using alerts or feeds when the site offers them, supervised use of your own browser otherwise, treating listings as leads to verify on the employer site, deduping, and recording the source.

## [1.3.1] - 2026-12-16

### Changed
- License section now spells out what MIT allows and requires, asks for visible credit on derivative work, and states that the license covers only original material.
- Added an Acknowledgements section crediting career-ops (MIT) and confirming no files were copied from it.

## [1.3.0] - 2026-12-16

### Security
- Documented that every route is guarded: Host check on every request, `x-requested-with: jobapp` and an Origin check on every non-GET request, and the extension token on `/api/clip` routes.
- Added a `guard(req)` example, a length check before `crypto.timingSafeEqual`, and the advice to pin the extension Origin to your own extension ID.

### Fixed
- URL dedupe now describes the real rule: keep every query parameter except tracking ones, sort them, and canonicalize LinkedIn links. Dropping the whole query string merges different Greenhouse, iCIMS and Taleo jobs.
- The safe-edit example now makes the backup it describes, uses today's date for `addedAt`, and catches duplicates inside the same batch.

### Added
- Optional `history` field for status changes, with funnel metrics and a Ghosted rule.
- `templates/applications.schema.json` (JSON Schema draft 2020-12).
- Polite-client and terms-of-use guidance for the watch list, plus a matching README disclaimer sentence.
- Build guide: stricter Step 2 "Done when" and two new common pitfalls.
- `.gitignore`: backups, temp files, env files, `extension-id.txt`, and résumé or export files.
- Assistant instructions: keep job-ID parameters and append to `history`.

## [1.2.0] - 2026-12-16

### Added
- `assets/`: animated radar banner, feature cards, status pipeline strip and divider, each in light and dark variants.

### Changed
- README restyled with a Swiss-grid look, colour-matched badges and emoji-free headings.
- Confidentiality review: no personal data, tokens or real application records in the repo or its history.

## [1.1.0] - 2026-12-16

### Changed
- Redesigned the README: centered header, badges, navigation links, flow and architecture diagrams, feature table, collapsible skills summary.

## [1.0.1] - 2026-12-16

### Changed
- Renamed the repository from `job-hub-guide` to `offer-radar` and updated titles and references. The system it documents is still called Job Hub.

## [1.0.0] - 2026-12-15

Initial public release of the Job Hub design guide.

### Added
- Architecture, data model, companies watch list, outreach and Chrome extension documentation.
- Repeatable AI-assisted workflows: screenshot triage, posting verification, eligibility screening, application assist, inbox triage, company research.
- Build guide with ordered steps and a kickoff prompt.
- Templates: example data files and standing instructions for an AI assistant.
- Skills-and-knowledge map describing the engineering and data skills the project draws on.
- MIT license, contribution and feedback guidelines.
