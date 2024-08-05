He decidido usar ROS (explicar de qué se trata y el por qué....) 

# Distribución 

Estoy usando ROS Humble en Ubuntu 22.04 LTS 

# Creación del mi primer paquete

Siguiendo los pasos del [tutorial de youtube](https://www.youtube.com/watch?v=ViyseWFVn6M) **he podido crear mi primer paquete y poder visualizar la figura en RVIZ** 

Debido a los comentarios que he añadido al urdf, me daba error al cargarlo en rviz. Gracias a [XML online editor](https://www.xmlvalidation.com/index.php?id=1&L=0#xml-9-6--1732781305) he podido carme cuenta que las dos primeras lineas del código SIEMPRE TIENEN QUE ESTAR AHÍ. 

Finalmente, esto es lo que he conseguido del tutorial: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2/prueba_rviz.gif">
</p>

Antes de ejecutar es importante repetir los siguientes pasos: 


En el directorio **juloau@juloau-VivoBook:~/Desktop/TFG/tfg-jlopez/code/ros2$**
```bash
rm -rf build/ install/ log/

colcon build

ros2 launch urdf_humble_test  display.launch.py 
```

Para **crear un paquete**:

```bash 
ros2 pkg create --build-type ament_cmake <nombre-paquete>
``` 

IMPORTANTE!!!: Cada vez que abra la terminal tengo que hacer source del directorio donde tengo el paquete.

# Adaptación de mi Freecad a URDF 

```
colcon build
source ./install/setup.bash
ros2 launch pibotj one_robot_gz_launch.py 

```
 
El commit del 5/08:  working base version 


AÑADIR VIDEO 



[Repo importante del que he sacado información](https://github.com/cmauricioae8/basic_diffbot) 


# Tutoriales


- posibles aplicaciones

https://www.youtube.com/watch?v=MvXZLoQRL9E

https://www.youtube.com/watch?v=IX_b-e52dGg