# Electronics Store E-commerce Website

# FG-06 \-- 038 \-- Import Product Data

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Distinguish developer bootstrap from admin import feature. | Lê Đức Thịnh |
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

   UC-038 — Import Product Data

## Brief Description

   Historical optional scope: administrator-facing catalog file import with preview and commit was proposed in PA3/PA4. PA5 does not implement this as an administrator feature.

   Functional group: FG-06 — Product Management

   Actor(s): Administrator

   Priority: Optional / Deferred

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. No executable customer/admin Basic Flow exists in the final application for this use case.

   2\. Historical proposed flow (not acceptance criteria): upload structured catalog data, validate records, preview changes, approve import and review result.

   3\. Current catalog administration uses UC-031–037 for supported operations. Demo dataset initialization is performed separately by authorized developers using setup/bootstrap tooling.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. User opens a mock/prototype import screen: do not assert a live import or persisted changes.

   A2. Invalid import files, duplicate imports and commit failures remain future design concerns; no supported endpoints are documented.

### Additional outcomes and service failures

   A3. Do not use successful demo bootstrap as evidence of admin import. The setup process has separate operational verification.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • No backend acceptance test should treat import UI as implemented. Preserve historical requirements and prototypes only for traceability.

   • Document optional/deferred status in final scope and test plan.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Not applicable in current PA5 runtime; future implementation needs approved import API and policy.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • No user-facing import is claimed or executed; no fabricated success.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Deferred in PA5 FG-06 Model; UC-031–037 provide live admin catalog functions.

## Implementation and Live Verification

   • **Implementation status**: Deferred in PA5 Use-Case Model. No live administrator file import API found. Developer demo bootstrap exists but is not UC-038.

   • **Backend**: none — no administrator import endpoint; demo data is loaded by separate bootstrap tooling.

   • **Frontend**: none — the live admin route `/admin/products/import` shows the `LivePendingScreen` placeholder ("Nhập CSV sản phẩm").

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Current import screen: placeholder stating that the backend provides no import endpoint.*

![Figure 1. Current import screen: placeholder stating that the backend provides no import endpoint](../images/uc-038-figure-1.png)
