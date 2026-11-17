# Recommended prompts

**Open this page only when your facilitator tells you to.** We want to see how you describe each problem to Bob in your own words. These prompts are a fallback for a group that is stuck. If you use one, your facilitator notes it on your evaluation.

Paste the prompt into a **new** Bob chat on the same branch, or into your current chat if Bob is close.

---

## Track A

### Task 1

Explain approve → dispatcher map

```text
Without changing code, use Bob to understand and explain the whole path a booking takes from the moment a manager clicks Approve until the trip appears on the dispatcher's map: every service, call, queue, configuration value and failure point. Deliverable: a written explanation and a diagram.
```

### Task 2

Fare estimate

```text
Before an employee submits a booking, show them an estimated fare. The fare depends on the distance, plus a fixed surcharge that the GIS admin sets per zone on the zone edit screen. Keep the estimated fare on the booking.
```

---

## Track B

### Task 4

Trips in the wrong place on the map

```text
We planted a bug on purpose: approved trips appear in the wrong place on the dispatcher's live map, out at sea. Repro: as an employee, book from "Tel Aviv · Office" to "Tel Aviv · Client"; a manager approves. On the dispatcher's map the trip is not in Tel Aviv, and you have to zoom far out to find it. On the employee's booking screen the location is correct. Fix it and add a test that reproduces the bug. Done means the trip shows in Tel Aviv on the running app and ./scripts/test.sh api passes.
```

### Task 6

Trip shown twice

```text
We planted a bug on purpose: sometimes an approved trip appears twice in the live trips layer. Repro: approve a booking, then restart the GIS service within a couple of minutes with ./scripts/compose.sh restart gis. Run it from the same bash shell you use for the other repo scripts (on Windows: Git Bash or WSL, not PowerShell). After the restart the booking appears twice. On the map the two lines are identical and look like one, so the easiest check is the API: GET /gis/trips (as dispatcher) returns it twice. Condition: a failing test that reproduces the bug goes in first and is committed on its own, and only then the fix.
```

### Task 5

Rename GeoPoint.Lat / Lng: impact and plan

```text
In the shared code (Shared.Contracts) we want to rename GeoPoint.Lat and GeoPoint.Lng to Latitude and Longitude without breaking anything: all services, the UI, data that is already stored, and events already sitting in the queue in the old format. Don't change any code yet. List everything that is affected and propose a safe plan. Stop after the plan. Do not switch modes, do not create or edit any file, and do not start the stack or run tests. Give the plan in the chat.
```

---

## Track C

### Task 7

Review the operations reporting branch. Run `git fetch origin` first.

```text
We prepared a branch, origin/review/operations-reporting, that adds operations reports (a trips CSV export and a dispatcher summary) and batch approval of several bookings at once, with 6 problems planted on purpose (security, performance and bugs). Use Bob for a full code review of the changes on that branch, compared with where it branched from main (git diff main...origin/review/operations-reporting, with three dots). Give a severity and a suggested fix for each problem. No code changes.
```

### Task 9

Maximum trip length per zone

```text
For each service zone, the zone edit screen must let the admin set a maximum trip length in km. A trip longer than allowed is blocked, and the employee sees a message that states the maximum.
```

---

## Track D

### Task 8

Saved places, with several agents

```text
Today the saved places on the booking screen are hard-coded and the same for every employee. The feature: each employee saves their own places (home, office), stored on the server, and picks them when booking. Condition: the work is done in Bob with several agents in different roles, for example architect, developer, GIS specialist, tester and reviewer. You decide how to set them up and split the work. Write a short hand-off note at every role change. The browser test must save a place by clicking the map.
```

When the reviewer has given its verdict:

```text
Send the Reviewer's findings back to the right role, fix the ones worth fixing, and run a second review.
```
