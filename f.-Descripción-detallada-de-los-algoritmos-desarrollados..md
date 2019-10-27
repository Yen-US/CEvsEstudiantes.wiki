# Descripción detallada de los algoritmos desarrollados

## Backtracking

Este algoritmo se encarga de encontrar una solución (camino) al problema, no se enfoca en la mejor solución sino solo en conseguir una. ¿Cómo lo hace? El algoritmo comienza con un estado, si este es válido intentará avanzar hasta que complete la solución o tenga un fallo. De ocurrir una falla el algoritmo hace Backtracking (Se devuelve) al estado anterior e intenta con la siguiente opción. El Algoritmo comienza con el método Search que se encarga de indicar sobre cuál tablero se realizará la búsqueda y cuál será la posición de inicio, para llamar al método Solver

![N_queens_problem](https://user-images.githubusercontent.com/18080793/67628046-f554d780-f824-11e9-9689-3bef6ebe4ba1.gif)



**Implementación**

El Solver es un método recursivo cuyo caso base es que la posición x,y sea igual a la posición final del laberinto, Si este no se cumple, se valida entonces que la posición x,y no sea un obstáculo mediante el método is_safe(maze,x,y) que revisa:

1. Que la posición se encuentre dentro de las dimensiones del tablero.
2. Que el valor que guarda esa posición sea igual a cero (Espacio permitido). 

Si la posición es permitida, la agrega a la lista de posiciones de la ruta y procede a analizar los espacios contiguos para ver si son una opción ( Recursividad de la función Solver). Si alguna es una opción se continúa con el proceso hasta que llegue a la meta o encuentre que esa ruta no permite solucionar el laberinto. De ser lo último, se realiza Backtracking eliminando la última posición agregada a la lista e intentando con la siguiente celda. El proceso se repite hasta que encuentre una ruta o hasta que indique que no hay una solución al laberinto.

![backtracking](https://user-images.githubusercontent.com/18080793/67628049-fe45a900-f824-11e9-94dd-5526713cbbfb.gif)


Para mas detalles observar el directorio del proyecto [Backtracking](https://github.com/yenus210/CEvsEstudiantes/blob/master/path/Backtracking.cpp)


## Pathfinding - A*

Este algoritmo Pathfinding busca encontrar una de las rutas más cortas entre dos puntos, está basado en Dijkstra y es utilizado para la resolución de laberintos. Se caracteriza por ser preciso y rápido. A* se implementa sobre una matriz de celdas.El algoritmo inicia tomando la primer celda y añadiéndola a la lista abierta. Luego entra en un loop que permanecerá activo mientras la lista abierta posea elementos, en otras palabras, acabará cuándo esté vacía . Se procede a sacar la celda con menor valor de F de la lista abierta y se añade a la lista cerrada, ahora evalúa todas las posibilidades que provee una celda.

![aimagestar](https://user-images.githubusercontent.com/18080793/67628047-f8e85e80-f824-11e9-8e75-96a3b14e730b.gif)

      
**Implementación**
 
Primero se revisa si la celda actual es el destino (la salida) si no lo es, para cada celda adyacente a la celda actual se verifica si es una posición válida (Es decir que no sea un obstáculo) y calcula su G (Su valor es acumulativo), su H con la fórmula Mahattan H = abs(xf - xa) + abs(yf - ya) y el valor F = G + H. Seguido se analiza si debe cambiar de padre, esto se realiza solo si existe alguno que le haga tener un valor de G más pequeño, luego se insertan en la lista abierta. Este proceso se repetirá, sacando siempre de la lista la celda con el menor valor de F. Cuando la lista abierta quedé vacía, el algoritmo ha terminado y se procede a trazar el camino. El método trace_path se encarga de esto, toma la matriz de celdas, comenzando por el final y va añadiendo la celda a una lista con comportamiento de Stack y el siguiente en insertar será su padre. De esta forma se consigue la ruta para llegar de una celda al salida del tablero. Al final se toman los datos contenidos en el "Stack" para generar un string con las posiciones de la ruta que se debe seguir.

![asatr](https://user-images.githubusercontent.com/18080793/67628048-fbe34f00-f824-11e9-81fb-ab2777ddeb64.gif)

Para mas detalles observar el directorio [A*](https://github.com/yenus210/CEvsEstudiantes/blob/master/path/A_star.cpp)

## Genético

El algoritmo genético que se implemento sigue los siguientes pasos:

![i_14 4](https://user-images.githubusercontent.com/18080793/67628450-0bfe2d00-f82b-11e9-8fcb-d6024cbcffc1.gif)

**Generar Poblaciones**: Para representar una población se programó la clase Estudiantes que permite realizar operaciones como crear, obtener los mejores, mutación y cruce. El objeto almacena un array de Estudiantes, pues la población posee un tamaño fijo (10 estudiantes). Como primer paso del algoritmo, se instancia cinco poblaciones de estudiantes respectivamente.

 ![poblacion](https://user-images.githubusercontent.com/18080793/67628448-06084c00-f82b-11e9-871b-41cc8c70f94b.gif)

**Cruce:** Para realizar el cruce se desarrolló la función Cruce esta primero toma los mejores dos Estudiantes para cruzarlos entre sí, de manera que se crucen todos sin repetición, mezclando los genes de ambos padres de forma aleatoria.
Para realizar la manipulación de los genes se sobrecargó creo un switch que permite crear estos cruces. Este retornará un nuevo Estudiante con la mezcla de la información de ambos padres, cada  nuevo estudiante posee distintos atributos como resistencia, velocidad y vida.

![cruce](https://user-images.githubusercontent.com/18080793/67628446-03a5f200-f82b-11e9-8b4d-787ad383773c.gif)

**Mutación:** El método Mutación se encarga de la mutación, que ocurre con una probabilidad relativamente baja. Sí el individuo será mutado, se escoge aleatoria mente un atributo para mutar y dentro de este, se selecciona un gen random para mutar.

![mutacion](https://user-images.githubusercontent.com/18080793/67628444-01439800-f82b-11e9-8242-a50ac3dbb4e2.gif)


Para mas mas detalles observar el directiorio [Genético](https://github.com/yenus210/CEvsEstudiantes/tree/master/genetico)

## Disparos

Este algoritmo se implementa para la detección de los estudiantes cuando se encuentren cerca de una torre, esto lo que permita es hacer una censado tipo radar, lo que permite apuntar a los estudiantes sin importar la dirección de estos, ya que de esta manera se asegura que en el juego pueda tener estudiantes reprobados. 


![quest1](https://user-images.githubusercontent.com/18080793/67628584-6d270000-f82d-11e9-8b79-3da00c7ddd91.png)


## Grid

Este algoritmo lo que permite es colocar las torres dentro de la matriz creada, lo cual permita que puedan atacar a los estudiantes para luego obtener los puntos de jugabilidad y así seguir colocando mas torres(cursos) dentro del curso