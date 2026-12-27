# Electronics Store E-commerce Website

# FG-03 \-- 014 \-- Filter & Sort Products

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Clarified filter/sort combinations and no-match results. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Updated filters and sorting. | Nguyễn Công Kiên |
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

   UC-014 — Filter & Sort Products

## Brief Description

   A Guest or Customer narrows a product catalog or search-result list by applying supported product attributes and sorting options. The System returns only published products that satisfy the selected criteria and clearly reports when no products match.

   Functional group: FG-03 — Search and Browse

   Actor(s): Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Guest or Customer opens a category listing or a product-search result list.

   2\. The System displays the available filter controls for the current product category, the current sorting option, and any filters already applied.

   3\. The Guest or Customer selects available filters, such as brand and price range.

   4\. The Guest or Customer selects Apply Filters.

   5\. The System validates the selected criteria, including the price range, and submits the filter request with the current category and search context.

   6\. The System retrieves published products that satisfy the criteria and applies the selected supported sort order, such as popularity or price where available.

   7\. The System displays the matching product cards, result count, applied-filter chips, clear-all action, and pagination controls.

   8\. The Guest or Customer may change the sort order, remove an individual filter, clear all filters, or open a product through UC-015 View Product Details.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 3 or 5, the price range is invalid (for example, the minimum exceeds the maximum or a value is outside the accepted range): the System displays a validation message and does not replace the last valid result set.

   A2. At step 6, no products satisfy the selected criteria: the System displays an empty-results state, identifies the active criteria, and offers a clear-all action or a way to relax the filters.

   A3. A selected attribute is not supported for the current category: the System rejects or ignores the unsupported criterion according to the approved filter contract and must not return products as though that criterion had been applied.

### Additional outcomes and service failures

   A4. Catalog data changes while the filter request is being processed: the System displays the latest validated result set and does not include unpublished products.

   A5. The filter/search service fails or times out: the System displays a recoverable error and retry action, preserves the actor's selected criteria, and does not fabricate results or counts.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Filter options must be category-aware and based on supported catalog attributes; missing attributes must not be inferred.

   • The System must apply all selected criteria consistently and display the active criteria so the actor can understand why products are included.

   • Price values must be validated and displayed in VND. The exact inclusive/exclusive boundary rules for price ranges must be consistent across Frontend and Backend.

   • Sorting options must be explicit and deterministic.

   • Result counts and pagination must reflect the same active filter and sort state. Clearing filters must remove all active criteria.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The storefront and the relevant category or search-result context are reachable.

   • Catalog attributes and filter/search services are available, or the System can return a defined empty/error state.

   • No authenticated session is required to filter public catalog products.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • A result list matching the valid selected criteria and sort order is displayed.

   • The current filter and sort state is visible and can be changed or cleared.

   Failure:

   • Invalid or unsupported criteria do not silently produce misleading results.

   • No unpublished product or unauthorized catalog data is exposed, and no persistent business data is modified.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases:

   • UC-012 — Browse Product Catalog

   • UC-013 — Search Products

   • UC-015 — View Product Details

   • UC-016 — Compare Products

## Implementation and Live Verification

   • **Backend**: `ProductCatalogController` (`GET /api/products` filter and sort parameters), `CategoryCatalogController` (`GET /api/categories/{id}/filters`).

   • **Frontend**: `CategoryFilters.jsx`, `PriceRangeFilter.jsx`, `SpecificationFilter.jsx`, `ActiveFilterBar.jsx`, `filterParams.js` (filters kept in the URL across refresh; reset-query button), `useFilterOption.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Filters, active criteria and sorting — basic flow.*  

![Figure 1. Filters, active criteria and sorting — basic flow](../images/uc-014-figure-1.png)

*Figure 2\. No matching filters — alternative flow.*  

![Figure 2. No matching filters — alternative flow](../images/uc-014-figure-2.png)

*Figure 3\. Mobile filter controls — basic flow.*  

![Figure 3. Mobile filter controls — basic flow](../images/uc-014-figure-3.png)
