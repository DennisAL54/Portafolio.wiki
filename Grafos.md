* Amplio rango de aplicaciones
* Única forma de mostrar relaciones entre objetos
* Tiene aplicaciones en todas las áreas de conocimiento
* Un grafo agrupa entidades físicas o conceptuales
* - Vértices = Nodos
* - Aristas = Arcos o líneas que muestran las relaciones
* Un grafo se denota como: G={V,A}
* Un grafo dirigido usa flechas y solo puede ir en 1 dirección
* Uno no dirigido puede ir en cualquier dirección y utiliza líneas
* Una arista puede tener peso asociado que denota magnitud
* Los grafos con peso en las aristas se les llama grafos con peso
* El grado de un nodo es el numero de aristas en un grafo no dirigido 
* En uno dirigido, Indegree es el número de Aristas que llegan y el OutDegree es el número de aristas que salen
* Un ciclo es un camino que vuelve al mismo nodo
* Un DAG es un grafo acíclico, osea, que no tiene ciclos
* Un grafo esta conectado si hay un camino entre cada par de nodos que lo componen
* Uno fuertemente conectado es un grafo conectado que además está dirigido
# Representación
* Se utilizan 2 aproximaciones para representarlo:
* - Usando una matriz conocida como "matriz de adyacencia"
* - Usando una representación dinámica conocida como lista de adyacencia
* Elegir entre una u otra dependerá del tipo de array y las operaciones que se realizarán
* Con un grafo G={V,A} si hay relación entre nodos se coloca un 1 en la matriz, a no ser que tenga peso, en cuyo caso se coloca el peso
* Una lista de adyacencia es una lista enlazada donde cada elemento representa un nodo del grafo. Cada elemento tiene una lista de relaciones con otros nodos.
# Atravesando un grafo
* Atravesar un grafo involucra visitar todos los nodos alcanzables desde un nodo específico
* Algoritmo de recorrido básico:
* - V es el set de Vértices
* - W es el set de nodos visitados, inicialmente solo contiene V
### Breadth-First
* Usa una cola que mantiene vértices marcadas
* First In First Out se consigue desde V, todas las vértices adyacentes son procesadas primero, después todos los adyacentes de los adyacentes de V y así...
### Depht-First
* Utiliza un orden de procesamiento Last In First Out
* Los nodos analizados comienzan con V. V es marcado como visitado y puesto en la pila. A la cima de la pila se le hace pop. Cada nodo adyacente no visitado de V es empujado a la pila
* Continuar hasta que no haya elementos en la pila
# El camino mas corto
## Dijkstra
* Encuentra el camino más corto entre 2 nodos
* Es bastante costoso computacionalmente
* Teniendo un grafo dirigido ponderado de N nodos no aislados, sea x el nodo inicial. Un vector D de tamaño N guardará al final del algoritmo las distancias desde x hasta el resto de los nodos.
* - Inicializar todas las distancias en D con un valor infinito, ya que al inicio se desconocen, exceptuando la de x, que se debe colocar en 0, debido a que la distancia de x a x sería 0.
* - Sea a = x (Nodo actual)
* - Se recorren todos los nodos adyacentes de a, excepto los nodos marcados. Se les llamará nodos no marcados (Vi).
* - Para el nodo actual, se calcula la distancia desde dicho nodo hasta sus vecinos con la siguiente fórmula: dt(Vi) = Da + d(a,Vi). Es decir, la distancia del nodo ‘Vi’ es la distancia que actualmente tiene el nodo en el vector D más la distancia desde dicho nodo ‘a’ (el actual) hasta el nodo vi. Si la distancia es menor que la distancia almacenada en el vector, entonces se actualiza el vector con esta distancia. Es decir, si dt(Vi) < DVi → DVi = dt(Vi)
* - Se marca como completo el nodo a.
* - Se toma como próximo nodo actual el de menor valor en D (puede hacerse almacenando los valores en una cola de prioridad) y se regresa al paso 3, mientras existan nodos no marcados.
## Floyd
* Floyd calcula usando programación dinámica al camino más corto de cada nodo a cada nodo
* Representa el grafo como una matriz de pesos, cada arco tiene un peso, si el arco no existe el valor del peso es infinito
* Determina una nueva matriz donde cada elemento es el camino más corto entre vértices
* Se hace uso de una sucesión de matrices para formar una nueva.
## Spanning tree
* Grafo no dirigido que tiene relaciones simétricas entre vértices
* Una tarea común es determinar si por cada par de vértices hay un par que se conecta a ellos
* Es un subconjunto de grafos que cubre todos los nodos y cuyas aristas tienen una suma de pesos mínimos
* Un árbol es un subset de grafos conectados y sin ciclos
* - Si tiene n vértices, tiene n-1 Aristas
* - Tiene un único camino entre 2 vértices de un árbol
* - Si una arista es añadida resulta en un ciclo
* Si todas las vértices están en un árbol es un grafo conectado
## Prim
* Incrementa constantemente el tamaño del Árbol agregando vértices con distancias mínimas a las anteriores
* Con esto entonces las aristas que se consideran son aquellas pertenecientes al árbol
* Cuando no quedan aristas por añadir el árbol está completo
