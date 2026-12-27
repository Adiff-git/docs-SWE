# C4 Level 1 — System Context Diagram (PA5 Final)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Architecture Model:** C4 Model, Level 1 (System Context)  
**Codebase Baseline:** `Backend-SWE` `main` (`c2473bc`), `Frontend-SWE` `main` (`85f9aae`), `AI-SWE` `main` (`703cb9f`)  
**Last Updated:** December 27, 2026  
**Performed by:** Nguyễn Hoàng Gia | **Reviewed by:** Trịnh Văn Thành | **Edited by:** Nguyễn Hoàng Gia

---

## 1. System Overview and Scope

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

**Chạm Tech** is a single-vendor electronics e-commerce web platform enabling users to discover devices and accessories, filter and compare technical specifications, manage carts and vouchers, complete purchases via Cash on Delivery (COD) or VNPay Sandbox with a points wallet, review delivered products, and interact with a catalog-grounded AI Shopping Assistant. Administrators operate the catalog, inventory, orders, customers, promotions, store settings, and sales analytics through a role-protected Admin portal.

At **C4 Level 1 (System Context)**, Chạm Tech is modeled as a single software system. Its internal containers—React SPA (`Frontend-SWE`), Spring Boot REST API (`Backend-SWE`), FastAPI AI Service (`AI-SWE`), PostgreSQL 17, S3-compatible object storage (LocalStack in local Compose), and Mailpit (local SMTP capture utility)—reside **inside** the system boundary and are expanded in the C4 Level 2 Container Diagram.

---

## 2. Technology Stack (Verified Against `main`)

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

| Layer / Responsibility | Verified Technology (`main`) | Role in Chạm Tech |
| :--- | :--- | :--- |
| **Frontend SPA** | JavaScript, React 19, React Router 7, TanStack React Query 5, Vite 8 | Customer storefront, account/checkout workflows, AI chat widget, and `ROLE_ADMIN` management portal. |
| **Backend API** | Java 25, Spring Boot 4.1.2, Spring Web MVC, Spring Security (JWT + OAuth 2.0) | Authoritative REST API for auth, users, catalog, search, comparison, wishlist, cart, checkout, VNPay/points, orders, inventory, vouchers, reviews, store settings, behavior tracking, and AI/recommendation gateways. |
| **Database** | PostgreSQL 17, Spring Data JPA / Hibernate, Flyway (`V1`–`V57`) | Authoritative relational store for catalog (~1,500 curated electronics products), users, orders, inventory reservations, vouchers, points ledger, and reviews. |
| **Object Storage** | AWS SDK for Java (S3 API), LocalStack S3 Emulator (local dev) | Stores product and avatar media with signed URLs (`storage` package). |
| **Payment Integration** | VNPay Hosted Payment Gateway (`VnpayClient`, `VnpayIpnController`) | Creates signed VNPay Sandbox payment sessions (`5,000`–`50,000,000` VND cash range), verifies IPN/return signatures, and reconciles payment status; refunds credit the internal points wallet. |
| **Email Delivery** | Spring Mail / SMTP (`VerificationMailWorker`, `PasswordResetMailer`); Mailpit (local) | Delivers 6-digit registration/email-change OTPs and 30-minute single-use password-reset links. |
| **AI Service** | Python 3.12, FastAPI, Uvicorn, Pydantic v2, HTTPX, scikit-learn, NumPy | Provides catalog-grounded AI Shopping Assistant (SSE streaming, 14 read-only/proposal tools), cached Product Review Summary, and protected TF-IDF/hybrid recommendation inference. |
| **External LLM** | Configurable OpenAI-compatible Chat Completions API (e.g., OpenAI `gpt-4.1-mini`) | Powers natural-language shopping advice, structured tool calling, and review digest generation via `AI-SWE`'s HTTPX adapter. |

---

## 3. C4 Model — Level 1 System Context Diagram

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

The diagram shows the single system of interest (**Chạm Tech**), three human actors, and **four code-verified external systems** (solid arrows indicate primary runtime browser interactions; dashed arrows indicate configuration-dependent external service integrations verified in `Backend-SWE` and `AI-SWE`).

```mermaid
flowchart LR
    subgraph PEOPLE["PEOPLE"]
        direction TB
        guest["Guest<br/>[Person]<br/>Browses, searches, compares<br/>products & asks AI assistant"]
        customer["Customer<br/>[Person]<br/>Manages cart, checkout, orders,<br/>reviews & AI shopping actions"]
        admin["Administrator<br/>[Person]<br/>Manages catalog, inventory,<br/>orders, vouchers & analytics"]
    end

    chamtech["Chạm Tech<br/>[Software System]<br/>Single-vendor electronics<br/>e-commerce platform"]

    subgraph EXTERNAL["EXTERNAL SYSTEMS"]
        direction TB
        vnpay["VNPay Payment Gateway<br/>[External System]<br/>Hosted online payment &<br/>IPN / return callbacks"]
        google["Google Identity<br/>[External System]<br/>OAuth 2.0 / OIDC PKCE<br/>sign-in & account linking"]
        email["SMTP Email Provider<br/>[External System]<br/>OTP verification &<br/>password-reset emails"]
        llm["OpenAI-Compatible LLM<br/>[External System]<br/>Chat completions, tool calling<br/>& review summarization"]
    end

    guest -->|"Browse, search, compare<br/>& chat (HTTPS)"| chamtech
    customer -->|"Shop, pay, track orders<br/>& review (HTTPS)"| chamtech
    admin -->|"Administer store &<br/>export reports (HTTPS)"| chamtech

    chamtech -.->|"Hosted payment redirect &<br/>signed IPN/return (HTTPS)"| vnpay
    chamtech -.->|"OAuth 2.0 / OIDC PKCE<br/>(HTTPS)"| google
    chamtech -.->|"Outbound account emails<br/>(SMTP / TLS)"| email
    chamtech -.->|"Chat & tool completions<br/>(HTTPS / JSON)"| llm

    classDef person fill:#08427B,color:#ffffff,stroke:#05315c,stroke-width:2px
    classDef system fill:#1168BD,color:#ffffff,stroke:#0b508f,stroke-width:3px
    classDef external fill:#6B7280,color:#ffffff,stroke:#4B5563,stroke-width:2px
    class guest,customer,admin person
    class chamtech system
    class vnpay,google,email,llm external
    style PEOPLE fill:#f5f9ff,stroke:#bbd2eb,stroke-width:1px
    style EXTERNAL fill:#f9fafb,stroke:#d5d9df,stroke-width:1px
```

