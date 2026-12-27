# Software Development Plan (Small Project) — Chạm Tech (Final Version)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (2026–2027, HK1)  
**Document Version:** 3.1 (PA5 Final Synchronized Version)  
**Last Updated:** December 27, 2026  
**Performed by:** Nguyễn Công Kiên, Nguyễn Hoàng Gia | **Reviewed by:** Trịnh Văn Thành, Phan Thị Thanh Huyền | **Edited by:** Nguyễn Hoàng Gia

---

## Revision History

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

| Date | Version | Description | Author |
| :--- | :---: | :--- | :--- |
| 23 Oct 2026 | 1.0 | Initial PA2 Software Development Plan draft. | Nguyễn Công Kiên |
| 30 Oct 2026 | 1.5 | Refined Project Organization, assumptions, and constraints. | Nguyễn Hoàng Gia |
| 31 Oct 2026 | 2.0 | Finalized PA2 submission details and corrected typos. | Nguyễn Công Kiên |
| 14 Nov 2026 | 2.1 | PA3 revision: aligned PA milestones, Sprint 3 plan, and 4-repository structure. | Nguyễn Hoàng Gia, Nguyễn Công Kiên |
| 25 Dec 2026 | 3.0 | PA5 Final synchronization: updated Sprint 4–5 execution, Jira Sprint 5 status (112 work items), resolved Pending Decision D1 (local Docker Compose stack), updated Build/Release log, Risk outcomes, and verified 5-member roles. | Nguyễn Hoàng Gia |
| 27 Dec 2026 | 3.1 | Final consistency pass: in-chat AI order placement, 14 AI tools (`get_checkout_options`), updated `ShoppingAgent` limits. | Trịnh Văn Thành |

---

## 1. Introduction

Performed by: Nguyễn Công Kiên, Nguyễn Hoàng Gia | Reviewed by: Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### 1.1 Purpose
The purpose of this Software Development Plan (SDP) is to define the management framework, scope, team organization, Scrum sprint schedule, build plan, risk controls, and configuration rules governing the development of **Chạm Tech**. It provides the Project Manager with a baseline for tracking progress and gives all five team members shared visibility into milestones, ownership, and quality gates across PA1–PA5.

### 1.2 Scope
This plan covers the complete 5-Sprint software development lifecycle of **Chạm Tech** across four GitHub repositories (`Frontend-SWE`, `Backend-SWE`, `AI-SWE`, and `docs-SWE`), from project initiation (PA1) through final functional testing, product demonstration, and package submission (PA5).

### 1.3 Overview
Aligned with the RUP Small Project SDP template (`rup_sdpln_sp.dot`) and adapted for Scrum per `PA2-2026.pdf`, this document is organized into:
- **Section 2 (Project Overview):** Purpose, scope, objectives, finalized assumptions/constraints, and PA1–PA5 deliverables.
- **Section 3 (Project Organization):** Team structure and individual roles/responsibilities.
- **Section 4 (Management Process):** Effort estimates, Scrum 5-Sprint plan, iteration objectives, build/release history, schedule aligned with Jira, resourcing, and monitoring/control (requirements, reporting, risk, and configuration management).

---

## 2. Project Overview

Performed by: Nguyễn Hoàng Gia, Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### 2.1 Project Purpose, Scope, and Objectives
Chạm Tech is a single-vendor electronics e-commerce web application designed for both non-technical shoppers and store administrators. By the end of Sprint 5 (PA5), the team's finalized objectives are:
1. Deliver a fully integrated storefront and `ROLE_ADMIN` back office covering all **10 functional groups (`FG-01`–`FG-10`)** using **GitHub Spec Kit** specification-driven development.
2. Provide secure checkout supporting **COD**, **VNPay Sandbox** hosted payments, wallet vouchers, and an internal **points wallet** for refunds and part-payments.
3. Deliver three grounded **AI capabilities** (Conversational Shopping Assistant with SSE & Shopping Action Cards, Hybrid TF-IDF Product Recommendations, and cached AI Review Summary) strictly isolated from direct database mutations.
4. Execute ≥50 human-verified functional test cases (131 executed in PA5), resolve all Critical/High defects, and present a 15-minute live product demo.

### 2.2 Assumptions and Constraints

#### Assumptions
- **Team Availability:** All five students remain active across Sprints 1–5 for coding, peer review, testing, and Scrum ceremonies.
- **Curated Catalog Data:** A reproducible ~1,500-product electronics dataset (`Catalog-Data`) with normalized specifications and real images is available for seeding PostgreSQL 17 and LocalStack S3.
- **External Sandbox & LLM Access:** Local test runs have valid runtime credentials for VNPay Sandbox, Google OAuth2 (or local OIDC mock), and an OpenAI-compatible LLM (`gpt-4.1-mini`).

