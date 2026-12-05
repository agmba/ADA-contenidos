Análisis y diseño de algoritmos

Sesión 07

Contenidos que se trabajarán en la sesión

-  Grafos

Test 1

Los algoritmos de Warshall y Floyd resuelven los siguientes problemas

a)  Warshall:  obtiene  el  camino  más  corto  entre  todo  par  de  vértices;  Floyd:  obtiene  una  matriz  de

booleanos que indica la existencia de caminos.

b)  Warshall:  obtiene  la  matriz  de  adyacencia;  Floyd:  obtiene  una  matriz  de  booleanos  que  indica  la

existencia de caminos.

c)  Warshall: obtiene la matriz de cierre transitivo; Floyd: proporciona el coste del camino mínimo entre

cualquier par de vértices.

d)  Warshall: proporciona el coste del camino mínimo entre cualquier par de vértices: Floyd: obtiene la

matriz de cierre transitivo.

Test 2

Dada la matriz de cierre transitivo
al menos un camino de   a  ):

𝑗

𝑖

𝐶

 de un grafo dirigido con

𝑛

 vértices (donde

𝐶[𝑖][𝑗] = 1

 indica que existe

a)  Si todas las entradas de la matriz
b)  Si todas las entradas de la matriz
c)  El grafo es acíclico si y solo si la diagonal principal de
d)  La matriz

 son iguales a 1, el grafo es fuertemente conexo.
 son iguales a 1, el grafo es necesariamente un grafo completo.
 contiene únicamente 1.
) para cualquier grafo dirigido.

 siempre es simétrica (

𝐶[𝑖][𝑗] = 𝐶[𝑗][𝑖]

𝐶
𝐶

𝐶

𝐶

Test 3

Sabemos  que la clave del algoritmo de Warshall es la obtención de las matrices Ck , donde ¿qué significa
que Ck[i][j] esté a true?

la existencia de camino entre i y j de exactamente longitud k
la existencia de camino entre i y j, con nodos intermedios comprendidos entre 1 y k.
la existencia de camino entre i y j, con nodos intermedios 1, 2, 3, 4, ... y k

a)
b)
c)
d)  ninguna de las anteriores

Test 4

El  algoritmo  de  Warshall  para  la obtención del cierre transitivo de un grafo se basa en la actualización de
una matriz de booleanos C. La actualización en el paso k para el camino de i a j es:

a)  Ck[i , j] = Ck-1[i, k] and Ck-1[k, j]
b)  Ck[i , j] = Ck-1[i, k] or Ck-1[k, j]
c)  Ck[i , j] = Ck-1[i, j] and (Ck-1[i, k] or Ck-1[k, j])
d)  Ck[i , j] = Ck-1[i, j] or (Ck-1[i, k] and Ck-1[k, j])

Test 5

Durante la ejecución de un recorrido en profundidad (DFS) sobre un grafo dirigido, se detecta la presencia
de un ciclo cuando el algoritmo encuentra:

a)  Una arista que conecta el nodo actual con un nodo que no ha sido visitado todavía.
b)  Una arista que conecta el nodo actual con un nodo que ya ha sido completamente procesado (sus

descendientes ya finalizaron).

c)  Una arista que apunta a un nodo que está actualmente en la pila de llamadas del sistema (nodo "en

proceso" / arista hacia atrás).

d)  Un nodo cuyo grado de salida sea mayor o igual que 2.

Test 6

Camino mínimo de un vértice al resto; Existencia de caminos mínimos; Existencia de caminos entre

Los  algoritmos  sobre  grafos  de  Dijkstra,  Floyd,  Warshall  y  Kruskal  resuelven,  respectivamente,  los
siguientes problemas:
a)
todos los vértices; Árbol de expansión mínimo
b)
caminos entre todos los vértices; Árbol de expansión mínimo
c)
camino de un vértice al resto; Árbol de expansión mínimo
d)
mínimos de un vértice al resto; Matriz de cierre transitivo

Camino  mínimo  de  un  vértice  al  resto;  Caminos  mínimos  entre  todos  los  vértices;  Existencia  de

Existencia de caminos entre todos los vértices; Caminos mínimos entre todos los vértices; Caminos

Caminos mínimos entre todos los vértices; Caminos mínimos entre todos los vértices; Existencia de

Test 7

Dado el siguiente grafo no dirigido y etiquetado, ¿cuál es el árbol de recubrimiento de coste mínimo que se
consigue tras aplicar el algoritmo de Prim a partir del vértice a?

a)  El formado por las aristas: <a, b>, <a, c>, <b, d>, <c, e>.
b)  El formado por las aristas: <a, b>, <b, c>, <c, d>, <d, e>.
c)  El formado por las aristas: <a, b>, <b, c>, <c, d>, <c, e>.
d)  El formado por las aristas: <a, b>, <a, c>, <b, e>, <c, d>, <e, d>.

Problema 1

Vamos a ver una versión simplificada de la familia de algoritmos Union-Find.

𝐺 = (𝑉, 𝐸)

Sea
las componentes conexas de

 un grafo no dirigido con

𝑛

 vértices numerados de

1

 a

𝑛

. El proceso de determinar

𝐺

 se puede realizar de manera fácil mediante el siguiente algoritmo:

1.  Inicialización: Se utiliza un vector

