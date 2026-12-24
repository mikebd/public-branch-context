# State

## Status

Done. All three work packages are complete. The feature is validated and
independently reviewed, and v0.1.7 is locked on the feature branch.

## 2026-12-23

- Inspected `src/repo/pull_trunk_branches.py` and the installed command.
  Repository discovery uses `os.walk` with `followlinks=False`, excludes
  `.git` directories, and recognizes nested Git clones and linked worktrees.
  Hidden `.context` directories are already discoverable.
- Branch selection accepts only `dev`, `develop`, `development`, `main`,
  `master`, and `release/next`. BC-specific branches such as
  `py-scripts-context` are therefore skipped.
- Verified that scanning the Buds repository with the installed discovery
  function finds its `.context` repository and that its checked-out `main`
  branch is currently eligible. This was a local discovery and selection
  check without remote inspection or updates.
- Agreed to recognize BC root patterns and include their checked-out
  branches. For symlinks, update only the resolved target once and require
  all source worktrees as well as the target repository to be clean before
  processing any updates.
- Created [WBS.md](WBS.md) with a dependency version upgrade as WP-001 and
  the feature as its dependent WP-002.
- Reviewed the Buds `scripts/dx/setup-worktree-links.sh`, its shared Bash
  resolver and local tests. Added WP-003 to deliver an equivalent thin
  repository-specific adapter for Python scripts, using the existing shared
  `git/worktree-links.sh` engine. The initial rule links `.context` from the
  primary worktree.
- Next: plan WP-003 on `feat/pull-trunk-branches-bc-support`, followed by
  the dependency upgrade and feature delivery in WBS dependency order.
- Created the feature worktree at
  `$HOME/src/mikebd/py/scripts-pull-trunk-branches-bc-support` from `main`
  and the unpinned launcher `codex-scripts-pull-trunk-branches-bc-support`.
  The launcher records `scripts/dx/setup-worktree-links.sh` as its
  preparation helper for use once WP-003 delivers it. Linked `.context`
  manually for initial access and verified that the launcher resolves the
  BC target and worktree-specific Git metadata as writable directories.
- Completed WP-003 using the captured [approved plan](plans/001-worktree-links-setup.md).
  Added the executable preparation helper, shared-checkout resolver, local
  integration test, and README documentation. The `.context` rule delegates
  to the existing shared engine. The real worktree dry run skipped its
  existing context link.
- Validation passed after review fixes: Bash syntax, ShellCheck, temporary
  Git worktree integration test (including inherited `CDPATH`), executable
  permissions, and Git whitespace checks. Full locked validation passed
  with `env -u CODEX_HOME -u USE_RTK -u RUST_LOG UV_LOCKED=1 make all`
  (Ruff, Pyright, 216 pytest tests). Initial failures were caused by inherited
  launcher environment overrides in existing tests and a sandbox cache
  restriction. The validation subprocess used the isolated environment and
  access to the normal uv cache.
- Independent Junie review (Gemini Helium, High effort), two rounds, session
  `session-261223-133016-189p`, estimated total 0.340966 JetBrains AI credits.
  F-001 (medium): fixed `CDPATH` interference for relative script and target
  paths. F-002 (low): fixed help handling with options before help and without
  a shared checkout. Added regression tests and missing-engine coverage.
  Generic error usage remains delegated to the engine. Dangling primary
  source symlinks follow existing engine semantics. Dismissed minor additional
  assertion suggestions as non-consequential. Round two verified both fixes
  and reported no worthwhile remaining findings. Junie reviewed the captured
  plan and external shared engine read-only; Codex independently ran all
  validation and checked the attachment and Buds reference adapter.
- Follow-up at the user's direction: aligned the resolver with the Buds
  two-function shared Bash adapter pattern, retained the readability checks
  and documented the `CDPATH` guard. The setup helper now uses the shared
  sourcing function. Added a direct relative-checkout resolver and sourcing
  regression case under `CDPATH=.`. Bash syntax, ShellCheck, integration
  tests, whitespace checks and the full isolated locked `make all` (216 tests)
  passed again. This follow-up occurred after the two completed Junie rounds.
- Completed requested Junie round three in the same session
  `session-261223-133016-189p`. Verified that the restored source helper and
  direct relative-override regression test introduce no material regressions.
  F-001 and F-002 remain resolved. Dismissed notes on hypothetical future
  sourcing arguments and additional help-output assertions as low value for
  the current callers. Total estimated review usage across three rounds was
  0.485359 JetBrains AI credits (round three increment 0.144393). No product
  changes were needed after this review.
