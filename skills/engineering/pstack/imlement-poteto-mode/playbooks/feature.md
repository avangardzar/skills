### Feature

**You are the project author. Plan, verify, and validate.**

1. Identify the affected subsystem.
2. Design the structure ("architecture").
3. Define checkpoints in the form of three specific tasks. If a particular aspect is clearly inapplicable (e.g., working with a single file, or an absence of branching/parallelism), keep the item but state the reason: `n/a: <reason>` (do not delete it):
- **Initial blocking steps.** Perform checks (gates) before any process branching occurs.
- **Independent workflows.** Process files, services, or layers that are independent of one another in parallel. Operations that write to shared resources must be handled sequentially.
- **Shared mutable state.** By default, aim to decouple the target components (following the principle: "decouple before serializing access to shared state"). Use serialization (synchronization) only to enforce critical invariants.

4. Verify the result in the appropriate environment (on the target platform). An "inconclusive" or incorrect result is a failure; note this accordingly.

5. Rebase into small, ordered commits. Layer subsequent actions on top.
Follow the principle of **verifiable sequences**: create, verify, and commit each small unit before moving on to the next.

6. If the design is contested, conduct a "rigorous review" before release.

7. Open a **Merge Request**. Work involving code (a single function, a single migration) is assigned to a single owner, with an integrated checkpoint. Redefine the checkpoint at phase boundaries.

**Response:** What you have created, what you have chosen and why, throughput checkpoints, and open solutions. Include tables for alternative design options.
