# Planning and Tasks

**Status:** operational guidance

This document explains how Halfbaked maps project-management concepts onto its Markdown and CSV work surfaces.

## Core Mapping

| Concept | Halfbaked Surface |
| --- | --- |
| Project or work program | One or more plans grouped by `track` |
| Plan | `_work/plans/*.md` plus a row in `_work/plans/plans.csv` |
| Task | `_work/todo.md` plus a row in `_work/todo.csv` |
| Board state | `status` columns in CSV dashboards |
| Dependency | `depends_on` column |
| Priority | `priority` column |
| Work grouping | `track` column |
| Evidence | commits, changed files, validation output, notes |

## Plans

Plans are execution envelopes. A plan defines a bounded area of work and whether that work is in current scope.

Plan state is authoritative in:

```text
_work/plans/plans.csv
```

Plan prose lives in:

```text
_work/plans/*.md
```

Use plan Markdown for intent, scope, rationale, and closure notes. Use the CSV row for status, priority, dependency, track, and short operational notes.

## Tasks

Tasks are executable work units. Every task should belong to a parent plan through the `plan` field in `_work/todo.csv`.

Task prose lives in:

```text
_work/todo.md
```

Task state is authoritative in:

```text
_work/todo.csv
```

## Tracks

Tracks group related work across plans. A task inherits its track from its parent plan.

If a task track differs from its parent plan track, treat that as dashboard drift and correct it.

## Dependencies

Dependencies are machine-readable only.

Use `|` between dependency ids:

```text
todo-001|todo-002
```

Leave the field blank when there are no dependencies. Do not write free-text dependency descriptions in the CSV field.

## Priority

Priority is meaningful only relative to plan status.

`P0` means critical-path work now. It belongs only on active `doing` plans and active `doing` tasks.

Use `parked`, not low priority, when work is explicitly outside the current scope.

