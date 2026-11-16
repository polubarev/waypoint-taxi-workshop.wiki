# Track A: understand the system, then build across services

Two tasks, about 65–75 minutes in total. Start each task as described on [Home](Home#how-every-task-works): a new branch, a reset and a new Bob task.

---

## Task 1 · Explain approve → dispatcher map

**Target time:** about 20 minutes. **Branch:** `group-<n>-task-1`

**Prompt:**

```text
Without changing code, use Bob to understand and explain the whole path a booking takes from the moment a manager clicks Approve until the trip appears on the dispatcher's map: every service, call, queue, configuration value and failure point. Deliverable: a written explanation and a diagram.
```

**How to check** (in addition to running all tests):
- No file changed: `git status` shows nothing.
- Your facilitator compares the explanation and diagram with the answer key. Every service, queue and setting in the key should be there, and no components that don't exist.

---

## Task 2 · Fare estimate

**Target time:** about 45–50 minutes. **Branch:** `group-<n>-task-2`

**Prompt:**

```text
Before an employee submits a booking, show them an estimated fare. The fare depends on the distance, plus a fixed surcharge that the GIS admin sets per zone on the zone edit screen.
```

Bob may ask you design questions, such as how the rate per kilometre is set or which zone's surcharge applies. Read the options before you choose.

**How to check** (in addition to running all tests):
- As `gisadmin`, set a 10 ₪ surcharge on a zone.
- As `employee`, pick a trip inside that zone: the fare includes the surcharge.
- A trip in another zone shows a fare without it.
- The app still works on the existing data. Rebuild with `./scripts/up.sh` after the change, without a reset.
