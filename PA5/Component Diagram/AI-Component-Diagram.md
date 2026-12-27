# C4 Level 3 — AI Service Component Diagram (PA5 Final)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Architecture Model:** C4 Model, Level 3 (Component Diagram — `AI-SWE` Container)  
**Codebase Baseline:** `Backend-SWE` `main` (`c2473bc`), `Frontend-SWE` `main` (`85f9aae`), `AI-SWE` `main` (`703cb9f`)  
**Last Updated:** December 27, 2026  
**Performed by:** Nguyễn Hoàng Gia, Lê Đức Thịnh | **Reviewed by:** Trịnh Văn Thành | **Edited by:** Nguyễn Hoàng Gia

---

## 1. Scope and Architectural Boundaries

Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

This C4 Level 3 Component Diagram decomposes the **AI Service (`AI-SWE`)** container (Python 3.12, FastAPI, Uvicorn, Pydantic v2, HTTPX, scikit-learn) directly from the finalized `main` source tree (`src/ai_service/`).

The `AI-SWE` container owns **no database** and performs **no direct state mutations** on carts, orders, vouchers, or inventory. It exposes two primary capabilities:
1. **Catalog-Grounded Conversational Shopping Assistant & Review Digest** (`/api/v1/chat`, `/api/v1/chat/stream`, `/api/v1/products/{product_id}/review-summary`), orchestrated by `ShoppingAgent` with strict read-only tools and human-in-the-loop action proposals.
2. **Protected Hybrid Recommendation Inference** (`/internal/recommendations/personalized`, `/internal/recommendations/similar`), guarded by `X-Recommendation-Key` HMAC authentication and a 12 MB request body limit.

---

## 2. C4 Level 3 — AI Service Component Diagram

Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

