# Quest Lite Upstream Sync Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Port the neutral, non-competitive improvements from upstream `databricks-solutions/databricks-quest` into `deepbasu123/databricks-quest-lite` without reintroducing any competitive machinery, then test (build + unit + full deploy) before pushing.

**Architecture:** Content-level port on branch `sync/upstream-2026-07` (histories are unrelated — no merge/cherry-pick). Four independent commits: scoring sweeps + dead-mission removal, governance files, per-mission doc links, doc-accuracy re-wording. Each is independently testable.

**Tech Stack:** Python (FastAPI `app/main.py`, Databricks notebook `scoring_pipeline.py`), React/TypeScript/Vite frontend, pytest + vitest, Databricks CLI deploy.

## Global Constraints

- **4-tier scheme only:** `Starter`/`Bronze`/`Silver`/`Gold` at `0`/`5000`/`7500`/`10000` — in `app/main.py` `LEVEL_THRESHOLDS` and `frontend/src/lib/levels.ts` `LEVELS`. Never introduce Platinum/Elite or upstream's 0/300/800/2000/5000 thresholds.
- **No leaderboard:** no `/api/leaderboard` route; no `Leaderboard.tsx`; no rank/mini-leaderboard UI.
- **No prizes/rewards:** no `Rewards.tsx`, no swag/raffle/prize framing.
- **No competitive Event/Federation UI:** no `EventPlay.tsx`/`HostConsole.tsx`/`EventLeaderboard.tsx`/`Federation.tsx`. (Dormant Event backend endpoints already in Lite `main.py` stay as-is.)
- **Branding:** "Quest Lite" everywhere (`BrandLockup.tsx` renders "Quest Lite").
- **Saturday weekly reset** stays (Lite commit `d117f38`).
- **Type omissions stay:** `UserProfile` has no `weekly_points`/`monthly_points`; `Page = 'dashboard' | 'missions' | 'admin'`.
- **Branch discipline:** all work on `sync/upstream-2026-07`; `main` untouched until all tests green. Leave the pre-existing uncommitted `app/app.yaml` change alone.
- **Commit trailer:** end every commit message with `Co-authored-by: Isaac`.

---

### Task 1: Port the tiering sweep (keep all 44 missions)

**CORRECTION (supersedes earlier drafts):** Verified via AST that Lite has **44
earnable missions** (not 50 — that number wrongly summed the separate 6-entry
`BADGE_DEFINITIONS`). The 6 DBU/automation missions (`dbu_100`, `dbu_1k`,
`dbu_10k`, `dbu_100k`, `job_runner`, `dlt_operator`) are **actively scored** in
the notebook (MERGE loops ~lines 1227-1294) and are earnable — NOT dead.
`consumption_king` is a **badge**, not a mission. **User decision: keep all 44
missions.** Therefore this task does NOT remove any mission and does NOT add the
retired-mission sweep (nothing to retire). It ports ONLY the tiering sweep
(`data_explorer`/`power_analyst` dedupe), which is a genuine correctness fix for
missions Lite scores at notebook lines 439 and 1060.

**Files:**
- Modify: `notebooks/scoring_pipeline.py` — insert ONE sweep block after the service-principal sweep (`print("Service-principal sweep complete …")` ~line 1482), before `## Step 5: Compute Product Breadth` (~line 1487).
- Test: new assertion in `tests/test_core_loop.py` (mission-count guard), plus existing `tests/test_scoring_idempotency.py`.

**Interfaces:**
- Consumes: Lite's `tbl(name)` helper (defined `notebooks/scoring_pipeline.py:26`), tables `mission_completions` and `user_points_fact`; columns `period_start` (DATE) and `event_timestamp` (TIMESTAMP) — both verified present.
- Produces: no signature change. `MISSION_DEFINITIONS` stays at 44 entries.

- [ ] **Step 1: Write a guard test** — assert the 44 missions are intact and the 6 DBU ones are still present.

Add to `tests/test_core_loop.py`:

