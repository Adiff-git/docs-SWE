# Electronics Store E-commerce Website

# FG-01 \-- 003 \-- Logout

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Clarified logout session invalidation and retry/unknown network outcome semantics. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Updated logout confirmation and session scope. | Nguyễn Công Kiên |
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

   UC-003 — Logout

## Brief Description

   A signed-in actor ends the current session and returns to a signed-out interface without terminating unrelated device sessions.

   Functional group: FG-01 — Authentication

   Actor(s): Customer (C), Administrator (A)

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The actor selects Logout from account navigation.

   2\. The System presents a logout confirmation dialog.

   3\. The actor confirms logout.

   4\. The System identifies the intended session from validated session/refresh evidence and revokes that session.

   5\. The Client clears current-session authentication state and displays the confirmed signed-out page.

   6\. The actor may browse public products or sign in again.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 3, the actor cancels: retain the current authenticated state.

   A2. At step 4, the session is already expired/revoked: clear local authentication and show the applicable signed-out outcome without revoking another session.

   A3. At step 4, the token cannot identify a session: do not revoke an arbitrary account/session.

### Additional outcomes and service failures

   A4. At step 4, the network fails: clear local authentication for this client and state that server revocation is unconfirmed; do not promise all access tokens have been invalidated.

   A5. After logout, a protected request is made: enforce authentication again.

   A6. Other active device sessions remain active.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • The System limits logout to the session identified by the refresh token.

   • The access-token invalidation mechanism must match the server’s revocation/expiry policy; UI cleanup alone is not proof of server revocation.

   • Account/order data are retained. Administrator access is protected after logout.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The actor has a current or locally remembered session to terminate.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • The identified session is revoked, local credentials are cleared and signed-out state is shown.

   Failure:

   • No unrelated session is revoked; an uncertain server outcome is not reported as confirmed.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-002 Login.

## Implementation and Live Verification

   • **Backend**: `AuthController` (`POST /api/auth/logout`).

   • **Frontend**: `LogoutConfirmDialog.jsx`, `LogoutConfirmationProvider.jsx`, `AuthProvider.jsx`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Logout confirmation — basic and cancel paths.*  

![Figure 1. Logout confirmation — basic and cancel paths](../images/uc-003-figure-1.png)

*Figure 2\. Signed-out state.*  

![Figure 2. Signed-out state](../images/uc-003-figure-2.png)
