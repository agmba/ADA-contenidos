Análisis y diseño de algoritmos

Sesión 06

Contenidos que se trabajarán en la sesión

-  Grafos

Test 1

𝑛

  vértices.  ¿Cuál  es  el  número  máximo  de  aristas  que  puede

  un  grafo  no  dirigido  con

a)

𝐺 = (𝑉, 𝐸)

Sea
contener?
2
 𝑛
2
𝑛
− 𝑛
𝑛(𝑛−1)
2
𝑛 − 1

d)

b)

c)

Test 2

Sea un grafo dirigido con n vértices. Entonces:

a)  El grafo puede tener como máximo n2 – n arcos.
b)  El grafo puede tener como máximo n2 arcos.
c)  El grafo debe tener como mínimo 1 arco ya que, si no, no se puede saber si es dirigido o no.
d)  Si tiene más de n-1 arcos necesariamente tiene un ciclo.
e)  Si tiene menos de n-1 arcos es imposible que tenga un ciclo.

Test 3

Sea un grafo no dirigido con n vértices. Entonces:

a)  Si se hace un recorrido en anchura partiendo del nodo x el conjunto de vértices es igual al conjunto

de vértices del grafo.

b)  Si se hace un recorrido en anchura que parte del nodo x el conjunto de visitados al final será igual al

que resultaría si el recorrido fuera en profundidad.

c)  Si  se  hace  un recorrido en anchura partiendo del nodo x no puede asegurarse que el conjunto de

visitados al final resulte ser el mismo que si el recorrido fuera en profundidad.

d)  Si se hace un recorrido en anchura que parte del nodo x y el grafo es cíclico se entra en un bucle

infinito.

e)  Si se hace un recorrido en anchura partiendo del nodo x y el conjunto resultante de visitados no es

igual al conjunto total de vértices es porque el grafo no es fuertemente conexo.

Test 4

Si  aplicamos  un  recorrido  en  anchura  (BFS)  desde un vértice u en un grafo no dirigido G y el número de
vértices visitados al finalizar el algoritmo es estrictamente menor que el total de vértices n, podemos afirmar
que:

a)  El grafo es no conexo y el recorrido ha visitado exactamente una componente conexa.
b)  El grafo contiene al menos un ciclo que ha impedido explorar el resto de los vértices.
c)  El recorrido en profundidad (DFS) iniciado en el mismo nodo u habría visitado un número diferente

de vértice.

d)  El grafo es un árbol.

Test 5

𝐺 = (𝑉, 𝐸)

Sea
relaciones es siempre verdadera?

  un  grafo  dirigido  con

𝑛

  vértices  y

𝑚

  arcos  (aristas  dirigidas).  ¿Cuál  de  las  siguientes

a)  La suma de los grados de entrada de todos los vértices es igual a
b)  La suma de los grados de entrada de todos los vértices es igual a la suma de los grados de salida, y

. 𝑛

ambas valen

. 𝑚

c)  La suma del grado de entrada y salida de cualquier vértice individual es siempre un número par.
d)  Siempre habrá un vértice con grado de entrada igual a

𝑛 − 1

.

Test 6

La matriz de adyacencia y la matriz de cierre transitivo de un grafo se definen, respectivamente, como:

a)  La matriz que muestra la existencia de arista entre cualquier par de vértices. La matriz que guarda

la distancia más corta entre cualquier par de vértices.

b)  La matriz que muestra la existencia de camino entre cualquier par de vértices. La matriz de caminos

mínimos entre cualquier par de vértices.

c)  La matriz que muestra la existencia de arista entre cualquier par de vértices. La matriz que muestra

la existencia de camino entre cualquier par de vértices.

d)  La  matriz  que guarda la distancia más corta entre cualquier par de vértices. La matriz de caminos

mínimos entre cualquier par de vértices.

Test 7

Respecto a la representación en memoria de un grafo con
Adyacencia y Listas de Adyacencia (donde los vértices están indexados con acceso directo):

 vértices y

