# Electronics Store E-commerce Website

# FG-07 \-- 041 \-- Cancel Order

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Specify cancellation eligibility, idempotence and inventory effects. | Lê Đức Thịnh |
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

   UC-041 — Cancel Order

## Brief Description

   Abstract customer cancellation use case in PA5. It dispatches by recorded payment method to UC-062 (COD immediate cancellation) or UC-063 (VNPay request requiring administrator review).

   Functional group: FG-07 — Order Management

   Actor(s): Customer; Administrator (review in UC-063/044)

   Priority: Core / Abstract

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Customer opens owned order detail and chooses cancellation where eligible.

   2\. System identifies recorded payment method and validates current state; customer confirms action and provides reason according to method.

   3\. Send POST /api/me/orders/{orderId}/cancel.

   4\. For COD, execute UC-062; valid immediate cancellation/replay returns 204\.

   5\. For VNPay, execute UC-063; an eligible request returns 202 and remains subject to admin approval; replay of refunded request returns 200\.

   6\. Reload order detail and show actual order/cancellation request and credited points where available.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Unowned/missing order: 404\.

   A2. Invalid reason, status or malformed request: reject; COD and VNPay eligibility differ.

   A3. Repeated request uses recorded result according to method; no double cancellation, release or credit.

### Additional outcomes and service failures

   A4. Reject unauthorized/expired auth; timeout: read authoritative order/request state before claiming success.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Do not show a single unconditional cancellation outcome. VNPay requires nonblank reason and confirmed order for new customer request; COD immediate rule differs.

   • Inventory and points changes follow the concrete cancellation transaction. Refund-to-points is not a provider refund.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Authenticated Customer; owned order; applicable method-specific conditions.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • One concrete flow succeeds or a valid recorded replay is returned; rejected action does not imply cancellation.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Extends UC-039; generalized by UC-062 and UC-063; UC-044 reviews paid cancellation. UC-043 standalone refund removed from final Model.

## Implementation and Live Verification

   • **Implementation status**: Implemented as method-dependent endpoint and concrete child use cases; not a separate third cancellation operation.

   • **Backend**: `OrderController`, `OrderCancellationServiceImpl`, `OrderServiceImpl`.

   • **Frontend**: `OrderAftercare.jsx` (`CancelOrder`), `orderDisplay.js` (`getCancelOrderEligibility`).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Basic flow and representative alternative UI (sample data).*

![Figure 1. Basic flow and representative alternative UI (sample data)](../images/uc-041-figure-1.png)

![Figure 1. Basic flow and representative alternative UI (sample data) (part 2)](../images/uc-041-figure-2.png)
