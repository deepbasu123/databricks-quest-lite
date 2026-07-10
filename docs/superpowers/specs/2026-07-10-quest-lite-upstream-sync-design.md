# Quest Lite — Upstream Sync Design

**Date:** 2026-07-10
**Repo:** `deepbasu123/databricks-quest-lite` (local: `~/databricks-quest-lite`)
**Upstream:** `databricks-solutions/databricks-quest` (added as `upstream` remote)


> **CORRECTION (2026-07-10, post-review):** Earlier drafts said Lite had 50 missions with 7 unearnable ones to remove. Verified false: Lite has **44 earnable missions** (the 50 wrongly summed the 6-entry BADGE list); the 6 DBU/automation missions are actively scored; `consumption_king` is a badge. **User decision: keep all 44 missions.** Commit 1 therefore ports ONLY the tiering sweep (no mission removal, no retired-mission sweep). Commit 3 gives all 44 missions a doc_url (38 from upstream + 6 hand-picked).

## Goal

Bring Quest Lite up to date with the neutral, non-competitive improvements that
landed in upstream `databricks-quest` (newest upstream commit `df7a810`,
2026-07-09) since Lite last diverged (newest Lite commit `86123d3`, 2026-07-01),
**without** compromising anything that makes Lite "lite."

## Key constraint discovered during exploration

The two repos have **unrelated git histories** (no common ancestor), so this is a
**content-level port**, not a `git merge`/`cherry-pick`. Every change is applied
by inspection on a feature branch.

Critically, most of upstream's file-level diffs against Lite are **Lite-identity
divergence, not portable fixes**. These were verified by reading the diffs:

- `frontend/src/components/DashboardV2.tsx` — the entire diff *reintroduces the
  leaderboard* (Mini Leaderboard card, Team Rank tile, `/api/leaderboard?period=all`
  fetch, rank labels). **Excluded.**
- `frontend/src/components/quest/LevelHero.tsx` — diff is upstream's 5-tier
  defaults (`Bronze`/`Silver`). **Excluded** (Lite keeps `Starter`/`Bronze`).
- `frontend/src/components/AdminPanel.tsx` — adds Platinum/Elite tier colors +
  "leaderboard" wording. **Excluded.**
- `frontend/src/components/brand/BrandLockup.tsx` — upstream label is "Quest";
  Lite is "Quest Lite". **Keep Lite's.**

## Lite invariants — MUST NOT change

1. **4-tier scheme**: `Starter`/`Bronze`/`Silver`/`Gold` at `0/5000/7500/10000`,
   in BOTH `app/main.py` (`LEVEL_THRESHOLDS`) and `frontend/src/lib/levels.ts`
   (`LEVELS`).
2. **No leaderboard**: no `/api/leaderboard` route in `app/main.py`; no
   `Leaderboard.tsx`; no mini-leaderboard / rank UI anywhere.
3. **No prizes/rewards**: no `Rewards.tsx`, no swag/raffle/prize framing.
4. **No competitive Event/Federation UI**: no `EventPlay.tsx`, `HostConsole.tsx`,
   `EventLeaderboard.tsx`, `Federation.tsx`. (The dormant Event Mode *backend*
   endpoints already present in Lite `main.py` are left as-is — dormant.)
5. **Branding** stays "Quest Lite" (`BrandLockup.tsx`).
6. **Saturday weekly reset** (Lite commit `d117f38`) stays.
7. **Type omissions** stay: `UserProfile` has no `weekly_points`/`monthly_points`;
   `Page` type is `'dashboard' | 'missions' | 'admin'` (no `leaderboard`/`federation`).

## Change set — four commits on branch `sync/upstream-2026-07`

### Commit 1 — Scoring engine fixes (`notebooks/scoring_pipeline.py`)
Port two neutral point-correctness passes upstream has and Lite lacks:
- **Retired-mission sweep**: removes point rows for mission IDs no longer awarded,
  so retired missions stop contributing to totals.
- **Tiering sweep**: removes `data_explorer` rows superseded by `power_analyst`
  for the same user/week (avoids double-counting the SQL-query tiers).

Port the *logic*, mapped onto Lite's existing mission set. Do NOT wholesale-replace
the file (that would drag in upstream's mission list, point values, and any
5-tier-aligned content).

Verified: Lite has 50 missions in `app/main.py` vs upstream's 43. The 7 extra
(`consumption_king`, `dbu_1k`, `dbu_10k`, `dbu_100`, `dbu_100k`, `dlt_operator`,
`job_runner`) are **shown in the UI but scored nowhere in Lite's notebook** (0
scoring references each) — they are unearnable dead missions. Upstream removed
them for exactly this reason (automated compute, not personal actions).

