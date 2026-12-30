# Extract reusable utilities from Buds

## Purpose

Periodically assess Python utilities embedded in Buds for potential reuse
outside that codebase, including possible extraction into this Python scripts
repository. Keep the assessment grounded in current source, consumers, tests,
and the distribution and bootstrap needs of both repositories.

## Boundaries

- This context records opportunities; it does not authorize implementation,
  migration, a product branch, or changes to Buds.
- Extraction is justified by an identifiable consumer and a useful ownership
  boundary, not merely by code that could be generalized.
- Preserve dated assessments so that future reviews can identify new or
  removed candidates and changes in priority or constraints.

## Refresh procedure

1. Start with the stable main Buds checkout on this machine at
   `$HOME/src/mikebd/go/buds`, or select another checkout when the assessment
   calls for it. The feature worktree named in the initial assessment may no
   longer exist or reflect the desired branch. Inspect the selected checkout's
   guidance and Python source, tests, launchers, and callers. Record the
   checkout, branch and revision; distinguish uncommitted changes from the
   recorded revision when relevant.
2. Compare candidates with existing tools and consumers in this repository
   and other relevant shared tooling. Identify actual reuse, coupling,
   compatibility, packaging, security, and bootstrap constraints.
3. Add a dated assessment under `analysis/`, comparing it with the previous
   assessment and explaining changes in inventory and priority. Update
   `STATE.md` with the latest assessment and proposed next decision.
4. Seek separate authorization before planning or implementing extraction.
