Tema 3. Grafos
DEFINICIONES: .............................................................................................................................................. 1
INTERFAZ DE LA CLASE GRAFO NO DIRIGIDO ............................................................................................. 7
RECORRIDOS SOBRE GRAFOS .................................................................................................................... 9
EJEMPLO: RECORRIDO EN PROFUNDIDAD DE UN GRAFO ........................................................................ 11
EJEMPLO: RECORRIDO EN ANCHURA DE UN GRAFO ................................................................................ 12
EJEMPLO: RECORRIDO TOPOLÓGICO DE UN GRAFO ................................................................................ 13
POSIBLES IMPLEMENTACIONES DEL TAD GRAFO ....................................................................................... 8
ÁRBOLES DE EXPANSIÓN MÍNIMOS ........................................................................................................... 14
ALGORITMO DE PRIM ................................................................................................................................. 15
ALGORITMO DE KRUSKAL .......................................................................................................................... 15
EXISTENCIA DE CAMINOS EN GRAFOS. ..................................................................................................... 17
MULTIPLICACION DE MATRICES ................................................................................................................. 18
WARSHALL ................................................................................................................................................. 20
BÚSQUEDA DE CAMINOS MÍNIMOS. FLOYD ............................................................................................... 22
RECUPERACIÓN DE CAMINOS .................................................................................................................... 24
CAMINOS MÍNIMOS DE UN VÉRTICE AL RESTO: ALGORITMO DE DIJKSTRA ............................................. 26
EJERCICIOS PROPUESTOS ......................................................................................................................... 27
Página 0

ADA 2019/20 Tema 3. Grafos
Grafos
Definiciones:
 Un Grafo G es una estructura formada por un conjunto V de vértices y
un conjunto E de pares de vértices, llamados arcos. Representamos el
grafo G como G = (V,E), donde:
V(G) representa el conjunto de vértices del grafo G.

E(G) representa el conjunto arcos del grafo G.

 Un grafo se utiliza para representar relaciones arbitrarias entre objetos
del mismo tipo.
 Un Grafo se dice dirigido o digrafo si el par de vértices (V ,V ) que
1 2
representa cualquier arco es ordenado; por el contrario, se dice no
dirigido si el par de vértices (V ,V ) que representa cualquier arco no es
1 2
ordenado.
Ejemplo: G(V,E) Grafo dirigido.
2
1
4
3
V (G) = {1,2,3,4,5}
5
E (G) = {(1,2), (2,4), (2,3), (4,1), (3,5), (5,4)}
Ejemplo: G (V,E) = Grafo no dirigido.
2
1
4
3
V(G) = {1,2,3,4,5}
5
E(G) ={<1,2>,<2,3>,<2,4>,<3,5>,<4,1>,<4,5>}
Página 1

ADA 2019/20 Tema 3. Grafos
En un grafo cuando se utiliza como estructura de almacenamiento de
información:
 No pueden aparecer aristas “lazo”, es decir no puede haber aristas que
tienen el mismo vértice como origen y destino.
a, a  E(G) / a  (V ,V ), V  V
1 2 1 2
1
 Como E(G) es un conjunto, el par (V ,V ) sólo puede aparecer una vez,
1 2
es decir, un grafo G no puede tener dos arcos idénticos (multiaristas).
Cuando esto ocurre, al objeto resultante se le llama Multigrafo.
1 2 3
 El número máximo de arcos en un grafo no dirigido de n vértices es
n(n-1)/2. Un grafo no dirigido de n vértices con exactamente n(n-1)/2
arcos se dice completo.
2
1 4
3
 En el caso de un grafo dirigido de n vértices, el número máximo de
arcos es n(n-1). Igualmente se puede hablar de grafos dirigidos
completos si tienen n(n-1) aristas.
2
1 4
3
Página 2

ADA 2019/20                                                                                                                          Tema 3. Grafos
ADYACENCIAS:

  Si <V ,V > es un arco de E(G), siendo G un grafo no dirigido, se dice
1 2
que los vértices V  y V  son adyacentes, y que el arco < V ,V > es
|                             | 1   | 2       |     | 1 2 |     |
| --------------------------- | --- | ------- | --- | --- | --- |
| incidente en los vértices V |     |  y V .  |     |     |     |
1 2

