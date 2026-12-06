# Set up the bot team in Grok Bot

This guide recreates the prototype: a coordinator, Trip Planner, Stay Scout, and up to three Fare Scouts that share one state file. It takes one bot per prompt in [prompts/](../prompts).

## Before you start

You need:

- A Grok Bot account.
- One trip to plan, with rough dates and a budget.
- A folder path that every bot can read and write. In my setup, all bots work on the same bot computer, so a plain path such as `~/travel/STATE.md` works. This guide calls it `STATE_PATH`.

## 1. Create the state file

1. Ask any bot to create the folder for `STATE_PATH`.
2. Ask the bot to copy the contents of [state/STATE.template.md](../state/STATE.template.md) into `STATE_PATH`.
3. Fill in the placeholders yourself, or give the bot the facts and ask it to fill them in.

Leave a value as `TBD` when you do not know it yet. Do not put passwords, card details, passport numbers, or booking reference numbers in the file.

The result should look like [examples/STATE.example.md](../examples/STATE.example.md).

## 2. Turn on git history

Ask a bot to run these commands in the folder that holds the state file:

```bash
git init
git add STATE.md
git commit -m "Initial state"
```

Do not add a remote. The history stays on the bot computer.

To undo a bad overwrite, ask a bot to run `git log --oneline -- STATE.md`, pick the last good commit, and run `git checkout <commit> -- STATE.md`.

## 3. Create the bots

Create one new bot for each file in `prompts/`:

| Bot name | Prompt |
| --- | --- |
| Coordinator | [prompts/coordinator.md](../prompts/coordinator.md) |
| Trip Planner | [prompts/trip-planner.md](../prompts/trip-planner.md) |
| Stay Scout | [prompts/stay-scout.md](../prompts/stay-scout.md) |
| Fare Scout | [prompts/fare-scout.md](../prompts/fare-scout.md) |

For each bot:

1. Create a new bot and give it the name from the table.
2. Open the bot's info pane by clicking its name in the chat header. Cmd+Shift+I also opens it.
3. Click the gear beside the **X** in the pane's header to open the bot's settings.
4. Paste the text under the `Prompt` heading of the prompt file into the description field.
5. Replace every `{{PLACEHOLDER}}` in the pasted text. The table at the end of this guide lists them.

If you want parallel flight searches, create **Fare Scout 2** and **Fare Scout 3** from the same prompt. Add one line at the top of each description that names the trip that copy owns. The copies do not share their watch lists.

If you already have a primary bot, you can paste the coordinator prompt into its description instead of creating a new bot.

## 4. Set up the morning rundown

Ask the coordinator in chat to create a daily routine at the time you want, for example 8:00 in your time zone. Tell it what the routine does:

> Every morning, read STATE_PATH, check the specialist bots for anything new overnight, and post one short summary: what changed and what needs a decision today. Skip any part with nothing new.

The coordinator's info pane lists its routines.

## 5. Run the first task

1. Ask the coordinator for a route. It should hand the task to Trip Planner.
2. Confirm a route in that chat. Trip Planner should overwrite the route in `STATE_PATH`.
3. Ask Stay Scout for hotels on the first leg. It should start from the confirmed dates without asking you again.
4. Ask a bot to run `git diff STATE.md`, then commit the change.

If Stay Scout asks you for dates you already confirmed, check that its description contains the correct `STATE_PATH`.

## Placeholders

| Placeholder | Meaning | Example |
| --- | --- | --- |
| `{{STATE_PATH}}` | Full path to the state file | `~/travel/STATE.md` |
| `{{CURRENCY}}` | Currency for every price | `EUR` |
| `{{TIME_ZONE}}` | Your time zone | `Europe/Lisbon` |
| `{{BOOKING_SITE}}` | Hotel booking site that Stay Scout searches | `Agoda` |
| `{{PREFERRED_AIRLINE}}` | Airline whose own site Fare Scout checks first | `TAP Air Portugal` |
| `{{MORNING_TIME}}` | Time of the daily post | `08:00` |
| `{{EXTRA_TIMES}}` | Later check times, used only when something changed | `16:00 and 20:00` |
| `{{MIN_DROP}}` | Smallest price drop worth an alert, in your currency | `20` |
