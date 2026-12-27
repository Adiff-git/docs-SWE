# Electronics Store E-commerce Website

# FG-07 \-- 044 \-- Process Customer Orders

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Clarify planned admin processing and supported order states. | Lê Đức Thịnh |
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

   UC-044 — Process Customer Orders

## Brief Description

   Administrator processes customer orders through allowed state transitions, confirms COD collection at completion, and reviews paid VNPay cancellation requests with refund-to-points.

   Functional group: FG-07 — Order Management

   Actor(s): Administrator

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Administrator lists GET /api/admin/orders with supported status, orderNumber, from, to, page, size and sort filters; opens detail GET /api/admin/orders/{orderId}.

   2\. System displays customer, immutable purchase/item detail, payment record and admin transitions.

   3\. Administrator explicitly chooses permitted state update; submit PATCH /api/admin/orders/{orderId}/status with status and cancellation reason if applicable.

   4\. Backend validates current state under lock: PENDING → CONFIRMED, CONFIRMED → SHIPPING, eligible SHIPPING → COMPLETED; corresponding valid repeats are no-ops. Conditional cancellation follows allowed COD or VNPay rules.

   5\. Completion consumes applicable reservations; when COD, database payment becomes PAID and admin collection confirmation is recorded. Persist transition audit and return 204\.

   6\. For VNPay cancellation requests, list/detail via /api/admin/order-cancellation-requests, choose approve or reject (POST /{requestId}/approve or /reject).

   7\. Approval of eligible open request cancels the order, releases applicable reservations and credits points once (cash payable plus prior points used), recording REFUNDED request; rejection records REJECTED without refund.

   8\. Administrator may directly cancel an eligible paid VNPay order using current admin order status operation with required reason; code delegates to paid cancellation service. This is not a provider refund.

   9\. Reload authoritative order/request state and audit information.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Illegal status transition, stale order state or ineligible cancellation: 409; no unauthorized mutation.

   A2. An open cancellation request blocks shipping advancement or completion; process request first.

   A3. Invalid reason/status/media type or absent resource: reject according to API.

   A4. Duplicate compatible approval/rejection or completed transition: recorded result/no duplicate inventory or points mutation; conflicting review decision returns conflict.

### Additional outcomes and service failures

   A5. Stock, payment, point ledger or transaction conflict: do not report status update as successful.

   A6. Missing credentials/wrong role or timeout: deny or retrieve authoritative state before retry.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Backend applies transactional state changes, inventory resolution, payment/points ledger and audit records; no fake status from client.

   • Direct VNPay admin cancellation in Java implementation takes precedence over older conflicting Spec Kit contract; reason required, points credit not gateway refund.

   • Separate order, payment and cancellation states; no generic arbitrary transition.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Eligible ROLE\_ADMIN; valid existing order/request and a permitted transition or review decision.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Valid status or review operation commits once with appropriate inventory/payment/points and audit effects; invalid request leaves committed state unchanged.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Related UC-039/040, UC-041/062/063, UC-027 COD settlement, UC-037 inventory. Standalone UC-043 not required.

## Implementation and Live Verification

   • **Implementation status**: Backend admin order and cancellation APIs and frontend clients implemented; reviewed against the current source and UI.

   • **Backend**: `AdminOrderController`, `AdminCancellationRequestController`, `AdminOrderService`, `OrderCancellationServiceImpl`, `OrderCompletionServiceImpl`.

   • **Frontend**: `LiveOrdersScreen.jsx`, `LiveCancellationRequestsScreen.jsx`, `api/adminOrders.js`, `api/adminCancellationRequests.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Basic flow and representative alternative UI (sample data).*

![Figure 1. Basic flow and representative alternative UI (sample data)](../images/uc-044-figure-1.png)

![Figure 1. Basic flow and representative alternative UI (sample data) (part 2)](../images/uc-044-figure-2.png)
