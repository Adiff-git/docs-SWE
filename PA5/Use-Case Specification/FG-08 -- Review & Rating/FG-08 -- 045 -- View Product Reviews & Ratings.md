# Electronics Store E-commerce Website

# FG-08 \-- 045 \-- View Product Reviews & Ratings

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Clarified public-review visibility, pagination and empty/error states. | Project team (editorial update) |
| 21/Dec/26 | 1.3 | PA5: Aligned with live ProductReviewController, star-rating filtering, pagination and ProductReviews UI verified on running stack. | Nguyễn Hoàng Gia |
| 27/Dec/26 | 1.4 | PA5 final: Added review filters (star rating, with photos, with comment), sort options and the photo lightbox delivered in Frontend-SWE `85f9aae`. | Trịnh Văn Thành |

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

   UC-045 — View Product Reviews & Ratings

## Brief Description

   A Guest or Customer views the rating summary, star-rating breakdown and published customer reviews for a selected product on its detail page to evaluate verified buyer feedback before purchasing.

   Functional group: FG-08 — Review & Rating

   Actor(s): Catalog Visitor — Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. The Guest or Customer opens an available product page through UC-015 View Product Details.

   2\. The System retrieves the product rating summary (`GET /api/products/{productId}/rating-summary`) and the first page of public reviews (`GET /api/products/{productId}/reviews`).

   3\. The System displays the average rating, total review count, 1-to-5-star distribution bars and review cards showing author display name, optional avatar, star rating, comment text, optional review photos and creation timestamp. Selecting a review photo opens it in a full-screen lightbox that can step through the review's other photos.

   4\. The actor scrolls to the review section and reads the published entries.

   5\. Optionally, the actor filters reviews with the filter chips (All, a star rating `rating=1..5`, with photos `hasImages=true`, with comment `hasComment=true`), changes the sort order (Newest `createdAt,desc` by default, Oldest, Highest rating, Lowest rating) or requests subsequent pages; the System fetches and renders the matching subset while keeping the full rating summary visible.

   6\. The actor returns to product information or continues browsing. An authenticated Customer who has completed an order containing this product may submit a review through UC-046.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At steps 2–3, the product has no reviews yet. The System displays an explicit no-reviews state ("Chưa có đánh giá") and empty star bars without implying a zero-star customer rating.

   A2. At step 5, the selected filters return zero entries. The System displays an empty filtered-results message while preserving the full rating summary and allowing the actor to clear the filter.

   A3. At step 5, the requested page exceeds the available page count. The System returns an empty page or clamps navigation to valid pages without crashing.

### Additional outcomes and service failures

   A4. At step 2, the product identifier is unknown or unavailable. The System displays the unavailable-product state without exposing private catalog or customer data.

   A5. At steps 2 or 5, the review or rating-summary request fails. The System displays a localized error/retry state inside the review section while leaving the rest of the product detail page usable.

   A6. At step 3, one or more optional review image URLs fail to load or are null. The System omits null URLs and retains readable review text with an image fallback.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Compute the average rating and 1-to-5-star distribution consistently from the authoritative server-side review records; round only for display.

   • Never expose order identifiers, customer email addresses, phone numbers or internal identifiers in public review responses.

   • Treat review comments as untrusted user input and render them as escaped text (no raw HTML injection).

   • Keep review reads strictly read-only and publicly accessible without requiring authentication.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Guest or Customer can access the public storefront.

   • A valid product identifier is provided via the product detail route (`/products/:productId`).

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • The product rating summary, star distribution and corresponding page of public reviews are displayed without modifying persisted data.

   Failure:

   • No private customer data is disclosed; failed reads leave persisted review records unchanged and preserve access to other product details.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Related use cases and scope

   • Extends `UC-015 View Product Details` when the review section is viewed on the product detail page.

   • Related use cases: `UC-046 Manage Product Reviews & Ratings`; `UC-064 View My Reviews & Comments`.

## Implementation and Live Verification

   • **Backend**: `ProductReviewController` (`GET /api/products/{productId}/rating-summary`, `GET /api/products/{productId}/reviews`).

   • **Frontend**: `ProductReviews.jsx` (filter chips, sort select), `productDetailApi.js`, `components/ImageLightbox.jsx`.

   • **Live test verification (21/Dec/26)**: Verified `200 OK` on both endpoints against live seeded catalog (e.g., `averageRating: 4.63`, `reviewCount: 915`, 1–5 star distribution and 5-star filtered listing), as well as empty-review display on unrated products in the browser UI.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Public product rating summary (4.6/5, 915 reviews), star distribution bars, and published customer review cards on the live Product Detail page.*

![Figure 1. Public product rating summary (4.6/5, 915 reviews), star distribution bars, and published customer review cards on the live Product Detail page.](../images/uc-045-product-reviews.png)

