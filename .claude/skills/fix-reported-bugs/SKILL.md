---
name: fix-reported-bugs
description: Fix bugs reported in this app end to end - reproduce, find the root cause, fix it without duplicating code, test it, explain what happened, commit and push. Use whenever the user asks to fix a bug, handle BUG_REPORT.md, look into wrong hours, days or totals, or make a failing test pass, even if they don't mention the skill.
---

# Fix reported bugs

Take a report (`BUG_REPORT.md`, or what the user describes) to a tested, explained and pushed fix.

## 1. Understand

- Read the whole report and list **every** symptom and every person affected. The failing test
  usually covers only one of them.
- Read the README: its rules decide what "correct" means. If the report contradicts them, ask.
- Run `npm ci` if `node_modules` is missing, then `npm test` and `npm run typecheck`, and note
  what already fails, so old failures aren't confused with new ones.

## 2. Find the root cause

Follow the data from where it is stored to where it is shown (`src/server/` → `src/shared/` →
`src/web/`). Name the line that is wrong and why. Then search for the same mistake elsewhere:
a fix in the API alone can leave the page showing something else.

## 3. Reproduce each symptom

Write a failing test for each symptom that has none, in the existing test file for that code,
reusing its setup helpers. See it fail for the expected reason before fixing: a test that never
failed proves nothing. Never weaken or delete a test to get it to pass.

## 4. Fix

- Fix the cause, where it is, with the smallest change that covers all the symptoms.
- Don't repeat yourself: look for an existing helper before writing one, keep each rule in one
  place, and delete code the fix leaves unused. Don't abstract what is used once.
- Prefer the platform to a new dependency, match the surrounding style, and leave unrelated
  code alone; mention other problems you notice instead.
- Update the README if its description is no longer true.

## 5. Verify

Run `npm test` and `npm run typecheck`; both must pass. If the code depends on the machine's
time zone or locale, run the tests under several, e.g. `TZ=America/New_York npm test`.
Reread `git diff` for leftovers. If something still fails, stop and report it; don't commit.

## 6. Explain, commit and push

Write the explanation once, as the commit message, and reuse it for the pull request and the
reply to the user:

```
<What is fixed, in the imperative, under 72 characters>

What happened: <what people saw, in plain words>
Why: <the root cause>
Fix: <what changed, and why there>
Tests: <what is now covered>
```

- Work on a branch such as `fix/<short-name>`, not the default one. Stage files by name, and
  check that no secrets or `node_modules` are included.
- Push with `git push -u origin <branch>` and, on GitHub, open a pull request with `gh pr create`.
  Don't force-push or merge.
- With no git repository or no remote, ask the user where it should go. Don't create or publish
  a repository on your own: it decides who can see the code.

In the reply, give the explanation, the test results, the commit and pull request link, and
anything not done or worth a follow-up, such as stored data or past payroll to correct.
