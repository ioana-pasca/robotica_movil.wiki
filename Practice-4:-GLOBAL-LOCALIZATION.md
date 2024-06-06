Like in the other practises I will be using unobotics for this practise.

# Table of Contents
1. [Introduction](#introduccion)
2. [Teoria](#teoria)
3. [Dificultades y explicacion del codigo](#dificultades-y-explicacion-del-codigo)
4. [Conclusiones](#conclusiones)

## Introducción
En [esta práctica](https://jderobot.github.io/RoboticsAcademy/exercises/AutonomousCars/obstacle_avoidance) nos localizaremos en un mapa y navegaremos hasta un objetivo

![image obstacle_avoidance](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/P4/global_navigation_teaser.png)

Como en la práctica anterior estaré haciendo esta práctica en la plataforma de [unibotics](https://unibotics.org/)

![unibotics logo](https://github.com/ioana-pasca/robotica_movil/blob/main/resources/imgs/logo_unibotics_sinfondo.png)

## Teoria

La planificación de movimientos es un término utilizado en robótica para encontrar una secuencia de configuraciones válidas que muevan al robot desde una fuente hasta un destino. Los algoritmos de planificación de movimientos se utilizan en una variedad de contextos, incluyendo robots industriales, robots móviles, inteligencia artificial, animaciones y el estudio de moléculas biológicas.

### Métodos principales

**Planificación de Trayectorias por Gradiente**: Este método se basa en campos potenciales, donde los obstáculos actúan como muros potenciales y el objetivo como un pozo potencial. Algoritmos como Brushfire y Wave Front son ejemplos de este enfoque.

**Planificación Basada en Muestreo**: Este enfoque emplea el muestreo del espacio de estados del robot para planificar rápidamente caminos, utilizando algoritmos como el Probabilistic Roadmap y el Tree Based Planner (RRT, EST, SBL, KPIECE).
Algoritmos Específicos

**Algoritmo de Frente de Onda**: Utiliza una búsqueda de amplitud para asignar pesos a una cuadrícula de celdas desde el objetivo hacia la fuente, creando un camino mediante la superposición de ondas reflejadas por obstáculos.

**Planificador Basado en Árbol**: Similar a los mapas probabilísticos, pero sin ciclos. Construye un árbol heurístico desde el nodo raíz, adecuado para espacios con múltiples grados de libertad.

## Dificultades y explicacion del codigo



## Conclusiones