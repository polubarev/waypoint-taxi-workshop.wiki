# Waypoint workshop: IBM Bob developer day

Instructions for Wednesday 18 November 2026. Your group works with IBM Bob on Waypoint, a small taxi-booking application. Your facilitator tells you which track you start with.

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

Finished early? See the [Backlog](Backlog). Problems with your laptop? See [Setup and troubleshooting](Setup-and-troubleshooting).

## How every task works

1. **Start clean.** In the repository folder, in a bash shell (Git Bash or WSL on Windows):
   ```bash
   git switch -c group-<n>-task-<#> main
   ./scripts/reset.sh --yes
   ```
   Replace `<n>` with your group number and `<#>` with the task number, for example `group-2-task-6`. The reset deletes the demo data and restarts the app, so each task starts from the same state.
2. **Start a new Bob task.** Open the repository folder in Bob and start a fresh task. Don't continue the previous task's chat.
3. **Paste the prompt as it is.** Copy it from the track page. You decide everything else: which mode, what to ask next, in what order. The goal is that Bob does the work, not that you write the code.
4. **Check the result.** Run all tests, plus the check on the track page:
   ```bash
   ./scripts/test.sh all
   ```
5. **Hand in.** Commit your work to the branch, even if it is unfinished:
   ```bash
   git add -A
   git commit -m "Task <#>: <short summary>"
   ```
   Then export the Bob chat to a file named `group-<n>-task-<#>`. Save it **outside** the repository folder, so Bob doesn't read it in your next task. Fill in the evaluation form your facilitator gives you.

Please **don't push** branches or open pull requests.

## At the end of the day

Your facilitator collects the chat exports and evaluation forms. If asked for your branches, create one file with all of them:

```bash
git bundle create group-<n>.bundle --branches='group-*'
```

## Useful to know

- **The app** runs at <http://localhost:8080>.
- **Demo users:** `employee`, `employee-north`, `manager`, `manager-north`, `dispatcher`, `gisadmin`, `admin`. The password is `DEMO_PASSWORD` in your local `.env` file. Don't paste it into Bob.
- **Duplicate trips after a restart:** if you restart the app (`./scripts/up.sh`) within about 5 minutes of approving a trip, that trip may appear twice on the dispatcher's map. It is a known effect, not something you broke. Your facilitator will explain why.
- **Time per task:** target times are on each track page. If a task runs much longer, stop, write down where Bob got stuck, and move on.
