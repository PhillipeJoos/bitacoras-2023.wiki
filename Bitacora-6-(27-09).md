La capacitación comenzó con una presentación teórica sobre los niveles y tipos de autonomía de un robot, para luego dar pie al desafío de la semana que consistió en implementar un sistema de autonomía paralela de nivel 3, en especifico que de manera simultanea el Duckiebot este siendo manejado y detectando un pato, y que otro nodo "controller" decide si debe avanzar o no.

El desafío como tal lo habíamos completado en la capacitación anterior, pero dado que la decisión (código) que indicaba detener el Duckiebot, cuando se detectaba un pato cerca, estaba en el mismo nodo que controlaba las ruedas elegimos seguir la estructura que se indicó creando un nuevo nodo "controller".

Antes habíamos creado un tópico llamado "min_distance" lo cambiamos por "posicionPato" que su función es ir guardando la distancia mínima de las detecciones, luego fuimos cambiando los tópicos en los que se suscribían y publicaban los distintos nodos según el mapa del PDF y escribir el código en el nuevo nodo.

Quizá lo más difícil del desafío fue tener que ir modificando tres archivos en "paralelo", me refiero a que ya habíamos solucionado reto con solo dos pythons, y se complicaba un poco más el mapa conceptualmente dado que aparecen mas tópicos. Aunque por otro lado es más "ordenado" y tiene más sentido como estructura, donde un nodo tiene la tarea de revisar las condiciones y tomar la decisión. 

```
...
cond_1 = self.wheels.vel_left < 0 and self.wheels.vel_right < 0
cond_2 = self.posicionPato < 20
if (cond_1 and cond_2):
	self.wheels.vel_left = 0
	self.wheels.vel_right = 0
...
```

Luego el equipo encargado de la capacitación nos propuso un nuevo desafío que consistió en el Duckiebot se oriente/mueva de manera tal que este siga a un pato. Para ello lo primero que hicimos fue cambiar el tipo de mensaje que guarda "posicionPato" de Float32 a Point, luego decidimos no trabajar con el eje Y porque el robot no sube ni baja. Así que comenzamos con el eje Z dado que ya teníamos calculado la distancia y mediante unos "if" le indicamos al Duckiebot si avanzaba o retrocedía para que la distancia se mantenga dentro de unos rango y luego de arreglar unos bugs como que avanzaba solo porque habíamos definido una distancia mínima de 1000 para cuando no se detectara un pato y otros, conseguimos que el robot oscilara a una distancia fija del pato. Pero luego cuando trabajamos con el eje X no nos resultó :sob: , utilizamos la misma idea en la que giraba o no si el pato estaba dentro de un rango, usando la mitad de la cámara como referencia pero surgieron otros errores. Casi todos los problemas que aparecieron eran producidos por una mala detección, por lo que espero que podamos arreglar y tener una detección bastante más precisa para los patos en lo que sigue.

Recapitulando en esta capacitación aprendí que existe un estándar para la categorización de nivel y tipo de autonomía en robótica y en que consiste cada uno de ellos, y pese a que ya lo habíamos implementado el freno de emergencia en la capacitación, ahora entiendo que corresponde a cierta autonomía del Duckiebot.