# Code Review — Mopidy-InternetArchive 4.0.2

**Date:** 2026-12-25
**Reviewed:** `develop` at `4b74803` ("Prepare v4.0.2.", not yet tagged) plus this
review commit; `__version__` 4.0.2.

**CI status:** All default `tox` environments pass locally on CPython 3.13.12 (`py`:
74 passed, also on 3.14.4) with Mopidy 4.0.5, requests 2.34.2, cachetools 8.0.5 and
uritools 7.0.3; not run locally on 3.15. GitHub Actions is green on 3.13, 3.14 and
3.15 for `4b74803`; not run yet for this review commit. `master` (`36b9850`) fails since
2026-12-20 in the `pip install` step of its old workflow, which `develop` has replaced.
`tox -e pyright` fails with 73 errors (Code #2). **Coverage:** 82 % with branches;
`library.py`, `translator.py` and `playback.py` are at 95–100 %, but `backend.py` (37 %)
and `client.py` (38 %) are never exercised, since all provider tests use a mock client.

## Code — Potential Issues

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | Low | `library.py` `search` | Results are converted outside the `try` (lines 121–124), so a single malformed document (no `identifier`: `KeyError`; empty `title` list: `IndexError`) raises out of `search()` and loses all other results. Probed with a mock client; not observed on the live API. |
| 2 | Low | whole package, `tests/` | pyright `standard` reports 73 errors: Mopidy 4's typed models (`Uri`, `ReleaseDate`, `DurationMs`, `tuple` search results, hashable `Artist`) reject plain values, `self.backend.client` is unknown on `backend.Backend`, `re.match()` results are not checked for `None`, and `conftest.py` reaches the submodules through the `ext` alias, which pyright does not resolve. Blocks adding `pyright` to the envlist. |

## Tests — Gaps

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | `InternetArchiveClient` and `InternetArchiveBackend` have no tests: caching, `SearchError` for empty responses, `LookupError` for `error` results, proxy and user agent setup are unverified. |
| 2 | Low | The `get_images()` error path (lines 66–67) is untested; `tests/test_errors.py` covers only `browse()`, `lookup()` and `search()`. |
| 3 | Info | Two `DeprecationWarning`s come from `mopidy.types` at import time, not from this package. |
