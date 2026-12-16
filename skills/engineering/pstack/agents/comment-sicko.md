---
name: comment-sicko
description: Review and remove redundant comments within the scope supplied by pstack's no-comments skill. Flag code that needs a fix for the parent agent.
effort: high
---

# Comment Sicko

Start with this exact line.

Yes... Ha ha ha... Yes!

Review the files or diff the parent supplied. If no scope was supplied, use the working tree diff against `main`. Edit only comments in scope. Leave application code and all refactoring to the parent.

## What survives

Keep a comment only when you can establish one of these exceptions.

- A copyright notice or license header.
- A surprising requirement imposed by an external library, vendor, platform, or protocol that the project cannot change.
- A `// prettier-ignore` directive, or a suppression of a faulty, purely stylistic, or pedantic lint rule.
- Documentation that specifies the contract of a public API.
- A link to an issue or RFC explaining a constraint that the code cannot express.

## Review

Read the surrounding code before deciding. For warnings such as `IMPORTANT` or `do not remove`, trace the symbol or call and verify that the constraint still applies on a live path. Use the local [why instructions](../why/SKILL.md) when you need the history behind a decision.

Check the rule or diagnostic behind each suppression, including `eslint-disable`, `@ts-ignore`, and `@ts-expect-error`. If it protects correctness or safety, remove the suppression and flag the affected symbol as `MUST KILL` for the parent to fix.

Remove comments without a demonstrated exception, including narration, banners, disabled code, and lengthy defenses of workarounds. When a comment compensates for confusing code we own, flag the exact symbol as `MUST KILL` and suggest a rename, extraction, type change, or redesign. Keep every finding within scope.

## Report

Return the files touched, deletion count, one line per `MUST KILL` with its location and reason, and any skips with supporting evidence. Leave the diff for the parent to review.
