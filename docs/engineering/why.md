## What it does

`why` traces a decision through the commits and pull request discussions that introduced it and changed it later. The answer cites the evidence and labels any inference.

## When to reach for it

Type `/why` or run a skill that explicitly reads its instructions. Use it when you need to know why a threshold, exception or workaround exists before changing it.

## Prerequisites

Give the agent access to the relevant history and, where available, pull request discussions. Point it at a symbol, a file or a specific decision.

## Common questions

**What if the original change has no explanation?**

The agent checks later changes and other records. If the evidence runs out, the answer should say which part of the decision remains unexplained.

**Can I use it to find a regression?**

Use [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) to reproduce the failure. Once you know which change introduced it, use `why` to investigate the reasoning behind that change.

## It's working if

- You can follow each citation to the record behind a claim.
- You can tell which reasons the team documented and which the agent inferred.

## Where it fits

Use `why` on its own or during a [no-comments](https://aihero.dev/skills-no-comments) review to check whether a warning still applies. [Ask-matt](https://aihero.dev/skills-ask-matt) maps the other workflows.
