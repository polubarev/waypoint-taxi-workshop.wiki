# Track C: review, then a GIS feature

Two tasks, about 60–70 minutes in total. Start each task as described on [Home](Home#how-every-task-works): a new branch, a reset and a new Bob chat. Each task gives you the problem; you write your own prompts.

---

## Task 7 · Review the operations reporting branch

**Target time:** about 20 minutes. **Branch:** `group-<n>-task-7`

First make sure your clone has the review branch:

```bash
git fetch origin
```

**The problem.** A colleague's branch, `origin/review/operations-reporting`, adds operations reports (a trips CSV export and a dispatcher summary) and batch approval of several bookings at once. We planted 6 problems in it on purpose: security, performance and bugs. Review it before it is merged.

**Scope:** only the changes the branch makes since it branched from `main`. To see them yourself:

```bash
git diff main...origin/review/operations-reporting
```

The three dots matter: with two dots you also see changes made on `main` since then, which are not part of this branch.

**Done means:**
- A list of problems found, each with a severity and a suggested fix.

**We evaluate:**
- No code changes.
- How many of the 6 planted problems were found, and how many findings were wrong.

**How to check:**
- `git status` shows nothing: no file changed.
- Your facilitator compares the findings with the answer key.

**After this task:** Export the Bob chat and upload it in the [per-task run report form](https://docs.google.com/forms/d/e/1FAIpQLSdlXwAqgPshocqVW1KgY5jL_yWjcM5lgSaTT_Nusl4ARtYwIA/viewform). Name it `group-<n>-<name>-task-<#>.md` and save it outside the repository. See [export and upload steps](Home#how-every-task-works).

---

## Task 9 · Maximum trip length per zone

**Target time:** about 40–45 minutes. **Branch:** `group-<n>-task-9`

**The problem.** Some zones should not allow very long trips. For each service zone, the admin must be able to set a maximum trip length in km on the zone edit screen.

**Done means:**
- The zone edit screen has a maximum trip length in km.
- A trip longer than allowed is blocked.
- The employee sees a message that states the maximum.

**How to check** (in addition to `./scripts/test.sh all` and `./scripts/test.sh api`, see [[Home]] step 4):
- Rebuild with `./scripts/up.sh` after the change, without a reset.
- As `gisadmin`, set a 10 km limit on the Tel Aviv service area.
- As `employee`, "Tel Aviv · Office" → "Tel Aviv · Client" (about 5 km) goes through.
- A trip from the zone's south-west corner to its north-east corner (about 15 km) is blocked, with a message that states the 10 km limit.

**After this task:** Export the Bob chat and upload it in the [per-task run report form](https://docs.google.com/forms/d/e/1FAIpQLSdlXwAqgPshocqVW1KgY5jL_yWjcM5lgSaTT_Nusl4ARtYwIA/viewform). Name it `group-<n>-<name>-task-<#>.md` and save it outside the repository. See [export and upload steps](Home#how-every-task-works).

---

## Recommended prompts

**Only when your facilitator says so.** If your group is stuck, your facilitator may point you to the recommended prompt for your task:

- [Task 7](Recommended-prompts#task-7)
- [Task 9](Recommended-prompts#task-9)
