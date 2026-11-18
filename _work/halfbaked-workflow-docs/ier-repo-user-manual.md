# IER Repo User Manual

**Status:** operational guidance

This manual explains how to use the IER repository day to day.

It is not canonical theory and it is not governance. It summarizes the practical
operating surface and points to the authoritative documents where rules are
defined.

Authority order:

```text
IER/          canonical theory
governance/   repository rules and process
scripts/, mk/ mechanical enforcement
docs/         human-facing operating guidance
_work/        planning, reports, drafts, and inspection artifacts
build/        generated build artifacts
```

If this manual conflicts with governance, governance controls. If governance
conflicts with `IER/`, `IER/` controls.

---

# 1. What This Repository Contains

The repository has four main working layers.

```text
IER/          canonical IER corpus
governance/   repository rules, build discipline, verification policy
scripts/      Python tooling
mk/           Make modules used by the repo-root Makefile
pub/          publication selections and scaffold files
docs/         operator-facing workflow docs
_work/        plans, task dashboards, working notes, generated reports
build/        generated build outputs
assets/       structured inputs used by tooling
```

The most important rule:

```text
Only IER/ defines canonical theory.
```

Everything else supports, verifies, publishes, or explains the canonical corpus.

---

# 2. Start Here

For ordinary use, begin with these files:

```text
README.md
CONTRIBUTING.md
docs/workflow-quickstart.md
governance/IER-governance-map.md
governance/IER-governance-index.md
```

For build and tooling details:

```text
governance/IER-build.md
scripts/docs/overview.md
scripts/docs/cli-reference.md
scripts/docs/audit-guide.md
scripts/docs/lint-system.md
```

For current execution state:

```text
_work/plans/plans.csv
_work/todo.csv
```

---

# 3. Daily Workflow

Use this loop for ordinary repo work.

1. Read the relevant plan in `_work/plans/`.
2. Check `_work/plans/plans.csv` for plan status.
3. Check `_work/todo.csv` for executable tasks.
4. Make the smallest coherent change.
5. Run the relevant Make checks.
6. Update task or plan status if the work changes execution state.
7. Commit with the task or plan id when appropriate.

The workflow docs are:

```text
docs/workflow-quickstart.md
docs/planning-and-tasks.md
docs/change-control.md
docs/verification-and-closure.md
```

---

# 4. Make Basics

Run Make targets from the repo root.

Discovery:

```sh
make help
make help-all
make help-find q=seed
make help-analysis
make help-verify
make help-clean
```

Default target:

```sh
make
```

This shows help.

Core public workflows:

```sh
make pubs
make seed
make corpus
make foundations
make paper
make paper-00
make paper-00 TEX=ier-article
make paper-01
make policy
make codex-check
make check-all
make check-full
make audit-checks
make analysis-tools
```

Strict mode:

```sh
make PEDANTIC=1 <target>
```

Use strict mode when preparing release-quality changes or investigating policy
failures.

---

# 5. Building Publications

Publication artifacts are built from explicit selection files in `pub/`.

Common targets:

```sh
make paper
make paper-00
make paper-00 TEX=ier-article
make paper-01
make seed
make foundations
make corpus
make pubs
```

`make paper` builds `paper-01` by default. Paper build and verification targets
accept `PAPER=paper-NN` to select a paper explicitly:

```sh
make paper PAPER=paper-00
make verify-paper-lint PAPER=paper-00
```

Generated PDFs are written under:

```text
build/
```

Booklist targets:

```sh
make seedlist
make foundationslist
make corpuslist
```

LaTeX inspection targets:

```sh
make seed-latex
make foundations-latex
make corpus-latex
```

Publication selection files:

```text
pub/seed-book/IER-seed-selection.md
pub/foundations-book/IER-foundations-selection.md
pub/corpus-book/IER-corpus-selection.md
```

Selection files are explicit ordered file lists. They are not prose documents
and they do not define theory.

Build spec:

```text
governance/IER-build.md
scripts/docs/build-pipeline.md
```

---

# 6. Verification Targets

Use verification targets before closing work.

Routine checks:

```sh
make check-fast
make check-all
make check-full
```

Codex-oriented check bundle:

```sh
make codex-check
```

Policy bundle:

```sh
make policy
```