**Decision (user-approved):** finish that removal — delete the 7 from Lite's
`MISSION_DEFINITIONS` so the UI shows only the 43 earnable missions, AND port
upstream's retired-mission sweep to purge any stale completion/points rows those
missions may have written. Since Lite lands at exactly the 43 upstream IDs, the
retired-sweep can safely use upstream's `RETIRED_MISSIONS` list verbatim, and all
43 `doc_url`s map 1:1 with no manual-URL gap.

Both `data_explorer` and `power_analyst` exist in Lite, so the tiering sweep
applies directly.

### Commit 2 — Governance files (new files; no conflict)
Add, adapted to the `deepbasu123` fork:
- `LICENSE.md`, `NOTICE.md`, `SECURITY.md` — copied from upstream verbatim unless
  they name the upstream repo/team, in which case re-pointed at the fork.
- `CODEOWNERS.txt` — set to `@deepbasu123` (confirmed with user), NOT the upstream
  Databricks team.

### Commit 3 — Neutral UI fix: per-mission doc links
Files: `app/main.py`, `frontend/src/types.ts`,
`frontend/src/components/quest/MissionDrawer.tsx`.
- After the 7 dead missions are removed (Commit 1), Lite's `MISSION_DEFINITIONS`
  holds exactly the 43 upstream IDs. Add the verified `doc_url` values from
  upstream, **matched by mission `id`** — a clean 1:1 map, no manual-URL gap.
  `doc_url` lives only in `main.py` (0 references in `scoring_pipeline.py`); Lite's
  `/api/missions` already returns `m.copy()`, so the field flows to the API with no
  endpoint change.
- Add `doc_url?: string` to the `Mission` interface in `types.ts` (this single
  line only — do NOT re-add `weekly_points`/`monthly_points` or the leaderboard
  `Page` values from upstream's `types.ts` diff).
- In `MissionDrawer.tsx`, link the CTA to `mission.doc_url || 'https://docs.databricks.com'`
  and rename the "Points" stat label to "Reward" (cosmetic, upstream parity).
- During implementation, re-scan the remaining shared components for any other
  genuinely-neutral fix and fold it into this commit; skip anything tier-count or
  leaderboard related.

### Commit 4 — Doc accuracy (`README.md`, scoring docs)
Apply upstream's accuracy corrections **re-worded for Lite**: preserve the
no-leaderboard / no-prizes / 4-tier framing. No competitive language introduced.

## Testing (all must pass before any push)

1. **Frontend build**: `cd frontend && npm run build` (tsc + vite) — compiles clean.
2. **Unit tests**: `cd frontend && npx vitest run`; `pytest tests/` (25 files) from repo root.
3. **Invariant guard assertions** (grep-based, scripted):
   - `app/main.py` `LEVEL_THRESHOLDS` == 4 tiers Starter/Bronze/Silver/Gold @ 0/5000/7500/10000.
   - `frontend/src/lib/levels.ts` `LEVELS` == same 4 tiers.
   - No `/api/leaderboard` route in `app/main.py`.
   - No `Leaderboard.tsx`/`Rewards.tsx`/`EventPlay.tsx`/`HostConsole.tsx`/`EventLeaderboard.tsx`/`Federation.tsx` under `frontend/src/components/`.
   - `BrandLockup.tsx` still renders "Quest Lite".
   - `Page` type unchanged; `UserProfile` has no `weekly_points`/`monthly_points`.
4. **Full deploy to `deep-test-1`** (burns DBUs — user approved):
   `./deploy.sh --catalog <deep_test catalog> --schema quest_lite --app-name databricks-quest-lite`,
   run the scoring pipeline, then curl `/api/profile` and `/api/missions` on the
   live app and confirm tiers render and `doc_url` is populated.
5. **Independent verification** (per user standing rule): after implementation,
   spawn ONE verifier agent on a different model (Sonnet/Haiku) to confirm the
   invariants held and each port is faithful, before reporting done.
6. Push to `origin` (`deepbasu123/databricks-quest-lite`) only after all green.

## Out of scope / explicitly excluded

Leaderboard (UI + `/api/leaderboard`), rewards/prizes, Event Mode & Federation UI,
upstream's 5-tier Bronze→Elite scheme, upstream's `DashboardV2`/`LevelHero`/
`AdminPanel` tier+leaderboard diffs, upstream's mission list/point-value changes,
and re-adding the `weekly_points`/`monthly_points`/`Page` type members.

## Rollback

All work on branch `sync/upstream-2026-07`; `main` untouched until tests pass.
The pre-existing uncommitted `app/app.yaml` change is unrelated and left alone.
If deploy misbehaves, the branch is discarded with no impact on `main` or the
deployed app (deploy targets the same app name, so a bad deploy would be rolled
back by redeploying `main`).
