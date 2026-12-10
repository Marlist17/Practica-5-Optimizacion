Entorno utilizado (FAB)
--------------------------
•	Nombre: DetectiveOffice

•	Creador: Anatolii Umanets

•	Enlace: https://fab.com/s/087b5f196cd1

Métricas
-----------------------
ESCENA SIN OPTIMIZAR

FPS --> 11,62

CPU --> 12,21 ms

GPU--> 90.67 ms

Draws Calls --> 1199

Triángulos --> 393, 252

(Size Memory) Memoria de texturas --> 1,2 G

--------------------
ESCENA OPTIMIZADA

FPS --> 60

CPU --> 7,66ms

GPU --> 10,7 ms

Draw calls --> 847

Triángulos --> 620, 506

(Size memory) Memoria de Texturas --> 98, 5 MB

-------------------------------------------

TÉCNICAS USADAS
-------------------------
1)	Optimización de texturas mediante LOD BIAS de 4k a la resolución correcta dependiendo del objeto
  
2)	Reducción de Draw Calls: Mallas fusionadas

3)	Bake de iluminación: Luces puestas en static y Lumen quitado
  
4)	Configuración de LODs: Nanite desactivado y algunos objetos se le ha puesto un grupo de LODs

IMÁGENES
----------------------
Escenario sin optimizar

<img width="886" height="454" alt="image" src="https://github.com/user-attachments/assets/8441e61e-143c-48d1-afa7-a5f6c61e1d90" />

Escenario optimizado

<img width="886" height="475" alt="image" src="https://github.com/user-attachments/assets/ebc6b5d8-ba80-435c-a590-2653d268c740" />






