
# C4 Level 3 — Backend Component Diagrams
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

**Project:** Chạm Tech

## Diagram Key
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The following notation applies to both component diagrams.

| Notation | Meaning |
|---|---|
| Blue rectangle, `[Component]` | A functional component within the Backend API container, with a defined responsibility and implementation interface. |
| Dark-blue rectangle, `[Container]` | Another application container interacting with the Backend API. |
| Teal cylinder, `[Container]` | A logical persistent data store. |
| Dashed enclosing boundary | The scope of the Backend API container. |
| Nested dashed boundary | A logical grouping of related components for architectural readability. It does not represent an independently deployable container. |
| Solid directed arrow | A dependency, request or interaction directed from the initiating element toward its target. |
| Java method call | In-process communication between backend components. |
| HTTP(S) / REST JSON | Communication between application containers. |
| JDBC / SQL | Communication between backend persistence components and PostgreSQL. |

Each component is identified by its responsibility, element type and implementation technology.

The diagrams use functional component names rather than exclusively using Java implementation class names. Corresponding interfaces and implementation classes are identified in the written descriptions.

Internal relationships represent Java dependencies or framework-mediated interactions unless another protocol is explicitly specified.

The arrows describe architectural relationships, not chronological execution sequences.

## 1. View 1 — Customer Checkout
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

### 1.1. Component Diagram
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart TD

    WEB["Web Application<br/>[Container: React / JavaScript]<br/>Consumes customer-facing checkout APIs"]

    DB[("Database<br/>[Container: PostgreSQL 17]<br/>Persists transactional business data")]

    subgraph API["Backend API — Container: Java 25 / Spring Boot 4.1.2"]

        direction TB

        SEC["Security and Authentication<br/>[Component: Spring Security / JWT]<br/>Authenticates and authorizes requests"]

        CTRL["Checkout API<br/>[Component: Spring MVC]<br/>Processes checkout requests and responses"]

        CHECK["Checkout Orchestrator<br/>[Component: Spring Service]<br/>Coordinates transactional checkout"]

        subgraph SUPPORT["Checkout Supporting Components"]

            VALID["Checkout Validation<br/>[Component: Java]<br/>Validates requests and item eligibility"]

            CALC["Checkout Calculation<br/>[Component: Java]<br/>Calculates line amounts and totals"]

            CONV["Checkout Receipt Mapping<br/>[Component: Java / Jackson]<br/>Maps and serializes checkout receipts"]

        end

        subgraph SERVICES["Domain Services"]

            SESSION["Authentication Session Service<br/>[Component: Spring Service]<br/>Provides current session state"]

            USER["User Service<br/>[Component: Spring Service]<br/>Provides account state and customer locking"]

            ADDRESS["Address Service<br/>[Component: Spring Service]<br/>Retrieves owned delivery-address snapshots"]

            CART["Cart Checkout Service<br/>[Component: Spring Service]<br/>Locks selected cart rows and consumes items"]

            CAT["Catalog Checkout Service<br/>[Component: Spring Service]<br/>Retrieves locked catalog and pricing states"]

            INV["Inventory Service<br/>[Component: Spring Service]<br/>Checks availability and reserves inventory"]

            VOU["Voucher Service<br/>[Component: Spring Service]<br/>Validates entitlements and records redemption"]

            ORD["Order Creation Service<br/>[Component: Spring Service]<br/>Creates orders and historical item snapshots"]

            PRICE["Variant Pricing Mapping<br/>[Component: Java]<br/>Converts prepared variant pricing results"]

        end

        subgraph PERSISTENCE["Domain Persistence Components"]

            SESSION_REPO["Authentication Session Persistence<br/>[Component: Spring Data JPA]<br/>Retrieves authentication sessions"]

            USER_REPO["User Persistence<br/>[Component: JPA / Native SQL]<br/>Reads and locks account records"]

            ADDRESS_REPO["Address Persistence<br/>[Component: Spring Data JPA]<br/>Retrieves owned address records"]

            CART_REPO["Cart Persistence<br/>[Component: JPA / Custom SQL]<br/>Reads and updates cart data"]

            CAT_REPO["Catalog Persistence<br/>[Component: JPA / Native SQL]<br/>Reads and locks catalog records"]

            INV_REPO["Inventory Persistence<br/>[Component: JPA / Custom SQL]<br/>Reads balances and persists reservations"]

            VOU_REPO["Voucher Persistence<br/>[Component: JPA / Native SQL]<br/>Reads entitlements and records voucher usage"]

            ORD_REPO["Order Persistence<br/>[Component: JPA / Custom SQL]<br/>Persists orders and order items"]

            RECEIPT_REPO["Checkout Receipt Persistence<br/>[Component: JPA / Native SQL]<br/>Manages idempotency and durable receipts"]

        end

        SEC -->|"Loads current account state and authorities"| USER

        SEC -->|"Validates authentication session state"| SESSION

        SEC -->|"Allows authorized requests to reach controller"| CTRL

        CTRL -->|"Passes authenticated owner, idempotency key and request"| CHECK

        CHECK -->|"Validates request, fingerprint and item eligibility"| VALID

        CHECK -->|"Calculates included line amounts and totals"| CALC

        CHECK -->|"Maps, encodes and decodes checkout receipts"| CONV

        CHECK -->|"Locks customer record"| USER

        CHECK -->|"Obtains owned delivery-address snapshot"| ADDRESS

        CHECK -->|"Locks cart and consumes included rows"| CART

        CHECK -->|"Locks and retrieves current catalog state"| CAT

        CHECK -->|"Checks availability and creates reservations"| INV

        CHECK -->|"Quotes and redeems selected voucher"| VOU

        CHECK -->|"Creates order and historical snapshots"| ORD

        CHECK -->|"Checks receipts, fences execution and stores result"| RECEIPT_REPO

        CAT -->|"Converts prepared variant prices"| PRICE

        SESSION -->|"Retrieves authentication session"| SESSION_REPO

        USER -->|"Reads account, authorities and customer locks"| USER_REPO

        ADDRESS -->|"Retrieves customer-owned address"| ADDRESS_REPO

        CART -->|"Reads, locks and updates cart records"| CART_REPO

        CAT -->|"Reads and locks product and variant records"| CAT_REPO

        INV -->|"Reads balances and persists inventory reservations"| INV_REPO

        VOU -->|"Reads and locks voucher records; records redemption"| VOU_REPO

        ORD -->|"Persists order and item snapshots"| ORD_REPO

    end

    WEB -->|"POST /api/me/cart/checkout<br/>HTTP(S) / REST JSON / Bearer JWT"| SEC

    SESSION_REPO -->|"Reads session data<br/>JDBC / SQL"| DB

    USER_REPO -->|"Reads and locks account data<br/>JDBC / SQL"| DB

    ADDRESS_REPO -->|"Reads address data<br/>JDBC / SQL"| DB

    CART_REPO -->|"Reads and modifies cart data<br/>JDBC / SQL"| DB

    CAT_REPO -->|"Reads and locks catalog data<br/>JDBC / SQL"| DB

    INV_REPO -->|"Reads balances and writes reservations<br/>JDBC / SQL"| DB

    VOU_REPO -->|"Reads and modifies voucher data<br/>JDBC / SQL"| DB

    ORD_REPO -->|"Inserts orders and order items<br/>JDBC / SQL"| DB

    RECEIPT_REPO -->|"Reads and writes receipts<br/>JDBC / SQL / advisory transaction lock"| DB

    classDef component fill:#1769aa,color:#fff,stroke:#104b80

    classDef container fill:#08427b,color:#fff,stroke:#052e56

    classDef data fill:#0f766e,color:#fff,stroke:#115e59

    class SEC,CTRL,CHECK,VALID,CALC,CONV component

    class SESSION,USER,ADDRESS,CART,CAT,INV,VOU,ORD,PRICE component

    class SESSION_REPO,USER_REPO,ADDRESS_REPO,CART_REPO,CAT_REPO,INV_REPO,VOU_REPO,ORD_REPO,RECEIPT_REPO component

    class WEB container

    class DB data

    style API fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4

    style SUPPORT fill:transparent,stroke:#94a3b8,stroke-dasharray:4 4

    style SERVICES fill:transparent,stroke:#94a3b8,stroke-dasharray:4 4

    style PERSISTENCE fill:transparent,stroke:#94a3b8,stroke-dasharray:4 4
