# Use-Case Model — Chạm Tech (Final Version)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Last Updated:** December 27, 2026  
**Performed by:** Nguyễn Công Kiên, Phan Thị Thanh Huyền | **Reviewed by:** Nguyễn Hoàng Gia | **Edited by:** Phan Thị Thanh Huyền, Nguyễn Công Kiên

---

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

Frontend evidence is summarized under each diagram.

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
        uc007(["UC-007 Login with Google"])
    end

    guest --- uc001
    guest --- uc002
    guest --- uc004
    guest --- uc005
    guest --- uc007
    customer --- uc003
    customer --- uc006
    admin --- uc003
    email --- uc004
    email --- uc005
    google --- uc007
    uc001 -.->|"«include» for email registration"| uc004
```

Verification is required to complete the documented email registration flow. Signed-in Customers can also initiate email verification from account security in the inspected frontend. That path needs to be reconciled with the registration-specific UC-004 and the profile specification. The reset entry point is signed out. The UC-005 specification also lists Customer, whose role in that recovery flow needs confirmation.

**Frontend evidence.** Registration, confirmation, password login, logout, password change, and Google sign-in have API-wired paths. Password recovery uses the `/forgot-password` and `/reset-password` pages (`UC-005`). Administrator login routing is covered by `TC-AUTH-04`.

## FG-02 — Profile Management
Performed by: Phan Thị Thanh Huyền, Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    customer["Customer"]

    subgraph system["Chạm Tech — Profile Management"]
        uc009(["UC-009 Manage Profile"])
        uc010(["UC-010 Manage Shipping Addresses"])
        uc011(["UC-011 Delete Account"])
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
        uc017(["UC-017 View Product Promotions"])
        uc018(["UC-018 View Recently Viewed Products"])
        uc019(["UC-019 View Homepage Recommendations"])
        uc020(["UC-020 View Personalized Recommendations"])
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
    customer --- uc020
    uc014 -.->|"«extend» when filters or sort are selected"| uc012
    uc014 -.->|"«extend» when filters or sort are selected"| uc013
```

Guests see public homepage recommendations (UC-019). Signed-in customers receive personalized recommendations (UC-020), with public recommendations as a fallback if the personalized request fails.

**Frontend evidence.** Visitors can browse, search, filter, sort and compare products. Filtering by technical specifications requires a selected category. Product cards and details show discounts through original and reduced prices (UC-017). Signed-in customers can revisit products through their viewing history.

## FG-04 — Shopping Cart
Performed by: Nguyễn Công Kiên, Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    customer["Customer"]

    subgraph system["Chạm Tech — Shopping Cart"]
        uc023(["UC-023 Manage Shopping Cart"])
        vouchers(["UC-060 Manage Cart Voucher"])
        uc024(["UC-024 Apply Discount Code"])
    end

    customer --- uc023
    vouchers -.->|"«extend» when choosing or removing a voucher"| uc023
    uc024 -.->|"«extend» when entering a code"| vouchers
```

Customers can select a voucher from their wallet, enter a discount code (UC-024) or remove the applied voucher. The cart and checkout share the same voucher selection.

**Frontend evidence.** Customers can add and remove items, change variants and quantities, and select individual items or all items for checkout. The cart API saves these changes and the voucher selection.

## FG-05 — Checkout & Payment
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    customer["Customer"]
    paymentProvider["Payment Provider (VNPay)"]

    subgraph system["Chạm Tech — Checkout & Payment"]
        vouchers(["UC-060 Manage Cart Voucher (reference)"])
        redeem(["UC-061 Redeem Points"])
        uc025(["UC-025 Checkout"])
        uc026(["UC-026 Place Order"])
        uc027(["UC-027 Make Payment"])
        uc028(["UC-028 View Payment Status"])
    end

    customer --- uc025
    customer --- uc027
    customer --- uc028
    paymentProvider ---|"Online payment"| uc027
    vouchers -.->|"«extend» when applying or removing a voucher"| uc025
    redeem -.->|"«extend» when the customer uses points"| uc025
    uc025 -.->|"«include» on successful checkout"| uc026
```

Customers select a shipping address and payment method, review the total and confirm the order. They can change the cart voucher, enter a discount code (UC-024) or redeem points before confirmation. Cash on delivery (COD) orders start unpaid, with payment collected at delivery.

**Frontend evidence.** Checkout submits the order to the API. For VNPay, the storefront redirects the customer to the provider, sends the return parameters to the backend for verification and retrieves the payment status. Customers can also check payment status on the order confirmation and detail screens.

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
    end

    admin --- uc030
    admin --- uc031
    admin --- uc032
    admin --- uc033
    admin --- uc037
    uc034 -.->|"«extend» when editing variants or prices"| uc031
    uc035 -.->|"«extend» when editing images"| uc031
    uc036 -.->|"«extend» when editing specifications"| uc034
