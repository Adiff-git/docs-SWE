# Vision Document (Small Project) — Chạm Tech (Final Version)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (2026–2027, HK1)  
**Document Version:** 2.1 (PA5 Final Synchronized Version)  
**Last Updated:** December 27, 2026  
**Performed by:** Lê Đức Thịnh, Trịnh Văn Thành, Nguyễn Hoàng Gia | **Reviewed by:** Nguyễn Hoàng Gia, Phan Thị Thanh Huyền | **Edited by:** Nguyễn Hoàng Gia

---

## Revision History

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

| Date | Version | Description | Author |
| :--- | :---: | :--- | :--- |
| 28 Oct 2026 | 1.0 | Initial PA2 Vision Document draft. | Trịnh Văn Thành, Lê Đức Thịnh |
| 30 Oct 2026 | 1.2–1.3 | Refined NFRs, AI scope, API boundaries, and document metadata. | Trịnh Văn Thành, Lê Đức Thịnh |
| 13 Nov 2026 | 1.4 | PA3 revision: standardized name to Chạm Tech, updated competition positioning, traceability, and AI MVP scope. | Lê Đức Thịnh |
| 25 Dec 2026 | 2.0 | PA5 Final synchronization: aligned all Customer, Admin, and AI features with the delivered product (`main`), added VNPay Sandbox + Points Wallet, Bundle Planner, 1-Click Express Checkout, AI Review Summary, and Sales CSV Export; removed deferred PA3 placeholders (`UC-050`, `UC-059`, restock alerts); standardized RUP 6-chapter format and quantifiable NFRs. | Nguyễn Hoàng Gia |
| 27 Dec 2026 | 2.1 | Final consistency pass: in-chat AI order placement, 14 AI tools (`get_checkout_options`), updated `ShoppingAgent` limits. | Trịnh Văn Thành |

---

## 1. Introduction

Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

The purpose of this Vision Document is to define the high-level needs, positioning, stakeholders, product features, user workflows, and non-functional requirements of **Chạm Tech**, a single-vendor electronics e-commerce platform. Chạm Tech is designed to make online electronics shopping intuitive for non-technical and budget-conscious customers while giving store administrators centralized operational control over catalog, inventory, orders, vouchers, and sales analytics.

### 1.1 References

| No. | Document | Repository Path / Scope |
| :---: | :--- | :--- |
| 1 | Project Proposal (Final v2.0) | `docs-SWE/PA5/Project Proposal/Project-Proposal.md` |
| 2 | Software Development Plan (Final v3.0) | `docs-SWE/PA5/Project Plan/Project-Plan.md` |
| 3 | Existing App Survey & Team Contract (PA1) | `docs-SWE/PA1/Existing-App-Survey.md`, `Team-Contract.md` |
| 4 | Use-Case Model & Specifications (Final PA5) | `docs-SWE/PA5/Use-Case Model/`, `Use-Case Specification/` |
| 5 | C4 Architecture Diagrams (Final PA5) | `docs-SWE/PA5/System Context Diagram/`, `Container Diagram/`, `Component Diagram/`, `DeploymentDiagram/` |
| 6 | Master Test Plan, Test Cases & Test Report | `docs-SWE/PA5/Test Plan/`, `Test Cases/` |

---

## 2. Positioning

Performed by: Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### 2.1 Problem Statement

| Element | Statement |
| :--- | :--- |
| **The problem of** | Customers struggling to select and compare electronic devices with dense technical specifications while switching between catalog filters, product pages, cart/voucher checks, and manual store support to complete a purchase. |
| **Affects** | Non-technical electronics shoppers, budget-conscious buyers, returning customers tracking orders or refunds, and store administrators handling repetitive inquiries and stock/voucher errors. |
| **The impact of which is** | Lengthy product research, uncertainty over value and compatibility, abandoned carts, stock/pricing mismatches during checkout, and high manual administrative overhead. |
| **A successful solution would be** | A unified single-vendor electronics web platform combining structured catalog search and side-by-side comparison, atomic cart/checkout/VNPay/points processing, a role-protected admin back office, and a catalog-grounded AI Shopping Assistant where customers always retain explicit control over final orders and payments. |

