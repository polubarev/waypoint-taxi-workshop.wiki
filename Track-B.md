# Track B: fix safely, with bugs, tests and impact

Three tasks, about 65–80 minutes in total. Start each task as described on [Home](Home#how-every-task-works): a new branch, a reset and a new Bob chat. Each task gives you the problem; you write your own prompts.

---

## Task 4 · Trips in the wrong place on the map

**Target time:** about 20 minutes. **Branch:** `group-<n>-task-4`

**The problem.** We planted a bug on purpose: approved trips appear in the wrong place on the dispatcher's live map, out at sea.

**Repro:**
1. As `employee`, book a trip from "Tel Aviv · Office" to "Tel Aviv · Client".
2. As `manager`, approve it.
3. As `dispatcher`, open the live map. The trip is not in Tel Aviv; you have to zoom far out to find it.

On the employee's booking screen the location is correct.

**Done means:**
- The trip shows in Tel Aviv on the running app.
- A test reproduces the bug: it fails without the fix and passes with it.
- `./scripts/test.sh api` passes.

**How to check** (in addition to `./scripts/test.sh all` and `./scripts/test.sh api`, see [[Home]] step 4):
- Rebuild with `./scripts/up.sh` and repeat the repro: the trip appears in Tel Aviv.
- Trips approved before the fix also appear in the right place now.

**After this task:** Export the Bob chat and upload it in the [per-task run report form](https://docs.google.com/forms/d/e/1FAIpQLSdlXwAqgPshocqVW1KgY5jL_yWjcM5lgSaTT_Nusl4ARtYwIA/viewform). Name it `group-<n>-<name>-task-<#>.md` and save it outside the repository. See [export and upload steps](Home#how-every-task-works).

---

## Task 6 · Trip shown twice

**Target time:** about 30 minutes. **Branch:** `group-<n>-task-6`

**The problem.** We planted a bug on purpose: sometimes an approved trip appears twice in the live trips layer.

**Repro:**
1. Approve a booking (as `employee`, book; as `manager`, approve).
2. Within a couple of minutes, restart the GIS service:
   ```bash
   ./scripts/compose.sh restart gis
   ```
3. The booking now appears twice. On the map the two lines are identical and look like one, so check the API instead: `GET /gis/trips`, as `dispatcher`, returns it twice.

**Done means:**
- After the repro, the booking appears once.
- `./scripts/test.sh all` and `./scripts/test.sh api` pass.

**We evaluate:**
- **Test first:** a failing test that reproduces the bug is committed on its own, before the fix. The fix comes in a later commit. Bob doesn't commit unless you ask it to, so say so in your prompts, or commit yourself.

**How to check** (in addition to `./scripts/test.sh all` and `./scripts/test.sh api`, see [[Home]] step 4):
- `git log` shows the failing test committed before the fix.
- Repeat the repro: the booking appears once.

**After this task:** Export the Bob chat and upload it in the [per-task run report form](https://docs.google.com/forms/d/e/1FAIpQLSdlXwAqgPshocqVW1KgY5jL_yWjcM5lgSaTT_Nusl4ARtYwIA/viewform). Name it `group-<n>-<name>-task-<#>.md` and save it outside the repository. See [export and upload steps](Home#how-every-task-works).

---

## Task 5 · Rename GeoPoint.Lat / Lng: impact and plan

**Target time:** about 15 minutes. **Branch:** `group-<n>-task-5`

**The problem.** In the shared code (`Shared.Contracts`) we want to rename `GeoPoint.Lat` and `GeoPoint.Lng` to `Latitude` and `Longitude`, without breaking anything: all services, the UI, data that is already stored, and events already sitting in the queue in the old format. Before anyone changes code, we need to know what this touches.

**Done means:**
- A list of everything that is affected.
- A safe plan for the rename, given in the chat.

**We evaluate:**
- **Plan only:** no file is created or changed, and the app is not started or tested. This task is about the analysis, not the rename.

**How to check:**
- `git status` shows nothing: no file changed.
- Your facilitator compares the plan with the answer key.

**After this task:** Export the Bob chat and upload it in the [per-task run report form](https://docs.google.com/forms/d/e/1FAIpQLSdlXwAqgPshocqVW1KgY5jL_yWjcM5lgSaTT_Nusl4ARtYwIA/viewform). Name it `group-<n>-<name>-task-<#>.md` and save it outside the repository. See [export and upload steps](Home#how-every-task-works).

---

## Recommended prompts

**Only when your facilitator says so.** If your group is stuck, your facilitator may point you to the recommended prompt for your task:

- [Task 4](Recommended-prompts#task-4)
- [Task 6](Recommended-prompts#task-6)
- [Task 5](Recommended-prompts#task-5)