```mermaid
flowchart TB
    subgraph CALLERS["Internal Containers Calling AI-SWE"]
        be_chat["Backend-SWE<br/>ChatController / ChatAiClient<br/>[Java / Spring Boot]"]
        be_rec["Backend-SWE<br/>RecommendationController /<br/>RecommendationAiClient<br/>[Java / Spring Boot]"]
        fe_spa["Frontend-SWE<br/>ChatWidget & ProductReviews<br/>[React 19 SPA]"]
    end

    subgraph AI_CONTAINER["AI-SWE Container [Python 3.12 / FastAPI / Uvicorn]"]
        direction TB

        subgraph ENTRY["Application Shell & Middleware (main.py)"]
            mw["FastAPI App & Guards<br/>CORSMiddleware (:5173)<br/>bound_inference_body (12 MB + HMAC)<br/>safe_validation_error (422 masking)"]
        end

        subgraph ROUTERS["HTTP API Routers"]
            r_health["Health Router<br/>GET /api/v1/health"]
            r_agent["Agent Router (agent/router.py)<br/>POST /api/v1/chat & /chat/stream (SSE)<br/>REQUEST_AUTHORIZATION ContextVar"]
            r_rev["Review Summary Router<br/>GET /api/v1/products/{id}/review-summary<br/>30-min / 500-entry TTL Cache"]
            r_rec_int["Internal Recommendation Router<br/>POST /internal/recommendations/<br/>personalized & similar"]
        end

        subgraph AGENT_CORE["Conversational Shopping Agent (agent/)"]
            ag_svc["Agent Service & Follow-up<br/>service.py · conversation.py · followup.py<br/>SSE framing · quickReplies fallback"]
            ag_orch["ShoppingAgent Orchestrator<br/>orchestrator.py<br/>Limits: 48k input · 120k tool context · 7 rounds · 16 calls"]
            ag_prompt["Prompt Builder & Guardrails<br/>prompts/system.py · builder.py<br/>Off-topic refusal · Vision parts"]
        end

        subgraph TOOLS["Read-Only Tool Registry (agent/tools/)"]
            t_reg["ToolRegistry (registry.py)"]
            t_prod["Catalog & Bundle Tools (products.py)<br/>search_products · get_product_details<br/>list_categories · get_product_reviews<br/>plan_setup_bundle"]
            t_shop["Shopping Context & Action Proposals<br/>(shopping_actions.py)<br/>get_my_cart · get_my_orders · find_best_voucher<br/>preview_prices_with_vouchers · get_checkout_options<br/>propose_add_to_cart · propose_apply_voucher<br/>propose_place_order · propose_express_checkout"]
            t_prov["BackendProductProvider<br/>(backend.py / provider.py)"]
        end

        subgraph REC_CORE["Recommendation Engine (recommendation/)"]
            rec_eng["Hybrid Ranker (engine.py · inference.py)<br/>TF-IDF / Cosine Similarity +<br/>Behavior-Weighted Scoring (scikit-learn)"]
        end

        subgraph ADAPTERS["Outbound HTTP Adapters (integrations/)"]
            ad_be["Backend HTTP Client (backend_client.py)<br/>httpx.AsyncClient · 64 KiB cap<br/>No redirects"]
            ad_llm["LLM Client Adapter (integrations/llm/client.py)<br/>StreamingToolCallingLLMClient<br/>Strict Pydantic schemas"]
        end
    end

    subgraph TARGETS["Downstream Internal & External Systems"]
        be_api["Backend-SWE REST API<br/>/api/products · /api/categories<br/>/api/me/cart · /api/me/orders · /api/me/vouchers"]
        ext_llm["OpenAI-Compatible LLM Provider<br/>[External System]<br/>Chat Completions API (HTTPS/JSON)"]
    end

    be_chat -->|"POST /api/v1/chat<br/>(JSON + Bearer)"| mw
    fe_spa -->|"GET /api/v1/products/{id}/review-summary<br/>& optional SSE"| mw
    be_rec -->|"POST /internal/recommendations/*<br/>(X-Recommendation-Key)"| mw

    mw --> r_health
    mw --> r_agent
    mw --> r_rev
    mw --> r_rec_int

    r_agent --> ag_svc
    ag_svc --> ag_orch
    ag_orch --> ag_prompt
    ag_orch --> t_reg
    ag_orch --> ad_llm

    t_reg --> t_prod
    t_reg --> t_shop
    t_prod --> t_prov
    t_prov --> ad_be
    t_shop --> ad_be

    r_rev --> t_prov
    r_rev --> ad_llm

    r_rec_int --> rec_eng

    ad_be -->|"HTTP/JSON (Read-only)"| be_api
    ad_llm -->|"HTTPS/JSON (Chat & Tools)"| ext_llm

    classDef caller fill:#1168BD,color:#ffffff,stroke:#0b508f,stroke-width:2px
    classDef comp fill:#438DD5,color:#ffffff,stroke:#2E6295,stroke-width:1.5px
    classDef external fill:#6B7280,color:#ffffff,stroke:#4B5563,stroke-width:2px
    class be_chat,be_rec,fe_spa,be_api caller
    class mw,r_health,r_agent,r_rev,r_rec_int,ag_svc,ag_orch,ag_prompt,t_reg,t_prod,t_shop,t_prov,rec_eng,ad_be,ad_llm comp
    class ext_llm external
    style AI_CONTAINER fill:#f8fafc,stroke:#1e3a8a,stroke-width:2px
    style ENTRY fill:#eef2ff,stroke:#c7d2fe
    style ROUTERS fill:#f0f9ff,stroke:#bae6fd
    style AGENT_CORE fill:#f0fdf4,stroke:#bbf7d0
    style TOOLS fill:#fffbeb,stroke:#fde68a
    style REC_CORE fill:#faf5ff,stroke:#e9d5ff
    style ADAPTERS fill:#f1f5f9,stroke:#cbd5e1
```

---

## 3. Component Responsibilities (Verified Against Source)

Performed by: Nguyễn Hoàng Gia, Lê Đức Thịnh | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