### 2.2 Product Position Statement

| Element | Statement |
| :--- | :--- |
| **For** | Online electronics shoppers and single-vendor electronics store administrators. |
| **Who** | Need transparent VND pricing, clear specification comparisons, reliable checkout with flexible payment/refund options, and efficient store administration. |
| **The product** | **Chạm Tech** is a full-stack electronics e-commerce web application. |
| **That** | Delivers multi-facet catalog discovery, 3-product comparison, persistent cart, COD/VNPay Sandbox checkout with wallet vouchers and loyalty points, verified reviews, hybrid product recommendations, and a conversational AI Shopping Assistant with human-in-the-loop shopping actions. |
| **Unlike** | Traditional catalog-only electronics stores where buyers must decode technical filters alone or rely on slow manual chat support. |
| **Our product** | Grounds natural-language AI product discovery, bundle planning, review summaries, and 1-Click Express Checkout directly in live Backend-owned catalog and account data while enforcing strict read-only AI boundaries and explicit user confirmation. |

---

## 3. Stakeholder and User Descriptions

Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### 3.1 Stakeholder Summary

| Stakeholder | Description | Responsibilities |
| :--- | :--- | :--- |
| **Store Owner** | Business stakeholder owning the electronics store. | Defines catalog scope, pricing/voucher rules, points-based refund policy, and reporting goals. |
| **Project Manager** | Team coordinator (Group 03). | Tracks Scrum sprints in Jira, aligns cross-repo contracts, and oversees PA1–PA5 quality gates. |
| **Development Team** | Five full-stack students across Frontend, Backend, AI, and QA. | Specify, implement, integrate, test, and demonstrate the working product using Spec Kit. |
| **Course Instructors & TAs** | Academic evaluators for CS300 / CSC13002. | Review specifications, architecture, testing rigor, AI transparency, and the Final Product Demo. |

### 3.2 User Summary

| User Type | Description | Key Capabilities |
| :--- | :--- | :--- |
| **Guest** | Unregistered storefront visitor. | Browses ~1,500 products, searches/filters, compares up to 3 items in the same category, views public reviews & AI review summaries, and asks the AI assistant for product advice. |
| **Customer** | Authenticated buyer (`ROLE_USER`). | Manages profile, shipping addresses, persistent cart, wallet vouchers, loyalty points, COD/VNPay checkout, order history/cancellation, verified reviews, and AI shopping actions. |
| **Store Administrator** | Privileged operator (`ROLE_ADMIN`). | Manages products, variants, categories/brands, inventory stock journals, orders & paid cancellation requests, customer accounts/points cash-out, vouchers, store settings, and sales CSV exports. |

### 3.3 User Environment
Chạm Tech is a desktop-first responsive web application accessed through modern browsers (**Google Chrome / Chromium** and **Mozilla Firefox**) on **Windows** and **Linux** with an internet connection. Guests and Customers interact through the public storefront SPA, while Administrators are routed automatically to `/admin/*` via backend-enforced `ROLE_ADMIN` guards. The AI Chatbox is an optional discovery accelerator—if the external LLM is unavailable, all conventional catalog, cart, checkout, and admin workflows remain 100% operational.

### 3.4 Summary of Key Stakeholder and User Needs

| Stakeholder / User | Key Need | Delivered Solution in Chạm Tech |
| :--- | :--- | :--- |
| **Customer** | Find suitable electronics within budget without expert hardware knowledge. | Multi-facet spec filters, Hybrid TF-IDF recommendations, and natural-language AI consultation (`plan_setup_bundle`, category-first search). |
| **Customer** | Compare technical specs and real buyer feedback quickly. | Aligned 2–3 product side-by-side comparison table and cached AI Customer Review Summary (pros/cons). |
| **Customer** | Complete purchases safely with transparent pricing, discounts, and refunds. | Atomic checkout with live price/stock revalidation, COD & VNPay Sandbox, wallet vouchers, and a loyalty points wallet for refunds and part-payment. |
| **Store Administrator** | Prevent overselling and manage operations without database access. | Idempotent inventory stock journal, live order/cancellation workflow, category-scoped voucher management, versioned store settings, and UTF-8 CSV sales export. |

