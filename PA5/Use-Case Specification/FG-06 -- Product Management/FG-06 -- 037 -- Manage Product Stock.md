# Electronics Store E-commerce Website

# FG-06 \-- 037 \-- Manage Product Stock

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Clarify inventory implementation versus admin stock workflow. | Lê Đức Thịnh |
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

   UC-037 — Manage Product Stock

## Brief Description

   Administrator views variant stock and audit history and makes authorized replenishments or corrections without violating inventory reservations.

   Functional group: FG-06 — Product Management

   Actor(s): Administrator

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. List inventory via GET /api/admin/inventory/variants; open detail via /{variantId} and history via /{variantId}/history with pagination.

   2\. System displays authoritative on-hand, reserved and available quantities and status as returned by Backend.

   3\. Choose replenish or correct. Enter signed integer delta and reason; replenishment requires positive delta, correction nonzero delta.

   4\. Submit POST /api/admin/inventory/variants/{variantId}/replenishments or /corrections with operationId, delta and reason.

   5\. Backend validates target, command and stock constraints; applies atomic operation and journals it with actor and operation identity.

   6\. Refresh balances and history from backend response; exact replay of committed operation does not add inventory again.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Invalid operationId, quantity or reason: reject; no journal entry for a successful mutation is fabricated.

   A2. Correction would cause negative/invalid balance or violate reserved capacity: conflict/validation failure.

   A3. Missing or archived variant: reject; archived inventory read-only.

   A4. Reused operationId with incompatible command or concurrent change: conflict; retrieve current state.

### Additional outcomes and service failures

   A5. Lost response: retry the same logical command with same operationId, not a new one.

   A6. Unauthorized or unavailable service: do not claim stock changed.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Distinguish on-hand, reserved and available. Checkout uses reservation, release and consumption, not generic stock overwrite.

   • Use operation identity and atomic journal \+ balance operations; enforce integrity under concurrent checkout/admin edits.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Eligible ROLE\_ADMIN; target variant writable and valid adjustment.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Atomic adjustment and corresponding journal entry; exact replay returns recorded result; invalid adjustment leaves inventory unchanged.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Related UC-025/026, UC-031/034, UC-062/063 and UC-044.

## Implementation and Live Verification

   • **Backend**: `AdminInventoryMutationController`, `AdminInventoryReadController`, `AdminInventoryMutationService`, `InventoryServiceImpl`.

   • **Frontend**: `LiveInventoryScreen.jsx`, `LiveStockDialog.jsx`, `api/adminInventory.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

   • **Live test verification (27/Dec/26)**: Logged in as `demo_admin`: `/admin/inventory?q=QA-SPK` listed the new variant at 0 on hand; replenishing 20 (API) then 5 (UI dialog “Nhập kho bổ sung”) and correcting −5 gave 20 on hand and a journal of REPLENISHMENT +20, CORRECTION −5 and REPLENISHMENT +5 with admin and reason. Alternative flows: replaying the same `operationId` returned the recorded result without adding stock again, reusing it with different input returned `409`, a negative replenishment and a zero correction returned `422`, a correction below reserved stock returned `409`, and a customer token returned `403`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Admin inventory screen ("Quản lý tồn kho") listing variants with on-hand, reserved and available stock — basic flow.*  

![Figure 1. Admin inventory screen ("Quản lý tồn kho") listing variants with on-hand, reserved and available stock — basic flow](../images/uc-037-figure-1.png)

*Figure 2\. Stock adjustment dialog with current on-hand/reserved/available values, reason, quantity and note fields — basic flow.*  

![Figure 2. Stock adjustment dialog with current on-hand/reserved/available values, reason, quantity and note fields — basic flow](../images/uc-037-figure-2.png)
