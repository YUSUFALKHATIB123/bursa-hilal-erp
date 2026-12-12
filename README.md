# Bursa Hilal ERP

**Full-Stack Textile Manufacturing & Operations Management Platform**

> **Repository Note:** This is a public portfolio presentation repository for **Bursa Hilal ERP**. The application source code is maintained in a separate private repository.

Bursa Hilal ERP is a modular-monolith operations platform built for upholstery textile manufacturing and wholesale workflows. It unifies sales orders, raw fabric inventory, external dyeing and finishing custody, digital printing and roll metering, delivery-gated invoicing, financial ledgers, and a permission-scoped AI assistant in a multilingual interface (`en`, `tr`, `ar` with RTL support).

---

## Project Overview & Business Context

Upholstery textile manufacturing involves operational rules that generic ERP templates rarely model cleanly:

- **Design-driven sales vs. physical stock:** Catalog entries represent print patterns and colorways rather than stocked goods, while physical inventory centers on raw undyed fabric, order-specific external processing batches, and metered finished rolls.
- **External processing custody:** Fabric leaves the factory for third-party dyehouses, transfers directly from dyehouse to finishing suppliers, and returns for printing and final metering—while remaining company-owned throughout.
- **Billing & audit integrity:** Customer invoicing is tied strictly to delivered quantities rather than order creation or intermediate production events, and financial reversals preserve complete audit history.

**Design Goal:** Give employees simple, focused screens with clear next actions while enforcing strict transactional rules, role-based permissions, and audit trails in the backend.

---

## Core Modules

| Domain | Purpose |
| --- | --- |
| **Overview** | Operational summary highlighting delays, shortages, and exceptions |
| **Orders** | Commercial order entry with snapshotted unit prices, deadlines, and agreement notes |
| **Track Order** | Simplified 4-phase tracker (`Order Confirmed` → `In Progress` → `Ready & Delivery` → `Invoice & Payment`) |
| **Customers** | Client directory, contacts, order history, balances, and customer-specific pricing |
| **Catalog** | Print design showcase (patterns, color codes, specifications, and customer-facing catalog PDFs) |
| **Inventory & Movements** | Stock balances, lots, reservations, and an audited movement ledger |
| **Suppliers & External Processing** | Unified supplier workspace separating material purchasing from external dyeing/finishing custody and supplier-to-supplier transfers |
| **Digital Printing & Metering** | Automated print-instruction PDFs, paper preparation, heat-transfer printing, and idempotent roll metering/labeling |
| **Finance & Invoices** | Delivery-gated customer invoicing, supplier AP settlements, and immutable financial reversals |
| **Marketing** | Separate Campaigns, Leads, and WhatsApp outreach modules linked to customer conversion |
| **Employees** | Role-based staff directory and HR/payroll records |
| **AI Assistant** | Permission-scoped operational Q&A, document search, and confirmation-gated write actions |

---

## Key Workflows

### Order-to-Cash & External Processing
1. **Price Snapshotting:** Orders lock in customer-specific unit prices at confirmation so later catalog updates never alter existing agreements.
2. **External Custody Tracking:** The backend routes raw fabric to dyehouses, tracks direct dyehouse-to-finishing transfers, and reconciles factory returns (accepted, rejected, and waste quantities).
3. **Printing & Metering:** Routes requiring digital printing automatically generate print-instruction PDFs and notifications, followed by heat-transfer printing and idempotent roll metering/labeling.
4. **Delivery-Gated Billing:** Invoice eligibility is calculated strictly from delivered quantities minus already-invoiced quantities.

### Permission-Scoped AI Assistant
- **Operational Q&A & Document Search:** Queries live ERP summaries filtered by the user's role permissions and retrieves relevant passages from uploaded company documents via `pgvector`.
- **Confirmation-Gated Writes:** Mutating actions cannot execute directly from model output; they queue a pending action that requires explicit human `CONFIRM` approval and state validation before running through canonical domain services.

---

## Technology Stack

- **Frontend:** React 19, TypeScript, Vite 6, Tailwind CSS 4, Zustand 5, React Router 7, i18next (`en`, `tr`, `ar`), Recharts, Nivo
- **Backend:** Node.js 22, Express 4, TypeScript, Prisma ORM 5, Zod, Helmet, JWT (`jsonwebtoken`), `bcryptjs`, PDFKit
- **Database:** PostgreSQL 16 with `pgvector`
- **AI & Embeddings:** Z.AI (`glm-5.3-flash`), `onnxruntime-node` + `@anush008/tokenizers` (local multilingual embeddings)
- **Testing & Infrastructure:** Vitest (58 backend + 35 frontend test files), Playwright E2E, Docker (multi-stage non-root distroless image), Docker Compose, GitHub Actions CI (PostgreSQL 16/17 matrix, migration rehearsal, `npm audit`, Trivy)

