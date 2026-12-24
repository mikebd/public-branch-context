## Fix both CodeRabbit findings on PR #7

Use local commit `951f97b` as the baseline. Capture the approved plan as `plans/005-fix-coderabbit-preflight-and-fetch.md` and link it to WP-002 in Branch Context.

### Changes

- **Fetch the checked-out branch by its full ref.** Use `refs/heads/<branch>` for remote existence checks, real fetches, and dry-run fetches into the scratch repository. This prevents a same-named tag from supplying the commit that gets pulled. [CodeRabbit finding](https://github.com/mikebd/py-scripts/pull/7#pullrequestreview-6490429218)
- **Warn on permission failures in incidental directories.** Use the directory listing to identify `.git` markers where listing succeeds. Where a directory cannot be listed, probe for a visible `.git` marker and reuse existing validation when one is found. Print a warning and continue when an incidental path is inaccessible and there is no evidence of a repository. Keep permission failures blocking for search roots, apparent repositories, and required worktrees. Preserve blocking behavior for other unexpected scan errors. [CodeRabbit thread](https://github.com/mikebd/py-scripts/pull/7#discussion_r5041569797)
- Document the warning and blocking rules in the README and fold them directly into ADR 0001’s Decision section.

### Validation

- Use a disposable remote with a branch and tag that share a name and point to different commits. Verify that dry-run previews the branch tip without changing local state and that a real run advances to that same tip.
- Verify that an unreadable incidental sibling warns while a clean repository reaches processing. Verify that supplying the unreadable path as a root, or finding an accessible `.git` marker inside an unlistable worktree, blocks processing. Cover a readable directory whose entries cannot be inspected so permission failures produce diagnostics instead of a traceback.
- Run `make all` against the locked Python 3.13 environment and check the final diff.

### Independent review

Run a fresh `junie-review` session with Gemini Helium at High effort against plan 005. Verify each finding, fix confirmed issues within scope, and rerun validation. Use up to three rounds as warranted. Record the findings, dispositions, session ID, and estimated credits in Branch Context. Keep the resulting patch local for review.

## Original prompt

### User prompt

The original planning prompt was unavailable in this session. The user supplied
the approved plan as an attachment and requested implementation.
