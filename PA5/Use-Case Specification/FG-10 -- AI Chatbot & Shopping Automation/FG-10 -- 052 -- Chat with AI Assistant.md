# Electronics Store E-commerce Website

# FG-10 \-- 052 \-- Chat with AI Assistant

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Align chat flow with implemented API and catalog tools. | Lê Đức Thịnh |
| 21/Dec/26 | 1.3 | PA5: Aligned with live Backend proxy (`POST /api/chat`), AI-SWE orchestrator, `ChatWidget` UI, hydrated product cards, pending-action cards and live verification notes. | Nguyễn Hoàng Gia |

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

   UC-052 — Chat with AI Assistant

## Brief Description

   A Guest or authenticated Customer interacts with the Chạm Tech AI shopping assistant via the floating chat widget to ask electronics shopping questions, receive grounded answers with hydrated product cards and quick-reply suggestions, and trigger specialized shopping extensions (search, recommendations, comparison, cart actions, checkout preparation and order lookup).

   Functional group: FG-10 — AI Chatbot & Shopping Automation

   Actor(s): Catalog Visitor — Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. The Guest or Customer opens the AI Chat Widget from any storefront page.

   2\. The System displays the chat panel, greeting prompt and message input box.

   3\. The actor enters a natural-language question (or selects a quick-reply chip) and sends the message.

   4\. The Frontend sends `POST /api/chat` to Backend with `{ message, sessionId, history }` (including the Customer's `Authorization` bearer token when signed in).

   5\. Backend validates the request (`ChatContract`), forwards it to AI-SWE (`POST /api/v1/chat`), where the LLM orchestrator invokes relevant catalog or authenticated shopping tools against Backend.

   6\. Backend hydrates up to 3 returned product IDs (`RecommendationHydrator`) into live product cards (image, title, price, availability) and returns `{ requestId, sessionId, answer, catalogVerified, products, pendingActions, quickReplies }`.

   7\. The Frontend strips internal grounding notice prefixes (rendering the visual `Đã xác minh catalog` / `Tư vấn chung` badge instead), displays the assistant's reply, hydrated product cards (clickable to `UC-015`), structured quick-reply chips (`quickReplies`) and any confirmation-gated `PendingAction` cards (`UC-056`, `UC-057`).

   8\. The actor continues the multi-turn conversation (client supplies recent `history` on subsequent turns) or closes the widget.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 3, the actor submits a blank message or exceeds maximum message/history bounds. The System prevents empty submission client-side and rejects malformed or oversized payloads (`400`/`422`) server-side.

   A2. At step 5, a Guest asks for an authenticated capability (cart modification, checkout preparation or order status). The assistant declines to access private data and advises signing in (`UC-002`).

   A3. At step 5, the actor asks an out-of-catalog or general electronics question. The assistant answers with a grounded disclaimer without fabricating unavailable Chạm Tech catalog items or prices.

### Additional outcomes and service failures

   A4. At step 5, AI-SWE or the upstream LLM provider times out or is unavailable. Backend returns `503 Service Unavailable` (`"Shopping assistance unavailable"`) with a `requestId`, and the Frontend displays a retryable error message without crashing the storefront.

   A5. At step 5, partial Backend tool lookups fail during reasoning. AI-SWE degrades gracefully using only verified tool outputs and prepends a grounding notice rather than guessing missing catalog fields.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Ground all product names, prices, stock and order facts in live Backend tool results; never hallucinate catalog data.

   • Never execute state-changing mutations (cart edits, voucher application, order placement) silently inside a chat turn — always emit `PendingAction` with `requiresConfirmation: true`.

   • Forward the authenticated Customer's JWT only on authenticated requests; never allow cross-user data access.

   • Note on PA5 runtime parity: AI-SWE supports SSE streaming (`POST /api/v1/chat/stream`) and multimodal image attachments (`images`, up to 2 per turn), while the integrated Backend gateway (`ChatController`) and Frontend (`assistantApi.js`) currently communicate synchronously over `POST /api/chat` with structured `quickReplies` forwarding.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The storefront is loaded and `ChatWidget` is available.

   • Backend (`18081`) and AI-SWE (`8001`) with a configured LLM provider are running.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • A grounded assistant response (and optional hydrated product cards / pending actions) is displayed in the chat widget; no store state is mutated during the chat turn itself.

   Failure:

   • A clear error/unavailable message is displayed; the chat widget remains usable for retry and no cart/order data is altered.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Extended by `UC-053 Search Products Using Natural Language`, `UC-054 Get AI Product Recommendations`, `UC-055 Compare Products Using AI`, `UC-056 Manage Shopping Cart via AI` (Customer), `UC-057 Prepare Checkout via AI` (Customer) and `UC-058 Ask AI About Order Status` (Customer).

   • Related use cases: `UC-015 View Product Details`.

### Implementation and Live Verification

   • **Backend**: `ChatController` (`POST /api/chat`), `ChatService`, `ChatContract`, `ChatAiClient` (including `quickReplies` forwarding), `RecommendationHydrator`.

   • **AI Service**: `agent/router.py` (`POST /api/v1/chat`, `POST /api/v1/chat/stream`), `agent/orchestrator.py` (graceful final synthesis when tool-call budget is reached).

   • **Frontend**: `ChatWidget.jsx`, `assistantApi.js` (including `stripInternalGroundingNotice` and structured `quickReplies` consumption).

   • **Live test verification (23/Dec/26)**: Verified `200 OK` on `POST /api/chat` across 10/10 regression prompts (`0/10` HTTP 503s), structured `quickReplies` returned on all responses, blank/oversized inputs rejected with `422`, and passing `Frontend-SWE` tests (`105/105` unit + `158/158` Vitest) and `AI-SWE` pytest (`499/500`).

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Chạm Tech AI Chat Widget ("Trợ lý Chạm Tech") open on the storefront displaying assistant response and quick-reply chips.*

![Figure 1. Chạm Tech AI Chat Widget ("Trợ lý Chạm Tech") open on the storefront displaying assistant response and quick-reply chips.](../images/uc-052-chat-widget.png)

*Figure 2. Catalog-verified assistant reply with hydrated product cards inside the chat drawer.*

![Figure 2. Catalog-verified assistant reply with hydrated product cards inside the chat drawer.](../images/uc-053-ai-search-cards.png)

