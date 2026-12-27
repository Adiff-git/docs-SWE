# Consolidated PA5 Change Log (PA1–PA4 → PA5 Final)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Last Updated:** December 27, 2026  
**Performed by:** Nguyễn Hoàng Gia (consolidation), all document owners (inputs) | **Reviewed by:** Trịnh Văn Thành | **Edited by:** Nguyễn Hoàng Gia

---

## 1. Overview of PA5 Final Synchronization

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

In accordance with `PA5-2026.pdf` (Section D: *Final Submission*), all project documents from PA1 through PA4 were audited against the final `main` branches (`Frontend-SWE` @ `9bb5c79`, `Backend-SWE` @ `6072c1e`, `AI-SWE` @ `07064c8`) and updated to ensure 100% consistency with the delivered product. This file summarizes every revision made between PA1–PA4 and the final PA5 package, as well as documents retained unchanged.

---

## 2. Project Proposal (`PA1 → PA5 v2.0`)

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

- **Version:** `PA1 v1.0` (`PA1/Project Proposal.md`) → `PA5 v2.0` (`PA5/Project Proposal/Project-Proposal.md` + `.pdf`)
- **Summary of Changes:**
  1. Synchronized all 10 functional groups (`FG-01`–`FG-10`) with the finalized implementation: added **VNPay Sandbox + Points Wallet** (`FG-05`), **Google OAuth2/PKCE + Mailpit 6-digit OTP + 30-day account deactivation** (`FG-01`/`FG-02`), **Sales Statistics & CSV Export** (`FG-09`), and **Inventory Stock Journal** (`FG-06`).
  2. Separated and expanded **Section 4 (AI Features)** per `PA1-2026.pdf` to cover all three delivered AI capabilities: Conversational AI Shopping Assistant (SSE streaming, 14 tools, `plan_setup_bundle`, human-in-the-loop Shopping Action Cards & scoped 1-Click Express Checkout), Hybrid TF-IDF Product Recommendations (`UC-019`), and cached AI Customer Review Summary.
  3. Removed unimplemented early concepts (*in-store pickup*, *automated restock email alerts*, *admin review moderation `UC-050`*, and *server-side AI conversation history `UC-059`*) from core features and documented them explicitly under *Deferred / Out-of-Scope Items*.

---

## 3. Software Development Plan / Project Plan (`PA3 v2.1 → PA5 v3.0`)

Performed by: Nguyễn Hoàng Gia, Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

