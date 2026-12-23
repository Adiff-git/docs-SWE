# UC-G3: Shopping Cart (FG-04 — UC-023) — Test Cases, Execution & Bug Report

**Project:** Chạm Tech — Single-vendor Electronics E-commerce Website  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Functional Group / Use Case:** `FG-04` — `UC-023` (*Manage Shopping Cart*)  
**Assigned Owner:** Nguyễn Hoàng Gia  
**Peer Reviewer:** Trịnh Văn Thành  
**Last Updated:** December 23, 2026  
**Performed by:** Nguyễn Hoàng Gia | **Reviewed by:** Trịnh Văn Thành | **Edited by:** Nguyễn Hoàng Gia

---

## 1. Spec Kit Review and Refinement Note

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

In accordance with PA5 Test Plan policy (§2.2) and PA5-2026 requirements, all Spec Kit specifications and auto-generated/component tests for `UC-023 Manage Shopping Cart` were reviewed, validated against the live integrated Backend and Frontend (`main`), and refined into 12 human-verified manual functional test cases rather than submitted as-is:

- **Spec Kit Sources Reviewed:**
  - `Backend-SWE/specs/007-shopping-cart` (`spec.md`, `plan.md`, `data-model.md`, `contracts/*`, `tasks.md`) and `Backend-SWE/specs/010-inventory-management`.
  - `Frontend-SWE/specs/003-cart-api-integration` (`spec.md`, `plan.md`, `data-model.md`, `research.md`, `contracts/*`, `tasks.md`).
  - `Frontend-SWE/src/features/customer/cart/cartApi.real.js`, `CartPage.jsx`, and automated component tests: `tests/components/CartAccess.test.jsx`, `CartPage.test.jsx`, `CartItemQuantity.test.jsx`, `CartItemVariant.test.jsx`, `CartSelection.test.jsx`, `CartRemove.test.jsx`, `ProductHeroAddToCart.test.jsx`, and `useAddToCart.test.jsx`.
- **Key Refinements & Corrections Applied:**
  1. **Authoritative Cart Endpoints & Status Codes (`TC-CART-05`, `TC-CART-10`):** Corrected early draft assumptions to match the live REST contract: quantity updates use `PUT /api/me/cart/items/{itemId}/quantity` (returning `200` with authoritative recalculated cart JSON), variant swaps use `PUT /api/me/cart/items/{itemId}/variant`, item selection uses `PUT /api/me/cart/items/{itemId}/selection` and `PUT /api/me/cart/selection`, and item removal (`DELETE /api/me/cart/items/{itemId}`) returns `204 No Content`.
  2. **Exact Monetary Precision (`TC-CART-02`, `TC-CART-05`, `TC-CART-09`):** Verified lossless VND monetary parsing (`exactMoneyJson.js`) and server-authoritative `subtotal` / `finalTotal` recalculation rather than relying on client-side price math.
  3. **Stock & Boundary Enforcement (`TC-CART-06`, `TC-CART-07`):** Added explicit negative/zero quantity boundary tests (`400 Invalid cart request`) and live sellable-inventory overflow checks (`409 Requested quantity is unavailable`) against real seeded variant stock (`JBL TUNE 205`, `194` units).
  4. **Added Real-World Edge Cases:** Duplicate variant merge atomicity (`TC-CART-04`), variant-switch quantity preservation check (`TC-CART-08`, which uncovered a real live defect `BUG-009`), browser-reload persistence (`TC-CART-11`), and `ROLE_ADMIN` / cross-account isolation (`TC-CART-12`).

---

## 2. Test Cases and Test Execution Results (FG-04 — UC-023 Manage Shopping Cart)

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

