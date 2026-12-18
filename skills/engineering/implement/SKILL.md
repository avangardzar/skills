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

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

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

Run typechecking regularly and single test files regularly.

## no-comments

Read and follow [no-comments procedure](../no-comments/PROCEDURE.md) on the code changes made for this work, including uncommitted changes.

Run the full test suite once on the resulting code.

## code-review

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review all commits made in this session. Commit any fixes on top.
