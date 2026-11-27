# Realistic Acceleration

Create Realism can change how each train accelerates. By default every train uses **Standard** acceleration: Create's base acceleration adjusted for the train's weight and power.

The mode is a per-train setting, available from the station gear icon or from the wrench key on the full-screen ETCS display. See [Train Settings](TrainSettings).

## None

Uses Create's stock constant acceleration, as if Create Realism were not installed.

## Standard

![Carriage weight penalty](accel.png)

More carriages make the train accelerate more slowly. Each locomotive (a carriage with a valid train conductor) offsets part of that penalty.

![A train with carriages and a locomotive](2025-11-14_22.42.42.png)

The server config options **Custom Train Acceleration Multiplayer** and **Allow Large Acceleration** affect this mode. See [Config](Config).

## Custom

Uses the acceleration value entered in the train settings, in m/s².

The maximum allowed value is:

- Create's base acceleration, if **Allow Large Acceleration** is disabled in the server config.
- 50 m/s², if **Allow Large Acceleration** is enabled.

## Related pages

- [Train Settings](TrainSettings)
- [Config](Config)
