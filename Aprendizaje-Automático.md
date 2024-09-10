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

Finalmente, lo volví a probar y ahora funciona perfectamente y se reduce considerablemente la latencia de detectar el bache. **Se llama v2: bestv2_full_edgetpu_quant_edge.tflite**

A continuación, puedes ver una imagen que demuestra que funciona.


<p align="center">
<img src="https://github.com/RoboticsURJC/tfg-jlopez/blob/main/images/ros2_foxy/bestv2_working.png">
</p>

TENGO QUE AÑADIR IMÁGENES Y VIDEOS.

### Explicación del código

1º Cargar/inicializar el intérprete

```python
self.interpreter = tflite.Interpreter(model_path=self.model_path, experimental_delegates=[tflite.load_delegate('/usr/lib/aarch64-linux-gnu/libedgetpu.so.1')])

```
2º Repartir los tensores

```python
 self.interpreter.allocate_tensors()

```

3º Obtener los detalles de entrada del modelo

```python 
self.input_details = self.interpreter.get_input_details()
```
Tras ejecutar esta línea obtenemos la siguiente salida: 

```bash
sabiendo que input data: 
[{'name': 'serving_default_images:0', 'index': 0, 'shape': array([  1, 192, 192,   3], dtype=int32), 'shape_signature': array([  1, 192, 192,   3], dtype=int32), 'dtype': <class 'numpy.int8'>, 'quantization': (0.01865844801068306, -14), 'quantization_parameters': {'scales': array([0.01865845], dtype=float32), 'zero_points': array([-14], dtype=int32), 'quantized_dimension': 0}, 'sparsity_parameters': {}}]
```

Esto indica que el modelo espera imágenes de tamaño 192x192 con 3 canales (RGB).
Dtype: numpy.int8 — Los datos de entrada están en formato entero de 8 bits. (por eso es necesario hacer una conversión)

4º Obtener los detalles de salida del modelo

```python 
self.output_details = self.interpreter.get_output_details()
```

Tras ejecutar esta línea obtenemos la siguiente salida: 

```bash
 [{'name': 'PartitionedCall:0', 'index': 2, 'shape': array([  1,  38, 756], dtype=int32), 'shape_signature': array([  1,  38, 756], dtype=int32), 'dtype': <class 'numpy.int8'>, 'quantization': (0.017339961603283882, 12), 'quantization_parameters': {'scales': array([0.01733996], dtype=float32), 'zero_points': array([12], dtype=int32), 'quantized_dimension': 0}, 'sparsity_parameters': {}}, {'name': 'PartitionedCall:1', 'index': 1, 'shape': array([ 1, 48, 48, 32], dtype=int32), 'shape_signature': array([ 1, 48, 48, 32], dtype=int32), 'dtype': <class 'numpy.int8'>, 'quantization': (0.020256992429494858, -114), 'quantization_parameters': {'scales': array([0.02025699], dtype=float32), 'zero_points': array([-114], dtype=int32), 'quantized_dimension': 0}, 'sparsity_parameters': {}}]
```

Tenemos 2 salidas: **PatitionedCall:0** y **PartitionedCall:1**

* **PatitionedCall:0** (Shape: [1, 38, 756]): Esto parece ser una salida con batch de 1 una dimensión de "38" y "756" en cada imagen de la inferencia. La forma sugiere que no es relevante para la segmentación.

* **PartitionedCall:1** (Shape: [1, 48, 48, 32]): Esta salida tiene cuatro dimensiones, con un batch de 1, máscara de 48x48 y con 32 clases. En mi caso **sólo necesito la clase 0 y 1** porque mi .yaml tiene la siguiente pinta:

```yaml
description: Ultralytics YOLOv8l-seg model trained on /content/YOLOv8_Segmentation_DeepSORT_Object_Tracking/ultralytics/yolo/v8/segment/Pothole-Detection-Project-New-1/data.yaml
author: Ultralytics
date: '2024-09-02T14:45:03.384482'
version: 8.2.86
license: AGPL-3.0 License (https://ultralytics.com/license)
docs: https://docs.ultralytics.com
stride: 32
task: segment
batch: 1
imgsz:
- 192
- 192
names:
  0: object # es la que mejor detecta baches
  1: pothole
```

Ya **dentro del callback** hago las modificaciones: 

5º Redimensiono los datos de entrada siguiendo el tipo de datos **int8**

6º Hago la inferencia con los datos mios de entrada redimensionados con los datos de entrada del modelo

```python3
 self.interpreter.set_tensor(self.input_details[0]['index'], input_data)
 self.interpreter.invoke()
```

7º Tras haber visto que solo nos importa la salida 1, empezamos a trabajar con ella: 

```python3

output_data1 = self.interpreter.get_tensor(self.output_details[1]['index'])
# elimina la dimensión del batch
prediction1 = np.squeeze(output_data1)
```

np.squeeze elimina la dimensión del batch porque no es necesria. Prediction1 tiene la siguiente forma: [48,48,32]

Como hay máscaras de 48x48 de 32 clases, solo nos quedamos con la que nos interesa como indica el .yaml: 

```python3
 pothole_mask = prediction1[:, :, 0]
```

Si imprimimos pothole_mask obtenemos la siguiente salida:

```bash
[[-120 -125 -126 ... -117 -118 -119]
 [-125 -128 -127 ... -110 -112 -111]
 [-125 -128 -127 ... -111 -110 -103]
 ...
 [-103 -108 -107 ...  -96  -94  -93]
 [-104 -108 -107 ...  -97  -97  -97]
 [-103 -104 -101 ...  -99 -103 -103]]
```
```python3
pothole_mask.shape
```
```bash 
(48, 48)
```
Se traduce a una máscara de 48x48

8º: Descuantificar la máscara para su uso

```python3
 scale, zero_point = self.output_details[1]['quantization']
 pothole_mask = (pothole_mask.astype(np.float32) - zero_point) * scale
```

De todos esos valores hay que encontrar el valor mayor usando: 

```python3
max_value = np.max(pothole_mask)
```
De aquí se establece un umbral que se prefiera. 
        

AÑADIR VIDEOS Y FOTOS


## Filtro de Kalman

Necesito aplicar algo para  hacer la detección estable

DOCUMENTAR Y JUSTIFICAR


## Fuentes de información importante 

https://www.youtube.com/watch?v=DGzQ7XIQyE8

https://www.youtube.com/watch?v=DPRgcquPCpI

https://www.youtube.com/watch?v=w4yHORvDBw0


https://www.digikey.es/en/maker/projects/how-to-perform-object-detection-with-tensorflow-lite-on-raspberry-pi/b929e1519c7c43d5b2c6f89984883588

