
Decidí instalar Ubuntu 20.04 server
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/ubuntu2004installed.png"
 width="40%" height="40%">
</p>

Después estuve instalando ROS2 foxy
Documentación ros2 foxy: https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html

Se comunica bien con el ros2 humble de mi ordenador

En este caso **no existe** **raspi-config**

## Camara

Tuve varios problemas para poder hacer funcionar la cámara, entre ellos tuve que descargar los siguientes paquetes: 


De nuevo, para demostrar que la cámara funciona tienes que usar el comando: 

```bash
v4l2-ctl --list-devices
```

Demostración de la cámara en funcionamiento: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/workingcamerafoxy.png"
 width="40%" height="40%">
</p>

tuve problemas con los nodos existentesy tuve que crear otros (absolutamente con el mismo código), sin entneder muy bien los errores que salían. Por eso  **pothole_detection_node no existe** y ahora existen **camera_test_node** y **cameratflite_test_node** que son las que tienen las versiones 1(CPU) y 2(EdgeTPU) respectivamente de las IA entrenadas.

Demostración de la v1+motores en funcionamiento: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/foxytflitev1noedgetpu%20.gif"
 width="40%" height="40%">
</p>

Demostración de la v2 en funcionamiento: 

NECESITO GRABAR EL VIDEO/GIF E INCLUIRLO 


Para saber cómo se ha llevado a cabo el conseguir la versión v2 de la IA, [aquí](https://github.com/RoboticsURJC/tfg-jlopez/wiki/Aprendizaje-Autom%C3%A1tico#v2-de-la-ia-google-coral-usb-accelerator) puedes encontrar toda la información.

## GPS
GPS config: https://www.raspberrypi.com/documentation/computers/configuration.html

Fixing boot error: https://wiki.ubuntu.com/EoanErmine/ReleaseNotes#Raspberry_Pi

## Pines GPIO (motores)

sudo apt-get update
sudo apt-get install rpi.gpio-common python3-pigpio python3-gpiozero python3-rpi.gpio

Fuente de información: https://cms.gutow.uwosh.edu/Gutow/useful-chemistry-links/software-tools-and-coding/computer-and-coding-how-tos/allowing-access-to-gpio-i2c-and-spi-on-pi-under-ubuntu-20.04

Añadir video del funcionamiento


## Camara

Añadir los ejemplos del funcionamiento y referenciar correctamente al apartado de APRENDIZAJE AUTOMÁTICO

