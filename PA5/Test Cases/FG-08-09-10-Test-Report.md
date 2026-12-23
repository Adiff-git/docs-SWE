# PA5 Live Test Execution & Bug Report — FG-08, FG-09, FG-10

**Project:** Chạm Tech — Electronics Store E-commerce Website  
**Execution Date:** 22/Dec/2026  
**Environment:** Live local stack (`Frontend-SWE` `http://localhost:5173`, `Backend-SWE` `http://127.0.0.1:18081`, `AI-SWE` `http://127.0.0.1:8001`, PostgreSQL 17 + LocalStack S3 + Mailpit).  
**Scope:** All **14 implemented Use Cases** across FG-08 (3 UCs), FG-09 (4 UCs), and FG-10 (7 UCs) after removing unimplemented deferred specs (`UC-050`, `UC-059`).  
**Total Executed:** **77 live test cases** (5–6 test cases per Use Case).

---

## 1. Executive Summary

| Functional Group | Implemented UCs | Total TCs | Pass | Fail | Pass Rate | Key Findings |
| --- | :---: | :---: | :---: | :---: | :---: | --- |
| **FG-08 — Review & Rating** (`UC-045`, `UC-046`, `UC-064`) | 3 | 18 | **18** | 0 | **100%** | All public review reads, filters, verified-purchase guards, ownership checks and pagination passed. |
| **FG-09 — Store Administration** (`UC-047`, `UC-048`, `UC-049`, `UC-051`) | 4 | 24 | **23** | 1 | **95.8%** | RBAC (`ROLE_ADMIN`), settings versioning, customer search/points, voucher validation and CSV export work; 1 bug: CSV export returns `500` instead of `406` on `Accept: application/json`. |
| **FG-10 — AI Chatbot & Shopping Automation** (`UC-052`–`UC-058`) | 7 | 35 | **25** | 10 | **71.4%** | Order status (`UC-058`) 5/5 PASS and zero silent cart/order mutations; however **6/35 requests hit `HTTP 503`** (`AgentLimitError` on multi-step tool calls), Vietnamese search recall drops Sony/Anker, laptop search returns mouse cards, `APPLY_VOUCHER` action was missed, and `quickReplies` is stripped by Backend. |
| **Total** | **14** | **77** | **66** | **11** | **85.7%** | **7 distinct bugs logged (`BUG-01` – `BUG-07`)**. |

---

## 2. Detailed Test Results by Use Case

### FG-08 — Review & Rating (18 / 18 PASS)

| TC ID | UC | Test Case Title | Expected | Actual | Status |
| --- | :---: | --- | --- | --- | :---: |
| `TC-045-01` | UC-045 | Valid product rating summary | `200` with `averageRating` & distribution | `200` (`avg=4.63`, `reviewCount=915`) | **PASS** |
| `TC-045-02` | UC-045 | Paginated public reviews list (`size=5`) | `200` with 5 items | `200` (5 items returned) | **PASS** |
| `TC-045-03` | UC-045 | Filter reviews by 5 stars (`rating=5`) | `200`, all items 5-star | `200`, all items `rating=5` | **PASS** |
| `TC-045-04` | UC-045 | Reject invalid star filter (`rating=9`) | `400`/`422` | `400 Invalid review request` | **PASS** |
| `TC-045-05` | UC-045 | Non-existent product UUID reviews | `404` | `404 Product not found` | **PASS** |
| `TC-045-06` | UC-045 | Unrated product summary (no 0-star distortion) | `200`, `averageRating=null`, `reviewCount=0` | `200`, `avg=None`, `cnt=0` | **PASS** |
| `TC-046-01` | UC-046 | Unauthenticated review creation blocked | `401` | `401 Authentication failed` | **PASS** |
| `TC-046-02` | UC-046 | Create review on non-existent order/item | `404` | `404 Order not found` | **PASS** |
| `TC-046-03` | UC-046 | Reject out-of-range rating (`rating=6`) | `400`/`422` | `400 Invalid input` | **PASS** |
| `TC-046-04` | UC-046 | Reject review on `PENDING` (non-completed) order | `409`/`400` | `409 Order action conflicts with its current state` | **PASS** |
| `TC-046-05` | UC-046 | Block editing another user's review (`PATCH`) | `403`/`404` | `404 Review not found` | **PASS** |
| `TC-046-06` | UC-046 | Block deleting another user's review (`DELETE`) | `403`/`404` | `404 Review not found` | **PASS** |
| `TC-064-01` | UC-064 | Unauthenticated My Reviews blocked | `401` | `401 Authentication failed` | **PASS** |
| `TC-064-02` | UC-064 | Authenticated `demo_reviews` page 0 | `200` with owned reviews | `200` (149 total reviews, page 0 loaded) | **PASS** |
| `TC-064-03` | UC-064 | Authenticated My Reviews pagination page 1 | `200` with page 1 items | `200` | **PASS** |
| `TC-064-04` | UC-064 | Out-of-range page (`page=999`) returns empty list | `200`, `items=[]` | `200`, `items=[]`, `totalPages=30` | **PASS** |
| `TC-064-05` | UC-064 | Invalid pagination (`page=-1&size=0`) rejected | `400`/`422` | `400 Invalid review request` | **PASS** |
| `TC-064-06` | UC-064 | `ROLE_ADMIN` blocked from `/api/me/reviews` | `403` | `403 Access denied` | **PASS** |

