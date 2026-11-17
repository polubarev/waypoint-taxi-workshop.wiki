# Backlog: for groups that finish early

Optional short tasks that try Bob features the tracks don't cover. Pick any. As in the tracks, you write your own prompts. Ask your facilitator before starting the stretch task.

- Anything that changes files (F3 and every C item) starts on a new branch from `main`: `git switch -c group-<n>-backlog-<id> main`. Before switching, `git status` must be clean (commit or `git restore .` first).
- F1 and F2 work on the branch of the task you just finished, so stay on it. F4, F6 and F7 change no files and can run on any branch. F5 needs the running app.
- Start a new Bob chat for each item.

## Bob features, no code changes (5–10 min each)

**F1 · Review your own work.** On the branch of the task you just finished, have Bob review everything that differs from `main`, including uncommitted changes, with a severity and a suggested fix for each finding, and no code changes. Then try Bob's built-in `/review` and compare. Discuss which findings are real.

**F2 · Commit message and description.** Have Bob write a commit message and a short pull-request description for the changes on your branch.

**F3 · Checkpoints.** Ask Bob for a small visible change, for example the footer text. Then undo it by restoring the Bob checkpoint from before that message.

**F4 · Up-to-date library documentation.** Have Bob use the Context7 tool to check whether the gateway configuration (`gateway/appsettings.json`, `gateway/Program.cs`) follows the current YARP documentation. Differences only, no code changes.

**F5 · Bob looks at the running app.** Needs the app running. Have Bob use its browser tool to sign in as `gisadmin`, open **Service zones**, take a screenshot and list usability problems on that screen. No code changes.

**F6 · What the tests cover.** In Ask mode, find out which booking status transitions the tests in `services/booking/Booking.Tests` cover, and which are missing.

**F7 · Bob in Hebrew.** Ask Bob, in Hebrew, to explain how sign-in and token refresh work in the Auth service, with a diagram.

## Small code changes (10–20 min each)

**C1 · Missing tests** (after F6). Add the missing unit tests for booking status transitions.
Check: the new tests pass, and no production code changed.

**C3 · Filter and sort.** In **My bookings**, the employee can filter by status and sort by date.
Check: it works in the app; `./scripts/test.sh web` passes.

**C4 · Your own Bob mode.** Create a custom Bob mode "Docs writer" for this project that can only edit Markdown files. Then use it to add a short "Run a single test" section to the README.
Check: the mode appears (reload the window if needed), and in that mode Bob refuses to edit a code file.

**C5 · A project rule.** Add a project rule that every final answer from Bob ends with a table of changed files and the tests that were run.
Check: start a new Bob chat, ask something small, and see that the answer ends with the table.

## Stretch (45–60 min, only with that much time left)

**Task 3 · Regional manager.** Ask your facilitator for the task.
