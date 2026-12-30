# Buds Python utility assessment — 2026-12-30

## Scope and evidence

Read-only inspection of `$HOME/src/mikebd/go/buds-prd1-3-categories-tags`,
at HEAD `f130d9a983a6b26a19bf40016c94caef16d8be78`. The checkout had
uncommitted Go client and transport changes; the inspected Python utility
files were not reported as modified. The assessment covered
`scripts/python/src/buds_tools/`, relevant tests and wrappers, Buds script
documentation, and this repository's README and packaging. Tests were not run.
The path identifies a feature worktree used for this assessment, not a stable
location or a required source for future refreshes.

This is a snapshot, not a claim about later revisions or all utilities in
other languages. Reinspect rather than treating these priorities as permanent.

## Candidates, in current priority order

1. **GitHub pull-request review reader** — strongest candidate.
   `scripts/python/src/buds_tools/gh_pr_review_data.py` collects conversation
   comments, reviews and inline threads, including resolved and outdated
   state, as structured data through `gh`. It bounds calls, validates
   response envelopes and rejects top-level pagination failures. This is
   useful for review workflows across repositories. A standalone command
   in this Python scripts repository is a plausible home; Buds could retain
   its own thin wrapper if needed. Before treating output as complete, address
   the nested thread comment limit: the query requests the first 100 comments
   per thread without checking for or fetching further pages. The current
   interface assumes the current branch's PR and github.com; consider explicit
   selection and other hosts only against actual needs. Preserve read-only
   behavior, safe diagnostics and the output contract deliberately.
2. **Process-group cleanup** — conditional shared primitive.
   `scripts/python/src/buds_tools/process_groups.py` handles signaling a
   dedicated child process group before its leader is reaped, with a Darwin
   zombie-only fallback. Buds uses it in installation and test workflows.
   Reuse becomes compelling when another Python tool has the same process
   lifecycle. Its contract must make ownership of a dedicated group and the
   waitable leader explicit, and account for POSIX and `ps` assumptions.
   A broad public API is not yet justified.
3. **UI dependency installer** — defer generalization.
   `scripts/python/src/buds_tools/setup_ui_tools.py` combines concurrency
   locking, input fingerprinting, bounded process cleanup and atomic stamp
   publication. Its paths, npm invocation, required binaries and stamp are
   Buds-specific. If another project needs the same workflow, compare the
   common mechanics and keep project-specific policy with each consumer.
4. **Air/Hivemind output filter** — keep local for now.
   `scripts/python/src/buds_tools/filter_hivemind.py` filters Air watch and
   exclusion messages while preserving other output and colors. It is small
   and tied to a particular tool combination; a demonstrated second use
   would make its extraction more worthwhile.

## Cross-cutting constraints

Buds' private `buds-tools` project uses Python 3.15+ and standard-library
runtime dependencies; this repository targets Python 3.13+ and distributes
its own commands. Any proposed extraction needs a compatibility and ownership
review, including tests and release policy. Buds' review and UI setup wrappers
invoke the Mise-pinned Python before the Buds Python project environment is
installed; a shared dependency must not silently break that bootstrap
property. The appropriate integration strategy remains a decision for a
future concrete proposal.
