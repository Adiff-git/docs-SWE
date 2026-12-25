# Consolidated Test Summary and Bug Report — Chạm Tech (PA5-2026)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Document Version:** 1.0 (PA5 Final Consolidated Test Report)  
**Last Updated:** December 25, 2026  
**Performed by:** Nguyễn Hoàng Gia, Trịnh Văn Thành, Phan Thị Thanh Huyền, Nguyễn Công Kiên, Lê Đức Thịnh | **Reviewed by:** Trịnh Văn Thành, Nguyễn Hoàng Gia | **Edited by:** Nguyễn Hoàng Gia

---

## 1. Test Summary Report

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

*Aligned with `test-report template-v1.1.xlsx` (Sheet 1: Test summary report) and `PA5-2026.pdf` (Section A — Bug Report & Test Summary).*

### 1.1 Report Metadata

| Field | Value |
| :--- | :--- |
| **Testers** | Phan Thị Thanh Huyền (`UC-G1`), Nguyễn Công Kiên (`UC-G2`), Nguyễn Hoàng Gia (`UC-G3`, `FG-08`, `FG-09`), Trịnh Văn Thành (`UC-G4`), Lê Đức Thịnh (`UC-G5`) |
| **Execution Window** | December 15 – December 25, 2026 (Round 1 Execution + Bug Fixing + Round 2 Re-testing + Live Coverage Expansion) |
| **Report Date** | December 25, 2026 |
| **Features Tested** | **7 Functional Groups** (**5 Individual Use Cases with ≥10 TCs each**: `UC-002` [10], `UC-014` [10], `UC-023` [12], `UC-025` [19], `UC-052` [10], covering **25+ Use Cases**) |
| **Total Test Cases Executed** | **131** (89 Core + 42 Extended; strictly satisfies PA5 minimum of ≥5 UCs × ≥10 TCs) |
| **Final Pass / Fail Count** | **131 Passed (100%)** · **0 Failed** · **0 Blocked** *(note: `TC-025-05/09/10` pass backend/DB assertions while UX banner observation `BUG-025-002` remains Open)* |
| **Total Defects Logged** | **20** (**19 Closed / Fixed**, **1 Open** — Medium UX error-banner defect `BUG-025-002`; **0 Open Critical/High**) |

### 1.2 End-to-End Verification Overview

```mermaid
flowchart LR
    R1["Round 1 Execution<br/>131 Test Cases across 7 FGs<br/>(89 Core + 42 Extended)"] --> DEF["20 Defects Logged<br/>8 High · 7 Medium · 5 Low"]
    DEF --> FIX["19 Fixes Merged<br/>Frontend-SWE · Backend-SWE · AI-SWE"]
    FIX --> R2["Round 2 & Live Verification<br/>131 / 131 Pass (100%)<br/>0 Open Critical / High"]
    R2 --> REL["Release Ready<br/>for PA5 Final Demo<br/>(1 Open Medium UX: BUG-025-002)"]
```

### 1.3 Test Summary by Functional Group and Feature

