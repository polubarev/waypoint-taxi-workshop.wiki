# Track D: several agents

One task with a second review pass, about 65–75 minutes in total. Start as described on [Home](Home#how-every-task-works): a new branch, a reset and a new Bob task.

---

## Task 8 · Saved places, with several agents

**Target time:** about 65 minutes. **Branch:** `group-<n>-task-8`

The repository already defines specialist Bob modes: Architect, Backend developer, GIS specialist, Test engineer and Reviewer, plus Orchestrator to coordinate them. Whether and how you use them is up to you.

**Prompt:**

```text
Today the saved places on the booking screen are hard-coded and the same for every employee. The feature: each employee saves their own places (home, office), stored on the server, and picks them when booking. Condition: the work is done in Bob with several agents in different roles, for example architect, developer, GIS specialist, tester and reviewer. You decide how to set them up and split the work. Write a short hand-off note at every role change. The browser test must save a place by clicking the map.
```

**Second pass**, when the Reviewer has given its verdict:

```text
Send the Reviewer's findings back to the right role, fix the ones worth fixing, and run a second review.
```

**How to check** (in addition to running all tests):
- In the chat: see who did what, how work passed between roles, and that the Reviewer's comments were fixed.
- As `employee`, save "Home" and book a trip from it.
- After a page refresh "Home" is still there.
- Sign in as `employee-north`: they don't see "Home".