3
4
1
2

|     | Adyacentes (1) = {2,3,4}  |     |   Adyacentes (2) = {1,3,4}  |     |     |
| --- | ------------------------- | --- | --------------------------- | --- | --- |
|     | Adyacentes (3) = {1,2}    |     | Adyacentes (4) = {1,2}      |     |     |
El grado de un vértice V1 de V(G) es el número de adyacentes que tiene.
Si un vértice está aislado su grado es cero.

  Si el grafo es dirigido, se dice que V  es predecesor de V , mientras que
1 2
| V  es sucesor de V | .    | <V , V | >   |     |     |
| ------------------ | ---- | ------ | --- | --- | --- |
| 2                  | 1    | 1      | 2   |     |     |
3
4
1
2

|     | Sucesores (1) = {2,4}  |     |   Sucesores (2) = {3}  |     |     |
| --- | ---------------------- | --- | ---------------------- | --- | --- |
|     | Sucesores (3) = {1}    |     | Sucesores (4) = {2}    |     |     |
En grafos dirigidos se habla de grado de entrada y grado de salida de cada
vértice. El grado de entrada de un vértice V1 de V(G) es el número de
predecesores que tiene. El grado de salida de un vértice V1 de V(G) es el
número de sucesores que tiene.
|     |     |     |     |  Página 3    |     |
| --- | --- | --- | --- | ------------ | --- |

ADA 2019/20 Tema 3. Grafos
CAMINOS
 Se llama camino desde el vértice V al vértice V en un grafo G a la
i j
secuencia de vértices V, V , V , …, V , V, tales que (V,V ),
i k1 k2 kn j i k1
(V ,V ), …, (V ,V)  E(G).
k1 k2 kn j
 La longitud de un camino es el número de arcos que lo forman.
5
3
4
Camino (1-5) = {1,2,4,5}
1
Longitud (1-5) = 3
2

 Un camino simple es un camino en el que todos los vértices, excepto
quizás el primero y el último, son distintos. Para el caso de los digrafos,
se añade el prefijo dirigido.
5
3
3
4
4
1
1
2
2
Camino simple (1-5) = {1,2,3,5} Camino dirigido simple (1-3) = {1,4,2,3}
longitud = 3 longitud = 3
Camino simple (2,4) = {2,3,5,4} Camino dirigido simple (4-1) = {4,2,3,1}
longitud = 3 longitud = 3
 Un ciclo es un camino simple en el cual el primer y último vértice
coinciden, y además, la longitud del camino es  2 en los grafos
dirigidos, y  3 en los no dirigidos.
5
3
4
Camino (3-3) = {3,5,4,2,3}  ciclo
1
Longitud (3-3) = 4
2
Página 4

ADA 2019/20                                                                                                                          Tema 3. Grafos
CONECTIVIDAD:

  En  un  grafo  G  no  dirigido,  se  dice  que  dos  vértices  V,V  están
|     |     |     |     |     | i j |     |
| --- | --- | --- | --- | --- | --- | --- |
conectados si existe un camino de V a V. Como G es no dirigido,
|     |     | i   | j   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- |
también existirá un camino de V a V.
j i
  Un  grafo  G  no  dirigido  se  dice  que  es  conexo  si  para  cada  par  de
vértices V,V distintos existe un camino que los une (todos los vértices
i j
están conectados entre sí).
5 5
|     | 3   |     | 3   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- |
|     | 4   |     |     |     | 4   |     |
| 1   |     |     | 1   |     |     |     |
|     | 2   |     |     | 2   |     |     |

|     | Conexo  |     |     | No conexo  |     |     |
| --- | ------- | --- | --- | ---------- | --- | --- |
  Un grafo G dirigido es fuertemente conexo si para cada par de vértices
distintos V,V existe un camino dirigido de V a V y de V a V.
|     | i j |     | i j | j   | i   |     |
| --- | --- | --- | --- | --- | --- | --- |
2
3
4
1
1
2
3