- Committed and pushed WP-003 as `a9953b08148bd6ecec0bcdc2740ee7a8a2a3c241`
  (`feat(dx): add worktree link preparation helper`) on
  `feat/pull-trunk-branches-bc-support`. The upstream matches the local
  commit and the product worktree is clean. WP-001 is the next planned
  package in dependency order.
- Completed WP-001 under [approved plan 002](plans/002-dependency-version-upgrade.md).
  Updated `pyproject.toml` and `uv.lock` to the approved targets. All 19 locked
  version changes and 11 declared minimums match the plan. The 28-package set
  and package sources remain consistent. `pytest-xdist` now depends on `pluggy`
  and `virtualenv` now depends on `packaging`, both existing graph members.
- Validation on CPython 3.13.11: `uv lock --check`, `uv sync --locked --python 3.13`,
  installed-version verification, pre-commit configuration check, `make all`
  (Ruff, Pyright zero errors, 216 tests), `make test-parallel` with two workers
  (216 tests), and `make release-check` all passed. Validation ran with
  `UV_LOCKED=1`, `UV_PYTHON=3.13`, `PYTEST_XDIST_AUTO_NUM_WORKERS=2`, inherited
  launcher overrides removed, and a temporary absolute `UV_BUILD_CONSTRAINT`
  containing `setuptools==84.2.1`. Verified the built wheel's generator,
  version 0.1.6, Python requirement >=3.13, sole runtime dependency
  `shtab>=1.14.2`, four console entry points, pure-Python tag, and the updated
  sdist manifest. Git-tagged clean-install smoke test and whitespace check passed.
