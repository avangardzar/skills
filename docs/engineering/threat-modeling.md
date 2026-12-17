## What it does

`threat-modeling` identifies what a change puts at risk and how to prove each defense works. It assumes an attacker knows the code, automates attempts at scale, and can combine weaknesses. It also examines what happens if one component is already compromised.

The agent proposes a fix only when it can show how a reachable action violates a specific rule despite existing controls. Evidence can come from code and configuration, an isolated test, or explicit design decisions in a [spec](https://www.aihero.dev/ai-coding-dictionary/spec) or [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket). You decide how to close a confirmed **gap** before the affected change proceeds.

## When to reach for it

Run `/threat-modeling` explicitly during planning, implementation, or review. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) cannot start it on its own. Use it when a change affects any of the following.

- Requests, stored data, or calls to other systems
- Permissions, secrets, or business rules that protect money or data
- Dependencies, security settings, or build and deployment pipelines

## How the principles and questions work together

The agent selects the relevant principles from a set of 12 and explains the design decisions they affect. It checks all 17 questions at every affected entry point, including existing routes that rely on a changed rule. Each skipped case needs a reason.

For example, two refund requests can each be valid while their combined value exceeds the original payment. The failure test submits both requests at once and checks the total refunded. If the refund service itself is compromised, the next questions are what independently limits the loss, who gets an alert, and how to suspend access and reconcile payments.

## Common questions

**Will a hypothetical risk delay the work?**

No. For example, a handler may lack a local permission check because middleware already enforces it. The agent checks that route first. If it cannot establish whether the middleware runs, it records the missing evidence separately and continues without adding a duplicate check or opening a ticket.

**Does this cover the whole application?**

The scope follows the change across trust boundaries. A change to a shared permission check can affect many routes. Unrelated parts of the application remain outside the assessment.

**Why repeat the check during implementation?**

A plan can promise that only the owner may read a record. The implementation check looks for the actual enforcement point and a test showing that another user gets no data.

## It's working if

- You can trace each unacceptable outcome to a defense and a test in the Threats and Defenses table.
- You can tell which tests passed, which remain unrun, and what evidence is missing.
- The report explains what a compromised component could still affect and how operators could detect, contain, and recover from the incident.
- Each confirmed gap comes with evidence, the smallest sufficient fix, its cost, and the decision you need to make.

## Where it fits

Run this standalone check before [to-spec](https://aihero.dev/skills-to-spec) to include the defenses in your plan. Run it again after implementation to verify them against the code. See [ask-matt](https://aihero.dev/skills-ask-matt) for the full map.
