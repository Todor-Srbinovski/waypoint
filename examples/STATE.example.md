# Travel state

> **Example data, not a real trip.** The travelers, dates, prices, and places below are invented to show what a living state file looks like after a few weeks of use.

> The single source of truth shared by the coordinator, Trip Planner, Stay Scout, and Fare Scout.
> Rules: overwrite outdated facts in place. Do not add a changelog. Never store passwords, card details, passport numbers, or booking reference numbers here.

## Travelers and defaults

- **Travelers:** 2 adults. EU citizens, no visa needed for Portugal. Morocco allows 90 days visa-free.
- **Home airport:** Berlin (BER)
- **Time zone:** Europe/Berlin
- **Currency:** EUR. Always say whether taxes and fees are included.
- **Pace:** One traveler works remotely on weekdays. Prefers bases of 5 to 7 nights.
- **Room rules:** One double or king bed, private bathroom, a real window, reliable Wi-Fi, under 10 minutes on foot to transit, all-day access on multi-night stays.
- **Excluded properties:** none yet
- **Stay budget:** about €70 per night on normal nights. Up to €110 per night for the two nights in the desert camp.
- **Reply style:** Short and scannable. Cheapest or best value first. Live prices only.
- **Hard boundary:** Read-only. No bot books, pays, or contacts anyone without explicit approval.

## Active trip: Portugal and Morocco (March 3 to March 24, 21 nights)

- **Confirmed dates:** Arrive in Lisbon on March 3. Return from Marrakesh on March 24.
- **Route (mild weather first, few moves):**
	- **Lisbon (BOOKED):** March 3 to March 9, 6 nights, Alfama. Free cancellation until February 24.
	- **Porto (PLANNED):** March 9 to March 13, 4 nights. Base near São Bento station. Day trip to the Douro valley.
	- **Porto to Marrakesh flight (PLANNED):** March 13, about €68 per person nonstop on a budget airline, cabin bag only.
	- **Marrakesh (PLANNED):** March 13 to March 19, 6 nights. A riad inside the medina.
	- **Merzouga desert camp (TBD):** March 19 to March 21, 2 nights.
	- **Marrakesh (PLANNED):** March 21 to March 24, 3 nights.

## Open decisions and next steps

- **Desert trip:** Choose a private driver or a shared tour before Stay Scout searches camps.
- **Flights:** Book Porto to Marrakesh. Track Marrakesh to Berlin for March 24.