```python
def test_mission_set_intact():
    """Lite keeps all 44 earnable missions, including the 6 DBU/automation ones."""
    from app.main import MISSION_DEFINITIONS
    ids = {m["id"] for m in MISSION_DEFINITIONS}
    kept = {"job_runner", "dlt_operator", "dbu_1k", "dbu_10k", "dbu_100", "dbu_100k"}
    assert kept <= ids, f"DBU/automation missions must remain: missing {kept - ids}"
    assert len(MISSION_DEFINITIONS) == 44, f"expected 44 missions, got {len(MISSION_DEFINITIONS)}"
```

- [ ] **Step 2: Run test to verify it passes now (guard, not a red test)**

Run: `cd ~/databricks-quest-lite && python3 -m pytest tests/test_core_loop.py::test_mission_set_intact -v`
Expected: PASS immediately (this is a regression guard — it protects the mission set from accidental change by later tasks). Note: use `python3` (this machine has no `python` on PATH).

- [ ] **Step 3: Add the tiering sweep to the notebook**

Insert after the service-principal sweep (`print("Service-principal sweep complete …")` ~line 1482), before the `## Step 5: Compute Product Breadth` markdown cell. Use Lite's `tbl()` helper (already in scope):

```python
# COMMAND ----------

# MAGIC %md
# MAGIC ## Enforce Data Explorer / Power Analyst tiering
# MAGIC data_explorer (50-199 queries) and power_analyst (200+) are scored by
# MAGIC separate MERGEs. A user near 200 can trip both for the same week. Power
# MAGIC Analyst supersedes Data Explorer: delete any data_explorer completion that
# MAGIC shares a user+period with a power_analyst completion.

# COMMAND ----------

_de_dupe = spark.sql(f"""
  SELECT COUNT(*) AS c FROM {tbl('mission_completions')} de
  WHERE de.mission_id = 'data_explorer'
    AND EXISTS (
      SELECT 1 FROM {tbl('mission_completions')} pa
      WHERE pa.mission_id = 'power_analyst'
        AND pa.user_id = de.user_id AND pa.period_start = de.period_start
    )
""").first()["c"]
if _de_dupe:
    spark.sql(f"""
      DELETE FROM {tbl('mission_completions')}
      WHERE mission_id = 'data_explorer'
        AND EXISTS (
          SELECT 1 FROM {tbl('mission_completions')} pa
          WHERE pa.mission_id = 'power_analyst'
            AND pa.user_id = {tbl('mission_completions')}.user_id
            AND pa.period_start = {tbl('mission_completions')}.period_start
        )
    """)
    spark.sql(f"""
      DELETE FROM {tbl('user_points_fact')}
      WHERE mission_id = 'data_explorer'
        AND event_type = 'mission_completion'
        AND EXISTS (
          SELECT 1 FROM {tbl('mission_completions')} pa
          WHERE pa.mission_id = 'power_analyst'
            AND pa.user_id = {tbl('user_points_fact')}.user_id
            AND pa.period_start = DATE_TRUNC('WEEK', {tbl('user_points_fact')}.event_timestamp)
        )
    """)
    print(f"Tiering sweep: removed {_de_dupe} data_explorer rows superseded by power_analyst.")
else:
    print("Tiering sweep: no data_explorer/power_analyst overlaps.")
```

- [ ] **Step 4: Verify notebook parses (Python syntax check)**

Run: `cd ~/databricks-quest-lite && python3 -c "import ast; ast.parse(open('notebooks/scoring_pipeline.py').read()); print('OK')"`
Expected: `OK`.

- [ ] **Step 5: Run the existing scoring/idempotency tests**

Run: `cd ~/databricks-quest-lite && python3 -m pytest tests/test_scoring_idempotency.py tests/test_core_loop.py -v`
Expected: PASS.

- [ ] **Step 6: Commit** (use a message file; do NOT use `-n`/`--no-verify`)

```bash
cd ~/databricks-quest-lite
git add notebooks/scoring_pipeline.py tests/test_core_loop.py
git commit -F - <<'MSG'
scoring: port Data Explorer / Power Analyst tiering sweep

Keeps all 44 Lite missions. Adds only the tiering sweep (dedupe
data_explorer rows superseded by power_analyst for the same user+week).
No retired-mission sweep — Lite intentionally keeps its DBU/automation
missions, so there is nothing to retire.

Co-authored-by: Isaac
MSG
```

