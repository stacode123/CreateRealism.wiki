# Train Banking / Tilting
Create Realism add realistic train banking and active train tilting.

[IRL Train Tilt Example](https://youtu.be/OJ7uYZabMKo)

High-speed trains tilt into curves to reduce lateral forces on passengers. Create Realism simulates this by tilting the train cars when going around curves.
Additionally, trains that don't have those systems get affected by centrifugal forces and tilt outwards a bit.

This feature can be changed in each [train settings](https://github.com/stacode123/CreateRealism/wiki/TrainSettings)

:warning:
**IMPORTANT**
The Fabric release of the mod does not include the players camera rotation when tilting trains. This is a limitation of Fabric itself. 
:warning: 

### - Tilt Settings
The available settings are:
- **Disabled** - This Disables All tilting.
- **None** - This Disables all nearly all tilting for the train except for a bit of tilt caused by centrifugal forces, making the train tilt to the OUTSIDE of the curve up to 2 degrees.
- **Passive** This imitates the passive tilt system used by many trains around the world. The train will tilt to the INSIDE of the curve up to 5 degrees depending on the speed and curve radius.
- **Active** This is the most advanced tilt system. The train will tilt to the INSIDE of the curve up to around 10 degrees depending on the speed and curve radius.
- **Custom** This allows you to input custom values for the tilt system.
    - **Min Speed** - The minimum speed the train needs to be at to start tilting.
    - **Max Tilt Angle** - The maximum angle the train can tilt in degrees.
    - **Tilt Intensity** - How much the train tilts up to the Max Tilt Angle.
    - **Tilt Direction** - The direction the train tilts. "Inside" makes the train tilt to the inside of the curve, while "Outside" makes the train tilt to the outside of the curve.