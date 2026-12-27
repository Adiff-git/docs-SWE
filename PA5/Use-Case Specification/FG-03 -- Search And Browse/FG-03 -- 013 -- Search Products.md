# Electronics Store E-commerce Website

# FG-03 \-- 013 \-- Search Products

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Clarified keyword search validation, empty results and fallback to browsing. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Clarified search results and empty states. | Nguyễn Công Kiên |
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

   UC-013 — Search Products

## Brief Description

   A Guest or Customer searches the public product catalog by entering a product name, brand, or keyword in the storefront search field. The System returns matching published products and provides a clear no-results state when nothing matches.

   Functional group: FG-03 — Search and Browse

   Actor(s): Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Guest or Customer opens the storefront and focuses the global product-search field in the header.

   2\. The Guest or Customer enters a product name, brand, or supported keyword (for example, “laptop”).

   3\. The Guest or Customer submits the search request.

   4\. The System validates that the query is not blank and searches the published product catalog using the supported searchable fields.

   5\. The System displays the submitted query, the number of matching products, and the matching product cards.

   6\. Each product card displays the available catalog summary, such as product name, image, price, discount badge, and key attributes.

   7\. The Guest or Customer reviews the results and may select a product to continue with UC-015 View Product Details.

   8\. The Guest or Customer may refine the result set through UC-014 Filter & Sort Products or submit another query.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 2 or 3, the search query is blank or contains only whitespace: the System does not submit the request and prompts the actor to enter a search term.

   A2. At step 5, no published products match the query: the System displays a no-results state containing the submitted query, guidance to try a shorter term, check spelling, or search by brand, and actions to retry or browse all products.

   A3. The query matches products that are no longer published or otherwise unavailable for storefront display: the System excludes those records from public results.

### Additional outcomes and service failures

   A4. The search service fails or times out: the System displays a recoverable error and retry action, preserves the submitted query, and does not fabricate product cards or result counts.

   A5. A product becomes unavailable after the results are displayed: the System must not represent it as currently purchasable; UC-015 handles the outcome when the actor opens the product.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Public catalog search is available to Guests and Customers; authentication is not required.

   • Search supports product names, brands, and keywords as defined by the catalog/search contract. Technical-attribute filtering is handled by UC-014 and is not silently treated as keyword search.

   • Only published products may be returned. Product names, images, prices, discounts, and availability must come from authoritative catalog data.

   • The submitted query must remain visible in the result heading or search field so the actor can understand and refine the search.

   • Prices are displayed in VND using consistent formatting. Result counts and pagination must correspond to the same search query and filter state.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The storefront is reachable.

   • The product catalog and search service are available, or the System can return a defined error state.

   • The actor can access the public storefront. No authenticated session is required.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • Matching published products are displayed with the submitted query and result count.

   • The actor can continue to product details or refine the result set.

   Failure:

   • A blank query is not submitted and no fabricated result is displayed.

   • No unpublished product or unauthorized catalog data is exposed.

   • Search does not modify product, customer, or order data.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases:

   • UC-012 — Browse Product Catalog

   • UC-014 — Filter & Sort Products

   • UC-015 — View Product Details

   • UC-016 — Compare Products

## Implementation and Live Verification

   • **Backend**: `ProductCatalogController` (`GET /api/products?q=`), `BehaviorController` (`POST /api/me/behavior/events`, `SEARCH` events).

   • **Frontend**: `Header.jsx` (search form navigates to `/products?q=`), `CategoryPage.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Search results — basic flow.*  

![Figure 1. Search results — basic flow](../images/uc-013-figure-1.png)

*Figure 2\. No matching query — alternative flow.*  

![Figure 2. No matching query — alternative flow](../images/uc-013-figure-2.png)