```

**Implementation evidence (Frontend & Backend).** `UC-030` through `UC-037` are all live API-wired and `ROLE_ADMIN`-protected in `CatalogSecurityConfiguration`: `UC-030` (`AdminSalesController` `/api/admin/sales/overview`, `LiveProductOverviewScreen`), `UC-031` (`AdminProductController`, `LiveProductsScreen`, `LiveProductEditor`), `UC-032` (`AdminCategoryController`, `LiveTaxonomyScreen`), `UC-033` (`AdminBrandController`, `LiveTaxonomyScreen`), `UC-034` & `UC-036` (`AdminVariantController`, `LiveVariantPanel` — typed `schema_version: 1` technical specifications are edited per variant inside the product editor), `UC-035` (`AdminGalleryController`, `ProductImageController`, `LiveGalleryPanel`), and `UC-037` (`AdminInventoryReadController`, `AdminInventoryMutationController`, `LiveInventoryScreen`, `LiveStockDialog`).

## FG-07 — Order Management
Performed by: Trịnh Văn Thành, Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    customer["Customer"]
    admin["Administrator"]

    subgraph system["Chạm Tech — Order Management"]
        uc039(["UC-039 View Order History & Details"])
        uc040(["UC-040 Track Order Status"])
        uc041(["UC-041 Cancel Order (abstract)"])
        cod(["UC-062 Cancel COD Order Immediately"])
        online(["UC-063 Request VNPay Order Cancellation"])
        uc044(["UC-044 Process Customer Orders"])
    end

    customer --- uc039
    cod -->|"Generalization"| uc041
    online -->|"Generalization"| uc041
    admin --- uc044
    uc040 -.->|"«extend» when checking order progress"| uc039
    uc041 -.->|"«extend» for an eligible cancellation"| uc039
```

UC-041 represents two cancellation flows available from order details.

- **COD.** Customers can cancel a pending or confirmed order immediately after confirming their choice. A reason is optional.
- **VNPay.** Customers must provide a reason to request cancellation of a confirmed order. The request requires approval. Customers can check the decision in order details and retry after rejection while the order remains eligible.

**Frontend evidence.** Customers can filter their order history by status and open an order to see its current status and cancellation details. For completed orders, the storefront lists store locations for in-person return and refund assistance.

## FG-08 — Review & Rating
Performed by: Nguyễn Hoàng Gia | Reviewed by: Phan Thị Thanh Huyền | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    guest["Guest"]
    customer["Customer"]
    visitor["Catalog Visitor (abstract)"]

    subgraph system["Chạm Tech — Review & Rating"]
        uc045(["UC-045 View Product Reviews & Ratings"])
        uc046(["UC-046 Manage Product Reviews & Ratings"])
        myReviews(["UC-064 View My Reviews & Comments"])
        productDetails(["UC-015 View Product Details (reference)"])
        orderDetails(["UC-039 View Order History & Details (reference)"])
    end

    guest -->|"Generalization"| visitor
    customer -->|"Generalization"| visitor
    visitor --- uc045
    customer --- uc046
    customer --- myReviews
    uc046 -.->|"«extend» when editing or deleting a review"| myReviews
    uc045 -.->|"«extend» when the review section is viewed"| productDetails
    uc046 -.->|"«extend» when an eligible purchaser selects Review"| orderDetails
```

Customers can submit a rating, comment and photos for an eligible item in a completed order. From My Reviews, they can view their own ratings, comments and photos, then edit or delete a review.

**Frontend evidence.** Product pages load public reviews and rating summaries. Order details support review submission, and My Reviews provides links to the associated products and orders. Only development builds preview review submission for pending orders.

## FG-09 — Store Administration
Performed by: Nguyễn Hoàng Gia, Phan Thị Thanh Huyền | Reviewed by: Trịnh Văn Thành | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    admin["Administrator"]

    subgraph system["Chạm Tech — Store Administration"]
        uc047(["UC-047 Manage Store Settings & Homepage Content"])
        uc048(["UC-048 Manage Customer Accounts"])
        uc049(["UC-049 Manage Promotions & Vouchers"])
        uc051(["UC-051 View Sales Statistics"])
    end

    admin --- uc047
    admin --- uc048
    admin --- uc049
    admin --- uc051
```

**Implementation evidence (Frontend & Backend).** `UC-047` (`AdminStoreSettingsController` `/api/admin/store-settings`, `LiveSettingsScreen`), `UC-048` (`AdminCustomerController` `/api/admin/customers/**` suspend/reactivate + `AdminPointsController` `/api/admin/users/{userId}/points/**` loyalty-points cash-out, `LiveCustomersScreen`), `UC-049` (`AdminVoucherController` `/api/admin/vouchers/**`, `LiveVouchersScreen`), and `UC-051` (`AdminSalesController` `/api/admin/sales/statistics` & CSV `/export` + `BehaviorController` `/api/admin/behavior/overview`, `LiveStatisticsScreen`) are all live API-wired and `ROLE_ADMIN`-protected.

