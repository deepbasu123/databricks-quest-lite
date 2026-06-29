# Databricks Quest Lite — Design

**Date:** 2026-06-29
**Status:** Approved
**Base:** fork of `deepbasu123/databricks-quest` @ `main` (commit d117f38)

## Goal

A lightweight platform-adoption tracker for small teams: personal progress only,
no competition, no rewards. Same scoring engine (system tables -> missions ->
points), but the ranking and prize surfaces are removed and the tier ladder is
re-keyed to higher milestones.

## Decisions (from brainstorming)

- **Repo:** new independent public repo `deepbasu123/databricks-quest-lite`
  (not a GitHub-linked fork).
- **Tiers:** Starter (0) -> Bronze (5,000) -> Silver (7,500) -> Gold (10,000).
  Base tier plus three milestones.
- **Leaderboard:** remove ranking entirely; keep each person's own progress.
- **Prizes:** remove all prize/swag/reward-redemption framing. Points and tiers
  are the only reward.
- **Event Mode:** competitive GameDay subsystem (~40 endpoints) is left in the
  backend but fully disabled and unreachable; all of its frontend surfaces are
  removed. Full backend excision was judged too risky for the value.
- **Deploy test:** `fevm-bmd-demo`, isolated from the existing `databricks-quest`
  (app `databricks-quest-lite`, schema `bmd_demo_catalog.quest_lite`).

## Changes

### Tiers (3 sources kept in sync)
- `app/main.py`: `LEVEL_THRESHOLDS`, `get_level` fallback, `get_level_progress`,
  `_empty_profile` default.
- `notebooks/scoring_pipeline.py`: both level `CASE` expressions (snapshot +
  leaderboard build).
- `frontend/src/lib/levels.ts`: `LEVELS` array (frontend source of truth);
  color maps in `App.tsx` / `AdminPanel.tsx`; defaults in `LevelHero.tsx`,
  `DashboardV2.tsx`.

### Remove leaderboard, keep personal progress
- Delete components: `Leaderboard.tsx`, `EventLeaderboard.tsx`.
- `App.tsx`: drop the leaderboard nav item, page, and render branch.
- `app/main.py`: remove the `GET /api/leaderboard` ranking endpoint.
- `DashboardV2.tsx`: remove the Mini Leaderboard card, the Team Rank card, and
  all rank lookups. Weekly points (personal) now come from `/api/profile`.
- `GET /api/profile`: attach the user's own `weekly_points` / `monthly_points`
  by reading only that user's row from the scored `leaderboard` table (still the
  per-user points table internally; never a cross-user listing).

### Remove Event Mode surfaces
- Delete `Federation.tsx`, `HostConsole.tsx`, `EventPlay.tsx`.
- `App.tsx`: remove event-mode nav/render and the federation-status fetch.
- Backend event endpoints remain but are 404-gated and never enabled.

### Remove prizes / rebrand
- Delete `Rewards.tsx`; drop the rewards nav/page.
- `MissionDrawer.tsx`: relabel "Reward" stat to "Points".
- `BrandLockup.tsx`: "Quest" -> "Quest Lite". HTML titles updated.
- `README.md` rewritten; `SETUP.md` prize/leaderboard wording scrubbed.
- `databricks.yml`: bundle + app name `databricks-quest-lite`, schema default
  `quest_lite`, lakebase db `quest_lite_db`.

## Verification

- `tsc && vite build` must pass (typecheck catches dangling refs).
- Fresh bundle contains the new tiers and no leaderboard/prize surfaces.
- After deploy + scoring on BMD: confirm tier assignment for users straddling
  5k / 7.5k / 10k, and that `/api/leaderboard` is gone (404).
- Independent different-model agent re-checks tier thresholds and removal.

## Out of scope

- Full removal of the Event/GameDay backend subsystem.
- Changing the mission catalog or point values.
