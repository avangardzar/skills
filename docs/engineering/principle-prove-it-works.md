## What it does

`principle-prove-it-works` checks the result of a task before the agent calls it done. The check must reach the thing you asked for. A successful build alone tells you nothing about whether a particular feature works.

## When to reach for it

Type `/principle-prove-it-works` when you want evidence that a change meets your request, or run `/implement`, which explicitly includes this check. The agent cannot start it on its own.

## What counts as proof

Suppose you asked for a CSV export to include a new column. A fresh timestamp tells you the file changed. Opening the export and comparing a row against a known record tells you whether the column contains the right value.

## Common questions

**What if the check fails?**

First check how the result was measured. In the CSV example, confirm that you opened the latest export and selected the right record before investigating the exporter.

**Does the verification script belong in the repository?**

Keep the output visible so you can inspect it now. Commit the script only if someone will need to audit the check later.

## It's working if

- You can see the expected result and what the agent actually observed.
- When the agent scripts the comparison, you can rerun it on a fresh result.

## Where it fits

This is the final step of [implement](https://aihero.dev/skills-implement). It checks the result after [code-review](https://aihero.dev/skills-code-review) and any fixes. [Ask-matt](https://aihero.dev/skills-ask-matt) maps the other workflows.