**Execution Environment:** `Frontend-SWE` `main` (`7314188`, Vite 8 + React 19 on `http://localhost:5173`, Chromium) + `Backend-SWE` `main` (`6072c1e`, Spring Boot 4.1.2 on `http://127.0.0.1:18081`, PostgreSQL 17, LocalStack S3).  
**Test Accounts & Seeded Fixture Used:** `demo_variants` (active customer with 4 initial cart items, `finalTotal = 18,900,000 VND`), `demo_cart` (second customer for cross-account isolation), `demo_admin` (`ROLE_ADMIN`), and multi-variant product `JBL TUNE 205 - In-Ear Headphone` (`v1 = 8f5b3701-f772-5b2c-a66e-01d87cb13615`, stock `194`; `v2 = 9ddb8fdb-200a-5eb0-aabc-daf6f269d3dd`, stock `31`).  
**Automated Baseline Verification (December 23, 2026):**
- `Frontend-SWE` (`main`): `node --test tests/*.test.js` (**105/105 passed**), `vitest run` (**158/158 passed** across 23 files, including all 6 `Cart*.test.jsx` files; noted 1 React `checked`/`onChange` console warning in `CartItemVariant.test.jsx`).

**Execution Rounds:** Round 1 (early Sprint 5 integration) caught 2 frontend cart/checkout defects (`BUG-007`, `BUG-008`, fixed in `Frontend-SWE` `e5552bc` and `9fc849e`). Round 2 live functional execution (December 23, 2026) executed all 12 test cases end-to-end: **11/12 Passed** and **1/12 Failed** (`TC-CART-08` uncovered `BUG-009`, plus 1 Low UI warning logged as `BUG-010`).