---

## System Architecture

```mermaid
flowchart LR
    UI["React 19 + TypeScript SPA<br/>(Vite, Zustand, i18next AR/TR/EN)"]
    API["Express 4 Modular Monolith<br/>(Helmet, Rate Limit, JWT, RBAC, Zod)"]
    DOM["Domain Services<br/>(Sales, Warehouse, Workflow,<br/>Print/Metering, Finance, AI)"]
    DB[("PostgreSQL 16 + pgvector<br/>(Prisma ORM, Row Locks,<br/>Audit Events, Vector Chunks)")]
    AI["Z.AI Chat Completions<br/>(glm-5.3-flash)"]
    ONNX["Local ONNX Runtime<br/>(MiniLM-L12-v2 Embeddings)"]

    UI -->|"HTTPS / JSON + SSE<br/>(Memory Token + HttpOnly Refresh)"| API
    API --> DOM
    DOM -->|"Serializable / FOR UPDATE Tx"| DB
    DOM -->|"Tool Declarations +<br/>CONFIRM Gate"| AI
    DOM -->|"384-dim Vectors"| ONNX
```

---

## Engineering Challenges & Technical Decisions

- **Two-Layer Domain Separation:** Simplified employee screens (4-phase order tracking, unified supplier view) sit over strictly separated backend models for purchasing vs. external-processing custody, keeping accounting and custody trails accurate without overwhelming users.
- **Session & Concurrency Safety:** Row-level locking during refresh-token rotation prevents concurrent replay races, while memory-only access tokens on the frontend reduce XSS exposure.
- **Controlled AI Execution:** Tool declarations are filtered by user permissions before reaching the model, write actions require explicit `CONFIRM` approval with optimistic state checks, and local embedding models are checksum-verified.
- **Database Connection Reliability:** Resolved a ~2-second Windows IPv6 `localhost` lookup delay that caused Prisma transaction timeouts by standardizing `127.0.0.1` connections and transaction wait limits.

---

## Current Project Status

- **Stage:** Experimental / active development (not deployed for live commercial company transactions; contains no real customer data; scoped to a single Türkiye operation).
- **Verified Components:** Core backend modules, Prisma schema and forward-only migrations, React/RTL frontend, Vitest & Playwright suites, and CI/CD pipeline.
- **Mocked / Deferred Areas:** WhatsApp messaging defaults to a local mock provider (with an opt-in Cloud API adapter); raw-fabric-to-trader sales and knitting-machine UI screens are intentionally deferred.

---

## Role & Contributions

Designed and built end-to-end as the sole developer (**Yusuf Alkhatib**):

- Architected the TypeScript monorepo (`frontend` and `backend` workspaces) and PostgreSQL/Prisma data model.
- Implemented domain services, RBAC middleware, JWT refresh rotation, PDF generation, and financial/inventory invariants.
- Built the multilingual (Arabic/Turkish/English) React 19 interface with RTL support.
- Integrated Z.AI tool calling, `CONFIRM` write gating, and local ONNX `pgvector` retrieval.
- Set up automated testing (Vitest + Playwright) and GitHub Actions CI with PostgreSQL 16/17 migration rehearsal and Trivy container scanning.

---

## Screenshots

### Sign-In
![Sign-In Screen](assets/screenshots/login.png)
*Role-based authentication screen with brand identity.*

### Overview Dashboard
![Overview Dashboard — Top](assets/screenshots/home.png)
*Executive overview with factory local time, KPI cards, and performance insights.*

![Overview Dashboard — Schedule & Orders](assets/screenshots/home%201.png)
*Production calendar, output trend chart, and active order pipeline.*

### Sales & Orders Management
![Orders Management](assets/screenshots/Orders%20Management.png)
*Order list with status tracking, deadline indicators, and quick actions.*

### Inventory Movements
![Inventory Movements](assets/screenshots/Inventory%20Movements.png)
*Audited stock movement ledger showing raw fabric (`RAW-WHITE`) production and issue entries.*

### Customers & Commercial Profiles
![Client Directory](assets/screenshots/Client%20Directory.png)
*Customer directory with segmentation, order counts, and top-customer metrics.*

![Customer Details](assets/screenshots/Customer%20detils.png)
*Customer commercial profile with balance summary, negotiation tabs, and customer-specific price list.*

### Design Catalog & Specifications
![Fabric Specifications](assets/screenshots/Fabrics.png)
*Design catalog entry showing lead time, color catalog, technical specifications, and price history.*

### AI Assistant
![Permission-Scoped AI Assistant](assets/screenshots/ai-assistant.png)
*Permission-scoped AI workspace with quick operational prompts and explicit `CONFIRM` write gating.*

---

## Contact

Built by **Yusuf Alkhatib** — [GitHub](https://github.com/YUSUFALKHATIB123)
