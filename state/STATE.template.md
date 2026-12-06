# Travel state

> The single source of truth shared by the coordinator, Trip Planner, Stay Scout, and Fare Scout.
> Rules: overwrite outdated facts in place. Do not add a changelog. Never store passwords, card details, passport numbers, or booking reference numbers here.

## Travelers and defaults

- **Travelers:** {{NUMBER}} adults. {{VISA_NOTES, for example "90 days visa-free in both countries"}}
- **Home airport:** {{CITY_AND_CODE}}
- **Time zone:** {{TIME_ZONE}}
- **Currency:** {{CURRENCY}}. Always say whether taxes and fees are included.
- **Pace:** {{PACE, for example "works remotely, prefers bases of about 10 nights"}}
- **Room rules:** {{BED_TYPE}}, private bathroom, a real window, reliable Wi-Fi, near transit, all-day access on multi-night stays.
- **Excluded properties:** {{NONE_OR_LIST}}
- **Stay budget:** {{PER_NIGHT_NORMAL}} per night on normal nights. {{PEAK_NIGHT_NOTE}}
- **Reply style:** Short and scannable. Cheapest or best value first. Live prices only.
- **Hard boundary:** Read-only. No bot books, pays, or contacts anyone without explicit approval.

## Active trip: {{TRIP_NAME}} ({{START_DATE}} to {{END_DATE}}, {{NIGHTS}} nights)

- **Confirmed dates:** Arrive in {{FIRST_CITY}} on {{START_DATE}}. Return from {{LAST_CITY}} on {{END_DATE}}.
- **Route ({{ONE_LINE_REASON}}):**
	- **{{CITY_1}} (BOOKED, PLANNED, or TBD):** {{DATES}}, {{NIGHTS}} nights. {{AREA_OR_PROPERTY}}. {{CANCELLATION_DEADLINE}}
	- **{{CITY_2}} (PLANNED):** about {{NIGHTS}} nights. {{BASE}}. {{DAY_TRIPS}}
	- **{{TRANSFER}}:** {{ROUTE}} on {{DATE}}, about {{PRICE}} per person, {{STOPS}}, {{BAGS}}.
	- **{{CITY_3}} (PLANNED):** {{DATES}}, about {{NIGHTS}} nights.

## Open decisions and next steps

- **{{TOPIC}}:** {{WHAT_MUST_BE_DECIDED}} before {{WHICH_BOT}} searches.
- **Flights:** {{LEGS_STILL_TO_BOOK}}
