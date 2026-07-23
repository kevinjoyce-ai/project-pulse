# Project Pulse — Product Requirements Document

| | |
|---|---|
| **Product** | Project Pulse |
| **Document type** | Product Requirements Document (PRD) |
| **Status** | Draft |
| **Last updated** | July 22, 2026 |
| **Owner** | Product |

---

## 1. Executive Summary

**Project Pulse** is an AI-powered SaaS platform that gives enterprise delivery leaders a unified, trustworthy view of project health. Today, health is fragmented across spreadsheets, ERP exports, PSA tools, and status decks—each telling a partial story and updating on different cadences. Pulse ingests financial, schedule, milestone, resource, and risk signals, normalizes them against delivery frameworks, and surfaces **actionable intelligence** on a single dashboard with natural-language explanations and recommended next steps.

**Primary outcome:** Leaders spend less time reconciling data and more time intervening on the projects that matter—before budget, timeline, or client trust is irreversibly damaged.

**MVP focus:** One portfolio view for a delivery organization, core health scoring, drill-down to project detail, AI-generated executive summaries, and manual or CSV-based data ingestion sufficient for pilot customers.

---

## 2. Vision

**Vision statement:** Every delivery leader should know—in minutes, not days—which projects need attention, why, and what to do next.

**Product principles:**

1. **Single source of truth for health** — One dashboard reconciles finance, schedule, people, and risk; conflicts are visible, not hidden.
2. **Explainable intelligence** — AI summarizes and prioritizes; every insight links to underlying metrics and source data.
3. **Leader-first UX** — Optimized for portfolio decisions (compare, rank, escalate), not task-level project management.
4. **Enterprise-ready** — Security, auditability, and role-based access are table stakes from day one of production.
5. **Integrate, don’t replace** — Pulse augments ERP, PSA, and PM tools; it does not require rip-and-replace.

**3-year north star:** Pulse becomes the default “morning briefing” for delivery organizations—proactively alerting leaders to drift, forecasting end-of-project outcomes, and recommending resource or scope adjustments with measurable ROI.

---

## 3. Business Problem

### 3.1 Current state

Enterprise delivery organizations run complex portfolios across clients, geographies, and contract types. Health assessment typically requires:

- **Financial data** from finance/ERP (burn, EAC, margin, revenue recognition)
- **Schedule data** from MS Project, Smartsheet, or PSA schedules (baseline vs. actual, critical path)
- **Milestone progress** from PM tools or steering committees (gate dates, deliverable status)
- **Resource utilization** from PSA or HR systems (allocation, bench, overtime, skills mismatch)
- **Risk registers** in documents or tools disconnected from live metrics

Leaders manually consolidate this into PowerPoint or Excel for SteerCos and QBRs. The process is **slow, error-prone, and stale** by the time leadership meets.

### 3.2 Pain points

| Pain | Impact |
|------|--------|
| Fragmented data and definitions | Inconsistent “green/yellow/red” across teams; debates over numbers instead of decisions |
| Lagging indicators | Issues surface late; recovery options narrow |
| No portfolio prioritization | All projects reported equally; true hotspots buried |
| Weak narrative for executives | Numbers without story; client partners unprepared for hard conversations |
| AI hype without trust | Generic chatbots on static exports; no traceability to source systems |

### 3.3 Opportunity

A purpose-built **project health intelligence** layer—with governed metrics, portfolio roll-ups, and AI that cites its reasoning—reduces reporting labor, improves escalation timing, and strengthens client and internal stakeholder confidence.

---

## 4. Target Users

| Segment | Primary need |
|---------|----------------|
| **Delivery Managers** | Day-to-day health of assigned projects; early warning on budget, schedule, and team load |
| **Program Managers** | Cross-project dependencies, milestone alignment, program-level risk |
| **Directors of Delivery** | Portfolio prioritization, resource tradeoffs, escalation to executive team |
| **PMO Leaders** | Standardized health methodology, compliance with reporting cadence, audit trail |
| **Client Partners** | Client-ready narrative, defensible status, proactive issue framing |

**Out of scope (initial releases):** Individual contributors doing task execution (developers, designers) as primary users; they may consume read-only summaries later.

---

## 5. User Personas

### 5.1 Dana — Delivery Manager

