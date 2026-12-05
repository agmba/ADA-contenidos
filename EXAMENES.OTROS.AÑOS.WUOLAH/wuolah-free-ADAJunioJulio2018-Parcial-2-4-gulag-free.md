Análisis y Diseño de Algoritmos 28 de junio de 2018
Apellidos, nombre:
TIEMPO: 40 minutos (3 puntos)
A TENER EN CUENTA PARA RELLENAR EL TEST:
- Rellenar con bolígrafo la casilla correspondiente a la respuesta que se considere correcta (sólo una).
- Cada respuesta correcta suma 1 punto y cada respuesta incorrecta resta 0,33 puntos de la nota final.
- Para hacer media con los problemas, es necesario alcanzar un mínimo de 4 puntos sobre 10 en este test.
Todo alumno debe entregar el examen al salir del aula y además conoce y acepta las normas de evaluación.
RESPUESTAS
1 2 3 4 5 6 7 8 9 10
a
b
c
d
1. Supongamos que queremos hacer una copia de seguridad de nuestros ficheros más importantes y para ello sólo
disponemos de un espacio de T Gb. Tenemos n ficheros (f1, f2, f3 … fn) con distintos tamaños (t1, t2, t3 … tn),
respectivamente. Además se cumple que:
T < t1 + t2 + t3 + … + tn.
Para minimizar el espacio que queda libre, el algoritmo implementado:
a) Utilizaría un esquema de divide y vencerás.
b) Utilizaría un esquema voraz.
c) Utilizaría un esquema de backtracking.
d) Todas las respuestas anteriores son correctas.
2. Los algoritmos sobre grafos de Dijkstra, Floyd, Warshall y Kruskal resuelven, respectivamente, los siguientes problemas:
a) Camino mínimo de un vértice al resto; Existencia de caminos mínimos; Existencia de caminos entre todos los
vértices; Árbol de expansión mínimo
b) Camino mínimo de un vértice al resto; Caminos mínimos entre todos los vértices; Existencia de caminos entre
todos los vértices; Árbol de expansión mínimo
c) Caminos mínimos entre todos los vértices; Caminos mínimos entre todos los vértices; Existencia de camino de un
vértice al resto; Árbol de expansión mínimo
d) Existencia de caminos entre todos los vértices; Caminos mínimos entre todos los vértices; Caminos mínimos de
un vértice al resto; Matriz de cierre transitivo
3. Sabemos que la clave del algoritmo de Warshall estriba en la obtención de las matrices C , donde
k
C [i,j]=C [i,j] OR (C [i,k] AND C [k,j]). Dado k vértice de un grafo G, C [i,j] = TRUE indica:
k k-1 k-1 k-1 k
a) la existencia de camino entre i y j de exactamente longitud k
b) la existencia de camino entre i y j, con nodos intermedios comprendidos entre 1 y k.
c) la existencia de camino entre i y j, con nodos intermedios 1, 2, 3, 4, ... y k
d) ninguna de las anteriores
4. Sea A un árbol binario de n elementos, en el que todos sus elementos son distintos. Entonces, la operación de búsqueda
de un elemento, si no está en el árbol tendrá un coste:
a) Ω(log n) y O(n)
b) O(log n)
c) Θ(log n)
d) Θ(n)
5. Sea un grafo dirigido con n vértices. Entonces:
a) El grafo puede tener como máximo n2 – n arcos.
b) El grafo puede tener como máximo n2 arcos.
c) El grafo debe tener como mínimo 1 arco ya que, de lo contrario, no se puede saber si es dirigido o no.
d) Si tiene más de n-1 arcos necesariamente tiene un ciclo.
6. Cuál sería el montículo de mínimos (implementado con un vector) resultante después de haber insertado los siguientes
elementos en el orden indicado: 5, 1, 2, 3, 8
ADA junio/julio 2018 Parcial 2º 1

