Para este proyecto he decidido comprar el módulo **NEO 6M V2** como módulo GPS.

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/gps/GPSNEO6MV2.jpeg">
</p> 

Este módulo fue adquirido en [Amazon](https://www.amazon.es/dp/B088LR3488?ref=cm_sw_r_mwn_dp_4PA5Z4MX9MZZAKGSJ97G&ref_=cm_sw_r_mwn_dp_4PA5Z4MX9MZZAKGSJ97G&social_share=cm_sw_r_mwn_dp_4PA5Z4MX9MZZAKGSJ97G&language=en_US)

## Funcionamiento del GPS

El receptor GPS usa la diferencia de tiempo entre la transmisión y la recepción para calcular la distancia. El receptor debe tener en cuenta los retrasos en la propagación o en la disminución de la velocidad de la señal producidos por la ionosfera y la troposfera. Conociendo horario y la posición de 3 satélites (trilateración) el receptor puede calcular su posición en los ejes x,y,z.

Informacion más completa [aquí](https://www.gps.gov/spanish.php)

[Poster educativo](https://www.gps.gov/multimedia/poster/poster-web.pdf) 


## Esquema de conexiones

Sabiendo que para hacer funcionar el sensor necesitamos usar el puerto serie, tenemos que encontrarlo en la raspberry: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/gps/rasp_serial_diagram.png" width=40% height=40%>
</p> 

La imagen pertenece a esta [web](https://solectroshop.com/es/content/60-5-pines-gpio-y-su-programacion)
Seguidamente se puede hacer la conexión física. Aqui puedes ver un esquema de toda la conexión: 
<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/gps/gpssketch_bb.jpg" width=40% height=40%>
</p> 

El módulo GPS no se incluye directamente desde [Fritzing](https://fritzing.org/), hay que descargarlo desde internet. Puedes encontrarlo [aquí](https://fritzing.org/projects/neo6mv2-gps-module). Descárgalo, cárgalo y desde el apartado de **protoboard** podrás ver el módulo.

**Si se enciende el led azul, significa que el sensor funciona y recibe datos.**

## Software necesario

### Puerto serie

Una vez conectado el sensor a la placa, es necesario configurar el puerto serie de la Raspberry pi ([fuente 1](https://www.youtube.com/watch?v=TCtx0M9uVG8) y [fuente 2](https://sparklers-the-makers.github.io/blog/robotics/use-neo-6m-module-with-raspberry-pi/)): 

- Abre raspberry config: 
```bash 
sudo raaspi-config
```
Ve a interfacing Options -> Serial (deshabilitar login shell -> no y habilitar el serial interface -> yes) -> aceptar
- Es necesario editar **/boot/config.txt**:
```bash 
sudo nano /boot/config.txt
```
Al final de este fichero hay ue añadir las siguientes líneas: 

```bash 
dtparam=spi=on
dtoverlay=pi3-disable-bt
core_freq=250
enable_uart=1
force_turbo=1
```
- Reinicia la pi: 
```bash 
sudo reboot
```


## Visualización en Google Maps





Para obtener toda esta información, me he basado en las siguentes fuentes: [fuente 1](https://www.youtube.com/watch?v=3ysOqliO6F8) y [fuente 2](https://agelectronica.blog/2023/03/03/crea-tu-propio-gps-neo-6m-con-raspberry-pi/).

