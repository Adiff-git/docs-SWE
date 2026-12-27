# Electronics Store E-commerce Website

# FG-02 \-- 009 \-- Manage Profile

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Trịnh Văn Thành |
| 28/Nov/26 | 1.2 | PA4: Clarified profile updates, email-change verification and authorization boundaries. | Project team (editorial update) |
| 19/Dec/26 | 1.3 | PA5: Updated profile, email and password management. | Nguyễn Công Kiên |
| 27/Dec/26 | 1.4 | PA5 final: Initial password setup now uses an emailed setup link (Frontend-SWE `9f0b04d`); documented the contact-phone format check (Backend-SWE `a8fb91f`). Embedded screenshots moved to `../images/` with figure captions. | Trịnh Văn Thành |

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

   UC-009 — Manage Profile

## Brief Description

   A Customer views and edits their profile, manages their avatar and verifies changes to their email address. A Customer who signed up through Google can also create a local password.

   Functional group: FG-02 — Profile Management

   Actor(s): Customer (C)

   Priority: Core

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Basic Flow

   1\. The Customer opens My Profile. The System authenticates the session and loads the owned profile.

   2\. The System displays the editable name, contact phone, gender/date of birth and read-only login email with separate password/email actions.

   3\. The Customer changes allowed profile fields and selects Save Changes.

   4\. The System validates supplied fields and updates only permitted fields, preserving omitted values.

   5\. The System returns the updated profile and displays the saved-profile confirmation.

   6\. The Customer may change an avatar through an eligible uploaded-image reference or open the separate verified-email subflow.

   7\. For email change, the Customer enters a new email; the System initiates verification while keeping the existing login email active.

   8\. Only after valid new-mailbox verification and required recent-authentication proof does the System replace the email and consume evidence.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 4, input is blank-only, invalid, too long or a supported username conflicts, or the contact phone is not 9–15 digits with an optional leading `+`: reject the update (`400`) and retain stored fields.

   A2. At step 4, general profile input attempts to change email/password or protected fields: reject it; use the separate protected actions.

   A3. At step 6, avatar replacement validates uploaded-image identity, eligibility and ownership before attaching it; a rejected reference preserves the prior avatar.

   A4. At step 6, conditional avatar removal clears only the profile reference and is harmless when already absent; it does not imply physical image deletion.

   A5. At steps 7–8, new email equals the current email, is malformed/unavailable, or verification/recent-authentication proof is invalid: retain the existing email.

   A6. At step 7, resend invalidates earlier verification evidence; do not change the email merely on delivery or a button click.

### Additional outcomes and service failures

   A7. For an account without a local password (for example, Google-only sign-in), the Customer selects "Gửi liên kết tạo mật khẩu". The System requires a verified email, sends a single-use setup link that is valid for 5 minutes (`POST /api/me/password/setup-link`, `202`), and the Customer sets the password on `/set-initial-password` (`POST /api/auth/initial-password`) with password validation and session revocation. Without a verified email the action is disabled. If a password exists, use UC-006 instead.

   A8. At any owned-profile read/write, an expired session or cross-account identifier is rejected.

   A9. On service/save failure, retain the last confirmed profile and show retry; reconcile uncertain updates before claiming success.

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Use-case quality and integrity constraints

   • Changing the contact phone leaves the login email unchanged.

   • Require a verification code and recent authentication before changing the login email.

   • Require recent authentication before creating a local password. After creation, direct the Customer to sign in again.

   • Preserve omitted fields; do not assume every optional field can be cleared.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Conditions that must hold

   • The Customer has a valid active account session.

   • The approved schema defines editable profile fields and protected identity-change operations.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Success and failure states

   Success:

   • Valid profile edits or separately verified identity changes are persisted for the owning Customer only.

   Failure:

   • Rejected changes preserve stored profile/login identity; private data are not exposed across accounts.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

## Related use cases and scope

   Related use cases: UC-004 Verify Email (Guest registration only); UC-006 Change Password; UC-007 Login with Google; UC-010 Manage Shipping Addresses.

## Implementation and Live Verification

   • **Backend**: `UserController` (`GET`/`PUT /api/me`, phone format `+?[0-9]{9,15}`), `ImageUploadController` (`/api/image-uploads`), `EmailVerificationController`, `InitialPasswordController` (`POST /api/me/password/setup-link`, `POST /api/auth/initial-password`).

   • **Frontend**: `ProfileInfoPage.jsx`, `ProfileScreen.jsx`, `useProfileForm.js`, `AvatarControls.jsx`, `AccountSecurity.jsx`, `ResetPasswordScreen.jsx` (`/set-initial-password`).

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

*Figure 1\. Profile read/edit and protected-action entry points.*  

![Figure 1. Profile read/edit and protected-action entry points](../images/uc-009-figure-1.png)

*Figure 2\. Saved-profile confirmation.*  

![Figure 2. Saved-profile confirmation](../images/uc-009-figure-2.png)

*Figure 3\. New-email verification request.*  

![Figure 3. New-email verification request](../images/uc-009-figure-3.png)

*Figure 4\. Existing email retained pending verification.*  

![Figure 4. Existing email retained pending verification](../images/uc-009-figure-4.png)
