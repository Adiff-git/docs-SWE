# Electronics Store E-commerce Website

# FG-03 \-- 019 \-- View Homepage Recommendations

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Clarified public homepage recommendations and fallback. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Updated homepage discovery and featured products. | Nguyễn Công Kiên |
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

   UC-019 — View Homepage Recommendations

## Brief Description

   A Customer views product-discovery and featured-product sections on the storefront homepage. The System presents configured homepage content, such as featured products, category entry points, and quick links based on common shopping needs, to help the Customer discover products and continue to the relevant catalog or product page.

   Functional group: FG-03 — Search and Browse

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer opens the storefront homepage.

   2\. The System retrieves the active homepage configuration and the published product/category records required by its discovery sections.

   3\. The System displays the homepage hero or featured campaign, category entry points, featured-product section, and quick discovery links based on shopping needs where configured.

   4\. The System displays available product-card information, such as product name, image, current price, discount badge, selected attributes, and availability.

   5\. The Customer selects a featured product to continue with UC-015 View Product Details.

   6\. The Customer selects a category or a quick discovery link to continue with UC-012 Browse Product Catalog, UC-013 Search Products, or UC-014 Filter & Sort Products as applicable.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. No featured products or discovery links are configured: the System displays the remaining homepage sections and provides a normal catalog entry point instead of rendering fabricated recommendations.

   A2. A configured featured product is unpublished or unavailable: the System excludes it or presents an explicit unavailable state; it must not show the item as purchasable.

   A3. A category or quick-link target is invalid or no longer available: the System provides a safe route to the catalog or homepage.

### Additional outcomes and service failures

   A4. Homepage configuration or catalog retrieval fails: the System displays a recoverable error for the affected section and keeps other available homepage navigation usable.

   A5. A product's price or availability cannot be verified: the System omits the unverified value or marks it unavailable rather than presenting sample or stale data as current.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Homepage sections must use active configuration and published catalog records. Featured content must not expose unpublished products.

   • Product names, images, prices, discounts, and availability must be authoritative and current.

   • Homepage discovery sections in this use case are curated/featured storefront content.

   • The homepage must provide a usable route to ordinary catalog browsing even when a featured/recommendation section is empty or unavailable.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The Customer can access the storefront homepage.

   • Homepage configuration and public catalog data are available, or the System can return a defined partial/error state.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The Customer sees the active homepage discovery sections and can navigate to a selected product or category.

   Failure:

   • No unpublished product or unverified price/availability is presented as current.

   • Viewing homepage recommendations does not modify customer, product, cart, or order data.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases:

   • UC-012 — Browse Product Catalog

   • UC-015 — View Product Details

   • UC-047 — Manage Store Settings & Homepage Content

## Implementation and Live Verification

   • **Backend**: `StorefrontController` (`GET /api/homepage`), `RecommendationController` (`GET /api/recommendations`), `ProductCatalogController` (`GET /api/products/popular`).

   • **Frontend**: `StorefrontPage.jsx`, `storefrontApi.js`, `FeaturedProducts.jsx`, `HeroSection.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Homepage featured products — general suggestions; no personalized ranking is evidenced.*  

![Figure 1. Homepage featured products — general suggestions; no personalized ranking is evidenced](../images/uc-019-figure-1.png)
