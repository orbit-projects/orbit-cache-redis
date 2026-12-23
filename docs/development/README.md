# Orbit Cache Redis: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
pip-audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

The default test suite skips the Redis lock and OAuth adapter modules when their separate capability packages are not installed. To run those tests from a source checkout, install the sibling packages first (for example, `python -m pip install -e ../orbit-lock -e ../orbit-auth -e ../orbit-auth-oauth2`) and install this package with the matching `[lock]` and `[oauth2]` extras. These modules use fakes and do not require a live Redis service.

## Contribution expectations

The current local quality matrix passes on CPython 3.11, 3.12, 3.13, and 3.14. Redis and its lock
and OAuth capability adapters were installed together; unit tests use fake clients and the opt-in
live Redis test was skipped with `ORBIT_REDIS_URL` unset. Ruff lint and format checks, strict mypy,
and wheel/sdist builds pass on each interpreter. The run covered no hosted CI or live Redis service.

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.

## Release readiness

Before publication, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
Inspect the wheel and source distribution for the direct adapter, optional Core/lock/OAuth2/
resilience extras, license, typing marker, and their dependency boundaries. Verify clean installation
for supported CPython 3.11–3.14. Keep Core, lock, OAuth2, and resilience dependencies optional so
direct `RedisCache` use does not install unrelated capabilities.

Review cache behavior against the README. Confirm lazy connection, bounded pool and socket/connect
timeouts, byte values, whole-second TTL limits, `None` cache misses, delete results, sanitized
configuration/operation failures, unchanged cancellation, and close behavior with in-flight
commands. Keep standalone `redis://`, `rediss://`, and `unix://` support distinct from unsupported
Sentinel/cluster topologies. Verify the Core plugin owns and closes only the cache it registers and
that its connection check sends only PING.

For optional Redis locks, verify non-blocking acquisition, lease expiry, Lua compare-and-set
renewal/release, persistent fencing counter assumptions, and explicit caller/storage enforcement of
fencing tokens. Preserve warnings that failover, rollback, eviction, or counter deletion can repeat
tokens; the adapter does not provide consensus or failover-safe fencing. For shared circuit state,
check borrowed-client ownership, stable circuit naming, half-open lease bounds, fail-closed state
store errors, and side-effect ambiguity when outcome persistence fails.

Separate fake-client and hosted CI evidence from live Redis integration evidence. The opt-in live
test should name Redis version/topology and check bytes, TTL, delete, and connection shutdown; it
does not establish failover, Sentinel/cluster, lease fencing under rollback, or circuit-breaker
multi-worker behavior. Record which optional extras and combinations were installed and exercised,
and keep credentials and URL values out of logs and artifacts.
