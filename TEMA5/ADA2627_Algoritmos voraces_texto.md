| ADA                 |     |     |     | Algoritmos voraces  |     |
| ------------------- | --- | --- | --- | ------------------- | --- |

| Algoritmos voraces  |     |     |     |     |     |
| ------------------- | --- | --- | --- | --- | --- |

ESQUEMA GENERAL .................................................................................................................................... 3
EJEMPLO: EL PROBLEMA DEL CAMBIO ........................................................................................................ 4
EJEMPLO: EL PROBLEMA DE LA MOCHILA (KNAPSACK PROBLEM) ............................................................. 5
EJEMPLO: EL VIAJANTE DE COMERCIO (TRAVELLING SALESMAN PROBLEM) ............................................ 7
EJEMPLO: ALGORITMO DE DIJKSTRA .......................................................................................................... 8
EJEMPLO: ALGORITMOS DE PRIM Y KRUSKAL ............................................................................................ 8
OTROS PROBLEMAS .................................................................................................................................... 8

|     |     |     |     |  Página 1  |     |
| --- | --- | --- | --- | ---------- | --- |

ADA Algoritmos voraces
Tema 04. Algoritmos voraces o ávidos (Greedy Algorithms)
§ Suelen utilizarse para resolver problemas de optimización
§ Forman parte de los algoritmos de búsqueda local (hill-climbing)
§ Los algoritmos ávidos construyen la solución en etapas, tratando
siempre de tomar la decisión óptima para cada etapa.
§ Enfoque miope: se toman decisiones basándose en la información
disponible de manera inmediata, sin tener en cuenta los efectos que estas
decisiones puedan tener en el futuro
§ ¡Nunca se vuelve a reconsiderar una decisión tomada!
§ Elementos que deben identificarse para resolver un problema mediante
un algoritmo ávido:
- Hay que resolver un problema de forma óptima
- Hay un conjunto de candidatos a formar parte de la solución
- Existe una función de selección que indica cuál es el mejor de los
candidatos que todavía no se han seleccionado ni rechazado (óptimo local)
- Existe una función que comprueba si un conjunto de seleccionados es
factible (puede ser solución del problema ahora o después de varias
iteraciones)
- Existe una función que comprueba si un subconjunto de candidatos es
o no solución del problema (sea o no óptima)
- Existe una función objetivo que da el valor de la solución hallada. Es
la función que hay que optimizar.
Página 2

ADA Algoritmos voraces
§ Ventajas
- Fáciles de inventar e implementar
- Cuando funcionan, suelen ser eficientes
§ Inconveniente: La selección del óptimo local no siempre conduce a un
óptimo global (ni siquiera a una solución cuando existe)
§ Principio de optimalidad: en una secuencia óptima de decisiones, toda
subsecuencia ha de ser óptima también
§ Si se puede demostrar formalmente que se cumple el principio de
optimalidad, podemos usar algoritmos ávidos con la seguridad de alcanzar
la solución óptima del problema
§ Se suelen usar estrategias voraces para obtener soluciones no óptimas
rápidamente
Esquema general
función voraz(C: Conjunto) : Conjunto
// C es el conjunto de los candidatos iniciales
inicio
S ß Ø //en el conjunto S se construye la solución
mientras (no solución(S)) Y (C ¹ Ø) hacer
x ß seleccionar(C)
C ß C - {x}
si factible(S È {x}) entonces
S ß S È {x}
finsi
finmientras
si solución(S) entonces
devuelve S
sino
devuelve no hay solución
finsi
fin
Página 3

