
# D — Deployment Diagram
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành



**Project:** Chạm Tech — Electronics E-Commerce Platform

This document describes the deployment architecture of Chạm Tech, including its application container instances, runtime environments, infrastructure nodes, network boundaries, persistent storage and external service integrations.

Two deployment environments are presented:

- Local Development — based on the existing repository configurations.
- Proposed AWS Production — the intended cloud deployment architecture.

The local development environment reflects implemented runtime configurations and supported service interfaces. Cross-service integrations may require additional configuration.

The proposed production environment represents the intended deployment topology and does not claim that a live AWS deployment has already been established.

## Diagram Key
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The following notation applies to both deployment diagrams.

| Notation | Meaning |
|---|---|
| Blue rectangle, `[Container Instance]` | A deployed instance of an application container defined in the C4 Level 2 Container Diagram. |
| Teal cylinder, `[Container Instance]` | A deployed instance of a logical persistent data store. |
| Teal cylinder, `[Infrastructure]` | Persistent infrastructure storage, such as a Docker named volume or EBS volume. |
| Gray rectangle, `[Infrastructure Node]` | Supporting runtime infrastructure, such as a web server, gateway or development tool. |
| Gray rectangle, `[External System]` | A supporting system outside the Chạm Tech application boundary. |
| Dashed enclosing boundary | A deployment node, runtime environment or infrastructure boundary. |
| Solid directed arrow | A configured communication path or supported runtime interaction within the represented environment. |
| Dashed directed arrow | A conditional integration or communication path requiring additional configuration. |
| Undirected connection | A persistent storage attachment or infrastructure association. |

The arrows describe communication and runtime dependencies rather than chronological execution sequences.

Port numbers in the local development diagram represent default configuration values and may be changed through environment variables.

All infrastructure and communication paths in the proposed production diagram represent planned configurations.

## 1. Local Development Deployment
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

### 1.1. Deployment Diagram
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

```mermaid
flowchart TB

    subgraph HOST["Developer Workstation — Local Development Environment"]
        direction TB

        subgraph BROWSER["Web Browser [Deployment Node]"]
            SPA["Web Application<br/>[Container Instance]<br/>React 19 / JavaScript SPA"]
        end

        subgraph FRONTEND["Node.js Runtime [Deployment Node]"]
            VITE["Vite Development Server<br/>[Infrastructure Node]<br/>HTTP localhost:5173"]
        end

        subgraph DOCKER["Docker Engine [Deployment Node]"]
            direction TB

            subgraph BACKEND_STACK["Backend-SWE — Docker Compose"]
                direction TB

                subgraph BE_NODE["backend [Deployment Node: Docker Container]"]
                    BE["Backend API<br/>[Container Instance]<br/>Java 25 / Spring Boot 4.1.2<br/>Internal port 8080"]
                end

                subgraph DB_NODE["postgres [Deployment Node: Docker Container]"]
                    PG[("Database<br/>[Container Instance]<br/>PostgreSQL 17 Alpine<br/>Internal port 5432")]
                end

                subgraph STORAGE["Storage — Shared Network Namespace"]

                    subgraph GW_NODE["image-storage [Deployment Node: Docker Container]"]
                        GW["Signed S3 Gateway<br/>[Infrastructure Node]<br/>Python / HTTP 4567"]
                    end

                    subgraph LS_NODE["localstack [Deployment Node: Docker Container]"]
                        LS[("Image Object Storage<br/>[Container Instance]<br/>LocalStack S3 4.14.0<br/>127.0.0.1:4566")]
                    end

                end

                subgraph MAIL_NODE["mailpit [Deployment Node: Docker Container]"]
                    MP["Email Transport<br/>[External System Instance]<br/>Mailpit 1.27.4<br/>SMTP 1025 / HTTP 8025"]
                end

                PV[("postgres-data<br/>[Infrastructure]<br/>Docker Named Volume")]

                CP[("product-checkpoints<br/>[Infrastructure]<br/>Docker Named Volume")]

            end

            subgraph AI_STACK["AI-SWE — Separate Docker Compose"]

                subgraph AI_NODE["ai [Deployment Node: Docker Container]"]
                    AI["AI Service<br/>[Container Instance]<br/>Python 3.12 / FastAPI / Uvicorn<br/>Internal port 8001"]
                end

            end

        end

    end

    GOOGLE["Google Identity<br/>[External System]<br/>OAuth 2.0 / OpenID Connect"]

    LLM["LLM Provider<br/>[External System]<br/>OpenAI-compatible Chat Completions API"]

    SPA -->|"Loads frontend assets and HMR<br/>HTTP localhost:5173 / WebSocket"| VITE

    SPA -.->|"Calls business APIs<br/>HTTP 127.0.0.1:18081 to 8080<br/>UI integration varies"| BE

    BE -->|"Reads and writes business data<br/>JDBC / TCP postgres:5432"| PG

    PG ---|"Persistent data mount"| PV

    BE -->|"Signed S3 operations<br/>HTTP localstack:4567"| GW

    SPA -.->|"Transfers images using signed URLs<br/>HTTP 127.0.0.1:14567 to 4567<br/>UI integration varies"| GW

    GW -->|"Validated S3 requests<br/>HTTP 127.0.0.1:4566<br/>Namespace loopback"| LS

    BE -->|"Writes verified final-image checkpoints<br/>Read/write mount"| CP

    CP -->|"Restores final image objects at startup<br/>Read-only mount"| LS

    BE -.->|"Sends verification messages<br/>SMTP mailpit:1025; if enabled"| MP

    SPA -.->|"Development mail inspection<br/>HTTP 127.0.0.1:8025"| MP

    BE -.->|"Recommendation inference<br/>HTTP / JSON / X-Recommendation-Key<br/>Network configuration required"| AI

    AI -.->|"Read-only catalog queries<br/>HTTP / REST JSON<br/>Network configuration required"| BE

    SPA -.->|"Browser authorization redirects<br/>HTTPS; if enabled"| GOOGLE

    BE -.->|"Identity provider interactions<br/>HTTPS / OAuth 2.0 / OIDC; if enabled"| GOOGLE

    AI -.->|"Requests chat completions<br/>HTTP(S) / JSON<br/>Provider configuration required"| LLM

    classDef app fill:#1769aa,color:#fff,stroke:#104b80
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    classDef infra fill:#64748b,color:#fff,stroke:#475569
    classDef external fill:#64748b,color:#fff,stroke:#475569

    class SPA,BE,AI app
    class PG,LS,PV,CP data
    class VITE,GW infra
    class MP,GOOGLE,LLM external

    style HOST fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
    style BROWSER fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style FRONTEND fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style DOCKER fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style BACKEND_STACK fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style AI_STACK fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style BE_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style DB_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style STORAGE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style GW_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style LS_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style MAIL_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style AI_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
```

