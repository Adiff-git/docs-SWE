# B - Project Proposal — Chạm Tech (Final Version)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (2026–2027, HK1)  
**Document Version:** 2.1 (PA5 Final Synchronized Version)  
**Last Updated:** December 27, 2026  
**Performed by:** Lê Đức Thịnh, Phan Thị Thanh Huyền, Nguyễn Công Kiên, Nguyễn Hoàng Gia | **Reviewed by:** Nguyễn Hoàng Gia, Trịnh Văn Thành | **Edited by:** Nguyễn Hoàng Gia

---

## Revision History

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

| Date | Version | Description | Author |
| :--- | :---: | :--- | :--- |
| 15 Oct 2026 | 1.0 | Initial PA1 Project Proposal covering 10 functional groups and initial AI advisor concept. | Lê Đức Thịnh, Phan Thị Thanh Huyền, Nguyễn Công Kiên |
| 25 Dec 2026 | 2.0 | Final PA5 synchronization: aligned all 10 functional groups and AI features with the implemented product (added VNPay Sandbox + Points Wallet, Google OAuth2/PKCE, Email OTP, Sales Statistics CSV, Bundle Planner, 1-Click Express Checkout, Hybrid TF-IDF Recommendations, and AI Review Summary; moved deferred items to Out of Scope). | Nguyễn Hoàng Gia |
| 27 Dec 2026 | 2.1 | Final consistency pass: in-chat AI order placement, 14 AI tools (`get_checkout_options`), updated `ShoppingAgent` limits. | Trịnh Văn Thành |

---

## 1. Introduction

Performed by: Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

**Chạm Tech** is a single-vendor e-commerce web application built for an electronics retail store. Customers can browse and search a curated catalog of ~1,500 electronic devices and accessories, filter and compare technical specifications side by side, manage a persistent shopping cart, apply wallet vouchers or loyalty points, complete purchases via Cash on Delivery (COD) or VNPay Sandbox, track orders, and submit verified product reviews. Store administrators manage products, variants, inventory stock journals, orders, paid-order cancellation requests, customer accounts, vouchers, store settings, and sales reports through a role-protected back office.

The platform gives shoppers a convenient alternative to visiting a physical store while eliminating the guesswork of decoding complex electronics specifications through guided AI consultation. For store operators, centralizing catalog, inventory reservations, voucher redemptions, and sales analytics in one backend reduces manual errors and streamlines daily operations.

---

## 2. Target Users and Environments

Performed by: Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### Target Users
- **Guest (Unregistered Visitor):** Shoppers who explore the public storefront, search and filter products, inspect specifications and public reviews, compare up to three products within the same category, and ask the AI assistant for product recommendations without creating an account.
- **Customer (Authenticated Buyer):** Registered buyers who want to purchase electronic devices and accessories quickly and confidently—especially non-technical or budget-conscious shoppers who benefit from plain-language comparisons, AI guidance, saved shipping addresses, persistent carts, loyalty points, and transparent order tracking.
- **Store Administrator (`ROLE_ADMIN`):** Store staff and owners responsible for maintaining accurate product listings, variants, prices, stock levels, customer accounts, order fulfillment, promotions, storefront configuration, and sales reporting.

### Operating Environment
Chạm Tech is a desktop-first responsive web application accessed via modern web browsers (**Google Chrome / Chromium** and **Mozilla Firefox**) on **Windows** and **Linux** with an active internet connection. The application runs on a containerized local development stack (React 19 / Vite 8 SPA, Java 25 / Spring Boot 4.1.2 API, Python 3.12 / FastAPI AI Service, PostgreSQL 17, LocalStack S3, and Mailpit SMTP) integrated with external VNPay Sandbox, Google Identity (OAuth 2.0 / OIDC), and an OpenAI-compatible LLM provider.

---

## 3. Key Features

Performed by: Phan Thị Thanh Huyền, Nguyễn Công Kiên, Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