**Note:** Task 2 (governance files) is already complete — committed `293902e` in a
background run. Skip it during execution.

---

### Task 2: Add governance files (adapted to the fork) — ✅ DONE (commit 293902e)

**Files:**
- Create: `LICENSE.md`, `NOTICE.md`, `SECURITY.md`, `CODEOWNERS.txt`

**Interfaces:**
- Consumes: upstream file contents (via `git show upstream/main:<file>`).
- Produces: four top-level governance files. `CODEOWNERS.txt` owner = `@deepbasu123`.

- [ ] **Step 1: Copy the three verbatim-safe files from upstream**

```bash
cd ~/databricks-quest-lite
git show upstream/main:LICENSE.md  > LICENSE.md
git show upstream/main:NOTICE.md   > NOTICE.md
git show upstream/main:SECURITY.md > SECURITY.md
```

- [ ] **Step 2: Inspect them for upstream-repo/team references to re-point**

Run: `grep -nE "databricks-solutions|@databricks|CODEOWNERS" LICENSE.md NOTICE.md SECURITY.md`
For any line naming the upstream repo/team in a way that implies ownership (e.g. a security-contact or repo URL), edit it to reference `deepbasu123/databricks-quest-lite`. Leave license/copyright text itself intact (do not alter the Databricks license grant).

- [ ] **Step 3: Create `CODEOWNERS.txt` pointing at the fork owner**

```
# Code owners for databricks-quest-lite
* @deepbasu123
```

- [ ] **Step 4: Verify the four files exist and are non-empty**

Run: `cd ~/databricks-quest-lite && for f in LICENSE.md NOTICE.md SECURITY.md CODEOWNERS.txt; do test -s "$f" && echo "OK $f" || echo "MISSING $f"; done`
Expected: four `OK` lines.

- [ ] **Step 5: Commit**

```bash
cd ~/databricks-quest-lite
git add LICENSE.md NOTICE.md SECURITY.md CODEOWNERS.txt
git commit -m "docs: add LICENSE/NOTICE/SECURITY/CODEOWNERS (adapted to fork)

Co-authored-by: Isaac"
```

---

### Task 3: Port per-mission doc links (doc_url)

**Files:**
- Modify: `frontend/src/types.ts` (`Mission` interface; add after `completed_at?: string` at line 39)
- Modify: `app/main.py` (`MISSION_DEFINITIONS`) — add `doc_url` to all **44** missions
- Modify: `frontend/src/components/quest/MissionDrawer.tsx` (line 70 label, line 99 href)
- Test: `tests/test_player_reads.py` (existing) + new assertion in `tests/test_core_loop.py`

**Interfaces:**
- Consumes: `MISSION_DEFINITIONS` (44 entries — unchanged by Task 1); upstream `doc_url` values (via `git show upstream/main:app/main.py`).
- Produces: every mission dict carries a `doc_url: str`; `Mission.doc_url?: string` in TS; MissionDrawer links to `mission.doc_url || 'https://docs.databricks.com'`.

**Coverage note:** 38 of Lite's 44 mission IDs exist in upstream and get upstream's verified `doc_url` verbatim. The 6 DBU/automation missions Lite keeps (`dbu_100`, `dbu_1k`, `dbu_10k`, `dbu_100k`, `job_runner`, `dlt_operator`) are not in upstream, so hand-pick a verified official Databricks docs URL for each (suggested, verify each resolves before use):
- `dbu_100` / `dbu_1k` / `dbu_10k` / `dbu_100k` → `f"{_DOCS}/admin/system-tables/billing"` (DBU/usage tracking)
- `job_runner` → `f"{_DOCS}/jobs/"`
- `dlt_operator` → `f"{_DOCS}/ldp/"`

- [ ] **Step 1: Write the failing test** — every mission has a doc_url.

Add to `tests/test_core_loop.py`:

```python
def test_every_mission_has_doc_url():
    from app.main import MISSION_DEFINITIONS
    missing = [m["id"] for m in MISSION_DEFINITIONS if not m.get("doc_url")]
    assert not missing, f"missions missing doc_url: {missing}"
    assert len(MISSION_DEFINITIONS) == 44, f"expected 44 missions, got {len(MISSION_DEFINITIONS)}"
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd ~/databricks-quest-lite && python3 -m pytest tests/test_core_loop.py::test_every_mission_has_doc_url -v`
Expected: FAIL — no missions have doc_url yet.