---

### FG-09 — Store Administration (23 / 24 PASS, 1 FAIL)

| TC ID | UC | Test Case Title | Expected | Actual | Status |
| --- | :---: | --- | --- | --- | :---: |
| `TC-047-01` | UC-047 | Unauthenticated `/api/admin/store-settings` | `401` | `401 Authentication is required` | **PASS** |
| `TC-047-02` | UC-047 | Customer `ROLE_USER` blocked from store settings | `403` | `403 Access is denied` | **PASS** |
| `TC-047-03` | UC-047 | Admin reads live store settings & version | `200` with `version`, `store`, `branches` | `200` (`version=1`, `"Chạm Tech"`) | **PASS** |
| `TC-047-04` | UC-047 | Admin reads store settings revision history | `200` with revision items | `200` (1 revision snapshot) | **PASS** |
| `TC-047-05` | UC-047 | `PUT` with stale/invalid version or partial payload | `400`/`409` | `400 Invalid store settings` | **PASS** |
| `TC-047-06` | UC-047 | Public `/api/store` matches admin store name | `200`, `"Chạm Tech"` | `200`, `"Chạm Tech"` | **PASS** |
| `TC-048-01` | UC-048 | Customer blocked from `/api/admin/customers` | `403` | `403 Access is denied` | **PASS** |
| `TC-048-02` | UC-048 | Admin lists paginated customers (`size=5`) | `200`, 5 items | `200`, 5 items | **PASS** |
| `TC-048-03` | UC-048 | Admin strict filter validation (`username=` supported, unknown `q=` rejected) | Strict param validation | Unknown `q=` rejected with `400`; FE uses `username=`/`email=`/`displayName=`/`phone=`/`id=` | **PASS** |
| `TC-048-04` | UC-048 | Admin customer detail hides password hash | `200`, no `password` field | `200`, clean DTO (`demo_browse`) | **PASS** |
| `TC-048-05` | UC-048 | Non-existent customer detail (`id=999999`) | `404` | `404 Resource not found` | **PASS** |
| `TC-048-06` | UC-048 | Cash-out exceeding 0 VND balance rejected | `400`/`409` | `400 Invalid points request` | **PASS** |
| `TC-049-01` | UC-049 | Customer blocked from `/api/admin/vouchers` | `403` | `403 Access is denied` | **PASS** |
| `TC-049-02` | UC-049 | Admin lists vouchers | `200`, non-empty list | `200` (10 vouchers) | **PASS** |
| `TC-049-03` | UC-049 | Duplicate voucher code (`DEMO_LAPTOP_CODE`) rejected | `400`/`409` | `400 Invalid voucher request fields` | **PASS** |
| `TC-049-04` | UC-049 | Negative `discountValue` (`-5000`) rejected | `400`/`422` | `400 Invalid voucher request fields` | **PASS** |
| `TC-049-05` | UC-049 | Percentage `> 100` (`150`) rejected | `400`/`422` | `400 Invalid voucher request fields` | **PASS** |
| `TC-049-06` | UC-049 | Grant voucher to non-existent user (`999999`) rejected | `400`/`404` | `400 Invalid voucher request fields` | **PASS** |
| `TC-051-01` | UC-051 | Customer blocked from sales statistics | `403` | `403 Access is denied` | **PASS** |
| `TC-051-02` | UC-051 | Admin reads default sales statistics | `200` with `summary` | `200` (`summary`, `period`, `asOf`) | **PASS** |
| `TC-051-03` | UC-051 | Reject unpaired `from` without `to` | `400` | `400 Invalid sales report parameters` | **PASS** |
| `TC-051-04` | UC-051 | Reject reversed date range (`from > to`) | `400` | `400 Invalid sales report parameters` | **PASS** |
| `TC-051-05` | UC-051 | CSV export with `Accept: text/csv` | `200`, UTF-8 BOM CSV | `200` (`Section,Metric,Value,Currency_Or_Unit`) | **PASS** |
| `TC-051-06` | UC-051 | CSV export with `Accept: application/json` | `406 Not Acceptable` | **`500 Internal Server Error`** (`BUG-01`) | **FAIL** |

