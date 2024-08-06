He decidido usar ROS (explicar de qué se trata y el por qué....) 

# Distribución 

Estoy usando ROS Humble en Ubuntu 22.04 LTS 

# Recordando cosas

Siguiendo los pasos del [tutorial de youtube](https://www.youtube.com/watch?v=ViyseWFVn6M) **he podido crear mi primer paquete y poder visualizar la figura en RVIZ** 

Debido a los comentarios que he añadido al urdf, me daba error al cargarlo en rviz. Gracias a [XML online editor](https://www.xmlvalidation.com/index.php?id=1&L=0#xml-9-6--1732781305) he podido darme cuenta que las dos primeras lineas del código SIEMPRE TIENEN QUE ESTAR AHÍ. 

Finalmente, esto es lo que he conseguido del tutorial: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2/prueba_rviz.gif">
</p>

Antes de ejecutar es importante repetir los siguientes pasos: 


En el directorio **juloau@juloau-VivoBook:~/Desktop/TFG/tfg-jlopez/code/ros2$**

```bash
rm -rf build/ install/ log/

colcon build

source ./install/setup.bash

ros2 launch <mi_paquete>  <nombre_del_launcher>.launch.py 
```

Para **crear un paquete**:

```bash 
ros2 pkg create --build-type ament_cmake <nombre-paquete>
``` 

IMPORTANTE!!!: Cada vez que abra la terminal tengo que hacer source del directorio donde tengo el paquete.

# [Gazebo](https://gazebosim.org/home) 

Para poder conseguir que el robot se pudiera visualizar tanto en RVIZ y poder hacer simulaciones con él en Gazebo, es preferible que el robot se pueda ver primero en gazebo y luego en RVIZ; ya que si funciona para gazebo, funcionará si o sí para RVIZ. Por eso, ha sido necesario continuar con los URDF pero más complejos. Gracias a [este repositorio](https://github.com/cmauricioae8/basic_diffbot), he conseguido hacer funcionar mi ejemplo: 

Para poder ejecutarlo tienes que seguir los siguientes pasos

```bash
colcon build
source ./install/setup.bash
ros2 launch pibotj one_robot_gz_launch.py 

```
En el **día 5/08** he podido hacer los siguientes avances: 

- Hacer funcionar el ejemplo del repo tras muchas peleas con las dependencias de bashrc: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2/simulation_default.gif">
</p>

- Tras entender cómo funcionan los URDF/XACRO, he conseguido modificar parte del robot a mi gusto: 
 
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2/pibotj1.png" width="60%" height="60%">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2/pibotj2.png" width="60%" height="60%">
</p>

- He podido ver que se han cargado bien los topics: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2/topics.png">
</p>

En el **día 6/08** he podido hacer los siguientes avances: 

https://answers.gazebosim.org//question/25166/problem-changing-joint-from-fixed-to-revolute/
https://en.wikipedia.org/wiki/List_of_moments_of_inertia
# Aplicaciones Low-Cost + ROS2 

- posibles aplicaciones

https://www.youtube.com/watch?v=MvXZLoQRL9E

https://www.youtube.com/watch?v=IX_b-e52dGg