- **Role:** Manages 2–4 concurrent client projects ($1M–$5M each).
- **Goals:** Keep projects green on budget and schedule; flag risks before SteerCo; minimize admin time.
- **Frustrations:** Re-keying data from PSA and finance; conflicting EAC numbers; last-minute exec requests.
- **Pulse value:** One project health page with trend lines, AI “what changed this week,” and exportable SteerCo snippet.
- **Success behavior:** Logs in 3×/week; resolves alerts within 48 hours; uses Pulse as source for status meetings.

### 5.2 Marcus — Program Manager

- **Role:** Owns a program of 6–12 related projects with shared milestones and shared team pool.
- **Goals:** See dependency and milestone risk across the program; align resource contention.
- **Frustrations:** Siloed project reports; no single program burn or milestone heatmap.
- **Pulse value:** Program roll-up, cross-project milestone timeline, resource overallocation view.
- **Success behavior:** Uses portfolio filters by program; shares AI program summary with directors weekly.

### 5.3 Elena — Director of Delivery

- **Role:** Accountable for P&L and delivery reputation for a business unit (50–200 FTE delivery org).
- **Goals:** Know top 5 projects requiring intervention; defend portfolio status to COO/CFO.
- **Frustrations:** Subjective RAG status; surprises in month-end close; unclear ownership of recovery plans.
- **Pulse value:** Ranked portfolio dashboard, health score trends, recommended escalations with evidence links.
- **Success behavior:** Weekly portfolio review in Pulse; assigns owners to recovery actions tracked in product.

### 5.4 Priya — PMO Leader

- **Role:** Defines delivery standards, reporting cadence, and tool governance.
- **Goals:** Consistent health definitions; adoption across teams; audit-ready history.
- **Frustrations:** Tool sprawl; teams invent local spreadsheets; no central metric dictionary.
- **Pulse value:** Configurable health model, role permissions, export logs, integration status monitoring.
- **Success behavior:** Publishes org health policy in Pulse; ≥80% of in-scope projects on-boarded.

### 5.5 James — Client Partner

- **Role:** Owns client relationship and commercial outcomes; not deep in PSA daily.
- **Goals:** Credible client conversations; early alignment on change and risk; no public surprises.
- **Frustrations:** Overly technical status; lack of “so what” for the client.
- **Pulse value:** Client-safe AI narrative, milestone and outcome framing, optional client-facing summary (future).
- **Success behavior:** Uses Pulse briefing before QBR; reduces ad-hoc analyst requests.

---

## 6. Success Metrics

### 6.1 North Star Metric

**Time to portfolio clarity:** Median time for a director to identify their top at-risk projects and primary drivers after opening Pulse (target: **< 5 minutes** for a 30-project portfolio).

### 6.2 Product metrics (MVP → GA)

| Metric | Definition | MVP target | GA target |
|--------|------------|------------|-----------|
| **Weekly active leaders (WAL)** | Distinct users in target roles with ≥1 session/week | Pilot: 70% of invited | 85% of licensed seats |
| **Projects with fresh health data** | % projects with all core dimensions updated within SLA | 60% | 90% |
| **Alert acknowledgment rate** | % high-severity alerts acted on within 48h | 50% | 75% |
| **AI summary usefulness** | Thumbs up on executive summary (in-app) | 60% positive | 75% positive |
| **Reporting time saved** | Self-reported hours/week on status consolidation (survey) | −20% vs. baseline | −40% |

### 6.3 Business metrics

| Metric | Notes |
|--------|--------|
| **Pilot → paid conversion** | Target ≥ 60% of design partners |
| **Net revenue retention** | Expansion via seats and portfolio size |
| **Logo retention** | ≥ 90% annual for enterprise tier |
| **Time to value** | First meaningful dashboard within 14 days of kickoff |

### 6.4 Guardrail metrics

- AI hallucination reports (user-flagged incorrect facts) **< 2%** of summaries viewed.
- P95 dashboard load **< 3s** for portfolio view.
- Security incidents: **zero** tolerance for cross-tenant data exposure.

---

## 7. MVP Scope

### 7.1 In scope (MVP)

**Users & access**

- Email/password or SSO (SAML/OIDC) for enterprise pilot
- Roles: Admin, Director, Delivery Manager, Read-only (Client Partner)
- Single tenant per customer; org-level settings

**Data & metrics**

