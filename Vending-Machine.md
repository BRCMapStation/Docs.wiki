# Vending Machine

![image](https://github.com/BRCMapStation/Docs/assets/376504/d3be1b3c-c1f1-4d0d-86ac-e77356488d91)
![image](https://github.com/BRCMapStation/Docs/assets/376504/2457a1e3-8d8d-43e1-aa3d-b559c8a695d8)

## What does it do

The vending machine dispenses boost when kicked. It can also be used for platforming challenges, since you can chain kick multiple vending machines in a row.

We bundle a basic vending machine which looks like only one of the vending machines from the vanilla game.

## Configuration

_NOTE: Be careful reconfiguring the vending machine. We have not thoroughly tested these options, they may cause errors or crashes._

The Vending Machine script is attached to a nested GameObject.

![image](https://github.com/BRCMapStation/Docs/assets/376504/57f18026-fefb-45ca-840c-6b290a0e3f8a)
![image](https://github.com/BRCMapStation/Docs/assets/376504/fa012fa6-6eee-45aa-a97b-a3b790190a2c)

In particular:

- "Normal Drop" and "Special Drop" cannot be changed without also changing or removing the corresponding configuration in the "Vanilla Asset Reference V2" script. This is an advanced topic and is currently undocumented.

## Watch out!

We avoid shipping Reptile's assets in MapStation.Editor, so the vending machine looks different in editor. You will see it correctly in the game.

If it breaks, we recommend deleting it and creating a new one from the right-click menu.