# C4 Level 2 — Container Diagram (PA5 Final)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Architecture Model:** C4 Model, Level 2 (Container Diagram)  
**Codebase Baseline:** `Backend-SWE` `main` (`c2473bc`), `Frontend-SWE` `main` (`85f9aae`), `AI-SWE` `main` (`703cb9f`)  
**Last Updated:** December 27, 2026  
**Performed by:** Trịnh Văn Thành | **Reviewed by:** Nguyễn Hoàng Gia | **Edited by:** Trịnh Văn Thành

---

## 1. Scope and implementation baseline

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The diagram describes the deployment-independent logical architecture. It reflects the final `main` branches: [Backend-SWE `c2473bc`](https://github.com/Adiff-git/Backend-SWE/commit/c2473bc6dcf7afa4382045685b1ca5b19a799cc9), Frontend-SWE `85f9aae` and AI-SWE `703cb9f`. It does not certify a running production environment or end-to-end completion of every UI workflow.

## 2. Container diagram

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart LR
    GUEST["Guest<br/>[Person]"]
    CUSTOMER["Customer<br/>[Person]"]
    ADMIN["Administrator<br/>[Person]"]
    subgraph SYS["Chạm Tech — Software System"]
        WEB["Web Application<br/>[Container: React 19 / JavaScript / Vite]<br/>Storefront and admin SPA"]
        API["Backend API<br/>[Container: Java 25 / Spring Boot 4.1.2]<br/>REST, identity, commerce, payment and chat gateway"]
        DB[("Database<br/>[Container: PostgreSQL 17]<br/>Business data, ledgers, sessions and durable jobs")]
        AI["AI Service<br/>[Container: Python 3.12 / FastAPI]<br/>Recommendation inference and shopping agent"]
        STORE[("Image Object Storage<br/>[Container: S3-compatible]<br/>Image binaries")]
    end
    GOOGLE["Google Identity<br/>[External System]"]
    MAIL["Email Transport<br/>[External System: SMTP]"]
    VNPAY["VNPay<br/>[External System: payment gateway]"]
    LLM["LLM Provider<br/>[External System: OpenAI-compatible API]"]
    GUEST -->|"Browse and ask assistant"| WEB
    CUSTOMER -->|"Shop, pay, manage orders"| WEB
    ADMIN -->|"Manage store and orders"| WEB
    WEB -->|"HTTP(S) / REST JSON; Bearer JWT where required"| API
    API -->|"JDBC / PostgreSQL protocol"| DB
    API -->|"Recommendation POST /internal/recommendations/...; X-Recommendation-Key"| AI
    API -->|"Chat POST /api/v1/chat; HTTP(S) JSON"| AI
    AI -->|"Read-only catalog GET; HTTP(S) JSON"| API
    API -->|"Signed S3 requests; HTTP(S)"| STORE
    WEB -->|"Presigned GET / PUT; HTTP(S)"| STORE; WEB -->|"Review summary GET /api/v1/products/{id}/review-summary; HTTP(S) JSON"| AI
    WEB -.->|"Browser OAuth navigation; HTTPS"| GOOGLE
    API -.->|"OAuth 2.0 / OIDC; HTTPS"| GOOGLE
    API -.->|"SMTP; TLS in production"| MAIL
    WEB -.->|"Navigate to signed payment URL; HTTPS / return redirect"| VNPAY
    VNPAY -.->|"Server IPN GET /api/payments/vnpay/ipn; signed parameters"| API
    API -.->|"Signed transaction query; HTTPS"| VNPAY
    AI -.->|"Chat completions and tool calls; HTTPS / JSON"| LLM
    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef app fill:#1769aa,color:#fff,stroke:#104b80
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    classDef ext fill:#64748b,color:#fff,stroke:#475569
    class GUEST,CUSTOMER,ADMIN person
    class WEB,API,AI app
    class DB,STORE data
    class GOOGLE,MAIL,VNPAY,LLM ext
    style SYS fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
```

&nbsp;

Solid arrows describe implemented logical interfaces; dashed arrows describe configuration-dependent external integrations. Arrows show request/dependency direction, not time sequence. The return redirect is browser navigation, not a payment settlement instruction.

## 3. Container responsibilities

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Container | Technology | Responsibilities |
| :---- | :---- | :---- |
| Web Application | React 19, React Router 7, Vite 8, TanStack React Query 5, JavaScript | Browser SPA for guest, customer and admin workflows. Configured through `VITE_API_URL`; live API mode disables the mock plugin. Calls Backend for business data and never PostgreSQL directly; its only direct AI call is the product review-summary GET (VITE\_AI\_URL, http\://127.0.0.1:8001 locally). UI coverage remains feature-dependent. |
| Backend API | Java 25, Spring Boot 4.1.2, MVC, Security, JPA/Hibernate, JdbcClient/JdbcTemplate, Flyway, AWS SDK v2 | Domain-oriented modular monolith; authentication and session state, catalog/search and administration, profile, media, cart, voucher, checkout, COD and VNPay payment sessions, order lifecycle, points wallet, inventory, reviews, store settings, behavior, recommendation and chat gateway. Owns business consistency and authorization. |
| Database | PostgreSQL 17 | Relational storage for identity, catalog, carts, orders and payments, reservations, points ledger, voucher state, checkout request registry/receipts, payment sessions/holds/evidence/jobs, cancellation requests, image metadata, behavior, outbox and other business data. Backend owns migrations and SQL transactions. |
| AI Service | Python 3.12+, FastAPI, Uvicorn, HTTPX, Pydantic, scikit-learn, NumPy/SciPy | Protected personalized/similar recommendation inference over bounded Backend-provided candidates and a stateless shopping agent. Calls public Backend catalog tools and a configured LLM. No independent business database or persisted chat history. |
| Image Object Storage | LocalStack S3 with signed gateway locally; AWS S3 in production profile | Stores image bytes. Backend owns metadata, authorization, validation and presigning; browser can transfer images with issued URLs. The local gateway is deployment infrastructure, not a separate logical business container. |

4\. Relationships and ownership

| Direction | Implemented contract / transport | Important condition |
| :---- | :---- | :---- |
| Browser → Backend | REST JSON; Bearer JWT with current account/session state for protected operations; public catalog and chat are available without login. | Frontend's `dev:api` mode selects the real API; mock mode is not proof of backend integration. |
| Backend → PostgreSQL | JDBC/SQL; JPA, native queries and durable records. | No direct browser/AI SQL connection. |
| Backend → AI | `POST /internal/recommendations/personalized`, `/internal/recommendations/similar`; `X-Recommendation-Key`. | Shared service key and reachable AI URL required; Backend retains fallback ranking and hydrates identifiers. |
| Backend → AI | `POST /api/v1/chat` via `ChatAiClient`; optional Authorization forwarded, per-turn client history. | `POST /api/chat` is implemented in Backend and used by Frontend assistant client. Live LLM and network configuration still required. Backend rehydrates published product references. |
| AI → Backend | Public catalog GET endpoints via HTTPX. | Read-only tools, no payment/order mutations through the AI catalog tools. |
| Backend / Browser → Storage | AWS SDK signed S3 operations; presigned GET/PUT. | Local signed gateway enforces local S3 boundary; AWS S3 is alternative production configuration, not a simultaneous additional store. |
| Browser ↔ Google / Backend → Google | OAuth 2.0/OIDC, HTTPS. | Disabled by default locally; valid configuration required. |
| Backend → Email | SMTP (Mailpit locally; configured SMTP provider with STARTTLS in prod). | Mail sending/verification depends on settings. |
| Browser ↔ VNPay | Signed pay URL generated by Backend, payment page navigation and return redirect. | VNPay disabled by default in local profile; enabled credentials and reachable callback required. |
| VNPay → Backend | Signed server-to-server GET IPN; Backend verifies evidence. | Public endpoint, no customer JWT required. Return GET is read-only and cannot settle orders. |
| Backend → VNPay | Signed server transaction query via `VnpayClient`; scheduled reconciliation. | Payment evidence and jobs persist in PostgreSQL; no independent payment service or broker. |
| AI → LLM | OpenAI-compatible `/chat/completions` using HTTPX. | Configured base URL, API key and model; no specific provider hardcoded. |

COD creates an order immediately at checkout. VNPay admission creates a payment session first; validated settlement creates the order when fulfillment is possible or credits the wallet under the recovery rules. Points are internal ledger entries and not a third-party payment gateway. Admin cancellation of paid VNPay orders uses points credit; no independent return/refund service is represented.

## 5. PA4 → PA5 consistency changes

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

- Add VNPay external system, browser payment navigation, signed IPN and reconciliation path.  
- Replace “chat adapter pending” with the implemented Backend gateway and Frontend API client; do not claim a live integration without runtime evidence.  
- Include persistent checkout registry, payment sessions, evidence/jobs, cancellation requests and points ledger; distinguish logical components from independently executable containers.  
- Keep LocalStack and its signed gateway as deployment-specific alternatives to production AWS S3.  
- No Redis, message broker, standalone payment/inventory microservice or AI-owned database is implied by the reviewed configuration.  
- Level 1 System Context is maintained separately; its PA4 external-system list should subsequently add VNPay for complete cross-view consistency.

## 6. Source evidence

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

- [PA4 original container diagram](https://github.com/Adiff-git/docs-SWE/blob/8cd58ea8bbde9de4a1d0c3c6c5b794a6d05569dd/PA4/Container%20Diagram/Container-Diagram.md).  
- [Backend application configuration](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/resources/application.properties), [local profile](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/resources/application-local.properties), [production profile](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/resources/application-prod.properties).  
- [CheckoutController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/controller/CheckoutController.java), [VnpayIpnController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/payment/controller/VnpayIpnController.java), [PaymentReconciliationServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/payment/service/impl/PaymentReconciliationServiceImpl.java).  
- [ChatController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/chat/ChatController.java), [ChatAiClient](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/chat/ChatAiClient.java), [RecommendationService](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/recommendation/RecommendationService.java).  
- [Frontend package manifest](https://github.com/Adiff-git/Frontend-SWE/blob/85f9aaefcee820c2f15c5e08fa32edb8cec6d137/package.json), [Vite config](https://github.com/Adiff-git/Frontend-SWE/blob/85f9aaefcee820c2f15c5e08fa32edb8cec6d137/vite.config.js), [assistant API](https://github.com/Adiff-git/Frontend-SWE/blob/85f9aaefcee820c2f15c5e08fa32edb8cec6d137/src/features/assistant/assistantApi.js), [AI README](https://github.com/Adiff-git/AI-SWE/blob/703cb9fc2232348baa283ff1f1de2b9098809069/README.md).

**Verification status:** Source and configuration review completed against the baseline commits.
