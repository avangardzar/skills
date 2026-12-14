# pstack

59 skills by Lauren Tan, imported from [pstack](https://github.com/avangardzar/plugins/tree/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack) under the [MIT license](./LICENSE).
Each skill requires explicit user invocation in Claude Code and Codex.

The original instructions target Cursor. Some refer to other components of the source plugin.
For example, `poteto-help` and `no-prose` refer to [Poteto Mode](https://github.com/avangardzar/plugins/tree/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/skills/poteto-mode) in the source plugin.

- **[architect](./architect/SKILL.md)**. Sketch types and module boundaries before coding.
- **[arena](./arena/SKILL.md)**. Compare parallel implementations of the same brief.
- **[automate-me](./automate-me/SKILL.md)**. Turn recurring work habits into a personal mode.
- **[benchmark-checklist](./benchmark-checklist/SKILL.md)**. Check a benchmark before trusting its results.
- **[blast-radius](./blast-radius/SKILL.md)**. Find and verify what a change could affect.
- **[bro](./bro/SKILL.md)**. Restate the last reply in plain language.
- **[correct](./correct/SKILL.md)**. Prevent recurring agent mistakes in the repository.
- **[create-formal-verification-skill](./create-formal-verification-skill/SKILL.md)**. Build a formal verification skill for a project.
- **[create-verification-skill](./create-verification-skill/SKILL.md)**. Build a skill that verifies user-facing behavior.
- **[figure-it-out](./figure-it-out/SKILL.md)**. Write a verifiable playbook for a large task.
- **[how](./how/SKILL.md)**. Explain how code works and where changes belong.
- **[in-your-own-words](./in-your-own-words/SKILL.md)**. Restate the user's goal and the problem to solve.
- **[interrogate](./interrogate/SKILL.md)**. Challenge a change with independent reviewers.
- **[ketchup](./ketchup/SKILL.md)**. Summarize what changed and what needs a decision.
- **[ketchup-video](./ketchup-video/SKILL.md)**. Summarize progress and decisions in a short video.
- **[maintain-formal-verification-skill](./maintain-formal-verification-skill/SKILL.md)**. Update formal verification as the code changes.
- **[maintain-verification-skill](./maintain-verification-skill/SKILL.md)**. Keep a project verification skill up to date.
- **[make-bot-ui](./make-bot-ui/SKILL.md)**. Build a web interface for a Grok Bot webhook.
- **[no-comments](./no-comments/SKILL.md)**. Review code comments and enforce useful rules.
- **[no-prose](./no-prose/SKILL.md)**. Replace enforceable prose with checks and tests.
- **[poteto-help](./poteto-help/SKILL.md)**. Explain pstack setup and help choose a workflow.
- **[principle-attack-the-premise](./principle-attack-the-premise/SKILL.md)**. Test the assumption behind repeated failed fixes.
- **[principle-boundary-discipline](./principle-boundary-discipline/SKILL.md)**. Validate inputs at system boundaries.
- **[principle-build-the-lever](./principle-build-the-lever/SKILL.md)**. Build a tool to perform or verify repeated work.
- **[principle-encode-lessons-in-structure](./principle-encode-lessons-in-structure/SKILL.md)**. Enforce recurring guidance with structure and checks.
- **[principle-exhaust-the-design-space](./principle-exhaust-the-design-space/SKILL.md)**. Compare competing designs before choosing one.
- **[principle-experience-first](./principle-experience-first/SKILL.md)**. Prioritize the user experience in scope decisions.
- **[principle-explain-the-number](./principle-explain-the-number/SKILL.md)**. Explain what a measurement captures and implies.
- **[principle-fix-root-causes](./principle-fix-root-causes/SKILL.md)**. Trace symptoms to the first failing behavior.
- **[principle-foundational-thinking](./principle-foundational-thinking/SKILL.md)**. Choose core data structures before writing logic.
- **[principle-guard-the-context-window](./principle-guard-the-context-window/SKILL.md)**. Keep large reads and outputs out of the main context.
- **[principle-laziness-protocol](./principle-laziness-protocol/SKILL.md)**. Prefer deletion and the smallest sufficient change.
- **[principle-make-operations-idempotent](./principle-make-operations-idempotent/SKILL.md)**. Make operations safe to retry after interruption.
- **[principle-migrate-callers-then-delete-legacy-apis](./principle-migrate-callers-then-delete-legacy-apis/SKILL.md)**. Migrate callers and remove obsolete APIs together.
- **[principle-minimize-reader-load](./principle-minimize-reader-load/SKILL.md)**. Reduce indirection and hidden state for readers.
- **[principle-model-the-domain](./principle-model-the-domain/SKILL.md)**. Represent domain states and transitions directly.
- **[principle-never-block-on-the-human](./principle-never-block-on-the-human/SKILL.md)**. Proceed on reversible work with stated assumptions.
- **[principle-outcome-oriented-execution](./principle-outcome-oriented-execution/SKILL.md)**. Plan changes around the intended end state.
- **[principle-prove-it-works](./principle-prove-it-works/SKILL.md)**. Verify work against the actual artifact.
- **[principle-redesign-from-first-principles](./principle-redesign-from-first-principles/SKILL.md)**. Revisit the design when requirements change.
- **[principle-separate-before-serializing-shared-state](./principle-separate-before-serializing-shared-state/SKILL.md)**. Split shared state before serializing access.
- **[principle-sequence-verifiable-units](./principle-sequence-verifiable-units/SKILL.md)**. Break work into units with observable checks.
- **[principle-subtract-before-you-add](./principle-subtract-before-you-add/SKILL.md)**. Remove obsolete code before adding replacements.
- **[principle-test-behavior-not-implementation](./principle-test-behavior-not-implementation/SKILL.md)**. Test observable behavior through stable interfaces.
- **[principle-type-system-discipline](./principle-type-system-discipline/SKILL.md)**. Make invalid states unrepresentable in types.
- **[recall](./recall/SKILL.md)**. Reconstruct recent work from relevant records.
- **[reflect](./reflect/SKILL.md)**. Turn session lessons into proposed skill edits.
- **[reframe](./reframe/SKILL.md)**. Describe a problem using precise domain terminology.
- **[setup-pstack](./setup-pstack/SKILL.md)**. Configure models and reasoning budgets for pstack.
- **[sharpen](./sharpen/SKILL.md)**. Clarify a prompt with constraints and evidence.
- **[show-me-your-work](./show-me-your-work/SKILL.md)**. Keep a reviewable log of decisions and evidence.
- **[statechart](./statechart/SKILL.md)**. Check TLA+ or Lean models and visualize the results.
- **[swarm](./swarm/SKILL.md)**. Coordinate parallel workers and combine findings.
- **[tdd](./tdd/SKILL.md)**. Use a failing test to drive a focused change.
- **[teach](./teach/SKILL.md)**. Explain a change or subsystem in plain language.
- **[technical-writing](./technical-writing/SKILL.md)**. Apply technical writing standards to documentation.
- **[typescript-best-practices](./typescript-best-practices/SKILL.md)**. Apply TypeScript conventions to TS and TSX files.
- **[unslop](./unslop/SKILL.md)**. Remove formulaic AI phrasing from prose.
- **[why](./why/SKILL.md)**. Explain the evidence behind a decision or number.
