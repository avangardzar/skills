## What it does

`tdd-bug-fix` reproduces a bug before changing production code. It runs the smallest practical regression test, checks that it fails for the expected reason, then runs it again after the fix.

If a reliable test would require extensive setup, the skill uses the closest practical check and explains what it could verify.

## When to reach for it

Type `/tdd-bug-fix` directly or run [implement](https://aihero.dev/skills-implement) on a bug fix. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) cannot start it on its own.

| Your situation | Skill |
| --- | --- |
| You know what went wrong and want a test that catches it | `tdd-bug-fix` |
| You need to trace an intermittent failure | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |
| You want to build a new feature test-first | [tdd](https://aihero.dev/skills-tdd) |

## Common questions

**Can I use it for a ticket?**

Yes, when the ticket describes a bug. Give it the steps to reproduce the failure and the behaviour you expected. For a whole implementation ticket, [implement](https://aihero.dev/skills-implement) also handles quality checks, commit and review.

**What if the test passes before the fix?**

The agent checks the reproduction and the test before editing production code. For example, a test for a duplicate charge should reproduce the retry that triggered it. A single successful payment tells you nothing about retries.

## It's working if

- You can see which check reproduced the bug and why it failed.
- The same check passes after the fix without weaker assertions.
- If the agent could not reproduce the failure, it explains why and reports the alternative check it ran.

## Where it fits

Use this skill for a focused fix once you understand the failure. [Ask-matt](https://aihero.dev/skills-ask-matt) can help you choose between diagnosis, a regression test and a full implementation.