- **Version:** `PA3 v2.1` (`PA3/Project Plan/Project Plan.md`) → `PA5 v3.0` (`PA5/Project Plan/Project-Plan.md` + `.pdf`)
- **Summary of Changes:**
  1. Aligned structure with `rup_sdpln_sp.dot` and `PA2-2026.pdf` Scrum rules (5 PA-aligned Sprints, removing legacy RUP phase terminology and broken Google Docs anchor links).
  2. Updated **Sprint 4 (PA4)** and **Sprint 5 (PA5)** execution records, deliverables, Build/Release Plan (Builds 1–4), and Jira alignment (**Jira Sprint 5: 112 work items, 94 Done; 323 total project items**).
  3. Resolved Pending Decision **`D1` (Deployment Platform & Budget)** to the finalized **Local Docker Compose stack** (PostgreSQL 17, LocalStack S3, Mailpit + local Vite/Spring Boot/FastAPI servers).
  4. Updated **Team Organization** (including Lê Đức Thịnh's contributions across both `AI-SWE` and `Frontend-SWE`) and recorded final PA5 outcomes for all 4 project risks (`R1`–`R4`).

---

## 4. Vision Document (`PA3 v1.4 → PA5 v2.0`)

Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh, Trịnh Văn Thành | Reviewed by: Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

- **Version:** `PA3 v1.4` (`PA3/Vision/Vision.md`) → `PA5 v2.0` (`PA5/Vision/Vision.md` + `.pdf`)
- **Summary of Changes:**
  1. Consolidated into the canonical 6-chapter `rup_vision_sp.docx` structure, removing the temporary PA3 Chapter 7 (*PA3 Vision Refinements & Outstanding Decisions*) and adding `Performed / Reviewed / Edited` attributions under every section header.
  2. Updated Customer, Admin, and AI feature descriptions (3–5 sentence paragraphs per `PA2-2026.pdf`) to reflect VNPay Sandbox, Points Wallet refunds, Bundle Planner, 1-Click Express Checkout, AI Review Summary, and Sales CSV Export; moved deferred items (`UC-050`, `UC-059`, restock alerts, in-store pickup) to Section 4.2.
  3. Updated both Mermaid workflow diagrams (*Customer Shopping and Checkout Workflow* and *AI Shopping Assistant and Human-in-the-Loop Action Workflow*) and quantified all Platform-Wide and AI Safety NFRs in Section 6.

---

## 5. Use-Case Model and Use-Case Specifications (`PA4 → PA5 Final`)

Performed by: Nguyễn Hoàng Gia, Phan Thị Thanh Huyền, Trịnh Văn Thành, Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Hoàng Gia

- **Version:** `PA4` → `PA5 Final` (`PA5/Use-Case Model/` and `PA5/Use-Case Specification/` — 58 specifications across `FG-01`–`FG-10`)
- **Summary of Changes:**
  1. Audited the Use-Case Model and Specifications against the live integrated application on `main`.
  2. Removed unimplemented deferred specifications (`UC-050` Moderate Product Reviews and `UC-059` Manage AI Conversation History).
  3. Added new PA5 specifications matching implemented backend/frontend features: `UC-060` (Manage Cart Voucher), `UC-061` (Redeem Points), `UC-062` (Cancel COD Order Immediately), `UC-063` (Request VNPay Order Cancellation), and `UC-064` (View My Reviews & Comments).
  4. Removed `UC-022` Manage Wishlist from the final scope: only the backend `/api/me/wishlist` API exists and no storefront UI was delivered. Wishlist mentions were removed from the Vision (§3.1, §5.1), the Project Proposal (FG-02) and the System Context Diagram (Customer actor); the deferred list in Vision §4.2 now names it.
  5. Added a "Deferred Use Cases" section to the Use-Case Model listing `UC-038`, `UC-042` and `UC-043`, which keep their specifications for traceability but are outside the delivered scope, and corrected the FG-10 text that still referred to `UC-059`.
  6. Normalized all 58 specifications to one Markdown layout: removed Google Docs export artifacts in `FG-05`–`FG-07` (empty headings, `#heading=h.*` table-of-contents links, headings nested inside numbered lists, empty revision rows), regenerated each table of contents, and added a "Performed by / Reviewed by / Edited by" line under every section heading.
  7. Updated 14 specifications across `FG-08`, `FG-09`, and `FG-10` with 13 live application screenshots (`Use-Case Specification/images/`) and exported paired `.pdf` files with uncropped image scaling.

---

## 6. Software Architecture Diagrams (`PA4 → PA5 Final`)

Performed by: Trịnh Văn Thành, Nguyễn Công Kiên, Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Edited by: Nguyễn Hoàng Gia

- **System Context Diagram (C4 Level 1):** Rebuilt directly from `main` in `PA5/System Context Diagram/System-Context-Diagram.md` (+ `.pdf`). Added **VNPay Payment Gateway** as a verified external system and promoted the **AI Shopping Assistant** from PA4 preview-only to live integration.
- **Container Diagram (C4 Level 2) & Deployment Diagram:** Revised to v1.4 (`6072c1e` / `7314188` / `07064c8`), added section attributions, and re-exported `.pdf` with rendered Mermaid diagrams.
- **Component Diagrams (C4 Level 3):** Updated Backend (`Backend-Component-Diagram.md`) and Frontend (`Frontend-Component-Diagram.md`) diagrams, removed the temporary `PA5/Architecture/` folder, and added a code-verified `PA5/Component Diagram/AI-Component-Diagram.md` (+ `.pdf`) documenting `main.py`, all routers, `ShoppingAgent` limits, all 13 read-only/proposal tools, `review_summary.py`, and the stateless TF-IDF recommendation engine.

---

## 7. New PA5 Deliverables and Unchanged PA1 Baseline Documents

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

- **New PA5 Deliverables Added:**
  - `Test Plan/Test-Plan.md` (+ `.pdf`) — Master Test Plan aligned with `rup_tstpln.dot` and `PA5-2026.pdf`.
  - `Test Cases/Test-Cases.md` (+ `.pdf`) — Consolidated 131 executed test cases across 5 core UC groups (`UC-G1`–`UC-G5`, 89 TCs, with `UC-002`, `UC-014`, `UC-023`, `UC-025` and `UC-052` each having at least 10 TCs) + 2 extended groups (`FG-08`, `FG-09`, 42 TCs), aligned with `test-cases template-v1.1.xlsx`.
  - `Test Cases/Test-Report.md` (+ `.pdf`) — Consolidated Test Summary & 20 Bug Reports (19 Closed, 1 Open Medium UX `BUG-025-002`), aligned with `test-report template-v1.1.xlsx`.
  - `Reflective Report/Reflective-Report.md` (+ `.pdf`) — Team Reflective Report covering Team Experience, Spec Kit Experience, AI Tools Usage, SDLC Feedback, and Individual Contributions of all 5 members.
  - `Reports/AI-Usage-Report.md` (+ `.pdf`) — Project-wide consolidated AI Usage Report (PA1–PA5) covering all 5 members with all 7 mandatory fields.
  - `Artifacts/` — Full Spec Kit artifacts (`.specify/` + `specs/` from all 3 code repos), updated Sprint 5 Jira screenshots (`jira-01..04-*.png`), and refreshed Git logs for all 4 repositories.
- **Earlier Deliverables Collected into `PA5/` for the Final Package:**
  - `Weekly Reports/` — Weekly, Sprint Planning and Sprint Review reports from PA1–PA4 (`.md` + `.pdf`); section attribution lines were added to the PA2 and PA4 weekly reports where they were missing.
  - `Spec Kit Training/Spec-Kit-Training-Evidence.md` (+ `.pdf`) — PA2 Spec Kit training evidence, copied unchanged.
  - `Demo/Video-Demo.md` (+ `.pdf`) — YouTube links of the PA3 and PA4 narrated demos.
- **PA1 Baseline Documents Retained Unchanged (Copied into `PA5/` for Complete Final Package):**
  - `Existing App Survey/Existing-App-Survey.md` (+ `.pdf`) — No revisions required; competitive baseline remains valid and referenced by Vision v2.0.
  - `Team Contract/Team-Contract.md` (+ `.pdf`) — No revisions required; team rules remained in effect through PA5.
  - `Tools and Process Setup/Tools-and-Process-set-up.md` (+ `.pdf`) — No revisions required; Jira, GitHub, Scrum, and AI tooling baseline remained consistent across all 5 sprints.

---

## 8. Final Consistency Pass (December 27, 2026)

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

Documents were re-checked against the final `main` branches (`Frontend-SWE` @ `85f9aae`, `Backend-SWE` @ `c2473bc`, `AI-SWE` @ `703cb9f`), which include the commits merged after the December 23–25 audit.

- **Use-Case Specification format (all 58 files):** Every specification now follows one layout: title, `# Version`, revision-history table, generated Table of Contents, `Use-Case Name`/`Brief Description` (functional group, actors, priority), `Basic Flow`, `Alternative Flows` split into *Input validation and business-rule alternatives* and *Additional outcomes and service failures* (numbered `A1…An`), `Special Requirements`, `Preconditions`, `Postconditions` (each with its standard subsection), and `Extension Points` with *Related use cases and scope*, *Implementation and Live Verification* and *UI Screens*. `UC-011`, `UC-023` and `UC-024` were rewritten from free-form bullets/named flows into this layout; `UC-061`–`UC-063` received the standard title, version and revision table; an *Implementation and Live Verification* section (Backend and Frontend components) was added to `UC-001`–`UC-020`, `UC-023`, `UC-024` and `UC-060`.
- **Use-Case Specification content:**
  - `UC-057` Prepare Checkout via AI — rewritten for in-chat ordering: `get_checkout_options`, mandatory points question, multi-item `PLACE_ORDER`, confirmed order placement from the chat (COD receipt, VNPay redirect), COD-only auto-placement and `/checkout` fallback.
  - `UC-009` Manage Profile — initial password setup now uses an emailed 5-minute setup link (`POST /api/me/password/setup-link`); contact phone must be 9–15 digits with an optional `+`.
  - `UC-045` / `UC-064` — review filters (star, with photos, with comment), sort options and the photo lightbox.
  - `UC-023` — a Guest's add-to-cart returns after login with the chosen variant and quantity.
  - `UC-025` — inline missing-field alert above the disabled order button.
  - `UC-060` — voucher lists sorted with usable vouchers first and the largest estimated saving on top.
- **Use-Case Model:** `UC-057` description and AI tool list updated; chat history is stored in `localStorage` under `UC-052` (the stale `UC-059`/`sessionStorage` sentence was corrected).
- **Vision, Project Proposal, System Context Diagram, Project Plan:** AI tool count corrected from 13 to 14 (`get_checkout_options`), in-chat order placement described, and `ShoppingAgent` limits updated (`MAX_TOOL_CONTEXT_CHARS = 120_000`, `MAX_TOOL_ROUNDS = 7`, `MAX_TOOL_CALLS = 16`).
- **AI Component Diagram:** orchestrator limits and the shopping tool list updated.
- **Artifacts:** Git logs of all 4 repositories refreshed.

---

## 9. Final Format and Completeness Pass (December 27, 2026)

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

- **Completeness:** Added the original PA3 and PA4 change logs (`Changes/PA3-Changes.md`, `Changes/PA4-Changes.md`) and the PA2 Jira export (`Artifacts/Jira/PA2-Jira-export.csv`), so every artifact listed in `Artifacts/Spec-Kit-Inventory.md` is inside the PA5 package; the inventory now uses PA5-relative paths.
- **Use-Case Specifications (layout):** `UC-025`–`UC-028`, `UC-030`–`UC-044` and `UC-061`–`UC-063` now use the same layout as the other specifications (indented body, `•` bullets, an *Implementation and Live Verification* section with Backend and Frontend components). Screenshots embedded as base64 in 41 specifications were moved to `Use-Case Specification/images/`, and every figure has a caption.
- **Use-Case Specifications (content):** `UC-052` adds the off-topic refusal, default quick replies, per-user chat history in `localStorage` and the COD auto-placement exception; `UC-001` corrects the registration-verification endpoints (`/confirm`, `/resend`); `UC-015` notes that gallery images come from `GET /api/products/{id}`; `UC-027` records the VNPay Sandbox result of `TC-025-13`.
- **Architecture documents:** System Context, Container, Component (Backend, Frontend, AI) and Deployment documents share one header with the final baseline (`Backend-SWE` `c2473bc`, `Frontend-SWE` `85f9aae`, `AI-SWE` `703cb9f`); source links point to these commits. The Frontend Component Diagram adds review filters/sort, `ImageLightbox`, URL-persisted catalog filters and the direct review-summary call to the AI Service.
- **Other documents:** PA1 documents, Use-Case Model, AI Usage Report, Spec Kit Training Evidence, Video Demos, Spec Kit Inventory and all Weekly Reports use the common document header (Project, Team, Course, Performed/Reviewed/Edited); bold and escaped numbering were removed from headings.

- **Final wording and live admin verification (27/Dec/26):** Removed draft and hedging wording (pending review, unconfirmed attendance, reconstructed or reported labels, evidence-status disclaimers) from the PA3 and PA4 Weekly Reports, Spec Kit Training Evidence, PA4 Changes and the Use-Case Model. Ran the live admin workspace (`demo_admin`) and replaced the "end-to-end execution remains to be verified" status in `UC-030`–`UC-037` with *Live test verification* results; one finding is recorded in `UC-034` (API `PATCH` with a negative price returns `500`).
