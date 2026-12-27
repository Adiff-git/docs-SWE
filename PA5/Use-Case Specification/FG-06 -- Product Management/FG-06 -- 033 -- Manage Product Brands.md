# Electronics Store E-commerce Website

# FG-06 \-- 033 \-- Manage Product Brands

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Clarify brand administration status and primary actions. | Lê Đức Thịnh |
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

   UC-033 — Manage Product Brands

## Brief Description

   Administrator manages manufacturer/brand records by listing, creating, renaming or deleting unreferenced brands.

   Functional group: FG-06 — Product Management

   Actor(s): Administrator

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. List brands using GET /api/admin/catalog/brands and open detail to read immutable code, name and current version.

   2\. Create via POST /api/admin/catalog/brands using valid immutable code and normalized brand name.

   3\. Rename via PATCH /api/admin/catalog/brands/{id} with expectedVersion and new name.

   4\. After explicit confirmation delete via DELETE /api/admin/catalog/brands/{id} with expectedVersion in query.

   5\. Backend validates uniqueness and dependencies and returns current brand/version or 204 for deletion; reload selectors and list.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Blank/invalid name/code, duplicate normalized name or code: reject.

   A2. Brand still referenced by any Product: 409 dependency conflict, not a silent deletion/deactivation.

   A3. Stale version: reject conflict and refresh.

### Additional outcomes and service failures

   A4. Missing/foreign resource or unauthorized access: show error; preserve last confirmed list.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Brand code is immutable; no unsupported activation flag or automatic product reassignment.

   • Integrity protects Product references; concurrency uses current expectedVersion.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Eligible ROLE\_ADMIN; for mutation of existing brand, valid ID and current version.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Brand create/rename/delete is persisted only if valid; failed operation does not erase dependent data.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Related UC-031 and public catalog filters.

## Implementation and Live Verification

   • **Backend**: `AdminBrandController`, `AdminBrandServiceImpl`.

   • **Frontend**: `LiveTaxonomyScreen.jsx` (kind="brands"), `api/adminCatalog.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

   • **Live test verification (27/Dec/26)**: Logged in as `demo_admin`: in `/admin/brands` created brand `qa-test-brand` through the form, then renamed it (`PATCH`, version 0 → 1) and deleted it (`204`); the brand list returned to its original 25 brands. Alternative flows: a duplicate code and a duplicate name each returned `409`, a blank name returned `400`, a stale `expectedVersion` returned `409`, and deleting `Apple` (referenced by products) returned `409` “Brand still has Product references” with the brand unchanged.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Basic flow and representative alternative UI (sample data).*

![Figure 1. Basic flow and representative alternative UI (sample data)](../images/uc-033-figure-1.png)

![Figure 1. Basic flow and representative alternative UI (sample data) (part 2)](../images/uc-033-figure-2.png)