- [ ] **Step 3: Build the id→doc_url map from upstream and apply to Lite**

First confirm `_DOCS` (Lite does NOT currently define it — verified). Add this line at the top of the mission block in `app/main.py`, immediately before `MISSION_DEFINITIONS = [` (value copied verbatim from upstream `git show upstream/main:app/main.py | grep '_DOCS ='`):

```python
_DOCS = "https://docs.databricks.com/aws/en"
```

Extract upstream's id→doc_url map:

```bash
cd ~/databricks-quest-lite
git show upstream/main:app/main.py | grep -oE '"id": "[^"]+".*"doc_url": f?"[^"]+"' | sed -E 's/.*"id": "([^"]+)".*"doc_url": f?"([^"]+)".*/\1 => \2/'
```

For each of the 38 shared missions, append `, "doc_url": f"{_DOCS}/<path>"` using upstream's value for that `id`. For the 6 DBU/automation missions, use the hand-picked URLs from the Coverage note above. Match strictly by `id`; do NOT change any mission's name, points, category, or award_type.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd ~/databricks-quest-lite && python3 -m pytest tests/test_core_loop.py::test_every_mission_has_doc_url -v`
Expected: PASS.

- [ ] **Step 5: Add `doc_url` to the `Mission` TS interface**

In `frontend/src/types.ts`, inside `export interface Mission` (after `completed_at?: string` at line 39), add:

```typescript
  doc_url?: string
