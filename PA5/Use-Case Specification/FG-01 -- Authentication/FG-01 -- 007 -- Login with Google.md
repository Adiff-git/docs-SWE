# Electronics Store E-commerce Website

# FG-01 \-- 007 \-- Login with Google

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Clarified Google OAuth sign-in and environment-dependent availability. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Clarified Google sign-in and account linking. | Nguyễn Công Kiên |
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

   UC-007 — Login with Google

## Brief Description

   A Guest signs in through Google, using an existing linked identity or an eligible first-time account provisioning path without unsafe email-only auto-linking.

   Functional group: FG-01 — Authentication

   Actor(s): Guest (G)

   Priority: Optional

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Guest selects Google sign-in from the login/registration screen.

   2\. The System initiates the configured provider authentication request.

   3\. The Guest authenticates with Google and returns the supported authorization evidence.

   4\. The System validates provider proof and request binding and resolves the linked application identity.

   5\. For an existing link, the System validates account eligibility and creates an application session.

   6\. The System returns the confirmed session and navigates to a safe destination.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 4, an unlinked verified Google email is unused: provision an account without a local password, link the identity and create a session.

   A2. At step 4, an unlinked email matches an existing account: do not auto-link; require local sign-in and the separate approved Connect Google flow.

   A3. At step 3, the Guest cancels/provider authentication fails: create no application session.

### Additional outcomes and service failures

   A4. At step 4, evidence is invalid, request binding fails or verified email is unavailable for provisioning: reject.

   A5. At step 5, the linked account is inactive/locked: deny login.

   A6. At steps 2–5, provider/network/persistence fails: show recovery without claiming a new account or session; protect against replay/duplicate provisioning.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Google email equality alone cannot prove authority to link an existing account.

   • Use the approved OAuth/OIDC contract, validate the expected issuer/audience/request evidence and avoid logging tokens.

   • First local-password setup for a Google-only account belongs to the UC-009 conditional subflow.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • Google authentication is configured and enabled; the Guest controls the provider account.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • One authorized application session exists; first-time provisioning creates a unique valid link where eligible.

   Failure:

   • No unsafe auto-link or false authenticated session is created.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-002 Login; UC-009 Manage Profile.

## Implementation and Live Verification

   • **Backend**: `GoogleLoginController` (`POST /api/auth/google-login-attempts`, `POST /api/auth/google-code-exchanges`), `GoogleConnectionController` (`/api/me/google-connection`, `/api/me/google-connection-attempts`).

   • **Frontend**: `AuthScreen.jsx`, `googleFlow.js`, `GoogleCallbackPage.jsx` (`/auth/google/callback`, `/auth/google/error`).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Google sign-in was cancelled or failed ("Không thể đăng nhập bằng Google") with retry and back-to-login actions — alternative flow.*  

![Figure 1. Google sign-in was cancelled or failed ("Không thể đăng nhập bằng Google") with retry and back-to-login actions — alternative flow](../images/uc-007-figure-1.png)

*Figure 2\. Google account email already belongs to a password account ("Email đã được sử dụng"), so it cannot be linked automatically — alternative flow.*  

![Figure 2. Google account email already belongs to a password account ("Email đã được sử dụng"), so it cannot be linked automatically — alternative flow](../images/uc-007-figure-2.png)