```

### 1.2. API and Security Components
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Security and Authentication | Spring Security, OAuth2 Resource Server, JWT; `AuthSecurityConfiguration`, `CurrentStateJwtConverter`, `JwtClaimsValidator` | Authenticates Bearer JWTs and validates their claims. Obtains current account state and authorities through `UserService`, and authentication session state through `AuthSessionService`. Verifies session ownership, session validity and active account status. Requires the `MANAGE_CHECKOUT` authority before the request reaches the checkout controller. |
| Checkout API | Spring MVC, Jakarta Validation, Jackson; `CheckoutController`, `CheckoutRequestReader`, `CurrentUserIdProvider`, `SpringSecurityCurrentUserIdProvider` | Exposes `POST /api/me/cart/checkout`. Reads the `Idempotency-Key` header and checkout request body, obtains the authenticated customer identifier from the security context, and delegates execution to `CheckoutService`. Returns HTTP 201 with the checkout receipt and the corresponding order `Location`. |

The Security and Authentication component represents the framework-mediated authentication and authorization boundary.

The Checkout API obtains the current customer identity from the established Spring Security context rather than independently authenticating the request or trusting a customer identifier supplied by the client.

### 1.3. Checkout Orchestration and Supporting Components
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Checkout Orchestrator | Spring Service, Spring Transaction Management; `CheckoutService`, `CheckoutServiceImpl` | Coordinates the complete checkout operation within a READ COMMITTED database transaction. Checks existing receipts, establishes an idempotency fence, locks the customer, retrieves delivery-address and selected-cart information, obtains catalog and inventory state, validates item eligibility, calculates totals, applies voucher rules, creates the order, reserves stock, records voucher redemption, consumes included cart rows and persists a durable checkout receipt. |
| Checkout Validation | Java; `CheckoutValidator` | Validates the authenticated owner, checkout request and idempotency key. Generates request fingerprints and advisory-lock keys, checks matching receipt requests, determines catalog-based item eligibility and identifies insufficient-stock conditions. |
| Checkout Calculation | Java, `BigInteger`; `CheckoutCalculator` | Calculates effective unit amounts, line totals and merchandise totals for eligible cart rows. Validates monetary amounts and prevents invalid or unsupported totals from entering order creation. |
| Checkout Receipt Mapping | Java, Jackson; `CheckoutConverter` | Converts created order information into checkout receipt DTOs. Serializes successful receipts into durable JSON representations and deserializes existing receipt versions during idempotent replay. Validates that the newly encoded receipt can be decoded before successful persistence. |

Checkout validation, monetary calculation and receipt mapping are separate components because they have distinct responsibilities.

The Checkout Orchestrator coordinates these components through direct in-process calls.

### 1.4. Domain Services
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Authentication Session Service | Spring Service; `AuthSessionService`, `AuthSessionServiceImpl` | Retrieves authentication session information for JWT authentication. Provides the session record used to verify ownership, active state and expiration. Uses Authentication Session Persistence. Session creation, token rotation and session revocation are outside this checkout-focused view. |
| User Service | Spring Service, JPA locking; `UserService`, `UserServiceImpl` | Provides current account state and granted authorities to the authentication component. Locks the customer record when checkout requires serialized customer-level operations. Uses User Persistence. |
| Address Service | Spring Service; `AddressService`, `AddressServiceImpl` | Retrieves the delivery address using both its identifier and the authenticated customer identifier. Produces a checkout address snapshot containing recipient name, phone number and delivery address. Uses Address Persistence. |
| Cart Checkout Service | Spring Service; `CartCheckoutService`, `CartCheckoutServiceImpl` | Locks the customer's cart and retrieves selected rows, including the current voucher selection when applicable. Consumes only successfully included checkout rows and clears the redeemed voucher selection. Skipped and unselected rows remain in the cart. Uses Cart Persistence. |
| Catalog Checkout Service | Spring Service; `CatalogCheckoutService`, `CatalogCheckoutServiceImpl` | Retrieves the current product and variant states required by checkout, including publication status, product identity, SKU, options and effective pricing. Acquires product and variant locks in deterministic order, establishes a pricing instant and prepares catalog state for checkout. Uses Catalog Persistence and Variant Pricing Mapping. |
| Inventory Service | Spring Service, Spring Transaction Management; `InventoryService`, `InventoryServiceImpl` | Retrieves and locks current variant availability. Creates stock reservations for the successfully created order items. Uses Inventory Persistence for availability checks and reservation mutations. |
| Voucher Service | Spring Service, Spring Transaction Management; `VoucherService`, `VoucherServiceImpl` | Validates customer ownership and eligibility of the selected voucher entitlement. Locks relevant voucher definition, entitlement and usage records. Calculates the applicable discount, prepares a voucher snapshot and records redemption when the order has been created. Uses Voucher Persistence. |
| Order Creation Service | Spring Service; `OrderCreationService`, `OrderCreationServiceImpl` | Validates order creation commands and persists a new pending order together with historical order-item snapshots. Preserves delivery-address information, product and variant information, quantities, effective pricing, totals and voucher details. Uses Order Persistence. |
| Variant Pricing Mapping | Java; `VariantPricingConverter` | Converts prepared database pricing results into structured variant-pricing representations. Preserves effective pricing and applicable sale information used by catalog and checkout components. Does not independently select or modify database pricing rules. |

The domain services belong to the same Backend API application.

They are not remote microservices. Checkout coordinates them through Java service interfaces within the same application process.

### 1.5. Domain Persistence Components
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Authentication Session Persistence | Spring Data JPA; `AuthenticationSessionRepository` | Retrieves authentication session records from PostgreSQL using the corresponding session identifiers. |
| User Persistence | Spring Data JPA, Hibernate, native SQL; `UserRepository` | Retrieves account information and current authorities. Provides customer-level locking and transaction-local lock-timeout operations where required. |
| Address Persistence | Spring Data JPA; `AddressRepository` | Retrieves delivery-address records associated with the authenticated customer. Enforces ownership through repository query conditions. |
| Cart Persistence | Spring Data JPA, custom repository operations; `CartRepository`, `CartItemRepository`, `CartCheckoutRepository`, `CartCheckoutRepositoryImpl` | Locks owned cart records, retrieves selected items, conditionally deletes included cart rows and clears redeemed voucher selection. |
| Catalog Persistence | Spring Data JPA, Hibernate, native SQL; `ProductRepository`, `ProductVariantRepository`, `CatalogPricingRepository`, `CatalogPricingRepositoryImpl` | Retrieves current product and variant records, acquires ordered catalog locks and obtains prepared pricing results at the selected pricing instant. |
| Inventory Persistence | Spring Data repositories, custom SQL; `InventoryBalanceRepository`, `InventoryMutationRepository`, `InventoryMutationRepositoryImpl` | Retrieves and locks inventory balances, performs conditional reservation updates and inserts inventory reservation records. |
| Voucher Persistence | Spring Data repositories and native SQL; `VoucherRepository`, `VoucherEntitlementRepository`, `VoucherCustomerUsageRepository` | Retrieves and locks voucher definitions, customer-owned entitlements and customer usage state. Updates usage counters, consumes entitlements and records voucher redemptions. |
| Order Persistence | Spring Data JPA and custom SQL; `OrderRepository`, `OrderCreationRepository`, `OrderCreationRepositoryImpl` | Allocates order identifiers and persists pending orders and historical order-item snapshots through the order creation persistence operations. |
| Checkout Receipt Persistence | Spring Data JPA, PostgreSQL native SQL; `CheckoutReceiptRepository` | Retrieves completed checkout receipts by customer, operation and idempotency key. Establishes the advisory transaction lock, configures transaction-local lock timeout and persists the successful receipt, request fingerprint, order reference and serialized response. |

All persistence components communicate with the same PostgreSQL Database container through JDBC.

The Domain Persistence Components boundary is a visual grouping of separate domain-owned persistence responsibilities.

It is not a shared repository interface or an additional application service.

Each domain service accesses the persistence interfaces associated with its own responsibility. Checkout Receipt Persistence is accessed directly by the Checkout Orchestrator because receipt storage and idempotency belong to the checkout domain.

### 1.6. Customer Checkout Interaction
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The checkout workflow is initiated through:

`POST /api/me/cart/checkout`

The request contains a delivery-address identifier and an `Idempotency-Key` header.

The authenticated customer identity is obtained from the security context.

The checkout interaction proceeds as follows:

1. The Web Application submits the checkout request with a Bearer JWT and an idempotency key.

2. Security and Authentication validates the token claims, current account state, authentication session and required checkout authority.

3. The Checkout API extracts the authenticated customer identifier, idempotency key and request body.

4. The Checkout Orchestrator invokes Checkout Validation to validate the request.

5. Checkout Receipt Persistence checks whether a completed receipt already exists for the same customer, operation and idempotency key.

6. If a matching receipt exists, Checkout Validation verifies request compatibility and Checkout Receipt Mapping reconstructs the original response.

7. For a new checkout operation, Checkout Receipt Persistence attempts to acquire the PostgreSQL advisory transaction lock.

8. The orchestrator performs another receipt lookup. If a completed matching receipt is now available, it is replayed. If the lock could not be acquired and no completed receipt exists, the operation is rejected as still in progress.

9. User Service locks the customer record.

10. Address Service retrieves the customer-owned delivery-address snapshot.

11. Cart Checkout Service locks the cart and retrieves selected cart rows and the current voucher selection.

12. Catalog Checkout Service locks relevant product and variant records in deterministic order and retrieves their current states at a consistent pricing instant.

13. Checkout Validation identifies business-ineligible cart rows.

14. Inventory Service locks current availability for the remaining checkout candidates.

15. Checkout Validation excludes rows that do not have sufficient available stock.

16. If no eligible cart item remains, checkout is rejected.

17. Checkout Calculation determines the effective unit amounts, line totals and merchandise total.

18. If a voucher entitlement is selected, Voucher Service validates its ownership and eligibility, locks its usage state and calculates the discount.

19. Order Creation Service creates the pending order and historical order-item snapshots using the prepared address, catalog, pricing and voucher information.

20. Inventory Service creates the required stock reservations.

21. Voucher Service records redemption when applicable.

22. Cart Checkout Service consumes the successfully included cart rows and clears the redeemed voucher selection when applicable.

23. Checkout Receipt Mapping constructs and serializes the successful checkout response.

24. Checkout Receipt Persistence stores the durable receipt and its associated request fingerprint.

25. The checkout transaction commits, and the Checkout API returns HTTP 201 with the receipt and order location.

### 1.7. Transaction Management and Concurrency Control
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The Checkout Orchestrator defines the checkout transaction boundary through Spring declarative transaction management.

The checkout operation uses PostgreSQL READ COMMITTED isolation.

Participating domain services and persistence components execute the relevant database operations within the same checkout transaction.

The following successful business changes are atomic:

- Order creation.
- Order-item snapshot persistence.
- Inventory reservation.
- Voucher redemption.
- Included cart-row consumption.
- Redeemed voucher-selection clearing.
- Successful checkout receipt persistence.

An unexpected failure or transactional business conflict rolls back the checkout transaction, preventing a partially committed order workflow.

The architecture uses several concurrency-control mechanisms:

| Mechanism | Responsibility |
|---|---|
| PostgreSQL advisory transaction lock | Coordinates competing requests using the same checkout idempotency scope. |
| Customer-level locking | Serializes relevant operations involving the same customer. |
| Cart locking | Protects selected cart state during checkout. |
| Ordered product and variant locking | Protects catalog state and reduces inconsistent lock ordering. |
| Inventory balance locking | Prevents conflicting stock reservations and invalid availability calculations. |
| Voucher definition, usage and entitlement locking | Protects voucher limits and redemption consistency. |
| Conditional database mutations | Detects conflicting or unexpected database state during persistence operations. |
| Transaction-local lock timeout | Bounds applicable database lock-wait behavior. |

### 1.8. Idempotency and Partial Checkout
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

Checkout Receipt Persistence supports durable idempotent execution.

A completed checkout request with a matching customer, operation, idempotency key and compatible request returns the previously persisted result instead of creating another order.

Conflicting reuse of an idempotency key with a different request is rejected.

An operation that cannot acquire the advisory transaction lock and does not yet have a successful persisted receipt is treated as still in progress.

Business-ineligible cart rows may be excluded before order creation.

For example, a cart row may be skipped because the corresponding product or variant is no longer eligible or because current stock is insufficient.

Skipped and unselected rows remain in the cart.

An invalid selected voucher causes checkout to fail rather than silently proceeding without the expected discount.

If no eligible item remains, no order is created.

This partial-checkout behavior does not represent a partial database commit. All included items and their successful business-state changes remain part of a single atomic transaction.

The Backend API owns checkout authorization, pricing, inventory decisions and authoritative business-state changes.

The Web Application does not directly access PostgreSQL or independently execute authoritative checkout business logic.

## 2. View 2 — Product Catalog and Search
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

### 2.1. Component Diagram
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart TD

    WEB["Web Application<br/>[Container: React / JavaScript]<br/>Consumes product listing and detail APIs"]

    AI["AI Service<br/>[Container: Python / FastAPI]<br/>Retrieves published catalog information"]

    DB[("Database<br/>[Container: PostgreSQL 17]<br/>Stores catalog and inventory records")]

    subgraph API["Backend API — Container: Java 25 / Spring Boot 4.1.2"]

        direction TB

        SEC["Catalog Security<br/>[Component: Spring Security]<br/>Permits public catalog read requests"]

        CTRL["Product Catalog API<br/>[Component: Spring MVC]<br/>Exposes listing and detail endpoints"]

        SVC["Product Catalog Service<br/>[Component: Spring Service]<br/>Coordinates published catalog retrieval"]

        subgraph SEARCH["Search Processing Components"]

            PARSE["Search Parameter Parser<br/>[Component: Java / Jackson]<br/>Parses HTTP search parameters"]

            NORM["Search Normalization<br/>[Component: Java]<br/>Normalizes keywords and search tokens"]

            VALID["Search Criteria Validation<br/>[Component: Java / Jakarta Validation]<br/>Validates search constraints"]

        end

        subgraph PRESENTATION["Catalog Data Preparation Components"]

            CV["Catalog DTO Mapping<br/>[Component: Java]<br/>Maps prepared catalog data to response DTOs"]

            PRICE["Variant Pricing Mapping<br/>[Component: Java]<br/>Converts prepared pricing results"]

            OPT["Product Option Service<br/>[Component: Spring Service]<br/>Prepares variant option dimensions"]

        end

        INV["Inventory Service<br/>[Component: Spring Service]<br/>Supplies current variant availability"]

        subgraph IMAGE["Image URL Distribution Components"]

            ADAPTER["Product Image Storage Adapter<br/>[Component: Java / Spring]<br/>Adapts catalog image-signing requests"]

            RESOLVER["Image URL Resolver<br/>[Component: Spring Service]<br/>Applies the image distribution policy"]

            STORAGE["Object Storage Service<br/>[Component: Spring Service / AWS SDK v2]<br/>Prepares and signs image read URLs"]

        end

        subgraph PERSISTENCE["Domain Persistence Components"]

            CAT_REPO["Catalog Persistence<br/>[Component: JPA / EntityManager / SQL]<br/>Executes search and catalog queries"]

            INV_REPO["Inventory Persistence<br/>[Component: Spring Data Repository / SQL]<br/>Retrieves inventory balance information"]

        end

        SEC -->|"Allows public GET requests to reach controller"| CTRL

        CTRL -->|"Parses listing query parameters"| PARSE

        CTRL -->|"Normalizes keywords for search-mode reporting"| NORM

        CTRL -->|"Requests product listing or detail"| SVC

        PARSE -->|"Normalizes search keywords for relevance validation"| NORM

        PARSE -->|"Validates request DTO constraints"| VALID

        SVC -->|"Normalizes keywords when building search criteria"| NORM

        SVC -->|"Validates search request and business constraints"| VALID

        VALID -->|"Checks normalized keywords for relevance sorting"| NORM

        SVC -->|"Searches candidates and reads current catalog data"| CAT_REPO

        SVC -->|"Requests current variant availability"| INV

        INV -->|"Retrieves inventory balance records"| INV_REPO

        SVC -->|"Converts effective prices and price ranges"| PRICE

        SVC -->|"Prepares variant option dimensions"| OPT

        SVC -->|"Maps prepared data to listing and detail DTOs"| CV

        SVC -->|"Requests prepared image read signer"| ADAPTER

        ADAPTER -->|"Delegates image URL preparation"| RESOLVER

        RESOLVER -->|"Requests prepared download signer"| STORAGE

    end

    WEB -->|"GET /api/products or /api/products/{id}<br/>HTTP(S) / REST JSON"| SEC

    AI -->|"Read-only published catalog requests<br/>HTTP(S) / REST JSON"| SEC

    CAT_REPO -->|"Searches and retrieves catalog data<br/>JDBC / SQL"| DB

    INV_REPO -->|"Retrieves inventory balances<br/>JDBC / SQL"| DB

    classDef component fill:#1769aa,color:#fff,stroke:#104b80

    classDef container fill:#08427b,color:#fff,stroke:#052e56

    classDef data fill:#0f766e,color:#fff,stroke:#115e59

    class SEC,CTRL,SVC,PARSE,NORM,VALID component

    class CV,PRICE,OPT,INV component

    class ADAPTER,RESOLVER,STORAGE component

    class CAT_REPO,INV_REPO component

    class WEB,AI container

    class DB data

    style API fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4

    style SEARCH fill:transparent,stroke:#94a3b8,stroke-dasharray:4 4

    style PRESENTATION fill:transparent,stroke:#94a3b8,stroke-dasharray:4 4

    style IMAGE fill:transparent,stroke:#94a3b8,stroke-dasharray:4 4

    style PERSISTENCE fill:transparent,stroke:#94a3b8,stroke-dasharray:4 4
```

