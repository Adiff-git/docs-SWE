# C4 Level 3 — AI Service Component Diagrams
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên, Trịnh Văn Thành

**Project:** Chạm Tech  
**Implementation baseline:** AI-SWE `98d7c59` (27 November 2026); Backend-SWE `c25e47a` for the recommendation client.

Two representative views of the same Python/FastAPI AI service container: personalized and similar-product recommendation (deterministic ranking) and AI shopping assistance (LLM-based conversation and read-only product tools). These are complementary slices, not independent deployable containers. Backend and frontend internals are outside this contribution. Solid arrows represent implemented dependencies or calls; the dashed incoming chat connection represents an intended integration whose final routing is not verified.

## View 1 — Product recommendation
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên, Trịnh Văn Thành

```mermaid
flowchart TD
  BE["Backend API [Container]<br/>RecommendationAiClient"]
  subgraph AI["AI Service [Container: FastAPI]"]
    AUTH["Inference request middleware / authorize()<br/>Service-key and body-size checks"]
    CTRL["Recommendation inference router<br/>personalized() / similar()"]
    DTO["InferenceRequest / InferenceResponse<br/>Pydantic schemas"]
    CONF["configured_weights()<br/>Recommendation scoring configuration"]
    ENGINE["Recommendation engine: rank()<br/>TF-IDF / cosine similarity / hybrid ranking"]
    AUTH -->|"Authorized inference request"| CTRL
    CTRL -->|"Validate request and response"| DTO
    CTRL -->|"Load validated weights"| CONF
    CTRL -->|"Rank catalog candidates"| ENGINE
    ENGINE -->|"Build ranked result"| DTO
  end
  BE -->|"POST /internal/recommendations/personalized or /similar; X-Recommendation-Key"| AUTH
  classDef ext fill:#64748b,color:#fff,stroke:#475569
  class BE ext
```

### Component responsibilities and relationships
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên, Trịnh Văn Thành

| Component | Responsibility and relationships |
|---|---|
| Inference request middleware / `authorize()` | Checks the shared `X-Recommendation-Key` credential and bounds the request body size before inference. Rejects missing or incorrect credentials; the service fails closed when its credential is not configured. |
| Recommendation inference router (`recommendation/internal_router.py`) | FastAPI boundary for `POST /internal/recommendations/personalized` and `POST /internal/recommendations/similar`. Checks endpoint-specific input constraints, loads scoring weights, invokes `rank()` and returns ranked results to the Backend. |
| `InferenceRequest` / `InferenceResponse` | Pydantic contracts for catalog candidates, applicable customer events, wishlist, source product and ranked output. Similar-product inference requires a valid source product and does not accept customer behavior. |
| `configured_weights()` / `Weights` | Loads and validates configurable weights and time-decay settings used by the ranker. Invalid scoring configuration is rejected. |
| Recommendation engine (`recommendation/engine.py`) | Normalizes catalog text and builds TF-IDF representations. Combines cosine similarity, category, brand, price and popularity with recent search/view/click and wishlist signals for personalized ranking. Applies time decay, repeat caps and a soft diversity penalty; similar-product ranking uses the source product instead of customer history. |

### Interaction and consistency
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên, Trịnh Văn Thành

The Backend prepares a request-scoped catalog snapshot and calls the protected inference endpoint. The ranker computes results using the supplied data and returns ranked product identifiers and scores. The Backend remains responsible for business data and exposing recommendations to the web application. The AI service does not query PostgreSQL or persist customer behavior. The diagram focuses on the implemented internal inference path, not the legacy public recommendation placeholder.

## View 2 — AI shopping assistance
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên, Trịnh Văn Thành

```mermaid
flowchart TD
  CALLER["Chat API consumer [Container]<br/>Final routing to be confirmed"]
  BE["Backend API [Container]"]
  EXT["LLM provider [External System]"]
  subgraph AI["AI Service [Container: FastAPI]"]
    CTRL["Chat router: chat_message()<br/>ChatRequest / ChatResponse"]
    SVC["Chat service: chat()"]
    AGENT["ShoppingAgent<br/>Conversation orchestration"]
    PROMPT["Prompt builder<br/>System prompt / conversation messages"]
    TOOLS["ToolRegistry / create_product_tools()<br/>search_products / get_product_details"]
    CAT["BackendProductProvider<br/>Backend HTTPX client"]
    LLM["OpenAICompatibleLLMClient<br/>HTTPX"]
    CTRL -->|"Validated message and history"| SVC
    SVC -->|"AgentTurn"| AGENT
    AGENT -->|"Build role-separated messages"| PROMPT
    AGENT -->|"Text completion or tool calls"| LLM
    AGENT -->|"Validate and execute tool calls"| TOOLS
    TOOLS -->|"Read-only product lookup"| CAT
  end
  CALLER -.->|"POST /api/v1/chat; intended integration"| CTRL
  CAT -->|"GET /api/products or /api/products/id; HTTP REST"| BE
  LLM -->|"POST /chat/completions; HTTP(S) / JSON"| EXT
  classDef ext fill:#64748b,color:#fff,stroke:#475569
  class CALLER,BE,EXT ext
```

