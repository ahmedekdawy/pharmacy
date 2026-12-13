<!--
Sync Impact Report
- Version: 0.0.0 → 1.0.0 (initial ratification)
- Source: Pharmacy_Technical_Foundation.md (sections 1–66), condensed into enforceable principles
- Templates requiring updates: none yet (.specify/templates not initialised)
- Deferred TODOs: none
-->

# Pharmacy Constitution

## Core Principles

### I. Tenant Isolation Is Non-Negotiable
The platform is multi-tenant from day one (shared database, shared schema).
- Every tenant-owned entity MUST carry `TenantId` (column `tenant_id`).
- Every query MUST be filtered by the current tenant on the backend (EF Core global query filters preferred). Frontend filtering is never sufficient.
- Business uniqueness MUST be tenant-scoped, e.g. `unique (tenant_id, code)`, `unique (tenant_id, barcode)`.
- Indexes on tenant-owned tables MUST start with `tenant_id`.
- Shared (non-tenant) tables, such as the Egyptian drug catalog, MUST be explicitly marked and reviewed.

**Rationale:** A cross-tenant data leak is the single most damaging failure this product can have.

### II. Backend Is the Source of Truth
- All security, authorization and business rules MUST be enforced by the API. Angular validation is a convenience only.
- Every endpoint MUST be guarded by a named permission code (e.g. `Sale.Create`, `Inventory.Adjust`).
- Historical business transactions (sales, purchases, returns, stock movements, payments) MUST NOT be physically deleted; use soft delete, reversal or status changes.
- Important financial, stock and security operations MUST be audit-logged.

### III. Stock Is Driven by Movements
- Inventory MUST be derived from `inventory_transactions` (purchase, sale, sale_return, purchase_return, transfer_in/out, adjustment, expired, damaged, opening_balance), never a single mutable `quantity` field.
- Stock MUST be stored in the smallest sellable unit (unit/حبة); box and strip are conversions.
- Stock is tracked per location (branch, warehouse, …) and per batch with expiry; sales consume batches FEFO (first expiry, first out).

### IV. Money and Time Are Exact
- Financial values MUST use `decimal` in C# and `numeric` in PostgreSQL. `float`/`double` are forbidden for money.
- System timestamps MUST be stored in UTC and converted only for display. Expiry dates may be date-only.

### V. Modular Monolith with CQRS
- One deployable ASP.NET Core API split into Api / Application / Domain / Infrastructure / Contracts / Shared.
- Application operations MUST be CQRS commands or queries with FluentValidation validators.
- The Domain project MUST NOT depend on EF Core or ASP.NET Core.
- Microservices, message brokers and other infrastructure are prohibited until a demonstrated need is documented in a spec.

### VI. Bilingual, RTL-First Experience
- Every user-facing string MUST exist in Arabic and English; Arabic is the default language.
- The UI MUST render correctly in both RTL and LTR.
- Translatable master data MUST store `name_ar` and `name_en`.

### VII. Works at the Counter, Even Offline
- The POS MUST keep selling when connectivity is lost, queue operations locally, and sync them later.
- Every syncable write MUST be idempotent, keyed by a client-generated id, so retries are safe.
- Offline-originated conflicts (e.g. stock shortfall) MUST degrade to flagged warnings rather than lost sales.

### VIII. Performance by Default
- All list APIs MUST be paginated and use projection (`Select` to DTOs), never full entity graphs.
- Backend I/O MUST be async end to end.
- Indexes MUST follow real query patterns.

## Technology & Data Standards

| Area | Standard |
|---|---|
| Backend | ASP.NET Core Web API on the latest supported .NET (currently .NET 10), C# |
| Persistence | PostgreSQL + EF Core; schema changes only via EF Core migrations |
| Naming | PostgreSQL tables and columns lowercase `snake_case`; C# PascalCase |
| API | REST, versioned (`/api/v{version}/...`), Swagger/OpenAPI, consistent error envelope, global exception handling |
| Auth | JWT carrying `user_id`, `tenant_id`, roles, permissions; secure password hashing |
| Frontend | Angular standalone components, lazy-loaded routes, Reactive Forms for **all** business forms, HTTP interceptors for auth/tenant/errors |
| Security | HTTPS, CORS restricted to configured origins, rate limiting on auth, request size limits, secrets via user-secrets / CI secrets, never in `appsettings.json` |

## Development Workflow & Quality Gates

1. New features start with a Spec Kit spec in `specs/NNN-feature-name/spec.md`, then `plan.md`, then `tasks.md`.
2. Every plan MUST include a Constitution Check against Principles I–VIII; violations need a written justification in the plan's Complexity Tracking table.
3. Domain rules (pricing, unit conversion, FEFO, credit limits) MUST have unit tests in `Pharmacy.UnitTests`; tenant isolation and sync idempotency MUST have integration tests in `Pharmacy.IntegrationTests`.
4. Backend and frontend MUST build and deploy independently (separate GitHub Actions workflows).
5. Commits that touch schema MUST include the EF Core migration.

## Governance

This constitution supersedes ad-hoc conventions. `Pharmacy_Technical_Foundation.md` remains the detailed reference; where it and this document conflict, this document wins and the foundation doc should be updated.

Amendments require a PR that updates this file, bumps the version (MAJOR: principle removed or redefined; MINOR: principle or section added; PATCH: wording), and updates the Sync Impact Report.

**Version**: 1.0.0 | **Ratified**: 2026-12-13 | **Last Amended**: 2026-12-13
