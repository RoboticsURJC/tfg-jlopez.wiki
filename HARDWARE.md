### Materiales

<p align="center">
  <a href="https://www.raspberrypi.com/products/camera-module-v2/">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/materials/campi.png" width="20%" height="20%">
  </a>
  <a href="https://www.parallax.com/product/parallax-standard-servo/">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/materials/parallax.png" width="10%" height="10%">
  </a>
  <a href="https://www.raspberrypi.com/products/raspberry-pi-4-model-b/">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/materials/raspberrypi4.png" width="25%" height="25%">
  </a>
</p>

(faltan algunos materiales)

Montaje Completo

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/modelocompleto_bb.jpg" width="60%" height="60%"
</p>

#### Raspberry pi 4 

<details>
<summary>Aquí encontrarás toda la información sobre la placa</summary>

<br></br>

**Sistema Operativo**

Cuando recibí el kit de la Raspberry pi 4 estaba instalado **raspbian Buster** y el proyecto se está realizando en ese sistema operativo hasta el día de hoy (26/06/2024). 

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/os/os_buster.png" width="30%" height="30%">
</p>

Sin embargo, cuando me he dado cuenta, he actualizado el sistema operativo a **raspbian bookworm** que es el último vigente y dentro de cada apartado estará explicado en qué versión están hechas las cosas: si buster o bookworm.

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/os/os_bookworm.png" width="30%" height="30%">
</p>


**Problema con los pines de 5V**

