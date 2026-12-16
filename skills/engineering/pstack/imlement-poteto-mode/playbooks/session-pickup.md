### Resuming a Session

**You are taking responsibility for continuing the work. Review the history of previous actions—do not repeat them.**

1. Locate the history of previous actions. This could be a note regarding the resumption of work or a ticket.
Start by examining the metadata and the most recent messages, then reconstruct the sequence of events, identifying key decision points. If necessary, filter through extensive logs to establish a clear chronology.
2. Restore the current working state. Assess the status of the branch and the working tree, verify what has already been implemented (using `git log` and `git diff` relative to the base branch), and clarify the list of pending tasks and previously made decisions. The existing history is your primary source of reliable information; do not attempt to re-derive what has already been established.
3. Compare the work completed against the original plan. Evaluate the implemented results against the initial objectives, identify the point at which to resume, and re-run only those checks for which current data is unavailable.
4. Direct the remaining work into an appropriate workflow (playbook) and decide on the next step: continue execution, deliver the final result, confirm or revise previous conclusions, or conduct a post-mortem analysis. This concludes the resumption phase; all subsequent work should follow the chosen workflow.
5. Verify that the inherited results align with the original goal by examining actual artifacts (adhering to the "prove it works" principle). An agent’s claim that a task is complete does not, in itself, constitute proof.

**Response:** Specify the stage at which the previous agent left off; detail what you have taken over and what—if anything—had to be redone (ideally, nothing). a resumption point; as well as the current result.
