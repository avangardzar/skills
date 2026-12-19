## What it does

`architect` compares two designs before you write code. It sketches types, signatures and module boundaries, then recommends a design based on who owns each piece of state and how much callers need to know.

## When to reach for it

Type `/architect` or run a skill that explicitly reads its instructions. Use it when a specific change crosses several systems or the same workaround keeps coming back.

## Prerequisites

For a large or contested design, the skill calls for pstack's `arena` skill. This plugin does not include `arena`.

## Common questions

**How much detail should I expect?**

The sketch should show where state lives, which operations each module exposes and how a caller uses them. You can compare the two options before committing to an implementation.

**What if I haven't picked a change yet?**

Use [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) to find candidates. Bring a specific change to `architect` once you choose one.

## It's working if

- You can point to the owner of each piece of state in the proposed design.
- The recommendation explains what callers would need to know under each option.

## Where it fits

Use `architect` on its own or to sketch a fix during a [no-comments](https://aihero.dev/skills-no-comments) review. [Ask-matt](https://aihero.dev/skills-ask-matt) maps the other workflows.
