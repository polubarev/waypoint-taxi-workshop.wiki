# Track D: several agents

One task, about 65–75 minutes in total. Start as described on [Home](Home#how-every-task-works): a new branch, a reset and a new Bob chat. The task gives you the problem; you write your own prompts.

---

## Task 8 · Saved places, with several agents

**Target time:** about 65 minutes. **Branch:** `group-<n>-task-8`

**The problem.** Today the saved places on the booking screen are hard-coded and the same for every employee. Each employee should save their own places (home, office), stored on the server, and pick them when booking.

The repository already defines specialist Bob modes: Architect, Backend developer, GIS specialist, Test engineer and Reviewer, plus Orchestrator to coordinate them. Whether and how you use them is up to you.

**Done means:**
- An employee can save a place, see it after a page refresh, and book a trip from it.
- Other employees don't see it.
- A browser test saves a place by clicking the map.
- `./scripts/test.sh all`, `./scripts/test.sh api` and `./scripts/test.sh browser` pass. A green `all` alone is not enough: it skips the API and browser tests.

**We evaluate:**
- **Several agents:** the work is done in Bob by several agents in different roles, for example architect, developer, GIS specialist, tester and reviewer. You decide how to set them up and split the work.
- **Hand-off notes:** a short note at every change of role.
- **Review loop:** the reviewer's findings go back to the right role, the ones worth fixing are fixed, and a second review follows.

**How to check** (in addition to `./scripts/test.sh all`, `api` and `browser`, see [[Home]] step 4):
- In the chat: see who did what, how work passed between roles, and that the reviewer's findings were fixed.
- As `employee`, save "Home" and book a trip from it.
- After a page refresh "Home" is still there.
- Sign in as `employee-north`: they don't see "Home".

**After this task:** Export the Bob chat and upload it in the [per-task run report form](https://docs.google.com/forms/d/e/1FAIpQLSdlXwAqgPshocqVW1KgY5jL_yWjcM5lgSaTT_Nusl4ARtYwIA/viewform). Name it `group-<n>-<name>-task-<#>.md` and save it outside the repository. See [export and upload steps](Home#how-every-task-works).

---

## Recommended prompts

**Only when your facilitator says so.** If your group is stuck, your facilitator may point you to the recommended prompt for your task:

- [Task 8](Recommended-prompts#task-8)
