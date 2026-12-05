Tema 6. Esquema de vuelta
atrás (backtracking)
Curso 26/27
Clase 4

Esquema de Backtracking o Vuelta atrás
(todas las soluciones)
Módulo VueltaAtrás (etapa)
inicio
IniciarOpciones
repetir
SeleccionarNuevaOpción
si Aceptable entonces
AnotarOpción
si SoluciónCompleta entonces
usar Solución
si no
VueltaAtrás (etapa_siguiente)
CancelarAnotación
finsi
finsi
hasta ÚltimaOpción
fin

Esquema de Backtracking o Vuelta atrás
(mejor solución)
Módulo VueltaAtrás (etapa)
inicio
IniciarOpciones
repetir
SeleccionarNuevaOpción
si Aceptable entonces
AnotarOpción
si SoluciónCompleta entonces
si Solución es mejor que MejorSol entonces
MejorSolución <- Solución
finsi
si no
VueltaAtrás (etapa_siguiente)
CancelarAnotación
finsi
finsi
hasta ÚltimaOpción
fin

Esquema de Backtracking o Vuelta atrás (una
solución)
Función VueltaAtrás (etapa): bool
Inicio
éxito <- falso
IniciarOpciones
repetir
SeleccionarNuevaOpción
si Aceptable entonces
AnotarOpción
si SoluciónCompleta entonces
éxito <- verdadero
si no
éxito <- VueltaAtrás (etapa_siguiente)
si NO éxito entonces
CancelarAnotación
finsi
finsi
finsi
hasta éxito o ÚltimaOpción
retorna éxito
fin

Esquema de Backtracking
• ¿Es adecuado un esquema de backtracking?
• ¿Tipo de backtracking? (una solución, todas, la mejor)
• Solución à Etapa à ¿Cómo es el espacio de soluciones?
• Estructuras de datos
• Etapa à ¿Opciones?
• ¿Aceptable?
• ¿Solución completa?
• Anotar/cancelar

Salir de un laberinto
|             |               |            |            | - Algoritmo de Tremaux | (s. XIX) |
| ----------- | ------------- | ---------- | ---------- | ---------------------- | -------- |
| Hay que     | ir marcando   | el camino  | que se     | va siguiendo:          |          |
| 1. No       | siga el mismo | camino dos | veces.     |                        |          |
| 2. Si llega | a un cruce    | nuevo,     | no importa | qué camino             | siga.    |
3. Si un camino nuevo lo lleva a un cruce viejo o a un callejón sin salida, retroceda hasta la entrada del camino.
4. Si un camino viejo lo lleva a un cruce viejo, tome un camino nuevo, y si no lo hay, tome cualquiera.

Problema de las N-Reinas
• Colocar N reinas de ajedrez en un tablero de NxN sin que se ataquen
| 1 2 3 | 4 5 6 | 7 8 |
| ----- | ----- | --- |
| 1     | R     |     |
| 2     | R     |     |
| 3     |       | R   |
4 R
| 5   |     | R   |
| --- | --- | --- |
6 R
| 7 R |     |     |
| --- | --- | --- |
| 8   | R   |     |
Hay 92 posibles soluciones del 8-reinas

Problema de las N-Reinas
• La representación del problema es muy importante
• Si n = 8:
64
- Fuerza bruta: = 4426165368 combinaciones posibles
8
- Como dos reinas no pueden estar en la misma fila, la solución puede
plantearse como una tupla (x , x , . . ., x ) en la que x es la columna en la
1 2 n i
que se coloca la reina que está en la fila i: 88 = 16777216 combinaciones
- Como dos reinas no pueden estar en la misma columna, todas las
posibles soluciones son permutaciones de la tupla (1, 2, ..., n): 8! = 40320

Árbol de exploración del 4-reinas

Problema de la mochila entera o 0/1
| • Tenemos | n objetos | (que | no se pueden | partir) | y una | mochila |
| --------- | --------- | ---- | ------------ | ------- | ----- | ------- |
• El objeto i tiene un peso pi y un beneficio asociado bi, 1£ i £ n.
• La mochila soporta un peso total C y supondremos que p1+ p2+...+pn >
C
| • Objetivo: | llenar | la mochila | maximizando | el  | beneficio | total |
| ----------- | ------ | ---------- | ----------- | --- | --------- | ----- |
C = 6
|           | x1  |     | x2  | x3  |     |     |
| --------- | --- | --- | --- | --- | --- | --- |
| Peso      | 5   |     | 3   | 3   |     |     |
| Beneficio | 11  |     | 6   | 6   |     |     |

Ciclos de Hamilton
En grafos valuados se convierte en el problema del viajante de comercio (Traveling
Salesperson Problem), que intenta encontrar el ciclo de Hamilton de coste mínimo

Coloreado de mapas
• Mapa: grafo conexo. Cada vértice es un país y cada arista indica que
comparten frontera.
• Hay que asignar un color a cada vértice de forma que dos adyacentes
no tengan el mismo color
• Se ha demostrado que cuatro colores son suficientes para colorear
cualquier mapa.
• Problema: colorear un grafo no dirigido conexo con k colores (k-
coloreado)
