# Electronics Store E-commerce Website

# FG-06 \-- 034 \-- Manage Product Variants & Prices

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Distinguish variant reads/pricing from admin variant editing. | Lê Đức Thịnh |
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

   UC-034 — Manage Product Variants & Prices

## Brief Description

   Administrator manages variant options, SKU, selling prices and enable/disable state within a Product aggregate.

   Functional group: FG-06 — Product Management

   Actor(s): Administrator

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Open product editor and list variants via GET /api/admin/catalog/products/{productId}/variants; obtain Product version and taxonomy version.

   2\. Create new variant via POST on the variants collection with required SKU, options, price and revisions.

   3\. Edit supported variant fields via PATCH /api/admin/catalog/products/{productId}/variants/{variantId}; submit current aggregate revision tokens.

   4\. Enable or disable existing variant via POST .../{variantId}/enable or /disable after confirmation.

   5\. Backend validates ownership, canonical identifiers, exact integer VND selling price, sibling uniqueness and aggregate publication rules; returns updated mutation and revisions.

   6\. Reload authoritative variant data; edit technical specs via UC-036, stock via UC-037.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Invalid SKU, options, money/field values, duplicate or conflicting sibling variant: reject.

   A2. Product/variant missing, mismatched parent, archived restrictions or invalid published aggregate: reject.

   A3. Stale expectedVersion/expectedTaxonomyVersion: conflict; reload instead of overwriting.

### Additional outcomes and service failures

   A4. Invalid auth/role or request failure: preserve prior state.

   A5. No permanent variant deletion is exposed as part of this workflow.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Prices use exact integer VND money semantics. Versioned Product aggregate guards concurrent child mutations.

   • Eligibility and visibility follow product publication and variant enablement; historical purchase price snapshots remain immutable.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Eligible ROLE\_ADMIN; existing editable Product and valid current revision tokens.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Valid variant mutation commits atomically and returns authoritative version; invalid operation leaves prior state unchanged.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Extends UC-031; UC-036 extends variant editing; related UC-037 and checkout pricing.

## Implementation and Live Verification

   • **Backend**: `AdminVariantController`, `AdminVariantServiceImpl`, `AdminCatalogRequestReader`.

   • **Frontend**: `LiveVariantPanel.jsx`, `LiveProductEditor.jsx`, `api/adminCatalog.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

   • **Live test verification (27/Dec/26)**: Logged in as `demo_admin`: in the product editor, a price of `12.5abc` was rejected with “Giá bán phải là số nguyên không âm (VND).”; SKU `QA-SPK-001`, option `color=Black` and price 1,500,000 VND created the variant. API checks: `PATCH` changed the price to 1,750,000 VND, `disable`/`enable` toggled the variant, a duplicate SKU returned `409`, a fractional price returned `422` “Use an exact whole-VND price” and a stale revision returned `409`. Findings: a direct API `PATCH` with a negative price returned `500` (the database check constraint `ck_product_variants_base_price` fired; the UI blocks negative input) and a price of `0` was accepted. The test variant belongs to the archived QA product.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Admin product editor: variant and technical-specification panel ("Biến thể & thông số kỹ thuật") with per-variant SKU, price and status — basic flow.*  

![Figure 1. Admin product editor: variant and technical-specification panel ("Biến thể & thông số kỹ thuật") with per-variant SKU, price and status — basic flow](../images/uc-034-figure-1.png)
