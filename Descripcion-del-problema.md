El proyecto consiste en programar el videojuego League of Gems de tipo Online Battle Arena similar a League of Legends, de forma tal que un único jugador pueda controlar un pequeño grupo de soldados que atenderán a las instrucciones del usuario para movilizarse y poder interactuar con el medio, teniendo que superar un grupo de enemigos que protegerán una Gema en cada pantalla.

Cada vez que el jugador logre superar a su enemigos, gana la gema respectiva de cada pantalla. Cada gema representará un algoritmo distinto para búsqueda de Árbol de Expansión Mínima, que deberá utilizarse como algoritmo base en la siguiente pantalla para movilizar a sus jugadores a través del tablero.

El videojuego deberá tener las siguientes partes bien definidas:

__a. Tableros:__ El juego tendrá 6 pantallas distintas con 1 gema cada una y la pantalla final que tiene la gema ganadora, en cada pantalla se utiliza un algoritmo distinto de los siguientes: __[INICIO] - [PRIM] - [KRUSKAL] - [DIJKSTRA] - [PATHFINDING]*__. Deberán ser diseñadas de forma que los soldados no puedan caminar en línea recta de lado a lado ni de arriba a abajo, los obstaculos seran creados (arbustos, bloques, árboles, etc) y deben ser distintas entre sí, por lo que debe diseñar tableros funcionales.

Un tablero funcional tendrá una base de salida para sus soldados, y tendrá una base de enemigos que estarán protegiendo la gema en cada pantalla. Adapte los tableros, al algoritmo que se debe usar en cada uno, ya que hay un caso de Pathfinding.

__b. Soldados y movimiento:__ Utilice un equipo de 15 soldados los cuales iniciarán la partida al extremo izquierdo de la pantalla en su base de resguardo. Cada uno debe tener su propio comportamiento, ocupará su propio espacio en el tablero y tendrá su propia respuesta al algoritmo de búsqueda del camino más corto hacia el destino seleccionado por el jugador. Investigar la forma de programar el control de los jugadores.

Los soldados podrán atacar a discreción según el modelo Online Battle Arena, utilizando poderes que el usuario seleccionará estratégicamente. Esto se detalla en la sección d.

__c. Enemigos:__ Los enemigos deberán ser mayoría, usted puede decidir el nivel del juego al inicio de la campaña escogiendo entre _Fácil_ - 5 enemigos de más, _Medio_ - 10 enemigos de más, _Difícil_ - 20 enemigos de más. Los enemigos no deben caminar, únicamente estarán protegiendo la gema de forma estratégica y podrán atacar vertical y horizontalmente dependiendo de dónde se encuentre el soldado que lo ataca. Cada enemigo contara con una barra de stamina, la cual disminuira con cada golpe recibido.

Los enemigos son trabajados con un algoritmo genético guiado por la forma en que los enemigos ataquen, las generacion de enemigos tendran aptitudes, las cuales mutaran, generando rasgos con los cuales seran mas fuertes y mas dificiles de vencer.

__d. Barra de Ataques:__ El juego tendrá una barra de ataques en la parte inferior y el jugador tendrá la posibilidad de arrancar con 2 ataques desbloqueados, cada vez que el jugador logra superar una pantalla, se desbloquearán 2 ataques más y así sucesivamente hasta que en el último nivel se puedan utilizar todos los tipos de ataque. Se diseña un sistema de ataques que permiten la fluidez del juego segun la dificultad seleccionada. 

Cada soldado debe tener una barra de stamina encima que se debilitará con cada golpe recibido. Si un soldado muere, se regenerará en la siguiente pantalla, esto permitirá que haya posibilidad de ir superando los enemigos que serán más fuertes.

__e. Log de movimientos:__ El juego deberá tener una pantalla en la esquina inferior derecha donde se imprimirá, qué algoritmo se está usando en esa pantalla, y se detallarán todos los movimientos que hace cada soldado cuando el usuario selecciona un punto al cual deben llegar y mostrará la leyenda “Soldados reunidos” una vez que todos estén ubicados en el punto. Si los soldados logran divisar enemigos deberá salir en la pantalla “Enemigo se aproxima”, para lo cual debe diseñar un sistema que detecte que más adelante hay enemigos.