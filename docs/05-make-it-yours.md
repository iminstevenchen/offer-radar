# 05. Make it yours

This guide deliberately contains no personal data. Create the following yourself and keep them out of version control (the provided `.gitignore` already excludes the usual files).

## Checklist

- [ ] **Target roles and seniority.** Edit the include, exclude and level-cue patterns in `companies.js` and the title rules in the extension's assessor.
- [ ] **Work authorization.** Write the screening rules that match your situation (see [workflow 3](04-workflows.md)), or remove them.
- [ ] **Résumé versions.** Decide which one is the default for each role family and keep the files outside the repository.
- [ ] **Starting company list** and their careers URLs. Most can start without a URL and be filled in later.
- [ ] **Contacts.** Create `data/referral-contacts.json` and `data/career-fair-contacts.json` from the examples.
- [ ] **Email templates** in your own voice. Keep them short and specific.
- [ ] **Language.** If your interface language is not English, ask your assistant to localize UI text and error messages.
- [ ] **Status vocabulary and types** if the defaults do not fit (for example, add `Referral requested`).
- [ ] **Deadlines.** Decide how far ahead you want warnings.

## Privacy checklist before you share anything

- No `applications.json`, `data/` folder, tokens, contacts or résumés in any repository.
- Screenshots and exports scrubbed of names, emails and phone numbers.
- The pairing token is never pasted into chats, issues or commits.
