# Databricks Quest Lite

A lightweight platform-adoption tracker for small teams. It reads your workspace's
Unity Catalog **system tables**, turns real Databricks activity into missions and
points, and shows each person their own progress and tier. **No leaderboard, no
prizes, no competition** — just a simple way for a small team to see itself
adopting the platform.

Built entirely on Databricks: system tables for usage tracking, Delta Lake for
scoring, optional Lakebase for fast reads, and Databricks Apps for hosting. Users
log in with their existing workspace credentials.

This is the **"lite" fork** of [Databricks Quest](https://github.com/databricks-solutions/databricks-quest),
trimmed down for teams that want personal progress without the ranking and rewards
machinery.

---

## What's different from Quest

Quest Lite is Quest with the competitive layer removed:

- **No leaderboard.** Nobody is ranked against anyone else. There is no cross-user
  view, no weekly competition, and no team standings.
- **No prizes.** Points and tiers are the whole reward. There is no swag, raffle,
  or prize-eligibility framing anywhere.
- **No Event Mode / GameDay.** Quest Lite is a single, always-on adoption tracker.
  There are no facilitator-run events, quest packs, teams, or host console.
- **Four tiers** keyed to meaningful adoption milestones (see [Levels](#levels)),
  instead of Quest's five competitive tiers.

Everything else stays: missions detected from system tables, points, badges,
streaks, and each person's own dashboard.

---

## How scoring works (end to end)

Quest Lite never asks users to self-report anything. Every point is derived from
what they actually did on the platform, read from **Unity Catalog system tables**.
The flow is:

```
Databricks system tables ──▶ Scoring pipeline (Spark notebook, every 4h)
  (read-only, account-wide)      detect missions · compute points/tiers/badges
                                        │
                                        ▼
                          Delta tables in <catalog>.<schema>.*
                          (mission_completions, user_points_fact,
                           user_profile_snapshot, badges, notifications)
                                        │
                     ┌──────────────────┴───────────────────┐
                     ▼                                        ▼
        Lakebase (Postgres, synced)              SQL warehouse (reads Delta)
                     └──────────────────┬───────────────────┘
                                        ▼
                        FastAPI backend ──▶ React app (Databricks App)
                                        (user logs in with workspace SSO)
```

### 1. Detection — what counts as "doing something"

The scoring notebook (`notebooks/scoring_pipeline.py`) runs one SQL query per
mission against system tables:

| Signal source | System table | Example missions |
|---|---|---|
| Compute usage | `system.billing.usage` | First Steps, DBU milestones, Cross-Product Champion |
| Jobs & pipelines | `system.lakeflow.jobs`, `.job_run_timeline`, `.pipelines`, `.pipeline_update_timeline` | Job Creator, Pipeline Builder, Scheduler, Multi-Task Orchestrator |
| Queries | `system.query.history` | Data Explorer, Power Analyst, AI Function Builder, Liquid Clustering |
| Product actions (audit) | `system.access.audit` | Genie, dashboards, notebooks, apps, Lakebase, model serving, Vector Search, MLflow, UC grants |

Each mission's query returns the set of users who qualify, and the results are
`MERGE`d into `mission_completions`.

### 2. Human activity only

Quest Lite is about **people adopting the platform**, not machines running
workloads. System tables attribute a scheduled job or an always-on endpoint to
whoever it *runs as*, so the pipeline is careful to score people, not automation:

- **Automated compute is handled separately.** Billing rows carrying a `job_id` or
  `dlt_pipeline_id` are scheduled/automated and are scored distinctly from
  interactive human usage.
- **Run-based missions distinguish human-triggered runs** — scheduled
  `CRON`/`PERIODIC` runs are separated from one-off, user-initiated activity.
- **Service principals are swept out** before the per-user profile is built —
  only email-shaped (human) identities are scored.

The result: each person's progress reflects real hands-on adoption, not workloads
that keep running while they're away.

### 3. Reward setup once, not every run

Creating something is a one-time achievement; running it repeatedly is not. So:

- **Creation missions** (Job Creator, Pipeline Builder, Scheduler, Auto Loader
  Pioneer, etc.) fire **once**, the first time the platform action is detected
  (`WHEN NOT MATCHED` — idempotent).
- **Repeatable missions** (weekly query counts, monthly consumption, streaks) are
  recomputed each run so tightened rules take effect and stale qualifications
  don't linger. Weekly windows are anchored with `DATE_TRUNC('WEEK', …)`.
- **Tiered missions don't double-pay**: within a single week, 200+ queries earns
  Power Analyst (200 pts) *or* Data Explorer (150 pts), never both — a de-dup pass
  removes any Data Explorer completion superseded by Power Analyst for the same
  user and week.

### 4. Points → tiers, badges

- **Mission points** are summed per user into `user_points_fact`, then rolled up
  into `user_profile_snapshot`.
- **Tiers** are total-point thresholds — Starter (0) → Bronze (5,000) →
  Silver (7,500) → Gold (10,000). A tier is personal status, not a ranking against
  anyone else.
- **Badges** are awarded for combinations: Platform Explorer (4+ products used),
  Consistent Contributor (14-day streak), Pipeline Craftsman (5+ pipeline
  missions), AI Pioneer (3+ AI/ML missions), Consumption King (reaches the 10K DBU
  milestone), and Full Stack (missions in 5+ categories).
- **Streaks** count consecutive active days and reset to 0 once activity lapses.

### 5. Serving the app

After scoring, the Delta tables can be synced to **Lakebase** (managed Postgres)
for sub-second reads. The **FastAPI backend** reads from Lakebase — or directly
from the Delta tables via a **SQL warehouse**, selectable per deployment — and the
**React frontend** renders each user's own dashboard, missions, and badges. Users
authenticate with their existing workspace credentials (SSO); there are no
separate accounts.

The scoring job is idempotent and re-runnable: it runs every 4 hours on a schedule
with `max_concurrent_runs = 1`, so overlapping runs queue instead of colliding.

---

## Deploy

Full instructions: **[SETUP.md](SETUP.md)**.

Quick start:

```bash
git clone https://github.com/deepbasu123/databricks-quest-lite.git
cd databricks-quest-lite
./deploy.sh --catalog <your_catalog> --schema quest_lite --app-name databricks-quest-lite
```

The script handles the prerequisites check, authentication, warehouse wiring,
frontend build, app deployment, the scoring job, and (optionally) Lakebase.

### Data backend (Lakebase or SQL warehouse)

The app reads its scored adoption data from one of two backends:

- **Lakebase** (default) — low-latency Postgres read model.
- **SQL warehouse** — reads the scored Delta tables directly through a serverless
  SQL warehouse, bypassing Lakebase. The simplest path for a quick team test.

```bash
./deploy.sh --data-backend warehouse --catalog <your_catalog> --schema quest_lite
```

An admin can flip the active backend at runtime under **Admin → Data Backend**, no
redeploy needed.

### Useful flags

| Flag | What it does |
|------|--------------|
| `--catalog NAME` | Unity Catalog for the scored data. |
| `--schema NAME` | Schema (default `quest_lite`). |
| `--app-name NAME` | Databricks App name (default `databricks-quest-lite`). |
| `--data-backend lakebase\|warehouse` | Which backend the app reads from. |
| `--skip-build` | Use the committed prebuilt frontend (no npm / registry access needed). |
| `--skip-scoring` | Deploy without running the scoring job now (it still runs on schedule). |
| `--profile <name>` | Use a specific CLI auth profile (recommended in restricted setups). |

Run `./deploy.sh --help` for the full list.

> **Prerequisite:** the deploying identity must be able to create the scored-tables
> schema (`CREATE SCHEMA` on the target catalog). The deploy runs a pre-flight
> check and fails fast with the exact `GRANT` if it can't.

---

## What users see

- **Dashboard** — your tier, total points, weekly momentum, streak, product
  breadth, recommended next mission, badges, and recent activity.
- **Missions** — every mission, its points, whether it's done, and a link to the
  relevant Databricks docs. Organized by category and track.
- **Badges** — achievements unlocked.
- **Admin** (admins only) — scoring health, adoption telemetry, and the **Data
  Backend** toggle (Lakebase / warehouse).

There is deliberately **no Leaderboard page** — Quest Lite shows you your own
progress, not a ranking.

## Missions

Quest Lite ships **44 missions**. Repeatable missions are marked; everything else
is a one-time achievement.

### Getting Started & Data Engineering
| Mission | Points | What To Do |
|---------|--------|------------|
| First Steps | 25 | Record your first Databricks compute usage |
| Job Creator | 100 | Create your first Lakeflow Job |
| Pipeline Builder | 150 | Create your first Lakeflow Spark Declarative Pipeline |
| Pipeline Runner | 200 | Run a pipeline successfully |
| Scheduler | 150 | Set up a scheduled or CRON-triggered job |
| Auto Loader Pioneer | 250 | Use Auto Loader in a pipeline |
| Multi-Task Orchestrator | 200 | Create a workflow with 3+ tasks |
| Liquid Clustering Adopter | 200 | Enable Liquid Clustering on a table |

### Analytics & Business Users
| Mission | Points | What To Do |
|---------|--------|------------|
| Genie Creator | 200 | Create an AI/BI Genie space |
| Genie Explorer | 100 | Ask a question in a Genie space |
| Genie Curator | 150 | Add instructions or sample questions to a Genie space |
| Genie Power User | 100 | Ask 10+ Genie questions in a week (repeatable) |
| AI Assistant | 100 | Use the Databricks Assistant (Genie) to write or fix code |
| Dashboard Designer | 150 | Create a Databricks Dashboard |
| Dashboard Explorer | 75 | View a published AI/BI dashboard |
| Dashboard Publisher | 150 | Publish a dashboard for others |
| Dashboard Operator | 150 | Schedule a dashboard delivery or subscription |
| Data Explorer | 150 | Execute 50+ SQL queries in a single week (repeatable) |
| Power Analyst | 200 | Execute 200+ SQL queries in a single week (repeatable) |
| Query Author | 75 | Save a query in the SQL editor |
| Alert Creator | 150 | Create a SQL Alert with a schedule |
| App Builder | 250 | Create and deploy a Databricks App |
| Notebook Author | 75 | Create your first notebook |

### AI / ML
| Mission | Points | What To Do |
|---------|--------|------------|
| Model Deployer | 300 | Deploy a model to a serving endpoint |
| AI Function Builder | 250 | Use `ai_query()` in a SQL statement |
| Vector Search Pioneer | 200 | Create a Vector Search index |
| MLflow Experimenter | 150 | Log 10+ MLflow models/runs to an experiment |

### Lakebase
| Mission | Points | What To Do |
|---------|--------|------------|
| Lakebase Builder | 250 | Create a Lakebase database instance |
| Lakebase Sync Builder | 250 | Sync a Unity Catalog table into Lakebase |
| Lakebase Database Creator | 150 | Create a Lakebase database or registered catalog |
| Lakebase Connector | 100 | Connect to Lakebase from an app or client |

### Streaming & Governance
| Mission | Points | What To Do |
|---------|--------|------------|
| Stream Starter | 250 | Run a Structured Streaming job |
| Unity Catalog Publisher | 150 | Grant access to a table or schema in Unity Catalog |

### Consumption
| Mission | Points | What To Do |
|---------|--------|------------|
| SQL Analyst | 100 | Actively use a SQL Warehouse in a month (repeatable) |
| ML Practitioner | 150 | Actively use Model Serving in a month (repeatable) |
| Job Runner | 100 | Consume 50+ Jobs Compute DBUs in a month (repeatable) |
| Pipeline Operator | 100 | Consume 50+ DLT DBUs in a month (repeatable) |
| First 100 DBUs | 50 | Reach 100 lifetime DBUs consumed |
| 1K DBU Club | 200 | Reach 1,000 lifetime DBUs consumed |
| 10K DBU Club | 500 | Reach 10,000 lifetime DBUs consumed |
| 100K DBU Club | 1,000 | Reach 100,000 lifetime DBUs consumed |

### Engagement
| Mission | Points | What To Do |
|---------|--------|------------|
| Consistent Operator | 300 | Run jobs/pipelines on 7 days within 30 days (repeatable) |
| Daily Driver | 400 | Active on 20+ days in a 30-day window (repeatable) |
| Cross-Product Champion | 500 | Use 6+ distinct Databricks products in a month (repeatable) |

## Levels

Each person moves up a tier as their total points cross a milestone. Tiers are
personal status, **not** a ranking.

| Tier | Points Required |
|------|-----------------|
| Starter | 0 |
| Bronze | 5,000 |
| Silver | 7,500 |
| Gold | 10,000 |

## Architecture

```
System Tables (read-only)          Quest Lite App (Databricks App)
  system.billing.usage                 React Frontend
  system.lakeflow.jobs           <---  FastAPI Backend
  system.lakeflow.pipelines            reads from Lakebase or SQL warehouse
  system.query.history
  system.access.audit
        |
        v
  Scoring Pipeline (every 4h)
  runs as serverless job
        |
        v
  Delta Tables              --->  Lakebase (PostgreSQL)  [optional]
  <catalog>.<schema>.*             synced after every
  mission_completions              pipeline run
  user_profile_snapshot
  badges, notifications
```

## Tech Stack

- **Frontend**: React 18, TypeScript, Tailwind CSS, Lucide icons, Vite
- **Backend**: FastAPI, Python 3.10+
- **Data**: Spark SQL, Delta Lake, Unity Catalog system tables
- **Database**: Lakebase (managed PostgreSQL) for sub-second reads, or a SQL
  warehouse reading Delta directly
- **Deployment**: Databricks Asset Bundles, Databricks Apps
- **Auth**: Workspace OAuth (SSO)

## Project Structure

```
databricks-quest-lite/
  deploy.sh                # Deployment script
  databricks.yml           # Bundle config (app, job, variables)
  app/
    main.py                # FastAPI backend (API endpoints, mission definitions)
    app.yaml               # Databricks App config
    requirements.txt       # Python dependencies
    static/                # Built React app (generated by npm run build)
  frontend/
    src/
      App.tsx              # Main app with sidebar navigation
      components/          # Dashboard, Missions, badges, Admin panel
      types.ts             # TypeScript interfaces
    package.json
    vite.config.ts
  notebooks/
    scoring_pipeline.py    # Spark notebook that scores all missions
  SETUP.md                 # Full deployment guide & troubleshooting
```

## How to get help

Databricks support doesn't cover this content. For questions or bugs, please
[open a GitHub issue](https://github.com/deepbasu123/databricks-quest-lite/issues).

## License

See [LICENSE.md](LICENSE.md). This project is provided under the Databricks
License; see [NOTICE.md](NOTICE.md) for attribution.
