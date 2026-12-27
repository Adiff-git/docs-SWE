# Electronics Store E-commerce Website

# FG-01 \-- 001 \-- Register Account

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: aligned register/verify-email flow with OTP; documented verification and UI decision. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Updated registration and six-digit email verification. | Nguyễn Công Kiên |
| 27/Dec/26 | 1.4 | PA5 final: Embedded screenshots moved to `../images/` with figure captions. Corrected registration-verification endpoints (`/confirm`, `/resend`). | Trịnh Văn Thành |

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

   UC-001 — Register Account

## Brief Description

   A Guest registers with an email address and password. The System creates the account after the Guest verifies the email address using a six-digit one-time password (OTP).

   Functional group: FG-01 — Authentication

   Actor(s): Guest (G)

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Guest selects Register from the sign-in page.

   2\. The System displays optional display name, email, password and password confirmation fields.

   3\. The Guest enters the information and selects Register.

   4\. The System validates the fields and email availability and records a pending registration.

   5\. The System requests verification delivery and displays the check-email page through UC-004.

   6\. The Guest enters the six-digit OTP. The System submits the code with the pending registration details and validates the current challenge.

   7\. The System creates the verified account and authenticated session only after confirmed completion, then returns to a safe shopping destination.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 4, email is malformed, required fields are missing, passwords differ or the password fails policy: show field validation and create no completed account.

   A2. At steps 4 or 6, the email is already in use: refuse duplicate registration and offer sign-in/recovery without exposing private account details.

   A3. At step 6, verification is expired, incorrect, reused or superseded: reject completion; UC-004 handles resend.

   A4. Before step 6, the Guest leaves: no completed account/session is reported.

### Additional outcomes and service failures

   A5. At step 5, email delivery fails: offer a controlled retry/resend and do not claim receipt.

   A6. At step 6, concurrent registration claims the same email: uniqueness validation rejects the second completion.

   A7. At steps 4–7, persistence fails or the result is uncertain: reconcile account/pending state before retry and do not create duplicate accounts.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • The display name is optional. The password must contain at least eight characters.

   • Store only password hashes; never log password or verification secrets.

   • Preserve a safe selected-cart/navigation context without merging another user’s private cart.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • Registration is enabled and the Guest can access the mailbox used.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • One verified account and a confirmed session exist; pending verification evidence is consumed.

   Failure:

   • No unsuccessful attempt is labeled a completed account or authenticated session.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-002 Login; UC-004 Verify Email; UC-007 Login with Google.

## Implementation and Live Verification

   • **Backend**: `AuthController` (`POST /api/auth/register`), `RegistrationVerificationController` (`POST /api/auth/registration-verifications/confirm`, `POST /api/auth/registration-verifications/resend`).

   • **Frontend**: `SignupPage.jsx`, `AuthScreen.jsx`, `useAuthForm.js`, `SignupVerifyScreen.jsx`, `useSignupVerify.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1. Registration form with email, password and password confirmation fields.*

![Figure 1. Registration form with email, password and password confirmation fields](../images/uc-001-figure-2.png)

*Figure 2. Registration form showing validation errors for an invalid email and mismatched passwords.*

![Figure 2. Registration form showing validation errors for an invalid email and mismatched passwords](../images/uc-001-figure-1.png)
