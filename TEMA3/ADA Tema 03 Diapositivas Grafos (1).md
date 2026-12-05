GRAFOS

GRAFOS
v Un Grafo G es una estructura formada por un conjunto V de vértices y un conjunto E
de pares de vértices, llamados arcos o aristas
v Representamos el grafo G como G = (V,E), donde:
G.V representa el conjunto de vértices del grafo G.
G.E representa el conjunto arcos del grafo G.
Tipos de Grafos
No Dirigidos Dirigidos (o digrafos)
si el par de vértices (V1,V2) que representa si el par de vértices (V1,V2) que
cualquier arco es un par no ordenado representa cualquier arco es un par
(i.e., los arcos no están orientados). ordenado
(i.e., los arcos están orientados).
2
2
1
4
1
4
3
3
5
5
G.V = {1,2,3,4,5} G.V = {1,2,3,4,5}
G.E={<1,2>,<2,3>,<2,4>,<3,5>,<4,1>,<4,5>} G.E = {(1,2), (2,4), (2,3), (4,1), (3,5), (5,4)}
Definiciones

Definiciones
No
Consideraremos:
vAristas “lazo”
1
En otras palabras, nuestros grafos cumplen siempre
que
"a Î G.E / a º (V1,V2) ð V1 ¹ V2
vMultigrafos
1 2 3
Como G.E es un conjunto, el par (V1,V2) sólo puede
aparecer una vez, es decir, un grafo G no puede tener
dos arcos idénticos (multiaristas).
Definiciones

Definiciones
Adyacencias en grafos NO DIRIGIDOS
Sea G=(V,E) un grafo NO DIRIGIDO. Sea v un vértice de G, v Î G.V. Se define:
| q Adyacentes  | de v,                                   | ady(v) | = {w Î | V / (v, w) Î | G.E } |
| ------------- | --------------------------------------- | ------ | ------ | ------------ | ----- |
| q Si (v, w) Î | G.E,  se dice que v y w son adyacentes. |        |        |              |       |
Adyacentes (1) = {2,3,4}
3
Adyacentes (2) = {1,3,4}
4
Adyacentes (3) = {1,2}
| Adyacentes (4) = {1,2} |     |     |     |     | 1   |
| ---------------------- | --- | --- | --- | --- | --- |
2
| q Grado de un vértice |     | v Î | G.V  |     |     |
| --------------------- | --- | --- | ---- | --- | --- |
üNúmero de adyacentes que tiene i.e., grado(v) = card( ady(v) ).
ü Si un vértice está aislado su grado es cero.
Definiciones

Definiciones
Adyacencias en grafos DIRIGIDOS
Sea G=(V,E) un grafo DIRIGIDO. Sea v un vértice de G, v Î G.V. Se define:
| q Sucesores    | de v,         | suc(v) | = {w Î | V / (v, w) Î | G.E } |
| -------------- | ------------- | ------ | ------ | ------------ | ----- |
| q Predecesores | de v, pred(v) |        | = {w Î | V / (w, v) Î | G.E } |
suc (1) = {2,4}
3
pred (1) = {3}
4
|     | suc (4) = {2} |     |     |     | 1   |
| --- | ------------- | --- | --- | --- | --- |
2
pred(4) = {1}
| q Grado de entrada |     | de  v Î | G.V  |     |     |
| ------------------ | --- | ------- | ---- | --- | --- |
üel número de predecesores (e.j. grado_e(1)=1) .
| q Grado de salida |     | de  v Î | G.V |     |     |
| ----------------- | --- | ------- | --- | --- | --- |
ü número de sucesores ( e.j. grado_s(1) = 2)
Definiciones

Definiciones
CAMINOS
q Se denomina camino desde el vértice V al vértice V en un grafo G a la sucesión de
i j
vértices Vk , Vk , …, Vk , tales que (V,Vk ), (Vk ,Vk ), …, (Vk ,V ) Î G.E.
1 2 n i 1 1 2 n j
q La longitud de un camino es el número de arcos que lo forman.
q Camino abierto si Vi ≠ Vj. Camino cerrado si Vi = Vj
q Camino simple es un camino en el que todos los vértices, excepto quizás el primero y
el último, son distintos. Para el caso de los digrafos, se añade el prefijo dirigido.
q Ciclo es un camino cerrado y simple . Además, la longitud del camino es ³ 2 en los
grafos dirigidos, y ³ 3 en los no dirigidos.
5
3
4
1
2
Camino (1-4)= {1,2,3,1,4} à longitud 4
Camino dirigido (1-4)={1,4,2,3,1,4} à longitud 5
Camino simple (1-5) = {1,2,3,5} à longitud 3
Camino dirigido simple (1-3) = {1,2,3} à
longitud 2
NO es ciclo = {1,2,1} à longitud 2
Ciclo = {1,4,2,3,1} à longitud 4
Ciclo = {1,2,3,1} à longitud 3
Definiciones

Definiciones
CONECTIVIDAD
q Sea G = (V,E) un grafo no dirigido. Se dice que dos vértices V,V están conectados si
i j
| y solo si existe un camino de V |     | a V .  |     |     |
| ------------------------------- | --- | ------ | --- | --- |
i j
ü Como G es no dirigido, también existirá un camino de V a V.
j i
q Un grafo G no dirigido se dice que es conexo sii para cada par de vértices V,V
i j
existe un camino que los une.
5 5
|        | 3   |     | 3   |           |
| ------ | --- | --- | --- | --------- |
| Conexo |     |     |     | No Conexo |
4 4
|     | 1   | 1   |     |     |
| --- | --- | --- | --- | --- |
2 2
q Un grafo G dirigido es fuertemente conexo sii para cada par de vértices V,V existe un
i j
camino que los une
| 1   | 2   | 3   | 1   | 2   |
| --- | --- | --- | --- | --- |
3
4
| Fuertemente Conexo |     |     | NO fuertemente Conexo |     |
| ------------------ | --- | --- | --------------------- | --- |
Definiciones

