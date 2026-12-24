# UC-G5: AI Chatbot, Shopping Actions & Recommendations (FG-10, UC-019) — Test Cases, Execution & Bug Report

**Project:** Chạm Tech — Single-vendor Electronics E-commerce Website  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Functional Group / Use Cases:** `FG-10` (`UC-052`–`UC-059`), `UC-019` (Recommendations), and Product Detail AI Review Summary  
**Assigned Owner:** Lê Đức Thịnh  
**Peer Reviewers:** Nguyễn Hoàng Gia, Trịnh Văn Thành  
**Last Updated:** December 24, 2026  
**Performed by:** Lê Đức Thịnh | **Reviewed by:** Nguyễn Hoàng Gia, Trịnh Văn Thành | **Edited by:** Lê Đức Thịnh

---

## 1. Spec Kit Review and Refinement Note

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia, Trịnh Văn Thành | Edited by: Lê Đức Thịnh

In accordance with PA5 Test Plan policy, Spec Kit rules and automated tests for AI features were audited and refined into human-verified functional and security test cases:

- **Spec Kit & Code Sources Reviewed:**
  - `AI-SWE/.specify/memory/constitution.md` and `AI-SWE/docs/api-contracts.md`.
  - `AI-SWE/tests/test_agent_tools.py`, `test_backend_products.py`, `test_shopping_pipeline.py`, `test_shopping_actions.py`, `test_tools.py`, `test_bundle_and_multimodal.py`, `test_review_summary.py`, and `AI-SWE/scripts/evaluate_agent.py`.
  - `Frontend-SWE/tests/components/ChatWidget.test.jsx` (`11/11` tests).
  - `Backend-SWE/docs/chat.md` (`/api/chat` gateway contract on `main` @ `61daa0c`).
- **Key Refinements & Corrections Applied:**
  1. **Parallel Tool-Call & Evidence Limits (`TC-AI-05`):** Raised `MAX_CALLS_PER_REPLY` from `2` to `5` and `AgentResult.catalog_evidence` `max_length` from `4` to `10` so multi-product comparisons no longer throw `AgentLimitError` / `ValidationError` (HTTP `503`).
  2. **Context Budget Alignment (`TC-AI-02`):** Raised `MAX_INPUT_CHARS` from `32_000` to `48_000` after adding `plan_setup_bundle` and expanded system prompt guidance.
  3. **Category-First Search & Card Relevance (`TC-AI-03`):** Enforced `list_categories` before `search_products` and removed `tier 3` unmentioned fallback products from `select_recommended_product_ids` so irrelevant accessories are never shown for laptop queries.
  4. **Voucher Exhaustion Filtering (`TC-AI-08`):** Expanded `_to_voucher_candidate` beyond `state == "CONSUMED"` to exclude `EXHAUSTED`, `USED`, `REDEEMED`, `DEPLETED`, `UNAVAILABLE`, non-positive `remaining*` counters, `usedCount >= usageLimit`, and `usable/eligible/canRedeem === false`.
  5. **Scoped Express Checkout & Persistence (`TC-AI-01`, `TC-AI-09`):** Switched chat storage from `sessionStorage` to `localStorage`, stripped internal Backend notice prefixes from user-facing messages, appended hidden product IDs into chat history, and added single-item cart selection scoping on Express Checkout.
  6. **Multimodal Status Note:** Image upload (`images` field in `AI-SWE` `ChatRequest`) is verified directly on `AI-SWE` (`POST /api/v1/chat`), while the camera UI in `Frontend-SWE` is temporarily disabled until `Backend-SWE` forwards `images` through `/api/chat`.

---

## 2. Test Cases and Test Execution Results (FG-10 & UC-019)