| Test Case ID | Use Case | Title | Preconditions | Test Steps | Expected Result | Execution Date | Status (Pass/Fail) | Actual Result | Linked Bug ID |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `TC-CART-01` | `UC-023` | Unauthenticated Guest Access Guard & Login Redirect | User is signed out (Guest) on `http://localhost:5173`. | 1. Navigate directly to `http://localhost:5173/cart`.<br>2. Attempt an unauthenticated `GET /api/me/cart` request. | Storefront redirects Guest to `/login` preserving return destination. `GET /api/me/cart` returns `401 Unauthorized` (`Authentication failed`) and exposes no cart data. | R1: 2026-12-18<br>R2: 2026-12-23 | **Pass** | `/cart` redirected to `/login` (`CartAccess.test.jsx`); live `GET /api/me/cart` returned `401 Unauthorized` (`{"status":401,"detail":"Authentication failed"}`). | — |
| `TC-CART-02` | `UC-023` | View Authoritative Cart Contents, Pricing & Availability | Customer `demo_variants` is signed in with 4 seeded items in cart. | 1. Open `http://localhost:5173/cart`.<br>2. Inspect rendered item names, SKUs, variant options, unit prices, stock availability badges, selection checkboxes, and `finalTotal`. | `GET /api/me/cart` returns `200 OK` with 4 items and authoritative `finalTotal` (`18,900,000 VND`); no hardcoded placeholder text appears in cart summary or checkout button. | R1: 2026-12-18<br>R2: 2026-12-23 | **Pass** *(R1: Fail)* | **R1:** Hardcoded strings appeared in Cart/Checkout UI (`BUG-007`) and Cart→Checkout routing was incomplete (`BUG-008`).<br>**R2 (after `9fc849e`, `e5552bc`):** `GET /api/me/cart` returned `200 OK` (`items=4`, `finalTotal=18,900,000 VND`) with clean dynamic UI labels and working checkout navigation. | `BUG-007`, `BUG-008` |
| `TC-CART-03` | `UC-023` | Add In-Stock Product Variant to Cart & Total Update | Customer `demo_variants` is signed in; `JBL TUNE 205` variant `v1` (`stock=194`) is not yet in cart. | 1. Open the product detail page for `JBL TUNE 205`, select variant `v1`, quantity `1`, and click **Thêm vào giỏ hàng** (`POST /api/me/cart/items`).<br>2. Open `/cart` and check header cart count badge. | `POST /api/me/cart/items` returns `200 OK`; new item (`id=1202`, `quantity=1`) appears in cart, header badge increments to 5, and `finalTotal` increases from `18,900,000 VND` to `19,900,000 VND`. | R2: 2026-12-23 | **Pass** | Verified `200 OK`, item `id=1202` created with `quantity=1`, `finalTotal` updated cleanly to `19,900,000 VND`. | — |
| `TC-CART-04` | `UC-023` | Add Duplicate Variant Merges Quantity Atomically | Variant `v1` (`id=1202`, `quantity=1`) is already in `demo_variants`'s cart. | 1. Add the exact same variant `v1` again with `quantity=2` (`POST /api/me/cart/items`).<br>2. Inspect the cart rows on `/cart`. | System merges the duplicate variant into the existing row (`quantity=3`) instead of creating a second row for `v1`, and recalculates line subtotal and cart total. | R2: 2026-12-23 | **Pass** | `POST /api/me/cart/items` returned `200 OK`; row `id=1202` merged cleanly to `quantity=3` with no duplicate row created. | — |
| `TC-CART-05` | `UC-023` | Increment & Decrement Item Quantity with Subtotal Recalculation | Item `id=1202` (`v1`, `quantity=3`, unit price `1,000,000 VND`) is in cart. | 1. Click `-` (or submit `PUT /api/me/cart/items/1202/quantity` with `quantity=2`).<br>2. Increment quantity to `4` (`PUT /api/me/cart/items/1202/quantity` with `quantity=4`).<br>3. Verify line subtotal and cart `finalTotal`. | Both updates return `200 OK`. At `quantity=4`, line `subtotal` equals `4,000,000 VND` and `finalTotal` updates to `22,900,000 VND` (`18,900,000 + 4,000,000`). | R2: 2026-12-23 | **Pass** | Verified `200 OK` for `2` and `4`; at `quantity=4`, `subtotal=4,000,000 VND` and `finalTotal=22,900,000 VND`. | — |
| `TC-CART-06` | `UC-023` | Boundary Validation — Reject Zero and Negative Quantities | Item `id=1202` (`quantity=4`) is in cart. | 1. Attempt to set quantity to `0` (`PUT /api/me/cart/items/1202/quantity` `{ "quantity": 0 }`).<br>2. Attempt to set quantity to `-2` (`{ "quantity": -2 }`).<br>3. Verify stored quantity remains `4`. | Both requests are rejected with `400 Bad Request` (`Invalid cart request`); the item is neither deleted silently nor corrupted, retaining `quantity=4`. | R2: 2026-12-23 | **Pass** | Both `quantity=0` and `quantity=-2` returned `400 Bad Request` (`Invalid cart request`); stored quantity remained `4`. | — |
| `TC-CART-07` | `UC-023` | Inventory Stock Guard — Reject Quantity Exceeding Available Stock | Item `id=1202` (`v1`, `availableQuantity=194`, current `quantity=4`) is in cart. | 1. Attempt to update quantity to `244` (`availableQuantity + 50`) via `PUT /api/me/cart/items/1202/quantity`.<br>2. Inspect error feedback and stored cart quantity. | Backend rejects the update with `409 Conflict` (`Requested quantity is unavailable`) and preserves the previous valid `quantity=4`. | R2: 2026-12-23 | **Pass** | Returned `409 Conflict` (`{"status":409,"detail":"Requested quantity is unavailable"}`); item retained `quantity=4`. | — |
| `TC-CART-08` | `UC-023` | Switch Product Variant in Cart & Preserve Valid Quantity | Item `id=1202` (`JBL TUNE 205`, variant `v1`, `quantity=4`) is in cart; target variant `v2` has `availableQuantity=31` (`>= 4`). | 1. Open variant selector on item `1202` and switch from `v1` to `v2` (`PUT /api/me/cart/items/1202/variant`).<br>2. Inspect updated `variantId`, `sku`, `quantity`, and console logs. | `PUT .../variant` returns `200 OK`, updates `variantId` to `v2` and updates `sku`, **preserving `quantity=4`** (since `v2` has `31` units in stock) without React controlled-input warnings. | R2: 2026-12-23 | **Fail** | `PUT .../variant` returned `200 OK` and switched `variantId` to `v2` (`sku=DEMO-AMZ-B07PDNN68X-SYN-6180AEC0F112C6D5`), **but silently reset `quantity` from `4` down to `1`** despite `31` units available (`BUG-009`). Additionally, `CartItemVariant` logged a React `checked` without `onChange` warning (`BUG-010`). | `BUG-009`, `BUG-010` |
| `TC-CART-09` | `UC-023` | Individual Item Selection & Select-All Total Recalculation | Item `id=1202` (`v2`, `quantity=1`, `1,000,000 VND`) is selected in cart (`finalTotal=19,900,000 VND`). | 1. Uncheck item `1202` (`PUT /api/me/cart/items/1202/selection` `{ "selected": false }`).<br>2. Verify `finalTotal` drops by `1,000,000 VND`.<br>3. Re-check item `1202` (`{ "selected": true }`) and verify `Select All` toggle (`PUT /api/me/cart/selection`). | Deselecting item `1202` returns `200 OK` and recalculates `finalTotal` to `18,900,000 VND`. Re-selecting restores `19,900,000 VND`. | R2: 2026-12-23 | **Pass** | Both selection toggles returned `200 OK`; `finalTotal` accurately updated `19,900,000 → 18,900,000 → 19,900,000 VND` (also verified by `CartSelection.test.jsx`). | — |
| `TC-CART-10` | `UC-023` | Remove Single Item from Cart & Clean Total Refresh | Item `id=1202` (`v2`, `1,000,000 VND`) is in `demo_variants`'s cart (5 items total). | 1. Click **Xóa** on item `1202` (`DELETE /api/me/cart/items/1202`).<br>2. Confirm item disappears and reload cart via `GET /api/me/cart`. | `DELETE /api/me/cart/items/1202` returns `204 No Content`; subsequent `GET /api/me/cart` returns 4 items with original `finalTotal = 18,900,000 VND`. | R2: 2026-12-23 | **Pass** | Returned `204 No Content`; subsequent `GET /api/me/cart` confirmed 4 items remaining and `finalTotal = 18,900,000 VND` (also verified by `CartRemove.test.jsx`). | — |
| `TC-CART-11` | `UC-023` | Cart Persistence Across Browser Reload | Customer `demo_variants` has modified cart state (added `id=1202`, switched to `v2`, `selected=true`). | 1. Perform a full browser reload (`F5`) on `/cart` (or issue a fresh authenticated `GET /api/me/cart`).<br>2. Compare returned items, `variantId`, `quantity`, and `selected` flags against pre-reload state. | All cart items, variant IDs, quantities, and selection states persist accurately from PostgreSQL with no client-only state loss. | R2: 2026-12-23 | **Pass** | Fresh `GET /api/me/cart` returned `200 OK` with `persisted=True`, exact `variantId=v2`, `quantity=1`, and `selected=True`. | — |
| `TC-CART-12` | `UC-023` | Role Isolation (`ROLE_ADMIN`) & Cross-Account Ownership Guard | `demo_admin` (`ROLE_ADMIN`), `demo_variants` (`ROLE_USER`), and `demo_cart` (`ROLE_USER` owning cart item `id=8`). | 1. Call `GET /api/me/cart` using `demo_admin`'s JWT.<br>2. Call `DELETE /api/me/cart/items/8` (owned by `demo_cart`) using `demo_variants`'s JWT. | `ROLE_ADMIN` receives `403 Forbidden`. Cross-account deletion is rejected with `404 Cart item not found` (or `403`) without modifying `demo_cart`'s cart. | R2: 2026-12-23 | **Pass** | `demo_admin` received `403 Forbidden`; cross-account `DELETE /api/me/cart/items/8` returned `404 Cart item not found`, leaving `demo_cart` untouched. | — |

