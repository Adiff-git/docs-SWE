# Reflective Report — Chạm Tech (PA5-2026)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (2026–2027, HK1)  
**Document Version:** 1.0 (PA5 Final Submission)  
**Last Updated:** December 25, 2026  
**Performed by:** Nguyễn Hoàng Gia, Trịnh Văn Thành, Nguyễn Công Kiên, Phan Thị Thanh Huyền, Lê Đức Thịnh | **Reviewed by:** Nguyễn Hoàng Gia, Trịnh Văn Thành | **Edited by:** Nguyễn Hoàng Gia

---

## 1. Team Experience

Performed by: Nguyễn Hoàng Gia, Trịnh Văn Thành, Nguyễn Công Kiên, Phan Thị Thanh Huyền, Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Hoàng Gia

### What Went Well
- **Clear Role Ownership Across Four Repositories:** Dividing ownership cleanly across `Frontend-SWE` (Kiên, Huyền, Thịnh), `Backend-SWE` (Thành, Gia), `AI-SWE` (Thịnh, Gia), and `docs-SWE` (shared documentation & Jira coordination led by Gia) allowed parallel development across all five sprints without blocking one another.
- **Pull Request & CI Discipline:** Adopting feature branches, GitHub Actions CI checks (`Vitest`, `JUnit 5/Testcontainers`, `pytest`, `ruff`), and peer-reviewed Pull Requests prevented broken merges onto `main` and caught subtle regressions early (such as two-service recommendation CI failures and PostgreSQL timestamp precision mismatches).
- **Grounded End-to-End Integration:** Curating a real ~1,500-product electronics dataset (`Catalog-Data`) with real images and seeding a shared Docker Compose environment (PostgreSQL 17, LocalStack S3, Mailpit, VNPay Sandbox) let the entire team test realistic shopping, checkout, and AI assistant journeys instead of relying on static mock data.

### Challenges Faced
- **Cross-Service Contract Drift:** Coordinating payloads across three independent repositories frequently surfaced subtle mismatches during late integration—for example, Backend initially dropping `quickReplies` from the AI service response, `ApiError` storing JSON in `err.data` while the checkout hook read `err.body` (`BUG-025-002`), and Identity CORS/Google OAuth defaults targeting port `3000` instead of Vite's `5173`.
- **Large Pull Requests & Late Integration Load:** Several complex backend and frontend features (such as checkout, VNPay/points, and admin portals) accumulated large PRs, increasing review overhead and compressing final integration testing into the last two weeks.
- **External Service & Environment Parity:** Synchronizing state with external or emulated services (VNPay Sandbox callbacks, Google OAuth2 PKCE, Mailpit OTP flags, and Docker Testcontainers permissions on different developer OSes) required extra debugging time to ensure reproducible local runs.

---

## 2. Spec Kit Experience

Performed by: Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

Adopting **GitHub Spec Kit** (`.specify/memory/constitution.md`, `specify`, `clarify`, `plan`, `tasks`, `analyze`, `implement`) provided a structured, specification-driven backbone across all three code repositories (`AI-SWE`, `Backend-SWE`, `Frontend-SWE`).

### Benefits Compared to Traditional Development
- **Non-Negotiable Guardrails via `constitution.md`:** Establishing a shared constitution early forced the team to lock down architectural invariants before writing production code—such as strict Pydantic schemas (`extra="forbid"`), exact `Decimal`/integer VND monetary representation, read-only AI tool boundaries, and Backend ownership of authentication and inventory state.
- **Catching Design Flaws Before Implementation:** Running the `clarify` and `analyze` phases surfaced concrete edge cases prior to coding. For example, during `Backend-SWE/specs/014-admin-inventory-management`, the `analyze` step identified 9 specification inconsistencies (including separating physical stock from sellable eligibility and idempotent journal replay), which were resolved before writing a single line of Java.
- **Reduced Multi-Repo Integration Drift:** Whenever a feature spanned the AI service, Backend gateway, and React UI (such as `/api/chat` SSE streaming, Shopping Action confirmation cards, or `003-cart-api-integration`), explicit API contracts and acceptance scenarios minimized mismatched field names and premature state mutations.

