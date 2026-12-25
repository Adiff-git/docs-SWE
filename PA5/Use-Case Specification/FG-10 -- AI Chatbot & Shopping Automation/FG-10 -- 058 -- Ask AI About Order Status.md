# Electronics Store E-commerce Website

# FG-10 \-- 058 \-- Ask AI About Order Status

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Mark authenticated AI order lookup as deferred. | Lê Đức Thịnh |
| 21/Dec/26 | 1.3 | PA5: Restored to **Implemented** status — aligned with live `get_my_orders` tool in AI-SWE, JWT forwarding in Backend `ChatService` and live verification as `demo_browse` and `demo_cart`. | Nguyễn Hoàng Gia |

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

   UC-058 — Ask AI About Order Status

## Brief Description

   An authenticated Customer asks the AI assistant about their recent or specific orders, and the assistant retrieves live owned-order records from Backend to report current order status, totals and payment/cancellation state.

   Functional group: FG-10 — AI Chatbot & Shopping Automation

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. Within `UC-052 Chat with AI Assistant`, the signed-in Customer asks about their orders (e.g., *"Kiểm tra đơn hàng của tôi"* or *"Đơn hàng gần nhất đang ở trạng thái nào?"*).

   2\. Backend validates the request and forwards the Customer's `Authorization` bearer token to AI-SWE (`POST /api/v1/chat`).

   3\. AI-SWE invokes the authenticated `get_my_orders` tool, which calls Backend's `GET /api/me/orders` on behalf of the Customer.

   4\. AI-SWE summarizes the returned order numbers, statuses (e.g., `PENDING`, `CONFIRMED`, `SHIPPING`, `COMPLETED`, `CANCELLED`), payable totals and placement dates strictly from the Backend response.

   5\. Frontend displays the grounded order summary in the chat widget; the Customer may also open `UC-039 View Order History & Details` for full order details or cancellation actions.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 1, an unauthenticated Guest asks for order status. AI-SWE does not have a bearer token, declines private order lookup and instructs the Guest to sign in (`UC-002`).

   A2. At step 3, the Customer has no orders yet (or no order matches a mentioned order number). AI-SWE reports that no matching owned order was found without inventing order details.

   A3. At step 1, the Customer asks about another person's order ID. Because `get_my_orders` queries only `/api/me/orders` scoped to the caller's JWT, other users' orders are never accessible.

### Additional outcomes and service failures

   A4. At step 3, the Customer's JWT has expired (`401`) or Backend order lookup fails. AI-SWE reports that order data could not be verified and prompts the Customer to sign in again or check `OrdersPage` directly.

   A5. At step 2–3, AI-SWE or the LLM times out. Backend returns `503` and the chat widget shows a retryable error.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Strictly scope order lookups to the authenticated Customer's own JWT (`/api/me/orders`); never expose another customer's orders or shipping details.

   • Order status lookups are strictly read-only — the AI assistant cannot cancel or modify orders on its own.

   • Report only exact order numbers, amounts and statuses returned by Backend in the current turn.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Customer is signed in (`ROLE_USER`) and has opened the AI Chat Widget (`UC-052`).

   • Backend and AI-SWE are running.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • Accurate, live status information for the Customer's own orders is displayed without modifying order records.

   Failure:

   • No private order data is leaked; unauthenticated or failed lookups show a clear message and leave all orders unchanged.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Extends `UC-052 Chat with AI Assistant` on an authenticated owned-order status request.

   • Related use cases: `UC-039 View Order History & Details`; `UC-040 Track Order Status`; `UC-041 Cancel Order`.

### Implementation and Live Verification

   • **AI Service**: `agent/tools/shopping_actions.py` (`get_my_orders`), `tests/test_my_orders.py`.

   • **Backend**: `ChatController`, `ChatService` (Authorization header forwarding), `OrderController` (`GET /api/me/orders`).

   • **Frontend**: `ChatWidget.jsx`, `assistantApi.js`.

   • **Live test verification (21/Dec/26)**: Verified live `200 OK` on `POST /api/chat` with `"Kiểm tra đơn hàng của tôi"` (`demo_browse`, `verified=true`) and `"Kiểm tra đơn hàng gần nhất của tôi"` (`demo_cart`), and verified Guest requests receive a safe unauthenticated response without leaking order data.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Authenticated AI order status lookup ("Kiểm tra đơn hàng gần nhất của tôi") reporting live order `DEMO-00177697`, status `SHIPPING`, and payable total.*

![Figure 1. Authenticated AI order status lookup ("Kiểm tra đơn hàng gần nhất của tôi") reporting live order `DEMO-00177697`, status `SHIPPING`, and payable total.](../images/uc-058-ai-order-status.png)