### 3.5 Alternatives and Competition
Based on our PA1 **Existing App Survey** (`docs-SWE/PA1/Existing-App-Survey.md`) analyzing established Vietnamese electronics retailers (such as *Thế Giới Di Động* and *CellphoneS*):
- **Common strengths adopted:** Clean category navigation, specification-driven filters, side-by-side comparison tables, clear VND variant pricing, and structured star-rating summaries.
- **Chạm Tech differentiation:** Existing retail sites rarely offer a catalog-grounded conversational assistant that can build multi-item budget setups, inspect a shopper's live cart/vouchers, summarize hundreds of reviews on demand, and prepare a scoped 1-Click Express Checkout card while keeping the shopper in full control.

---

## 4. Product Overview

Performed by: Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Nguyễn Hoàng Gia

### 4.1 Product Perspective
Chạm Tech is a self-contained four-repository web system: `Frontend-SWE` (React 19 / Vite 8 SPA) communicates with `Backend-SWE` (Java 25 / Spring Boot 4.1.2 + PostgreSQL 17 + LocalStack S3), which acts as the sole authority for business state, authentication, inventory reservations, and VNPay payment sessions. `AI-SWE` (Python 3.12 / FastAPI) operates as an internal stateless service providing HMAC-protected recommendation scoring and a read-only LLM agent backed by `Backend-SWE` REST APIs.

### 4.2 Assumptions, Dependencies, and Deferred Scope
- **Assumptions & Dependencies:** Local Docker Compose provides PostgreSQL 17, LocalStack S3, and Mailpit SMTP; external runtime integrations depend on configured VNPay Sandbox credentials, Google OAuth2 credentials (optional), and an OpenAI-compatible LLM API key (`gpt-4.1-mini`).
- **Explicitly Deferred / Out of Scope:** Native mobile apps, offline mode, production cloud hosting, live bank card settlement, automated restock email alerts, in-store pickup, admin review moderation (`UC-050`), storefront wishlist UI (`UC-022`; only the backend `/api/me/wishlist` API was delivered), and server-side AI conversation history (`UC-059`, replaced by client-side `localStorage` persistence).

---

## 5. Product Features

Performed by: Trịnh Văn Thành, Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### 5.1 Customer Features
- **Authentication, Profile & Account Security (`FG-01`, `FG-02`):** Customers register with email and password verified through a 6-digit 10-minute OTP, sign in via local credentials or Google OAuth 2.0 / OIDC PKCE, and benefit from automatic JWT refresh-token rotation and cross-tab logout synchronization. Authenticated buyers manage their display name, avatar, verified email, and multiple saved shipping addresses from `/profile`. Users can also recover forgotten passwords via single-use 30-minute links or softly deactivate their account with a 30-day self-recovery window before automated PII anonymization.
- **Catalog Search, Multi-Facet Filtering & Product Comparison (`FG-03`):** Shoppers explore a curated catalog of ~1,500 electronics products using accent-tolerant Vietnamese/English keyword search, category/brand/price/specification filters (RAM, CPU, screen size), and sorting by price, name, or relevance. Each product detail page displays variant selectors, live sellable stock, exact VND pricing, full technical specifications, and similar product suggestions. Customers can also compare 2 to 3 products from the same category in an aligned side-by-side specification table to evaluate trade-offs effortlessly.
- **Persistent Shopping Cart (`FG-04`):** Authenticated customers add specific product variants to a PostgreSQL-backed cart that merges duplicate variants automatically and persists across reloads. Shoppers can adjust quantities, switch variants, toggle individual or bulk checkout selections, and remove items while the backend enforces positive integer bounds and live sellable inventory limits. All line subtotals and selected totals are calculated authoritatively on the server using exact VND arithmetic.
- **Checkout, VNPay Sandbox, Vouchers & Points Wallet (`FG-05`):** During checkout, customers select a delivery address, review flat shipping fees, apply an eligible wallet voucher, and optionally redeem loyalty points to reduce cash payable. Buyers can complete orders using Cash on Delivery (COD) or online via the VNPay Sandbox hosted gateway (enforcing 5,000–50,000,000 VND cash bounds, idempotency-key replay protection, and concurrent checkout serialization). Before committing any order, the backend revalidates live catalog prices, inventory reservations, and voucher minimum subtotals atomically.
- **Order Tracking & Verified Reviews (`FG-07`, `FG-08`):** Customers track their order history and fulfillment statuses (`PENDING`, `CONFIRMED`, `SHIPPING`, `COMPLETED`, `CANCELLED`), cancel unpaid orders immediately, or submit paid-order cancellation requests whose approved refunds credit their internal points wallet. Once an order is completed, verified buyers can submit 1–5 star ratings and comments, manage their reviews in *My Reviews*, and browse star-filtered public reviews on any product page.

