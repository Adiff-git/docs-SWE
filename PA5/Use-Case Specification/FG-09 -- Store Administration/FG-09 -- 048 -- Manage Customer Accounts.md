# Electronics Store E-commerce Website

# FG-09 \-- 048 \-- Manage Customer Accounts

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Distinguished admin customer lock/reactivation from customer account deletion. | Project team (editorial update) |
| 21/Dec/26 | 1.3 | PA5: Aligned with live AdminCustomerController (search, detail, suspend/reactivate) and AdminPointsController (loyalty-points wallet & cash-out) plus LiveCustomersScreen. | Nguyễn Hoàng Gia |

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

   UC-048 — Manage Customer Accounts

## Brief Description

   An authenticated Administrator searches and inspects customer accounts, suspends or reactivates customer access with a recorded reason, and inspects or processes loyalty-points cash-outs on behalf of a customer.

   Functional group: FG-09 — Store Administration

   Actor(s): Administrator (A)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. The Administrator opens Customer Management (`/admin/customers`) in the Admin Workspace.

   2\. The System verifies `ROLE_ADMIN` authorization and loads a paginated customer list via `GET /api/admin/customers` with optional search query and account-status filters.

   3\. The Administrator selects a customer row to inspect account details (`GET /api/admin/customers/{customerId}`) and loyalty-points balance and ledger (`GET /api/admin/users/{userId}/points`).

   4\. To suspend an active customer account (or reactivate a suspended account), the Administrator opens the status-change dialog, selects the target status, enters an administrative reason and confirms.

   5\. The System sends the 3-key status command to `AdminCustomerController`, updates the customer's account status, revokes active sessions on suspension, and returns the updated account record.

   6\. To process a loyalty-points cash-out, the Administrator enters the cash-out amount (within the customer's `balanceVnd`) and reason, and submits to `AdminPointsController` (`/api/admin/users/{userId}/points/**`).

   7\. The System debits the customer's points wallet atomically, appends a ledger entry and displays a confirmation toast with the exact amount.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 2, no customer matches the search query or status filter. The System displays an empty-results state without error.

   A2. At step 4–5, the target account is an Administrator account or the requested status transition is invalid (e.g., suspending an already suspended account or missing required reason). The System rejects the command (`400`/`403`/`409`) and keeps the account status unchanged.

   A3. At step 6, the cash-out amount is zero/negative, non-numeric, or exceeds the customer's available `balanceVnd`. The System rejects the cash-out (`400`/`409`) and leaves the wallet balance unchanged.

   A4. At step 4 or 6, the Administrator closes the dialog after a `4xx` error. The System clears the transient error message so subsequent dialogs open cleanly.

### Additional outcomes and service failures

   A5. At any step, a non-admin user attempts to call `/api/admin/customers/**` or `/api/admin/users/{userId}/points/**`. The System rejects the request (`401`/`403`).

   A6. At steps 2, 3, 5 or 7, a network or server error occurs. The System displays an error message without corrupting account status or points balances.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Enforce `ROLE_ADMIN` authorization on all customer-administration and admin-points endpoints.

   • Distinguish administrative suspension/reactivation from customer self-deactivation (`UC-011 Delete Account`).

   • Preserve exact precision for large VND points amounts (`> 53-bit` lossless JSON parsing in Frontend `LiveCustomersScreen`).

   • Never expose customer password hashes or authentication secrets in admin customer detail responses.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Administrator is authenticated with `ROLE_ADMIN` via `UC-002 Login`.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • Customer status changes take effect immediately (suspended accounts cannot sign in or refresh sessions; reactivated accounts regain access) and points cash-outs are atomically recorded in the points ledger.

   Failure:

   • Customer account status and points wallet balance remain unchanged.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Related use cases: `UC-002 Login`; `UC-011 Delete Account`; `UC-061 Redeem Points`.

### Implementation and Live Verification

   • **Backend**: `AdminCustomerController` (`/api/admin/customers/**`), `AdminPointsController` (`/api/admin/users/{userId}/points/**`).

   • **Frontend**: `LiveCustomersScreen.jsx`, `api/adminCustomers.js`, `api/adminPoints.js`.

   • **Live test verification (21/Dec/26)**: Verified `200 OK` as `demo_admin` on `GET /api/admin/customers?page=0&size=2`, `GET /api/admin/customers/1` (`demo_browse`, `ACTIVE`), and `GET /api/admin/users/1/points` (`balanceVnd: 0`, paginated ledger), plus passing `tests/components/AdminFixes.test.jsx` regression tests for lossless cash-out formatting and error cleanup.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Admin Customer Accounts screen ("Quản lý khách hàng") showing search/status filter controls and paginated customer accounts table.*

![Figure 1. Admin Customer Accounts screen ("Quản lý khách hàng") showing search/status filter controls and paginated customer accounts table.](../images/uc-048-customers.png)

