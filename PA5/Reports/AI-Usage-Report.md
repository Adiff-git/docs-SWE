# AI Usage Report — Sprint 5 (PA5)

Performed by: Nguyễn Hoàng Gia *(other team members' sections to be added)* | Reviewed by: *(Pending peer review)* | Edited by: Nguyễn Hoàng Gia

> **Consolidation Note:** Following the structure used in PA3 and PA4, this document records AI usage for the **PA5** work period. At this stage, only **Nguyễn Hoàng Gia's** Antigravity-assisted work (12–23 December 2026) is documented below. Other team members should append their own PA5 declarations and logs before final consolidation and peer review.

---

# PA5 AI Usage Notes — Nguyễn Hoàng Gia

Performed by: Nguyễn Hoàng Gia | Reviewed by: *(Pending)* | Edited by: Nguyễn Hoàng Gia

## 1. AI Usage Declaration

- **Member:** Nguyễn Hoàng Gia
- **Did this member use AI tools during the PA5 work period?** Yes.
- **Scope:** Cross-repository integration testing and bug fixing across `Backend-SWE`, `AI-SWE`, and `Frontend-SWE`; implementation of missing backend functionalities (`UC-040`, `UC-047`, `UC-051`, catalog discovery) and 12 admin issue fixes; PA5 deliverable audit, team work-split planning, and PA5 Test Plan drafting; full-stack live testing and Use-Case Specification updates (with live UI screenshots) for `FG-08`, `FG-09`, and `FG-10`; Spec Kit review and manual functional test report for `UC-023` (`FG-04` Shopping Cart); and PA5 submission requirement verification and AI Usage Report preparation.
  - This log covers Nguyễn Hoàng Gia's work conducted with **Google Antigravity** during **12–23 December 2026**. Unrelated personal sessions (e.g., CV drafting), standalone trivial Git pulls, and other members' work are excluded. If any separate earlier December sessions (e.g., 4–10 December 2026) used other tools, they should be reviewed and supplemented separately if needed.
- **Tool/model/platform:** Google Antigravity (local agentic IDE / coding agent), primarily using Gemini models (with Claude also selected during one backend planning session on 15 December 2026).
- **Access-time convention:** All dates and times below are in Vietnam time (`UTC+7`), derived from local Antigravity session logs and rounded to the minute. Time ranges summarize related turns and include idle gaps; they do not represent continuous active usage. Prompt excerpts are original excerpts from the recorded sessions, not full transcripts.

---

## 2. Detailed AI Usage Logs

### Record 1: Cross-Repository Integration Testing & Shopping Action Bug Fixes

- **Access log:** 12 December 2026, 20:16–22:23; 13 December 2026, 02:41 (UTC+7).
- **Purpose:** To verify local integration across `Backend-SWE` (`draft/version-1`), `AI-SWE`, and `Frontend-SWE`, diagnose chat shopping-action failures, fix CI test regressions, and clean up duplicate local workspace folders.
- **Original prompt excerpts:**
  - “bây giờ tôi được giao task là test nhu sau, backend hãy làm ở nhánh draft/version-1. Trước khi bạn thực hiện test toàn bộ cái này bạn cần tôi kiểm tra gì cho bạn không( API key, ...)”
  - “Tôi và bạn hãy cùng lên plan để sửa toàn bộ các lỗi trên và commit lên nhánh hiện tại”
  - “bạn hãy kiểm tra lại 3 repo trên github xem, hinh nhu đang test bị fail, bạn hãy kiểm tra sửa lỗi. bạn đừng push thẳng lên nhánh mà merge về nhánh riêng sau đó merge gui pull request.”
- **AI Output Summary:** Checked repository branches, verified that duplicate local folders had already been merged into `draft/version-1`, ran local integration tests, and implemented fixes across three repositories: forwarding `pendingActions` and `Authorization` headers in `Backend-SWE`, wiring shopping action tools and backend voucher fetching in `AI-SWE`, invalidating the cart cache and clarifying action card alerts in `Frontend-SWE`, and fixing a PostgreSQL `timestamptz` microsecond truncation issue in `VnpayCheckoutFlowIT`.
- **Human Contribution/Review:** I defined the test scope and target branch (`draft/version-1`), confirmed local test-data creation rules, approved the fix plan before edits, caught GitHub CI failures after initial pushes, and enforced creating separate branches/PRs instead of pushing directly to shared branches.
- **Evidence:** Antigravity session `5cfcb8bf-32fd-43af-9a82-4ac46f8d418a`; commits `Backend-SWE` `1d80ed1`, `ff4477f`, `4ae2a36`; `AI-SWE` `2198c33`; `Frontend-SWE` `6ecd1e7`.

---

### Record 2: Missing Backend Functionalities Implementation & CI Stabilization

- **Access log:** 15 December 2026, 15:37–19:21 (UTC+7).
- **Purpose:** To plan and implement remaining backend functionalities (`UC-040`, `UC-047`, `UC-051`, and discovery features) aligned with `docs-SWE/PA4`, then resolve GitHub Actions test failures and search query performance issues.
- **Original prompt excerpts:**
  - “# Backend-SWE: Plan to Complete Missing Functionalities — Review the existing Backend-SWE codebase and create an implementation plan for the following 5 functional areas...”
  - “bạn nhớ hãy đọc docs-SWE/PA4 là cái mới nhất ấy, hãy git pull về”
  - “bạn hãy tạo nhánh từ draft/version 1 để làm tiếp. Sau khi xong thì merge vô nhánh hiện tại và gui pull request về draft/version-1”
  - “hiện giờ dang fail tiếp, bnaj hãy kiểm tra và sửa toàn bộ rồi push lại cho tôi”
- **AI Output Summary:** Audited `Backend-SWE` against the latest PA4 documents, created branch `feat/pa4-missing-functionalities` from `draft/version-1`, implemented the missing backend endpoints and integration tests (`Pa4MissingFunctionalitiesIT`), updated `ProductSearchRepositoryIT` fixtures for approved `cpu_model` and `Smartphone` root categories, and optimized CTE joins in `CatalogSearchSql` to resolve CI failures.
- **Human Contribution/Review:** I supplied the implementation objective, directed the agent to ground requirements in the latest `docs-SWE/PA4` instead of outdated PA3 specs, enforced feature-branch and PR workflow into `draft/version-1`, and monitored GitHub Actions runs until CI passed (subsequently merged via PR #38 by the backend lead).
- **Evidence:** Antigravity session `8490f08c-f082-4a6f-927a-68abfc5e4b67`; `Backend-SWE` commits `3a70fa8`, `1421452`, `5bcc6e9`, merged via PR #38 (`a0266b2`).

---

### Record 3: PA5 Deliverable Audit, Work-Split Planning & PA5 Test Plan Drafting

- **Access log:** 16 December 2026, 18:55–20:30 (UTC+7).
- **Purpose:** To audit all PA1–PA5 final submission requirements, organize the 5-member PA5 task allocation in Google Sheets, and draft the PA5 Test Plan in `docs-SWE`.
- **Original prompt excerpts:**
  - “@[/home/hza/Downloads/SWE/Lab] Bây gio tuần này chúng tôi sẽ làm PA5, bạn hãy kiểm tra xem tuần này taì liệu mà nhóm chúng tôi phải nộp bao gồm những gì”
  - “tôi muốn điều chỉnh một chút, ở phần rà soát lại Use case model và specification sẽ do Gia, Huyền, Kiên, Thành đảm nhận...”
  - “bạn hãy viết Test Plan cho tôi”
  - “bạn hãy tạo folder PA5 rồi push Test Plan lên cho tôi, bạn hãy nhìn cách trình bay của PA trước để trinhfbayf cho giống, repo docs-SWE”
- **AI Output Summary:** Reviewed `Lab/PA1-2026.pdf` through `PA5-2026.pdf`, compiled the complete deliverable checklist and team assignment matrix in Google Sheets, clarified PA5 testing workflow and Spec Kit refinement expectations, created the `docs-SWE/PA5/` folder structure, and drafted `Test Plan/Test-Plan.md` covering objectives, scope, features to be tested, test environment/tools, schedule, responsibilities, and entry/exit criteria.
- **Human Contribution/Review:** I defined the 5-member roles and adjusted ownership splits (assigning Use-Case Model/Specification review and UI screenshot updates across members), checked coverage completeness across PA1–PA5 before the team meeting, and reviewed the drafted Test Plan before pushing it to `docs-SWE`.
- **Evidence:** Antigravity session `51604ac2-deb6-467b-a8a4-3c5e955005f8`; `docs-SWE/PA5/Test Plan/Test-Plan.md`; commit `8c86b95`.

---

### Record 4: Admin Backend Issue Batch Resolution (`#14`, `BE-01`–`BE-15`)

- **Access log:** 16 December 2026, 17:59–17 December 2026, 15:00 (UTC+7).
- **Purpose:** To review open GitHub issues related to Admin backend endpoints, implement fixes on a dedicated branch, and resolve CI regressions.
- **Original prompt excerpts:**
  - “hiện gio có những issue gi trên github liên quan đến admin”
  - “bạn hãy lên plan để sửa toàn bộ issue đó cho tôi, tạo nhánh rieng rồi merge main vào gui pull request về khi xong”
  - “bạn hãy kiểm tra lại github, hinh nhu run test bị fail”
  - “bạn hãy xóa commit của tôi ở main, teammate tôi sẽ merge vào”
- **AI Output Summary:** Inspected GitHub Admin issues, drafted an implementation plan, created branch `fix/admin-issues-batch`, resolved 12 Admin backend issues (`#14`, `BE-01..06`, `BE-08`, `BE-10`, `BE-11`, `BE-14`, `BE-15`), fixed a CORS `Content-Disposition` exposed-header assertion in `CheckoutControllerIT` after a CI failure, and reverted an accidental local commit on `main` so the backend lead could review and merge via PR #57.
- **Human Contribution/Review:** I reviewed and explicitly approved the fix plan before implementation, tracked GitHub Actions failures, checked `main` branch status, and enforced clean PR merge governance by keeping `main` clean for teammate review.
- **Evidence:** Antigravity session `a18bef85-e178-4eea-9715-17e21d66b206`; `Backend-SWE` commits `09b7302`, `f9f1f66`, merged via PR #57 (`6251cf9`).

---

### Record 5: Full-Stack Local Stack Verification & Initial AI Chatbot Exploratory Testing

- **Access log:** 18 December 2026, 13:18–18:23 (UTC+7).
- **Purpose:** To bring up the integrated full-stack application (`Frontend-SWE`, `Backend-SWE`, `AI-SWE`, and `Catalog-Data` on `main`) and perform initial exploratory testing of the AI chatbot feature.
- **Original prompt excerpts:**
  - “bạn hãy chuyển 3 repo backend, frontend, AI về main sau đó gitpull rồi chạy app hoàn chỉnh cho tôi”
  - “bạn hãy test tính năng chatbox cho tôi, bạn hãy tạo ra khoảng 5 test case để test theo và thống kê lại lỗi”
  - “bạn chi can thống kê lại lỗi cho tôi không cần sửa”
- **AI Output Summary:** Synced all three repositories to `main`, verified catalog data seeding from `Catalog-Data`, launched the full local stack, executed 5 exploratory chatbot test cases, and compiled a defect summary without modifying source code.
- **Human Contribution/Review:** I supplied the `Catalog-Data` path, verified database seeding assumptions, defined the exploratory test scope (5 cases), and explicitly instructed the agent only to report defects rather than auto-patching code.
- **Evidence:** Antigravity session `b3f7019a-81d1-458d-a8ef-072f5b56efc9`.

---

### Record 6: FG-08 / FG-09 / FG-10 Use-Case Specifications, Live Screenshots, 77-Case Live Testing & Bug Fixes

- **Access log:** 21 December 2026, 13:47–17:55; 22 December 2026, 15:41–22:51; 23 December 2026, 00:06–02:42 and 14:45–21:07 (UTC+7).
- **Purpose:** To audit implemented vs. unimplemented use cases in `FG-08`, `FG-09`, and `FG-10`; author/update all 14 Use-Case Specifications with live application screenshots; execute 77 live functional test cases across those 14 use cases; fix the 7 discovered bugs (`BUG-01`–`BUG-07`) across `AI-SWE`, `Backend-SWE`, and `Frontend-SWE`; and push finalized PA5 documentation to `docs-SWE`.
- **Original prompt excerpts:**
  - “bây gio tôi muốn bạn viết Use Case specifications cho FG-08, FG-09, FG-10, hãy viết bằng md và để trong thư mục PA5. hãy vừa làm trên app tôi và test luôn”
  - “tôi muốn bạn bổ sung hình ảnh vào trong các Usecase, bạn hãy chạy app sau đó chụp màn hình app để cho vào”
  - “bạn hãy xóa UC spec của những cái không có, và bạn hãy check lại test case cho tất cả Use case để tìm lỗi. mỗi Usecase cho 5-10 test cases. sau đó report lại toàn bộ cho tôi”
  - “trong 7 bug này những bug nào không phải do bên AI”
  - “bây gio bạn hãy lên plan để sửa toàn bộ lỗi trên, sau khi sửa xong toàn bộ thì commit push, tạo PR gửi vế nhánh hiện tại”
  - “ở use case compart product using AI hinh ảnh tôi không thấy có compare gi hết vậy và hãy hướng dẫn tôi test chữc năng automation bằng AI”
- **AI Output Summary:** Audited `docs-SWE/PA5/Use-Case Model/Use-Case Model.md` against the live application, removed specs for unimplemented deferred UCs (`UC-050`, `UC-059`), wrote and updated 14 Use-Case Specifications across `FG-08` (3 UCs), `FG-09` (4 UCs), and `FG-10` (7 UCs), captured 13 live UI screenshots via browser automation, and executed 77 live test cases (`66/77 PASS`, `11 FAIL`, identifying 7 distinct bugs `BUG-01`–`BUG-07` recorded in `FG-08-09-10-Test-Report.md`). Subsequently implemented and verified fixes across all three codebases: graceful tool-budget synthesis and improved search/voucher prompts in `AI-SWE`, `406 Not Acceptable` handling and `quickReplies` forwarding in `Backend-SWE`, and stripping internal grounding-notice prefixes in `Frontend-SWE`. Updated `Use-Case Model.md` to remove `Optional` tags on implemented UCs, fixed the `UC-055` comparison screenshot, and pushed documentation to `docs-SWE`.
- **Human Contribution/Review:** I directed the scope of `FG-08`/`FG-09`/`FG-10`, decided to remove unimplemented UC specs so documentation accurately reflects the live product, triaged which of the 7 bugs belonged to AI vs. Backend/Frontend, reviewed PRs and CI reruns, caught a missing comparison table in the initial `UC-055` screenshot and required re-testing/re-capturing it, corrected version 1.3 attribution, and approved the final push to `docs-SWE`.
- **Evidence:** Antigravity session `3e8b3d91-767d-4299-b9ab-fb5aad4f094f`; `docs-SWE/PA5/Use-Case Specification/` (14 `.md` files + 13 screenshots in `images/`), `docs-SWE/PA5/Test Cases/FG-08-09-10-Test-Report.md`, `docs-SWE` commit `e2ca991`; `Backend-SWE` commit `337c46b`; `AI-SWE` commit `4d5e6c5` / PR #4 (`d2c7211`); `Frontend-SWE` commit `135afb2` / PR #15 (`7df4ad3`).

---

### Record 7: UC-G3 Shopping Cart (`FG-04` — `UC-023`) Test Cases, Execution & Bug Report

- **Access log:** 23 December 2026, 21:09–21:15 (UTC+7).
- **Purpose:** To review Spec Kit artifacts for `UC-023` (*Manage Shopping Cart*), refine them into 12 manual functional test cases, execute live testing against the integrated stack, and produce the PA5 test report for `FG-04`.
- **Original prompt excerpts:**
  - “Viết Test Cases (10–12 cases) + Test Execution + Bug Report cho UC Nhóm 3: Shopping Cart & Discount Voucher (FG-04). đây là task của tôi bây giờ...”
  - “bạn hãy liệt kê use case trong FG đó để tôi chọn”
  - “tôi chọn UC 23 và cách 2”
- **AI Output Summary:** Listed the use cases in `FG-04`, reviewed Spec Kit artifacts (`Backend-SWE/specs/007-shopping-cart`, `010-inventory-management`, and `Frontend-SWE/specs/003-cart-api-integration`) along with existing automated component tests, refined and executed 12 manual functional test cases (`TC-CART-01`–`TC-CART-12`), documented corrections against live REST contracts and exact VND calculations, and wrote `docs-SWE/PA5/Test Cases/FG-04-Shopping-Cart-Test-Report.md`.
- **Human Contribution/Review:** I clarified the per-member PA5 test-case assignment rule, reviewed the available use cases in `FG-04`, explicitly selected `UC-023` (*Manage Shopping Cart*) and the live-execution test strategy (Option 2), and remain responsible for reviewing and exporting the final report PDF alongside peer review by Trịnh Văn Thành.
- **Evidence:** Antigravity session `3e8b3d91-767d-4299-b9ab-fb5aad4f094f`; `docs-SWE/PA5/Test Cases/FG-04-Shopping-Cart-Test-Report.md`.

---

### Record 8: PA5 Submission Requirement Check & AI Usage Report Drafting

- **Access log:** 23 December 2026, 21:16–present (UTC+7).
- **Purpose:** To verify whether PA1–PA5 guidelines require reporting LLM API costs or user/cost estimates, and to draft Nguyễn Hoàng Gia's PA5 AI Usage Report following the team's PA3/PA4 format.
- **Original prompt excerpts:**
  - “@[/home/hza/Downloads/SWE/Lab] trong nội dung tôi nộp thì có phần nào tôi phải liệt kê phần tiền API cho LLM không”
  - “có cần ước lượng nguwofi dùng hay tiền này kia không, nếu không có bảo là không có”
  - “bạn hãy dựa vào file AI usage report của các PA trước để làm AI Usage report cho tuần này trước mắt hãy chỉ ghi phần của tôi dựa trên những gi tôi và bạn làm”
- **AI Output Summary:** Inspected all PDF and template files in `Lab/` (`PA1`–`PA5`, `Weekly Reports.pdf`, `AI Usage Guidelines.pdf`, and RUP templates) to confirm that LLM API costs and business user/cost estimates are not required (noting only the quantifiable NFR performance example in PA2). Audited Gia's PA5 Antigravity transcripts and Git commit history across all four repositories, and drafted this member-specific PA5 AI Usage Report in `docs-SWE/PA5/Reports/AI-Usage-Report.md`.
- **Human Contribution/Review:** I directed the requirement verification, requested this personal PA5 AI Usage Report based on prior PA formats and actual session history, and will review factual accuracy, add any non-Antigravity tool usage if applicable, and coordinate consolidation with the other four team members.
- **Evidence:** Antigravity session `76faf4c8-93bf-4405-9d5c-4ba853bdf6d8`; `docs-SWE/PA5/Reports/AI-Usage-Report.md`.

---

## 3. Evidence and Review Notes

- The records above summarize AI assistance directly evidenced in Nguyễn Hoàng Gia's local Antigravity session logs and corresponding Git commits/PRs across `Backend-SWE`, `AI-SWE`, `Frontend-SWE`, and `docs-SWE` from 12 to 23 December 2026.
- Code edits, browser-assisted screenshot capture, and automated/live test executions performed by Antigravity are attributed to the AI agent; Gia's role covers task scoping, branch/PR governance, requirement/design decisions, bug triage, visual/functional review, and final approval.
- **Pending before final PA5 submission:**
  1. Gia should review this draft for completeness (and optionally add any earlier Sprint 5 Codex/ChatGPT usage from 4–10 December 2026, if those sessions belong to Sprint 5 rather than PA4).
  2. The remaining four team members (Trịnh Văn Thành, Phan Thị Thanh Huyền, Lê Đức Thịnh, Nguyễn Công Kiên) should append their own PA5 AI Usage Notes.
  3. An independent teammate should perform final peer review and update the `Reviewed by` metadata, followed by exporting the consolidated `.md` file to `.pdf` per PA5 submission guidelines.