ADA Algoritmos voraces
Ejemplo: El problema del cambio
§ Se trata de devolver una cantidad de dinero con el menor número
posible de monedas
§ Parámetros
- Importe que hay que devolver
- Valor y cantidad (puede ser infinita) de las monedas válidas
§ Conjunto de candidatos: cada una de las monedas de los distintos tipos
§ Solución: Conjunto de monedas, con valor igual al importe inicial
§ Factible: la suma de los valores de las monedas escogidas no debe
superar el importe que hay que devolver
§ Función objetivo: minimizar el número de monedas devueltas
§ Función de selección: elegir la moneda de mayor valor posible entre
las candidatas
- Supongamos monedas con los valores (M50, M20, M10, M5, M2, M1)
tipovector es vector de nmoneda enteros
función dacambio (importe:entero, valor: tipovector): tipovector
// valor: valores de las monedas ordenadas de mayor a menor
variables
mon: moneda
cambio: tipovector
inicio
para mon de 0 a nmoneda-1 hacer
cambio[mon] ß 0
finpara
para mon de 0 a nmoneda-1 hacer
mientras valor[mon] <= importe hacer
cambio[mon] ß cambio[mon] + 1
importe ß importe – valor[mon]
finmientras
finpara
devuelve cambio
fin
- ¿Funciona bien si añadimos monedas de 12 céntimos y queremos devolver 15?
Página 4

| ADA                 |     |     |     |     | Algoritmos voraces  |     |
| ------------------- | --- | --- | --- | --- | ------------------- | --- |

| Ejemplo: El problema de la mochila (Knapsack Problem)   |     |     |     |     |     |     |
| ------------------------------------------------------- | --- | --- | --- | --- | --- | --- |

§  Tenemos n objetos fraccionables y una mochila
§  El objeto i tiene un peso p y un beneficio asociado b, 1£ i £ n
|     |     | i   |     |     | i   |     |
| --- | --- | --- | --- | --- | --- | --- |
§  La mochila soporta un peso total C
§  Objetivo: llenar la mochila maximizando el beneficio total
§   Si los objetos no se pueden dividir, tenemos el problema de la mochila
0/1 o entera

