# Electronics Store E-commerce Website

# FG-06 \-- 030 \-- View Product Sales Overview

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Clarify sales-report scope and prototype status. | Lê Đức Thịnh |
| 19/Dec/26 | 1.3 | PA5: Aligned specification with current Backend-SWE implementation and final Use-Case Model. | Trịnh Văn Thành |
| 27/Dec/26 | 1.4 | PA5 final: Layout aligned with the common use-case template (indented body, `•` bullets, Implementation section listing Backend and Frontend components, figure captions, screenshots in `../images/`). | Trịnh Văn Thành |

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
  - [UI Screens](#ui-screens)

# Use-Case Name

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

   UC-030 — View Product Sales Overview

## Brief Description

   Administrator reviews product sales performance from persisted order and catalog records, not sample dashboard metrics.

   Functional group: FG-06 — Product Management

   Actor(s): Administrator

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Administrator opens product sales overview.

   2\. System sends GET /api/admin/sales/overview with supported filters: from, to, page, size, sort, categoryId and q.

   3\. Backend validates authorization and query, reads a consistent report snapshot and aggregates placed, completed and cancelled order events and completed-order sales value/units.

   4\. System displays the requested period, asOf, totals, daily UTC trend and paged product rows; previously unlinked product sales are reported separately where provided.

   5\. Administrator changes filters, sort or page; system reloads report from the API.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Invalid range, unsupported filter, sort or pagination: reject invalid request; keep previous verified data clearly labeled.

   A2. No eligible completed orders: use zero totals/empty rows and zero trend values, not sample data.

   A3. Historical unlinked product records: show separately; do not silently invent current product associations.

### Additional outcomes and service failures

   A4. Missing/invalid credentials or wrong role: deny access; network/service failure: display retry.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Use VND, backend-defined completed-order value and units; do not treat placed orders as revenue.

   • Overview is read-only; period boundaries and daily grouping are UTC. Keep UC-051 sales statistics/export distinct.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Authenticated eligible ROLE\_ADMIN account.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Authorized view presents backend-derived figures for requested filters; no data mutation.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Related UC-031 Manage Products and UC-051 View Sales Statistics.

## Implementation and Live Verification

   • **Backend**: `AdminSalesController`, `AdminSalesRequestReader`, `AdminSalesService`.

   • **Frontend**: `LiveProductOverviewScreen.jsx`, `api/adminSales.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

   • **Live test verification (27/Dec/26)**: Logged in as `demo_admin` in the browser: `/admin/products/overview` showed the 28/Nov–27/Dec period, `asOf`, 11,107 placed / 8,583 completed orders, 27,908 units, 65,025,497,500 VND completed value, the daily trend and 1,352 product rows (136 pages). The 7-day preset and the `Loa` category filter reloaded the report from the API (24 units, 4 completed orders, 2 rows). Alternative flows: an inverted date range and an unsupported `sort` returned `400`; no credentials returned `401` and a customer token (`demo_browse`) returned `403`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Basic flow and representative alternative UI (sample data).*

![Figure 1. Basic flow and representative alternative UI (sample data)](../images/uc-030-figure-1.png)

![Figure 1. Basic flow and representative alternative UI (sample data) (part 2)](../images/uc-030-figure-2.png)
