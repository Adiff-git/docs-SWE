
# C4 Level 2 — Container Diagram
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

**Project:** Chạm Tech  

## Container diagram — Chạm Tech (C4 Level 2)
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart LR
    GUEST["Guest [Person]<br/>Browses the public storefront"]
    CUSTOMER["Customer [Person]<br/>Shops and manages personal orders"]
    ADMIN["Administrator [Person]<br/>Manages the store"]

    subgraph SYS["Chạm Tech — Software System"]
        direction TB
        WEB["Web Application [Container]<br/>React 19 / JavaScript / Vite<br/>Customer storefront and administration UI"]
        API["Backend API [Container]<br/>Java 25 / Spring Boot 4.1.2<br/>REST APIs, business rules and access control"]
        DB[("Database [Container]<br/>PostgreSQL 17<br/>Persists transactional and catalog data")]
        AI["AI Service [Container]<br/>Python 3.12+ / FastAPI<br/>Recommendation inference and shopping assistance"]
        STORE[("Image Object Storage [Container]<br/>S3-compatible storage<br/>Stores image binaries")]
    end

    GOOGLE["Google Identity [External System]<br/>OAuth 2.0 / OpenID Connect<br/>Federated authentication"]
    MAIL["Email Transport [External System]<br/>SMTP<br/>Delivers verification emails"]
    LLM["LLM Provider [External System]<br/>OpenAI-compatible Chat Completions API<br/>Generates responses and tool calls"]

    GUEST -->|"Browses products via web browser"| WEB
    CUSTOMER -->|"Shops and manages account via web browser"| WEB
    ADMIN -->|"Accesses store administration via web browser"| WEB

    WEB -->|"Calls business API contracts<br/>HTTP(S) / REST JSON"| API
    API -->|"Reads and writes business data<br/>JDBC / PostgreSQL protocol"| DB
    API -->|"Requests personalized or similar recommendations<br/>HTTP(S) / JSON; service key"| AI
    AI -->|"Reads published catalog data<br/>HTTP(S) / REST JSON"| API
    API -->|"Manages image objects and metadata at storage<br/>Signed S3 API over HTTP(S)"| STORE
    WEB -->|"Transfers images using issued URLs<br/>Presigned HTTP(S) GET / PUT; UI integration varies"| STORE

    API -->|"Exchanges and validates identity credentials<br/>HTTPS / OAuth 2.0 and OIDC; if enabled"| GOOGLE
    WEB -->|"Navigates browser to identity authorization<br/>HTTPS redirects; UI integration varies"| GOOGLE
    API -->|"Sends verification emails<br/>SMTP; STARTTLS in production; if enabled"| MAIL
    AI -->|"Requests chat completions and tool calls<br/>HTTP(S) / JSON; if configured"| LLM

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef app fill:#1769aa,color:#fff,stroke:#104b80
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    classDef ext fill:#64748b,color:#fff,stroke:#475569

    class GUEST,CUSTOMER,ADMIN person
    class WEB,API,AI app
    class DB,STORE data
    class GOOGLE,MAIL,LLM ext

    style SYS fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