Para poder solventar este problema ya que los motores necesitan de 4 a 6 V, y hay 3 motores y la placa dispone sólo de 2 pines, usaré un [empalme](https://www.youtube.com/watch?v=1XlEbevsUgQ)

Resultado final: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/empalme_cables.jpg" width="20%" height="20%">
<br>
  Empalme ya funcionando con el robot.
</p>

Finalmente, Julio me recomendó quitar el empalme debido a que los motores se pueden quedar sin amperaje. 

Mientras el robot no esté diseñado en 3D, se ha decidido usar una caja de plástico con velcro en la parte inferior para sujetar la placa y así el cable de la cámara no quede tirante. 

</details>

#### Motores
<details>
<summary>Aquí encontrarás toda la información sobre los motores</summary>

<br></br>
[Información completa](https://github.com/RoboticsURJC/tfg-jlopez/wiki/Motores)
</details>

#### Cámara
<details>
<summary>Aquí encontrarás toda la información sobre la cámara</summary>

<br></br>
[Información completa](https://github.com/RoboticsURJC/tfg-jlopez/wiki/C%C3%A1mara)
</details>

#### Módulo GPS
<details>
<summary>Aquí encontrarás toda la información sobre el módulo GPS</summary>

<br></br>
[Información completa](https://github.com/RoboticsURJC/tfg-jlopez/wiki/M%C3%B3dulo-GPS)
</details>


### Estructura
El robot inicialmente venía con la siguiente estructura: 
<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/Original.png">
</p>

Sin embargo, para el desarrollo del proyecto necesitaba que la disposición de la cámara fuese hacia abajo para poder profundizar con el modelo pinhole y debido a problemas a lo largo del desarrollo he tenido que modificar la estructura que finalmente ha quedado así: 

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/Newmetalstructure.jpg" width="20%" height="20%">
</p>


Para sujetar todos los elementos, se ha usado aluminio y la caja que hay sobre la placa es de plástico. Cuya finalidad es para que los elementos que hay sobre ella no se puedan dañar. 

Sin embargo, el objetivo final de todo esto es que la estructura completa sea hecha por impresión 3D para que cualquiera pueda imprimirla y usarla sin necesidad de otro material. 


#### Impresión 3D
Para poder conseguir la impresión 3D, he decidido usar [FreeCad](https://www.freecad.org/) y [Cura](https://ultimaker.com/es/software/ultimaker-cura/) 

Primero de todo, es necesario medir con un calibre las dimensiones de los materiales: 

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/calib1.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/calib2.jpeg" width="20%" height="20%">
</p>

Del robot he podido obtener los siguientes planos en 2D: 

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/planos/planos1.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/planos/planos2.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/planos/planos3.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/planos/planos4.jpeg" width="20%" height="20%">
</p>


Boceto realizado en papel: 

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/planos/boceto_papel.jpeg" width="20%" height="20%">
</p>

Maqueta que he ido realizando en cartón (con todos sus detalles): 

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/carton/boceto_carton1.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/carton/boceto_carton2.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/carton/boceto_carton3.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/carton/boceto_carton4.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/carton/boceto_carton5.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/carton/boceto_carton6.jpeg" width="20%" height="20%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/carton/boceto_carton7.jpeg" width="20%" height="20%">

</p>

##### Versión 1: 
Estas son algunas imágenes que he ido captando según iba desarrollando el modelo completamente unido

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/base_measures.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/base.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/base2.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/base_complete.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d1.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d2.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d3.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d4.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d5.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d6.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d7.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d8.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d9.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d10.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d12.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/3d13.png" width="50%" height="50%">
</p>

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/pieza-base.gif" width="40%" height="40%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/pieza2.gif" width="40%" height="40%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/pieza3.gif" width="40%" height="40%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/diseno3D/completaunida.gif" width="40%" height="40%">
</p>

He tenido problemas de impresión así que tengo que cambiar la lógica de diseño. Ahora tengo que hacer una segunda versión pero separando la pieza en varias partes.

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/unido/impreso/piezav1error.jpeg" width="40%" height="40%">
</p>

##### Versión 2: 

Decidí partir el diseño en varias partes:

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/3d11.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/3d14.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/3d15.png" width="50%" height="50%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/3d16.png" width="50%" height="50%">
</p>

Sin embargo, a la hora de imprimir tuve muchos problemas con la impresora que estaba usando que se trataba de una Ultimaker 2+. 

<p align="center">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoIES/impresion.jpeg" width="40%" height="40%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoIES/impresion2.jpeg" width="40%" height="40%">
    <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoIES/impresion3.jpeg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoIES/torcido.jpg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoIES/camarav1.jpg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoIES/camarav2.jpg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoIES/base2.jpg" width="40%" height="40%">
</p>

Estos eran los valores de CURA que usé para la impresión:

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/cura/ajustes1.png" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/cura/ajustes2.png" width="40%" height="40%">
</p>
* Custom Julia ABS. Estos ajustes eran de un rollo de ABS que había en el instituto cuando llegué.

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/cura/absjulia.png" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/cura/absjulia2.png" width="40%" height="40%">
</p>


* [ABS smartfill Julia](https://www.amazon.es/SMARTFIL-Filamento-impresi%C3%B3n-Acabado-acetona/dp/B07CKYFD5Q/ref=mp_s_a_1_20_sspa?crid=2O5UCFT9F4EWQ&dib=eyJ2IjoiMSJ9.3wZ6gqF6urjAwhjHsGqun1n6fQZHiW6ZCaUT2bKzbGpoe9L7tjyjwgu6VGfqeGJqX3uRi1Us6NwocBJYdLmpTS18EuSpuy2Ek4ghy8HPW2kEmZfKJywxA7ixuL5aVo9gZCBoHPlWrVY96LexAEkJh9-e9u_oVc4KWEDz42dlsic5ryDey168PZWGSxynEWvCREjv5KAGC6mK-_Wmq2cT-w.M9THiUj60wD1KBaeGMID2GjocsE65D541t732HL32ao&dib_tag=se&keywords=filamento+3d+3mm+abs&qid=1720517370&sprefix=filamento+3d+3mm+abs%2Caps%2C134&sr=8-20-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9waG9uZV9zZWFyY2hfbXRm&psc=1). Como del rollo que había en el instituto quedaba poco, decidí comprar otro rollo. Estos son los ajustes, según las expecificaciones: 


<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/cura/smartfillv1julia.png" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/cura/smartfillv1julia2.png" width="40%" height="40%">
</p>

* ABS smartfill Julia v2. Como no conseguía hacer las piezas completamente, decidí cambiar de configuración  

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/cura/smartfillv2julia.png" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/cura/smartfillv2julia2.png" width="40%" height="40%">
</p>



Finalmente, tras muchos intentos fallidos, opté por pedir a que alguien externo lo imprimiese y demostrarme a mí misma que yo no era el problema. Mi compañero y amigo Gonzalo Vega me lo pudo imprimir sin problemas con un acabado azul precioso.

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/setcompleto.jpeg" width="40%" height="40%">
</p>

### Descripción detallada de la versión final funcional

La finalidad del diseño de este robot es que cualquiera se lo pueda imprimir y poder utilizarlo. Como he hecho varias piezas porque el diseño conjunto completo se dificultaba mucho para poder imprimirlo. A continuación, explicaré cada parte que se encuentran en el partado [diseño](https://github.com/RoboticsURJC/tfg-jlopez/tree/main/design) (lo que hay en las subcarpetas son versiones antiguas):


#### Pieza base
Esta parte es la que se encuentran los motores de las ruedas y de la cámara. También, he diseñado un rectángulo para poner la [rueda loca](https://www.amazon.es/dp/B0BZZCJJT8?ref=cm_sw_r_mwn_dp_N64JV6SGENWN4YPSD849&ref_=cm_sw_r_mwn_dp_N64JV6SGENWN4YPSD849&social_share=cm_sw_r_mwn_dp_N64JV6SGENWN4YPSD849&language=es-ES) que va pegada.

Los 4 rectángulos que hay en los lados de la parte superior, se usa para poder pasar los cables y que no quede feo estéticamente desde fuera. 
Los 4 círculos son para poner posteriormente los tornillos y sujetar la parte superior. 

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/base/basetraserasin.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/base/basevistainferiorsin.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/base/basevistaladosin.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/base/basevistalateralsin.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/base/basevistasuperiorsin.png" width="50%" height="50%">
</p>
<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/base/basevistalateralcon.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/base/basevistainferiorcon.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/base/basedetallestornillos.png" width="50%" height="50%">
</p>

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/base/base.gif">
</p>

Tras usar la impresora, la pieza ha quedado así: 
<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/piezabolaloca.jpeg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/motor.jpeg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/motor2.jpeg" width="40%" height="40%">
</p>

#### Pieza cámara
La cámara va sujeta de forma diagonal, ya que no hace falta poner los 4 tornillos. Esto ocure tanto en la parte de la cámara como en la base del servo que usa. 

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/camara/camera1sin.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/camara/camera2sin.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/camara/camera3sin.png" width="50%" height="50%">
</p>

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/camara/camera1con.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/camara/camera2con.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/camara/camera3con.png" width="50%" height="50%">
</p>

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/camara/camara.gif">
</p>
Tras imprimir, la pieza ha quedado así: 

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/camara.jpeg" width="40%" height="40%">
</p>

#### Pieza sujección trasera
He creado esta prolongación que va fija con un tornillo para evitar que la batería se salga si el terreno no es regular. 
Tras imprimir y ensamblar la pieza, ha quedado así: 

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/partetrasera.jpeg" width="40%" height="40%">
</p>

#### Pieza batería
Esta pieza está diseñada para alojar en su interior una [powerbank](https://buy.mi.com/es/item/3202200053) y he cread unas aberturas para poder sacar la powerbank cuando sea necesaria. 

Los huecos laterale son para almacenar los cables y poder unir esta pieza con la base. 

En su parte superior, hay 12 agujeros para poder ensamblar con tornillos: raspberry pi, módulo GPS y la antena. 


<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/bateria/bateria1.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/bateria/bateria2.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/bateria/bateria3.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/bateria/bateria4.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/bateria/bateria5.png" width="50%" height="50%">
</p>

Tras imprimir, la pieza ha quedado así en su conjunto: 

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/sacarbateria.jpeg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/bateria3.jpeg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/hueco.jpeg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/bateria2.jpeg" width="40%" height="40%">
</p>

#### Imagen pieza completa

Tras haber explicado cada pieza, es momento de unir todas las partes tanto en el mundo real como en 3d (Freecad).  

Para el módulo GPS ha sido necesario soldar los pines a la placa y para la antena, se ha tenido que aumentar el radio de la pieza a 1 mm.

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/soldar.jpeg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/soldar2.jpeg" width="40%" height="40%">
</p>

Finalmente, el robot ensamblado ha quedado así en Freecad. Algunos componentes de la imagen (aparte de las 4 piezas principales: soporte cámara, base, soporte batería y sujección trasera) los he tenido que diseñar yo (ruedas, rueda loca, bateria, hama, tuerca y antena GPS) pero otros componentes (tornillos M2 10,12 y 16, Raspberry pi, cámara, motores y arandelas) los he sacado de [Freecad library](https://github.com/FreeCAD/FreeCAD-library/tree/master). El módulo GPS lo he sacado de [Thinkercad](https://www.tinkercad.com/things/6etb23HSw0w-gy-neo6mv2-neo-6m) que he importado su stl en Freecad y lo he podido editar. El robot completo se puede encontrar [aquí](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/design/robotcompleto.FCStd)
 
<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/completo1.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/completo2.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/completo3.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/completo4.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/completo5.png" width="50%" height="50%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/completo6.png" width="50%" height="50%">
</p>


<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/diseno3D/completo.gif">
</p>

Tras ensamblarlo completamente, el robot ha quedado así: 

<p align="center">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/lateral.jpeg" width="40%" height="40%">
 <img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/design/3d/separado/impresoGonzalo/robotmontadocompleto.jpeg" width="40%" height="40%">
</p>

#### Precio impresión 

Tras haber vivido que no podía trabajar con la impresora del instituto y la de la universidad estaba rota, me tuve que ver en la situación de buscar ayuda externa. Me lo pudo imprimir un amigo y compañero de la carrera pero estuve consultando en distintas empresas y el precio era el siguiente: 

| Empresa          | Precio Total |
| ---------------  | ------------ | 
| Overextrusion    | 50€          | 
| Xometry          | 59,09€       |
| Protolabs        | 684,66€      | 
| Artenea          | 75€          | 
| Acfprint3d       | 80€          |
| 3d creaciones    | 55€          |  


#### Tornillos usados

| Motores              | Cámara (base)      | Cámara (cámara)     | Placa Raspberry PI   | Placa GPS            | Antena GPS           |
| -------------------- | ------------------ | ------------------- | -------------------- |--------------------- |--------------------- |
| 3x4 tornillos M2 10  | 2 tornillos M2 10  | 2 tornillos M2 12   | 4 tornillos M2 12    | 4 tornillos M2 16    | 4 tornillos M2 16    | 
| 3x4 tuercas          | 2 tuercas          | 2 tuercas           | 4 tuercas            | 4 tuercas            | 4 tuercas            |
| 3x4x2 arandelas      | 4 arandelas        | (4x2)+4 arandelas   | 4 Hama beads blancas | 8 arandelas          | 4 Hama beads blancas |
|                      |                    |                     |                      | 4 Hama beads blancas |                      |


| Sujección entre placas | Sujección trasera |
| ---------------------- | ----------------- | 
| 4 tornillos M2 16      | 1 tornillo M2 12  | 
| 4 tuercas              | 1 tuerca          |
| 8 arandelas            | 2 arandelas       |  




#### Fuentes de información:

Tutoriales en los que me he basado:

- **Aprender sobre FreeCad**: [Obijuan](https://www.youtube.com/watch?v=2_DbFzFV9D4&list=PLmnz0JqIMEzWQV-3ce9tVB_LFH9a91YHf), [FreeCad par ingenieros](https://www.youtube.com/watch?v=4zp2DrWv8Wk&list=PLEpca2UUEwQeHp33w36SCzmCz_KKzaMKr&index=10)

De ambos canales todos sus videos son muy buenos
- **Bisagras**: [bisagra fusion 360](https://www.youtube.com/watch?v=PSznLz01a3E)
- **Shape binders**: [shape binder](https://www.youtube.com/watch?v=MCY5IrWrHrU)
- **Planos inclinados**:[plano inclinado](https://www.youtube.com/watch?v=T4hKW1mLrCw)