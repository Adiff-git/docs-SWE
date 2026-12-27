# Electronics Store E-commerce Website

# FG-07 \-- 039 \-- View Order History & Details

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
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

   UC-039 — View Order History & Details

## Brief Description

   Customer views their own order history, applies supported filters and opens immutable purchase detail, including payment, voucher, points, timeline and cancellation data where available.

   Functional group: FG-07 — Order Management

   Actor(s): Customer

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Open My Orders. Send GET /api/me/orders with supported page, size, status, sort, from and to; backend scopes query to authenticated owner.

   2\. Display paged list with order number, placed date, current status, price and item summary from response.

   3\. Customer selects an order; GET /api/me/orders/{orderId} retrieves owned order detail.

   4\. System displays order/item purchase-time snapshots, recipient/address, merchandise, voucher discount, shipping fee, payable amount, method, note, pointsUsedVnd and cashPayableVnd as provided.

   5\. Display recorded payment, server-confirmed timeline/latest status, cancellation reason/request and credited points where present; do not invent absent fields.

   6\. Customer may check tracking (UC-040), payment (UC-028) or eligible cancellation (UC-041).

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Empty matching history: display empty state, not mock orders.

   A2. Missing/foreign order: 404; no information leakage.

   A3. Invalid filter/pagination: reject invalid query, prompt correction.

### Additional outcomes and service failures

   A4. Expired session or permission failure: authenticate/deny; network failure: retry, label cached data appropriately.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Read-only, ownership scoped. Historical snapshots are immutable despite catalog/profile changes. VND amounts, payment and order status must be separate.

   • Pagination and filters must use supported API contract; UI may expose a subset.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Authenticated Customer with MANAGE\_ORDER for protected access.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Owned history/detail is displayed or authorized empty/error state; no order/payment/stock mutation.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   UC-040 and UC-041 extend order detail. Related UC-028 and UC-044.

## Implementation and Live Verification

   • **Implementation status**: Backend read APIs and frontend order API wired; reviewed against the current source and UI.

   • **Backend**: `OrderController`, `OrderReadServiceImpl`, `OrderDetailResponse`.

   • **Frontend**: `OrdersScreen.jsx`, `OrderConfirmation.jsx`, `useOrder.js`, `ordersApi.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Basic flow and representative alternative UI (sample data).*

![Figure 1. Basic flow and representative alternative UI (sample data)](../images/uc-039-figure-1.png)

![Figure 1. Basic flow and representative alternative UI (sample data) (part 2)](../images/uc-039-figure-2.png)
