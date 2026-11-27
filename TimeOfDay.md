# Realistic Time of Day (Timetable)

Create Realism adds a **Time of Day Realistic** condition for train schedules. It behaves like Create's Time of Day condition, but it is timetable-aware: a train that arrives late does not miss its departure and wait a whole day.

## How it works

Each stop books an absolute **departure slot** in world day time:

- When the train arrives, the configured time of day is booked as the departure slot (the first matching time on or after arrival).
- If the train is late, the slot is already in the past and it departs as soon as any other waiting conditions allow.
- At following stops the train keeps departing immediately until the timetable catches up with it again.
- Slots are strictly increasing. A loop that calls at the same station twice books the next day instead of departing on the spot.
- A train that is more than 7 in-game days behind is re-timetabled onto the next slot after its arrival, so it does not sprint through a large backlog.

Everything is calculated from the world's day time. Mods that change how fast day time advances, or freeze it, cannot desynchronise the timetable, and a booked slot cannot be missed by a large time step.

Unlike Create's Time of Day condition, which only departs if it happens to tick inside a narrow window around the configured time, the Realistic condition checks whether day time has reached the slot every tick.

## Setup

Add the **Time of Day Realistic** condition to a schedule in the same place you would use Create's Time of Day condition, then set the hour and minute. No extra configuration is required.

![Time of Day Realistic condition in the Condition Editor](time-of-day-condition.png)

*The condition in Create's Condition Editor.*

## Related pages

- [Train Settings](TrainSettings)
- [Config](Config)
