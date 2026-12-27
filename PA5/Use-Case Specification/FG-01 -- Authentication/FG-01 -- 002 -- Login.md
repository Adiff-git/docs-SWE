# Electronics Store E-commerce Website

# FG-01 \-- 002 \-- Login

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Verified sign-in success/failure semantics, neutral invalid-credential messaging and no session on failed authentication. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Clarified sign-in and session handling. | Nguyễn Công Kiên |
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

   UC-002 — Login

## Brief Description

   A Guest signs in with an eligible local-password account and returns to the appropriate storefront or administrator destination.

   Functional group: FG-01 — Authentication

   Actor(s): Guest (G)

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Guest opens Login, optionally from a protected shopping action.

   2\. The System displays email and password inputs with recovery and Google sign-in entry points.

   3\. The Guest enters credentials and submits.

   4\. The System validates the request, finds the account and checks its password and login eligibility.

   5\. The System creates a new session and returns authentication information only after successful validation.

   6\. The Client establishes the session and navigates to an authorized safe destination while preserving permitted shopping context.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 4, fields are incomplete/malformed: identify input errors without creating a session.

   A2. At step 4, the identifier is unknown or the password is wrong: show the same generic authentication failure.

   A3. At step 4, an account is inactive/locked or otherwise ineligible: refuse login; do not bypass account restrictions.

   A4. At step 2, the Guest selects Forgot Password or Google: continue through UC-005 or UC-007.

### Additional outcomes and service failures

   A5. At step 4, repeated attempts exceed the configured rate policy: throttle and offer retry after the permitted interval; no numeric limit is established here.

   A6. At steps 4–5, authentication/network service fails: show a recoverable unconfirmed state and retain safe context, not a false login success.

   A7. At step 6, a return URL is unsafe or unauthorized: use the role-appropriate default destination.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • The Guest enters their email address and password.

   • Do not expose account existence or credentials through errors or logs.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • A local-password account exists and is eligible for a successful sign-in.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • A new authorized session exists and the actor reaches an allowed destination.

   Failure:

   • Rejected credentials do not create a new session or disclose private data.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-005 Reset Password; UC-007 Login with Google; UC-003 Logout.

## Implementation and Live Verification

   • **Backend**: `AuthController` (`POST /api/auth/login`, `POST /api/auth/refresh`).

   • **Frontend**: `LoginPage.jsx`, `AuthScreen.jsx`, `useAuthForm.js`, `AuthProvider.jsx`, `api/tokenStore.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Email login — basic flow.*  

![Figure 1. Email login — basic flow](../images/uc-002-figure-1.png)

*Figure 2\. Generic authentication failure — alternative flow.*  

![Figure 2. Generic authentication failure — alternative flow](../images/uc-002-figure-2.png)

*Figure 3\. Mobile login.*  

![Figure 3. Mobile login](../images/uc-002-figure-3.png)