|        Fuertemente conexo  |     |     | No fuertemente conexo  |     |     |     |
| -------------------------- | --- | --- | ---------------------- | --- | --- | --- |

  Un subgrafo G  de un grafo G, es un grafo tal que:  V(G )  V(G)  y
|                | 1   |     |     | 1   |     |     |
| -------------- | --- | --- | --- | --- | --- | --- |
| E(G )  E(G).  |     |     |     |     |     |     |
1
  Un subgrafo G  de un grafo G se dice que es máximo si no existe
1
ningún subgrafo de G que lo contenga.
  Un subgrafo G  de  un grafo G se dice que es  mínimo si no existe
1
ningún subgrafo de G distinto del vacío que esté contenido en G .
1
|     |     |     |     |     |  Página 5    |     |
| --- | --- | --- | --- | --- | ------------ | --- |

ADA 2019/20                                                                                                                          Tema 3. Grafos
  Una componente conexa de un grafo no dirigido es un subgrafo conexo
máximo.

6
V(G) = {1,2,3,4,5,6,7}
3

5
7
         Componentes conexas:
| 1   | 4   |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
  V(G ) ={1,2,3}
2 1

        V(G ) = {4,5,6,7}
2
  Una componente fuertemente conexa es un subgrafo máximo que es
fuertemente conexo.
|     |     | 1   | 2   |     | 3   |
| --- | --- | --- | --- | --- | --- |
V(G ) = {2,3}  comp. fuerte. conexa
| 1   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |

  Un grafo valuado (o etiquetado) es aquel en el que cada arco de E(G)
tiene asociado un valor (peso) que es el coste del arco.
  El coste de un camino (sólo para grafos valuados) es la suma de los
costes de los arcos que lo forman.
  Camino (1-5) = {1,4,2,3,5}
|     | coste = 24  |     |     |     |     |
| --- | ----------- | --- | --- | --- | --- |
|     |             |     | 6   | 5   |     |
2
3
  Camino (2-1) = {2,4,5,3,1}
5
|     |             | 2   |     | 10  |     |
| --- | ----------- | --- | --- | --- | --- |
|     | coste = 13  |     |     |     | 4   |
  Camino (1-4) = {1,4}  1
3
|     | coste = 10  |     | 4   | 2   |     |
| --- | ----------- | --- | --- | --- | --- |

|     |     |     |     |  Página 6  |     |
| --- | --- | --- | --- | ---------- | --- |

ADA 2019/20 Tema 3. Grafos
Interfaz de la clase Grafo no dirigido
const int MaxVertices = 10;
// TipoVertice toma valores entre 0..MaxVertices;
typedef struct TipoArco {
Origen, Destino: TipoVertice;
};
class Grafo {
CjtoVertices Vert;
CjtoArcos Arc;
public:
void Crear ( );
boolean Vacio ( );
void InsertarVertice (TipoVertice v);
void InsertarArco (TipoVertice inicio, TipoVertice fin);
void Vertices (CjtoVertices &C);
void Arcos (CjtoArcos &C);
void Adyacentes (TipoVertice v, CjtoVertices &C);
void BorrarVertice (TipoVertice v);
void BorrarArco (TipoVertice inicio, TipoVertice fin);
}
Página 7

ADA 2019/20                                                                                                                          Tema 3. Grafos
Posibles implementaciones del TAD Grafo

Las  implementaciones  típicas  de  los  grafos  son  3:  usando  matrices  de
adyacencia,  usando  listas  de  adyacencia  y  una  tercera  variante  con
multilistas de adyacencia.
Para  facilitar  la  implementación  vamos  a  suponer  que  los  vértices  se
identifican  con  un  número  natural  entre  1  y  n,  siendo  n  el  número  de
vértices  del  grafo.  De  no  ser  así  habrá  que  asociar  a  cada  una  de  las
etiquetas de los vértices un número natural que funcionará como una clave.
Una tabla de hash puede ser útil para hacer esa asociación.

  Matriz de adyacencia: cuadrada de MaxVert filas x MaxVert columnas.