The application is organized into **10 functional groups** matching the finalized Use-Case Model and delivered product:

### FG-01: Authentication
- **Email Registration & OTP Verification:** New customers create an account using their display name, email, and password, followed by a 6-digit OTP sent via email to verify ownership before the user record is finalized. This prevents fake sign-ups and guarantees that order notifications and recovery emails reach valid addresses.
- **Login, Google OAuth2 & Role-Based Routing:** Registered users sign in with email/password or via Google OAuth 2.0 / OIDC PKCE, with automatic JWT refresh-token rotation and cross-tab logout synchronization. Customers and administrators are routed automatically to their respective storefront or `/admin` workspaces based on backend-enforced roles.
- **Password Recovery & Security:** Users who forget their password can request a non-enumerating, single-use 30-minute reset link by email, while logged-in users can change their password or set an initial local password for Google-only accounts. This keeps accounts secure without locking legitimate customers out of their order history.

### FG-02: Profile Management
- **Personal Profile & Account Lifecycle:** Customers can view and update their display name, phone number, avatar image, and verified email address (with reauthentication proof). Customers can also deactivate their account with a 30-day self-recovery window before automated PII anonymization, protecting user privacy while preserving unsettled order integrity.
- **Shipping Address Book:** Customers can save multiple delivery addresses, designate a default address, and edit or delete entries so checkout takes only one click.

### FG-03: Search and Browse
- **Keyword Search, Filtering & Sorting:** Customers search the catalog by product name, brand, or Vietnamese/English keywords and narrow results by category, brand, price range, and technical specifications (such as RAM, CPU, and screen size) with sorting by price, name, or relevance. Because electronics buyers rely heavily on specs and budget, multi-facet filtering cuts a 1,500-item catalog down to suitable candidates in seconds.
- **Product Details & Side-by-Side Comparison:** Each product detail page presents high-resolution images, variant selectors, live stock status, exact VND pricing, technical specs, ratings, and similar product suggestions. Shoppers can also select two or three products from the same category to compare specifications side by side in one aligned table without switching tabs.

### FG-04: Shopping Cart
- **Persistent Multi-Variant Cart:** Authenticated customers add specific product variants to a server-persisted shopping cart that merges duplicate variants automatically and survives browser reloads. Customers can increment or decrement quantities, swap variants, toggle individual or bulk item selection, and remove items while the backend enforces live sellable stock limits.
- **Authoritative Cart Pricing:** The cart displays exact VND line subtotals and selected totals calculated authoritatively by the backend. Seeing accurate pricing and stock availability early prevents checkout surprises and overselling.

### FG-05: Checkout and Payment
- **Checkout Summary, Vouchers & Points Wallet:** During checkout, customers select a saved delivery address (or create one in-dialog), add an optional delivery note, apply an eligible wallet voucher, and optionally redeem loyalty points to reduce cash payable. The backend atomically revalidates live prices, inventory reservations, and voucher minimum subtotals before committing any order.
- **COD & VNPay Sandbox Payment:** Customers pay via Cash on Delivery (COD) or online through the VNPay Sandbox hosted gateway (supporting cash totals from 5,000 to 50,000,000 VND with signed return/IPN callbacks and idempotency-key replay protection). Approved refunds on paid orders credit the customer's internal points wallet, which can be spent on future orders or cashed out in-store via an administrator.

### FG-06: Product Management (Admin)
- **Catalog, Variant & Media Administration:** Administrators create, update, archive, or restore products, categories, brands, technical specifications, product variants, prices, and S3-backed product images. Maintaining structured specification attributes directly powers customer search filters, product comparisons, and AI catalog tools.
- **Inventory Stock Journal:** Administrators adjust physical stock levels through an idempotent inventory journal that separates physical stock from checkout reservations and sellable availability. This prevents overselling during concurrent checkouts and provides a full audit trail of stock changes.

