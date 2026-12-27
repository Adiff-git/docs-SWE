# Electronics Store E-commerce Website

# FG-05 \-- 025 \-- Checkout

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Clarified selected-line partial checkout and authoritative revalidation. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Aligned specification with current Backend-SWE implementation and final Use-Case Model. | Trịnh Văn Thành |
| 27/Dec/26 | 1.4 | PA5 final: Documented the inline missing-field alert above the disabled order button (Frontend-SWE `88f1d0f`) and the checkout handoff from the AI assistant (UC-057). Layout aligned with the common use-case template (indented body, `•` bullets, Implementation section listing Backend and Frontend components, figure captions, screenshots in `../images/`). | Trịnh Văn Thành |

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

   UC-025 — Checkout

## Brief Description

   A customer reviews eligible selected cart lines, delivery address, supported payment method, voucher and optional store points before explicitly submitting checkout. COD creates an order immediately; VNPay admits a payment session before order creation.

   Functional group: FG-05 — Checkout & Payment

   Actor(s): Customer; VNPay (online payment, conditional)

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Customer opens checkout from the selected cart items.

   2\. System reads the current owned cart, addresses, active payment methods, available points and store settings. It displays current prices, eligible items and totals; no separate checkout-preview endpoint is assumed.

   3\. Customer selects an owned address and active paymentMethodId, optionally supplies a delivery note, changes cart voucher entitlement (UC-060) or redeems points (UC-061).

   4\. Customer reviews merchandise, voucher discount, configured shipping fee, points and remaining cash payable and explicitly confirms.

   5\. Frontend submits POST /api/me/cart/checkout with addressId, paymentMethodId, optional note and pointsToUse, and a stable Idempotency-Key.

   6\. Backend revalidates ownership, selection, current product/variant availability, stock, voucher, amount and points. Selected ineligible lines are skipped as whole rows when other eligible rows remain; unselected/skipped lines remain.

   7\. For COD, UC-026 returns an order receipt (201). For enabled VNPay, the system returns a payment session and Location (202 while processing); the customer follows UC-027 and UC-028.

   8\. Frontend displays only the authoritative result, including skipped items, receipt or pending payment state.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Missing/foreign delivery address: reject (404 when unavailable), preserve cart; prompt customer to select an owned address. Before submission, while no address or payment method is chosen or the points amount is invalid, the order button stays disabled and an inline alert above it names the missing field ("Vui lòng thêm hoặc chọn địa chỉ giao hàng để đặt hàng.", "Vui lòng chọn phương thức thanh toán để đặt hàng.", "Số điểm sử dụng không hợp lệ.").

   A2. No eligible selected items: reject (422); preserve rows and do not create an order or session.

   A3. Stale price, availability or invalid voucher: backend revalidates; display changed totals/skips or applicable conflict. Do not claim there is a server-side price approval/preview API.

   A4. A selected line held by another active payment session rejects the whole checkout (409 CHECKOUT\_CART\_HELD).

   A5. Unsupported/inactive method or malformed request/key: reject; no successful admission.

   A6. Points or payable amount invalid, or VNPay amount outside supported range: reject without committed admission.

### Additional outcomes and service failures

   A7. On timeout/lost response, retry the identical request with the original key. A changed logical request requires a new key.

   A8. Authentication/authorization failure or conflicting execution: return actual error and preserve uncommitted cart state; do not report success.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Server-owned pricing and fulfillment snapshots; shipping fee comes from Store Settings.

   • Idempotency, partial checkout and payment holds are enforced by Backend, not by disabling the button alone.

   • COD and VNPay payment/session states are distinct; payment method availability is runtime/config dependent.

   • Voucher and points are applied according to backend balance/eligibility and transaction rules.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Customer authenticated with MANAGE\_CHECKOUT; an owned cart and eligible selected item(s) are required for successful checkout; address and method must be valid.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Success and failure states

   • COD: one persisted order and durable receipt, applicable reservations/redemption/points spend and selected-row reconciliation.

   • VNPay: a committed payment session with resource holds; order is created only after verified settlement and successful processing.

   • Failure: no uncommitted order/session is represented as successful.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Related use cases and scope

   UC-026 is included in successful order placement; UC-060 and UC-061 extend checkout. UC-057 Prepare Checkout via AI can submit the same checkout request from the chat assistant after customer confirmation, or hand off to this page. UC-027/028 handle payment and status; UC-010 and UC-023 provide address and cart.

## Implementation and Live Verification

   • **Implementation status**: Backend implemented; Frontend API client implemented; reviewed against the current source and UI.

   • **Backend**: `CheckoutController`, `CheckoutServiceImpl`, `PaymentMethodCatalog`, `CheckoutRequest`.

   • **Frontend**: `CheckoutPage.jsx`, `CheckoutDelivery.jsx`, `CheckoutPayment.jsx`, `CheckoutSummary.jsx`, `useCheckout.js`, `checkoutApi.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. COD checkout review and explicit confirmation.*  
![Figure 1. COD checkout review and explicit confirmation](../images/uc-025-figure-1.png)

*Figure 2\. Delivery address and payment method selection during checkout.*  
![Figure 2. Delivery address and payment method selection during checkout](../images/uc-025-figure-2.png)

*Figure 3\. Order confirmation reporting that an out-of-stock line was skipped.*  
![Figure 3. Order confirmation reporting that an out-of-stock line was skipped](../images/uc-025-figure-3.png)

*Figure 4\. Checkout blocked because no cart items are selected.*  
![Figure 4. Checkout blocked because no cart items are selected](../images/uc-025-figure-4.png)

*Figure 5\. Mobile checkout.*  
![Figure 5. Mobile checkout](../images/uc-025-figure-5.png)
