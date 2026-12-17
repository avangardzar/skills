## What it does

Poteto mode picks a playbook for an engineering task. When you ask it to implement an existing [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket), [spec](https://www.aihero.dev/ai-coding-dictionary/spec), or agreed plan, the Implement playbook takes priority. It commits the work on your current branch and opens a pull request only on request.

## When to reach for it

Invoke `/zar-skills:imlement-poteto-mode` in Claude Code or explicitly select `$imlement-poteto-mode` in Codex when you want to use Poteto’s workflow for a task. Automatic invocation is disabled.

| What you ask for | Playbook |
| --- | --- |
| Implement ticket #42 against its parent spec, even if it fixes a bug | Implement, scoped to #42 |
| Build the supplied spec or carry out the plan agreed in this conversation | Implement |
| Investigate the cause of the bug in #42 | Investigation |
| Add a feature without an existing ticket, spec, or agreed plan | Feature |

## Prerequisites

Keep the full `skills/engineering/pstack/` directory together. The entry point reads its principles and other instructions from sibling folders. Some playbooks also use Cursor tools or `cursor-team-kit`. Publishing a pull request requires access to the remote repository.

## Common questions

**Do I need to run [implement](https://aihero.dev/skills-implement) separately?**

No. Poteto has its own Implement playbook. Give it a ticket number, URL, or path and it will confirm the title from your tracker before starting. If you also supply the parent spec, the other tickets stay out of scope.

**Why might it pause before coding?**

The playbook uses the results of your explicit [threat-modeling](https://aihero.dev/skills-threat-modeling) run. It asks for that check if the work lacks coverage. Only confirmed gaps require a decision about a fix.

**Who edits comments before review?**

The Implement playbook runs pstack's `no-comments` check on the ticket changes after the quality tools. Comment Sicko can remove comments and flag code that needs a fix. The main agent checks those edits and applies accepted fixes before the full test suite and code review.

**Which TDD instructions does Poteto use?**

The Implement playbook reads `pstack/tdd/SKILL.md` directly for both features and bug fixes. For a feature, the first test captures the behavior the ticket requires. If a failing test is impractical, the agent explains why and reports the alternative check it ran.

**Does pausing create a commit?**

No. The agent records the branch, pending changes and checks in a resume note. The working tree and index stay intact.

**Does the agent wait for CI after opening a pull request?**

No. The agent reports the result when the pull request opens.

## It's working if

- The agent states the goal and names the playbook it will use.
- For a ticket, the opening title matches your tracker and the final commit covers the requested acceptance criteria.
- The final report names the checks actually run and ties the results to the requested outcome.

## Where it fits

Poteto mode is a standalone workflow for engineering tasks. [Ask Matt](https://aihero.dev/skills-ask-matt) maps the other engineering workflows.
