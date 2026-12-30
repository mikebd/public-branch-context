# State

## Current status

Deferred as of 2026-12-30. The initial read-only assessment identifies the
GitHub pull-request review reader as the strongest candidate. Process-group
cleanup is promising when another consumer exists; the UI dependency
installer and Air output filter currently have weaker extraction cases.

See [the initial assessment](analysis/2026-12-30-python-utilities.md) for
evidence, limitations, and suggested priorities. No extraction or
implementation is approved.

## When to refresh

Reassess when Buds adds or materially changes Python utilities, another
repository needs one of these capabilities, or distribution, Python-version,
or bootstrap requirements change. A future refresh may also be requested
without an activation trigger.

The next decision is whether a current consumer justifies extracting a
specific capability and where it should be owned and distributed.
