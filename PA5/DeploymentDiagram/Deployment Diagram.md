# Deployment Diagram (PA5 Final)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Architecture Model:** UML Deployment Diagram (development runtime)  
**Codebase Baseline:** `Backend-SWE` `main` (`c2473bc`), `Frontend-SWE` `main` (`85f9aae`), `AI-SWE` `main` (`703cb9f`)  
**Last Updated:** December 27, 2026  
**Performed by:** Trịnh Văn Thành | **Reviewed by:** Nguyễn Hoàng Gia | **Edited by:** Trịnh Văn Thành

---

## 1. Scope and diagram key

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

The as-configured development deployment is derived from the final `main` branches: Backend-SWE `c2473bc`, Frontend-SWE `85f9aae` and AI-SWE `703cb9f`. It describes source-controlled runtime configuration, not a live infrastructure inventory.

- Blue nodes are deployed application container instances; teal cylinders are logical data store instances or named volumes (as labeled).  
- Gray nodes are supporting infrastructure or external systems.  
- Boundaries show deployment nodes/networks or runtime groups. A Docker container, logical C4 container and internal Backend component are not interchangeable.  
- Solid arrows describe configured local connections; dashed arrows describe conditional integrations or required additional network configuration. Production view is explicitly a proposal, not an observed deployment.

## 2. Local development deployment — as configured

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

```mermaid
flowchart TB
    subgraph HOST["Developer Workstation — Local Development"]
        subgraph BROWSER["Browser [Deployment Node]"]
            WEB["Web Application<br/>[Container Instance: React SPA]"]
        end
        subgraph NODE["Node.js Runtime [Deployment Node]"]
            VITE["Vite Dev Server<br/>[Infrastructure: localhost:5173]"]
        end
        subgraph DOCKER["Docker Engine [Deployment Node]"]
            subgraph BE_STACK["Backend-SWE compose.dev.yaml"]
                BE["backend<br/>[Container Instance: Java 25 / Spring Boot 4.1.2]<br/>8080; API + scheduled workers"]
                PG[("postgres<br/>[Container Instance: PostgreSQL 17 Alpine]<br/>5432")]
                MP["mailpit<br/>[Infrastructure: Mailpit 1.27.4]<br/>SMTP 1025 / UI 8025"]
                subgraph STORAGE["storage-private network / shared namespace"]
                    GW["image-storage<br/>[Infrastructure: Python signed S3 gateway]<br/>4567"]
                    LS[("localstack<br/>[Container Instance: LocalStack 4.14.0 S3]<br/>namespace loopback 4566")]
                end
                PV[("postgres-data<br/>[Infrastructure: named volume]")]
                CP[("product-checkpoints<br/>[Infrastructure: named volume]")]
            end
            subgraph AI_STACK["AI-SWE compose.yaml (separate Compose project)"]
                AI["ai<br/>[Container Instance: Python 3.12 / FastAPI]<br/>8001"]
            end
            BOOT["bootstrap<br/>[Infrastructure: on-demand helper]<br/>compose.bootstrap.yaml supplement"]
        end
    end
    GOOGLE["Google Identity<br/>[External System]"]
    VN["VNPay<br/>[External System: sandbox configurable]"]
    LLM["LLM Provider<br/>[External System]"]
    WEB -->|"HTTP :5173; HMR WebSocket"| VITE
    WEB -->|"Live API mode; HTTP 127.0.0.1:18081 → 8080"| BE
    BE -->|"default network; JDBC / postgres:5432"| PG
    BE -->|"default network; SMTP mailpit:1025"| MP
    WEB -.->|"Development mail inspection; HTTP 127.0.0.1:8025"| MP
    BE -->|"storage-private; signed S3 HTTP localstack:4567"| GW
    WEB -->|"Presigned HTTP 127.0.0.1:14567 → 4567"| GW
    GW -->|"Shared network namespace; raw S3 loopback :4566"| LS
    PG ---|"RW /var/lib/postgresql/data"| PV
    BE ---|"RW /catalog-checkpoints"| CP
    CP -->|"RO restore /catalog-product-checkpoints"| LS
    BOOT -.->|"On demand; DB import / verification"| PG
    BOOT -.->|"On demand; signed S3 import"| GW
    BOOT -.->|"RW checkpoint mount"| CP
    BE -.->|"Chat and recommendation HTTP; reachable AI endpoint required"| AI
    AI -.->|"Public catalog GET; reachable Backend endpoint required"| BE
    WEB -.->|"OAuth navigation; HTTPS"| GOOGLE; WEB -.->|"Review summary GET; HTTP 127.0.0.1:8001"| AI
    BE -.->|"OAuth 2.0 / OIDC; HTTPS"| GOOGLE
    WEB -.->|"Navigate to signed pay URL; HTTPS / return"| VN
    VN -.->|"Signed IPN; externally reachable callback required"| BE
    BE -.->|"Signed transaction query; HTTPS"| VN
    AI -.->|"Chat completions; configured provider HTTPS"| LLM
    classDef app fill:#1769aa,color:#fff,stroke:#104b80
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    classDef infra fill:#64748b,color:#fff,stroke:#475569
    class WEB,BE,AI app
    class PG,LS,PV,CP data
    class VITE,MP,GW,BOOT,GOOGLE,VN,LLM infra
    style HOST fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
    style BROWSER fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style DOCKER fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style BE_STACK fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style STORAGE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style AI_STACK fill:transparent,stroke:#64748b,stroke-dasharray:6 4
```

