# Integration Test Harness: Tenant Isolation & Sync Idempotency — Design

**Date:** 2026-12-13
**Status:** Approved for planning
**Related:** [Constitution](../../../.specify/memory/constitution.md) (Principles I, VII; Quality Gate 3), [Baseline spec](../../../specs/001-pharmacy-platform-baseline/spec.md) (FR-001, FR-051–FR-053, SC-002, SC-003)

## Problem

The constitution requires integration tests for the two guarantees that would hurt most if broken:

1. **Tenant isolation**: one pharmacy must never see or touch another pharmacy's data.
2. **Sync idempotency**: an offline sale re-sent by a POS device must be recorded once, and stock deducted once.

`backend/tests/Pharmacy.IntegrationTests` exists and is wired into CI (`deploy-backend.yml` → `dotnet test Pharmacy.sln`), but it contains **no tests**. Today both guarantees rest on:

- EF Core global query filters in `PharmacyDbContext` (`TenantId == currentTenant.TenantId`, plus `!IsDeleted`).
- `CreateSaleCommandHandler` looking up `request.Id` before inserting, and `PushSyncCommandHandler` mapping `AlreadyExisted` → `"duplicate"`.

A future refactor (a new entity missing `ITenantOwned`, a raw SQL query, a handler that forgets the id check) could silently break either one, and nothing would fail.

## Goals

- Prove tenant isolation against **real PostgreSQL**, with the real migrations and query filters.
- Prove sync push is idempotent and keeps applying other operations when one fails.
- Run locally with one command and in the existing CI job with no workflow changes.
- Keep the test style consistent with `Pharmacy.UnitTests` (xUnit, `Assert`, descriptive snake_case names).

## Non-goals

- HTTP-level / JWT tests through `WebApplicationFactory` (a later step; see Alternatives).
- Frontend offline-queue tests (IndexedDB), which are a separate Angular effort.
- Performance or load tests.

## Approaches considered

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **A. Testcontainers PostgreSQL + MediatR handlers** | Real Npgsql, real migrations, real query filters; exercises CQRS handlers the API calls; fast enough (one container per test run) | Needs Docker locally | **Chosen** |
| B. EF Core InMemory / SQLite | No Docker | Query filters behave the same, but `numeric`, `DateOnly`, migrations and Npgsql SQL are not tested; false confidence | Rejected |
| C. `WebApplicationFactory` + HTTP | Also covers controllers, auth, the `X-Tenant-Id` / JWT path | Needs token minting and seeded users; slower; more moving parts for a first harness | Deferred. Build it on top of A's fixture later |

## Design

### Components

```text
backend/tests/Pharmacy.IntegrationTests/
├── Infrastructure/
│   ├── PostgresFixture.cs     # starts postgres:16-alpine once, runs migrations, builds DI root
│   ├── PostgresCollection.cs  # xUnit collection so all test classes share one container
│   ├── TestScope.cs           # one DI scope = one "request" for a given tenant
│   └── TestCurrentUser.cs     # stub ICurrentUser (no HTTP context in tests)
├── TestData/
│   └── TenantSeed.cs          # creates tenant + location + product + batch with stock
├── TenantIsolationTests.cs
└── SyncIdempotencyTests.cs
```

**PostgresFixture** builds a `ServiceCollection` that mirrors production wiring for the parts under test, without calling `AddInfrastructure` (that also registers JWT, HttpClients and Terabox, which tests don't need):

- `AddApplication()`: MediatR handlers, validators, `ValidationBehavior`.
- `AddDbContext<PharmacyDbContext>(UseNpgsql(container))` plus `IPharmacyDbContext`.
- Scoped `CurrentTenant` exposed as `ICurrentTenant`, the same class production uses.
- `TestCurrentUser` as `ICurrentUser`.

**TestScope** is the unit that matters: it creates a DI scope and calls `ICurrentTenant.SetTenant(id)` **before** resolving the `DbContext`, exactly as the API's tenant middleware does per request. Tests switch tenants by opening another scope.

**TenantSeed** inserts a `Tenant`, a branch `Location`, a `Product` (code `P-001`, the **same code in every tenant** to also exercise tenant-scoped uniqueness) and a non-expired `ProductBatch` with a given stock. Each test seeds fresh tenants with new GUIDs, so tests never interfere and the database never needs resetting.

### Data flow (sync idempotency test)

```text
test ──TestScope(tenantA)──► ISender.Send(PushSyncCommand[sale.create op])
                               └─► PushSyncCommandHandler
                                     └─► CreateSaleCommandHandler (Id = op sale id)
                                           ├─ first call : insert sale, batch.AvailableQuantity -= qty → "applied"
                                           └─ second call: finds Id → AlreadyExisted       → "duplicate"
test ──new TestScope(tenantA)──► assert 1 sale, batch stock reduced once
```

Assertions always use a **fresh scope** so they read the database, not the change tracker.

### Test cases

**Tenant isolation**
1. Querying products as tenant A returns only tenant A rows.
2. Looking up tenant B's product **by id** as tenant A returns `null`.
3. Two tenants can each own product code `P-001`.
4. Creating a sale as tenant A against tenant B's location fails with "Location not found." and writes nothing.
5. With no tenant resolved, tenant-owned queries return nothing (filter requires `TenantId != null`).

**Sync idempotency**
1. The same `sale.create` operation pushed twice → `applied` then `duplicate`; one sale; stock deducted once.
2. An offline sale exceeding stock → `applied` with warnings; `HasStockWarning = true`.
3. Missing `Sale.Create` permission → `failed`; nothing saved.
4. A batch with one failing and one valid operation → the valid one is `applied`.

### Error handling & determinism

- `ErrorMessages.Localize` follows `CultureInfo.CurrentUICulture`; tests set `en-US` in the fixture so failure text is stable on Arabic-locale machines.
- Expiry dates are computed from `DateTime.UtcNow` (+1 year) so batches never expire mid-suite.
- Tests assert on statuses and counts, not on generated invoice numbers or timestamps.

### Running

- Locally: Docker Desktop running, then `dotnet test backend/Pharmacy.sln`.
- CI: unchanged. `ubuntu-latest` has Docker, and the existing `Test` step picks up the new tests.
- If Docker is absent locally, the fixture fails fast with Testcontainers' "Docker is not running" error; unit tests are unaffected because they live in a separate project.

## Risks

| Risk | Mitigation |
|---|---|
| Container startup adds ~5–10 s to the test run | One container per run via a collection fixture |
| Migrations rely on Npgsql-specific SQL | That is the point: they run for real |
| Future tenant-owned entity forgets `ITenantOwned` | Follow-up: reflection test asserting every `TenantOwnedEntity` subclass has a query filter (listed under the plan's follow-ups) |