### 1.2. Deployment Nodes and Infrastructure
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

| Deployment node | Technology / runtime | Responsibilities | Communication |
|---|---|---|---|
| Developer Workstation | Local physical machine and operating system | Hosts the development browser, Node.js runtime, Docker Engine and project source code. | Localhost connections, Docker networking and outbound internet connections when required. |
| Web Browser | Desktop web browser | Executes the React Web Application instance and renders customer and administration interfaces. | HTTP to the Vite development server and Backend API; direct presigned HTTP image transfers; HTTPS identity-provider navigation when enabled. |
| Node.js Runtime | Node.js 22 LTS or newer, npm, Vite | Builds and serves frontend development assets and provides hot module replacement. | HTTP localhost:5173 and WebSocket-based HMR. |
| Docker Engine | Docker Engine and Docker Compose | Runs backend, database, storage gateway, LocalStack and Mailpit containers. The AI service has a separate Compose configuration. | Docker bridge networks, container DNS, port mappings and named-volume mounts. |
| Backend Docker Container | Eclipse Temurin Java 25 JRE, Spring Boot 4.1.2 | Runs the Backend API instance, including business services, authentication, authorization, transactions and integrations. | Internal HTTP 8080; JDBC 5432; signed S3 HTTP 4567; SMTP 1025; configurable AI HTTP endpoints. |
| PostgreSQL Docker Container | PostgreSQL 17 Alpine | Runs the relational Database instance and persists transactional business data. | PostgreSQL protocol over TCP 5432; persistent named-volume attachment. |
| Signed S3 Gateway Docker Container | Python process using the pinned LocalStack image | Validates signed S3 requests and forwards permitted operations to the LocalStack raw S3 endpoint. | HTTP 4567 from the backend and published host endpoint; HTTP 4566 to LocalStack through shared namespace loopback. |
| LocalStack Docker Container | LocalStack 4.14.0, S3 emulation, Hypercorn | Implements the local Image Object Storage instance and restores completed image objects during startup. | Raw S3 endpoint bound to namespace loopback 127.0.0.1:4566; checkpoint volume mounted read-only. |
| Mailpit Docker Container | Mailpit 1.27.4 | Provides the local SMTP service and development email-inspection interface. | SMTP 1025 on the Docker network; HTTP 8025 through the loopback host mapping. |
| AI Docker Container | Python 3.12, FastAPI, Uvicorn, HTTPX | Runs the AI Service instance, including recommendation inference, shopping-agent APIs and LLM integration. | HTTP 8001; configurable outbound HTTP(S) catalog requests and LLM requests. |
| PostgreSQL Named Volume | Docker volume `postgres-data` | Preserves PostgreSQL data across ordinary container recreation. | Mounted at `/var/lib/postgresql/data` inside PostgreSQL. |
| Image Checkpoint Named Volume | Docker volume `product-checkpoints` | Preserves verified final-image bytes and metadata for local storage recovery. | Read/write mount in the backend and read-only mount in LocalStack. |

The AI service can alternatively run as a standalone Python/Uvicorn process outside Docker. The deployment diagram represents the separate AI Compose option rather than running both AI instances simultaneously.

### 1.3. Port Mappings and Network Exposure
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

| Service | Default host endpoint | Internal endpoint | Exposure |
|---|---|---|---|
| Vite development server | `localhost:5173` | Host process | Local development access. |
| Backend API | `127.0.0.1:18081` | `backend:8080` | Loopback-published host port. |
| PostgreSQL | `127.0.0.1:55433` | `postgres:5432` | Configurable loopback-published database port. |
| Signed S3 Gateway | `127.0.0.1:14567` | `localstack:4567` | Loopback-published signed storage endpoint. |
| Raw LocalStack S3 | Not published | `127.0.0.1:4566` | Accessible only through the trusted shared network namespace. |
| Mailpit SMTP | Not published | `mailpit:1025` | Backend Compose network only. |
| Mailpit Web UI | `127.0.0.1:8025` | `mailpit:8025` | Loopback-published development inspection endpoint. |
| AI Service | `127.0.0.1:8001` | `ai:8001` | Loopback-published by the separate AI Compose configuration. |

The host port and container port are distinct. Applications inside Docker should use reachable container-network endpoints rather than assuming that host loopback addresses refer to other containers.

For example, `127.0.0.1:8001` inside the backend container refers to that container's own network namespace, not automatically to the AI service running elsewhere.

### 1.4. Docker Network Architecture
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The Backend-SWE development Compose configuration defines two network boundaries:

| Network | Participating services | Responsibility |
|---|---|---|
| Default Compose network | Backend, PostgreSQL and Mailpit | Business-data access and local email communication. |
| `storage-private` network | Backend and LocalStack, including the shared gateway namespace | Restricts ordinary access to the local image-storage subsystem. |

The backend participates in both networks.

The signed gateway uses `network_mode: service:localstack`, allowing it to share the LocalStack network namespace.

The gateway exposes HTTP port 4567 and forwards validated requests to the raw S3 service bound to `127.0.0.1:4566` within that namespace.

The raw S3 endpoint is not published to the host or exposed as an ordinary bridge-network endpoint.

The `storage-private` bridge is a separate Docker network, but it is not configured as an `internal: true` network. The raw endpoint's loopback binding provides the enforced storage-access boundary.

The gateway validates signed requests, including request signatures, payload integrity and expiry. Development credentials and the emulator are not substitutes for production IAM and storage-security controls.

### 1.5. Frontend and Backend Integration
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The Frontend-SWE application uses React, JavaScript and Vite.

During development, Vite serves the frontend assets and the Web Application executes inside the browser.

The frontend uses the configurable `VITE_API_URL` setting to identify its backend endpoint.

For the default local backend Compose configuration, the intended browser-accessible API base URL is:

```env
VITE_API_URL=http://127.0.0.1:18081
```

Protected backend operations use Bearer JWT authentication.

Image-transfer workflows use backend-issued presigned URLs and communicate directly with the signed storage endpoint.

The frontend and backend repositories are developed independently. The availability of backend endpoints and frontend configuration does not establish that every frontend workflow is fully integrated.

### 1.6. Backend and AI Service Integration
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

Backend-SWE and AI-SWE currently maintain separate development Compose configurations.

The backend Compose file does not automatically start the AI service, and the independent Compose configurations do not automatically establish a shared Docker network.

The existing default endpoint values are:

| Configuration | Existing default |
|---|---|
| Backend `RECOMMENDATION_AI_URL` | `http://127.0.0.1:8001` |
| AI standalone `BACKEND_API_BASE_URL` | `http://localhost:8000` |
| AI Compose `BACKEND_API_BASE_URL` | `http://backend:8000` |
| Backend internal HTTP port | `8080` |
| Backend published host port | `18081` |
| AI internal and published HTTP port | `8001` |

These defaults require adjustment when integrating the separately deployed Docker services.

One proposed integration approach is to connect the backend and AI containers to a shared application network and configure the corresponding service-name endpoints:

```env
# Backend configuration
RECOMMENDATION_AI_URL=http://ai:8001
RECOMMENDATION_AI_KEY=<shared-service-key>

# AI configuration
BACKEND_API_BASE_URL=http://backend:8080
RECOMMENDATION_SERVICE_KEY=<shared-service-key>
```

The shared service key must be configured securely and have matching values on both services.

The shared-network configuration above is an integration proposal, not a claim that a unified Compose configuration is already present in the repository.

The implemented communication responsibilities are:

| Direction | Responsibility | Protocol |
|---|---|---|
| Backend API to AI Service | Personalized and similar-product recommendation inference. | HTTP(S)/JSON with `X-Recommendation-Key`. |
| AI Service to Backend API | Read-only retrieval of published product catalog information. | HTTP(S)/REST JSON through public catalog GET endpoints. |
| AI Service to LLM Provider | Chat completions and tool-calling requests. | OpenAI-compatible HTTP(S)/JSON API. |

The backend remains the owner of customer identity, business authorization and transactional data.

The AI service does not directly access PostgreSQL.

The AI-side shopping-agent endpoint is implemented, but the complete customer-facing chatbot integration remains under development.

The intended customer request path is:

**Web Application → Backend API → AI Service**

The frontend is not intended to bypass the backend and communicate directly with the internal AI service.

### 1.7. LLM Provider Configuration
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The AI service implements a provider-independent LLM interface through an OpenAI-compatible Chat Completions adapter.

The integration uses the following runtime configuration:

```env
LLM_BASE_URL=<provider-api-base-url>
LLM_API_KEY=<provider-api-key>
LLM_MODEL=<provider-model-name>
LLM_TIMEOUT=30
```

The AI service sends HTTP(S)/JSON requests to the configured `/chat/completions` endpoint.

The provider and model are configurable and are not hardcoded into the application.

The existing standalone AI settings support these variables. However, the current AI Compose environment declaration does not explicitly forward the LLM configuration variables into the Docker container.

Additional runtime environment configuration is therefore required when enabling the LLM integration inside Docker.

The AI service can start without configured LLM credentials, but generated shopping-agent responses require a valid provider configuration.

HTTPS should be used for remote LLM providers.

### 1.8. Local Persistent Storage and Recovery
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The local environment uses two Docker named volumes.

| Volume | Container | Mount path | Access |
|---|---|---|---|
| `postgres-data` | PostgreSQL | `/var/lib/postgresql/data` | Read/write |
| `product-checkpoints` | Backend | `/catalog-checkpoints` | Read/write |
| `product-checkpoints` | LocalStack | `/catalog-product-checkpoints` | Read-only |

The PostgreSQL volume preserves database contents across normal container restarts and recreation.

The LocalStack emulator is configured with native persistence disabled. The project instead implements a local image-checkpoint mechanism for verified final-image objects.

The backend writes image checkpoints through the shared storage implementation when final images are successfully promoted.

Although the volume retains the historical name `product-checkpoints`, the shared checkpoint implementation supports final images across applicable project media modules rather than only product images.

During LocalStack initialization, the restore hook reads the checkpoint volume, validates checkpoint metadata and image contents, and restores the corresponding image objects.

Storage readiness depends on successful initialization and restoration.

Pending staging uploads are deliberately excluded from the completed-image recovery guarantee.

The checkpoint mechanism provides local emulator recovery rather than a production backup strategy. Checkpoints may contain orphan image objects after a database transaction rollback because filesystem writes are not part of the PostgreSQL transaction.

Deleting the named volumes removes their retained data. Database backups and production disaster-recovery procedures must be managed separately.

### 1.9. Container Startup and Readiness
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The Backend-SWE Compose configuration defines readiness checks and startup dependencies.

| Service | Readiness mechanism |
|---|---|
| PostgreSQL | `pg_isready` verifies database readiness. |
| LocalStack | Upstream storage checks verify S3 availability and successful initialization hooks. |
| Signed S3 Gateway | Python-based gateway health check verifies the supporting storage service. |
| Mailpit | Mailpit readiness command. |
| Backend API | HTTP catalog-readiness request to the product listing endpoint. |
| AI Service | HTTP health check against `/api/v1/health` in the AI Dockerfile. |

The backend Compose service depends on healthy PostgreSQL, signed image storage and Mailpit services.

The AI service is managed independently and is not a startup dependency in the existing backend Compose file.

The AI health endpoint verifies process availability. It does not establish successful live LLM inference, backend connectivity or complete recommendation integration.

### 1.10. Demo Data Bootstrap
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The backend repository also provides `compose.bootstrap.yaml` and a dedicated demo-bootstrap Dockerfile.

The bootstrap helper is an on-demand development utility rather than a continuously running application container.

Its responsibilities include preparing and importing authorized demo data, coordinating database and image-storage initialization, consuming reviewed dataset artifacts and producing bootstrap reports.

The helper uses the local PostgreSQL and signed image-storage endpoints through the applicable Docker networks.

It also uses the image-checkpoint volume to support local image initialization and recovery.

The bootstrap helper is intentionally omitted from the primary runtime diagram because it does not serve ordinary customer requests.

Its presence in the repository does not imply that every dataset preparation, review or import operation has already been completed.

### 1.11. External Service Configuration
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

| External system | Local implementation or configuration |
|---|---|
| Google Identity | OAuth 2.0/OpenID Connect integration, disabled by default unless explicitly configured. |
| Email Transport | Mailpit provides the local SMTP service. Verification-message delivery depends on the email verification feature configuration. |
| LLM Provider | Configurable OpenAI-compatible provider. Live inference requires provider URL, credentials and model configuration. |

Local development supports these service interfaces without requiring every external integration to be enabled simultaneously.

## 2. Proposed AWS Production Deployment
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

### 2.1. Deployment Scope
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The proposed production environment uses a single AWS EC2 instance to host the application runtime infrastructure.

The intended architecture includes:

- Nginx as the public HTTPS entry point and static frontend host.
- Spring Boot Backend API running in a Docker container.
- PostgreSQL running in a private Docker container.
- FastAPI AI Service running in a private Docker container.
- EBS-backed persistent PostgreSQL storage.
- Private AWS S3 object storage.
- Configurable Google Identity, SMTP and LLM integrations.

This topology is intended to provide a manageable deployment environment for the course project.

It is adapted from the existing ProjectCV deployment approach and the production-compatible configuration already present in Backend-SWE.

The final AWS instance type, domain name, certificate, deployment manifest, credentials, network configuration and release procedure remain subject to implementation and verification.

### 2.2. Deployment Diagram
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

```mermaid
flowchart TB

    subgraph DEVICE["Customer Device [Deployment Node]"]

        subgraph BROWSER["Web Browser [Deployment Node]"]
            SPA["Web Application<br/>[Container Instance]<br/>React 19 / JavaScript SPA"]
        end

    end

    subgraph AWS["AWS Cloud — Proposed Production Environment"]
        direction TB

        subgraph EC2["Amazon EC2 [Deployment Node]<br/>Ubuntu Linux / Security Group"]
            direction TB

            subgraph DOCKER["Docker Engine / Compose [Deployment Node]"]

                subgraph NGINX_NODE["nginx [Deployment Node: Docker Container]"]
                    NGINX["Nginx<br/>[Infrastructure Node]<br/>HTTPS termination and reverse proxy<br/>Public port 443"]

                    STATIC["React Production Build<br/>[Deployment Artifact]<br/>Static dist files"]
                end

                subgraph PRIVATE["Non-public Application Network"]

                    subgraph BE_NODE["backend [Deployment Node: Docker Container]"]
                        BE["Backend API<br/>[Container Instance]<br/>Java 25 / Spring Boot 4.1.2<br/>Internal port 8080"]
                    end

                    subgraph DB_NODE["postgres [Deployment Node: Docker Container]"]
                        PG[("Database<br/>[Container Instance]<br/>PostgreSQL 17<br/>Internal port 5432")]
                    end

                    subgraph AI_NODE["ai [Deployment Node: Docker Container]"]
                        AI["AI Service<br/>[Container Instance]<br/>Python 3.12 / FastAPI / Uvicorn<br/>Internal port 8001"]
                    end

                end

                VOL[("postgres-data<br/>[Infrastructure]<br/>Persistent Docker Named Volume")]

            end

            EBS[("Amazon EBS<br/>[Infrastructure]<br/>Persistent Block Storage")]

            IAM["EC2 Instance Profile / IAM Role<br/>[Infrastructure]<br/>Scoped AWS service permissions"]

        end

        subgraph S3_NODE["Amazon S3 [Deployment Node: Managed Service]"]
            S3[("Image Object Storage<br/>[Container Instance]<br/>Private AWS S3 Bucket")]
        end

    end

    GOOGLE["Google Identity<br/>[External System]<br/>OAuth 2.0 / OpenID Connect"]

    SMTP["Email Transport<br/>[External System]<br/>Production SMTP Provider"]

    LLM["LLM Provider<br/>[External System]<br/>OpenAI-compatible Chat Completions API"]

    SPA -->|"Loads frontend assets and calls APIs<br/>HTTPS 443"| NGINX

    NGINX -->|"Serves static frontend artifacts"| STATIC

    NGINX -->|"Reverse proxies API requests<br/>HTTP backend:8080"| BE

    BE -->|"Reads and writes business data<br/>JDBC / TCP postgres:5432"| PG

    PG ---|"Persistent database mount"| VOL

    VOL ---|"Backed by persistent EC2 storage"| EBS

    BE -->|"Recommendation inference<br/>HTTP / JSON / X-Recommendation-Key"| AI

    AI -->|"Read-only published catalog queries<br/>HTTP / REST JSON"| BE

    BE -->|"Manages image objects<br/>HTTPS / Signed S3 API"| S3

    IAM ---|"Attached instance profile"| BE

    IAM -.->|"Grants scoped S3 permissions"| S3

    SPA -->|"Transfers authorized image objects<br/>Presigned HTTPS GET / PUT"| S3

    SPA -.->|"Authorization redirects<br/>HTTPS; if enabled"| GOOGLE

    BE -.->|"Identity provider interactions<br/>HTTPS / OAuth 2.0 / OIDC; if enabled"| GOOGLE

    BE -.->|"Sends verification messages<br/>SMTP 587 / Required STARTTLS; if enabled"| SMTP

    AI -.->|"Requests chat completions<br/>HTTPS / JSON; if configured"| LLM

    classDef app fill:#1769aa,color:#fff,stroke:#104b80
    classDef data fill:#0f766e,color:#fff,stroke:#115e59
    classDef infra fill:#64748b,color:#fff,stroke:#475569
    classDef external fill:#64748b,color:#fff,stroke:#475569
    classDef artifact fill:#475569,color:#fff,stroke:#334155

    class SPA,BE,AI app
    class PG,VOL,EBS,S3 data
    class NGINX,IAM infra
    class GOOGLE,SMTP,LLM external
    class STATIC artifact

    style DEVICE fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
    style BROWSER fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style AWS fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
    style EC2 fill:transparent,stroke:#64748b,stroke-width:2px,stroke-dasharray:6 4
    style DOCKER fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style PRIVATE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style NGINX_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style BE_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style DB_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style AI_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style S3_NODE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
```

