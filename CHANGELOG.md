# Changelog

All notable changes to `orbit-cache-redis` are recorded here.

## Unreleased

- Remove stale local test, lint, type-check, and build results from the development guide.
- Replace unavailable public PyPI install examples with editable Orbit workspace commands, including
  the local dependencies required by the Core and OAuth2 extras.
- Check out and install `orbit-auth` in the CI workspace before its OAuth2 adapter dependency.
- Set the pytest async fixture loop scope explicitly.
