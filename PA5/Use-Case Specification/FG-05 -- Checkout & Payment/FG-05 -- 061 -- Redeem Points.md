# Electronics Store E-commerce Website

# FG-05 \-- 061 \-- Redeem Points

# Version 1.1

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 19/Dec/26 | 1.0 | Initial PA5 specification aligned with current Backend and PA5 Model | Trịnh Văn Thành |
| 27/Dec/26 | 1.1 | PA5 final: Layout aligned with the common use-case template (indented body, `•` bullets, Implementation section listing Backend and Frontend components, figure captions, screenshots in `../images/`). | Trịnh Văn Thành |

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

   UC-061 — Redeem Points

## Brief Description

   Customer applies a chosen amount of store wallet points to the current checkout. A point represents one VND; this is a checkout input, not an independent transfer.

   Functional group: FG-05 — Checkout & Payment

   Actor(s): Customer

   Priority: Core (conditional extension of Checkout)

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Customer opens checkout and views current points balance (GET /api/me/points).

   2\. Customer chooses optional pointsToUse; omitted, null or zero means no points.

   3\. Frontend displays the proposed reduction of cash payable after voucher discount and configured shipping fee.

   4\. On explicit checkout confirmation, submit pointsToUse with the checkout body and stable Idempotency-Key.

   5\. Backend validates integral nonnegative VND points, available balance and maximum allowable payable amount; it locks/holds or spends points according to COD or VNPay flow.

   6\. For COD, points are spent atomically with successful order creation. For VNPay, points are held during the payment session and converted/released according to resolution.

   7\. Display authoritative points used, remaining cash payable and resulting receipt/session.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Invalid fractional, negative, excessive or insufficient points: reject without unauthorized balance mutation.

   A2. Same checkout key with different normalized points amount: conflict; a changed checkout needs a new key.

   A3. VNPay payable amount outside provider range after points: reject admission; customer may adjust selection.

### Additional outcomes and service failures

   A4. Failed/expired session releases applicable holds through reconciliation; no unsupported balance transfer.

   A5. Cancelled COD returns spent points where applicable; paid VNPay cancellation approved by admin credits qualifying payment value to points (UC-062/063/044).

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Balance/ledger integrity, ownership, idempotent checkout and transaction/hold semantics; do not infer points from UI preview.

   • Points use is optional and cannot be spent twice under concurrent requests.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Authenticated Customer with an eligible checkout; sufficient points balance for nonzero redemption.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Success and failure states

   • Successful checkout or session records exact points used and cash payable; failure does not commit an unauthorized points spend.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Extends UC-025; related UC-026, UC-027, UC-028 and UC-062/063.

## Implementation and Live Verification

   • **Implementation status**: Backend points and checkout support implemented; checkout API wiring present; reviewed against the current source and UI.

   • **Backend**: `CheckoutRequest`, `CheckoutValidator`, `CheckoutServiceImpl`, `PointWalletService`.

   • **Frontend**: `CheckoutPayment.jsx`, `CheckoutSummary.jsx`, `useCheckout.js`.

   • **Live test verification (25/Dec/26)**: As `demo_checkout` (balance 250,000 points), entered 200,000 points on `/checkout` and placed a COD order (`ORD-178542`). `GET /api/me/orders/178542` returned `payment.pointsUsedVnd: 200000`, `amountVnd: 1165000`, and `GET /api/me/points` dropped from 250,000 to 50,000. Entering 300,000 points was blocked in the UI with the maximum-allowed message (A1).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE main `ce8c9f9`, Backend-SWE main `c2473bc`, local demo data) on 25/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1. Checkout payment section showing the points balance ("có 250.000 điểm"), 200,000 points entered, and the order summary reducing the cash payable by "Điểm tích lũy −200.000đ" to 1.165.000đ after voucher and shipping.*

![Figure 1. Checkout payment section showing the points balance ("có 250.000 điểm"), 200,000 points entered, and the order summary reducing the cash payable by "Điểm tích lũy −200.000đ" to 1.165.000đ after voucher and shipping.](../images/uc-061-checkout-points.png)

*Figure 2. Alternative flow A1: entering 300,000 points (more than the balance) shows "Chỉ có thể dùng tối đa 250.000 điểm." and the summary no longer applies the points.*

![Figure 2. Alternative flow A1: entering 300,000 points (more than the balance) shows "Chỉ có thể dùng tối đa 250.000 điểm." and the summary no longer applies the points.](../images/uc-061-points-over-balance.png)

*Figure 3. Order receipt for COD order ORD-178542 showing the authoritative "Điểm đã dùng 200.000đ" and "Chưa thanh toán (COD) 1.165.000đ" returned by the Backend.*

![Figure 3. Order receipt for COD order ORD-178542 showing the authoritative "Điểm đã dùng 200.000đ" and "Chưa thanh toán (COD) 1.165.000đ" returned by the Backend.](../images/uc-061-order-points-receipt.png)