Definiciones
CONECTIVIDAD
qUn subgrafo G1 de un grafo G=(V,E), es un grafo tal que: G1.V Í G.V y G1.E Í G.E.
qUn subgrafo G1 de un grafo G se dice que es máximo si no existe ningún subgrafo
de G que lo contenga.
qUn subgrafo G1 de un grafo G se dice que es mínimo si no existe ningún subgrafo de
G distinto del vacío que esté contenido en G1.
q Una componente conexa de un grafo no dirigido es un subgrafo conexo máximo.
6
3
5
7 Componentes conexas
1 4
2
Definiciones

Definiciones
CONECTIVIDAD
q Una componente conexa de un grafo no dirigido es un subgrafo conexo máximo.
6
3
5
Componentes conexas
7
1 4
2
qUna componente fuertemente conexa de un grafo dirigido es un subgrafo máximo que
es fuertemente conexo.
1 2 3
Componente fuertemente
conexa
Definiciones

Definiciones
Algunos grafos particulares
completo
q Un grafo G=(V,E) se dice si existe arco entre todo par de vértices
de V.
Sea n el nº de vértices de G (i.e., n=card(V)).
Ø Si G es NO DIRIGIDO, el número de arcos de G es n(n-1)/2
exactamente
n(n-1)
Ø Si G es DIRIGIDO, el número de arcos de G es exactamente
2
2
1 4
1 4
3
3
Grafos completos
Definiciones

Definiciones
Algunos grafos particulares
grafo valuado
q Un (o etiquetado) es aquel en el que cada arco de G.E tiene asociado
un valor (peso) que es el coste del arco.
6
5
2
3
5
2 10 4
1
3
4 2
coste de un camino
q El (sólo para grafos valuados) es la suma de los costes de los
arcos que lo forman.
Observa que los
Camino (1-5)= {1,4,2,3,5} à longitud = 4 ; coste = 24 caminos no tienen
porqué ser únicos
Camino (2-1) = {2,4,5,3,1} à longitud = 4; coste = 13
Camino (1-4) = {1,2) à longitud = 1; coste = 10
Camino (1-4) = {1,2, 4) à longitud = 2; coste = 7
Definiciones

Definiciones
Algunos grafos particulares
euleriano
q Un grafo no dirigido G es si existe un camino cerrado que pasa por todas
las aristas una única vez. Si existe, a ese camino se le denomina camino de Euler
Observa la definición:
lo que no se repiten son los
arcos; los vértices pueden
repetirse
2
1 4
Grafo euleriano
3
Camino de Euler (1-1)= {1, 2, 3, 4, 5, 3, 6, 4, 1}
Grafo NO Euleriano
Teorema: Un grafo no dirigido y conexo es euleriano
sí y solo si el grado de todo vértice es par.
Definiciones

Definiciones
Algunos grafos particulares
hamiltoniano
q Un grafo no dirigido G es si existe un ciclo que pasa por todos los
vértices de G una única vez. Si existe, a ese camino se le denomina circuito (o ciclo) de
Hamilton
No hay ninguna propiedad que permita determinar la existencia del camino. Es un
problema NP-completo. Se resuelve por el esquema de Vuelta-atrás (backtraking)
Definiciones

Interfaz de la clase grafo no dirigido
class Grafo {
| CjtoVertices |      | Vert; |     |     |     |     |     |     |
| ------------ | ---- | ----- | --- | --- | --- | --- | --- | --- |
| CjtoArcos    | Arc; |       |     |     |     |     |     |     |
public:
| void Crear           |              | ( );          |              |              |                     |                          |      |       |
| -------------------- | ------------ | ------------- | ------------ | ------------ | ------------------- | ------------------------ | ---- | ----- |
| void InsertarVertice |              |               |              | (TipoVertice |                     | v);                      |      |       |
| void                 | InsertarArco |               |              | (TipoVertice |                     | inicio, TipoVertice      |      | fin); |
| void BorrarVertice   |              |               |              | (TipoVertice |                     | v); //borra arcos tb.!!! |      |       |
| void                 | BorrarArco   |               | (TipoVertice |              | inicio, TipoVertice |                          |      | fin); |
| boolean              | Vacio        | ( );          |              |              |                     |                          |      |       |
| void Vertices        |              | (CjtoVertices |              |              | &C);                |                          |      |       |
| void Arcos           |              | (CjtoArcos    |              | &C);         |                     |                          |      |       |
| void Adyacentes      |              |               | (TipoVertice |              | v, CjtoVertices     |                          | &C); |       |
}
Interfaz

Implementaciones
Representación
| Representación | de vértices.     |             |               |            |           |         |
| -------------- | ---------------- | ----------- | ------------- | ---------- | --------- | ------- |
| En este        | tema: usaremos   |             | enteros       |            |           |         |
| Mundo          | real: conversión |             | entre nombres |            | y enteros | con una |
| tabla          | de símbolos      | (establecer |               | biyección) |           |         |
15
Implementaciones

Implementaciones
Lista de arcos @ conjuntos
16
Implementaciones

Implementaciones
Matriz de adyacencia (1/2)
También pueden
representarse por
valores booleanos
TRUE o FALSE
17
Implementaciones

Implementaciones
Matriz de adyacencia (2/2)
18
Implementaciones

Implementaciones
Listas de adyacencia (1/2)
19
Implementaciones

Implementaciones
Listas de adyacencia (2/2)
20
Implementaciones

Implementaciones
Grafos No Dirigidos
Grafos Dirigidos
Implementaciones 21

Implementaciones
En la práctica:
| Hay algoritmos |               | pensados | para una      |                  | y otra |
| -------------- | ------------- | -------- | ------------- | ---------------- | ------ |
| representación |               | (matriz  | o lista       | de adyacencia).  |        |
| En una         | lista, iterar | sobre    | vértices      | incidentes       |        |
| à cuello       | de botella.   |          |               |                  |        |
| Mundo          | real: los     | grafos   | son dispersos |                  |        |
Implementaciones 22

Preguntas?
23

