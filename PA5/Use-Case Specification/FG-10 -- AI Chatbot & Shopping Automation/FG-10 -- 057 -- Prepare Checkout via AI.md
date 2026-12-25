# Electronics Store E-commerce Website

# FG-10 \-- 057 \-- Prepare Checkout via AI

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 21/Dec/26 | 1.3 | PA5: Aligned with live `propose_place_order` and `propose_express_checkout` confirmation-gated `PendingAction` flows and `/checkout` handoff verified on running stack. | Nguyễn Hoàng Gia |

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
    - [Application Screens](#application-screens)

# Use-Case Name

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

   UC-057 — Prepare Checkout via AI

## Brief Description

   An authenticated Customer asks the AI assistant to prepare checkout for their current cart (or initiate 1-Click Express Checkout for a chosen product), receiving confirmation-gated `PendingAction` proposals that transition the Customer into `UC-025 Checkout` for final address, payment-method and order confirmation.

   Functional group: FG-10 — AI Chatbot & Shopping Automation

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. Within `UC-052 Chat with AI Assistant`, the signed-in Customer requests checkout preparation (e.g., *"Tiến hành đặt hàng giỏ hàng hiện tại của tôi"*) or express checkout for a specific item.

   2\. Backend forwards the request and Customer's `Authorization` bearer token to AI-SWE.

   3\. AI-SWE inspects the Customer's live cart via `get_my_cart` (and for express checkout, resolves product variant + best eligible voucher via `find_best_voucher`).

   4\. AI-SWE invokes `propose_place_order` (or `propose_express_checkout`, which chains `ADD_TO_CART`, optional `APPLY_VOUCHER` and `PLACE_ORDER`) and returns confirmation-gated `PendingAction` items (`requiresConfirmation: true`) with an itemized summary and estimated payable total in VND.

   5\. Frontend (`ChatWidget.jsx`) displays the confirmation card(s) detailing the estimated total and proposed checkout step.

   6\. Upon explicit Customer confirmation, Frontend executes any preceding cart/voucher actions and navigates to `/checkout` (`assistantApi.js`) carrying the proposed checkout payload state (`addressId`, `paymentMethodId`, `note`) so the Customer completes final order placement in `UC-025` / `UC-026`.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 1, a Guest requests checkout preparation. AI-SWE declines and prompts the Guest to sign in (`UC-002`).

   A2. At step 3, the Customer's cart is empty or has no selected purchasable items. AI-SWE informs the Customer that the cart has no checkout-ready items and does not emit a `PLACE_ORDER` action.

   A3. At step 5, the Customer cancels the checkout confirmation card. The System leaves the Customer in the chat without navigating or placing any order.

### Additional outcomes and service failures

   A4. At step 6, an item becomes out of stock or a voucher becomes invalid before checkout completes. The standard `UC-025 Checkout` validation catches the conflict and displays the exact reason.

   A5. At step 3–4, AI-SWE or Backend times out. Backend returns `503` without placing any order or altering cart state.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Never submit `POST /api/me/cart/checkout` automatically inside an AI turn; always require explicit Customer confirmation and hand off to `/checkout` (`UC-025` / `UC-026`) for final payment and order placement.

   • Base the estimated checkout total shown in the `PendingAction` summary strictly on live Backend cart totals.

   • Preserve Customer control over shipping address, payment method (COD / VNPay) and loyalty points redemption on the checkout screen.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Customer is authenticated (`ROLE_USER`).

   • The Customer has at least one eligible item in their cart (or specifies an in-stock product for express checkout).

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • After Customer confirmation, any approved express-checkout cart/voucher updates are applied and the Customer lands on `/checkout` ready to confirm and place the order (`UC-025`, `UC-026`).

   Failure:

   • No order is placed and no cart or payment mutation occurs without explicit confirmation.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Extends `UC-052 Chat with AI Assistant` on a checkout preparation or express-checkout request.

   • Related use cases: `UC-025 Checkout`; `UC-026 Place Order`; `UC-027 Make Payment`; `UC-056 Manage Shopping Cart via AI`.

### Implementation and Live Verification

   • **AI Service**: `agent/tools/shopping_actions.py` (`propose_place_order`, `propose_express_checkout`, `get_my_cart`, `find_best_voucher`).

   • **Backend**: `ChatController`, `ChatService`, `CheckoutController`.

   • **Frontend**: `ChatWidget.jsx`, `assistantApi.js` (`PLACE_ORDER` navigation to `/checkout`).

   • **Live test verification (21/Dec/26)**: Verified live `200 OK` on `POST /api/chat` with `"Tiến hành đặt hàng giỏ hàng hiện tại của tôi"` as `demo_cart`, returning `pendingActions: [{"actionType": "PLACE_ORDER", "requiresConfirmation": true, "summary": "Xác nhận đặt hàng (tổng dự kiến 18950000 VND) và chuyển sang thanh toán", "payload": {"addressId": null, "paymentMethodId": null, "note": null}}]`.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. AI checkout preparation ("Tiến hành đặt hàng giỏ hàng hiện tại của tôi") rendering the confirmation-gated `PLACE_ORDER` Shopping Action card ("Đi tới thanh toán" / "Hủy").*

![Figure 1. AI checkout preparation ("Tiến hành đặt hàng giỏ hàng hiện tại của tôi") rendering the confirmation-gated `PLACE_ORDER` Shopping Action card ("Đi tới thanh toán" / "Hủy").](../images/uc-057-ai-checkout-action.png)

