* Son las estructuras fundamentales de programación
* Combina las ventajas de una lista enlazada y un array
* Métodos insert y delete rápidos
* Los nodos se conectan como aristas
* Están representados como círculos

### Aplicaciones

* Implementa sistemas de archivo
* Organiza la data a buscar
* En bases de datos, la data se guarda en arboles B o alguna variación de estos
* Algoritmos de compresión
* Usados por compiladores

### Terminología

* "Caminar" o "Recorrer"
* Nodo Raíz
* Cada Nodo excepto la raíz tiene un solo puntero hacia arriba, el nodo al cual apunta se conoce como "Padre"
* Nodos con el mismo padre se llaman "Hermanos"
* El tamaño del camino es el número de punteros
* La profundidad es la distancia de un camino único entre la raíz y un nodo
* La raíz tiene profundidad 0
* La altura es el camino mas largo de un nodo a una hoja
* Un nodo es visitado cuando un programa llega a él
* Transversar un árbol es visitar todos los nodos

# Árbol Binario

* Árbol con 2 hijos por nodo, llamados left y right
* El nodo left es menor al padre y el right es mayor
* Dependiendo del orden de inserción, quedará desbalanceado
* Cuando solo tiene un hijo, el método hace bypass

# Árbol AVL

* Llamado así en honor a sus creadores (Adelson-Velskii-Landis)
* Árbol binario con la capacidad de balancearse
* Las alturas de la izquierda y la derecha solo pueden diferir por 1 nodo
* El objetivo del Árbol es reducir los órdenes secuenciales

### Insertar en un AVL

* Insertar un elemento puede atentar contra el balanceo
* Si existe violación, el AVL debe restaurarse usando un método conocido como: Rotación
* Durante la inserción, solo los nodos en el camino de la inserción desde la raíz verán su balance afectado
* La inserción IZQ-IZQ y DER-DER pueden ser resueltas en una sola operación

# Árbol Splay

* Implementación eficiente de un Árbol de búsqueda binaria que toma ventaja de la locación
* Si se accede a un nodo es posible que se use frecuentemente
* Cuando se busca un nodo en un splay tree, éste se reorganiza para mover ese elemento a la raíz
### Rotaciones
* Zig o rotación simple: Se mueve el nodo hasta arriba. Se convierte en la raíz
* Zig-Zag: Es el hijo derecho de un hijo izquierdo o viceversa
* Zig-Zig: Es un hijo izquierdo de un hijo izquierdo
* Zag-Zag. Es un hijo derecho de un hijo derecho. Genera un árbol mejor balanceado
### Operaciones
* Inserción: Se inserta un ítem y se realiza splay, el nodo se vuelve la raíz del árbol
* Buscar: El último nodo es encontrado y se realiza splay, si el elemento es encontrado se le hace splay, si no, se le hace splay al último nodo comparado
* FindMin y FindMax: FindMin recorre el árbol por la izquierda y FindMax por la derecha hasta que ya no se pueda más. Cuando el nodo mayor o menor es encontrado, se le hace splay.
* Remover: Encuentra el nodo a borrar y lo lleva a la raíz. Luego lo borra dejando 2 sub árboles. Estos árboles se pueden unir luego con una función llamada "Join"
# Árbol N-ario
* Como su nombre lo dice puede tener N cantidad de hijos
* Más complejos que los binarios, pero comparten conceptos
* Se les llama no-binarios, generales o k-any
* Se implementa una lista de elementos para acceder a los hijos de un nodo
# B-trees
¿Que es un B-tree?
* Un Árbol perfectamente balanceado
* Los nodos son llamados Páginas
* El objetivo es reducir la profundidad y el acceso a disco
### Propiedades
* La raíz no es una hoja, máximo de m ramas pero no menos de 2 hijos
* Todas las no-hojas deben tener entre m/2 y m hijos
* Una no-hoja con n-1 llaves deben tener n hijos
* Todos los nodos (a excepción de la raíz) debe tener al menos (m/2)-1 llaves y máximo m-1 llaves
* Todos los valores de llave dentro de un nodo deben estar en orden ascendente
* Todas las hojas deben estar al mismo nivel
### Método insert
* Tenga en cuenta que crece hacia arriba desde la raíz
* Pasos
*  - Buscar la llave para insertar, habrá un path determinado ppr las llaves
*  - Si la llave no está en el árbol, el path terminará en una hoja
*  - Si la hoja no está llena, la inserción posible
*  - Si está llena, hará un Split
***
*  - Splitting involucra:
*    - Separar un nodo en mitades al mismo nivel
*    - La llave del medio se va hacia arriba en el path de búsqueda repitiendo el proceso de inserción en el nodo precedente
*    - La ascensión de la llave del medio puede propagarse hasta la raíz
### Delete
* Es análogo a insertar pero más complejo
* Se debe asegurar que un nodo no quede demasiado pequeño
* Hay 3 casos para eliminar una llave:
*  - La llave está en un nodo que tiene más que (m/2)-1 llaves: Se elimina
*  - La llave está en un nodo que no es una hoja: Se elimina, Se reemplaza con la llave más alta a la izquierda de la llave borrada, si las llaves que van a ser usadas para reemplazar a la eliminada pertenecen a un nodo con la cantidad mínima, se unen 2 nodos mínimos
*  - La llave está en un nodo que tiene igual que (m/2)-1 llaves
***
# Variaciones del B-tree
# B+ tree
### Ventajas
* Los registros pueden ser buscados en un numero igual de acceso al disco
* La altura del árbol se mantiene balanceada
* Podemos acceder a la data secuencialmente y directamente
* Las llaves son usadas para indexar
* Más rápidas búsquedas debido a que la data está guardada en las hojas únicamente
# B* tree
* Variación del B-tree
* - Todos los nodos excepto la raíz tienen un máximo de m hijos
* - Cada nodo, excepto la raíz y hojas, tienen al menos (2m-1) hijos
* - La raíz tiene mínimo 2 y máximo ((2m-2)/3)+1 hijos 
* - Todas las hojas están al mismo nivel
* - Una hoja con k hijos contiene k-1 llaves
* Usa espacios más eficientemente, la inserción es más lenta
* ¿Como funciona la inserción?
* - Se resiste a hacer split, hace notaciones locales
# Expression trees
* Una aplicación importante del árbol binario
* Propiedades:
* - Cada hoja es un operando
* - La raíz y los nodos internos son operadores
* - Cada subárbol es una subexpresión con raíz como el operador
* Son usados en compiladores