The React production build is a deployment artifact rather than an additional application container. The Web Application container instance executes inside the user's browser.

The application-network boundary represents services without publicly published application ports. It does not imply that outbound internet access is disabled, because the backend and AI service require access to configured external providers.

### 2.3. Production Infrastructure Nodes
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

| Deployment node | Technology / infrastructure | Responsibilities | Communication |
|---|---|---|---|
| Customer Device | Desktop or mobile device with a web browser | Executes the deployed React Web Application and provides the customer-facing interface. | HTTPS 443, presigned HTTPS object transfers and optional identity-provider redirects. |
| Amazon EC2 | AWS virtual machine running Ubuntu Linux | Hosts Docker Engine, Docker Compose and application runtime infrastructure. | Public HTTPS ingress, restricted administrative SSH and controlled outbound connections. |
| Docker Engine / Compose | Docker runtime and proposed production Compose manifest | Manages application containers, service networking and persistent storage mounts. | Private container communication, image pulls and named-volume attachments. |
| Nginx Docker Container | Nginx web server and reverse proxy | Serves production frontend assets, terminates TLS and forwards API requests to the Backend API. | Public HTTPS 443 and private HTTP backend:8080. |
| Backend Docker Container | Java 25, Spring Boot 4.1.2 | Executes business APIs, authentication, authorization, transactions and service integrations. | Private HTTP 8080, JDBC 5432, AI HTTP 8001, S3 HTTPS, OAuth/OIDC HTTPS and optional SMTP. |
| PostgreSQL Docker Container | PostgreSQL 17 | Persists authoritative relational business data. | Private PostgreSQL TCP 5432 and persistent Docker-volume attachment. |
| AI Docker Container | Python 3.12, FastAPI, Uvicorn, HTTPX | Provides recommendation inference and AI shopping-agent capabilities. | Private HTTP 8001, backend REST catalog queries and external LLM HTTPS requests. |
| Amazon EBS | Persistent block storage | Provides persistent EC2 disk storage for database data and necessary deployment files. | Block-device attachment to the EC2 instance. |
| PostgreSQL Named Volume | Docker named volume located on EBS-backed storage | Preserves PostgreSQL data when the database container is recreated. | Filesystem mount into the PostgreSQL container. |
| Amazon S3 | AWS-managed object storage | Stores private image binaries and provides signed object access. | HTTPS S3 API and short-lived presigned HTTPS URLs. |
| IAM Role / Instance Profile | AWS IAM | Provides scoped AWS permissions for the EC2-hosted backend workload without requiring committed static AWS credentials. | AWS credential-provider mechanism and authorized AWS API requests. |
| External Identity Provider | Google OAuth 2.0/OpenID Connect | Provides federated authentication when enabled. | HTTPS authorization and token-related interactions. |
| External SMTP Provider | Configurable email service | Delivers production verification emails when enabled. | Authenticated SMTP, normally port 587 with required STARTTLS. |
| External LLM Provider | OpenAI-compatible API | Provides chat completion and tool-calling capabilities when configured. | HTTPS/JSON with provider credentials. |

### 2.4. Production Network and Access Control
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The EC2 instance provides a public web entry point through Nginx.

The backend, database and AI services communicate through the application container network without publicly publishing their internal service ports.

The proposed network-access policy is:

| Port | Purpose | Proposed access |
|---|---|---|
| TCP 443 | HTTPS web and API traffic | Public inbound access. |
| TCP 80 | HTTP redirect or certificate validation | Public only when required by the chosen TLS configuration. |
| TCP 22 | Administrative SSH and deployment | Restricted to authorized administrative or deployment sources. |
| TCP 8080 | Backend API | Non-public application network. |
| TCP 5432 | PostgreSQL | Non-public application network. |
| TCP 8001 | AI Service | Non-public application network. |

AWS Security Groups restrict EC2 network exposure.

The production database and AI service must not be exposed directly to the public internet.

Nginx provides the external HTTP(S) interface and forwards approved API traffic to the backend.

The backend enforces customer authentication, authorization and business access control.

The AI recommendation endpoints require their configured service key independently of customer JWT authentication.

Additional service-authentication and authorization mechanisms for future internal chatbot requests remain subject to cross-team integration decisions.

If backend and AI services are later deployed on different hosts, their communication must use an appropriately secured network and transport configuration.

### 2.5. Frontend Hosting and Reverse Proxy
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The frontend production build is generated through:

```bash
npm ci
npm run build
```

Vite produces static deployment artifacts in the `dist/` directory.

The proposed Nginx configuration serves these artifacts to web browsers and provides the SPA route fallback needed for client-side routing.

The React Web Application executes inside the user's browser after the necessary JavaScript and static assets have been downloaded.

The intended request routing is:

| Request | Destination |
|---|---|
| Frontend pages and static assets | Nginx static frontend hosting. |
| Backend REST API requests | Nginx reverse proxy to the Backend API. |
| Authorized image transfers | AWS S3 through backend-issued presigned URLs. |

The preferred production design uses the same public origin for frontend pages and backend API requests where practical.

The final Nginx routing rules, frontend API base URL, OAuth callback paths and browser-facing configuration must be coordinated before deployment.

