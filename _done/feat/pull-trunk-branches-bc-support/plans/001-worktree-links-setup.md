# WP-003 — Worktree links setup

## Implementation

- Capture the approved plan as `plans/001-worktree-links-setup.md`.
- Add `scripts/dx/shared-bash.sh` for shared-checkout resolution and diagnostics.
- Add executable `scripts/dx/setup-worktree-links.sh`, using the shared `git/worktree-links.sh` engine.
- Configure `.context` as the sole link rule.
- Support `--target`, `--dry-run`, and help.
- Document invocation, launcher integration, and the local development dependency.

## Validation

- Test shared-checkout resolution, temporary Git worktrees, dry-run, idempotency, missing sources, and preservation of existing paths.
- Run Bash syntax checks, ShellCheck, the local integration test, and `UV_LOCKED=1 make all`.

## Independent review

- Run `junie-review` against the implementation and captured plan.
- Independently verify findings, resolve confirmed issues, and repeat validation.
- Conduct follow-up reviews as warranted, within the skill's three-round limit.
- Report findings, dispositions, session ID, and estimated credit usage.

## Completion

Mark WP-003 complete once validation and review are satisfactory.

## Original prompt

The initiating Plan Mode exchange is unavailable in this session. The approved
plan was supplied as an attachment with the following implementation request.

### User prompt

```
Read the approved plan at /home/mikebd/.codex/attachments/72b9e604-9eef-4ed9-b76b-b646ad83e5eb/approved-plan.md and implement it.
```

## Lifecycle

- 2026-12-23: Implementation started from the approved attachment.
- 2026-12-23: Implementation complete. Validation passed and independent
  review verified the fixes in round two. WP-003 marked complete. See
  [STATE.md](../STATE.md) for validation and review evidence.
- 2026-12-23: Round three verified the user-requested alignment with the Buds
  shared sourcing pattern. No remaining material findings. See
  [STATE.md](../STATE.md) for validation and review evidence.
