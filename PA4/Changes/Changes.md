# Changes.md — PA4 Change Log (required for Section A)

Performed by: Lê Đức Thịnh (consolidation), all document owners (inputs) \| Reviewed by: Nguyễn Hoàng Gia \| Edited by Nguyễn Công Kiên

Follow the single-file Changes approach used in PA3. This PA4 file must list revisions compared with the submitted PA3 version.

Proposed work split: Kiên owns the single consolidated PA4 Changes.md. The Use-Case Model and Specification owners provide document-specific revisions and version details. Gia checks that the change log matches the final artifacts and that unchanged documents are identified accurately.

Requirements:  
\- Use one Changes.md file for the entire PA4 submission.  
\- Create separate sections for each revised document, especially the use-case model and use-case specifications.  
\- State the previous and new versions where known, summarize what changed, and explain the reason (such as TA feedback or implementation consistency).  
\- If a document has no revisions, state that explicitly rather than inventing changes.  
\- Keep entries consistent with the final submitted files.

Submit: One PA4 Changes.md file included alongside the revised documents. Missing this file forfeits marks for the revision section.

# Consolidated PA4 Changes

Consolidation: Nguyễn Công Kiên (assigned); draft compiled by Lê Đức Thịnh. Reviewed by: Nguyễn Hoàng Gia. Scope: revisions to PA3 documents, not new architecture/report deliverables.

## Use-Case Model — Kiên and Huyền (PA4 revision)

Document owners: Nguyễn Công Kiên, Phan Thị Thanh Huyền \| Reviewed by: Nguyễn Hoàng Gia (pending) \| Editor assigned: Nguyễn Công Kiên.  
Version: PA3 submission → PA4 revision (no numeric version shown). Baseline: docs-SWE 77a68c4; revised model: a72caa4, 28 November 2026\.

### Summary

Reorganized the Mermaid model around the canonical functional groups and use-case specifications; clarified actor roles, optional requirements, deferred delivery and relationship semantics. Added frontend/implementation evidence without treating prototypes as completed functionality.

### Changes

1\. Actors and notation: Added Catalog Visitor to the actor register; clarified Guest, Customer and Administrator roles, system boundary, generalization/include/extend direction, and cross-group reference nodes. Distinguished Optional priority from Deferred delivery.  
2\. FG-01/02: Clarified mandatory verification within the email-registration path, signed-out recovery entry and account/profile scope; classified Delete Account as optional and described missing recovery/deletion implementation evidence.  
3\. FG-03: Corrected UC-022 from View Personalized Recommendations to Manage Wishlist, matching the PA3 specification. Clarified public homepage recommendations and catalog visitor associations.  
4\. FG-04/05: Retained UC-023 Manage Shopping Cart as the main cart use case; represented UC-024 Apply Discount Code at its checkout order-review extension point while retaining FG-04 identity. Replaced the previous Place Order extension with the include relationship for successful checkout, and clarified COD unpaid status versus verified payment settlement.  
5\. FG-06/07: Clarified conditional product-editing relationships, removed the prior Import Product Data extension to Manage Products, identified optional import/return/refund workflows and documented seeded or local frontend behavior rather than claiming complete integration.  
6\. FG-08/09: Replaced the duplicate FG-07 Wishlist & Product Reviews diagram (which reused IDs assigned elsewhere) with FG-08 UC-045 and UC-046. Added related product/order references; retained FG-09 UC-047–051 with explicit optional scopes where applicable.  
7\. FG-10: Retained UC-052–059 and labeled UC-056–059 deferred. Clarified conditional chat-related extensions; conversation history remains a distinct stored-conversation workflow.

### Unchanged / outstanding