Recorrido de grafos
q La operación de recorrido de un grafo consiste en partir de un vértice determinado
y visitar todos aquellos vértices que son accesibles desde él siguiendo un
determinado orden.
5
3 6
4
8
7
1
2 9
Qué ocurre si
parto del 1?
Obtienes
1,2,3,4,5
Recorridos

Recorrido de grafos
q La operación de recorrido de un grafo consiste en partir de un vértice determinado
y visitar todos aquellos vértices que son accesibles desde él siguiendo un
determinado orden.
5
3 6
4
8
7
1
2 9
Y si parto
Igual: obtienes
del 5?
1,2,3,4,5
Recorridos

Recorrido de grafos
q La operación de recorrido de un grafo consiste en partir de un vértice determinado
y visitar todos aquellos vértices que son accesibles desde él siguiendo un
determinado orden.
5
3 6
4
8
7
1
2 9
Y si parto
del 6?
Obtienes
6,7,8,9
Recorridos

Recorrido de grafos
q La operación de recorrido de un grafo consiste en partir de un vértice determinado
y visitar todos aquellos vértices que son accesibles desde él siguiendo un
determinado orden.
5
3 6
4
8
7
1
2 9
Fácil: elige vértices
Entonces, ¿cómo
iniciales de
procesar todos los
componentes
vértices del grafo?
conexas diferentes
Recorridos

Recorrido en profundidad
q También conocido como depth-first search y denotaremos por DFS.
| q Semejantes: recorrido en preorden | de un árbol. |     |
| ----------------------------------- | ------------ | --- |
Profundidad (Arbol A) { Profundidad (Grafo G; Vertice v) {
| Si A es no vacio      |     | Marcar v como visitado            |
| --------------------- | --- | --------------------------------- |
| << tratar raiz de A>> |     | << tratar vertice v>>             |
| " hijo                | ÎA  | " w ÎAdyacentes(v) / w ÏVisitados |
i
| ð   | Profundidad (hijo ); |     |
| --- | -------------------- | --- |
i ð Profundidad (G, w);
}
}
G.Adyacentes(v, Ady);
While not Ady.vacio()
<< elegir w>>
If not Visitados.pertenece
(w)
Profundidad(G, w)
Recorridos

Recorrido en profundidad
void Profundidad (Grafo G, TipoVertice v, CjtoVertices &Visitados) {
Visitados.Crear( );
Prof (G,v, Visitados);
}
void Prof (Grafo G, TipoVertice v, CjtoVertices &Visitados) {
CjtoVertices Ady;
TipoVertice w;
Ady.Crear( );
Visitados.Insertar (v);
<<Tratamiento de v >> /* PREWORK */
G.Adyacentes (v,Ady);
while (!Ady.Vacio( ) ) {
w = Ady.Elegir( );
Ady.Borrar(w);
if (! Visitados.Pertenece (w))
Prof (G, w, Visitados);
<<Tratamiento de arco (v,w) >> /*POSTWORK*/
}
}
Recorridos

Recorrido en anchura
q También conocido como breadth-first search y denotaremos por BFS.
q Semejantes: recorrido en anchura de un árbol y el BFS de un grafo.
Anchura (Grafo G; Vertice v) {
Anchura (Arbol A) {
Marcar v como visitado
| Insertar A en Cola c; |     | Insertar v en Cola C |                                   |
| --------------------- | --- | -------------------- | --------------------------------- |
| " e ÎC                |     | "                    | v ÎC                              |
| << tratar e>>         |     |                      | << tratar vertice v>>             |
| " hijo                | Î e |                      | " w ÎAdyacentes(v) / w ÏVisitados |
i
| ð   | Insertar hijo | en C; | ð insertar w en C; |
| --- | ------------- | ----- | ------------------ |
i
} Marcar w como visitado
}
G.Adyacentes(v, Ady);
While not Ady.vacio()
<< elegir w>>
Recorridos

Recorrido en anchura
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
cout << v << endl; <<Tratamiento de v>>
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
Interfaz

Conclusiones recorridos Profundidad y anchura
q Para ambos recorridos se cumple:
Si G es no dirigido, VISITADOS contiene todos los vértices que
están en la misma componente conexa que el vértice de partida v.
G es conexo si y solo si VISITADOS = V(G).
Podríamos decir
NO; aquí tienes
lo mismo para
un contraejemplo
grafos dirigidos?
1 2 3
q En un recorrido en anchura, los vértices se procesan en longitud mínima con
respecto al vértice de partida v
Recorridos

Recorrido topológico
| void Topologico (Grafo G ) { |     |     |
| ---------------------------- | --- | --- |
Sólo se aplica a
| CjtoVertices Ady; |     |     |
| ----------------- | --- | --- |
grafos dirigidos
| TipoVertice w, v; |     |           |
| ----------------- | --- | --------- |
| ColaTipoVertice   | C;  | acíclicos |
int grado[n];
inicio
C.Crear( ); Ady.Crear();
for (i=0; i<n;i++) {
grado[i]=G.grado(i);
if (grado[i]==0) C.Insertar (i);
}
while (! C.Vacia() ) {
| C.Primero | (v); |     |
| --------- | ---- | --- |
C.Borrar( );
cout << v << endl; <<Tratamiento de v>>
cuerpo
| G.Adyacentes | (v,Ady); |     |
| ------------ | -------- | --- |
while (!Ady.Vacio()) {
w = Ady.Elegir(); //suponemos Elegir borra
grado[w]--;
if (grado[w]==0) C.Insertar (w);
}
}
}
Recorridos

Cuestiones
2. Sea un grafo dirigido con n vértices. Entonces:
a) El grafo puede tener como máximo n2 – n arcos. CIERTO
b) El grafo puede tener como máximo n2 arcos.
c) El grafo debe tener como mínimo 1 arco ya que de lo contrario no se puede saber si
es dirigido o no.
d) Si tiene más de n-1 arcos necesariamente tiene un ciclo.
e) Si tiene menos de n-1 arcos es imposible que tenga un ciclo.
1 2 3
1 2 3
4
d
1 2 e 4
FALSO
FALSO
3

