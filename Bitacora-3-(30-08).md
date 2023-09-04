Comenzamos la capacitación decidiendo cuál computador usa riamos, debido a que el computador de mi compañero estaba en proceso de instalación de Ubuntu decidimos usar el mío, por esa parte no hubo ningún inconveniente mayor más que no funcionó Ros en las pruebas, por lo que un auxiliar me recomendó reinstalarlo. 

La parte teórica de la clase comenzó con una breve recapitulación acerca como funcionan los nodos y un ejemplo con un paquete tutorial de Ros, luego de eso se nos introdujo al desafío que ya había sido adelantado la semana pasada. Este consistía en escribir el código del nodo "joy_challenge.py" que estaba subscrito a Joy y publicaba Twist2DStamped, de manera tal que, a partir de los valores entregados por los distintos botones del control de Xbox, se le asignara una velocidad lineal y angular al robot. 

El primer error con el que nos encontramos al correr el archivo fue que no coincidían ciertos valores, que se arregló cambiando el "topic" del subscriber y publisher, pero luego probando con distintos valores y combinaciones, decidimos utilizar el botón R2 para avanzar, L2 para retroceder y el joystick izquierdo para girar. Nos tomó relativamente poco tiempo llegar a una configuración funcional entonces lanzamos el "hotspot" del robot y fuimos la pista.
Luego de jugar y probar, fuimos modificando ciertos parámetros como para que girase más rápido por ejemplo, pero nos molestaba que no se pudiese girar mientras se avanzaba. Decidimos que yo fuera el piloto para la prueba de manejo luego de que mis compañeros destrozaran la mitad de Duckietown, la completé sin ningún inconveniente.

Para cambiar que solo pueda girar estando quieto, hablamos con otro equipo que ya tenia una solución para eso, entonces nos decidimos por cambiar el publisher a un "topic" que controla la velocidad de las ruedas por separado. Se me había olvidado un poco como escribir en python pero uno de mis compañeros se manejaba lo suficiente como para que en el primer intento funcionara girar y avanzar simultáneamente. Pero fuimos un poco avariciosos y queriendo solucionar el caso que si el Duckiebot solo estaba girando no podía volver a avanzar, se nos acabó el tiempo y volvimos a quedar con la configuración del "omega" y "v" de antes pero controlando las ruedas por separado. Lo que nos llevo al mayor problema de la capacitación que fue no poder subir los cambios a GitHub y como ya estábamos pasado la hora decidimos dejarlo para la siguiente capacitación.

A mi parecer lo más complicado del desafío fue entender como funciona Ros, qué es el subscriber, publisher, topic... porque el resto fue probar combinaciones de valores para las velocidades, pero con la parte teórica (la demostración que se hizo de Ros) y en la práctica, probando cosas y sobretodo cambiando el publisher, creo que me hice una buena idea del como se ordena y funciona Ros.

Recapitulando, de esta capacitación aprendí a crear un nodo a partir de un template y comprendo como funcionan los topic y nodos de Ros. 






 