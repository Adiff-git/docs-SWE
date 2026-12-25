# Electronics Store E-commerce Website — Chạm Tech

# FG-07 \-- 063 \-- Request VNPay Order Cancellation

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

UC-063 — Request VNPay Order Cancellation

## Brief Description

Customer requests cancellation of a confirmed paid VNPay order. Administrator review determines cancellation and wallet credit; submitting a request alone does not cancel or refund.

Functional group: FG-07 — Order Management

Actor(s): Customer; Administrator (review)

Priority: Core / Concrete specialization of UC-041

PA5 implementation status: Backend request/review/refund-to-points implementation and frontend clients available; reviewed against the current source and UI.

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

1\. Customer opens owned CONFIRMED VNPay order and chooses Request Cancellation.

2\. Customer supplies nonblank reason (up to 500 Unicode code points after normalization) and confirms request.

3\. Send POST /api/me/orders/{orderId}/cancel. Backend locks owned order, checks paid-method/state and existing request.

4\. Backend creates or returns the open REQUESTED cancellation request and returns 202; order remains CONFIRMED until eligible approval.

5\. Customer reads latest cancellation request/credited amount via GET /api/me/orders/{orderId}.

6\. Administrator reviews list/detail and approves or rejects through UC-044.

7\. On eligible approval, Backend atomically cancels order, releases applicable reservations, credits total qualifying cash payable and used points to points wallet once, records REFUNDED and admin audit.

8\. On rejection Backend records REJECTED and preserves order state. Customer can submit a new request if still eligible.

## Alternative Flows

## Input validation and business-rule alternatives

A1. Missing or blank reason/invalid input: reject 400\.

A2. Not CONFIRMED for new request or other conflicting state: 409; unknown/foreign order: 404\.

A3. Duplicate submission when request open: 202 same request; approved/refunded replay: 200 recorded request.

A4. Duplicate approval/rejection: recorded compatible decision; conflicting review returns 409\.

## Additional outcomes and service failures

A5. Open request blocks conflicting fulfillment advancement/completion; resolve request before those transitions.

A6. Auth/network error: reload order detail to determine actual request/credit; never infer refund from 202\.

A7. No standalone return/partial refund or direct VNPay transfer; points credit is internal only.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

• Lock order then request/resources and wallet according to service; one approved credit per order, no duplicate stock release.

• Order status remains CONFIRMED during open request; REQUESTED, REJECTED and REFUNDED are independent request states.

• Refund-to-points is not a gateway refund; admin review and audit are required for customer-request flow.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

• Authenticated Customer owns a VNPay order; CONFIRMED for a new request and valid nonblank reason; eligible admin for review.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

• Open request: 202, no cancellation/credit yet. Approved: order CANCELLED, request REFUNDED and one qualifying wallet credit. Rejection: REJECTED without credit.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

Specializes UC-041; related UC-039/040, UC-028 and UC-044. Supersedes standalone UC-043 for this supported scenario.

Implementation evidence: Backend-SWE main, commit 6072c1e (reviewed 23 December 2026); Frontend-SWE main, commit 7314188\. Code inspection and UI screenshots do not establish passed acceptance tests or reviewer approval.

Source code:

[order/controller/OrderController.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/order/controller/OrderController.java)

[order/controller/admin/AdminCancellationRequestController.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/order/controller/admin/AdminCancellationRequestController.java)

[order/service/impl/OrderCancellationServiceImpl.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/order/service/impl/OrderCancellationServiceImpl.java)

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE main `ce8c9f9`, Backend-SWE main `c2473bc`, local demo data) on 25/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

   • **Live test verification (25/Dec/26)**: As `demo_admin`, approved request #1 for paid VNPay order `DEMO-V55-VNPAY-APPROVE` (order #178539) and rejected request #2 for `DEMO-V55-VNPAY-REJECT` (order #178540). As `demo_cancellation`, `GET /api/me/orders/178539` returned `status: CANCELLED`, request `REFUNDED`, `creditedVnd: 2045000`, and the points balance rose from 0 to 2,045,000. Order #178540 stayed `CONFIRMED` with request `REJECTED`; the customer then submitted a new request (#3, `REQUESTED`) while the order remained `CONFIRMED`. A duplicate `POST /api/me/orders/178540/cancel` returned `202` with the same request #3 (A3).

*Figure 1. Customer "Yêu cầu hủy đơn" dialog for paid VNPay order DEMO-V55-VNPAY-REJECT: the order pauses while awaiting review, the reason is required ("bắt buộc"), and the 2.045.000-point credit is shown only as the expected outcome if approved.*

![Figure 1. Customer "Yêu cầu hủy đơn" dialog for paid VNPay order DEMO-V55-VNPAY-REJECT: the order pauses while awaiting review, the reason is required ("bắt buộc"), and the 2.045.000-point credit is shown only as the expected outcome if approved.](../images/uc-063-request-dialog.png)

*Figure 2. After the 202 response the order stays confirmed and shows "Đang chờ duyệt yêu cầu hủy" with the submission date and reason; no refund is claimed.*

![Figure 2. After the 202 response the order stays confirmed and shows "Đang chờ duyệt yêu cầu hủy" with the submission date and reason; no refund is claimed.](../images/uc-063-request-pending.png)

*Figure 3. Administrator "Yêu cầu hủy đơn đã thanh toán (VNPAY)" list (UC-044) with status filters and two REQUESTED ("Chờ duyệt") requests.*

![Figure 3. Administrator "Yêu cầu hủy đơn đã thanh toán (VNPAY)" list (UC-044) with status filters and two REQUESTED ("Chờ duyệt") requests.](../images/uc-063-admin-requests.png)

*Figure 4. Approve dialog for request #1 explaining that approval cancels the order, releases reserved stock and credits the full paid amount to the customer's points wallet without calling the VNPay gateway.*

![Figure 4. Approve dialog for request #1 explaining that approval cancels the order, releases reserved stock and credits the full paid amount to the customer's points wallet without calling the VNPay gateway.](../images/uc-063-admin-approve-dialog.png)

*Figure 5. Request #1 recorded as "Đã duyệt & hoàn điểm" with "Đã hoàn ví điểm: 2.045.000đ", decision time and administrator id (audit).*

![Figure 5. Request #1 recorded as "Đã duyệt & hoàn điểm" with "Đã hoàn ví điểm: 2.045.000đ", decision time and administrator id (audit).](../images/uc-063-admin-approved.png)

*Figure 6. Customer view of the approved order: "Đã hoàn vào ví điểm (VNPAY) 2.045.000đ" and the "Đã hoàn điểm" card crediting 2.045.000 points.*

![Figure 6. Customer view of the approved order: "Đã hoàn vào ví điểm (VNPAY) 2.045.000đ" and the "Đã hoàn điểm" card crediting 2.045.000 points.](../images/uc-063-customer-refunded.png)

*Figure 7. Reject dialog for request #2 with an optional rejection reason sent back to the customer.*

![Figure 7. Reject dialog for request #2 with an optional rejection reason sent back to the customer.](../images/uc-063-admin-reject-dialog.png)

*Figure 8. Customer view after rejection: "Yêu cầu hủy bị từ chối" with the administrator's reason; the order stays confirmed and "Yêu cầu hủy đơn" is available again.*

![Figure 8. Customer view after rejection: "Yêu cầu hủy bị từ chối" with the administrator's reason; the order stays confirmed and "Yêu cầu hủy đơn" is available again.](../images/uc-063-customer-rejected.png)

PA5 Use-Case Model
