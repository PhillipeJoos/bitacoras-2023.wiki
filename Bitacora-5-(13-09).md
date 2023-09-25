La capacitación comenzó con una clase teórica de matemáticas y conceptos suficientes para entender la visión 3D de un robot, luego se nos introdujo a los desafíos de la semana, primero estimar la distancia a la que se encuentra un pato, luego la detección de objetos de otro color y finalmente rectificar la imagen de la cámara.

Lamentablemente un compañero del equipo se resfrió, pero eso no impidió que pudiésemos realizar todo. Primero la distancia entre el robot y un pato se calculó usando el teorema de tales dado que la cámara posee un punto focal y por ende distancia focal, entonces medimos el ancho de un pato (dr), usamos el ancho que entrega el blob de la detección del pato (p) y el valor de la distancia focal (f) que se encontraba en un archivo del robot para mediante la siguiente ecuación "p/f = dr/Dr" obtener "Dr", que vendría a ser la distancia del pato, finalmente mediante el siguiente siguiente comando vemos la distancia de un pato.

`cv2.putText(image, str(Dr), (x, y), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)`

Luego para la detección de otro color realmente ya lo teníamos ya que en la capacitación anterior intentamos agregar una máscara para detectar el color naranja del pico de un pato para que la detección sea más precisa, entonces solo cambiamos los valores para crear una máscara de color azul para en un futuro quizás identificar otros Duckiebots. Después para la calibración de la cámara seguimos los pasos del PDF.

Un error con el que nos encontramos fue que antes de la rectificación la distancia estimada era bastante certera pero luego de la calibración y utilizando la nueva distancia focal, el cálculo de la distancia no se acercaba a la realidad, notamos que si volvíamos a usar la distancia focal anterior era mejor la estimación por lo que lo dejamos así, quedó pendiente a revisión para la siguiente capacitación.

Todo lo anterior lo hicimos relativamente rápido por lo que nos pusimos a arreglar otro aspecto del Duckiebot, fuimos modificando el código que controla el movimiento de este para arreglar algunos fallos como que por ejemplo si apretamos al máximo el botón para acelerar y el de girar también, esperamos que el robot haga una curva bien amplia pero solo giraba. También se nos sugirió avanzar en el desafío de la siguiente capacitación que consiste en un freno automático cuando se detecte un pato cerca, para ello en el python de la cámara publicamos en un nuevo tópico llamado min_distance, de esta forma nos suscribimos en el otro archivo python que controla el movimiento y con el siguiente código funcionó,

En cv_template:
```
self.pub_min_distance = rospy.Publisher("/duckiebot/wheels_driver_node/min_distance", Float32, queue_size = 1)
...
min_distance = 1000
...
# reasignamos la distancia minima
if Dr < min_distance:
    min_distance = Dr
```
En joy_challenge:
```
self.sub_min_distance = rospy.Subscriber("/duckiebot/wheels_driver_node/min_distance", Float32, self.callback_min_distance)
self.min_distance = 1000
...
if B == 1 or self.min_distance < 20:
	self.wheels.vel_left = 0
	self.wheels.vel_right = 0
```
Y luego nos molestó que si se detecta un pato no se podía hacer nada, entonces lo cambiamos para que se pueda retroceder pese a la detección,

```			
cond_1 = B == 1
cond_2 = self.min_distance < 20 if LT == 1.0 else False

if cond_1 or cond_2:
	self.wheels.vel_left = 0
	self.wheels.vel_right = 0
```	
Quizá lo más difícil o que complicó los desafíos es la precisión y como se hace la detección del pato, principalmente porque los colores de mi computador son muy poco nítidos por lo que cuesta modificar los parámetros de la máscara, además si se prenden o apagaban las luces también había que cambiar los limites de los colores y cuando queríamos probar el freno automático tuvimos que dar vuelta una colchoneta de camino para que no se detectara el amarillo de la calle. La intuición me dice que debe haber otros métodos que se nos enseñaran luego para una detección mejor, se me ocurre algo por la forma del pato o entrenamiento con IA, no se realemente. 

Recapitulando en este capacitación aprendí acerca de la teoría de la visión 3D de un robot y sus matemáticas, pero realmente no aplicamos mucho de esto, más que en el cálculo de la distancia.


