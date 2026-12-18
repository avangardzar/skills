# Skill mechanics

The skill-specific branch of [`writing-for-agents`](SKILL.md): what changes when the document is a skill (frontmatter, the invocation choice, and router skills). Everything else about writing it is the universal reference in `SKILL.md`.

## Invocation

Three choices, trading the two loads:

- A **model-invoked** skill keeps a `description`, so the agent can fire it autonomously, and other skills can reach it. You can still type its name: model-invocation always _includes_ user reach; a description only ever adds agent discovery, never removes the human's. The description is the skill's top-level context pointer, forced to stay loaded at all times: permanent context load in exchange for discoverability. A model-invoked skill whose content is all reference is also one home for shared reference: another skill can invoke it, so reference needed by several skills lives in one place. Mechanics: omit `disable-model-invocation` in the frontmatter and the `policy` block in `agents/openai.yaml`, and write a model-facing description carrying the trigger branches (the pointer-writing rules in `SKILL.md` apply in full).
- A **user-invoked** skill strips the description from the agent's reach: only the human typing its name can invoke it, and no other skill can. Zero context load, but it spends cognitive load: you are the index that must remember it exists. Mechanics: set `disable-model-invocation: true` and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`. The `description` becomes human-facing: a one-line summary, trigger lists stripped.
- A **dependency-invoked** skill uses the user-invoked metadata. It adds a shared `PROCEDURE.md` alongside `SKILL.md`, whose entire body is `Read and follow [PROCEDURE.md](PROCEDURE.md).` An active skill explicitly says `Read and follow [<skill-name> procedure](../<skill-name>/PROCEDURE.md)` using the path relative to the caller and supplies its inputs. The agent follows that file in the caller's context. This spends context only when the human or the caller needs it. Keep the procedure independent of frontmatter-specific behaviour.

Pick model-invocation for autonomous discovery, dependency-invocation for explicit reuse by other skills, and user-invocation for human-only work. Shared reference without a manual entry point can live in a plain file reached through pointers.

## Splitting by invocation

The invocation cut of splitting (the sequence cut lives in `SKILL.md`): split off a model-invoked skill when you have a distinct leading word that should trigger it on its own (a trigger word you actually use in your prompts). You pay context load for the new always-loaded description, so that independent reach has to be worth it. Use a dependency-invoked skill when reuse is limited to explicit callers.

## Router skills

When manually invoked skills multiply past what you can remember, that piled-up cognitive load is cured by a **router skill**: one user-invoked skill that names the others and when to reach for each, so the human has one skill to remember instead of many. A routing suggestion names the skill for the human to invoke. An operative dependency is an explicit step that calls a model-invoked skill or reads a dependency-invoked procedure.
