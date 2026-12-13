# Integration Test Harness Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task by task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add PostgreSQL-backed integration tests proving tenant isolation and offline-sync idempotency.

**Architecture:** A Testcontainers `postgres:16-alpine` container is started once per test run, migrated with the real EF Core migrations, and paired with a DI container that mirrors production wiring for MediatR handlers, `PharmacyDbContext` and `CurrentTenant`. Each test opens a `TestScope` (one DI scope with a tenant set, like one HTTP request) and drives the real CQRS handlers through `ISender`.

**Tech Stack:** .NET 10, xUnit 2.9.3, EF Core 10 + Npgsql, MediatR 14, Testcontainers.PostgreSql 4.4.0.

**Design:** [2026-12-13-integration-test-harness-design.md](../specs/2026-12-13-integration-test-harness-design.md)

**Prerequisite:** Docker Desktop running locally (CI's `ubuntu-latest` already has Docker).

---

## File Structure

| File | Responsibility |
|---|---|
| `backend/tests/Pharmacy.IntegrationTests/Pharmacy.IntegrationTests.csproj` | Modify: add Testcontainers package |
| `backend/tests/Pharmacy.IntegrationTests/Infrastructure/TestCurrentUser.cs` | Create: stub `ICurrentUser` |
| `backend/tests/Pharmacy.IntegrationTests/Infrastructure/PostgresFixture.cs` | Create: container + migrations + DI root |
| `backend/tests/Pharmacy.IntegrationTests/Infrastructure/PostgresCollection.cs` | Create: shared xUnit collection |
| `backend/tests/Pharmacy.IntegrationTests/Infrastructure/TestScope.cs` | Create: per-tenant DI scope |
| `backend/tests/Pharmacy.IntegrationTests/TestData/TenantSeed.cs` | Create: seed tenant, location, product, batch |
| `backend/tests/Pharmacy.IntegrationTests/HarnessSmokeTests.cs` | Create: proves the harness works |
| `backend/tests/Pharmacy.IntegrationTests/TenantIsolationTests.cs` | Create: 5 isolation tests |
| `backend/tests/Pharmacy.IntegrationTests/SyncIdempotencyTests.cs` | Create: 4 sync tests |

No production code changes are expected. If a test fails for a reason other than a missing harness, **stop**: that is a real bug. Report it rather than weakening the test.

---

### Task 1: Add Testcontainers and the harness

**Files:**
- Modify: `backend/tests/Pharmacy.IntegrationTests/Pharmacy.IntegrationTests.csproj`
- Create: `backend/tests/Pharmacy.IntegrationTests/Infrastructure/TestCurrentUser.cs`
- Create: `backend/tests/Pharmacy.IntegrationTests/Infrastructure/PostgresFixture.cs`
- Create: `backend/tests/Pharmacy.IntegrationTests/Infrastructure/PostgresCollection.cs`
- Create: `backend/tests/Pharmacy.IntegrationTests/Infrastructure/TestScope.cs`
- Test: `backend/tests/Pharmacy.IntegrationTests/HarnessSmokeTests.cs`

- [ ] **Step 1: Add the package**

Run:
```bash
cd backend
dotnet add tests/Pharmacy.IntegrationTests package Testcontainers.PostgreSql --version 4.4.0
```
Expected: `PackageReference for package 'Testcontainers.PostgreSql' version '4.4.0' added`.

- [ ] **Step 2: Write the failing smoke test**

`backend/tests/Pharmacy.IntegrationTests/HarnessSmokeTests.cs`:
```csharp
using Microsoft.EntityFrameworkCore;
using Pharmacy.IntegrationTests.Infrastructure;

namespace Pharmacy.IntegrationTests;

[Collection(PostgresCollection.Name)]
public class HarnessSmokeTests(PostgresFixture fixture)
{
    [Fact]
    public async Task Database_is_migrated_and_reachable()
    {
        await using var scope = fixture.CreateScope(tenantId: null);
        Assert.Empty(await scope.Db.Database.GetPendingMigrationsAsync());
    }
}
```

- [ ] **Step 3: Run it to verify it fails**

Run: `dotnet test tests/Pharmacy.IntegrationTests`
Expected: build FAILS: `The type or namespace name 'Infrastructure' does not exist`.

- [ ] **Step 4: Write the harness**

`Infrastructure/TestCurrentUser.cs`:
```csharp
using Pharmacy.Application.Common.Interfaces;

namespace Pharmacy.IntegrationTests.Infrastructure;

public sealed class TestCurrentUser : ICurrentUser
{
    public Guid? UserId { get; } = Guid.NewGuid();
    public bool IsAuthenticated => true;
}
```

`Infrastructure/PostgresFixture.cs`:
```csharp
using System.Globalization;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Pharmacy.Application;
using Pharmacy.Application.Common.Interfaces;
using Pharmacy.Infrastructure.Persistence;
using Pharmacy.Infrastructure.Tenancy;
using Testcontainers.PostgreSql;

namespace Pharmacy.IntegrationTests.Infrastructure;

/// <summary>One PostgreSQL container per test run, migrated with the real EF Core migrations.</summary>
public sealed class PostgresFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _container = new PostgreSqlBuilder()
        .WithImage("postgres:16-alpine")
        .Build();

    private ServiceProvider _root = default!;

    public async Task InitializeAsync()
    {
        // Error messages are localized by UI culture; pin English so assertions are stable.
        CultureInfo.DefaultThreadCurrentUICulture = new CultureInfo("en-US");
        CultureInfo.DefaultThreadCurrentCulture = new CultureInfo("en-US");

        await _container.StartAsync();

        var services = new ServiceCollection();
        services.AddLogging();
        services.AddApplication();
        services.AddDbContext<PharmacyDbContext>(o => o.UseNpgsql(_container.GetConnectionString()));
        services.AddScoped<IPharmacyDbContext>(sp => sp.GetRequiredService<PharmacyDbContext>());
        services.AddScoped<CurrentTenant>();
        services.AddScoped<ICurrentTenant>(sp => sp.GetRequiredService<CurrentTenant>());
        services.AddScoped<ICurrentUser, TestCurrentUser>();
        _root = services.BuildServiceProvider(validateScopes: true);

        await using var scope = CreateScope(tenantId: null);
        await scope.Db.Database.MigrateAsync();
    }

    public async Task DisposeAsync()
    {
        await _root.DisposeAsync();
        await _container.DisposeAsync();
    }

    /// <summary>Equivalent of one HTTP request for <paramref name="tenantId"/> (null = no tenant resolved).</summary>
    public TestScope CreateScope(Guid? tenantId) => new(_root, tenantId);
}
```

`Infrastructure/PostgresCollection.cs`:
```csharp
namespace Pharmacy.IntegrationTests.Infrastructure;

[CollectionDefinition(Name)]
public sealed class PostgresCollection : ICollectionFixture<PostgresFixture>
{
    public const string Name = "postgres";
}
```

`Infrastructure/TestScope.cs`:
```csharp
using MediatR;
using Microsoft.Extensions.DependencyInjection;
using Pharmacy.Application.Common.Interfaces;
using Pharmacy.Infrastructure.Persistence;

namespace Pharmacy.IntegrationTests.Infrastructure;

public sealed class TestScope : IAsyncDisposable
{
    private readonly AsyncServiceScope _scope;

    public TestScope(IServiceProvider root, Guid? tenantId)
    {
        _scope = root.CreateAsyncScope();
        // Set the tenant before the DbContext is resolved, as the API's tenant middleware does.
        if (tenantId is { } id)
            _scope.ServiceProvider.GetRequiredService<ICurrentTenant>().SetTenant(id);
    }

    public PharmacyDbContext Db => _scope.ServiceProvider.GetRequiredService<PharmacyDbContext>();
    public ISender Sender => _scope.ServiceProvider.GetRequiredService<ISender>();

    public ValueTask DisposeAsync() => _scope.DisposeAsync();
}
```

- [ ] **Step 5: Run the test to verify it passes**

Run: `dotnet test tests/Pharmacy.IntegrationTests`
Expected: `Passed!  - Failed: 0, Passed: 1`. If it fails with "Docker is either not running or misconfigured", start Docker Desktop and re-run.

- [ ] **Step 6: Commit**

```bash
git add backend/tests/Pharmacy.IntegrationTests
git commit -m "Add PostgreSQL Testcontainers harness for integration tests"
```

---

### Task 2: Tenant seed data

**Files:**
- Create: `backend/tests/Pharmacy.IntegrationTests/TestData/TenantSeed.cs`
- Modify: `backend/tests/Pharmacy.IntegrationTests/HarnessSmokeTests.cs`

- [ ] **Step 1: Write the failing test** (append to `HarnessSmokeTests`)

```csharp
    [Fact]
    public async Task Seed_creates_a_sellable_product_with_stock()
    {
        var seed = await TenantSeed.CreateAsync(fixture, stock: 10);

        await using var scope = fixture.CreateScope(seed.TenantId);
        var batch = await scope.Db.ProductBatches.SingleAsync(x => x.ProductId == seed.ProductId);
        Assert.Equal(10, batch.AvailableQuantity);
    }
```
Add `using Pharmacy.IntegrationTests.TestData;` at the top.

- [ ] **Step 2: Run it to verify it fails**

Run: `dotnet test tests/Pharmacy.IntegrationTests`
Expected: build FAILS: `The name 'TenantSeed' does not exist`.

- [ ] **Step 3: Implement the seed**

`TestData/TenantSeed.cs`:
```csharp
using Pharmacy.Domain.Catalog;
using Pharmacy.Domain.Inventory;
using Pharmacy.Domain.Locations;
using Pharmacy.Domain.Tenants;
using Pharmacy.IntegrationTests.Infrastructure;

namespace Pharmacy.IntegrationTests.TestData;

/// <summary>A fresh tenant with one branch and one product ("P-001", 1 unit per box) in stock.</summary>
public sealed record TenantSeed(Guid TenantId, Guid LocationId, Guid ProductId, Guid BatchId)
{
    public const string ProductCode = "P-001"; // identical in every tenant on purpose

    public static async Task<TenantSeed> CreateAsync(PostgresFixture fixture, decimal stock)
    {
        var tenantId = Guid.NewGuid();
        var suffix = tenantId.ToString("N")[..8];

        await using var scope = fixture.CreateScope(tenantId);
        var db = scope.Db;

        db.Tenants.Add(new Tenant { Id = tenantId, Code = $"T{suffix}", NameAr = "صيدلية", NameEn = $"Pharmacy {suffix}" });

        var location = new Location { TenantId = tenantId, NameAr = "الفرع", NameEn = "Main", Type = LocationType.Branch };
        var product = new Product { TenantId = tenantId, Code = ProductCode, NameAr = "دواء", NameEn = "Drug", SellingPrice = 50m };
        var batch = new ProductBatch
        {
            TenantId = tenantId,
            ProductId = product.Id,
            BatchNumber = "B1",
            ExpiryDate = DateOnly.FromDateTime(DateTime.UtcNow).AddYears(1),
            PurchasePrice = 30m,
            AvailableQuantity = stock
        };

        db.Locations.Add(location);
        db.Products.Add(product);
        db.ProductBatches.Add(batch);
        await db.SaveChangesAsync();

        return new TenantSeed(tenantId, location.Id, product.Id, batch.Id);
    }
}
```

- [ ] **Step 4: Run the test to verify it passes**

Run: `dotnet test tests/Pharmacy.IntegrationTests`
Expected: `Passed: 2`.

- [ ] **Step 5: Commit**

```bash
git add backend/tests/Pharmacy.IntegrationTests
git commit -m "Add tenant seed data for integration tests"
```

---

### Task 3: Tenant isolation tests

**Files:**
- Create: `backend/tests/Pharmacy.IntegrationTests/TenantIsolationTests.cs`

These test existing behaviour, so they are expected to **pass on first run**. Step 2 verifies they can fail by temporarily breaking the filter.

- [ ] **Step 1: Write the tests**

```csharp
using Microsoft.EntityFrameworkCore;
using Pharmacy.Application.Sales;
using Pharmacy.IntegrationTests.Infrastructure;
using Pharmacy.IntegrationTests.TestData;

namespace Pharmacy.IntegrationTests;

[Collection(PostgresCollection.Name)]
public class TenantIsolationTests(PostgresFixture fixture)
{
    [Fact]
    public async Task Tenant_sees_only_its_own_products()
    {
        var a = await TenantSeed.CreateAsync(fixture, stock: 5);
        await TenantSeed.CreateAsync(fixture, stock: 5);

        await using var scope = fixture.CreateScope(a.TenantId);
        var tenantIds = await scope.Db.Products.Select(x => x.TenantId).Distinct().ToListAsync();

        Assert.Equal([a.TenantId], tenantIds);
    }

    [Fact]
    public async Task Other_tenants_product_is_not_found_by_id()
    {
        var a = await TenantSeed.CreateAsync(fixture, stock: 5);
        var b = await TenantSeed.CreateAsync(fixture, stock: 5);

        await using var scope = fixture.CreateScope(a.TenantId);

        Assert.Null(await scope.Db.Products.FirstOrDefaultAsync(x => x.Id == b.ProductId));
        Assert.Null(await scope.Db.ProductBatches.FirstOrDefaultAsync(x => x.Id == b.BatchId));
    }

    [Fact]
    public async Task Two_tenants_may_use_the_same_product_code()
    {
        var a = await TenantSeed.CreateAsync(fixture, stock: 1);
        var b = await TenantSeed.CreateAsync(fixture, stock: 1);

        await using var scopeA = fixture.CreateScope(a.TenantId);
        await using var scopeB = fixture.CreateScope(b.TenantId);

        Assert.True(await scopeA.Db.Products.AnyAsync(x => x.Code == TenantSeed.ProductCode));
        Assert.True(await scopeB.Db.Products.AnyAsync(x => x.Code == TenantSeed.ProductCode));
    }

    [Fact]
    public async Task Sale_cannot_use_another_tenants_location()
    {
        var a = await TenantSeed.CreateAsync(fixture, stock: 5);
        var b = await TenantSeed.CreateAsync(fixture, stock: 5);

        await using (var scope = fixture.CreateScope(a.TenantId))
        {
            var command = new CreateSaleCommand(b.LocationId, null, null,
                [new SaleLineInput(a.ProductId, null, 1, null)]);

            var ex = await Assert.ThrowsAsync<InvalidOperationException>(() => scope.Sender.Send(command));
            Assert.Equal("Location not found.", ex.Message);
        }

        await using var check = fixture.CreateScope(a.TenantId);
        Assert.False(await check.Db.Sales.AnyAsync());
    }

    [Fact]
    public async Task No_tenant_resolved_sees_no_tenant_data()
    {
        await TenantSeed.CreateAsync(fixture, stock: 5);

        await using var scope = fixture.CreateScope(tenantId: null);

        Assert.False(await scope.Db.Products.AnyAsync());
        Assert.False(await scope.Db.Locations.AnyAsync());
    }
}
```

- [ ] **Step 2: Run, then prove the tests can fail**

Run: `dotnet test tests/Pharmacy.IntegrationTests --filter TenantIsolationTests`
Expected: `Passed: 5`.

Then temporarily change the tenant filter in `backend/src/Pharmacy.Infrastructure/Persistence/PharmacyDbContext.cs` (around line 221) to always be true:
```csharp
// TEMPORARY - revert after verifying
modelBuilder.Entity<TEntity>().HasQueryFilter(e => true);
```
Re-run: expected FAIL on at least `Tenant_sees_only_its_own_products`, `Other_tenants_product_is_not_found_by_id` and `No_tenant_resolved_sees_no_tenant_data`.

**Revert the change** (`git checkout backend/src/Pharmacy.Infrastructure/Persistence/PharmacyDbContext.cs`) and re-run: `Passed: 5`.

- [ ] **Step 3: Commit**

```bash
git add backend/tests/Pharmacy.IntegrationTests/TenantIsolationTests.cs
git commit -m "Add tenant isolation integration tests"
```

---

### Task 4: Sync idempotency tests

**Files:**
- Create: `backend/tests/Pharmacy.IntegrationTests/SyncIdempotencyTests.cs`

- [ ] **Step 1: Write the tests**

```csharp
using System.Text.Json;
using Microsoft.EntityFrameworkCore;
using Pharmacy.Application.Sales;
using Pharmacy.Application.Sync;
using Pharmacy.Domain.Identity;
using Pharmacy.IntegrationTests.Infrastructure;
using Pharmacy.IntegrationTests.TestData;

namespace Pharmacy.IntegrationTests;

[Collection(PostgresCollection.Name)]
public class SyncIdempotencyTests(PostgresFixture fixture)
{
    private static readonly JsonSerializerOptions Json = new(JsonSerializerDefaults.Web);
    private static readonly string[] CanSell = [PermissionCodes.SaleCreate];

    private static SyncOperationInput SaleOp(TenantSeed seed, decimal qty, Guid? saleId = null) => new(
        Guid.NewGuid(),
        SyncOperationTypes.SaleCreate,
        JsonSerializer.SerializeToElement(
            new CreateSaleCommand(seed.LocationId, null, null,
                [new SaleLineInput(seed.ProductId, null, qty, null)],
                Id: saleId ?? Guid.NewGuid(),
                IsOffline: true),
            Json));

    private async Task<IReadOnlyList<SyncOperationResult>> PushAsync(
        TenantSeed seed, IReadOnlyCollection<string> permissions, params SyncOperationInput[] ops)
    {
        await using var scope = fixture.CreateScope(seed.TenantId);
        return await scope.Sender.Send(new PushSyncCommand(ops, "device-1", permissions));
    }

    [Fact]
    public async Task Same_sale_pushed_twice_is_recorded_once()
    {
        var seed = await TenantSeed.CreateAsync(fixture, stock: 10);
        var op = SaleOp(seed, qty: 2);

        var first = await PushAsync(seed, CanSell, op);
        var second = await PushAsync(seed, CanSell, op);

        Assert.Equal("applied", first.Single().Status);
        Assert.Equal("duplicate", second.Single().Status);
        Assert.Equal(first.Single().EntityId, second.Single().EntityId);

        await using var check = fixture.CreateScope(seed.TenantId);
        Assert.Equal(1, await check.Db.Sales.CountAsync());
        Assert.Equal(8, (await check.Db.ProductBatches.SingleAsync(x => x.Id == seed.BatchId)).AvailableQuantity);
    }

    [Fact]
    public async Task Offline_oversell_is_applied_with_a_stock_warning()
    {
        var seed = await TenantSeed.CreateAsync(fixture, stock: 1);

        var result = (await PushAsync(seed, CanSell, SaleOp(seed, qty: 3))).Single();

        Assert.Equal("applied", result.Status);
        Assert.NotEmpty(result.Warnings);

        await using var check = fixture.CreateScope(seed.TenantId);
        var sale = await check.Db.Sales.SingleAsync(x => x.Id == result.EntityId);
        Assert.True(sale.HasStockWarning);
        Assert.Equal("Offline", sale.Source);
    }

    [Fact]
    public async Task Sale_without_permission_fails_and_saves_nothing()
    {
        var seed = await TenantSeed.CreateAsync(fixture, stock: 10);

        var result = (await PushAsync(seed, permissions: [], SaleOp(seed, qty: 1))).Single();

        Assert.Equal("failed", result.Status);
        Assert.NotNull(result.Error);

        await using var check = fixture.CreateScope(seed.TenantId);
        Assert.False(await check.Db.Sales.AnyAsync());
    }

    [Fact]
    public async Task One_failing_operation_does_not_block_the_next()
    {
        var seed = await TenantSeed.CreateAsync(fixture, stock: 10);
        var unknown = new SyncOperationInput(Guid.NewGuid(), "nonsense.op", JsonSerializer.SerializeToElement(new { }));

        var results = await PushAsync(seed, CanSell, unknown, SaleOp(seed, qty: 1));

        Assert.Equal(["failed", "applied"], results.Select(x => x.Status));

        await using var check = fixture.CreateScope(seed.TenantId);
        Assert.Equal(1, await check.Db.Sales.CountAsync());
    }
}
```

- [ ] **Step 2: Run, then prove the duplicate test can fail**

Run: `dotnet test tests/Pharmacy.IntegrationTests --filter SyncIdempotencyTests`
Expected: `Passed: 4`.

Then temporarily disable the idempotency check in `backend/src/Pharmacy.Application/Sales/SaleFeatures.cs` (around line 150) by changing `if (request.Id.HasValue)` to `if (false && request.Id.HasValue)`.
Re-run: expected FAIL on `Same_sale_pushed_twice_is_recorded_once` (second push reports `failed` because of the duplicate primary key, not `duplicate`).

**Revert** (`git checkout backend/src/Pharmacy.Application/Sales/SaleFeatures.cs`) and re-run: `Passed: 4`.

- [ ] **Step 3: Commit**

```bash
git add backend/tests/Pharmacy.IntegrationTests/SyncIdempotencyTests.cs
git commit -m "Add offline sync idempotency integration tests"
```

---

### Task 5: Full suite and CI check

- [ ] **Step 1: Run everything the way CI does**

```bash
cd backend
dotnet restore Pharmacy.sln
dotnet build Pharmacy.sln -c Release --no-restore
dotnet test Pharmacy.sln -c Release --no-build
```
Expected: all unit tests plus 11 integration tests pass (2 smoke, 5 isolation, 4 sync).

- [ ] **Step 2: Confirm CI needs no change**

`.github/workflows/deploy-backend.yml` already runs `dotnet test Pharmacy.sln` on `ubuntu-latest`, which has Docker. No workflow edit is needed. After pushing, confirm the **Build & Test** job lists the integration tests.

- [ ] **Step 3: Update the README**

Add under `## Backend` in `README.md`:
```markdown
### Tests

- Unit tests: `dotnet test backend/tests/Pharmacy.UnitTests`
- Integration tests (need Docker running; they start a throwaway PostgreSQL container): `dotnet test backend/tests/Pharmacy.IntegrationTests`
```

- [ ] **Step 4: Commit**

```bash
git add README.md
git commit -m "Document how to run integration tests"
```

---

## Follow-ups (not in this plan)

- Reflection test: every `TenantOwnedEntity` subclass has a tenant query filter.
- `WebApplicationFactory` tests reusing `PostgresFixture` to cover JWT → tenant resolution and permission checks over HTTP.
- Isolation tests for raw SQL / `FromSql` queries, if any are added.
