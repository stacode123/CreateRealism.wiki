# Train Banking / Tilting

Create Realism adds realistic train banking and active train tilting. High-speed trains tilt into curves to reduce lateral forces on passengers; trains without a tilt system are pushed outwards by centrifugal force instead.

[IRL Train Tilt Example](https://youtu.be/OJ7uYZabMKo)

Banking only applies on curved track and is a per-train setting. It can also be disabled globally in the [server config](Config).

:warning: **Fabric limitation**
On Fabric the player camera does not rotate with the train. Camera tilt works on Forge and NeoForge.
:warning:

## Tilt settings

- **Disabled** — no tilting at all.
- **None** — only centrifugal tilt to the **outside** of the curve, up to about 2°.
- **Passive** — tilts to the **inside** of the curve like the passive tilt systems used by many real trains, up to about 4°. Starts at 80 km/h.
- **Active** — the most advanced mode; tilts to the **inside** of the curve up to about 8°. Starts at 40 km/h.
- **Custom** — your own parameters:
  - **Min Speed** — minimum speed before tilting starts.
  - **Max Tilt Angle** — maximum tilt angle in degrees.
  - **Tilt Intensity** — how strongly the train tilts towards the maximum angle.
  - **Tilt Direction** — **Inside** tilts into the curve, **Outside** tilts away from it.

The tilt mode can be changed from the station gear icon or from the wrench key on the full-screen ETCS display. See [Train Settings](TrainSettings).

## Related pages

- [Train Settings](TrainSettings)
- [Config](Config)