The diagram focuses on the backend components involved in public product listing and product-detail retrieval.

The direct browser-to-object-storage image transfer is described separately because it does not pass through the backend components shown in this view.

The Image Object Storage container and its complete inter-container relationships are represented in the C4 Level 2 Container Diagram.

### 2.2. API and Security Components
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Catalog Security | Spring Security; `CatalogSecurityConfiguration` | Defines the security boundary for product catalog routes. Allows public GET requests to `/api/products` and `/api/products/{id}` without requiring customer authentication. When Bearer credentials are supplied, the applicable authentication configuration uses the shared current-state JWT validation. |
| Product Catalog API | Spring MVC; `ProductCatalogController` | Exposes public product listing and product-detail endpoints. Validates product identifiers, parses listing request parameters through Search Parameter Parser, delegates catalog retrieval to `ProductCatalogService` and returns structured response DTOs. Uses Search Normalization when determining whether to expose the catalog search-mode response header. |

This focused view represents public catalog reads.

The shared account and authentication-session dependencies used when Bearer authentication is supplied are covered in the Customer Checkout component view and are not expanded again here.

### 2.3. Search Processing Components
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Search Parameter Parser | Java, Jackson, Jakarta Validation; `ProductSearchParameterParser` | Converts HTTP query parameters into a structured `ProductSearchRequest`. Validates supported parameter names, multiplicity, identifiers, pagination values, price ranges, sorting options and specification-filter structures. Uses Search Normalization when checking relevance-related constraints and applies request DTO validation. |
| Search Normalization | Java; `ProductSearchNormalizer` | Normalizes keyword input and produces search tokens used by catalog search. Used by the request parser, search validation, controller search-mode reporting and catalog service when constructing normalized search criteria. |
| Search Criteria Validation | Java, Jakarta Validation; `ProductSearchValidator`, request DTO constraints and Jakarta `Validator` | Validates search-request constraints before catalog query execution. The parser applies request DTO validation, while the catalog service performs additional validation, including search-specific business constraints. Relevance sorting is validated against normalized keyword content. |

