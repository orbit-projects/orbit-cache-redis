# Changelog

All notable changes to `orbit-cache-redis` are recorded here.

## Unreleased

- Remove stale local test, lint, type-check, and build results from the development guide.
- Remove checkout-specific installation commands from the public README.
- State the current distribution status in the operations guide.
- Add opt-in live Redis coverage for distributed leases and browser-bound, single-use OAuth
  transaction consumption.
- Check out and install `orbit-auth` in the CI workspace before its OAuth2 adapter dependency.
- Set the pytest async fixture loop scope explicitly.