- Project registry (name, client, contract type, dates, owner)
- Manual entry and **CSV import** for: budget/burn/EAC, schedule variance (simple), milestone list with status, FTE allocation %, risk count/severity (simplified register)
- **Health score** (0–100) with configurable weights (admin) across five dimensions: Financial, Schedule, Milestones, Resources, Risk
- RAG status derived from score thresholds and hard overrides (e.g., critical milestone missed)

**Dashboards**

- **Portfolio dashboard:** sortable/filterable project list, health score, trend sparkline (4 weeks), dimension breakdown
- **Project detail:** tabs per dimension, milestone timeline, risk list, activity feed (data refresh + user notes)
- **Alerts:** rule-based (threshold breaches, score drop, milestone slip); in-app notification center

**AI (MVP)**

- **Weekly executive summary** per project and per portfolio (user-triggered refresh, max N/day)
- **“Explain this score”** — natural language explanation with citations to metric rows used
- **Suggested actions** — templated recommendations (escalate, replan, resource review) tied to detected patterns; not autonomous execution

**Collaboration**

- Comments on project (internal)
- Export: PDF portfolio snapshot and CSV metric export

**Admin**

- Metric weight configuration, threshold tuning, user management, integration placeholders (disabled UI showing “coming soon”)

### 7.2 Out of scope (MVP)

- Native bi-directional integrations (Jira, SAP, Oracle, Dynamics, Mavenlink, etc.) — post-MVP
- Automated forecast models (ML-based EAC at completion)
- Client-facing portal / external sharing links
- Mobile native apps
- Workflow automation (auto-create Jira tickets, staffing requests)
- Multi-currency consolidation and complex rev-rec rules
- Custom report builder

### 7.3 MVP release criteria

- [ ] 3 design-partner tenants onboarded with real portfolio data
- [ ] Health score reproducible from documented formula and weights
- [ ] AI summaries include citation links to source rows in Pulse
- [ ] SSO and RBAC verified by security review
- [ ] Pilot WAL and time-to-clarity metrics instrumented

---

## 8. Functional Requirements

Requirements use **MUST / SHOULD / MAY** (RFC 2119 style). IDs support traceability to tests and epics.

### 8.1 Authentication & authorization

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-AUTH-01 | The system MUST support SSO via SAML 2.0 or OIDC for enterprise tenants. | MVP |
| FR-AUTH-02 | The system MUST enforce role-based access: Admin, Director, Delivery Manager, Read-only. | MVP |
| FR-AUTH-03 | The system MUST isolate all data by tenant; users MUST NOT access other tenants’ data. | MVP |
| FR-AUTH-04 | The system SHOULD support SCIM provisioning (post-MVP). | Future |

### 8.2 Project & portfolio management

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-PROJ-01 | Users MUST be able to create, edit, and archive projects with core metadata (client, dates, owner, tags). | MVP |
| FR-PROJ-02 | Directors MUST be able to view all projects in their tenant; Delivery Managers MUST see assigned projects only (configurable). | MVP |
| FR-PROJ-03 | The system MUST support portfolio filters (client, owner, tag, RAG, score range, date range). | MVP |
| FR-PROJ-04 | The system SHOULD support program grouping (parent program entity). | Post-MVP |

### 8.3 Data ingestion

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-DATA-01 | The system MUST allow CSV import with validated templates per metric type. | MVP |
| FR-DATA-02 | The system MUST allow manual metric entry with effective date and audit log. | MVP |
| FR-DATA-03 | Imports MUST produce row-level error reports without partial silent failure. | MVP |
| FR-DATA-04 | The system SHOULD display data freshness per dimension on project detail. | MVP |
| FR-DATA-05 | The system MUST support scheduled API ingestion (connector framework). | Post-MVP |

### 8.4 Health model & scoring

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-HEALTH-01 | The system MUST compute a composite health score from Financial, Schedule, Milestones, Resources, and Risk sub-scores. | MVP |
| FR-HEALTH-02 | Admins MUST configure dimension weights (sum to 100%) and RAG thresholds. | MVP |
| FR-HEALTH-03 | Sub-scores MUST use documented formulas (versioned) stored with each calculation. | MVP |
| FR-HEALTH-04 | The system MUST store historical scores for trend visualization (minimum 12 weeks rolling). | MVP |
| FR-HEALTH-05 | Hard rules MUST override score (e.g., missed contractual milestone → min Yellow). | MVP |

**Reference formulas (MVP — configurable constants):**

