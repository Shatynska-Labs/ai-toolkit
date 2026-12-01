---
kind: change
waits_on: []
design_with: []
workstream: complete-the-workstream-loop
recorded_by: "a session in commerce-ops, 2026-12-01"
re_checked: 2026-12-01
---

The backlog holds only changes and fixes, so work that is not code has nowhere to go: a measurement on staging, a check the operator makes by hand, a reading a workstream's Done when needs. In commerce-ops on 2026-12-01 the workstream `answer-a-sheet-edit-in-seconds` had every step done, and what remained was a run of 50 sheet edits made by a person and read by a report. The operator wanted the workstream closed and that run kept as a task to check later, and neither rule allowed it: `docs/backlog/AGENTS.md` admits only `fix` or `change`, and `docs/workstreams/AGENTS.md` archives a workstream only once its Done when holds. Let the backlog carry a third kind, a task that owes no code, with what it checks or does, who does it, and what result closes it, and say how `pick`, `sweep` and the board list it. Decide with it whether a workstream whose steps are done may be archived with its unmet Done when handed to such a task, and how that hand-over is recorded so the goal is not read as met.

- **Kind**: a change. It owes a delta to the backlog rules (`rules/` and the `backlog` skill) and possibly to the workstream rules, and the operator's decision on what a task entry carries and whether a workstream may hand its Done when to one.
- **Recorded by**: found while working in commerce-ops, where it was not that repository's change to make.
