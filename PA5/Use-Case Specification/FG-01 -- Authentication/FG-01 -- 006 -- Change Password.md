# Electronics Store E-commerce Website

# FG-01 \-- 006 \-- Change Password

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Clarified password-change authorization and invalid/current-password behavior. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Updated password validation and sign-in after a change. | Nguyễn Công Kiên |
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

   UC-006 — Change Password

## Brief Description

   An authenticated Customer with an existing local password changes it after proving the current password and signs in again after session revocation.

   Functional group: FG-01 — Authentication

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer opens Change Password from the profile.

   2\. The System verifies the session and local-password eligibility and displays current/new/confirmation inputs.

   3\. The Customer enters the values and selects Save New Password.

   4\. The System checks the current password, new-password policy, confirmation and non-reuse.

   5\. The System stores the new password hash and revokes all account sessions.

   6\. The System reports the confirmed change and requires fresh login.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 2, the account has no local password: offer the separately approved initial-password path within UC-009 rather than requesting a nonexistent current password.

   A2. At step 4, the current password is wrong: reject without changing the password.

   A3. At step 4, the new password equals the old one, fails policy or differs from confirmation: show validation.

### Additional outcomes and service failures

   A4. At steps 2 or 5, the session is invalid or account inactive: deny the change.

   A5. Before step 3, the Customer cancels: retain the existing password.

   A6. At step 5, persistence/session revocation fails or the outcome is uncertain: report an unconfirmed result and reconcile; do not promise revocation without evidence.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • The new password must contain at least eight characters.

   • Do not invent mandatory uppercase, lowercase, digits or symbols.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • An active Customer has a valid session and an existing local password.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The new hash is stored, all sessions are revoked and fresh login is required.

   Failure:

   • Rejected changes retain the previous password; no unrelated account changes.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-002 Login; UC-005 Reset Password; UC-009 Manage Profile.

## Implementation and Live Verification

   • **Backend**: `AuthController` (`PUT /api/auth/password`).

   • **Frontend**: `AccountSecurity.jsx` on `/profile/info`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Change Password form ("Đổi mật khẩu") rejecting an incorrect current password — alternative flow.*  

![Figure 1. Change Password form ("Đổi mật khẩu") rejecting an incorrect current password — alternative flow](../images/uc-006-figure-1.png)

*Figure 2\. Password changed successfully; the Customer is asked to sign in again — basic flow.*  

![Figure 2. Password changed successfully; the Customer is asked to sign in again — basic flow](../images/uc-006-figure-2.png)
