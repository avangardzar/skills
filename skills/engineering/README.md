# Engineering

Skills I use daily for code work.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[ask-matt](./ask-matt/SKILL.md)**: Ask which skill or flow fits your situation. A router over the user-reachable skills in this repo.
- **[grill-with-docs](./grill-with-docs/SKILL.md)**: Grilling session that also builds your project's domain model, sharpening terminology and updating `GLOSSARY.md` and ADRs inline.
- **[grill-one-by-one](./grill-one-by-one/SKILL.md)**: The same docs-writing grilling session as `grill-with-docs`, except it asks one question at a time and records each answer before the next one.
- **[triage](./triage/SKILL.md)**: Move issues through a state machine of triage roles.
- **[improve-codebase-architecture](./improve-codebase-architecture/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[setup-matt-pocock-skills](./setup-matt-pocock-skills/SKILL.md)**: Configure this repo for the engineering skills (issue tracker, triage labels, domain doc layout). Run once per repo.
- **[to-spec](./to-spec/SKILL.md)**: Turn the current conversation into a spec and publish it to the issue tracker.
- **[to-tickets](./to-tickets/SKILL.md)**: Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges, whether as text in a local file or as native blocking links on a real tracker.
- **[implement](./implement/SKILL.md)**: Build the work described by a spec or set of tickets, using `tdd` for new behaviour and `tdd-bug-fix` for bug fixes, running `no-comments` before commit, and reviewing the committed work with `/code-review`.
- **[implement-spec](./implement-spec/SKILL.md)**: Implement a whole spec on one integration branch. Works the tickets as a task graph, running implementer subagents across the ready frontier for maximum concurrency, then closes out with `/code-review`.
- **[wayfinder](./wayfinder/SKILL.md)**: Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on the issue tracker, resolved one at a time until the way to the destination is clear.
- **[principle-prove-it-works](./principle-prove-it-works/SKILL.md)** verifies the result directly before the agent reports a task complete.
- **[retro](./retro/SKILL.md)**: Suggest improvements to the coding agent's environment (navigation, automated checks, coding standards, steering files, tooling) after a session, most severe first.

## Dependency-invoked

Reachable by the human or an active skill that explicitly reads and follows its `SKILL.md`.

- **[tdd](./tdd/SKILL.md)** builds features or fixes bugs test-first, one behaviour at a time. Both `implement` and `implement-spec` use it.
- **[tdd-bug-fix](./tdd-bug-fix/SKILL.md)** reproduces a bug with a focused regression test or the closest practical check, then verifies the fix.
- **[no-comments](./no-comments/SKILL.md)**: Run a fresh comment reviewer, fix the root causes of accepted findings, and offer encodings for constraints. `implement` runs it before commit and review.
- **[why](./why/SKILL.md)** traces a decision through commits and pull requests, separating evidence from inference.
- **[architect](./architect/SKILL.md)** compares two designs for a change and recommends one before coding starts.
- **[principle-fix-root-causes](./principle-fix-root-causes/SKILL.md)** traces a symptom to the first faulty decision and checks for the same fault elsewhere.
- **[principle-redesign-from-first-principles](./principle-redesign-from-first-principles/SKILL.md)** rethinks a design as if a new requirement had been there from the start.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[prototype](./prototype/SKILL.md)**: Build a throwaway prototype to answer a design question: a single shareable HTML file for state/logic, or several toggleable UI variations.

- **[diagnosing-bugs](./diagnosing-bugs/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: build a feedback loop that goes red on this bug → minimise → hypothesise → instrument → fix → regression-test.
- **[research](./research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the repo, run as a background agent.
- **[domain-modeling](./domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model by challenging terms, stress-testing with scenarios, and updating `GLOSSARY.md` and ADRs inline.
- **[codebase-design](./codebase-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: small interfaces, clean seams, testable through the interface.
- **[threat-modeling](./threat-modeling/SKILL.md)**: The attacker's question list for any change: attack surface, ten questions per entry point, a failure test per defense.
- **[code-review](./code-review/SKILL.md)**: Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the originating issue/spec?), run as parallel sub-agents.
- **[pr](./pr/SKILL.md)**: The shape a pull request body should take: a summary as the smallest visual that makes the change clear, before/after evidence that it works, and a merge-danger call (one-way or two-way door, plus blast radius).
- **[wizard](./wizard/SKILL.md)**: Generate an interactive bash wizard that walks a human through steps only they can perform: provisioning infrastructure, setting up credentials or CI secrets, walking an unfamiliar third-party dashboard, or running a one-off migration or cutover.