- **Financial sub-score:** function of budget consumed % vs. planned %, EAC vs. budget, margin vs. plan.
- **Schedule sub-score:** function of schedule variance (days) vs. tolerance band.
- **Milestone sub-score:** % milestones on track weighted by criticality.
- **Resource sub-score:** function of allocation vs. plan, overtime signals, key role gaps.
- **Risk sub-score:** function of open risks by severity and age.

### 8.5 Dashboards & visualization

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-UI-01 | Portfolio view MUST show project name, health score, RAG, owner, last updated, 4-week trend. | MVP |
| FR-UI-02 | Project detail MUST show dimension breakdown and drill-down to underlying metrics. | MVP |
| FR-UI-03 | Milestone view MUST render timeline/list with status and slip days. | MVP |
| FR-UI-04 | The system SHOULD support saved views for directors (personal filters). | Post-MVP |

### 8.6 Alerts & notifications

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-ALERT-01 | The system MUST generate alerts on configurable rules (score drop, threshold breach, milestone slip). | MVP |
| FR-ALERT-02 | Users MUST acknowledge or dismiss alerts with optional comment. | MVP |
| FR-ALERT-03 | The system SHOULD send email digests for unacknowledged high-severity alerts. | MVP |
| FR-ALERT-04 | The system MAY integrate Slack/Teams notifications. | Post-MVP |

### 8.7 AI features

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-AI-01 | The system MUST generate project and portfolio summaries from structured metrics only (no uncited claims). | MVP |
| FR-AI-02 | Each factual claim in a summary MUST link to source metric records or milestone/risk IDs. | MVP |
| FR-AI-03 | Users MUST provide feedback (helpful / not helpful) on summaries. | MVP |
| FR-AI-04 | “Explain score” MUST describe top positive and negative drivers with numbers. | MVP |
| FR-AI-05 | Suggested actions MUST map to predefined playbooks (escalation, recovery plan, resource review). | MVP |
| FR-AI-06 | The system MUST NOT execute external actions without explicit user confirmation. | MVP |
| FR-AI-07 | Admins MUST be able to disable AI features per tenant. | MVP |

### 8.8 Collaboration & export

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-COLLAB-01 | Internal comments MUST be supported on project records with author and timestamp. | MVP |
| FR-COLLAB-02 | Users MUST export portfolio PDF snapshot and metric CSV. | MVP |
| FR-COLLAB-03 | The system SHOULD support @mentions in comments. | Post-MVP |

### 8.9 Administration

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-ADMIN-01 | Admins MUST manage users, roles, and project assignments. | MVP |
| FR-ADMIN-02 | Admins MUST configure health model weights and alert rules. | MVP |
| FR-ADMIN-03 | The system MUST retain audit logs for admin changes and data imports. | MVP |

---

## 9. Non-Functional Requirements

### 9.1 Performance & scalability

| ID | Requirement |
|----|-------------|
| NFR-PERF-01 | Portfolio dashboard (up to 100 projects) P95 load time < 3 seconds. |
| NFR-PERF-02 | AI summary generation P95 < 30 seconds for single project; < 90 seconds for portfolio ≤ 30 projects. |
| NFR-PERF-03 | Support 500 concurrent users per tenant at GA architecture target. |

### 9.2 Availability & reliability

| ID | Requirement |
|----|-------------|
| NFR-AVAIL-01 | 99.5% monthly uptime for MVP SLA; 99.9% target at GA. |
| NFR-AVAIL-02 | RPO ≤ 24 hours; RTO ≤ 4 hours for production tier. |

### 9.3 Security & compliance

| ID | Requirement |
|----|-------------|
| NFR-SEC-01 | Encryption in transit (TLS 1.2+) and at rest (AES-256 or equivalent). |
| NFR-SEC-02 | SOC 2 Type II on roadmap; MVP implements controls-aligned logging and access reviews. |
| NFR-SEC-03 | Customer data MUST NOT be used to train foundation models without explicit opt-in. |
| NFR-SEC-04 | AI prompts/responses logged with retention policy configurable by tenant (default 90 days). |

### 9.4 Usability & accessibility

| ID | Requirement |
|----|-------------|
| NFR-UX-01 | WCAG 2.1 Level AA for core dashboard flows (MVP: critical paths). |
| NFR-UX-02 | Support current versions of Chrome, Edge, Safari; responsive layout for tablet. |

### 9.5 Observability

| ID | Requirement |
|----|-------------|
| NFR-OBS-01 | Structured application logging with correlation IDs per request. |
| NFR-OBS-02 | Product analytics events for North Star and MVP success metrics. |