The Search Parameter Parser and Search Criteria Validation components serve different responsibilities.

The parser processes transport-level HTTP parameters.

The catalog service accepts structured search requests and independently validates their applicable constraints before constructing persistence-level search criteria.

The Product Catalog Service does not call the HTTP Search Parameter Parser.

### 2.4. Catalog Service
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Product Catalog Service | Spring Service, Spring Transaction Management; `ProductCatalogService`, `ProductCatalogServiceImpl` | Coordinates published product listing and detail retrieval. Validates structured search requests, normalizes search keywords, establishes pricing instants, requests candidate pages and retrieves current product, variant and image information. Obtains inventory availability, prepares image URLs and delegates data preparation to pricing, option and DTO-mapping components. Applies publication checks and locking where necessary to protect catalog visibility during image signing. |

The Product Catalog Service is responsible for use-case coordination.

Search execution belongs to Catalog Persistence, while response mapping, option preparation and URL distribution are delegated to their corresponding components.

### 2.5. Catalog Data Preparation Components
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Catalog DTO Mapping | Java; `ProductCatalogConverter` | Converts fully prepared catalog data into public API response structures. Maps product summaries, listing items, product details, representative variant information, pricing results, availability, image URLs and option dimensions. Does not independently determine catalog eligibility or perform object-storage operations. |
| Variant Pricing Mapping | Java; `VariantPricingConverter` | Converts prepared pricing rows and listing candidate pricing into structured effective-price, sale-information and price-range representations. Preserves pricing information selected by the catalog queries and owning service workflow. |
| Product Option Service | Spring Service; `ProductOptionService`, `ProductOptionServiceImpl` | Prepares structured option dimensions and values from the available variant option data. Orders canonical option identities while preserving the corresponding display labels. Supports product-detail presentation and variant selection. |

