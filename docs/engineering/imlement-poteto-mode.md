## What it does

Poteto mode picks a playbook for an engineering task. Implementation ends with a pull request. An investigation or prototype can feed its findings back into the task or stand alone.

## When to reach for it

Invoke `/zar-skills:imlement-poteto-mode` in Claude Code or explicitly select `$imlement-poteto-mode` in Codex when you want to use Poteto’s workflow for a task. Automatic invocation is disabled.

## Prerequisites

Keep the full `skills/engineering/pstack/` directory together. The entry point reads its principles and other instructions from sibling folders. Some playbooks also use Cursor tools or `cursor-team-kit`. Publishing a pull request requires access to the remote repository.

## Common questions

**Who edits comments before review?**

Comment Sicko reviews the files or diff you selected. It can remove comments and flag code that needs a fix. The main agent checks those edits and makes any changes to application code.

**Which TDD instructions does Poteto use?**

Poteto reads its own regression test instructions from `pstack/tdd/`. The standalone [TDD skill](https://aihero.dev/skills-tdd) remains available for the main engineering workflow.

**Does pausing create a commit?**

No. The agent records the branch, pending changes and checks in a resume note. The working tree and index stay intact.

**Does the agent wait for CI after opening a pull request?**

No. The agent reports the result when the pull request opens.

## It's working if

- The agent states the goal and names the playbook it will use.
- The final report names the checks actually run and ties the results to the requested outcome.

## Where it fits

Poteto mode is a standalone workflow for engineering tasks. [Ask Matt](https://aihero.dev/skills-ask-matt) maps the other engineering workflows.
