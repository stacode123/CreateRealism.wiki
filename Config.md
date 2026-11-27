# Config

Create Realism has two config files:

- `config/realism-common.toml` — server-wide gameplay options. On a dedicated server these are controlled by the operator.
- `config/realism-client.toml` — per-player display options.

Edit the files directly, or use the in-game config editor available from Create's pause-menu goggles.

## Common config

### Custom Train Acceleration

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| Enable Custom Train Acceleration | true/false | true | Enables the Standard and Custom acceleration modes. When false, all trains use Create's stock acceleration. |
| Custom Train Acceleration Multiplayer | 0.1–5.0 | 1.0 | How strongly extra carriages slow down trains using the Standard mode. |
| Allow Large Acceleration | true/false | true | Allows custom acceleration values above Create's base acceleration, up to 50 m/s². |

### Banking

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| Global Banking Enable | true/false | true | Enables or disables banking for all trains on the server. |

### ETCS

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| Global ETCS Enable | true/false | true | Enables or disables ETCS for all trains on the server. |

### Route Guidance

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| Signal Block Reservation | true/false | true | Reserves signal blocks within the stopping distance ahead of manually driven trains that use route guidance, so other trains do not claim them. |

## Client config

### Overlay

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| Enable Overlay | true/false | true | Enables the track-placement overlay. |
| Use mph | true/false | false | Shows the track-placement overlay speeds in miles per hour. |

### ETCS

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| ETCS Enable | true/false | true | Enables the ETCS display for this player. |
| ETCS Size | 0.1–2.0 | 0.25 | Size of the compact ETCS HUD overlay. |
| ETCS MPH | true/false | false | Shows ETCS speeds in miles per hour. Can also be switched by clicking the unit label on the cab display. |
| ETCS Sounds | true/false | true | Enables ETCS warning and button sounds. |

### Banking

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| Enable Banking | true/false | true | Enables train banking rendering for this player. |
| Enable Player Tilt | true/false | true | Rotates the player camera with the train. Forge and NeoForge only; does nothing on Fabric. |

### Other

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| debugMode | true/false | false | Enables debug output. |

## Related pages

- [Train Settings](TrainSettings)
- [ETCS](ETCS)
