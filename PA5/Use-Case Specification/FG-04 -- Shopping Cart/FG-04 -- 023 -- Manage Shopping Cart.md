# Electronics Store E-commerce Website

# FG-04 \-- 023 \-- Manage Shopping Cart

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Nguyễn Công Kiên |
| 28/Nov/26 | 1.2 | Align cart selection, variant changes and quantity limits with Backend. | Lê Đức Thịnh (editor) |
| 19/Dec/26 | 1.3 | PA5: Updated variant changes, stock validation and voucher access. | Nguyễn Công Kiên |
| 27/Dec/26 | 1.4 | PA5 final: Restructured to the standard UC template (named alternative flows renumbered A1–A10); added guest add-to-cart redirect that keeps the chosen variant and quantity. Embedded screenshots moved to `../images/` with figure captions. | Trịnh Văn Thành |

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

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

   UC-023 — Manage Shopping Cart 

## Brief Description

   A Customer adds product variants to a saved cart, switches variants, changes quantities, removes items and selects items for checkout. The System checks availability and updates line prices, discounts and totals.

   Functional group: FG-04 — Shopping Cart

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer selects the cart icon in the header.

   2\. The System loads the Customer's saved cart and shows, for each item: image, product name, chosen variant (such as color or storage), unit price, quantity, line total, stock status, and a checkbox to select it for checkout.

   3\. The System shows the subtotal and running total for selected items. The Customer can apply a voucher through UC-024 / UC-060.

   4\. The Customer adjusts the cart as needed: changes quantity (A2), removes an item (A3), selects or deselects items (A4), or changes the variant (A6).

   5\. After each change, the System validates it against available stock, saves the cart to the Customer's account, and refreshes the line totals, subtotal, and header cart count.

   6\. The Customer selects Checkout.

   7\. The System checks that at least one eligible selected item exists. Ineligible selected rows are skipped and retained.

   8\. The System passes the selection to UC-025 Checkout for authoritative revalidation. The use case ends.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Add Product to Cart (starts instead of step 1, on a product detail page or listing). The Customer chooses a variant if the product has one and selects Add to cart. The System checks that a variant is chosen, the product is active and the variant is in stock; if no variant is chosen, it asks the Customer to pick one and adds nothing. If the same variant is already in the cart, the System increases its quantity by the chosen amount (1 by default); otherwise it adds a new line, selected for checkout by default. The System saves the cart, updates the header count and shows a confirmation. If a Guest selects Add to cart, the System redirects to UC-002 Login and, after sign-in, returns to the product and adds the originally chosen variant and quantity.

   A2. Change Item Quantity (at step 4). The Customer types a new quantity or uses the plus and minus controls. The System accepts only a strict integer from 1 to 999 that does not exceed available stock. If the input is blank, zero or not a number, the System restores the previous quantity and shows a message; above stock, A5 applies. Otherwise the System saves the quantity and updates the line total, subtotal and header count.

   A3. Remove Item (at step 4). The Customer selects Remove on an item. The System deletes the item, saves the cart and updates the subtotal and header count. If it was the last item, A8 applies.

   A4. Select Items for Checkout (at step 4). The Customer ticks or unticks an item's checkbox, or uses select all. The System saves the explicit selection and recalculates totals from eligible selected items only. Explicitly selecting an unavailable item is rejected; deselection is allowed. Select all selects eligible rows without overwriting unavailable preferences; deselect all clears all.

   A5. Requested Quantity Exceeds Stock (from A1 or A2). The System rejects the change, keeps the previous quantity and shows the available stock (for example, "Only 3 left in stock"). The Customer chooses a smaller quantity.

   A6. Change Item Variant (at step 4). The Customer chooses another variant of the same product. The System validates the target and its required stock. If the target is absent from the cart, the System replaces the source variant, resets quantity to 1 and retains the source selection. If the target already exists, the System removes the source row and leaves the target row unchanged. Choosing the current variant is a no-op; a rejected change preserves the cart.

   A7. No Items Selected (at step 7). The System does not continue and asks the Customer to select at least one item.

### Additional outcomes and service failures

   A8. Cart Is Empty (at step 2, or after the last item is removed). The System shows an empty-cart message with a link back to the homepage and disables Checkout.

   A9. Item No Longer Available (at step 2 or 7). A product in the cart was deactivated, sold out, or now has less stock than the cart quantity. The System marks the item as unavailable (or shows how many are left) without silently changing its stored selection, and excludes it from eligible selected totals. Checkout may proceed with other eligible selected rows; if none remain, checkout is rejected.

   A10. At step 5, the save request fails or the session expires. The System keeps the last saved cart, reports the error and allows a retry.

# Special Requirements

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Every add and every quantity change is checked against current stock on the server, not only in the browser.

   • The cart belongs to the Customer's account and persists after logout and on another device or browser.

   • The cart shows the current catalog price. If a price changed since the item was added, the System shows the new price with a notice.

   • Cart changes should refresh within 2 seconds under normal load.

# Preconditions

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The Customer is logged in with a customer account (a Guest is redirected to login by A1).

   • For A1 only: the product is active and the chosen variant is in stock.

# Postconditions

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The cart saved to the Customer's account matches the last confirmed items, quantities and selection, and the header cart count matches it.

   • If the Customer continued, the selected items and quantities are handed to Checkout. The cart is not emptied by this use case.

   Failure:

   • If a change was rejected or a system error occurred, the cart stays as last saved.

# Extension Points

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   • Location: Basic Flow, between steps 7 and 8, after the System confirms the selection and stock.

   • Checkout (UC-025) uses selected items only. Unselected items remain in the cart. UC-024 Apply Discount Code and UC-060 Manage Cart Voucher are available in the cart and at checkout.

## Implementation and Live Verification

   • **Backend**: `CartController` (`GET /api/me/cart`, `POST /items`, `PUT /items/{itemId}/quantity`, `PUT /items/{itemId}/variant`, `DELETE /items/{itemId}`, `PUT /items/{itemId}/selection`, `PUT /selection`).

   • **Frontend**: `CartPage.jsx`, `CartItems.jsx`, `CartItem.jsx`, `VariantPicker.jsx`, `useCart.js`, `useAddToCart.js`, `cartIntent.js` and `GuestRoute.jsx` (guest add-to-cart intent kept across login).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Shopping cart ("Giỏ hàng của bạn") with selected items, quantity steppers and the order summary — basic flow.*  

![Figure 1. Shopping cart ("Giỏ hàng của bạn") with selected items, quantity steppers and the order summary — basic flow](../images/uc-023-figure-1.png)