Cuestiones
3. Sea un grafo NO dirigido con n vértices. Entonces:
a)Pueden existir ciclos con menos de 2 arcos
b)El grafo puede tener como máximo n2 /2 arcos.
c) El grafo debe tener como mínimo 1 arco ya que de lo contrario no se
puede saber si es dirigido o no.
d) Si tiene más de n-1 arcos necesariamente tiene un ciclo. CIERTO
e) Si tiene menos de n-1 arcos es imposible que tenga un ciclo.
2 3
1
4
e
FALSO

Cuestiones
4. Sea un grafo no dirigido con n vértices. Entonces:
a)Si se hace un recorrido en anchura partiendo del nodo x el conjunto de
vértices es igual al conjunto de vértices del grafo.
b) Si se hace un recorrido en anchura que parte del nodo x el conjunto de
visitados al final será igual al que resultaría si el recorrido fuera en
profundidad.
c) Si se hace un recorrido en anchura partiendo del nodo x no puede
asegurarse que el conjunto de visitados al final resulte ser el mismo
que si el recorrido fuera en profundidad.
d) Si se hace un recorrido en anchura que parte del nodo x y el grafo es
cíclico se entra en un bucle infinito.
e) Si se hace un recorrido en anchura partiendo del nodo x y el conjunto
de visitados resultante no es igual al conjunto total de vértices es
porque el grafo no es fuertemente conexo.

Problemas
Construir una función que tenga como entrada un grafo G y determine si G es
conexo o no. El prototipo de la función debe ser:
Función Conexo (ent G: Grafo) : Boolean;
Construir una función que tenga como entrada un grafo G y un vértice v de G, y
compruebe si a partir de v existe algún ciclo. El prototipo de la función debe ser:
Función ExisteCiclo (ent G: Grafo, ent v: TipoVertice) : Boolean;
Sea G un grafo conexo no dirigido. Se dice que un arco (i,j) del grafo G es un
puente si al eliminar dicho arco, G deja de ser conexo. Escribir un procedimiento
que liste en pantalla todos los puentes de un grafo G no dirigido y conexo. El
prototipo de la función debe ser:
Procedimiento Puentes (ent G: Grafo);

Arboles de expansión mínimos
En esta sección nos referiremos siempre a grafos no dirigidos, conexos,
y valuados, con etiquetas no negativas
A veces interesa minimizar las conexiones entre nodos para obtener un
nuevo grafo con las aristas imprescindibles para una optimización
global.
Esto implicará que algunos pares de nodos no queden conectados con el
mínimo coste posible dado en el grafo original
Aplicación: para conectar una serie de ordenadores distribuidas
geográficamente, seleccionamos las compañías telefónicas con
mejores precios de alquiler de líneas.
Arboles de expansión minimos

Arboles de expansión mínimos
Árbol libre: grafo no dirigido conexo acíclico
Todo árbol libre con n vértices tiene exactamente n – 1 aristas. Si se borra
una arista deja de ser conexo; si se añade una más, aparecen ciclos
En un árbol libre, cualquier par de vértices está unido por un único camino
simple
Un subgrafo g’ de g es un árbol de expansión o de recubrimiento (spanning
tree) para g si es un árbol libre
Un subgrafo g’ de g es un árbol de expansión de coste mínimo para g si es
un árbol de expansión para g y no existe ningún otro árbol de expansión
g’’ tal que la suma de las aristas de g’’ sea menor que la suma de las
aristas de g’
Dado un grafo, pueden existir varios árboles de expansión mínimos
Arboles de expansión minimos

Arboles de expansión mínimos
Propiedad de los árboles de expansión mínimos:
Sea g un grafo no dirigido conexo y etiquetado no negativamente, y sea U un
subconjunto de vértices de g (distinto del vacío).
Si <u, v> es la arista más pequeña de g tal que uÎU y vÎV-U, existe algún árbol de
expansión mínimo que la contiene.
5
8
2
1 2 3
5
3 4
1
2
1 2 3
5
5 4
3
1
Arbol de expansión
5 4
mínimo
Arboles de expansión minimos

Algoritmo de Prim
Aplica reiteradamente la propiedad de los árboles de expansión mínimos,
incorporando a cada paso una arista a la solución.
Se empieza por un vértice cualquiera que se introduce en el conjunto de
vértices tratados U, y se va introduciendo el menor vértice que une U con
su complementario
Algoritmo Prim (Grafo g; Grafo gres)
variables
U:CjtoVértices;
u, v: vértice;
x: etiqueta;
Inicio
gres.Crear;
U = {un vértice cualquiera}
mientras U no contenga todos los vértices hacer
seleccionar <u, v, x> mínima tal que uÎU, vÏ U
gres.añadir(u, v, x)
U = U È {v}
finmientras
Fin
Arboles de expansión minimos

Algoritmo de Kruskal
Partiendo del árbol vacío, se selecciona a cada paso la arista de menor
etiqueta que no provoca ciclos.
Algoritmo Kruskal (Grafo g; Grafo gres)
variables
U:CjtoVértices;
u, v: vértice;
a: arista:
x: etiqueta;
Inicio
gres.Crear
insertar todos los vértices de g en gres
mientras gres no sea conexo hacer
seleccionar una arista a mínima no examinada
Si a no provoca ciclos entonces
añadir a a gres
finsi
finmientras
Fin
Arboles de expansión minimos

Conclusiones:
Arboles de Expansión
| t Árbol | libre: | grafo | no dirigido | conexo | acíclico. |
| ------- | ------ | ----- | ----------- | ------ | --------- |
t Un subgrafo g’ de g es un árbol de expansión o de recubrimiento
| (spanning |     | tree) para | g si es | un árbol | libre |
| --------- | --- | ---------- | ------- | -------- | ----- |
t Es de coste mínimo si no existe ningún otro árbol de expansión g’’
tal que la suma de las aristas de g’’ sea menor que la suma de las
| aristas | de g’ |     |     |     |     |
| ------- | ----- | --- | --- | --- | --- |
t Dado un grafo, pueden existir varios árboles de expansión mínimos
t Todo árbol libre con n vértices tiene exactamente n – 1 aristas. Si se
borra una arista deja de ser conexo; si se añade una más, aparecen
ciclos

