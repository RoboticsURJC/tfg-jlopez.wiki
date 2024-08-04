He decidido usar ROS (explicar de qué se trata y el por qué....) 

# Distribución 

Estoy usando ROS Humble en Ubuntu 22.04 LTS 

# Creación del mi primer paquete

Siguiendo los pasos del [tutorial de youtube](https://www.youtube.com/watch?v=ViyseWFVn6M) **he podido crear mi primer paquete y poder visualizar la figura en RVIZ** 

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


https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html


IMPORTANTE!!!: Cada vez que abra la terminal tengo que hacer source del directorio donde tengo el paquete.





# Tutoriales: posibles aplicaciones

https://www.youtube.com/watch?v=MvXZLoQRL9E

https://www.youtube.com/watch?v=IX_b-e52dGg