-  Ventajas :  Operaciones rápidas; algoritmos fáciles de implementar
-  Inconvenientes: Número de vértices limitado; desperdicio de memoria
|     |     | 1      | 2  . . . . . . . . .   | MaxVert  |     |     |
| --- | --- | ------ | ---------------------- | -------- | --- | --- |
|     |     | False  | False                  | False    |     |     |
1
Conjunto de Vértices  . . . . . . .
|     |     | True  | False |        |     |     |
| --- | --- | ----- | ----- | ------ | --- | --- |
|     |     | 2     |       | False  |     |     |
1  5  . . . . . . .
4
|     | 2   | .   | .  .  | .   |     |     |
| --- | --- | --- | ----- | --- | --- | --- |
|     | 3   | .   | .  .  | .   |     |     |
|     |     | .   | .  .  | .   |     |     |
. . . . . . .
MaxVert
|     |     | False  | False                 | False  |     |     |
| --- | --- | ------ | --------------------- | ------ | --- | --- |
|     |     |        | Matriz de Adyacencia  |        |     |     |

Listas de adyacencia:  En el caso de las listas de adyacencia, la estructura
que  se  emplea  para  implementar  un  grafo  G=<V,E>  con  n  =|V|,  es un
vector  L[1..n]  tal  que  L[i],  con  1≤i  ≤n,  es  una  lista  formada  por  los
identificadores  de  los  vértices  que  son  adyacentes  al  vértice  con
identificador  i.  Si  el  grafo  es  dirigido,  la  lista  está  formada  por  los
identificadores de los sucesores del vértice i.

|     |     |     |     |     |  Página 8    |     |
| --- | --- | --- | --- | --- | ------------ | --- |

ADA 2019/20 Tema 3. Grafos
Recorridos sobre grafos
La operación de recorrido de un grafo consiste en partir de un vértice
determinado y visitar todos aquellos vértices que son accesibles desde él
siguiendo un determinado orden. Según sea este orden, podemos hablar de
dos estrategias:
 Recorrido en profundidad 5
3
 Recorrido en anchura
4
 Recorrido en profundidad 1
2
En inglés depth-first-search, a
partir de ahora nos podemos referir a éste como DFS.
1. Se visita el vértice v de partida.
2. Se selecciona un vértice w adyacente a v y que todavía no haya sido
visitado.
3. Se continúa el recorrido en profundidad a partir de ese vértice w.
4. Cuando se encuentra un vértice cuyo conjunto de adyacentes ha sido
visitado en su totalidad, se retrocede hasta el último vértice que tenga
adyacentes no visitados, y se vuelve al paso 2.
Se puede establecer cierta semejanza entre el recorrido en preorden de un
árbol y el DFS de un grafo.
El orden de recorrido de los vértices del grafo que produce el DFS no
es único:
Ejemplos: Recorridos en profundidad a partir del vértice 1:
1 - 2 - 5 - 3 - 4 1 - 3 - 5 - 2 - 4 1 - 4 - 2 - 5 - 3
Página 9

ADA 2019/20 Tema 3. Grafos
 Recorrido en anchura
En inglés breadth-first-search, a partir de ahora nos podemos referir a
este como BFS.
1. Se visita el vértice v de partida.
2. Se visitan todos los adyacentes de v que no estuvieran visitados antes
de visitar otros vértices.
Se puede establecer cierta semejanza entre el recorrido por niveles de un
árbol y el BFS de un grafo
Ejemplos: Recorridos en anchura a partir del vértice 1:
1 - 2 - 3 - 4 - 5 1 - 3 - 4 - 2 - 5 1 - 4 - 3 - 2 - 5
Existen otros tipos de recorridos, como el recorrido topológico, euleriano,
hamiltoniano, ...
Página 10