Nginx is supporting deployment infrastructure rather than a separate business application container.

### 2.6. Production Backend Configuration
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The backend repository already provides a production Spring profile.

The intended production runtime activates:

```env
SPRING_PROFILES_ACTIVE=prod
```

The production environment supplies the required database connection, JWT settings, storage configuration and optional external-service configuration through secure runtime configuration.

Representative configuration groups include:

| Configuration group | Purpose |
|---|---|
| `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD` | PostgreSQL connection configuration. |
| JWT configuration | Access-token signing, validation and issuer settings. |
| `AWS_REGION`, `STORAGE_BUCKET` | Production AWS S3 configuration. |
| `RECOMMENDATION_AI_URL`, `RECOMMENDATION_AI_KEY` | Backend-to-AI recommendation integration. |
| Google Identity configuration | Client credentials, callback URI, allowed origins and frontend redirects. |
| Email verification configuration | Verification feature settings, cryptographic keys and sender configuration. |
| SMTP configuration | Production email-provider connection and authentication. |
| AI LLM configuration | Provider URL, credentials, model and timeout settings. |

Secrets must not be committed to source control or embedded in application images.

The production profile demonstrates application-level support for the intended infrastructure, but does not establish that the corresponding AWS resources or production runtime have already been configured.

### 2.7. Persistent Storage and Image Management
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

PostgreSQL remains the authoritative store for relational business data.

The proposed production environment mounts the PostgreSQL data directory into a Docker named volume backed by persistent EBS storage.

The deployment configuration must preserve this volume during ordinary application updates.

The database must not be recreated or deleted as an incidental consequence of updating the backend application.

Database backup, restore, retention and disaster-recovery procedures must be implemented and verified before production release.

AWS S3 replaces the LocalStack emulator and development-only signed gateway.

The intended production image architecture is:

| Data | Storage |
|---|---|
| Product, account, order and business records | PostgreSQL |
| Image metadata and object references | PostgreSQL |
| Image binary contents | Private AWS S3 bucket |
| Local image-checkpoint volume | Local development only |

The backend uses AWS SDK for Java v2 to manage image objects and generate time-limited presigned URLs.

The EC2 instance profile should provide only the permissions required for the intended storage operations.

The S3 bucket remains private. Authorized browser transfers use presigned URLs instead of making all stored images publicly readable.

S3 browser-access configuration, including applicable CORS rules, must be coordinated with the deployed frontend origin.

The production storage design does not depend on the local checkpoint-restoration mechanism.

### 2.8. Production External Integrations
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

#### Google Identity
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The backend supports Google OAuth 2.0 and OpenID Connect through its existing identity integration.

The production deployment requires appropriately configured client credentials, public HTTPS callback addresses, allowed frontend origins and trusted reverse-proxy settings.

The browser performs authorization navigation, while the backend handles the corresponding provider interactions and application authentication.

The integration remains disabled unless enabled and configured.

#### Email Transport
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

Mailpit is a development-only supporting service and is not included in the proposed production deployment.

When email verification is enabled, the backend communicates with a configured production SMTP provider.

The production Spring profile requires SMTP authentication and STARTTLS.

Verification-mail persistence and scheduled mail processing remain internal backend functionality rather than separate deployable services.

#### LLM Provider
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The AI service communicates with the configured external LLM provider through an OpenAI-compatible Chat Completions API.

Production credentials and provider configuration are supplied securely at runtime.

The AI service should use HTTPS for remote provider communication.

The specific provider, model, deployment approval and applicable data-sharing policy remain configuration and integration decisions.

The complete customer-facing shopping-agent request path remains under development and must not be represented as an already deployed production feature.

## 3. Docker and CI/CD Environment
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

### 3.1. Existing Docker Configuration
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The repositories contain separate application and supporting-infrastructure configurations.

| Repository | Existing configuration | Responsibility |
|---|---|---|
| Backend-SWE | `demo/Dockerfile.demo` | Builds and runs the Java 25 Spring Boot backend image. |
| Backend-SWE | `compose.dev.yaml` | Defines the local backend, PostgreSQL, LocalStack, signed S3 gateway and Mailpit services. |
| Backend-SWE | `compose.bootstrap.yaml` | Defines the optional demo-data preparation and bootstrap helper. |
| AI-SWE | `Dockerfile` | Builds the Python 3.12 AI runtime and installs locked dependencies. |
| AI-SWE | `compose.yaml` | Defines standalone AI development deployment. |
| Frontend-SWE | Vite configuration and npm scripts | Provides frontend development, linting and production-build capabilities. |

The backend and AI Dockerfiles use multi-stage builds.

The final runtime images execute the applications under non-root users.

The frontend currently provides Vite development and build configuration rather than a verified production frontend-container deployment manifest.

A unified production Compose configuration is not established by these separate repository configurations.

### 3.2. Existing Continuous Integration
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

Backend-SWE currently defines an automated GitHub Actions test workflow.

```mermaid
flowchart TD

    PUSH["Push to any backend branch"]
    PR["Pull request targeting main or draft/version-1"]

    RUNNER["GitHub Actions<br/>Ubuntu Runner"]

    CHECKOUT["Checkout Backend-SWE"]

    AI["Checkout pinned AI-SWE revision"]

    JAVA["Set up Temurin JDK 25"]

    PYTHON["Set up Python 3.12"]

    UV["Set up uv"]

    DEP["Install locked AI dependencies<br/>uv sync --locked"]

    TEST["Run Maven verification<br/>mvn -B -ntp clean verify"]

    RESULT{"Verification successful?"}

    PASS["Successful CI result"]

    FAIL["Failed CI result"]

    PUSH --> RUNNER
    PR --> RUNNER

    RUNNER --> CHECKOUT
    CHECKOUT --> AI
    AI --> JAVA
    JAVA --> PYTHON
    PYTHON --> UV
    UV --> DEP
    DEP --> TEST
    TEST --> RESULT

    RESULT -->|Yes| PASS
    RESULT -->|No| FAIL

    classDef process fill:#1769aa,color:#fff,stroke:#104b80
    classDef success fill:#0f766e,color:#fff,stroke:#115e59
    classDef failure fill:#b91c1c,color:#fff,stroke:#7f1d1d

    class RUNNER,CHECKOUT,AI,JAVA,PYTHON,UV,DEP,TEST process
    class PASS success
    class FAIL failure
```

