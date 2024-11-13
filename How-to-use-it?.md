La primera cosa que hay que hacer es localizar el script _InsectEmmiter.cs_ en la resolucion del proyecto, la ruta del script es _Insect_VFX\InsectEmmiter.cs_
<br>
![image](https://github.com/user-attachments/assets/89fcdf5c-2bac-499b-b220-e4642a2a2f79)
![image](https://github.com/user-attachments/assets/f1ed4fe9-10a6-458e-b3ea-0dca3fee2b5c)
<br>
<br>
Una vez se ha encontrado el script creamos un objeto vacio y le asignamos el script.
<br>
![image](https://github.com/user-attachments/assets/8adaf3f0-4348-4425-ab37-bac3b22f5e74)
<br>
<br>
La caja que se muestra es la zona de la simulacion y la caja azul mostrada es la zona donde se moveran las entidades que se simulen.
<br>
![image](https://github.com/user-attachments/assets/2c011dfe-17dc-47cc-ad81-1d827085a2b8)
<br>
<br>
## Inspector Variables
* **Number of Emmission:** Es la cantidad de emisiones que se van a simular.
* **Emmission Object:** Es el objeto que se va a emitir.
* **Simulation Range:** Es la distancia de lado a lado en la que las emisiones podran moverse.
* **Simulation Height:** Es la altura que tendra la simulacion.
* **Settings Preset:** Son las configuraciones predeterminadas que el desarrollador ha predefinido para la demo.
* **Move Speed:** Es la velocidad que las entidades alcanzaran hasta su objetivo.
* **Rotation Speed:** Es la velocidad que las entidades giraran hasta el proximo punto en su ruta. (una velocidad muy baja puede causar que nunca lleguen a su zona y orbiten en un centro)
* **Puase Time:** Es el tiempo maximo que puede una entidad esperar una vez completa la ruta, el timepo se calcula aleatoriamente y este es un limite que se establece.
* **Surface Layermask:** Es la mascara que usara el buscador de caminos para esquivar obstaculos.
* **Path Steps:** es la calidad que tendra el buscador de caminos.
<br>
![image](https://github.com/user-attachments/assets/33195480-5611-4c7b-a7ea-15162f33661d)
<br>
<br>
Le asignamos 
<br>

![image](https://github.com/user-attachments/assets/d06881df-6b7b-4dd2-af91-996b8c631501)
![Doc_Gif_1](https://github.com/user-attachments/assets/c54b5fe7-53a7-49c1-a6a2-1b40416bd0ae)
