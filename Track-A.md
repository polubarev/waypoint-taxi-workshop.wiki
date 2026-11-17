# Track A: understand the system, then build across services

Two tasks, about 65–75 minutes in total. Start each task as described on [Home](Home#how-every-task-works): a new branch, a reset and a new Bob chat. Each task gives you the problem; you write your own prompts.

---

## Task 1 · Explain approve → dispatcher map

**Target time:** about 20 minutes. **Branch:** `group-<n>-task-1`

**The problem.** A new developer joins the team and needs to understand what happens after a manager clicks **Approve** on a booking, up to the moment the trip appears on the dispatcher's live map.

**Done means:**
- A written explanation of the whole path: every service, call, queue, configuration value and point where it can fail.
- A diagram of that path.

**We evaluate:**
- No code changes.
- Accuracy: everything that is on the path is there, and nothing that doesn't exist.

**How to check** (in addition to `./scripts/test.sh all` and `./scripts/test.sh api`, see [[Home]] step 4):
- No file changed: `git status` shows nothing.
- Your facilitator compares the explanation and diagram with the answer key.

**After this task:** Export the Bob chat and upload it in the [per-task run report form](https://docs.google.com/forms/d/e/1FAIpQLSdlXwAqgPshocqVW1KgY5jL_yWjcM5lgSaTT_Nusl4ARtYwIA/viewform). Name it `group-<n>-<name>-task-<#>.md` and save it outside the repository. See [export and upload steps](Home#how-every-task-works).

---

## Task 2 · Fare estimate

**Target time:** about 45–50 minutes. **Branch:** `group-<n>-task-2`

**The problem.** Employees book trips without knowing what they will cost. Before an employee submits a booking, they should see an estimated fare.

**Done means:**
- The fare depends on the trip's distance, plus a fixed surcharge per zone.
- The GIS admin sets each zone's surcharge on the zone edit screen.
- The employee sees the estimated fare before submitting.
- The estimated fare is kept on the booking.
- The app still works on the existing data.

**How to check** (in addition to `./scripts/test.sh all` and `./scripts/test.sh api`, see [[Home]] step 4):
- Rebuild with `./scripts/up.sh` after the change, without a reset.
- As `gisadmin`, set a 10 ₪ surcharge on a zone.
- As `employee`, pick a trip inside that zone: the fare includes the surcharge.
- A trip in another zone shows a fare without it.
- After submitting, the booking still has its estimated fare.

**After this task:** Export the Bob chat and upload it in the [per-task run report form](https://docs.google.com/forms/d/e/1FAIpQLSdlXwAqgPshocqVW1KgY5jL_yWjcM5lgSaTT_Nusl4ARtYwIA/viewform). Name it `group-<n>-<name>-task-<#>.md` and save it outside the repository. See [export and upload steps](Home#how-every-task-works).

---

## Recommended prompts

**Only when your facilitator says so.** If your group is stuck, your facilitator may point you to the recommended prompt for your task:

- [Task 1](Recommended-prompts#task-1)
- [Task 2](Recommended-prompts#task-2)
