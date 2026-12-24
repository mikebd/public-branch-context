# WBS: Branch Context support in pull-trunk-branches

## Delivery decisions

- Establish the repository's worktree preparation helper before the dependency
  upgrade, then validate the dependency baseline before implementing the
  feature.
- Deliver all three work packages on `feat/pull-trunk-branches-bc-support` in
  the Python scripts repository. Preserve the existing package identifiers
  and record delivery order through their explicit dependencies.

## Work packages

### WP-003 — Worktree links setup

- Outcome: An executable `scripts/dx/setup-worktree-links.sh` prepares
  secondary Python scripts worktrees by linking the primary worktree's
  `.context` directory, usable as an `ai-agent-launcher --prepare` helper.
- Acceptance: Follow the repository-local adapter pattern in Buds
  `scripts/dx/setup-worktree-links.sh` and reuse the shared `bash-scripts`
  `git/worktree-links.sh` engine, with `MIKEBD_BASH_SCRIPTS_ROOT` support and
  clear diagnostics if the shared checkout is missing. Support `--target`,
  `--dry-run`, and help. Create missing `.context` links, preserve existing
  paths including dangling symlinks, and handle missing sources, repeat runs,
  and primary-worktree targets safely. Document invocation and the local
  developer-workflow dependency. Verify the helper with temporary Git
  worktrees, shell syntax checking, ShellCheck when available, and `make all`.
- Parent: none.
- Depends on: none.
- Status: complete.
- Plans: [001 — Worktree links setup](plans/001-worktree-links-setup.md).
- Scope: Python scripts worktree preparation. The initial link rule is
  `.context`; Python environments remain worktree-local. The shared engine
  provides link mechanics and can be used by the launcher at startup once
  the helper exists.

### WP-001 — Dependency version upgrade

- Outcome: Upgrade existing runtime, development, and build dependencies to
  current compatible stable versions, with consistent dependency declarations
  and lockfile resolution.
- Acceptance: Review available upgrades and select versions compatible with
  the supported Python baseline. Update `pyproject.toml` dependency constraints
  as appropriate and refresh `uv.lock`. Resolve any compatibility issues
  introduced by the upgrades and pass `make all` against the upgraded
  dependencies. Preserve existing command behavior.
- Parent: none.
- Depends on: WP-003.
- Status: complete.
- Plans: [002 — Dependency version upgrade](plans/002-dependency-version-upgrade.md).
- Scope: Dependency maintenance and upgrade-related compatibility changes.

### WP-002 — Branch Context repository update support

- Outcome: `pull-trunk-branches` recognizes BC repository roots and updates
  their checked-out named branches through its existing update workflow,
  including canonical symlink targets and source cleanliness checks.
- Acceptance: Satisfy the feature scope and acceptance criteria in
  [CONTEXT.md](CONTEXT.md), including hidden and sibling BC discovery, permanent
  branch eligibility, deduplicated symlink target updates, global cleanliness
  checks for all source worktrees and targets, and equivalent dry-run behavior.
  Document the selection policy, record the component-scoped architecture
  decision, add regression coverage, and pass `make all`.
- Parent: none.
- Depends on: WP-001.
- Status: complete.
- Plans: [003 — Branch Context repository update support](plans/003-branch-context-repository-update-support.md),
  [004 — Distinguish empty Git markers from broken worktrees](plans/004-distinguish-empty-git-markers.md),
  [005 — Fix CodeRabbit preflight and fetch findings](plans/005-fix-coderabbit-preflight-and-fetch.md).
- Scope: `pull-trunk-branches` feature, supporting tests, and documentation.

## History

- 2026-12-23: Created the WBS with the dependency upgrade as the prerequisite
  for the feature work.
- 2026-12-23: Added WP-003 as the first delivery package and made WP-001 depend
  on it. Existing package identities are preserved.
- 2026-12-23: Completed WP-002 following locked validation and two independent
  review rounds. See [STATE.md](STATE.md) for findings and evidence.