&nbsp;

The browser SPA executes on the developer's device; Vite serves development assets and HMR. Backend, PostgreSQL, LocalStack, its gateway and Mailpit are Compose services. The AI service can instead run as a standalone Uvicorn process; the two AI run modes are alternatives.

### 2.1. Nodes, port mappings and exposure

| Runtime node/service | Default host endpoint | Internal endpoint | Responsibility |
| :---- | :---- | :---- | :---- |
| Vite dev server | `localhost:5173` (default Vite port) | Host process | Development asset delivery, HMR; `npm run dev:api` selects live API mode. |
| backend | `127.0.0.1:18081` via `SERVER_PORT` | `backend:8080` (0.0.0.0 inside container) | Java 25 JRE / Spring Boot; one API process with in-process scheduled workers including payment reconciliation. |
| postgres | `127.0.0.1:55433` via `LOCAL_DB_PORT` | `postgres:5432` | PostgreSQL 17 Alpine; database and durable payment work. |
| image-storage gateway | `127.0.0.1:14567` via `LOCAL_STORAGE_PORT` | `localstack:4567` (shared namespace) | Signed S3 HTTP interface, gateway container runs Python using pinned LocalStack image. |
| LocalStack raw S3 | Not published | `127.0.0.1:4566` within shared namespace | S3 emulator, Hypercorn binds loopback; no ordinary private-bridge/host raw access. |
| mailpit | `127.0.0.1:8025` via `LOCAL_MAILPIT_PORT` | `mailpit:8025` HTTP; `mailpit:1025` SMTP not host-published | Development email transport and inspection UI. |
| ai | `127.0.0.1:8001` | `ai:8001`, 0.0.0.0 in AI container | Separate FastAPI / Uvicorn service; joins the Backend network through compose.ai.local.yaml. |
| bootstrap | None | On-demand service | Private dataset import/verification; not an always-running application container. |

All Compose host mappings shown are loopback-only in the checked development files. A port mapping does not make the service reachable by a remote payment provider.

### 2.2. Docker networking and storage

| Boundary | Participating services / role |
| :---- | :---- |
| Backend default Compose network | backend, postgres, mailpit; bootstrap also participates when the supplement is invoked. |
| `storage-private` | backend, localstack, bootstrap when invoked. `image-storage` uses `network_mode: service:localstack`, so shares LocalStack's namespace. |
| AI Compose project | Joins the external network backend-swe-demo\_default through compose.ai.local.yaml; service-name DNS is shared with Backend's network. |

