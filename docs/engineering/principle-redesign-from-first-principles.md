## What it does

`principle-redesign-from-first-principles` asks what you would have built if a new requirement had been part of the original design. The answer guides a sequence of small changes.

## When to reach for it

Type `/principle-redesign-from-first-principles` or run a skill that explicitly reads it. Reach for it when a new requirement forces the same special case into several callers.

## Common questions

**Does this require a rewrite?**

You can sketch the full design and deliver it incrementally. Check which types, examples and documentation depend on the old assumption.

**How far can a comment cleanup go?**

[No-comments](https://aihero.dev/skills-no-comments) uses the design to guide the smallest fix in scope. Work beyond that scope stays open.

## It's working if

- You can name the assumption that changed and identify affected callers.
- The first change fits the intended design and stays within the agreed scope.

## Where it fits

Use this principle on its own to revisit an assumption. Use [architect](https://aihero.dev/skills-architect) to compare two concrete designs. [Ask-matt](https://aihero.dev/skills-ask-matt) maps the other workflows.
