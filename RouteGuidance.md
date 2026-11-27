# Route Guidance

Route Guidance is a manual-driving aid: choose a destination station and the ETCS will scan the track along your route instead of only straight ahead. The train also follows the route through junctions, while you keep control of the throttle and brakes.

## Setting a destination

1. Sit at the controls of a manually driven train.
2. Press `V` to open the display full-screen.
3. Click the **Route** key on the bottom row.
4. Choose **Set destination**.
5. Type to search for a station, then click it or press `Enter`.

To remove the route, open **Route → Clear route**. **Main** returns to the normal display.

![Selecting a destination station](route-destination-picker.png)

*Searching for a station with the Route → Set destination picker.*

## What it does

- **Route-aware ETCS scan** — the scan follows the calculated path to the destination station instead of assuming the track continues straight, and stops at that station.
- **Target panel** — the display shows the destination, remaining distance and distance to the next turn.
- **Turn chevrons** — the next two turns are marked in the left gutter of the track overview.
- **Junction steering** — at junctions the train follows the route. Curves are handled by the track itself; you still drive the throttle and brakes.
- **Destination behind advisory** — if the destination ends up behind the train, the message window tells you.
- **Route state lamp** — amber while a request is pending, green once the route is confirmed.
- **Optional signal-block reservation** — when the server option **Route Guidance → Signal Block Reservation** is enabled (default: on), the blocks inside your stopping distance are reserved so other trains do not claim them. This does not clear a block that is already occupied.

## Limitations

- Route guidance is for **manual driving**. It only steers while no schedule destination is active, so Create's autonomous train navigation is never affected.
- It does **not** control speed, throttle or brakes and does **not** give priority over occupied track or red signals.
- Routes are **session-only**. They are not saved to the world and are cleared when you disconnect or the server restarts. Briefly leaving the controls and coming back keeps the route.
- Only one route is active per train. Requesting a new destination replaces the old one.
- The destination must be reachable on the track graph. If no drivable path exists, the display shows "No drivable route" and the previous route (if any) is kept.

## Related pages

- [ETCS](ETCS)
- [Config](Config)
