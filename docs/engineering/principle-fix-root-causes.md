## What it does

`principle-fix-root-causes` traces a failure back to the first faulty decision. The key question is whether the state that exposed the bug can legitimately occur.

## When to reach for it

Type `/principle-fix-root-causes` or run a skill that explicitly reads it. Use it when a proposed guard, retry or fallback would make an error disappear and you still need to explain how it happened.

## Common questions

**When is a guard a real fix?**

If an empty result is valid, the caller may need to handle it. If an earlier step silently discarded required data, fix that step.

**What if the same bug appears outside the requested change?**

During [no-comments](https://aihero.dev/skills-no-comments), report those instances and keep edits inside the supplied scope.

## It's working if

- You can reproduce the symptom and identify the first incorrect decision.
- The fix handles valid states and prevents invalid ones at their source.

## Where it fits

Use this principle during [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) or on its own when evaluating a fix. [Ask-matt](https://aihero.dev/skills-ask-matt) maps the other workflows.
