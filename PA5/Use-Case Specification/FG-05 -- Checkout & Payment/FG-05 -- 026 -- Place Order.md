# Electronics Store E-commerce Website

# FG-05 \-- 026 \-- Place Order

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Added stable idempotency/retry and unknown-outcome requirements for order placement. | Project team (editorial update) |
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

   UC-026 — Place Order

## Brief Description

   Records an order exactly once for a logical checkout attempt. COD placement is immediate; VNPay converts a verified payment session into an order, not a second customer placement request.

   Functional group: FG-05 — Checkout & Payment

   Actor(s): Customer; System; VNPay (conditional)

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. UC-025 submits POST /api/me/cart/checkout with a customer-scoped Idempotency-Key (16–128 characters: A–Z, a–z, 0–9, underscore or hyphen).

   2\. Backend checks durable receipts and checkout claims, checks fingerprint compatibility, and obtains a transaction-scoped idempotency fence for new execution.

   3\. Backend locks and validates customer/cart/address/catalog/inventory/voucher/points as applicable; calculates current totals and shipping fee, and prepares immutable purchase snapshots.

   4\. COD: create one order, reserve inventory for included lines, redeem the selected eligible voucher and spend points if requested; reconcile purchased cart lines and persist receipt in the same transaction.

   5\. COD returns 201 Created with order Location and receipt. The exact retry returns the original 201 receipt without repeated resource changes.

   6\. VNPay: claim the key, capture quote and hold resources, create a payment session (202 while processing); no order exists solely from admission.

   7\. After verified payment evidence, the payment processing service creates the order and reconciles holds, voucher, points, purchased cart lines and receipt. Exact replay returns the same payment session (202 processing or 200 terminal).

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Same key with different normalized request fingerprint (addressId, paymentMethodId, note, pointsToUse) returns 409; cart state and amount are not direct fingerprint fields.

   A2. Same key in-progress without committed outcome: conflict; retry safely when allowed.

   A3. No eligible items, invalid address/method, held lines, invalid points/voucher or amount: reject without committing a successful order.

   A4. VNPay failure, expiry or uncertain evidence: do not create an order prematurely; reconcile or release holds according to payment state.

### Additional outcomes and service failures

   A5. Lost response: reuse original key and request; never infer payment success from a browser return or issue a fresh checkout automatically.

   A6. Replayed historical receipts follow stored receipt-version compatibility rules; newly submitted requests use current fingerprint semantics.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Order, item, address, price, voucher, shipping and points snapshots must be consistent; no duplicated stock reservation, voucher redemption, points spend or order.

   • COD receipt and VNPay checkout claim/session are distinct durable outcomes. Order creation is not proof of COD payment.

   • Concurrency uses transaction boundaries, deterministic locking and a PostgreSQL-backed idempotency fence.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Valid authenticated checkout request accepted through UC-025; for VNPay order creation, verified successful payment and an eligible session are required.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Success and failure states

   • COD: one order and receipt are committed; initial state and payment reflect COD rules.

   • VNPay admission: session returned; settlement creates one order only if processing succeeds.

   • A rejected, failed or uncertain attempt is not falsely reported as a completed order.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Included by UC-025 on successful checkout; related UC-027, UC-028, UC-039, UC-061.

## Implementation and Live Verification

   • **Implementation status**: Backend and frontend API wiring implemented; reviewed against the current source and UI.

   • **Backend**: `CheckoutController`, `CheckoutServiceImpl`, `CheckoutValidator`, `CheckoutPaymentServiceImpl`.

   • **Frontend**: `CheckoutPage.jsx`, `useCheckout.js`, `checkoutApi.js`, `OrderConfirmation.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Confirmed order with COD unpaid.*  
![Figure 1. Confirmed order with COD unpaid](../images/uc-026-figure-1.png)

*Figure 2\. Submission in progress.*  
![Figure 2. Submission in progress](../images/uc-026-figure-2.png)

*Figure 3\. Not pictured: the current UI has no dedicated screen for an unknown submission outcome (specified in text only).*

*Figure 4\. Mobile confirmed order.*  
![Figure 4. Mobile confirmed order](../images/uc-026-figure-3.png)