The workflow performs the following operations:

1. Triggers on pushes to backend branches and pull requests targeting the configured branches.
2. Starts an Ubuntu GitHub Actions runner.
3. Checks out the Backend-SWE source code.
4. Checks out a pinned AI-SWE revision.
5. Configures Temurin JDK 25, Python 3.12 and uv.
6. Installs the locked AI dependencies.
7. Executes `mvn -B -ntp clean verify`.
8. Reports the verification result.

The pinned AI revision makes the associated backend verification dependency reproducible.

The existing workflow provides automated testing and verification. It does not build and publish production application images or deploy the system to EC2.

### 3.3. Proposed Continuous Delivery Pipeline
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The intended release pipeline extends the existing ProjectCV deployment approach to support the complete Chạm Tech system.

This pipeline is proposed and is not an existing unified CI/CD implementation.

```mermaid
flowchart TD

    subgraph SOURCE["Source Control"]
        FE["Frontend-SWE<br/>Selected release revision"]
        BE["Backend-SWE<br/>Selected release revision"]
        AI["AI-SWE<br/>Selected release revision"]
    end

    subgraph CI["GitHub Actions — Proposed Release Verification"]

        FT["Frontend Verification<br/>Install locked dependencies<br/>Lint and production build"]

        BT["Backend Verification<br/>Maven clean verify"]

        AT["AI Verification<br/>Install locked dependencies<br/>Tests and static analysis"]

        GATE{"All required checks passed?"}

    end

    subgraph BUILD["Build and Publish"]

        STATIC["React Production Artifact<br/>dist files"]

        BI["Backend Docker Image<br/>Immutable revision tag"]

        AI_IMAGE["AI Docker Image<br/>Immutable revision tag"]

        REGISTRY[("Docker Hub / Container Registry")]

        RELEASE["Release Manifest<br/>Compatible revisions and image digests"]

    end

    subgraph CD["GitHub Actions — Proposed Deployment"]

        DEPLOY["Deployment Workflow<br/>Validated release configuration"]

        SSH["Authorized SSH / SCP Connection<br/>Verified host identity"]

    end

    subgraph AWS["AWS EC2 — Proposed Runtime"]

        PULL["Pull selected application images<br/>HTTPS"]

        FRONTEND["Install frontend production artifacts"]

        UPDATE["Update Docker Compose services<br/>Preserve persistent database volume"]

        NGINX["Apply Nginx configuration<br/>Reload or restart when required"]

        HEALTH{"Health checks and smoke tests successful?"}

        COMPLETE["Release Verified"]

        ROLLBACK["Stop failed rollout<br/>Restore compatible previous release<br/>Follow database recovery policy"]

    end

    FAILED["Release blocked"]

    FE --> FT
    BE --> BT
    AI --> AT

    FT --> GATE
    BT --> GATE
    AT --> GATE

    GATE -->|No| FAILED

    GATE -->|Yes| STATIC
    GATE -->|Yes| BI
    GATE -->|Yes| AI_IMAGE

    BI -->|"Push image over HTTPS"| REGISTRY
    AI_IMAGE -->|"Push image over HTTPS"| REGISTRY

    STATIC --> RELEASE
    BI --> RELEASE
    AI_IMAGE --> RELEASE

    RELEASE --> DEPLOY
    DEPLOY --> SSH

    SSH --> PULL
    SSH --> FRONTEND

    REGISTRY -->|"Pull immutable images"| PULL

    PULL --> UPDATE
    FRONTEND --> UPDATE

    UPDATE --> NGINX
    NGINX --> HEALTH

    HEALTH -->|Yes| COMPLETE
    HEALTH -->|No| ROLLBACK

    classDef process fill:#1769aa,color:#fff,stroke:#104b80
    classDef storage fill:#0f766e,color:#fff,stroke:#115e59
    classDef success fill:#0f766e,color:#fff,stroke:#115e59
    classDef failure fill:#b91c1c,color:#fff,stroke:#7f1d1d

    class FT,BT,AT,STATIC,BI,AI_IMAGE,RELEASE,DEPLOY,SSH,PULL,FRONTEND,UPDATE,NGINX process
    class REGISTRY storage
    class COMPLETE success
    class FAILED,ROLLBACK failure

    style SOURCE fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style CI fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style BUILD fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style CD fill:transparent,stroke:#64748b,stroke-dasharray:6 4
    style AWS fill:transparent,stroke:#64748b,stroke-dasharray:6 4
```

The proposed release workflow coordinates compatible revisions of the frontend, backend and AI repositories.

#### Stage 1 — Source Verification
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

Each selected release revision must pass its required verification steps.

| Application | Proposed verification |
|---|---|
| Frontend | Install locked dependencies, execute lint checks and generate the production build. |
| Backend | Execute Maven verification, including the configured automated test suite. |
| AI | Install locked dependencies and execute the applicable tests and static-analysis checks. |

A failed required check blocks the release.

The release process must also verify compatibility between the selected application revisions.

#### Stage 2 — Application Build
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

After successful verification:

- The frontend produces a versioned React production artifact.
- The backend produces a versioned Docker image.
- The AI service produces a versioned Docker image.

Application images should be built from the exact source revisions that passed verification.

Immutable revision tags or image digests should identify deployment artifacts rather than relying exclusively on a mutable `latest` tag.

#### Stage 3 — Artifact Publication
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The backend and AI images are published to Docker Hub or another approved container registry through authenticated HTTPS connections.

The frontend production artifact is retained for the corresponding release.

A release manifest identifies the compatible source revisions, frontend artifact and application image tags or digests.

The release manifest must not contain runtime credentials.

#### Stage 4 — Remote Deployment
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The deployment workflow connects to the EC2 host through authorized SSH.

