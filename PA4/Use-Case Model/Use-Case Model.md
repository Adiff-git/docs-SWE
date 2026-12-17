# Chạm Tech Use Case Model

Performed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền, Nguyễn Công Kiên

## Actors and notation

Performed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

| Actor | Role |
| --- | --- |
| Guest | Browses public content and starts registration or sign-in. A returning user who is signed out uses the Guest entry point. |
| Customer | Uses public catalog functions and authenticated features (`ROLE_USER`) for their own account, cart, orders, reviews, and chat. |
| Administrator | Manages the store through `ROLE_ADMIN`-protected functions after authenticating via the shared login flow (`/login`). |
| Catalog Visitor | Abstract actor that shares public catalog behavior between Guest and Customer. |
| Email Service | Delivers verification and recovery messages (Mailpit SMTP in local environment). |
| Google Identity Provider | Supports Google OAuth 2.0 / OIDC sign-in and account linking. |
| Payment Provider | Supports online payments (VNPay Sandbox) and confirms payment callbacks. |

The system boundary contains frontend, backend, and shopping-agent behavior. Actor associations use solid lines. Generalization points from the specialized actor to the shared actor. `«include»` points to behavior required for a successful base flow. `«extend»` points from conditional behavior to its base use case. A node marked `reference` repeats a use case from another group to show a relationship.

`[Optional]` denotes specification priority. `[Deferred]` denotes delivery status. Neither label establishes implementation. Frontend evidence is summarized under each diagram.

## FG-01 — Authentication

Performed by: Phan Thị Thanh Huyền, Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    guest["Guest"]
    customer["Customer"]
    admin["Administrator"]
    email["Email Service"]
    google["Google Identity Provider"]

    subgraph system["Chạm Tech — Authentication"]
        uc001(["UC-001 Register Account"])
        uc002(["UC-002 Login"])
        uc003(["UC-003 Logout"])
        uc004(["UC-004 Verify Email"])
        uc005(["UC-005 Reset Password"])
        uc006(["UC-006 Change Password"])
        uc007(["UC-007 Login with Google [Optional]"])
    end

    guest --- uc001
    guest --- uc002
    guest --- uc004
    guest --- uc005
    guest --- uc007
    customer --- uc003
    customer --- uc004
    customer --- uc005
    customer --- uc006
    admin --- uc002
    admin --- uc003
    email --- uc004
    email --- uc005
    google --- uc007
    uc001 -.->|"«include» for email registration"| uc004
```

Verification via 6-digit OTP is mandatory to complete the email registration flow (`UC-001` → `UC-004`). Signed-in Customers can also initiate email verification for an unverified email or email change (`EMAIL_CHANGE`) from `AccountSecurity` (`/profile/info`), and can link Google (`CONNECT_GOOGLE`) or set an initial local password (`INITIAL_PASSWORD`) after fresh reauthentication. Password reset (`/forgot-password`, `/reset-password`) is accessible without `GuestRoute` restriction and revokes all active sessions upon completion for any active account with an email. Both Customer (`ROLE_USER`) and Administrator (`ROLE_ADMIN`) authenticate through the shared `/login` entry point (`POST /api/auth/login`).

**Implementation evidence (Frontend & Backend).** All seven FG-01 use cases (`UC-001`–`UC-007`) are API-wired across `Frontend-SWE` and `Backend-SWE`. Registration and 6-digit OTP verification use `AuthController`, `RegistrationVerificationController`, `EmailVerificationController`, `SignupPage`, `SignupVerifyPage`, and `AccountSecurity`. Login, JWT + rotating refresh session management, and logout use `AuthController`, `AuthProvider`, `useAuthForm`, and `LogoutConfirmationProvider`. Because pure `ROLE_ADMIN` accounts do not carry `MANAGE_USER_PROFILE`, `GET /api/me` returns `403`, which `useAuthForm`, `GuestRoute`, `ProtectedRoute`, `Header`, and `GoogleCallbackPage` detect (`403 && isLiveAdminEnabled()`) to route administrators to `/admin`, where `LiveAdminWorkspace` verifies `ROLE_ADMIN` via `GET /api/admin/catalog/products?page=0&size=1`. Password recovery (`UC-005`) is fully implemented in `PasswordResetController`, `ForgotPasswordScreen`, and `ResetPasswordScreen`. Google OAuth 2.0 / OIDC with PKCE (`UC-007`) is implemented in `GoogleLoginController`, `GoogleAttemptController`, `GoogleConnectionController`, `GoogleCallbackPage`, and `googleFlow.js` (active when `security.identity.enabled=true`). Note: `PUT /api/auth/password` permits any authenticated user in Backend, while the Frontend `AccountSecurity` UI sits under `/profile/info` (Customer scope).

## FG-02 — Profile Management

Performed by: Phan Thị Thanh Huyền, Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    customer["Customer"]

    subgraph system["Chạm Tech — Profile Management"]
        uc009(["UC-009 Manage Profile"])
        uc010(["UC-010 Manage Shipping Addresses"])
        uc011(["UC-011 Delete Account [Optional]"])
    end

    customer --- uc009
    customer --- uc010
    customer --- uc011
```

