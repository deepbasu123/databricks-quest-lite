# Databricks Quest Lite

A lightweight platform-adoption tracker for small teams. It reads your workspace's
Unity Catalog **system tables**, turns real Databricks activity into missions and
points, and shows each person their own progress and tier. No leaderboard, no
prizes, no competition. Just a simple way for a small team to see itself adopting
the platform.

This is the "lite" fork of Databricks Quest, trimmed down for teams that want
personal progress without the ranking and rewards machinery.

## What's different from Quest

- **No leaderboard.** Nobody is ranked against anyone else. There is no cross-user
  view, no weekly competition, and no team standings.
- **No prizes.** Points and tiers are the whole reward. There is no swag, raffle,
  or prize-eligibility framing anywhere.
- **Four tiers** keyed to meaningful adoption milestones (see below).
- Everything else stays: missions detected from system tables, points, badges,
  streaks, and the personal dashboard.

## How it works

1. A scheduled scoring pipeline (`notebooks/scoring_pipeline.py`) reads system
   tables (`system.billing.usage`, `system.query.history`, `system.lakeflow.*`,
   `system.access.audit`).
2. It awards mission completions and points for real actions (running jobs,
   building pipelines, querying data, consuming DBUs, using multiple products).
3. It writes per-user totals, tiers, and badges to Delta tables, which the app
   serves to each user as their own dashboard.

## Tiers

Each person moves up a tier as their total points cross a milestone. Tiers are
personal status, not a ranking.

| Tier    | Points Required |
|---------|-----------------|
| Starter | 0               |
| Bronze  | 5,000           |
| Silver  | 7,500           |
| Gold    | 10,000          |

## Deploy

```bash
./deploy.sh --catalog <your_catalog> --schema quest_lite --app-name databricks-quest-lite
```

The script handles the auth check, warehouse wiring, the app deploy, the scoring
job, and (optionally) Lakebase. Run `./deploy.sh --help` for all flags.

### Data backend (Lakebase or SQL warehouse)

The app can serve scored data from a Lakebase Postgres instance (default) or read
the scored Delta tables through a SQL warehouse. Pick at deploy time:

```bash
./deploy.sh --catalog <catalog> --schema quest_lite --data-backend warehouse
```

Warehouse mode avoids provisioning Lakebase and is the simplest path for a quick
team test.

### Useful flags

- `--catalog NAME` Unity Catalog for the scored data
- `--schema NAME` schema (default `quest_lite`)
- `--app-name NAME` app name (default `databricks-quest-lite`)
- `--profile NAME` Databricks CLI profile
- `--data-backend lakebase|warehouse`
- `--skip-build` reuse the prebuilt frontend in `app/static/`

## What users see

- **Overview** their tier, total points, weekly momentum, streak, product
  breadth, recommended next mission, badges, and recent activity.
- **Missions** every mission, its points, and whether it's done.
- **Badges** achievements unlocked.
- **Admin** (admins only) scoring health and adoption telemetry.

## Tech stack

- Backend: FastAPI (Python), served as a Databricks App
- Frontend: React + TypeScript + Tailwind
- Data: Unity Catalog system tables, Delta, optional Lakebase Postgres
- Scoring: a scheduled Databricks Job running `notebooks/scoring_pipeline.py`

## License

See the upstream Databricks Quest project for license terms.