Retained the ten intended functional groups, canonical specification IDs where applicable, and existing product scope. OTP contract, review moderation policy, end-to-end integration and final review remain open. No numeric model version is invented.  
Source: [PA3 model](https://github.com/Adiff-git/docs-SWE/blob/77a68c47024776a5fd9243b961351a5599738ab0/PA3/Use-Case%20Models/Use%20Case%20Model.md) \| [PA4 model](https://github.com/Adiff-git/docs-SWE/blob/a72caa4d1dc6eb6b34eae246f4f5a1930528561d/PA4/Use-Case%20Model/Use-Case%20Model.md)

## Use-Case Specifications — FG-01, FG-02 and FG-05 (Thành)

Document owner: Trịnh Văn Thành \| Reviewer assigned: Phan Thị Thanh Huyền \| Draft consolidation: Lê Đức Thịnh.  
Version: 1.1 → 1.1 with PA4 alignment notes dated 27 November 2026 (cover/revision history not yet incremented).

### Summary

Added implementation-alignment and acceptance-criteria notes to nine linked specifications. These are applied documentation annotations, not completed runtime features or finalized policies.

### Changes

FG-01 — UC-001 and UC-004: Recorded the reported OTP implementation versus email-link prototype inconsistency; clarified server-side verification, pending registration, resend/replay/expiry requirements, and mandatory verification dependency. Exact OTP limits and replacement prototype remain to be confirmed.  
FG-01 — UC-005: Identified password reset as upcoming; retained neutral recovery responses, single-use verification evidence and policy/test requirements without claiming deployed recovery.  
FG-02 — UC-010: Added acceptance criteria for exactly one default address in a nonempty list, atomic switching, deletion fallback, ownership checks and immutable order snapshots. The legacy greatest-ID rule is not treated as verified.  
FG-02 — UC-011: Marked Delete Account as upcoming; specified authentication, confirmation, retention and policy dependencies.  
FG-05 — UC-025: Added selected-item partial checkout, empty-selection validation, revalidation of prices/stock/vouchers and preservation of deselected items; distinguish checkout preview from order creation.  
FG-05 — UC-026: Added proposed idempotency/retry acceptance criteria, duplicate prevention, request mismatch rejection and reconciliation of unknown placement outcomes.  
FG-05 — UC-027 and UC-028: Marked payment integration as upcoming or unverified; distinguished order placement, unpaid COD, authoritative payment status and provider settlement. Added verification and test requirements.

### Unchanged / outstanding

No PA4 alignment edits were identified in UC-002, UC-003, UC-006, UC-007 or UC-009. Final version history, OTP/UI reconciliation, address policy confirmation and owner/reviewer sign-off remain outstanding.  
Source: [Thành's linked specifications](https://docs.google.com/document/d/1tGGx3s4Ofp8mLfQZ4sMy5bcDLiJNUQf-tCZLgDgTk6w/edit?tab=t.4l0eejmekui5)

## Use-Case Specifications — FG-03, FG-08 and FG-09 (Gia)

Document owner: Nguyễn Hoàng Gia \| Reviewer assigned: Phan Thị Thanh Huyền \| Draft consolidation: Lê Đức Thịnh.  
Version: 1.1 → 1.1 with PA4 alignment notes dated 27 November 2026 (cover/revision history not yet incremented).

### Summary

Added implementation-alignment notes to seven linked specifications to resolve identifier ambiguity, document review-policy conflict and distinguish administrator preview functionality from verified integration.

### Changes

FG-03 — UC-022 (Manage Wishlist): Recorded one canonical ID/name and retained add/view/remove as subflows. Flagged duplicate document copies for consolidation; the revised PA4 model now uses Manage Wishlist.  
FG-08 — UC-046: Recorded the conflict between pending moderation in PA3 and reported direct review publication; documented the two policy alternatives and required visibility/authorization evidence. No final moderation decision is asserted.  
FG-09 — UC-047: Added boundaries for store settings and homepage content, draft/published lifecycle and admin persistence evidence.  
FG-09 — UC-048: Added account administration authorization/audit requirements; distinguished account lock/disable from customer deletion (UC-011).  
FG-09 — UC-049: Clarified voucher code redemption versus wallet entitlement, and separated campaign configuration from checkout integration.  
FG-09 — UC-050: Recorded the open moderation-policy conflict with UC-046 and required a consistent policy and verified admin workflow.  
FG-09 — UC-051: Added requirements for authoritative sales metrics, period boundaries, admin access and reproducible aggregation evidence; sample charts are not implementation proof.

### Unchanged / outstanding

No PA4 alignment edits were identified in UC-012–019 or UC-045. Confirm the authoritative UC-022 document, numeric revision history, moderation policy, admin workflow integration and reviewer approval.  
Source: [Gia's linked specifications](https://docs.google.com/document/d/1tGGx3s4Ofp8mLfQZ4sMy5bcDLiJNUQf-tCZLgDgTk6w/edit?tab=t.1h2pr3ak9acy)

## Use-Case Specifications — FG-04 (Kiên)

Document owner: Nguyễn Công Kiên \| Reviewer assigned: Phan Thị Thanh Huyền \| Draft consolidation: Lê Đức Thịnh.  
Version: 1.1 retained in the two accessible working documents; no applied PA4 specification revision has been verified.

### Summary

The PA4 model was revised for Shopping Cart and Apply Discount Code; the specification review identified remaining inconsistencies. Both linked source Docs are now located.

### Open corrections (not yet applied)

UC-023 — Manage Shopping Cart: The current working document matches the PA3 text in the reviewed flows. Remove the unsupported automatic deselection behavior or reconcile it with the actual cart contract; add the implemented Change Item Variant flow, and correct the duplicate Change Item Quantity heading used for item removal. Retain selected-item checkout and account-owned persistence.  
UC-024 — Apply Discount Code: The linked working document already describes manual voucher-code entry and checkout extension; this is existing content, not a new PA4 edit. Correct its cover and internal heading currently labeled UC-023 Manage Shopping Cart to UC-024 Apply Discount Code, then validate voucher eligibility, retry/replacement and redemption against the implementation. The PA3 submission index did not list this separate specification.

### Unchanged / outstanding

Do not describe either specification as revised until the corrections are applied and the revision history updated. Verify the final integrated Search and Browse / Shopping Cart frontend and CTA emphasis separately.  
Source: [UC-023 working document](https://docs.google.com/document/d/1ynPOsf3irVLofo7NSJr6Ud5q3xIGVeiMTzJM7QkpGeE/edit) \| [UC-024 working document](https://docs.google.com/document/d/1yDZ0M2HPRjfP_9Wd6ZIYkMYbFynm0rJcSj44LhJy6TA/edit)

## Cross-document review — Huyền and Gia

Assigned review responsibilities: Phan Thị Thanh Huyền (specification consistency/prototypes); Nguyễn Hoàng Gia (model/change-log review). Huyền is also a co-owner of the revised model. No independent final reviewer approval is asserted.  
The submitted model corrects duplicated group/UC identities and annotates optional/deferred scope. Remaining review gates: confirm owner/version metadata for edited specifications; reconcile IDs and relationships with the final model; verify the primary CTA is visually stronger than secondary actions using the shared design system; confirm replacement screenshots and exported Markdown/PDF. Record actual reviewer approval after review, not before.

## Use-Case Specifications — FG-06, FG-07 and FG-10 (Thịnh)

Performed by: Lê Đức Thịnh \| Reviewed by: Phan Thị Thanh Huyền \| Edited by: Lê Đức Thịnh  
Version: 1.1 → 1.2 (PA4 revision, 28 November 2026).

### Summary

Revised 17 use-case specifications to resolve inconsistencies with the current Backend and AI implementation and to clarify the delivery status of planned workflows. The RUP template, use-case identifiers, actors and valid target requirements were retained.

### Changes

FG-06 — UC-030–038 (Product Management): Added individual implementation-status notes. Distinguished catalog reads, variant pricing, image attachment, inventory services and development data bootstrap from unverified end-to-end administrator functions. UC-031 separates create/edit/deactivation confirmation; UC-035 documents the implemented image attachment endpoint and its request fields and response codes.  
FG-07 — UC-040 (Track Order Status): Replaced unsupported status examples with PENDING, CONFIRMED, SHIPPING, COMPLETED, CANCELLED and FAILED. Restricted tracking timestamps to available Backend data.  
FG-07 — UC-041 (Cancel Order): Added ownership and status validation, optional cancellation reason (maximum 500 Unicode code points), eligible PENDING/CONFIRMED transitions, idempotent CANCELLED retries, release of applicable inventory reservations, HTTP 204/409/404 handling and order-detail refresh. Clarified that cancellation does not automatically issue a refund.  
FG-07 — UC-042–043 (Return and Refund): Marked both as upcoming target workflows without asserting implementation. UC-044 (Process Customer Orders): Clarified incomplete admin processing and aligned the status vocabulary with Backend.  
FG-10 — UC-052 (Chat with AI Assistant): Updated the request/response contract, caller-supplied history, catalog grounding, read-only product tools and verified product IDs. Marked complete frontend integration and live provider verification as pending.  
FG-10 — UC-058–059: Marked authenticated AI order lookup and persistent conversation management as upcoming. Distinguished caller-supplied history and session identifiers from a persistent history service.  
All 17 revised specifications: Updated cover version and revision history; identified the primary action for each relevant screen or state in response to instructor feedback. The intended primary CTA should be visually more prominent than secondary actions; multiple buttons remain acceptable. Visual changes to the actual prototype screenshots and alignment with the shared design system have not been verified.

### Unchanged

UC-039 and UC-053–057 were not modified in this revision pass. The original identifiers and valid requirements were retained. Final prototype review, reviewer approval, and Markdown/PDF export remain pending.  
Implementation references: Backend-SWE (13a3572): https\://github.com/Adiff-git/Backend-SWE/tree/13a357285bf669080205e58e93dcee06843bd802 ; AI-SWE (98d7c59): https\://github.com/Adiff-git/AI-SWE/tree/98d7c5990bdb070664cf960b0c651896cd352ff4 .

## New PA4 Deliverables — AI Architecture and Reports (working notes; exclude from revision-only Changes.md)

Performed by: Lê Đức Thịnh \| Reviewed by: Trịnh Văn Thành (B), Nguyễn Hoàng Gia \| Edited by: Lê Đức Thịnh  
Version: New PA4 contributions, not revisions to existing PA3 specifications.

### Changes / additions

1\. Section B — AI Technology Stack: Added Python/FastAPI, recommendation engine, HTTPX, configurable LLM integration and system boundaries to the architecture draft.  
2\. Section C — AI Service Component Diagram: Added separate Recommendation and Shopping Assistance views of the same AI container, with Mermaid diagrams, component responsibilities and dependencies, based on AI-SWE commit 98d7c59. Shared via MDShare.  
3\. Section F — Personal AI Usage Report: Added five PA4 usage records covering planning, repository review, debugging, integration and documentation.  
4\. Section F — Weekly Report: Drafted Sprint 4 progress using Jira and GitHub evidence; meeting details, screenshots and reviewer confirmation remain pending.  
Consolidation note: Kiên should include only applied use-case changes in the final shared Changes.md. New deliverables may be listed separately if the team records additions. No specific TA feedback is attributed without verification.  
References: PA3 Changes.md (https\://github.com/Adiff-git/docs-SWE/blob/77a68c47024776a5fd9243b961351a5599738ab0/PA3/Changes/Changes.md); PA3 specification index (https\://github.com/Adiff-git/docs-SWE/blob/77a68c47024776a5fd9243b961351a5599738ab0/PA3/PA3.md); AI-SWE baseline (https\://github.com/Adiff-git/AI-SWE/tree/98d7c5990bdb070664cf960b0c651896cd352ff4).

## Historical working notes — 27 November 2026 (exclude from final consolidated Changes.md)

Status: remediation notes added to the linked Google Docs and PA4 model/specification tabs. This is a documentation change log, NOT a software implementation completion report.  
FG-01 / UC-001,004: OTP-based implementation and link-based design conflict recorded; verification contract pending confirmation. UC-005: upcoming reset; no claim of deployed recovery.  
FG-02 / UC-010: address-default/fallback details recorded as pending approval. UC-011: delete-account forthcoming; retention/deactivation policy open.  
FG-03 / UC-022: canonical ID/name mapping and missing model rows flagged for reconciliation. FG-04 / UC-023: cart deselect and change-variant behavior to be included in single canonical UC; UC-024: voucher code entry rather than wallet entitlement. Both FG-04 source Docs were located on 28 November; the remaining corrections are described in the consolidated section above.  
FG-05 / UC-025,026: partial checkout and idempotent placement/retry acceptance criteria recorded. UC-027,028: payment still upcoming; distinguish order/payment states.  
FG-06 / UC-030–038: v1.2 implementation-status notes added; product administration remains partially implemented/in progress/upcoming or unverified. FG-07 / UC-040: status mapping corrected in v1.2; UC-041: cancellation rules documented in v1.2; UC-042,043: return/refund upcoming; UC-044: admin processing in progress. FG-08 / UC-046: moderation vs immediate publication open. FG-09 / UC-047–051: admin functions partially implemented. FG-10 / UC-052: incomplete frontend AI API integration; UC-056–059: automation and history planned.  
Cross-document quality: validate headings, 1.1/1.2 revisions, review signatures, identifiers, broken links and screenshots against one authoritative UC register. Ownership and evidence are required before changing these rows to CLOSED.

PA4 CODE-VERIFIED STATUS AND DOCUMENT SIGN-OFF LOG — 28 NOV 2026  
Scope: 33 canonical Google Docs of Gia (FG-03/FG-08/FG-09) and Thành 1 (FG-01/FG-02/FG-05); current source checked on main branches of Adiff-git/Frontend-SWE, Adiff-git/Backend-SWE and Adiff-git/AI-SWE. Inspection is static; runtime or CI execution not performed.  
DOC EDITING: All 33 inspected canonical specifications now show Version 1.2, a dated 28/Nov/26 revision-history entry, Document Status: DONE and Review status: DONE (requester-directed editorial workflow). Formal named-reviewer signoff has NOT been independently verified. Never equate these labels with Implementation Status or production deployment.  
IMPLEMENTATION RESULTS: 21 PARTIALLY IMPLEMENTED; 12 NOT IMPLEMENTED for the examined 33 historical specs. None is proven DONE end-to-end on the current Frontend main branch, where Signup/Login/Product Listing/Product Details/Profile/Cart/Checkout/Orders/Admin pages remain placeholders. Three files UC-020, UC-021 and UC-029 are outside the current 55-UC PA4 model, so the counted in-scope subset is 30 (20 partial, 10 not implemented).  
FG-01 UC-001/002/003/004/006/007 PARTIAL (Backend authentication exists; frontend placeholder); UC-005 NOT IMPLEMENTED (reset pages placeholders; no recovery endpoint confirmed). UC-004 confirms 6-digit OTP at API contract.  
FG-02 UC-009/010 PARTIAL (Backend profile and address CRUD); UC-011 NOT IMPLEMENTED. UC-010 deleting default falls back to greatest remaining address ID in Backend AddressServiceImpl, as code checked.  
FG-03 UC-012/013/014/015/017/018/019/020/022 PARTIAL (Backend catalog, recommendation, behavior-history or wishlist operations exist, but the exact customer flows/UI not complete); UC-016 and UC-021 NOT IMPLEMENTED. UC-020/021 outside PA4 model. Canonical UC-022 should be distinguished from its duplicate legacy Google Doc.  
FG-05 UC-025/026 PARTIAL (Backend checkout creates orders, handles idempotency and selected eligible items, but UI placeholder); UC-027/028/029 NOT IMPLEMENTED as payment/independent payment status/retry flows. UC-029 outside PA4 model. Backend voucher application accepts walletEntitlementId rather than manual voucher-code text specified by UC-024; this is an unresolved design/API contract discrepancy.  
FG-08 UC-045/046 PARTIAL (Backend review reads and create/edit exist; UI placeholder). Current Backend review create/query has no approval/pending filter, so the UC-046 specification was corrected to describe direct visibility and to distinguish a future moderation policy.  
FG-09 UC-047/048/049/050/051 NOT IMPLEMENTED as the respective complete administrator workflows on main. Backend lacks matching admin settings, customer management, promotion authoring, review moderation and sales reporting controllers; AdminPage remains placeholder. UC-050 is expressly a future policy/workflow.  
EVIDENCE LINKS: https\://github.com/Adiff-git/Frontend-SWE ; https\://github.com/Adiff-git/Backend-SWE ; https\://github.com/Adiff-git/AI-SWE . Individual UC files contain source paths and code-verification notes. This change log records editorial updates only; no code changes, test execution, approved moderation policy or production readiness is claimed.  
