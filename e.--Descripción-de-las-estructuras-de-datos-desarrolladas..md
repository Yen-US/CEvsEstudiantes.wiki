# Descripción de las estructuras de datos desarrolladas

## Lista Enlazada

 ![LinkedList](https://user-images.githubusercontent.com/18080793/56631967-d9257300-6614-11e9-9af2-f47abb9d1a7c.gif)

**Descripción:** Las listas enlazadas son líneas de diferentes datos, las cuales están compuestas por nodos, tienen el dato deseado y la dirección del nodo anterior a él, en el caso del último nodo el siguiente tiene un valor de "null". Para acceder a la lista se tiene que tener la dirección del último nodo que se agregó y se va ir recorriendo la lista llamando al siguiente nodo encontrar el dato deseado o hasta llegar al final de la lista.

**Implementación:** Se implementan las listas enlazadas para almacenar los objetos tipo estudiantes con sus diversas caracterisitcas, de igual forma se utilizan para almacenar las posiciones de las torres cuando son colocadas en el grid de la matrix, esto para enlazarlas con los algoritmos de búsqueda que se implementasn en el proyecto, de igual forma el algritmo Backtracking lo utiliza para contemplar sus nodos.


![lista](https://user-images.githubusercontent.com/18080793/67627826-f3891500-f820-11e9-9417-5e459aa4d44d.gif)
 

## Matriz


![matrix](https://user-images.githubusercontent.com/18080793/64989774-81212e80-d88b-11e9-8a34-97ff6eed5193.gif)


**Descripción:** Las matrices es un arreglo de dos listas enlazadas unidimensionales adyacentes, los cuales al estar unidas forma un espacio dimensional para el almacenamiento de datos, los cuales guardan un conjunto de datos no solo en un espacio de la fila, sino en una columna asociada a la misma, esta puede crecer tantas veces sea necesario según la naturaleza de la función.

**Implementación**: La implementación de la matriz está en los algortimos A* y Backtracking, encargados de  buscar estos se basan en una matriz, la cual detecta los diferentes obstáculos que estarán en el camino. 

![matriz](https://user-images.githubusercontent.com/18080793/67627839-39de7400-f821-11e9-85b4-81a096a28ccc.gif)
