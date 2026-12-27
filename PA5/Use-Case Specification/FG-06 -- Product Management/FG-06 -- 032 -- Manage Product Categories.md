# Electronics Store E-commerce Website

# FG-06 \-- 032 \-- Manage Product Categories

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Clarify category administration status and primary actions. | Lê Đức Thịnh |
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

   UC-032 — Manage Product Categories

## Brief Description

   Administrator manages hierarchical categories through supported create, edit and delete operations; taxonomy revisions protect cross-product consistency.

   Functional group: FG-06 — Product Management

   Actor(s): Administrator

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. List categories through GET /api/admin/catalog/categories; open category detail and obtain category/taxonomy revision.

   2\. Create via POST /api/admin/catalog/categories using valid normalized name and optional parent with required taxonomy precondition.

   3\. Edit via PATCH /api/admin/catalog/categories/{id}; supply expectedVersion and expectedTaxonomyVersion and changed name/parent. Explicit null parent moves to root where permitted.

   4\. Delete via DELETE /api/admin/catalog/categories/{id} with current revision query parameters after confirmation.

   5\. Backend validates hierarchy, references, uniqueness and affected taxonomy/catalog integrity, then returns current state/revisions or no content for delete; reload UI.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Duplicate normalized sibling name or malformed name: reject.

   A2. Parent absent or proposed parent is self/descendant: reject invalid hierarchy.

   A3. Category still referenced by a Product, child Category or Voucher: reject deletion (409); no silent reassignment.

   A4. Stale category/taxonomy version: conflict; reload.

### Additional outcomes and service failures

   A5. Unauthorized or unavailable category/backend: show actual error; preserve confirmed taxonomy.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Categories form valid acyclic hierarchy; changes cannot invalidate published aggregates or silently break references. Delete is not a generic deactivate toggle.

   • Current revision tokens and atomic taxonomy adjustments protect concurrent mutations.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Eligible ROLE\_ADMIN; existing category/parent as required and current revision tokens.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Valid taxonomy operation persists and returns authoritative version; invalid/dependency conflict leaves existing state unchanged.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Related UC-031, UC-034, UC-049 and catalog browse/filter workflows.

## Implementation and Live Verification

   • **Backend**: `AdminCategoryController`, `AdminCategoryServiceImpl`.

   • **Frontend**: `LiveTaxonomyScreen.jsx` (kind="categories"), `api/adminCatalog.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

   • **Live test verification (27/Dec/26)**: Logged in as `demo_admin`: in `/admin/categories` created `QA Test Category` under `Loa`, renamed it and deleted it through the confirmation dialog; the taxonomy returned to the original 10 categories (taxonomy version counter advanced from v3 to v6). Alternative flows: a duplicate sibling name returned `409 CATALOG_NAME_CONFLICT`, making a category its own parent returned `422`, a stale version returned `409`, and deleting `Loa` (still referenced by products) returned `409` “Category still has Products, child Categories, or Vouchers” with the category unchanged.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Basic flow and representative alternative UI (sample data).*

![Figure 1. Basic flow and representative alternative UI (sample data)](../images/uc-032-figure-1.png)

![Figure 1. Basic flow and representative alternative UI (sample data) (part 2)](../images/uc-032-figure-2.png)