### 9.6 Localization

| ID | Requirement |
|----|-------------|
| NFR-L10N-01 | English (US) only for MVP; i18n-ready string externalization. |

---

## 10. User Journey

### 10.1 Journey A — Director weekly portfolio review

```mermaid
journey
  title Director weekly portfolio review
  section Open
    Log in via SSO: 5: Director
    Land on portfolio dashboard: 5: Director
  section Assess
    Sort by health score drop: 4: Director
    Open top at-risk project: 4: Director
    Read AI summary and citations: 5: Director
  section Act
    Acknowledge alert: 4: Director
    Assign recovery owner via comment: 4: Director
    Export PDF for exec staff: 3: Director
```

**Steps (narrative):**

1. Elena signs in with corporate SSO; lands on **Portfolio** sorted by “biggest score drop (7 days).”
2. She filters to **Client X** and sees two amber projects; opens the lower-scoring project.
3. On **Project detail**, she reviews dimension breakdown: Financial yellow (EAC +8%), Milestones red (gate slip 2 weeks).
4. She clicks **Explain score**; AI lists drivers with links to burn and milestone rows.
5. She acknowledges the **Critical milestone slip** alert and comments: “@Marcus recovery plan by Friday.”
6. She generates **Portfolio PDF** for the weekly ops meeting.

**Moments that matter:** Trust in cited AI summary; fast sort/filter; clear ownership on alerts.

### 10.2 Journey B — Delivery Manager SteerCo prep

1. Dana updates manual burn and milestone CSV imports (or confirms manual entry).
2. She reviews **Alerts**; fixes data freshness warnings.
3. She triggers **Regenerate project summary** and edits one bullet in comments for context.
4. She exports **SteerCo one-pager PDF** (project snapshot) and shares internally.

### 10.3 Journey C — PMO onboarding a new project

1. Priya creates project record and assigns Dana as owner.
2. She uploads CSV templates; resolves validation errors.
3. She verifies health score calculates and matches PMO spreadsheet spot-check.
4. She enables alert rules from org template.

### 10.4 Journey D — Client Partner QBR briefing

1. James opens read-only portfolio for his accounts.
2. He reads **Client-safe summary** (no internal margin detail if restricted by role).
3. He uses talking points from AI **Suggested actions** section for proactive client framing.

---

## 11. Future Roadmap

Phases are indicative; sequencing may change based on design partner feedback.

### Phase 1 — MVP (0–6 months)

- CSV/manual ingestion, health model, portfolio + project dashboards, alerts, cited AI summaries, SSO, RBAC, exports

### Phase 2 — Integrations & automation (6–12 months)

- Connectors: PSA (Mavenlink/Kantata, FinancialForce), ERP (read-only finance), Jira/Azure DevOps (milestones/work items)
- Scheduled sync, data mapping UI, integration health monitoring
- Email/Slack/Teams alert delivery
- Program entity and cross-project views

### Phase 3 — Predictive & prescriptive (12–18 months)

- Forecast EAC and completion date ranges (statistical + ML where validated)
- Scenario modeling (“what if we add 2 FTE for 6 weeks?”)
- Recovery plan templates with tracked outcomes

### Phase 4 — Client & ecosystem (18–24 months)

- Client-facing pulse views (controlled metrics)
- API for BI tools (Power BI, Looker)
- Marketplace/partner connectors
- Advanced PMO analytics (benchmarks across anonymized cohorts, opt-in)

---

## 12. Technical Architecture (High Level)

> Architecture supports MVP with a path to multi-tenant SaaS at scale. Implementation choices (e.g., React + Vite vs. Next.js) are engineering decisions; this section defines logical components and boundaries.

```mermaid
flowchart TB
  subgraph clients [Clients]
    Web[React Web App]
  end

  subgraph edge [Edge]
    CDN[CDN / WAF]
    APIGW[API Gateway]
  end

  subgraph app [Application Layer]
    BFF[BFF / API Services]
    Auth[Auth Service - SSO]
    Health[Health Scoring Engine]
    Alert[Alert Rules Engine]
    AI[AI Orchestration Service]
  end

  subgraph data [Data Layer]
    PG[(PostgreSQL - transactional)]
    TS[(Time-series / metrics store)]
    OBJ[(Object storage - imports/exports)]
    Cache[(Redis - cache/sessions)]
  end

  subgraph external [External]
    IdP[Customer IdP]
    LLM[LLM Provider API]
  end

  Web --> CDN --> APIGW
  APIGW --> BFF
  BFF --> Auth
  BFF --> Health
  BFF --> Alert
  BFF --> AI
  Auth --> IdP
  AI --> LLM
  BFF --> PG
  Health --> TS
  BFF --> OBJ
  BFF --> Cache
```

