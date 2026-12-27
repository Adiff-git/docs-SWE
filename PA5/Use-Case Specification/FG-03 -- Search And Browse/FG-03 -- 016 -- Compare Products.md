# Electronics Store E-commerce Website

# FG-03 \-- 016 \-- Compare Products

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Clarified same-category comparison and unsupported selection cases. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Clarified category and comparison limits. | Nguyễn Công Kiên |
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

   UC-016 — Compare Products

## Brief Description

   A Guest or Customer selects two or three products from the same category and views their key attributes side by side to evaluate differences in price, specifications, and suitability. The System presents comparable catalog facts without inventing missing values or making an unsupported universal-best claim.

   Functional group: FG-03 — Search and Browse

   Actor(s): Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Guest or Customer opens a product listing or product detail page.

   2\. The Guest or Customer selects the compare action for a product. The System adds the product to a temporary comparison selection and indicates the current selection count.

   3\. The Guest or Customer selects another product from the same category.

   4\. The System validates that the selected products belong to the same category and that the comparison contains no more than three products.

   5\. When at least two valid products are selected, the Guest or Customer opens the comparison view.

   6\. The System retrieves current product and variant attributes and displays the selected products in side-by-side columns or cards.

   7\. The System aligns comparable attributes, such as price, processor/chipset, memory, storage, display, battery, and other category-relevant specifications. Missing attributes are marked as unavailable.

   8\. The Guest or Customer may remove or replace a selected product, return to the catalog, or open a product detail through UC-015.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Only one product is selected: the System keeps the selection and prompts the actor to select at least one more product before opening the comparison.

   A2. The actor attempts to add a fourth product: the System prevents the selection or requires the actor to remove one of the existing products first.

   A3. The actor selects products from different categories: the System rejects the incompatible selection and explains that products must belong to the same category.

   A4. A selected product has missing technical attributes: the System displays “Not available” for those fields and continues comparing the attributes that are present.

### Additional outcomes and service failures

   A5. A selected product becomes unpublished or unavailable: the System marks it as unavailable or removes it from the active comparison and does not present it as purchasable.

   A6. The comparison/catalog service fails or times out: the System displays a retry state and preserves the current selection where possible; it does not fabricate comparison values.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • The comparison must contain two or three products from the same category.

   • Product identifiers and variant identifiers must remain unambiguous; prices and availability must be current and traceable to catalog records.

   • Comparable technical attributes must use consistent units and labels. Non-comparable or missing fields must be explicitly marked rather than guessed.

   • The comparison view should emphasize factual differences and must not claim that one product is universally best when suitability depends on customer priorities.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The public catalog and product-detail data are reachable.

   • At least two published products from a common category are available for a successful comparison.

   • No authenticated session is required for public product comparison.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • A side-by-side comparison of two or three same-category products is displayed with verified product attributes.

   Failure:

   • Invalid selections do not produce a misleading comparison.

   • No product, inventory, cart, customer, or order data is modified.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases:

   • UC-012 — Browse Product Catalog

   • UC-013 — Search Products

   • UC-014 — Filter & Sort Products

   • UC-015 — View Product Details

## Implementation and Live Verification

   • **Backend**: `ProductComparisonController` (`POST /api/products/compare`; returns every saved specification key of the compared variants).

   • **Frontend**: `ComparisonPage.jsx` (`/comparison`), `ComparisonProductPicker.jsx`, `ComparisonSpec.jsx`, `useComparison.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Product comparison page ("So sánh sản phẩm") showing three laptops side by side with aligned CPU, RAM, SSD, display, weight and stock — basic flow.*  

![Figure 1. Product comparison page ("So sánh sản phẩm") showing three laptops side by side with aligned CPU, RAM, SSD, display, weight and stock — basic flow](../images/uc-016-figure-1.png)
