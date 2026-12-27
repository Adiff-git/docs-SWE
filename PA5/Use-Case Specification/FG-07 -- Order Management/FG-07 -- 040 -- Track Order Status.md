# Electronics Store E-commerce Website

# FG-07 \-- 040 \-- Track Order Status

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Align order status and tracking with Backend enum. | Lê Đức Thịnh |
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

   UC-040 — Track Order Status

## Brief Description

   Customer reads server-confirmed order fulfillment status and available timeline from owned order detail, not courier tracking unsupported by the Backend.

   Functional group: FG-07 — Order Management

   Actor(s): Customer

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Open owned order via My Orders (UC-039).

   2\. Request GET /api/me/orders/{orderId}; read current order status, timeline and latest confirmed status timestamp when present.

   3\. Display the exact status vocabulary: PENDING, CONFIRMED, SHIPPING, COMPLETED, CANCELLED or FAILED.

   4\. Display recorded timeline/status event timestamps; show cancellation request status and payment status separately if present.

   5\. Customer may refresh details to retrieve latest server-confirmed state.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Unknown/foreign order: 404; no status leak.

   A2. No timeline or shipment metadata for historical order: show only available verified data; do not fabricate packing, delivery or carrier tracking ID.

   A3. Pending VNPay cancellation request does not equal order CANCELLED: display actual order and request states separately.

### Additional outcomes and service failures

   A4. Unknown status or request error: show neutral/last verified information and retry; no inferred completion.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Tracking is read-only, ownership scoped; no unsupported external shipping integration claimed.

   • Fulfillment, payment session and cancellation request states are independent. Status changes originate from actual persisted order transitions.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Authenticated Customer; owned order exists for successful read.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Authoritative status and available timeline displayed; no state mutation.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Extends UC-039; related UC-044 and UC-028.

## Implementation and Live Verification

   • **Implementation status**: Backend order status/timeline read model and frontend order client exist; the customer order-detail page shows the current status but does not render the timeline returned by the backend; reviewed against the current source and UI.

   • **Backend**: `OrderStatus`, `OrderController`, `OrderDetailResponse`, `OrderTimelineEvent`.

   • **Frontend**: `OrderConfirmation.jsx` (status timeline), `orderDisplay.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Basic flow and representative alternative UI (sample data).*

![Figure 1. Basic flow and representative alternative UI (sample data)](../images/uc-040-figure-1.png)

![Figure 1. Basic flow and representative alternative UI (sample data) (part 2)](../images/uc-040-figure-2.png)