Book-specific verification:

```sh
make verify-seed
make verify-foundations
make verify-corpus
```

Book-specific lint bundles:

```sh
make verify-seed-lint
make verify-foundations-lint
make verify-corpus-lint
```

Individual lint surfaces:

```sh
make authoring
make template
make typo
make article-style
make spelling
make scaffold
make semantics
```

Report-oriented lint surfaces:

```sh
make lint
make lint-all
make lint-summary
make article-style-report
make spelling-report
make typo-report
make semantics-summary
```

Gating lint:

```sh
make lint-gating
```

Use report targets for cleanup planning. Use gating targets when the change
should fail if violations remain.

---

# 7. Dependency and Corpus Metadata

The dependency system compiles canonical metadata into derived artifacts.

Dependency targets:

```sh
make deps
make prereqs
make deps-json
make deps-csv
make deps-graph
make deps-audit
```

Key outputs:

```text
build/dependencies.yml
build/IER-prerequisites.md
build/article-dependencies.json
build/article-dependencies.csv
_work/article-dependency-graph.md
_work/dependency-bottlenecks.csv
_work/dependency-role-hygiene.csv
_work/dependency-gate-audit.md
```

Corpus metadata targets:

```sh
make corpus-meta
make corpus-report
make corpus-audit
make corpus-map
make corpus-heatmaps
make corpus-inspect
```

Use `corpus-inspect` when you want the broad corpus metadata inspection suite.

Relevant docs:

```text
governance/IER-dependencies.md
governance/IER-dependency-system.md
scripts/docs/dependency-system.md
scripts/docs/corpus-metadata.md
scripts/docs/reporting.md
```

---

# 8. Audits and Analysis Tools

Use analysis tools to inspect the corpus without changing canonical files.

Vocabulary and phrase analysis:

```sh
make wordfreq
make bigrams
make trigrams
make wordfreq-context WORDFREQ_TERM=collapse
make audit
```

Corpus statistics:

```sh
make stats
make stats-buckets
make stats-outliers
make stats-underfilled
make stats-csv
make stats-json
```

Notation and math register:

```sh
make math
make greek-report
make typo
```

Version and history inspection:

```sh
make versions-report
make version-metrics
make commit-dates
make list-by-commit
make list-by-commit-governance
```

Broad aggregates:

```sh
make audit-checks
make analysis-tools
```

Audit outputs usually go under `_work/`. They are review artifacts and do not
carry authority.

Detailed audit guide:

```text
scripts/docs/audit-guide.md
```

---

# 9. Backmatter Review

Backmatter tooling generates review candidates for glossary, terminology, and
optional index work.

Targets:

```sh
make seed-backmatter
make foundations-backmatter
make corpus-backmatter
make backmatter
```

Outputs:

```text
_work/backmatter/<artifact-id>/
```

Use:

```sh
make corpus-backmatter
```

when reviewing possible additions or removals for `IER/IER-glossary.md`.

Backmatter outputs are not publication files. A human editor, or Codex acting
editorially, must promote reviewed content into `pub/` when appropriate.

Docs:

```text
scripts/docs/book-backmatter.md
scripts/docs/audit-guide.md
```

---

# 10. Frontmatter and Metadata Editing

Frontmatter export and sync tools support structured metadata maintenance.

Export:

```sh
make frontmatter-export
make frontmatter-export-extra
```

Limit either export to a registered file set with
`make frontmatter-export FILE_SET=unification-canon` (or
`frontmatter-export-extra`). Both targets default to `unification-canon`;
pass `FILE_SET=` to export the full corpus.
The output remains `_work/frontmatter-export.csv` unless `FRONTMATTER_CSV`
is overridden.

Dry-run and check:

```sh
make frontmatter-sync-dry
make frontmatter-sync-check
make frontmatter-roundtrip
```

Apply:

```sh
make frontmatter-sync
```

Use check or dry-run targets before applying metadata edits.

Docs:

```text
scripts/docs/frontmatter-export.md
scripts/docs/frontmatter-sync.md
scripts/docs/metadata-workflow.md
```

---

# 11. Plans and Task Dashboards

Plans live in:

```text
_work/plans/
_work/plans/plans.csv
```

Tasks live in:

