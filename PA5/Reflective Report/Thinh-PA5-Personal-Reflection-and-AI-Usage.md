# Personal Reflection & AI Usage Report — PA5

**Student:** Lê Đức Thịnh (AI & Integration Lead)  
**Project:** Chạm Tech — Single-vendor Electronics E-commerce Website (CS300 / CSC13002)  
**Last Updated:** December 24, 2026

---

## 1. Personal Reflection

Building the AI shopping assistant for Chạm Tech taught me that shipping a reliable LLM feature in production is far more about deterministic engineering guardrails than just writing prompts. Most real bugs we discovered during integration—such as tool-call budget limits causing HTTP 503s, unmentioned fallback products polluting UI cards, exhausted vouchers being recommended, empty `[]` sentiment pills, and off-topic answers—were solved through strict Pydantic schemas, explicit scope guards, category-first search constraints, and automated regression tests. Working closely with Backend and Frontend teammates also reinforced the value of clear API contracts and human-in-the-loop confirmation for sensitive actions like cart updates and checkout. Overall, this course gave me practical end-to-end experience taking an AI feature from Spec Kit design to a tested, user-ready e-commerce system.

---

## 2. AI Usage Report (PA5)

**AI Tools Used:**
- **Development:** Antigravity (Gemini-powered coding agent)
- **Runtime System LLM:** OpenAI `gpt-4.1-mini` (via OpenAI-compatible Chat Completions API in `AI-SWE`)

| Date / Phase | Task / Deliverable | AI Tool Used | Prompt / Usage Summary | Human Verification & Refinement |
| :--- | :--- | :--- | :--- | :--- |
| **PA5 Development** (`AI-SWE`) | Bundle/Setup Planner (`plan_setup_bundle`), Multimodal image input, & cached AI Review Summary endpoint (`/api/v1/products/{id}/review-summary`) | Antigravity Agent | Requested implementation of new read-only tool, vision input schema, and 30-min cached review digest endpoint respecting strict Pydantic DTOs. | Verified all schemas (`strict=True`, `extra="forbid"`, `Decimal` money), fixed empty `"[]"` bullet leakage, and tested with `ruff` + `pytest` (**504 passed**). |
| **PA5 Bug Fixing** (`AI-SWE`) | Fix HTTP `503` on comparisons, voucher exhaustion filtering, `physical_ram` spec filtering, PC bundle compatibility, & off-topic scope guard | Antigravity Agent + `gpt-4.1-mini` | Investigated live failures and updated `orchestrator.py`, `conversation.py`, `shopping_actions.py`, and `system.py`. | Confirmed live via `POST /api/chat`: off-topic `"linked list"` properly refused, `LAPTOP_RAM16` & `PC_BUNDLE` returned accurate catalog items, and `quickReplies` fallback worked. |
| **PA5 UI/UX Integration** (`Frontend-SWE`) | Merge UX patches to `main` (Expandable panel, strip technical notices, `localStorage` persistence, scoped Express Checkout, AI Review Summary card) | Antigravity Agent | Merged `feat/bundle-planner-multimodal` into `main`, resolved conflicts with dynamic filter API, and fixed compact header wrapping. | Verified with `npx eslint` (**0 errors**), `npx vitest run tests/components/ChatWidget.test.jsx` (**11/11 passed**), and live browser UI/UX audit on `http://localhost:5173/`. |
| **PA5 Evaluation & Docs** (`docs-SWE`) | Live API/UI testing, C4 architecture update, 14 AI Test Cases + 6 Bug Reports (`FG-10`/`UC-019`), Spec Kit inventory, & Demo script | Antigravity Agent | Cross-checked live behavior and drafted PA5 deliverables on branch `docs/pa5-thinh-deliverables`. | Reviewed all commit hashes, metrics, diagram boundaries, and excluded `.env` / API keys before pushing code to `main`. |

**Privacy & Ethics Statement:** No API keys, `.env` files, or private customer credentials were committed to Git or shared in prompts/reports. All AI-generated code and documentation were reviewed and verified with automated tests and live end-to-end checks before merging to `main`.
