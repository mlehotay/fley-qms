# Assessment of Halfbaked workflow documentation

**Date:** 2026-11-18

**Status:** assessment and cleanup handoff; not a controlled QMS document

## Purpose and owner direction

This note records an assessment of `halfbaked/docs/`, its relationship to the
FLEY QMS and `fley-org/process/`, and the owner's direction for subsequent
cleanup.

The FLEY QMS needs a repository-native workflow. Developing that QMS workflow
inside Halfbaked is not a priority. Shared engineering workflow belongs in
`fley-org`; controlled QMS methodology, approval requirements, and validation
belong in `fley-qms`.

The owner intends to ask the Halfbaked Codex to move relevant local operating
content into `governance/` and delete the remaining material. This note supplies
context for that later task. No migration or deletion was performed as part of
this assessment.

## What the files are

The directory combines practical Halfbaked operating guidance with remnants of
an experiment in implementing FLEY processes through Markdown, CSV dashboards,
validation scripts, and Git history.

| File | Purpose and assessment |
| --- | --- |
| `README.md` | Directory guide and authority statement. Explicitly flags historical FLEY-QMS/file-native material requiring review. |
| `workflow-quickstart.md` | Daily plan/task execution loop using CSV state and repository checks. Potentially useful local guidance. |
| `planning-and-tasks.md` | Defines local roles for plans, tasks, tracks, priorities, and dependencies. Potentially useful local guidance, subject to reconciliation with current governance. |
| `change-control.md` | Lightweight traceability and review procedure using QMS terminology. Its local review rules must not be confused with formal QMS Change Control approval. |
| `verification-and-closure.md` | Task and plan completion criteria, evidence, and dashboard validation. Useful local concepts, subject to current governance and checker behavior. |
| `ier-repo-user-manual.md` | Broader Halfbaked operator manual covering builds, publications, metadata, analysis, maintenance, and work tracking. Substantial Halfbaked-specific value beyond the QMS experiment. |

These files consistently describe themselves as operational guidance subordinate
to `governance/`. They do not constitute an approved repository-native QMS
implementation.

## Historical evidence

Git history provides stronger evidence than terminology alone:

1. On **2026-04-30**, commit `9ba66999` ("create _work/codex-log.md,
   fley process docs/") added the directory README, the four short workflow
   guides, and `docs/CSV-Workflow-Implementation-Note.md`.
2. That now-deleted implementation note explicitly proposed Halfbaked's existing
   file-native workflow as a future implementation profile for `fley-qms`.
   It mapped GitHub Issues and Projects to Markdown and CSV surfaces and
   suggested future `WIs/File-Native/` documents. It explicitly stated that it
   was not controlled QMS content yet.
3. Later the same day, commit `a032d1e1` ("_work/ and docs/ cleanup") deleted
   the implementation note and adjusted the surviving operating guides.
4. On **2026-05-02**, commit `25f2b998` added the repository user manual.
   Its remit is broader than the original process experiment.
5. On **2026-07-31**, commit `afb1f2c2` added the README warning about historical
   material from the earlier FLEY-QMS/file-native exploration.

The deleted implementation note remains inspectable without restoring it:

```sh
git show 9ba66999:docs/CSV-Workflow-Implementation-Note.md
```

Existing local planning records also acknowledge unfinished cleanup:

- [`_work/plans/v10.10-work-surface-unification.md`](../_work/plans/v10.10-work-surface-unification.md)
  describes a Halfbaked-native cleanup, excludes adopting external process
  models, and calls for correcting the workflow documentation.
- `todo-085` in [`_work/todo.csv`](../_work/todo.csv) says "fix imported
  fley-qms workflow docs/". Its prose in [`_work/todo.md`](../_work/todo.md)
  calls for removing external-process adapter language.

The interpretation is therefore an early experiment in an alternative QMS
implementation, rather than the origin of the FLEY QMS itself. The QMS already
existed in 2025, before these documents were added.

## Relationship to fley-org and fley-qms

The workflow model is closely related to
[`fley-org/process/repo-workflow.md`](../../fley-org/process/repo-workflow.md):
Markdown plans, authoritative CSV execution state, parent-plan relationships,
tracks, priorities, dependency IDs, and review or verification before closure.
The organization workflow expands this into common engineering guidance with
explicit interfaces to QMS obligations. The current shared process uses
`_work/tasks.csv`, while Halfbaked's guides use `_work/todo.csv`; related concepts
do not make the documents interchangeable.

The most explicit bridge is
[`fley-qms/Plans/Repository-Native-Workflow-Plan.md`](../../fley-qms/Plans/Repository-Native-Workflow-Plan.md).
Its background describes the earlier Halfbaked-specific adapter and the later
organization-owned repository-native execution model. The plan is marked draft
and identifies controlled approval and validation work still required.

The intended authority boundaries are:

- **fley-org:** shared engineering workflow, dashboard policy, organization
  coordination, and adoption guidance.
- **Execution repositories, including Halfbaked:** local execution state,
  implementation, repository-specific operating rules, and engineering evidence.
- **fley-qms:** controlled process requirements, approved implementation
  methodologies, formal approvals, required records, retention, and validation.

Ordinary task completion, passing dashboard checks, or a Git commit does not
automatically constitute controlled QMS approval. For example, the local
`change-control.md` permits solo diff review and treats collaborative PR use as
practical guidance; that does not establish equivalence with formal QMS Change
Control.

## Handoff for the later Halfbaked cleanup

Preserve useful Halfbaked operating knowledge while consolidating it under the
existing governance structure. Assess content by its actual local use rather
than treating the whole directory as obsolete because of its origins.

For the owner-requested follow-up:

- Reconcile useful local planning, task, verification, closure, and operator
  instructions with current `governance/` documents and actual Make targets.
  Merge into existing documents where practical instead of creating duplicate
  sources of rules.
- Preserve relevant build, publication, analysis, and maintenance guidance from
  the user manual where it remains useful and accurate.
- Remove obsolete adapter proposals, duplicated guidance, and ambiguous claims
  of QMS authority. Keep any necessary reference to external ownership concise.
- Update inbound links and reading paths when moving or deleting documents.
- Reconcile the existing cleanup task and plan with the resulting work so they
  do not continue requesting already-completed changes.
- Do not expand this cleanup into development or validation of a
  repository-native FLEY QMS implementation. That remains work for `fley-qms`
  using the organization workflow maintained by `fley-org`.

This assessment note is a cleanup handoff, not a permanent source of operating
rules. Once its useful context and decisions are captured in the appropriate
surviving surfaces, its retention can be decided as part of the cleanup.
