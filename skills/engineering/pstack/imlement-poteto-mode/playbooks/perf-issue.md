### Performance Issues

**You are responsible for the measurement process.** Plan, analyze, and verify your metrics. Every fix must be backed by measurement data; do not attempt to draw conclusions simply by examining the source code—take measurements.

1. Obtain a baseline measurement (trace) using an appropriate monitoring tool. Validate this baseline—as well as all subsequent measurements—against the benchmarking checklist (`benchmark-checklist`).
2. Analyze the code to confirm or refute your hypotheses. Do not make claims about performance limits without verifying them in practice.
Apply optimization principles in the following order (from simplest to most complex):
1. Don’t do it at all. If the output is not needed by anyone, simply stop the work rather than trying to make it "cheaper."
2. Do it, but do not repeat the action.
3. Do it less frequently.
4. Defer execution until later.
5. Perform it when the system is not under load (i.e., in the background).
6. Execute it in parallel with other tasks.
7. Make the execution itself less resource-intensive.

Once one of these approaches achieves the target metric, stop.
3. Plan the fix based on the measurement data. If the changes affect function boundaries, address the architecture first (`architect`). Implement the changes. Review the proposed modifications (diff) and perform a follow-up measurement after applying the fixes.
Follow the principle of "verifiable units" (`sequence-verifiable-units`): confirm the correctness of each step before proceeding to the next. 4. Process and compare the resulting artifacts (e.g., by converting JSON to SQLite or using diff files). Results that cannot be interpreted unambiguously, or that point to an incorrect section of the code, are not considered successful—please mark them accordingly.
5. Include the measurement results in the pull request (PR) description.
6. Follow the procedure for opening a pull request (`Opening a PR`).

For long-term improvement of a specific metric (rather than a one-off fix), please refer to the iterative improvement guide—`hillclimb` (`playbooks/hillclimb.md`).

**Your response must include:** the baseline metric, the metric after the fix, the difference (delta), and the path to the file containing the results (the artifact).
