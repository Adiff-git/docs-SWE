# Spec Kit Artifacts Inventory, Changes & Reports Index (PA5)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Scope:** Consolidated Spec Kit artifacts across the 3 code repositories (`AI-SWE`, `Backend-SWE`, `Frontend-SWE`), Git logs across all 4 repositories, and index of existing `Changes.md`, Weekly Reports, and Jira artifacts.  
**Last Updated:** December 27, 2026  
**Performed by:** Lê Đức Thịnh | **Reviewed by:** Nguyễn Hoàng Gia, Trịnh Văn Thành | **Edited by:** Lê Đức Thịnh

---

## 1. Repository Spec Kit Artifacts Summary

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia, Trịnh Văn Thành | Edited by: Lê Đức Thịnh

| Repository | Constitution Snapshot | Spec Kit Directory | Feature Specs (`specs/`) | Automated Tests |
| :--- | :--- | :--- | :--- | :--- |
| **`AI-SWE`** | `PA5/Artifacts/Spec-Kit/AI-SWE/constitution.md` | `.specify/` (templates, scripts, memory) | Governed via `.specify/` + `docs/api-contracts.md` | `tests/` (**527 passed** on `703cb9f`, `ruff` clean + `scripts/evaluate_agent.py` 9/9) |
| **`Backend-SWE`** | `PA5/Artifacts/Spec-Kit/Backend-SWE/constitution.md` | `.specify/` | `specs/` (feature specs, plans, tasks) | `demo/src/test/` (JUnit / Spring Boot integration tests) |
| **`Frontend-SWE`** | `PA5/Artifacts/Spec-Kit/Frontend-SWE/constitution.md` | `.specify/` | `specs/` (UI feature specs, plans, tasks) | `tests/` (Vitest component & unit tests, incl. `ChatWidget.test.jsx` 11/11) |

## 2. Exported Git Logs (All 4 Repositories — Refreshed Dec 27, 2026)

Performed by: Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia, Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

Exported under `PA5/Artifacts/Git-Logs/` (full commit history with `--stat`, date, author, and subject):

- `PA5/Artifacts/Git-Logs/AI-SWE-git-log.txt` (HEAD `main` @ `703cb9f`)
- `PA5/Artifacts/Git-Logs/Backend-SWE-git-log.txt` (HEAD `main` @ `c2473bc`)
- `PA5/Artifacts/Git-Logs/Frontend-SWE-git-log.txt` (HEAD `main` @ `85f9aae`)
- `PA5/Artifacts/Git-Logs/docs-SWE-git-log.txt` (HEAD `main` @ `a82b149`+)

## 3. Existing Changes, Weekly Reports & Jira Artifacts Index

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia, Trịnh Văn Thành | Edited by: Lê Đức Thịnh

| Phase | Artifact | Repository Path | Status |
| :--- | :--- | :--- | :--- |
| PA1 | Weekly Report | `Weekly Reports/PA1-Weekly-Report.md` & `.pdf` | Included |
| PA2 | Jira Export | `Artifacts/Jira/PA2-Jira-export.csv` | Included |
| PA2 | Planning / Review / Weekly Reports | `Weekly Reports/PA2-Sprint-Planning-Report.md`, `PA2-Sprint-Review-Report.md`, `PA2-Weekly-Report.md` (`.md` + `.pdf`) | Included |
| PA2–PA4 | AI Usage Reports | Consolidated into `Reports/AI-Usage-Report.md` & `.pdf` (Appendices A–E, phases PA1–PA5) | Included |
| PA3 | Changes (PA2 → PA3) | `Changes/PA3-Changes.md` & `.pdf` | Included |
| PA3 | Weekly Reports | `Weekly Reports/PA3-Weekly-Reports.md` & `.pdf` | Included |
| PA4 | Changes (PA3 → PA4) | `Changes/PA4-Changes.md` & `.pdf` | Included |
| PA4 | Weekly Report | `Weekly Reports/PA4-Weekly-Report.md` & `.pdf` | Included |
| PA5 | Changes (PA1–PA4 → PA5) | `Changes/Changes.md` & `.pdf` | Included |
| PA5 | Weekly Report | `Weekly Reports/PA5-Weekly-Report.md` & `.pdf` | Included |
| PA5 | Jira Board & Sprint Screenshots | `Artifacts/Jira/jira-01..04-*.png` | Included |

## 3.1 Jira Board & Sprint Screenshots (SWE Group 03 — Updated Dec 25, 2026)

Performed by: Lê Đức Thịnh, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia, Trịnh Văn Thành | Edited by: Nguyễn Hoàng Gia

### Jira Backlog (SWE Sprint 5 — 112 Work Items)
![Jira Backlog - SWE Sprint 5](Jira/jira-01-backlog.png)

### Jira Board (SWE Sprint 5 — To Do / In Progress / Review / Done)
![Jira Board - SWE Sprint 5](Jira/jira-02-board.png)

### Jira Summary (Status Overview & Work Breakdown)
![Jira Summary - Status Overview](Jira/jira-03-summary.png)

### Jira Work Items List (All Project Work Items — 323 Total)
![Jira List - All Work Items](Jira/jira-04-list.png)

## 4. Security & Packaging Checklist (`AI-SWE`)

Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia, Trịnh Văn Thành | Edited by: Lê Đức Thịnh

Verified with `git ls-files` on `AI-SWE` `main` (`703cb9f`):

- [x] `.env` (contains local `OPENAI_API_KEY`) is **NOT** tracked in Git and excluded via `.gitignore`.
- [x] `.env.example` retained as the safe configuration template.
- [x] `.venv/`, `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`, `data/`, `*.log`, `*.ckpt`, and `evaluations/agent/results/` are **NOT** tracked and must be excluded from `PA5-Group[GroupId].zip`.
- [x] `.claudeignore` and `CLAUDE.md` contain zero embedded secrets or tokens.
