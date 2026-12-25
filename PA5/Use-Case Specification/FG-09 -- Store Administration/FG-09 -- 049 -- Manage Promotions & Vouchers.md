# Electronics Store E-commerce Website

# FG-09 \-- 049 \-- Manage Promotions & Vouchers

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Aligned admin voucher configuration with manual code entry in UC-024. | Project team (editorial update) |
| 21/Dec/26 | 1.3 | PA5: Aligned with live AdminVoucherController (CRUD, status lifecycle, customer wallet grants) and LiveVouchersScreen verified on running stack. | Nguyễn Hoàng Gia |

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
    - [Application Screens](#application-screens)

# Use-Case Name

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

   UC-049 — Manage Promotions & Vouchers

## Brief Description

   An authenticated Administrator creates, inspects, edits, activates/deactivates and grants discount vouchers to customer wallets so eligible Customers can apply them in cart (`UC-060`, `UC-024`) and checkout (`UC-025`).

   Functional group: FG-09 — Store Administration

   Actor(s): Administrator (A)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. The Administrator opens Voucher Management (`/admin/vouchers`) in the Admin Workspace.

   2\. The System verifies `ROLE_ADMIN` authorization and loads paginated vouchers via `GET /api/admin/vouchers` with code, title, discount type (`FIXED_AMOUNT` or `PERCENTAGE`), discount value, minimum subtotal, validity window, usage limits and status.

   3\. To create a voucher, the Administrator selects Create Voucher, enters the unique voucher code, title, discount type and value, minimum order threshold, validity dates, scope/category restrictions (if any) and usage quotas, then submits `POST /api/admin/vouchers`.

   4\. The System validates the definition, persists the voucher and refreshes the list.

   5\. To update an existing voucher, the Administrator edits mutable fields and submits a patch payload (`PATCH /api/admin/vouchers/{voucherId}`), or toggles voucher lifecycle status via the dedicated status endpoint.

   6\. To issue a voucher directly into a customer's wallet (`UC-060`), the Administrator opens the Grant action, specifies the target customer identifier (preserving exact integer precision) and confirms the grant request.

   7\. The System records the wallet entitlement so the Customer can see and apply the voucher in their cart and checkout.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 3, the voucher code duplicates an existing code, the discount value is non-positive (or `> 100%` for percentage vouchers), or `startsAt >= endsAt`. The System rejects creation (`400`/`409`) and displays validation feedback.

   A2. At step 5, an edit attempts to mutate locked fields on an already-redeemed voucher or violates usage-limit invariants. The System rejects the update (`400`/`409`) and preserves the stored voucher definition.

   A3. At step 6, the target customer does not exist or has already reached the per-customer entitlement limit. The System rejects the grant (`404`/`409`) with an informative message.

### Additional outcomes and service failures

   A4. At any step, an unauthenticated or non-admin user calls `/api/admin/vouchers/**`. The System returns `401`/`403` without revealing or changing voucher data.

   A5. At steps 2–6, a network or server error occurs. The System reports the error and allows retry without duplicating vouchers or grants.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Enforce `ROLE_ADMIN` authorization on all `/api/admin/vouchers/**` endpoints.

   • Enforce voucher code uniqueness and consistent eligibility rules shared with `UC-024 Apply Discount Code` and `UC-060 Manage Cart Voucher`.

   • Preserve lossless numeric identifiers when granting vouchers to customer accounts.

   • Existing historical order redemptions remain immutable when a voucher is later edited or deactivated.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Administrator is authenticated with `ROLE_ADMIN` via `UC-002 Login`.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • Created, updated, status-changed or granted vouchers are persisted and immediately enforced by cart/checkout voucher validation.

   Failure:

   • Invalid definitions or grants are rejected; existing vouchers and customer entitlements remain unchanged.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Related use cases: `UC-024 Apply Discount Code`; `UC-060 Manage Cart Voucher`; `UC-025 Checkout`; `UC-056 Manage Shopping Cart via AI`.

### Implementation and Live Verification

   • **Backend**: `AdminVoucherController` (`/api/admin/vouchers/**`, status transitions, customer wallet grants).

   • **Frontend**: `LiveVouchersScreen.jsx`, `api/adminVouchers.js`.

   • **Live test verification (21/Dec/26)**: Verified `200 OK` on `GET /api/admin/vouchers?page=0&size=2` as `demo_admin` (returning seeded vouchers including `DEMO_LAPTOP_CODE`, `FIXED_AMOUNT`, `50000` VND), plus passing Frontend unit tests for voucher creation/patch/status/grant payload contracts.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Admin Promotions & Vouchers screen ("Quản lý khuyến mãi & Voucher") showing voucher list, creation, status toggles, and wallet grant actions.*

![Figure 1. Admin Promotions & Vouchers screen ("Quản lý khuyến mãi & Voucher") showing voucher list, creation, status toggles, and wallet grant actions.](../images/uc-049-vouchers.png)

