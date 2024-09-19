HRI (Human-robot interaction) o también conocido en español como interacción humano-robot. Es importante definir en el proyecto el tipo de interacción que tiene que existir en este robot y yo creo que para el objetivo final debe ser como **teleoperado**.

Para profundizar en la explicación y los tipos que existen, me he basado en las siguientes fuentes: [fuente 1](https://journals.sagepub.com/doi/full/10.1177/0018720816644364) y [fuente 2](https://en.wikipedia.org/wiki/Human%E2%80%93robot_interaction).

Para poder conseguir que el robot sea teleoperado, es importante crear una interfaz sencilla para poder manejarlo. Sin embargo, no es tarea fácil ya que es necesario instalar y configurar el servidor web en la Raspberry Pi y poder crear un entorno gráfico sencillo para el usuario. El objetivo final sería crear una app y poder controlar el movimiento del robot desde ella. 


## Instalación y Configuración de un Servidor Web en Raspberry Pi

- Paso 1, actualiza la lista de paquetes disponibles e instala las actualizaciones disponibles:

```bash
sudo apt-get update
sudo apt-get upgrade
```
- Paso 2: Instalar Apache y PHP

**¿Qué es Apache?**

El servidor HTTP Apache es **un servidor web HTTP de código abierto**, para plataformas Unix, BSD, GNU/Linux, Microsoft Windows, Macintosh y otras, que implementa el protocolo HTTP/1.1 y la noción de sitio virtual según la normativa [RFC 2616](https://tools.ietf.org/html/rfc2616).

[**¿Qué es PHP?**](https://www.php.net/manual/es/intro-whatis.php)

```bash
sudo apt install apache2 php libapache2-mod-php
```

- Paso 3: Reiniciar Apache

Reinicia el servidor Apache para asegurarte de que se carguen los cambios:

```bash
sudo /etc/init.d/apache2 restart
```

- Paso 4: Otorgar Permisos

```bash
sudo chown www-data:www-data /var/www/html/
```
Otorga permisos a la carpeta /var/www/html:

```bash
sudo chmod 775 /var/www/html/
```

Añade el usuario pi al grupo www-data:

```bash
sudo usermod -a -G www-data pi
```
- Paso 5: Editar el Archivo sudoers

Edita el archivo sudoers para otorgar permisos adicionales al grupo www-data:

```bash
sudo visudo
```
Agrega la siguiente línea al final del archivo:

**www-data ALL=(root) NOPASSWD:ALL**

- Paso 6: Reiniciar el Servidor

```bash
sudo /etc/init.d/apache2 restart
```

- Paso 7: Prueba desde el Navegador Web

Prueba la configuración desde tu navegador web colocando en la URL la IP de tu Raspberry Pi. Por ejemplo:

```arduino
http://192.168.5.75/
```
- Paso 8: Crear un Archivo de Prueba

```bash
sudo nano /var/www/html/hola_mundo.php
```

Agrega el siguiente código en el archivo, cierra y guárdalo:

```php
<?php
echo "HOLA MUNDO DESDE RASPBIAN";
?>
```

- Paso 9: Acceder al Archivo de Prueba


```arduino
http://192.168.5.75/hola_mundo.php
```
Deberías ver la salida "HOLA MUNDO DESDE RASPBIAN".


Estos pasos los he seguido gracias al [siguiente tutorial](https://www.youtube.com/watch?v=X3XhnxZ5QpI).

## Creación del entorno gráfico

A partir de este tutorial, lo quiero aplicar para crear la interfaz gráfica. Casualmente, la misma fuente de información que buscaba también [tiene un ejemplo parecido](https://www.youtube.com/watch?v=7tQdtkq5tEo) que yo terminaré adoptando a mi manera. 

Internamente el proyecto funciona así (descripción obtenido del tutorial): 

_Desde un dispositivo móvil por ejemplo una tablet o un celular nos conectamos al navegador web, haciendo petición al servidor web, que está instalado en la Raspberry PI, el cual nos responderá con una interfaz de control, que cuenta con 5 botones, avanza, izquierda, derecha, retrocede y detenido; entonces por ejemplo cuando damos clic en el botón adelante, este se conecta internamente con PHP a través de jQuery-Ajax, donde PHP ejecuta el script de Python llamado avanza.py, el cual envía las señales al puente H, para poner en marcha los dos motores en un mismo sentido, y este mismo proceso se repite cuando habilitamos los demás botones-estados._


Todos los códigos para que funcionen como aplicación web tienen que estar almacenadas en **/var/www/html** ya que Apache tiene definido que se encuentren en ese path. Además, para tener los cambios localizados en el repo, he decidido incluirlo en [control](https://github.com/RoboticsURJC/tfg-jlopez/tree/main/code/control).

Los comandos que uso para ir probando los cambios en el servidor web son (y se puede ver este path en concreto): 

```bash
pi@raspberrypi:~/Desktop/tfg-jlopez/code/control $ sudo rm -rf /var/www/html/control/*
pi@raspberrypi:~/Desktop/tfg-jlopez/code/control $ sudo cp  -r *  /var/www/html/control
```

En mi caso he hecho las siguientes versiones: 

### - Versión 1

Como primera versión he decidido crear las diferentes imágenes para mejorar el entorno gráfico y el resultado final sería este:

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/HRI/HRI_v1.png" width="40%" height="40%">
</p> 

Además, he asignado el código de [testing_motors3.py](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/motors/testing_motors3.py) a la aplicación web como primera versión. Sin embargo, el movimiento obtenido no es el deseado: solo se mueve 1 segundo por cada vez que se pulsa y no cambia si antes de ese segundo se pulsa otra tecla. El objetivo ideal sería que el movimiento fuese continuo y se pudiese cambiar instantáneamente cuando se pulse otra tecla.

**Video demostración de esta versión:**
<p align="center">
  <a href="https://www.youtube.com/watch?v=Qvlo8doR_aU">
    <img src="https://img.youtube.com/vi/Qvlo8doR_aU/mqdefault.jpg" alt="Comprehensive Markdown Crash Course">
  </a>
</p>

### - Versión 2
En esta segunda versión he decidido mejorar el movimiento de los motores y por ello todo está documentado [allí](https://github.com/RoboticsURJC/tfg-jlopez/wiki/Motores). A nivel de la propia interfaz no he tocado nada.

**Video demostración de esta versión:**
<p align="center">
  <a href="https://www.youtube.com/watch?v=WHMJBj0a4j0">
    <img src="https://img.youtube.com/vi/WHMJBj0a4j0/mqdefault.jpg" alt="Comprehensive Markdown Crash Course">
  </a>
</p>

#### Incluir favicon

He incluido un favicon al entorno gráfico para solucionar el problema de la interfaz en el entorno gráfico. 
He usado las siguientes fuentes: [fuente 1](https://appwrk.com/resolving-favicon-ico-404-errors) y [fuente 2](https://www.youtube.com/watch?v=HXXfGD54vqY)


# HRI Usando ROS2

Cuando se decidió usar HRI usando ros2 se decidió documentar todo en los siguientes enlaces: 

https://github.com/RoboticsURJC/tfg-jlopez/wiki/ROS2-HUMBLE

https://github.com/RoboticsURJC/tfg-jlopez/wiki/ROS2-FOXY
