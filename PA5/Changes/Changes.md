# Consolidated PA5 Change Log (PA1–PA4 → PA5 Final)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Last Updated:** December 25, 2026  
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
  2. Separated and expanded **Section 4 (AI Features)** per `PA1-2026.pdf` to cover all three delivered AI capabilities: Conversational AI Shopping Assistant (SSE streaming, 13 tools, `plan_setup_bundle`, human-in-the-loop Shopping Action Cards & scoped 1-Click Express Checkout), Hybrid TF-IDF Product Recommendations (`UC-019`), and cached AI Customer Review Summary.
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
