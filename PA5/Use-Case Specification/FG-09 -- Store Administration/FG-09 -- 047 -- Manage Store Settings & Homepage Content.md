# Electronics Store E-commerce Website

# FG-09 \-- 047 \-- Manage Store Settings & Homepage Content

# Version 1.3

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 14/Nov/26 | 1.1 | PA3 specification aligned with team RUP template, Vision v1.4 and Hza static exports | Nguyễn Hoàng Gia |
| 28/Nov/26 | 1.2 | PA4: Clarified store-settings and homepage-admin editing/prototype gaps. | Project team (editorial update) |
| 21/Dec/26 | 1.3 | PA5: Aligned with live AdminStoreSettingsController (versioned PUT, revision history, 3-step banner upload) and LiveSettingsScreen verified on running stack. | Nguyễn Hoàng Gia |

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

   UC-047 — Manage Store Settings & Homepage Content

## Brief Description

   An authenticated Administrator views and updates store metadata, physical branches, shipping fee configuration, homepage banners and featured product selections, and reviews versioned configuration revisions so the public storefront reflects approved operational settings.

   Functional group: FG-09 — Store Administration

   Actor(s): Administrator (A)

   Priority: Core

# Flow of Events

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Basic Flow

   1\. The Administrator opens Store Settings (`/admin/settings`) in the Admin Workspace.

   2\. The System verifies `ROLE_ADMIN` authorization and loads the current versioned configuration via `GET /api/admin/store-settings` (and optionally paginated change history via `GET /api/admin/store-settings/revisions`).

   3\. The System displays editable sections for store identity (name, hotline, email), physical branches, shipping policy, homepage banners and homepage featured products, along with the current `version` number.

   4\. The Administrator modifies desired fields. When adding or replacing a homepage banner image, the System runs the 3-step presigned image-upload pipeline (`/api/image-uploads/**`) before referencing the uploaded image.

   5\. The Administrator selects Save. The System submits `PUT /api/admin/store-settings` with the strict settings payload and expected `version` for optimistic concurrency control.

   6\. The System validates all fields, persists the updated configuration, increments the version, appends an immutable revision snapshot recording `actorUserId` and `changedAt`, and returns the updated settings.

   7\. Subsequent storefront reads (`GET /api/store`, `GET /api/homepage`) reflect the updated store metadata, branches, banners and featured products.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. At step 5, required store fields are blank, banner active-window timestamps are invalid (`startsAt >= endsAt`), shipping fee is negative, or a featured product reference is invalid. The System rejects the update (`400`/`422`) and highlights field-level errors without changing stored settings.

   A2. At step 5, another Administrator has already saved a newer version (stale `version`). The System rejects the write with a version-conflict error (`409`) and prompts the Administrator to reload the latest settings before retrying.

   A3. At step 4, banner image upload fails validation (unsupported format or size limit) or upload confirmation fails. The System aborts image attachment and keeps the prior banner intact.

   A4. At step 2, the Administrator inspects revision history (`GET /api/admin/store-settings/revisions`) to audit prior configuration snapshots without modifying active settings.

### Additional outcomes and service failures

   A5. At step 1 or 5, an unauthenticated user or non-admin Customer attempts to access `/api/admin/store-settings`. The System denies access (`401`/`403`) without disclosing or altering configuration.

   A6. At step 2 or 5, a network or server error occurs. The System displays an error banner, preserves unsaved form edits in the UI and allows retry.

# Special Requirements

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Use-case quality and integrity constraints

   • Enforce `ROLE_ADMIN` authorization on all `/api/admin/store-settings/**` endpoints.

   • Use optimistic locking (`version`) on `PUT /api/admin/store-settings` to prevent silent overwrites during concurrent edits.

   • Record an audit snapshot (`version`, `actorUserId`, `changedAt`, `snapshot`) on every successful configuration update.

   • Ensure public storefront endpoints (`GET /api/store`, `GET /api/homepage`) always read the latest committed version atomically.

# Preconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Conditions that must hold

   • The Administrator is authenticated with `ROLE_ADMIN` via `UC-002 Login`.

# Postconditions

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

## Success and failure states

   Success:

   • Updated store settings and homepage content are persisted under an incremented version, a revision snapshot is recorded, and storefront endpoints serve the new configuration.

   Failure:

   • The previously committed configuration remains active and unchanged.

# Extension Points

Performed by: Nguyễn Hoàng Gia | Reviewed by: Lê Đức Thịnh | Edited by: Nguyễn Hoàng Gia

### Related use cases and scope

   • Related use cases: `UC-002 Login`; `UC-012 Browse Product Catalog`; `UC-019 View Homepage Recommendations`; `UC-025 Checkout` (uses store branches and shipping rules).

### Implementation and Live Verification

   • **Backend**: `AdminStoreSettingsController` (`GET/PUT /api/admin/store-settings`, `GET /api/admin/store-settings/revisions`), `StorefrontController` (`GET /api/store`, `GET /api/homepage`).

   • **Frontend**: `LiveSettingsScreen.jsx`, `api/adminStoreSettings.js`, `liveCapabilities.js`.

   • **Live test verification (21/Dec/26)**: Verified `200 OK` on `GET /api/admin/store-settings` (returning `version: 1`, store `"Chạm Tech"`, 2 branches, banner and featured product) and `GET /api/admin/store-settings/revisions?page=0&size=2` as `demo_admin`, plus passing Frontend unit tests for strict PUT payloads and 3-step banner uploads.

### Application Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`) on 22/Dec/26.*

*Figure 1. Admin Store Settings & Homepage Content screen ("Cài đặt cửa hàng & Trang chủ", version v1) showing store metadata, branches, banners, and featured products.*

![Figure 1. Admin Store Settings & Homepage Content screen ("Cài đặt cửa hàng & Trang chủ", version v1) showing store metadata, branches, banners, and featured products.](../images/uc-047-store-settings.png)