**Implementation evidence (Frontend & Backend).** `UC-009` (profile update and presigned S3 avatar upload via `UserController`, `ImageUploadController`, `ProfileInfoPage`) and `UC-010` (shipping address CRUD and default assignment via `AddressController`, `AddressesPage`) are fully API-wired. `UC-011` is implemented as soft-delete account deactivation (`POST /api/auth/account/deactivate` in `AuthController` and the deactivation dialog in `AccountSecurity.jsx`): it requires the current local password (Google-only accounts must first set an initial password), revokes all sessions, sets `AccountStatus.INACTIVE` (recoverable by password sign-in before scheduled purge), and explicitly rejects `ROLE_ADMIN` with `403 ADMIN_CANNOT_DEACTIVATE`.

## FG-03 — Search and Browse

Performed by: Nguyễn Công Kiên, Nguyễn Hoàng Gia | Reviewed by: Phan Thị Thanh Huyền | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    guest["Guest"]
    customer["Customer"]
    visitor["Catalog Visitor (abstract)"]

    subgraph system["Chạm Tech — Search and Browse"]
        uc012(["UC-012 Browse Product Catalog"])
        uc013(["UC-013 Search Products"])
        uc014(["UC-014 Filter & Sort Products"])
        uc015(["UC-015 View Product Details"])
        uc016(["UC-016 Compare Products"])
        uc017(["UC-017 View Product Promotions [Optional]"])
        uc018(["UC-018 View Recently Viewed Products [Optional]"])
        uc019(["UC-019 View Homepage Recommendations"])
        uc022(["UC-022 Manage Wishlist [Optional]"])
    end

    guest -->|"Generalization"| visitor
    customer -->|"Generalization"| visitor
    visitor --- uc012
    visitor --- uc013
    visitor --- uc015
    visitor --- uc016
    visitor --- uc017
    visitor --- uc019
    customer --- uc018
    customer --- uc022
    uc014 -.->|"«extend» when filters or sort are selected"| uc012
    uc014 -.->|"«extend» when filters or sort are selected"| uc013
```

UC-019 covers public homepage recommendations. The PA3 specification lists Customer and the inspected homepage exposes these recommendations to Guest as well. UC-017 is available from several catalog surfaces in the specification. The UC-014 relationship with UC-013 represents the intended search-results flow.

**Implementation evidence.** Listing, detail, and homepage recommendations make API requests. Keyword search and filtering are partial. Comparison, recently viewed history, and wishlist UI were absent from the inspected frontend branches. Backend-SWE exposes wishlist operations. [Wishlist controller](https://github.com/Adiff-git/Backend-SWE/blob/c96d98b/demo/src/main/java/com/example/demo/wishlist/controller/WishlistController.java)

## FG-04 — Shopping Cart

Performed by: Nguyễn Công Kiên, Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    customer["Customer"]

    subgraph system["Chạm Tech — Shopping Cart"]
        uc023(["UC-023 Manage Shopping Cart"])
    end

    customer --- uc023
```

UC-024 retains its FG-04 identifier in the specifications and appears in the checkout diagram at its extension point.