Existencia de Caminos en Grafos
Dadas dos ciudades
1. ¿podemos viajar de una a otra?
2. ¿cuál es el camino más corto entre ellas y qué distancia recorreremos?

Existencia de Caminos en Grafos No Valuados
• Grafo no valuado descrito por su matriz de
!
Hipótesis Iniciales Adyacencia
• Vértices numerados de 1..N
Construir una matriz cuadrada A+ tal que
!
Objetivo
A+ [i,j] = TRUE Û $ camino entre i,j Î V(G)
Operaciones con matrices Algoritmo de Warshall
• Basado en ampliaciones sucesivas del
• Basado en longitudes de caminos
espacio de búsqueda
• O(n4)
• O(n3)

Existencia de Caminos en Grafos
Idea intuitiva (MM)
Considera
caminos de
diferentes
Cómo voy de longitudes
Badajoz a Barcelona?

Multiplicación de Matrices Existencia de Caminos en Grafos
!
A+ A+
Objetivo Construir tal que [i,j] = TRUE Û $ camino entre i,j Î V(G)
! La expresión (Ady[i,k] and Ady[k,j]) = TRUE
sii $ camino de longitud 2 entre i y j pasando por k
¿qué ocurre con?
(Ady[i,1] and Ady[1,j]) OR (Ady[i,2] and Ady[2,j]) OR ... OR (Ady[i,n] and Ady[n,j])
la expresión anterior es cierta Û $ camino de longitud 2 entre i y j
! Como Ady representa los caminos de longitud 2 Þ
2
" Ady [i,j ] coincide con la expresión anterior
2
" Ady ==Ady*Ady
2

Existencia de Caminos en Grafos
Multiplicación de Matrices
EJEMPLO
1
|     | 0   1   0 |     | 0   0   1 |     |     | 1   0   0 |     |     |     |     |
| --- | --------- | --- | --------- | --- | --- | --------- | --- | --- | --- | --- |
2
|     | 0   0   1 |     | 1   0   0 |     |     | 0   1   0 |     |     |     |     |
| --- | --------- | --- | --------- | --- | --- | --------- | --- | --- | --- | --- |
|     | 1   0   0 |     | 0   1   0 |     |     | 0   0   1 |     |     |     |     |
|     | Ady = Ady |     | Ady       |     |     | Ady       |     |     |     |     |
|     |           | 1   |           | 2   |     |           | 3   |     | 3   |     |
La matriz de caminos de longitud K  se calcula como
|     |     |     | Ady = Ady |     | * Ady, "k³1 |     |     |     |     |     |
| --- | --- | --- | --------- | --- | ----------- | --- | --- | --- | --- | --- |
|     |     |     | k         |     | k-1         |     |     |     |     |     |
!
| Objetivo |     |     |            | A+  |          | A+  |                |                      |     |      |
| -------- | --- | --- | ---------- | --- | -------- | --- | -------------- | -------------------- | --- | ---- |
|          |     |     | Construir  |     | tal que  |     | [i,j] = TRUE Û | $ camino entre i,j Î |     | V(G) |
J
A+
|     |     |     | [i,j] | == Ady[i,j] OR Ady |     |     | [i,j] OR Ady | [i,j] OR ... OR Ady |     | [i,j] |
| --- | --- | --- | ----- | ------------------ | --- | --- | ------------ | ------------------- | --- | ----- |
|     |     |     |       |                    |     |     | 2            | 3                   |     | n     |

Multiplicación de Matrices Existencia de Caminos en Grafos
EJEMPLO
1
2
0 1 0
Ady == Ady
1 0 0 1
1 0 0
3
0 1 0 0 1 0
00 00 11
Caminos de
0 0 1 X 0 0 1 =
11 00 00
exactamente longitud
1 0 0 1 0 0
00 11 00
2
Ady == Ady *Ady
2 1
0 1 0 1 0 0
Caminos de
X 0 0 1 = 0 1 0
1 0 0 0 0 1 exactamente longitud
3
Ady == Ady *Ady
3 2

Multiplicación de Matrices
Existencia de Caminos en Grafos
!
A+ A+
Objetivo Construir  tal que  [i,j] = TRUE Û $ camino entre i,j Î V(G)
| void CierreTransitivo_MM(Matriz Ady, Matriz |     |     | A+); |     |     |
| ------------------------------------------- | --- | --- | ---- | --- | --- |
{int  i,j,k;
Matriz  Adyk, Prod;
| A+ = Ady; /* copiar matriz de adyacencia Ady |                                                    |     | en A+*/ |     |     |
| -------------------------------------------- | -------------------------------------------------- | --- | ------- | --- | --- |
| Prod                                         | = Ady ; /* copiar matriz de adyacencia en Producto |     |         | */  |     |
for (k=1; k < n; k++) {
producto(Prod, Ady, Adyk);  /* obtiene Adyk = Adyk-1 *Ady */ O(n3)
| for | (i =1; i < n; i++) {        |        |     |     |       |
| --- | --------------------------- | ------ | --- | --- | ----- |
| for | (j =1; j < n; j++) {        |        |     |     | O(n4) |
|     | A+ [i,j] = A+ [i,j] or Adyk | [i,j]; |     |     | O(n2) |
}
}
| Prod | = Adyk;    /* copiar la matriz Adyk                  | en Prod | */  |     |     |
| ---- | ---------------------------------------------------- | ------- | --- | --- | --- |
| }    | • A+, matriz cierre transitivo que queremos calcular |         |     |     |     |
} • Adyk, matriz que representa la existencia de caminos de exactamente longitud k
• Prod, matriz auxiliar que representa el producto booleano de dos matrices

