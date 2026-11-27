# Individual Train Settings

Every train has its own settings that affect its behaviour. They are saved with the train and synced to all players.

## Opening the settings

- **From a station:** open a station screen and click the gear icon next to the train.
- **From the full-screen display:** while driving, press `V`, then click the wrench key.

![The gear icon on a station screen](Station.png)

![The train settings window](Settings.png)

The window has two tabs:

- **Tilt** — banking/tilting behaviour.
- **Acceleration** — acceleration behaviour.

Click a setting to cycle through its available modes. Fields for custom values only appear when the selected mode needs them. Press **Confirm** to apply the changes. Changes made from the full-screen display are saved as you make them; press **Main** to leave.

## Tilt settings

- **Disabled** — no tilting at all.
- **None** — only centrifugal tilt to the outside of the curve, up to about 2°.
- **Passive** — tilts into the curve like a passive tilt system, up to about 4°. Starts at 80 km/h.
- **Active** — tilts into the curve up to about 8°. Starts at 40 km/h.
- **Custom** — your own parameters:
  - **Min Speed** — minimum speed before tilting starts.
  - **Max Tilt Angle** — maximum tilt angle in degrees.
  - **Tilt Intensity** — how strongly the train tilts towards the maximum angle.
  - **Tilt Direction** — **Inside** tilts into the curve, **Outside** tilts away from it.

See [Banking / Tilting](Banking) for more detail.

## Acceleration settings

- **None** — Create's stock constant acceleration.
- **Standard** — acceleration based on Create's config, reduced by the number of carriages and offset by the number of locomotives (carriages with a conductor).
- **Custom** — a fixed acceleration value in m/s².

![Carriage weight penalty](accel.png)

The maximum custom acceleration is Create's base acceleration, or 50 m/s² when **Allow Large Acceleration** is enabled in the [server config](Config).

See [Realistic Acceleration](Acceleration) for more detail.

## Related pages

- [Config](Config)
- [ETCS](ETCS)
