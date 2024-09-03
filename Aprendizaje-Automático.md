Se contemplan dos definiciones del Aprendizaje Automático: 

- El campo de estudio que otorga a los ordenadores la capacidad de aprender sin ser programados explícitamente (Arthur Samuel, 1959)

- Se dice que un programa de ordenador aprende de la experiencia E con respecto a una clase de tareas T y una medida de rendimiento P, si su rendimiento en las tareas de T, memido por P, mejora con la experiencia E (Tom Mittchell, 1998)

El aprendizaje automático se puede dividir en: 

# Aprendizaje Supervisado

Al aprendizaje supervisado se le proporciona al algoritmo un conjunto de datos de entrada y la salida correcta. Este aprendizaje tiene las siguientes aplicaciones: 

- **Regresión**: toma valores continuos. Como pueden ser: **regresión lineal, árboles de decisión y redes neuronales**

- **Clasificación**: toma valores discretos y puede ser binaria (2 valores) o multiclase (+2 valores). Como pueden ser: **árboles de decisión, máquinas de soporte vectorial, KNN, redes neuronales y regresión logística binaria**


# Aprendizaje no Supervisado

Al aprendizaje no supervisado se le proporciona al algoritmo únicamente datos de entrada. Este aprendizaje tiene las siguientes aplicaciones:

- **Clustering**. Como puede ser: **K-means y redes neuronales** 

- **Reducir la dimensionalidad**:  Como puede ser: **PCA**

# Aprendizaje por Refuerzo 

El aprendizaje por refuerzo aprende tareas en base de recompensas y penalizaciones. Este aprendizaje tiene las siguientes aplicaciones: **procesos de decisión de Markov, Q-Learning, redes neuronales y algoritmos genéticos**.

# Mi proyecto

En mi proyecto, he necesitado crear una red neuronal usando aprendizaje supervisado la cual ha sido entrenada con un conjunto de datos de entrada y de salida para comprobar que ha sido correcto el entrenamiento. 

Para poder conseguir dicho entrenamiento, he seguido los siguientes pasos: 

