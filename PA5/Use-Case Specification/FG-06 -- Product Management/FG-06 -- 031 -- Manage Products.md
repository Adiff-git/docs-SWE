# Electronics Store E-commerce Website

# FG-06 \-- 031 \-- Manage Products

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Clarify incomplete admin product management and separate actions. | Lê Đức Thịnh |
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

   UC-031 — Manage Products

## Brief Description

   Administrator lists, creates and edits catalog products and explicitly manages publication lifecycle while preserving product identity and historical order snapshots.

   Functional group: FG-06 — Product Management

   Actor(s): Administrator

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Open product administration; list/filter via GET /api/admin/catalog/products; load detail by ID and current revision tokens.

   2\. For create, submit POST /api/admin/catalog/products with valid name and category, optional description/brand and relevant preconditions. Backend creates DRAFT product.

   3\. For edit, submit PATCH /api/admin/catalog/products/{id} with editable fields and expectedVersion/expectedTaxonomyVersion (plus expectedBrandVersion when assigning a changed brand); omitted editable fields preserve current values.

   4\. Manage variants, gallery, specifications and stock in their own related operations.

   5\. Choose publish, unpublish, archive or restore and explicitly confirm; POST /api/admin/catalog/products/{id}/{action} with current revisions.

   6\. Backend validates lifecycle and aggregate constraints, performs atomic mutation and returns updated product detail/version; UI refreshes authoritative state.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Missing/invalid fields or references: reject without mutation; brand/category dependency errors are shown.

   A2. Invalid publication requirements or forbidden transition: reject; DRAFT/PUBLISHED/UNPUBLISHED/ARCHIVED states are distinct. Restore targets DRAFT, not automatic publication.

   A3. Stale Product or Taxonomy revision: conflict, reload and review before resubmission.

### Additional outcomes and service failures

   A4. Invalid role/authentication, unavailable resource or service: do not claim saved state.

   A5. Do not expose hard-delete of products; archive/unpublish are explicit actions.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • UUID identity and historical order snapshots remain stable. Product aggregate revisions guard concurrent edits, including nested variant/gallery/specification writes.

   • Public visibility follows publication rules; archived products have restricted mutations.

   • No generic idempotency key or arbitrary state update is assumed for these versioned admin commands.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Eligible ROLE\_ADMIN; valid taxonomy references and current required revision tokens for existing products.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • A successful mutation persists one validated product update and returns current revisions; failed mutation leaves prior state intact.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   UC-034 and UC-035 extend UC-031 in PA5 Model; related UC-032/033, UC-036 and UC-037.

## Implementation and Live Verification

   • **Backend**: `AdminProductController`, `AdminProductServiceImpl`, `AdminCatalogRequestReader`.

   • **Frontend**: `LiveProductsScreen.jsx`, `LiveProductEditor.jsx`, `api/adminCatalog.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

   • **Live test verification (27/Dec/26)**: Logged in as `demo_admin`: submitting `/admin/products/new` without a category was rejected with “Vui lòng chọn danh mục.”; with name, category and brand it created a `DRAFT` product (v0) and opened the editor. After adding a variant (UC-034) and a primary image (UC-035), `Publish` in the UI changed the status to `PUBLISHED` and the product appeared in the public product search. API checks: `unpublish`, `archive` and `restore` returned `UNPUBLISHED`, `ARCHIVED` and `DRAFT` (restore does not republish); `restore` on a published product returned `409 CATALOG_INVALID_TRANSITION`, a stale `expectedVersion` returned `409 CATALOG_STALE_VERSION`, editing an archived product returned `409`, and `PATCH` of the description and removal of the brand succeeded. The test product cannot be hard-deleted (no such operation), so it was left `ARCHIVED` and hidden from the storefront.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Current UI for the basic flow and one example alternative state.*

![Figure 1. Current UI for the basic flow and one example alternative state](../images/uc-031-figure-1.png)

![Figure 1. Current UI for the basic flow and one example alternative state (part 2)](../images/uc-031-figure-2.png)
