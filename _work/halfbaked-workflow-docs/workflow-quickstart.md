# Workflow Quickstart

**Status:** operational guidance

Halfbaked uses a file-native workflow. The main execution state lives in CSV dashboards, while Markdown files provide context and detail.

## Daily Loop

Use this loop when starting work:

1. Review active plans in `_work/plans/plans.csv`.
2. Pick a plan with `status = doing`.
3. Review tasks in `_work/todo.csv` for that plan.
4. Pick a task with `status = ready` or continue one already marked `doing`.
5. Update the task row before or during execution.
6. Do the work in the repository.
7. Run the relevant validation scripts.
8. Update task status and notes.
9. Commit with the task or plan id in the commit message.

## Current Work

Current release work is defined by:

```text
plans where status = doing
```

Current executable work is defined by:

```text
tasks where parent plan status = doing
and task status = ready/doing
and declared dependencies are satisfied
```

## Status Use

Use task statuses this way:

| Status | Meaning |
| --- | --- |
| `todo` | Identified but not ready |
| `ready` | Dependencies satisfied; available for execution |
| `doing` | Actively being worked |
| `review` | Work complete; awaiting validation |
| `done` | Complete and verified |
| `dropped` | Abandoned |
| `parked` | Explicitly deferred outside current scope |

## Checks

Use the existing dashboard checks before closing work:

```bash
make check-plans
make check-todo
```

Direct script equivalents:

```bash
python3 scripts/check_plan_dashboard.py --plans-dir _work/plans --dashboard _work/plans/plans.csv --enums assets/enums.yml
python3 scripts/check_task_dashboard.py --kind todo --dashboard _work/todo.csv --plans-dashboard _work/plans/plans.csv --plans-dir _work/plans --task-doc _work/todo.md
```

Prefer Make targets because they use the repository's configured paths.
