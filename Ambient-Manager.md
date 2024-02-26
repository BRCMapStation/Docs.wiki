# Ambient Manager
![image](https://github.com/BRCMapStation/Docs/assets/42678262/6bb39375-85dd-49ee-93c8-355ce098ba50)
![image](https://github.com/BRCMapStation/Docs/assets/42678262/875c6109-f560-4c6d-85ea-f42d46ba8537)

## What does it do?
The Ambient Manager is a component. It defines the color of all light and shadows.

By default, the Sun has an Ambient Manager attached to it, which defines the general lighting for the level.

## Configuration
Simply pick the Light and Shadow colors in the inspector using the color picker. You will be able to see the changes in the Editor in realtime.

![image](https://github.com/BRCMapStation/Docs/assets/42678262/955e032b-848a-4a21-af57-9d39b07d642e)
![image](https://github.com/BRCMapStation/Docs/assets/42678262/9ef84615-e2d0-4ce2-8409-0d056d87a4d6)

## Considerations
Shaders have to be programmed to take into account this lighting. Default Unity shaders have no knowledge of the ambient manager colors, so they won't be affected. It's recommended that for your level materials you use the Ambient Environment shaders found under the BRC shaders as these utilize the environment lighting correctly.

![image](https://github.com/BRCMapStation/Docs/assets/42678262/56c5746d-807f-478d-b1c0-c0f42800ff83)

## Making custom shaders compatible
You can check out the `BRCCommon.cginc` and `AmbientEnvironment.shader` files located under `Assets/Misc/Shaders` to get an idea of how shaders fetch these lighting colors and utilize them.

The light color is passed to the `LightColor` `float4` property to all shaders, while the shadow color is passed to the `ShadowColor` `float4`.

