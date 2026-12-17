### Implement a ticket, spec, or agreed plan

Build the agreed scope on the current branch. Keep implementation with the main agent.

1. **Resolve the work.** Fetch each requested ticket from the project's configured tracker by ID, URL, or path. State its ID and title before starting. If the reference is ambiguous, ask which ticket the user means. Read the parent spec for constraints. For a directly supplied spec or an agreed conversation plan, use that source without requiring a ticket.
2. **Set the scope.** Identify acceptance criteria, dependencies, and the agreed public interfaces where tests observe behavior. Implement only the requested tickets, in dependency order. Keep the rest of the spec out of scope. Record the current branch, starting commit, and unrelated working changes.
3. **Check threats before coding.** Use the user's `threat-modeling` results for this scope and the code it touches. If coverage is missing, ask the user to run `threat-modeling` explicitly for the uncovered work. The skill is user-invoked only. Resolve confirmed gaps with the user and record agreed fixes in the applicable ticket and spec before coding. Unverified hypotheses alone never block work or justify extra code.
4. **Use pstack's local TDD instructions.** Read [pstack/tdd/SKILL.md](../../tdd/SKILL.md) directly before implementation. Do not invoke the standalone `tdd` skill. Follow the local workflow for each acceptance criterion at the agreed interface. For a new feature, use the missing behavior as the failing case. If a failing test is impractical, follow the guide's fallback and report the evidence. Run typechecks and individual test files frequently throughout the work.
5. **Run the quality tools on the affected code.** Use the project's configured commands. Report unavailable tools and any unverified targets.
   - `crapper` checks complexity and coverage. Bring each function's CRAP score below 10 by splitting it, testing it, or both. Consider whether simplifying case statements helps.
   - `dryer` identifies duplication. Eliminate duplicates ranked 0.8 or higher.
   - `mutator` checks test effectiveness. Cover untested paths, strengthen tests to kill surviving mutants, and remove dead code.
6. **Verify the result.** Run the full test suite once at the end. Match each acceptance criterion to observed behavior and report failures or missing evidence.
7. **Review and commit.** Review the complete ticket diff against the project's standards and the agreed scope. Include new files and uncommitted changes. Call the Skill tool with "code-review" against the starting commit when the changes are visible in its `HEAD` comparison. If the changes are still pending, review them directly before committing and run the skill on the resulting commit. Start every review subagent with a fresh context window. Commit only this work to the current branch. Open a PR only if the user requests one, following [Opening a PR](./opening-a-pr.md).

**Reply:** Identify the work delivered, evidence for each criterion, checks run or skipped, review findings, and the branch and commit.
