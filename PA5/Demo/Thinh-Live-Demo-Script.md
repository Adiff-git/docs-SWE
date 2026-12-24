# Live Demo Script — AI Assistant & Technical Overview (4–5 Minutes)

**Presenter:** Lê Đức Thịnh  
**Target Duration:** 4–5 minutes  
**Pre-Demo Checklist:**
- `Backend-SWE` (`main` @ `61daa0c`) running on `http://127.0.0.1:18081` (`demo-v10`, `backend_ready: true`)
- `AI-SWE` (`feat/bundle-planner-multimodal`) running on `http://127.0.0.1:8000` (`gpt-4.1-mini`, `MAX_TOOL_ROUNDS=5`, `MAX_CALLS_PER_REPLY=5`, `MAX_INPUT_CHARS=48_000`)
- `Frontend-SWE` (`feat/bundle-planner-multimodal`) running on `http://localhost:5173/`
- Logged in as demo customer (`demo_vouchers`)

---

## Part 1: Technical Overview (1.5 minutes)

1. **Tech Stack & 3-Service Architecture (30s):**
   - **Frontend (`Frontend-SWE`)**: React + Vite, communicates with Backend gateway (`/api/*`) and AI Review Summary endpoint (`/api/v1/products/{id}/review-summary`).
   - **Backend (`Backend-SWE`)**: Spring Boot + PostgreSQL (Flyway V55) + LocalStack S3; owns authentication, catalog, cart, vouchers, orders, and `/api/chat` gateway.
   - **AI Service (`AI-SWE`)**: Python 3.12 + FastAPI (`uv`), stateless LLM orchestrator (`ShoppingAgent`) + hybrid recommendation engine (`/internal/recommendations`).
2. **C4 Architecture & Safety Guardrails (30s):**
   - Show **System Context** & **AI Component Diagram** (`PA5/Architecture/AI-Architecture-Update-PA5.md`): `ShoppingAgent` uses an allowlisted, typed `ToolRegistry` with strict Pydantic schemas (`strict=True`, `extra="forbid"`, `Decimal` money).
   - **Human-in-the-loop safety:** AI never mutates cart or orders directly; it returns `PendingAction` cards (`ADD_TO_CART`, `APPLY_VOUCHER`, `PLACE_ORDER`) requiring explicit user confirmation.
3. **Spec Kit Workflow (30s):**
   - All 3 repos share `.specify/memory/constitution.md` and feature specs, keeping API contracts synced and backed by automated `pytest` suites + `scripts/evaluate_agent.py`.

---

## Part 2: Live Demo — AI Assistant & Product AI Features (3 minutes)

1. **Smart Category-First Search & Expandable Chat UI (45s):**
   - Open the AI Chatbot widget → click **Mở rộng** to expand the panel (`860px × 88vh`).
   - Type: `"Tìm laptop dưới 15 triệu cho lập trình"`.
   - Highlight: AI calls `list_categories` → `search_products` (strictly Laptop category, no irrelevant accessories), hides internal tech notices, streams response smoothly, shows up to 3 verified product cards and clickable **Quick Reply** chips.
2. **Voucher-Aware Consultation & Bundle Planner (45s):**
   - Type: `"Build giúp mình bộ setup gồm chuột, bàn phím và tai nghe tổng ngân sách 3 triệu"`.
   - Highlight: AI calls `plan_setup_bundle` to optimize in-stock products within budget and displays item breakdown, total price, and remaining budget.
3. **1-Click Express Checkout with Scoped Cart Selection (45s):**
   - Type: `"Chốt mua mẫu đầu tiên, áp voucher tốt nhất rồi đi tới thanh toán"`.
   - Highlight: AI proposes `ADD_TO_CART` + `APPLY_VOUCHER` + `PLACE_ORDER` cards with **"Chỉ thanh toán sản phẩm này (bỏ chọn các món cũ trong giỏ)"** checked by default → click **Xác nhận tất cả & Đi tới thanh toán** → lands on `/checkout` with only the requested item selected.
4. **AI Customer Review Summary on Product Detail Page (45s):**
   - Open any product detail page → scroll to **Đánh giá từ khách hàng**.
   - Highlight the **✨ Tóm tắt đánh giá bằng AI** card (`GET /api/v1/products/{id}/review-summary`, cached 30 min) showing concise Vietnamese summary + green **✓ Ưu điểm** and amber **! Lưu ý** tags.
