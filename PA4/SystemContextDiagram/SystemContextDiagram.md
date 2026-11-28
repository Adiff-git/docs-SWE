# B - Software Architecture: System Context Diagram (20 points)
Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

**Project:** Chạm Tech — Single-vendor Electronics E-commerce Website
**Architecture model:** C4 Model, Level 1 (System Context)
**Scope:** PA1–PA4 requirements and the implementation evidence available on 27 November 2026.

## 1. System Overview and Scope
Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

Chạm Tech is a single-vendor web application for selling electronic devices and accessories. Its users can discover products, inspect technical specifications, compare alternatives, use a shopping cart, and manage the customer purchasing journey. The administrative interface supports store operations. A separate AI service supports recommendation inference and a catalog-grounded shopping assistant. Chạm Tech is the single software system at C4 Level 1; the frontend, backend, AI service, database and development storage are internal implementation details, not separate external systems.

The functional scope collected across PA1–PA4 includes account registration and sign-in, profiles and addresses, catalog browsing/search/filtering/comparison, wishlist, cart, checkout and orders, product reviews, product and inventory administration, promotions/vouchers, recommendations and a conversational assistant. Scope inclusion does NOT imply every feature is integrated and deployed end-to-end. Current implementation and integration limitations are stated in Section 5.

## 2. Technology Stack
Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

| Layer / responsibility | Technology verified or configured | Role in Chạm Tech |
| --- | --- | --- |
| Frontend | JavaScript, React 19, React DOM, React Router 7, TanStack React Query 5, Vite 8 | Browser-based single-page application for customer, account and admin workflows; navigation and REST API integration. |
| Backend | Java 25, Spring Boot 4.1.2, Spring Web MVC | Implements HTTP REST APIs and business rules for identity, catalog, customer, cart, checkout, orders, inventory and other commerce domains. |
| Authentication and authorization | Spring Security, JWT access/refresh session design, OAuth 2.0 client integration | Protects customer/admin resources. Google sign-in is implemented/configurable; the local demo configuration disables it unless explicitly enabled. |
| Data persistence | PostgreSQL 17, Spring Data JPA/Hibernate | Stores product, account and business records. Spring Flyway applies versioned database migrations. |
| Product media / object storage | AWS SDK for Java (S3 API), LocalStack S3 emulator (local) | Supports S3-compatible media storage and signed product-image URLs; LocalStack is a local development dependency, not a third-party production cloud integration. |
| Email | Spring Mail / SMTP; Mailpit in local Docker Compose | Supports configured identity/verification email flows. The local stack sends to Mailpit for inspection; Gmail or another SMTP provider requires runtime configuration. |
| AI service | Python 3.12, FastAPI, Uvicorn, Pydantic v2, pydantic-settings, HTTPX | Independent internal application providing protected recommendation inference, conversational-agent APIs and HTTP adapters to the Backend and an LLM. |
| Recommendation engine | scikit-learn, NumPy/SciPy | Ranks request-scoped candidate products using textual similarity and domain signals; does not own a second customer database. |
| LLM integration | Configurable OpenAI-compatible Chat Completions API through HTTPX | Enables conversational replies and typed tool calls when valid provider credentials/base URL/model are supplied; OpenAI is a possible configured provider, not a hard-coded dependency. |
| Local development and verification | Docker, Docker Compose, Maven, uv, pytest, Ruff, ESLint, Testcontainers, springdoc/OpenAPI | Reproducible local services, builds, API documentation and automated checks; not independent actors in the context diagram. |

The deployed architecture is not established by these files. The verified infrastructure is primarily local: a Docker Compose backend setup with PostgreSQL, LocalStack and Mailpit, alongside separately runnable frontend and AI applications. The technology list records what exists in source/configuration, not an assertion that a production environment is already operating.

## 3. C4 Model — Level 1 System Context Diagram
Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

The diagram contains one system of interest (Chạm Tech), three human actors and three configuration-dependent external services. It follows C4 Level 1 semantics and C4 person/system/external-system color conventions using Mermaid flowchart syntax for a readable left-to-right layout. Internal containers and data stores intentionally do not appear at this level. Dashed arrows indicate optional integrations enabled only by runtime configuration.

```mermaid
flowchart LR
    subgraph PEOPLE["PEOPLE"]
        direction TB
        guest["Guest<br/>[Person]<br/>Browses products"]
        customer["Customer<br/>[Person]<br/>Shops and tracks orders"]
        admin["Administrator<br/>[Person]<br/>Manages store operations"]
    end

    chamtech["Chạm Tech<br/>[Software System]<br/>Electronics e-commerce platform"]

    subgraph EXTERNAL["EXTERNAL SYSTEMS"]
        direction TB
        google["Google Identity<br/>[External System]<br/>Optional OAuth 2.0 sign-in"]
        email["SMTP Email Provider<br/>[External System]<br/>Configured account emails"]
        llm["LLM Provider<br/>[External System]<br/>Configured AI assistance"]
    end

    guest -->|Browse and compare| chamtech
    customer -->|Shop and track orders| chamtech
    admin -->|Manage store| chamtech

    chamtech -.->|OAuth 2.0| google
    chamtech -.->|SMTP / TLS| email
    chamtech -.->|HTTPS / JSON| llm

    classDef person fill:#08427B,color:#ffffff,stroke:#05315c,stroke-width:2px
    classDef system fill:#1168BD,color:#ffffff,stroke:#0b508f,stroke-width:3px
    classDef external fill:#6B7280,color:#ffffff,stroke:#4B5563,stroke-width:2px
    class guest,customer,admin person
    class chamtech system
    class google,email,llm external
    style PEOPLE fill:#f5f9ff,stroke:#bbd2eb,stroke-width:1px
    style EXTERNAL fill:#f9fafb,stroke:#d5d9df,stroke-width:1px
```

