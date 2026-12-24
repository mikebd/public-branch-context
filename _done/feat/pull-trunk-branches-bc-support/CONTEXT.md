# Branch Context support in pull-trunk-branches

## Goal

Extend `pull-trunk-branches` to keep local Branch Context repositories up to
date by treating their checked-out branches as permanent branches eligible
for the existing update workflow.

## Scope and decisions

- Establish `scripts/dx/setup-worktree-links.sh` as a repository-local
  preparation helper using the shared worktree-link engine, following the Buds
  DX adapter pattern. Link `.context` from the primary worktree into secondary
  worktrees when missing.
- Upgrade the repository's existing dependency versions and validate the
  resulting baseline before beginning the feature work. Delivery sequencing
  is recorded in [WBS.md](WBS.md).
- Recognize validated Git repository roots named `.context` or ending in
  `-context`, including hidden, nested, and sibling repositories under the
  supplied search roots.
- Select the current named branch of a recognized BC repository regardless
  of branch name. Preserve the existing trunk branch selection for ordinary
  repositories.
- Resolve symlinks identifying BC roots to their canonical repository targets.
  Apply the BC update at the target and process each distinct target exactly
  once, even when discovered directly and through multiple symlinks.
- Require every Git worktree containing a discovered source symlink and the
  target BC repository to be clean, including untracked files. Source
  worktrees participate in cleanliness checks even when their checked-out
  branches are ineligible for updates themselves.
- Include all required source and target checks in the existing global
  preflight gate. Abort before any remote inspection, fetch, or pull if a
  required worktree is dirty or cannot be inspected.
- Preserve the existing remote selection, serial integration, and isolated
  dry-run behavior. Ordinary symlinked directories remain excluded from
  recursive discovery.
- Document the behavior in the command documentation and record the durable
  selection and symlink policy in a component-scoped architecture decision
  record.

## Acceptance criteria

- A hidden `.context` repository on `main` and a BC repository on a branch
  such as `py-scripts-context` are both discovered and eligible for updates.
- An ordinary non-trunk feature branch remains ineligible.
- Multiple BC symlinks pointing to the same repository produce one update
  at the canonical target, with all source worktrees checked for cleanliness.
- A dirty BC target or any dirty source worktree, including a feature-branch
  source, prevents all updates.
- Dry-run uses the same discovery, selection, deduplication and preflight
  rules while preserving the selected repositories' Git and worktree state.
- Regression tests exercise repository discovery, branch selection, symlink
  handling, and the global cleanliness gate. `make all` passes.