ADA 2019/20 Tema 3. Grafos
jemplo: Recorrido en profundidad de un grafo
void Profundidad (Grafo G, TipoVertice v, CjtoVertices &Visitados) {
Visitados.Crear( );
Prof (G,v, Visitados);
}
void Prof (Grafo G, TipoVertice v, CjtoVertices &Visitados) {
CjtoVertices Ady;
TipoVertice w;
Ady.Crear( );
Visitados.Insertar (v);
{ Tratamiento de v } /* PREWORK*/
cout << v << endl;
G.Adyacentes (v,Ady);
while (!Ady.Vacio( ) ) {
w = Ady.Elegir( );
Ady.Borrar(w);
if (! Visitados.Pertenece (w))
Prof (G, w, Visitados);
{ Tratamiento de (v, w) } /* POSTWORK */
}
}
El recorrido en profundidad (DFS) tiene muchas aplicaciones:
determinar si un grafo es conexo, numerar los vértices según el orden del
recorrido, determinar la existencia de ciclos, etc. La mayoría de ellas se
implementan a base de modificar, levemente, el algoritmo de recorrido en
profundidad, lo que da una idea de su potencia.
Página 11

ADA 2019/20 Tema 3. Grafos
Ejemplo: Recorrido en anchura de un grafo
void Anchura (Grafo G, TipoVertice v, CjtoVertices &Visitados) {
CjtoVertices Ady;
TipoVertice w;
ColaTipoVertice C;
Visitados.Crear();
Visitados.Insertar (v);
C.Crear( );
C.Insertar (v);
while (! C.Vacia() ) {
C.Primero (v);
C.Borrar( );
{ Tratamiento de v }
cout << v << endl;
Ady.Crear();
G.Adyacentes (v,Ady);
while (!Ady.Vacio()) {
w = Ady.Elegir();
Ady.Borrar(w);
if (!Visitados.Pertenece (w)) {
Visitados.Insertar (w);
C.Insertar (w);
}
}
}
}
Página 12

ADA 2019/20 Tema 3. Grafos
Ejemplo: Recorrido topológico de un grafo
También se conoce como ordenación topológica. Una ordenación
topológica de los vértices de un grafo DIRIGIDO y ACICLICO es una
secuencia en la que aparecen todos los vértices del grafo y que cumple que
si (u,v) E entonces u aparece antes que v en la secuencia.
Podemos generar diferentes ordenaciones lineales que sean ordenaciones
topológicas. Todo depende del vértice de partida y de cuál se elija como
siguiente vértice a visitar.
O1 = {1, 2, 4, 3, 9, 5, 7, 6, 8}, O2 = {9, 1, 3, 2, 5, 4, 6, 7, 8}
void Topologico (Grafo G ) {
CjtoVertices Ady;
TipoVertice w;
ColaTipoVertice C;
int grado[n];
C.Crear( ); Ady.Crear();
for (i=0; i<n; i++) {
grado[i]=G.grado(v);
i
if (grado[i]==0) C.Insertar (v);
i
}
while (! C.Vacia() ) {
C.Primero (v);
C.Borrar( );
cout << v << endl; <<Tratamiento de v>>
G.Adyacentes (v,Ady);
while (!Ady.Vacio()) {
w = Ady.Elegir(); //suponemos Elegir borra
grado[w]--;
if (grado[w]==0) C.Insertar (w);
}
}
}
Página 13

ADA 2019/20 Tema 3. Grafos
Árboles de expansión mínimos
 En esta sección nos referiremos siempre a grafos no dirigidos, conexos, y
etiquetados, con etiquetas no negativas
 A veces interesa minimizar las conexiones entre nodos para obtener un nuevo grafo
con las aristas imprescindibles para una optimización global
 Esto implicará que algunos pares de nodos no queden conectados con el mínimo
coste posible dado el grafo original
 Aplicación: para conectar una serie de ordenadores distribuidas geográficamente,
seleccionamos las compañías telefónicas con mejores precios de alquiler de líneas
 Árbol libre: grafo no dirigido conexo acíclico
 Todo árbol libre con n vértices tiene exactamente n – 1 aristas. Si se borra una arista
deja de ser conexo; si se añade una más, aparecen ciclos
 En un árbol libre, cualquier par de vértices está unido por un único camino simple
 Un subgrafo g’ de g es un árbol de expansión o de recubrimiento (spanning
tree) para g si es un árbol libre
 Un subgrafo g’ de g es un árbol de expansión de coste mínimo para g si es un
