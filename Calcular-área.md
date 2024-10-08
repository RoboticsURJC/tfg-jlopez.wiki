Para calcular el área se ha decidido usar la fórmula "shoelace" (cordón de zapato). Es un algoritmo matemático para calcular el área de un polígono que se describe por sus coordenadas cartesianas (2D). El nombre de este algoritmo es debido a que tiene forma de atarse los cordones. Los puntos se tienen que colocar en sentido horario y el primer punto se tiene que duplicar y su segunda copia se sitúa al final de todos (como para cerrar el círculo).

Ejemplo de aplicación: 

Cuadrado: (-140,-45), (-140,45), (140,45), (140,-45), (-140,-45) 

Código en python: 
```python
def shoelace(coords):
    n = len(coords)
    area = 0.0
    
    for i in range(n - 1):
        x1, y1 = coords[i]
        x2, y2 = coords[i + 1]
        area += (x1 * y2) - (x2 * y1)
    
    # Agregar el último segmento
    x1, y1 = coords[-1]
    x2, y2 = coords[0]
    area += (x1 * y2) - (x2 * y1)
    
    return abs(area) / 2.0
```

El resultado es de 25200 mm² 

La **fórmula del rectángulo: base x altura** 

280*90 = 25200mm² 

Coincide con la fórmula de "shoelace"



Algunas fuentes de información:

https://en.wikipedia.org/wiki/Shoelace_formula

https://www.youtube.com/watch?v=iKIpraBC-Nw

https://www.youtube.com/watch?v=0KjG8Pg6LGk