### Limitations & Trade-Offs
- **Documentation Overhead on Rapid Iterations:** Keeping full Spec Kit artifacts (`spec.md`, `plan.md`, `tasks.md`, `contracts/`) synchronized during fast bug-fix loops or small UX tweaks was noticeably slower than updating code and automated regression tests directly.
- **Auto-Generated Tests Still Require Human Verification:** Early Spec Kit drafts and generated tests occasionally lagged behind evolving contracts (e.g., draft 15-minute OTP TTL vs. implemented 10-minute TTL, or early address-only checkout specs before shipping, vouchers, and points were added). As PA5 demonstrated, Spec Kit works best for defining architectural boundaries and contracts, while final quality still depends on human review and live end-to-end testing.

---

## 3. AI Tools Usage

Performed by: Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

Throughout PA1–PA5, Group 03 used AI coding assistants (**OpenAI Codex**, **Claude Code / Anthropic Claude**, **Google Antigravity**, **ChatGPT**, **Google Gemini**, **Google Stitch**, and **Builder.io**) alongside **OpenAI `gpt-4.1-mini`** as the runtime LLM for `AI-SWE` (full per-member logs with prompts, timestamps, and evidence are documented in `Reports/AI-Usage-Report.md`).

### What Was Effective
- **Accelerating Boilerplate, Scaffolding & Data Pipelines:** AI tools dramatically sped up repetitive engineering tasks—normalizing ~10,000 crawled electronics products into ~1,500 clean seeded records (`Catalog-Data`), scaffolding Spring Boot controllers/DTOs/Flyway migrations, building Pydantic schemas and tool registries in `AI-SWE`, and generating React UI components and unit test suites.
- **Cross-Repo Debugging & Root-Cause Triage:** Agentic IDE workflows helped trace bugs spanning multiple services (such as CORS headers, `timestamptz` microsecond truncation in `VnpayCheckoutFlowIT`, and SSE streaming text cleanup) and systematically verify fixes against CI logs.
- **Structured Documentation & Diagram Sync:** AI helped audit source code against C4 diagrams and Use-Case Specifications, ensuring architectural docs reflected real endpoints and limits rather than outdated early-semester plans.

