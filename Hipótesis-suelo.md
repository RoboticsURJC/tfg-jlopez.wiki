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

 NECESARIO CORREGIR: ESTO VA EN EL DIARIO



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
