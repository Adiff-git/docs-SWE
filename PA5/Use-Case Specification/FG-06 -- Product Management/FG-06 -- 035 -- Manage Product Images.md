# Electronics Store E-commerce Website

# FG-06 \-- 035 \-- Manage Product Images

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Clarify implemented image attachment and unverified admin UI. | Lê Đức Thịnh |
| 19/Dec/26 | 1.3 | PA5: Aligned specification with current Backend-SWE implementation and final Use-Case Model. | Trịnh Văn Thành |
| 27/Dec/26 | 1.4 | PA5 final: Layout aligned with the common use-case template (indented body, `•` bullets, Implementation section listing Backend and Frontend components, figure captions, screenshots in `../images/`). | Trịnh Văn Thành |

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

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

   UC-035 — Manage Product Images

## Brief Description

   Administrator uploads verified product media, attaches it to a Product gallery, chooses the primary image, reorders and removes gallery associations.

   Functional group: FG-06 — Product Management

   Actor(s): Administrator

   Priority: Core

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. Open gallery via GET /api/admin/catalog/products/{id}/images; read image list and current aggregate revision.

   2\. For a new file, request upload slot POST /api/image-uploads, upload image bytes to issued signed URL and complete with POST /api/image-uploads/{imageId}/complete.

   3\. Backend validates and prepares image; only a valid eligible image reference can be attached. Do not submit arbitrary storage URLs or keys.

   4\. Attach existing verified image via POST /api/admin/catalog/products/{id}/images with imageId, required altText and supported primary/order metadata and current revision tokens.

   5\. To select primary, reorder or remove, use PUT .../images/primary, PUT .../images/order or DELETE .../images/{imageId}, providing required revisions and replacement when required.

   6\. Backend validates gallery ownership, limits, primary and ordering rules; commits association changes and returns authoritative gallery/revisions.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. Invalid content type, corrupt/oversized or incomplete media: fail preparation; preserve existing gallery.

   A2. Duplicate content, maximum active gallery limit (10), or conflicting display order: reject as applicable; compatible replay of attachment returns recorded association.

   A3. Invalid order permutation, primary/replacement or gallery constraints: reject.

   A4. Foreign image/resource, stale version or archived restrictions: reject.

### Additional outcomes and service failures

   A5. Upload response lost: use authoritative image status before attaching; never claim upload or attachment completed without verified response.

   A6. Unauthorized or unavailable storage/API: preserve last confirmed gallery.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Media upload is separate from gallery attachment. Signed transfer URLs are temporary; images are verified before publication.

   • Versioned Product aggregate protects gallery changes. Preserve valid primary and unique ordering; no arbitrary object key manipulation.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Eligible ROLE\_ADMIN; valid Product and revisions, eligible completed media for attach.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • Successful operation persists validated image associations and current gallery/version; failed operation does not replace unrelated images.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Extends UC-031; related product detail and media upload.

## Implementation and Live Verification

   • **Backend**: `ImageUploadController`, `AdminGalleryController`, `AdminGalleryServiceImpl`.

   • **Frontend**: `LiveGalleryPanel.jsx`, `api/media.js`.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

   • **Live test verification (27/Dec/26)**: Logged in as `demo_admin`: uploaded two small PNG files through `POST /api/image-uploads` → signed `PUT` → `complete`, attached them with `altText` (first as primary, second as secondary), set the second as primary, reordered the gallery and removed the non-primary image. Alternative flows: a non-image `contentType` returned `400`, attaching without `altText` returned `400`, an incomplete order list and removing the primary image without a replacement each returned `422`. The upload, attach, primary, reorder and remove steps were run through the API with the demo administrator token; the editor's gallery panel was not driven with a file chooser.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Admin product editor image section ("Hình ảnh sản phẩm") with the primary image URL, file upload and gallery thumbnail — basic flow.*  

![Figure 1. Admin product editor image section ("Hình ảnh sản phẩm") with the primary image URL, file upload and gallery thumbnail — basic flow](../images/uc-035-figure-1.png)