The catalog service coordinates these components to prepare the API response.

The pricing mapper transforms prepared pricing results rather than independently defining all pricing and sale-selection rules.

Product option preparation is a separate responsibility from product DTO mapping and pricing conversion.

### 2.6. Inventory Component
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Inventory Service | Spring Service, Spring Transaction Management; `InventoryService`, `InventoryServiceImpl` | Supplies current inventory availability for representative variants in product listings and product variants in product-detail responses. Retrieves the required inventory balances through Inventory Persistence. The catalog-read interaction does not create inventory reservations or modify inventory balances. |

Inventory Service is the same internal domain component used by the Customer Checkout view.

The two views use different operations of that component:

| View | Inventory responsibility |
|---|---|
| Customer Checkout | Lock current availability and reserve inventory for accepted order items. |
| Product Catalog and Search | Retrieve current variant availability for display and product selection. |

### 2.7. Image URL Distribution Components
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Product Image Storage Adapter | Java, Spring; `ProductImageStorage`, `SharedProductImageStorage` | Provides the catalog-facing image-signing interface. Adapts catalog image URL requests to the shared `ImageUrlResolver` abstraction. Converts supporting storage failures into the appropriate catalog-level storage exception. |
| Image URL Resolver | Spring Service; `ImageUrlResolver`, `PresignedImageUrlResolver`, `PreparedImageUrls` | Encapsulates the image URL distribution policy. Requests a prepared download signer from `ObjectStorageService` using the configured download-URL lifetime. Resolves image object keys into time-limited read URLs. |
| Object Storage Service | Spring Service, AWS SDK for Java v2; `ObjectStorageService`, `ObjectStorageServiceImpl`, `PreparedDownloadSigner`, `S3Presigner` | Resolves the required AWS signing credentials and prepares a download-signing operation. Generates presigned S3-compatible GET URLs for valid object keys. The focused catalog-read operation performs URL signing without downloading the corresponding image objects. |