```

### Diagram key
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Notation | Meaning |
|---|---|
| Dark-blue rectangle, `[Person]` | A human role interacting with the system. |
| Blue rectangle, `[Container]` | An independently executing application, including the browser-based single-page application. |
| Teal cylinder, `[Container]` | A logical persistent data store. |
| Gray rectangle, `[External System]` | A supporting service outside the Chạm Tech application boundary. |
| Dashed enclosing boundary | The scope of the Chạm Tech software system. |
| Solid, directed arrow | A request, dependency or interaction in the logical architecture. The arrow points from the initiating element toward its target; response traffic is implicit. Labels state the purpose and, for technical interactions, the protocol. |
| `if enabled`, `if configured`, `UI integration varies` | A conditional capability or an existing interface whose consumer integration is not necessarily complete. A solid arrow does not assert live deployment or end-to-end verification. |

No proposed chat-request relationship is represented as an implemented connection. Pending work is described separately below.

## Container responsibilities and technologies
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Container | Technology | Responsibilities and services | Communication |
|---|---|---|---|
| Web Application | React 19, JavaScript/JSX, Vite, React Router 7; TanStack React Query dependency | A browser-based single-page application (SPA) with customer storefront, account, shopping and administration routes. Provides the presentation layer; business rules remain in the backend. Some pages and integrations are still under development. | Intended business API consumer over HTTP(S)/REST JSON using Bearer access tokens for protected operations. Backend-issued presigned URLs support direct image transfers, and Google authentication uses browser navigation when enabled. UI wiring is feature-dependent. |
| Backend API | Java 25, Spring Boot 4.1.2, Spring MVC, Spring Security, Spring Data JPA/Hibernate, Flyway, AWS SDK for Java v2 | A domain-oriented modular monolith providing implemented APIs and business services for authentication/session management, users, addresses, catalog/search, wishlist, cart, checkout, orders, inventory, vouchers, reviews, media, behavior tracking and recommendations. Owns authorization, validation, database transactions, business consistency and signed URL generation. Controllers, services, repositories and scheduled workers are internal parts of this application, not independent containers. | Exposes REST JSON over HTTP(S); uses Bearer JWTs and current account/session state for protected endpoints. Accesses PostgreSQL through JDBC, storage through the signed S3 API, recommendation inference through HTTP(S)/JSON, Google Identity through OAuth 2.0/OIDC and email transport through SMTP when enabled. |
| Database | PostgreSQL 17 (development Compose); JDBC, JPA/Hibernate, native SQL, JdbcTemplate, Flyway on the backend | Stores accounts, permissions, addresses, authentication sessions, catalog, carts, orders, inventory reservations, vouchers, reviews, image metadata, behavior events, checkout receipts and verification-mail outbox records. The backend manages schema migrations, transactions and locking. | The backend reads and writes using JDBC and the PostgreSQL wire protocol over TCP. The web application and AI service do not access the database directly. |
| AI Service | Python 3.12+, FastAPI, Uvicorn, Pydantic, HTTPX | A separate application providing protected recommendation inference and a shopping-agent chat API. Personalized/similar inference ranks bounded backend-provided data. The shopping agent can query published products through read-only tools and generate responses through a configurable LLM adapter. It does not own transactional business data or persist conversation history. | Receives internal recommendation HTTP(S)/JSON requests authenticated with `X-Recommendation-Key`. Its shopping-agent tools call public backend catalog GET APIs through HTTPX. It calls an OpenAI-compatible LLM provider through HTTP(S)/JSON when configured. The chat endpoint is implemented on the AI side, but the backend-facing chat adapter and complete UI integration are pending. |
| Image Object Storage | S3-compatible storage: LocalStack S3 4.14.0 and Python signed gateway in the local Compose environment; AWS S3 in the production configuration | Stores image binaries separately from the relational database, including supported product, avatar and review images. The backend inspects, reads, copies and deletes objects and generates time-limited presigned GET/PUT URLs. | Backend uses the AWS SDK for Java v2 with signed S3 requests. The storage contract supports direct browser upload/download using issued URLs. Local Compose routes S3 operations through the development-only signed gateway over HTTP; production uses AWS S3 over HTTPS. |

## People and external systems
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Element | Responsibility and relationship |
|---|---|
| Guest | Browses published products through the web application without an authenticated customer session. |
| Customer | Uses the storefront for shopping and personal account functions; protected backend operations require appropriate authentication and authorization. |
| Administrator | Uses the administration interface for store-management functions. This role describes the system boundary and intended responsibility, not completion of every administrative workflow. |
| Google Identity | Provides federated authentication and account connection using Google OAuth 2.0/OpenID Connect. The browser navigates to the authorization endpoint and the backend handles provider interactions over HTTPS. The integration is disabled by default unless enabled and configured. |
| Email Transport | Receives verification messages sent by Spring Mail/JavaMailSender over SMTP. The local Compose implementation uses Mailpit 1.27.4 on port 1025; the production configuration supports an environment-configured SMTP provider with required STARTTLS. The transactional outbox and scheduled mail worker remain inside the backend application. |
| LLM Provider | Provides chat completion and tool-calling capabilities to the AI service through an OpenAI-compatible JSON API. The HTTPX adapter posts to `{LLM_BASE_URL}/chat/completions` using the configured API key and model. Provider identity is not hardcoded: `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL` and `LLM_TIMEOUT` control the integration. The adapter is implemented, but a particular live provider or model is not established by the reviewed source. HTTPS should be used for remote providers. |

## Communication and architecture notes
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

### Web application and backend
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The web application is designed to use the backend's REST JSON APIs, with the backend enforcing authorization and owning all business state. The Frontend-SWE README identifies the SPA architecture and the configurable `VITE_API_URL` backend base URL. Frontend main contains layouts, routes and UI foundations; feature implementation and integration are ongoing. The logical API relationship therefore does not certify that every page, protected request or image-transfer workflow is already connected to a live backend.

### Recommendation inference
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The backend exposes `GET /api/recommendations`, `GET /api/me/recommendations` and `GET /api/products/{productId}/similar`. General recommendations are computed in the backend.

For personalized and similar recommendations, the backend calls the AI service's `POST /internal/recommendations/personalized` and `POST /internal/recommendations/similar` endpoints as appropriate, using HTTP(S)/JSON and `X-Recommendation-Key`, a service credential distinct from customer JWTs.

The backend sends bounded candidate/context data, validates returned product identifiers, rehydrates current catalog records and uses fallback ranking when inference is unavailable or unsuitable. The AI service does not query PostgreSQL directly.

The backend/AI request contract and client are implemented; live service configuration and frontend consumption are separate verification concerns.

### Shopping-agent integration status
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

AI-SWE implements `POST /api/v1/chat`, which invokes the application-owned shopping agent. The agent may call the existing public backend catalog endpoints (`GET /api/products`, `GET /api/products/{id}`) through read-only tools and request chat completions from the configured LLM provider.

The AI endpoint accepts a message and optional caller-supplied history/session identifier; it does not persist or restore conversations.

The SWE-166 chat API contract specifies **Frontend → Backend API → AI Service** as the intended customer request path. The backend is responsible for customer authentication, authorization and permitted conversation context. The frontend must not call the internal AI service directly.

At the reviewed main-branch baseline, the frontend chat widget remains a preview and a corresponding backend chat adapter was not found. The AI-side endpoint and tool integrations are implemented, but customer-facing chatbot integration, cross-team rollout, service-access arrangements and history/data-policy decisions remain pending.

The existing Backend → AI arrow in the container diagram describes implemented recommendation inference only, not completed chatbot forwarding. The diagram intentionally omits a separate planned chat-forwarding arrow.

### Image storage across environments
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The diagram represents one logical image store. LocalStack S3 and AWS S3 are alternative implementations selected by environment; they are not two simultaneously required data stores.

| Environment | Storage implementation | Communication |
|---|---|---|
| Local Compose | LocalStack 4.14.0 with the Python `image-storage` signed S3 gateway | The backend uses the configured S3 service endpoint, and clients use a browser-accessible signing endpoint. The gateway forwards signed S3 requests to LocalStack over HTTP. The gateway is a development-only runtime process, not a separate production business service. |
| Production configuration | AWS S3 | The backend uses AWS SDK for Java v2 and standard S3 access. Clients transfer permitted objects using presigned HTTPS URLs. Configuration support does not establish that production infrastructure is running. |

The local gateway and environment-specific network topology belong in the deployment view. The logical storage boundary is kept stable across environments.

### Architectural boundaries
Performed by: Trịnh Văn Thành, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The backend remains a modular monolith, and the AI service is a separate application. The reviewed configuration does not introduce Redis, a message broker, or independent payment, inventory, voucher or order services.

The database and object store serve different persistence needs. OAuth/OIDC, SMTP and LLM interactions depend on their respective configuration; recommendation inference is protected by its own service key.

The architecture should be updated whenever a container, technology, responsibility or inter-container contract changes.
