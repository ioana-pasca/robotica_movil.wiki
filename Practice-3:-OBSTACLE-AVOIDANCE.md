# Práctica 3: OBSTACLE AVOIDANCE

# Table of Contents
1. [Introduction](#introduccion)
2. [Teoria](#teoria)
3. [Dificultades y explicacion del codigo](#dificultades-y-explicacióo-del-cóoigo)
4. [Conclusiones](#conclusiones)

## Introducción
En [esta práctica](https://jderobot.github.io/RoboticsAcademy/exercises/AutonomousCars/obstacle_avoidance) tratamos de evitar obstáculos a partir de crear fuerzas asociadas al objetivo y al obstáculo.

![image obstacle_avoidance](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P3/obstacle_avoidance.png)

Como en la práctica anterior estaré haciendo esta práctica en la plataforma de [unibotics](https://unibotics.org/)

![unibotics logo](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/logo_unibotics_sinfondo.png)

## Teoria
La navegación de robots implica tareas y algoritmos relacionados que permiten a un robot moverse de un punto A a un punto B de manera autónoma sin colisionar con obstáculos. La navegación de robots es un tema muy estudiado en la robótica móvil y se divide en varios subproblemas, que incluyen localización, evasión de colisiones, mapeo, planificación y exploración.

Enfoques de Navegación:
Existen varias formas de lograr la navegación de robots, incluyendo:

* Basada en Visión: Utiliza algoritmos de visión por computadora y sensores ópticos como LIDAR.
* Navegación Inercial: Emplea sensores inerciales para robots aéreos.
* Navegación Acústica: Se utiliza en robots submarinos con sistemas basados en SONAR.
* Navegación por Radio: Utiliza tecnología RADAR para navegación.

Planificación de Trayectorias:
La planificación de trayectorias en la navegación se divide en Global y Local. La navegación global implica el uso de un mapa del entorno para planificar una ruta desde un punto A hasta un punto B. La navegación local implica la navegación a través de puntos de referencia intermedios para alcanzar el destino y se adapta a entornos cambiantes y restricciones del vehículo.

Algoritmo del Campo de Fuerza Virtual:
El algoritmo del Campo de Fuerza Virtual funciona de la siguiente manera:

* El robot asigna un vector atractivo al punto de referencia que apunta hacia él.
* El robot asigna un vector repulsivo a los obstáculos según las lecturas de sus sensores, que apunta lejos del punto de referencia. Esto se logra sumando todos los vectores generados a partir de las lecturas de los sensores.
* El robot sigue el vector resultante de sumar el vector de destino y el vector de obstáculos.

Desventajas del Algoritmo del Campo de Fuerza Virtual: El robot tiende a oscilar en corredores estrechos cuando recibe vectores de obstáculos desde lados opuestos simultáneamente. El robot puede no ser capaz de ingresar a corredores estrechos en primer lugar.

Algoritmo del Histograma de Campo de Fuerza Virtual:
Este algoritmo mejora el algoritmo del Campo de Fuerza Virtual al utilizar una estructura de datos llamada Histograma Polar. El robot mantiene un histograma de los valores instantáneos de sus sensores. Luego, basándose en un umbral establecido por el programador, el programa detecta los mínimos (valles) en el histograma polar. El robot sigue los ángulos correspondientes a estos valores.

## Dificultades y explicacion del codigo
El ajuste de parámetros es lo que más me ha costado con diferencia. Igualmente hay varias partes del código a resaltar.

Primero son necesarias varias funciones como la de parse_laser_data que viene en el propio enunciado de la práctica pero para resumir lo que hace coge todas las medidas del láser, guarda en una lista de tuplas la distancia junto al ángulo que marca el láser en cada rayo. 

La anterior función se complementa un poco con la de get_repulsive_vector. Lo que pasa en el bucle for es que las coordenadas polares se convierten a coordenadas cartesianas. A la distancia, en función de su tamaño, se le aplica un decaimiento exponencial, dividiéndola para reflejar este decaimiento. Se multiplica por -1 para invertir la dirección del vector y que así sea una repulsión. Se calcula cada componente de la fuerza (component_x y component_y) utilizando las funciones trigonométricas cos y sin ajustadas por un ángulo de 90 grados (math.pi / 2). Luego, estas componentes se suman acumulativamente para obtener el vector de fuerza total (force_x y force_y), el cual se devuelve al final de la función.

La última función es absolute2relative que sirve para pasar de coordenadas absolutas a relativas, es decir, en vez de medir todo desde el punto de inicio del coche queremos medir distancias que tengan como punto inicial el coche y punto final el punto al que queramos ir. Simplemente a partir de unas operaciones matemáticas se puede obtener. Esta función es la que tomo como fuerza atractiva.

Ahora hablaré del main.

La primera parte muestra la imagen de la cámara del coche, se obtienen los datos del láser y los distintos vectores. Para el de repulsión uso la función get_repulsive_vector para obtener la fuerza de repulsión. Para el objetivo, primero se usa la función pertinente que ofrece unibotics ```GUI.map.getNextTarget()``` y luego se pasan las coordenadas absolutas que nos da esta función a relativas con la posición del coche. También calculo la distancia hasta el objetivo restando las coordenadas del coche y del objetivo y luego calculando el módulo. A parte de todo esto, normalizo los vectores de repulsión y atracción.

Una vez ya tengo estos vectores puedo calcular el vector resultante con mediante una media ponderada, que consiste en hacer una suma y multiplicar sus componentes por un factor. Para saber qué factores usar lo que he hecho ha sido ir probando valores teniendo en cuenta que si la repulsión es muy alta podría llegar a perder el objetivo y si el objetivo es muy alto podría pasarse de largo. A parte de esto añadí un suavizado con un vector de fuerza promedio para evitar todo lo posible un comportamiento de zigzag, utilizando una técnica de suavizado exponencial con un factor alpha. El vector de fuerza suavizado se actualiza y se almacena como previous_force_vector para su uso en el siguiente ciclo.

Y por último está la condición para que obtenga el siguiente objetivo donde comparo la distancia que he calculado antes con la distancia que considero lo suficientemente cercana como para considerar alcanzado el objetivo.

A parte de esto no hay mucho más que añadir del código. Solo decir la dificultad añadida de tener que ir probando resultados hasta que funcione el coche sabiendo que depende de cuanta CPU este siendo usada para que funcione mejor o peor porque el código en sí no tiene mucha más complicación que generar vectores y sumarlos teniendo en cuenta las cosas que he mencionado.

Aunque me gustaría añadir que yo me confundí con la fase de prueba y la final ya que para probar se puede empezar añadiendo a la velocidad de giro solo el término "y" de la media de vectores para ver como reacciona y luego ya a la velocidad lineal la "x". Pero yo terminé añadiendo también la velocidad lineal a la de giro haciendo que siempre estuviera girando el coche en vez de ir en linea recta.

## Conclusiones
Ha sido difícil pero al final he conseguido que llegue a los objetivos y esquive los obstáculos

[![Video Thumbnail final version](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P2/thumbnail_final_version.png)](https://youtu.be/A-5OUL9iPgc)