### FG-07: Order Management
- **Customer Order History & Cancellation:** Customers view their full order history with status badges, item snapshots, payment splits (points vs. cash), and delivery details. Eligible orders can be cancelled by the customer (releasing reserved stock immediately for unpaid orders or submitting a paid-order cancellation request for admin approval).
- **Admin Order Processing:** Administrators view, filter, and advance incoming orders through confirmation, packing, shipping, and delivery while processing paid-order cancellation requests. Status updates synchronize immediately so customers always see accurate fulfillment progress.

### FG-08: Review and Rating
- **Verified Customer Reviews:** After an order is completed, customers can rate purchased items from 1 to 5 stars, write comments, and manage their own reviews from both the product page and a dedicated *My Reviews* view. Restricting reviews to verified completed purchases ensures authentic buyer feedback.
- **Rating Summary & Filtering:** Every product displays its average star rating, rating distribution breakdown, and star-filtered review pagination, helping shoppers evaluate real-world product quality at a glance.

### FG-09: Store Administration
- **Store Settings, Customers & Vouchers:** Administrators update store metadata, flat shipping fees, accepted payment methods, and homepage content with versioned revision history; search customer accounts and process in-store points cash-outs; and create/grant category-scoped or store-wide discount vouchers.
- **Sales Statistics & CSV Export:** Administrators monitor revenue, order volume, and product performance over custom date ranges and export UTF-8 CSV reports for offline business analysis.

### FG-10: AI Chatbot and Shopping Automation
- Described in detail in **Section 4 (AI Features)** below.

### Deferred / Out-of-Scope Items (PA1 → PA5 Reconciliation)
To maintain strict alignment with the delivered final product, the following early PA1 concepts were explicitly deferred out of PA5 scope: **in-store pickup** (standard flat-fee delivery is used), **automated restock email alerts**, **admin review moderation (`UC-050`)**, and **server-side AI conversation history (`UC-059`)** (client-side `localStorage` persistence per user is implemented instead).

---

## 4. AI Features

Performed by: Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

Chạm Tech integrates **three practical AI-powered capabilities** hosted in a dedicated Python/FastAPI service (`AI-SWE`) that grounds every response in live `Backend-SWE` data without direct database access:

1. **Conversational AI Shopping Assistant & Shopping Automation (`FG-10`):** An embedded, expandable storefront chat widget powered by an OpenAI-compatible LLM (`gpt-4.1-mini`) with Server-Sent Events (SSE) streaming and 14 strict Pydantic tools. Non-technical shoppers can describe needs in natural Vietnamese or English (e.g., *"laptop for coding under 15 million VND"* or *"build a mouse, keyboard, and headset setup within 3 million VND"* via `plan_setup_bundle`), compare models, inspect their live cart and orders, find the best non-exhausted voucher, and trigger human-in-the-loop **Shopping Action Cards** (`ADD_TO_CART`, `APPLY_VOUCHER`, `PLACE_ORDER`, and scoped **1-Click Express Checkout**). Off-topic and out-of-catalog prompts are politely refused to prevent hallucinations, and no cart or order mutation occurs without explicit customer confirmation. A confirmed `PLACE_ORDER` card places the order from the chat itself (COD receipt or VNPay redirect).
2. **Hybrid Personalized & Similar Product Recommendations (`UC-019`):** A stateless TF-IDF/cosine content similarity and behavior-weighted hybrid ranking engine (`scikit-learn` / `NumPy`) called securely by `Backend-SWE` over an HMAC-authenticated internal endpoint (`/internal/recommendations/*`). It powers homepage personalized recommendations for signed-in customers, cold-start fallback recommendations for guests, and similar-product shelves on product detail pages.
3. **AI Customer Review Summary (`GET /api/v1/products/{id}/review-summary`):** An on-demand, 30-minute cached review digest card displayed above product reviews that distills hundreds of customer comments into a concise summary with structured **pros** and **cons** while isolating untrusted review text against prompt injection.
