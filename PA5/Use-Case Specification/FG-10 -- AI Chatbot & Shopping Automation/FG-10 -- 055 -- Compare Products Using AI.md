# Electronics Store E-commerce Website

# FG-10 \-- 055 \-- Compare Products Using AI

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 21/Dec/26 | 1.3 | PA5: Aligned with live AI-SWE product-detail & review tools, system comparison prompt rules and live test verification. | Nguyễn Hoàng Gia |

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

   UC-055 — Compare Products Using AI

## Brief Description

   A Guest or Customer asks the AI assistant to compare two or more electronics products in plain language, receiving a structured side-by-side comparison of verified prices, technical specifications, ratings and practical trade-offs.

   Functional group: FG-10 — AI Chatbot & Shopping Automation

   Actor(s): Catalog Visitor — Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. Within `UC-052 Chat with AI Assistant`, the Guest or Customer asks to compare specific products or top options in a category (e.g., *"So sánh 2 sạc dự phòng Anker bán chạy nhất"*).

   2\. The AI-SWE orchestrator resolves the requested products via `search_products` and fetches detailed variant pricing and technical specifications via `get_product_details` (and optionally `get_product_reviews`).

   3\. AI-SWE compares verified attributes (price, variants, technical specs, rating/reviews) and presents key differences plus a usage-based trade-off summary.

   4\. Backend hydrates up to 3 compared product IDs into clickable cards in the chat response.

   5\. The actor reads the comparison and may open product details (`UC-015`), open the dedicated side-by-side comparison page (`UC-016`), or add the preferred option to cart (`UC-056`).

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 2, one or more named products do not exist in the Chạm Tech catalog. The assistant clearly states which item was not found and avoids fabricating specs for the missing product.

   A2. At step 2, a technical specification field is missing on one of the products. The assistant marks that attribute as unavailable rather than guessing values.

   A3. At step 1, the actor asks to compare products from incompatible categories. The assistant highlights the category mismatch and compares only common attributes (e.g., price, brand, availability).

### Additional outcomes and service failures

   A4. At step 2, a Backend detail lookup fails or times out. AI-SWE degrades safely and discloses that verification was incomplete.

   A5. At step 2, AI-SWE is unavailable. Backend returns `503` and the Frontend displays a retryable error message.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Base all compared specs, prices and availability strictly on live `get_product_details` responses; never invent benchmark numbers or missing specs.

   • Keep comparison output concise and readable inside the compact chat drawer.

   • Strictly read-only and accessible to both Guests and Customers.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The actor has opened the AI Chat Widget (`UC-052`).

   • Backend catalog APIs and AI-SWE are running.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • A grounded comparison of the requested products and clickable product cards are displayed without modifying store data.

   Failure:

   • Missing products or service errors are reported transparently without fabricated specs.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Extends `UC-052 Chat with AI Assistant` on a product comparison request.

   • Related use cases: `UC-016 Compare Products` (dedicated storefront comparison table); `UC-015 View Product Details`; `UC-056 Manage Shopping Cart via AI`.

### Implementation and Live Verification

   • **AI Service**: `agent/tools/products.py` (`search_products`, `get_product_details`, `get_product_reviews`), `agent/prompts/system.py`.

   • **Backend**: `ChatService`, `RecommendationHydrator`.

   • **Frontend**: `ChatWidget.jsx`, `assistantApi.js`.

   • **Live test verification (23/Dec/26)**: Verified `200 OK` on `POST /api/chat` for *"So sánh 2 sản phẩm Samsung đang có tại cửa hàng"* (`catalogVerified=true`, 3 Samsung cards), *"So sánh 2 sản phẩm JBL đang có"* (`catalogVerified=true`, 3 JBL headphone cards), and incompatible-category comparison (*"So sánh chuột không dây HP với sạc Samsung 45W"*), with `0` HTTP 503 errors.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 23/Dec/26.*

*Figure 1. AI product comparison ("So sánh 2 mẫu tai nghe JBL đang có tại cửa hàng") comparing JBL Tour ONE Wireless Noise Cancelling and JBL TUNE 120TWS with trade-off analysis and product cards.*

![Figure 1. AI product comparison ("So sánh 2 mẫu tai nghe JBL đang có tại cửa hàng") comparing JBL Tour ONE Wireless Noise Cancelling and JBL TUNE 120TWS with trade-off analysis and product cards.](../images/uc-055-ai-compare.png)

