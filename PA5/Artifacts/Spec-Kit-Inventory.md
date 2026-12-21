# Spec Kit Artifacts Inventory & Git Logs (PA5)

**Prepared by:** Lê Đức Thịnh (AI & Integration Lead)  
**Reviewed by:** Nguyễn Hoàng Gia, Trịnh Văn Thành  
**Last Updated:** December 21, 2026  
**Scope:** Consolidated Spec Kit artifacts across the 3 code repositories (`AI-SWE`, `Backend-SWE`, `Frontend-SWE`) and Git logs across all 4 repositories (including `docs-SWE`).

---

## 1. Repository Spec Kit Artifacts Summary

| Repository | Constitution | Spec Kit Directory | Feature Specs (`specs/`) | Automated Tests |
| :--- | :--- | :--- | :--- | :--- |
| **`AI-SWE`** | `.specify/memory/constitution.md` | `.specify/` (templates, scripts, memory) | Governed via `.specify/` + `docs/api-contracts.md` | `tests/` (498+ deterministic pytest cases + `scripts/evaluate_agent.py`) |
| **`Backend-SWE`** | `.specify/memory/constitution.md` | `.specify/` | `specs/` (feature specs, plans, tasks) | `backend/src/test/` (JUnit / Spring Boot integration tests) |
| **`Frontend-SWE`** | `.specify/memory/constitution.md` | `.specify/` | `specs/` (UI feature specs, plans, tasks) | `tests/` (Vitest component & unit tests, incl. `ChatWidget.test.jsx`) |

## 2. Exported Git Logs (All 4 Repositories)

Exported under `PA5/Artifacts/Git-Logs/` (latest 100 commits with `--stat`, date, author, and subject):

- `PA5/Artifacts/Git-Logs/AI-SWE-git-log.txt`
- `PA5/Artifacts/Git-Logs/Backend-SWE-git-log.txt`
- `PA5/Artifacts/Git-Logs/Frontend-SWE-git-log.txt`
- `PA5/Artifacts/Git-Logs/docs-SWE-git-log.txt`

## 3. Related Documentation Artifacts

- `PA4/Changes/Changes.md` — PA3→PA4 revision history (and PA2→PA3 in `PA3/`).
- Sprint weekly reports and Jira board screenshots are collected alongside these artifacts before creating the final submission archive.

## 4. Security & Packaging Checklist (`AI-SWE`)

Before zipping `PA5-Group[GroupId].zip`:

- [x] `.env` (contains local `OPENAI_API_KEY`) excluded via `.gitignore` and must **NOT** be packaged.
- [x] `.env.example` retained as the safe configuration template.
- [x] `.venv/`, `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`, `data/`, `*.log`, `*.ckpt`, and `evaluations/agent/results/` excluded.
- [x] `.claudeignore` and `CLAUDE.md` kept concise without any embedded secrets or tokens.
