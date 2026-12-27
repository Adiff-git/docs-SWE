# C4 Level 3 — Backend Component Diagrams (PA5 Final)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Architecture Model:** C4 Model, Level 3 (Component Diagram — `Backend-SWE` Container)  
**Codebase Baseline:** `Backend-SWE` `main` (`c2473bc`), `Frontend-SWE` `main` (`85f9aae`), `AI-SWE` `main` (`703cb9f`)  
**Last Updated:** December 27, 2026  
**Performed by:** Trịnh Văn Thành | **Reviewed by:** Nguyễn Hoàng Gia | **Edited by:** Trịnh Văn Thành

---

## 1. Scope and diagram key

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

Baseline: final [Backend-SWE `main` `c2473bc`](https://github.com/Adiff-git/Backend-SWE/commit/c2473bc6dcf7afa4382045685b1ca5b19a799cc9) (Frontend-SWE `85f9aae`, AI-SWE `703cb9f` for integration evidence). The Backend API is one Java 25 / Spring Boot 4.1.2 application. These focused C4 Level 3 views preserve the PA4 checkout and public catalog views, and add representative payment, administrative and order-management responsibilities from the PA5 functional groups. A final view documents the implemented recommendation/chat integration boundary.

- Blue boxes are components or explicitly named groupings of cooperating classes within the Backend API container. Grouping repositories in a diagram does not introduce a new shared repository or microservice.  
- Dark blue boxes are other application containers; teal cylinders are logical data stores; gray boxes are external systems.  
- Directed arrows represent in-process Java dependencies or framework-mediated requests unless labeled HTTP(S), JDBC or other protocols. These are architectural views, not sequence diagrams.  
- All SQL components use the same PostgreSQL database, and the browser and AI never access its repositories directly. Other domains and DTO/utilities are omitted where not needed for the selected use case.

## 2. View 1 — Customer checkout, COD and VNPay payment session (FG-05)

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart TD
    WEB["Web Application<br/>[Container: React]"]
    VN["VNPay<br/>[External System]"]
    DB[("PostgreSQL<br/>[Container]")]
    subgraph API["Backend API — Java 25 / Spring Boot 4.1.2"]
        SEC["Security / current identity<br/>[Component: Spring Security, JWT]"]
        CTRL["CheckoutController<br/>[Component: Spring MVC]"]
        CHECK["CheckoutServiceImpl<br/>[Component: transactional orchestration]"]
        VALID["CheckoutValidator / Calculator / Converter<br/>[Components: validation, pricing, receipt]"]
        USER["UserService / AddressService<br/>[Components: owner lock, address snapshot]"]
        CART["CartCheckoutService<br/>[Component: selected rows and consumption]"]
        CAT["CatalogCheckoutService<br/>[Component: locked catalog and pricing]"]
        INV["InventoryService<br/>[Component: availability and reservations]"]
        VOU["VoucherService<br/>[Component: quote and redemption]"]
        WALLET["PointWalletService<br/>[Component: ledger-backed points]"]
        ORD["OrderCreationService<br/>[Component: order and item snapshots]"]
        SETTINGS["StoreSettingsService / PaymentMethodCatalog<br/>[Components: shipping fee, active methods]"]
        PAY["CheckoutPaymentService<br/>[Component: session admission / settlement]"]
        CLIENT["VnpayClient<br/>[Component: signed URL / query / verification]"]
        REQ["CheckoutRequestRepository / CheckoutReceiptRepository<br/>[Components: idempotency registry and receipts]"]
        DOMAIN["Domain-owned persistence<br/>[Components: SQL / Spring Data JPA]"]
        PAYDB["PaymentSessionRepository / PaymentJobService<br/>[Components: session, holds and durable expiry job]"]
        SEC --> CTRL
        CTRL --> CHECK
        CTRL --> SETTINGS
        CTRL --> PAY
        CHECK --> VALID
        CHECK --> USER
        CHECK --> CART
        CHECK --> CAT
        CHECK --> INV
        CHECK --> VOU
        CHECK --> WALLET
        CHECK --> ORD
        CHECK --> SETTINGS
        CHECK --> REQ
        CHECK -->|"Admit / replay VNPay session"| PAY
        CHECK -->|"Check availability of VNPay"| CLIENT
        PAY -->|"Build signed pay URL"| CLIENT
        PAY --> WALLET
        PAY --> PAYDB
        PAY -->|"On successful resolution"| ORD
        PAY -->|"Convert holds to reservations"| INV
        PAY -->|"Redeem held voucher"| VOU
        PAY -->|"Consume bought items"| CART
        PAY -->|"Persist receipt"| REQ
        USER --> DOMAIN
        CART --> DOMAIN
        CAT --> DOMAIN
        INV --> DOMAIN
        VOU --> DOMAIN
        WALLET --> DOMAIN
        ORD --> DOMAIN
        SETTINGS --> DOMAIN
    end
    WEB -->|"GET /api/me/payment-methods; POST /api/me/cart/checkout<br/>Bearer JWT; Idempotency-Key on POST"| SEC
    WEB -.->|"Navigate using returned pay URL; HTTPS"| VN
    DOMAIN -->|"JDBC / SQL"| DB
    REQ -->|"SQL / advisory transaction lock"| DB
    PAYDB -->|"JDBC / SQL"| DB
    classDef component fill:#1769aa,color:#fff,stroke:#104b80
    classDef container fill:#08427b,color:#fff,stroke:#052e56
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    classDef external fill:#64748b,color:#fff,stroke:#475569
    class SEC,CTRL,CHECK,VALID,USER,CART,CAT,INV,VOU,WALLET,ORD,SETTINGS,PAY,CLIENT,REQ,DOMAIN,PAYDB component
    class WEB container
    class DB data
    class VN external
    style API fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
```

&nbsp;

| Component | Actual implementation and responsibility |
| :---- | :---- |
| Security / identity | `AuthSecurityConfiguration`, current-state JWT authorization, `CurrentUserIdProvider`. Protected checkout, available-method and payment-status routes require `MANAGE_CHECKOUT`. Customer identity comes from the security context, not a supplied owner ID. |
| Checkout API | `CheckoutController`, `CheckoutRequestReader`. Reads required idempotency key, address and payment method, optional note and points; delegates to `CheckoutService.place`. Returns 201 \+ order Location for COD receipt, 202 processing or 200 terminal for VNPay session \+ payment Location. |
| Checkout orchestrator | `CheckoutServiceImpl`; READ COMMITTED transaction. Checks existing registry claims and receipts, fences duplicate requests, locks owner/cart/catalog/inventory as applicable, selects eligible rows, quotes voucher and shipping fee, validates requested points and method. Calls `OrderCreationService` for COD or `CheckoutPaymentService.admit` for VNPay. |
| Supporting logic | `CheckoutValidator`, `CheckoutCalculator`, `CheckoutConverter`; request fingerprint, item/amount validation, monetary totals and serialized durable receipt. |
| Domain services | `UserService`, `AddressService`, `CartCheckoutService`, `CatalogCheckoutService`, `InventoryService`, `VoucherService`, `OrderCreationService`; internal Java calls for customer, owned delivery address, selected items, publication/variant/pricing, available stock, reservations and redemptions. |
| Settings / methods | `StoreSettingsService.getCurrentShippingFee` supplies current fee; `PaymentMethodCatalog` reads active methods via JDBC and gates VNPay on runtime configuration. |
| Points | `PointWalletServiceImpl` with `PointLedgerRepository`; spend/release/credit entries, checked balance. Wallet is not an external payment provider. |
| Registry / receipts | `CheckoutRequestRepository`, `CheckoutReceiptRepository`; request identity/fingerprint, one durable claim per operation key, receipt attachment and replay. PostgreSQL transaction advisory lock and transaction-local lock timeout protect concurrent execution. |
| Payment session | `CheckoutPaymentServiceImpl`, `PaymentSessionRepository`, `PaymentJobServiceImpl`; records durable session, quote, holds and expiry job, spends session points, returns signed VNPay URL, later resolves verified evidence. |
| Payment integration | `VnpayClient`, `VnpayProperties`; creates signed payment URL locally, verifies callback signatures and queries provider where enabled. Generating the URL is not proof of payment. |

### 2.1. Checkout boundary and outcomes

1. Validate the checkout request, active payment method, owner, owned delivery address, selected cart items and current catalog/stock. Skip ineligible rows according to checkout rules; reject when none remain. Unselected/skipped rows remain in the cart.  
2. Calculate payable amount from current effective pricing, selected voucher, configured shipping fee and requested points. Do not silently remove invalid voucher selection.  
3. COD: create order and snapshots, spend points, reserve stock, redeem voucher, consume included rows and persist receipt/registry atomically. Exact retry returns the original receipt.  
4. VNPay: create a durable payment session with quote, holds and expiry work; no order at initial admission. Exact retry returns the same session, even when its associated order has subsequently been created. Reject incompatible key reuse.  
5. Later verified evidence resolves the session. When fulfillment remains possible, create order, turn holds into business reservations/redemption, consume bought items and persist receipt; otherwise the implemented recovery rules release holds and/or credit wallet. See View 2\.

Checkout is not a separate microservice. The user-row and other domain locks, DB transaction, successful receipt and session records are part of the same Backend application. The initial VNPay session and its later settlement are separate transactions; the online transaction does not hold a database transaction open while a customer pays.

## 3. View 2 — Payment callback, status and durable reconciliation (FG-05)

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart TD
    WEB["Web Application<br/>[Container]"]
    VN["VNPay<br/>[External System]"]
    DB[("PostgreSQL<br/>[Container]")]
    subgraph API["Backend API — Payment components"]
        STATUS["CheckoutPaymentController<br/>[Component: owned status / receipt]"]
        CALLBACK["VnpayIpnController + CallbackRateLimitFilter<br/>[Components: signed callback and read-only return]"]
        EVID["VnpayEvidenceServiceImpl<br/>[Component: verify / persist evidence]"]
        PAY["CheckoutPaymentServiceImpl<br/>[Component: resolve / fulfill / recover]"]
        WORKER["PaymentJobWorker<br/>[Component: scheduled polling]"]
        RECON["PaymentReconciliationServiceImpl<br/>[Component: lease and retry due jobs]"]
        JOB["PaymentJobServiceImpl<br/>[Component: durable job lifecycle]"]
        VNC["VnpayClient<br/>[Component: signing / verification / query]"]
        PR["PaymentSessionRepository<br/>[Component: session / hold / evidence]"]
        JR["PaymentJobRepository<br/>[Component: leases and retries]"]
        DOMAIN["Checkout / order / cart / inventory / voucher / points<br/>[Components: result persistence and domain mutations]"]
        DOMAINDB["Domain-owned repositories<br/>[Components: JPA / JDBC]"]
        STATUS --> PAY
        CALLBACK --> EVID
        EVID --> VNC
        EVID --> PR
        EVID --> PAY
        EVID --> JOB
        PAY --> PR
        PAY --> JOB
        PAY --> DOMAIN
        WORKER --> RECON
        WORKER --> VNC
        RECON --> JOB
        RECON --> PR
        RECON --> PAY
        RECON --> EVID
        RECON --> VNC
        JOB --> JR
        DOMAIN --> DOMAINDB
    end
    WEB -->|"GET /api/me/checkout/payments/{paymentId}; Bearer JWT"| STATUS
    WEB -.->|"GET /api/payments/vnpay/return; signed return parameters"| CALLBACK
    VN -.->|"GET /api/payments/vnpay/ipn; signed parameters"| CALLBACK
    VNC -.->|"Signed query; HTTPS"| VN
    PR -->|"JDBC / SQL"| DB
    JR -->|"JDBC / SQL"| DB
    DOMAINDB -->|"JDBC / SQL"| DB
    classDef component fill:#1769aa,color:#fff,stroke:#104b80
    classDef container fill:#08427b,color:#fff,stroke:#052e56
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    classDef external fill:#64748b,color:#fff,stroke:#475569
    class STATUS,CALLBACK,EVID,PAY,WORKER,RECON,JOB,VNC,PR,JR,DOMAIN,DOMAINDB component
    class WEB container
    class DB data
    class VN external
    style API fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
```

&nbsp;

| Component | Actual responsibility |
| :---- | :---- |
| Payment status | `CheckoutPaymentController` reads the owner's payment session and optional settled receipt. Status polling is read-only. |
| Callback | `VnpayIpnController` exposes GET IPN and GET return. IPN replies with HTTP 200 and VNPay acknowledgement fields; signature/evidence matters, not browser navigation. Return verifies and reports status without state mutation. Security permits provider callback routes; callback rate-limiting is in-process. |
| Evidence | `VnpayEvidenceServiceImpl` verifies signed callback, matches transaction reference and persists evidence, resolves the session or schedules reconciliation. Query results are also stored as evidence. |
| Session resolution | `CheckoutPaymentServiceImpl` owns admission, status, replay and transactional resolution. Uses cart-then-session locking, active holds, evidence, points ledger and fulfillment rules. Captured payment may create an order or produce a wallet recovery credit if fulfillment cannot safely proceed; failure/expiry can release holds. |
| Job worker / service | `PaymentJobWorker` uses scheduled polling, enabled by configuration and skips processing when VNPay is unavailable. `PaymentJobServiceImpl` and `PaymentJobRepository` lease due work, retry and complete persisted jobs. There is no separate broker or worker deployment. |
| Reconciliation | `PaymentReconciliationServiceImpl` applies stored evidence, queries provider via `VnpayClient`, resolves sessions and schedules retries/final checks/follow-up. Durable state permits recovery after process restart. |
| Persistence | `PaymentSessionRepository` and `PaymentJobRepository` use JdbcClient; PostgreSQL migrations include checkout request registry, payment sessions, cancellation requests and order payments. |

## 4. View 3 — Product catalog and search (retained PA4 view)

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart TD
    WEB["Web Application<br/>[Container]"]
    AI["AI Service<br/>[Container]"]
    DB[("PostgreSQL<br/>[Container]")]
    subgraph API["Backend API — Public catalog components"]
        SEC["CatalogSecurityConfiguration<br/>[Component: public GET security]"]
        CTRL["ProductCatalogController<br/>[Component: Spring MVC]"]
        PARSE["ProductSearchParameterParser<br/>[Component: query parsing]"]
        NORM["ProductSearchNormalizer / ProductSearchValidator<br/>[Components: normalization and criteria validation]"]
        SVC["ProductCatalogServiceImpl<br/>[Component: public listing / detail / popularity]"]
        MAP["ProductCatalogConverter / VariantPricingConverter / ProductOptionService<br/>[Components: prepared response]"]
        INV["InventoryService<br/>[Component: current availability]"]
        IMAGE["ProductImageStorage / SharedProductImageStorage<br/>[Component: image URL adapter]"]
        RES["ImageUrlResolver / ObjectStorageService<br/>[Components: prepared S3 presigner]"]
        CR["ProductRepository / ProductSearchRepository / CatalogPricingRepository / ProductImageRepository<br/>[Components: catalog persistence]"]
        IR["InventoryBalanceRepository<br/>[Component: inventory persistence]"]
        SEC --> CTRL
        CTRL --> PARSE
        CTRL --> NORM
        CTRL --> SVC
        PARSE --> NORM
        SVC --> NORM
        SVC --> CR
        SVC --> MAP
        SVC --> INV
        SVC --> IMAGE
        IMAGE --> RES
        INV --> IR
    end
    WEB -->|"GET /api/products, /{id}, /popular; REST JSON"| SEC
    AI -->|"Read-only published catalog GET; REST JSON"| SEC
    CR -->|"JDBC / SQL"| DB
    IR -->|"JDBC / SQL"| DB
    classDef component fill:#1769aa,color:#fff,stroke:#104b80
    classDef container fill:#08427b,color:#fff,stroke:#052e56
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    class SEC,CTRL,PARSE,NORM,SVC,MAP,INV,IMAGE,RES,CR,IR component
    class WEB,AI container
    class DB data
    style API fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
```

&nbsp;

| Component | Implementation and responsibility |
| :---- | :---- |
| Public API / security | `ProductCatalogController`, `CatalogSecurityConfiguration`; public list/detail/popular GET, structured request parsing; list supports keyword, filtering, sorting and pagination. |
| Search processing | `ProductSearchParameterParser`, `ProductSearchNormalizer`, `ProductSearchValidator`; transport validation versus structured search criteria and normalized keywords. |
| Catalog service | `ProductCatalogServiceImpl`; published catalog candidate/query execution, current details and price preparation, availability and image signing. Coordinates the component responsibilities rather than independently executing all SQL. |
| Mapping | `ProductCatalogConverter`, `VariantPricingConverter`, `ProductOptionService`; maps prepared price ranges, option dimensions, availability and images to DTOs. |
| Persistence | `ProductRepository`, custom `ProductSearchRepository`, `ProductVariantRepository`, custom `CatalogPricingRepository`, `ProductImageRepository`; current catalog, effective pricing, product-publication checks. |
| Inventory | `InventoryServiceImpl`, `InventoryBalanceRepository`; read current available stock, not mutation during public listing. |
| Image distribution | `SharedProductImageStorage` delegates to shared `ImageUrlResolver` and `ObjectStorageService` for prepared time-limited S3 GET URLs. Signing does not download the objects; browser storage transfer is in Level 2\. |

## 5. View 4 — Product administration, media, inventory and sales (FG-06)

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart TD
    ADMIN["Web Application — Admin UI<br/>[Container]"]
    DB[("PostgreSQL<br/>[Container]")]
    S3[("Image Object Storage<br/>[Container]")]
    subgraph API["Backend API — Administrative components"]
        SEC["Spring Security<br/>[Component: admin authorization]"]
        PC["AdminProductController / AdminVariantController<br/>[Components: product, variant, specifications]"]
        TC["AdminCategoryController / AdminBrandController<br/>[Components: taxonomy]"]
        GC["AdminGalleryController<br/>[Component: gallery]"]
        MC["ImageUploadController<br/>[Component: upload / complete / download URL]"]
        IC["AdminInventoryReadController / AdminInventoryMutationController<br/>[Components: stock]"]
        SC["AdminSalesController<br/>[Component: overview / statistics / export]"]
        PS["AdminProductServiceImpl / AdminVariantServiceImpl<br/>[Components: aggregate lifecycle and versions]"]
        TS["AdminCategoryServiceImpl / AdminBrandServiceImpl<br/>[Components: taxonomy rules]"]
        GS["AdminGalleryServiceImpl<br/>[Component: attach / primary / reorder / remove]"]
        AG["CatalogAggregateMutation / CatalogAdminAggregateReader<br/>[Components: coordinated aggregate operations]"]
        MS["MediaService / ProductImageStorage / ObjectStorageService<br/>[Components: media and storage integration]"]
        IS["AdminInventoryReadService / AdminInventoryMutationService<br/>[Components: reads, replenishment, correction]"]
        TARGET["CatalogInventoryTargetService<br/>[Component: validate inventory targets]"]
        SS["AdminSalesService / AdminSalesStatisticsService<br/>[Components: sales projections]"]
        CATDB["Catalog repositories / CatalogMutationRepository<br/>[Components: aggregate and revisions]"]
        INVDB["AdminInventoryReadRepository / InventoryBalanceRepository / operation journal<br/>[Components: stock persistence]"]
        SALESDB["AdminSalesQueries / AdminSalesStatisticsQueries<br/>[Components: order-based reads]"]
        MEDIADB["Media persistence<br/>[Components: upload metadata]"]
        SEC --> PC
        SEC --> TC
        SEC --> GC
        SEC --> MC
        SEC --> IC
        SEC --> SC
        PC --> PS
        TC --> TS
        GC --> GS
        MC --> MS
        IC --> IS
        SC --> SS
        PS --> AG
        PS --> CATDB
        PS --> MS
        TS --> CATDB
        GS --> AG
        GS --> CATDB
        GS --> MS
        AG --> CATDB
        IS --> TARGET
        IS --> INVDB
        SS --> SALESDB
        MS --> MEDIADB
    end
    ADMIN -->|"Admin REST APIs; Bearer JWT"| SEC
    ADMIN -->|"Presigned PUT / GET"| S3
    MS -->|"Signed S3 operations"| S3
    CATDB -->|"JDBC / SQL"| DB
    TARGET -->|"JdbcClient / SQL"| DB
    INVDB -->|"JDBC / SQL"| DB
    SALESDB -->|"JDBC / SQL"| DB
    MEDIADB -->|"JDBC / SQL"| DB
    classDef component fill:#1769aa,color:#fff,stroke:#104b80
    classDef container fill:#08427b,color:#fff,stroke:#052e56
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    class SEC,PC,TC,GC,MC,IC,SC,PS,TS,GS,AG,MS,IS,TARGET,SS,CATDB,INVDB,SALESDB,MEDIADB component
    class ADMIN container
    class DB,S3 data
    style API fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
```

&nbsp;

Grouped arrows represent one or more class relationships, not a claim that every grouped class calls every target. Image upload requires authentication; product-specific administration requires applicable admin access.

| PA5 UC | Components and implemented REST responsibility |
| :---- | :---- |
| UC-030 | `AdminSalesController` → `AdminSalesService` / `AdminSalesStatisticsService` → query components; GET `/api/admin/sales/overview`, `/statistics`, `/statistics/export` (CSV). |
| UC-031 | `AdminProductController` → `AdminProductServiceImpl`; `/api/admin/catalog/products`: list/detail/create/patch, publish/unpublish/archive/restore actions, not hard deletion. |
| UC-032 / 033 | `AdminCategoryController` / `AdminBrandController` → corresponding services. Category and brand list/detail/create/patch/delete, with version and reference constraints. |
| UC-034 / 036 | `AdminVariantController` → `AdminVariantServiceImpl`; product variant subresource, create/patch/enable/disable and GET/PUT variant specifications. Specifications are variant data, not a separate standalone product specification management service. |
| UC-035 | `AdminGalleryController` → `AdminGalleryServiceImpl`: list/attach, PUT primary/order, remove. Shared `ImageUploadController` / `MediaService` supports upload slot, completion and download URL; gallery attachment uses validated media. |
| UC-037 | Inventory admin controllers → `AdminInventoryReadService` / `AdminInventoryMutationService`: GET list/detail/history; POST replenishments and corrections. Service checks catalog target, balance and operation journal; not arbitrary replacement of stock quantity. |
| UC-038 | No end-user/admin bulk import component included. The separate development bootstrap helper is not a public admin product-import API. Deferred. |

Product aggregate mutations use version/taxonomy revision checks and transaction coordination; inventory mutations use the inventory domain's transaction and journal. Authorization is handled by security and relevant services, not entrusted to the admin UI.

## 6. View 5 — Order management and paid cancellation (FG-07)

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart TD
    CUSTOMER["Web Application — Customer UI<br/>[Container]"]
    ADMIN["Web Application — Admin UI<br/>[Container]"]
    DB[("PostgreSQL<br/>[Container]")]
    subgraph API["Backend API — Order components"]
        SEC["AuthSecurityConfiguration<br/>[Component: customer / admin authorization]"]
        OC["OrderController<br/>[Component: own list / detail / cancellation]"]
        AC["AdminOrderController<br/>[Component: list / detail / status]"]
        CC["AdminCancellationRequestController<br/>[Component: queue / approve / reject]"]
        ORD["OrderServiceImpl / OrderReadService<br/>[Components: owned orders, timeline, COD cancellation]"]
        CAN["OrderCancellationServiceImpl<br/>[Component: VNPay request and approval / rejection]"]
        ADMIN_S["AdminOrderService<br/>[Component: validated admin transitions]"]
        COMP["OrderCompletionServiceImpl<br/>[Component: completion]"]
        CAT["CatalogOrderReadService<br/>[Component: current image access]"]
        INV["InventoryService<br/>[Component: release / fulfill reservations]"]
        WALLET["PointWalletService<br/>[Component: return / credit points]"]
        OR["OrderRepository / OrderItemRepository / OrderRead queries / OrderPaymentRepository<br/>[Components: order persistence]"]
        CR["OrderCancellationRequestRepository / AdminOrderQueries<br/>[Components: cancellation, transition audit]"]
        DR["Domain-owned inventory / points / catalog repositories<br/>[Components: persistence]"]
        SEC --> OC
        SEC --> AC
        SEC --> CC
        OC --> ORD
        OC --> CAN
        AC --> ADMIN_S
        CC --> CAN
        CAN --> ORD
        CAN --> OR
        CAN --> CR
        CAN --> INV
        CAN --> WALLET
        ORD --> CAT
        ORD --> OR
        ORD --> CR
        ORD --> INV
        ORD --> WALLET
        ADMIN_S --> ORD
        ADMIN_S --> CAN
        ADMIN_S --> COMP
        ADMIN_S --> OR
        ADMIN_S --> CR
        COMP --> OR
        COMP --> INV
        CAT --> DR
        INV --> DR
        WALLET --> DR
    end
    CUSTOMER -->|"GET /api/me/orders, /{orderId}; POST /{orderId}/cancel"| SEC
    ADMIN -->|"GET /api/admin/orders; PATCH /{orderId}/status; cancellation requests"| SEC
    OR -->|"JDBC / SQL"| DB
    CR -->|"JDBC / SQL"| DB
    DR -->|"JDBC / SQL"| DB
    classDef component fill:#1769aa,color:#fff,stroke:#104b80
    classDef container fill:#08427b,color:#fff,stroke:#052e56
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    class SEC,OC,AC,CC,ORD,CAN,ADMIN_S,COMP,CAT,INV,WALLET,OR,CR,DR component
    class CUSTOMER,ADMIN container
    class DB data
    style API fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
```

&nbsp;

Customer and admin UI nodes in this focused view are roles of the same Level 2 Web Application, not additional containers.

| Component | Actual implementation / responsibility |
| :---- | :---- |
| Customer order API | `OrderController`, `OrderRequestReader`; GET owned orders/list-detail, POST cancel. `MANAGE_ORDER` authority and owner-scoped reads. Status and timeline are included in order data, not a separate shipment-tracking system. |
| Order reads / COD cancellation | `OrderServiceImpl`, `OrderReadService`, `OrderTimelineAssembler`; historical item/address/payment data and timeline, COD cancellation where allowed, release inventory and restore spent points. |
| Cancellation orchestration | `OrderCancellationServiceImpl`: COD delegates to immediate cancellation; paid VNPay in CONFIRMED state can open a request. Admin approve/reject updates the request/audit and checks order eligibility. Approval cancels order, releases managed reservations and credits appropriate points/cash equivalent into the ledger; no original-method refund connector. |
| Admin order operations | `AdminOrderService`: query orders and details, validate status transitions, enforce open cancellation conflicts, dispatch COD or paid cancellation, confirm COD payment and delegate fulfillment/completion. |
| Completion | `OrderCompletionServiceImpl`: validates completion and resolves managed inventory reservations. |
| Persistence | `OrderRepository`, `OrderItemRepository`, `OrderPaymentRepository`, `OrderCancellationRequestRepository`, `AdminOrderQueries`; order status, historical items, payment, cancellation and transition audit. Inventory and wallet mutations use their respective domain-owned persistence. |

- UC-041 is the abstract cancellation use case with UC-062 immediate COD and UC-063 VNPay request specializations. UC-044 covers admin order processing including review of cancellation requests.  
- UC-042 independent customer returns are out of the final scope; UC-043 independent refund flow is superseded by the implemented points credit/cancellation and payment recovery rules.  
- No carrier-tracking, return-management or external refund microservice is asserted.

## 7. View 6 — Backend recommendation and shopping-assistant gateway

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart TD
    WEB["Web Application<br/>[Container]"]
    AI["AI Service<br/>[Container: FastAPI]"]
    DB[("PostgreSQL<br/>[Container]")]
    subgraph API["Backend API — AI integration components"]
        RC["RecommendationController<br/>[Component: recommendation APIs]"]
        CC["ChatController / ChatContract<br/>[Components: public chat, validation, 406 on unacceptable Accept, quickReplies passthrough]"]
        RS["RecommendationService<br/>[Component: rank / fallback]"]
        CS["ChatService<br/>[Component: stateless forwarding]"]
        RCLIENT["RecommendationAiClient<br/>[Component: internal inference HTTP client]"]
        CCLIENT["ChatAiClient<br/>[Component: AI chat HTTP client]"]
        STORE["RecommendationStore<br/>[Component: candidate/context queries]"]
        HYDRATE["RecommendationHydrator<br/>[Component: current published product data]"]
        CATALOG["Catalog repositories / ProductCatalogService / InventoryService / ProductImageStorage<br/>[Components: public product hydration dependencies]"]
        RC --> RS
        CC --> CS
        RS --> RCLIENT
        RS --> STORE
        RS --> HYDRATE
        CS --> CCLIENT
        CS --> HYDRATE
        HYDRATE --> CATALOG
    end
    WEB -->|"GET recommendation endpoints"| RC
    WEB -->|"POST /api/chat; optional Bearer"| CC
    RCLIENT -.->|"POST /internal/recommendations/...; X-Recommendation-Key"| AI
    CCLIENT -.->|"POST /api/v1/chat; HTTP JSON"| AI
    STORE -->|"SQL"| DB
    CATALOG -->|"Catalog / inventory SQL (View 3)"| DB
    classDef component fill:#1769aa,color:#fff,stroke:#104b80
    classDef container fill:#08427b,color:#fff,stroke:#052e56
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    class RC,CC,RS,CS,RCLIENT,CCLIENT,STORE,HYDRATE,CATALOG component
    class WEB,AI container
    class DB data
    style API fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
```

&nbsp;

`RecommendationService` retains responsibility for recommendation orchestration, bounded candidate data, current product hydration and fallback. `ChatController` accepts guest or authenticated requests, validates bounded history via `ChatContract` and delegates to `ChatService`; the client keeps history and session ID. The backend forwards to the AI endpoint and hydrates up to three currently published product cards. No chatbot conversation persistence is asserted. AI catalog reads and LLM interactions are represented in Level 2, not hidden inside the Backend API.

## 8. Main changes from PA4 and source traceability

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The previous checkout view represented every checkout as an immediate order with a single successful receipt. PA5 distinguishes COD and VNPay admission/settlement, durable registry and jobs, store shipping fee, points and cancellation rules. It retains the public catalog view while adding current admin product/stock/sales, order and AI gateway components.

The following source paths are pinned to the baseline; class groups can be inspected in their owning packages.

| Evidence | Implementation |
| :---- | :---- |
| PA4 original | [Backend Component Diagram](https://github.com/Adiff-git/docs-SWE/blob/8cd58ea8bbde9de4a1d0c3c6c5b794a6d05569dd/PA4/Component%20Diagram/Backend-Component-Diagram.md) |
| Authentication | [AuthSecurityConfiguration](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/auth/config/AuthSecurityConfiguration.java) |
| Checkout | [CheckoutController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/controller/CheckoutController.java), [CheckoutServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/service/impl/CheckoutServiceImpl.java) |
| VNPay session and callback | [CheckoutPaymentServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/payment/service/impl/CheckoutPaymentServiceImpl.java), [VnpayIpnController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/payment/controller/VnpayIpnController.java), [VnpayEvidenceServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/payment/service/impl/VnpayEvidenceServiceImpl.java) |
| Durable jobs / points | [PaymentJobWorker](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/payment/service/impl/PaymentJobWorker.java), [PaymentReconciliationServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/payment/service/impl/PaymentReconciliationServiceImpl.java), [PointWalletServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/points/service/impl/PointWalletServiceImpl.java) |
| Public catalog | [ProductCatalogController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/catalog/controller/ProductCatalogController.java), [ProductCatalogServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/catalog/service/ProductCatalogServiceImpl.java) |
| Catalog administration | [AdminProductServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/catalog/service/AdminProductServiceImpl.java), [AdminVariantController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/catalog/controller/admin/AdminVariantController.java), [AdminGalleryServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/catalog/service/AdminGalleryServiceImpl.java) |
| Stock and sales | [AdminInventoryMutationService](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/inventory/service/AdminInventoryMutationService.java), [AdminInventoryReadService](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/inventory/service/AdminInventoryReadService.java), [AdminSalesController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/order/controller/admin/AdminSalesController.java) |
| Order lifecycle | [OrderController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/order/controller/OrderController.java), [OrderCancellationServiceImpl](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/order/service/impl/OrderCancellationServiceImpl.java), [AdminOrderService](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/order/service/impl/AdminOrderService.java) |
| AI gateway | [RecommendationService](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/recommendation/RecommendationService.java), [ChatController](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/chat/ChatController.java), [ChatService](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/chat/ChatService.java) |

**Verification status:** Focused code review completed against the baseline commits. This is not an exhaustive class diagram.