The signed gateway listens on 4567, validates and forwards requests to the raw S3 service on namespace loopback 4566\. The `storage-private` bridge is not marked `internal: true`; loopback binding of the raw endpoint is the enforced boundary. The local S3 endpoints are different for Backend service traffic (`http://localstack:4567`) and browser-signed URLs (`http://127.0.0.1:14567`).

| Volume | Mount / access | Purpose |
| :---- | :---- | :---- |
| `postgres-data` | postgres: `/var/lib/postgresql/data`, RW | Persistent transactional data including payment sessions, evidence, jobs and ledger. |
| `product-checkpoints` | backend: `/catalog-checkpoints`, RW | Verified final-image checkpoint bytes/metadata, not all temporary uploads. |
| `product-checkpoints` | localstack: `/catalog-product-checkpoints`, RO | Restore completed image objects during startup; LocalStack native persistence is disabled (`PERSISTENCE=0`). |
| `product-checkpoints` | bootstrap: `/catalog-checkpoints`, RW when invoked | Import and restore demo image data. |

The checkpoint mechanism supports local image recovery; it does not constitute production backup or atomic filesystem/DB commit. Removing the named volumes removes retained state. Source-controlled helper configuration mounts the dataset/migrations/reviewed artifact and produces private reports; it is an operational tool, not an FG-06 bulk import endpoint.

### 2.3. Frontend and live API configuration

The Frontend has live API mode and optional development mock plugin; do not run both with conflicting URL configuration. For the Backend Compose defaults, set:

```env
VITE_API_URL=http://127.0.0.1:18081
VITE_ENABLE_MOCK=false
```

&nbsp;

Start through the documented live API script `npm run dev:api`. Ensure Backend CORS/allowed origins and browser-visible storage signing endpoint match the actual frontend host and port. Protected operations require appropriate Bearer JWTs. Live mode does not guarantee all frontend screens are connected to their implemented APIs. The product-detail review summary calls the AI service directly through VITE\_AI\_URL, set to http\://127.0.0.1:8001 locally (VITE\_AI\_URL=http\://127.0.0.1:8001).

### 2.4. Backend ↔ AI integration: updated current configuration

| Setting | Existing value in source/configuration |
| :---- | :---- |
| Backend common `RECOMMENDATION_AI_URL` | `http://127.0.0.1:8001` default (environment override supported) |
| Backend common `CHAT_AI_URL` | `http://127.0.0.1:8001` default |
| Backend Compose `CHAT_AI_URL` | `http://host.docker.internal:8001` default; `extra_hosts: host.docker.internal:host-gateway` |
| Recommendation key | Backend `RECOMMENDATION_AI_KEY` must match AI `RECOMMENDATION_SERVICE_KEY` |
| AI standalone Backend setting | `BACKEND_API_BASE_URL=http://localhost:8000` in example |
| AI Compose Backend setting | `BACKEND_API_BASE_URL=http://backend:8080 (shared network)` |
| Backend Compose internal vs host port | 8080 vs 18081 |
| AI Compose internal vs host port | 8001 vs 8001 (host loopback binding) |

The AI Compose project joins the Backend default network through compose.ai.local.yaml (external network backend-swe-demo\_default), so the two services resolve each other by service name.

On the shared network the services are configured as:

```env
# Backend (shared-network values)
CHAT_AI_URL=http://ai:8001
RECOMMENDATION_AI_URL=http://ai:8001
RECOMMENDATION_AI_KEY=<shared-service-key>
# AI
BACKEND_API_BASE_URL=http://backend:8080
RECOMMENDATION_SERVICE_KEY=<same-shared-service-key>
```

&nbsp;

Keep the service key private. Another supported run mode is standalone AI on the host, which the Backend container reaches through http\://host.docker.internal:8001 and the host-gateway mapping.

Backend implements recommendation HTTP calls and chat forwarding (`/api/chat` → `/api/v1/chat`). AI calls Backend public catalog GETs and configured LLM through HTTPX. AI Compose now explicitly forwards `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL`, `LLM_TIMEOUT`; values must still be supplied for live chat. No LLM credentials required merely for AI startup/health. Backend chat response timeout defaults to 35000 ms.

