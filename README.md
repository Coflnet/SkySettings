## Settings template for new microservices

## Deploying
This project should be deployed within a container. 
### Configuration
See appsettings.json

### External Cassandra PEM migration

Core 0.7.5 supports `CASSANDRA__TLS__CA_CERT_PATH`,
`CASSANDRA__TLS__CERT_PATH`, `CASSANDRA__TLS__KEY_PATH` and
`CASSANDRA__TLS__SERVER_NAME` for external CQL connections. Retain existing hosts,
keyspace, user and password. The PEM section takes precedence over legacy PFX
configuration and validates the configured roots and server name.

Mount the complete client certificate chain, its key and the shared CA bundle,
without `subPath`, so renewal updates reach the process. New physical connections
reload PEM identities and trust; established sessions continue uninterrupted.
Core registers validated client intermediates in the workload user's CA store,
without changing machine trust or adding roots to that store. Provide a writable,
private `HOME` for this store (the container defaults to `/tmp`), retain overlapping
trust roots during CA changes, and verify a fresh connection after renewal.

Internal HTTP 8000, generated-client paths, `REDIS_HOST` connection options and
Redis publication/subscription behavior remain unchanged. Internal TLS activation
is deferred; managed in-cluster traffic uses the existing Cilium WireGuard layer.

Startup and every `GET /health/ready` perform a fresh Cassandra
`SELECT key FROM system.local` and Redis PING with a shared five-second deadline.
Readiness returns 200 on success and 503 on failure; startup fails if its check fails.
These checks do not write settings or publish notifications. Verify application reads
and notification delivery separately before advancing the rollout.

The Docker build runs `dotnet test -c Debug` before publishing Release; test sources
and test dependencies are excluded from the runtime publication.