### Limitations Encountered
- **Hallucinated Assumptions & Stale Context:** Without strict grounding in the latest repository code and PA4/PA5 specs, AI assistants sometimes assumed outdated endpoints, hardcoded placeholder UI strings (`BUG-007`/`BUG-025-001`), or introduced subtle bugs (e.g., reading `err.body` instead of `err.data` in `useCheckout.js`).
- **Environment & Runtime Guardrails:** AI tools could not automatically detect host-specific blockers (such as Codex's Docker socket sandbox limitation for Testcontainers) or runtime LLM failure modes (`MAX_CALLS_PER_REPLY` causing HTTP `503`, accessories matching `"for Laptop"` queries, or exhausted vouchers being recommended). Every AI-assisted change still required human architectural judgment, manual live testing, and CI verification.

---

## 4. SDLC Feedback

Performed by: Nguyễn Hoàng Gia, Trịnh Văn Thành, Nguyễn Công Kiên, Phan Thị Thanh Huyền, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

Overall, the PA1–PA5 progression gave our team realistic exposure to an end-to-end software engineering lifecycle. Based on our experience, we offer four constructive suggestions to improve the course SDLC process:

1. **Introduce a Lightweight "Delta Spec" Mode for Late Sprints (PA4–PA5):** Spec Kit is highly effective for greenfield features in PA2–PA3, but requiring full specification regeneration for minor bug fixes or cross-cutting adjustments in PA4–PA5 creates unnecessary paperwork. Allowing a concise *Contract Delta / ADR* format for incremental changes would keep specs accurate without slowing integration.
2. **Align Course Templates with Markdown-First Submission Rules:** In PA5, `PA5-2026.pdf` requires English Markdown + PDF submissions, while the provided templates in `Lab/PA5/` are legacy Word (`.dot`) and Excel (`.xlsx`) files with slightly different column schemas. Providing official Markdown templates for Test Plan, Test Cases, and Test Report would save teams formatting friction and ensure uniform grading.
3. **Require an Earlier Cross-Service Integration Checkpoint (Mid-PA3/PA4):** Because teams naturally split into Frontend, Backend, and AI tracks, integration defects (auth redirects, CORS, error payload shapes, SSE forwarding) tend to surface late. Adding a small graded "vertical slice" integration check earlier in PA3 would catch contract mismatches weeks sooner.
4. **Clarify AI Usage Logging Granularity:** Recording exact timestamps and prompts across 10+ weeks of iterative IDE coding is difficult when using agentic tools with hundreds of micro-turns. Allowing milestone-level summaries backed by commit SHAs and PR links (rather than every single chat turn) makes AI transparency both practical and verifiable.

---

## 5. Individual Contributions

Performed by: Nguyễn Hoàng Gia, Trịnh Văn Thành, Nguyễn Công Kiên, Phan Thị Thanh Huyền, Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Hoàng Gia

### Nguyễn Hoàng Gia (`24125099` — Project Manager, Backend & AI Developer)
As Project Manager while also contributing to our catalog dataset and backend/AI features, this project gave me a very real look at what it takes to keep a multi-repository software team moving in the same direction. At times, balancing hands-on technical work with coordinating four repositories and tight sprint deadlines felt genuinely overwhelming, especially when late integration bugs surfaced across services. Working through those stressful moments taught me the importance of clear communication, staying calm under pressure, and trusting my teammates rather than trying to shoulder everything alone. Looking back, I am really proud of what Group 03 built together, and this project has given me far more confidence in both leading a team and developing real-world software.

### Trịnh Văn Thành (`24125044` — Backend Team Lead)
I was mainly responsible for backend features including authentication, cart, checkout, order management, inventory, vouchers, product reviews, and VNPAY payment with a points wallet. The most challenging part was connecting to external services—such as VNPAY, Google sign-in, email, and image storage—and keeping their data synchronized with our system, especially when payment results arrived late or more than once. Through this work, I learned a lot more about potential security and data integrity risks. Although I wasn't able to prevent every single issue in this current project, it has still been a truly valuable and worthwhile experience. In future projects, I would also like to split my work into smaller pull requests so that my teammates can review it more easily.

### Nguyễn Công Kiên (`24125101` — Frontend Team Lead)
This project has been a very valuable experience for me. I have had the chance to participate in an end-to-end procedure of the software development process. What I found most constructive of this project, when compared to my past experience, is that I am instructed to work in a more structured and rigorous way. This has helped me develop my teamwork skill (by having to clearly communicate between teams) and my project management (having to oversee my own work and cross-check others). Overall, this project has helped me with my fundamentals and contributed greatly to my own skills as a developer in general.

### Phan Thị Thanh Huyền (`24125031` — Frontend Developer)
I was responsible for developing the frontend of the authentication flow, user profile, and admin management pages. I also contributed to the overall UI design of the application, focusing on visual consistency, usability, and user experience. My technical contributions included integrating backend APIs, managing authentication states, handling form validation, and testing and refining user interactions. Through this project, I strengthened my skills in frontend development, UI/UX design, and API integration while gaining a better understanding of authentication, role-based access control, and collaboration within a software development team.

### Lê Đức Thịnh (`24125045` — AI Team Lead & Frontend Developer)
Leading the AI service taught me that building a reliable LLM-powered feature in production is far more about deterministic engineering guardrails than just writing prompts. Most real bugs we uncovered during integration—such as tool-call budget limits causing HTTP 503s, unmentioned fallback products polluting UI cards, or exhausted vouchers being recommended—were solved through strict schema validation, category-first search constraints, and automated regression tests. Working closely with Backend and Frontend teammates also reinforced the importance of clear API contracts and human-in-the-loop confirmation for sensitive actions like cart updates and checkout. Overall, this project gave me practical end-to-end experience taking an AI assistant from initial specification to a tested, user-ready e-commerce feature.
