### Feature

**You are the project author. Plan, verify, and validate.**

1. Identify the affected subsystem.
2. Design the structure ("architecture").
3. Define checkpoints in the form of four specific tasks. If a particular aspect is clearly inapplicable (e.g., working with a single file, or an absence of branching/parallelism), keep the item but state the reason: `n/a: <reason>` (do not delete it):
- **Initial blocking steps.** Perform checks (gates) before any process branching occurs.
- **Independent workflows.** Process files, services, or layers that are independent of one another in parallel. Operations that write to shared resources must be handled sequentially.
- **Shared mutable state.** By default, aim to decouple the target components (following the principle: "decouple before serializing access to shared state"). Use serialization (synchronization) only to enforce critical invariants.

4. Verify the result in the appropriate environment (on the target platform). An "inconclusive" or incorrect result is a failure; note this accordingly.

5. Rebase into small, ordered commits. Layer subsequent actions on top.
Follow the principle of **verifiable sequences**: create, verify, and commit each small unit before moving on to the next.

6. If the design is contested, conduct a "rigorous review" (interrogation) before release.

7. Open a **Merge Request**. Work involving code (a single function, a single migration) is assigned to a single owner, with an integrated checkpoint. This ownership is distributed within the system following the blocking phase. Assignment at the parent-element level is intended for components that generate independent artifacts (such as audits, cross-subsystem investigations, or competing experiments). Redefine the checkpoint at phase boundaries; designate a new owner rather than creating a chain of handoffs.

**Response:** What you have created, what you have chosen and why, throughput checkpoints, and open solutions. Include tables for alternative design options.
