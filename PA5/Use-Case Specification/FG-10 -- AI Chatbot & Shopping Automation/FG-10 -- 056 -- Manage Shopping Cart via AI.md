# Electronics Store E-commerce Website

# FG-10 \-- 056 \-- Manage Shopping Cart via AI

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 21/Dec/26 | 1.3 | PA5: Aligned with confirmation-gated `PendingAction` (`ADD_TO_CART`, `APPLY_VOUCHER`), live `shopping_actions.py` tools, `ChatWidget` confirmation cards and live test verification. | Nguyễn Hoàng Gia |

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

   UC-056 — Manage Shopping Cart via AI

## Brief Description

   An authenticated Customer inspects their shopping cart, finds the best applicable voucher, or asks the AI assistant to add an item or apply a voucher; all cart-mutating requests produce confirmation-gated `PendingAction` cards that execute real cart APIs only after explicit Customer approval.

   Functional group: FG-10 — AI Chatbot & Shopping Automation

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. Within `UC-052 Chat with AI Assistant`, the signed-in Customer asks to inspect their cart (e.g., *"Xem giỏ hàng hiện tại của tôi"*), find the best voucher, add a product variant to cart, or apply a voucher code.

   2\. Backend forwards the request and Customer's `Authorization` bearer token to AI-SWE.

   3\. For read-only cart/voucher inspection, AI-SWE calls `get_my_cart` and/or `find_best_voucher` against Backend and summarizes live cart items, subtotal, stock health and eligible vouchers.

   4\. For cart mutations (add item or apply voucher), AI-SWE validates candidate product/variant or voucher details and emits a `PendingAction` (`actionType: ADD_TO_CART` or `APPLY_VOUCHER`, `requiresConfirmation: true`, `summary`, `payload`) via `propose_add_to_cart` or `propose_apply_voucher`.

   5\. Frontend (`ChatWidget.jsx`) renders a Shopping Action confirmation card showing the exact proposed change and Confirm / Cancel buttons.

   6\. The Customer clicks Confirm. Frontend executes the corresponding authenticated Backend API (`POST /api/me/cart/items` for `ADD_TO_CART`, or `PUT /api/me/cart/voucher` for `APPLY_VOUCHER`), invalidates the cart query cache and displays confirmation feedback in the chat.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 1, an unauthenticated Guest asks to view or modify their cart. AI-SWE declines private cart access and instructs the Guest to sign in (`UC-002`) first.

   A2. At step 4, the requested product variant is out of stock, ambiguous (multiple variants without selection), or the voucher is ineligible. AI-SWE does not emit an invalid action and explains the constraint or asks the Customer to pick a variant.

   A3. At step 6, the Customer clicks Cancel on the Shopping Action card. The Frontend dismisses the pending action without calling any cart mutation endpoint.

### Additional outcomes and service failures

   A4. At step 6, the Backend cart API rejects the confirmed action (e.g., stock exhausted or voucher expired between proposal and confirmation). The Frontend displays the API error message on the card and leaves the cart in its authoritative Backend state.

   A5. At step 3–4, multi-step LLM + tool execution exceeds the Backend proxy timeout. Backend returns `503 Shopping assistance unavailable` without mutating the cart, and the Customer can retry.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • **Human-in-the-loop safety**: AI-SWE must never directly mutate `/api/me/cart/**`; every mutation must be returned as a `PendingAction` with `requiresConfirmation: true` and executed by the Frontend only upon explicit user click.

   • All cart totals, stock availability and voucher eligibility must come from live Backend responses.

   • Cart badge and Cart page state must stay synchronized with TanStack React Query invalidation after a confirmed action.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Customer is authenticated (`ROLE_USER`).

   • The AI Chat Widget (`UC-052`) is open and Backend + AI-SWE are operational.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • For inspection: live cart contents and voucher eligibility are summarized accurately.

   • For confirmed mutations: the item is added or voucher is applied in the Customer's Backend cart (`UC-023`, `UC-060`, `UC-024`) and reflected across the storefront.

   Failure:

   • Declined, cancelled, timed-out or rejected proposals leave the Customer's persisted cart unchanged.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Extends `UC-052 Chat with AI Assistant` on an authenticated cart inspection or approved cart-update request.

   • Related use cases: `UC-023 Manage Shopping Cart`; `UC-060 Manage Cart Voucher`; `UC-024 Apply Discount Code`; `UC-057 Prepare Checkout via AI`.

### Implementation and Live Verification

   • **AI Service**: `agent/tools/shopping_actions.py` (`get_my_cart`, `find_best_voucher`, `propose_add_to_cart`, `propose_apply_voucher`).

   • **Backend**: `ChatController`, `CartController`, `CartVoucherController`.

   • **Frontend**: `ChatWidget.jsx`, `assistantApi.js`.

   • **Live test verification (23/Dec/26)**: Verified `200 OK` (`catalogVerified=true`) on `POST /api/chat` as `demo_cart` for *"Xem giỏ hàng hiện tại của tôi"*, *"Thêm SAMSUNG 45W Wall Charger vào giỏ hàng giúp tôi"* (`PendingAction: ADD_TO_CART`, `requiresConfirmation=true`), and *"Áp dụng mã giảm giá DEMO_PERCENT cho giỏ hàng của tôi"* (`PendingAction: APPLY_VOUCHER`, `requiresConfirmation=true`, `walletEntitlementId: 15`), with zero silent cart mutations and passing tests in `AI-SWE/tests/test_shopping_actions.py` and `Frontend-SWE/tests/components/ChatWidget.test.jsx`.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Authenticated AI cart inspection ("Xem giỏ hàng hiện tại của tôi") showing live selected cart items, subtotal, active voucher, and best-voucher recommendation.*

![Figure 1. Authenticated AI cart inspection ("Xem giỏ hàng hiện tại của tôi") showing live selected cart items, subtotal, active voucher, and best-voucher recommendation.](../images/uc-056-ai-cart.png)

