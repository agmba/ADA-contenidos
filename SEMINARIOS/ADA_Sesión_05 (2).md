| Análisis y diseño de algoritmos    |     |     |     |     |     | Sesión 05  |     |     |
| ---------------------------------- | --- | --- | --- | --- | --- | ---------- | --- | --- |
Contenidos que se trabajarán en la sesión
-  Árboles binarios, árboles binarios ordenados y árboles AVL
-  Tablas
-  Montículos y colas de prioridad

Test 1
Cuál sería el montículo de mínimos (implementado con un vector) resultante después de haber insertado los
siguientes elementos en el orden indicado: 5, 1, 2, 3, 8

| a)  | 0   | 1   | 2   |     | 3   | 4   | 5   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

|     | 1   | 3   | 2   |     | 5   | 8   | . . .  |     |
| --- | --- | --- | --- | --- | --- | --- | ------ | --- |

| b)  | 0   | 1   | 2   |     | 3   | 4   | 5      |     |
| --- | --- | --- | --- | --- | --- | --- | ------ | --- |
|     | 1   | 2   | 8   |     | 5   | 3   | . . .  |     |

| c)  | 0   | 1   | 2   |     | 3   | 4   | 5      |     |
| --- | --- | --- | --- | --- | --- | --- | ------ | --- |
|     | 1   | 2   | 3   |     | 5   | 8   | . . .  |     |

| d)  | 0   | 1   | 2   |     | 3   | 4   | 5      |     |
| --- | --- | --- | --- | --- | --- | --- | ------ | --- |
|     | 1   | 3   | 8   |     | 5   | 2   | . . .  |     |

Test 2
¿Cuál de los siguientes vectores podría ser la representación de un montículo?
a)
| 0  1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   |
| ------ | --- | --- | --- | --- | --- | --- | --- | --- |
| 5  10  | 12  | 8   | 20  | 15  | 25  | 30  | 40  | 50  |

b)
| 0  1    | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   |
| ------- | --- | --- | --- | --- | --- | --- | --- | --- |
| 90  80  | 70  | 60  | 50  | 40  | 30  | 20  | 10  | 5   |

c)
| 0  1    | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   |
| ------- | --- | --- | --- | --- | --- | --- | --- | --- |
| 15  80  | 75  | 60  | 50  | 40  | 30  | 20  | 10  | 5   |

d)
| 0  1    | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   |
| ------- | --- | --- | --- | --- | --- | --- | --- | --- |
| 90  40  | 70  | 60  | 50  | 30  | 20  | 10  | 5   | 2   |

Test 3
Comparando, de acuerdo con las implementaciones estudiadas en teoría, el coste para el caso
peor (orden de complejidad O) de la implementación de un montículo de mínimos realizada con un
vector y con una estructura dinámica de árbol binario, ¿cuál de estas afirmaciones es incorrecta?
a) El coste de las operaciones habituales sobre montículos es el mismo en ambas
implementaciones.
b) El coste de la operación de consulta del menor tiene la misma complejidad en ambas
implementaciones.
c) El coste de la operación de inserción es mayor en la implementación con un árbol que con
un vector.
d) El coste de la operación de borrado es O(log n) en la implementación con un vector.
Test 4
¿Cuál es el contenido del montículo h de mínimos, que inicialmente se encuentra vacío, después
del siguiente pseudocódigo que representa una secuencia de operaciones?
h.InsertarMonticulo (7)
h.InsertarMonticulo (6)
h.InsertarMonticulo (4)
h.InsertarMonticulo (1)
h.InsertarMonticulo (9)
h.BorrarMonticulo (nodo)
h.InsertarMonticulo (2)
h.InsertarMonticulo (3)
h.BorrarMonticulo (nodo)
h.InsertarMonticulo (5)
a)
0 1 2 3 4 5 6 7 8 9
4 3 5 9 7 6 … … … …
b)
0 1 2 3 4 5 6 7 8 9
6 4 3 9 7 5 … … … …
c)
0 1 2 3 4 5 6 7 8 9
3 4 5 9 7 6 … … … …
d)
0 1 2 3 4 5 6 7 8 9
3 4 6 9 7 5 … … … …

Test 5
¿Cuál es el contenido del montículo que representa una cola prioritaria (más prioritario el valor
mayor), que inicialmente se encuentra vacía, después del siguiente pseudocódigo que representa
una secuencia de operaciones?
|        | ColaP.InsertarCP (5)  |     |     |     |
| ------ | --------------------- | --- | --- | --- |
ColaP.InsertarCP (2)
ColaP.InsertarCP (6)
ColaP.InsertarCP (3)
ColaP.InsertarCP (7)
ColaP.InsertarCP (4)
ColaP.BorrarCP (nodo)
ColaP.InsertarCP (9)
ColaP.InsertarCP (2)
ColaP.BorrarCP (nodo)

a)
| 0  1  | 2  3  | 4  5  | 6  7  | 8  9  |
| ----- | ----- | ----- | ----- | ----- |
| 6  4  | 2  2  | 3  5  | …  …  | …  …  |