**Execution Environment:**  
- `AI-SWE`: `main` @ `07064c8` (Python 3.12 + FastAPI, `http://127.0.0.1:8000`, `gpt-4.1-mini`).  
- `Backend-SWE`: `main` @ `6072c1e` (`demo-v13`, Flyway V57, `http://127.0.0.1:18081`, forwards `quickReplies` per PR #62).  
- `Frontend-SWE`: `main` @ `7314188` (Vite + React, `http://localhost:5173/`).

**Automated Baseline Checks:**  
- `AI-SWE`: `uv run ruff check .` (0 errors), `uv run ruff format --check .` (105 files clean), `uv run pytest -q` (**504 passed, 1 warning**), `scripts/evaluate_agent.py` (9/9 `AUTOMATED_PASS`).  
- `Frontend-SWE`: `npx eslint` (0 errors on assistant & product detail files), `npx vitest run tests/components/ChatWidget.test.jsx` (**11/11 passed**).

| Test Case ID | Use Case | Title | Preconditions | Test Steps | Expected Result | Execution Date | Status | Actual Result | Linked Bug ID |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-AI-01` | `UC-052` | Chat SSE streaming, clean UX text, expandable panel & `localStorage` persistence | 3 servers running; user opens chat widget. | 1. Click **Mở rộng**. 2. Send a product query. 3. Reload browser tab. | Panel expands (`860px × 88vh`); response streams progressively without internal `"Đã tra cứu Backend..."` text; history persists after reload. | 2026-12-18 | Pass | Panel expands, tech notices stripped in both JSON and SSE, history stored in `localStorage` per `userId` (`ChatWidget.test.jsx` 11/11). | `BUG-AI-05` |
| `TC-AI-02` | `UC-052` | Context budget accommodates all tools (`MAX_INPUT_CHARS=48_000`) | All product & shopping action tools registered. | Send `"Tư vấn tai nghe chống ồn"` via `POST /api/chat`. | HTTP `200`, `catalogVerified: true`, no `AgentLimitError` / HTTP `503`. | 2026-12-17 | Pass | Returned `200 OK`, `catalogVerified: true`, 3 real headphone cards. | `BUG-AI-01` |
| `TC-AI-03` | `UC-053` | Category-first natural language laptop search | Catalog seeded with Laptop and Accessories categories. | Send `"Tìm laptop dưới 15 triệu cho lập trình"`. | Agent calls `list_categories` then `search_products` with Laptop `category` ID; displays only laptop cards (no accessories). | 2026-12-17 | Pass | Returned `200 OK`, `catalogVerified: true`, 3 real laptops (`Acer X360`, `Acer Nitro 5`, `HP 15.6" FHD`). | `BUG-AI-02` |
| `TC-AI-04` | `UC-053` | Integer VND price filter & anti-loop retry | User asks for headphones in `"3.8 triệu đến 5 triệu"` or `"tầm 3 triệu"`. | Send price-bounded query via `/api/chat`. | Tool uses integer VND (`3800000`, `5000000`); if 0 results or filter error, retries immediately and suggests 2–3 real products without asking permission loops. | 2026-12-17 | Pass | Backend filter verified (`minPrice=3800000&maxPrice=5000000` returned 3 items `4tr–4.5tr`); prompt enforces integer VND + immediate retry. | `BUG-AI-02` |
| `TC-AI-05` | `UC-055` | Multi-product comparison with ≥3 parallel tool calls | `MAX_CALLS_PER_REPLY=5` and `catalog_evidence` `max_length=10`. | Ask AI to fetch details and compare 2–3 products in one turn. | Agent executes parallel calls without hitting `AgentLimitError` or Pydantic `ValidationError`; returns comparison reply. | 2026-12-18 | Pass | Unit tests & config verified (`MAX_CALLS_PER_REPLY=5`, `catalog_evidence` `max_length=10`, 31/31 tests pass). | `BUG-AI-01` |
| `TC-AI-06` | `UC-054` | Bundle / Setup Planner within budget (`plan_setup_bundle`) | Catalog contains mice, keyboards, headsets. | Send `"Build giúp mình bộ setup gồm chuột, bàn phím và tai nghe với tổng ngân sách 3 triệu"`. | HTTP `200`, `catalogVerified: true`; returns 3 in-stock items totaling ≤ 3,000,000 VND with remaining budget; handles missing slots & over-budget fallback. | 2026-12-16 | Pass | Live `/api/chat` returned `200 OK`, `catalogVerified: true`, 3 real products within 3M VND; unit tests cover over-budget & missing slot. | — |
| `TC-AI-07` | `UC-056` | Manage cart & retain cart-product context | Logged-in user added a laptop to cart. | Send `"kiểm tra sản phẩm này cho tôi"` or ask to add a product. | Agent calls `get_my_cart` to identify the item and `get_product_details` for specs; `ADD_TO_CART` emits a confirmation card without mutating cart directly. | 2026-12-18 | Pass | Prompt enforces `get_my_cart` fallback; hidden `[Sản phẩm đã gợi ý: #id Tên]` stored in `history`; `ChatWidget.test.jsx` verifies confirm/cancel card. | — |
| `TC-AI-08` | `UC-057` | Best voucher evaluation excludes exhausted/inactive vouchers | User has active, expired, and exhausted vouchers. | Invoke `find_best_voucher` / `preview_prices_with_vouchers`. | Excludes `CONSUMED`, `EXHAUSTED`, `USED`, `REDEEMED`, `DEPLETED`, `UNAVAILABLE`, `remaining* <= 0`, `usedCount >= usageLimit`, and `usable/eligible === false`. | 2026-12-18 | Pass | `_to_voucher_candidate` updated; `tests/test_shopping_actions.py` passes all cases. | `BUG-AI-03` |
| `TC-AI-09` | `UC-057` | 1-Click Express Checkout scopes checkout to requested item | User cart already contains old selected items. | Trigger Express Checkout card (`ADD_TO_CART` + `APPLY_VOUCHER` + `PLACE_ORDER`) with checkbox **Chỉ thanh toán sản phẩm này** checked. | Calls `PUT /api/me/cart/selection { selected: false }` before adding item, selects only the new item, applies best voucher, and navigates to `/checkout`. | 2026-12-17 | Pass | Checkbox enabled by default in `ChatWidget.jsx`; `executePendingAction` handles scoped selection; `ChatWidget.test.jsx` passes Express Checkout flow. | `BUG-AI-06` |
| `TC-AI-10` | `UC-058` | Order status inquiry (`get_my_orders`) | Logged in as `demo_orders`. | Ask AI about recent order status. | Calls `get_my_orders` using forwarded auth header and summarizes status without exposing other users' data. | 2026-12-16 | Pass | Live verified against `demo_orders` on `Backend-SWE` `18081`. | — |
| `TC-AI-11` | `UC-019` | Protected recommendation endpoint (`/internal/recommendations`) | `X-Recommendation-Key` configured. | Send recommendation scoring request with & without valid key; test oversized payload. | Valid key returns ranked scores; missing/invalid key returns `401`/`403`; oversized (>12 MB) returns `413`. | 2026-12-16 | Pass | Verified in `AI-SWE` automated suite (`middleware` enforces key and byte limit). | — |
| `TC-AI-12` | Product AI | AI Customer Review Summary card & 30-min cache | Product `0014679f-27bd-5eda-99d5-574a43143f5a` has 915 reviews. | 1. Call `GET /api/v1/products/{id}/review-summary`. 2. Open product detail page. 3. Repeat call. | First call returns Vietnamese `summary`, `pros`, `cons` (`cached: false`); repeat returns `cached: true`; UI displays card above review list; skips LLM if 0 reviews. | 2026-12-17 | Pass | Live API returned `average_rating: 4.63`, `review_count: 915`, 3 pros, 2 cons; `test_review_summary.py` 2/2 passed; `eslint` 0 errors. | — |
| `TC-AI-13` | `UC-052` | Security: strict schema validation & read-only tool boundary | Direct request to `AI-SWE` `/api/v1/chat`. | Send unknown JSON field, invalid image URL (`http://` or `data:text/html`), or prompt injection inside review comment. | Returns safe `422` (`"Invalid chat input"`, no echoed input); rejects invalid image MIME/protocol; agent ignores instructions inside untrusted review comments. | 2026-12-17 | Pass | `safe_validation_error` masks unknown field names; `test_bundle_and_multimodal.py` verifies image validation; `review_summary.py` isolates comments. | — |
| `TC-AI-14` | `UC-053` | Multimodal image search (`AI-SWE` direct) & Frontend price filter | `AI-SWE` running on `8000`; `Frontend-SWE` running on `5173`. | 1. POST valid base64 PNG to `AI-SWE /api/v1/chat` with `images`. 2. Filter category page `15tr–20tr`. | `AI-SWE` accepts `data:image/png;base64,...` and calls `search_products`; category filter sends both `minPrice=15000000` and `maxPrice=20000000`. *(Camera UI deferred pending Backend gateway `images` forwarding.)* | 2026-12-17 | Pass | `AI-SWE` returned `200 OK`, `catalog_verified: true`; `categoryDefault.js` `minPrice` fixed to `0`. | `BUG-AI-04` |

---

## 3. Bug Report Summary

| Bug ID | Severity | Area | Root Cause | Fix Applied | Commit / Verification | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `BUG-AI-01` | High | `AI-SWE` (`orchestrator.py`, `conversation.py`) | `MAX_INPUT_CHARS = 32_000`, `MAX_CALLS_PER_REPLY = 2`, and `catalog_evidence max_length = 4` caused HTTP `503` on normal queries with 12 tools or ≥3 parallel comparison calls. | Raised `MAX_INPUT_CHARS = 48_000`, `MAX_CALLS_PER_REPLY = 5`, `catalog_evidence max_length = 10`. | `dd54fcf`, `00b99e0`; `31/31` tests & live `200 OK`. | Fixed |
| `BUG-AI-02` | High | `AI-SWE` (`system.py`, `service.py`) | Agent searched `"laptop lập trình"` without `category` ID, returning accessories; `select_recommended_product_ids` fell back to unmentioned `tier 3` products; decimal prices caused filter retry loops. | Mandated `list_categories` before `search_products`, enforced integer VND + immediate retry, removed `tier 3` fallback. | `dd54fcf`, `00b99e0`; live laptop query returned 3 laptops. | Fixed |
| `BUG-AI-03` | Medium | `AI-SWE` (`shopping_actions.py`) | `_to_voucher_candidate` only checked `state == "CONSUMED"`, allowing exhausted/unavailable vouchers to be recommended. | Added checks for `EXHAUSTED`/`USED`/`REDEEMED`/`DEPLETED`/`UNAVAILABLE`, `remaining* <= 0`, `usedCount >= usageLimit`, and `usable/eligible/canRedeem === false`. | `00b99e0`; `test_shopping_actions.py` passed. | Fixed |
| `BUG-AI-04` | Medium | `Frontend-SWE` (`categoryDefault.js`, `PriceRangeFilter.jsx`, `CategoryPage.jsx`) | Default `minPrice` was hardcoded to `15000000`, so `15tr–20tr` filter omitted `minPrice` from API request and returned items under `15tr`. | Changed default `minPrice` to `0` across category filter defaults and active-chip comparisons. | `73b14be`; `eslint` 0 errors. | Fixed |
| `BUG-AI-05` | Low | `Frontend-SWE` (`ChatWidget.jsx`, `assistantApi.js`) | Chat used `sessionStorage` (lost on tab close/network reset) and displayed internal `"Đã tra cứu Backend..."` prefixes to shoppers. | Migrated to `localStorage`, added `stripInternalCatalogNotice` (JSON & SSE), widened expanded panel to `860px × 88vh`. | `47c3f9e`, `73b14be`; `ChatWidget.test.jsx` 11/11. | Fixed |
| `BUG-AI-06` | Medium | `Frontend-SWE` (`ChatWidget.jsx`, `assistantApi.js`) | Express Checkout navigated to `/checkout` with previously selected cart items still selected, causing unintended multi-item checkout. | Added default-checked **"Chỉ thanh toán sản phẩm này"** option that clears old selections before adding/re-selecting the requested item. | `47c3f9e`; `ChatWidget.test.jsx` 11/11. | Fixed |
| `BUG-AI-07` | High | `AI-SWE` (`system.py`) | Agent answered non-shopping / off-topic questions (e.g., *"giảng cho tôi về linked list"*) without refusing. | Added strict scope guard in `system.py` refusing off-topic prompts in 1–2 sentences and steering back with `Gợi ý chọn nhanh:`. | `07064c8`; live verified against `/api/chat`. | Fixed |
| `BUG-AI-08` | Low | `AI-SWE` (`review_summary.py`, `service.py`) & `Frontend-SWE` (`ChatWidget.css`) | Review summary occasionally emitted literal `"! []"` pill; ambiguous `"Tư vấn giúp mình"` had empty `quickReplies`; compact header wrapped awkwardly with 3 buttons. | Filtered empty/placeholder bullets in `_clean_bullets`, added fallback `quick_replies` for unverified `?` replies, and enforced `flex-wrap: nowrap` / ellipsis on compact header. | `07064c8`, `7314188`; live & unit verified. | Fixed |
