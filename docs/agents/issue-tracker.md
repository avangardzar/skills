# Issue tracker

Issues and specs live in local Markdown files under `.scratch/`.

## Conventions

- Use `.scratch/<feature-slug>/` for each feature.
- Store the spec at `.scratch/<feature-slug>/spec.md`.
- Store each implementation issue in its own file at `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, starting at `01`.
- Record the triage state on a `Status:` line near the top of each issue. Use the values in [Triage labels](triage-labels.md).
- Append comments under `## Comments` at the end of the issue file.

## Publish and fetch

To publish a spec or issue, create the file at the path above and create its parent directories as needed. To fetch an issue, read the supplied path or resolve the issue number within the feature directory.

## Wayfinding operations

- Store the map at `.scratch/<effort>/map.md` with the Notes, Decisions-so-far, and Fog sections.
- Store each child issue at `.scratch/<effort>/issues/<NN>-<slug>.md`, starting at `01`. Put the question in the body and record `research`, `prototype`, `grilling`, or `task` on a `Type:` line.
- Record dependencies on a `Blocked by: NN, NN` line. The issue is unblocked when every listed issue has `Status: resolved`.
- Pick the first open, unblocked, unclaimed issue in number order. Save `Status: claimed` before starting work.
- Add the answer under `## Answer`, then save `Status: resolved`.
