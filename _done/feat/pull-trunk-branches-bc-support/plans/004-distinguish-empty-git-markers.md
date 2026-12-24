# Distinguish empty Git markers from broken worktrees

## Findings

1. `~/src/mikebd/.git` is an empty directory. Git reports `not a git repository`. Discovery should skip this marker and continue scanning its children.
2. `~/src/mikebd/system-engineering-context/.git` points to missing linked-worktree metadata. Git reports `gitfile does not point to a valid repository`. Keep this failure blocking and show Git’s diagnostic.

## Changes

- Skip a `.git` marker only when it is an actual directory and can be confirmed empty. Treat unreadable markers and invalid repository metadata as blocking errors.
- Include Git’s diagnostic when root validation fails. Keep exact root validation and apply the same rules to dry-run and real updates.
- Clarify the README and ADR 0001. Capture the approved follow-up as `plans/004-distinguish-empty-git-markers.md`.

## Validation

- Verify that an empty `.git` marker allows discovery of nested repositories.
- Verify that a dangling worktree pointer reports the Git error and blocks all remote operations.
- Run `make all` with locked Python 3.13 dependencies. Repeat the broad-scan preflight and verify that the empty-marker error disappears, the broken-worktree error is actionable, and the dirty Buds target still blocks updates.

## Original prompt

### User prompt

```
error 2 is expected, consider errors 1 & 3:

❯ cd ~/src/mikebd
❯ checkout="$HOME/src/mikebd/py/scripts-pull-trunk-branches-bc-support"
❯ uv run --locked --project "$checkout" pull-trunk-branches --help
usage: pull-trunk-branches [-h] [--dry-run] [ROOT ...]

Refresh common trunk branches in local Git worktrees and any named branch in Branch Context
repositories (.context or *-context). Branch Context symlink targets and enclosing source
worktrees must be clean.

positional arguments:
  ROOT

options:
  -h, --help  show this help message and exit
  --dry-run   inspect live remote tips without modifying selected repositories
❯ uv run --locked --project "$checkout" pull-trunk-branches --dry-run
error: /home/mikebd/src/mikebd: unable to validate Git repository root
error: /home/mikebd/src/mikebd/go/buds/.context: worktree has local changes
error: /home/mikebd/src/mikebd/system-engineering-context: unable to validate Git repository root
```