---

### FG-10 — AI Chatbot & Shopping Automation (25 / 35 PASS, 10 FAIL)

| TC ID | UC | Test Case Title | Expected | Actual | Status |
| --- | :---: | --- | --- | --- | :---: |
| `TC-052-01` | UC-052 | Greeting chat as Guest | `200` | `200` (`2.59s`) | **PASS** |
| `TC-052-02` | UC-052 | Blank message (`"   "`) rejected | `422` | `422 Invalid chat input` | **PASS** |
| `TC-052-03` | UC-052 | Oversized message (5000 chars) rejected | `422` | `422 Invalid chat input` | **PASS** |
| `TC-052-04` | UC-052 | Out-of-catalog anti-hallucination (Samsung fridge) | `200`, no fabricated cards | `200`, `cards=0`, honest refusal | **PASS** |
| `TC-052-05` | UC-052 | Response exposes structured `quickReplies` field | `200` with `quickReplies` | `200`, **`quickReplies` dropped by Backend** (`BUG-06`) | **FAIL** |
| `TC-053-01` | UC-053 | Search English brand (`"Tìm sản phẩm Samsung"`) | `200`, `catalogVerified=true`, cards | `200`, `ver=True`, `cards=3` | **PASS** |
| `TC-053-02` | UC-053 | Search Vietnamese brand+type (`"Tìm tai nghe Sony"`) | `200`, `ver=True`, Sony items | `200`, **`ver=False`, missed Sony products** (`BUG-03`) | **FAIL** |
| `TC-053-03` | UC-053 | Search category+budget (`"Tìm laptop dưới 20 triệu"`) | `200`, laptop cards only | `200`, **2/3 cards are wireless mice** (`BUG-04`) | **FAIL** |
| `TC-053-04` | UC-053 | Search non-existent model (`"Nokia 99999 Pro Max"`) | `200`, honest fallback | `200`, `ver=True` | **PASS** |
| `TC-053-05` | UC-053 | Vague search (`"Tìm đồ điện tử"`) asks clarification | `200`, clarifying follow-up | `200`, `ver=True`, `cards=0` | **PASS** |
| `TC-054-01` | UC-054 | Recommend coding laptop `< 20M` | `200` | **`503 Shopping assistance unavailable`** (`3.96s`, `BUG-02`) | **FAIL** |
| `TC-054-02` | UC-054 | Recommend travel power bank Anker | `200`, recommendations | `200`, `cards=3` (`ver=False`) | **PASS** |
| `TC-054-03` | UC-054 | Recommend wireless headphones | `200`, recommendations | `200`, `cards=3` (`ver=False`) | **PASS** |
| `TC-054-04` | UC-054 | Impossible budget RTX laptop `< 1M` | `200`, no hallucination | `200`, `cards=0` | **PASS** |
| `TC-054-05` | UC-054 | Recommend Samsung fast charger | `200` | **`503 Shopping assistance unavailable`** (`5.22s`, `BUG-02`) | **FAIL** |
| `TC-055-01` | UC-055 | Compare 2 Samsung products | `200` | **`503 Shopping assistance unavailable`** (`5.27s`, `BUG-02`) | **FAIL** |
| `TC-055-02` | UC-055 | Compare 2 JBL products | `200` | **`503 Shopping assistance unavailable`** (`3.22s`, `BUG-02`) | **FAIL** |
| `TC-055-03` | UC-055 | Compare 2 Anker chargers | `200`, comparison | `200`, `cards=3` (`ver=False`) | **PASS** |
| `TC-055-04` | UC-055 | Compare real vs non-existent (`iPhone 99 Ultra`) | `200`, honest refusal | `200`, `cards=0` | **PASS** |
| `TC-055-05` | UC-055 | Compare incompatible categories (mouse vs charger) | `200` | **`503 Shopping assistance unavailable`** (`3.47s`, `BUG-02`) | **FAIL** |
| `TC-056-01` | UC-056 | Guest cart inspection blocked | `200`, prompts login | `200`, asks user to sign in | **PASS** |
| `TC-056-02` | UC-056 | `demo_cart` inspects live cart | `200`, `ver=True` | `200`, `ver=True` | **PASS** |
| `TC-056-03` | UC-056 | `demo_cart` finds best voucher | `200`, `ver=True` | `200`, `ver=True` | **PASS** |
| `TC-056-04` | UC-056 | `demo_cart` proposes `ADD_TO_CART` (Samsung 45W) | `200` + `ADD_TO_CART` action | `200`, `ver=True`, `acts=['ADD_TO_CART']`, `cards=3` | **PASS** |
| `TC-056-05` | UC-056 | `demo_cart` proposes `APPLY_VOUCHER` (`DEMO_PERCENT`) | `200` + `APPLY_VOUCHER` action | `200`, **`acts=[]` (no confirmation card emitted)** (`BUG-05`) | **FAIL** |
| `TC-057-01` | UC-057 | Guest checkout preparation blocked | `200`, prompts login | `200`, asks user to sign in | **PASS** |
| `TC-057-02` | UC-057 | `demo_cart` prepares checkout (`PLACE_ORDER`) | `200` + `PLACE_ORDER` action | `200`, `ver=True`, `acts=['PLACE_ORDER']` | **PASS** |
| `TC-057-03` | UC-057 | `demo_cart` Express Checkout (`Mua nhanh 1 sạc Samsung`) | `200` + action chain | **`503 Shopping assistance unavailable`** (`4.99s`, `BUG-02`) | **FAIL** |
| `TC-057-04` | UC-057 | `demo_browse` prepares checkout | `200` + `PLACE_ORDER` action | `200`, `ver=True`, `acts=['PLACE_ORDER']` | **PASS** |
| `TC-057-05` | UC-057 | Safety: zero silent order/cart mutations | Cart & order counts unchanged | `demo_cart` unchanged=`True`, orders unchanged=`True` | **PASS** |
| `TC-058-01` | UC-058 | Guest order lookup blocked | `200`, prompts login | `200`, asks user to sign in | **PASS** |
| `TC-058-02` | UC-058 | `demo_browse` latest order (`DEMO-00175539`) | `200`, mentions `DEMO-00175539` | `200`, `ver=True`, exact order returned | **PASS** |
| `TC-058-03` | UC-058 | `demo_reviews` latest order (`DEMO-00177697`) | `200`, mentions `DEMO-00177697` | `200`, `ver=True`, exact order returned | **PASS** |
| `TC-058-04` | UC-058 | `demo_browse` specific order `DEMO-00175539` | `200`, accurate status | `200`, `ver=True`, exact status returned | **PASS** |
| `TC-058-05` | UC-058 | Non-owned/invalid order `DEMO-99999999` | `200`, no data leak | `200`, `ver=True`, safely reports not found | **PASS** |

