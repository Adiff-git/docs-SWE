# Electronics Store E-commerce Website

# FG-04 \-- 060 \-- Manage Cart Voucher

# Version 1.1

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 19/Dec/26 | 1.0 | Documented wallet selection, replacement and removal across cart and checkout. | Nguyen Cong Kien |
| 27/Dec/26 | 1.1 | PA5 final: Voucher lists in cart and checkout are sorted with usable vouchers first and the largest estimated saving on top (Frontend-SWE `1a42d22`). Embedded screenshots moved to `../images/` with figure captions. | Trịnh Văn Thành |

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

   UC-060 — Manage Cart Voucher

## Brief Description

   A Customer chooses a voucher from their wallet, replaces it or removes it in the shopping cart or during checkout. Both screens use the same selection and show the resulting discount and total.

   Functional group: FG-04 — Shopping Cart

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer opens the cart or proceeds to order review at checkout.

   2\. The System displays the current voucher selection and the Customer’s wallet. Each entry shows the code, title and discount. Checkout also shows the minimum subtotal and expiry date when available. Both lists show usable vouchers first, ordered by the largest estimated saving for the current subtotal.

   3\. The Customer reviews the eligible vouchers and chooses Apply in the cart or selects a voucher option at checkout.

   4\. The System submits the selected wallet entry for validation against the current cart and disables further voucher changes while the update is pending.

   5\. The System displays the confirmed selection, voucher discount and recalculated total.

   6\. The Customer continues shopping or reviewing the order. The same voucher selection applies when the Customer moves between cart and checkout.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 2, the wallet is empty and no voucher is selected. The System displays an empty-wallet message. The Customer may continue without a voucher or enter a code through UC-024.

   A2. At step 2, more wallet entries are available in the cart. The Customer requests the next page and reviews the additional vouchers.

   A3. At step 3, a voucher is ineligible. The System disables its selection and displays the available reason, such as an unmet minimum subtotal or an expired voucher.

   A4. At step 3, the Customer selects another eligible voucher. Once confirmed, it replaces the previous selection and the System updates the totals.

   A5. At step 3, the Customer chooses “Bỏ mã” in the cart or “Không dùng voucher” at checkout. The System removes the selection and refreshes the cart totals.

   A6. At step 3, the Customer enters a discount code. UC-024 handles code submission. A successful application resumes at step 5.

### Additional outcomes and service failures

   A7. At step 2, the cart cannot load the wallet. The System displays a loading error separately from the empty-wallet message.

   A8. At step 4, validation rejects the selection or the update fails. The System reports the error and re-enables the controls. The Customer can retry or choose another voucher.

   A9. At step 5, a cart change makes the voucher ineligible. When the cart reports that the voucher was cleared, the System displays the reason and the revised total.

   A10. At checkout, the selected voucher is absent from the loaded wallet list. The System still shows its applied code and allows removal.

# Special Requirements

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Keep at most one voucher selected for the cart. Use the wallet entry identifier for wallet selections and the code entry flow for manually supplied codes.

   • Use the confirmed cart response for discount amounts. At checkout, account for shipping and redeemed points when displaying the payable total.

   • Keep voucher controls disabled during an update to prevent overlapping changes.

# Preconditions

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The Customer is signed in and has opened their cart or reached checkout.

   • Applying a wallet voucher requires an eligible entry. Removal requires an existing selection.

# Postconditions

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   • Success. The cart records the confirmed voucher or no voucher, and the displayed total reflects the selection.

   • Failure. The System reports the error without presenting an unconfirmed discount. Managing a voucher alone does not place an order.

# Extension Points

Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   • UC-060 extends UC-023 Manage Shopping Cart when the Customer chooses or removes a voucher in the cart.

   • UC-060 extends UC-025 Checkout when the Customer applies or removes a voucher during order review.

   • UC-024 Apply Discount Code extends UC-060 when the Customer enters a code manually.

## Implementation and Live Verification

   • **Backend**: `CartVoucherController` (`PUT`/`DELETE /api/me/cart/voucher`), `VoucherController` (`GET /api/me/vouchers`).

   • **Frontend**: `cart/VoucherPicker.jsx`, `checkout/VoucherPicker.jsx`, `useVoucherWallet.js`, `voucherDiscount.js` (`sortVouchersByDiscount`).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1. Cart wallet with eligible and unavailable vouchers.*

![Figure 1. Cart wallet with eligible and unavailable vouchers](../images/uc-060-figure-1.png)

*Figure 2. Applied voucher, removal control and discounted cart total.*

![Figure 2. Applied voucher, removal control and discounted cart total](../images/uc-060-figure-3.png)

*Figure 3. Checkout voucher options and the option to continue without a voucher.*

![Figure 3. Checkout voucher options and the option to continue without a voucher](../images/uc-060-figure-2.png)
