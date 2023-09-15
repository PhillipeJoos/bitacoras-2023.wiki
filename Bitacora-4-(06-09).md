La capacitación comenzó con una clase teórica acerca de la visión computacional, donde se vio qué son las imágenes y sus tipos, los espacios de colores, operaciones y detección de objetos (Blob). Luego se nos planteo el desafío semanal, consistió en detectar un pato de hule mediante una máscara de su color con la cámara del robot, para ello debíamos modificar el código de un archivo python de manera tal que suscritos a la cámara publicáramos una imagen nueva con los patos encerrados en un cuadrado.

Recordando los comandos de ROS que se nos enseño en capacitaciones anteriores, identificamos el tópico al que nos teníamos que suscribir para modificar la imagen que captura la cámara del DuckieBot y publicamos en un tópico nuevo que llamamos "processed". Luego rellenamos todos los parámetros que había que modificar y con un poco de suerte, acertamos el limite inferior y superior del color del pato, por lo que ya habíamos más o menos completado el desafío. El resto de la capacitación fue nosotros jugando con distintas combinaciones de colores y tamaños para que la máscara que identifique al pato fuera más precisa. 

Completamos el desafío sin mayores complicaciones salvo del error que podíamos identificar relativamente bien el pato pero el rectángulo se dibujaba mal. Me puse a revisar la documentación de Open CV y noté que para el ancho y alto del rectángulo sumaban las coordenadas x e y, guardados por "cv2.boundingRect". La siguiente linea de código lo solucionó,

`x,y,w,h = cv2.boundingRect(cnt)`

`cv2.rectangle(image, (x,y), (w,h), (0, 0, 255), 2)`---> `cv2.rectangle(image, (x,y), (x + w,y + h), (0, 0, 255), 2)`

Quizá los más difícil del desafío fue aprender acerca de los distintos espacios de colores, me refiero como identificar un color en específico con 3 parámetros, como equipo decidimos utilizar HSV dado que la paleta de colores queda totalmente descrita por un cono, por lo que el valor que realmente diferencia un color es el ángulo en la circunferencia que se crea si se deja la altura y radio fijos.

En un momento se nos acercó un ayudante a verificar si habíamos completado el desafío o si necesitábamos de alguna ayuda, prácticamente ya estaba solucionado el desafío por lo que nos invitó a probar como funcionaba la identificación de patos en DuckieTown. Como era de esperar no funcionaba de manera totalmente certera la identificación por lo que modificamos el tamaño del rectángulo, esto ayudó, pero el principal problema es que se detectaban las lineas del camino que son también de color amarillo. Entonces como grupo concluimos que la detección de objetos por color no es la solución óptima para robots así, dado que la cámara esta expuesta a objetos que pueden tener el mismo color lo que lleva a una identificación errónea. Además el ayudante nos indicó que este es uno de los motivos por el cual se usan patos de hule, que tienen un color bien característico y que tiene buen contraste con el fondo, lo que permite una fácil identificación.

Recapitulando en esta capacitación aprendí que es una imagen para un computador y como procesarla para poder identificar distintos objetos en ella mediante una máscara de color. También aprendí acerca de algunos espacios de colores y algunos comandos de Open CV.

<p align="center">
  <img width="300" height="400" src="https://github.com/PhillipeJoos/bitacoras-2023/assets/142457304/c3fa7dd2-7fa4-403c-ad4c-aec7317c7c3f">
</p>
