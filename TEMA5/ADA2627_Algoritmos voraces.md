Tema 5:
Algoritmos voraces

Ø ESQUEMAS ALGORÍTMICOS:
ØDIVIDE Y VENCERÁS (DIVIDE AND CONQUER)
ØESQUEMA GENERAL
ØECUACIÓN DE RECURRENCIA. COSTE
ØEJEMPLOS
ØALGORITMOS VORACES O ÁVIDOS (GREEDY ALGORITHMS)
ØESQUEMA GENERAL
ØEJEMPLOS
ØBÚSQUEDA CON RETROCESO: VUELTA ATRÁS & RAMIFICACIÓN Y PODA
(BACKTRACKING & BRANCH AND BOUND)
ØESQUEMA GENERAL
ØEJEMPLOS
ØPROGRAMACIÓN DINÁMICA
ØESQUEMA GENERAL
ØEJEMPLOS
Bibliografía :
vG. Brassard, P. Bratley: “Fundamentos de Algoritmia”. Ed. Prentice Hall, 1997.
vGuerequeta y Vallecillo: “Técnicas de diseño de algoritmos”, Univ. Málaga 1999.
vCormen et als.: “Introduction to algorithms”, MIT Press, Mc Graw Hill, 2001.
Contenidos

Ejemplo: El problema del cambio
50
20
10 5 2
1
Supongamos monedas ilimitadas con los valores:
50, 20, 10, 5, 2, 1
49
Cambio:
15
Cambio:
Algoritmos voraces

Algoritmos voraces
| Greedy   | Algorithms: |     |               |     |           |     |                  |     |
| -------- | ----------- | --- | ------------- | --- | --------- | --- | ---------------- | --- |
| o Suelen | utilizarse  |     | para resolver |     | problemas |     | de optimización. |     |
o Forman parte de los algoritmos de búsqueda local (hill-climbing).
o Construyen la solución en etapas, tratando siempre de tomar la
| decisión | óptima |     | para cada | etapa. |     |     |     |     |
| -------- | ------ | --- | --------- | ------ | --- | --- | --- | --- |
o Enfoque miope: se toman decisiones basándose en la información
disponible de manera inmediata, sin tener en cuenta los efectos que
| estas  | decisiones |        | puedan         | tener | en  | el futuro.   |     |         |
| ------ | ---------- | ------ | -------------- | ----- | --- | ------------ | --- | ------- |
| ¡Nunca | se         | vuelve | a reconsiderar |       |     | una decisión |     | tomada! |
o
o Principio de optimalidad: en una secuencia óptima de decisiones,
| toda | subsecuencia |     | ha de | ser | óptima | también. |     |     |
| ---- | ------------ | --- | ----- | --- | ------ | -------- | --- | --- |
Ø Si se puede demostrar formalmente que se cumple el principio de optimalidad,
podemos usar algoritmos ávidos con la seguridad de alcanzar la solución óptima
del problema
o Se suelen usar estrategias voraces para obtener, de forma rápida,
| soluciones |     | no  | óptimas | (pseudo-óptimas). |     |     |     |     |
| ---------- | --- | --- | ------- | ----------------- | --- | --- | --- | --- |
Algoritmos voraces

Algoritmos voraces
Ventajas:
ü Fáciles de inventar e implementar
ü Cuando funcionan, suelen ser eficientes
Inconveniente:
✘ La selección del óptimo local no siempre conduce a un óptimo global
✘ En ocasiones, ni siquiera garantiza una solución, aún cuando exista
Elementos que deben identificarse:
• Conjunto de candidatos a formar parte de la solución.
• Función de selección que indica cuál es el mejor de los candidatos que
todavía no se han seleccionado ni rechazado (óptimo local).
• Función que comprueba si un conjunto de seleccionados es factible (puede
ser solución del problema ahora o en el futuro).
• Función que comprueba si un subconjunto de candidatos es o no solución
del problema (sea o no óptima).
• Función objetivo que da el valor de la solución hallada. Es la función que hay
que optimizar (maximizar o minimizar).
Algoritmos voraces

