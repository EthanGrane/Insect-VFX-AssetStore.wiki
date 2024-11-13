# How to use it?

The first thing to do is locate the script `_InsectEmmiter.cs` in the project directory, following this path: `Insect_VFX\InsectEmmiter.cs`

<br>

![image](https://github.com/user-attachments/assets/89fcdf5c-2bac-499b-b220-e4642a2a2f79)
![image](https://github.com/user-attachments/assets/f1ed4fe9-10a6-458e-b3ea-0dca3fee2b5c)

<br>
<br>

Once the script is found, create an empty GameObject and assign the script to it.

<br>

![image](https://github.com/user-attachments/assets/8adaf3f0-4348-4425-ab37-bac3b22f5e74)

<br>
<br>

The displayed box represents the simulation area, and the blue box shown is the zone where the entities will move.

<br>

![image](https://github.com/user-attachments/assets/2c011dfe-17dc-47cc-ad81-1d827085a2b8)

<br>
<br>

## Inspector Variables

* **Number of Emission:** The number of emissions that will be simulated.
* **Emission Object:** The object that will be emitted.
* **Simulation Range:** The distance from side to side within which the emissions can move.
* **Simulation Height:** The height of the simulation area.
* **Settings Preset:** The preset configurations that the developer has defined for the demo.
* **Move Speed:** The speed at which entities will move toward their target.
* **Rotation Speed:** The speed at which entities will turn to the next point on their path. (A very low speed can cause them to orbit around a center without reaching their destination.)
* **Pause Time:** The maximum time an entity can wait once it completes its path. The time is calculated randomly, with this as the upper limit.
* **Surface Layermask:** The mask used by the pathfinder to avoid obstacles.
* **Path Steps:** The quality of the pathfinder. (High performance impact)

<br>

![image](https://github.com/user-attachments/assets/33195480-5611-4c7b-a7ea-15162f33661d)

<br>
<br>

To test a simple simulation, place a surface on which the entities can land.

<br>

![image](https://github.com/user-attachments/assets/6aed6822-15df-48a0-9f4c-2d03eea95bcd)
![Doc_Gif_1](https://github.com/user-attachments/assets/c54b5fe7-53a7-49c1-a6a2-1b40416bd0ae)
