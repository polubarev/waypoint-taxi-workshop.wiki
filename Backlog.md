# Backlog: for groups that finish early

Optional short tasks that try Bob features the tracks don't cover. Pick any. Ask your facilitator before starting the stretch task.

- For code items, start on a new branch: `git switch -c group-<n>-backlog-<id> main`.
- Start a new Bob task for each item.

## Bob features, no code changes (5–10 min each)

**F1 · Review your own work.** Run it on the branch of the task you just finished, then discuss which findings are real.
```text
Review the changes I made in this task: everything that differs from main, including uncommitted changes. For each finding give a severity and a suggested fix. Don't change any code.
```
Then try Bob's built-in `/review` and compare.

**F2 · Commit message and description**
```text
Write a commit message and a short pull-request description for the changes on this branch.
```

**F3 · Checkpoints.** Ask for a small visible change, then undo it by restoring the Bob checkpoint from before that message.
```text
Change the footer text to "Rehearsal build".
```

**F4 · Up-to-date library documentation (Context7)**
```text
Using Context7, check whether the gateway configuration in gateway/appsettings.json and gateway/Program.cs follows the current YARP documentation. List differences only; don't change code.
```

**F5 · Bob looks at the running app (browser tool).** Needs the app running.
```text
Use the browser tool to sign in as gisadmin, open Service zones, take a screenshot, and list usability problems on that screen. Don't change code.
```

**F6 · What the tests cover.** In Ask mode:
```text
Which booking status transitions do the tests in services/booking/Booking.Tests cover, and which are missing?
```

**F7 · Bob in Hebrew**
```text
הסבר בעברית איך עובדים ההתחברות ורענון הטוקן בשירות ה-Auth, עם תרשים.
```

## Small code changes (10–20 min each)

**C1 · Missing tests** (after F6)
```text
Add the missing unit tests for booking status transitions.
```
Check: the new tests pass, and no production code changed.

**C2 · Accessibility**
```text
Improve accessibility of the sign-in screen and the side navigation: labels, focus order, visible focus, screen-reader names. Keep all tests green.
```
Check: tab through the screen; `./scripts/test.sh browser` passes.

**C3 · Filter and sort**
```text
In My bookings, let the employee filter by status and sort by date.
```
Check: it works in the app; `./scripts/test.sh web` passes.

**C4 · Your own Bob mode**
```text
Create a custom Bob mode "Docs writer" for this project that can only edit Markdown files. Then switch to it and add a short "Run a single test" section to the README.
```
Check: the mode appears (reload the window if needed), and in that mode Bob refuses to edit a code file.

**C5 · A project rule**
```text
Add a project rule that every final answer ends with a table of changed files and the tests that were run.
```
Then start a new Bob task and ask something small. Check: the answer ends with the table.

## Stretch (45–60 min, only with that much time left)

**Task 3 · Regional manager.** Ask your facilitator for the task text.
