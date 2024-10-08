
Decidí instalar Ubuntu 20.04 server ya que pycoral necesita versiones de python entre 3.6 y 3.9 y debido a que en ubuntu 22.04 por defecto se instala python 3.10 y ros2 humble usa esa versión de python (no conseguía hacerlo funcionar con entornos virtuales y gracias a varias respuestas a foros que no aconsejaban modificar la versión de python, decidí cambiarla). Decidí cambiarla y volver a ubuntu 20.04 usando ros2 foxy. 

Mensajes foros: 

https://github.com/google-coral/pycoral/issues/81

https://github.com/ros2/rclpy/issues/1194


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



Para saber cómo se ha llevado a cabo el conseguir la versión v2 de la IA, [aquí](https://github.com/RoboticsURJC/tfg-jlopez/wiki/Aprendizaje-Autom%C3%A1tico#v2-de-la-ia-google-coral-usb-accelerator) puedes encontrar toda la información.

A día 19/09 el intentar ejecutar todo a la vez generaba problemas de bloqueos y he decidido darle a la cámara más prioridad que al resto de nodos para ejecutar (parece que va bien) 

```bash 
renice -n <valor de nice> -p <PID del proceso a cambiar>
``` 

El valor de nice es de -20 (menos majo) a 19 (más majo)


A 25/09 nice ya NO HACE FALTA, era un problema del nodo de la cámara que estaba publicando imágenes de 640x480 en vez de 192x192 que es con las que trabaja el modelo.  \camera_tf2 y \camera_tf3 lo tienen solucionado y ya se puede ejecutar tantto el launcher como la cámra todo junto

### v2 del filtro de imagen 

Esta implementación está dentro de **camera_tfv3_node**.

```bash python 

def extract_pothole_contour(self, pothole_mask, resized_frame):
        # La máscara está a 48x48 pero es necesario convertirlo a la imagen quese usa de 192x192
        scale_factor = 192 / 48

        # Binarizar la máscara del bache: los píxeles que estén por debajo del umbral que 
        # es 0.6 se fijan a 0
        _, binary_mask = cv2.threshold(pothole_mask, 0.6, 1, cv2.THRESH_BINARY)

        # De esa máscara binarizada, se encuentran los contornos 
        contours, _ = cv2.findContours(binary_mask.astype(np.uint8), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

        # Se hace una copia de la image que se pasapor argumento que es de 192x192
        img_with_contours = resized_frame.copy()
        # Se inicializa el contorno más grande a None ya que no se ha encontrado todavía ninguno
        largest_contour = None
        # Se inicializa el área a 0 ya que todavía no hay ninguna área calculada
        largest_area = 0

        for cnt in contours:
            # Escalar los contornos al tamaño correcto: como los contornos se han sacado de la imagen de 48x48, es
            # necesario reescalarlos, en este caso x4, para que se acople bien sobre la imagen de entrada 192x192
            cnt = cnt.astype(np.float32) * scale_factor

            # Calcular el área del bache
            area = cv2.contourArea(cnt)
        
            # Filtrar contornos pequeños
            if area > 200:
                # Mantener el contorno más grande
                if area > largest_area:
                    largest_area = area
                    # Convierte los valores del contorno cnt al tipo de dato entero de 32 bits
                    largest_contour = cnt.astype(np.int32)

        # Dibujar solo el contorno más grande
        if largest_contour is not None:
            cv2.drawContours(img_with_contours, [largest_contour], -1, (0, 255, 0), 2)
            # Convertir a una lista de píxeles (x, y)
            contour_pixels = largest_contour.reshape(-1, 2) 
            print(f"Píxeles del contorno más grande: {contour_pixels}")
  
        # Devuleve la imagen copia a la original dibujada el contorno del área más grande detectada por cada fotograma
        return img_with_contours
```

Imágenes que demuestran el código expuesto: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/opencv2_v3.png" width="40%" height="40%">
</p>

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/opencv_v3.png" width="40%" height="40%">
</p>

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/pixeles_v3tflite.png" width="40%" height="40%">
</p>

#### Tabla de pruebas

| Lugar        |  Sin bache | Con bache | 
|--------------|------------|-----------|
| Carretera    | 0.16-0.24  | 0.54      |
| Mesa marrón  | 0.16-0.24  | 0.54      |
| Patio        |            |           | 
| Calle        |            |           | 
  


 
## Pines GPIO (motores)

sudo apt-get update
sudo apt-get install rpi.gpio-common python3-pigpio python3-gpiozero python3-rpi.gpio

Fuente de información: https://cms.gutow.uwosh.edu/Gutow/useful-chemistry-links/software-tools-and-coding/computer-and-coding-how-tos/allowing-access-to-gpio-i2c-and-spi-on-pi-under-ubuntu-20.04


### Botonera

La lógica que sigue esta versión es que la interfaz web va publicando a través del topic **/motor_controller** en función de las distintas direcciones: "forward", "backward", "right", "left" y "stop". Esto dependerá del botón que se pulse en la botonera. La lógica está explicada [aquí](https://github.com/RoboticsURJC/tfg-jlopez/wiki/ROS2-FOXY#hri)

Para procesar el tipo de dirección que se pedía por la interfaz web es necesario tratarlos y para ello se creó un nodo **motors_controller_web_node** que se suscribe a **/motor_controller** y usa la lógica definida en [motores (hardware)](https://github.com/RoboticsURJC/tfg-jlopez/wiki/Motores#software) para el movimiento de los motores; a excepción de girar a la izquierda que tuve que usar lo siguiente: 

```bash 
  
 # motor izquierdo
 self.servos[0].ChangeDutyCycle(1) 
 # motor derecho
 self.set_servo_angle(0, self.servos[1])
```

No terminaba de entender por qué solo fallaba el motor izquierdo y el derecho sí seguía bien la lógica.


## GPS

GPS documentación oficial: https://www.raspberrypi.com/documentation/computers/configuration.html

Para configurar el **puerto serie** para poder leer datos del GPS he tenido que crear/modificar los siguientes datos: 

- Ubuntu 20.04 tiene el problema de que si antes de conectar la placa, tiene conectado algo al puerto serie por defecto (pines GPIO14 y GPIO15) NO ENCENDERÁ y se quedará pillada. SOLUCIÓN: desconectar el GPS antes de conectar la placa y cuando estés usándola, ya conectarla. 

- Es necesario crear un fichero de udev rules para el puerto que quieras usar (típicamente ttyAMA0): 

```bash 
sudo nano /etc/udev/rules.d/99-ttyAMA0.rules
```

Recarga las udev rules

```bash 
sudo udevadm control --reload-rules
sudo udevadm trigger
```
- Instalar raspi-config siguiendo [este tutorial](https://github.com/EmilGus/install_raspi-config/tree/master) y fijar las opciones del puerto serie, descritas previamente [aquí](https://github.com/RoboticsURJC/tfg-jlopez/wiki/M%C3%B3dulo-GPS#software-necesario)

- Los siguientes ficheros tienen que contener la siguiente información: 


```bash 

 cat /boot/firmware/config.txt 
# Please DO NOT modify this file; if you need to modify the boot config, the
# "usercfg.txt" file is the place to include user changes. Please refer to
# the README file for a description of the various configuration files on
# the boot partition.

# The unusual ordering below is deliberate; older firmwares (in particular the
# version initially shipped with bionic) don't understand the conditional
# [sections] below and simply ignore them. The Pi4 doesn't boot at all with
# firmwares this old so it's safe to place at the top. Of the Pi2 and Pi3, the
# Pi3 uboot happens to work happily on the Pi2, so it needs to go at the bottom
# to support old firmwares.

[pi4]
kernel=uboot_rpi_4.bin

[pi2]
kernel=uboot_rpi_2.bin

[pi3]
kernel=uboot_rpi_3.bin

[pi0]
kernel=uboot_rpi_3.bin

[all]
device_tree_address=0x03000000

[pi4]
max_framebuffers=2
arm_boost=1

[all]
# Enable the audio output, I2C and SPI interfaces on the GPIO header. As these
# parameters related to the base device-tree they must appear *before* any
# other dtoverlay= specification
dtparam=audio=on
dtparam=i2c_arm=on
dtparam=spi=on

# Comment out the following line if the edges of the desktop appear outside
# the edges of your display
disable_overscan=1

# If you have issues with audio, you may try uncommenting the following line
# which forces the HDMI output into HDMI mode instead of DVI (which doesn't
# support audio output)
#hdmi_drive=2

# Config settings specific to arm64
arm_64bit=1
dtoverlay=dwc2

[cm4]
# Enable the USB2 outputs on the IO board (assuming your CM4 is plugged into
# such a board)
dtoverlay=dwc2,dr_mode=host

[all]

# The following settings are "defaults" expected to be overridden by the
# included configuration. The only reason they are included is, again, to
# support old firmwares which don't understand the "include" command.

enable_uart=1
cmdline=cmdline.txt

include syscfg.txt
include usercfg.txt

start_x=1
```

```bash 
cat /boot/firmware/cmdline.txt 
elevator=deadline net.ifnames=0 dwc_otg.lpm_enable=0 root=LABEL=writable rootfstype=ext4 rootwait fixrtc quiet splash cfg80211.ieee80211_regdom=GB
```

```bash 
cat /boot/firmware/usercfg.txt 
# Place "config.txt" changes (dtparam, dtoverlay, disable_overscan, etc.) in
# this file. Please refer to the README file for a description of the various
# configuration files on the boot partition.
dtoverlay=pi3-disable-bt
```

```bash 
 cat /boot/firmware/syscfg.txt 
# This file is intended to be modified by the pibootctl utility. User
# configuration changes should be placed in "usercfg.txt". Please refer to the
# README file for a description of the various configuration files on the boot
# partition.

enable_uart=1
dtparam=audio=on
dtparam=i2c_arm=on
dtparam=spi=on
cmdline=cmdline.txt
```

Comandos lanzados igual que en ROS2 Humble para que funcione, actualizando el .html para que por cada ubicación, añada un marcador. Aquí puedes ver los resultados: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/gps_detected.png"
 width="60%" height="60%">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/interfazupdated.png"
 width="60%" height="60%">
</p>

## HRI 

Me he basado en [este código](http://wiki.ros.org/roslibjs/Tutorials/BasicRosFunctionality)

Para hacer funcionar la interfaz gráfica se ha creado una nueva versión que incluye una botonera para controlar los motores y que al mismo tiempo aparezca la posición GPS: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/hri_v2.png"
 width="60%" height="60%">
</p>

Todo el código está en [index.html](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/ros2/index.html). 
La botonera está hecha para que funcione si pulsas con el dedo o si pulsas con el ratón. Se ha cambiado a usar **Onpointer*** que abarca las 2 opciones. 

Si cuando abres firefox te encuentras el siguiente error cuando pulsas sobre el mapa de la interfaz web: Mouse ... deprecated... Es un error del propio firefox. [Aquí](https://github.com/Leaflet/Leaflet/issues/7078) puedes ver de qué te hablo.


Además, tuve problemas que se quedaba pillado los botones al pulsarlos como el siguiente video:

<a href="https://www.youtube.com/watch?v=tXivjlX5Qio">
    <img src="https://img.youtube.com/vi/tXivjlX5Qio/mqdefault.jpg" alt="">
</a>

Lo solucioné: 

<a href="https://www.youtube.com/watch?v=gKOJLOFwMcQ">
    <img src="https://img.youtube.com/vi/gKOJLOFwMcQ/mqdefault.jpg" alt="">
</a>


El problema era que estaba usando **setInterval** en vez de **setTimeout**. Las diferencias las explican [aquí](https://www.youtube.com/watch?v=fcB-ShJmUxk). Setinterval se repite infinitamente (más riesgo que se quede en bucle y no salga) y SetTimeout sólo se repite una vez. 

Javascript es el lenguaje usado para crear la interfaz web. Este lenguaje se compone por un único hilo de ejecución síncrono que únicamente salen de esa cola de ejecución y pasa a "terceros" cuando se ejecuta **SetInterval** o **SetTimeout**. 

También he cambiado la **IP puesta directamente** por el **hostname** y el puerto que se está buscando para que cualquier dispositivo que esté en la misma red que quiera usar el mismo puerto pueda usarlo ( y facilitar cuando hace pruebas en exterior). 
  

Otra cosa que he añadido es el **favicon** usando el [siguiente](https://favicon.io/favicon-generator/) enlace.

## TOPICS CREADOS Y USADOS 


| Nombre Nodo            |  Publica |  Suscribe | Descripción | 
|------------------------|----------|-----------|-------------|
| Camera                 | /camera   | No    |   imagen normal    |
| Camera_pinhole         | /camera_pinhole   | No    |   imagen normal + puntos rosas + pinhole    |
| Camera_tf1             | /camera_tf1 + /pothole_detected  | No    |   imagen normal + v1 IA (CPU) + string "Yes" or "No" |
| Camera_tf2             | /camera_tf2 + /pothole_detected  | No   | imagen normal + v2 IA (Google Coral) + string "Yes" or "No" |
| Camera_tf3             | /camera_tf3 + /pothole_coords  | No   | imagen normal + v2 IA (Google Coral) + array con las coordenadas del plano cámara en píxeles en el formato 192x192 |
| Camera_pinholev2         | /area_calculated   | /pothole_coords    |   imagen normal + se suscribe a las coordenadas de la cámara de 192x192 + se convierte cada punto a imágenes de 640x480 ya que la imagen del modelo pin hole tiene esas dimensiones + se aplica el modelo pin hole + se calcula el área en mm² usando el método "shoelace"  y se publica        |
| GPS                    | /gps_data     | No |   datos de posición y localización    |
| Motors_controller      | No   | /pothole-detected    |   Se mueve todo el rato hasta que detecta bache   |
| Motors_controller_web  | No  | /move_controller    |   Se mueve según la botonera web    |

Plataforma web -> publica: /move_controller, suscribe: /gps_data /area_calculated (sólo se pone un marcador sobre la pantalla cuando se detecta el bache, se obtiene las coordenadas y su área) 

## TODO JUNTO

Al lanzarse el launcher, cmera_tfv3 y camer_pinholev2. Así es como luce todo junto:

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/junto1.png"  width="80%" height="80%">
</p>

Los valores obtenidos se asemejan a la realidad. El área de este bache si fuera rectángulo sería de 4950 mm² (110 mm x 45 mm) pero según se ha detectado el contorno, es coherente que el valor sea de 4 cifras y que no se acerque al valor rectangular.

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/junto2.png"  width="80%" height="80%">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/junto3.png"  width="80%" height="80%">
</p>
Los valores obtenidos se asemejan a la realidad