| a)  | 0   | 1   | 2   | 3   | 4   | 5       |     |
| --- | --- | --- | --- | --- | --- | ------- | --- |
|     | 1   | 3   | 2   | 5   | 8   | . . .   |     |

| b)  | 0   | 1   | 2   | 3   | 4   | 5       |     |
| --- | --- | --- | --- | --- | --- | ------- | --- |
|     | 1   | 2   | 8   | 5   | 3   | . . .   |     |

| c)  | 0   | 1   | 2   | 3   | 4   | 5       |     |
| --- | --- | --- | --- | --- | --- | ------- | --- |
|     | 1   | 2   | 3   | 5   | 8   | . . .   |     |

| d)  | 0   | 1   | 2   | 3   | 4   | 5       |     |
| --- | --- | --- | --- | --- | --- | ------- | --- |
|     | 1   | 3   | 8   | 5   | 2   | . . .   |     |

7.  ¿Cuáles de las siguientes afirmaciones son ciertas?
I: Todos los problemas que se pueden resolver de forma óptima aplicando un esquema de vuelta atrás se pueden
resolver de forma óptima aplicando un esquema voraz.
II: Todos los problemas que se pueden resolver de forma óptima aplicando un esquema voraz se pueden resolver de
forma óptima aplicando un esquema de divide y vencerás.
| a)  Solo I.              |     |     |     |     |     |     |     |
| ------------------------ | --- | --- | --- | --- | --- | --- | --- |
| b)  Solo II.             |     |     |     |     |     |     |     |
| c)  I y II.              |     |     |     |     |     |     |     |
| d)  Ninguna de las dos.  |     |     |     |     |     |     |     |

8.
Comparando el coste para el caso peor (orden de complejidad O) de la implementación óptima de un montículo de
mínimos realizada con un vector y con una estructura dinámica en forma de árbol, ¿cuál de estas afirmaciones es incorrecta?
a)  El coste de las operaciones habituales sobre montículos es el mismo en ambas implementaciones.
b)  El coste de la operación de consulta del menor tiene la misma complejidad en ambas implementaciones.
c)  El coste de la operación de inserción es mayor en la implementación con un árbol que con un vector.
d)  El coste de la operación de borrado es O(log n) en la implementación con un vector.

9.  Dado el siguiente grafo no dirigido y etiquetado, ¿cuál es el árbol de recubrimiento de coste mínimo que se consigue tras
aplicar el algoritmo de Prim a partir del vértice a?

| a)  El formado por las aristas: <a, b>, <a, c>, <b, d>, <c, e>.          |     |     |     |     |     |     |     |
| ------------------------------------------------------------------------ | --- | --- | --- | --- | --- | --- | --- |
| b)  El formado por las aristas: <a, b>, <b, c>, <c, d>, <d, e>.          |     |     |     |     |     |     |     |
| c)  El formado por las aristas: <a, b>, <b, c>, <c, d>, <c, e>.          |     |     |     |     |     |     |     |
| d)  El formado por las aristas: <a, b>, <a, c>, <b, e>, <c, d>, <e, d>.  |     |     |     |     |     |     |     |

10. El problema de la mochila entera (o mochila 0/1) se resuelve de forma óptima:
a)  Aplicando un algoritmo voraz con una función de selección basada en el mayor beneficio de cada objeto.
b)  Aplicando un algoritmo voraz con una función de selección basada en el mayor beneficio por unidad de peso de
cada objeto.
| c)  Aplicando un esquema de vuelta atrás (backtracking).  |     |     |     |     |     |     |     |
| --------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- |
| d)  Aplicando un esquema de divide y vencerás.            |     |     |     |     |     |     |     |

