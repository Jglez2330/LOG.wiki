Se utilizara el project management la administración de proyecto. De forma paralela se manejan las listas de features, su distribucion, el plan de iteraciones, la descomposicion de historias de usuario y las tareas designadas para cada miembro en la pagina actual.

**Lista de features e historias de usuario identificados de la especificación**

* Los soldados atienden las instrucciones para movilizarse.
* Los soldados interacturan con el medio, buscando un camino por entre los obstaculos.
* El jugador debe llegar hasta la gema, para obtenerla.
* Crear obstaculos en los mapas.
* Diseñar mapas funcionales.
* Base de salida para los soldados.
* Adaptar los tableros a los algoritmos. 

Los soldados deben:
* Tener su propio comportamiento.
* Ocupar su propio espacio.
* Responder con el camino más corto hacia un destino.
* Atacar a discreción.
* Utilizar poderes que el usuario seleccionará.

Los enemigos deben:
* Proteger la gema de forma estratégica.
* Atacar de forma vertical y horizontal.
* Tener una barra de estamina que muestra que se debilita con cada golpe.

Algoritmos Genéticos:
* Crear parámetros de pregeneración.
* Dar origen a una nueva cepa de ennemigos con mayor fuerza.


**Distribución de historias de usuario por criticalidad**

![](https://raw.githubusercontent.com/Aykull/prueba/master/Screenshot%20from%202018-10-28%2002-12-07.png)

_El azul es para la logica_

_El verde es de los soldados_

_El rojo es para los enemigos_

**Plan de iteraciones que agrupen cada bloque de historias de usuario de forma que se vea un desarrollo incremental**

Primer bloque, este bloque cuenta con lo basico para tener un tablero funcional, con un tipo estimado de 20 hrs. 
* Los soldados atienden las instrucciones para movilizarse.
* Los soldados interacturan con el medio, buscando un camino por entre los obstaculos.
* El jugador debe llegar hasta la gema, para obtenerla.
* Crear obstaculos en los mapas.
* Diseñar mapas funcionales.
* Base de salida para los soldados.
* Adaptar los tableros a los algoritmos. 

Segundo bloque, concentrandose en el usuario, es decir en los soldados, con un tiempo estimado de 10 hrs.
* Tener su propio comportamiento.
* Ocupar su propio espacio.
* Responder con el camino más corto hacia un destino.
* Atacar a discreción.
* Utilizar poderes que el usuario seleccionará.

Tercer bloque, seguidamente dandole sus atributos y metodos a los enemigos, estimando 10 hrs.
* Proteger la gema de forma estratégica.
* Atacar de forma vertical y horizontal.
* Tener una barra de estamina que muestra que se debilita con cada golpe.

Cuarto bloque, concentrado en los algoritmos geneticos, para el cual se estima 7 hrs.
* Crear parámetros de pregeneración.
* Dar origen a una nueva cepa de ennemigos con mayor fuerza.

**Descomposición de cada user story en tareas**
* Los soldados atenderán las instrucciones para movilizarse.

1. Agregar funciones al soldado cuando se da un ataque.

2. Detectar cuando se le indica moverse.

* Los soldados interacturan con el medio.

1. Detectar un enemigo.

2. Atacar al enemigo.

3. Detectar una colisión.

* El jugador debe recuperar la gema.

1. Detectar la gema.

2. Tomar la gema.

3. Desbloquear el algoritmo al tomar la gema.

* Crear obstaculos en los mapas.

1. Leer una matriz.

2. Generar los obstaculos con respecto a lo indicado en la matriz.

* Diseñar tableros funcionales.

1. Diseñar tablero con medidas ajustadas a la matriz.

* Crear una base de salida para los soldados.

1. Identificar los soldados en la matriz o grafo.

2. Colocar los soldados en la matriz.

3. En la interfaz demarcar el espacio inicial de los soldados.

* Adaptar los tableros a los algoritmos que se deben usar.

1. Crear una matriz general para representar el tablero.

2. Modificar cada uno de los algoritmos, para usar como parámetro la matriz general.

__Los soldados deben:__

* Tener su propio comportamiento.

1. Crear los movimientos independientes de los demás soldados.

2. Usar ataques seleccionados sólo para ellos.

* Ocupar su propio espacio.

1. Mover el soldado y modificar su ubicación actual como una colisión para la vista de los demás soldados.

* Responder con el camino más corto hacia un destino.

1. Implementar los atgoritmos Dijkstra

* Utilizar poderes que el usuario seleccionará.

1. Implementar una barra con los poderes desbloqueados y un espacio para los aun bloqueados. 


__Los enemigos deben:__

* Proteger la gema de forma estratégica.

1. No permitir el paso de los soldados

* Atacar de forma vertical y horizontal.

1. Implementar ataques

* Tener una barra de estamina que muestra que se debilita con cada golpe.

1. La deteccion del golpe por parte del enemigo

__Algoritmos Genéticos:__

* Crear parámetros de pregeneración.

1. Reproducir a la poblacion 

* Dar origen a una nueva cepa de ennemigos con mayor fuerza.

1. Por medio de los algoritmos geneticos encontrar la mejor generacion

**Asignación de tareas a cada miembro del equipo**

__Jglez2330__

Se encarga de la base, el algoritmo de Pathfinding a*, y el grafo o arbol de expresion minima, asi mismo la logica del proyecto.

__edmobe___

Se encarga de implementar la interfaz y sus tareas

__AngelCurls__

Implementa dos de los algoritmos restantes

__Fabricio__

Implementa dos de los algoritmos restantes

__Aykull__

Se encarga de implementar la interfaz y sus tareas