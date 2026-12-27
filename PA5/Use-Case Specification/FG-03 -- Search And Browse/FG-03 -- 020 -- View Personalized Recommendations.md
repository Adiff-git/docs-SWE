# Electronics Store E-commerce Website

# FG-03 \-- 020 \-- View Personalized Recommendations

# Version 1.1

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 19/Dec/26 | 1.0 | Documented personalized homepage suggestions, public fallback and retry behavior. | Nguyen Cong Kien |
| 27/Dec/26 | 1.1 | PA5 final: Embedded screenshots moved to `../images/` with figure captions. | Trịnh Văn Thành |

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

Performed by: Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

   UC-020 — View Personalized Recommendations

## Brief Description

   An authenticated Customer views products suggested for their account on the storefront homepage. If the personalized request fails, the System tries to display public suggestions so the Customer can continue browsing.

   Functional group: FG-03 — Search and Browse

   Actor(s): Customer (C)

   Priority: Optional

# Flow of Events

Performed by: Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer opens the storefront homepage while signed in.

   2\. The System checks the active session and requests up to ten recommendations for the Customer.

   3\. The System shows a loading message while it retrieves the products.

   4\. The System displays the returned product cards under “Gợi ý dành cho bạn”. Each card shows the product name and available catalog information, including its image and display price when provided.

   5\. The Customer reviews the suggestions and may select a product to open its details through UC-015.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 2, the visitor is signed out. The System requests public recommendations through UC-019.

   A2. At step 4, the request succeeds with an empty list. The System displays “Hiện chưa có sản phẩm gợi ý.” The empty result does not trigger a public request.

   A3. At step 5, the Customer enters a search term or selects a brand. The section switches to the catalog list. Clearing the search and brand filter restores the recommendations.

### Additional outcomes and service failures

   A4. At step 2, the personalized request fails while the session remains active. The System requests up to ten public suggestions and displays them under “Sản phẩm gợi ý”. If the public list is empty, the System shows the empty state.

   A5. During A4, the public request also fails. The System displays “Không thể tải sản phẩm.” and offers “Thử lại”. Choosing retry restarts the request for the current session.

   A6. During retrieval, the request is cancelled or the session changes. The System discards the interrupted request without triggering a public fallback for that request.

# Special Requirements

Performed by: Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Keep each recommendation result associated with the current user and session. Never show a previous Customer’s suggestions after an account change.

   • Use the personalized heading only for results from the authenticated recommendation service.

   • Preserve the order returned by the service and display available prices in Vietnamese đồng.

# Preconditions

Performed by: Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The Customer is signed in to the storefront.

   • The homepage recommendation section is active with no search term or brand filter applied.

# Postconditions

Performed by: Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Success and failure states

   • Success. The Customer sees their personalized suggestions, public suggestions after a fallback, or an explicit empty state.

   • Failure. If neither request succeeds, the Customer can retry. Viewing suggestions leaves the cart unchanged.

# Extension Points

Performed by: Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   • UC-019 View Homepage Recommendations supplies the public fallback.

   • UC-015 View Product Details begins when the Customer opens a card.

   • UC-013 Search Products and UC-014 Filter & Sort Products cover the catalog interactions. Adding a product follows UC-023 Manage Shopping Cart.

## Implementation and Live Verification

   • **Backend**: `RecommendationController` (`GET /api/me/recommendations`, `GET /api/products/{productId}/similar`) calling AI-SWE `POST /internal/recommendations/personalized` and `/similar` (`recommendation/internal_router.py`).

   • **Frontend**: `storefrontApi.js` (personalized feed for signed-in customers), `SimilarProducts.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1. Personalized product cards on the signed-in homepage.*

![Figure 1. Personalized product cards on the signed-in homepage](../images/uc-020-figure-1.png)

*Figure 2. Public suggestions after a failed personalized request.*

![Figure 2. Public suggestions after a failed personalized request](../images/uc-020-figure-2.png)