## FG-10 — AI Chatbot & Shopping Automation
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

```mermaid
flowchart LR
    guest["Guest"]
    customer["Customer"]
    visitor["Catalog Visitor (abstract)"]

    subgraph system["Chạm Tech — AI Chatbot & Shopping Automation"]
        uc052(["UC-052 Chat with AI Assistant"])
        uc053(["UC-053 Search Products Using Natural Language"])
        uc054(["UC-054 Get AI Product Recommendations"])
        uc055(["UC-055 Compare Products Using AI"])
        uc056(["UC-056 Manage Shopping Cart via AI"])
        uc057(["UC-057 Prepare Checkout via AI"])
        uc058(["UC-058 Ask AI About Order Status"])
    end

    guest -->|"Generalization"| visitor
    customer -->|"Generalization"| visitor
    visitor --- uc052
    uc053 -.->|"«extend» on a search request"| uc052
    uc054 -.->|"«extend» on a recommendation request"| uc052
    uc055 -.->|"«extend» on a comparison request"| uc052
    uc056 -.->|"«extend» on an approved cart request (Customer)"| uc052
    uc057 -.->|"«extend» on a checkout preparation request (Customer)"| uc052
    uc058 -.->|"«extend» on an owned-order status request (Customer)"| uc052
```

Both Guests and signed-in Customers (`Catalog Visitor`) can chat with the AI assistant (`UC-052`) for natural-language catalog search (`UC-053`), AI recommendations and budget setup bundles (`UC-054`), product comparison (`UC-055`), and review inspection, including up to 2 attached images per turn. Authenticated Customers can additionally inspect their cart, evaluate/apply vouchers, propose cart updates (`UC-056`), order products or prepare checkout/express checkout from the chat (`UC-057`), and check owned-order status (`UC-058`). All state-changing shopping actions use confirmation-gated `PendingAction` proposals (`requires_confirmation: true`) so cart changes, voucher application, and order placement always require explicit Customer confirmation (the only exception is a COD order the Customer explicitly asked to place immediately, which Frontend re-checks before placing it). Guests and signed-in Customers can review the current conversation, resume it after refreshing the same tab, or clear it to start a new chat; this client-side (`localStorage`) history is part of `UC-052`. The former `UC-059` Manage AI Conversation History (server-side history across sessions) was removed in PA5.

**Implementation evidence (Frontend, Backend & AI Service).** `AI-SWE` exposes live endpoints `POST /api/v1/chat` and `POST /api/v1/chat/stream` (SSE streaming, returning `quick_replies`, `product_ids`, `recommended_product_ids`, and `pending_actions`), backed by read-only catalog tools (`search_products`, `get_product_details`, `list_categories`, `get_product_reviews`, `plan_setup_bundle`) and authenticated shopping/order tools (`get_my_cart`, `get_my_orders`, `find_best_voucher`, `preview_prices_with_vouchers`, `get_checkout_options`, `propose_add_to_cart`, `propose_apply_voucher`, `propose_place_order`, `propose_express_checkout`), plus a cached AI product review summary endpoint (`review_summary.py`). `Frontend-SWE` wires the live chat UI and confirmation flow via `ChatWidget.jsx`, `assistantApi.js` and `assistantOrder.js` (in-chat order placement through `POST /api/me/cart/checkout`). For `UC-052`, `ChatWidget.jsx` stores one conversation per guest or customer key in `localStorage`. The **Cuộc trò chuyện mới** button clears the current conversation.

## Deferred Use Cases (Retained for Traceability)
Performed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

The following use cases were specified in PA3/PA4 and keep their specification files in `Use-Case Specification/` for traceability. They are not drawn in the diagrams above because they are not part of the delivered PA5 scope.

| Use Case | Functional Group | PA5 Status |
| --- | --- | --- |
| `UC-038` Import Product Data | FG-06 | Deferred. No administrator file-import API exists; the developer demo bootstrap is not this use case. |
| `UC-042` Request Return | FG-07 | Out of scope. Completed-order details list store locations for in-person return assistance. |
| `UC-043` Request Refund | FG-07 | Out of scope as a standalone request. Refund-to-points for approved paid cancellations is covered by `UC-063` and `UC-044`. |

`UC-022` Manage Wishlist (FG-03), `UC-050` Moderate Product Reviews (FG-08) and `UC-059` Manage AI Conversation History (FG-10) were removed in PA5 and have no specification file.
