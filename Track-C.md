# Track C: review, then a GIS feature

Two tasks, about 60–70 minutes in total. Start each task as described on [Home](Home#how-every-task-works): a new branch, a reset and a new Bob task.

---

## Task 7 · Review the operations reporting branch

**Target time:** about 20 minutes. **Branch:** `group-<n>-task-7`

First make sure your clone has the review branch:

```bash
git fetch origin
```

**Prompt:**

```text
We prepared a branch, origin/review/operations-reporting, that adds operations reports (a trips CSV export and a dispatcher summary) and batch approval of several bookings at once, with 6 problems planted on purpose (security, performance and bugs). Use Bob for a full code review of the changes on that branch, compared with where it branched from main (git diff main...origin/review/operations-reporting, with three dots). Give a severity and a suggested fix for each problem. No code changes.
```

**How to check:**
- No file changed: `git status` shows nothing.
- Your facilitator compares the findings with the answer key. Count how many of the 6 Bob found, and how many of its comments were wrong.

---

## Task 9 · Maximum trip length per zone

**Target time:** about 40–45 minutes. **Branch:** `group-<n>-task-9`

**Prompt:**

```text
For each service zone, the zone edit screen must let the admin set a maximum trip length in km. A trip longer than allowed is blocked, and the employee sees a message that states the maximum.
```

Bob may ask which zone's limit applies to a trip. Read the options before you choose.

**How to check** (in addition to running all tests):
- Rebuild with `./scripts/up.sh` after the change, without a reset.
- As `gisadmin`, set a 10 km limit on the Tel Aviv service area.
- As `employee`, "Tel Aviv · Office" → "Tel Aviv · Client" (about 5 km) goes through.
- A trip from the zone's south-west corner to its north-east corner (about 15 km) is blocked, with a message that states the 10 km limit.