Multiplicación de Matrices
Existencia de Caminos en Grafos
!
A+ A+
Objetivo Construir  tal que  [i,j] = TRUE Û $ camino entre i,j Î V(G)
| void CierreTransitivo_MM(Matriz Ady, Matriz |     |     | A+); |     |     |
| ------------------------------------------- | --- | --- | ---- | --- | --- |
{int  i,j,k;
Matriz  Adyk, Prod;
| A+ = Ady; /* copiar matriz de adyacencia Ady |                                                    |     | en A+*/ |     |     |
| -------------------------------------------- | -------------------------------------------------- | --- | ------- | --- | --- |
| Prod                                         | = Ady ; /* copiar matriz de adyacencia en Producto |     |         | */  |     |
for (k=1; k < n; k++) {
producto(Prod, Ady, Adyk);  /* obtiene Adyk = Adyk-1 *Ady */ O(n3)
| for | (i =1; i < n; i++) {        |        |     |     |       |
| --- | --------------------------- | ------ | --- | --- | ----- |
| for | (j =1; j < n; j++) {        |        |     |     | O(n4) |
|     | A+ [i,j] = A+ [i,j] or Adyk | [i,j]; |     |     | O(n2) |
}
}
| Prod | = Adyk;    /* copiar la matriz Adyk | en Prod | */  |     |     |
| ---- | ----------------------------------- | ------- | --- | --- | --- |
}
• A+, matriz cierre transitivo que queremos calcular
} • Adyk, matriz que representa la existencia de caminos de exactamente longitud k
• Prod, matriz auxiliar que representa el producto booleano de dos matrices

Idea intuitiva (Warshall)
Existencia de Caminos en Grafos
Considera ir probando
distintas ciudades
(i.e., ampliar el espacio de
Cómo voy de búsqueda)
Madrid a Santander?

Algoritmo Warshall(1/4)
Existencia de Caminos en Grafos no Valuados
!
A+ A+
Objetivo Construir tal que [i,j] = TRUE Û $ camino entre i,j Î V(G)
• Definimos C [i,j ] = TRUE sii
k
$ camino de entre i y j, donde nodos intermedios pertenecen al conjunto {1...k}, k³1.
• Denotemos por C a la matriz que indica existencia de camino directo Þ C º Ady
O O
se verifica que
C [i , j] = C [i, j] OR (C [i, k] and C [k, j]), " k³1
k k-1 k-1 k-1
J
! Si la expresión anterior es cierta Þ objetivo cumplido, pues A+ º C
n

Algoritmo Warshall(2/4)
Existencia de Caminos en Grafos no Valuados
!
Objetivo Demostrar que se cumple
C [i , j] = C [i, j] OR (C [i, k] and C [k, j]), " k³1
k k-1 k-1 k-1
k
C [i, k]
k-1
C [k, j]
k-1
j
i
C [i, j]
k

Algoritmo Warshall(3/4)
Existencia de Caminos en Grafos no Valuados
Ejemplo
|     |     | 1   |     | 2   |     | 3   |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
4
0   1   1   0
|     | 0   1   1   0 |     |     | 1   | 1   1   0 |     |     |
| --- | ------------- | --- | --- | --- | --------- | --- | --- |
1   1   1   1
1   0   0   0
|     | 1   1   1 |     | 0   | 1   1   1 | 0   | 1   1   1   1 |     |
| --- | --------- | --- | --- | --------- | --- | ------------- | --- |
0   1   0   1
|     | 0   1   0   1 |     |     | 1   | 1   1 1 | 1   1   1   1 |     |
| --- | ------------- | --- | --- | --- | ------- | ------------- | --- |
0   1   0   0
|     | 0   1   0   0 |     |     | 1   | 1   1 0 |     |     |
| --- | ------------- | --- | --- | --- | ------- | --- | --- |
1   1   1   1
| C == Ady |     | C   |     |     | C   |     | C   |
| -------- | --- | --- | --- | --- | --- | --- | --- |
| 0        |     |     | 1   |     | 2   |     |     |
3
|     | Nodos        |     |     | Nodos        |     | Nodos        |     |
| --- | ------------ | --- | --- | ------------ | --- | ------------ | --- |
|     | intermedios  |     |     | intermedios  |     | intermedios  |     |
|     | en  {1}      |     |     | en  {1,2}    |     | en  {1,2,3}  |     |

Algoritmo Warshall(4/4)
Existencia de Caminos en Grafos no Valuados
!
A+ A+
Objetivo Construir tal que [i,j] = TRUE Û $ camino entre i,j Î V(G)
A+, matriz cierre transitivo que queremos calcular
void Warshall(Matriz Ady, Matriz A+)
{
Int: i,j,k;
A+= Ady; /*copiar matriz de adyacencia Ady en A+ */
for (k=1; k<= n; k++)
for (i=1; i<= n; i++ )
for (j=1; j<= n; j++)
if ( not A+[i,j] ) O(n3)
A+[i,j] = A+[i,k] && A+[k,j];
}

en Grafos Valuados
Caminos mínimos
• Grafo valuado descrito por su matriz de Adyacencia
!
Hipótesis Iniciales • Vértices numerados de 1..N
• Valores de las aristas
Calcula el CAMINO DE DISTANCIA MÍNIMA
!
Objetivo
Algoritmo de Floyd Algoritmo de Dijkstra
• Matriz de caminos mínimos entre • Vector de caminos mínimos
todos los pares de vértices
desde un vértice al resto
• O(n3) • O(n2)

