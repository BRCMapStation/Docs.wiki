# Map Station Vert



## What does it do

The Map Station Vert component allows you to give a mesh "Vert properties", allowing you to use them like regular verts. It can also be used for more complex shapes of halfpipes such as bowls.

![Vert script component](https://github.com/BRCMapStation/Docs/assets/26658205/d7f130b5-ef2b-4b1c-89f1-0b7852e261e3)


## Configuration

Select the mesh you want to behave as a vert, click 'Add Component' and select 'Map Station Vert'. In this example, the 'Vert' part of the 'HalfPipe' object is given the 'Map Station Vert' component:

![vert with script](https://github.com/BRCMapStation/Docs/assets/26658205/b82ae54b-67ff-47cf-b7e1-3492a6e0862e)

This allows you to turn your vert mesh into a functional vert:

![vert with script in game](https://github.com/BRCMapStation/Docs/assets/26658205/cda5e541-e9d2-46fb-9481-aada541de75c)


## Considerations

If your surface's angle ends at 90° or more, the vert might not work properly.

You get 1 multiplier per vert, so separate your different verts into multiple GameObjects.

You will not automatically grind while on vert, so you can place grinds at the top of the vert without issues. Press or hold the Jump key as you approach a grind to latch onto it while on a vert surface.