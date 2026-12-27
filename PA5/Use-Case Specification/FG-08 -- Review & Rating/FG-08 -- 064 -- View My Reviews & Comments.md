# Electronics Store E-commerce Website

# FG-08 \-- 064 \-- View My Reviews & Comments

# Version 1.1

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 21/Dec/26 | 1.0 | PA5: Documented authenticated Customer personal review history screen (`MyReviewsScreen`) and `GET /api/me/reviews` endpoint added in PA5 Use-Case Model. | Nguyễn Hoàng Gia |
| 27/Dec/26 | 1.1 | PA5 final: Added the review photo lightbox delivered in Frontend-SWE `85f9aae`. | Trịnh Văn Thành |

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

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

   UC-064 — View My Reviews & Comments

## Brief Description

   An authenticated Customer views a paginated list of all product reviews and ratings they have submitted, inspects associated product and order links, and navigates to edit or delete their reviews.

   Functional group: FG-08 — Review & Rating

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. The signed-in Customer opens the My Reviews section from their account navigation.

   2\. The System authenticates the session and requests the Customer's submitted reviews via `GET /api/me/reviews` (with pagination parameters).

   3\. The System displays each review entry with the purchased product name, link to the product detail page, link to the originating order, star rating, comment text, attached review photos (if any) and timestamps. Selecting a photo opens it in a full-screen lightbox.

   4\. Where multiple pages exist, the Customer navigates between pages to inspect older reviews.

   5\. From any review entry, the Customer may open the associated product (`UC-015`), open the originating order (`UC-039`), or choose Edit or Delete to invoke `UC-046 Manage Product Reviews & Ratings`.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 2, the Customer has not submitted any reviews yet. The System displays an empty-state message guiding the Customer to review eligible completed orders.

   A2. At step 3, a reviewed product has since been archived or unpublished. The System still shows the snapshot `purchasedProductName` and review content safely without breaking the list.

   A3. At step 5, the Customer edits or deletes a review via `UC-046`. Upon completion, the System refreshes the My Reviews list to reflect the updated content or removal.

### Additional outcomes and service failures

   A4. At step 1, an unauthenticated visitor attempts to open My Reviews. The System redirects them to sign in (`UC-002`) before granting access.

   A5. At step 2 or 4, the API request fails or the session expires. The System displays a retryable error state (or prompts re-authentication on `401`) without losing navigation controls.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Scope `GET /api/me/reviews` strictly to the authenticated Customer's own user ID derived from the verified JWT session.

   • Preserve the purchased product snapshot name (`purchasedProductName`) so review history remains readable even if catalog metadata changes.

   • Render user-authored comments safely without HTML execution and filter out null image references cleanly.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Customer is signed in (`ROLE_USER`).

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • The Customer's submitted reviews, ratings, photos and product/order links are displayed accurately without modifying stored data.

   Failure:

   • No other customer's reviews are exposed; failed reads leave persisted review records unchanged.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Related use cases and scope

   • Extended by `UC-046 Manage Product Reviews & Ratings` when the Customer edits or deletes a review from My Reviews.

   • Related use cases: `UC-015 View Product Details`; `UC-039 View Order History & Details`; `UC-045 View Product Reviews & Ratings`.

## Implementation and Live Verification

   • **Backend**: `ReviewController` (`GET /api/me/reviews`).

   • **Frontend**: `MyReviewsScreen.jsx`, `useMyReviews.js`, `reviewsApi.js`, `components/ImageLightbox.jsx`.

   • **Live test verification (21/Dec/26)**: Verified `200 OK` on `GET /api/me/reviews?page=0&size=3` as `demo_reviews`, returning owned review entries with `id`, `productId`, `purchasedProductName`, rating and comment, and verified `tests/components/CustomerReviews.test.jsx` passes.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Authenticated Customer "Đánh giá của tôi" screen listing submitted reviews with product links and Edit/Delete actions.*

![Figure 1. Authenticated Customer "Đánh giá của tôi" screen listing submitted reviews with product links and Edit/Delete actions.](../images/uc-064-my-reviews.png)

