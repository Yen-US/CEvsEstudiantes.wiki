# Problemas encontrados en forma de bugs

Disparos a estudiantes 

El juego al ser un tower defense debía poder disparar a cualquier tipo de estudiante sin importar de la posición alrededor de la torre en la que se encontraba. 

Solucionado: Lo que se hace es un barrido tipo radar, con el que se detecte el estudiante a la n cantidad de casillas en la que está pasando el estudiante, esto permite que el estudiante sufra daño en cualquier parte. 

Interfaz 

La interfaz debía controlar todos los elementos gráficos del juego, por lo que estudiantes y torres debían estar siempre visibles.

Solucionado: Se procede a acomodar todas las partes respectivamente, por lo que al final, se pueden tener todos los elementos en pantalla respectivamente.

Poblaciones

El juego debía contar con poblaciones de estudiantes que intentaran pasar por el terreno para poder llegar, estas debían ser compuestas por n estudiantes, con diferentes características.

Solucionado: El problema estaba en la no instanciación correcta de los atributos de los estudiantes, al final se corrige agregando estos a un constructor y así cada estudiante de cada población tiene sus conjunto independiente de características. 

Server

Un punto era crear un Restufll Api en Java, el cual pudiese controlar todo el algoritmo genético y enviar las poblaciones un server este era obtenido por el juego y así obtener en formato XML los estudiante y hacer parsing de este para trabajarlo.

No solucionado del todo: El server se trabajó con Glassfish, pero al final no lograba establecer una conexión con el sitio web, por lo que no se podía enviar el algoritmo, lo que se hace es pasar el código de Java a C++ para poder trabajarlo en le juego, si bien es cierto no se pudo implementar el api su código existe.

