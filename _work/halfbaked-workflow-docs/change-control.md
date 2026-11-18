# Change Control

**Status:** operational guidance

Halfbaked uses lightweight, file-native change control. The purpose is traceability, not bureaucracy.

Controlled changes should answer:

* What work item authorized this change?
* What files changed?
* What verification was performed?
* What remains open?

## Controlled Surfaces

Use change control for changes to:

* canonical theory in `IER/`
* governance rules in `governance/`
* workflow dashboards in `_work/*.csv` and `_work/plans/*.csv`
* scripts and build tooling
* publication outputs or release process files
* operating guidance in `docs/`

Small typo fixes may still be committed directly, but they should reference the relevant task or plan when one exists.

## Change Record

A change is traceable when it has:

1. A plan row in `_work/plans/plans.csv`, if the work is larger than a single task.
2. A task row in `_work/todo.csv`, if the work is executable.
3. Supporting prose in `_work/todo.md` or a plan file when context is needed.
4. A commit message referencing the task or plan id.
5. Verification output, notes, or a clear statement that verification was not applicable.

## Commit Messages

Prefer commit messages that include the task id:

```text
todo-077: stabilize seed backmatter generation
```

For plan-level work:

```text
v10.10.6-seed-finalization: update release readiness notes
```

## Review

For solo work, review means:

* inspect the diff before committing
* run the relevant checks
* ensure dashboard state matches reality
* move the task to `review` or `done` only when verification supports it

For collaborative work, use pull requests when practical. The PR becomes the review record.

## Emergency Changes

If a correction must be made before a task exists:

1. Make the smallest correction.
2. Commit with a clear explanation.
3. Create or update a task afterward if follow-up is needed.
4. Record any skipped verification in the task notes.

