# PA5 Weekly Report — Sprint 5 (Final Release & Testing)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Sprint Period:** December 10 – December 31, 2026  
**Jira Project:** `SWE` (`https://giagia8765.atlassian.net`, Sprint 5 — 112 Work Items)  
**Performed by:** Nguyễn Hoàng Gia | **Reviewed by:** Trịnh Văn Thành | **Edited by:** Nguyễn Hoàng Gia

---

## 1. Sprint 5 Planning Meeting (10 December 2026)

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

**Date:** 10 December 2026  
**Team members present:** Nguyễn Hoàng Gia, Trịnh Văn Thành, Nguyễn Công Kiên, Phan Thị Thanh Huyền, Lê Đức Thịnh  
**Team members absent:** None

### Sprint 5 Goals & Prioritized Tasks
1. **Complete all remaining functional features** across all 10 functional groups (`FG-01`–`FG-10`) on `main` prior to the Final Product Demo.
2. **Execute formal PA5 testing** (Master Test Plan, Spec Kit review/refinement, ≥50 manual/live functional test cases covering ≥5 individual use cases × ≥10 TCs including AI features, Bug Report, and Test Summary).
3. **Synchronize all PA1–PA5 documentation** (Project Proposal, Project Plan, Vision, Use-Case Model & Specifications, C4 Architecture Diagrams, Changes, Reflective Report, Project-Wide AI Usage Report, Jira & Git logs, and final `PA5-Group03.zip` package).

### Task Allocation Summary (Aligned with Jira Sprint 5)

| Member | Assigned Sprint 5 Focus Areas |
| :--- | :--- |
| **Nguyễn Hoàng Gia** | Admin backend issue fixes, missing PA4 backend functionalities, Master Test Plan, `FG-04`/`FG-08`/`FG-09`/`FG-10` live testing & UC specs, AI Usage & PA1–PA5 final doc consolidation. |
| **Trịnh Văn Thành** | VNPay Sandbox + Points Wallet (`Spec 020`), paid-order cancellation, reset password & account deactivation/purge, `UC-025` Checkout testing (19 TCs), C4 Container/Backend/Deployment diagrams. |
| **Nguyễn Công Kiên** | Storefront Checkout/Delivery/Header UI fixes, customer module refactoring, `FG-03` Search/Filter/Comparison testing, Frontend Component Diagram. |
| **Phan Thị Thanh Huyền** | Live Admin Portal completion (Orders, Vouchers, Points cash-out, Sales CSV, Store Settings), Auth recovery/security hardening, retrospective Spec Kit (`004`–`005`), `FG-01` testing & Use-Case Model sync. |
| **Lê Đức Thịnh** | `AI-SWE` Bundle Planner (`plan_setup_bundle`), multimodal schema, cached AI Review Summary, `Frontend-SWE` ChatWidget & 1-Click Express Checkout UX, `FG-10`/`UC-019` testing & Spec Kit Inventory. |

---

## 2. Weekly Scrum Meeting Minutes

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### =========== 21/12/2026, Sprint 5 (Scrum Meeting 2) ===========

**Team members present:**
- Nguyễn Hoàng Gia
- Trịnh Văn Thành
- Nguyễn Công Kiên
- Phan Thị Thanh Huyền
- Lê Đức Thịnh

**Team members absent:** None