árbol de expansión para g y no existe ningún otro árbol de expansión g’’ tal que la
suma de las aristas de g’’ sea menor que la suma de las aristas de g’
 Dado un grafo, pueden existir varios árboles de expansión mínimos
 Propiedad de los árboles de expansión mínimos: sea g un grafo no dirigido
conexo y etiquetado no negativamente, y sea U un subconjunto de vértices de g
(distinto del vacío). Si <u, v> es la arista más pequeña de g tal que uU y vV-U,
existe algún árbol de expansión mínimo que la contiene.
5
8
2
1 2 3
5
3 4
1
2
5 1 2 3
5 4
3
1
5 4
Página 14

ADA 2019/20 Tema 3. Grafos
Algoritmo de Prim
 Aplica reiteradamente la propiedad de los árboles de expansión mínimos,
incorporando a cada paso una arista a la solución.
 Se empieza por un vértice cualquiera que se introduce en el conjunto de vértices
tratados U, y se va introduciendo el menor vértice que une U con su complementario
Procedimiento Prim (ent g: Grafo; sal gres: Grafo)
variables
U:CjtoVértices;
u, v: vértice;
x: etiqueta;
Inicio
gres.Crear;
U := {un vértice cualquiera}
mientras U no contenga todos los vértices hacer
seleccionar <u, v, x> mínima tal que uU, v U
gres.añadir(u, v, x)
U := U  {v}
finmientras
Fin
Algoritmo de Kruskal
 Partiendo del árbol vacío, se selecciona a cada paso la arista de menor etiqueta que
no provoca ciclos
Procedimiento Kruskal (ent g: Grafo; sal gres: Grafo)
variables
U:CjtoVértices;
u, v: vértice;
x: etiqueta;
Inicio
gres.Crear
insertar todos los vértices de g en gres
mientras gres no sea conexo hacer
seleccionar una arista a mínima no examinada
si a no provoca ciclos entonces
añadir a a gres
finsi
finmientras
Fin
Página 15

ADA 2019/20 Tema 3. Grafos
Conclusiones sobre el árbol de expansión mínimo
 Un árbol libre es un grafo no dirigido, conexo y acíclico.
 Un subgrafo g’ de un grafo g es un árbol de expansión o de recubrimiento
(spanning tree) para g si g’ es un árbol libre
 Un subgrafo g’ de un grafo g es un árbol de expansión mínimo si no existe
ningún otro árbol de expansión g’’ tal que la suma de las aristas de g’’ sea
menor que la suma de las aristas de g’
 Dado un grafo, pueden existir varios árboles de expansión mínimos
 Todo árbol libre con n vértices tiene exactamente n – 1 aristas. Si se borra una
arista deja de ser conexo; si se añade una más, aparecen ciclos
Página 16

ADA 2019/20                                                                                                                          Tema 3. Grafos
Existencia de caminos en grafos.

|     |     |  Página 17  |     |
| --- | --- | ----------- | --- |

ADA 2019/20 Tema 3. Grafos
 Algoritmo de Multiplicación de Matrices
Página 18

ADA 2019/20                                                                                                                          Tema 3. Grafos
Algoritmo MM (3/3)

Existencia de Caminos en Grafos no Valuados
  Algoritmo de Multiplicación de Matrices

A +, matriz cierre transitivo que queremos calcular
Ady k , matriz que representa la existencia de caminos de longitud k
Prod, matriz auxiliar que representa el producto booleano de dos
matrices
| Procedure CierreTransitivo_MM(Ady: Matriz; var A |     |     |     | +:Matriz);  |     |     |     |
| ------------------------------------------------ | --- | --- | --- | ----------- | --- | --- | --- |
 var
   i,j,k: Integer;
  Ady k , PROD: Matriz;
begin
|   A := Ady; /* copiar matriz de adyacencia Ady en A |     |     |     | +*/  |     |     |     |
| --------------------------------------------------- | --- | --- | --- | ---- | --- | --- | --- |
+
  Prod := Ady ; /* copiar matriz de adyacencia en Producto */
  for k:=2 to n do begin
|   producto(Ady |     | , Prod, Ady); /* obtiene Ady |     | = Ady | *Ady */  |     |     |
| -------------- | --- | ---------------------------- | --- | ----- | -------- | --- | --- |
|                |     | k                            |     | k     | k-1      |     |     |
  for i:=1 to n do