### 12.1 Frontend

- **React** single-page application (or SSR framework if SEO/public pages needed later)
- Role-aware routing; portfolio and project views as primary surfaces
- Client-side state for filters; server state via API with caching

### 12.2 Backend services

- **API/BFF:** REST or GraphQL for web client; tenant context on every request
- **Health scoring engine:** Deterministic, versioned calculations; async recompute on data change
- **Alert engine:** Rule evaluation on schedule and on metric updates
- **AI orchestration:** Retrieves allowed structured context; generates summaries with citation metadata; enforces token budgets and rate limits

### 12.3 Data

- **Relational DB:** Users, roles, projects, milestones, risks, comments, audit logs, score snapshots
- **Metrics store:** Time-stamped financial/schedule/resource metrics (may start in PostgreSQL; partition or dedicated TS DB as volume grows)
- **Object storage:** CSV uploads, generated PDFs

### 12.4 Security architecture

- Tenant ID in authorization layer; row-level security or strict query scoping
- Secrets in managed vault; no API keys in client
- LLM calls server-side only; PII minimization in prompts

### 12.5 Deployment

- Containerized services on cloud (e.g., AWS/GCP/Azure)
- CI/CD with staged environments: dev → staging → production
- Feature flags for AI and integrations

---

## 13. Risks & Assumptions

### 13.1 Assumptions

| ID | Assumption |
|----|------------|
| A-01 | Pilot customers will accept CSV/manual ingestion for 3–6 months if value is clear within 2 weeks. |
| A-02 | A single composite health score with transparent weights is acceptable across diverse contract types (with admin tuning). |
| A-03 | Delivery leaders trust AI summaries **only when citations to source data are visible**. |
| A-04 | Enterprise buyers require SSO and RBAC in the first commercial agreement. |
| A-05 | Initial market focus: professional services and SI delivery orgs with 20–200 active projects. |

### 13.2 Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **Data quality too poor for meaningful scores** | High | High | Import validation, freshness badges, “insufficient data” states; PMO onboarding playbook |
| **AI generates incorrect or misleading summaries** | Medium | High | Citation-only generation; human feedback loop; disable AI per tenant; eval suite on golden projects |
| **Metric definitions disagree with finance/PMO** | High | Medium | Versioned formulas, admin-configurable weights, documented methodology, workshop during onboarding |
| **Integration backlog delays deals** | Medium | High | MVP CSV path; connector roadmap tied to design partners; API-first internal design |
| **Low adoption after pilot** | Medium | High | WAL tracking; embed in SteerCo cadence; director champions; in-app nudges for stale data |
| **Security review delays enterprise launch** | Medium | Medium | Early security design partner; SSO/logging day one; external pen test before GA |
| **Vendor LLM cost or policy change** | Medium | Medium | Model abstraction layer; caching summaries; optional BYO model endpoint (future) |
| **Scope creep into full PSA/PM replacement** | High | Medium | Strict MVP out-of-scope; PRD traceability; executive alignment on “intelligence layer” positioning |

### 13.3 Open questions

1. Which three integrations are mandatory for first paid deals (PSA vs. ERP vs. dev tools)?
2. Should Client Partners see margin detail or only schedule/milestone/risk in read-only role?
3. Is program-level entity required before first paid contract, or can tags suffice?
4. What contractual SLA and data residency regions are required for target accounts?

---

## Appendix A — Glossary

| Term | Definition |
|------|------------|
| **EAC** | Estimate at Completion (total expected cost) |
| **PSA** | Professional Services Automation |
| **PMO** | Project Management Office |
| **RAG** | Red / Amber / Green status |
| **SteerCo** | Steering committee review |
| **BFF** | Backend-for-Frontend API layer |

## Appendix B — Document history

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-07-22 | Product | Initial comprehensive PRD |

---

*This document is the canonical product definition for Project Pulse. Engineering specs, UX flows, and API contracts should trace to requirement IDs in Sections 8 and 9.*