𝑚

𝑛

 aristas/arcos mediante Matriz de

a)  La matriz de adyacencia consume un espacio de
𝑂(𝑛 + 𝑚)
b)  Determinar  si  existe  una  arista  directa  entre  dos  vértices

, siendo óptima para grafos dispersos.
𝑢

 toma tiempo

 en la matriz de

𝑂(1)

  y

𝑣

adyacencia y

𝑂(𝑔𝑟𝑎𝑑𝑜(𝑢))

 en las listas de adyacencia.

c)  Las listas de adyacencia ocupan un espacio de
d)  Ambas representaciones ocupan exactamente la misma cantidad de memoria para cualquier tipo de

2
 independientemente del número de aristas.
)
𝑂(𝑛

grafo.

Test 8

¿Qué estructuras de datos auxiliares utilizan, respectivamente, los recorridos BFS (en anchura) y DFS (en
profundidad) para gestionar los vértices descubiertos pero aún no procesados?

a)  BFS utiliza una pila; DFS utiliza una cola.
b)  BFS utiliza una cola; DFS utiliza una pila o la propia pila de llamadas del sistema.
c)  Ambos algoritmos utilizan obligatoriamente una cola de prioridad.
d)  BFS utiliza una lista enlazada simple; DFS no requiere ninguna estructura auxiliar.

Test 9

El algoritmo de Dijkstra para el cálculo del camino más corto desde un único origen:

a)  Funciona  correctamente  en  grafos  con  pesos/costes  negativos,  siempre  que  no  existan  ciclos

negativos.

b)  Garantiza obtener el camino mínimo solo si todas las aristas del grafo tienen pesos no negativos (

≥ 0

).

c)  Requiere obligatoriamente que el grafo sea un árbol dirigido acíclico.

d)  Tiene una complejidad temporal de

3
 independiente de las estructuras de datos utilizadas.
)
𝑂(𝑛

Test 10

Comparando  los  algoritmos  de  Multiplicación  de  matrices  y  de  Warshall  para  un  grafo  no  valuado  G,
tenemos que:

a)  Ambos  tienen  la  misma  complejidad.  La  multiplicación  de  matrices  se  basa  en  ampliaciones  del

espacio de búsqueda y Warshall se basa en ir obteniendo caminos de longitud mayor

b)  Tienen complejidad diferente. La multiplicación de matrices tiene O(n4) y Warshall O(n3). Además, la
multiplicación de matrices se basa en ampliaciones del espacio de búsqueda y Warshall se basa en
ir obteniendo caminos de longitud mayor

c)  Ambos  tienen  la  misma  complejidad.  La  multiplicación  de  matrices  se  basa  en  ir  obteniendo

caminos de longitud mayor y Warshall se basa en ampliaciones del espacio de búsqueda

d)  Tienen  complejidad  diferente.  La  multiplicación  de  matrices  tiene  O(n4)  y  Warshall  O(n3).  La
multiplicación de matrices se basa en ir obteniendo caminos de longitud mayor y Warshall se basa
en ampliaciones del espacio de búsqueda

Problema 1: Arborescencias

Se  dice  que  un  grafo  dirigido  es  una  arborescencia  si  existe  un  vértice, llamado raíz, desde el
que se puede alcanzar cualquier otro vértice a través de un camino único.

a) Determina cuáles de los siguientes grafos son arborescencias y cuáles no. Si no lo son, indica
por qué.

b) ¿Un grafo con ciclos puede ser una arborescencia? ¿Y uno acíclico? Explica la respuesta.
c) ¿Qué características debe tener la raíz de una arborescencia? ¿Debe ser única o puede haber
más de una? Explícalo relacionándolo con el “grado de entrada” y “grado de salida”.
d) Implementa un algoritmo que determine si un grafo dirigido es una arborescencia o no. Caso
de serlo, debe devolver la raíz.

Problema 2: Videojuego

