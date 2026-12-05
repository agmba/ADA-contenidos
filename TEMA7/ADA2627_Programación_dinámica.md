Tema 07
Programación dinámica

Contenidos
Ø ESQUEMAS ALGORÍTMICOS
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
ØOTROS PROBLEMAS
Bibliografía :
vG. Brassard, P. Bratley: “Fundamentos de Algoritmia”. Ed. Prentice Hall, 1997.
vGuerequeta y Vallecillo: “Técnicas de diseño de algoritmos”, Univ. Málaga 1999.
vCormen et als.: “Introduction to algorithms”, MIT Press, Mc Graw Hill, 2001.
Contenidos

Programación dinámica
La programación dinámica debe su nombre a los
problemas de dinámica de sistemas a los que se
aplicó originalmente.
Su característica más destacable es que aumenta
considerablemente la eficiencia de numerosos
procedimientos recursivos.
La esencia de la programación dinámica es utilizar un
almacén para que el programa recursivo guarde
resultados intermedios que pueden ser reutilizados para
acelerar el cómputo.
A esta técnica la llamamos programación dinámica
recursiva (en inglés, “memoization”).

Programación dinámica
Se suele emplear para problemas de optimización resueltos
v
mediante una secuencia de decisiones.
La programación dinámica presenta un método capaz de resolver de
v
manera eficiente problemas cuya solución ha sido abordada por
otras técnicas y ha fracasado.
Se producen varias secuencias de decisiones y solamente al final
v
se sabe cuál es la mejor de ellas.
Es una buena alternativa al esquema “Divide y vencerás” cuando los
v
subproblemas no son independientes entre sí.
Programación dinámica

Programación dinámica
Se basa en el principio de optimalidad de Bellman: “En
v
una secuencia de decisiones óptima toda subsecuencia ha
de ser también óptima”.
Si no se cumple este principio, el esquema de programación
v
dinámica no es aplicable.
Se van resolviendo subproblemas de tamaño creciente,
v
almacenando en una tabla las soluciones óptimas de esos
subproblemas para facilitar la solución de los problemas
mayores.
v Programación dinámica evita calcular dos veces un mismo
resultado, por lo que necesita una tabla para almacenar los
resultados ya conocidos
v Programación dinámica: técnica ascendente que comienza por
los subcasos más pequeños y sencillos.
Programación dinámica

Programación dinámica
Esquema general:
1.
Planteamiento de la solución como una sucesión de
decisiones y verificación de que ésta cumple el
principio de óptimo.
2.
Definición recursiva de la solución.
3.
Cálculo del valor de la solución óptima mediante una
tabla donde se almacenan soluciones a problemas
parciales para reutilizar los cálculos.
4.
Construcción de la solución óptima haciendo uso de
la información almacenada en dicha tabla.
Programación dinámica

La serie de Fibonacci
La versión ‘natural’ se ajusta a la definición recursiva del
problema aplicando un esquema recursivo.
Es poco eficiente (coste exponencial).
Definición
recursiva
int fib (int n) {
if (n==1 || n==2) Fib(n) = Fib(n-1) + Fib(n-2)
return 1;
else
return fib(n-1) + fib(n-2);
}
v El número de llamadas recursivas al calcular fib(n) es 2T(n-1)
n
v El orden de complejidad es exponencial: O(2 )
Programación dinámica

La serie de Fibonacci
vSe pueden almacenar las soluciones parciales en una tabla,
resolviendo los subproblemas en orden creciente.
vIncluso en este caso podemos resolverlo sólo con dos variables
auxiliares, en lugar de una tabla.
int  Fibonacci (int n) {
int fib (int n, int T[max]) { int i;
| T[1] = T[2] = 1;    |                       |     |     | if (n <= 2) |                       |
| ------------------- | --------------------- | --- | --- | ----------- | --------------------- |
| j=3                 |                       |     |     |             | return  1;            |
| mientras(j =< n)  { |                       |     |     | else {      |                       |
|                     | T[j] = T[j-1]+T[j-2]; |     |     |             | x = 1;                |
|                     | j++;                  |     |     |             | y = 1;                |
| }                   |                       |     |     |             | for(i=3; i<=n; i++) { |
suma = x + y;
return T[n];
} y = x;
x = suma;
}
return suma;
| v Complejidad |     | lineal | O(n) |     |     |
| ------------- | --- | ------ | ---- | --- | --- |
}
| v ¿Complejidad |     | espacial? |     | }   |     |
| -------------- | --- | --------- | --- | --- | --- |
Cálculo de la complejidad

