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


Google coral documentación: https://coral.ai/docs/accelerator/get-started

Video que he seguido para entrenar mi modelo yolov8 :https://www.youtube.com/watch?v=bAlObHUIErM

Google colab que he usado para entrenar el modelo yolov8: https://colab.research.google.com/drive/1B6qZUSVeM3DIoUfziC3Ql-rpoSzo5VbK?authuser=3#scrollTo=dClDXNUlHDxV (incluir imágenes  o snippets de código)

De cara a fututro añadir latencias y demás

Convierte un modelo tflite en edgetpu: https://colab.research.google.com/github/google-coral/tutorials/blob/master/compile_for_edgetpu.ipynb#scrollTo=joxrIB0I3cdi (incluir foto)

Encuentra como convertir de yolov8 a edgetpu: https://github.com/tensorflow/tensorflow/issues/62371 (incluir snippets de código)

Aconseja reducir el tamaño de las imágenes para que pueda trabajar el usb y hacer inferencias: https://github.com/google-coral/edgetpu/issues/70

codigo para reducir elel tamaño de las imagenes del modelo (bestv2) y exportarlo como edgetpu (vesión que FUNCIONA): https://colab.research.google.com/drive/1XU2ONX5Mq2zNWlZu3hmNIylqbto5hGfm?authuser=3#scrollTo=kTv6s55PMaGZ (incluir imagen del código). Snippet de código que ayudó a reducir el tamaño: https://github.com/google-coral/edgetpu/issues/773


COntar el cambio de versión que tuve que hacer tflite-runtime (desistalar tensorflow,mirarlo con pip show). 

Video de la prueba del yolov8 best.pb y su nivel de funcionalidad
https://www.youtube.com/watch?v=LnLY3oLBhOE


