---
name: threat-modeling
description: Identify threats to a change, verify assumptions, and test the defenses.
disable-model-invocation: true
---

# Threat Modeling

Assume the attacker knows the source code and architecture, automates attempts at scale with tools including AI, and combines small weaknesses. Then assume one component has already been compromised. Determine what prevents harm, what limits it, how operators would notice, and how they could recover.

## Verify assumptions before acting

Use the attacker model to ask questions. Treat claims about both a weakness and an existing defense as hypotheses until supported by evidence. Start with the smallest check that can settle the question.

- **Confirmed gap.** Identify the actor, reachable entry point, required conditions, and violated rule. Show why existing controls allow the outcome. Cite a complete path through the relevant code and configuration or a reproducible test in isolation. During planning, cite explicit design decisions that together violate the rule. A silent spec alone proves nothing.
- **Ruled out.** Cite the blocking control or impossible condition and stop investigating that path. Avoid redundant fixes.
- **Unverified.** If a necessary fact remains unknown, state what is missing and the smallest check that would resolve it. Keep it separate from confirmed gaps. Continue the task without adding code, filing a ticket, or blocking work on that hypothesis.

Only a confirmed gap justifies proposing a new fix. A checklist item, scanner warning, or assumed compromise alone is insufficient. Apply the same standard to combined threats.

## Process

1. **Name the assets and unacceptable outcomes.** Identify whose data, authority, money, or service availability the change affects. State a rule you can test, such as "a refund can never exceed the amount paid."
2. **Map the attack surface.** List each entry point the change adds or touches where data or authority crosses a trust boundary. Trace the path to the asset, including indirect uses.
   - Incoming requests, webhooks, platform events, admin actions, and queued jobs
   - Stored data later rendered, executed, or used in a query
   - Roles, permissions, secrets, and personal data
   - Calls to external systems and their responses
   - Dependencies, images, build jobs, deployment credentials, and configuration

   Include existing entry points that depend on changed internal rules. If none are affected, explain why the assets and trust boundaries remain unchanged and stop.
