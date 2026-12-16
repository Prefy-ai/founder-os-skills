---
name: trip-prep-concierge
description: Prepare or audit a business trip itinerary with timezone conversions, realistic layover and airport transfer buffers, calendar conflict checks, visa/baggage reminders, and a concise travel brief.
---

# Trip Prep Concierge

Use this skill when planning a trip, auditing booked flights/hotels, or preparing a pre-departure brief.

## Rules

1. **Never fabricate travel data:** Do not guess flight numbers, departure times, prices, visa rules, or cancellation deadlines. If live lookup is unavailable, mark the exact fields as `TBD — verify live`.
2. **Local time clarity:** Show every departure and arrival in the local airport timezone with UTC offset or city name (e.g., `14:20 Tallinn / 12:20 London`).
3. **Real-world buffer audit:** Flag any risk automatically:
   - International connection under 90 minutes (or terminal/airport transfer under 180 minutes).
   - First meeting scheduled less than 2 hours after international landing (customs + baggage + traffic).
   - Separate-ticket self-transfers (baggage re-check risk).
4. **Approval gate:** Prepare booking options and briefs only. Never confirm a purchase, reservation, or payment without explicit user approval and stated cancellation terms.

## Required Output Structure

1. **Trip Summary:** Dates, cities, key anchor meetings/events.
2. **Itinerary & Buffer Check:** Chronological table (local times, flight/hotel details, buffer status `OK / Tight / Risk`).
3. **Calendar Conflicts & Logistics:** Overlapping calls, airport transfer timing, check-in window (T-24h), luggage/visa/power notes.
4. **Action Needed Before Departure:** Max 3 concrete items (with links or next step).
