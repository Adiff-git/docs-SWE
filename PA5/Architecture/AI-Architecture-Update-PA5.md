# PA5 Architecture Update — System Context & AI-SWE Component Diagram

**Project:** Chạm Tech — Single-vendor Electronics E-commerce Website  
**Architecture Model:** C4 Model Level 1 (System Context) & Level 3 (`AI-SWE` Component Diagram)  
**Sync Target:** Final `main` branches — `AI-SWE` @ `07064c8`, `Backend-SWE` @ `6072c1e`, `Frontend-SWE` @ `7314188`  
**Performed by:** Lê Đức Thịnh | **Reviewed by:** Trịnh Văn Thành, Nguyễn Hoàng Gia  
**Last Updated:** December 24, 2026

> This document updates the PA4 baseline (`PA4/SystemContextDiagram/SystemContextDiagram.md`) to match 100% of the final PA5 `AI-SWE` codebase, including SSE streaming, Shopping Action proposals, `plan_setup_bundle`, multimodal request support, and the cached Product Detail AI Review Summary endpoint.

---

## 1. C4 Level 1 — System Context Diagram (PA5 Sync)

```mermaid
flowchart LR
    subgraph PEOPLE["PEOPLE"]
        direction TB
        guest["Guest\n[Person]\nBrowses catalog & AI review summaries"]
        customer["Customer\n[Person]\nChats with AI, manages cart/vouchers, orders"]
        admin["Administrator\n[Person]\nManages products, vouchers & orders"]
    end

    chamtech["Chạm Tech\n[Software System]\nElectronics e-commerce platform\n(React + Spring Boot + FastAPI AI)"]

    subgraph EXTERNAL["EXTERNAL SYSTEMS"]
        direction TB
        google["Google Identity\n[External System]\nOptional OAuth 2.0 sign-in"]
        email["SMTP Email Provider\n[External System]\nVerification & password reset (Mailpit locally)"]
        llm["OpenAI-Compatible LLM Provider\n[External System]\ngpt-4.1-mini Chat Completions, SSE & Vision"]
    end

    guest -->|"Browse, search, compare, read summaries"| chamtech
    customer -->|"Shop, chat, confirm actions, checkout"| chamtech
    admin -->|"Manage store operations"| chamtech

    chamtech -.->|"OAuth 2.0"| google
    chamtech -.->|"SMTP / TLS"| email
    chamtech -.->|"HTTPS JSON / SSE"| llm
```

---

## 2. C4 Level 3 — `AI-SWE` Component Diagram (PA5 Sync)

