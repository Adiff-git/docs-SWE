# Electronics Store E-commerce Website

# FG-03 \-- 015 \-- View Product Details

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Documented variant, technical specification and image-evidence coverage gaps. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Updated product details and related shopping actions. | Nguyễn Công Kiên |
| 27/Dec/26 | 1.4 | PA5 final: Embedded screenshots moved to `../images/` with figure captions. Corrected image source: gallery URLs come from `GET /api/products/{id}`. | Trịnh Văn Thành |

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

   UC-015 — View Product Details

## Brief Description

   A Guest or Customer opens a published product to inspect its images, identity, price, discounts, available variants, stock status, technical specifications, and customer-rating summary before deciding whether to continue to a shopping action.

   Functional group: FG-03 — Search and Browse

   Actor(s): Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Guest or Customer selects a product card from the homepage, category listing, or search results.

   2\. The System retrieves the current public product record using the selected product identifier.

   3\. The System displays the product detail page, including the product name, brand, SKU where available, image gallery, current price, original price and discount where applicable, and applicable warranty or authenticity information.

   4\. The System displays the available variant options, such as color and storage capacity, together with the price and availability associated with each selectable variant.

   5\. The Guest or Customer selects a variant.

   6\. The System updates the selected variant identity, price, stock status, and purchase limit using the authoritative variant record.

   7\. The Guest or Customer sets a purchase quantity.

   8\. The System validates the quantity against the selected variant's minimum and available stock and displays the resulting quantity state.

   9\. The System presents the available technical specifications and product-description sections. The Customer may also inspect the rating summary and reviews covered by UC-045 View Product Reviews & Ratings.

   10\. The Guest or Customer may continue through an available purchase action, such as Add to Cart or Buy Now. Cart and checkout mutations are handled by UC-023 Manage Shopping Cart and UC-025 Checkout, not by this use case.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. The selected product identifier is unknown, removed, or no longer published: the System displays an unavailable/not-found state and provides a route back to the catalog. It must not expose a private or unpublished product record.

   A2. The selected variant is unavailable or out of stock: the System marks that variant as unavailable and disables purchase actions for it. Other available variants may remain selectable.

   A3. The requested quantity is less than one or exceeds the available stock: the System displays a validation message and requires a valid quantity before the actor can proceed.

   A4. A product or variant has incomplete optional attributes: the System displays only verified fields and marks unavailable information as not provided; it must not invent technical specifications.

### Additional outcomes and service failures

   A5. Price or stock changes after the page is loaded: the System refreshes or revalidates the selected variant before a downstream cart/checkout operation and displays the latest confirmed values.

   A6. The product-detail service fails or times out: the System displays a recoverable error and retry action. It must not present cached price or stock as current unless the data is explicitly timestamped and labeled.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Product identity, variant IDs, prices, discounts, stock, warranty, and specifications must come from authoritative catalog records.

   • Variant selection must update all dependent fields together; the displayed SKU, price, and stock must correspond to the same selected variant.

   • Price must be displayed in VND and VAT inclusion must be clear where the catalog provides that information.

   • Technical specifications must include meaningful units (for example, GB, inch, Hz, or core count) and must not be guessed when missing.

   • Purchase quantity must never exceed the currently validated stock for the selected variant.

   • The page should remain usable on supported desktop and mobile layouts.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The public storefront is reachable.

   • The requested product is published and its product/variant data can be retrieved, or the System can return a defined unavailable/error state.

   • No authenticated session is required to view public product details.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The product detail and selected-variant information are displayed using current validated catalog data.

   • The actor can continue to a related review, comparison, cart, or checkout use case.

   Failure:

   • No unpublished product data or unverified price, stock, or specification is exposed.

   • Viewing product details does not change inventory, cart, order, or review records.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases:

   • UC-012 — Browse Product Catalog

   • UC-013 — Search Products

   • UC-014 — Filter & Sort Products

   • UC-016 — Compare Products

   • UC-017 — View Product Promotions

   • UC-023 — Manage Shopping Cart

   • UC-025 — Checkout

   • UC-045 — View Product Reviews & Ratings

## Implementation and Live Verification

   • **Backend**: `ProductCatalogController` (`GET /api/products/{id}`, which returns the gallery image URLs in the product detail), `ProductShareController` (`POST /api/products/{productId}/share-link`).

   • **Frontend**: `ProductPage.jsx`, `ProductDetailPage.jsx`, `ProductHero.jsx`, `ProductSpecifications.jsx`, `ProductDescription.jsx`, `ShareProduct.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Product overview and variant selection — basic flow.*  

![Figure 1. Product overview and variant selection — basic flow](../images/uc-015-figure-1.png)

*Figure 2\. Technical specifications — basic flow.*  

![Figure 2. Technical specifications — basic flow](../images/uc-015-figure-2.png)

*Figure 3\. Mobile product details — basic flow.*  

![Figure 3. Mobile product details — basic flow](../images/uc-015-figure-3.png)