```text
_work/todo.md
_work/todo.csv
```

Common checks:

```sh
make check-plans
make check-todo
make check-task-dashboards
```

Report/check variants:

```sh
make check-plans-report
make check-plans-pedantic
make check-todo-report
make check-todo-strict-deps
make check-task-dashboards-strict-deps
```

Use these when changing plan files, task dashboards, or execution state.

Docs:

```text
docs/workflow-quickstart.md
docs/planning-and-tasks.md
docs/verification-and-closure.md
governance/IER-dashboards.md
```

---

# 12. Formatting and Housekeeping

Whitespace normalization:

```sh
make whitespace-normalize-dry
make whitespace-normalize-check
make whitespace-normalize
```

Use `whitespace-normalize-check` before committing formatting-sensitive work.

Cleaning:

```sh
make clean
make clean-build-pdfs
make clean-audit
make clean-backmatter
make clean-corpus-meta
make clean-frontmatter
make clean-stats
make clean-wordfreq
make clean-pycache
make spotless
```

`build/` and generated `_work/` reports are disposable. Do not edit generated
artifacts manually.

Docs:

```text
scripts/docs/whitespace-normalize.md
```

---

# 13. Repo History Tools

History targets help inspect repository evolution.

```sh
make repo-help
make repo-list-all
make repo-list-deleted
make repo-find-history FILE=path/to/file.md
make repo-peek FILE=path/to/file.md HASH=<commit>
make repo-search-patch TEXT=needle
make repo-search-content TEXT=needle
make repo-search-md-history TEXT=needle
make repo-search-blobs TEXT=needle
```

File-type inspection:

```sh
make list-extensions
make list-extensionless
make list-binary-files
make list-git-binary-files
make check-filetypes
make check-binary-integrity
make audit-filetypes
```

Use these for maintenance and forensic review, not for defining repository
authority.

---

# 14. Where Outputs Go

Generated build artifacts:

```text
build/
```

Working reports and inspection artifacts:

```text
_work/
```

Publication-layer authored files:

```text
pub/
```

Canonical theory:

```text
IER/
```

General rule:

```text
Do not edit build/ outputs manually.
Do not treat _work/ reports as authority.
Do not define theory outside IER/.
```

---

# 15. Common Command Choices

Use this quick map.

```text
See available commands                 make help
Find a target                          make help-find q=<term>
Build all publications                 make pubs
Build seed book                        make seed
Run routine checks                     make check-all
Run stronger checks                    make check-full
Run policy bundle                      make policy
Run Codex-oriented checks              make codex-check
Inspect corpus vocabulary              make wordfreq / make bigrams / make trigrams
Sample local term usage                make wordfreq-context WORDFREQ_TERM=<term>
Run broad audits                       make audit-checks
Generate backmatter candidates         make backmatter
Check plans and tasks                  make check-plans / make check-todo
Inspect dependency graph               make deps-graph / make deps-audit
Inspect corpus metadata                make corpus-inspect
Check formatting                       make whitespace-normalize-check
Clean generated files                  make clean
```

---

# 16. Known Make-System Cleanup Note

The Make target space is being rationalized under:

```text
_work/plans/v10.10.7-make-system-cleanup.md
```

Current cleanup priorities include:

* making `make lint-manifest` execute the manifest linter directly
* removing or repairing stale no-op aliases
* improving `make help` classification
* separating public workflow targets from internal leaf targets

Until that cleanup is complete, prefer the stable workflow targets listed in
this manual over obscure leaf aliases discovered through `make help-all`.

---

# 17. Reading Path

For new operators:

1. `README.md`
2. `CONTRIBUTING.md`
3. `docs/workflow-quickstart.md`
4. `docs/ier-repo-user-manual.md`
5. `governance/IER-governance-map.md`
6. `governance/IER-build.md`

For tooling maintainers:

1. `scripts/docs/overview.md`
2. `scripts/docs/cli-reference.md`
3. `scripts/docs/lint-system.md`
4. `scripts/docs/reporting.md`
5. `scripts/docs/audit-guide.md`

For publication work:

1. `governance/IER-build.md`
2. `governance/IER-publishing.md`
3. `scripts/docs/build-pipeline.md`
4. `scripts/docs/book-backmatter.md`