```mermaid
flowchart TB
    fe["Frontend-SWE\n(React + Vite)"]
    be["Backend-SWE\n(Spring Boot Gateway /api/chat & REST APIs)"]
    llm["OpenAI-Compatible LLM\n(gpt-4.1-mini)"]

    subgraph AI_SWE["AI-SWE Container (Python 3.12 / FastAPI / uv)"]
        direction TB
        main["main.py\nFastAPI app, CORS, body limit middleware,\nsafe validation error handler"]
        api_v1["api/v1/router.py\n/api/v1/health, /api/v1/chat,\n/api/v1/chat/stream (SSE),\n/api/v1/products/{id}/review-summary"]
        rec_router["recommendation/internal_router.py\n/internal/recommendations\n(X-Recommendation-Key protected)"]
        rec_engine["recommendation/engine.py & inference.py\nHybrid scoring (scikit-learn / NumPy)"]
        service["agent/service.py\nChatRequest -> AgentTurn -> ChatResponse\n(product_ids, recommended_product_ids,\npending_actions, quick_replies)"]
        orchestrator["agent/orchestrator.py\nShoppingAgent loop\nMAX_TOOL_ROUNDS=5, MAX_CALLS_PER_REPLY=5,\nMAX_TOOL_CALLS=10, MAX_INPUT_CHARS=48000"]
        prompts["agent/prompts/\nsystem.py (policy + category-first rules)\nbuilder.py (role-safe + multimodal parts)"]
        registry["agent/tools/registry.py & schemas.py\nAllowlisted ToolRegistry\nStrict Pydantic DTOs (Decimal money)"]
        product_tools["agent/tools/products.py\nsearch_products, get_product_details,\nlist_categories, get_product_reviews,\nplan_setup_bundle"]
        action_tools["agent/tools/shopping_actions.py\nget_my_cart, get_my_orders,\nfind_best_voucher, preview_prices_with_vouchers,\npropose_add_to_cart, propose_apply_voucher,\npropose_place_order, propose_express_checkout"]
        backend_adapter["agent/tools/backend.py &\nintegrations/backend_client.py\nRead-only HTTPX client"]
        review_sum["agent/review_summary.py\nCached LLM Review Digest\n(30-min in-memory TTL, 500 entries)"]
        llm_client["integrations/llm/client.py & schemas.py\nAsync OpenAI-compatible HTTPX client\n(JSON, SSE stream, image_url vision)"]
    end

    be -->|"POST /api/v1/chat (SSE/JSON)"| api_v1
    be -->|"POST /internal/recommendations"| rec_router
    fe -->|"GET /api/v1/products/{id}/review-summary (CORS)"| api_v1

    main --> api_v1
    main --> rec_router
    rec_router --> rec_engine

    api_v1 --> service
    api_v1 --> review_sum
    service --> orchestrator
    orchestrator --> prompts
    orchestrator --> llm_client
    orchestrator --> registry
    registry --> product_tools
    registry --> action_tools
    product_tools --> backend_adapter
    action_tools --> backend_adapter
    review_sum --> backend_adapter
    review_sum --> llm_client

    backend_adapter -->|"GET /api/products, /categories,\n/rating-summary, /me/cart, /me/vouchers, /me/orders"| be
    llm_client -->|"HTTPS Chat Completions / SSE"| llm
```

---

## 3. Summary of Changes from PA4 to PA5

| Component / Limit | PA4 Baseline | PA5 Final Implementation |
| :--- | :--- | :--- |
| **Chat Endpoints** | Synchronous `/api/v1/chat` | Added SSE streaming `/api/v1/chat/stream` + CORS for local Frontend |
| **Product Review Digest** | Not available | Added `GET /api/v1/products/{id}/review-summary` with 30-min in-memory cache, empty-bullet sanitization (filtering `"[]"`, `"none"`, etc.), and deterministic stats fallback |
| **Agent Tool Budget** | Smaller fixed rounds/calls | `MAX_TOOL_ROUNDS = 5`, `MAX_CALLS_PER_REPLY = 5`, `MAX_TOOL_CALLS = 10`, `MAX_INPUT_CHARS = 48_000`, `catalog_evidence max_length = 10`, plus graceful synthesis on tool-call budget limit (PR #4) |
| **Scope & UX Guardrails** | Prompt without strict off-topic refusal | Added strict off-topic scope guard (politely refuses non-shopping prompts like DSA/linked list) and deterministic `quick_replies` fallback for open-ended questions |
| **Catalog & Planning Tools** | Basic search & details | Added `list_categories`, `get_product_reviews` digest counts, and `plan_setup_bundle` (2–5 item budget optimizer) |
| **Shopping Action Tools** | Read-only consultation only | Added read-only cart/order/voucher tools + `PendingActionData` proposals (`ADD_TO_CART`, `APPLY_VOUCHER`, `PLACE_ORDER`, Express Checkout); zero direct cart/order mutation |
| **Voucher Filtering** | Basic `CONSUMED` check | Filters `CONSUMED`, `EXHAUSTED`, `USED`, `REDEEMED`, `DEPLETED`, `UNAVAILABLE`, non-positive `remaining*`, `usedCount >= usageLimit`, and `usable/eligible/canRedeem === false` |
| **Multimodal Support** | Text-only | `ChatRequest.images` validated on `AI-SWE` (max 2 base64/HTTPS images, `detail: "low"`); Frontend camera button deferred until `Backend-SWE` gateway forwards `images` |
