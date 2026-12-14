## What it does

Poteto mode picks a playbook for engineering work and ties delegation and verification to the outcome you asked for. It covers feature work, bug fixes, investigations, and pull requests.

## When to reach for it

Invoke `/zar-skills:imlement-poteto-mode` in Claude Code or explicitly select `$imlement-poteto-mode` in Codex when you want to use Poteto’s workflow for a task. Automatic invocation is disabled.

## Prerequisites

The original playbooks use Cursor tools, the `poteto-agent` subagent, and companion skills from pstack. Their relative lookups expect those skills beside the Poteto mode directory. Some playbooks also call skills from `cursor-team-kit`. The pull request watcher uses Bun and the GitHub CLI.

## It's working if

- The agent states the goal and names the playbook it will use.
- The final report names the checks actually run and ties the results to the requested outcome.

## Where it fits

Poteto mode is a standalone workflow for engineering tasks. [Ask Matt](https://aihero.dev/skills-ask-matt) maps the other engineering workflows.
