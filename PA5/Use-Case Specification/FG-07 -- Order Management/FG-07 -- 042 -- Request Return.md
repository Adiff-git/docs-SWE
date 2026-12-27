# Electronics Store E-commerce Website

# FG-07 \-- 042 \-- Request Return

# Version 1.4

# Revision History

| Date | Version | Description | Author |
| ----- | ----- | ----- | ----- |
| 13/Nov/26 | 1.0 | PA3 use-case specification transferred into team RUP template | Lê Đức Thịnh |
| 28/Nov/26 | 1.2 | Mark return request as upcoming. | Lê Đức Thịnh |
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

   UC-042 — Request Return

## Brief Description

   Historical optional return-request workflow from PA3/PA4. In the final PA5 Model this standalone electronic return request is out of scope; completed-order UI provides in-person store assistance instead.

   Functional group: FG-07 — Order Management

   Actor(s): Customer

   Priority: Optional / Out of final PA5 scope

# Flow of Events

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Basic Flow

   1\. No executable online Return Request flow in PA5.

   2\. Historical proposed workflow (not current acceptance criteria): submit item/quantity/reason/evidence, record case for review and display status.

   3\. Customer may view completed order details and supported store assistance information. Do not create a return case or report approval/stock return unless an actual future backend feature provides it.

## Alternative Flows

### Input validation and business-rule alternatives

   A1. An ineligible or unsupported return submission is not exposed as a live Backend operation.

   A2. No item return eligibility, window, approval, warehouse receipt or stock restoration API is asserted.

### Additional outcomes and service failures

   A3. Do not use design prototypes as implementation evidence. Escalate any proposed online flow for team scope approval.

# Special Requirements

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Use-case quality and integrity constraints

   • Historical requirements retained only for traceability; mark deferred/removed in final acceptance scope and do not report an executed return test.

# Preconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Conditions that must hold

   • Not applicable for electronic return in PA5.

# Postconditions

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Success and failure states

   • No electronic return case or inventory/refund change is claimed.

# Extension Points

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Trịnh Văn Thành

## Related use cases and scope

   Removed from final PA5 FG-07 Model. Related UC-039 and store assistance; paid cancellation uses UC-063 instead.

## Implementation and Live Verification

   • **Implementation status**: Not implemented as a return case workflow; absent from PA5 FG-07 Use-Case Model.

   • **Backend**: `OrderController`, `OrderCancellationServiceImpl`.

   • **Frontend**: none — no return-request screen.

   • **Source review (27/Dec/26)**: Flows checked against Backend-SWE `main` @ `c2473bc`, Frontend-SWE `main` @ `85f9aae`.

## UI Screens

   *Captured from the running Chạm Tech application (`http://localhost:5173`; Frontend-SWE `7314188`, Backend-SWE `6072c1e`, local demo data) on 23/Dec/26. Screens illustrate the UI; the specification text takes precedence.*

*Figure 1\. Customer order detail with items, totals and the support section; no return-request action is offered — current scope.*  

![Figure 1. Customer order detail with items, totals and the support section; no return-request action is offered — current scope](../images/uc-042-figure-1.png)