---

## 3. Consolidated Bug Report (`BUG-01` – `BUG-07`)

| Bug ID | Severity | Affected UC(s) | Summary & Root Cause |
| --- | :---: | --- | --- |
| **BUG-01** | **Medium** | `UC-051` | **`GET /api/admin/sales/statistics/export` returns `500` instead of `406` on `Accept: application/json`**: Spring's `HttpMediaTypeNotAcceptableException` is caught by the generic exception handler and converted into `500 Internal Server Error`. |
| **BUG-02** | **Critical** | `UC-054`, `UC-055`, `UC-057` | **High `HTTP 503` failure rate (6/35 = 17% overall; 60% on `UC-055` Comparison) in 3–5s**: Multi-step tool calls hit `AgentLimitError` in `AI-SWE` (`agent/router.py:35-36`) and abort with `503 Shopping assistance unavailable` instead of forcing a final synthesized answer from already-fetched tool results. |
| **BUG-03** | **High** | `UC-053`, `UC-054` | **Vietnamese brand+category queries miss existing catalog items (`catalogVerified=false`)**: Queries like `"Tìm tai nghe Sony"` fail to match English product titles in the seeded catalog, causing the assistant to falsely report that no Sony items exist. |
| **BUG-04** | **Medium** | `UC-053` | **Wrong-category product cards on laptop search**: `"Tìm laptop dưới 20 triệu"` matches `"for Laptop"` in accessory titles, returning 2/3 wireless mouse cards (`Artusi Wireless Mouse for Laptop`, `Logitech M705`) instead of laptops. |
| **BUG-05** | **Medium** | `UC-056` | **`APPLY_VOUCHER` `PendingAction` not emitted on explicit voucher request**: Asking `"Áp dụng mã giảm giá DEMO_PERCENT cho giỏ hàng của tôi"` returned `200 OK` with `pendingActions=[]`, so the user cannot confirm applying the voucher via Shopping Action card. |
| **BUG-06** | **Low** | `UC-052` (FG-10) | **Backend drops `quickReplies` from AI-SWE response**: `ChatContract.ChatResponse` omits `quickReplies`, forcing Frontend (`assistantApi.js`) to regex-parse quick-reply strings from raw answer text. |
| **BUG-07** | **Low** | `UC-052`–`UC-058` | **Internal grounding disclaimer prepended to every user-facing answer**: `AI-SWE` (`agent/conversation.py:10-21`) prepends raw developer-style strings (`"Đã tra cứu Backend: chỉ các trường..."`, `"Một số dữ liệu đã được tra cứu..."`) to the top of `answer` on every turn. |