Algoritmo Floyd(1/6)
Grafos Valuados
Caminos mínimos en
d³0, coste menor de todos
| !   |     |     |     |     | los caminos que unen i,j |     |
| --- | --- | --- | --- | --- | ------------------------ | --- |
Objetivo
|     |            | C   |          | C         |     |     |
| --- | ---------- | --- | -------- | --------- | --- | --- |
|     | Construir  |     | tal que  | [i,j] =   |     |     |
¥, si no existe camino entre i,j
d’³0, coste menor de todos los caminos
que unen i,j, tales que nodos intermedios
• Denotemos por C a la matriz que
pertenecen al conjunto {1...k}, k³1.
k
almacena
¥, si no existe ese camino
a la matriz que indica existencia de camino directo Þ
• Denotemos por C C º Ady
O  O
se verifica que
| C [i , j] = min(C |     | [i, j], C | [i, k] + C |     | [k, j]), " | k³1 |
| ----------------- | --- | --------- | ---------- | --- | ---------- | --- |
| k                 |     | k-1       | k-1        |     | k-1        |     |
J
| ! Así conseguimos el objetivo, pues C |     |     |     |     | º C |     |
| ------------------------------------- | --- | --- | --- | --- | --- | --- |
n

Algoritmo Floyd(2/6)
Caminos mínimos en Grafos Valuados
| Objetivo | !   |                   | Demostrar que se cumple  |            |            |     |
| -------- | --- | ----------------- | ------------------------ | ---------- | ---------- | --- |
|          |     | C [i , j] = min(C | [i, j], C                | [i, k] + C | [k, j]), " | k³1 |
|          |     | k                 | k-1                      | k-1        | k-1        |     |
k
C [i, k]
k-1
|     |     |     |     | C [k, j] |     |     |
| --- | --- | --- | --- | -------- | --- | --- |
k-1
j
i
C [i, j]
k

Algoritmo Floyd(3/6)
Caminos mínimos en Grafos Valuados
!
|          | Calcular C  º | C        |           |        |     |     |
| -------- | ------------- | -------- | --------- | ------ | --- | --- |
| Objetivo |               | n        |           |        |     |     |
|          | C = min(C     | [i,j], C | [i,k] + C | [k,j]) |     |     |
|          | k             | k-1      | k-1       | k-1    |     |     |
C, matriz de costes que queremos calcular
| void Floyd ( Matriz | Ady,  Matriz | C)  |     |     |     |     |
| ------------------- | ------------ | --- | --- | --- | --- | --- |
{
int i,j,k;
| C  = Ady; /* copiar matriz de adyacencia Ady |     |     |     |     | en C | */  |
| -------------------------------------------- | --- | --- | --- | --- | ---- | --- |
for ( k=1; k<= n; k++)
for ( i=1; i<= n; i++)
for ( j=1; j<= n; j++ )
O(n3)
if ( C[i,k]+C[k,j] < C[i,j])
C[i,j] = C[i,k]+ C[k,j];
}

Algoritmo Floyd(4/6)
Caminos mínimos en Grafos Valuados
|     |     | Calcular C  º | C   | y calcular P |     |     |
| --- | --- | ------------- | --- | ------------ | --- | --- |
n
Objetivo
|     |     | C = min(C | [i,j], C | [i,k] + C |     | [k,j]) |
| --- | --- | --------- | -------- | --------- | --- | ------ |
|     |     | k         | k-1      | k-1       |     | k-1    |
•C, matriz de costes que queremos calcular
•P, matriz que almacena el último vértice que hizo menor C[i,j].
Supongamos que al inicio del algoritmo, P[i,j]:=0, "i,jÎV(G)
| Procedure Floyd( Matriz |     | Ady, Matriz | C , Matriz |     | P)  |     |
| ----------------------- | --- | ----------- | ---------- | --- | --- | --- |
{
int i,j,k;
| C  = Ady; /* copiar | matriz | de adyacencia |     | Ady | en  | C */ |
| ------------------- | ------ | ------------- | --- | --- | --- | ---- |
for ( k=1; k<= n; k++)
for ( i=1; i<=n; i++)
for ( j=1; j<= n; j++ )
if ( C[i,k]+C[k,j] < C[i,j])  {
C[i,j] = C[i,k]+ C[k,j];
P[i,j]=k;
}
}

Algoritmo Floyd(5/6)
Caminos mínimos en Grafos Valuados
Partiendo de la matriz P anterior, recuperar los vértices
Objetivo
intermedios que hacen mínimo el camino que une i con j.
void Camino( Vertices i, Vertices j, Matriz P)
{
int k;
k = P[i,j];
if (k != 0 ) {
Camino (i,k);
cout<< k << “ ; ” <<endl;
Camino (k,j)
}
}

Algoritmo Floyd(6/6)
Caminos mínimos en Grafos Valuados
7
0     2    7    ¥
|     |         |     |     | 2   |     |     |     | 16  |     |     |     |               |     |     |
| --- | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ------------- | --- | --- |
|     | Ejemplo |     |     |     |     |     |     |     |     |     |     | 5     0    ¥  |     | ¥   |
|     |         |     | 1   |     |     | 2   |     |     |     | 3   |     |               |     |     |
|     |         |     |     |     |     |     |     |     |     |     |     | ¥ 16   0    3 |     |     |
5
3
|     |     |     |     |     |     |     | 8   |     |     |     |     | ¥   | 8    ¥ | 0   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ------ | --- |
4
C == Ady
0
0     2    7   ¥ 0     2     7  ¥ 0     2     7   10 0     2     7    10
| 5     0   12 |              | ¥   | 5     0    12 |             | ¥   |     |               |              |     |     |               |            |     |     |
| ------------ | ------------ | --- | ------------- | ----------- | --- | --- | ------------- | ------------ | --- | --- | ------------- | ---------- | --- | --- |
|              |              |     |               |             |     |     | 5     0    12 |              | 15  |     | 5     0    12 |            | 15  |     |
| ¥            | 16    0    3 |     | 21            | 16   0    3 |     |     | 21            | 16   0     3 |     |     | 16            | 11 0     3 |     |     |
|              | 8     ¥      | 0   | 13            | 8   20      | 0   |     |               |              |     |     |               |            |     |     |
| ¥            |              |     |               |             |     |     | 13            | 8   20       | 0   |     | 13            | 8   20     | 0   |     |
|              | C            |     |               | C           |     |     |               | C            |     |     |               | C          |     |     |
|              | 1            |     |               | 2           |     |     |               | 3            |     |     |               | 4          |     |     |
0    0    0    0 0    0    0    0 0    0    0    3 0    0    0    3
| 0    0    1 |             | 0   | 0    0    1 |             | 0   |     | 0    0    1 |             | 3   |     | 0    0    1 |        | 3      |     |
| ----------- | ----------- | --- | ----------- | ----------- | --- | --- | ----------- | ----------- | --- | --- | ----------- | ------ | ------ | --- |
| 0           | 0    0    0 |     | 2           | 0    0    0 |     |     | 2           | 0    0    0 |     |     | 4           | 4      | 0    0 |     |
| 0           | 0    0      | 0   | 2           | 0    2      | 0   |     | 2           | 0    2      | 0   |     | 2           | 0    2 | 0      |     |
| P, para k=1 |             |     | P, para k=2 |             |     |     | P, para k=3 |             |     |     | P, para k=4 |        |        |     |

