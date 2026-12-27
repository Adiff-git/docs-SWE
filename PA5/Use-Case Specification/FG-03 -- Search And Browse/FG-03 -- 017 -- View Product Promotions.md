# Electronics Store E-commerce Website

# FG-03 \-- 017 \-- View Product Promotions

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Specified promotion eligibility and stale/expired offers. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Updated promotional price display. | Nguyễn Công Kiên |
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

   UC-017 — View Product Promotions

## Brief Description

   A Guest or Customer views active product-level promotional information displayed on the storefront, category listings, or product detail pages. The System presents verified promotional prices and benefits for eligible products without implying that a voucher has been applied or that a final order total has been confirmed.

   Functional group: FG-03 — Search and Browse

   Actor(s): Guest (G), Customer (C)

   Priority: Optional

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Guest or Customer opens the homepage, a category listing, search results, or a product detail page.

   2\. The System retrieves the current product and applicable active-promotion information for the displayed product or selected variant.

   3\. For an eligible product, the System displays the configured promotion indicator, such as a discount badge, original price, discounted price, discount percentage, or an included promotional benefit where defined.

   4\. The Guest or Customer selects the product to open UC-015 View Product Details.

   5\. The System displays the product's current verified price and the promotion information applicable to the selected product/variant, where such information is available.

   6\. The Guest or Customer reviews the information and may continue to other shopping use cases. Voucher selection or application is handled separately by UC-024 Apply Discount Code and is outside this use case.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. No active promotion applies to the product: the System displays the regular current price without a promotion badge or discounted-price claim.

   A2. A promotion is not yet active or has expired: the System does not display it as currently available.

   A3. A promotion applies to some variants but not the selected variant: the System displays the correct price and eligibility state for the selected variant only.

   A4. Multiple promotions appear to apply: the System displays only the effective promotion and price returned by the authoritative promotion/pricing rules. It must not combine discounts or imply stacking unless that rule is explicitly supported.

### Additional outcomes and service failures

   A5. Promotion data cannot be retrieved or validated: the System does not show an unverified discount or benefit as active; it may continue displaying verified base product information with a recoverable promotion-data warning.

   A6. Product or promotion data changes while the page is open: the System refreshes or revalidates the displayed promotion before a downstream purchase operation.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Promotion eligibility, validity periods, discount types, and eligible products/categories must be determined by authoritative Backend promotion data.

   • The original price, current price, discount amount/percentage, and promotional benefit must be displayed consistently and in VND.

   • The System must not represent an expired, future, ineligible, or unverified promotion as currently available.

   • This use case displays product promotions only. It does not apply vouchers, calculate final checkout totals, or guarantee that a promotional price remains valid until order placement.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The storefront and relevant product listing/detail page are reachable.

   • Product pricing and promotion data are available, or the System can omit unverified promotion information and return a defined error state.

   • No authenticated session is required to view public product promotions.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The actor sees the active, eligible product promotion information or the verified regular price.

   Failure:

   • No expired, ineligible, stacked, or unverified discount is presented as valid.

   • Viewing promotions does not modify cart, voucher, inventory, or order records.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases:

   • UC-012 — Browse Product Catalog

   • UC-015 — View Product Details

   • UC-024 — Apply Discount Code

   • UC-049 — Manage Promotions & Vouchers

## Implementation and Live Verification

   • **Backend**: `ProductCatalogController` (sale/original price fields in `GET /api/products` and `GET /api/products/{id}`), `StorefrontController` (`GET /api/homepage` banners).

   • **Frontend**: `ProductCard.jsx` (promotional badge), `productMappers.js`, `ProductHero.jsx`, `HeroSection.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Product price and discount badge — partial basic-flow evidence.*  

![Figure 1. Product price and discount badge — partial basic-flow evidence](../images/uc-017-figure-1.png)

*Figure 2\. Listing discount and gift labels — partial basic-flow evidence.*  

![Figure 2. Listing discount and gift labels — partial basic-flow evidence](../images/uc-017-figure-2.png)
