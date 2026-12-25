# Electronics Store E-commerce Website

# FG-10 \-- 053 \-- Search Products Using Natural Language

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 21/Dec/26 | 1.3 | PA5: Aligned with live AI-SWE catalog tools (`search_products`, `list_categories`, `get_product_details`), Backend `RecommendationHydrator` and live test verification. | Nguyễn Hoàng Gia |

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

   UC-053 — Search Products Using Natural Language

## Brief Description

   A Guest or Customer describes desired electronics in natural Vietnamese or English (by category, brand, price ceiling or use case) inside the AI assistant, which translates the intent into live Backend catalog queries and returns verified matching products with clickable cards.

   Functional group: FG-10 — AI Chatbot & Shopping Automation

   Actor(s): Catalog Visitor — Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. Within an active session of `UC-052 Chat with AI Assistant`, the Guest or Customer submits a natural-language product search query (e.g., *"Tìm tai nghe Sony"* or *"Gợi ý 1 laptop dưới 20 triệu"*).

   2\. The AI-SWE orchestrator extracts search parameters (keywords, category, brand, price range) and invokes read-only catalog tools (`list_categories`, `search_products`, `get_product_details`) against Backend.

   3\. AI-SWE synthesizes a concise grounded summary referencing only returned catalog products and includes matching `product_ids` / `recommended_product_ids`.

   4\. Backend (`RecommendationHydrator`) hydrates up to 3 returned product IDs into rich product cards with current price, thumbnail and availability.

   5\. The Frontend displays the natural-language answer and clickable product cards; selecting a card navigates to `UC-015 View Product Details`.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 2, no catalog products match the actor's criteria (e.g., unavailable brand or impossible budget). The assistant informs the actor that no exact match was found and suggests broadening the query without inventing products.

   A2. At step 1, the query is too vague (e.g., *"Tìm đồ điện tử"*). The assistant asks a brief clarifying follow-up question (category, budget, primary use) or offers quick-reply chips.

### Additional outcomes and service failures

   A3. At step 2, a Backend catalog tool request fails or times out. AI-SWE reports limited verification clearly and avoids claiming unverified stock or prices.

   A4. At step 4, a returned product ID cannot be hydrated (e.g., unpublished or invalid UUID). `RecommendationHydrator` safely drops that card without failing the response.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Every product name, price and link presented as a Chạm Tech catalog item must originate from a successful Backend catalog tool call in the same turn.

   • Hydrated product cards returned to the Frontend are capped at 3 per turn to keep the chat drawer readable.

   • Search operations are strictly read-only and available to both Guests and Customers.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The actor has opened the AI Chat Widget (`UC-052`).

   • Backend catalog endpoints and AI-SWE are reachable.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • Grounded natural-language search results and clickable hydrated product cards are displayed without modifying store data.

   Failure:

   • An empty-result or service-unavailable notice is displayed; no fabricated products are shown.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Extends `UC-052 Chat with AI Assistant` on a natural-language product search request.

   • Related use cases: `UC-013 Search Products`; `UC-015 View Product Details`; `UC-054 Get AI Product Recommendations`.

### Implementation and Live Verification

   • **AI Service**: `agent/tools/products.py` (`search_products`, `get_product_details`, `list_categories`).

   • **Backend**: `ChatService`, `RecommendationHydrator`, `ProductCatalogController`.

   • **Frontend**: `ChatWidget.jsx`, `assistantApi.js`.

   • **Live test verification (23/Dec/26)**: Verified `200 OK` on `POST /api/chat` with category-first & brand-first search: *"Tìm tai nghe Sony"* returned `catalogVerified=true` with 3 real Sony headphones (`Sony WI-XB400`, `Sony WF-1000XM3`, `Sony MDR`), *"Tìm sản phẩm Samsung"* returned 3 hydrated Samsung cards, and *"Tìm laptop dưới 20 triệu"* returned 3 real laptops (`Acer X360 Chromebook`, `Acer Nitro 5`, `HP 15.6" FHD`) with 0 unrelated accessories.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Natural-language search ("Tìm sản phẩm Samsung") returning a catalog-verified reply and 3 hydrated Samsung product cards.*

![Figure 1. Natural-language search ("Tìm sản phẩm Samsung") returning a catalog-verified reply and 3 hydrated Samsung product cards.](../images/uc-053-ai-search-cards.png)