#### Constraints & Resolved Decisions
- **Academic Scrum Schedule:** Five 2–3 week Sprints aligned 1-to-1 with PA1–PA5; each Sprint includes Sprint Planning, 2 Scrum Meetings, and Sprint Review.
- **Technology Stack & 4-Repo Architecture:** `Frontend-SWE` (React 19 + Vite 8), `Backend-SWE` (Java 25 + Spring Boot 4.1.2 + PostgreSQL 17), `AI-SWE` (Python 3.12 + FastAPI + scikit-learn), and `docs-SWE` (English Markdown + Mermaid + PDF). `AI-SWE` never accesses PostgreSQL or S3 directly.
- **Resolved Decision `D1` (Deployment Platform & Budget):** Confirmed **local containerized Docker Compose deployment** (PostgreSQL 17, LocalStack S3, Mailpit SMTP + local Vite/Spring Boot/FastAPI servers) with zero cloud hosting cost; production cloud rollout is out of academic scope.
- **Documentation & Governance:** English-only Markdown + PDF pairs, Mermaid diagrams, section-level `Performed / Reviewed / Edited` attributions, Jira single-assignee task tracking, and secret-free Git repositories.

### 2.3 Project Deliverables (PA1–PA5)

| Sprint / PA | Main Deliverables | Target Window | Final Status |
| :---: | :--- | :--- | :---: |
| **Sprint 1 (PA1)** | Group Registration, Project Proposal, Existing App Survey, Team Contract, Tools & Process Setup (Jira, GitHub, AI accounts), Weekly Report. | Oct 2026 | **Completed** |
| **Sprint 2 (PA2)** | Initial Project Plan, Initial Vision Document, Spec Kit Initialization (`constitution.md` across 3 code repos), Catalog dataset normalization (~1,500 products), AI Usage & Weekly Reports. | Late Oct 2026 | **Completed** |
| **Sprint 3 (PA3)** | Revised Project Plan & Vision, Use-Case Model & Specifications (`FG-01`–`FG-10`), UI Prototypes, core Backend/Frontend/AI implementation (Auth, Catalog, Search, Behavior, Hybrid Recommendations), Demo #1. | Mid Nov 2026 | **Completed** |
| **Sprint 4 (PA4)** | C4 Architecture Diagrams (System Context, Container, Component, Deployment), 2+ Functional Groups live demo (Cart, Checkout, Orders, Admin Inventory, Admin Portal), Changes log, AI Usage & Weekly Reports. | Late Nov 2026 | **Completed** |
| **Sprint 5 (PA5)** | Master Test Plan (RUP), Consolidated Test Cases (131 TCs) & Test Report (20 Bugs), Final Product Demo (15 min), Reflective Report, Project-Wide AI Usage Report (PA1–PA5), Updated Final Docs (PA1–PA5), Clean Source Code + Spec Kit Artifacts + Git Logs (`PA5-Group03.zip`). | Dec 10 – Dec 31, 2026 | **Completed** |

---

## 3. Project Organization

Performed by: Nguyễn Hoàng Gia, Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### 3.1 Organizational Structure
Group 03 operates as a flat, cross-functional **Scrum team of 5 full-stack students** organized around four tracks (Project Management, Backend, Frontend, and AI/Integration), where every member writes code, reviews pull requests, and executes functional tests.

```mermaid
flowchart TB
    PM["Project Manager & Cross-Track<br/>Nguyễn Hoàng Gia (24125099)<br/>PM · Data · Backend · AI · QA"]
    BE["Backend Lead<br/>Trịnh Văn Thành (24125044)<br/>Backend-SWE · Security · VNPay"]
    FE1["Frontend Lead<br/>Nguyễn Công Kiên (24125101)<br/>Frontend-SWE · Storefront · Checkout"]
    FE2["Frontend & UI/UX Developer<br/>Phan Thị Thanh Huyền (24125031)<br/>Frontend-SWE · Auth · Admin Portal · Figma"]
    AI["AI & Integration Lead<br/>Lê Đức Thịnh (24125045)<br/>AI-SWE · Frontend-SWE Chat UI"]

    PM --> BE
    PM --> FE1
    PM --> FE2
    PM --> AI
```

### 3.2 Roles and Responsibilities

