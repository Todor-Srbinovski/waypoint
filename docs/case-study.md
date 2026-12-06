# Case study: six Grok Bots planning a 74-night trip

Todor Srbinovski ([@0xGmbH](https://x.com/0xGmbH))

This is the prototype behind Waypoint. It explains how the bot team works, what it found, and what it does not do yet.

## The problem

I am planning a 74-night trip through Taiwan and Japan for two people. The decisions depend on each other:

- The route has to stay warm in winter and avoid Taiwan's Lunar New Year rush, when transport and hotels fill up.
- Some nights cost far more than others. New Year's Eve in Taipei is the clearest case.
- Flights come from several sources, in euros, from a home airport in North Macedonia.

One long chat could not hold all of this reliably. I also did not want any bot to book or pay for me.

## The bot team

Each bot has one job. They all run in Grok Bot.

| Bot | Job |
| --- | --- |
| Coordinator | Routes each task to the right bot. Posts a rundown at 8 AM that reads the state file. |
| Trip Planner | Route, pacing, neighborhoods, and day plans. Checks seasonal and holiday closures. |
| Stay Scout | Scans live hotel rates, tests date splits, and returns shortlists that follow my room rules. |
| Fare Scout 1, 2, 3 | Search flights. The copies exist so that searches for different trips can run in parallel. |

The diagram in [architecture.png](architecture.png) shows how they connect. Dashed boxes are planned parts that do not exist yet.

## How the bots share what they know

### One state file

`STATE.md` holds the facts every bot needs: travelers, home airport, currency, room rules, budget, confirmed dates, the working route, and open decisions. Each bot reads it at the start of a trip task. When I confirm a change, the bot overwrites that fact in place.

The file has no changelog. A changelog would grow with every edit, and every bot would pay to read it on every task. A rule at the top of the file forbids passwords, card details, and passport numbers.

The goal is that a decision made in one chat reaches the other bots without me repeating it.

A blank copy is in [state/STATE.template.md](../state/STATE.template.md). A filled-in example with fictional data is in [examples/STATE.example.md](../examples/STATE.example.md).

### Git as undo

The state folder is a local git repo with no remote. If a bot overwrites the file badly, `git checkout` restores the previous version.

The history has two commits so far: the first file, and the update after the first leg was settled. I have not needed a rollback yet, so I treat git as insurance, not as a feature that has already saved me.

### Corrections that stick

A correction typed in chat applies to that chat only. Each prompt tells the bot to write a lasting correction into its own instructions in the same turn. Two examples from my setup:

- Stay Scout's instructions now hold my room rules: one double, queen, or king bed, a private bathroom, a real window, and all-day access on multi-night stays. One motel is excluded for good because it made guests leave the room every day.
- The Fare Scout copies carry what the first Fare Scout learned: prices in euros, city names instead of airport codes, one line per option, cheapest first. They also verify an airline's price on the airline's own site before calling it live. That rule exists because a wrong price got through once.

## What keeps the bots safe

### Read-only by rule

Every travel bot has the same standing rule: never book, pay, hold, sign up, or contact anyone. Fare Scout's prompt adds a list of things it never does, including entering card details and creating accounts. Stay Scout must give a direct link for every hotel it names, including the ones it rejects, so that I can check each claim.

Because the bots cannot act, a wrong answer costs me a minute of checking.

### Quiet schedules

Grok Bot usage comes from a shared pool. The prompts keep scheduled work quiet:

- A scout posts in the morning and again only when something changed since the last post.
- Fare Scout sends nothing when prices did not move. It alerts on a new low that is at least about 5% or €20 below the previous low, and it never alerts on the same fare twice.
- The coordinator's rundown reads the short state file instead of chat history.

I also reviewed usage per bot with the coordinator and trimmed the schedule of the heaviest routine.

## What the bots found

Each point below is checked against the bots' own messages and the state file.

- **A working route.** Trip Planner built a 74-night route that stays warm and crosses from southern Taiwan to Okinawa before Taiwan's Lunar New Year rush. It then continues to Osaka, with Kyoto as day trips, and ends in Tokyo. The route is in the state file as the working plan. Some bases are still open decisions.
- **A flight date.** Trip Planner compared one-way nonstop fares from two Taiwanese cities to Okinawa across a ten-day window. The cheapest day was about €107 per person. Fares then rose by €70 to €170 overnight as the holiday rush began. That is one search on one day, on a budget airline with checked bags extra. I have not bought this flight.
- **A pricing analysis.** Stay Scout scanned live hotel rates across the holidays. New Year's Eve cost about 2 to 2.5 times a normal night, and prices dropped after the holiday weekend. In its scenarios, splitting the stay around the peak saved about €120 to €300 over one stay. After comparing, I chose a single stay. The analysis informed the decision. It is not money I saved.
- **One stay booked.** I booked the first 12 nights myself, with free cancellation. The state file records the stay, and the bots treat it as fixed.
- **Rules that live in instructions.** The room rules and the flight format are now part of the bots' own instructions, so every new chat starts with them.

## What this is not

- It does not book. That is a design choice.
- It does not prove that a bot found the lowest possible price. Prices come from live checks of booking sites, and I verify them before acting.
- It has been tested on one trip for one household.

## From prototype to product

| Part | Status |
| --- | --- |
| Route planning bot | Runs today |
| Hotel rate bot with date-split analysis | Runs today, one booking site |
| Flight search bots in parallel | Runs today, one trip per copy |
| Shared state file with git history | Runs today, one traveler |
| Read-only rules and corrections in instructions | Runs today |
| Morning rundown that reads the state file | Runs today |
| Questionnaire intake | Planned. Today the traveler describes the trip in chat. |
| One state file and bot team per traveler | Planned |
| Two or three complete plans per request | Planned. Today I combine the bots' answers myself. |
| Activities agent | Planned. Trip Planner suggests activities in conversation. |
| One combined plan document | Planned |

Open questions I do not have answers to yet:

- How to run one bot team per traveler without the cost growing with every new traveler.
- How much of the work can run without a person checking each step.
- How to keep prices live and checkable when there are many travelers.

There are no users, revenue, or traction to report.
