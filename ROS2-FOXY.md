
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

Tuve varios problemas para poder hacer funcionar la cámara, a destacar el siguiente :

```bash
(python3:1885): GStreamer-CRITICAL **: 13:41:06.296: 
Trying to dispose element pipeline0, but it is in PAUSED instead of the NULL state.
You need to explicitly set elements to the NULL state before
dropping the final reference, to allow them to clean up.
This problem may also be caused by a refcounting bug in the
application or some element.

[ WARN:0] global ../modules/videoio/src/cap_gstreamer.cpp (888) open OpenCV | GStreamer warning: unable to start pipeline

(python3:1885): GStreamer-CRITICAL **: 13:41:06.297: 
Trying to dispose element videoconvert0, but it is in PLAYING instead of the NULL state.
You need to explicitly set elements to the NULL state before
dropping the final reference, to allow them to clean up.
This problem may also be caused by a refcounting bug in the
application or some element.

[ WARN:0] global ../modules/videoio/src/cap_gstreamer.cpp (480) isPipelinePlaying OpenCV | GStreamer warning: GStreamer: pipeline have not been created

(python3:1885): GStreamer-CRITICAL **: 13:41:06.298: 
Trying to dispose element appsink0, but it is in READY instead of the NULL state.
You need to explicitly set elements to the NULL state before
dropping the final reference, to allow them to clean up.
This problem may also be caused by a refcounting bug in the
application or some element.

[ WARN:0] global ../modules/videoio/src/cap_v4l.cpp (887) open VIDEOIO(V4L2:/dev/video0): can't open camera by index

(python3:1885): GStreamer-CRITICAL **: 13:41:06.312: gst_element_post_message: assertion 'GST_IS_ELEMENT (element)' failed
[ERROR] [1725104466.393802219] [publisher_node]: Failed to open camera device 0
Traceback (most recent call last):
  File "/home/juloau/robot_ws/install/pibotj_rr/lib/pibotj_rr/publisher_node", line 11, in <module>
    load_entry_point('pibotj-rr==0.0.0', 'console_scripts', 'publisher_node')()
  File "/home/juloau/robot_ws/install/pibotj_rr/lib/python3.8/site-packages/pibotj_rr/cameraPublisher.py", line 46, in main
    rclpy.spin(publisherObject)
  File "/opt/ros/foxy/lib/python3.8/site-packages/rclpy/__init__.py", line 187, in spin
    executor = get_global_executor() if executor is None else executor
  File "/opt/ros/foxy/lib/python3.8/site-packages/rclpy/__init__.py", line 84, in get_global_executor
    __executor = SingleThreadedExecutor()
  File "/opt/ros/foxy/lib/python3.8/site-packages/rclpy/executors.py", line 707, in __init__
    super().__init__(context=context)
  File "/opt/ros/foxy/lib/python3.8/site-packages/rclpy/executors.py", line 168, in __init__
    self._guard = GuardCondition(
  File "/opt/ros/foxy/lib/python3.8/site-packages/rclpy/guard_condition.py", line 25, in __init__
    self.__handle = Handle(_rclpy.rclpy_create_guard_condition(capsule))
_rclpy.RCLError: Failed to create guard_condition: the given context is not valid, either rcl_init() was not called or rcl_shutdown() was called., at /tmp/binarydeb/ros-foxy-rcl-1.1.14/src/rcl/guard_condition.c:67
Exception ignored in: <function Executor.__del__ at 0xffff87b201f0>
Traceback (most recent call last):
  File "/opt/ros/foxy/lib/python3.8/site-packages/rclpy/executors.py", line 239, in __del__
    if self._sigint_gc is not None:
AttributeError: 'SingleThreadedExecutor' object has no attribute '_sigint_gc'

```

La solución es descargar los siguientes paquetes: 

```bash
sudo apt-get install gstreamer1.0-tools gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly

```

También, para habilitar la cámara, es necesario incluir en **/boot/firmware/config.txt** la siguiente línea: 

```bash
start_x=1
``` 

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


## Pines GPIO (motores)

sudo apt-get update
sudo apt-get install rpi.gpio-common python3-pigpio python3-gpiozero python3-rpi.gpio

Fuente de información: https://cms.gutow.uwosh.edu/Gutow/useful-chemistry-links/software-tools-and-coding/computer-and-coding-how-tos/allowing-access-to-gpio-i2c-and-spi-on-pi-under-ubuntu-20.04

## GPS
GPS config: https://www.raspberrypi.com/documentation/computers/configuration.html

Fixing boot error: https://wiki.ubuntu.com/EoanErmine/ReleaseNotes#Raspberry_Pi


TODAVÍA EN PROCESO DE CONFIGURACIÓN


