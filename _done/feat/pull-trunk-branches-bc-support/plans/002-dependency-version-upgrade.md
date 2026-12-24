# WP-001 — Dependency version upgrade

## Summary

Upgrade the existing runtime, development and build dependencies to the stable versions resolved on December 23, 2026. Establish a validated Python 3.13+ baseline for WP-002.

Capture the approved plan as `plans/002-dependency-version-upgrade.md` and associate it with WP-001.

## Target versions

All selected versions resolve successfully together against Python 3.13+. Raise the declared minimum versions to match the selected baseline, retaining the existing `>=` dependency declaration convention.

| Dependency | Current minimum | Current lock | Target | Justification |
|---|---:|---:|---:|---|
| setuptools | 77 | Build-only | **84.2.1** | Latest stable build backend. Exact-version source and wheel builds succeeded. [Release](https://pypi.org/project/setuptools/84.2.1/) |
| shtab | 1.11.0 | 1.12.1 | **1.14.2** | Bash and PowerShell completion fixes. All five supported shells remain available. [Release notes](https://github.com/tqdm/shtab/releases/tag/v1.14.2) |
| pre-commit | 4.5.1 | 4.6.2 | **4.7.0** | Latest stable release. Existing hook configuration validated successfully. [Release](https://pypi.org/project/pre-commit/4.7.0/) |
| pyright | 1.1.408 | 1.1.414 | **1.1.414** | Already at the latest stable release. Align the declared minimum with the validated version. [Release](https://pypi.org/project/pyright/1.1.414/) |
| pytest | 9.0.2 | 9.1.1 | **9.2.0** | Latest stable release. All existing tests pass with the upgraded plugin stack. [Changelog](https://docs.pytest.org/en/stable/changelog.html#pytest-9-2-0-2026-10-27) |
| pytest-cov | 7.0.0 | 7.1.0 | **7.1.0** | Already current and compatible with coverage 7.18.0. [Release](https://pypi.org/project/pytest-cov/7.1.0/) |
| pytest-mock | 3.15.1 | 3.16.0 | **3.17.0** | Latest stable release, successfully tested with pytest 9.2.0. [Release](https://pypi.org/project/pytest-mock/3.17.0/) |
| pytest-randomly | 4.0.1 | 5.0.0 | **5.1.0** | Latest stable release. Randomized test execution passed. [Release](https://pypi.org/project/pytest-randomly/5.1.0/) |
| pytest-timeout | 2.4.0 | 2.4.0 | **2.4.0** | Existing version is current and compatible. [Release](https://pypi.org/project/pytest-timeout/2.4.0/) |
| pytest-xdist | 3.8.0 | 3.8.0 | **3.9.0** | Latest stable release. All 216 tests passed across two workers. [Release](https://pypi.org/project/pytest-xdist/3.9.0/) |
| ruff | 0.14.10 | 0.16.9 | **0.17.8** | Latest stable release. Existing Python target and rule configuration pass directly. [Release](https://pypi.org/project/ruff/0.17.8/) |

### Transitive dependencies

The live `uv` resolver independently selected these twelve compatible upgrades.

| Dependency | Current | Target |
|---|---:|---:|
| coverage | 7.16.2 | 7.18.0 |
| distlib | 0.4.3 | 0.4.5 |
| filelock | 4.0.4 | 4.7.0 |
| iniconfig | 2.3.0 | 2.3.1 |
| nodeenv | 1.11.0 | 1.12.0 |
| packaging | 26.3 | 26.4 |
| platformdirs | 4.12.0 | 4.16.0 |
| pluggy | 1.6.0 | 1.7.0 |
| pygments | 2.21.0 | 2.21.1 |
| python-discovery | 1.6.1 | 1.9.16 |
| pyyaml | 6.0.3 | 6.0.5 |
| virtualenv | 21.13.0 | 21.19.0 |

These maintain the resolved pytest, pre-commit and Pyright dependency graph. Transitive versions remain managed through `uv.lock`.

## Implementation

- Update `pyproject.toml` with the approved direct dependency minimums.
- Regenerate `uv.lock` using explicit `--upgrade-package NAME==VERSION` arguments for the nineteen resolved version changes. This exact resolution has already been verified through a dry run. [uv locking documentation](https://docs.astral.sh/uv/concepts/projects/sync/#upgrading-locked-package-versions)
- Verify the resulting lock contains the selected versions and retains the existing 28-package dependency graph.
- Maintain the Python 3.13+ requirement, existing CLI contracts and distribution policy.
- Address any compatibility issues discovered during post-upgrade validation.

## Validation

**Planning evidence already obtained** using an isolated environment containing the selected dependency versions.

| Check | Result |
|---|---|
| Universal dependency resolution | Passed |
| Ruff | Passed |
| Pyright | Passed |
| Pre-commit configuration | Passed |
| Serial pytest | 216 passed |
| Parallel pytest, two workers | 216 passed |
| Setuptools 84.2.1 source and wheel builds | Passed |

After implementation:

1. Run `uv lock --check` and `uv sync --locked --python 3.13`. Verify the installed versions.
2. Run `UV_LOCKED=1 make all` with inherited launcher environment overrides removed.
3. Run `make test-parallel` with two workers and validate the pre-commit configuration.
4. Run `make release-check` using a temporary build constraint selecting exactly setuptools 84.2.1. Verify wheel metadata, entry points and the clean-install smoke test.
5. Review the final manifest and lockfile diff for unintended dependency changes.

## Independent review and completion

Finish with **`junie-review`**, using a dedicated Gemini Helium High review session against the captured WP-001 plan and implementation.

Independently verify findings, fix worthwhile issues, repeat validation and conduct follow-up reviews as warranted within the three-round limit.

Record findings, dispositions, session ID and estimated credit usage in Branch Context. Mark WP-001 complete when validation and review are satisfactory.

## Original prompt

### Agent response

```
Committed and pushed `a9953b0` — `feat(dx): add worktree link preparation helper`.

The product worktree is clean and matches its upstream. Branch Context records the delivery commit locally.

**Recommended next — WP-001, Dependency version upgrade.**

Upgrade compatible dependencies, refresh `uv.lock`, and pass `make all`. This establishes a validated baseline before implementing WP-002.
```

### User prompt

```
WP-001, resolve and justify target versions in the plan, end with junie-review
```

## Lifecycle

- 2026-12-23: Implementation approved and started.
- 2026-12-23: Implementation and validation complete. Junie review completed
  with one low-severity note on the generated lockfile revision, disposition
  and validation evidence recorded in [STATE.md](../STATE.md). WP-001 complete.
