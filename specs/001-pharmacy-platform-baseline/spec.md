# Feature Specification: Pharmacy Platform Baseline

**Feature Branch**: `001-pharmacy-platform-baseline`
**Created**: 2026-12-13
**Status**: Draft (as-built baseline, reverse-engineered from `master` @ 80402b8)
**Input**: User description: "Document the existing multi-tenant pharmacy management platform as a Spec Kit specification so future features can be specified against it."

> This spec describes **what** the system does for pharmacy staff and **why**. Implementation details live in `plan.md` (to be generated) and in [Pharmacy_Technical_Foundation.md](../../Pharmacy_Technical_Foundation.md). Governing rules: [constitution](../../.specify/memory/constitution.md).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Sell at the counter (POS) (Priority: P1)

A cashier searches for a medicine by name, code or barcode (typed, scanned with a scanner, or scanned with the device camera), picks the unit (box, strip or single pill), adds it to the cart, applies an optional discount, takes payment (cash, card or wallet, fully or partly on the customer's account), and prints a receipt. Stock decreases immediately.

**Why this priority**: Selling is the pharmacy's core daily activity and its only revenue source; everything else supports it.

**Independent Test**: With one product in stock, complete a sale from the POS and verify the invoice, receipt, stock decrease and daily report total.

**Acceptance Scenarios**:

1. **Given** a product with 2 boxes in stock (10 strips/box), **When** the cashier sells 3 strips, **Then** the sale succeeds and remaining stock is 1 box + 7 strips (in smallest units).
2. **Given** a product that does not allow strip sales, **When** the cashier tries to sell it by strip, **Then** the sale is rejected with a clear message.
3. **Given** a product whose only remaining batch is expired, **When** the cashier sells it online, **Then** the sale is rejected with "only expired stock is left".
4. **Given** several batches with different expiry dates, **When** a sale is completed, **Then** stock is consumed from the earliest-expiring batch first (FEFO).
5. **Given** a discount larger than the invoice subtotal, **When** the cashier submits online, **Then** the sale is rejected.
6. **Given** a sale with an unpaid balance, **When** no customer is selected, **Then** the sale is rejected because credit sales require a customer.
7. **Given** a product searched at the POS, **When** results are shown, **Then** alternatives (same active ingredient) and the official Egyptian catalog price are displayed for comparison.

---

### User Story 2 - Keep selling when the internet drops (Priority: P1)

The POS keeps a local copy of products, prices and stock. When offline, sales are recorded on the device, queued, and synced automatically when connectivity returns. Retrying never creates duplicates.

**Why this priority**: Connectivity in many pharmacies is unreliable; a POS that stops at the counter loses sales and customer trust.

**Independent Test**: Disconnect the device, complete two sales, reconnect, and verify both appear on the server exactly once.

**Acceptance Scenarios**:

1. **Given** the device is offline, **When** the cashier completes a sale, **Then** it is saved locally and shown as pending in the sync panel.
2. **Given** a pending sale is sent twice, **When** the server processes it, **Then** the first is `applied` and the second is reported as `duplicate`, with no double stock deduction.
3. **Given** an offline sale for more stock than the server holds, **When** it syncs, **Then** the sale is accepted, flagged with a stock warning, and stock may go negative until the purchase is entered.
4. **Given** a synced operation the user lacks permission for, **When** it syncs, **Then** it is reported as `failed` with the reason and stays visible for follow-up.

---

### User Story 3 - Receive stock and manage inventory (Priority: P1)

A pharmacist records purchases from suppliers with batch number, expiry date and cost; receives them into a location (branch or warehouse); enters opening stock on first use; and records adjustments, transfers, damaged and expired stock.

**Why this priority**: Without accurate stock, the POS cannot sell and profit cannot be measured.

**Independent Test**: Record a purchase of 5 boxes with an expiry date, receive it, and verify inventory shows 5 boxes in that location and batch.

**Acceptance Scenarios**:

1. **Given** a received purchase, **When** inventory is viewed, **Then** stock appears per location, product and batch, with expiry.
2. **Given** a new pharmacy, **When** the opening stock count is entered, **Then** stock is created as opening-balance movements, not by editing a quantity field.
3. **Given** any stock change, **When** it is saved, **Then** a stock movement with its type and source document is recorded and cannot be deleted.

---

### User Story 4 - Customer accounts and debts (Priority: P2)

Staff register customers, sell on credit (آجل) within an optional credit limit, record repayments, and see outstanding debts.

**Why this priority**: Credit sales to regular customers are common in neighbourhood pharmacies and must be tracked to be collected.

**Independent Test**: Sell 100 EGP on credit to a customer, record a 40 EGP payment, verify the debts page shows 60 EGP.

**Acceptance Scenarios**:

1. **Given** a customer with credit limit 500 and 450 owed, **When** a credit sale would add 100, **Then** an online sale is rejected; an offline sale is accepted with a warning.
2. **Given** a credit limit of 0, **When** credit sales are made, **Then** no limit is enforced.

---

### User Story 5 - Returns, shifts, expenses and shortages (Priority: P2)

Staff process sale returns (stock goes back), open and close cash shifts with expected vs. counted cash, record expenses, and log shortages (النواقص): items out of stock or requested but not stocked, from the shortages page or directly from the POS.

**Why this priority**: These close the daily cash loop and feed purchasing decisions.

**Independent Test**: Open a shift with 500 cash, sell 200 cash, record a 50 expense, close the shift, and verify expected cash is 650.

**Acceptance Scenarios**:

1. **Given** an open shortage for an item, **When** another customer asks for it, **Then** the existing shortage's quantity and request count increase instead of creating a duplicate.
2. **Given** a shortage, **When** its status moves Open → Ordered → Received or Cancelled, **Then** only Open and Ordered remain on the active list.
3. **Given** a completed sale, **When** a return is processed, **Then** returned quantities re-enter stock and the refund is reflected in reports.

---

### User Story 6 - Owner oversight: dashboard and reports (Priority: P2)

The owner sees a dashboard, a daily report (sales, payments by method, expenses, returns), profit reports, and an audit log of sensitive actions.

**Why this priority**: Owners need to trust staff and the numbers without being at the counter.

**Independent Test**: After a day of sales, compare daily report totals with the sum of invoices and expenses.

**Acceptance Scenarios**:

1. **Given** sales across timezones, **When** the dashboard loads, **Then** day boundaries use the pharmacy's local day, not the server's.
2. **Given** a user without `Report.Profit`, **When** they open profit reports, **Then** access is denied by the backend.

---

### User Story 7 - Onboard a pharmacy and manage access (Priority: P3)

A new pharmacy self-registers from the public landing page, getting its own tenant and an owner account. The owner sets branding (logo), creates users and roles with fine-grained permissions and page access, and users log in by email or mobile with an optional "remember me".

**Why this priority**: Needed to run the product as SaaS, but a seeded demo tenant covers early usage.

**Independent Test**: Register a new pharmacy, log in as its owner, create a cashier role with only `Sale.Create`, and verify the cashier sees only the POS.

**Acceptance Scenarios**:

1. **Given** two tenants, **When** a user of tenant A calls any API, **Then** no data of tenant B is ever returned, even with a guessed id.
2. **Given** a deactivated user, **When** they try to log in, **Then** login is refused.
3. **Given** the app is opened for the first time, **When** no language is chosen, **Then** it renders in Arabic, RTL.

---

### Edge Cases

- Product with 1 strip per box and 1 unit per strip: all three units are equivalent; prices must not divide to zero.
- Strip/unit price not set explicitly: derived from box price, rounded to 2 decimals.
- Sale net total of zero or less: rejected.
- Barcode is a GS1 DataMatrix with embedded batch and expiry: parsed and matched to the product.
- Same product barcode in two tenants: allowed; uniqueness is per tenant.
- Sync batch containing an unknown operation type: that operation fails, others still apply.
- Deleting a product that has transactions: soft delete only; history stays intact.

## Requirements *(mandatory)*

### Functional Requirements

**Tenancy & access**
- **FR-001**: System MUST isolate all business data per tenant (pharmacy business) and resolve the tenant from the authenticated user.
- **FR-002**: System MUST let a new pharmacy self-register, creating a tenant and an owner user.
- **FR-003**: Users MUST log in with tenant code plus email or mobile and password; "remember me" keeps the session.
- **FR-004**: System MUST support roles composed of named permissions (43 codes, e.g. `Sale.Create`, `Inventory.Adjust`, `Report.Profit`) and allowed pages; the backend enforces every permission.
- **FR-005**: Owners MUST be able to activate and deactivate users.
- **FR-006**: Owners MUST be able to set tenant branding (logo) shown in the app.

**Catalog**
- **FR-010**: System MUST manage products with code, optional barcode, Arabic and English names, category, brand, box price, and pack structure (strips per box, units per strip).
- **FR-011**: Each product MUST declare whether it can be sold by strip and/or by unit; explicit strip/unit prices are optional and otherwise derived from the box price.
- **FR-012**: System MUST provide a shared, read-only Egyptian drug catalog for name suggestions, price checks and alternatives, usable offline.
- **FR-013**: System MUST manage categories, brands, suppliers, customers and locations (branch, warehouse and future types).

**Inventory**
- **FR-020**: Stock MUST be derived from stock movements per tenant, location, product and batch, stored in the smallest unit.
- **FR-021**: Movement types MUST include purchase, sale, sale return, purchase return, transfer in/out, adjustment, expired, damaged and opening balance.
- **FR-022**: Batches MUST carry expiry dates; sales MUST consume batches FEFO and MUST NOT sell expired stock online.
- **FR-023**: System MUST support an opening stock count for initial setup.

**Purchasing**
- **FR-030**: Users MUST be able to create purchases from suppliers with batch, expiry and cost per line, and receive them into a location.

**Sales & POS**
- **FR-040**: The POS MUST support search by name, code and barcode, including camera and GS1 scanning.
- **FR-041**: Sales MUST support box, strip and unit lines, invoice discount, payment methods Cash, Card and Wallet, and partial payment with the balance on a customer's account.
- **FR-042**: Credit sales MUST require a customer and respect the customer's credit limit (0 = unlimited).
- **FR-043**: The POS MUST print a receipt.
- **FR-044**: Users with `Sale.Return` MUST be able to return items from a completed sale, putting stock back.
- **FR-045**: The POS MUST show alternatives and the official catalog price for searched products.

**Offline & sync**
- **FR-050**: The POS MUST keep a local copy of sellable products and stock (excluding expired batches) and work without connectivity.
- **FR-051**: Offline operations MUST be queued locally and synced automatically; each MUST carry a client-generated id so the server treats re-sends as duplicates.
- **FR-052**: Each synced operation MUST report `applied`, `duplicate` or `failed` with a reason, visible in a sync panel.
- **FR-053**: Offline sales that break stock, discount or credit-limit rules MUST be accepted and flagged with a warning rather than rejected.

**Cash, expenses, shortages**
- **FR-060**: Users MUST be able to open and close cash shifts per location with opening, expected and counted cash.
- **FR-061**: Users MUST be able to record expenses.
- **FR-062**: Users MUST be able to record customer debt payments.
- **FR-063**: System MUST keep a shortages list (catalog or free-text items) with statuses Open, Ordered, Received and Cancelled, merging repeat requests for an open item.

**Reporting & audit**
- **FR-070**: System MUST provide a dashboard, a daily report, sales reports and profit reports, computed in the pharmacy's local day.
- **FR-071**: System MUST audit-log important financial, stock and security operations and let authorised users view them.

**Experience**
- **FR-080**: All screens MUST be available in Arabic (default, RTL) and English (LTR), with labelled fields and visible required markers.
- **FR-081**: The POS MUST be usable on mobile screens.
- **FR-082**: A public landing page MUST be separate from the authenticated app.

### Key Entities

- **Tenant**: a pharmacy business; owns all other data. Has code, settings and branding.
- **User / Role / Permission / Page**: who can sign in, and what they may do and see.
- **Location**: a branch, warehouse or other stock place within a tenant.
- **Product**: a sellable item with pack structure (box → strips → units) and prices; belongs to a Category and Brand.
- **Product Batch**: a lot of a product at a location, with expiry and available quantity.
- **Inventory Transaction**: an immutable stock movement with type, quantity and source document.
- **Supplier / Purchase / Purchase Item**: stock coming in.
- **Customer / Customer Payment**: credit accounts and repayments.
- **Sale / Sale Item / Sale Return**: stock going out, its payment and any returns; records whether it was created online or offline and any stock warning.
- **Cash Shift**: a cashier's session of cash handling at a location.
- **Expense**: money spent outside purchases.
- **Shortage**: an item the pharmacy lacks or was asked for.
- **Audit Log**: who did what, when.
- **Egyptian Drug / Drug Barcode**: shared reference catalog, not tenant-owned.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A cashier completes a typical 3-item sale, from first search to printed receipt, in under 30 seconds.
- **SC-002**: 100% of sales made offline reach the server exactly once after reconnection, with zero duplicates.
- **SC-003**: Zero cross-tenant data exposures in automated isolation tests covering every tenant-owned entity.
- **SC-004**: Stock shown in the app matches a physical count for at least 98% of products after a month of use.
- **SC-005**: The daily report total equals the sum of that day's invoices, returns and expenses, with no manual reconciliation.
- **SC-006**: POS product search returns results in under 1 second for catalogs of 20,000 products.
- **SC-007**: A new pharmacy can self-register and complete its first sale in under 15 minutes.

## Assumptions

- Currency is the Egyptian pound; prices are entered including any tax (no separate tax engine yet).
- One tenant typically starts with one branch; multi-branch is supported by the model.
- The Egyptian drug catalog is maintained centrally, not by tenants.

## Open Questions

- [NEEDS CLARIFICATION: Should stock transfers between locations be a first-class document with approval, or remain a pair of adjustments?]
- [NEEDS CLARIFICATION: Are purchase returns to suppliers in scope for the next release?]
- [NEEDS CLARIFICATION: How long may a device stay offline before sync is refused (e.g. price changes since)?]
- [NEEDS CLARIFICATION: Is electronic invoicing (Egyptian Tax Authority e-receipt) required?]
