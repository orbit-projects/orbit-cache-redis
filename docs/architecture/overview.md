# Orbit Cache Redis: architecture and boundaries

## Responsibility

`orbit-cache-redis` is the optional Redis adapter for the provider-neutral `orbit-cache` capability.
The direct cache API depends on `orbit-cache` and redis-py, not Core. `RedisCachePlugin` is a
separate optional Core lifecycle integration installed through the `core` extra.

## Failure and deployment behavior

Redis client setup errors become `CacheConfigurationError`; operation failures become
`CacheOperationError` without exposing redis-py messages or credential-bearing URLs. Task
cancellation propagates unchanged. Connections are lazy, so an unavailable Redis server is
reported when the first operation is awaited. Configure socket timeouts and deployment-level
health/retry behavior deliberately; this adapter does not silently retry operations.

This implementation targets standalone Redis URLs supported by redis-py: `redis://`, `rediss://`,
and `unix://`. Redis Sentinel and cluster topologies, cache serialization, eviction policy, and
application-level cache-aside behavior are not provided by the cache adapter. The adapter's client
pool and cache state are external to Orbit Core; Core does not require Redis for its own operation.

## Boundary rules

Keep provider SDKs, credentials, transports, and provider-specific error translation in provider adapters. Keep reusable capability contracts in the matching capability package and lifecycle orchestration in Core. Apply the relevant layer for this repository and preserve the dependency direction shown above.

The optional circuit-state adapter borrows the caller's Redis client and implements the
`orbit-resilience.CircuitStateStore` contract. Its Lua transitions coordinate workers on the
configured Redis history, but Redis replication and failover do not provide consensus guarantees.
The Redis cluster hash tag keeps each script's state and probe keys in one slot; this does not add
Redis Cluster client support to the cache adapter itself.