"$
|     | .'/0.01'2( |     | %   |     |     |     |
| --- | ---------- | --- | --- | --- | --- | --- |
" "
!!"!!

|     | )*+,-%(' | "   | # % ! & |     |     |     |
| --- | -------- | --- | ------- | --- | --- | --- |
" "
!!"!!
|     | $%& # | ! % !!" | $ > #" # | > #"!! " | ! ! |     |
| --- | ----- | ------- | -------- | -------- | --- | --- |
|     |       | "       | " "      |          |     |     |

-  Cualquier solución que satisfaga las restricciones es factible
-  Si la suma de los p es menor que C, la solución óptima es trivial (se
i
meten todos los objetos). Por tanto, supondremos que p + p +...+p  > C
|     |     |     |     |     | 1 2 n |     |
| --- | --- | --- | --- | --- | ----- | --- |
-  Todas  las  soluciones  óptimas  llenaran  la  mochila  por  completo
(podemos poner = en lugar de <= en las restricciones iniciales)

§  Solución voraz
-  Conjunto  de  candidatos:  los  objetos,  considerando  posibles
fracciones de ellos
-  Conjunto de candidatos factible: la suma de sus pesos no supera la
capacidad de la mochila. Es una solución si iguala la capacidad.
-  Función objetivo: maximizar el valor de los objetos introducidos

|     |     |     |     |     |     |  Página 5  |
| --- | --- | --- | --- | --- | --- | ---------- |

ADA Algoritmos voraces
Función de selección: distintas estrategias posibles
- Elegir el objeto con mayor beneficio asociado (problema: si pesa
mucho, se llena rápidamente con poco beneficio total)
- Elegir el objeto con menor peso, para acumular beneficios de un
mayor número de objetos (problema: elegir objetos con poco beneficio
porque pesan poco)
- Elegir el objeto que proporcione mayor beneficio por unidad de
peso (¡estrategia óptima!)
constante n = . . . // número de objetos
tvector es vector de n reales
PRE º {("iÎ 0..n-1: peso[i]>0) Ù
("iÎ0..n-2: benef[i]/peso[i] ³ benef[i+1]/peso[i+1])}
función mochila(benef,peso:tvector,capac:real): tvector
variables
resto: real, i: entero, sol: tvector
inicio
para i de 0 a n-1 hacer
sol[i] ß 0
finpara
resto ß capac // capacidad restante
i ß 0
mientras (i < n) Y (peso[i] £ resto) hacer
sol[i] ß 1
resto ß resto – peso[i]
i ß i + 1
finmientras
si i < n entonces
sol[i] ß resto/peso[i]
finsi
devuelve sol
fin
Coste temporal: Q(n) (Será Q(n log n) si hay que ordenar antes)
Página 6

| ADA                 |     |     |     |     |     | Algoritmos voraces  |
| ------------------- | --- | --- | --- | --- | --- | ------------------- |

Ejemplo: El viajante de comercio (Travelling Salesman Problem)

§  Problema: encontrar el camino de Hamilton mínimo en un grafo

§  Algoritmo  de  fuerza  bruta:  generar  todos  los  posibles  caminos
(permutaciones de los vértices), calcular las longitudes, y seleccionar el
| ciclo que tiene menor longitud.   |     |     | ¡Coste exponencial!  |     |     |     |
| --------------------------------- | --- | --- | -------------------- | --- | --- | --- |

§  Heurística voraz: ir seleccionando pares de vértices que serán visitados
de forma consecutiva
-  Se seleccionan primero aquellos vértices entre los que la distancia sea
mínima (arista mínima)
-  Se siguen seleccionando aristas mínimas, siempre que no se visite un
vértice más de una vez (es decir, que ningún vértice aparezca más de dos
veces en el conjunto de aristas seleccionadas), ni que se cierre el recorrido
antes de haber visitado todos los vértices

§  Otra heurística voraz: a partir del vértice inicial v, se selecciona la
arista (v, w) de longitud mínima. Se continúa, a partir de w, siguiendo la
misma técnica, sin seleccionar aristas que incidan en los vértices por los
que ya se ha pasado.

§  Estas heurísticas no siempre generan soluciones óptimas

|     |   1   | 2  3  | 4    |   1  2     | 3  4    | 5  6       |
| --- | ----- | ----- | ---- | ---------- | ------- | ---------- |
|     | 1  0  | 1  5  | 2    | 1  0  3    | 10  11  | 7  25      |
|     | 2  1  | 0  4  | 6    | 2  3  0    | 6  12   | 8  26      |
|     | 3  5  | 4  0  | 3    | 3  10  6   | 0  9    | 4  20      |
|     | 4  2  | 6  3  | 0    | 4  11  12  | 9  0    | 5  15      |
|     |       |       |      | 5  7  8    | 4  5    | 0  18      |
|     |       |       |      | 6  25  26  | 20  15  | 18  0      |
|     |       |       |      |            |         |  Página 7  |

ADA Algoritmos voraces
Ejemplo: Algoritmo de Dijkstra
Procedimiento Dijkstra (ent G: grafo; ent v: vértice;
sal MenorCoste: vector[n] de etiqueta)
inicio
para todo w de G.Vertices( ) hacer
MenorCoste[w] ß etiqueta (G, v, w)
finpara
MenorCoste[v] ß 0 // no hace falta, ya vale 0
Visitados. Crear( )
Visitados.Insertar(v)
mientras Visitados no contenga todos los vértices hacer
seleccionar w Ï Visitados t.q. MenorCoste[w] sea mínimo
Visitados.Insertar(w)
para todo u Ï Visitados hacer
MenorCoste[u] ← mínimo ( MenorCoste[u],
MenorCoste[w]+etiqueta(G, u, w))
finpara
finmientras
fin
Ejemplo: Algoritmos de Prim y Kruskal
§ Propiedad fundamental de los árboles de expansión mínimos: sea g
un grafo no dirigido conexo y etiquetado no negativamente, y sea U un
subconjunto de vértices de g (distinto del vacío). Si <u, v> es la arista más
pequeña de g tal que uÎU y vÎV-U, existe algún árbol de expansión
mínimo que la contiene.
§ Los algoritmos de Prim y Kruskal aplican reiteradamente ese principio
para construir la solución.
§ La función de selección (basada en la propiedad fundamental de los
árboles de expansión mínimos) en este caso conduce a una solución óptima.
Otros problemas
- Coloreado de grafos (no óptimo)
- Ordenación por selección directa
- Planificación de tareas
- Códigos de Huffman
Página 8
