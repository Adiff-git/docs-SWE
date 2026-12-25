# Electronics Store E-commerce Website — Chạm Tech

# FG-07 \-- 062 \-- Cancel COD Order Immediately

Version 1.0 — PA5

# Revision History

19/Dec/26 \| 1.0 \| Initial PA5 specification aligned with current Backend and PA5 Model \| Trịnh Văn Thành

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
  - [Application Screens](#application-screens)

# Use-Case Name

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

UC-062 — Cancel COD Order Immediately

## Brief Description

Customer directly cancels an eligible COD order without requiring administrator review.

Functional group: FG-07 — Order Management

Actor(s): Customer

Priority: Core / Concrete specialization of UC-041

PA5 implementation status: Backend immediate COD cancellation and frontend cancellation client implemented; reviewed against the current source and UI.

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

1\. Customer opens owned COD order detail (UC-039) and sees eligibility based on PENDING or CONFIRMED state.

2\. Customer chooses Cancel Order, optionally provides reason and confirms.

3\. System sends POST /api/me/orders/{orderId}/cancel with optional reason.

4\. Backend validates reason, ownership and current state under transaction/lock, applies immediate cancellation, releases applicable managed reservations, returns points spent on order if applicable and records cancellation timestamp/reason.

5\. Backend returns 204\. Frontend reloads detail and displays confirmed CANCELLED state.

6\. Valid replay for already CANCELLED COD order returns 204 without a second stock release or points credit.

## Alternative Flows

## Input validation and business-rule alternatives

A1. Order is SHIPPING, COMPLETED, FAILED or otherwise ineligible: 409; preserve state.

A2. Unknown or foreign order: 404; no disclosure.

A3. Malformed or excessively long reason: reject per backend validation.

A4. Concurrent state change: recheck under lock, return actual conflict or valid recorded outcome.

## Additional outcomes and service failures

A5. Authentication/authorization failure or lost response: retrieve authoritative owned detail before claiming cancelled.

A6. VNPay order uses UC-063, not immediate cancellation.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

• Cancellation reason optional, max 500 Unicode code points after normalization; no duplicate resource release or points ledger credit.

• Do not claim cash was refunded to an original payment instrument. COD payment and inventory follow persisted state.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

• Authenticated Customer owns COD order; PENDING or CONFIRMED for new cancel; valid CANCELLED replay permitted.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

• Order CANCELLED, managed reservation released once, spent points credited where applicable; 204/no body. Failed action has no unsupported side effect.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

Specializes UC-041; extends order detail via UC-039; related UC-037 and UC-044.

Implementation evidence: Backend-SWE main, commit 6072c1e (reviewed 23 December 2026); Frontend-SWE main, commit 7314188\. Code inspection and UI screenshots do not establish passed acceptance tests or reviewer approval.

Source code:

[order/controller/OrderController.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/order/controller/OrderController.java)

[order/service/impl/OrderCancellationServiceImpl.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/order/service/impl/OrderCancellationServiceImpl.java)

[order/service/impl/OrderServiceImpl.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/order/service/impl/OrderServiceImpl.java)

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE main `ce8c9f9`, Backend-SWE main `c2473bc`, local demo data) on 25/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

   • **Live test verification (25/Dec/26)**: As `demo_checkout`, cancelled PENDING COD order `ORD-178542` (200,000 points used) with reason "Không còn nhu cầu". `GET /api/me/orders/178542` returned `status: CANCELLED` with `cancelledAt` and the reason; the points balance returned from 50,000 to 250,000. Replaying `POST /api/me/orders/178542/cancel` returned `204` and the balance stayed at 250,000 (no second credit).

*Figure 1. Owned PENDING COD order ORD-178542 detail with points used and the "Hủy đơn hàng" action available.*

![Figure 1. Owned PENDING COD order ORD-178542 detail with points used and the "Hủy đơn hàng" action available.](../images/uc-062-cod-order-detail.png)

*Figure 2. Cancel dialog stating the order is cancelled immediately on confirmation, previewing the refund of 200.000 points, with an optional reason ("Không còn nhu cầu") and "Giữ đơn hàng" / "Xác nhận hủy" actions.*

![Figure 2. Cancel dialog stating the order is cancelled immediately on confirmation, previewing the refund of 200.000 points, with an optional reason ("Không còn nhu cầu") and "Giữ đơn hàng" / "Xác nhận hủy" actions.](../images/uc-062-cancel-dialog.png)

*Figure 3. Order detail reloaded after the 204 response, showing the confirmed "Đã hủy" state and the recorded cancellation reason.*

![Figure 3. Order detail reloaded after the 204 response, showing the confirmed "Đã hủy" state and the recorded cancellation reason.](../images/uc-062-order-cancelled.png)

*Figure 4. Cancelled order summary with the "Đã hoàn điểm" card: "Đã cộng 200.000 điểm vào Ví điểm".*

![Figure 4. Cancelled order summary with the "Đã hoàn điểm" card: "Đã cộng 200.000 điểm vào Ví điểm".](../images/uc-062-points-refunded.png)

PA5 Use-Case Model