```

Do NOT re-add `weekly_points`/`monthly_points` to `UserProfile` or change the `Page` type — those upstream diffs are excluded by Global Constraints.

- [ ] **Step 6: Wire MissionDrawer to use `doc_url`**

In `frontend/src/components/quest/MissionDrawer.tsx`:
- Line 70: change `<Stat label="Points" value={` to `<Stat label="Reward" value={` (cosmetic parity).
- Line 99: change `href="https://docs.databricks.com"` to `href={mission.doc_url || 'https://docs.databricks.com'}`.

- [ ] **Step 7: Type-check the frontend**

Run: `cd ~/databricks-quest-lite/frontend && npx tsc --noEmit`
Expected: no errors.

- [ ] **Step 8: Run backend tests**

Run: `cd ~/databricks-quest-lite && python3 -m pytest tests/test_core_loop.py tests/test_player_reads.py -v`
Expected: PASS.

- [ ] **Step 9: Commit** (message file; no `-n`/`--no-verify`)

```bash
cd ~/databricks-quest-lite
git add app/main.py frontend/src/types.ts frontend/src/components/quest/MissionDrawer.tsx tests/test_core_loop.py
git commit -F - <<'MSG'
missions: add per-mission doc_url links, wire MissionDrawer to them

All 44 missions get a doc_url (38 from upstream verbatim, 6 hand-picked
for Lite's DBU/automation missions). MissionDrawer links to it with a
fallback to the generic docs page.

Co-authored-by: Isaac
MSG
```

---

### Task 4: Doc-accuracy re-wording

**Files:**
- Modify: `README.md` and any scoring doc under `docs/` that has an upstream accuracy fix.

**Interfaces:**
- Consumes: upstream README/doc accuracy corrections (`git show upstream/main:README.md`).
- Produces: Lite docs with corrections applied, Lite framing preserved.

- [ ] **Step 1: Diff Lite README against upstream to find accuracy fixes**

Run: `cd ~/databricks-quest-lite && git diff main upstream/main -- README.md | head -200`
Identify only *factual* corrections (mission counts, product names like Lakeflow, scoring mechanics). Ignore any leaderboard/prize/5-tier wording.

- [ ] **Step 2: Apply the accuracy corrections to Lite's README, preserving Lite framing**

Edit `README.md`: apply each factual correction, but keep all no-leaderboard / no-prizes / 4-tier (Starter/Bronze/Silver/Gold @ 0/5k/7.5k/10k) language. If the README states a mission count, it is **44** (all missions kept — none were removed). Only change wording that is factually wrong; do not invent numbers.

- [ ] **Step 3: Verify Lite invariants still present in README**

Run:
```bash
cd ~/databricks-quest-lite
grep -qi "No leaderboard" README.md && echo "OK no-leaderboard" || echo "MISSING"
grep -qE "Starter.*0|Gold.*10,?000" README.md && echo "OK 4-tier" || echo "CHECK tiers"
grep -qi "leaderboard\b" README.md && echo "WARN: leaderboard mentioned — confirm it's the 'No leaderboard' line" || echo "OK"
```
Expected: `OK no-leaderboard`, `OK 4-tier`.

- [ ] **Step 4: Commit**

```bash
cd ~/databricks-quest-lite
git add README.md docs/
git commit -F - <<'MSG'
docs: apply upstream accuracy fixes, keep Lite framing

Preserves no-leaderboard / no-prizes / 4-tier (Starter/Bronze/Silver/Gold
@ 0/5k/7.5k/10k) framing. 44 missions kept.

Co-authored-by: Isaac
MSG
```

---

### Task 5: Full test suite + build + invariant guards

**Files:** none modified (verification only). If a guard fails, fix the offending task's code and re-run.

- [ ] **Step 1: Frontend build (tsc + vite)**

Run: `cd ~/databricks-quest-lite/frontend && npm run build`
Expected: build completes, no TS errors, `dist/` produced.

- [ ] **Step 2: Frontend unit tests**

Run: `cd ~/databricks-quest-lite/frontend && npx vitest run`
Expected: PASS (or "no test files" — acceptable if the fork has none; note it).

- [ ] **Step 3: Full backend test suite**

Run: `cd ~/databricks-quest-lite && python3 -m pytest tests/ -q`
Expected: all PASS. Investigate any failure before proceeding.

- [ ] **Step 4: Run the scripted invariant guard**

Run this exact block; every line must print `OK`:

```bash
cd ~/databricks-quest-lite
python3 - <<'EOF'
import re, pathlib
main = pathlib.Path("app/main.py").read_text()
mainc = main.replace(" ", "")
levels = pathlib.Path("frontend/src/lib/levels.ts").read_text()
brand = pathlib.Path("frontend/src/components/brand/BrandLockup.tsx").read_text()
types = pathlib.Path("frontend/src/types.ts").read_text()
comp = pathlib.Path("frontend/src/components")

def check(name, cond): print(("OK   " if cond else "FAIL ") + name)

# Backend LEVEL_THRESHOLDS: compare against the whitespace-stripped source.
check("4-tier backend", all(f'("{n}",{v})' in mainc for n, v in [("Starter", 0), ("Bronze", 5000), ("Silver", 7500), ("Gold", 10000)]) and '"Elite"' not in main and '"Platinum"' not in main)
check("4-tier frontend", "'Starter'" in levels and "'Gold'" in levels and "5000" in levels and "10000" in levels and "Elite" not in levels and "Platinum" not in levels)
# Lite has NO leaderboard ROUTE. (The dormant Event Mode backend has an
# /api/events/{id}/leaderboard route — that is allowed and pre-existing; we only
# forbid the top-level personal /api/leaderboard route.)
check("no /api/leaderboard route", '@app.get("/api/leaderboard"' not in main)
check("no competitive components", not any((comp / f).exists() for f in ["Leaderboard.tsx","Rewards.tsx","EventPlay.tsx","HostConsole.tsx","EventLeaderboard.tsx","Federation.tsx"]))
check("brand says Quest Lite", "Quest Lite" in brand)
check("Page type is dashboard|missions|admin only", "export type Page = 'dashboard' | 'missions' | 'admin'" in types)
# NOTE: Lite's types.ts already contained weekly_points/monthly_points BEFORE this sync —
# they are NOT an upstream re-introduction, so we do NOT assert their absence (that would
# false-fail). The sync's only types.ts change is adding Mission.doc_url; confirm it's there.
check("Mission.doc_url present", "doc_url" in types)
EOF
```
Expected: seven `OK` lines. Any `FAIL` → fix and re-run from Step 1.

**Note on the competitive-components guard:** these components (`Leaderboard.tsx` etc.) were already absent from Lite before this sync — the guard confirms the sync didn't introduce them. That is the intended invariant.

- [ ] **Step 5: Commit any guard fixes (only if needed)**

```bash
cd ~/databricks-quest-lite
git add -A && git commit -m "fix: restore Lite invariant flagged by guard

Co-authored-by: Isaac"
```
(Skip if nothing changed.)

---

### Task 6: Full deploy to deep-test-1 + live verification

**Files:** none. Live deploy (burns DBUs — user approved).

**Interfaces:**
- Consumes: `deploy.sh` (defaults `APP_NAME=databricks-quest-lite`, deploys by name).
- Produces: deployed app + scored tables on `deep-test-1`; live endpoints returning data.

- [ ] **Step 1: Confirm auth + the target catalog**

Run: `databricks auth profiles | grep -i deep-test` and confirm `deep-test-1` is `YES` (valid). Determine the catalog Lite uses on this workspace:
```bash
databricks --profile deep-test-1 catalogs list 2>/dev/null | grep -iE "deep_test|quest" | head
```
Use the catalog that already holds the `quest_lite` schema if present; otherwise the standard `deep_test_1_catalog`. Record the chosen catalog as `<CATALOG>`.

- [ ] **Step 2: Deploy**

Run:
```bash
cd ~/databricks-quest-lite
./deploy.sh --catalog <CATALOG> --schema quest_lite --app-name databricks-quest-lite
```
Expected: script completes auth check, warehouse wiring, app deploy, scoring pipeline run, and SP-grant enforcement without hard-fail.

- [ ] **Step 3: Verify the app is running and endpoints return data**

Get the app URL from deploy output (or `databricks --profile deep-test-1 apps get databricks-quest-lite`). Then, authenticated in a browser (SSO) OR via the deploy script's own health check, confirm:
- `/api/health` → ok
- `/api/profile` → returns a profile with a `level` in {Starter,Bronze,Silver,Gold}
- `/api/missions` → returns 43 missions, each with a `doc_url`

- [ ] **Step 4: Confirm tiers render + no leaderboard in the live UI**

Load the app UI (web-devloop-tester or Chrome DevTools MCP). Confirm: dashboard shows the 4-tier progress, no leaderboard/rank card, MissionDrawer doc link opens the mission-specific page. Screenshot for the record.

- [ ] **Step 5: Record deploy result**

Note the deployment id and app URL. Do NOT push yet.

---

### Task 7: Independent verification, then push

- [ ] **Step 1: Spawn one verifier agent (different model)**

Dispatch a single verification subagent on Sonnet (or Haiku) with the diff `git diff main..sync/upstream-2026-07` and the spec. Charge it to confirm: (a) all Global Constraints invariants hold in the final tree, (b) each of the 4 ports is faithful to upstream and free of competitive machinery, (c) the 43-mission count and doc_url map are correct, (d) it can find nothing that regresses "lite". It should try to find what's wrong.

- [ ] **Step 2: Reconcile**

If the verifier flags anything, fix it on the branch, re-run Task 5 guards, and re-verify. Only proceed when the verifier agrees.

- [ ] **Step 3: Merge to main and push**

```bash
cd ~/databricks-quest-lite
git checkout main
git merge --no-ff sync/upstream-2026-07 -m "Sync Quest Lite with upstream neutral improvements (2026-07)

Co-authored-by: Isaac"
git push origin main
```

- [ ] **Step 4: Report**

Summarize what was ported, what was deliberately excluded, test results (build/unit/deploy), the verifier's verdict, and the live app URL.

---

## Self-Review Notes

- **Spec coverage:** Commit 1 (sweeps + dead-mission removal) → Task 1; governance → Task 2; doc_url → Task 3; doc accuracy → Task 4; testing (build/unit/guards/deploy) → Tasks 5-6; independent verification → Task 7. All spec sections covered.
- **Invariants:** enforced both by Global Constraints and the scripted guard in Task 5 Step 4.
- **Excluded upstream diffs** (`DashboardV2`/`LevelHero`/`AdminPanel`/`BrandLockup`, 5-tier, `weekly_points`/`Page`) are never touched by any task — confirmed against the "do NOT" notes in Tasks 3.
- **Type consistency:** `doc_url` used identically in `types.ts`, `MissionDrawer.tsx`, and `app/main.py`.
