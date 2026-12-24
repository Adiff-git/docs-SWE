# Reflective Report — Lê Đức Thịnh's Contribution (PA5)

**Author:** Lê Đức Thịnh (AI & Integration Lead)  
**Assigned Sections:** Spec Kit Experience, AI Tools Usage, Individual Reflection  
**Last Updated:** December 21, 2026

---

## 1. Spec Kit Experience

Adopting **GitHub Spec Kit** (`.specify/memory/constitution.md`, `speckit-specify`, `speckit-plan`, `speckit-tasks`, `speckit-implement`) significantly improved how our team aligned across three separate repositories (`AI-SWE`, `Backend-SWE`, `Frontend-SWE`). Establishing a shared `constitution.md` early forced us to lock down non-negotiable engineering rules—such as strict Pydantic schemas (`extra="forbid"`), exact `Decimal` money representation, and read-only tool boundaries—before writing production code.

The biggest benefit was reducing integration drift: whenever a feature spanned the AI service, Backend gateway, and React UI (such as `/api/chat` SSE streaming or Express Checkout action cards), having explicit specs and API contracts prevented mismatched field names and premature mutations. The main challenge was keeping specs lightweight enough during rapid bug-fix iterations; we learned that Spec Kit works best for defining architectural boundaries and contracts, while small UX refinements are faster to verify directly with automated tests.

---

## 2. AI Tools Usage (Summary for AI Usage Report)

Throughout PA1–PA5, I used **Antigravity (Gemini-powered coding agent)** during development and **OpenAI `gpt-4.1-mini`** as the runtime LLM for `AI-SWE`:

| Activity | Tool Used | How It Helped | Human Verification & Refinement |
| :--- | :--- | :--- | :--- |
| **AI Agent & Tooling (`AI-SWE`)** | Antigravity Agent | Scaffolded `ToolRegistry`, `BackendProductProvider`, `plan_setup_bundle`, SSE streaming, multimodal input schema, and `review_summary` endpoint. | Reviewed all Pydantic schemas (`strict=True`, `extra="forbid"`), enforced read-only boundaries, raised `MAX_CALLS_PER_REPLY`, `MAX_INPUT_CHARS`, and `catalog_evidence` limits after live testing, and verified with `ruff` + `pytest`. |
| **Prompt Engineering & Evaluation** | OpenAI `gpt-4.1-mini` + `scripts/evaluate_agent.py` | Evaluated deterministic and live tool-calling accuracy across Vietnamese shopping queries. | Caught and fixed real failure modes: category-first search (preventing accessories from appearing in laptop queries), integer VND price filter retry rules, exhausted voucher filtering, and removing technical notices from user-facing replies. |
| **Frontend AI Assistant UI (`Frontend-SWE`)** | Antigravity Agent | Implemented Action Confirm Cards, 1-click Express Checkout (with single-item selection scoping), Quick Replies chips, SSE consumer, Expandable panel, `localStorage` persistence, and AI Review Summary card. | Verified via `eslint`, `vitest` (`ChatWidget.test.jsx` 11/11), and live end-to-end testing on `http://localhost:5173/`. |
| **Architecture & Test Docs (`docs-SWE`)** | Antigravity Agent | Synced C4 diagrams with actual code and drafted structured Test Cases, Execution results, Bug Reports, and Demo script. | Cross-checked every component, endpoint, limit, and test result against live running services and repository source code. |

---

## 3. Individual Reflection

Leading the AI service taught me that building a reliable LLM-powered feature in production is far more about deterministic engineering guardrails than just writing prompts. Most real bugs we uncovered during integration—such as tool-call budget limits causing HTTP 503s, unmentioned fallback products polluting UI cards, or exhausted vouchers being recommended—were solved through strict schema validation, category-first search constraints, and automated regression tests. Working closely with Backend and Frontend teammates also reinforced the importance of clear API contracts and human-in-the-loop confirmation for sensitive actions like cart updates and checkout. Overall, this project gave me practical end-to-end experience taking an AI assistant from initial specification to a tested, user-ready e-commerce feature.
