# Electronics Store E-commerce Website

# FG-02 \-- 010 \-- Manage Shipping Addresses

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Specified atomic default-address invariants and safe deletion fallback. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Clarified address validation and default selection. | Nguyễn Công Kiên |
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

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

   UC-010 — Manage Shipping Addresses

## Brief Description

   A Customer views, adds, edits, deletes and selects a default address in their own address book, preserving delivery snapshots on previously placed orders.

   Functional group: FG-02 — Profile Management

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer opens the address book or address selection during checkout.

   2\. The System authenticates the Customer and retrieves owned addresses with the default clearly identified.

   3\. The Customer selects Add Address and enters recipient name, delivery phone, location selections, detailed address and optional supported label/default choice.

   4\. The System validates required values and the permitted address count, then saves the new owned address.

   5\. The System makes the first address default, or transfers default status when requested, and displays the confirmed list.

   6\. The Customer may edit an owned address and save validated complete recipient/address values.

   7\. The Customer may make another owned address default, or select Delete and confirm the selected address.

   8\. The System applies the valid operation consistently, refreshes the list and returns the selected address to checkout when requested.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 2, the address book is empty: show add-address guidance; checkout cannot continue without a valid delivery address.

   A2. At steps 4 or 6, recipient/address fields are missing, malformed or too long: identify errors and preserve the last saved values.

   A3. At step 4, the address limit is reached: reject addition without discarding existing addresses.

   A4. At steps 6–8, an address is absent or belongs to another user: deny read/write.

   A5. At step 7, the selected address is already default: retain that state. Directly clearing the only default is prohibited.

   A6. At step 7, deletion is cancelled: retain the address.

### Additional outcomes and service failures

   A7. After deleting the default, Backend AddressServiceImpl (main branch) selects the remaining address with the greatest ID; deleting the last address leaves no default. This rule is verified by code inspection, while frontend integration remains unverified.

   A8. Editing/deleting an address never rewrites the recipient snapshot of an already placed order.

   A9. At any step, an expired session or save/network failure is shown honestly; uncertain outcomes require reload before retry.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Validate the recipient name, delivery phone and address before saving. Preserve these fields when changing the default address.

   • Maintain exactly one default while the book is nonempty, with atomic default transfer.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The Customer is authenticated.

   • Successful mutation targets an owned address; required fields satisfy the approved validation contract.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The address book reflects the confirmed operation and valid default; checkout can use an owned saved address.

   Failure:

   • Rejected operations leave the book unchanged and expose no other Customer’s address.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-009 Manage Profile; UC-025 Checkout; UC-026 Place Order.

## Implementation and Live Verification

   • **Backend**: `AddressController` (`GET`/`POST /api/me/addresses`, `GET`/`PUT`/`DELETE /api/me/addresses/{id}`).

   • **Frontend**: `AddressesPage.jsx`, `AddressBookScreen.jsx`, `AddressFormDialog.jsx`, `AddressDeleteDialog.jsx`, `useAddresses.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Address list, default and management actions.*  

![Figure 1. Address list, default and management actions](../images/uc-010-figure-1.png)

*Figure 2\. Add address.*  

![Figure 2. Add address](../images/uc-010-figure-2.png)

*Figure 3\. Edit address.*  

![Figure 3. Edit address](../images/uc-010-figure-3.png)

*Figure 4\. Select an owned delivery address.*  

![Figure 4. Select an owned delivery address](../images/uc-010-figure-4.png)

*Figure 5\. Delete confirmation and cancel.*  

![Figure 5. Delete confirmation and cancel](../images/uc-010-figure-5.png)

*Figure 6\. Address validation — alternative flow.*  

![Figure 6. Address validation — alternative flow](../images/uc-010-figure-6.png)

*Figure 7\. Mobile add-address form.*  

![Figure 7. Mobile add-address form](../images/uc-010-figure-7.png)