| Component | Source Module(s) | Verified Responsibilities |
| :--- | :--- | :--- |
| **App Shell & Security Middleware** | `src/ai_service/main.py`, `core/config.py` | Manages `lifespan` connection pools (`backend_client`, `llm_client`, `ShoppingAgent`), CORS for `:5173`, `bound_inference_body` (validates `X-Recommendation-Key` and enforces 12 MB streaming cap → `413`), and `safe_validation_error` (masks unknown caller fields on `422`). |
| **Agent Router** | `src/ai_service/agent/router.py` | Exposes `POST /api/v1/chat`, `/api/v1/chat/stream` (SSE `delta` + `done` + `error` frames), and `/assistant/chat*` aliases; forwards incoming `Authorization` header via `REQUEST_AUTHORIZATION` `ContextVar` and maps domain exceptions to `422`/`502`/`503`/`500`. |
| **Agent Service & Orchestrator** | `agent/service.py`, `orchestrator.py`, `conversation.py`, `followup.py` | Runs bounded multi-round tool-calling loops (`MAX_INPUT_CHARS=48_000`, `MAX_TOOL_CONTEXT_CHARS=120_000`, `MAX_REPLY_CHARS=8_000`, `MAX_TOOL_ROUNDS=7`, `MAX_TOOL_CALLS=16`, `MAX_CALLS_PER_REPLY=5`), selects verified product cards, and guarantees fallback `quickReplies` on ambiguous turns. |
| **Prompt Builder & Guardrails** | `agent/prompts/system.py`, `builder.py` | Enforces catalog grounding, category-first search (`list_categories` before `search_products`), integer VND price filters, off-topic refusal, and validated multimodal image content parts. |
| **Product & Bundle Tools** | `agent/tools/products.py`, `backend.py`, `registry.py` | Registers 5 read-only catalog tools (`search_products`, `get_product_details`, `list_categories`, `get_product_reviews`, `plan_setup_bundle`) backed by `BackendProductProvider`. |
| **Shopping Action Tools** | `agent/tools/shopping_actions.py` | Registers 5 user-context read tools (`get_my_cart`, `get_my_orders`, `find_best_voucher`, `preview_prices_with_vouchers`, `get_checkout_options`) and 4 proposal-only action tools (`propose_add_to_cart`, `propose_apply_voucher`, `propose_place_order`, `propose_express_checkout`) that emit `pendingActions` cards for explicit user confirmation on Frontend. |
| **Review Summary Service** | `agent/review_summary.py` | Exposes `GET /api/v1/products/{product_id}/review-summary`; fetches product reviews via `BackendProductProvider`, isolates untrusted comment text, summarizes pros/cons via `LLMClient` (filtering empty bullets), and caches results in memory (30-min TTL, max 500 entries). |
| **Recommendation Engine** | `recommendation/internal_router.py`, `engine.py`, `inference.py` | Exposes `POST /internal/recommendations/personalized` and `/similar` protected by HMAC `X-Recommendation-Key` (≥32 chars); computes stateless TF-IDF/cosine content similarity and behavior-weighted hybrid scores in FastAPI's thread pool. |
| **Outbound Adapters** | `integrations/backend_client.py`, `integrations/llm/client.py` | `create_backend_client` enforces `follow_redirects=False` and a `65,536`-byte response cap; `StreamingToolCallingLLMClient` calls an OpenAI-compatible Chat Completions API with strict Pydantic validation. |

---

## 4. Security and Integration Invariants

Performed by: Nguyễn Hoàng Gia | Reviewed by: Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

- **No Direct Database or Storage Access:** `AI-SWE` has zero PostgreSQL or S3 credentials; all product, cart, voucher, review, and order reads pass through `Backend-SWE` REST APIs.
- **Human-in-the-Loop Mutation Boundary:** Shopping action tools never execute `POST`/`PUT`/`DELETE` mutations against `Backend-SWE`; they only emit structured `pendingActions` (`ADD_TO_CART`, `APPLY_VOUCHER`, `PLACE_ORDER`) that `Frontend-SWE` executes only after explicit user confirmation.
- **Backend Gateway Validation:** `Backend-SWE` (`ChatAiClient.java`) enforces a `256 KiB` response cap, strict JSON duplicate-key detection, and allow-listed action types (`ADD_TO_CART`, `APPLY_VOUCHER`, `PLACE_ORDER`), while `RecommendationAiClient.java` enforces a `64 KiB` response cap and `12 MB` request ceiling.
