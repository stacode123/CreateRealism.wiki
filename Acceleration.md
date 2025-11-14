# Custom Acceleration

Create Realism changes the train acceleration for each train in the game. By default, all trains are set to "Realistic" acceleration which makes the train accelerate based on the Create acceleration config with the added effect of weight and train power.

This feature can be changed in each [train settings](https://github.com/stacode123/CreateRealism/wiki/TrainSettings)

## None

This will use the base constant acceleration like in Create.

## Realistic

![img.png](accel.png)

The more carriages a train has, the slower it will accelerate.
The more locomotives or powered cars a train has, the less will weight affect the acceleration.

A Locomotive or "Powered car" is a carriage that includes a valid train conductor.

![2025-11-14_22.42.42.png](2025-11-14_22.42.42.png)

## Custom
This will use the acceleration value set in the train settings.
The maximum allowed acceleration is EITHER:
- The base Create acceleration if the config option "Allow Large Acceleration" is set to false.
- An arbitrary high value if the config option "Allow Large Acceleration" is set to true




