# Electronics Store E-commerce Website

# FG-03 \-- 012 \-- Browse Product Catalog

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Clarified catalog state and safe empty/unavailable results. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Updated catalog navigation and related use cases. | Nguyễn Công Kiên |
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

   UC-012 — Browse Product Catalog

## Brief Description

   A Guest or Customer explores published electronic products through the storefront homepage, category navigation, and product catalog listings. The System presents category and product summaries so the actor can discover products before opening an individual product page.

   Functional group: FG-03 — Search and Browse

   Actor(s): Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Guest or Customer opens the storefront homepage.

   2\. The System displays storefront navigation, product categories, and homepage product sections that provide entry points to the catalog. The selection and ranking of homepage recommendations are covered separately by UC-019 View Homepage Recommendations.

   3\. The Guest or Customer selects a category from the homepage/category navigation or opens the all-products catalog.

   4\. The System retrieves the published products for the selected category, or the full published catalog when the all-products view is requested.

   5\. The System displays the category listing, including the category name, product count, product cards, and pagination controls when the result spans multiple pages.

   6\. The System presents the product summary fields available in the listing, such as product name, image, price, discount, and selected technical attributes; ratings or availability are displayed where the catalog data and design provide them.

   7\. The Guest or Customer browses the product cards and may move between available listing pages.

   8\. The Guest or Customer may select a product to continue with UC-015 View Product Details, or use the separate search, filter, sort, and comparison functions covered by UC-013, UC-014, and UC-016.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. The selected category is unknown, removed, or no longer published: the System displays an unavailable-category state and provides a route back to the catalog or homepage. No unpublished category or product data is exposed.

   A2. The selected category contains no published products: the System displays an empty-category state and provides a route to browse other categories or all products.

   A3. The catalog contains no published products: the System displays an explanatory empty-catalog state instead of a blank page or fabricated product cards.

### Additional outcomes and service failures

   A4. The catalog request fails or times out: the System displays a recoverable error state and a retry action. It must not present fabricated product records or label stale data as current.

   A5. A product becomes unavailable or unpublished after the listing is loaded: the System must not expose the unavailable product as purchasable. If the Guest or Customer opens the affected item, UC-015 View Product Details handles the unavailable-product outcome.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Catalog browsing is available to both Guests and Customers; authentication is not required to view public categories and product listings.

   • Only products published for storefront display may appear in the public catalog.

   • Product names, images, prices, discounts, specifications, ratings, and availability must come from authoritative catalog data. The UI must not invent missing values.

   • Prices must be displayed in VND with consistent formatting. Pagination must clearly indicate the current page and the available result range.

   • The storefront should remain usable on supported desktop and mobile layouts.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The storefront is reachable.

   • The catalog service and category data are available, or the System can return a defined empty/error state.

   • The Guest or Customer can access the public storefront. No authenticated session is required for this use case.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The requested homepage or category product listing is displayed.

   • The Guest or Customer can continue to a related search, filter, comparison, or product-detail use case.

   • No catalog or product data is modified by browsing.

   Failure:

   • No unpublished or unauthorized catalog data is exposed.

   • No fabricated product, price, discount, rating, or availability information is displayed.

   • No persistent business data is changed.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases:

   • UC-013 — Search Products

   • UC-014 — Filter & Sort Products

   • UC-015 — View Product Details

   • UC-016 — Compare Products

   • UC-017 — View Product Promotions

   • UC-019 — View Homepage Recommendations

## Implementation and Live Verification

   • **Backend**: `ProductCatalogController` (`GET /api/products`), `CategoryCatalogController` (`GET /api/categories`), `BrandCatalogController` (`GET /api/brands`).

   • **Frontend**: `ProductListingPage.jsx`, `CategoryPage.jsx`, `CategoryMenu.jsx`, `CategoryProductGrid.jsx`, `CategoryPagination.jsx`, `ProductCard.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Homepage category entry points — basic flow.*  

![Figure 1. Homepage category entry points — basic flow](../images/uc-012-figure-1.png)

*Figure 2\. Catalog listing — basic flow; filter controls belong to UC-014.*  

![Figure 2. Catalog listing — basic flow; filter controls belong to UC-014](../images/uc-012-figure-2.png)

*Figure 3\. Mobile product listing — sample search context.*  

![Figure 3. Mobile product listing — sample search context](../images/uc-012-figure-3.png)
