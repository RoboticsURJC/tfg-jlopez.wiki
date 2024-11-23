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


Para poder plasmar esto en la realidad, ha sido necesario la construcción del siguiente entorno en cuadraditos de 1x1 cm sobre una cartulina blanca. 

Aquí puedes ver un proceso de cómo lo he ido haciendo: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/env_design/env1.jpg" width="50%" height="50%">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/env_design/env2.jpg" width="50%" height="50%">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/env_design/env3.jpeg" width="50%" height="50%">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/env_design/env4.jpg" width="50%" height="50%">
</p> 
  

Partiendo de la documentación de Gitlab de Julio Vega sobre [frontera_static.py](https://gitlab.eif.urjc.es/jmvega/pibot-vision/-/blob/master/navAlgorithm/frontera_static.py?ref_type=heads) y [projGeom.py](https://gitlab.eif.urjc.es/jmvega/pibot-vision/-/blob/master/projGeomLibrary/projGeom.py?ref_type=heads)

Decidí modificar frontera_static.py a mi gusto y llamarlo [pinhole.py](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/camera/camera_pibot/pinhole.py)

Tenía buenos resultados pero parece ser que no estaba entendiendo el funcionamiento, por lo tanto lo dejé reposar y ponerme con otras cosas. 


Ahora, he realizado la migración a [ROS2](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/ros2/src/pibotj_rr/pibotj_rr/camera_pinhole_node.py) creando un nodo para detectar todo esto y ya pasado el tiempo y pensado mucho mejor todo; ya me ha quedado claro. Gracias a [David Campoamor](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2024) por ayudarme a entenderlo.


Estas son imágenes y videos que avalan lo expuesto anteriormente:

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/pinholepantalla.png" width="70%" height="70%">

</p>

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/images_pinhole/pinholevidareal.jpeg" width="40%" height="40%">

</p>

Video demostrativo

<a href="https://www.youtube.com/watch?v=6Na8AmhtoFg">
    <img src="https://img.youtube.com/vi/6Na8AmhtoFg/mqdefault.jpg" alt="">
</a>


<a href="https://www.youtube.com/watch?v=DxXaz5MFIqU">
    <img src="https://img.youtube.com/vi/DxXaz5MFIqU/mqdefault.jpg" alt="">
</a>
