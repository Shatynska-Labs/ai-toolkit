---
kind: change
waits_on: []
design_with: []
workstream: none
recorded_by: "a session in the operator's home project, 2026-11-30"
re_checked: 2026-11-30
---

A session can open a pull request without loading `commits-and-pull-requests`, even though the workflow's Claude Code binding names that skill for every pull request's title and description. Text in `AGENTS.md`, a global `CLAUDE.md` or memory does not stop it: in the operator's `home` project (Shatynska-Labs/home PR #1, 2026-11-30) the binding was in context and a session still ran `gh pr create` from memory, titling the pull request `docs: …`, which the skill rules out. The plugin ships a hook that the harness runs whatever the model decides: a `PreToolUse` hook on Bash commands running `gh pr create` or `gh pr edit` that reminds the session to load the skill first, or refuses the first attempt with that message. It reaches every project and machine with the plugin installed, which a hook in one user's `~/.claude/settings.json` does not. A pull-request-title check in a project's CI gate is a separate safety net, decided per project.

- **Kind**: a change. The plugin ships no hooks today, so it owes a delta for the plugin's packaging, and a decision from the operator: remind (inject context, let the command run) or refuse the first attempt, and whether other bindings — `change-plan-reviewer`, `change-code-reviewer`, `change-test-writer` — get the same treatment.
- **Recorded by**: found while working on another repository, where it was not this repository's change to make.
