### Execution of a Task, Specification, or Agreed-Upon Plan

Carry out the work described by the user in a specification or in tickets.

If the user provides a link to a ticket, retrieve it from the issue-tracking system and state its title before beginning the work. If the link is ambiguous, ask for clarification.

**During implementation, use:**
The relevant `./playbooks/<name>.md` files and the specified *skill principles*.

**Mandatory Procedures:**

1. **Threat Modeling**
Apply the `threat-modeling` skill to the task and the associated code. Do not proceed with the code until all identified gaps have been addressed.

2. **TDD**
Apply the `pstack/tdd/SKILL.md` skill in the pre-agreed-upon areas.

3. **Crapper**
Use the Crapper tool.
Reduce every function to a CRAP score of 10 or lower by breaking it down, adding tests, or both.
Evaluate whether `case` statements should also be refactored.

4. **Dryer**
Use the "Dryer" tool to eliminate duplication with a similarity rating of 0.8 or higher.

5. **Mutator**
Use the "Mutator" tool.
Close any open issues.
Eliminate "survivors" (mutants that survived the test suite).
Remove dead code.

6. **no-comments**
Apply the skill found in `pstack/no-comments/SKILL.md` and follow its guidelines.