| Member | Student ID | Primary Role | Core Responsibilities Across PA1–PA5 |
| :--- | :---: | :--- | :--- |
| **Nguyễn Hoàng Gia** | `24125099` | Project Manager, Backend & AI Developer | Jira/GitHub setup, sprint tracking, `Catalog-Data` (~1,500 products), Backend Search/Filter, Behavior Tracking, Hybrid AI Recommendation, Admin Inventory (`UC-037`), Master Test Plan, `FG-04`/`FG-08`/`FG-09` testing, final PA5 consolidation. |
| **Trịnh Văn Thành** | `24125044` | Backend Team Lead | Backend architecture & `constitution.md`, Auth/JWT/OAuth2/OTP, Cart, Checkout, Orders, Inventory foundations, Vouchers, Reviews, VNPay Sandbox + Points Wallet, `UC-025` Checkout testing, C4 Container/Backend/Deployment diagrams. |
| **Nguyễn Công Kiên** | `24125101` | Frontend Team Lead | Frontend routing & API client foundation, Search/Filter/Sort/Comparison UI, Cart & Checkout UI integration, storefront refactoring, `FG-03` testing, Frontend Component Diagram, PA2/PA3 Project Plan. |
| **Phan Thị Thanh Huyền** | `24125031` | Frontend Developer & UI/UX Designer | Figma design system, Auth/OTP/Google OAuth/Profile/Address UI, complete Live Admin Portal (`AdminWorkspace`), retrospective Spec Kit (`004`–`005`), Use-Case Model diagrams, `FG-01` testing. |
| **Lê Đức Thịnh** | `24125045` | AI Team Lead & Frontend Developer | `AI-SWE` ShoppingAgent, SSE streaming, 14 tools (`plan_setup_bundle`, shopping actions, chat ordering), AI Review Summary, `Frontend-SWE` ChatWidget & Express Checkout UI, `FG-10`/`UC-019` testing, Vision Document & Spec Kit Inventory. |

---

## 4. Management Process

Performed by: Nguyễn Hoàng Gia, Nguyễn Công Kiên | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### 4.1 Project Estimates
With 5 members contributing ~10–14 hours/week across 11 weeks (October – December 2026), total team effort is estimated at **~600–700 person-hours**, distributed approximately as: Requirements & Architecture (~20%), Implementation & Spec Kit (~50%), Integration & Manual/Automated Testing (~20%), and Project Management & Documentation (~10%).

### 4.2 Scrum Project Plan (5 Sprints)

*Per `PA2-2026.pdf`, RUP phase labels (Inception/Elaboration/Construction/Transition) are replaced by 5 PA-aligned Scrum Sprints.*

#### 4.2.1 Sprint & Iteration Objectives

| Sprint | Period | Primary Iteration Objectives | Key Verified Outcomes |
| :---: | :--- | :--- | :--- |
| **Sprint 1 (PA1)** | Oct 1 – Oct 15, 2026 | Align project idea, survey competitors, establish Team Contract, Jira Scrum board, GitHub repos, and raw data crawling. | Proposal, App Survey, Team Contract, Tools Setup completed. |
| **Sprint 2 (PA2)** | Oct 16 – Oct 31, 2026 | Draft Vision & Project Plan, initialize Spec Kit (`constitution.md`), normalize ~1,500 products, scaffold Backend/Frontend/AI foundations. | `Catalog-Data` ready; Auth/User/Wishlist backend & Frontend routing/API layer initialized. |
| **Sprint 3 (PA3)** | Nov 1 – Nov 14, 2026 | Finalize Use-Case Model & Specs, implement Email/Google Auth, Search/Filter, Cart, Behavior Tracking, Hybrid AI Recommendations, and AI Agent foundation. | Demo #1 delivered; 752 Backend + 255 AI tests passing. |
| **Sprint 4 (PA4)** | Nov 15 – Nov 28, 2026 | Produce C4 Architecture Diagrams; implement Checkout, Orders, Inventory (`UC-037`), Vouchers, Reviews, Admin Portal UI, and AI catalog/review tools. | Demo #2 delivered; 1,860+ Backend tests verified via Docker Testcontainers. |
| **Sprint 5 (PA5)** | Dec 10 – Dec 31, 2026 | Complete VNPay Sandbox + Points Wallet, full Admin live APIs, AI Bundle Planner / Express Checkout / Review Summary; execute 131 functional test cases, fix 19/20 bugs, finalize PA1–PA5 docs & live demo. | **Jira Sprint 5: 112 work items (94 Done, 2 Review, 7 In Progress, 9 To Do as of Dec 25)**; 131/131 TCs Pass; 0 Open Critical/High bugs. |

#### 4.2.2 Build and Release Plan

