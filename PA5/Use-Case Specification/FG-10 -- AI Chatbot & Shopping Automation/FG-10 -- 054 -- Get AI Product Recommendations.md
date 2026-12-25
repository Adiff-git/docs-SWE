# Electronics Store E-commerce Website

# FG-10 \-- 054 \-- Get AI Product Recommendations

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 21/Dec/26 | 1.3 | PA5: Aligned with live AI-SWE recommendation/review/voucher-preview tools (`search_products`, `get_product_details`, `get_product_reviews`, `preview_prices_with_vouchers`) and hydrated cards. | Nguyễn Hoàng Gia |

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

   UC-054 — Get AI Product Recommendations

## Brief Description

   A Guest or Customer asks the AI assistant for tailored product advice based on budget, usage needs or preferences, and receives reasoned recommendations grounded in live catalog specs, prices, customer reviews and (for signed-in Customers) estimated post-voucher pricing.

   Functional group: FG-10 — AI Chatbot & Shopping Automation

   Actor(s): Catalog Visitor — Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. Within `UC-052 Chat with AI Assistant`, the Guest or Customer describes their needs, budget or desired product category (e.g., *"Tư vấn laptop học lập trình dưới 20 triệu"*).

   2\. The AI-SWE orchestrator queries live catalog candidates (`search_products`, `get_product_details`), optionally inspects customer feedback (`get_product_reviews`) and, when authenticated, previews applicable voucher savings (`preview_prices_with_vouchers`, `find_best_voucher`).

   3\. AI-SWE ranks suitable in-stock candidates against the stated requirements, explains why each option fits and returns `recommended_product_ids`.

   4\. Backend hydrates up to 3 recommended products into clickable storefront cards with live pricing and availability.

   5\. The actor reviews the recommendations, clicks a card to inspect full details (`UC-015`), asks a follow-up comparison (`UC-055`), or asks the assistant to add a recommended product to cart (`UC-056`).

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 1, key constraints (budget or primary use) are missing. The assistant either provides top catalog candidates across tiers or asks concise clarifying questions.

   A2. At step 2, no in-stock product fits the requested budget. The assistant states this transparently and suggests the closest available alternatives or a higher price bracket.

   A3. At step 2, the actor is a Guest. Authenticated voucher-preview tools are skipped while public catalog and review-grounded recommendations still work.

### Additional outcomes and service failures

   A4. At step 2, review or catalog lookups partially fail. The assistant clearly notes unverified aspects and relies only on succeeded Backend responses.

   A5. At step 2, AI-SWE or the LLM fails to respond in time. Backend returns `503` and the chat widget offers a retry state.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Recommendations must be grounded in actual Chạm Tech catalog items returned by Backend tools, not hallucinated models or external store prices.

   • Clearly distinguish verified catalog data from general advisory commentary.

   • Do not conflate conversational AI recommendations (`UC-054`) with homepage/personalized feed recommendations (`UC-019`, `UC-020`), though both live in AI-SWE.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The actor has opened the AI Chat Widget (`UC-052`).

   • Backend and AI-SWE services are operational.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • Grounded product recommendations with reasoning and clickable hydrated product cards are presented; no cart or order state is changed.

   Failure:

   • A fallback or unavailable notice is shown without fabricating catalog items.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Extends `UC-052 Chat with AI Assistant` on a recommendation request.

   • Related use cases: `UC-015 View Product Details`; `UC-019 View Homepage Recommendations`; `UC-020 View Personalized Recommendations`; `UC-055 Compare Products Using AI`; `UC-056 Manage Shopping Cart via AI`.

### Implementation and Live Verification

   • **AI Service**: `agent/tools/products.py` (`search_products`, `get_product_details`, `get_product_reviews`, `plan_setup_bundle`), `agent/tools/shopping_actions.py` (`preview_prices_with_vouchers`, `find_best_voucher`), `agent/review_summary.py` (cached AI review summary).

   • **Backend**: `ChatService`, `RecommendationHydrator`.

   • **Frontend**: `ChatWidget.jsx`, `assistantApi.js`.

   • **Live test verification (23/Dec/26)**: Verified `200 OK` on `POST /api/chat` for *"Tư vấn laptop học lập trình dưới 20 triệu"* (`catalogVerified=true`, 3 laptop cards + `quickReplies`) and *"Gợi ý sạc nhanh Samsung tốt nhất"* (`catalogVerified=true`, 3 hydrated cards), with `0` HTTP 503 errors.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. AI product recommendations displaying catalog-verified "Sản phẩm gợi ý" cards and follow-up quick-reply chips.*

![Figure 1. AI product recommendations displaying catalog-verified "Sản phẩm gợi ý" cards and follow-up quick-reply chips.](../images/uc-053-ai-search-cards.png)

