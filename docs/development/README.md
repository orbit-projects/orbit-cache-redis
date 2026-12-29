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

The default test suite skips the Redis lock and OAuth adapter modules when their separate capability packages are not installed. Add the optional capability dependencies to the development environment to include those modules. Lock and OAuth transaction-store tests include deterministic fake-client cases and opt-in real Redis server integrations enabled by `ORBIT_TEST_REDIS_URL`.

## Contribution expectations

Unit tests use fake clients for deterministic Redis operation and failure cases. The opt-in live
Redis checks exercise actual commands and Lua scripts, but do not establish behavior under network
failure, failover, or production deployment configuration.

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
tests check cache bytes, TTL, delete, connection shutdown, lease exclusion and fencing order, and
OAuth transaction binding and single-use consumption against the configured Redis server. They do
not establish failover, Sentinel/cluster, lease fencing under rollback, or circuit-breaker
multi-worker behavior. Record which optional extras and combinations were installed and exercised,
and keep credentials and URL values out of logs and artifacts.
