# Halfbaked Workflow Docs

**Status:** operational guidance

**Review note:** This directory may contain historical workflow material or
noise from the earlier FLEY-QMS/file-native process exploration. Its contents
should be reviewed and rationalized later; do not assume every document is
still necessary. Until then, treat `governance/` as authoritative and use this
directory only as supporting operating guidance.

This directory explains how to use the Halfbaked project workflow in day-to-day work.

These documents are practical guides. They do not replace the canonical governance rules in `governance/`, and they do not define IER theory. They explain how to operate the existing file-native work system:

* Markdown files hold context, intent, and supporting prose.
* CSV dashboards hold execution state.
* Scripts verify dashboard consistency and repository discipline.
* Git history records implementation and review history.

## Start Here

Use these documents in order:

1. [Repository user manual](ier-repo-user-manual.md) - practical operating manual and command map.
2. [Workflow quickstart](workflow-quickstart.md) - daily operating loop.
3. [Planning and tasks](planning-and-tasks.md) - how plans, tasks, tracks, and dependencies fit together.
4. [Change control](change-control.md) - how controlled changes are proposed, executed, and recorded.
5. [Verification and closure](verification-and-closure.md) - how tasks and plans reach done.

For the current programme, use [Quick Status](../_work/quick-status.md) and the
authoritative [plan](../_work/plans/plans.csv) and [task](../_work/todo.csv)
dashboards.

## Authority

The authority model is:

| Surface | Role |
| --- | --- |
| `IER/` | Canonical theory |
| `governance/` | Process and structural rules |
| `scripts/` and `scripts/docs/` | Mechanical enforcement and maintainer policy |
| `_work/` | Live planning and execution surfaces |
| `docs/` | Human-facing operating guidance |

When these docs conflict with `governance/`, the governance documents control.
