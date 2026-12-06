# Waypoint

Waypoint is a travel agency run by Grok Bots, in progress. This repo is the working prototype: six bots planning a real 74-night trip, and the prompts to copy them.

```mermaid
flowchart LR
    subgraph IN["Intake"]
        T(["Traveler asks<br/>in chat"])
        Q["Questionnaire<br/>(planned)"]:::planned
    end
    C["Coordinator<br/>routes tasks,<br/>8 AM rundown"]
    subgraph TEAM["Specialist bots"]
        TP["Trip Planner<br/>route and pacing"]
        SS["Stay Scout<br/>live hotel rates"]
        FS["3 Fare Scouts<br/>parallel flight search"]
        AA["Activities agent<br/>(planned)"]:::planned
    end
    S[("STATE.md<br/>shared state")]
    G[("Local git<br/>undo history")]
    O["Options with<br/>direct links"]
    P["2 to 3 full plans<br/>(planned)"]:::planned
    B(["Traveler books<br/>and pays"])

    T --> C
    Q -.-> C
    C --> TEAM
    TEAM <-->|read first,<br/>overwrite in place| S
    S --- G
    TEAM --> O
    TEAM -.-> P
    O --> B
    P -.-> B

    classDef planned stroke-dasharray: 6 4,fill:#f6f6f6,color:#666,stroke:#999;
```

Solid boxes run today. Dashed boxes are planned. The source is [docs/architecture.mmd](docs/architecture.mmd), and a rendered copy is [docs/architecture.png](docs/architecture.png).

## What Waypoint is

Waypoint is a plan for an agent-run travel agency built on Grok Bot. A traveler states where, when, budget, pace, and dealbreakers. A team of agents works through flights, stays, and things to do, and returns complete trip plans with direct links. The traveler books. The agents never book or pay.

This repository is the working prototype: the prompts, the state file, and the setup I use to plan my own trip. The product parts are on the [roadmap](#roadmap) and are not built yet.

## It runs today

I use this setup to plan a 74-night trip through Taiwan and Japan for two people.

- **Six bots.** Trip Planner builds the route. Stay Scout scans live hotel rates. Three copies of Fare Scout search flights in parallel. A coordinator routes tasks and posts a rundown every morning at 8 AM.
- **One shared state file.** Every bot reads `STATE.md` before a trip task and overwrites a fact in place when I confirm it.
- **Local git history.** The state folder is a git repo with no remote, so a bad overwrite can be rolled back.
- **Read-only agents.** No bot books, pays, signs up, or messages anyone. Each one returns options and links.
- **Corrections that stick.** When I correct a lasting preference, the bot writes the rule into its own instructions.

What the bots found so far:

- **A working route.** It crosses from southern Taiwan to Okinawa before Taiwan's Lunar New Year rush, then continues to Osaka and Tokyo.
- **A flight date.** One search across a ten-day window found the cheapest one-way nonstop at about €107 per person. Fares rose by €70 to €170 overnight as the holiday rush began. That price comes from one search on one day, with checked bags extra.
- **A pricing analysis.** Stay Scout found New Year's Eve hotel rates at 2 to 2.5 times normal. Splitting the stay around the peak saved €120 to €300 in its scenarios. I chose a single stay after comparing, so that is an analysis, not a saving I kept.

The full story, with what worked and what did not, is in [docs/case-study.md](docs/case-study.md).

## Patterns worth stealing

**Shared state, overwritten in place.** All bots read and write one short Markdown file instead of passing chat history around. There is no changelog inside it, so the file stays small and every bot can read it at the start of every task. A route confirmed in Trip Planner is in the file when Stay Scout starts its next task.

**Corrections in the bot's own instructions.** A rule that lives only in chat history is easy to lose. Each prompt tells the bot to copy a lasting correction into its own description in the same turn. I told Stay Scout once that every room needs a real window, a double bed, and all-day access with no daily checkout. Those rules are now in its instructions, so every new chat starts with them.

**Git as the undo button.** A bot that overwrites facts can also overwrite them wrongly. The state folder is a local git repo with no remote. One `git checkout` restores the last good version.

**Read-only agents.** The bots find, compare, and link. They never book, pay, hold, sign up, or contact anyone. A wrong answer costs a minute of checking instead of money, and each option comes with a link you can open.

**Quiet schedules.** Bot usage comes from a shared pool, so the prompts keep scheduled bots quiet. A scout posts in the morning and again only when something changed. Fare Scout sends nothing when prices did not move, and alerts only on a drop of about 5% or €20.

## Roadmap

None of these exist yet.

- **Questionnaire intake.** Replace the chat brief with a short form that fills `STATE.md`.
- **Many travelers.** One state file and one bot team per traveler.
- **Several plan options.** Return two or three complete plans for the traveler to choose from.
- **Activities agent.** A specialist for things to do, which Trip Planner covers in conversation today.
- **One combined plan.** Flights, stays, and activities in one document instead of three separate messages.

## Quickstart

1. Copy `state/STATE.template.md` into a folder that all your bots can read, and fill in the placeholders. See `examples/STATE.example.md` for a filled-in file.
2. Run `git init` in that folder and commit the file.
3. Create one bot per file in `prompts/`. Paste the prompt as the bot's description.
4. Replace the `{{PLACEHOLDERS}}` in each prompt.
5. Ask the coordinator to set up a daily rundown at the time you want.

The full steps are in [docs/setup.md](docs/setup.md).

## Repository layout

```text
README.md
LICENSE
docs/
	architecture.mmd     Mermaid source for the diagram
	architecture.png     Rendered diagram
	case-study.md        How the prototype works and what it found
	setup.md             Step-by-step setup in Grok Bot
prompts/
	coordinator.md
	trip-planner.md
	stay-scout.md
	fare-scout.md
state/
	STATE.template.md    Blank shared state file
examples/
	STATE.example.md     A filled-in file with fictional data
```

## License

MIT. See [LICENSE](LICENSE).
