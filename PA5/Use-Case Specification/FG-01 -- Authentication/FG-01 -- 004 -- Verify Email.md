# Electronics Store E-commerce Website

# FG-01 \-- 004 \-- Verify Email

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Reconciled verification flow with OTP-based backend and kept unresolved OTP UI/expiry decisions explicit. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Documented code entry, resend and verification outcomes. | Nguyễn Công Kiên |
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

   UC-004 — Verify Email

## Brief Description

   A Guest enters the six-digit code sent to their registration email address. The Guest can request a new code if the first one expires or fails to arrive.

   Functional group: FG-01 — Authentication

   Actor(s): Guest (G)

   Priority: Optional

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. UC-001 creates a pending registration and requests verification delivery.

   2\. The System displays a six-digit code field and a resend option.

   3\. The Guest retrieves the verification OTP from the email message and enters it in the registration verification interface.

   4\. The System checks the submitted code against the active registration challenge.

   5\. The System rechecks email uniqueness and completes the verified account/session atomically with consumption of verification evidence.

   6\. After verification succeeds, the Guest continues to the intended shopping destination.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 4, evidence is invalid, expired, used or superseded: reject confirmation and offer resend.

   A2. At step 2, the Guest requests resend: apply rate controls, replace prior evidence and display the delivery outcome.

   A3. At step 3, the code is incomplete. The System keeps confirmation disabled until all six digits are entered.

### Additional outcomes and service failures

   A4. At step 5, the email has become unavailable: reject duplicate-account completion.

   A5. At steps 1–3, delivery is delayed/unavailable: show retry guidance without claiming email receipt.

   A6. At step 5, persistence fails or a repeated callback arrives: reconcile the result and do not create a second account/session through replay.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Resending invalidates earlier evidence; secrets must be single-use and excluded from logs.

   • This Guest registration flow is separate from the signed-in change-email subflow in UC-009.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • A pending registration exists; verification delivery is enabled.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The verified account/session is created once and verification evidence is consumed.

   Failure:

   • Failed verification does not create a verified account or disclose another registration.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-001 Register Account; UC-009 Manage Profile.

## Implementation and Live Verification

   • **Backend**: `RegistrationVerificationController` (`/api/auth/registration-verifications`), `EmailVerificationController` (`/api/me/email-verification-challenges`, `/{id}/confirm`).

   • **Frontend**: `SignupVerifyScreen.jsx`, `useSignupVerify.js`, `AccountSecurity.jsx` (email-change verification).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1. Email verification screen with the six-digit code field and resend option.*

![Figure 1. Email verification screen with the six-digit code field and resend option](../images/uc-004-figure-2.png)

*Figure 2. Error message after an incorrect verification code is submitted.*

![Figure 2. Error message after an incorrect verification code is submitted](../images/uc-004-figure-3.png)