### 3.1 Human Actors
Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

**Guest:** Uses public product listing, search, filters, details and comparison to evaluate products. Guest access must not be interpreted as permission to perform private cart, order or admin operations.

**Customer:** Uses authenticated customer functions such as profile/address management, wishlist, cart, checkout/order history and reviews. The customer can also receive product recommendations and request AI assistance; purchase confirmation and payment remain controlled by the commerce application, not by the LLM.

**Administrator:** Operates the store through privileged interfaces: catalog and product management, inventory, order processing, account administration and applicable promotions/review moderation. Authorization is enforced by the backend, rather than by hiding frontend pages.

### 3.2 External Systems and Relationship Arrows
Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

**Google Identity:** The application's Spring Security OAuth 2.0 client delegates optional Google login to Google's identity service. Chạm Tech still owns local roles, application sessions and authorization decisions. The edge denotes authentication/redirect communication, not an external database.

**SMTP Email Provider:** The backend sends outbound identity/verification messages through an SMTP service when enabled and configured. The team may use Gmail, but the repository deliberately exposes generic SMTP settings. Mailpit captures emails in the local development environment and is an INTERNAL testing utility, so it is not represented as an external email provider in the Level 1 diagram.

**LLM Provider:** The internal FastAPI AI service contains an OpenAI-compatible HTTPX adapter. When its API URL, model and credentials are configured, it can request model text and structured tool calls. Catalog facts come from the Chạm Tech Backend; the model is not given direct access to PostgreSQL, S3 storage or unrestricted cart/order mutation. The external edge describes an implemented/configurable dependency, not proof of a successfully tested live provider call.

Solid arrows represent browser-to-system use; dashed arrows represent configuration-dependent integrations. The concise arrow labels identify the interaction purpose or protocol, with details given above. In local development, the browser-to-application and internal service connections may use HTTP on loopback; HTTPS/TLS is the intended secure transport for external provider connections. No network topology or deployment host is implied by this C4 Level 1 model.

## 4. Internal Boundary Clarification (for consistency with C4 Level 2)
Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

React/Vite Frontend, Java/Spring Boot Backend API, Python/FastAPI AI Service, PostgreSQL and LocalStack S3 belong INSIDE the Chạm Tech system boundary. The frontend communicates with backend REST endpoints. Backend controls authoritative data and authorization and can call the AI service's protected recommendation endpoints using an internal service key. The AI service performs request-local ranking and, for shopping assistance, retrieves catalog information through Backend HTTP APIs and calls a configured external LLM. Backend-to-PostgreSQL and Backend-to-S3 relationships should be shown in the Level 2 Container Diagram, not split into multiple independent Level 1 systems.

## 5. Verified Implementation Status and Explicit Exclusions
Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

- **Backend:** The `main` tree contains modules for authentication, users, catalog, cart, checkout, orders, inventory, review, vouchers, wishlist, behavior and recommendations. This establishes implemented backend domains, not complete UI-to-backend validation.
- **Frontend:** The `main` tree contains customer/admin routes, but several page flows remain placeholder interfaces (for example, the main-branch cart page). The `feature/search-and-browse` branch contains a fuller API client and browsing implementation. A feature branch is not assumed merged into `main`; do not claim all frontend flows are live.
- **AI recommendation:** Backend recommendation APIs and protected AI inference are present. Backend fallback behavior prevents an inference outage from being equivalent to a fully verified AI connection.
- **AI chat:** The AI `main` code registers a chat route that delegates to `ShoppingAgent`, but its README still describes this route as a placeholder. The frontend `main` chat widget explicitly says 'Preview only · Messaging is coming soon.' Therefore an end-to-end user chat flow and live LLM connection are NOT established by this inspection.
- **Google login / email:** OAuth2 and SMTP implementation/configuration are present. Local demo defaults have `GOOGLE_ENABLED=false` and `EMAIL_VERIFICATION_ENABLED=false` and use Mailpit; activation and an external Gmail SMTP send have not been independently verified here.
- **Payments and shipping:** The Vision discusses payment and delivery options, but this inspection did not establish an integrated external payment gateway or shipping/carrier API. Consequently neither is drawn as an actual dependency. In-app checkout/order processing does not prove external card/e-wallet processing.
- **Deployment:** Local Compose configuration is evidenced. No production hosting, externally deployed database, cloud object-store account or successful end-to-end rollout is inferred.