Siguiendo estos tutoriales: [tutorial1: video de los baches](https://www.youtube.com/watch?v=1d_JB-trK78) y [tutorial2: video de las monedas](https://www.youtube.com/watch?v=XZ7FYAMCc4M)

He aprendido a etiquetar imágenes con LabelImg (lo he hecho en mi ordenador local) y tenía problemas para poder usar la aplicación ya que cuando pinchaba en "crear rectángulo" se cerraba la aplicación y gracias a [este tutorial](https://www.youtube.com/watch?v=5jHPuwo8z1o&t=502s) lo he podido solucionar: Ha sido añadir al código fuente unos casting de ints.

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ia/labelimage.png">
</p>

Guardé los datos como phdetect2.zip en **Google Drive** (que no acepta directamente subir un .zip y tuve que usar algún truquito)  y gracias a seguir los pasos del tutorial2 en la parte de entrenarlo pude crear mi primera versión.

## TensorFlow Lite Inference

Sigue los siguientes pasos: 

1. **Cargar el .tflite** modelo en memoria que contiene el grafo de ejecución del modelo

2. **Transformar datos de la imagen** para que sea compatible con el modelo .tflite

3. **Hacer la inferencia.** Este proceso sigue varios pasos como puede ser: crear un intérprete y fijar los tensores

4. **Interpretar la salida** según al gusto del desarrollador

[Documentación](https://ai.google.dev/edge/lite)

## V1 de la IA 

En la carpeta de [IA](https://github.com/RoboticsURJC/tfg-jlopez/tree/main/code/ia) puedes ver que hay un [custom_model_litev1.zip](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/ia/custom_model_litev1.zip) que es el **.zip resultante después del entrenamiento** y testing y un [jupiternotebookv1](https://github.com/RoboticsURJC/tfg-jlopez/blob/main/code/ia/TrainModel1.ipynb) que contiene toda la información que he necesitado para entrenar la primera versión de mi IA realizada a través de [google collab](https://colab.research.google.com/) usando mi cuenta de **jlopezaugusto**. Tiene pocos datos, en torno a 73 imágenes y tardó en torno menos de una hora en entrenarse. 


<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ia/iav1results.png">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ia/iav2results.png">
</p>
 

### Videos de demostración 


Vista desde el ordenador 

<a href="https://www.youtube.com/watch?v=iz7mDIIMgBg">
    <img src="https://img.youtube.com/vi/iz7mDIIMgBg/mqdefault.jpg" alt="">
</a>

Vista desde el mundo real

<a href="https://www.youtube.com/watch?v=a-8DWxQUMc8">
    <img src="https://img.youtube.com/vi/a-8DWxQUMc8/mqdefault.jpg" alt="">
</a> 

Se puede ver que va muy lento y necesito mejorar esa reactividad.

## V2 de la IA: Google Coral USB Accelerator

Tras mucho investigar y ver que el modelo entrenado era muy lento, decidí familiarizarme con [Google Coral USB Accelerator](https://es.rs-online.com/web/p/accesorios-para-kits-de-desarrollo/2017821?gb=s) (tiene un precio de 75€ pero en muchos casos supera los 120€).

[Documentación oficial](https://coral.ai/docs/accelerator/get-started)

Gracias a Ubuntu 20.04 pude instalar de fuente pycoral: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/pycoralinstalled.png">
</p>

Tras intentar ver que mi modelo que tenía entrenado (v1: best_full_edgetpu_quant_edge.tflite) no era compatible con EdgeTPU y todas las operacioens se harían en CPU, tuve que encontrar otra solución. 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/detect_nw_edgetpu.png">
</p>

Decidí buscar tutoriales/fuente de información que me pudiese dar más consistencia y encontré que YOLOV8 era muy buena opción. Gracias a [este tutorial](https://www.youtube.com/watch?v=bAlObHUIErM) pude crar un modelo mucho más rico en datos.

Este es el Jupyter Notebook donde he entrenado el modelo: https://colab.research.google.com/drive/1CzBDGUCgVxTUVDRKZx5exwDQ3mealTJS?authuser=3#scrollTo=JGR8tiSjIT93

DE CARA A UN FUTURO PARA LA MEMORIA, EXPLICAR PASO A PASO LO QUE HACE EL ENTRENAMIENTO

A continuación puedes ver unos ejemplos que demuestran la validación del modelo entrenado: 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/v2edgetpuvideotest.gif">
</p>


<a href="https://www.youtube.com/watch?v=LnLY3oLBhOE">
    <img src="https://img.youtube.com/vi/LnLY3oLBhOE/mqdefault.jpg" alt="">
</a> 

 
Sin embargo, este modelo entrenado tiene formato **.pb** (en mi caso se llama best.pb). 

Para poder convertirlo, tuve que convertirlo a edgeTPU. 


<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/best2besttflite.png">
</p>

Cuando lo intentaba probar sobre el nodo que tenía hecho, tuve que hacer a nivel de código unas ligeras modificaciones: 

```python3

# dentro del def __init__(self):

        self.interpreter = tflite.Interpreter(model_path=self.model_path, experimental_delegates=[tflite.load_delegate('/usr/lib/aarch64-linux-gnu/libedgetpu.so.1')])

# dentro del def timer_callbackFunction(self):
# convertir la imagen a int8
        scale, zero_point = self.input_details[0]['quantization']
        input_data = (input_data / scale + zero_point).astype(np.int8)
```


Cuando lo ejecutaba se moría el programa. 

Leyendo en varios foros, me di cuenta que pycoral y tflite-runtime según las versiones que tenían instaladas no eran compatibles, por lo que tuve que cambiar la version de tflite-runtime. 

```bash
pip3 install ftlite-runtime==2.5.0post1
```

Ahora sí que cargaba el intérpreter y demás pero aparecía el siguiente error por pantalla y moría el código. 

<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/usbtferror.png">
</p>


Gracias a esta respuesta de [este foro](https://github.com/google-coral/edgetpu/issues/70), pude darme cuenta que las imágenes eran muy grandes y que podía ser la causa de este problema. Lo volvía a exportar usando la siguiente línea de código, la descubrí gracias a [esta issue](https://github.com/google-coral/edgetpu/issues/773): 

```bash 
yolo export model=yolov8n.pt format=edgetpu imgsz=192,192
```

[Aquí](https://colab.research.google.com/drive/1XU2ONX5Mq2zNWlZu3hmNIylqbto5hGfm?authuser=3#scrollTo=kTv6s55PMaGZ) está el Jupyter Notebook que he usado para car la converión.

Finalmente, lo volví a probar y ahora funciona perfectamente y se reduce considerablemente la latencia de detectar el bache. **Se llama v1: bestv2_full_edgetpu_quant_edge.tflite**

A continuación, puedes ver una imagen que demuestra que funciona.


<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/bestv2_working.png">
</p>

TENGO QUE AÑADIR IMÁGENES Y VIDEOS.