| Build | Target Sprint | Scope Included | Verification Gate |
| :--- | :---: | :--- | :--- |
| **Build 1 (Foundation)** | Sprint 2 | Docker Compose DB/S3/Mailpit, seeded catalog, initial Auth & Frontend shell. | Local startup & health checks pass. |
| **Build 2 (Core Storefront)** | Sprint 3 | Auth/OTP/Google OAuth, Search/Filter/Browse, Cart, Behavior Tracking, Hybrid Recommendations. | Unit/IT CI green + Demo #1. |
| **Build 3 (Commerce & Admin)** | Sprint 4 | Checkout, Orders, Inventory, Vouchers, Reviews, Live Admin Portal, AI Agent v1. | Full `./mvnw verify`, `vitest`, `pytest` + Demo #2. |
| **Build 4 (Final Release Candidate)** | Sprint 5 | VNPay Sandbox + Points Wallet, AI Shopping Actions & Express Checkout, AI Review Summary, Sales CSV Export, all Round 1–2 bug fixes (`Frontend` `9bb5c79`, `Backend` `6072c1e`, `AI` `07064c8`). | **131/131 manual & API TCs Pass**, 0 Open Critical/High defects, Final Live Demo. |

#### 4.2.3 Sprint Roadmap & Jira Alignment

```mermaid
flowchart LR
    S1["Sprint 1 (PA1)<br/>Oct 1–15<br/>Proposal & Setup"] --> S2["Sprint 2 (PA2)<br/>Oct 16–31<br/>Vision, Plan, Spec Kit"]
    S2 --> S3["Sprint 3 (PA3)<br/>Nov 1–14<br/>UCs & Build 2"]
    S3 --> S4["Sprint 4 (PA4)<br/>Nov 15–28<br/>C4 & Build 3"]
    S4 --> S5["Sprint 5 (PA5)<br/>Dec 10–31<br/>VNPay, AI, 131 TCs & Demo"]
```

All sprint tasks are tracked in **Jira (`https://giagia8765.atlassian.net`, Project `SWE`, 323 total project work items)** with one assignee per task, creation/completion dates, and Sprint 5 evidence archived in `PA5/Artifacts/Jira/jira-01..04-*.png`.

### 4.3 Project Monitoring and Control

#### 4.3.1 Requirements Management
Requirements evolved from the PA1 Proposal through the PA2/PA3 Vision Document and PA3–PA5 Use-Case Model/Specifications, with every scope change tracked in `Changes.md` (PA3, PA4) and Spec Kit `specs/` folders. Unimplemented low-priority items (`UC-050`, `UC-059`, restock alerts, in-store pickup) were formally removed from PA5 specs to preserve 100% traceability with the live system.

#### 4.3.2 Reporting and Measurement
Progress was monitored via Jira Sprint boards, weekly Scrum/Sprint Review reports (`PA1`–`PA5`), GitHub Actions CI pass rates, and PA5 test execution metrics (`131` TCs, `20` logged bugs, `19` closed).

#### 4.3.3 Risk Management

| Risk ID | Risk Description | Likelihood / Impact | Mitigation Strategy | Final PA5 Outcome |
| :---: | :--- | :---: | :--- | :--- |
| **R1** | **Cross-Service API Contract Drift** across 3 code repositories causing late integration bugs. | High / High | Enforce OpenAPI contracts (`docs/openapi.json`), Spec Kit specs, PR peer reviews, and live 3-server integration testing. | Occurred on `quickReplies` & checkout error mapping; resolved via PR #62 (`6072c1e`) & logged `BUG-025-002`. |
| **R2** | **External Payment/OAuth Sandbox Limitations** (MoMo unavailable, VNPay sandbox lacks refund API). | High / High | Switch online payment to VNPay Sandbox and design an internal **Points Wallet** for refunds & in-store cash-out. | Mitigated cleanly (`specs/020-vnpay-checkout-refunds`, 19/19 `UC-025` TCs pass). |
| **R3** | **AI Hallucination & Tool-Call Budget Failures** (`HTTP 503`, irrelevant product cards, off-topic answers). | Medium / High | Enforce read-only Backend tools, strict Pydantic schemas, category-first search, off-topic refusal, and 504 automated `pytest` checks. | All 8 AI defects (`BUG-AI-01`–`08`) fixed and verified on `AI-SWE` `07064c8`. |
| **R4** | **Scope Creep & Tight Academic Deadlines** with a 5-student team. | Medium / High | Prioritize core commerce + AI MVP; formally defer non-essential features (`UC-050`, `UC-059`, restock alerts) before Sprint 5 freeze. | All 10 core FGs delivered on time for PA5 Final Demo. |

#### 4.3.4 Configuration Management
All code and documentation are version-controlled in four private GitHub repositories (`Frontend-SWE`, `Backend-SWE`, `AI-SWE`, `docs-SWE`) using feature branches (`feat/*`, `fix/*`, `docs/*`), peer-reviewed Pull Requests into `main`, automated CI checks, and `.gitignore` rules excluding `.env` secrets, `node_modules/`, `.venv/`, and build artifacts. Full commit histories are exported under `PA5/Artifacts/Git-Logs/`.