|              | for j:=1 to n do  |                         |             |     |     |     |     |
| ------------ | ----------------- | ----------------------- | ----------- | --- | --- | --- | --- |
|              |      A [i,j]:= A  | [i,j] or Ady            | [i,j]       |     |     |     |     |
|              | +                 | +                       | k           |     |     |     |     |
|   Prod:= Ady |                   | /* copiar la matriz Ady | en Prod */  |     |     |     |     |
|              |                   | k                       | k           |     |     |     |     |
  end
end;


|     |     |     |     |     |     |  Página 19  |     |
| --- | --- | --- | --- | --- | --- | ----------- | --- |

ADA 2019/20 Tema 3. Grafos
 Algoritmo de Warshall
Página 20

ADA 2019/20                                                                                                                          Tema 3. Grafos

A , matriz cierre transitivo que queremos calcular
+

| Procedure Warshall(Ady: Matriz; var A |     |     | :Matriz);  |     |     |
| ------------------------------------- | --- | --- | ---------- | --- | --- |
+
var
    i,j,k: Integer;
begin
    A := Ady; /* copiar matriz de adyacencia Ady en A */
+ +
    for k:=1 to n do
      for i:=1 to n do
|         |  for j:=1 to n do  |             |     |     |     |
| ------- | ------------------ | ----------- | --- | --- | --- |
|         |   if not A         | [i,j] then  |     |     |     |
+
|          |    A [i,j]:= A | [i,k] and A | [k,j]  |     |     |
| -------- | -------------- | ----------- | ------ | --- | --- |
|          | +              | +           | +      |     |     |
end;

|     |     |     |     |  Página 21  |     |
| --- | --- | --- | --- | ----------- | --- |

ADA 2019/20 Tema 3. Grafos
Búsqueda de caminos mínimos.
Página 22

ADA 2019/20 Tema 3. Grafos
C, matriz de costes que queremos calcular
P, matriz que almacena el último vértice que hizo menor C[i,j].
Supongamos que al
inicio del algoritmo, P[i,j]:=0, i,jV(G)
Procedure Floyd(Ady: Matriz; var C:Matriz);
var
i,j,k: Integer;
begin
C:= Ady; /* copiar matriz de adyacencia Ady en C */
for k:=1 to n do
for i:=1 to n do
for j:=1 to n do
if C[i,k]+C[k,j]< C[i,j] then
C[i,j]:=C[i,k]+ C[k,j];
P[i,j]:=k
end;
end;
Página 23

ADA 2019/20 Tema 3. Grafos
Recuperación de caminos
Página 24

ADA 2019/20 Tema 3. Grafos
Procedure Camino(i,j: Vertices; P: Matriz);
var
k: Integer;
begin
k:= P[i,j];
if k0 then begin
Camino (i,k);
writeln(k);
Camino (k,j)
end;
end;
Página 25

ADA 2019/20 Tema 3. Grafos
Caminos mínimos de un vértice al resto: Algoritmo de Dijkstra
 Para grafos etiquetados, con pesos positivos
 Calculamos un vector MenorCoste de caminos mínimos (una fila de la matriz de
Floyd)
 MenorCoste[i] es el peso asociado al camino más corto desde Origen al vértice i
 En cada paso se guardan los nodos para los que ya se conoce el camino mínimo
 Cada vez que se incorpora un nodo a la solución, se comprueba si los caminos
todavía no definitivos se pueden acortar pasando por él
5
8
2
1 2 3
3
0
1
4
Inicialización C = [ 0, 8, 5, ] Visitados = {1}
v = 3 C = [ 0, 7, 5, 5 ] Visitados = {1,3}
v = 4 C = [ 0, 6, 5, 5 ] Visitados = {1,3,4}
v = 2 C = [ 0, 6, 5, 5 ] Visitados = {1,2,3,4}
Procedimiento Dijkstra (ent G: grafo; ent v: vértice;
sal MenorCoste: vector[n] de etiqueta)
variables
Visitados: CjtoVértices;
Inicio
Para todo w de G.Vertices( ) hacer
MenorCoste[w] ← etiqueta (G, v, w)
FinPara
MenorCoste[v] ← 0; // no hace falta, ya vale 0
Visitados. Crear( );
Visitados.Insertar(v);
mientras Visitados no contenga todos los vértices hacer
seleccionar w  Visitados t.q. MenorCoste[w] sea mínimo
Visitados.Insertar(w);
para todo u  Visitados hacer
MenorCoste[u] ← mínimo ( MenorCoste[u],
MenorCoste[w]+etiqueta(G, u, w))
finpara
finmientras
Fin
Página 26

