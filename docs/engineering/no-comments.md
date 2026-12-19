## What it does

`no-comments` cleans up code comments in a scoped change before review. It starts Comment Sicko in a fresh [context window](https://www.aihero.dev/ai-coding-dictionary/context-window), asks the [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) to edit comments and report code that needs a fix, then has the parent agent inspect the findings and fix their root causes.

A comment survives only when there is evidence that it meets a keep-list exception. When code the project owns needs a comment to explain a workaround, the reviewer removes the comment and flags the code for the parent to reshape.

## When to reach for it

Type `/no-comments` to clean an existing change, or run [implement](https://aihero.dev/skills-implement), which explicitly reads and follows the no-comments `SKILL.md` before commit and review. The dependency-invoked mode leaves the timing in your hands or in the calling skill's workflow.

You can give it a set of files or a diff. The default scope is the current diff against the base branch, including the working tree.

In Codex, a worker reads the bundled Comment Sicko instructions and reviews the change using `gpt-6.2-sol` with medium reasoning. The plugin includes [why](https://aihero.dev/skills-why) for tracing decisions and [architect](https://aihero.dev/skills-architect) for sketching fixes. The repair step uses the bundled [root cause](https://aihero.dev/skills-principle-fix-root-causes) and [redesign](https://aihero.dev/skills-principle-redesign-from-first-principles) principles only within the supplied scope.

## Common questions

**Which comments survive?**

License and copyright headers, public API contracts, links to issues or RFCs that explain constraints code cannot express, proven surprises imposed by external systems, `prettier-ignore`, and suppressions of faulty or purely stylistic lint rules. The reviewer checks the actual rule and code before preserving a suppression.

**What happens to comments that say "do not remove"?**

The reviewer traces the relevant code and history. For a constraint the project owns, the parent offers a type, runtime check, test or lint that could enforce it. The parent asks for approval before adding that enforcement, and reports any constraint left open.

**Who makes the code changes?**

Comment Sicko edits comments in the supplied scope and identifies the exact symbols that need a fix. The parent reviews those edits and implements the accepted code changes, keeping work outside the scope open for later.

## It's working if

- A fresh reviewer inspects the supplied change and reports the touched files, deletions and findings.
- Every retained comment has evidence for a keep-list exception.
- The parent fixes accepted root causes in scope and reports unresolved work, including any unenforced constraints.
- The comment pass finishes before the commit and code review stages of `implement`.

## Where it fits

[Implement](https://aihero.dev/skills-implement) uses this skill to clean the change before commit and [code-review](https://aihero.dev/skills-code-review). You can also run it independently on a scoped change. [Ask-matt](https://aihero.dev/skills-ask-matt) routes between these workflows.
