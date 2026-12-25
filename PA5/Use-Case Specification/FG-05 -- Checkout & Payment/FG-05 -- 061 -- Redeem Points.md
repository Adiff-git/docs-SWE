# Electronics Store E-commerce Website — Chạm Tech

# FG-05 \-- 061 \-- Redeem Points

Version 1.0 — PA5

# Revision History

19/Dec/26 \| 1.0 \| Initial PA5 specification aligned with current Backend and PA5 Model \| Trịnh Văn Thành (AI-assisted)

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

# Use-Case Name

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

UC-061 — Redeem Points

## Brief Description

Customer applies a chosen amount of store wallet points to the current checkout. A point represents one VND; this is a checkout input, not an independent transfer.

Functional group: FG-05 — Checkout & Payment

Actor(s): Customer

Priority: Core (conditional extension of Checkout)

PA5 implementation status: Backend points and checkout support implemented; checkout API wiring present; reviewed against the current source and UI.

# Flow of Events

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Basic Flow

1\. Customer opens checkout and views current points balance (GET /api/me/points).

2\. Customer chooses optional pointsToUse; omitted, null or zero means no points.

3\. Frontend displays the proposed reduction of cash payable after voucher discount and configured shipping fee.

4\. On explicit checkout confirmation, submit pointsToUse with the checkout body and stable Idempotency-Key.

5\. Backend validates integral nonnegative VND points, available balance and maximum allowable payable amount; it locks/holds or spends points according to COD or VNPay flow.

6\. For COD, points are spent atomically with successful order creation. For VNPay, points are held during the payment session and converted/released according to resolution.

7\. Display authoritative points used, remaining cash payable and resulting receipt/session.

## Alternative Flows

## Input validation and business-rule alternatives

A1. Invalid fractional, negative, excessive or insufficient points: reject without unauthorized balance mutation.

A2. Same checkout key with different normalized points amount: conflict; a changed checkout needs a new key.

A3. VNPay payable amount outside provider range after points: reject admission; customer may adjust selection.

## Additional outcomes and service failures

A4. Failed/expired session releases applicable holds through reconciliation; no unsupported balance transfer.

A5. Cancelled COD returns spent points where applicable; paid VNPay cancellation approved by admin credits qualifying payment value to points (UC-062/063/044).

# Special Requirements

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

• Balance/ledger integrity, ownership, idempotent checkout and transaction/hold semantics; do not infer points from UI preview.

• Points use is optional and cannot be spent twice under concurrent requests.

# Preconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Conditions that must hold

• Authenticated Customer with an eligible checkout; sufficient points balance for nonzero redemption.

# Postconditions

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Success and failure states

• Successful checkout or session records exact points used and cash payable; failure does not commit an unauthorized points spend.

# Extension Points

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

## Related use cases and scope

Extends UC-025; related UC-026, UC-027, UC-028 and UC-062/063.

Implementation evidence: Backend-SWE main, commit 6072c1e (reviewed 23 December 2026); Frontend-SWE main, commit 7314188\. Code inspection and UI screenshots do not establish passed acceptance tests or reviewer approval.

Source code:

[checkout/dto/request/CheckoutRequest.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/checkout/dto/request/CheckoutRequest.java)

[checkout/validator/CheckoutValidator.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/checkout/validator/CheckoutValidator.java)

[checkout/service/impl/CheckoutServiceImpl.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/checkout/service/impl/CheckoutServiceImpl.java)

[points/service/PointWalletService.java](https://github.com/Adiff-git/Backend-SWE/blob/a875ee31e230aceb18df9a6d2d4e5a57c2cb291b/demo/src/main/java/com/example/demo/points/service/PointWalletService.java)

PA5 Use-Case Model

