# Databricks AI/BI Genie — Complete Guide for Data Engineers

> Catch-up guide for the session you missed, expanded into a full reference covering Genie Spaces, AI/BI Dashboards, Apps, cost, governance, regression testing, and data quality — with a step-by-step setup and client-facing talking points.

---

## 1. What is AI/BI Genie

**AI/BI** is Databricks' business-intelligence layer built directly on the Lakehouse (Unity Catalog + SQL Warehouses). It has two pillars:

| Component | What it does |
|---|---|
| **AI/BI Dashboards** (formerly "Lakeview") | Low-code, governed BI dashboards built on Unity Catalog data, with AI-assisted authoring |
| **AI/BI Genie** | A conversational, natural-language interface over your governed data — business users (or you) ask questions in plain English and Genie generates + runs SQL, then returns tables, charts, and explanations |

Genie is **not** a generic chatbot over unstructured docs — it is grounded in specific Unity Catalog tables you curate, and it only answers from that governed data (with row/column-level security enforced through UC permissions). Think of it as "a semantic layer + text-to-SQL engine + BI visualization" combined into one conversational product.

### Why it matters for a data engineer
- It shifts a large share of ad-hoc "can you pull me a number" requests away from the data team, **if** you invest a bit of curation work up front.
- Its quality is a direct function of your metadata hygiene (table/column comments, certified tables, metric views) — so it rewards good data engineering practice.
- It exposes a **Conversation API**, so you can embed Q&A into internal tools/apps and even use it programmatically (e.g., automated regression checks — see §7).

---

## 2. Genie Spaces — the core object

A **Genie Space** is a scoped, curated workspace where you:
1. Pick a set of **Unity Catalog tables/views** (and optionally **Metric Views**) Genie is allowed to query.
2. Add **instructions** — plain-English or SQL "hints" that steer how Genie interprets business terms, joins, filters, and calculations.
3. Add **sample questions/example SQL pairs** to teach Genie your vocabulary ("what does 'active customer' mean", "what's our fiscal year start").
4. Mark certain queries/answers as **trusted assets** (verified answers) so repeat questions return consistent, vetted results instead of being regenerated each time.
5. Share the space with specific users/groups, with normal Unity Catalog permissions still enforced underneath.

### Key building blocks inside a Space

| Concept | Purpose |
|---|---|
| **Data (tables/views)** | The scoped set of tables Genie can see. Keep this tight — fewer, well-modeled tables beat throwing in your whole catalog. |
| **General instructions** | Free-text business context: definitions, synonyms, default filters (e.g. "exclude test accounts"), units, fiscal calendar. |
| **SQL instructions / functions** | Reusable SQL snippets or UC SQL functions Genie should call for specific metrics, so it doesn't reinvent logic (e.g. `calculate_churn_rate()`). |
| **Example SQL (Q&A pairs)** | "When asked X, the correct query is Y." Directly trains Genie on your terminology and edge cases. |
| **Trusted assets / verified answers** | Pin an approved answer to a specific question so results are deterministic and reviewed, not regenerated each run. |
| **Metric Views** | A semantic-layer object (like a governed, reusable metrics definition — dimensions + measures) that Genie (and dashboards) can query consistently, avoiding "everyone defines revenue differently." |
| **Benchmarks / Genie evaluation** | You can test a Space with a benchmark set of Q&A pairs and check accuracy before rolling out broadly — this is your regression-testing hook (§7). |

### How Genie answers a question (mental model)
1. User asks a question in natural language.
2. Genie retrieves relevant schema/context (tables, comments, instructions, sample SQL) — similar to retrieval-augmented generation, but over your metadata instead of documents.
3. It generates SQL, executes it against a **serverless SQL warehouse**, and returns a table/chart.
4. It also gives a natural-language explanation and shows the generated SQL (you should always show/check this, especially early on).
5. Follow-up questions keep conversational context (e.g., "now break that down by region").

---

## 3. AI/BI Dashboards

