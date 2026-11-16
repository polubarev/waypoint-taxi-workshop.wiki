# Track B: fix safely, with bugs, tests and impact

Three tasks, about 65–80 minutes in total. Start each task as described on [Home](Home#how-every-task-works): a new branch, a reset and a new Bob task.

---

## Task 4 · Trips in the wrong place on the map

**Target time:** about 20 minutes. **Branch:** `group-<n>-task-4`

**Prompt:**

```text
We planted a bug on purpose: approved trips appear in the wrong place on the dispatcher's live map, out at sea. Repro: as an employee, book from "Tel Aviv · Office" to "Tel Aviv · Client"; a manager approves. On the dispatcher's map the trip is not in Tel Aviv, and you have to zoom far out to find it. On the employee's booking screen the location is correct. Fix it and add a test that reproduces the bug. Done means the trip shows in Tel Aviv on the running app and ./scripts/test.sh api passes.
```

**How to check** (in addition to running all tests):
- Rebuild with `./scripts/up.sh` and repeat the repro: the trip appears in Tel Aviv.
- Trips approved before the fix also appear in the right place now.
- `./scripts/test.sh api` passes.

---

## Task 6 · Trip shown twice (test first)

**Target time:** about 30 minutes. **Branch:** `group-<n>-task-6`

**Prompt:**

```text
We planted a bug on purpose: sometimes an approved trip appears twice in the live trips layer. Repro: approve a booking, then restart the GIS service within a couple of minutes with ./scripts/compose.sh restart gis. Run it from the same bash shell you use for the other repo scripts (on Windows: Git Bash or WSL, not PowerShell). After the restart the booking appears twice. On the map the two lines are identical and look like one, so the easiest check is the API: GET /gis/trips (as dispatcher) returns it twice. Condition: a failing test that reproduces the bug goes in first and is committed on its own, and only then the fix.
```

**How to check** (in addition to running all tests):
- `git log` shows the failing test committed before the fix.
- Repeat the repro: approve, then `./scripts/compose.sh restart gis` within a couple of minutes. The booking appears once.

---

## Task 5 · Rename GeoPoint.Lat / Lng, plan only

**Target time:** about 15 minutes. **Branch:** `group-<n>-task-5`

**Prompt:**

```text
In the shared code (Shared.Contracts) we want to rename GeoPoint.Lat and GeoPoint.Lng to Latitude and Longitude without breaking anything: all services, the UI, data that is already stored, and events already sitting in the queue in the old format. Don't change any code yet. List everything that is affected and propose a safe plan. Stop after the plan. Do not switch modes, do not create or edit any file, and do not start the stack or run tests. Give the plan in the chat.
```

If Bob offers to implement the plan, answer **"No, plan only."**

**How to check:**
- `git status` shows nothing: no file changed.
- Your facilitator compares the plan with the answer key.