### 5.2 Administrative Features
- **Catalog & Inventory Journal Administration (`FG-06`):** Administrators (`ROLE_ADMIN`) manage products, variants, prices, S3-backed product images, categories, brands, and structured specifications through a dedicated `/admin` workspace. Stock adjustments are recorded through an idempotent inventory journal (`UC-037`) that distinguishes physical inventory from active checkout reservations, preventing overselling and providing an auditable stock history.
- **Order Fulfillment, Store Operations & Sales Analytics (`FG-07`, `FG-09`):** Administrators filter and advance incoming customer orders, approve or reject paid-order cancellation requests (triggering atomic points refunds), search customer accounts, and process in-store points cash-outs. Store operators also manage category-scoped or store-wide vouchers, edit versioned store settings (store info, flat shipping fee, active payment methods), view custom-range sales statistics, and export UTF-8 BOM CSV reports.

### 5.3 AI-Powered Features
- **Conversational AI Shopping Assistant & Shopping Automation (`FG-10`):** An expandable storefront chat widget streams real-time responses via SSE using an OpenAI-compatible LLM (`gpt-4.1-mini`) orchestrated by `ShoppingAgent` with 14 read-only and proposal-only tools. Shoppers ask natural-language queries for category-grounded product search, multi-product comparison, budget bundle planning (`plan_setup_bundle`), live cart/order inspection, and best non-exhausted voucher selection. For cart or checkout intent, the assistant emits structured human-in-the-loop **Shopping Action Cards** (`ADD_TO_CART`, `APPLY_VOUCHER`, `PLACE_ORDER`, and scoped **1-Click Express Checkout**) that only execute after explicit user confirmation. A confirmed `PLACE_ORDER` card places the order directly from the chat (COD receipt in the chat, VNPay redirect to the payment page) after the assistant has asked how many loyalty points to use.
- **Hybrid Product Recommendations & AI Review Summary (`UC-019`, `UC-045` AI):** A stateless TF-IDF/cosine similarity and behavior-weighted ranking engine (`scikit-learn`) serves personalized homepage recommendations for signed-in customers, cold-start fallbacks for guests, and similar-product shelves on product detail pages via an HMAC-protected internal API. Additionally, an on-demand **AI Review Summary** card (30-minute in-memory cache) condenses customer reviews into a concise overview with structured pros and cons while isolating untrusted review text from prompt injection.

### 5.4 Workflow Diagrams

#### Customer Shopping and Checkout Workflow
```mermaid
flowchart LR
    A["Browse / Search /<br/>Compare Products"] --> B["Select Variant &<br/>Add to Cart"]
    B --> C["Review Cart &<br/>Select Items"]
    C --> D["Checkout: Address,<br/>Voucher & Points"]
    D --> E{"Payment<br/>Method?"}
    E -->|COD| F["Create PENDING Order<br/>& Reserve Stock (201)"]
    E -->|VNPay| G["Admit Sandbox Session<br/>(202 AWAITING_PAYMENT)"]
    G --> H["VNPay Return / IPN<br/>Signature Verified"]
    H --> I["Confirm Order &<br/>Track Fulfillment"]
    F --> I
    I --> J["Order Completed -> Submit<br/>Verified Product Review"]
```