The internal image URL dependency chain is:

`ProductCatalogService`

→ `ProductImageStorage / SharedProductImageStorage`

→ `ImageUrlResolver / PresignedImageUrlResolver`

→ `ObjectStorageService / ObjectStorageServiceImpl`

→ AWS SDK `S3Presigner`

This architecture separates catalog-specific image access from the shared image distribution policy and storage implementation.

The catalog domain remains responsible for product publication and image eligibility.

The shared storage components remain responsible for URL generation and storage-specific behavior.

Other storage operations, including image upload, validation, promotion, copying and deletion, are outside this focused catalog-read view.

### 2.8. Domain Persistence Components
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Component | Technology and implementation | Responsibilities and relationships |
|---|---|---|
| Catalog Persistence | Spring Data JPA, Hibernate, EntityManager, native SQL; `ProductRepository`, `ProductSearchRepository`, `ProductSearchRepositoryImpl`, `ProductVariantRepository`, `CatalogPricingRepository`, `CatalogPricingRepositoryImpl`, `ProductImageRepository` | Executes published-product candidate queries, search, filtering, sorting, pagination and prepared pricing queries. Retrieves current product, category, brand, variant, specification and image information. Provides publication-state checks and product locks required by catalog image signing. |
| Inventory Persistence | Spring Data repositories, native SQL; `InventoryBalanceRepository` | Retrieves inventory balance information for requested variant identifiers. Supplies stock and reserved-quantity information required by the Inventory Service to calculate current availability. |

`ProductRepository` includes the custom `ProductSearchRepository` interface.

`ProductSearchRepositoryImpl` performs candidate-page queries using `EntityManager` and SQL.

`ProductVariantRepository` includes the custom `CatalogPricingRepository` interface, providing prepared variant-pricing queries.

The persistence components communicate with the same PostgreSQL Database container through JDBC.

The frontend and AI service do not directly access these components or the database.

### 2.9. Product Listing Interaction
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The Product Catalog API exposes the public endpoint:

`GET /api/products`

The product listing interaction proceeds as follows:

1. The Web Application or AI Service submits a product-listing request.

2. Catalog Security permits the public GET request.

3. The Product Catalog API delegates HTTP query-parameter parsing to Search Parameter Parser.

4. Search Parameter Parser validates the supported transport parameters and constructs a structured search request.

5. Product Catalog Service independently validates the structured request and normalizes its keyword input.

6. Product Catalog Service constructs persistence-level search criteria and establishes a consistent pricing instant for the candidate query.