### 3.1 Human Actors
- **Guest:** Browses the storefront catalog, searches and filters products, compares up to 3 products within the same category, views public ratings/reviews and AI review summaries, and chats with the AI assistant for product advice (blocked from private cart, checkout, order, and admin operations).
- **Customer:** Authenticates via email/password (with 6-digit OTP verification) or Google OAuth2; manages profile, shipping addresses, shopping cart, wallet vouchers, loyalty points, COD/VNPay checkout, order history/cancellation, product reviews, personalized recommendations, and human-in-the-loop AI shopping actions.
- **Administrator:** Authenticates via shared login routing (`ROLE_ADMIN`) to manage products, variants, categories, brands, inventory stock journals, customer accounts/points cash-out, orders and paid-order cancellation requests, vouchers, store settings, and sales statistics/CSV exports.

### 3.2 External Systems (Verified in PA5 Codebase)
- **VNPay Payment Gateway (`Backend-SWE` `checkout/payment`):** `VnpayClient`, `CheckoutPaymentController`, and `VnpayIpnController` create signed hosted payment URLs (`202 AWAITING_PAYMENT`, cash range `5,000`–`50,000,000` VND) and verify signed return/IPN callbacks (`/api/payments/vnpay/ipn`, `/return`). Because VNPay Sandbox terminals do not enable automated refunds, approved paid-order refunds credit the customer's internal points wallet (`points` package).
- **Google Identity (`Backend-SWE` `auth`):** `GoogleLoginController`, `GoogleConnectionController`, and `GoogleOidcConfiguration` implement OAuth 2.0 / OIDC PKCE sign-in, authenticated account linking (`CONNECT_GOOGLE`), and reauthentication. Chạm Tech retains full ownership of local roles, JWT sessions, and authorization.
- **SMTP Email Provider (`Backend-SWE` `auth`):** `VerificationMailWorker` (outbox pattern) and `PasswordResetMailer` send OTP verification and 30-minute single-use password-reset emails via configured SMTP. In local Docker Compose, Mailpit captures these emails as an internal dev/test utility.
- **OpenAI-Compatible LLM Provider (`AI-SWE` `integrations/llm`):** `StreamingToolCallingLLMClient` calls a configured Chat Completions endpoint (tested with OpenAI `gpt-4.1-mini`) for conversational replies, typed tool calls, and review digests. All product and user facts are grounded through `Backend-SWE` APIs; the LLM never accesses PostgreSQL or mutates commerce state directly.

---

## 4. Internal Boundary and PA4 → PA5 Architecture Updates

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### Internal Boundary Clarification (Consistency with C4 Level 2)
`Frontend-SWE` (React SPA), `Backend-SWE` (Spring Boot API), `AI-SWE` (FastAPI), PostgreSQL 17, and S3-compatible object storage (LocalStack) all belong **inside** the Chạm Tech system boundary. `Backend-SWE` owns all authoritative commerce data and authorization, calling `AI-SWE` via `ChatAiClient` (`POST /api/v1/chat`) and `RecommendationAiClient` (`POST /internal/recommendations/*` with `X-Recommendation-Key`), while `AI-SWE` reads catalog/user context exclusively via `Backend-SWE` REST APIs.

### Key Changes Verified from PA4 to PA5
1. **Added VNPay Payment Gateway:** Newly implemented in `Backend-SWE` (`specs/020-vnpay-checkout-refunds`, Flyway `V44`–`V49`) alongside the internal points wallet, upgrading online payments from an excluded PA4 item to a verified external integration.
2. **Promoted AI Shopping Assistant from Placeholder to Live Integration:** Replaced PA4's preview-only chat widget with live `ChatController` ↔ `AI-SWE` integration, SSE streaming, 14 read-only/proposal tools, 1-Click Express Checkout and in-chat order placement cards, and cached Product Detail AI Review Summaries.
3. **Completed Storefront & Admin Live Integration:** All customer flows (cart, checkout, orders, reviews, comparison) and `ROLE_ADMIN` management modules (inventory, orders, customers, vouchers, store settings, sales CSV export) are integrated end-to-end on `main`.
4. **Explicit Exclusions Maintained:** No third-party shipping/carrier API is integrated (flat store shipping fee is configured internally via `store` settings), and production cloud hosting remains out of scope for the local Docker Compose deployment.
