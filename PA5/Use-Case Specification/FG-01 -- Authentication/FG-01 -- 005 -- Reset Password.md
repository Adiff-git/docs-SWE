# Electronics Store E-commerce Website

# FG-01 \-- 005 \-- Reset Password

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Marked reset-password use case as a future requirement with security acceptance conditions. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Clarified password recovery and expired links. | Nguyễn Công Kiên |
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

   UC-005 — Reset Password

## Brief Description

   A user who cannot use the local password requests a recovery link and sets a new password after proving control of valid recovery evidence.

   Functional group: FG-01 — Authentication

   Actor(s): Guest (G), Customer (C)

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The actor selects Forgot Password from Login.

   2\. The System displays the recovery-email form.

   3\. The actor submits an email; the System validates its format and presents the same neutral check-email response for eligible and unknown accounts.

   4\. Where recovery is eligible, the System sends a bounded, single-use recovery link.

   5\. The actor opens a valid link and enters/ confirms a new password on the reset form.

   6\. The System validates the recovery evidence and password, stores the new hash and consumes the evidence consistently.

   7\. The System confirms the password change and offers Login.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 3, email format is invalid: show input validation.

   A2. At step 3, no eligible local-password account matches: keep the neutral delivery response and do not expose account existence.

   A3. At step 5, the link is expired, invalid or consumed: display an expired-link message and offer a new request.

   A4. At step 6, the password is shorter than eight characters or confirmation differs: reject and preserve the form context safely.

### Additional outcomes and service failures

   A5. Before step 6, the actor cancels: do not change the stored password.

   A6. At step 4, delivery fails or requests are throttled: show safe retry guidance.

   A7. At step 6, persistence fails/response is uncertain: do not claim success; reconcile evidence consumption before retry.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • The new password must contain at least eight characters.

   • Require a fresh login after a successful password reset.

   • Never expose the password or recovery token in UI diagnostics or logs.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The actor can access the recovery mailbox; the recovery service is enabled.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The password hash is updated once and the recovery evidence cannot be replayed.

   Failure:

   • Rejected recovery leaves the password unchanged and does not disclose account existence.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-002 Login; UC-006 Change Password.

## Implementation and Live Verification

   • **Backend**: `PasswordResetController` (`POST /api/auth/password-reset/request`, `POST /api/auth/password-reset`).

   • **Frontend**: `ForgotPasswordScreen.jsx` (`/forgot-password`), `ResetPasswordScreen.jsx` (`/reset-password`).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Recovery request.*  

![Figure 1. Recovery request](../images/uc-005-figure-1.png)

*Figure 2\. Check-email response.*  

![Figure 2. Check-email response](../images/uc-005-figure-2.png)

*Figure 3\. New-password form.*  

![Figure 3. New-password form](../images/uc-005-figure-3.png)

*Figure 4\. Confirmed password change.*  

![Figure 4. Confirmed password change](../images/uc-005-figure-4.png)

*Figure 5\. Expired recovery link — alternative flow.*  

![Figure 5. Expired recovery link — alternative flow](../images/uc-005-figure-5.png)
