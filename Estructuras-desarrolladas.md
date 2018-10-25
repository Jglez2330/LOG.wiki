# Grafos

Es una representación gráfica de diversos puntos que se conocen como nodos o vértices, los cuales se encuentran unidos a través de líneas que reciben el nombre de aristas. Al analizar los grafos, se desarrollan las relaciones recíprocas entre aquellas unidades que mantienen algún tipo de interacción.

Los grafos pueden ser clasificados de diversas maneras según sus características. Los grafos simples, en este sentido, son aquellos que surgen cuando una única arista logra unir dos vértices. Los grafos complejos, en cambio, presentan más de una arista en unión con los vértices.

Por otra parte, un grafo es conexo si dispone de dos vértices conectados a través de un camino. ¿Qué quiere decir esto? Que, para el par de vértices (p, r), tiene que existir algún camino que permita llegar desde p hasta r.
En cambio, un grafo es fuertemente conexo si el par de vértices tiene conexión a través de, como mínimo, dos caminos diferentes.

Un grafo simple, además, puede ser completo si las aristas están en condiciones de unir todos los pares de vértices, mientras que un grafo es bipartito si sus vértices surgen por la unión de un par de conjuntos de vértices y si se cumple una serie de condiciones

El grafo puede ser o no dirigido, en el caso de que sea dirigido es un par ordenado del grafo teniendo un nodo inicial y otro final, si no es dirigido es un par no ordenado.

Por otro lado un grafo mixto es aquel que se define con la capacidad de poder contener aristas dirigidas y no dirigidas. Tanto los grafos dirigidos como los no dirigidos son casos particulares de este. 

![TG](https://upload.wikimedia.org/wikipedia/commons/thumb/6/65/Connexe_et_pas_connexe.svg/400px-Connexe_et_pas_connexe.svg.png)

### Propiedades de los grafos
* __Adyacencia:__ dos aristas son adyacentes si tienen un vértice en común, y dos vértices son adyacentes si una arista los une.
* __Incidencia:__ una arista es incidente a un vértice si ésta lo une a otro.
* __Ponderación:__ corresponde a una función que a cada arista le asocia un valor (costo, peso, longitud, etc.), para aumentar la expresividad del modelo. Esto se usa mucho para problemas de optimización, como el del vendedor viajero o del camino más corto.
* __Etiquetado:__ distinción que se hace a los vértices y/o aristas mediante una marca que los hace unívocamente distinguibles del resto.


# Listas enlazadas 

