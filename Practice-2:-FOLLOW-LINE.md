# Practise 2: FOLLOW LINE

# Table of Contents
1. [Introduction](#introduction)
2. [Theory](#theory)
3. [Difficulties](#difficulties)
4. [Conclusions](#conclusions)

## Introduction
En [esta práctica](https://jderobot.github.io/RoboticsAcademy/exercises/AutonomousCars/follow_line/) tenemos que hacer un coche de carreras que siga la línea a través del todo el circuito y lo consiga hacer en un tiempo considerablemente bajo. Para conseguir esto necesitaremos implementar filtrado de imagen y controladores PID.

![image formula 1](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P2/formula1_2.png)

Como en la práctica anterior estaré haciendo esta práctica en la plataforma de [unibotics](https://unibotics.org/)

![unibotics logo](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/logo_unibotics_sinfondo.png)

## Theory
Para poder abordar esta práctica deberemos saber un poco sobre como funciona OpenCV en python y PIDs.

Como bien se explica en la documentación de la práctica deberemos usar los siguientes comandos proporcionados por la plataforma:
* **from HAL import HAL** -> to import the HAL(Hardware Abstraction Layer) library class. This class contains the functions that sends and receives information to and from the Hardware(Gazebo).
* **from GUI import GUI** -> to import the GUI(Graphical User Interface) library class. This class contains the functions used to view the debugging information, like image widgets.
* **HAL.getImage()** -> to get the image
* **HAL.setV()** -> to set the linear speed
* **HAL.setW()** -> to set the angular velocity
* **GUI.showImage()** -> allows you to view a debug image or with relevant information

Los PIDs se usan en sistemas de control, estos son sistemas que buscan la regularización de un dispositivo o sistema para que se comporte de la manera deseada. Esto se consigue a través de dos tipos de sistemas:
* **Open Loop Control System**: Es un sistema del que no tiene control de lo que le devuelve la salida
* **Closed Loop Control System**: Es un sistema del que sí se tiene control de lo que devuelve la salida y se actúa en consecuencia a ello para poder llegar al resultado deseado

Una forma de controlar el error es usando un PID que consiste en:
* **Control Proporcional (P):** El componente proporcional toma el error actual, que es la diferencia entre la variable medida y el valor deseado, y genera una señal de control proporcional a ese error. Cuanto mayor sea el error, mayor será la corrección proporcional. Esto hace que el sistema responda rápidamente a cambios en el 
* **Control Integral (I):** El componente integral se encarga de los errores acumulados en el tiempo. Si hay un error persistente durante un tiempo, el término integral aumenta gradualmente, lo que ayuda a eliminar el error en estado estacionario. Es útil cuando el sistema debe llegar a un valor deseado a largo plazo.
* **Control Derivativo (D):** El componente derivativo se enfoca en la velocidad de cambio del error. Si el error cambia rápidamente, el término derivativo genera una corrección para suavizar esa tasa de cambio. Esto evita oscilaciones y asegura una respuesta suave del sistema.

## Difficulties
A la hora de abordar la práctica se nos dieron una serie de facilidades para temas como el OpenCV ya que no hemos visto esto hasta ahora. Se nos proporcionaron los siguientes links: [OpenCV and Python Color Detection](https://pyimagesearch.com/2014/08/04/opencv-python-color-detection/), [OpenCV - Apply mask to a color image](https://stackoverflow.com/questions/10469235/opencv-apply-mask-to-a-color-image) y [Understanding Moments function in opencv](https://stackoverflow.com/questions/22470902/understanding-moments-function-in-opencv).

Pero a mi con estos links no me fueron suficiente para entender cómo llegar a hacerlo por lo que buscando encontré los siguientes que me fueron de más ayuda.

### Tratar la imagen
Para empezar no sabía que lo que estaba usando eran limites de colores en HSV, por lo que no podía aplicarlos directamente en la imagen ya que es BGR. Gracias a [está página](https://www.tutorialspoint.com/how-to-mask-an-image-in-opencv-python) lo descubrí.

### Coordenadas en pixeles
Tampoco terminaba de entender muy bien el sistema de coordenadas en pixeles y con [está página](https://pyimagesearch.com/2021/01/20/opencv-getting-and-setting-pixels/) lo llegué a visualizar mejor.

### Centroide
Luego otro problema que tuve fue encontrar el centroide porque no terminaba de entender cómo hacerlo ni de dónde sacarlo. Empecé a comprenderlo con la [siguiente página](https://learnopencv.com/find-center-of-blob-centroid-using-opencv-cpp-python/), pero todavía no lo conseguí hacer ya que no sabía que imagen tenía que pasar a binario. Esta era la imagen con la máscara aplicada.

![image bad centroid](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P2/bad_centroid.png)

![image good centroid](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P2/good_centroid.png)

### Ajustar PIDs
Una vez entendido todo esto solo me quedaba ajustar valores de PIDs, que es la parte que más me ha consumido dada la dificultad de tener que meter valores aleatoriamente hasta que cuadren.

Aquí me estaba pasando en los valores de los PIDs:

![weird turns](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/P2/weird_turns.gif)

Aquí todo lo contrario, me faltaba añadirle más a los valores del PID:

![lack twist](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/P2/lack_twist.gif)

Se puede ver perfectamente como oscialaba demasiado el sistema:

![too much osiclation](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/P2/too_much_oscilation.gif)

Proceso de ajustar PID:

![tunning](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/P2/tunning--.gif)

Más ajustes:

![adjusting](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/P2/adjusting--.gif)

Me quedé bastante cerca de conseguirlo:

![so close](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/P2/so_close---.gif)

Intenté meterle más velocidad, y casi lo conseguí perfecto, pero me frustré teniendo que ajustar los PIDs y terminé dejando la versión que si que funcionaba de manera decente.

![trying more speed](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/P2/trying_more_speed.gif)

### Valores Nulos
Aquí no entendía que error me estaba saltando, y es que resulta que a la hora de que el valor M["m00"] diese cero estaba tratando mal el error y me decía que la tupla estaba fuera de rango. Aunque no sale en el vide, se ve como de repente simplemente deja de ir, y estaba cerca de completar la vuelta.

[![Video Thumbnail Error](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P2/thumbnail_error_tuple.png)](https://youtu.be/hZAkLgd-ciE)

Así trataba el error anteriormente
```python
if M["m00"] == 0:
        cX = 0
    else:
        cX = round(M["m10"] / M["m00"])
```

Pero de esta forma obviaba que la M dejaba de tener un valor válido para "m00". Luego intenté solucionarlo igualando M a [0], pero también daba error ya que no existía M["m00"]. Además igualar a 0 el centro también generaba grandes oscilaciones, por lo que la solución final fue:

```python
# calculate moments for each contour
    if contours:
        M = cv2.moments(contours[0])
    else:
        M = {"m00": 0}
 
    # calculate x,y coordinate of center
    if M["m00"] == 0:
        cX = center_image_X
    else:
        cX = round(M["m10"] / M["m00"])
```

## Conclusions
Esta práctica proporcionó una valiosa experiencia en el desarrollo de sistemas de control autónomos utilizando tecnologías de visión por computadora y controladores PID. Aunque surgieron desafíos, se lograron avances significativos en el seguimiento de la línea, lo que llevó a la implementación de un coche autónomo capaz de navegar por el circuito. El proceso de ajuste de los parámetros PID demostró ser un desafío significativo pero ilustrativo de la importancia del control en sistemas autónomos.

[![Video Thumbnail final version](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P2/thumbnail_final_version.png)](https://youtu.be/vqLU8n-Sb7s)