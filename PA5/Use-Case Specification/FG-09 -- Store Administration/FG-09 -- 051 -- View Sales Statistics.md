# Electronics Store E-commerce Website

# FG-09 \-- 051 \-- View Sales Statistics

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Clarified admin sales-metric definitions and sample versus real data. | Project team (editorial update) |
| 21/Dec/26 | 1.3 | PA5: Aligned with live AdminSalesController (statistics + UTF-8 CSV export), BehaviorController overview and LiveStatisticsScreen verified on running stack. | Nguyễn Hoàng Gia |

# Table of Contents

- [Use-Case Name](#use-case-name)
  - [Brief Description](#brief-description)
- [Flow of Events](#flow-of-events)
  - [Basic Flow](#basic-flow)
  - [Alternative Flows](#alternative-flows)
    - [Input validation and business-rule alternatives](#input-validation-and-business-rule-alternatives)
    - [Additional outcomes and service failures](#additional-outcomes-and-service-failures)
- [Special Requirements](#special-requirements)
  - [Use-case quality and integrity constraints](#use-case-quality-and-integrity-constraints)
- [Preconditions](#preconditions)
  - [Conditions that must hold](#conditions-that-must-hold)
- [Postconditions](#postconditions)
  - [Success and failure states](#success-and-failure-states)
- [Extension Points](#extension-points)
    - [Related use cases and scope](#related-use-cases-and-scope)
    - [Implementation and Live Verification](#implementation-and-live-verification)
    - [Application Screens](#application-screens)

# Use-Case Name

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

   UC-051 — View Sales Statistics

## Brief Description

   An authenticated Administrator views store-wide sales performance metrics, time-series breakdowns, customer behavior event summaries for a selected date window, and exports the sales statistics report as CSV.

   Functional group: FG-09 — Store Administration

   Actor(s): Administrator (A)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. The Administrator opens Sales Statistics (`/admin/statistics`) in the Admin Workspace.

   2\. The System verifies `ROLE_ADMIN` authorization and loads default-period sales metrics (`GET /api/admin/sales/statistics`) and storefront behavior counts (`GET /api/admin/behavior/overview?days=30`).

   3\. The System displays the selected reporting period (`from`, `to`, `asOf`), summary KPIs (orders placed, revenue, completion/cancellation metrics), breakdowns and behavior funnel counts (`PRODUCT_VIEW`, `SEARCH`, `PRODUCT_CLICK`, `WISHLIST`, etc.).

   4\. The Administrator adjusts the date range (`from`/`to` UTC instants) or behavior window (`days`) and applies the filter; the System reloads the corresponding metrics.

   5\. Optionally, the Administrator selects Export CSV. The System requests `GET /api/admin/sales/statistics/export` (`Accept: text/csv`) for the active period and triggers a UTF-8 CSV download.

   6\. From the statistics view, the Administrator may also navigate to per-product sales overview (`UC-030 View Product Sales Overview`).

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 4, only one of `from` or `to` is supplied, or `from >= to`, or `days` is out of the permitted range. The System enforces paired `from`/`to` instants with `from < to` (both client-side and server-side) and rejects invalid ranges (`400`) without breaking the current view.

   A2. At step 2 or 4, the selected period has zero orders or zero behavior events. The System renders zeroed KPIs and an explicit no-activity state cleanly.

### Additional outcomes and service failures

   A3. At any step, a non-admin actor requests `/api/admin/sales/**` or `/api/admin/behavior/overview`. The System denies access (`401`/`403`).

   A4. At step 5, a caller requests `/api/admin/sales/statistics/export` without an acceptable `text/csv` header or the export fails. The System returns an error response and allows the Administrator to retry from the UI.

   A5. At steps 2 or 4, one analytics endpoint fails (e.g., behavior overview fails while sales statistics succeeds). The System displays a localized error state for the failed section while keeping the loaded section readable.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Enforce `ROLE_ADMIN` authorization on `/api/admin/sales/statistics`, `/api/admin/sales/statistics/export` and `/api/admin/behavior/overview`.

   • Compute all sales totals from authoritative persisted order records in PostgreSQL (never fabricated client-side sample numbers).

   • Require paired UTC ISO-8601 `from`/`to` parameters with `from < to` (same-day filters expand to full-day UTC bounds).

   • Export CSV using UTF-8 with BOM (`text/csv;charset=UTF-8`) so Vietnamese characters open cleanly in spreadsheet applications.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Administrator is authenticated with `ROLE_ADMIN` via `UC-002 Login`.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • Accurate sales statistics and behavior summaries for the requested period are displayed (and optionally exported as CSV) without modifying store data.

   Failure:

   • No unauthorized operational data is disclosed; failed reads leave all persisted orders and events unchanged.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Related use cases: `UC-030 View Product Sales Overview`; `UC-044 Process Customer Orders`; `UC-002 Login`.

### Implementation and Live Verification

   • **Backend**: `AdminSalesController` (`GET /api/admin/sales/statistics`, `GET /api/admin/sales/statistics/export`), `BehaviorController` (`GET /api/admin/behavior/overview`).

   • **Frontend**: `LiveStatisticsScreen.jsx`, `api/adminSales.js`, `api/adminBehavior.js`.

   • **Live test verification (23/Dec/26)**: Verified `200 OK` as `demo_admin` on `GET /api/admin/sales/statistics`, `GET /api/admin/sales/statistics/export` with `Accept: text/csv` (`text/csv;charset=UTF-8` with BOM and structured `Section,Metric,Value,Currency_Or_Unit` rows), `406 Not Acceptable` when requested with `Accept: application/json` (fixed in `GlobalExceptionHandler`), and `200 OK` on `GET /api/admin/behavior/overview?days=30`.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Admin Sales Statistics dashboard ("Thống kê & Phân tích") showing KPI cards, date range controls, CSV export button, and behavior analytics tab.*

![Figure 1. Admin Sales Statistics dashboard ("Thống kê & Phân tích") showing KPI cards, date range controls, CSV export button, and behavior analytics tab.](../images/uc-051-sales-statistics.png)