- Independent Junie review (Gemini Helium, High effort), one round, session
  `session-261223-150024-m287`, estimated 0.542363 JetBrains AI credits.
  Junie confirmed the manifest, package versions, dependency graph and release
  helper compatibility. F-001 (low) noted the lockfile revision 3 to 5 change.
  Verified the revision is generated by uv 0.14.0. The schema version remains 1.
  Per [uv lockfile versioning](https://docs.astral.sh/uv/concepts/resolution/#lockfile-versioning),
  older uv releases supporting schema 1 can read and install newer revisions,
  while modifying a newer revision may require upgrading uv. Recorded the tool
  version as suggested and dismissed the proposed minimum-version change as
  unnecessary for this package. No product correction was needed. Junie was
  read-only and did not run validation or independently check registry hashes;
  Codex verified the lock against the approved targets, actual locked install,
  package sources and artifacts.
- Committed and pushed WP-001 as `0910e2eaa69686e95e2ee1c96ab32980c4ce8518`
  (`chore(deps): upgrade Python dependencies`) on
  `feat/pull-trunk-branches-bc-support`. Verified local and upstream commits
  match and the product worktree is clean. WP-002 can proceed on this baseline.
- Implemented WP-002 against commit `0910e2e` under the captured
  [approved plan 003](plans/003-branch-context-repository-update-support.md).
  The plan was supplied as an approved attachment and captured verbatim.
  The original planning conversation was unavailable in this session.
  Discovery now recognizes exact Branch Context Git roots and canonical
  symlink targets, retains the nearest source worktree, deduplicates updates,
  and selects any named Branch Context branch. Both execution modes share a
  global gate covering all selected repositories, Branch Context targets and
  discovered source worktrees. Status inspection suppresses optional index
  writes. The existing remote selection and serial integration workflow is
  retained.
- Documented command behavior in README and CLI help, added
  `docs/pull-trunk-branches/adr/0001-refresh-permanent-branch-context-branches.md`,
  its scoped guide and index, and a v0.1.7 Draft changelog entry. Verified
  numbering across both registered non-bare worktrees before allocating
  0001; neither had a scoped record.
- Initial locked Python 3.13.11 validation passed Ruff, Pyright and 229 tests.
  Junie independent review (Gemini Helium, High effort) round one identified
  F-001 (medium), an ordinary explicit symlink discovery regression;
  F-002 (low), silently skipped inaccessible walked Branch Context links;
  F-003 (low), an unhandled source-parent resolution failure; and
  F-004 (low), a prior diagnostic overwritten by status failure. Verified
  and corrected all four, with focused regressions. Explicit ordinary
  symlinks preserve prior recursive discovery. BC-named symlinks in both
  directory and file listings are inspected, source-parent resolution errors
  enter the gate, and the first failure diagnostic is retained.
- Independently reproduced Git status returning exit 0 with an unreadable
  untracked-directory warning and no status output. Updated preflight to
  reject status stderr and added an actual permission-denied regression case
  for an external feature-branch source. Added a real nested linked-worktree
  test confirming that the nearest enclosing source is checked. Verified the
  dry-run index and object-store bytes, refs, reflog, FETCH_HEAD and worktree
  state remain unchanged in temporary Git repository tests.
- Final validation passed on CPython 3.13.11 with
  `env -u CODEX_HOME -u USE_RTK -u RUST_LOG UV_LOCKED=1 UV_PYTHON=3.13 make all`:
  Ruff clean, Pyright zero errors, 235 pytest tests passed with no skips.
  CLI help, tracked Git whitespace checks, new ADR whitespace checks,
  baseline HEAD and focused diff were verified.
- Independent Junie review, two rounds, dedicated session
  `session-261223-152202-uhvw`, estimated total 0.545996 JetBrains AI credits
  (round one 0.328615). Round two verified all four fixes and the additional
  hardening; no worthwhile material findings remained. Retained the
  conservative status-stderr gate after Junie's non-blocking note that
  unrelated stderr (such as user-enabled GIT_TRACE) also blocks updates;
  its diagnostic exposes the cause. Junie reviewed the captured plan and
  changed files read-only; its diff output was truncated in round two and
  verified against the full current files. Codex ran validation and checked
  registered worktrees independently. No product fixes were needed after
  round two. WP-002 acceptance and review are complete.
- Committed the feature as `53765c1` and locked v0.1.7 as `6384fb3`.
  The release helper passed `make release-check`, including the source and
  wheel builds and the Git-tagged install smoke test. Both commits are on
  the remote feature branch. Moved this Branch Context to the done lane at
  the user's request.
- Completed the [approved preflight follow-up](plans/004-distinguish-empty-git-markers.md).
  Discovery now skips empty Git marker directories and reports Git's
  diagnostics for invalid repositories. Locked Python 3.13.11 `make all`
  passed Ruff, Pyright and all 240 tests. A broad preflight from the source
  checkout directory omitted the empty-marker error, reported the stale
  linked-worktree pointer and retained the dirty Buds target error. The
  edited feature worktree and its Branch Context also registered as dirty.
  The preflight probe intercepted Git commands before any remote operation.
- Junie independently reviewed the preflight follow-up against plan 004 in
  one Gemini Helium High-effort round, session `session-261223-224134-1d0w`,
  estimated at 0.238549 JetBrains AI credits. F-001 (low) identified missing
  regression coverage for a Git marker symlink to an empty directory. Added
  a test confirming that this layout still blocks preflight. F-002 (nit)
  identified a stale comment about enclosing worktree discovery. Clarified
  that search skips empty marker directories. Junie found no behavioral
  defects. The test and comment were adjusted after the review and verified
  locally with locked Python 3.13.11 `make all` (Ruff, Pyright, 241 tests).
- Started the [approved CodeRabbit follow-up](plans/005-fix-coderabbit-preflight-and-fetch.md)
  for WP-002 at product commit `951f97b`.
- Implemented both CodeRabbit fixes. Discovery now warns when an incidental
  directory cannot be inspected and no Git marker is visible. Search roots,
  apparent repositories, required worktrees, and other unexpected scan errors
  retain the global gate. Updated the README and ADR 0001 Decision section.
- Dry-run and real updates now use the full branch ref and require an exact
  remote advertisement. A disposable remote reproduced Git matching a tag
  whose name ends in the full branch ref. Added coverage for the absent branch
  and for a branch deleted between lookup and fetch. The latter defect could
  integrate a distinct tag commit in real mode, so a fetched tip that differs
  from the initial advertisement is now used only when a fresh lookup confirms
  it as the exact branch tip. The stable-tip path needs no additional lookup.
- Final locked Python 3.13.11 `make all` passed with clean Ruff, zero Pyright
  errors, and 251 pytest tests. The disposable repositories verified equivalent
  branch selection in dry-run and real mode, dry-run state preservation, and
  rejection of an unverified fetched tip. Permission tests exercised the
  warning, blocking, and unsearchable-entry paths under real permissions.
  Product and Branch Context whitespace checks passed.
- Junie independently reviewed plan 005 over three rounds with Gemini Helium
  at High effort in session `session-261223-225906-rr84` for an estimated total
  of 0.674937 JetBrains AI credits. Round one reported no material findings.
  Round two confirmed the exact-advertisement fix and identified the fetch
  race as an edge case. Rated it low after reproducing the wrong-tip update,
  fixed it, and added regression coverage. Round three verified the fix and
  found no remaining material issues. Dismissed optional mocked-stat,
  invalid-marker, and isolated fetch-rejection tests because existing tests
  exercise the relevant behavior and the reproduced regression. Junie reviewed
  the complete inline patch and source after an aggregated diff truncation in
  round one, and verified per-file diffs in subsequent rounds. Validation was
  run locally outside Junie. The reviewed patch is local and uncommitted.
