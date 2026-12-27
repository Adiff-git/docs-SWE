# Electronics Store E-commerce Website

# FG-06 \-- 036 \-- Manage Product Specifications

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Distinguish catalog specifications from admin mutation. | Lê Đức Thịnh |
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

   UC-036 — Manage Product Specifications

## Brief Description

   Administrator reads or replaces a typed technical specification document of a particular Product Variant.

   Functional group: FG-06 — Product Management

   Actor(s): Administrator

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Open variant editor within selected product.

   2\. Read specifications via GET /api/admin/catalog/products/{productId}/variants/{variantId}/specifications; obtain document and current Product/taxonomy revisions.

   3\. Edit typed values under schema\_version 1; use backend-supported fact structure and keys.

   4\. On explicit save, send PUT on the same endpoint with the replacement specification document plus required revisions.

   5\. Backend validates parent/variant, schema and values; validates aggregate constraints and persists replacement, returning updated variant/version.

   6\. Reload product detail or comparison; only currently available validated data is displayed.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Malformed document, invalid schema version, unsupported type or null values: reject; false and zero are data, not missing fields.

   A2. Empty valid values map clears that addressed variant's facts when permitted; it does not clear siblings.

   A3. Missing variant, wrong parent, archived restriction or stale revisions: reject.

### Additional outcomes and service failures

   A4. Missing facts in catalog/AI comparison: report unavailable; do not infer values.

   A5. Auth/service failure: keep previously stored document intact.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Specifications are variant-level; no independent product-level mutation is assumed. PUT replaces the addressed specification document only.

   • Facts must remain typed, stable and validated. Revision checks prevent lost updates.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Eligible ROLE\_ADMIN; Product/Variant exists, valid revision tokens and valid schema.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Valid replacement persists only for addressed variant; no unrelated spec changes.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Extends UC-034; related Product Detail, Compare Products and AI comparison.

## Implementation and Live Verification

   • **Backend**: `AdminVariantController`, `AdminVariantServiceImpl`, `AdminCatalogRequestReader`.

   • **Frontend**: `LiveVariantPanel.jsx`, `LiveProductEditor.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

   • **Live test verification (27/Dec/26)**: Logged in as `demo_admin`: a variant created in the editor with the spec `battery_hours = 12` (number) read back through `GET …/specifications`; `PUT` replaced the document with string, boolean, number and quantity (`0.5 kg`) facts, a document with `false` and `0` values kept both values, and an empty `values` map cleared the variant's facts. Alternative flows: a `null` value and `schema_version` 9 returned `422` “Invalid technical specifications”, and a stale revision returned `409`; the previous document stayed intact after each rejection.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Admin variant editor technical-specification rows (key, type, value, unit) for a laptop variant — basic flow.*  

![Figure 1. Admin variant editor technical-specification rows (key, type, value, unit) for a laptop variant — basic flow](../images/uc-036-figure-1.png)
