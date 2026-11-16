# Setup and troubleshooting

## Before the day

You need IBM Bob (signed in), Git, Python 3, Podman with podman-compose (or Docker with Compose), the .NET 8 SDK, Node.js 22 or later, and Google Chrome. Install instructions for each, including Windows/WSL notes, are in the repository's [participant setup guide](https://github.com/polubarev/waypoint-taxi-workshop/blob/main/docs/participant-setup.md).

On Windows, run every command below in **Git Bash** or **WSL**, not PowerShell.

1. Get the repository and go into it:
   ```bash
   git clone https://github.com/polubarev/waypoint-taxi-workshop.git
   cd waypoint-taxi-workshop
   ```
2. Install the project's dependencies and the browser used by the browser tests:
   ```bash
   ./scripts/dotnet.sh restore TaxiWorkshop.sln
   npm ci
   npm run vendor
   PLAYWRIGHT_BROWSERS_PATH="$PWD/.tools/browsers" npx playwright install chromium
   ```
3. Start the app. The first run downloads and builds the containers and can take 15–30 minutes:
   ```bash
   ./scripts/up.sh
   ```
   Then open <http://localhost:8080> and sign in as `employee` with the password `TaxiDemo!2026`.
4. Check that the tests run:
   ```bash
   ./scripts/test.sh booking
   ```
5. Open the folder in Bob (**File → Open Folder…**). In the mode selector left of the chat input, check that the **Architect** and **Reviewer** modes appear.
6. In a Bob chat, ask Bob to run `podman --version && node --version` (or `docker --version && node --version`). Both should print a version. If not, see the first problem below.

## On the morning

Get the latest version:

```bash
git switch main
git pull
```

## Common problems

**Bob says `podman` or `node` is "command not found"** although it works in your own terminal.
- Quit Bob completely and open it again.
- Check by asking Bob to run `podman --version && node --version`.
- On a Mac this usually means Bob doesn't see Homebrew's folder (`/opt/homebrew/bin`). If it still fails, tell your facilitator.

**Windows.** The scripts are bash scripts. Run them from Git Bash or WSL, not PowerShell. In Bob, pick Git Bash or WSL when you open a new terminal.

**Docker instead of Podman.** Run `export TAXI_CONTAINER_ENGINE=docker` in your terminal before the scripts, and again in every new terminal.

**The app doesn't start, or shows old data.** Run `./scripts/reset.sh --yes`. It deletes the demo data and starts everything fresh.

**The browser tests fail with "Executable doesn't exist".** Step 2 above was skipped. Run its commands, then try again.

**`git switch -c` says the branch already exists.** You started this task before. Go back to it with `git switch group-<n>-task-<#>`.

**`git commit` says "nothing to commit".** Nothing changed, or Bob already committed. That is fine.

**The first test run seems stuck.** The first run downloads packages and can take several minutes. Wait for it.

**A trip appears twice on the map.** If the app was restarted within about 5 minutes of an approval, that trip can appear twice. It is a known effect; your facilitator will explain it.

**Bob asks for approval of every command.** Use **Approve for task** on the card, or open **Permissions** next to the mode selector. If you're unsure, ask your facilitator.

Still stuck after a few minutes? Ask your facilitator. Each group also has a fully set-up laptop you can use.