SCP or another approved secure transfer mechanism may be used to deliver deployment configuration and frontend artifacts.

The workflow should:

1. Verify the remote host identity.
2. Transfer the approved deployment configuration.
3. Pull the selected immutable backend and AI images.
4. Install the corresponding frontend production artifacts.
5. Update the required Docker Compose services.
6. Preserve the PostgreSQL data volume.
7. Apply or reload the Nginx configuration when required.
8. Execute deployment verification.

Concurrent production deployments should be serialized to avoid conflicting updates.

#### Stage 5 — Deployment Verification and Recovery
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

A production release is considered successful only after its required deployment checks pass.

Representative checks include:

| Check | Purpose |
|---|---|
| Backend readiness | Confirms that the Backend API responds successfully. |
| PostgreSQL connectivity | Confirms application access to the required database. |
| AI service health | Confirms that the AI process is running. |
| Recommendation integration | Confirms successful configured backend-to-AI inference rather than merely receiving fallback results. |
| AI catalog integration | Confirms that AI read-only catalog requests reach the intended backend. |
| Frontend availability | Confirms that the production frontend assets are served successfully. |
| API routing | Confirms that Nginx forwards intended backend routes. |
| Image storage | Confirms authorized image URL generation and supported object retrieval. |
| HTTPS configuration | Confirms correct TLS termination and public certificate validity. |
| Optional external integrations | Confirms enabled Google, SMTP and LLM integrations through approved smoke tests. |

A health endpoint alone does not establish that every application dependency or end-to-end workflow is operational.

If deployment verification fails, the rollout should stop and the previous compatible application release should be restored where safe.

Database migrations require separate compatibility and recovery considerations. Restoring an earlier application image does not automatically reverse database schema changes.

Production backup, rollback and recovery procedures must therefore be established and tested before enabling automatic deployment.

### 3.4. Deployment Security
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The proposed delivery pipeline should apply the following security practices:

| Area | Practice |
|---|---|
| Registry authentication | Store registry credentials in protected CI/CD secrets. |
| SSH access | Use authorized deployment credentials and verified SSH host keys. |
| Application credentials | Provide secrets through protected runtime configuration. |
| AWS permissions | Prefer scoped IAM roles and instance profiles over committed AWS access keys. |
| Image integrity | Deploy the exact verified image revision or digest. |
| Network exposure | Expose only the required public web ingress and restricted administrative access. |
| Persistent storage | Preserve database volumes and maintain verified recovery procedures. |
| Deployment concurrency | Serialize production releases. |
| Operational verification | Require readiness checks and representative smoke tests. |
| Sensitive information | Avoid exposing credentials, private image data or confidential application records in source control, artifacts and deployment logs. |

These practices are requirements of the proposed production delivery design rather than claims about an already implemented Chạm Tech deployment workflow.

## 4. Deployment Status Summary
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

| Capability | Current status |
|---|---|
| Backend Docker image | Existing implementation. |
| Backend local Docker Compose | Existing configuration. |
| PostgreSQL local persistence | Existing configuration. |
| Signed S3 gateway and LocalStack | Existing local implementation. |
| Final-image checkpoint recovery | Existing local implementation. |
| Mailpit development email server | Existing configuration. |
| AI Docker image | Existing implementation. |
| Standalone AI Docker Compose | Existing configuration. |
| Frontend Vite development server | Existing configuration. |
| Frontend production-build capability | Existing configuration. |
| Backend-to-AI recommendation interface | Implemented; runtime network and service configuration required. |
| AI-to-Backend catalog interface | Implemented; runtime network configuration required. |
| AI-to-LLM interface | Implemented; provider credentials and runtime configuration required. |
| Complete frontend business-workflow integration | In progress. |
| Unified local Backend and AI Compose networking | Proposed integration configuration. |
| Complete customer-facing chatbot integration | In progress. |
| Backend automated CI verification | Existing implementation. |
| Production Spring profile | Existing application configuration. |
| Unified AWS production deployment | Proposed. |
| Nginx production hosting and reverse proxy | Proposed. |
| EC2 Security Group and IAM configuration | Proposed. |
| Production EBS-backed database storage | Proposed. |
| Production AWS S3 infrastructure | Proposed deployment using existing application support. |
| Unified frontend, backend and AI release pipeline | Proposed. |
| Production backup, rollback and recovery verification | Pending implementation and verification. |

## 5. Architectural Consistency
Performed by: Trịnh Văn Thành, Nguyễn Hoàng Gia | Reviewed by: Nguyễn Công Kiên | Edited by: Trịnh Văn Thành

The deployment architecture preserves the logical boundaries defined in the C4 Level 2 Container Diagram.

| Logical container | Local deployment | Proposed production deployment |
|---|---|---|
| Web Application | React SPA executing in a local browser, served by Vite. | React SPA executing in the customer browser, served as production static assets by Nginx. |
| Backend API | Java 25 Spring Boot application in the backend development Docker container. | Java 25 Spring Boot application in an EC2-hosted production Docker container. |
| Database | PostgreSQL 17 in Docker with a persistent named volume. | PostgreSQL 17 in Docker with an EBS-backed persistent named volume. |
| AI Service | Separate FastAPI Docker container or standalone Python process. | FastAPI Docker container on the proposed EC2 application network. |
| Image Object Storage | LocalStack S3 with a development-only signed gateway and checkpoint recovery. | Private AWS S3 bucket accessed through signed S3 requests and presigned URLs. |

The supporting infrastructure changes between environments without changing the logical responsibilities of the application containers.

Controllers, services, repositories, validators, scheduled workers and other backend components remain inside the Backend API container rather than becoming independent deployment services.

The AI service does not directly access PostgreSQL.

The intended customer-facing AI integration remains backend-mediated.

Local infrastructure such as Vite, Mailpit, LocalStack, the signed S3 gateway and demo-bootstrap helpers is replaced or omitted as appropriate in the proposed production environment.

Deployment diagrams must be maintained as the project evolves. Changes to runtime environments, application instances, infrastructure boundaries, service endpoints, persistent storage, external integrations or release workflows should be reflected in the corresponding deployment view.