ADA 2019/20 Tema 3. Grafos
Ejercicios propuestos
1. Implementar un procedimiento que devuelva el conjunto de vértices visitados de un
grafo G resultado de hacer un recorrido en profundidad siguiendo un esquema de tipo
backtracking. El prototipo del procedimiento debe ser:
Procedimiento Profundidad (ent G: Grafo, ent v: TipoVertice;
sal Visit: CjtoVertices; sal Solucion: Boolean);
2. Construir una función que tenga como entrada un grafo G y determine si G es conexo
o no. El prototipo de la función debe ser:
Función Conexo (ent G: Grafo) : Boolean;
3. Construir una función que tenga como entrada un grafo G y un vértice v de G, y
compruebe si a partir de v existe algún ciclo. El prototipo de la función debe ser:
Función ExisteCiclo (ent G: Grafo, ent v: TipoVertice) : Boolean;
4. Se dice que un grafo es k-coloreable si es posible colorear los vértices del mismo sin
emplear más de k colores y de tal forma que cualesquiera dos vértices adyacentes no
pueden tener el mismo color. Diseñar un procedimiento que k-coloree un grafo G. El
prototipo de la función debe ser:
Procedimiento kcolorear (ent G: Grafo; ent k: entero; sal solución: tiposolución);
5. Implementar una función que compruebe que si un grafo G está k-coloreado. El
prototipo de la función debe ser:
Función k-coloreado (ent G: Grafo; ent k: entero) : Boolean;
6. Sea G un grafo conexo no dirigido. Se dice que un arco (i,j) del grafo G es un puente
si al eliminar dicho arco, G deja de ser conexo. Escribir un procedimiento que liste
en pantalla todos los puentes de un grafo G no dirigido y conexo. El prototipo de la
función debe ser:
Procedimiento Puentes (ent G: Grafo);
7. Sea G un grafo no dirigido, y sea x un vértice de G. Se define la excentricidad de x
en G, y se denota por Exc(x), como:
Exc(x) = Maximo (Distancia_Minima(x,y)) , y  V(G)
Se define el Centro de G, y se denota por Centro(G), como aquel vértice v de V(G) tal
que:
Página 27

ADA 2019/20 Tema 3. Grafos
v = Minimo (Exc(x)) , x  V(G)
Haciendo uso de Técnicas de POO, diseñar una función que obtenga el centro de un
grafo G. Suponer conocida la función Distancia_Minima(x,y), que obtiene la
distancia mínima de x con respecto a todos los vértices y de V(G). Describir
brevemente cuál sería el algoritmo más correcto para implementar esta función (tanto
si el grafo es valuado como no valuado).
8. Sea un grafo G. Se dice que existe un camino de Hamilton sobre G si podemos
encontrar un camino que partiendo de un vértice v pase por todos los vértices de G
una sola vez y vuelva al vértice v de partida. Implementar una función que determine
si existe un camino de Hamilton en un Grafo G a partir de un cierto vértice v. El
prototipo de la función debe ser :
Función Hamilton (ent G: Grafo; ent v: TipoVertice) : Boolean;
9. Sea un grafo G. Se dice que existe un camino de Euler sobre G si podemos encontrar
un camino que partiendo de un vértice v pase por todos los arcos de G una sola vez y
vuelva al vértice v de partida. Implementar una función que determine si existe un
camino de Euler en un Grafo G a partir de un cierto vértice v. El prototipo de la
función debe ser :
Function Euler (ent G: Grafo; ent v: TipoVertice) : Boolean;
Página 28
