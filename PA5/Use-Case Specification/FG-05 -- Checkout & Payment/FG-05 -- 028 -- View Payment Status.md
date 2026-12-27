# Electronics Store E-commerce Website

# FG-05 \-- 028 \-- View Payment Status

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Distinguished payment status read models from order status. | Project team (editorial update) |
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

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

   UC-028 — View Payment Status

## Brief Description

   Displays authoritative payment-session status before or after online order creation and recorded payment data from an owned order. It does not itself settle a payment.

   Functional group: FG-05 — Checkout & Payment

   Actor(s): Customer

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Customer opens online payment return, confirmation, or owned order detail.

   2\. For VNPay session, Frontend can verify browser return parameters via GET /api/payments/vnpay/return, then retrieve GET /api/me/checkout/payments/{paymentId} with authenticated ownership.

   3\. System displays status, totalVnd, pointsUsedVnd, cash amount, quote/expiry information and payment URL/order receipt when supplied by the current session.

   4\. Customer sees processing states (AWAITING\_PAYMENT, RECONCILING, PAYMENT\_REVIEW) separately from resolved outcomes (ORDER\_CREATED, FAILED, EXPIRED, RECOVERY\_CREDITED) as supplied by Backend.

   5\. For an existing order, GET /api/me/orders/{orderId} exposes the order/payment record separately from fulfillment status, including paid timestamp when available.

   6\. Customer may refresh authoritative data; if an order receipt exists, open UC-039.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Unknown/foreign payment or order: reject without exposing other customers' records.

   A2. Pending, reconciling or review: do not label as failed or paid solely from a redirect.

   A3. Unverified return parameters: show neutral/unverified state and rely on authenticated session lookup.

   A4. No payment record available for historical data: display unavailable, never fabricate.

### Additional outcomes and service failures

   A5. Network error or expired auth: show retry/sign-in and label stale data as last retrieved.

   A6. Failed/expired payment: show recorded result and allow only supported new checkout flow, never silently re-charge.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Read-only; no settlement or mutation of order/payment/stock.

   • Display monetary values in VND and distinct payment, fulfillment and cancellation state labels.

   • Only server-confirmed timestamps, receipts and status are authoritative.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Customer authenticated for owned status retrieval; valid paymentId or orderId exists for success.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Success and failure states

   • Displays latest authorized confirmed status, without creating an order, changing payment state or leaking another user's information.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Related UC-025–027, UC-039, UC-040, UC-063; no separate UC-029 assumed in PA5 model.

## Implementation and Live Verification

   • **Implementation status**: Backend implemented and Frontend GET/status handling exists; reviewed against the current source and UI.

   • **Backend**: `CheckoutPaymentController`, `PaymentSessionResponse`, `VnpayIpnController`, `OrderDetailResponse`.

   • **Frontend**: `PaymentReturnPage.jsx`, `OrderConfirmation.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. COD unpaid status at placement.*  
![Figure 1. COD unpaid status at placement](../images/uc-028-figure-1.png)

*Figure 2\. Order detail with recorded payment status — sample data.*  
![Figure 2. Order detail with recorded payment status — sample data](../images/uc-028-figure-2.png)
