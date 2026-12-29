---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

## threat-modeling

Before writing any code, call the Skill tool with "threat-modeling" on the work and the code it touches. The first line of code waits until every gap it finds is closed.

## TDD

- When implementing new behavior, read and follow [tdd](../tdd/SKILL.md).
- When fixing a bug, read and follow [tdd-bug-fix](../tdd-bug-fix/SKILL.md).

## Rerunning checks

After each fix, rerun only the affected checks at the smallest possible scope (test, file, or suite). Never restart the entire verification cycle unless the fix affects it all.

For reruns, this rule takes precedence over the checklists in this skill and any skills it calls. Keep unaffected results and continue with any remaining checks.

## Crapper

* Use the crapper tool
* Reduce each function under  CRAP 10 by splitting it, by testing it, or both.
* Consider whether case statements are worth reducing.

## Dryer

* Use the dryer tool to eliminate duplication that rank 0.8 or above.

## Mutator

* Use the mutator tool
* Cover the uncovered.
* Kill the survivors.
* Delete dead code.

Run the mutator sequentially, one modified source file at a time, specifying only the relevant tests for each file using the `--test-file` flag: `./avangard test mutator --suite <suite> --since <SHA> --test-file <test1> --test-file <test2> <source>`. Use the standard operating mode with automatic worker selection.

"Don't run ./avangard test mutator --suite admin-browser (native_mutator_browser.py)

Run typechecking regularly and single test files regularly.

## no-comments

Run this stage exactly once per invocation of `implement`. Never revisit it after successful completion.

Read and follow the body of [no-comments](../no-comments/SKILL.md) on the code changes made for this work, including uncommitted changes.

## code-review

Once done, commit your work to the current branch.

Call the Skill tool with "code-review" exactly once for all commits made in this session. Fix confirmed findings, verify the fixes yourself, and commit them on top. Do not rerun the review or its sub-agents.
