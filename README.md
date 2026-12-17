<div align="center">

# Hi, I'm Murilo Piaia Conte 👋

### Applied AI Engineer & Full-Stack Software Engineer
**LLMs · AI Agents · RAG · MCP · TypeScript · Next.js · Node.js · Python · PostgreSQL · SAP CPI**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Murilo_Piaia-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/murilo-piaia/)
[![Email](https://img.shields.io/badge/Email-murilopconte%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:murilopconte@gmail.com)
[![Location](https://img.shields.io/badge/São_Paulo-Brazil-1E293B?style=for-the-badge)](https://www.linkedin.com/in/murilo-piaia/)

</div>

---

## About Me

I build **production-grade software and applied AI systems** that replace manual corporate bottlenecks with reliable, measurable automation.

- 🏆 **Inova Dengo Award Winner (Efficiency Category, 2026)** — architected and shipped a multi-tenant retail operations platform saving **+270 operational hours/month** across 38 stores (+130% process compliance, -50% inventory recounts, 200+ daily active users).
- 🚀 **End-to-End Production Delivery:** 4 mission-critical enterprise platforms built from zero to production (**260+ deployments**, **1,700+ contributions/year**), integrating Next.js/TypeScript/Node.js/PostgreSQL with **SAP CPI** and **Microsoft Entra ID (SSO)**.
- 🤖 **Applied AI & Automation:** Designing LLM workflows, AI agents, and MCP integrations (**OpenAI API, Claude/Anthropic, LangChain, n8n**) that reduced daily corporate reporting from **2 hours to 5 minutes (-96%)**.
- 🎓 **Postgraduate in Applied AI Engineering** (UNIPDS — 10/12 modules completed) · **Financial Management Degree** (PUCRS).

---

## Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **AI & Automation** | `OpenAI API` · `Claude (Anthropic)` · `AI Agents` · `RAG` · `MCP` · `LangChain` · `Prompt Engineering` · `n8n` |
| **Full-Stack** | `TypeScript` · `JavaScript` · `Python` · `Next.js (14–16)` · `React (18–19)` · `Node.js` · `Express 5` · `Zod` · `Tailwind CSS` · `shadcn/ui` |
| **Data, Cloud & ERP** | `PostgreSQL` · `Prisma` · `SQLite (WAL)` · `SQL` · `SAP CPI` · `Microsoft Entra ID (SSO)` · `Microsoft Graph` · `Azure` · `Railway` · `PM2` |
| **Quality & Testing** | `Playwright (E2E)` · `Vitest` · `MSW` · `Static Multi-Tenant Audits` · `JSON Schema (Ajv)` · `Helmet` · `Rate Limiting` |
| **Analytics & BI** | `Power BI` · `Pandas` · `Streamlit` · `Power Query` · `Power Apps` |

---

## Production Case Studies *(Enterprise / Private Repositories)*

> **Note on Confidentiality:** The 4 production systems below run live corporate operations and therefore live in **private repositories** (reflected in my contribution graph). Below are sanitized architecture overviews and audited results — no proprietary code or credentials are exposed.

### 1. Cacao Receiving Platform — Mobile-First PWA with SAP CPI
**Stack:** `Next.js 15` · `TypeScript` · `PostgreSQL` · `Prisma` · `Hexagonal Architecture` · `Microsoft Entra ID` · `Microsoft Graph` · `SAP CPI v1.1` · `Vitest` · `MSW` · `Playwright`

Digitalizes end-to-end cacao bean receiving at the Bahia warehouse with corporate SSO, mobile QR scanning, server-side PDF receipt generation, handwritten PNG signature ink validation, and **idempotent pre-purchase transmission to SAP CPI**.

```mermaid
flowchart LR
    PWA["Mobile PWA (Next.js 15 + Serwist)"] -->|SSO| Entra["Microsoft Entra ID"]
    PWA --> Domain["Hexagonal Core (Ports & Adapters + State Machine)"]
    Domain -->|Concurrency Lock + Prisma| PG[("PostgreSQL")]
    Domain -->|Idempotent Key + JSON Schema Ajv| SAP["SAP CPI v1.1"]
    Domain -->|Server-side PDF Receipt| Graph["Microsoft Graph Email"]
```

**Engineering Highlights:**
- Clean **Hexagonal Architecture (Ports & Adapters)** with strict TypeScript and `eslint --max-warnings 0`.
- **Idempotency & Concurrency Control:** Deterministic transaction keys + explicit state machine + DB-level lock to guarantee zero duplicate dispatches to SAP.
- **Test Pyramid:** Unit & contract tests with **Vitest + MSW** plus end-to-end flows with **Playwright**.

---

### 2. Gestão Lojas — Multi-Tenant Retail Operations Platform 🏆 *(Inova Dengo Award Winner)*
**Stack:** `Next.js 14` · `React 18` · `TypeScript` · `better-sqlite3 (WAL)` · `54+ SQL Migrations` · `Zod` · `TanStack Query` · `4-Role RBAC` · `SAP` · `Playwright`

Centralizes FEFO inventory (up to 3rd recount), write-offs by cost center, inter-store transfers, **NF-e XML** parsing, and mobile camera barcode/QR scanning (including iPhone HEIC conversion) across **38 retail stores + flagship + e-commerce**.

```mermaid
flowchart LR
    Stores["38 Stores + Flagship + E-commerce (200+ Users)"] -->|4-Role RBAC + Multi-Tenant| App["Next.js 14 + TypeScript API"]
    App -->|WAL Mode + 54 Migrations + Audit Log| DB[("SQLite WAL")]
    SAP["SAP Stock Base"] -->|Automated 2h Sync| App
    XML["NF-e XML + Camera Barcode/QR"] --> App
```

**Audited Business Impact:**
- **+270 hours/month saved** (+120h in inventory counting, +150h in store write-offs).
- **+130% write-off process compliance** and **50% fewer items requiring recount**.
- **+8 hours/month saved** in commercial back-office administration.
- **Engineering Hardening:** Automated static security audits validating multi-tenant write/read isolation and role checks, verified backup/restore drills, and Playwright E2E against production builds (**130+ deployments**).

---

### 3. AppProdução — Factory Floor WMS Integrated with SAP CPI
**Stack:** `Node.js` · `Express 5` · `SQLite` · `SAP CPI` · `GS1 QR Code` · `PM2` · `Railway` · `Helmet` · `bcryptjs` · `Playwright`

End-to-end factory WMS managing picking, verification, production lines, cyclical/general inventory, and ABC classification with **GS1 QR batch/expiry validation**, on-demand stock refresh, and **production orders synced every 20 minutes via SAP CPI**.

- **Impact:** **+2 hours/day** operational gain on the factory floor.
- **Reliability:** **70+ automated domain/schema tests** and **28 Playwright E2E specs** across **90+ deployments**.

---

### 4. GestãoFL & GestãoCorp — Internal Supply Ordering & B2B Proposals CRM
**Stack:** `Next.js 14/16` · `React 18/19` · `TypeScript` · `Tailwind CSS 4` · `shadcn/ui` · `RD Station` · `SAP`

- **GestãoFL:** Internal ordering e-commerce connecting restaurant sectors/cost centers to the warehouse (replacing Streamlit + Google Sheets) with ERP unit conversion, real-time COGS visibility, and purchasing alerts.
- **GestãoCorp:** Multi-tenant B2B proposal platform with versioned quotes, public token acceptance, automated stock reservation, and RD Station + SAP integration.

---

## Currently Building (Public AI Engineering Repositories)

- `enterprise-rag-erp-copilot` *(in progress)* — Hybrid RAG + Tool Calling (MCP) + automated LLM evaluation suite (accuracy, latency, cost) applied to retail & supply-chain operations.
- `mcp-ops-agent` *(in progress)* — Production-pattern MCP Server over PostgreSQL with RBAC, audit logging, and CI test suite.

---

<div align="center">

**Let's connect!** Always happy to talk about **Applied AI Engineering, LLM Systems in Production, and Full-Stack Architecture.**

[LinkedIn](https://www.linkedin.com/in/murilo-piaia/) · [Email](mailto:murilopconte@gmail.com)

</div>
