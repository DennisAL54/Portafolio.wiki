### ¿Que es un algoritmo?

* Una serie de pasos. Operaciones poco ambiguas y ordenadas que producen un resultado en un tiempo finito
* Se representan mediante diagramas de flujo
* Eficiencia: Tiempo que le toma lograr una operación

### Un algoritmo:

1. Es Finito: Termina luego de cierto tiempo
2. Es Definitivo: Cada paso está bien definido
3. Tiene una entrada bien definida
4. Tiene una salida
5. Es efectivo: Cumple su propósito
6. Es Determinístico: Los resultados de cada paso están definidos de forma única por las entradas y por el resultado de pasos anteriores

### ¿Que es un análisis de Algoritmos?

Es un método que ayuda a estimar el consumo de recursos del algoritmo

### ¿Por qué analizar un algoritmo?

* Clasificar problemas
* Predecir desempeño
* Entender y mejorar la implementación
* Estimar recursos

### Factores que afectan el desempeño

* Sistema (CPU, memoria, etc...)
* Compilador
* Lenguaje
* Sistema operativo
* Desarrollador
* Tamaño de entrada
* Aplicaciones corriendo en la computadora

## Características de interés

Tiempo (CPU)
* Por cuanto tiempo correrá una implementacion en una pc

### Otras características

* Ancho de banda
* Espacio en el disco
* Recursos de la PC
* Dispositivos periféricos

### Buenas medidas, Malas medidas

* Empírico (Benchmark)
* Situacional (Data simulada, Casos de prueba)
* Analítico (Modelo matemático)

### ¿Cual es el mejor enfoque?

* Complejidad Computacional
* Problemas de acuerdo a su dificultad
* Complejidad de tiempo

## Complejidad de tiempo

* Clasificación por tiempo
* Analiza el crecimiento

### ¿Que es tiempo?

* Tiempo de reloj
* CPU
* Numero de instrucciones ejecutadas

### Tiempo constante
Algunas operaciones que usan un tiempo constante:
* Asignar un valor a una variable
* Insertar un elemento a un array
* Eliminar un elemento de un array
* Eliminar un valor de un hash vía llave
### Tiempo logarítmico
* Crece más lento entre más grande sea N
* Ejemplos: Búsqueda binaria, insertar o eliminar de un heap
### Tiempo linear
* Asume que el estamento dentro del loop es 0(1)
* For normal
### Tiempo linearítmico
* Son capaces de un buen desempeño con grandes conjuntos de datos
* Ejemplos: HeapSort, MergeSort, QuickSort
### Tiempo cuadrático
* Aplica búsqueda lineal (A una matriz)
* Complejidad de tiempo alta (Como en quicksort)
* Insertion Sort
### Velocidad de reloj

* Frecuencia del CPU
* Se mide en hertz
* Mayor frecuencia es igual a mayor velocidad de reloj
* Cuantas instrucciones pueden ser ejecutadas en un tiempo de reloj

### Eficiencia del CPU

Depende de los ciclos por minuto, o de las instrucciones ejecutadas por minuto

### Instrucciones elementales

* Siempre toman el mismo tiempo
* No importa cuantos ciclos tome ejecutarse
* Variable T representa el tiempo

### Instrucciones de tiempo constante

* Operaciones básicas aritméticas
* Operadores Bitwise
* Operadores Lógicos
* Jumps
* Asignaciones

### Lo mejor, lo peor y lo prometido

* El mejor escenario: Menor uso de recursos
* El peor escenario: Mayor uso de recursos
* Escenario promedio: Uso promedio

### Notación Big-O

* Se puede calcular como una función del tamaño de la entrada
* Es posible expresar una aproximación de esta función usando una notación matemática llamada "Orden de Magnitud" o Big-o

