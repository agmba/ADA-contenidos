Análisis y diseño de algoritmos

Sesión 08

Contenidos que se trabajarán en la sesión

-  Algoritmos voraces o ávidos

Test 1

¿Cuál de las siguientes características es fundamental en los algoritmos ávidos?

a)  Nos garantiza la obtención de la solución óptima del problema
b)  Se generan todas las secuencias de decisiones de forma sistemática y organizada
c)  Nunca se vuelve a reconsiderar una decisión ya tomada
d)  Se combinan las soluciones parciales para obtener la solución final

Test 2

¿Qué  condición  formal  o  propiedad  debe  demostrarse  sobre  un  problema  de  optimización  para
asegurar que una estrategia voraz determinada obtendrá de forma garantizada la solución óptima
global?

a)  Que el espacio de candidatos sea de tamaño acotado polinomialmente.
b)  El principio de optimalidad de Bellman (toda subsecuencia de decisiones de una secuencia

óptima es también óptima).

c)  Que la función objetivo sea estrictamente lineal.
d)  Que el grafo asociado al problema no contenga ciclos dirigidos.

Test 3

En  el  pseudocódigo  del  esquema  general  de un algoritmo voraz, la condición del bucle principal
mientras (no solución(S)) Y (C != vacio) garantiza que:

a)  El algoritmo se ejecute en tiempo Θ(1).
b)  El  bucle  finalice  tanto si se ha alcanzado una solución válida como si se han agotado los

candidatos sin poder construir una solución.

c)  El  algoritmo  realice  automáticamente  una  búsqueda  con  retroceso (backtracking) si C se

vacía.

d)  La función objetivo devuelva siempre el valor cero.

Test 4

Dentro de los elementos que componen el esquema general de un algoritmo voraz, la función de
factibilidad se encarga de:

a)  Medir el valor total devuelto por la solución construida hasta el momento.
b)  Determinar  si  un  subconjunto  de  candidatos  ya  escogidos  constituye  una  solución

completa del problema.

c)  Escoger en cada iteración el candidato más prometedor que aún no ha sido procesado.
d)  Comprobar  si  al  añadir  un  nuevo  candidato  al  conjunto  de  seleccionados,  el  resultado
sigue cumpliendo las restricciones del problema para poder llegar a una solución válida.

Test 5

Consideremos  el problema del cambio de monedas con un sistema monetario cuyos valores son
{1,  2,  5,  10,  12,  20, 50}. Si debemos devolver un cambio de 15 unidades aplicando la estrategia
voraz  estándar  (elegir  siempre  la  moneda  de  mayor  valor  posible  que  no  supere  el  importe
pendiente):

a)  El algoritmo devuelve 2 monedas (10 y 5), que es la solución óptima.
b)  El  algoritmo  devuelve  3  monedas  (12,  2  y  1),  mientras  que  la  solución  óptima  requiere

únicamente 2 monedas (10 y 5).

c)  El algoritmo entra en un bucle infinito al no poder descomponer 15 con el valor 12.
d)  El  algoritmo  devuelve  3  monedas  (5,  5  y  5),  igualando  en  número  de  monedas  a  la

solución óptima.

Test 6

Si  disponemos  de  un  sistema monetario donde el valor de cada tipo de moneda se define como

𝑖
 para i ∈ {0, 1, . . ., n} con
= 𝐶

𝐶 > 1

 entero (por ejemplo 1, C, C2, C3, ...):

𝑣
𝑖

a)  El algoritmo voraz del cambio puede fallar para importes que sean múltiplos exactos de
b)  El algoritmo voraz garantiza siempre la obtención de la solución óptima (mínimo número de

. 𝐶

monedas).

𝑛
c)  La estrategia voraz solo es óptima si el importe a devolver es estrictamente menor que
. 𝐶
d)  Ninguna  estrategia  voraz  puede  resolver  este  sistema;  requiere  obligatoriamente

programación dinámica.

Test 7

¿Cuál es la complejidad temporal en el peor caso del algoritmo voraz para resolver el problema de
la Mochila Fraccionable con n objetos?

a)  Θ(n) si el vector de objetos ya viene previamente ordenado por la relación bi/ pi.
b)  Θ(n log n) en el caso general si es necesario ordenar previamente los objetos.
c)  Θ(n2) debido a la comprobación de factibilidad en cada paso.
d)  Las respuestas a y b son correctas.

Test 8

Al  aplicar  la  heurística voraz basada en nodos para el problema del Viajante de Comercio (partir
de un nodo inicial y moverse sucesivamente al nodo no visitado más próximo):
a)  Se obtiene siempre el ciclo hamiltoniano de coste estrictamente mínimo.
b)  La  calidad  y  el  coste  total  del  ciclo  obtenido  pueden  depender  del  nodo  inicial

