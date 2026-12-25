# Electronics Store E-commerce Website

# FG-08 \-- 046 \-- Manage Product Reviews & Ratings

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Reconciled review-submission requirements with the unresolved publication policy. | Project team (editorial update) |
| 21/Dec/26 | 1.3 | PA5: Aligned with implemented OrderItemReviewController, ReviewController (create/edit/delete + presigned photo upload), ReviewDialog and MyReviewsScreen. | Nguyễn Hoàng Gia |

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

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

   UC-046 — Manage Product Reviews & Ratings

## Brief Description

   An authenticated Customer submits a star rating, optional written comment and optional photos for an eligible item in a completed order, and later edits or deletes their own reviews from My Reviews.

   Functional group: FG-08 — Review & Rating

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. The Customer opens a completed order in UC-039 View Order History & Details and selects the Review action on an eligible purchased item.

   2\. The System opens the review dialog showing the purchased product name and controls for star rating (1–5), comment text and optional photo uploads.

   3\. The Customer selects a star rating, optionally enters a comment and optionally uploads review photos via the presigned image-upload flow (`/api/image-uploads/**`).

   4\. The Customer confirms submission. The System sends `POST /api/me/orders/{orderId}/items/{orderItemId}/reviews`, validates ownership, completed-order eligibility, uniqueness per order item and input constraints.

   5\. The System saves the review immediately as publicly visible (no pre-publication moderation queue in PA5), updates the product rating aggregate and confirms success to the Customer.

   6\. To edit an existing review, the Customer opens UC-064 View My Reviews & Comments, selects Edit on an owned review, updates the rating, comment or attached images, and submits `PATCH /api/me/reviews/{reviewId}`.

   7\. To delete an existing review, the Customer selects Delete on an owned review in UC-064 and confirms deletion; the System invokes `DELETE /api/me/reviews/{reviewId}`, removes the review and refreshes the review list and product rating aggregate.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 4, the star rating is missing or outside 1–5, or the comment/photo count exceeds allowed limits. The System rejects the submission with validation feedback and retains the Customer's draft inputs.

   A2. At step 4, the order is not in a completed/eligible state, does not belong to the Customer, or the order item has already been reviewed. The System rejects the request (`400`/`404`/`409`) and displays an informative message without creating a duplicate review.

   A3. At step 3 or 6, an uploaded photo fails type/size validation or upload confirmation. The System rejects that attachment and keeps the review form editable.

   A4. At step 6 or 7, the Customer cancels editing or deletion in the confirmation dialog. The System closes the dialog and leaves the stored review unchanged.

### Additional outcomes and service failures

   A5. At steps 4, 6 or 7, the Customer's session has expired or the target review belongs to another account. The System rejects the request (`401`/`403`/`404`) without modifying any record.

   A6. At steps 4, 6 or 7, a network or server error occurs. The System displays an error message, preserves unsaved form inputs where applicable and allows retry.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Enforce verified-purchase eligibility server-side: only the owner of a completed order item may create a review for that item, and at most one review per order item is permitted.

   • Enforce strict ownership on edit (`PATCH /api/me/reviews/{reviewId}`) and delete (`DELETE /api/me/reviews/{reviewId}`); Customers cannot modify or delete another user's reviews.

   • Submitted reviews become immediately visible on `UC-045` and immediately reflect in product rating summaries upon verified-purchase submission.

   • Validate uploaded review images through the signed S3 upload pipeline before attaching image references.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Customer is authenticated (`ROLE_USER`).

   • For creating a review: the Customer owns a completed order containing an unreviewed order item.

   • For editing or deleting a review: the Customer owns at least one previously submitted review.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • On create: a new review linked to the verified order item is persisted and reflected in `UC-045` and `UC-064`.

   • On edit: the owned review's rating, comment and image list are updated and reflected in `UC-045` and `UC-064`.

   • On delete: the owned review is removed from `UC-064` and `UC-045`, and the product rating aggregate is recalculated.

   Failure:

   • No duplicate, unauthorized or invalid review is persisted; existing reviews remain intact.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Extends `UC-039 View Order History & Details` when an eligible purchaser selects Review on a completed order item.

   • Extends `UC-064 View My Reviews & Comments` when the Customer edits or deletes an existing review.

   • Related use cases: `UC-045 View Product Reviews & Ratings`.

### Implementation and Live Verification

   • **Backend**: `OrderItemReviewController` (`POST /api/me/orders/{orderId}/items/{orderItemId}/reviews`), `ReviewController` (`PATCH /api/me/reviews/{reviewId}`, `DELETE /api/me/reviews/{reviewId}`), `ImageUploadController`.

   • **Frontend**: `ReviewDialog.jsx`, `MyReviewsScreen.jsx`, `reviewsApi.js`.

   • **Live test verification (21/Dec/26)**: Verified `404 Order not found` guard when submitting a review for a non-existent order/item as `demo_reviews`, and verified all 10 automated component tests in `tests/components/CustomerReviews.test.jsx` pass.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Review edit modal ("Chỉnh sửa đánh giá") displaying 1–5 star rating selector, comment textarea, and photo upload controls.*

![Figure 1. Review edit modal ("Chỉnh sửa đánh giá") displaying 1–5 star rating selector, comment textarea, and photo upload controls.](../images/uc-046-manage-review-dialog.png)

