# Invocation modes

Every `SKILL.md` in this repo is a skill. The one axis that splits them is **invocation**, who can reach it:

- **User-invoked**: reachable **only by the human typing its name**. Set `disable-model-invocation: true` in the frontmatter (Claude Code) and `policy.allow_implicit_invocation: false` in `agents/openai.yaml` (Codex). The `description` is **human-facing**: a one-line summary read by a person browsing slash-commands. Strip trigger lists ("Use when the user says…").
- **Dependency-invoked**: reachable only by the human typing its name or an explicit dependency of an active skill. Use the same frontmatter, Codex policy and human-facing description as user-invoked. Keep the shared instructions in `PROCEDURE.md` beside `SKILL.md`; the entire skill body is `Read and follow [PROCEDURE.md](PROCEDURE.md).`
- **Model-invoked**: reachable by **the human, the model autonomously, or another skill**. The default: omit `disable-model-invocation` and the `policy` block from `agents/openai.yaml`. The `description` is **model-facing** and keeps rich trigger phrasing ("Use when the user wants…, mentions…, asks for…") so auto-invocation fires. The test is whether the model could usefully reach for this skill autonomously.

Choose model-invoked when the agent should discover the skill autonomously, dependency-invoked when an active skill must explicitly reuse it, and user-invoked when only the human should start it.

Every skill also carries an `agents/openai.yaml` beside its `SKILL.md`. It holds Codex UI metadata: `interface.display_name` and `interface.short_description` for the skill picker, and, for user-invoked and dependency-invoked skills, `policy.allow_implicit_invocation: false` paired with `disable-model-invocation: true`. Keep the two flags in sync.

Promoted bucket `README.md`s and the top-level `README.md` group entries by invocation mode (**User-invoked**, **Dependency-invoked**, **Model-invoked**). Omit empty groups.

## Dependencies between them

For a model-invoked dependency, use an explicit instruction to **call the Skill tool** with the named skill (`Call the Skill tool with "grilling"`), not deep `../other-skill/FILE.md` cross-references, and not a bare `/skill`-style mention left for the model to interpret. Naming the tool is what gets it fired: most harnesses expose skill invocation as a tool the model calls, and spelling that out gets a higher hit rate than dropping a `/name` into prose and hoping it's read as a command. Dropping the leading `/` also keeps this harness-neutral rather than less: a skill name on its own carries no assumption about which harness's trigger syntax it belongs to. Shared references live inside their owning skill.

This is about **operative** instructions: a skill's own steps telling the agent to go run another skill right now. Router prose that just names skills for a human to pick from (`ask-matt`, bucket `README.md`s) isn't invoking anything, so it keeps `/skill`-style names as plain labels.

The Skill tool takes one skill per call. A step that needs two skills is two calls, not one call with two names: say so (`Call the Skill tool twice, for "grilling" and "domain-modeling"`), not "call it with X and Y," which reads as a single call taking both.

To call a **dependency-invoked** skill, write an operative step `Read and follow [<skill-name> procedure](../<skill-name>/PROCEDURE.md).` Supply the required inputs in that step. The path is relative to the calling `SKILL.md`; use the actual path between buckets if needed (e.g. `../../productivity/<skill-name>/PROCEDURE.md`). For flat installations, resolve the same named skill in the adjacent skill directory. Read and execute the procedure in the caller's context. Follow this pointer only when the active caller explicitly requires it.

Dependency-invoked is a repository convention. Both harnesses disable autonomous skill invocation through their existing flags; the explicit dependency path uses a file read. Design `PROCEDURE.md` to work in the caller's context with the inputs provided by the caller or human, independent of frontmatter-specific arguments, hooks, tool grants or context settings. The Skill tool is reserved for model-invoked dependencies.

When a step's precondition is a **user-invoked** skill (e.g. `setup-matt-pocock-skills`), tell the human to run it: `Tell the user to run /setup-matt-pocock-skills.`

## Passive vs active domain work

Merely _reading_ `GLOSSARY.md` for vocabulary is a one-line prose pointer, not the `domain-modeling` skill. Only the active build/sharpen discipline (challenge terms, edge-case scenarios, write ADRs, update `GLOSSARY.md` inline) is `domain-modeling`.
