# Map Station Vert (Script)



## What does it do

The Map Station Vert script allows you to give a mesh "Vert properties", allowing you to use them like regular verts. It can also be used for more complex shapes of halfpipes such as bowls.

![Vert script component](https://github.com/BRCMapStation/Docs/assets/26658205/d7f130b5-ef2b-4b1c-89f1-0b7852e261e3)


## Configuration

select the mesh you want to behave as a vert, click 'Add Component' and select 'Map Station Vert'. In this example, the 'Vert' part of the 'HalfPipe' object is given the 'Map Station Vert (Script)' component:

![vert with script](https://github.com/BRCMapStation/Docs/assets/26658205/b82ae54b-67ff-47cf-b7e1-3492a6e0862e)

This allows you to turn your vert mesh into a functional vert:

![vert with script in game](https://github.com/BRCMapStation/Docs/assets/26658205/cda5e541-e9d2-46fb-9481-aada541de75c)


## Watch out!

If your surface's angle ends at 90° or more, the vert might not work properly. It is also recommended to have your vert meshes as separate objects to prevent issues with your other meshes when adding the Map Station Vert Script.