### 2.5. VNPay integration and scheduled work

The local application profile declares `VNPAY_ENABLED=false` by default, configurable credentials and sandbox payment/query endpoints, a default browser return at `http://localhost:5173/checkout/payment/return` and optional `VNPAY_IPN_URL`. Payment session/status and signed callback endpoints are implemented; credentials and reachable runtime configuration are required.

- Browser follows the signed payment URL; browser return is not proof of settlement.  
- Provider IPN is `GET /api/payments/vnpay/ipn`; local Backend returns an acknowledgement after signature/evidence handling. An actual remote IPN needs a reachable callback endpoint; the default loopback host mapping is not publicly reachable.  
- Backend can query VNPay over HTTPS using the configured signed transaction-query API. `PaymentJobWorker` is an internal scheduled component enabled by default unless configuration disables it, and skips work when VNPay is disabled. Durable jobs and session/evidence rows reside in PostgreSQL, not a separate broker/worker container.  
- The same Backend also serves ordinary COD, points and order processing when VNPay is unavailable. No live sandbox payment test or public callback is asserted by this document.

### 2.6. Readiness and operational bootstrap

| Component | Source-defined readiness or role |
| :---- | :---- |
| PostgreSQL | `pg_isready` healthcheck. |
| LocalStack | Upstream storage/initialization healthcheck before gateway service. |
| image-storage | Python gateway healthcheck. |
| Mailpit | `/mailpit readyz`. |
| Backend | HTTP public product listing readiness probe; depends on healthy PostgreSQL, gateway and Mailpit. Not dependent on AI. |
| AI | Separate process/container health endpoint `/api/v1/health`; process health does not establish catalog/LLM connectivity. |
| Bootstrap | `compose.bootstrap.yaml` supplemental on-demand service; the documented `scripts/start-dev.sh`/platform startup workflow verifies approved artifacts and initializes/imports demo data. Plain Compose startup is not equivalent to the full demo bootstrap. |

## 3. Proposed AWS production topology — not verified deployment

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

PA4 proposed an EC2, Nginx, Docker and AWS S3 topology. Retained below only as a possible production design, updated with the current logical relationships. Source establishes a compatible production application profile, not live cloud infrastructure, a deployed domain, TLS certificate, production Compose stack, CI/CD roll-out, working Google/SMTP/LLM/VNPay or any specific EC2 instance type. A production-compatible VNPay configuration and endpoint reachability require release verification, since the reviewed explicit VNPay environment bindings are in the local profile.

```mermaid
flowchart TB
    subgraph DEVICE["User Device [Deployment Node]"]
        WEB["React SPA<br/>[Container Instance]"]
    end
    subgraph AWS["AWS — Proposed, not deployed"]
        subgraph EC2["EC2 / Linux [Proposed Deployment Node]"]
            NGINX["Nginx<br/>[Proposed Infrastructure: HTTPS / static assets / reverse proxy]"]
            subgraph PRIVATE["Proposed private Docker application network"]
                BE["Backend API<br/>[Container Instance: Spring Boot / 8080]"]
                PG[("Database<br/>[Container Instance: PostgreSQL / 5432]")]
                AI["AI Service<br/>[Container Instance: FastAPI / 8001]"]
            end
            EBS[("EBS-backed PostgreSQL volume<br/>[Proposed Infrastructure]")]
        end
        S3[("AWS S3<br/>[Container Instance: private object storage]")]
    end
    VN["VNPay<br/>[External System]"]
    GOOGLE["Google Identity<br/>[External System]"]
    SMTP["SMTP Provider<br/>[External System]"]
    LLM["LLM Provider<br/>[External System]"]
    WEB -.->|"HTTPS 443: assets and API"| NGINX
    NGINX -.->|"HTTP private :8080"| BE
    BE -.->|"JDBC / TCP :5432"| PG
    PG --- EBS
    BE -.->|"HTTP JSON: recommendation + chat"| AI
    AI -.->|"HTTP JSON: public catalog reads"| BE
    BE -.->|"Signed S3 API / HTTPS"| S3
    WEB -.->|"Presigned GET / PUT / HTTPS"| S3
    WEB -.->|"Payment / return; HTTPS"| VN
    VN -.->|"Signed IPN via public HTTPS"| NGINX
    BE -.->|"Signed provider query HTTPS"| VN
    WEB -.->|"OAuth navigation HTTPS"| GOOGLE
    BE -.->|"OAuth 2.0 / OIDC HTTPS"| GOOGLE
    BE -.->|"SMTP / STARTTLS"| SMTP
    AI -.->|"HTTPS / LLM API"| LLM
    classDef app fill:#1769aa,color:#fff,stroke:#104b80
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    classDef infra fill:#64748b,color:#fff,stroke:#475569
    class WEB,BE,AI app
    class PG,EBS,S3 data
    class NGINX,VN,GOOGLE,SMTP,LLM infra
    style AWS fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
    style EC2 fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style PRIVATE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
```