Algoritmos voraces
Esquema general:
función voraz(C:Conjunto):Conjunto // conjunto de los candidatos iniciales
inicio
S ç Ø // en el conjunto S se construye la solución
mientras (no solución(S)) Y (C != Ø) hacer
x ç seleccionar(C)
C ç C - {x}
si factible(S È {x}) entonces
S ç S È {x}
finsi
finmientras
si solución(S) entonces
devuelve S
sino
devuelve no hay solución
finsi
fin

Ejemplo: El problema del cambio
Se trata de devolver una cantidad de dinero con el
menor número posible de monedas
• Parámetros:
• Importe que hay que devolver.
• Valor y cantidad (puede ser infinita) de las monedas válidas.
• Conjunto de candidatos: cada una de las monedas de los distintos
tipos.
• Solución: Conjunto de monedas, con valor igual al importe inicial.
• Factible: la suma de los valores de las monedas escogidas no debe
superar el importe que hay que devolver.
• Función objetivo: minimizar el número de monedas devueltas.
• Función de selección: elegir la moneda de mayor valor posible
entre las candidatas.
Algoritmos voraces

|     |     | Ejemplo: |     | El problema del cambio |     |     |     |
| --- | --- | -------- | --- | ---------------------- | --- | --- | --- |
50
20 10
5 2
1
15
Cambio:
50, 20, 10, 5, 2, 1
Supongamos monedas con los valores:
|                |     |                | 10  | 5   | 10             |     |     |
| -------------- | --- | -------------- | --- | --- | -------------- | --- | --- |
| 5 5            | 5   |                |     |     |                | 2 2 | 1   |
|                | :   |                |     | :   | Solución 3     |     | :   |
| Solución 1     |     | Solución 2     |     |     |                |     |     |
| 3 monedas de 5 |     | 1 moneda de 10 |     |     | 1 moneda de 10 |     |     |
|                |     | 1 moneda de 5  |     |     | 2 monedas de 2 |     |     |
1 moneda de 1
Algoritmos voraces

|               |     |     |                      | Ejemplo: |     | El problema del cambio |
| ------------- | --- | --- | -------------------- | -------- | --- | ---------------------- |
| // tipovector |     |     | es vector de nmoneda |          |     | enteros                |
función dacambio (importe:entero, valor:tipovector):tipovector
// valor: valores de las monedas ordenadas de mayor a menor
variables
mon:moneda, cambio:tipovector
inicio
| para mon |     | de  | 0 a | nmoneda-1 hacer |     |     |
| -------- | --- | --- | --- | --------------- | --- | --- |
cambio[mon] ß
0
finpara
| para     | mon           | de  | 0 a                         | nmoneda-1       | hacer      |     |
| -------- | ------------- | --- | --------------------------- | --------------- | ---------- | --- |
| mientras |               |     | valor[mon] <= importe hacer |                 |            |     |
|          | cambio[mon] ß |     |                             | cambio[mon] + 1 |            |     |
|          | importe ß     |     |                             | importe –       | valor[mon] |     |
finmientras
finpara
| devuelve |     | cambio |     |     |     |     |
| -------- | --- | ------ | --- | --- | --- | --- |
fin
Algoritmos voraces

Ejemplo: El problema del cambio
50
20
10 5 2
1
15
Cambio:
50, 20, 10, 5, 2, 1
Supongamos monedas con los valores:
Iter#1:
15-50, 15-20, 15-10, 15-5, 15-2, 15-1
Elegir moneda mayor à
Iter#2:
5-50, 5-20, 5-10, 5-5, 5-2, 5-1
Elegir moneda mayor à
Algoritmos voraces

Ejemplo: El problema del cambio
50 20 12 10 5
2 1
15
Cambio:
50, 20, 12, 10, 5, 2, 1
Supongamos monedas con los valores:
Iter#1:
15-50, 15-20, 15-12, 15-10, 15-5, 15-2, 15-1
Elegir moneda mayor à
Iter#2:
3-50, 3-20, 3-12, 3-10, 3-5, 3-2, 3-1
Elegir moneda mayor à
Iter#3:
1-50, 1-20, 1-12, 1-10, 1-5, 1-2, 1-1
Elegir moneda mayor à
Algoritmos voraces