7. Catalog Persistence executes the published-product candidate query with the applicable search conditions, filters, ordering, pagination and pricing information.

8. Product Catalog Service retrieves the current published product records and relevant primary-image metadata for the returned candidates.

9. When image signing is required, the service prepares the image read signer before acquiring the publication locks.

10. Catalog Persistence acquires the applicable ordered publication locks and revalidates publication state.

11. Product Image Storage Adapter delegates URL generation to Image URL Resolver and Object Storage Service.

12. Product Catalog Service excludes products that no longer satisfy the applicable publication rules and revalidates products without image locks where required.

13. Inventory Service retrieves current availability for the representative variants of the eligible products.

14. Variant Pricing Mapping converts the prepared effective-pricing and price-range information.

15. Catalog DTO Mapping prepares the product listing response objects.

16. Product Catalog Service returns the paginated response.

17. The Product Catalog API provides the applicable search-mode response header for non-empty normalized keyword searches and returns the result to the caller.

The supported public listing parameters include:

| Parameter | Purpose |
|---|---|
| `q` | Keyword-based product search. |
| `page` | Requested page index, starting from zero. |
| `size` | Requested number of results per page. |
| `categoryId` | Category filtering. |
| `brandId` | Brand filtering, including supported multiple-brand selections. |
| `minPrice` | Minimum price constraint. |
| `maxPrice` | Maximum price constraint. |
| `sort` | Supported result ordering. |
| `specFilters` | Structured technical specification filtering. |

Search conditions and pagination are coordinated by the catalog service and executed by the corresponding persistence queries.

The API does not expose arbitrary database queries to its consumers.

### 2.10. Product Detail Interaction
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The Product Catalog API also exposes:

`GET /api/products/{id}`

The product-detail interaction proceeds as follows:

1. The caller requests a product using its identifier.

2. Catalog Security permits the public GET request.

3. Product Catalog API validates the canonical product identifier and delegates the operation to Product Catalog Service.

4. Product Catalog Service retrieves the published product record and its ordered image gallery.

5. When the product has image records, the service prepares the read signer before acquiring the applicable publication lock.

6. Catalog Persistence verifies that the product remains published.

7. The image distribution components prepare time-limited read URLs for eligible product images.

8. Product Catalog Service establishes a pricing instant and retrieves prepared product-variant records, including pricing, options and specification information.

9. Variant Pricing Mapping converts the prepared variant pricing information.

10. Inventory Service retrieves current availability for the product's variants.

11. Product Option Service prepares structured option dimensions.

12. Product Catalog Service coordinates Catalog DTO Mapping to assemble the complete product-detail response.

13. Product Catalog API returns the structured response to the caller.

The product-detail response may include:

- Product identity and descriptive information.
- Category and brand information.
- Product variants and SKU information.
- Effective pricing and price ranges.
- Applicable sale information.
- Technical specifications.
- Current inventory availability.
- Variant option dimensions.
- Product image URLs.

Missing or non-published products are not returned as publicly accessible product details.

### 2.11. Search, Pricing and Publication Consistency
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

Product Catalog Service coordinates the retrieval of catalog data and its supporting presentation information.

Catalog Persistence performs the database operations required for search, filtering, sorting and pagination.

The service establishes a pricing instant for the corresponding prepared pricing queries.

The resulting effective-pricing information is passed to the pricing mapper and catalog DTO mapper.

Publication-state checks protect access to products that may become unavailable during catalog processing.

For image-bearing products, the catalog service prepares signing credentials before acquiring the relevant publication locks.

The image URL signing operation then uses the prepared signer while the applicable publication state is protected.

This avoids performing unnecessary image-object downloads during catalog retrieval.

Catalog listing and detail retrieval may use database transactions and publication locks even though their primary responsibility is reading and preparing product information.

These transactions should not be interpreted as exclusively read-only transactions when locking operations require a write-capable transaction.

### 2.12. Image URL Signing and Direct Retrieval
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

Product image metadata and object references are maintained in PostgreSQL.

Image binaries are stored separately in the Image Object Storage container.

During catalog retrieval, the backend resolves the appropriate image object keys and generates time-limited presigned GET URLs.

These URLs are included in the corresponding catalog response.

The browser can retrieve the image bytes directly from the Image Object Storage container using the issued URL.

The communication is therefore divided into two distinct interactions:

| Interaction | Responsibility | Protocol |
|---|---|---|
| Web Application to Backend API | Retrieves product information and signed image URLs. | HTTP(S) / REST JSON |
| Web Application to Image Object Storage | Retrieves authorized image bytes using the issued URLs. | Presigned HTTP(S) GET |

Generating a presigned URL does not itself require downloading the image from the S3 object-storage endpoint.

Credential resolution may involve supporting credential-provider operations, but the prepared image-signing operation does not perform an image-object download.

The focused backend component diagram therefore does not introduce an incorrect direct S3 download relationship from the Object Storage Service.

The direct browser-to-storage relationship belongs to the broader container view.

The storage implementation depends on the deployment environment:

- Local development uses LocalStack S3 and the development-only signed S3 gateway.
- Production configuration supports AWS S3.

Both implementations preserve the logical Image Object Storage boundary defined in the Level 2 Container Diagram.

### 2.13. AI Catalog Integration
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The AI Service uses the existing public Backend API catalog endpoints to retrieve published product information for its shopping-agent tools.

The implemented catalog integrations use:

- `GET /api/products`
- `GET /api/products/{id}`

Communication occurs through HTTP(S)/REST JSON.

The Backend API remains responsible for catalog visibility, search constraints, effective pricing, inventory availability and public response contracts.

The AI Service consumes permitted catalog information through the existing APIs rather than directly accessing PostgreSQL or duplicating authoritative backend business state.

This relationship describes the implemented AI-to-Backend catalog integration.