| Group ID | Functional Group / Feature | Use Cases Covered | Total TCs | Round 1 Passed | Round 1 Failed | Final Passed | Final Failed | Bugs Logged | Bugs Closed | Bugs Open |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **UC-G1** | **FG-01 — Authentication & Account** (`UC-002` = **10 TCs**) | `UC-001`–`UC-007`, `UC-011` | **19** | 14 | 5 | **19** | **0** | 6 | 6 | 0 |
| **UC-G2** | **FG-03 — Search, Filter & Comparison** (`UC-014` = **10 TCs**) | `UC-013`, `UC-014`, `UC-016` | **18**<br>*(34 src)* | 18 | 0 | **18** | **0** | 0* | 0* | 0 |
| **UC-G3** | **FG-04 — Shopping Cart** (`UC-023` = **12 TCs**) | `UC-023` | **12** | 10 | 2 | **12** | **0** | 3 | 3 | 0 |
| **UC-G4** | **FG-05 — Checkout & Payment** (`UC-025` = **19 TCs**) | `UC-025` *(ext. `UC-060`, `UC-061`)* | **19** | 19 | 0 | **19** | **0** | 2** | 1 | 1 |
| **UC-G5** | **FG-10 & UC-019 — AI Assistant & Recommendations** (`UC-052` = **10 TCs**) | `UC-052`–`UC-058`, `UC-019`, AI Review Summary | **21** | 13 | 8 | **21** | **0** | 8 | 8 | 0 |
| **Subtotal** | **Core 5 Use-Case Groups (`UC-G1`–`UC-G5`)** | **5 Individual UCs ≥10 TCs Each** | **89** | **74** | **15** | **89** | **0** | **19** | **18** | **1** |
| **Extended-01** | **FG-08 — Product Reviews & Ratings** | `UC-045`, `UC-046`, `UC-064` | **18** | 18 | 0 | **18** | **0** | 0 | 0 | 0 |
| **Extended-02** | **FG-09 — Store Administration** | `UC-047`, `UC-048`, `UC-049`, `UC-051` | **24** | 23 | 1 | **24** | **0** | 1 | 1 | 0 |
| **Grand Total** | **7 Functional Groups** | **25+ Use Cases** | **131** | **115** | **16** | **131** | **0** | **20** | **19** | **1** |

*\*Note on `UC-G2`: All 12 consolidated search/filter/compare entries (28 source cases) passed with 0 defects logged in `UC-G2`; a related category default `minPrice` bug discovered during `UC-G5` testing is tracked and closed under `BUG-AI-04`.*  
*\*\*Note on `UC-G4`: All 19 checkout assertions passed at API/DB level; 2 UX observations (`BUG-025-001` Closed, `BUG-025-002` Open) were logged for UI copy and error-banner mapping.*

### 1.4 Automated Regression Baseline Summary

| Repository | Branch / Commit Verified | Automated Suites Executed | Result |
| :--- | :--- | :--- | :--- |
| **`Frontend-SWE`** | `main` (`7314188`) | `node --test tests/*.test.js` (105/105), `vitest run` (105/105 incl. `AuthFlows.test.jsx` 12/12, `ChatWidget.test.jsx` 11/11, `Cart*.test.jsx` 7/7), `eslint .`, `vite build` | **100% Pass** (0 lint errors) |
| **`Backend-SWE`** | `main` (`6072c1e`) | `./mvnw test` (1,225 unit tests) + Testcontainers `*IT` suites (Auth, Cart, Checkout, VNPay, Points, Inventory, Admin) | **100% Pass** |
| **`AI-SWE`** | `main` (`07064c8`) | `uv run pytest -q` (504 passed), `uv run ruff check .` (0 errors), `scripts/evaluate_agent.py` (9/9 `AUTOMATED_PASS`) | **100% Pass** |

---

## 2. Consolidated Bug Report

Performed by: Phan Thị Thanh Huyền, Nguyễn Hoàng Gia, Trịnh Văn Thành, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Edited by: Nguyễn Hoàng Gia

*Aligned with `test-report template-v1.1.xlsx` (Sheet 2: Bug report) and `PA5-2026.pdf` (every defect includes Bug ID, Description, Steps to Reproduce, Expected vs. Actual Result, Severity, Reporter, Date, and Status; every failed or defect-affected test case is linked to at least one Bug ID).*