&nbsp;

All proposed application traffic uses defined private service endpoints and a public HTTPS gateway. The production profile specifies database environment variables, S3 region/bucket and SMTP authentication/STARTTLS. No local gateway, LocalStack, Mailpit or demo bootstrap is required by this proposed production view. Actual AWS deployment, IAM role, security groups, secrets, database backup, TLS, CORS, callback registration and deployment manifest must be implemented and reviewed separately.

## 4. PA4 → PA5 changes

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

- Update Backend-to-AI paths to include chat, host-gateway mapping and the shared Compose network; explicitly show AI Compose LLM settings.  
- Include VNPay browser navigation, signed IPN, signed reconciliation query and the local-vs-public reachability constraint.  
- Keep durable payment work inside the Backend process and PostgreSQL, not a new worker service.  
- Retain exact development port mappings, shared storage namespace, named volumes and on-demand bootstrap, and distinguish them from proposed AWS infrastructure.  
- No claims about live production or CI/CD that the source does not establish.

## 5. Source evidence

Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Trịnh Văn Thành

- [PA4 original Deployment Diagram](https://github.com/Adiff-git/docs-SWE/blob/8cd58ea8bbde9de4a1d0c3c6c5b794a6d05569dd/PA4/DeploymentDiagram/Deployment%20Diagram.md).  
- [Backend compose.dev.yaml](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/compose.dev.yaml), [compose.bootstrap.yaml](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/compose.bootstrap.yaml), [Dockerfile.demo](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/Dockerfile.demo), [README](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/README.md).  
- [Backend .env.example](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/.env.example), [application.properties](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/resources/application.properties), [local profile](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/resources/application-local.properties), [production profile](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/resources/application-prod.properties), [PaymentJobWorker](https://github.com/Adiff-git/Backend-SWE/blob/c2473bc6dcf7afa4382045685b1ca5b19a799cc9/demo/src/main/java/com/example/demo/checkout/payment/service/impl/PaymentJobWorker.java).  
- [AI Compose](https://github.com/Adiff-git/AI-SWE/blob/703cb9fc2232348baa283ff1f1de2b9098809069/compose.yaml), [AI environment example](https://github.com/Adiff-git/AI-SWE/blob/703cb9fc2232348baa283ff1f1de2b9098809069/.env.example), [AI README](https://github.com/Adiff-git/AI-SWE/blob/703cb9fc2232348baa283ff1f1de2b9098809069/README.md).  
- [Frontend package manifest](https://github.com/Adiff-git/Frontend-SWE/blob/85f9aaefcee820c2f15c5e08fa32edb8cec6d137/package.json), [Vite configuration](https://github.com/Adiff-git/Frontend-SWE/blob/85f9aaefcee820c2f15c5e08fa32edb8cec6d137/vite.config.js).

**Verification status:** Source and configuration review completed against the baseline commits.