It does not imply that the complete customer-facing chatbot workflow has already been integrated.

The intended customer-facing chatbot request path remains:

**Web Application → Backend API → AI Service**

Customer-facing chatbot forwarding is outside the scope of this component view because its complete integration remains under development.

## 3. Architectural Characteristics
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

### 3.1. Domain-oriented Modular Monolith
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The Backend API is implemented as a domain-oriented modular monolith using Java 25 and Spring Boot 4.1.2.

The application organizes responsibilities into business domains, including authentication, users, addresses, catalog, cart, checkout, inventory, vouchers, orders and storage.

Controllers, services, repositories and supporting components execute within the same backend application process.

The two representative views demonstrate this architecture through:

- Cross-domain checkout orchestration.
- Domain-owned persistence.
- Shared inventory functionality.
- Catalog data retrieval and response preparation.
- Shared image URL distribution infrastructure.

The component boundaries represent internal architectural responsibilities rather than separately deployable microservices.

### 3.2. Layered Architecture
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The backend follows a layered organization within its business domains.

| Layer | Responsibility | Representative components |
|---|---|---|
| Security | Authentication, authorization and request-access control. | Security and Authentication, Catalog Security. |
| API / Controller | HTTP request processing, parameter extraction and response generation. | Checkout API, Product Catalog API. |
| Service | Business logic, transaction boundaries and use-case coordination. | Checkout Orchestrator, Product Catalog Service, Inventory Service, Voucher Service. |
| Supporting Components | Validation, calculations, normalization, mapping and infrastructure adaptation. | Checkout Validation, Checkout Calculation, Search Normalization, Variant Pricing Mapping, Image URL Resolver. |
| Persistence | Database queries, entity persistence, locking and conditional mutations. | Cart Persistence, Catalog Persistence, Inventory Persistence, Checkout Receipt Persistence. |

The primary application dependency direction is from API components to service components and from service components to their associated persistence components.

Services may also coordinate with other domain services and supporting components when required by a business workflow.

Framework-mediated security interactions are represented separately from ordinary Java service calls.

### 3.3. Component Responsibility and Encapsulation
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

Each depicted component represents a coherent architectural responsibility.

A component may contain an interface, its implementation and closely related supporting classes that collectively provide that responsibility.

Independent responsibilities are represented separately where the distinction is important to understanding the architecture.

For example:

| Component separation | Architectural purpose |
|---|---|
| User Service and Address Service | Separates account state and customer locking from owned delivery-address retrieval. |
| Checkout Validation, Calculation and Receipt Mapping | Separates eligibility rules, monetary calculations and response serialization. |
| Search Parameter Parser, Normalization and Criteria Validation | Separates transport processing, keyword preparation and search constraints. |
| Catalog DTO Mapping and Variant Pricing Mapping | Separates catalog response construction from prepared pricing conversion. |
| Product Image Storage Adapter, Image URL Resolver and Object Storage Service | Separates domain-specific image access, distribution policy and storage implementation. |
| Domain-specific persistence components | Preserves domain ownership and avoids introducing a misleading shared repository abstraction. |

Logical grouping boundaries organize these components visually.

They do not introduce additional C4 element types, runtime containers or shared service interfaces.

### 3.4. Cross-domain Communication
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The backend coordinates cross-domain operations through internal Java interfaces and service calls.

The checkout workflow demonstrates this approach by coordinating User Service, Address Service, Cart Checkout Service, Catalog Checkout Service, Inventory Service, Voucher Service and Order Creation Service.

The catalog workflow demonstrates reuse of Inventory Service and shared image distribution functionality.

These interactions execute within the same Backend API container.

They do not require HTTP communication, message brokers or independently deployed domain services.

### 3.5. Persistence and Transaction Boundaries
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

PostgreSQL is the authoritative persistent store for relational backend business data.

Spring Data JPA, Hibernate, custom repositories, EntityManager and native SQL provide the corresponding database access mechanisms.

Each persistence component is associated with its domain responsibility.

The database is shared by the backend domains, but the domain repository interfaces remain distinct.

Checkout demonstrates an atomic multi-domain transaction.

Catalog retrieval demonstrates search-oriented database access, batched retrieval, prepared pricing, inventory observation and publication-safe image signing.

The frontend and AI service communicate through the Backend API rather than accessing backend repositories or PostgreSQL directly.

### 3.6. Consistency with the C4 Level 2 Container Diagram
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

| Level 2 container | Representation in the backend component views |
|---|---|
| Web Application | Supporting container consuming checkout and catalog REST APIs. |
| Backend API | The single container whose internal components are expanded in both views. |
| Database | Supporting PostgreSQL container accessed by domain persistence components. |
| AI Service | Supporting container consuming the public catalog API in the catalog view. |
| Image Object Storage | Supporting storage container represented at Level 2; browser image retrieval and its relationship to backend-generated URLs are explained in the catalog view. |

Only the Backend API container is decomposed into components.

The Web Application, AI Service and Database are not expanded into their own internal components within these diagrams.

Other Level 2 external systems, including Google Identity, Email Transport and the LLM Provider, are not included because their interactions are outside the selected checkout and catalog workflows.

### 3.7. Scope and Maintenance
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The selected component views demonstrate important implemented backend architectural patterns without attempting to document every Java class, repository method or feature.

Other backend capabilities, including authentication lifecycle management, account management, wishlist, order administration, reviews, recommendation inference and media uploads, may be documented in additional component views when required.

Their omission from these representative views does not imply that they are missing or unimplemented.

Incomplete integrations must not be represented as completed end-to-end workflows.

The component diagrams should be maintained as implementation progresses whenever significant component responsibilities, interfaces, dependencies or architectural boundaries change.

Environment-specific infrastructure, Docker networking, runtime port mappings and physical deployment are described separately in the Deployment Diagram.