Una  empresa  especializada  en  el  desarrollo  de  videojuegos  de  aventuras  nos  ha  encargado  el
diseño de un módulo común a muchas de las aplicaciones que realizan. Debemos decidir cuál es
la  estructura  de  datos  que  nos  permitirá  gestionar  de  forma  eficiente  los  distintos  objetivos  o
tareas que deben superarse a lo largo de un juego para llegar al final.

Como  suele  ser  habitual  en  estas  aplicaciones  no  se  puede  realizar  una  determinada  tarea  si
antes no se han superado ciertos objetivos previos. En los juegos de este estilo, los hechos no se
suceden siempre en una única secuencia, sino que suelen variar para darle más emoción al juego.

Lo  que  sí  que  permanece  fijo  son  los  objetivos  que  se  han  de  cumplir  antes  de  poder  realizar
otros. Por ejemplo, la persona que juega debe conseguir una llave para abrir una puerta. La puerta
lleva a una cueva donde se puede encontrar un tesoro. Pero para verlo se debe haber encontrado
antes la linterna.

Si  conocemos  de  antemano  los  objetivos  que  componen  el  juego  y  cuáles  de  éstos  son
necesarios para alcanzar otro, se pide:

a)  Indica y caracteriza la estructura de datos más adecuada para gestionar estos objetivos y

tareas. Pon un ejemplo.

b)  Explica  cómo  se  podría  mostrar una secuencia de objetivos de forma que, si se llevara a

cabo, se llegaría al final del juego.

VPL: Tiempo de retardo en la Red

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Objetivo:  Calcular  el  tiempo  mínimo  que  tarda  una  señal  enviada  desde  un  nodo  origen  en
alcanzar todos los nodos de una red dirigida con pesos no negativos.
Se os da una red de n nodos (1 a n) y una lista de aristas dirigidas (u, v, w) donde w es el tiempo
de  viaje  de  u  a  v. Debéis determinar el tiempo mínimo para que la señal desde el nodo origen k
alcance todos los nodos. Si alguno no es alcanzable, devolved -1.

En la primera línea se lee el número de nodos n, el número de aristas a y el nodo de origen.

A  continuación  se  leerán  a  líneas  con  la  información  de  cada  arista:  el  nodo  origen,  el  nodo
destino y el peso de esa arista.

Pista:  Usa  el  algoritmo  de  Dijkstra  para  caminos  más  cortos desde un único origen en un grafo
con pesos no negativos.

Entrada:
4 3 2
2 1 1
2 3 1
3 4 1
Salida:
2

Restricciones:
1 ≤ n ≤ 100
1 ≤ k ≤ n
1 ≤ m ≤ 6000
1 ≤ u, v ≤ n
0 ≤ w ≤ 100

VPL: Plan de estudios

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Objetivo:  Determinar  si  es  posible  completar  una  serie  de  cursos  dados  los  prerrequisitos
indicados.

Hay un total de num_cursos cursos etiquetados de 0 a num_cursos-1. Cada prerrequisito [a, b]
indica que debes cursar el curso b antes del a. Debes decidir si existe un orden de estudio válido
para cursarlos todos.

Primero  se  leerá,  en  la  primera  línea,  un  entero  positivo  que  indica  el  número  de  cursos
(num_cursos) y otro entero no negativo n que indica el número de prerrequisitos que se van a leer
a continuación.

En las siguientes n líneas se leerán los prerrequisitos.

Se  escribirá  1  si  se  pueden  cursar  todos  los  cursos  cumpliendo  los  prerrequisitos  y  0  si  no  se
puede.

Pista:  Realiza  una ordenación topológica del grafo de dependencias. El algoritmo de Kahn con
cola  y  conteo  de grados de entrada es una buena opción: comienza con los nodos de grado 0 y
procesa eliminando aristas, añadiendo nuevos nodos de grado 0 hasta cubrir todos.

Entrada:
4 4
1 0
2 0
3 1
3 2

Salida:
1

Restricciones:

●  1 ≤ num_cursos ≤ 2000


