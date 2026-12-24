# WP-002 — Branch Context repository update support

## Summary

Complete the final work package by extending `pull-trunk-branches` to discover and update Branch Context repositories, including those accessed through worktree symlinks.

Use commit `0910e2e` as the validated dependency baseline. Capture the approved plan as `plans/003-branch-context-repository-update-support.md` and associate it with WP-002.

## Implementation

### Repository discovery and selection

- Recognize validated Git worktree roots named `.context` or ending in `-context`, including hidden, nested and sibling repositories.
- Recognize directory symlinks when either the link name or its canonical repository target name matches the BC naming convention.
- Resolve relative and chained symlinks, including targets outside the supplied search roots. Deduplicate repository updates by canonical path.
- Require exact Git repository-root validation. Skip missing paths, dangling links and nonrepository targets. Report apparent Git repositories that cannot be validated as blocking errors.
- Preserve recursive discovery of ordinary repositories and exclusion of ordinary directory symlinks.
- Make every checked-out named branch of a BC repository eligible. Retain the existing trunk branch allowlist for ordinary repositories. Detached HEADs remain ineligible for updates.
- Preserve the existing `discover_repositories()` interface while retaining the additional classification and source-worktree information internally.

### Global cleanliness gate

- Identify the nearest enclosing Git worktree for every discovered BC symlink, including worktrees outside the supplied search roots.
- Check each distinct selected repository, BC target and source worktree for cleanliness, including untracked files. Source worktrees participate regardless of branch eligibility.
- Include repository validation and status inspection failures in the existing global gate. Report errors and exit unsuccessfully before any remote inspection, fetch or pull.
- Suppress optional Git index writes during status inspection.
- Retain the existing remote-selection algorithm, serial integration, Git pull configuration and abbreviated SHA-range output.
- Apply identical discovery, selection, deduplication and preflight rules to `--dry-run`, retaining its isolated temporary Git repository.

### Documentation

- Update the command's README section and CLI help.
- Establish `docs/pull-trunk-branches/adr/` using the existing component-scoped ADR conventions. Record the permanent-branch selection, symlink and cleanliness policies in ADR 0001, after verifying numbering across registered worktrees.
- Add a `v0.1.7` Draft changelog entry describing the externally visible behavior.

## Validation

Add regression coverage for:

- Hidden and sibling BC repositories on trunk and non-trunk branches.
- Ordinary trunk and feature-branch eligibility.
- Both approved symlink recognition cases, chained links, overlapping search roots, external targets and canonical deduplication.
- Explicitly supplied symlinks and source worktrees outside the search root.
- Invalid targets, detached HEADs and uninspectable Git metadata.
- Dirty BC targets and dirty source worktrees, including untracked changes on otherwise ineligible branches.
- Global rejection before any remote operation.
- Successful real updates and equivalent dry-run results using temporary Git repositories, with verification that dry-run preserves repository state.

Run `make all` against the locked Python 3.13 dependency baseline and verify the final diff.

## Independent review and completion

Finish with the `junie-review` skill using a fresh dedicated Gemini Helium session at High effort.

- Review the implementation against the captured plan.
- Independently verify findings, correct material issues and rerun validation.
- Use up to three review rounds, as warranted.
- Record findings, dispositions, validation results, session ID and estimated credit usage in `STATE.md`.
- Mark WP-002 complete when its acceptance criteria and requested review are satisfied.

