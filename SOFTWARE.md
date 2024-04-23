### Hipótesis suelo 

Para poder comenzar en este arduo camino, es necesario familiarizarme y poder saber trabajar con el sensor cámara. Para ello, Julio me propuso que usase la hipótesis suelo. 

**¿Qué es la hipótesis suelo?**

Debido a que sólo disponemos de una cámara, necesitamos tener una restriccición para que la tercera dimensión sea estimada. Asumimos que todos los objetos están apoyados en el suelo. Por lo tanto, en el mundo real asumimos que la Z es 0.

Debido a esto, podremos obtener la distancia a la que nos encontramos de la cámara:
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/gifs/groundhypothesis.gif" width="40%" height="40%">
<br>
  Objetivo de la hipótesis suelo.
</p>

Imagen realizada usando [Canva](https://www.canva.com/) e información obtenida del [paper](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/docs/2019-electronics-PiBotVision.pdf).


### Modelo Pin Hole
El modelo Pin-Hole describe una cámara (sin lente) y con una pequeña apertura. Los rayos de luz atraviesan la apertura y proyectan una versión invertida de lo que se capta en el fondo de la cámara (o el plano de la imagen).

Más información: [PDF Jose Miguel](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/docs/07_VA_Geometr%C3%ADa_y_Calibraci%C3%B3n.pdf), [uplg](http://serdis.dis.ulpgc.es/~lalvarez/teaching/2009_05_CursoDoctoradoUCM/2009CursoUCM_Funcionamiento_Camaras_Tema_1.htm), [skeeton id](https://skeleton-id.com/investigaciones/comprension-de-los-parametros-de-la-camara/?lang=es), [catarina](http://catarina.udlap.mx/u_dl_a/tales/documentos/lem/jimenez_c_e/capitulo2.pdf)

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/pinhole.png" width="50%" height="50%">
<br>
  Descripción gráfica del modelo Pin Hole.
</p>

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/esquema_pinhole_matrices.jpg" width="50%" height="50%">
<br>
  Esquema matrices del modelo Pin Hole.
</p>
Imagen relizada con Concepts.

#### Parámetros intrínsecos 

Los parámetros intrínsecos definen la geometría interna y la óptica de la cámara. Estos determinan cómo la cámara proyecta los puntos del mundo 3D al plano de la imagen en 2D, siendo **constantes** en tanto no varíen las características y posiciones relativas entre la óptica y el sensor imagen. **Los provee el fabricante de la cámara**, o bien se pueden estimar. 

##### Parámetros intrínsecos teóricos

Las fuentes consultadas son las siguientes: [Elinux](https://elinux.org/Rpi_Camera_Module#Technical_Parameters_.28v.2_board.29), [Spiedigitallibrary](https://www.spiedigitallibrary.org/journals/journal-of-electronic-imaging/volume-26/issue-01/013014/Laying-the-foundation-to-use-Raspberry-Pi-3-V2-camera/10.1117/1.JEI.26.1.013014.full?SSO=1#_=_), [Waveshare](https://www.waveshare.com/rpi-camera-v2.htm?sku=11633) y [Pi supply](https://uk.pi-supply.com/products/raspberry-pi-camera-board-v2-1-8mp-1080p), [Multiple View Geometry in Computer Vision (a partir página 155)](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/docs/Richard_Hartley_Andrew_Zisserman-Multiple_View_Geometry_in_Computer_Vision-EN.pdf),

Los valores finalmente obtenidos son: 

<p align="center">
<a href="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/docs/parametros_intrinsecos.pdf">
  <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/calibration/intrinsecoteoricobueno.jpeg" width="50%" height="50%" alt="Parámetros intrínsecos teóricos">
</a>
</p>

cx = 320 px y cy = 240 px
##### Parámetros intrínsecos calibración


Para poder obtenerlos necesitamos mirar sus páginas de [documentación](https://github.com/RoboticsURJC/tfg-jlopez/wiki/C%C3%A1mara) y calcularlo usando normalmente un patrón estilo tablero de ajedrez que está bien definido. 
Para poder conseguirlo se va a aplicar algún [algoritmo](https://www.youtube.com/watch?v=QV1a1G4lL3U) de los ya hechos.
He creado los siguientes programas para ello:[calibration.py](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/camera/calibration/calibration.py),[process.py](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/camera/calibration/process.py) y [meanintrinsicmatrix.py](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/camera/calibration/validtests/meanintrisicmatrix.py)
De todas las calibraciones, finalmente nos quedamos con la media de los 10 últimos tests: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/calibration/intrinsicmedia.png" width="50%" height="50%">
<br>
  Matriz media de intrínsecos.
</p>

Podemos ver que lo teórico difiere de la realidad ya que existen muchos factores que pueden influir y aunque el fabricante decida poner unos valores,cada cámara termina teniendo los suyos propios. 

#### Parámetros extrínsecos 
Los parámetros extrínsecos relacionan los sistemas de referencia del **mundo real y la cámara**, describiendo la posición y orientación de la cámara en el sistema de coordenadas del mundo real.

Usando reglas podemos obtener los parámetros extrínsecos de la cámara: 

* **Traslación**: la cámara se encuentra a 11cm del suelo
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/height.jpg" width="50%" height="50%">
</p>

* **Rotación**: la rotación se produce sobre el eje y
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/rotation.jpg" width="50%" height="50%">
</p>

  Y por lo tanto en la matriz de extrínsecos la forma que sigue es la siguiente: 
 
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/roty.png" width="50%" height="50%">
</p>

 Usando un transportador podemos ver lo inclinado que se encuentra la cámara: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/cameradegrees.jpeg" width="50%" height="50%">
</p>

Referencias: [PDF visión](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/docs/07_VA_Geometr%C3%ADa_y_Calibraci%C3%B3n.pdf) , [Multiple View Geometry in Computer Vision (a partir página 155)](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/docs/Richard_Hartley_Andrew_Zisserman-Multiple_View_Geometry_in_Computer_Vision-EN.pdf),

#### Pruebas modelo Pin Hole

Para probar el modelo pinHole es necesario fijar las conversiones de las coordenadas (del mundo en mm y las de la cámara en px) para hacernos a la idea de si lo estamos haciendo bien o no. 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/conversions_coords.jpg" width="50%" height="50%">
</p>

También usando reglas he estado calculando el campo de visión de la cámara en la vida real y podemos notar que el eje y no es completamente recto. 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/environment.jpg" width="50%" height="50%">
</p>

Sabiendo ya la traslación y la rotación de la cámara podemos hacer las pruebas del modelo pinhole conseguido.

Es importante teneren cuenta que al calcular el punto en 2D devolverá valores muy grandes en x,y,z y para obtener finalmente el punto 2D se normaliza dicho valor dividiendo x/z e y/z. 

Si le pedía el punto (0,0,0) me tenía que devolver un punto en la esquina inferior derecha (como muestra las conversiones de coordenadas) pero me devolvía los valores de (311,231) los mismos valores que los centroides (cx,cy)

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/set_example.jpg" width="50%" height="50%">
</p> 

Otros valores también se notaban que estaban desplazados con respecto de (cx,cy)

Ante un buen rato sin saber solucionarlo se me ocurrió hacer una regresión lineal pero tampoco tenía mucho sentido. 
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/linearx.png" width="50%" height="50%">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/lineary.png" width="50%" height="50%">
</p> 
Primero se refiere a Xcamara(px) y el segundo en Ycamara(px)

Finalmente tras variass pruebas se me ocurrió hacer un desplazamiento de los valores hacia la esquina inferior derecha 
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/move_point.jpg" width="50%" height="50%">
</p> 
Así quedarían finalmente los puntos. 

Sin embargo para poder representar un punto en el eje y habrá que añadirle un signo negativo delante para poder situarlo en su lugar correcto. 

Finalmente el modelo pinHole quedaría así: 
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/complete_pinhole.png" width="80%" height="80%">
</p> 

El código está en [pinhole.py](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/camera/pinhole.py)
Aquí puedes ver ejemplos de tests que he hecho: 

* **test 1:** 
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/test1.png" width="80%" height="80%">
</p> 
En este test va al punto (90,0) (en mm) y comparando con la raya hecha en lápiz que se trataría del objetivo se asemeja mucho al punto deseado. 
Yo creo que no es exacto ya que el valor de cx y cy no es el teórico.  


* **test 2:** 
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/test2.png" width="80%" height="80%">
</p> 
En este test va al punto (90,50) (en mm) y comparando con la raya hecha en lápiz que se trataría del objetivo se asemeja mucho al punto deseado en el eje x pero en el eje y no se parece en nada a lo deseado. 
Yo creo que lo del eje y es debido a que el campo de visión en el eje y no es recto. 


Filtro de color ...

## Otras opciones a futuro
- 2 cámaras (es por donde vamos a tirar) 
- Añadir un láser 180º aunque lo óptimo sería hacerlo a mano para seguir con la filosofía low-cost

## Estructura de la memoria

- Incluir qué es la robótica 
- Estado del arte ...