Razonando sobre el problema de “El cambio”
v Suponer que, en el problema del cambio de monedas, disponemos de un
sistema monetario en el que cada tipo de moneda vale más del doble
que el tipo anterior. La primera moneda tendrá valor 1.
Por ejemplo: 1, 4, 9, 20, 50
¿Estas condiciones garantizan que el algoritmo voraz para el cambio de
monedas encuentre siempre la solución óptima?
v ¿Qué ocurre si cada moneda vale exactamente el doble de la anterior?
Si en nuestro sistema monetario disponemos de monedas con valores 1,
C < 2*C < 22 * C < ... < 2n *C, siendo C>1.
¿El algoritmo voraz para el cambio de monedas obtiene siempre la
solución óptima?

Ejemplo: El problema de la mochila
Knapsack Problem:
Tenemos n objetos fraccionables y una mochila
El objeto i tiene un peso p y un beneficio asociado b , 1£ i £ n
i i
La mochila soporta un peso total C y supondremos que p + p +...+p > C
1 2 n
Objetivo: llenar la mochila maximizando el beneficio total:
"
| .'/0.01'2( |     | $   | %   |     |     |
| ---------- | --- | --- | --- | --- | --- |
|            |     | "   | "   |     |     |
!!"!!
"
| )*+,-%(' |     | #   | % ! | &   |     |
| -------- | --- | --- | --- | --- | --- |
|          |     | "   | "   |     |     |
!!"!!
| $%& | # ! % | ! !" $ | > #" | # > #"! ! | " ! ! |
| --- | ----- | ------ | ---- | --------- | ----- |
|     | "     | "      |      | "         |       |
Cualquier solución que satisfaga las restricciones es factible.
v
v Solución óptima: llenar la mochila por completo.
podemos poner = en lugar de <= en las restricciones anteriores.
Algoritmos voraces

Ejemplo: El problema de la mochila
Conjunto de candidatos: los objetos, considerando posibles fracciones
de ellos.
Conjunto de candidatos factible: la suma de sus pesos no supera la
capacidad de la mochila. Es una solución si iguala la capacidad.
Función objetivo: maximizar el beneficio de los objetos introducidos.
Función de selección: distintas estrategias posibles.
1. Elegir el objeto con mayor beneficio asociado (problema: si pesa
mucho, se llena rápidamente con poco beneficio total).
2. Elegir el objeto con menor peso, para acumular beneficios de un
mayor número de objetos (problema: elegir objetos con poco
beneficio porque pesan poco).
3. Elegir el objeto que proporcione mayor beneficio por unidad de
peso (¡estrategia óptima!)
Si los objetos no se pueden dividir, tenemos el problema de la mochila
0/1 o entera y no se resuelve de forma óptima con este esquema.
Algoritmos voraces

Ejemplo: El problema de la mochila
| tvector | es vector de | n reales |     |     |
| ------- | ------------ | -------- | --- | --- |
Q º {("iÎ 0..n-1: peso[i]>0) Ù
    ("iÎ0..n-2: benef[i]/peso[i] ³ benef[i+1]/peso[i+1])}
| función | mochila(benef,peso:tvector,capac:real): tvector |     |     |     |
| ------- | ----------------------------------------------- | --- | --- | --- |
variables
|     | resto: real,  | i: entero,  |     | sol: tvector |
| --- | ------------- | ----------- | --- | ------------ |
inicio
|     | para i de | 0 a n-1 hacer |     |     |
| --- | --------- | ------------- | --- | --- |
|     | sol[i] ß  | 0             |     |     |
finpara
|     | resto ß  | capac     | // capacidad restante |              |
| --- | -------- | --------- | --------------------- | ------------ |
|     | i ß 0    |           |                       |              |
|     | mientras | (i < n) Y | (peso[i] £            | resto) hacer |
|     | sol[i] ß | 1         |                       |              |
|     | resto ß  | resto –   | peso[i]               |              |
i ß
i + 1
finmientras
si i < n entonces
sol[i] ß
resto/peso[i]
finsi
Coste:     Q(n)
|     | devuelve | sol |     |     |
| --- | -------- | --- | --- | --- |
Será Q(n log n) si hay que ordenar antes
fin
Algoritmos voraces

Ejemplo: El viajante de comercio
Travelling Salesman Problem
Se trata de encontrar el ciclo de Hamilton mínimo en un grafo.
Algoritmo de fuerza bruta: generar todos los posibles caminos
(permutaciones de los vértices), calcular las longitudes, y
seleccionar el ciclo que tiene menor longitud. ¡Coste
exponencial!
Algoritmos voraces

Ejemplo: El viajante de comercio
¿Cuáles son los candidatos?
| • Dos posibilidades: |             |     |     |             |       |           |     |         |     |
| -------------------- | ----------- | --- | --- | ----------- | ----- | --------- | --- | ------- | --- |
| 1) Los               | nodos       | son | los | candidatos. |       | Empezar   |     | en      | un  |
| nodo                 | cualquiera. |     | En  | cada        | paso, | moverse   |     | al nodo |     |
| no                   | visitado    |     | más | próximo     |       | al último |     | nodo    |     |
seleccionado.
| 2) Las  | aristas | son       | los    | candidatos. |         | Ir  | eligiendo |          | las |
| ------- | ------- | --------- | ------ | ----------- | ------- | --- | --------- | -------- | --- |
| aristas | con     | coste     | menor, |             | siempre | que | no        | se forme |     |
| ciclo   | hasta   | el final. |        |             |         |     |           |          |     |
Ninguna garantiza la solución óptima.. Aunque suelen dar
soluciones buenas (y se pueden mejorar).
Calcular la solución óptima tiene coste exponencial.
Algoritmos voraces

Ejemplo: El viajante de comercio
Heurística voraz 1: a partir del vértice inicial v, se selecciona la arista
(v, w) de longitud mínima. Se continúa, a partir de w, siguiendo la
misma técnica, sin seleccionar aristas que incidan en los vértices por
los que ya se ha pasado.
Ejemplo 1: Empezando en el nodo 1
Solución: <1, 2, 3, 4, 5>
Coste total: 10+20+15+50+45 = 140
Algoritmos voraces

Ejemplo: El viajante de comercio
Heurística voraz 1: a partir del vértice inicial v, se selecciona la arista
(v, w) de longitud mínima. Se continúa, a partir de w, siguiendo la
misma técnica, sin seleccionar aristas que incidan en los vértices por
los que ya se ha pasado.
Ejemplo 2: Empezando en el nodo 5
Solución: <5, 3, 4, 2, 1>
Coste total: 30+15+25+10+45 = 125
El algoritmo no es óptimo…
Algoritmos voraces

Ejemplo: El viajante de comercio
Heurística voraz 2: ir seleccionando pares de vértices que serán
visitados de forma consecutiva. Se seleccionan primero aquellos
vértices entre los que la distancia sea mínima (arista mínima)
Se siguen seleccionando aristas mínimas, siempre que no se visite un
vértice más de una vez (es decir, que ningún vértice aparezca más
de dos veces en el conjunto de aristas seleccionadas), ni que se
cierre el recorrido antes de haber visitado todos los vértices
Solución: <1, 2> <4,3> <2, 3> <1,5> <45>
Coste total: 10+15+20+45+50 = 140
Algoritmos voraces

Ejemplo: Algoritmo de Dijkstra
Procedimiento Dijkstra (ent G: grafo; ent v: vértice;
sal MenorCoste: vector[n] de etiqueta)
Inicio
para todo w de G.Vertices( ) hacer
MenorCoste[w] ß etiqueta (G, v, w)
finpara
MenorCoste[v] ß 0 // no hace falta, ya vale 0
Visitados. Crear( )
Visitados.Insertar(v)
mientras Visitados no contenga todos los vértices hacer
seleccionar w Ï Visitados t.q. MenorCoste[w] sea
mínimo
Visitados.Insertar(w)
para todo u Ï Visitados hacer
MenorCoste[u] ß mínimo ( MenorCoste[u],
MenorCoste[w]+etiqueta(G, u, w))
finpara
finmientras
Fin
Algoritmos voraces

Algoritmos de Prim y Kruskal
Propiedad fundamental de los árboles de expansión mínimos:
sea g un grafo no dirigido conexo y etiquetado no negativamente,
sea U un subconjunto de vértices de g (distinto del vacío).
Si <u, v> es la arista más pequeña de g tal que uÎU y vÎV-U, existe algún
árbol de expansión mínimo que la contiene.
Los algoritmos de Prim y Kruskal aplican reiteradamente ese principio
para construir la solución.
La función de selección (basada en la propiedad fundamental de los
árboles de expansión mínimos) en este caso conduce a una solución
óptima.
Algoritmos voraces

Algoritmo de Prim
Algoritmo Prim (ent g: Grafo; sal gres: Grafo)
variables
U: CjtoVértices;
u, v: vértice;
x: etiqueta;
inicio
gres.crear();
U = {un vértice cualquiera}
mientras U no contenga todos los vértices hacer
seleccionar <u, v, x> mínima tal que uÎU, vÏ U
gres.insertar(u, v, x)
U = U È {v}
finmientras
fin
Algoritmos voraces

Algoritmo de Kruskal
Algoritmo Kruskal (ent g: Grafo; sal gres: Grafo)
variables
U:CjtoVértices;
u, v: vértice;
x: etiqueta;
inicio
gres.crear()
insertar todos los vértices de g en gres
mientras gres no sea conexo hacer
seleccionar arista a de coste mínimo no procesada
si a no provoca ciclos entonces
añadir la arista a a gres
finsi
finmientras
fin
Algoritmos voraces

Ejemplo: Planificación de tareas
| Problema de secuenciamiento |     |            | de tareas con plazos: |     |
| --------------------------- | --- | ---------- | --------------------- | --- |
| • Tenemos un procesador     |     | y n tareas | disponibles.          |     |
• Todas las tareas requieren 1 unidad de tiempo para ejecutarse y
tienen dos valores asociados:
• b : beneficio obtenido si se ejecuta la tarea i.
i
• d : plazo máximo de inicio de la ejecución de la tarea i.
i
• La tarea i sólo puede ejecutarse si se inicia en un instante igual o
| anterior a d | . En ese caso se obtiene un beneficio b |     |     | .   |
| ------------ | --------------------------------------- | --- | --- | --- |
|              | i                                       |     |     | i   |
• Es posible que no se puedan ejecutar todas las tareas.

Ejemplo: Planificación de tareas
Objetivo:  dar una planificación de las tareas a ejecutar de forma que
se maximice el beneficio total obtenido.
Problemas a resolver:
¿Qué tareas ejecutar? ¿Y en qué orden ejecutarlas?
Ejemplo: n = 4
|     |     |     |     | S   | 4   | 3   | S 1 | 3   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
b = (100, 10, 15, 27)
|     |     |     |     | b   | 27  | 15  | b 100 | 15  |
| --- | --- | --- | --- | --- | --- | --- | ----- | --- |
d = ( 2, 1, 2, 1)
|     |     |     |     | d   | 1   | 2   | d 2 | 2   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
Posibles soluciones:
|     |     |     |     | b total: 42 |     |     | b total: 115 |     |
| --- | --- | --- | --- | ----------- | --- | --- | ------------ | --- |
| S   | 1   | 4   | S   | 4           | 1   |     |              |     |
| b   | 100 | 27  | b   | 27          | 100 |     |              |     |
…..
|     |     |     | d   | 1   | 2   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| d   | 2   | 1   |     |     |     |     |     |     |
b total: 127
NO FACTIBLE
Podríamos comprobar todos los posibles órdenes y elegir entre los
factibles, el que suma mayor beneficio total. Es muy costoso:   O(n!)

Ejemplo: Planificación de tareas
Estructura del algoritmo voraz:
• Inicialización: empezar con una solución vacía, y con todas las
tareas como candidatas.
| •   | Ordenar las tareas según el valor de b |     |     |     | , descendente. |     |
| --- | -------------------------------------- | --- | --- | --- | -------------- | --- |
i
| •   | En cada paso, hasta que se acaben los candidatos, repetir: |     |     |     |     |     |
| --- | ---------------------------------------------------------- | --- | --- | --- | --- | --- |
1) Selección : elegir entre los candidatos restantes el que tenga mayor
beneficio x.
2) Factible : introducir la nueva tarea en la posición adecuada, según los
|     | valores de plazo d |     |     | .   |     |     |
| --- | ------------------ | --- | --- | --- | --- | --- |
x
o Si el nuevo orden (s , s , ..., s ) es tal que d ≥ i, para todo i entre 1
|     |     |     |     | 1 2 | k   | si  |
| --- | --- | --- | --- | --- | --- | --- |
y k, entonces el nuevo candidato es factible. Añadirlo a la solución.
|     | o   | En otro caso, rechazar el candidato. |     |     |     |     |
| --- | --- | ------------------------------------ | --- | --- | --- | --- |
Es decir; seleccionamos la tarea (x) de mayor beneficio (b ) y tratamos de ubicarla en la
x
| posición | i de | la solución | tal que | i = d . |     |     |
| -------- | ---- | ----------- | ------- | ------- | --- | --- |
x
Si no fuera posible, vamos decrementando la posición i hasta poder insertar x, de esta
| forma | se cumple | que i | ≤ d |     |     |     |
| ----- | --------- | ----- | --- | --- | --- | --- |
x.

