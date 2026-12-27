# Electronics Store E-commerce Website

# FG-03 \-- 018 \-- View Recently Viewed Products

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Clarified per-customer recently viewed list and unavailable-item treatment. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Clarified product history and availability. | Nguyễn Công Kiên |
| 27/Dec/26 | 1.4 | PA5 final: Embedded screenshots moved to `../images/` with figure captions. | Trịnh Văn Thành |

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

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

   UC-018 — View Recently Viewed Products

## Brief Description

   An authenticated Customer revisits products that they previously opened. The System retrieves the Customer's own recent product-view history and displays still-published products in reverse chronological order so the Customer can return to a product without repeating the original search.

   Functional group: FG-03 — Search and Browse

   Actor(s): Customer (C)

   Priority: Optional

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer opens the product history menu in the storefront header.

   2\. The System verifies the Customer's authenticated session and requests recent product-view records belonging only to that Customer.

   3\. The System retrieves the associated product records and orders them from most recently viewed to least recently viewed within the configured history-retention window.

   4\. The System excludes products that are no longer published for public display and obtains current product-card fields for the remaining products.

   5\. The System displays the recent products as a list or product-card section with available names, images, current prices, and availability.

   6\. The Customer selects a product to continue with UC-015 View Product Details.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. The Customer has no recorded product views within the configured retention window: the System displays an explanatory empty state and provides a route to browse the catalog.

   A2. A previously viewed product is unpublished or deleted: the System excludes it from the public list or clearly marks it unavailable, according to the approved history-display policy. It must not expose unpublished product details.

   A3. A product has incomplete current catalog fields: the System displays only verified fields and does not reuse an old price or stock value as though it were current.

### Additional outcomes and service failures

   A4. The Customer's session expires: the System prompts the Customer to sign in again and does not reveal the history before authentication is restored.

   A5. The history or catalog service fails or times out: the System displays a recoverable error and retry action; it does not fabricate a recent-view record or product card.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • The history must be scoped to the authenticated Customer. One Customer must never see another Customer's viewed-product history.

   • The System must use only permitted product-view signals and follow the team's approved consent, retention, and deletion rules.

   • Product identity may come from history records, but price, discount, and availability must be refreshed from current catalog data before display.

   • Recently viewed history is a convenience feature; it must not reserve inventory or guarantee that a product remains available.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The Customer is authenticated.

   • The recent-view history service and public catalog are available, or the System can return a defined empty/error state.

   • The Customer has permission to access only their own activity history.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The Customer sees their own recent published products in the configured chronological order.

   Failure:

   • No other Customer's history or unpublished product data is exposed.

   • Viewing history does not modify product, inventory, cart, or order data.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases:

   • UC-015 — View Product Details

   • UC-019 — View Homepage Recommendations

## Implementation and Live Verification

   • **Backend**: `RecentlyViewedController` (`GET /api/me/recently-viewed`), `BehaviorController` (`POST /api/me/behavior/events`).

   • **Frontend**: `RecentlyViewed.jsx` (`/profile/recently-viewed`), `recentApi.js`, `useTrackProductView.js`, `HistoryMenu.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Recently Viewed Products page ("Sản phẩm đã xem gần đây") grouped by day, including an out-of-stock item — basic flow.*  

![Figure 1. Recently Viewed Products page ("Sản phẩm đã xem gần đây") grouped by day, including an out-of-stock item — basic flow](../images/uc-018-figure-1.png)