### Component responsibilities and relationships
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên, Trịnh Văn Thành

| Component | Responsibility and relationships |
|---|---|
| Chat router / `ChatRequest` / `ChatResponse` | FastAPI boundary for `POST /api/v1/chat`. Validates the message, session identifier and completed user/assistant history pairs. Calls the chat service and maps agent failures to HTTP error responses. |
| Chat service (`agent/service.py`) | Converts the incoming request to an `AgentTurn` and calls `ShoppingAgent.respond()`. Maps the result to `answer`, `session_id`, `catalog_verified` and `product_ids`; the product identifiers are extracted only from successful Backend-sourced catalog evidence. |
| `ShoppingAgent` | Coordinates a single conversational turn, builds messages, invokes the LLM and dispatches tools when requested. Enforces input, iteration and timeout limits. Accumulates request-local catalog evidence and passes tool results back to the LLM for answer generation. |
| Prompt builder (`agent/prompts/`) | Constructs the Vietnamese-first system prompt and role-separated conversation messages. Includes grounding and capability instructions; caller content does not become system policy. |
| `ToolRegistry` / `create_product_tools()` | Defines and dispatches typed `search_products` and `get_product_details` tools with validated arguments, execution limits and structured results. Product comparison can use multiple detail lookups; no separate comparison mutation endpoint is implied. |
| `BackendProductProvider` / Backend HTTPX client | Retrieves catalog records using the Backend list and detail REST endpoints. Validates and maps product, variant and pricing data into agent tool schemas, with controlled errors for missing or unavailable data. |
| `OpenAICompatibleLLMClient` | Adapts text and function-calling requests to a configurable Chat Completions provider. Uses asynchronous HTTPX requests and validates responses; provider URL, model and credentials are runtime configuration. |

### Interaction and consistency
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên, Trịnh Văn Thành

The Chat API accepts a message and optional history. `ShoppingAgent` builds the prompt and requests a completion through the LLM client. When the LLM requests product information, the registry executes a read-only lookup through the Backend provider and returns its result to the agent. The final reply includes available catalog verification information and product identifiers. The caller supplies history again on subsequent turns; the session identifier is echoed, not persisted. The AI service does not directly access the database or modify cart, order or payment data.

Application startup wires shared Backend and LLM clients into the agent. The AI endpoint and its internal integration are implemented at the baseline; live provider access and the final frontend-to-AI or Backend-proxy routing are not established by source inspection. The dashed connection marks this boundary explicitly. Unrelated health routes, error DTOs and low-level helpers are omitted from the focused views.

## Implementation references
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên, Trịnh Văn Thành

- [AI service source tree](https://github.com/Adiff-git/AI-SWE/tree/98d7c5990bdb070664cf960b0c651896cd352ff4/src/ai_service)
- [Application startup and middleware](https://github.com/Adiff-git/AI-SWE/blob/98d7c5990bdb070664cf960b0c651896cd352ff4/src/ai_service/main.py)
- [Recommendation inference and engine](https://github.com/Adiff-git/AI-SWE/tree/98d7c5990bdb070664cf960b0c651896cd352ff4/src/ai_service/recommendation)
- [Chat API, ShoppingAgent and prompt builder](https://github.com/Adiff-git/AI-SWE/tree/98d7c5990bdb070664cf960b0c651896cd352ff4/src/ai_service/agent)
- [Product tools, registry and Backend provider](https://github.com/Adiff-git/AI-SWE/tree/98d7c5990bdb070664cf960b0c651896cd352ff4/src/ai_service/agent/tools)
- [Backend and LLM HTTP integrations](https://github.com/Adiff-git/AI-SWE/tree/98d7c5990bdb070664cf960b0c651896cd352ff4/src/ai_service/integrations)
- [Backend recommendation client](https://github.com/Adiff-git/Backend-SWE/blob/c25e47ae9e3cc93876db9e224c2519266bbf0b2c/demo/src/main/java/com/example/demo/recommendation/RecommendationAiClient.java)
