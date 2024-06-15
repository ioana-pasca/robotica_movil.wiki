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

Hay varias partes del código a resaltar.

Primero son necesarias varias funciones como la de get_map que carga el mapa desde una ruta especificada. Esta función imprime "Loading map..." para indicar que el mapa se está cargando y luego llama a MAP.getMap con la ruta del mapa para obtener los datos del mapa.

Otra función importante es grid_to_world, que convierte las coordenadas de la cuadrícula del mapa a coordenadas del mundo real. Calcula las coordenadas del mundo real basándose en las dimensiones del mapa y el tamaño del mundo, y luego devuelve las coordenadas del mundo real.

La función absolute2relative convierte las coordenadas absolutas a coordenadas relativas con respecto al robot. Se calcula la diferencia en las coordenadas x e y y luego se rotan estas diferencias según el ángulo actual del robot para obtener las coordenadas relativas.

Para el ajuste de la intensidad de la cuadrícula, se usa la función adjust_grid_intensity que normaliza la intensidad de la cuadrícula para una visualización más clara. Esta función encuentra el valor más alto en la cuadrícula, lo escala a 255, y luego ajusta todos los valores de la cuadrícula en consecuencia.

La función create_directions genera una lista de direcciones posibles basadas en un radio dado. Esto es útil para encontrar los vecinos de una celda en la cuadrícula.

La función find_neighbors encuentra las celdas vecinas de una posición dada en la cuadrícula, asegurándose de que estas celdas estén dentro de los límites del mapa.

La función expand_obstacles es esencial para aumentar el tamaño de los obstáculos en el mapa, asegurando que el robot mantenga una distancia segura de estos.

La parte más crucial del código es la función construct_cost_grid. Esta función construye una cuadrícula de costos para la navegación, comenzando desde la posición objetivo y propagándose hasta la posición de inicio. Utiliza una cola de prioridad para explorar celdas en la cuadrícula, asignando costos según la distancia y la presencia de obstáculos. También visualiza la cuadrícula en intervalos regulares usando GUI.showNumpy.

La función has_reached_target determina si el robot ha alcanzado el objetivo basándose en una distancia umbral.

En el bucle principal, se carga el mapa, se obtiene la posición del objetivo y se construye la cuadrícula de costos. Luego, en cada iteración del bucle, se actualiza la posición del robot, se calcula la siguiente posición en la cuadrícula de costos y se mueve el robot hacia esa posición usando las funciones HAL.setV y HAL.setW para ajustar la velocidad lineal y angular respectivamente. Si el robot encuentra un obstáculo, ajusta su trayectoria en consecuencia.

Lo que mayor dificultad me ha suponido es el mapa de gradientes, ya que me ha costado bastante que salga bien y que evitase las paredes.

Estos son algunos de ejemplos de cómo ha ido cambiando el mapa según lo iba haciendo:

Empecé ni expandiendo bien el mapa.
![Screenshot from 2024-06-11 17-26-30](https://github.com/ioana-pasca/robotica_movil/assets/92941087/b61b49ec-8f97-4cbf-8208-38ef5252b6f3)

Luego lo hacía como si fuera un filtro negativo.
![Screenshot from 2024-06-12 19-26-02](https://github.com/ioana-pasca/robotica_movil/assets/92941087/5b1a6829-f5f0-4806-ad02-44cdf531cdd7)

Aquí tampoco terminaba de de hacer el mapa como tal si no sus bordes.
![Screenshot from 2024-06-13 10-53-16](https://github.com/ioana-pasca/robotica_movil/assets/92941087/02343c9c-94d4-48e1-8345-a4246246c7fa)

Con este en concreto tuve problemas con el trozo de pared que señalo, ya que le robot intentaba atravesarlo al pensar que no había obstáculos.
![Screenshot from 2024-06-14 19-00-29](https://github.com/ioana-pasca/robotica_movil/assets/92941087/75cd7c07-18db-4bd6-a435-fc371fedbfc0)

Con la última versión lo único que me costó un poco es decidir el grosor del camino, ya que si era muy fino desaparecían los caminos e iba por otros sitios.
![Screenshot from 2024-06-14 20-15-40](https://github.com/ioana-pasca/robotica_movil/assets/92941087/b7016ede-12d1-4362-beea-5a38fbb7b659)


## Conclusiones
Después de dos semanas de esfuerzo he conseguido que navegue exitosamente hasta el objetivo. Aquí pongo un par de ejemplos que me parecen más interesantes ya que complica un poco el hecho de que sean caminos tan estrechos.

https://github.com/ioana-pasca/robotica_movil/assets/92941087/bd657fde-e9aa-43a8-a4db-84f819352833

https://github.com/ioana-pasca/robotica_movil/assets/92941087/afb588ec-d1f2-4846-b961-37371e7fc669