# ETCS

Create Realism adds an onboard ETCS (European Train Control System) display to manually driven trains. It shows the track ahead, signal state, speed limits (with Create: Tramways) and a braking curve so you know when to start slowing down.

The display only appears while you are **at a train's controls**, not when riding as a passenger.

## Opening the display

There are two ways to view the ETCS display:

- **Compact HUD** — shown in the top-right corner while driving. Its size and speed unit can be changed in the [client config](Config).
- **Cab display** — a full-screen, interactive version of the same display. Press `V` by default (rebindable under Controls → Create: Realism → Open ETCS Display).

`ESC` closes the cab display without releasing the train controls. Pressing `ESC` again (after releasing it) leaves the controls as usual. The cab display keeps the game running in singleplayer, so the train, messages and route stay live while it is open.

## Display overview

![Cab display key map](etcs-cab-keys.png)

*The cab display with its bezel keys highlighted.*

### 1. Speedometer and braking curve

The needle shows the train's current speed on the scale around it.

The arc around the speedometer is the **braking curve** for the next restriction:

- **Grey** — the allowed speed is steady.
- **Yellow** — the braking curve is dropping; start braking soon.
- **Red** — your speed is above the braking curve; brake now.

The unit shown on the display is client-side: click the small km/h or mph label on the cab display to switch, or change the ETCS MPH option in the [client config](Config). Without Create: Tramways the display supervises against a 300 km/h ceiling; Create's own train top speed still limits the train.

### 2. Track overview

The vertical strip beside the speedometer shows the track ahead:

- The topmost flag marks the nearest occupied signal (or the end of the tracked path), with its distance shown on the scale. If nothing is occupied inside the zoom range, the strip shows a truncated line with no flag.
- With Create: Tramways installed, every speed-limit sign ahead appears as its own flag with the limit in km/h.
- Signals and limits move closer as you travel, and the strip updates automatically when the track ahead clears.

Press `+` or `-` to zoom the overview between 1, 2 and 4 km ahead. The cab display also has clickable zoom keys on its right edge.

### 3. Message window

The cab display has a message window for route-guidance and status messages. Each message has a timestamp and a severity-coloured border:

- **Grey** — information.
- **Amber** — advisory.
- **Red** — warning.

The two arrow keys above the bottom row page through the messages from the current drive.

### 4. Target panel and turn chevrons

When [Route Guidance](RouteGuidance) is active, the right-hand panel shows:

- the destination station;
- the remaining distance;
- the distance to the next turn;
- large amber chevrons in the left gutter of the track overview for the next two turns.

A small lamp beside the speed-unit label shows the route state: **amber** while a route request is pending, **green** once the server has confirmed it.

### 5. Cab display keys

| Key | Function |
|-----|----------|
| Main | Back to the default display / close the cab display |
| Over-ride | Not assigned |
| Data view | Not assigned |
| Spec | Route guidance settings ([Route Guidance](RouteGuidance)) |
| Wrench | Per-train settings ([Train Settings](TrainSettings)) |
| Zoom + / − | Zoom the track overview |
| Up / Down | Move the selection in a menu |
| Enter (knob) | Accept the selected entry |
| Message up / down | Scroll through the message archive |
| km/h / mph label | Switch speed unit |

Menu rows can also be clicked directly. While the station list is open, type to search and press backspace to erase.

## Direction and junctions

The ETCS scan follows the train's actual direction of travel, including when driving in reverse — you do not need to tell it which way the train is facing.

At junctions the scan follows the turn direction you select with Create's `A` / `D` controls. If a [guided route](RouteGuidance) is active, the route takes precedence and the ETCS scans along it all the way to the destination station.

## Related pages

- [Route Guidance](RouteGuidance)
- [Train Settings](TrainSettings)
- [Config](Config)
- [Create: Tramways](https://modrinth.com/mod/tramways)
