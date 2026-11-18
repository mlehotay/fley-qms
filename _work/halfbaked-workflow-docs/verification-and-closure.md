# Verification and Closure

**Status:** operational guidance

Verification confirms that completed work actually satisfies its intended purpose and that the dashboards reflect reality.

## Task Closure

A task may move to `done` when:

* the described work is complete
* dependencies are satisfied or no longer relevant
* changed files are committed or intentionally left uncommitted
* relevant checks pass
* notes identify remaining limitations, if any

Use `review` when implementation is complete but verification is still pending.

Use `parked` when the task is explicitly deferred outside the current scope. Parked work does not block plan closure.

Use `dropped` when the task should not be resumed.

## Plan Closure

A plan may move to `done` when:

* all non-parked tasks under the plan are terminal
* required validation passes
* open limitations are captured as new tasks, parked tasks, or follow-up plans
* the plan file contains enough closure context for later re-entry

Terminal task statuses are:

```text
done
dropped
parked
```

Only `done` means completed and verified.

## Verification Evidence

Evidence may include:

* passing script output
* generated reports
* changed files reviewed in git diff
* successful build output
* updated dashboard rows
* explicit notes in the plan or task surface

Do not overproduce evidence. Capture enough to make the closure decision understandable later.

## Dashboard Validation

Before closing active plans or batches of tasks, run dashboard validation.

Typical checks:

```bash
make check-plans
make check-todo
```

Use stricter modes when preparing release work:

```bash
make check-plans-strict-deps
make check-todo-strict-deps
```

Direct script checks may also use `--strict-dependency-state` and `--pedantic` when a release gate needs stricter dependency or synchrony enforcement.

## Readiness Review

For release or major governance work, perform a short readiness review:

1. Identify all `doing` plans.
2. Confirm all non-parked tasks are terminal.
3. Run relevant checks and builds.
4. Record residual risks or deferred work.
5. Move complete plans to `done`.
6. Open follow-up tasks or plans for unresolved work.