𝑃

 de tamaño

𝑛

 donde inicialmente

𝑃[𝑖] = 𝑖

 para todo

𝑖 ∈ {1.. 𝑛}

.

2.  Procesamiento de arcos: Para cada arista
= 𝑃[𝑢]

○  Sean

= 𝑃[𝑣]

 e

𝑒 = (𝑢, 𝑣) ∈ 𝐸

:

 las identificaciones actuales de las componentes a las

𝑖𝑑
𝑖𝑑
𝑢
𝑣
que pertenecen
 y  .
𝑢 𝑣
, se define
≠ 𝑖𝑑
𝑣

𝑖𝑑
𝑢

○  Si

.
 y
)
, 𝑖𝑑
) 𝑀 = max (𝑖𝑑
, 𝑖𝑑
𝑚 = min (𝑖𝑑
𝑣
𝑢
𝑣
𝑢

○  Actualización: Para todo vértice

𝑘 ∈ {1.. 𝑛}

, si

𝑃[𝑘] == 𝑀

, se cambia su valor a

𝑃[𝑘] = 𝑚

.

3.  Resultado final: Al procesar todas las aristas,

 si y solo si   y   pertenecen a la
𝑗
misma componente conexa. Además, para todo elemento de una componente conexa, su
valor en

 coincidirá con el vértice de menor índice de dicha componente.

𝑃[𝑖] = 𝑃[𝑗]

𝑖

𝑃

Preguntas:
a)  Explica el proceso descrito mediante dos ejemplos, utilizando para ello los siguientes grafos:

b)  Tras  procesar  todas  las  aristas  del  grafo,  ¿cómo  podemos  determinar  el  número  de  componentes
conexas  que  hay?,  ¿cómo  sabemos  qué  vértices  están  en  la  misma  componente  conexa?,  ¿cómo
sabremos si el grafo es conexo?
c) ¿En qué algoritmo nos vendría bien usar esta técnica de calcular las componentes conexas?
d) Implementa este algoritmo.
e)  ¿Cuál  es  la  complejidad  en  el  peor  caso  de este algoritmo, en función del número de vértices y de
aristas del grafo?

Problema 2: El número de Erdös

Paul Erdös (1913-1996) fue un matemático genial que colaboró con muchos científicos de todo el
mundo.  Era  un  tipo  peculiar  que  se  quedaba  en  casa  de  las  personas  con  las  que  iba
colaborando, sin tener residencia fija.

A lo largo de su vida escribió artículos científicos como coautor con 509 personas.

En  honor  de  este  matemático  se  ha  definido  el  número  de  Erdös,  una  medida  de  la  distancia
colaborativa entre dos matemáticos.

Erdös  tiene  número  de  Erdös  0.  Los coautores directos (509 personas) tienen número de Erdös
igual a 1.

Una persona que colaborara con un coautor directo tendrá número 2, y así sucesivamente.

Si alguien ha colaborado con personas con distinto número de Erdös, se elige siempre el número
más pequeño. Así, si tú has colaborado con una persona que tiene número 5 y otro número 8, tu
número de Erdös sería 6, no 9.

a)  Elegir,  caracterizar  y  justificar  la  estructura  de  datos  más  apropiada  para  modelar  estas

colaboraciones.

b)  Suponiendo que se ha almacenado en la estructura toda la información necesaria, ¿cómo
se  calcularía  el  número  de Erdös de una persona p? Explica el algoritmo más adecuado,
sin implementarlo, relacionándolo con las operaciones de la estructura de datos elegida.

El  concepto  de número de Erdös se puede generalizar para medir la distancia colaborativa entre
dos  personas  cualesquiera.  Podemos decir que su distancia colaborativa es 1 si han colaborado
directamente.  Será  2  si  ambos  han  colaborado  con  la  misma  persona  pero  no  han  colaborado
directamente, y así sucesivamente.

c)  Explica  el  algoritmo  para  calcular

la  distancia  colaborativa  entre  dos  personas,

relacionándolo con las operaciones de la estructura de datos elegida.

d)  Implementa  un  algoritmo  para  calcular  la  distancia  colaborativa  entre  todas las personas

que haya en la estructura de datos.

VPL: Coste mínimo para conectar todos los puntos

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Objetivo: Encontrar el coste mínimo para conectar todos los puntos de un plano 2D con distancia
Manhattan.

Se os da un vector de puntos con coordenadas (x, y). El coste de conectar dos puntos según la
distancia  Manhattan  es  |xi  -  xj|  + |yi - yj|. Debéis construir un grafo que conecte todos los
puntos minimizando la suma de los costes de las aristas.

Pista: Modelad el problema como un árbol de recubrimiento de coste mínimo (MST) en un grafo
completo donde los pesos de las aristas son distancias Manhattan. Utilizad el algoritmo de Prim o
de Kruskal para hallarlo.

En  la  entrada,  se  lee  un  número  entero positivo n que indica el número de puntos. Después, se
leerán n líneas con las coordenadas xi, yi de cada punto.

Se escribirá el coste del árbol de recubrimiento de coste mínimo.

Entrada:
5
0 0
2 2
3 10
5 2
7 0

Salida:
20

Restricciones:
1 ≤ n ≤ 1000
-106 ≤ xi, yi ≤ 106


