# Setup and troubleshooting

## Before the day

1. Clone the repository: `git clone https://github.com/polubarev/waypoint-taxi-workshop.git`
2. Open the folder in IBM Bob and check that the Architect and Reviewer modes appear.
3. From the repository folder, run `./scripts/up.sh`. The first run builds the containers and can take 15–30 minutes. Then open <http://localhost:8080> and sign in as `employee`. The password is `DEMO_PASSWORD` in `.env`.
4. Run `./scripts/test.sh booking` to confirm the tests work.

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

**Windows.** The scripts are bash scripts. Run them from Git Bash or WSL, not PowerShell.

**Docker instead of Podman.** Run `export TAXI_CONTAINER_ENGINE=docker` in your shell before the scripts, and use the same setting for every command.

**The app doesn't start, or shows old data.** Run `./scripts/reset.sh --yes`. It deletes the demo data and starts everything fresh.

**A trip appears twice on the map.** If the app was restarted within about 5 minutes of an approval, that trip can appear twice. It is a known effect; your facilitator will explain it.

**Bob keeps asking for approval of every command.** Ask your facilitator to check your Bob approval settings.

Still stuck after a few minutes? Ask your facilitator. Each group also has a fully set-up laptop you can use.
