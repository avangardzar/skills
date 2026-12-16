### Creating a Pull Request (PR)

Initiate this process whenever the implementation scenario requires it or a user requests a release. Complete all checks and reviews before committing, and push your changes before opening a pull request.

Work within a Git feature branch—separate from the main branch—and ensure it contains no unrelated tasks. Rebase your work into small, manageable commits.

Title: `type(scope): subject` (include the relevant symbol if the change affects it). Body: A concise description (under 40 lines) that can be read in about a minute. Include the following headings in order (omit any that are empty): `## Why`, `## What Changed`, `## Scope`, `## Trade-offs` (list only rejected alternatives that a reviewer might ask about), `## Blast Radius`, and `## Verification`.

Target the appropriate base branch. To open a pull request (PR), use your PR-creation tool with the `draft: false` parameter (e.g., if using `gh pr create`, omit the `--draft` flag). Opening a pull request does not trigger the "babysitting" (automated oversight/monitoring) process.
