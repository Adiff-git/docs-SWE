# Electronics Store E-commerce Website

# FG-04 \-- 024 \-- Apply Discount Code

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Nguyễn Công Kiên |
| 28/Nov/26 | 1.2 | Correct UC identifier and document manual-code vs wallet contract discrepancy. | Lê Đức Thịnh (editor) |
| 19/Dec/26 | 1.3 | PA5: Documented code entry and wallet selection in cart and checkout. | Nguyễn Công Kiên |
| 27/Dec/26 | 1.4 | PA5 final: Restructured to the standard UC template (numbered alternatives, constraint/condition/state subsections, related use cases). Embedded screenshots moved to `../images/` with figure captions. | Trịnh Văn Thành |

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

   UC-024 — Apply Discount Code 

## Brief Description

   A Customer enters a voucher code or selects a voucher from their wallet in the cart or during checkout. The System checks eligibility and displays the discount and updated total. The Customer can replace or remove the voucher before placing the order.

   Functional group: FG-04 — Shopping Cart

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer opens the voucher controls in the cart or at checkout.

   2\. The System shows a code field, the wallet vouchers (usable vouchers first, largest estimated saving on top) and any current selection.

   3\. The Customer enters a code and selects Apply, or chooses a wallet voucher.

   4\. The System validates the voucher against the Customer and the selected items (`PUT /api/me/cart/voucher` with `{code}` or `{walletEntitlementId}`).

   5\. The System displays the applied voucher, discount and revised total.

   6\. The Customer continues shopping or proceeds with checkout.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 4, the code is invalid, expired or unavailable. The System explains the rejection and lets the Customer try another voucher.

   A2. At step 4, the selected items fail the voucher conditions (for example, an unmet minimum subtotal). The System explains why the discount cannot apply.

   A3. At step 3, the Customer enters another code or selects another wallet voucher. The System validates the replacement and shows the confirmed selection.

   A4. At step 5, the Customer clears the voucher (`DELETE /api/me/cart/voucher`). The System recalculates the total without the discount.

### Additional outcomes and service failures

   A5. After step 5, the cart changes. The System rechecks eligibility and explains any removal of a previously applied voucher.

   A6. At step 4, the service fails. The System displays an error and allows a retry without presenting an unconfirmed discount.

# Special Requirements

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Apply at most one voucher at a time.

   • Limit the discount to the eligible amount.

   • Applying a voucher only previews the discount; checkout revalidates it before the order is placed.

# Preconditions

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The Customer is signed in and has selected items in the cart.

# Postconditions

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The cart and order summary reflect the confirmed voucher selection and recalculated total. Applying or removing a voucher alone does not place an order.

   Failure:

   • A rejected or failed request leaves the previous voucher selection and totals unchanged.

# Extension Points

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Extends UC-023 Manage Shopping Cart and UC-025 Checkout (order review). Related use cases: UC-060 Manage Cart Voucher.

## Implementation and Live Verification

   • **Backend**: `CartVoucherController` (`PUT /api/me/cart/voucher` with `{code}` or `{walletEntitlementId}`, `DELETE /api/me/cart/voucher`), `VoucherController` (`GET /api/me/vouchers`).

   • **Frontend**: `cart/VoucherPicker.jsx`, `checkout/VoucherPicker.jsx`, `cartApi.real.js` (`applyCartVoucher`), `useCheckout.js` (`applyCode`).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1. Validation message after an invalid discount code is submitted.*

![Figure 1. Validation message after an invalid discount code is submitted](../images/uc-024-figure-5.png)
