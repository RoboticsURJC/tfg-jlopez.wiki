### Materiales

<p align="center">
  <a href="https://www.raspberrypi.com/products/camera-module-v2/">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/materials/campi.png" width="20%" height="20%">
  </a>
  <a href="https://www.parallax.com/product/parallax-standard-servo/">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/materials/parallax.png" width="10%" height="10%">
  </a>
  <a href="https://www.raspberrypi.com/products/raspberry-pi-4-model-b/">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/materials/raspberrypi4.png" width="25%" height="25%">
  </a>
</p>

#### Raspberry pi 4 

<details>
<summary>Aquí encontrarás toda la información sobre la placa</summary>

<br></br>
**Conexiones placa**

Para poder comprobar todas las conexiones de la raspberry pi 4 se podrá hacer ejecutando el comando:
```
pinout
```

No confundir el nº de pin con el nº de GPIO.

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/esquema_motores.jpg" width="40%" height="40%">
<br>
   Esquema de conexiones de la pi 4.
</p>


**Problema con los pines de 5V**

Para poder solventar este problema ya que los motores necesitan de 4 a 6 V, y hay 3 motores y la placa dispone sólo de 2 pines, usaré un [empalme](https://www.youtube.com/watch?v=1XlEbevsUgQ)

Resultado final: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/empalme_cables.jpg" width="20%" height="20%">
<br>
  Empalme ya funcionando con el robot.
</p>

Finalmente, Julio me recomendó quitar el empalme debido a que los motores se pueden quedar sin amperaje.  

Para la sujección de la misma, Julio me propuso usar velcro pero debido al rodaje diario que ha recibido, no terminaba de ofrecer la estabilidad y sujección que necesitaba. 

Por lo tanto, mientras que todavía no he podido desarrollar las piezas en 3D, estoy buscando otra solución. 

Incluir la estructura que haga con mi padre si lo consigo (aluminio...)

</details>


#### Motores
<details>
<summary>Aquí encontrarás toda la información sobre los motores</summary>

<br></br>
[Información completa](https://github.com/RoboticsURJC/tfg-jlopez/wiki/Motores)
</details>

#### Cámara
<details>
<summary>Aquí encontrarás toda la información sobre la cámara</summary>

<br></br>
[Información completa](https://github.com/RoboticsURJC/tfg-jlopez/wiki/C%C3%A1mara)
</details>

#### Módulo GPS
<details>
<summary>Aquí encontrarás toda la información sobre el módulo GPS</summary>

<br></br>
[Información completa](https://github.com/RoboticsURJC/tfg-jlopez/wiki/M%C3%B3dulo-GPS)
</details>


### Estructura
El robot inicialmente venía con la siguiente estructura: 
<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/Original.png">
</p>



Sin embargo, para el desarrollo del proyecto necesitaba que la disposición de la cámara fuese hacia abajo para poder profundizar con el modelo pinhole y debido a problemas a lo largo del desarrollo he tenido que modificar la estructura que finalmente ha quedado así: 

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/Newmetalstructure.jpg" width="20%" height="20%">
</p>


Para sujetar todos los elementos, se ha usado aluminio y la caja que hay sobre la placa es de plástico. Cuya finalidad es para que los elementos que hay sobre ella no se puedan dañar. 

Sin embargo, el objetivo final de todo esto es que la estructura completa sea hecha por impresión 3D para que cualquiera pueda imprimirla y usarla sin necesidad de otro material. 


#### Impresión 3D
- Imprimirla en la universidad/instituto
- Diseñar con Freecad y documentar todo el proceso

