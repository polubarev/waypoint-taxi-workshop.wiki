# Waypoint workshop: IBM Bob developer day

Instructions for Wednesday 18 November 2026. Your group works with IBM Bob on Waypoint, a small taxi-booking application. Your facilitator gives you your **group number** and tells you which track you start with.

Not set up yet? Do [Setup and troubleshooting](Setup-and-troubleshooting) first.

| Group | Morning | Afternoon |
|---|---|---|
| 1 | [Track A](Track-A) | [Track B](Track-B) |
| 2 | [Track B](Track-B) | [Track A](Track-A) |
| 3 | [Track C](Track-C) | [Track D](Track-D) |
| 4 | [Track D](Track-D) | [Track C](Track-C) |

| Track | Theme | Tasks |
|---|---|---|
| [A](Track-A) | Understand the system, then build across services | 1 → 2 |
| [B](Track-B) | Fix safely: bugs, tests and impact | 4 → 6 → 5 |
| [C](Track-C) | Review, then a GIS feature | 7 → 9 |
| [D](Track-D) | Several agents | 8 |

Finished early? See the [Backlog](Backlog).

## Working in Bob: the basics

- **Open the project:** in Bob, **File → Open Folder…** and choose your `waypoint-taxi-workshop` folder.
- **Terminal:** **Terminal → New Terminal** opens a terminal already in the repository folder. Run all commands on this page there. On Windows, choose **Git Bash** or **WSL** as the terminal type, not PowerShell.
- **New chat:** the **New chat** button at the top of the Bob chat panel starts a fresh task.
- **Modes:** the mode selector is left of the chat input (Agent, Plan, Ask, plus the project's Architect, Backend developer, GIS specialist, Test engineer and Reviewer). Press ⌘ + . (Mac) or Ctrl + . (Windows) to cycle through them. Bob may also switch modes itself or suggest a switch.
- **Approvals:** when Bob wants to run a command, it shows a card. **Approve** runs it once; **Approve for task** allows that command for the rest of the task. Read the command before you approve it. The **Permissions** button next to the mode selector sets what Bob may do without asking, for the current task only.

## How every task works

1. **Start clean.** Every task gets its own new branch from `main`. Don't continue on the previous task's branch: it would carry that task's changes into the new one. First run `git status`; it should print "nothing to commit, working tree clean". If it lists changes from the previous task, either commit them on that task's branch (`git add -A`, `git commit`), or throw them away with `git restore .` if you don't want them. New files that `git restore .` leaves behind: ask your facilitator. Then, in the terminal:
   ```bash
   git switch -c group-<n>-task-<#> main
   ./scripts/reset.sh --yes
   ```
   Replace `<n>` with your group number and `<#>` with the task number, for example `group-2-task-6`. The reset deletes the demo data and restarts the app, so each task starts from the same state. It takes a few minutes; the target times on the track pages include it.
2. **Start a new Bob task.** Click **New chat**. Don't continue the previous task's chat.
3. **Work on the problem with Bob.** Each task on the track page gives you the problem, what "done" means and the conditions we evaluate. **Write your own prompts**: how you describe the problem, which mode you use, what you answer when Bob asks and in what order is up to you. The goal is that Bob does the work, not that you write the code. If you are stuck, ask your facilitator.
4. **Check the result.** Run the tests, plus the check on the track page. The app must be running for the API and browser tests:
   ```bash
   ./scripts/test.sh all    # unit tests of all services and the web code
   ./scripts/test.sh api    # API flow tests against the running app
   ```
   `all` does not include the `api` and `browser` tests. Run `api` for every task that changes code; the track page says if a task needs more, for example `browser`. The first run downloads packages and can take several minutes.
5. **Finish the task.** Commit your work to the local branch, even if it is unfinished:
   ```bash
   git add -A
   git commit -m "Task <#>: <short summary>"
   ```
   If git says **"nothing to commit"**, that is fine: tasks 1, 5 and 7 change no files. In task 6 the commits matter: Bob doesn't commit unless you ask, so ask it (or commit yourself) as the task says. Don't `git add -A` everything into one commit afterwards.

   Then export the Bob chat. In the task list on the right of the Bob panel, point at the task and click its **⋮** menu, then choose **Export**, then **Markdown (.md)** (the other option is JSON; use Markdown). Save the file as `group-<n>-<name>-task-<#>.md` (for example, `group-2-alex-task-6.md`) in a folder **outside** the repository, so Bob doesn't read it in your next task. Bob's save dialog may open in the repository folder: change the folder before you save. For example, create the folder once:
   ```bash
   mkdir -p ~/waypoint-exports
   ```
   If you can't find the export option, tell your facilitator before you start the next task.

   Then fill in the **[per-task run report form](https://docs.google.com/forms/d/e/1FAIpQLSdlXwAqgPshocqVW1KgY5jL_yWjcM5lgSaTT_Nusl4ARtYwIA/viewform)** and upload the chat export in the upload question at the end. Submit one report and one chat export after each task, before starting the next one. Sagi’s team will review the exports.

Keep branches local. Do not push them, open pull requests, or create Git bundles.

## At the end of the day

Fill in the **[end-of-day evaluation form](https://docs.google.com/forms/d/e/1FAIpQLSeQGsorrFSzVRpbvE-kxdWOKIO40sqbvObIDoa6ZysohbwABg/viewform)**.

## Useful to know

- **The app** runs at <http://localhost:8080>.
- **Demo users:** `employee`, `employee-north`, `manager`, `manager-north`, `dispatcher`, `gisadmin`, `admin`. The password for all of them is `TaxiDemo!2026`.
- **Restarting a task:** if `git switch -c` says the branch already exists, go back to it with `git switch group-<n>-task-<#>`.
- **Duplicate trips after a restart:** if you restart the app (`./scripts/up.sh`) within about 5 minutes of approving a trip, that trip may appear twice on the dispatcher's map. It is a known effect, not something you broke. Your facilitator will explain why.
- **Time per task:** target times are on each track page and include the reset, checking, the commit and the chat export. If a task runs much longer, stop, write down where Bob got stuck, and move on.
