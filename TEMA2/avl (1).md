Árboles AVL

¿Qué es un árbol AVL?
Un árbol AVL es un Árbol Binario
h = 3
| de  Búsqueda  |                 | autoequilibrado  |             |        | E = 1 |
| ------------- | --------------- | ---------------- | ----------- | ------ | ----- |
| donde         | la  diferencia  |                  | entre       | las    |       |
| alturas       | de              | los              | subárboles  |        |       |
| izquierdo     | y  derecho,     |                  | para        | todos  |       |
h = 2 h = 1
E = 1 E = 1
sus nodos, no puede ser mayor a
la unidad.
h = 1 h = 0
E = 1 E = 0
Altura (h)
h = 0
| Equilibrio | (E) = h | -   | h   |     |       |
| ---------- | ------- | --- | --- | --- | ----- |
|            |         | izq | der |     | E = 0 |
| h vacía    | = -1    |     |     |     |       |
h = 0
E = 0 ¡BALANCEADO!

¿Qué es un árbol AVL?
h = 4
Un árbol AVL es un Árbol Binario
E = 2
| de  Búsqueda  |                 | autoequilibrado  |             |        |       |       |
| ------------- | --------------- | ---------------- | ----------- | ------ | ----- | ----- |
| donde         | la  diferencia  |                  | entre       | las    |       |       |
| alturas       | de              | los              | subárboles  |        | h = 3 | h = 1 |
|               |                 |                  |             |        | E = 2 | E = 1 |
| izquierdo     | y  derecho,     |                  | para        | todos  |       |       |
sus nodos, no puede ser mayor a
la unidad.
h = 2
E = 1
h = 0 h = 0
E = 0 E = 0
Altura (h) h = 1
E = 1
| Equilibrio | (E) = h | -   | h   |     |       |     |
| ---------- | ------- | --- | --- | --- | ----- | --- |
|            |         | izq | der |     | h = 0 |     |
| h vacía    | = -1    |     |     |     |       |     |
E = 0
h = 0
¡NO BALANCEADO!
E = 0

¿Por qué usar árboles AVL?
La mayoría de las operaciones de los árboles binarios de búsqueda
(búsqueda, máximo, mínimo, insertar, borrar, etc.) tienen una complejidad
temporal O(h), siendo h la altura del árbol.
En un árbol binario de búsqueda la altura depende del orden de inserción
de los elementos, pudiendo convertirse en O(n) para un árbol binario
degenerado.
Si nos aseguramos de que la altura del árbol siga siendo log n después de
cada inserción y/o borrado, entonces podemos garantizar un límite
superior de O(log n) para todas estas operaciones.
La altura de un árbol AVL será siempre log n, donde n es el número de
nodos en el árbol.

Reequilibrado
Para asegurarnos de que el árbol dado sigue siendo AVL después de cada
inserción y/o borrado, debemos modificar la operación de inserción
estándar del árbol binario de búsqueda de forma que reequilibre el árbol
tras cada operación.
A continuación, se presentan dos operaciones básicas que se pueden
realizar para reequilibrar un árbol binario de búsqueda (A) sin violar la
restricción:
Izq = A.getHijoIzq();
Der = A.getHijoDer();
Izq.getRaiz() < A.getRaiz() < Der.getRaiz()

Reequilibrado
Para ello, tenemos dos operaciones de rotación: IZQUIERDA y DERECHA.
Sean T1, T2 y T3 subárboles de un árbol con raíz y o x:
Rotación a la derecha
Rotación a la izquierda
Condición de árbol binario de búsqueda: T1 < x < T2 < y < T3

Inserción
Denotamos w como el nuevo nodo a insertar.
1. Insertar w como en un árbol binario de búsqueda.
2. Desde el nodo w, subir en el árbol hasta encontrar el primer nodo
desequilibrado. Denominamos nodo z al primer nodo desequilibrado, el nodo y
será el hijo de z por el camino de w a z, y el nodo x será el nieto del nodo z
por el camino de w a z.
3. Reequilibramos el árbol con raíz en nodo z. Encontramos 4 posibilidades:
I. LLC: y es el hijo izquierdo de z, x es el hijo izquierdo de y.
II. LRC: y es el hijo izquierdo de z, x es el hijo derecho de y.
III. RRC: y es el hijo derecho de z, x es el hijo derecho de y.
IV. RLC: y es el hijo derecho de z, x es el hijo izquierdo de y.

Reequilibrio | LLC
y es el hijo izquierdo de z, x es el hijo izquierdo de y
Rotación a la derecha (z)

Reequilibrio | LRC
y es el hijo izquierdo de z, x es el hijo derecho de y
Rotación a la Rotación a la
izquierda (y) derecha (z)

Reequilibrio | RRC
y es el hijo derecho de z, x es el hijo derecho de y
Rotación a la izquierda (z)

Reequilibrio | RLC
y es el hijo derecho de z, x es el hijo izquierdo de y
Rotación a la Rotación a la
derecha (y) izquierda (z)

Borrado
Denotamos w como el nodo a borrar.
1. Borrar w como en un árbol binario de búsqueda.
2. Desde el nodo w, subir en el árbol hasta encontrar el primer nodo
desequilibrado. Denominamos nodo z al primer nodo desequilibrado, el nodo y
será el hijo de z por el camino de w a z, y el nodo x será el nieto del nodo z
por el camino de w a z.
3. Reequilibramos el árbol con raíz en nodo z. Encontramos 4 posibilidades:
I. LLC: y es el hijo izquierdo de z, x es el hijo izquierdo de y.
II. LRC: y es el hijo izquierdo de z, x es el hijo derecho de y.
III. RRC: y es el hijo derecho de z, x es el hijo derecho de y.
IV. RLC: y es el hijo derecho de z, x es el hijo izquierdo de y.
4. Tras reequilibrar z, es posible que algún ancestro de z requiera reequilibrado.

Ejemplos
1) Reequilibrar el árbol dado tras insertar 2.
2) Insertar 30, 20, 10
3) Insertar 30, 10, 20
4) Insertar 10, 20, 30
5) Insertar 10, 30, 20

Ejemplo 1)
LLC
¡No Equilibrado!
y es el hijo izquierdo de z,
x es el hijo izquierdo de y
h = 3
z
E = 2
h = 2
y
E = 1
h = 0
E = 0
h = 1
x
E = 0
h = 0
E = 0
h = 0
Rotación a la
E = 0
w derecha (8)

Ejemplo 2) a 4)
Insertar 30, 20, 10 LLC Insertar 30, 10, 20 LRC
Rotación a la z
derecha (30)
z z
Rotación a la
y izquierda (10)
x
y
Rotación a la
derecha (30)
x x y
Insertar 10, 20, 30 RRC Insertar 10, 30, 20 RLC
z
z
z Rotación a la
Rotación a la
izquierda (10)
izquierda (10)
y x
y
Rotación a la
y
x x derecha (30)

Ejercicio 1
Insertar 40, 20, 10, 25, 30, 22, 50
SOLUCIÓN:

Ejercicio 2
Insertar 40, 30, 50, 20, 35, 45, 60, 41, 46, 70, 42
SOLUCIÓN:

Ejercicio 3
Insertar 15, 20, 24, 10, 13, 7, 30, 36, 25 y Borrar 24, 20
SOLUCIÓN:
