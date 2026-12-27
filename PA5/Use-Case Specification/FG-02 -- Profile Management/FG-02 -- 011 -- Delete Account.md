# Electronics Store E-commerce Website

# FG-02 \-- 011 \-- Delete Account

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Documented that account deletion is upcoming and needs retention policy. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Documented deactivation, recovery and profile deletion. | Nguyễn Công Kiên |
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

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

   UC-011 — Delete Account

## Brief Description

   A Customer starts account deletion by confirming their current password. The account is deactivated immediately. The Customer can restore access during the retention period. Once that period expires, the System permanently deletes the profile data.

   Functional group: FG-02 — Profile Management

   Actor(s): Customer (C)

   Priority: Optional

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer opens the account security settings on `/profile/info`.

   2\. The System explains deactivation, sign-out on all devices and the 30-day recovery period.

   3\. The Customer selects the option to deactivate the account.

   4\. The System identifies the account and asks for the current password.

   5\. The Customer enters the password and confirms.

   6\. The System verifies the password and deactivates the account (`POST /api/auth/account/deactivate`).

   7\. The System ends all sessions of the account and returns the Customer to the login page.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 3, the account has no local password (Google-only sign-in). The System disables password-based deactivation and directs the Customer to create a password first through UC-009.

   A2. At step 5, the Customer closes the confirmation dialog. The account remains active and no session is ended.

   A3. At step 6, the password is wrong. The System displays the error, keeps the account active and allows another attempt.

### Additional outcomes and service failures

   A4. At step 6, the service fails or times out. The System reports the failure without claiming that deactivation succeeded.

   A5. After step 7 and before the 30-day period ends, the Customer signs in with their password (UC-002). The System restores access to the account.

   A6. After the 30-day period ends without recovery, the System permanently deletes the profile data; the account can no longer be restored.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Require the current password and explicit confirmation before deactivation.

   • Explain the recovery option and its 30-day limit before accepting the request.

   • Never display or log the password.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The Customer is signed in and has access to their own security settings.

   • The account has a local password.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The account is inactive and the Customer is signed out on all devices. Profile deletion takes effect after the 30-day period if the account remains inactive.

   Failure:

   • On cancellation, a wrong password or a service failure, the account remains active.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-009 Manage Profile (initial password setup); UC-002 Login (recovery path).

## Implementation and Live Verification

   • **Backend**: `AuthController` (`POST /api/auth/account/deactivate`).

   • **Frontend**: `AccountSecurity.jsx` (deactivation dialog on `/profile/info`).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1. Account security settings showing the deactivation option and recovery terms.*

![Figure 1. Account security settings showing the deactivation option and recovery terms](../images/uc-011-figure-4.png)