Dashboards are the more "traditional" BI artifact but modernized:
- Built on **datasets** defined via SQL/visual query editor against UC tables.
- **AI-assisted authoring**: describe the chart you want in natural language and it scaffolds a visualization.
- Native **scheduling, alerts, and subscriptions** (email/Slack) on dashboard refresh.
- **Embedding**: dashboards can be embedded in external apps/portals, or shared via public/secured links.
- Dashboards and Genie Spaces can point at the **same underlying tables/metric views**, so numbers stay consistent between the "explore visually" experience and the "ask a question" experience — this consistency is a strong client talking point.

Typical data-engineer relevant workflow: you build the certified gold tables + Metric Views → BI/analytics team builds Dashboards and Genie Spaces on top → you're no longer the bottleneck for every new chart request.

---

## 4. Databricks Apps + Genie

**Databricks Apps** is the platform's way to host lightweight internal web apps (Flask/Streamlit/Dash/Gradio, or custom) directly inside a workspace, using Databricks compute/auth — no separate infra to manage.

Relevant integration points:
- **Genie Conversation API**: a REST API (start conversation, ask follow-up, poll for result, fetch generated SQL/result set) that lets you embed a "chat with your data" experience inside a custom app, Slack bot, or automated pipeline — instead of only using the Genie UI.
- You can build a small internal app (e.g., a Streamlit app deployed as a Databricks App) that wraps the Genie API to give a branded, client-specific chat interface, or that runs **scheduled Genie queries as automated data-quality/regression checks** and posts results to Slack/Teams.
- Apps run on serverless compute, billed separately from your SQL warehouses — factor that into cost conversations (§5).

This is a strong "impress the client" use case: a lightweight branded app, deployed in minutes, that lets business stakeholders ask questions of governed data without touching a BI tool.

---

## 5. Cost & Governance

