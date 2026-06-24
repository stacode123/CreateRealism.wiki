# Config
#### This part of the wiki will show all available configuration options and explain what they do.

Edit the config file in the `config/realism-config` and `config/realism-common.toml` file or Edit the config using the in game config editor provided by Create (The goggles on the left of the esc menu).

## Common Config
This config is available for op players only.
### Custom Train Acceleration 
| **Config option**                     | Possible values | Default Value | Explanation                                                                                                                                                                   |
|---------------------------------------|-----------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enable Custom Train Acceleration      | true/false      | true          | This will Enable/Disable custom train acceleration both custom and Realistic and fallback to default Create acceleration                                                      |
| Allow Large Acceleration              | true/false      | true          | This will allow players to set higher than Create config set acceleration for trains. Setting this to true allows players to have trains with really high acceleration values |
| Custom Train Acceleration Multiplayer | 0.1-5.0         | 1.0           | This will affect all trains set to Realistic in their settings                                                                                                                |
### Banking 
| **Config option** | Possible values | Default Value | Explanation                                                    |
|-------------------|-----------------|---------------|----------------------------------------------------------------|
| Enable Banking    | true/false      | true          | This will Enable/Disable banking for ALL trains on the server. |
### ETCS
| **Config option** | Possible values | Default Value | Explanation                                                 |
|-------------------|-----------------|---------------|-------------------------------------------------------------|
| Enable ETCS       | true/false      | true          | This will Enable/Disable ETCS for ALL trains on the server. |
  

## Client Config
This config is available for all players individually.
### General
#### Overlay

| **Config option** | Possible values | Default Value | Explanation                                                        |
|-------------------|-----------------|---------------|--------------------------------------------------------------------|
| Overlay Enable    | true/false      | true          | This will Enable/Disable the track overview overlay                |
| Overlay MPH       | true/false      | false         | This will change the speed on the track overview to miles per hour |


#### ETCS
| **Config option** | Possible values | Default Value | Explanation                                                |
|-------------------|-----------------|---------------|------------------------------------------------------------|
| ETCS Enable       | true/false      | true          | This will Enable/Disable the ETCS overlay                  |
| ETCS Size         | 0.1-2.0         | 0.25          | The size of the ETCS overlay                               |
| ETCS Sounds       | true/false      | true          | The will Enable/Disable the Sound made by ETCS             |
| ETCS MPH          | true/false      | false         | This will switch ETCS into showing speed in miles per hour |


### Banking
Banking = Tilting of the train on curves

| **Config option**  | Possible values | Default Value | Explanation                                                                                                       |
|--------------------|-----------------|---------------|-------------------------------------------------------------------------------------------------------------------|
| Enable Banking     | true/false      | true          | This will Enable/Disable the rendering of trains banking/tilting client-side                                      |
| Enable Player Tilt | true/false      | true          | This will Enable/Disable the tilting of the player camera when banking(FORGE ONLY).This will do nothing on Fabric |
 
### Other
| **Config option** | Possible values | Default Value | Explanation                 |
|-------------------|-----------------|---------------|-----------------------------|
| Debug             | true/false      | true          | This will enable-debug mode |