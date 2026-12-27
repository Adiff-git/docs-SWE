# Electronics Store E-commerce Website

# FG-07 \-- 043 \-- Request Refund

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Mark refund request as upcoming. | Lê Đức Thịnh |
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

   UC-043 — Request Refund

## Brief Description

   Historical standalone request-refund use case is not an independent PA5 API. Actual refund behavior is credit to the internal points wallet on approved VNPay order cancellation, handled by UC-063 and UC-044.

   Functional group: FG-07 — Order Management

   Actor(s): Customer; Administrator

   Priority: Optional / Superseded standalone use case

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. No executable standalone Request Refund action in final PA5 Model.

   2\. For eligible confirmed VNPay order, Customer follows UC-063 using the cancellation endpoint and required reason.

   3\. Administrator reviews via UC-044; approval cancels eligible order, releases relevant inventory reservations and credits qualifying cash payable plus points used to wallet once.

   4\. System records REFUNDED cancellation request and credited amount; customer views result in order detail.

   5\. There is no assertion of direct VNPay transfer, item-level refund or electronic return flow.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Ineligible order or unauthorized request: reject according to UC-063.

   A2. Reject cancellation request: no refund credit; order remains in its actual current state.

   A3. Duplicate approval: recorded result, no second credit.

### Additional outcomes and service failures

   A4. Direct refund to original payment instrument or partial return/refund is outside implemented flow; do not advertise it.

   A5. COD cancellation returns spent points when applicable through UC-062.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Credit to points is not an external provider refund. Ledger and order cancellation are transactional; no independent refund request entity is assumed.

   • Preserve historical prototype only for traceability; test refund-to-points under UC-063/044.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • For supported refund-to-points, eligible paid VNPay order/cancellation and admin approval per UC-063/044; standalone UC-043 not applicable.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Supported cancellation approval records exactly one points credit; no unsupported gateway refund or item-return status is claimed.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Removed as independent use case in PA5 Model; superseded by UC-063 and UC-044; related UC-028 and UC-039.

## Implementation and Live Verification

   • **Implementation status**: Standalone request/partial item refund not implemented; refund-to-points for eligible paid cancellations is implemented elsewhere.

   • **Backend**: `OrderCancellationServiceImpl`, `AdminCancellationRequestController`, `PointWalletService`.

   • **Frontend**: `OrderAftercare.jsx` (refund-to-points credit notice only).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Admin VNPay cancellation requests queue ("Yêu cầu hủy đơn đã thanh toán (VNPAY)") where refund-to-points is decided — related flow.*  

![Figure 1. Admin VNPay cancellation requests queue ("Yêu cầu hủy đơn đã thanh toán (VNPAY)") where refund-to-points is decided — related flow](../images/uc-043-figure-1.png)

*Figure 2\. Admin order detail showing payment, refund/credit fields and the status history — related flow.*  

![Figure 2. Admin order detail showing payment, refund/credit fields and the status history — related flow](../images/uc-043-figure-2.png)
