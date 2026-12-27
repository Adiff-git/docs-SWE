# Electronics Store E-commerce Website

# FG-10 \-- 057 \-- Prepare Checkout via AI

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 21/Dec/26 | 1.3 | PA5: Aligned with live `propose_place_order` and `propose_express_checkout` confirmation-gated `PendingAction` flows and `/checkout` handoff verified on running stack. | Nguyễn Hoàng Gia |
| 27/Dec/26 | 1.4 | PA5 final: Aligned with chat ordering (AI-SWE `18c04e6`–`da6e5f4`, Frontend-SWE `11adfd1`): `get_checkout_options`, multi-item `PLACE_ORDER` with required points question, confirmed order placement from the chat (COD receipt / VNPay redirect), COD-only auto-placement and `/checkout` fallback. | Trịnh Văn Thành |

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

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

   UC-057 — Prepare Checkout via AI

## Brief Description

   An authenticated Customer asks the AI assistant to order products or the current cart. The assistant reads the Customer's checkout options, asks how many loyalty points to use, and returns a confirmation-gated `PLACE_ORDER` proposal. After the Customer confirms, the chat places the order through the standard checkout API: a COD order returns a receipt in the chat and a VNPay order redirects to the payment page. When the proposal cannot be completed in the chat, the Customer is handed off to `UC-025 Checkout`.

   Functional group: FG-10 — AI Chatbot & Shopping Automation

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. Within `UC-052 Chat with AI Assistant`, the signed-in Customer asks to order one or more products or the items in the cart (e.g., *"Đặt 2 chuột Logitech trong giỏ, thanh toán khi nhận hàng"*).

   2\. Backend forwards the request and the Customer's `Authorization` bearer token to AI-SWE.

   3\. AI-SWE resolves the exact items: from the live cart via `get_my_cart` when the Customer refers to the cart, otherwise from catalog variants. It reads the default address, active payment methods, points balance and shipping fee via `get_checkout_options`.

   4\. If the Customer has a points balance and has not said how many points to use, the assistant asks first and waits for the answer.

   5\. AI-SWE invokes `propose_place_order` with the items (variant, quantity, catalog unit price), `points_to_use`, payment method (COD or VNPAY), optional voucher (or the best eligible wallet voucher), optional note and the default address. It verifies the variant IDs against the cart/catalog and returns one `PLACE_ORDER` `PendingAction` (`requiresConfirmation: true`) with an itemized summary, points and estimated payable total in VND.

   6\. Frontend (`ChatWidget.jsx`) shows the confirmation card with the button "Đặt hàng" (COD) or "Thanh toán qua VNPAY" and a Cancel option.

   7\. The Customer confirms. Frontend (`assistantOrder.js`) puts exactly the proposed items and quantities in the cart and selects only them, applies the proposed voucher, and submits `POST /api/me/cart/checkout` with the address, payment method, note, `pointsToUse` and a new `Idempotency-Key`.

   8\. For COD, the chat shows "Đã đặt hàng thành công." with the order number, cash payable and a link to the order (`UC-026`). For VNPay, the System opens the payment session page and redirects the Customer to VNPay (`UC-027`, `UC-028`).

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 1, a Guest asks to order. The assistant asks the Guest to sign in (`UC-002`); confirming an action without a session shows "Vui lòng đăng nhập để thực hiện thao tác này."

   A2. At step 3, the cart has no selected purchasable items or a requested product has no in-stock variant. The assistant explains this and does not emit a `PLACE_ORDER` action.

   A3. At step 5, the Customer's own latest message asked to order immediately with COD (e.g., *"đặt luôn"*). AI-SWE sets `autoExecute: true` and Frontend places the order without a further click, but only after re-checking that the resolved payment method is COD; otherwise the Customer must confirm or complete the order on `/checkout`. VNPay orders are never auto-placed.

   A4. At step 6, the Customer cancels the card. No cart change, order or payment occurs.

   A5. At step 7, the proposal has no items, no matching active payment method or the Customer has no shipping address. Frontend selects the proposed lines in the cart and navigates to `/checkout` with the proposal state, where the Customer completes `UC-025`.