Cálculo de los números combinatorios
a
v
si
r
u
c
e
r
n
ó
ci
ni
efi
D
Con un algoritmo recursivo, el coste sería exponencial. Si se
va almacenando en una matriz, construyendo el triángulo de
Pascal, el coste es O(nk)

Definición recursiva de Warshall

Construir A+ tal que A+[i,j] = TRUE Û $ camino entre i,j Î V(G)
Objetivo
• Definimos C [i,j ] = TRUE sii
k
$ camino de entre i y j, donde nodos intermedios pertenecen al conjunto {1...k}, k³1.
• Denotemos por C a la matriz que indica existencia de camino directo Þ C º Ady
O O
a
v
si se verifica que
r
u
c
e
r
n
ó
ci
ni
efi
D
C [i , j] = C [i, j] OR (C [i, k] and C [k, j]), " k³1
k k-1 k-1 k-1
J
 Si la expresión anterior es cierta Þ objetivo cumplido, pues A+ º C
n

Algoritmo de Warshall
· A+, matriz cierre transitivo que queremos calcular
Algoritmo Warshall (Ady: Matriz; var A+:Matriz);
var
i,j,k: Integer;
inicio
| A+ ¬     | Ady; /* copiar matriz de adyacencia Ady en A+ */ |                  |
| -------- | ------------------------------------------------ | ---------------- |
|     para | k de 1 a                                         | n hacer          |
|          | para i de                                        | 1 a n hacer      |
|          | para                                             | j de 1 a n hacer |
|          |         si not A+[i,j] entonces                  |                  |
|          |             A+[i,j] ¬ A+[i,k] and A+[k,j]        |                  |
finsi
finpara
finpara
Con la variable k se va ampliando el espacio
finpara
de vértices que pueden estar entre cualquier
fin
par de vértices que no estaban accesibles.
Programación dinámica

Algoritmo de Floyd
d ³0, coste menor de todos
|         |              |                    | los caminos que unen i,j |     |     |
| -------- | ------------ | ------------------ | ------------------------ | --- | --- |
| Objetivo | Construir C  | tal que C[i,j] =   |                          |     |     |
¥, si no existe camino entre i,j
v ³0, coste menor de todos los caminos que
unen i,j, tales que sus nodos intermedios
| • Denotemos por C | a la matriz que almacena |     |                                      |     |     |
| ----------------- | ------------------------ | --- | ------------------------------------ | --- | --- |
| k                 |                          |     | pertenecen al conjunto {1...k}, k³1. |     |     |
¥, si no existe ese camino
• Denotemos por C a la matriz que indica existencia de camino directo Þ C º Ady
O  O
a
v
si
| r   |     |     | se verifica que  |     |     |
| --- | --- | --- | ---------------- | --- | --- |
u
c
r e
n
ó
ci
ni
efi
| D   | C [i , j] = min(C | [i, j], C | [i, k] + C | [k, j]), | " k³1 |
| --- | ----------------- | --------- | ---------- | -------- | ----- |
|     | k                 | k-1       | k-1        | k-1      |       |
J
|  Así conseguimos el objetivo, pues C |     | º C |     |     |     |
| ------------------------------------- | --- | --- | --- | --- | --- |
n

Algoritmo de Floyd
· C, matriz de caminos mínimos que queremos calcular
función  Floyd(ent Ady: Matriz; sal C: Matriz): nada
| var | i,j,k: entero |     |
| --- | ------------- | --- |
inicio
C ¬Ady           // copiar matriz de adyacencia Ady en C
|     | para k de | 1 a n hacer      |
| --- | --------- | ---------------- |
|     | para i de | 1 a n hacer      |
|     | para      | j de 1 a n hacer |
si C[i,k]+C[k,j] < C[i,j] entonces
|     |       |   C[i,j] ¬ C[i,k] + C[k,j] |
| --- | ----- | -------------------------- |
|     |       | finsi                      |
finpara
finpara
Con la variable k, va ampliando el espacio de
finpara vértices que pueden hacer más corto el
fin
camino entre cualquier par de vértices.
Programación dinámica