Ejemplo: Planificación de tareas
Ejemplo: n = 6
b = (20, 15, 10, 7, 5, 3)
d = ( 3,1,1,3,1,3)
| S   | 2   | 4   | 1   |
| --- | --- | --- | --- |
| b   | 15  | 7   | 20  |
| d   | 1   | 3   | 3   |
b total:
Es posible demostrar que este algoritmo obtiene la solución óptima en
un tiempo del orden de O(n2)
…..

Planificación de tareas. Demostración.
Lema : sea J un conjunto de k tareas. Existe una ordenación factible
de J (es decir que respeta los plazos) si y sólo si la ordenación
| S = (s | , s , ..., s | ), con d |      | ≤d    | ≤... ≤ d | es factible. |      |     |
| ------ | ------------ | -------- | ---- | ----- | -------- | ------------ | ---- | --- |
|        | 1 2          | k        |      | s1 s2 |          | sk           |      |     |
|        | S            |          | S    |       | S        |              | ….   | s   |
|        |              |          | 1    |       | 2        |              |      | k   |
|        |              |          | b    |       | b        |              | ….   | b   |
|        |              |          | s1   |       | s2       |              |      | sk  |
|        |              |          | d    | ≤     | d ≤      |              | …. ≤ | d   |
|        |              |          | s1   |       | s2       |              |      | sk  |
Es decir, sólo es necesario probar la planificación en orden
creciente de plazo de ejecución, comprobando que cada d ≥ i
si
(la tarea ejecutada en la i-ésima posición tiene un plazo de i o más).

Planificación de tareas. Demostración del lema.
è) Si el orden S (antes definido) es factible, entonces existe una
ordenación factible de J: trivial.
ç) Si existe alguna ordenación factible de J, S es factible.
–Supongamos (por reducción al absurdo) que existe esa
ordenación factible pero que S no es factible.
| –Entonces debe existir una tarea s |      |      | tal que d | < r. |
| ---------------------------------- | ---- | ---- | --------- | ---- |
|                                    |      |      | r         | sr   |
| S                                  | S    | S    | s         | …    |
|                                    | 1    | 2    | r         |      |
|                                    | b    | b    | b         | …    |
|                                    | s1   | s2   | sr        |      |
|                                    | d ≤  | d ≤  | d         | ….   |
|                                    | s1   | s2   | sr        |      |
– Puesto que las r-1 tareas anteriores tienen d ≤ d < r, habrá r
si sr
tareas cuyo plazo es menor que r.
– En conclusión, no puede existir ningún orden de las tareas J, de
forma que se ejecuten dentro de su plazo à Contradicción