3. **Choose the applicable security principles** below. State which design decisions they affect and where the system enforces them.
4. **Answer all 17 questions for every entry point.** Cite code or configuration at `file:line`, a test result, or the specific spec or ticket item for a planned control. Explain each "not applicable". Group identical answers only when they share evidence and name all covered entry points. Flag missing evidence as unverified.
5. **Combine weaknesses.** Check whether two answers together violate an asset's rule. For example, a leaked identifier and a missing ownership check can expose another user's record.
6. **Model a compromise.** For each affected trust boundary, assume one component on either side is compromised, one at a time. Trace the data and actions still within reach. Identify the independent control that limits harm, the detection signal, and the recovery action.
7. **Record and verify the defenses.** [Verify assumptions](#verify-assumptions-before-acting) before adding findings to the Threats and Defenses table. Include supported threats and their controls. Link each to its evidence and apply question 10 to every defense. Label the consequences of an assumed compromise as conditional.

Example for a planned refund feature. AC1 limits total refunds to the payment. The proposed design allows concurrent requests (D1) and approves each against the original amount without reserving or rechecking the remaining balance (D2).

| Entry point | Threat | Defense | Failure test |
| --- | --- | --- | --- |
| Refund API | D1 and D2 allow two full refunds, violating AC1 | Proposed fix pending a decision. Enforce the remaining balance atomically. | Submit two concurrent refunds for the full amount. Only one succeeds and the balance stays nonnegative. |

During planning, specify each proposed defense and its expected test outcome. During implementation or review, run available tests in an isolated environment and report results or blockers. Mark a defense verified only with evidence and a passing test. List unverified defenses and the evidence still needed.

## Security Principles

- **Zero Trust.** Verify caller identity and authority across internal service boundaries too.
- **Deny by Default.** Require an explicit grant for each protected operation.
- **Least Privilege.** Limit each identity to the resources, actions, and duration its task requires.
- **Defense in Depth.** Identify an independent safeguard that still works if the first one fails.
- **Secure by Default.** Keep a fresh installation safe with optional settings omitted.
- **Fail Securely.** If authorization cannot be established, deny the operation before any protected side effect.
- **Assume Breach.** Limit what a compromised component can read, change, or disrupt.
- **Minimize Attack Surface.** Remove unused endpoints, dependencies, permissions, and exposed services.
- **Complete Mediation.** Enforce permissions on every access path, including retries, background jobs, and bulk operations.
- **Separation of Duties.** Separate approval from execution where one actor could otherwise authorize their own high-impact action.
- **Open Design.** Keep protection effective with the design and source public. Protect keys and credentials.
- **Economy of Mechanism.** Keep enforcement simple enough to audit. Share one policy across equivalent access paths.

## Questions

1. **Authenticity.** Who can send this? How are signatures, secrets, token audience and expiry, or signed platform data verified? Are secret comparisons constant-time? How do CSRF protections and CORS policy handle cross-origin requests?
2. **Object and action rights.** Does the server check this caller's rights to this action on this object, even if the client supplies another owner's ID or claims a different role?
3. **Input as code.** Where can outside data become SQL, shell commands, HTML, paths, regexes, templates, or server-fetched URLs? Which parameterization, encoding, or allowlist protects each use? Who determines the price, role, or status?
4. **Cost per sender.** What bounds request rate, payload size, connections, computation, query size, and queue usage? Can one sender starve others?
5. **Replay and race.** What happens when an event arrives twice or requests run concurrently? Which idempotency key, transaction, or lock prevents duplicate effects?
6. **Least privilege.** Which process, database, bot, file, and network permissions are necessary? Can the process run without root privileges?
7. **Secrets and personal data.** Who can read them? What keeps them out of logs, errors, URLs, git, and images? Can responses reveal stack traces or account existence? Are denied attempts logged safely?
8. **Platform failure or spoofing.** How are the peer and response validated? What happens on a timeout, 403, 429, or unexpected response? Can a failed check grant access?
9. **Supply chain.** Does each new package or image exist under its exact name in the expected registry, come from a known publisher, and have a pinned version or digest?
10. **Failure test.** Which test fails if the defense disappears? Assert the observable outcome, such as refusal without side effects, a single charge after replay, a delivered alert, or a successful restore.
11. **Cryptography.** Which data needs protection in transit or at rest? Which established libraries and protocols provide it? How are keys generated, stored, rotated, and revoked?
12. **Business logic.** Can a sequence of individually permitted actions violate a business rule? Where does the server enforce valid transitions, totals, and limits?
13. **Isolation.** If this component loses control of its credentials, which tenants, services, and environments remain isolated? What enforces that boundary independently?
14. **Configuration and CI/CD.** What permissions and secrets can untrusted build inputs reach? Who can change production settings, approve a release, or replace a verified artifact before deployment?
15. **Automated abuse.** If traffic spans many accounts or networks, what bounds aggregate load and cost per target or shared resource? Can legitimate users still get service?
16. **Detection.** Which observable event or pattern reveals the threat, who receives the alert, and how can you verify delivery without exposing sensitive data?
17. **Recovery.** How can operators contain the incident, revoke access, and restore trusted data and service? Which isolated exercise verifies recovery and data integrity?

## A gap

For a confirmed gap, report the evidence, affected asset, possible harm, smallest sufficient fix, its cost, and the guidance it follows. Wait for the user's decision on an in-scope fix.

- **Planning.** Record the agreed fix in the spec and as a ticket acceptance criterion.
- **Implementation.** Pause before implementing the affected change. Once the fix is agreed, update the ticket and spec, then build.
- **Review.** Report the gap with evidence and the missing or failing test.
- **Outside the work's scope.** Track the gap as a separate issue.