---

## 3. Bug Report (FG-04 — UC-023 Manage Shopping Cart)

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

During Round 1 and Round 2 testing of `UC-023`, **4 defects** were recorded: 2 earlier integration defects (`BUG-007`, `BUG-008`) were fixed and verified **Closed**, while 2 defects (`BUG-009` Medium, `BUG-010` Low) were discovered during Round 2 live testing and remain **Open** for follow-up.

| Bug ID | Linked Test Case ID | Summary / Description | Steps to Reproduce | Expected vs. Actual Result | Severity | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `BUG-007` | `TC-CART-02` | Hardcoded placeholder text displayed in Cart and Checkout screens | 1. Sign in as a customer with items in cart.<br>2. Open `/cart` and inspect summary labels and checkout transition area. | **Expected:** All cart labels, totals, and messages render dynamically from authoritative API responses and localized copy.<br>**Actual (R1):** Static hardcoded text remained in `CartPage` and `CheckoutPage`. | Low | **Closed** *(Fixed in `Frontend-SWE` `9fc849e`)* |
| `BUG-008` | `TC-CART-02` | Missing/incomplete client-side routing transition from Cart to Checkout | 1. Open `/cart` with at least one selected item.<br>2. Click the proceed-to-checkout button. | **Expected:** Clicking checkout navigates smoothly from `/cart` to `/checkout` carrying the authoritative cart selection.<br>**Actual (R1):** Cart-to-checkout route wiring was missing/broken prior to router integration. | High | **Closed** *(Fixed in `Frontend-SWE` `e5552bc`)* |
| `BUG-009` | `TC-CART-08` | Switching product variant in cart silently resets item quantity to `1` even when target variant has sufficient stock | 1. Sign in as `demo_variants` and add `JBL TUNE 205` variant `v1` (`id=1202`).<br>2. Set quantity to `4` via `PUT /api/me/cart/items/1202/quantity`.<br>3. Switch variant to `v2` (`availableQuantity=31`) via `PUT /api/me/cart/items/1202/variant`. | **Expected:** `variantId` switches to `v2` and preserves `quantity=4` (since `31 >= 4`), only clamping if target stock is lower than current quantity.<br>**Actual (R2):** Backend returned `200 OK` with `variantId=v2` but silently reset `quantity` from `4` down to `1`. | Medium | **Open** *(Discovered in R2 live test on `Backend-SWE` `6072c1e`)* |
| `BUG-010` | `TC-CART-08` | React controlled-input warning (`checked` prop without `onChange`) in cart variant/selection rendering | 1. Run `vitest run tests/components/CartItemVariant.test.jsx` or open `/cart` and switch an item variant with DevTools Console open. | **Expected:** Zero React warnings on form inputs.<br>**Actual (R2):** Console logs: `You provided a 'checked' prop to a form field without an 'onChange' handler. This will render a read-only field.` | Low | **Open** *(Observed in `CartItemVariant.test.jsx` on `Frontend-SWE` `7314188`)* |

---

## 4. Test Summary (UC-G3: Shopping Cart — UC-023)

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

```mermaid
flowchart LR
    R1["Round 1 Integration<br/>Cart & Routing Checks<br/>2 Defects Found"] --> FIX1["Fixes Merged<br/>FE e5552bc, 9fc849e<br/>BUG-007 & BUG-008 Closed"]
    FIX1 --> R2["Round 2 Live Execution<br/>12 Test Cases (UC-023)<br/>11 Pass · 1 Fail"]
    R2 --> OPEN["2 New Defects Logged<br/>BUG-009 (Medium, Open)<br/>BUG-010 (Low, Open)"]
```

| Feature / Functional Group | Use Case Covered | Total Test Cases | Round 2 Passed | Round 2 Failed | Pass Rate | Bugs Logged / Closed / Open |
| --- | --- | :---: | :---: | :---: | :---: | :---: |
| **FG-04 — Shopping Cart** | `UC-023` (*Manage Shopping Cart*) | **12** | **11** | **1** | **91.7%** | **4 Logged / 2 Closed / 2 Open** |
