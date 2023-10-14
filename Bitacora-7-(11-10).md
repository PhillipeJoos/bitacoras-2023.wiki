Para esta capacitación la parte parte teórica fue vista la semana anterior, esta trató de Machine Learning, desde qué es y sus aplicaciones hasta los distintos tipos de algoritmos que existen junto a sus ventajas y desventajas. Se introdujo el desafío al final de esta charla pero el tiempo no favoreció, por lo que se dejó para esta semana, este consistía en implementar un nuevo reconocimiento de patos a partir de una base entrenada con Machine Learning para la detección de estos.

La realización de este desafío, a diferencia de los anteriores, fue bastante directa dado que se entregó un template y solo había que cambiar un par de direcciones de los tópicos y ya estaba funcionando. 

Al momento de ir probando esta nueva detección de patos, se nos indicó que funcionaba por la forma del pato, que había sido entrenado en DuckieTown y que hacía un filtro por escala de grises, lo que significó que en la mesa donde estábamos trabajando no se identificara de manera precisa el pato de prueba, solía detectar algunas otras cosas como la misma mesa o luces de fondo. Pero la intuición indicaba que dentro de DuckieTown este método sería bastante más "efectivo" que la detección por color, y efectivamente, dado que se entrenó por forma las lineas de la calle ya no eran consideradas como patos y el fondo en general no molestaba para identificar patos.

Un error evidente que surgía con esta nueva detección era el tamaño del rectángulo que encerraba al pato, pudimos haberlo corregido de alguna manera pero lo dejamos tal cual.

De inmediato como grupo ya estábamos pensando en como ir modificando lo que teníamos antes para que el DuckieBot siga a un pato. Dado que los patos podrían eventualmente tener otro tamaño, que el rectángulo de la detección no era preciso, decidimos no utilizar la aproximación usada anteriormente, con el punto focal, etc. La solución que propuso un compañero fue utilizar la distancia entre la parte inferior del Bloob 

