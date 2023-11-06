# Práctica 3: OBSTACLE AVOIDANCE

# Table of Contents
1. [Introduction](#introducción)
2. [Teoria](#teoria)
3. [Dificultades](#dificultades)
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

## Dificultades
El ajuste de parámetros es lo que más me ha costado con diferencia.

![1 esquive](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/videos/P3/evita_!.gif)

## Conclusiones