Para hacer media, hay que sacar un mínimo de 4 puntos sobre 10 en el test y  3 puntos sobre 10 en cada problema.
El peso del parcial 2 supone el 65% de la nota del examen.
Para cualquier duda, consultad el programa de la asignatura.
Análisis y Diseño de Algoritmos            28 de junio de 2018
| ADA junio/julio 2018  |     |     | Parcial 2º  |     |     |     | 2   |
| --------------------- | --- | --- | ----------- | --- | --- | --- | --- |

Problema 1: Puzle de números (3,5 puntos)
Para resolver un “puzle de números enteros” debes saber que están formados por una secuencia de n números
(piezas del puzle) y un número M (entero, mayor que cero). El puzle tiene solución cuando encuentras una forma
de operar matemáticamente con todos los números para obtener como resultado el valor de M.
((((a op1 b) op2 c) op3 d) op4 e) op5 f = M
Las normas para completar el puzle son las siguientes:
- no se puede alterar el orden de los números
- las operaciones permitidas son solo sumas, restas, multiplicaciones y la división
- la división solo se puede aplicar si el resultado de la división es con resto igual a cero
- la resta sólo se puede aplicar si el resultado es positivo
- el orden de aplicar las operaciones es de izquierda a derecha
Por ejemplo, sea un puzle con seis números 1 8 8 2 7 3 y el valor de M es 46,
Podemos afirmar que este puzle tiene solución, ya que 46 = (((((1+8)*8)/2)+7)+3)
Se pide un algoritmo tal que, dadas las n piezas de un puzle y el valor de M, indique si es posible encontrar una
solución o no. En caso de encontrar una solución, debe mostrar la secuencia de operaciones que se aplican.
a) (1 punto) Indica qué esquema algorítmico usarías para resolver el problema. Justifica la respuesta.
b) (7 puntos) Desarrolla el algoritmo que resuelve el problema, explicando las estructuras de datos que
utilices para dar la solución y cómo se relaciona tu solución con el esquema algorítmico elegido.
c) (2 puntos) Razona acerca de la eficiencia de tu algoritmo en términos de complejidad algorítmica.
Problema 2: El número de Erdös (3,5 puntos)
Paul Erdös (1913-1996) fue un matemático genial que colaboró con muchos científicos de todo el mundo. Era un
tipo peculiar que se quedaba en casa de las personas con las que iba colaborando, sin tener residencia fija.
A lo largo de su vida escribió artículos científicos como co-autor con 509 personas.
En honor de este matemático se ha definido el número de Erdös, una medida de la distancia colaborativa entre
dos matemáticos.
Erdös tiene número de Erdös 0. Los coautores directos (509 personas) tienen número de Erdös igual a 1.
Una persona que colaborara con un coautor directo tendrá número 2, y así sucesivamente.
Si alguien ha colaborado con personas con distinto número de Erdös, se elige siempre el número más pequeño.
Así, si tú has colaborado con una persona que tiene número 5 y otro número 8, tu número de Erdös sería 6, no 9.
a) (2 puntos) Elegir, caracterizar y justificar la estructura de datos más apropiada para modelar estas
colaboraciones.
b) (2 puntos) Suponiendo que se ha almacenado en la estructura toda la información necesaria, ¿cómo se
calcularía el número de Erdös de una persona p? Explica el algoritmo más adecuado, sin implementarlo,
relacionándolo con las operaciones de la estructura de datos elegida.
El concepto de número de Erdös se puede generalizar para medir la distancia colaborativa entre dos personas
cualesquiera. Podemos decir que su distancia colaborativa es 1 si han colaborado directamente. Será 2 si ambos han
colaborado con la misma persona pero no han colaborado directamente, y así sucesivamente.
c) (2 puntos) Explica el algoritmo más adecuado, sin implementarlo, para calcular la distancia colaborativa entre
dos personas, relacionándolo con las operaciones de la estructura de datos elegida.
d) (4 puntos) Implementa un algoritmo para calcular la distancia colaborativa entre todas las personas que haya
en la estructura de datos.
ADA junio/julio 2018 Parcial 2º 3