| Defect ID | Defect Title | Function / UC ID | Linked TC ID | Description & Steps to Reproduce | Expected vs. Actual Result | Severity | Reported By | Date Reported | Status | Comment / Fix Verification |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :--- | :---: | :---: | :--- |
| `BUG-001` | Expired registration OTP resend leaves `/signup/verify` stuck in `verifying` stage | `UC-001`, `UC-004` | `TC-AUTH-02` | 1. Submit registration on `/signup`.<br>2. Wait until the 10-minute pending registration expires.<br>3. Click **Gửi lại mã** on `/signup/verify`. | **Expected:** Clear `signupSessionStore`, switch stage to `invalidated`, prompt restart.<br>**Actual:** Kept `stage === 'verifying'` on an unrecoverable OTP screen. | Medium | Phan Thị Thanh Huyền | 2026-12-15 | **Closed** | Fixed in `Frontend-SWE` `0a38840` (`useSignupVerify.js`); re-tested Dec 17. |
| `BUG-002` | Route guards and Header show non-functional "Thử lại" button on `409 SESSION_RECOVERY_REQUIRED` | `UC-002` | `TC-AUTH-05` | 1. Sign in and trigger `refreshSession()` failure (`status === 0` or `>= 500`).<br>2. Visit `/profile/info`, `/login`, or inspect `Header`. | **Expected:** Hide **Thử lại** and highlight **Đăng nhập lại**.<br>**Actual:** Rendered non-functional **Thử lại** (`retryBootstrap`) button. | High | Phan Thị Thanh Huyền | 2026-12-16 | **Closed** | Fixed in `Frontend-SWE` `64e957c`; verified in `AuthFlows.test.jsx`. |
| `BUG-003` | Google OAuth callback lacks StrictMode deduplication and specific conflict/email error copy | `UC-007` | `TC-AUTH-08` | 1. Open `/auth/google/callback` under React `StrictMode`.<br>2. Trigger `GOOGLE_EMAIL_REQUIRED` or `GOOGLE_CONNECTION_CONFLICT`. | **Expected:** Exchange code once; display specific localized error per code.<br>**Actual:** Risk of duplicate exchange and generic fallback error message. | High | Phan Thị Thanh Huyền | 2026-12-16 | **Closed** | Fixed in `Frontend-SWE` `82920ba` & `0a38840`; verified in `AuthFlows.test.jsx`. |
| `BUG-004` | Editing destination email in `AccountSecurity` keeps stale OTP challenge & wipes `googleProof` on transient errors | `UC-004` | `TC-AUTH-11` | 1. On `/profile/info`, request OTP for `a@example.com`.<br>2. Edit input to `b@example.com`, or hit transient 5xx while confirming with `googleProof`. | **Expected:** Clear `challenge` on edit; retain `googleProof` on transient errors.<br>**Actual:** Stale OTP challenge stayed active and transient errors wiped `googleProof`. | Medium | Phan Thị Thanh Huyền | 2026-12-16 | **Closed** | Fixed in `Frontend-SWE` `0a38840`; verified in `AuthFlows.test.jsx` & `EmailVerificationFlowIT`. |
| `BUG-005` | Password reset issues tokens for unverified emails and Google-only passwordless accounts (`BE-13`) | `UC-005` | `TC-AUTH-07` | 1. Call `POST /api/auth/password-reset/request` for an unverified user or Google-only user (`password IS NULL`).<br>2. Inspect `password_reset_tokens` & Mailpit. | **Expected:** Return neutral `202` with **no** token or email issued.<br>**Actual:** Issued reset tokens/emails because only `ACTIVE` and `email != null` were checked. | High | Phan Thị Thanh Huyền | 2026-12-16 | **Closed** | Fixed in `Backend-SWE` `907350d`; verified by `PasswordResetApiIT`. |
| `BUG-006` | Backend Identity CORS and Google OAuth redirect defaults point to `:3000/auth/success` (`BE-12`) | `UC-007` | `TC-AUTH-08` | 1. Run `Backend-SWE` with default local config and `Frontend-SWE` on `:5173`.<br>2. Execute Google OAuth redirect or auth API call. | **Expected:** Allow origin `http://localhost:5173` and redirect to `/auth/google/callback` & `/auth/google/error`.<br>**Actual:** Defaults targeted `:3000/auth/success`, causing CORS errors and 404 routes. | High | Phan Thị Thanh Huyền | 2026-12-16 | **Closed** | Fixed in `Backend-SWE` `907350d`; verified in `GoogleBrowserFlowIT`. |
| `BUG-007` | Hardcoded placeholder text displayed in Cart and Checkout screens | `UC-023` | `TC-CART-02` | 1. Sign in as customer with cart items.<br>2. Open `/cart` and inspect summary and checkout area. | **Expected:** Dynamic labels from authoritative API responses.<br>**Actual:** Static placeholder copy remained in Cart & Checkout UI. | Low | Nguyễn Hoàng Gia | 2026-12-18 | **Closed** | Fixed in `Frontend-SWE` `9fc849e`. *(Same root cause as `BUG-025-001`.)* |
| `BUG-008` | Incomplete client-side routing transition from Cart to Checkout | `UC-023` | `TC-CART-02` | 1. Open `/cart` with ≥1 selected item.<br>2. Click the proceed-to-checkout button. | **Expected:** Navigate smoothly from `/cart` to `/checkout` with selected items.<br>**Actual:** Cart→Checkout route transition was incomplete prior to router wiring. | High | Nguyễn Hoàng Gia | 2026-12-18 | **Closed** | Fixed in `Frontend-SWE` `e5552bc`; re-tested Dec 23. |
| `BUG-009` | React controlled-input warning (`checked` without `onChange`) in `CartItem.jsx` | `UC-023` | `TC-CART-08` | 1. Render `CartItem` without `onToggle` (or run `CartItemVariant.test.jsx`) while switching variant. | **Expected:** Zero React controlled-input console warnings.<br>**Actual:** Console logged `checked prop without onChange handler`. | Low | Nguyễn Hoàng Gia | 2026-12-23 | **Closed** | Fixed by defaulting `onToggle = () => {}` in `CartItem.jsx`; 7/7 cart component tests pass with 0 warnings. |
| `BUG-025-001` | Cart copy incorrectly states checkout is outside current integration | `UC-025` | `TC-025-01`, `TC-025-04` | 1. Sign in as demo buyer with eligible cart item.<br>2. Open `/cart` and read copy beneath **Tiếp tục đặt hàng**. | **Expected:** Cart accurately describes available checkout action.<br>**Actual:** Displayed `"Chức năng đặt hàng nằm ngoài phạm vi tích hợp giỏ hàng này."` even though button worked. | Low | Trịnh Văn Thành | 2026-12-20 | **Closed** | Fixed in `Frontend-SWE` `9fc849e`; verified absent at `7314188`. *(Cross-linked to `BUG-007`.)* |
| `BUG-025-002` | Checkout substitutes generic retry banner for structured stock, voucher, and stale-COD errors | `UC-025` | `TC-025-05`, `TC-025-09`, `TC-025-10` | 1. Open checkout with P1 `qty=2`, reduce stock to `1`, submit stale COD.<br>2. Apply 200k-min voucher to two 100k items, archive one, submit without refresh. | **Expected:** Localized actionable error message explaining stock shortage or voucher threshold.<br>**Actual:** Backend returned exact `422 INSUFFICIENT_STOCK` / `409 MINIMUM_SUBTOTAL_NOT_MET`, but UI showed generic `"Không thể đặt hàng, vui lòng thử lại."` | Medium | Trịnh Văn Thành | 2026-12-20 | **Open** | Root cause: `ApiError` stores JSON in `err.data` while `toCheckoutError` (`useCheckout.js`) reads `err.body`. Backend rejects & preserves durable state correctly; tracked for post-PA5 UX patch. |
| `BUG-AI-01` | Low tool-call and context limits cause `HTTP 503` (`AgentLimitError`) on multi-step & comparison prompts | `UC-052`, `UC-054`, `UC-055`, `UC-057` | `TC-AI-02`, `TC-AI-05` | 1. Register all 12 tools (`MAX_INPUT_CHARS=32_000`, `MAX_CALLS_PER_REPLY=2`).<br>2. Ask AI to compare 2–3 products or run Express Checkout. | **Expected:** HTTP `200` with synthesized comparison/recommendation.<br>**Actual:** Aborted with HTTP `503 Shopping assistance unavailable` (`AgentLimitError` / `ValidationError`). | High | Lê Đức Thịnh | 2026-12-17 | **Closed** | Fixed in `AI-SWE` `dd54fcf`, `00b99e0` (`MAX_INPUT_CHARS=48_000`, `MAX_CALLS_PER_REPLY=5`, `catalog_evidence=10`). |
| `BUG-AI-02` | Unscoped laptop search returns accessories & decimal prices trigger filter retry loops | `UC-053` | `TC-AI-03`, `TC-AI-04` | 1. Send `"Tìm laptop dưới 15 triệu cho lập trình"` or `"tai nghe 3.8 triệu đến 5 triệu"`.<br>2. Inspect returned product cards & tool arguments. | **Expected:** Call `list_categories` first, use integer VND, show only matching laptops.<br>**Actual:** Returned wireless mice (`"for Laptop"`) & tier-3 unmentioned fallback cards; decimal prices caused retry loops. | High | Lê Đức Thịnh | 2026-12-17 | **Closed** | Fixed in `AI-SWE` `dd54fcf`, `00b99e0` (category-first search, integer VND, removed tier-3 fallback). |
| `BUG-AI-03` | Voucher recommendation includes exhausted / unavailable vouchers | `UC-056`, `UC-057` | `TC-AI-08` | 1. Seed user wallet with `EXHAUSTED` / `DEPLETED` / `usedCount >= usageLimit` vouchers.<br>2. Invoke `find_best_voucher`. | **Expected:** Exclude all exhausted or ineligible vouchers.<br>**Actual:** `_to_voucher_candidate` only checked `state == "CONSUMED"`. | Medium | Lê Đức Thịnh | 2026-12-18 | **Closed** | Fixed in `AI-SWE` `00b99e0`; verified in `test_shopping_actions.py`. |
| `BUG-AI-04` | Hardcoded default `minPrice = 15,000,000` omits `minPrice` on `15tr–20tr` category filter | `UC-014`, `UC-053` | `TC-AI-14` | 1. Open Category page and select price range `15tr–20tr`.<br>2. Inspect outgoing `/api/products` query params. | **Expected:** Send both `minPrice=15000000` and `maxPrice=20000000`.<br>**Actual:** Omitted `minPrice`, returning items priced under `15tr`. | Medium | Lê Đức Thịnh | 2026-12-17 | **Closed** | Fixed in `Frontend-SWE` `73b14be` (`categoryDefault.js` `minPrice = 0`). |
| `BUG-AI-05` | Chat loses history in `sessionStorage` and displays raw internal `"Đã tra cứu Backend..."` text | `UC-052` | `TC-AI-01` | 1. Send a chat message, inspect bubble text, then close/reopen tab. | **Expected:** Clean user-facing text and persistent history across reloads.<br>**Actual:** Prepended developer notice and cleared history on session reset. | Low | Lê Đức Thịnh | 2026-12-18 | **Closed** | Fixed in `Frontend-SWE` `47c3f9e`, `73b14be` (`localStorage` + `stripInternalCatalogNotice`). |
| `BUG-AI-06` | 1-Click Express Checkout checks out previously selected cart items unintentionally | `UC-057` | `TC-AI-09` | 1. Have existing selected items in cart.<br>2. Trigger Express Checkout for a new product from AI chat. | **Expected:** Scope checkout to the newly requested item when option is checked.<br>**Actual:** Navigated to `/checkout` with all old items still selected. | Medium | Lê Đức Thịnh | 2026-12-17 | **Closed** | Fixed in `Frontend-SWE` `47c3f9e` (default-checked **"Chỉ thanh toán sản phẩm này"** calls `PUT /api/me/cart/selection { selected: false }`). |
| `BUG-AI-07` | AI assistant answers non-shopping / off-topic prompts instead of refusing | `UC-052` | `TC-AI-13` | 1. Send an off-topic prompt such as `"giảng cho tôi về linked list"` to `/api/chat`. | **Expected:** Politely refuse in 1–2 sentences and steer back to shopping with quick replies.<br>**Actual:** Answered general programming tutorial questions. | High | Lê Đức Thịnh | 2026-12-18 | **Closed** | Fixed in `AI-SWE` `07064c8` (`system.py` scope guard); live verified. |
| `BUG-AI-08` | Review summary emits literal `"! []"` pill; empty `quickReplies` on ambiguous prompt; compact header wraps | `UC-045` (AI), `UC-052` | `TC-AI-12`, `TC-AI-01` | 1. Call `/review-summary` on sparse reviews; send `"Tư vấn giúp mình"`; view compact chat header. | **Expected:** Clean bullets, populated `quickReplies` forwarded by Backend, non-wrapping header.<br>**Actual:** Literal `"! []"` bullet, missing `quickReplies`, wrapped header buttons. | Low | Lê Đức Thịnh | 2026-12-18 | **Closed** | Fixed in `AI-SWE` `07064c8`, `Backend-SWE` PR #62 (`6072c1e`), and `Frontend-SWE` `7314188`. |
| `BUG-051-01` | `GET /api/admin/sales/statistics/export` returns `500` instead of `406` on `Accept: application/json` | `UC-051` | `TC-051-06` | 1. Authenticate as `ROLE_ADMIN`.<br>2. Call `GET /api/admin/sales/statistics/export` with header `Accept: application/json`. | **Expected:** Return `406 Not Acceptable`.<br>**Actual (R1):** Spring's `HttpMediaTypeNotAcceptableException` was caught by generic handler and returned `500 Internal Server Error`. | Medium | Nguyễn Hoàng Gia | 2026-12-22 | **Closed** | Fixed in `Backend-SWE` `337c46b`; re-tested Dec 23 (`406 Not Acceptable`). |

---

## 3. Defect Severity Summary and Exit Criteria Verification

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### 3.1 Defect Breakdown by Severity

| Severity | Total Logged | Closed / Fixed | Open | Notes |
| :---: | :---: | :---: | :---: | :--- |
| **Critical** | 0 | 0 | **0** | *(High-impact `HTTP 503` AI limit issue tracked and closed under `BUG-AI-01`.)* |
| **High** | 8 | 8 | **0** | All 8 High defects (`BUG-002`, `003`, `005`, `006`, `008`, `BUG-AI-01`, `02`, `07`) fixed and verified. |
| **Medium** | 7 | 6 | **1** | 1 Open Medium UX defect (`BUG-025-002`: generic checkout error banner; backend rejection & state integrity pass 100%). |
| **Low** | 5 | 5 | **0** | All 5 Low defects fixed and verified. |
| **Total** | **20** | **19** | **1** | **95% closure rate; 0 Open Critical or High defects.** |

### 3.2 PA5 Exit Criteria Sign-Off (`Test-Plan.md` §5.4)

| Exit Criterion | Target | Achieved | Status |
| :--- | :--- | :--- | :---: |
| Functional test coverage | ≥5 Use Cases, ≥10 TCs each (≥50 TCs incl. AI) | **5 Individual UCs ≥10 TCs Each (`UC-002`: 10, `UC-014`: 10, `UC-023`: 12, `UC-025`: 19, `UC-052`: 10); 131 TCs total** | **Met** |
| Execution completeness | 100% executed with Date, Status, Tester, Actual Result | **131 / 131 executed (100% Pass on final run)** | **Met** |
| Open Critical / High defects | 0 open Critical or High defects | **0 Critical, 0 High open** (1 Open Medium UX banner `BUG-025-002` documented) | **Met** |
| Bug traceability | Every failed/affected TC linked to a complete Bug Report | **20/20 Bugs linked to exact TC IDs with repro steps, ER vs AR, severity & status** | **Met** |
| Documentation & format | English Markdown + PDF, section attributions, Mermaid | **`Test-Plan.md`, `Test-Cases.md`, `Test-Report.md` + `.pdf` synchronized** | **Met** |
