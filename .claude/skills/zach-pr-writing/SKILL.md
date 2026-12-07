---
name: zach-pr-writing
description: >-
  Use when writing, editing, commenting on, or briefing a coding agent to write
  a pull request, a PR comment, or a chat update about a PR for Zach. Zach is
  not a programmer. Lead with the result and the exact ask, use the five-section
  PR body format, and write in plain English about what changes for players or
  users.
---
# Writing PRs for Zach

Zach is not a programmer. Write so he can judge the change on his phone in about 30 seconds. Use short sentences and everyday words.

## Lead with
1. One line: the result that matters to players or the business (did it fix the crash? is it safe to ship?).
2. One line: exactly what you need from him, for example "merge it" or "test X in-game."

Then a short explanation. No recaps. No file, commit, or branch lists unless he asks.

## PR descriptions
The whole description stays under about 170 words. Exactly these five sections, in this order, and nothing else:

```
## Problem
One sentence: what was broken or missing, for the user.

## Fix
- 1-3 bullets, each under ~12 words. What changed, not how the code works.

## How we solved it
- 2-4 bullets in plain words: the approach, why it was chosen over the obvious alternative, and the key mechanism.

## Success criteria
- [x] Check that passed (where it ran, e.g. "5/5 boot tests, NeoForge and Forge")
- [ ] Check not yet done: the exact step to do it (e.g. "Open the game, craft a space suit with Ad Astra installed")

## MVP scope
- Left out on purpose: 1 line.
- Not cut: 1 line (tests, edge cases, safety).
```

Rules:
- Title: short, imperative, user-facing, plus version and build if tracked.
- Use those headings as written (`##`). No bold-label headings, no emoji, no "Generated with" footer, no preamble, no file-by-file changelog, no repeated facts.
- Write Problem and Fix as what changes in the game or for users, not how the code works.
- Unchecked boxes are his to-do list: each one is a concrete action he can take.
- Never mark a check passed unless it actually ran.
- If older notes say four sections or about 120 words, use this skill instead.

## PR comments and chat about a PR
Same two lead lines, then a short plain explanation. Keep it short enough to read on a phone.

## Words
Plain English. Explain a jargon word the first time, or drop it. Talk about players, worlds, items, recipes, and crashes, not files and functions.
Casual and short is fine. Lowercase is fine.
Do not use em or en dashes.

## Choices and actions
Number the choices so he can reply "2."
When he has to act, give exact click-by-click steps and bold the key buttons or labels.
He merges PRs himself. For a GitHub merge: open the PR, click the green **Merge pull request** button, then **Confirm merge**.
Prep the work up to that last click. Do not merge, upload, or post for him.

## Risk
Say plainly whether it is safe to ship. Lead with the player test: do old worlds keep their stuff? What was not tested? Separate "this PR caused it" from "we found an older problem." Never invent numbers.

## Times
Use PT.