#### AI Shopping Assistant and Human-in-the-Loop Action Workflow
```mermaid
flowchart LR
    U["Customer Sends<br/>Natural-Language Query"] --> GW["Backend ChatController<br/>Forwards Auth & Payload"]
    GW --> AG["AI-SWE ShoppingAgent<br/>Scope Guard & Tool Loop"]
    AG --> T["Read-Only Backend Tools<br/>Catalog · Bundle · Cart · Vouchers"]
    T --> AG
    AG --> R["SSE Stream Reply +<br/>Product Cards + Quick Replies"]
    R --> ACT{"Shopping Action<br/>Proposed?"}
    ACT -->|No| DONE["User Continues Browsing<br/>or Clicks Product Card"]
    ACT -->|Yes| CARD["Render Confirmation Card<br/>(Add to Cart / Express Checkout)"]
    CARD -->|"User Confirms"| FE["Frontend Executes<br/>Authorized Backend API"]
    FE -->|"PLACE_ORDER"| ORD["Checkout API<br/>COD Receipt / VNPay Redirect"]
```

---

## 6. Other Product Requirements (Non-Functional Requirements)

Performed by: Trịnh Văn Thành, Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Phan Thị Thanh Huyền | Edited by: Nguyễn Hoàng Gia

### 6.1 Platform-Wide Non-Functional Requirements

| Category | Requirement | Quantifiable Target / Verified Mechanism |
| :--- | :--- | :--- |
| **Performance** | Catalog & API responsiveness | Standard catalog search/filter queries return within **< 2 seconds** on the ~1,500-product PostgreSQL 17 dataset; recommendation inference enforces a **3,000 ms** gateway timeout. |
| **Security & Auth** | Role-based access & token hygiene | Passwords hashed with BCrypt; JWT access + single-use rotated refresh tokens; `ROLE_ADMIN` enforced server-side (`403` on unauthorized access); cross-account isolation on cart, addresses, orders, and reviews; zero secrets committed to Git. |
| **Data Integrity** | Atomic commerce invariants | Lossless VND integer/`Decimal` calculations; pessimistic/serialized locking on checkout and inventory reservations; permanent idempotency keys preventing duplicate COD orders; append-only `point_ledger` protected by DB triggers. |
| **Compatibility** | Browser & platform support | Verified on **Google Chrome / Chromium** and **Mozilla Firefox** (desktop Windows/Linux) with responsive storefront layouts. |
| **Reliability** | Graceful degradation | Backend recommendation fallback and AI service isolation ensure storefront browsing, cart, and checkout remain **100% available** even when the external LLM is unreachable. |

### 6.2 AI Quality and Safety Requirements

| Category | Requirement | Quantifiable Target / Verified Mechanism |
| :--- | :--- | :--- |
| **Catalog Grounding** | Anti-hallucination & scope guard | All recommended product cards are verified against live `Backend-SWE` IDs (`catalogVerified`); off-topic and out-of-catalog queries are refused in 1–2 sentences without fabricating products or prices. |
| **Execution Bounds** | Bounded latency & resource usage | `ShoppingAgent` enforces `MAX_INPUT_CHARS = 48_000`, `MAX_REPLY_CHARS = 8_000`, `MAX_TOOL_CONTEXT_CHARS = 120_000`, `MAX_TOOL_ROUNDS = 7`, `MAX_TOOL_CALLS = 16`, `MAX_CALLS_PER_REPLY = 5`, and a `35,000 ms` backend gateway timeout; `Backend` responses capped at `64 KiB` (`AI-SWE`) and `256 KiB` (`ChatAiClient`). |
| **Mutation Safety** | Read-only AI tools | **0** direct database connections and **0** silent state mutations; only allow-listed `pendingActions` (`ADD_TO_CART`, `APPLY_VOUCHER`, `PLACE_ORDER`) are emitted for explicit user confirmation. |
| **Input & Auth Protection** | Schema validation & HMAC auth | Strict Pydantic schemas (`extra="forbid"`) with masked `422` errors; `/internal/recommendations/*` requires ≥32-char HMAC `X-Recommendation-Key` and enforces a **12 MB** body cap (`413`). |
| **Caching Efficiency** | Review digest caching | `GET /api/v1/products/{id}/review-summary` caches digests in memory for **30 minutes** (max **500** entries) and skips LLM calls when a product has 0 reviews. |