seleccionado, sin garantizar la solución óptima global.

c)  El algoritmo tiene una complejidad de orden O(n!)
d)  Es imposible completar el ciclo si el grafo es completo con pesos positivos.

Test 9

La  propiedad  fundamental  en  la  que  se  basan  los  algoritmos  voraces  de  Prim  y  Kruskal  para
asegurar la obtención de un Árbol de Expansión Mínimo (MST) establece que:

a)  Cualquier arista que pertenezca a un ciclo en el grafo formará parte de algún MST.
b)  Para  cualquier  subconjunto  de  vértices  U  ⊂  V,  la  arista  de  menor  peso  que  conecta  un

vértice de U con un vértice de V - U pertenece a algún MST.

c)  El nodo con el grado de salida más alto siempre debe ser la raíz del MST.
d)  Todos los grafos no dirigidos poseen un único MST, independientemente de si hay aristas

con pesos iguales.

Test 10

En  el  problema  de  planificación  de  n  tareas  de duración unitaria con beneficios bi y plazos di, la
estrategia de selección del algoritmo voraz óptimo consiste en:

a)  Ordenar las tareas por plazo de ejecución di ascendente y procesarlas secuencialmente.
b)  Ordenar  las  tareas  por  beneficio  bi  descendente  y,  en cada paso, intentar ubicar la tarea

seleccionada en el instante factible más tardío posible (≤ di).
c)  Seleccionar las tareas por orden decreciente de la razón bi / di.
d)  Ejecutar primero todas las tareas cuyo plazo sea di = 1.

Problema 1 - Reserva del Salón de actos

La dirección de la Escuela necesita gestionar la reserva del Salón de actos para un conjunto de
conferencias  solicitadas  para  un  mismo  día.  Para  cada  conferencia   (
𝑖 1 ≤ 𝑖 ≤ 𝑛
).
 y su hora de finalización
antemano su hora de inicio
< 𝑓
𝑠
𝑖
𝑖

 𝑛
), se conoce de

 (donde
𝑠
𝑓
𝑖
𝑖

Dos  conferencias  son  compatibles  si  sus  intervalos  de  tiempo  no  se  solapan  (es  decir,  la
,  o  viceversa).  Dado
conferencia
≥ 𝑓
𝑖

  puede  empezar  justo  cuando  termina  la  conferencia  ,
𝑗

𝑖 𝑠
𝑗

que solo tenemos un salón de actos, no se pueden realizar dos conferencias simultáneamente.

a)  Identifica  y  justifica  el  esquema  algorítmico  más  adecuado  para  resolver  este  problema  si  el
objetivo es maximizar el número total de conferencias que se pueden celebrar en el salón de
actos.

b)  Analiza
razonamiento o contraejemplo cuál de ellas no garantiza la solución óptima y cuál sí la garantiza:

las  siguientes  tres  funciones  de  selección  voraces,  indicando  mediante  un

1.  Estrategia  A:  Seleccionar  en  cada  paso  la  conferencia  con  la  menor  duración

(𝑓
𝑖

.
)
− 𝑠
𝑖

2.  Estrategia B: Seleccionar en cada paso la conferencia que comience antes (menor

). 𝑠
𝑖

3.  Estrategia C: Seleccionar en cada paso la conferencia que finalice antes (menor

). 𝑓
𝑖

c)  Escribe  el  pseudocódigo  o  implementación  en  C++  del  algoritmo  óptimo  basándote  en  el
esquema general voraz y determina su complejidad temporal en función de

. 𝑛

VPL: Asignar galletas

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Objetivo:  Maximizar  el  número  de  personas  que  reciben  una  galleta  cuyo  tamaño  satisfaga  su
avaricia.

Cada persona i tiene un factor de avaricia g[i], que coincide con el tamaño mínimo de galleta que
aceptará.

Cada  galleta  j  tiene  un  tamaño  s[j].  Si s[j] ≥ g[i], se puede asignar esa galleta a esa persona y
quedará contenta.

Pista:  Se  pueden  ordenar  ambos  vectores  de información e ir intentando satisfacer primero a la
persona con menor factor de avaricia con la galleta más pequeña posible.

En  la  entrada  se  leerán,  primero  dos  enteros  no  negativos,  correspondientes  al  número  de
personas (np) y al número de galletas (ng).

En  la  siguiente  línea,  separados  por  un  espacio,  se  leerán  los  factores  de  avaricia  de  las  np
personas.

En la siguiente línea, separados por un espacio, se leerán los tamaños de las ng galletas.

El programa escribirá, en una línea, el número de personas satisfechas.

Entrada:
3 2
1 2 3
1 1

Salida:
1

Restricciones:
1 ≤ np, ng ≤ 4·104
1 ≤ g[i], s[j] ≤ 231-1