### What actually costs money
| Item | Cost driver |
|---|---|
| **Genie query execution** | Runs on a **serverless SQL warehouse** — billed in DBUs for the compute used per query, same as any SQL warehouse query, plus a Genie-specific premium/AI component (check current SKU list — this changes, so confirm current rates in the workspace's usage/billing page, don't assume last quarter's numbers). |
| **AI/BI Dashboards** | SQL warehouse cost for query execution + refresh schedules; no extra charge for the dashboard UI itself. |
| **Databricks Apps** | Serverless compute for the app runtime, billed by uptime, separate from warehouse cost. |
| **Genie evaluation/benchmarks** | Minor — runs the same queries against the warehouse to score accuracy. |

### Cost-control levers for a data engineer
- **Warehouse sizing**: point Genie Spaces at a right-sized (often serverless, auto-stopping) SQL warehouse; oversized warehouses are the #1 silent cost leak.
- **Scope tightly**: fewer tables in a Space = smaller context per query = fewer wasted/expensive query generations.
- **Use trusted/verified answers** for frequently-asked questions so Genie doesn't regenerate + re-execute SQL every time.
- **Monitor usage** via **system tables** (`system.billing.usage`, `system.access.audit` in Unity Catalog) to see who/what is driving Genie and warehouse spend — build a small dashboard on these system tables (a great "meta" demo: use AI/BI to monitor AI/BI cost).
- **Budgets & alerts**: set budget policies/alerts at the workspace or SQL warehouse level so costs don't run away silently.
- **Governance**: Unity Catalog permissions (row/column masking, attribute-based access control) are enforced under Genie automatically — a client-facing selling point is "no separate security model to maintain, it inherits UC governance."

---

## 6. Data Quality — where Genie fits

Data quality in Databricks is mostly handled *upstream* of Genie, and Genie becomes the "front end" for surfacing it:

| Layer | Tool | Role |
|---|---|---|
| Pipeline-level | **Delta Live Tables / Lakeflow Declarative Pipelines expectations** (`EXPECT`, `EXPECT OR DROP`, `EXPECT OR FAIL`) | Enforce row-level constraints as data flows through bronze→silver→gold |
| Table/column-level | **DQX** (Databricks Labs data-quality framework) or custom Unity Catalog check functions | Reusable, declarative quality rule checks (nullability, ranges, referential checks, freshness) that can run as scheduled jobs |
| Monitoring | **Lakehouse Monitoring** | Auto-generates a monitoring dashboard per table tracking drift, null rates, distribution changes, freshness over time; writes results to profile/drift metric tables you can query |
| Presentation | **Genie Space over the DQ/monitoring metric tables** | Let stakeholders (and you) ask "which tables failed freshness SLAs this week", "what's the null rate trend on `customer.email`", "show me tables with data drift > 10%" in plain English |

### Practical pattern to set up
1. Add expectations to your DLT/Lakeflow pipelines, and/or attach Lakehouse Monitoring to key gold tables.
2. Land the resulting quality/drift/profile metrics into a dedicated schema, e.g. `governance.data_quality`.
3. Create a Genie Space scoped to that schema with instructions defining terms like "SLA breach", "critical table", "stale".
4. Optionally schedule a Genie API call (via a Databricks Job or an App) that asks a fixed set of DQ questions daily and posts anomalies to Slack — this is real, demoable automation.

---

## 7. Regression Testing — how Genie/AI-BI supports it

Two distinct meanings of "regression" apply here, both real use cases:

### A. Regression testing *of Genie itself* (accuracy regression)
- Genie Spaces support **benchmarking**: you assemble a set of question → expected-SQL/expected-answer pairs (your "golden set"), run it against the Space, and get an accuracy score.
- Treat this like a unit-test suite for a data product: every time you change the underlying tables, instructions, or example SQL, re-run the benchmark before rolling out to more users — this catches "Genie used to answer X correctly, now it doesn't" regressions.
- CI pattern: store the golden Q&A set as a table/version-controlled file → trigger the benchmark via API/job on a schedule or on space changes → alert if accuracy drops below a threshold.

### B. Regression testing *of data/pipelines* using Genie/AI-BI as the checker
- Use scheduled Genie questions (via the Conversation API) or a dashboard of "control metrics" (row counts, key aggregates, distributions) computed on each new pipeline run, compared against historical baselines.
- Pattern: "gold" pipeline produces a run → a small AI-BI dashboard/Genie question compares this run's KPIs vs. trailing average/last run → flags statistically significant deviation (row count drop, revenue swing, null spike) — effectively a natural-language-accessible regression/anomaly check layer sitting on top of your existing DLT/monitoring metrics.
- This is cheap to build because it reuses tables you already have (Lakehouse Monitoring profile tables, job run metrics) — Genie/Dashboards are just the presentation + alerting layer, not a new pipeline.

---

## 8. Top Use Cases for Data Engineers (prioritized)

1. **Deflect ad-hoc SQL requests** — stand up a Genie Space on your certified gold tables so analysts/business stakeholders self-serve instead of filing tickets.
2. **New dataset onboarding** — every time you ship a new gold table, add it (with good comments + a couple of instructions/example questions) to a relevant Genie Space as part of your "definition of done," not as an afterthought.
3. **Data quality & pipeline health monitoring** — natural-language front end over Lakehouse Monitoring / DQX outputs (§6).
4. **Automated regression/anomaly detection** on pipeline outputs (§7B).
5. **Genie accuracy regression testing** as part of your deployment process for the Space itself (§7A).
6. **Cost/usage observability** — a Genie Space or dashboard over `system.billing.usage` and job-run system tables to answer "what's driving our DBU spend" without a manual export.
7. **Incident triage** — on-call engineer asks Genie "which pipelines failed in the last 24h and what tables did they write to" instead of grepping job logs.
8. **Embedded client-facing analytics** — a Databricks App wrapping Genie's Conversation API, branded for a specific client, so they get a polished chat-with-your-data experience instead of raw workspace access.
9. **Consistent metrics across dashboards and Genie** via Metric Views, eliminating "your number doesn't match my number" disputes with stakeholders.
10. **Documentation multiplier** — the instructions/example-SQL you write for Genie double as living documentation of business logic, reducing tribal knowledge risk.

---

## 9. Step-by-Step Setup Guide

### Prerequisites
- Unity Catalog-enabled workspace.
- A SQL Warehouse (serverless recommended) with appropriate size/auto-stop configured.
- Gold/curated tables already modeled with clear names, and (ideally) column comments filled in — Genie quality is highly sensitive to metadata quality.
- Appropriate UC permissions: `USE CATALOG`, `USE SCHEMA`, `SELECT` on target tables for both you (builder) and the intended audience.
- Genie feature enabled for the workspace (check workspace admin settings if not visible).

### Steps
1. **Model your gold layer first.** Don't point Genie at raw/bronze tables. Business-friendly column names and comments matter more than any Genie setting.
2. **(Optional but recommended) Build Metric Views** for your core KPIs (revenue, churn, active users, etc.) so the definition lives in one governed place.
3. **Create a Genie Space**: Workspace → New → Genie Space (or from the SQL/BI persona). Give it a clear name/description scoped to a business domain (e.g., "Sales Performance", not "Company Data").
4. **Add data**: select the specific tables/views/metric views relevant to this domain — resist adding "everything, just in case."
5. **Attach a SQL warehouse** (serverless recommended for elasticity/cost).
6. **Write general instructions**: business glossary, default filters, fiscal calendar quirks, "always exclude test/internal accounts," units of measurement.
7. **Add example question/SQL pairs**: start with the 10–15 questions stakeholders actually ask most; write the correct SQL for each.
8. **Add SQL functions/instructions** for any non-trivial repeatable calculation (retention, churn, cohort logic).
9. **Test it yourself** with a range of phrasings of the same question; check the generated SQL, not just the answer.
10. **Mark verified/trusted answers** for the highest-traffic questions once you've confirmed correctness.
11. **Run a benchmark** (golden Q&A set) to get a baseline accuracy score before wider rollout.
12. **Share the Space** with a pilot group (specific users/group), gather feedback, iterate on instructions/examples.
13. **Set up monitoring**: usage via system tables, cost via billing tables, and a recurring review of "questions Genie got wrong" (Genie surfaces feedback/thumbs-down — review these regularly).
14. **Roll out broadly**, and fold "add to Genie Space" into your standard pipeline-deployment checklist for new tables.
15. **(Advanced)** Wrap the Conversation API in a Databricks App or scheduled Job for embedded/automated use cases (§4, §7).

---

## 10. Talking Points to Impress the Client

- **"Same governance, new interface"** — Genie/AI-BI don't bypass Unity Catalog security; every answer respects existing row/column permissions. Zero new security model to sell/explain.
- **"One number, everywhere"** — Metric Views mean the dashboard, the Genie answer, and the underlying pipeline all agree, eliminating the classic "whose number is right" meeting.
- **"Self-service without the risk"** — business users get natural-language answers, but the SQL is always visible/auditable, and high-stakes answers are pinned as verified/trusted so they're not regenerated ad hoc.
- **"It's testable like software"** — Genie Spaces can be benchmarked with golden Q&A sets, so accuracy regressions are caught before rollout, not discovered by an unhappy exec.
- **"Data quality you can ask about"** — instead of a static monitoring dashboard nobody checks, quality/freshness issues are queryable in plain English and can auto-alert.
- **"It's a foundation, not a toy"** — same object (Genie Space, Metric View) scales from a single pilot dashboard to an embedded client-facing app via the Conversation API, without re-platforming.
- **Live demo idea**: show a Genie Space answering a business question, show the generated SQL, then ask a data-quality question against your monitoring tables in the same conversation — demonstrates both the BI and DQ story in one flow.

---

## 11. Quick Glossary

| Term | Meaning |
|---|---|
| Genie Space | Curated conversational workspace scoped to specific UC tables |
| Trusted/verified answer | Pinned, reviewed answer to a specific question — deterministic, not regenerated |
| Metric View | Governed semantic-layer object defining reusable dimensions/measures |
| Benchmark (Genie) | A golden Q&A test set used to score/regression-test Space accuracy |
| Conversation API | REST API to programmatically drive Genie conversations (for apps/automation) |
| Lakehouse Monitoring | Automated data profiling/drift monitoring attached to a UC table |
| DQX | Databricks Labs framework for declarative data-quality checks |
| Databricks Apps | Platform-hosted lightweight web apps running on Databricks compute/auth |
| System tables | UC-exposed operational tables (`system.billing.usage`, `system.access.audit`, etc.) for cost/usage/audit analytics |

---

*Notes on currency: Genie/AI-BI is an actively evolving product area (pricing SKUs, benchmark tooling, and Apps capabilities have changed multiple times). Before a client engagement, verify current pricing and feature availability against your workspace's release notes/admin console, since specifics (SKU names, exact DBU multipliers) shift faster than this guide.*