### Additional outcomes and service failures

   A6. At step 7, Backend rejects the checkout (held cart, voucher no longer applicable, no eligible items, amount limit or stock conflict). The chat shows the specific reason (e.g., "Voucher đã chọn không còn áp dụng được.") and no order is reported as placed.

   A7. At steps 3–5, AI-SWE, the LLM or Backend times out or exceeds the tool budget. Backend returns `503` and the chat offers a retry without placing any order or altering the cart.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • AI-SWE never mutates the cart, order or payment itself; it only returns proposals. Frontend executes them through the same Backend APIs as `UC-023`/`UC-025`.

   • An order is placed only after explicit Customer confirmation, or by auto-placement that is limited to COD and to a Customer message that explicitly asks to order now; the COD check is enforced by Frontend, not trusted from the model.

   • Points are never assumed: `points_to_use` is required and must come from the Customer's answer (0 when not used).

   • Item prices, points and totals in the proposal come from live Backend data; Backend revalidates everything at checkout.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Customer is authenticated (`ROLE_USER`).

   • The requested items are in stock, or the cart has at least one selected eligible item.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • COD: one order is created with the proposed items, points and voucher, and its receipt is shown in the chat.

   • VNPay: a payment session is created and the Customer is redirected to VNPay; the order is created after verified payment (`UC-027`).

   • Fallback: the Customer lands on `/checkout` with the proposed lines selected.

   Failure:

   • No order is placed and no cart or payment mutation occurs without confirmation; a rejected checkout is reported with its reason.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Related use cases and scope

   • Extends `UC-052 Chat with AI Assistant` on an order or checkout request.

   • Related use cases: `UC-025 Checkout`; `UC-026 Place Order`; `UC-027 Make Payment`; `UC-061 Redeem Points`; `UC-056 Manage Shopping Cart via AI`.

## Implementation and Live Verification

   • **AI Service**: `agent/tools/shopping_actions.py` (`get_my_cart`, `get_checkout_options`, `find_best_voucher`, `propose_place_order`, `propose_express_checkout`; `explicit_order_intent` gate for `autoExecute`), `agent/prompts/system.py` (points question, cart-first rule).

   • **Backend**: `ChatController`, `ChatService`, `CheckoutController` (`POST /api/me/cart/checkout`), `CartController`, `CartVoucherController`.

   • **Frontend**: `ChatWidget.jsx` (confirmation card, auto-execute, order result), `assistantApi.js` (`PLACE_ORDER` execution and `/checkout` fallback), `assistantOrder.js` (`placeAssistantOrder`).

   • **Live test verification (21/Dec/26)**: Verified `200 OK` on `POST /api/chat` with `"Tiến hành đặt hàng giỏ hàng hiện tại của tôi"` as `demo_cart`, returning a confirmation-gated `PLACE_ORDER` pending action. The in-chat order placement added on 25/Dec/26 is covered by `tests/test_place_order.py` (AI-SWE) and `AssistantOrder.test.jsx` / `ChatWidget.test.jsx` (Frontend-SWE).

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. AI checkout preparation ("Tiến hành đặt hàng giỏ hàng hiện tại của tôi") rendering the confirmation-gated `PLACE_ORDER` Shopping Action card ("Đi tới thanh toán" / "Hủy").*

   *Note: this screen was captured on 22/Dec/26, before in-chat order placement; the confirm button now reads "Đặt hàng" (COD) or "Thanh toán qua VNPAY" and places the order as described in steps 6–8.*

![Figure 1. AI checkout preparation ("Tiến hành đặt hàng giỏ hàng hiện tại của tôi") rendering the confirmation-gated `PLACE_ORDER` Shopping Action card ("Đi tới thanh toán" / "Hủy").](../images/uc-057-ai-checkout-action.png)