b)
| 0  1  | 2  3  | 4  5  | 6  7  | 8  9  |
| ----- | ----- | ----- | ----- | ----- |
| 6  4  | 5  2  | 3  9  | …  …  | …  …  |

c)
| 0  1  | 2  3  | 4  5  | 6  7  | 8  9  |
| ----- | ----- | ----- | ----- | ----- |
| 6  2  | 5  4  | 3  2  | …  …  | …  …  |

d)
| 0  1  | 2  3  | 4  5  | 6  7  | 8  9  |
| ----- | ----- | ----- | ----- | ----- |
| 6  4  | 5  2  | 3  2  | …  …  | …  …  |

Test 6
Llamaremos árbol de selección a un árbol binario donde cada nodo no hoja almacena el valor
mínimo entre sus dos hijos. ¿Qué propiedad se cumple respecto a los árboles binarios ordenados
y/o a los árboles de selección?
a) Todo árbol de selección es un árbol binario de búsqueda.
b) En un árbol de selección, la raíz siempre contiene el valor mínimo global de todo el árbol.
c) El recorrido en inorden de un árbol de selección siempre produce una secuencia ordenada de
menor a mayor.
d) Un árbol de selección no admite hojas en distintos niveles.

Test 7
¿Cuál de los siguientes pares de recorridos de un árbol binario permite reconstruir de forma
ÚNICA dicho árbol (suponiendo que no hay elementos duplicados)?
a) Preorden e inorden
b) Preorden y postorden
c) Inorden y anchura
d) a y c son correctas
Problema 1
Tenemos un árbol binario con 5 nodos. Conocemos los siguientes recorridos:
Inorden: 3 6 4 8 2 Postorden: 6 3 8 2 4
Reconstruye el árbol original.
Problema 2
¿Qué recorrido se obtiene si se aplica el algoritmo de recorrido por niveles de un árbol binario
usando una pila en lugar de una cola (apilando primero el subárbol derecho y luego el
izquierdo)?
Este sería el código del recorrido por niveles, en el que se han substituido las operaciones de la
cola por las de la pila.
void nivelesPila (const ArbolBin &a) {
stack<ArbolBin> pila;
if (!a.esVacio()) {
pila.push(a);
while (!pila.empty()) {
ArbolBin actual = pila.top();
pila.pop();
cout << actual.raiz() << " ";
ArbolBin izq = actual.hijoIzq();
ArbolBin der = actual.hijoDer();
if (!der.esVacio())
pila.push(der);
if (!izq.esVacio())
pila.push(izq);
}
}
}
VPL: Nodos en un nivel
Resuelve el siguiente problema en C/C++ en el VPL que encontrarás en el aula virtual,
dentro de esta sesión.
Vamos a trabajar con árboles binarios. En la sección de esta sesión en el aula virtual puedes
encontrar un fichero ArbolBin.h con una clase ArbolBin muy simple para construir árboles binarios
de enteros (sin copia ni liberación de memoria).

En nodosnivel_esqueleto.cpp puedes encontrar el esqueleto para este VPL, donde se incluye la
lectura de los datos.
Escribe una función que, dado un árbol binario y un nivel k (entero k >0), devuelva el número de
nodos que hay en el nivel k. (La raíz está en el nivel 1.)
En el VPL se leerá primero un número entero no negativo n que indica el número de valores de la
representación del árbol que se van a leer. Y luego, se leerán n números enteros que son los
valores que hay almacenados por niveles en el árbol. Habrá un -1 si es un subárbol vacío.
(Cuando los subárboles son ya todos vacíos no hay que incluirlos.) Después se leerá el valor k.
El número de valores de la representación está en el rango [0, 104].
Entrada:
7
3 9 20 -1 -1 15 7
2
Salida:
2
Entrada:
7
3 9 20 -1 -1 15 7
4
Salida:
0
Entrada:
8
1 2 3 4 -1 -1 -1 5
4
Salida:
1
VPL: K puntos más cercanos al origen
Resuelve el siguiente problema en C/C++ en el VPL que encontrarás en el aula virtual,
dentro de esta sesión.
Objetivo: Encontrar los k puntos más cercanos al origen (0, 0) en un conjunto de puntos en el
plano.
Se te da un vector de puntos donde puntos[i] = [xi, yi] representa un punto en el plano X-Y.
Debes devolver los k puntos cuya distancia euclidiana al origen sea menor.
Primero se lee un valor n (número positivo de puntos que se leerán a continuación) y un valor k
(número no negativo de puntos más cercanos que se devolverán). A continuación se leerán las
dos coordenadas de cada uno de los n puntos.

Pista: Usa una cola de prioridad de tamaño k basada en la distancia al cuadrado al origen para
mantener los k puntos más cercanos encontrados hasta ahora.
Entrada:
3 2
3 3
5 -1
-2 4
Salida:
3 3
-2 4
Restricciones:
4
● 1 ≤ k ≤ n ≤ 10