**Status reports:**
- **Nguyễn Hoàng Gia**
  - *Completed tasks:* Resolved 12 Admin backend issues (PR #57), implemented missing PA4 backend endpoints (PR #38), drafted Master Test Plan (`Test-Plan.md`), started live testing & UC spec screenshots for `FG-08`, `FG-09`, `FG-10`.
  - *To-do tasks:* Finish `FG-04` (`UC-023`) live testing, fix `BUG-01` (CSV `406` content negotiation) & `BUG-06` (`quickReplies` forwarding), consolidate project-wide AI Usage Report and final PA5 test deliverables.
  - *Issues/Obstacles:* Multi-step AI comparison prompts hit `HTTP 503` (`AgentLimitError`) and laptop search returned mouse accessories — triaged with Thịnh for immediate fix.
- **Trịnh Văn Thành**
  - *Completed tasks:* Merged `Spec 020` (VNPay Sandbox + Points Wallet + paid-order cancellation), fixed backend auth/purge defects (PR #58), executed 15 baseline UI+API `UC-025` Checkout test cases with screenshot evidence.
  - *To-do tasks:* Execute 4 boundary/concurrency refinement test cases (`TC-025-16`–`19`), finalize C4 Container, Backend Component, and Deployment diagrams (`v1.4`).
  - *Issues/Obstacles:* Identified `BUG-025-002` (Frontend `useCheckout.js` reading `err.body` instead of `err.data` for stock/voucher rejections); logged as confirmed Medium UX defect.
- **Nguyễn Công Kiên**
  - *Completed tasks:* Fixed storefront product/comparison card alignment, redesigned header navigation, debugged checkout delivery/shipping fee display, refactored duplicated customer frontend utilities.
  - *To-do tasks:* Complete `FG-03` (`UC-013`, `UC-014`, `UC-016`) test execution report and finalize Frontend Component Diagram.
  - *Issues/Obstacles:* Ensuring frontend `minPrice`/`maxPrice` filters align with live backend `/api/products` query contracts.
- **Phan Thị Thanh Huyền**
  - *Completed tasks:* Completed Live Admin Portal APIs, Auth recovery & Google OAuth PKCE hardening, retrospective Spec Kit (`004`–`005`), and executed `FG-01` (`UC-001`–`007`, `UC-011`) Round 1 & Round 2 testing (12/12 Pass, 6 bugs closed).
  - *To-do tasks:* Finalize personal AI Usage Notes (PA1–PA5) and peer-review updated Use-Case Model and Specifications.
  - *Issues/Obstacles:* None blocking after Backend `BE-12`/`BE-13` fixes merged.
- **Lê Đức Thịnh**
  - *Completed tasks:* Implemented `plan_setup_bundle`, cached AI Review Summary, `localStorage` chat persistence, scoped 1-Click Express Checkout, fixed `BUG-AI-01`–`BUG-AI-06`, and executed `FG-10`/`UC-019` testing (14 TCs).
  - *To-do tasks:* Add off-topic scope guard (`BUG-AI-07`), fix empty review summary bullets & fallback `quickReplies` (`BUG-AI-08`), finalize Spec Kit Inventory & personal reflection.
  - *Issues/Obstacles:* Coordinating `quickReplies` forwarding in Backend `ChatAiClient` (resolved via PR #62).

**Actions:**
- Merge PR #62 (`Backend-SWE`) and `07064c8` (`AI-SWE`) to close remaining AI/Admin bugs.
- Consolidate all 5 members' AI Usage Notes, Test Cases, and Reflective Report into `docs-SWE/PA5/`.

**Summary of the meeting:** All 10 functional groups are code-complete on `main`; team shifts fully to final bug verification, documentation synchronization, and demo preparation.

---

### =========== 16/12/2026, Sprint 5 (Scrum Meeting 1) ===========

**Team members present:**
- Nguyễn Hoàng Gia
- Trịnh Văn Thành
- Nguyễn Công Kiên
- Phan Thị Thanh Huyền
- Lê Đức Thịnh

**Team members absent:** None

**Status reports:**
- **Nguyễn Hoàng Gia**
  - *Completed tasks:* Audited PA1–PA5 final requirements, created PA5 task-split matrix, resolved cross-repo chat action & `VnpayCheckoutFlowIT` CI failures, merged missing backend functionalities (PR #38).
  - *To-do tasks:* Draft Master Test Plan (`Test-Plan.md`), resolve open Admin GitHub issues (`#14`, `BE-01`–`BE-15`), run full-stack exploratory testing.
  - *Issues/Obstacles:* Several open Admin backend issues blocked full Admin QA; prioritized into batch PR #57.
- **Trịnh Văn Thành**
  - *Completed tasks:* Completed `Spec 020` (VNPay Sandbox + Points Wallet), reset password + 30-day account deactivation/purge (`V50`–`V51`), voucher category reference (`V52`), and resolved `draft/version-1` merge conflicts (PR #36).
  - *To-do tasks:* Fix backend auth/CORS/purge defects (`#47`, `#49`, `#52`, `#53`), prepare `UC-025` Checkout manual + API test plan and fixtures.
  - *Issues/Obstacles:* VNPay Sandbox terminal does not support automated `vnp_Command=refund`; resolved cleanly via internal Points Wallet refund design.
- **Nguyễn Công Kiên**
  - *Completed tasks:* Integrated checkout delivery, address selection dialog, note passing, and dynamic shipping fee from `GET /api/store`; fixed storefront header duplicates.
  - *To-do tasks:* Audit and refactor `src/features/customer`, prepare `FG-03` test cases and Frontend Component Diagram.
  - *Issues/Obstacles:* Minor merge conflicts between checkout and cart branches; resolved locally.
- **Phan Thị Thanh Huyền**
  - *Completed tasks:* Integrated remaining Live Admin APIs (Orders, VNPay cancellations, Points cash-out, Vouchers, Sales CSV, Store Settings), removed deprecated Review Moderation UI, logged backend auth/admin issues.
  - *To-do tasks:* Execute Round 1 & Round 2 manual tests for `FG-01`, author retrospective Spec Kit `004`–`005`.
  - *Issues/Obstacles:* Waiting for Backend `BE-12` (CORS/OAuth redirect `:5173`) and `BE-13` (password reset eligibility) fixes before Round 2 re-test.
- **Lê Đức Thịnh**
  - *Completed tasks:* Implemented `plan_setup_bundle`, multimodal schema validation, and `/api/v1/products/{id}/review-summary` with 30-min cache; added AI Review Summary card and expandable chat panel in `Frontend-SWE`.
  - *To-do tasks:* Fix AI tool-call limits (`HTTP 503`), category-first laptop search, exhausted voucher filtering, and scoped Express Checkout.
  - *Issues/Obstacles:* Camera upload UI in Frontend deferred until Backend gateway forwards `images` field.

**Actions:**
- Freeze feature scope on `main` after PR #57 and PR #58 merge; begin structured Round 1 & Round 2 PA5 testing.

**Summary of the meeting:** Core Sprint 5 implementation is ~85% complete; team aligned on bug-fix priorities and standardized PA5 Test Plan ID conventions.

---

## 3. Sprint 5 Review and Retrospective Meeting (25 December 2026)

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

**Date:** 25 December 2026  
**Team members present:** Nguyễn Hoàng Gia, Trịnh Văn Thành, Nguyễn Công Kiên, Phan Thị Thanh Huyền, Lê Đức Thịnh  
**Team members absent:** None

### Sprint 5 Outcomes Reviewed
- **Product Completeness:** All 10 functional groups (`FG-01`–`FG-10`) integrated and running live across `Frontend-SWE` (`9bb5c79`), `Backend-SWE` (`6072c1e`), and `AI-SWE` (`07064c8`).
- **Testing & Quality:** Executed **131 functional test cases** across 7 Functional Groups (including **5 individual Use Cases with ≥10 TCs each**: `UC-002` [10], `UC-014` [10], `UC-023` [12], `UC-025` [19], `UC-052` [10]), achieving **100% final pass rate** with **19/20 bugs closed** and **0 open Critical/High defects**.
- **Jira Sprint 5 Progress:** 112 work items tracked (`94 Done`, `2 Review`, `7 In Progress`, `9 To Do` — remaining items represent final demo presentation & submission wrap-up).

### Retrospective Discussion
- **What went well:** Strong cross-repo PR discipline and CI checks caught regressions early; curating ~1,500 real products (`Catalog-Data`) made live testing and AI grounding realistic; collaborative bug triage closed all 8 High defects before demo.
- **What went wrong:** Cross-service contract mismatches (e.g., `quickReplies` forwarding, `ApiError.data` vs `err.body`, OAuth redirect ports) surfaced late during integration; several large PRs increased review time.
- **What caused the problems:** Parallel development across 3 separate code repositories without an earlier mid-sprint vertical-slice integration gate.
- **What can be done differently next time:** Split complex features into smaller incremental PRs, schedule an earlier end-to-end integration checkpoint, and standardize Markdown templates from Sprint 1.
- **Lessons learned:** Reliable LLM features depend primarily on deterministic engineering guardrails (strict schemas, read-only tools, human-in-the-loop confirmation) rather than prompt wording alone.

---

## 4. Jira Sprint 5 Task Evidence

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### Jira Backlog (SWE Sprint 5 — 112 Work Items)
![Jira Backlog - SWE Sprint 5](../Artifacts/Jira/jira-01-backlog.png)

### Jira Board (SWE Sprint 5 — To Do / In Progress / Review / Done)
![Jira Board - SWE Sprint 5](../Artifacts/Jira/jira-02-board.png)

### Jira Summary (Status Overview & Work Breakdown)
![Jira Summary - Status Overview](../Artifacts/Jira/jira-03-summary.png)

### Jira All Work Items List (323 Total Project Items)
![Jira List - All Work Items](../Artifacts/Jira/jira-04-list.png)
