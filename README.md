<div align="center">

# Mrudul Agrawal

### Enterprise Architect · Full-Stack & Edge-AI Systems

_Designing software that spans the boundary between cloud platforms and physical machines._

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mrudulagrawal-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mrudulagrawal/)
[![GitHub followers](https://img.shields.io/github/followers/mrudulagrawal?label=Follow&style=social)](https://github.com/mrudulagrawal)

</div>

---

### What I do

I architect end-to-end systems where a React cockpit, a Postgres data plane, and an on-device inference stack have to agree on the same source of truth — in milliseconds, under real tenancy and compliance constraints.

My work sits at the intersection of three disciplines:

- **Distributed data platforms** — Postgres-first designs, row-level security as a primary access model, event-sourced audit trails, idempotent billing engines.
- **Edge AI & IoT** — NVIDIA Jetson inference pipelines, MQTT ingestion, digital-twin modeling, predictive maintenance from telemetry streams.
- **Product-grade frontends** — React 19 + TanStack Query, strict TypeScript, design systems that survive dark mode and multi-tenant theming.

---

### Currently building

**[TF CRM](https://github.com/mrudulagrawal/tf-crm)** — an AI-native fleet & lifecycle CRM for the forklift industry. Every asset is an edge AI node (Jetson Orin) that streams telemetry, fault codes, and operator events back to a Postgres+RLS backend. Lead → quote → order → asset → service → invoice — one platform.

> Live demo: **[tf-crm-eight.vercel.app](https://tf-crm-eight.vercel.app)**

---

### Architecture focus areas

| Domain | What I bring |
|---|---|
| **Data modeling** | 35+ table schemas with RLS on every row, pg_cron-scheduled jobs, idempotent migrations |
| **Edge compute** | On-device CV/IMU inference → MQTT → Edge Functions → Postgres changefeeds |
| **Multi-tenant SaaS** | Role-based access (admin / ops / sales / dealer / fleet-manager), entitlement gates, dealer branding |
| **Billing systems** | Pure-TypeScript engines with overage, pro-ration, damages — unit-tested and deterministic |
| **Observability** | RLS audits, trigger-based activity logs, telemetry contracts that survive refactors |

---

### Stack

<p>
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
<img alt="React" src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black" />
<img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" />
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" />
<img alt="Supabase" src="https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white" />
<img alt="NVIDIA Jetson" src="https://img.shields.io/badge/NVIDIA%20Jetson-76B900?logo=nvidia&logoColor=white" />
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" />
<img alt="Vercel" src="https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white" />
<img alt="Tailwind / CSS" src="https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white" />
</p>

---

### GitHub

<div align="center">

![Mrudul's GitHub stats](https://github-readme-stats.vercel.app/api?username=mrudulagrawal&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&theme=transparent)
![Top langs](https://github-readme-stats.vercel.app/api/top-langs/?username=mrudulagrawal&layout=compact&hide_border=true&theme=transparent)

</div>

---

### Principles I architect by

1. **The database is the contract.** If it can live in Postgres with RLS, it should — not in application code.
2. **Idempotency over cleverness.** Billing, ingestion, and migrations must be safe to re-run.
3. **One source of truth per concept.** If two tables can disagree, one of them is wrong.
4. **Design for the operator, not the demo.** Dark mode, offline states, and RBAC edge cases are features, not polish.
5. **Edge AI is a data shape, not a feature.** The CRM shouldn't know whether telemetry came from a Jetson or a seeder.

---

<div align="center">

_Open to architecture-track roles, consulting, and interesting edge-AI problems._

**[linkedin.com/in/mrudulagrawal](https://www.linkedin.com/in/mrudulagrawal/)**

</div>