**Implementation evidence.** The cart route is a placeholder and the storefront add-to-cart controls use preview behavior. Backend-SWE exposes cart retrieval, item updates, and selection. [Cart controller](https://github.com/Adiff-git/Backend-SWE/blob/c96d98b/demo/src/main/java/com/example/demo/cart/controller/CartController.java)

## FG-05 — Checkout & Payment

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    customer["Customer"]
    paymentProvider["Payment Provider"]

    subgraph system["Chạm Tech — Checkout & Payment"]
        uc024(["UC-024 Apply Discount Code [Optional]"])
        uc025(["UC-025 Checkout"])
        uc026(["UC-026 Place Order"])
        uc027(["UC-027 Make Payment"])
        uc028(["UC-028 View Payment Status"])
    end

    customer --- uc025
    customer --- uc027
    customer --- uc028
    paymentProvider ---|"If online payment is enabled"| uc027
    uc024 -.->|"«extend» when a voucher is entered at order review"| uc025
    uc025 -.->|"«include» on successful checkout"| uc026
```

The Customer explicitly confirms checkout before UC-026 creates the order. For cash on delivery (COD), the order starts unpaid and collection occurs after placement. UC-028 reads the recorded payment state from confirmation or My Orders. An authorized collection confirmation must follow the agreed backend contract. The available specification leaves the confirmation actor and interface open.

**Frontend evidence.** Checkout is a placeholder. Order previews display payment labels. Voucher application, payment execution, and gateway integration remain unverified in the frontend.

## FG-06 — Product Management

Performed by: Lê Đức Thịnh, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    admin["Administrator"]

    subgraph system["Chạm Tech — Product Management"]
        uc030(["UC-030 View Product Sales Overview"])
        uc031(["UC-031 Manage Products"])
        uc032(["UC-032 Manage Product Categories"])
        uc033(["UC-033 Manage Product Brands"])
        uc034(["UC-034 Manage Product Variants & Prices"])
        uc035(["UC-035 Manage Product Images"])
        uc036(["UC-036 Manage Product Specifications"])
        uc037(["UC-037 Manage Product Stock"])
        uc038(["UC-038 Import Product Data [Optional] [Deferred]"])
    end

    admin --- uc030
    admin --- uc031
    admin --- uc032
    admin --- uc033
    admin --- uc037
    admin --- uc038
    uc034 -.->|"«extend» when editing variants or prices"| uc031
    uc035 -.->|"«extend» when editing images"| uc031
    uc036 -.->|"«extend» when editing specifications"| uc034
```

**Implementation evidence (Frontend & Backend).** `UC-030` through `UC-037` are all live API-wired and `ROLE_ADMIN`-protected in `CatalogSecurityConfiguration`: `UC-030` (`AdminSalesController` `/api/admin/sales/overview`, `LiveProductOverviewScreen`), `UC-031` (`AdminProductController`, `LiveProductsScreen`, `LiveProductEditor`), `UC-032` (`AdminCategoryController`, `LiveTaxonomyScreen`), `UC-033` (`AdminBrandController`, `LiveTaxonomyScreen`), `UC-034` & `UC-036` (`AdminVariantController`, `LiveVariantPanel` — typed `schema_version: 1` technical specifications are edited per variant inside the product editor), `UC-035` (`AdminGalleryController`, `ProductImageController`, `LiveGalleryPanel`), and `UC-037` (`AdminInventoryReadController`, `AdminInventoryMutationController`, `LiveInventoryScreen`, `LiveStockDialog`). `UC-038 Import Product Data` remains unimplemented on the live Backend (`/admin/products/import` renders `LivePendingScreen`, with `ImportScreen.jsx` available only in DEV mock mode).

## FG-07 — Order Management

Performed by: Trịnh Văn Thành, Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    customer["Customer"]
    admin["Administrator"]

    subgraph system["Chạm Tech — Order Management"]
        uc039(["UC-039 View Order History & Details"])
        uc040(["UC-040 Track Order Status"])
        uc041(["UC-041 Cancel Order"])
        uc042(["UC-042 Request Return [Optional]"])
        uc043(["UC-043 Request Refund [Optional]"])
        uc044(["UC-044 Process Customer Orders"])
    end

    customer --- uc039
    customer --- uc043
    admin --- uc044
    uc040 -.->|"«extend» when checking order progress"| uc039
    uc041 -.->|"«extend» for an eligible cancellation"| uc039
    uc042 -.->|"«extend» for an eligible delivered item"| uc039
```

UC-043 starts from an eligible order, payment, or return case. Cancellation and a return request may provide context for refund eligibility.

**Implementation evidence (Frontend & Backend).** Customer order history, status tracking, and cancellation (`UC-039`, `UC-040`, `UC-041`) are API-wired via `OrderController` and `OrdersPage` / `OrderConfirmationPage`. Administrator order processing (`UC-044`) is live API-wired and `ROLE_ADMIN`-protected via `AdminOrderController` (`/api/admin/orders/**` in `LiveOrdersScreen`) and `AdminCancellationRequestController` (`/api/admin/order-cancellation-requests/**` in `LiveCancellationRequestsScreen` to approve or reject paid-order cancellation refund-to-points requests). Direct customer return requests (`UC-042`) remain unimplemented.

## FG-08 — Review & Rating

Performed by: Nguyễn Hoàng Gia | Reviewed by: Phan Thị Thanh Huyền | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    guest["Guest"]
    customer["Customer"]
    visitor["Catalog Visitor (abstract)"]

    subgraph system["Chạm Tech — Review & Rating"]
        uc045(["UC-045 View Product Reviews & Ratings [Optional]"])
        uc046(["UC-046 Manage Product Reviews & Ratings [Optional]"])
        productDetails(["UC-015 View Product Details (reference)"])
        orderDetails(["UC-039 View Order History & Details (reference)"])
    end

    guest -->|"Generalization"| visitor
    customer -->|"Generalization"| visitor
    visitor --- uc045
    customer --- uc046
    uc045 -.->|"«extend» when the review section is viewed"| productDetails
    uc046 -.->|"«extend» when an eligible purchaser selects Review"| orderDetails
```

UC-046 starts from an eligible delivered purchase. UC-050 covers moderation after submission. Review editing and deletion depend on the approved ownership and moderation policy.

**Frontend evidence.** The public product-detail branch displays reviews and rating summaries with some fallback data. Purchaser submission, editing, and deletion were absent from the inspected frontend routes.

## FG-09 — Store Administration

Performed by: Nguyễn Hoàng Gia, Phan Thị Thanh Huyền | Reviewed by: Trịnh Văn Thành | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    admin["Administrator"]

    subgraph system["Chạm Tech — Store Administration"]
        uc047(["UC-047 Manage Store Settings & Homepage Content"])
        uc048(["UC-048 Manage Customer Accounts"])
        uc049(["UC-049 Manage Promotions & Vouchers [Optional]"])
        uc050(["UC-050 Moderate Product Reviews [Optional] [Deferred]"])
        uc051(["UC-051 View Sales Statistics [Optional]"])
    end

    admin --- uc047
    admin --- uc048
    admin --- uc049
    admin --- uc050
    admin --- uc051
```

**Implementation evidence (Frontend & Backend).** `UC-047` (`AdminStoreSettingsController` `/api/admin/store-settings`, `LiveSettingsScreen`), `UC-048` (`AdminCustomerController` `/api/admin/customers/**` suspend/reactivate + `AdminPointsController` `/api/admin/users/{userId}/points/**` loyalty-points cash-out, `LiveCustomersScreen`), `UC-049` (`AdminVoucherController` `/api/admin/vouchers/**`, `LiveVouchersScreen`), and `UC-051` (`AdminSalesController` `/api/admin/sales/statistics` & CSV `/export` + `BehaviorController` `/api/admin/behavior/overview`, `LiveStatisticsScreen`) are all live API-wired and `ROLE_ADMIN`-protected. `UC-050 Moderate Product Reviews` was dropped from the Admin workspace (`Frontend-SWE` commits `242488e`, `2206b75`) and has no Backend admin moderation endpoint (`ReviewController` exposes only customer `/api/me/reviews` operations).

## FG-10 — AI Chatbot & Shopping Automation

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    customer["Customer"]

    subgraph system["Chạm Tech — AI Chatbot & Shopping Automation"]
        uc052(["UC-052 Chat with AI Assistant"])
        uc053(["UC-053 Search Products Using Natural Language"])
        uc054(["UC-054 Get AI Product Recommendations"])
        uc055(["UC-055 Compare Products Using AI"])
        uc056(["UC-056 Manage Shopping Cart via AI [Deferred]"])
        uc057(["UC-057 Prepare Checkout via AI [Deferred]"])
        uc058(["UC-058 Ask AI About Order Status [Deferred]"])
        uc059(["UC-059 Manage AI Conversation History [Optional] [Deferred]"])
    end

    customer --- uc052
    customer --- uc059
    uc053 -.->|"«extend» on a search request"| uc052
    uc054 -.->|"«extend» on a recommendation request"| uc052
    uc055 -.->|"«extend» on a comparison request"| uc052
    uc056 -.->|"«extend» on an approved cart request"| uc052
    uc057 -.->|"«extend» on a checkout preparation request"| uc052
    uc058 -.->|"«extend» on an owned-order status request"| uc052
```

UC-059 can start from the chat history panel and operate on a stored conversation. Checkout preparation retains explicit Customer confirmation through the normal checkout flow.

**Frontend evidence.** The inspected public storefront contains a static chat preview. Conversational use and AI tool execution remain unverified. UC-056–UC-059 reflect deferred work in the PA3 Vision.


