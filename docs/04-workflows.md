# 04. AI-assisted workflows and guardrails

These are the repeatable procedures I run with an AI assistant on top of the app. The assistant edits data and prepares drafts. I make the decisions and press the final buttons.

## Global rules

1. **Back up, then edit, then rebuild**, every time.
2. **Never auto-submit** an application and never auto-send an email or message.
3. **Never enter passwords**, create accounts or accept terms for me. Those stay with the person.
4. **Never mark a role as Applied** until the external application is truly submitted.
5. **Record evidence.** Every verified fact goes into `notes` with a date and its source.
6. **Say what you could not verify.** Unreadable pages and missing information are reported, not guessed.

## 1. Screenshot triage

Input: screenshots of job search results or recommendation digests.

1. List each role with company, level, location and visible signals (connections, early-applicant badge, pay).
2. Sort into **apply now / watch / skip**, with one-line reasons: level mismatch, wrong function, sponsorship wording, location.
3. Wait for approval, then add rows as `Want to apply` or `Observe`.
4. State plainly that links from a screenshot are search URLs and need replacing with the real posting.

## 2. Verify before you apply

Search results are not postings. For each candidate row, open the **employer's own careers page** and record:

- real posting URL and requisition ID
- posted date and any stated application window
- minimum qualifications, in the posting's own terms
- salary range, if listed
- the exact sponsorship sentence, if any

Then back up, update the row, replace the placeholder URL and append a dated note. If a page cannot be read, write that in `checkNote`.

## 3. Eligibility screening (international students)

Optional. Edit or delete to match your situation.

- Skip postings that exclude OPT or STEM OPT or any sponsorship.
- Treat "initial right to work" or "authorized to work without sponsorship" as ambiguous. Mark yellow and ask the recruiter.
- Prefer employers that say they will consider sponsoring, are E-Verify enrolled (required for STEM OPT), or have a visible sponsorship history.
- Be careful with staffing and consulting firms: check for unpaid training periods and placement risk. OPT limits the number of unemployment days.
- Some employers cap the number of applications per candidate. Note any cap before applying.

## 4. Application assist

With a browser tool, the assistant can open an application, fill fields from the saved profile and attach the right résumé. It stops before the final submit and shows the page. The person reviews and submits.

## 5. Inbox triage

With an email connector, ask for a review of recent job-related messages. The assistant:

1. Searches recent threads for application, interview, assessment and recruiter keywords.
2. Opens only the relevant ones.
3. For each, reports what it is, how urgent it is, any risk, and a suggested reply.
4. Drafts replies without sending them.

For scheduling replies, convert time zones explicitly, propose slots that fit the person's own calendar, and state any assumption (for example, if the calendar could not be read).

## 6. Research a company before saying yes

Search employee reviews and the company's public sponsorship history, and recent news. Report positives and negatives separately, with sources, and flag what could not be verified. Reviews are anecdotal and may be outdated.

## 7. Housekeeping

- Use `Observe` liberally and promote after verification.
- Keep a short priority list (top roles by deadline and fit), refreshed after each session.
- Keep notes dated and append-only so history is never lost.

Ready-to-use standing instructions are in [`templates/claude-project-instructions.md`](../templates/claude-project-instructions.md).

## Audit checklist for ranking and filters

Run this after you add many rows or change the scoring. Each item is a bug that shows up in real use.

1. **Operator precedence in "top picks".** `type !== "PhD" && prio === "P1" || prio === "P2"` lets every P2 through, PhD rows included. Wrap the priority test in parentheses.
2. **Leads are not picks.** A "worth applying" list should only show rows you decided to pursue (`Want to apply`). Rows in `Observe` have not been verified, and they crowd out real picks.
3. **Expired postings with no date.** If a posting has no deadline but its note says expired or closed, mark it `Closed`. Otherwise it keeps a high priority forever.
4. **Unscored rows and urgency.** A row with no fit score should not skip the deadline bonus. Give it a neutral default score so a deadline in the next few days can still lift it.
5. **Sorting with missing values.** `a.days - b.days` returns NaN when a date is missing, which breaks the order. Use `(a.days ?? Infinity)`.
6. **Progress denominators.** If leads are counted as "not applied yet", the progress percentage drops every time you import a list. Decide whether leads belong in the denominator and say so on screen.
7. **Mixed default view.** A default filter that merges `Want to apply` and `Observe` hides the difference. Sort by status first, or make the default `Want to apply`.