| Recuperacion |     | de caminos |     |     |     |     |     |     |
| ------------ | --- | ---------- | --- | --- | --- | --- | --- | --- |
Caminos mínimos en Grafos Valuados
7
|     |     | 2   |     | 16  |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
Ejemplo
|     |     | 1   | 2   |     | 3   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
5
3
8
4
0    0    0    0 0    0    0    0 0    0    0    3 0    0    0    3
| 0    0    1   | 0   | 0    0    1   | 0   | 0    0    1   | 3   | 0    0    1 | 3   |     |
| ------------- | --- | ------------- | --- | ------------- | --- | ----------- | --- | --- |
| 0 0    0    0 |     | 2 0    0    0 |     | 2 0    0    0 |     | 4 4 0    0  |     |     |
| 0 0    0      | 0   | 2 0    2      | 0   | 2 0    2      | 0   | 2 0    2    | 0   |     |
| P, para k=1   |     | P, para k=2   |     | P, para k=3   |     | P, para k=4 |     |     |
K=4
K=0
|     | Camino (3,4) |     |     |     | 3   | 4   | 2   | 1   |
| --- | ------------ | --- | --- | --- | --- | --- | --- | --- |
exit
Camino (3,1)
K=2
escribir (4)
K=0
Camino (4,2)
exit
Camino (4,1)
escribir (2)
|     |     |     | Camino (2,1) | K=0 |     |     |     |     |
| --- | --- | --- | ------------ | --- | --- | --- | --- | --- |
exit

Conclusiones
Existencia de Caminos en Grafos
1. Cierre transitivo mediante operaciones con matrices Þ O(n4)
2. Cierre transitivo mediante algoritmo de Warshall Þ O(n3)
3. Matriz A+ representa una relación binaria de conectividad y
transitiva entre los vértices de un grafo
Þ si G es no dirigido, G es conexo Û A+[i,j]=1, "i,j ÎV(G)
Þ si G es dirigido, G es fuertemente conexo Û A+ [i,j]=1, "i,j ÎV(G)
3. Siguiendo técnica similar algoritmo de Warshall Þ distancias mínimas entre
todos los vértices de un grafo: Algoritmo de Floyd, con complejidad O(n3).

Algoritmo de Dijkstra
Caminos mínimos en Grafos Valuados
void Dijkstra (grafo G, vértice v,  vector[n] C, vector[n] P )  { Objetivo
| para todo       | w de G.Vertices( ) hacer |            |     |          |           |        |     |            |     |
| --------------- | ------------------------ | ---------- | --- | -------- | --------- | ------ | --- | ---------- | --- |
|                 |                          |            |     | Calcular | un        | vector | C   | y P        | de  |
| C[w] ← etiqueta |                          | (G, v, w); |     | tamaño   | n (número |        | de  | vértices). |     |
|                 |                          |            |     | C[i] es  | el coste  | mínimo |     | de         | los |
P[w] ← 0;
|     |     |     |     | caminos | que | enlazan |     | v con | el  |
| --- | --- | --- | --- | ------- | --- | ------- | --- | ----- | --- |
finpara
|     |     |     |     | vértice | i-ésimo. |     |     |     |     |
| --- | --- | --- | --- | ------- | -------- | --- | --- | --- | --- |
Visitados. Crear( );
Visitados.Insertar(v);
|     |     |     |     | P[i] almacena |     | el vértice |     | anterior |     |
| --- | --- | --- | --- | ------------- | --- | ---------- | --- | -------- | --- |
mientras Visitados no contenga todos los vértices hacer a i en la ruta más corta.
| seleccionar | w Ï | Visitados | t.q. C[w] sea mínimo |     |     |     |     |     |     |
| ----------- | --- | --------- | -------------------- | --- | --- | --- | --- | --- | --- |
Visitados.Insertar(w);
| para todo | u Ï | Visitados | hacer |     |     |     |     |     |     |
| --------- | --- | --------- | ----- | --- | --- | --- | --- | --- | --- |
si C[w] + etiqueta(G, w, u) < C[u] entonces
C[u] ← C[w] + etiqueta(G, w, u)
P[u] ← w;
finsi
finpara
finmientras
}

Algoritmo de Dijkstra
Caminos mínimos en Grafos Valuados
Partiendo del vector P anterior, recuperar los vértices
Objetivo intermedios que hacen mínimo el camino que une v con j.
void Camino(vector[n] P, Vértice j) {
if (P[j] == 0)
return;
Camino(P, P[j]);
cout << j << “ ”;
}

Algoritmo de Dijkstra
Caminos mínimos en Grafos Valuados
5
8
2
1 2 3
3
0
1
4
Inicialización: C = [ 0, 8, 5, ¥] P=[0, 1, 1, 0] Visitados = {1}
v = 3 C = [ 0, 7, 5, 5 ] P = [0, 3, 1, 3] Visitados = {1,3}
v = 4 C = [ 0, 6, 5, 5 ] P = [0, 4, 1, 3] Visitados = {1,3,4}
v = 2 C = [ 0, 6, 5, 5 ] P = [0, 4, 1, 3] Visitados = {1,2,3,4}
