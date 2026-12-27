# Electronics Store E-commerce Website

# FG-05 \-- 027 \-- Make Payment

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Corrected payment flow to start after order placement; separated COD collection, authoritative settlement and payment status. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Aligned specification with current Backend-SWE implementation and final Use-Case Model. | Trịnh Văn Thành |
| 27/Dec/26 | 1.4 | PA5 final: Layout aligned with the common use-case template (indented body, `•` bullets, Implementation section listing Backend and Frontend components, figure captions, screenshots in `../images/`). Updated implementation status with the VNPay Sandbox result of `TC-025-13`. | Trịnh Văn Thành |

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

   UC-027 — Make Payment

## Brief Description

   Processes payment using the checkout method: COD is collected on completion, while VNPay uses a hosted sandbox payment and verified server-side evidence. VNPay can begin before an order exists.

   Functional group: FG-05 — Checkout & Payment

   Actor(s): Customer; Administrator (COD collection/fulfillment); VNPay Sandbox; System

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Customer selects an active method from GET /api/me/payment-methods during UC-025.

   2\. COD path: checkout creates an unpaid order and receipt; no gateway charge occurs. Customer pays on delivery.

   3\. Administrator completes an eligible COD order through PATCH /api/admin/orders/{orderId}/status; backend finalizes inventory and records COD settlement, with actor confirmation (UC-044).

   4\. VNPay path: checkout admits a session and returns status, amount, payment URL, expiry and Location. Frontend redirects customer to the hosted VNPay Sandbox URL.

   5\. Customer completes or abandons hosted payment. Browser return is checked through GET /api/payments/vnpay/return; this verifies and reports session state but does not mutate it.

   6\. VNPay sends signed server-to-server IPN to GET /api/payments/vnpay/ipn. Backend validates signature, merchant/reference and amount and acknowledges using the provider contract.

   7\. Payment evidence/reconciliation and worker resolve the session. Verified successful evidence permits order creation and resource conversion; customer reads the resulting session/order through UC-028.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. VNPay disabled or runtime integration unavailable: do not offer it in the active methods list.

   A2. Invalid provider signature, reference, amount or untrusted browser data: do not record payment success/create an order based on the invalid evidence.

   A3. Failed or expired session: display authoritative status and release holds when resolved; no order is created from unsuccessful payment.

   A4. Duplicate/concurrent IPN or worker retries: idempotent handling; never duplicate order or resource changes.

   A5. Uncertain provider outcome: remain reconciling or payment review where appropriate; avoid a second charge or checkout.

### Additional outcomes and service failures

   A6. Browser return can precede IPN or settlement; use authenticated payment-status endpoint. A return URL alone is never evidence of paid order.

   A7. Timeout or late evidence: reconcile server evidence; recovery-credit rules apply to eligible late successful payment where order creation cannot proceed. Do not equate recovery credit with gateway refund.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • VNPay Sandbox enabled only with valid configuration; callback IPN requires reachable HTTPS endpoint when enabled.

   • Payment session, order status, order payment record and cancellation request are independent concepts.

   • Sensitive credentials are never exposed. Payment URL and provider evidence are validated server-side; no duplicate debit/credit.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Customer has selected supported method and submitted checkout. COD needs existing eligible order for collection; VNPay requires admitted session and enabled sandbox provider.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Success and failure states

   • COD: unpaid placement becomes paid only when authorized completion confirms collection.

   • VNPay: session resolves to verified order creation, failure/expiry/review or recovery outcome as implemented; no false paid assertion.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Related use cases and scope

   UC-025 chooses method; UC-026 places order; UC-028 reads status; UC-044 confirms COD; UC-063 handles eligible paid cancellation.

## Implementation and Live Verification

   • **Implementation status**: Backend payment implementation and frontend payment-return wiring available. VNPay Sandbox session admission and redirect were verified by `TC-025-13` (Pass, re-run 24/Dec/26); the IPN callback that settles the session needs a publicly reachable HTTPS endpoint.

   • **Backend**: `VnpayIpnController`, `CheckoutPaymentServiceImpl`, `VnpayEvidenceServiceImpl`, `VnpayProperties`, `AdminOrderService`.

   • **Frontend**: `CheckoutPayment.jsx`, `paymentLink.js`, `PaymentReturnPage.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. COD selection — no immediate payment.*  
![Figure 1. COD selection — no immediate payment](../images/uc-027-figure-1.png)

*Figure 2\. Order created with payment unpaid — partial payment-state evidence.*  
![Figure 2. Order created with payment unpaid — partial payment-state evidence](../images/uc-027-figure-2.png)
