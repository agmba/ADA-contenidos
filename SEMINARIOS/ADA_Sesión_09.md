Análisis y diseño de algoritmos

Sesión 09

Contenidos que se trabajarán en la sesión

-  Algoritmos voraces o ávidos
-  Divide y vencerás

Test 1

¿Cuál de las siguientes condiciones es indispensable para que el esquema de Divide y Vencerás
sea eficiente?
a) Que los subproblemas se solapen entre sí para reutilizar cálculos.
b) Que los subproblemas sean independientes entre sí y la división sea equilibrada.
c) Que el coste de combinar las soluciones sea siempre constante
d) Que el algoritmo se implemente obligatoriamente de forma iterativa sin recursividad.

𝑂(1)

.

Test 2

𝑎 = 1

, el esquema recibe el nombre de:

Cuando  en  un  algoritmo  de  Divide  y  Vencerás  el  número  de  subproblemas  generados  en  cada
paso es
a) Esquema de ramificación y poda.
b) Esquema de simplificación o reducción.
c) Esquema voraz puro.
d) Esquema de programación dinámica descendente.

Test 3

¿Por  qué  el  cálculo  recursivo  directo  de  la  sucesión  de  Fibonacci  NO  es  un  buen  ejemplo  de
Divide y Vencerás?
a) Porque no tiene ningún caso base definido.
b) Porque no es posible combinar las soluciones parciales.
c) Porque requiere ordenar previamente los elementos de entrada.
d)  Porque  los  subproblemas  no  son  independientes  (se  solapan),  generando  un  coste
exponencial.

Test 4

¿Qué  mejora  introduce  el  algoritmo  de  Karatsuba  y  Ofman  respecto  a  la  división  clásica  en  4
subproblemas para multiplicar enteros grandes?
a)  Reduce  de  4  a  3  el  número  de  multiplicaciones  recursivas,  bajando  el  coste  a

3
log
2
) ≈ Θ(𝑛

1.58
.
)

Θ(𝑛
b) Reduce el tamaño de cada subproblema de
c) Elimina por completo el coste de dividir y combinar las soluciones parciales.
d)  Hace  que  el  algoritmo  sea  más  rápido  que  la  multiplicación  clásica  para  números  de  2  o  3
dígitos.

 a
𝑛/2 𝑛/4

.

Test 5

Dada  la  ecuación  de  recurrencia  T(n)  =  4T(n/2)  +  Θ(n)  (del  problema  de  la  multiplicación  de
enteros grandes), ¿cuál es su complejidad asintótica?

a)  Θ(n log n)
b)  Θ(nlog 3)
c)  Θ(n2)
d)  Θ(n3)

Test 6

𝐸/2

𝐸
  a  partir  del  cálculo  de
𝐵

En  el  cálculo  de  la  potencia
E/2) mejora drásticamente el tiempo respecto a escribir potencia(B, E/2) * potencia(B, E/2)?
a)  Porque  evita  realizar  dos  llamadas  recursivas  idénticas  en  cada  nivel,  pasando  de
𝑂(log 𝑛)
b) Porque evita el desbordamiento de pila al eliminar el caso base.
c) Porque transforma el algoritmo en iterativo de manera automática.
d) Porque reduce el coste espacial a

 independientemente del exponente.

𝑂(1)

𝐵

.

, ¿por qué guardar aux = potencia(B,

𝑂(𝑛)

  a

Test 7

En el algoritmo MergeSort, ¿cuál es el coste de la función mezclar sobre un subvector de tamaño
𝑁
a) mezclar es
b) mezclar es

 y MergeSort es
 y MergeSort es

 y cuál es el coste total del algoritmo?
.
𝑂(𝑛)
.
𝑂(𝑛 log 𝑛)
2
.
𝑂(𝑛
)
.
𝑂(𝑛)

𝑂(𝑁 log 𝑁)
𝑂(log 𝑁)

c) mezclar es
d) mezclar es

 y MergeSort es

 y MergeSort es

𝑂(1)
𝑂(𝑁)

Test 8

, cuando todos los elementos del vector son iguales.

¿Qué ocurre en el algoritmo QuickSort de Hoare en su caso peor y cuándo se produce?
a) Coste
b) Coste

𝑂(𝑛)
𝑂(𝑛 log 𝑛)
2
, cuando el pivote seleccionado genera particiones totalmente desequilibradas.
)
𝑂(𝑛
2
𝑂(𝑛

, cuando el tamaño del vector es una potencia de 2.

, cuando el vector ya está ordenado.

d) Coste

c) Coste

log 𝑛)

Test 9

¿Qué se conoce como el "problema del umbral" en el diseño de algoritmos Divide y Vencerás?
a) Determinar el tamaño máximo de entrada que soporta la memoria antes de desbordar la pila.
b) Calcular cuántas veces se puede dividir un vector cuando su longitud es impar.
c) Establecer el número máximo de llamadas recursivas permitidas por el compilador.
d) Decidir a partir de qué tamaño pequeño de subproblema resulta más eficiente resolverlo
directamente mediante un algoritmo elemental en lugar de seguir dividiendo.

Test 10

En la Búsqueda Binaria sobre un vector ordenado de

𝑛

 elementos, ¿cuáles son los valores de los

,   y   de su ecuación de recurrencia

𝑘
?
𝑇(𝑛) = 𝑎𝑇(𝑛/𝑏) + 𝑐𝑛

𝑎 𝑏 𝑘

parámetros
a)
b)
c)
d)

𝑎 = 1, 𝑏 = 2, 𝑘 = 0
𝑎 = 1, 𝑏 = 2, 𝑘 = 1
𝑎 = 2, 𝑏 = 1, 𝑘 = 0
𝑎 = 2, 𝑏 = 2, 𝑘 = 0

Test 11

¿Qué  diferencia  clave  existe  entre  el  enfoque  de  Divide  y  Vencerás  y  el  de Algoritmos Voraces
respecto a los subproblemas?
a)  Divide  y  Vencerás  divide  el  problema  en  varios  subproblemas  independientes  y combina sus
soluciones;  el  esquema  voraz  toma  una  única decisión local óptima en cada paso reduciendo el
problema a un solo subproblema más pequeño.
b)  Los  algoritmos  voraces  siempre  tienen  complejidad  exponencial  y  Divide  y  Vencerás
polinómica.
c)  Divide  y  Vencerás  solo  sirve  para  problemas  de  optimización  y  los  voraces  solo  para
ordenación.
d)  Los  algoritmos  voraces  requieren  combinar  múltiples  subsoluciones  parciales  al  finalizar  la
recursión.

Problema 1 - Máximo común divisor - Algoritmo de Euclides

El  algoritmo  de  Euclides  calcula  el  máximo  común  divisor  (MCD)  de  dos  números  enteros  no
negativos. Este es el algoritmo:

Por ejemplo, el máximo común divisor de 30 y 54 es 6.

a)  Identifica  los  elementos  del  esquema.  Especialmente:  cuál  es  el  caso  base,  cómo  se

realiza la división del problema y cómo se combinan las soluciones parciales.

b)  Implementa la función recursiva para resolver el problema.
c)  Implementa una versión iterativa para resolver este problema.

Problema 2 - Máximo y mínimo

Dado un vector desordenado A de n números enteros, implementa una función basada en Divide y
Vencerás que devuelva simultáneamente el valor máximo y el valor mínimo del vector.

a)  Identifica  los  elementos  del  esquema.  Especialmente:  cuál  es  el  caso  base,  cómo  se

realiza la división del problema y cómo se combinan las soluciones parciales.
b)  Implementa la función recursiva para resolver el problema. La cabecera podría ser:

void maxMin (TVector A, int izq, int der, int &max, int &min)

c)  Plantea  la  ecuación  de  recurrencia del número de comparaciones realizadas y calcula su
orden  de  complejidad.  Compara  con  el  algoritmo  clásico  que  hace  un  procesamiento
secuencial del vector.

VPL: Ordenar un vector por divide y vencerás

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Objetivo: Implementar un algoritmo de ordenación eficiente para ordenar un vector de enteros en
orden ascendente con un algoritmo que use el esquema de divide y vencerás (Merge Sort o Quick
Sort).

En  la  entrada  se  leerá,  primero,  un  entero positivo n con el número de elementos que se tienen
que ordenar. A continuación se leerán n enteros.

Entrada:
6
5 2 3 1 6 4

Salida:
1 2 3 4 5 6

Restricciones:
1 ≤ n ≤ 5 · 104
-5 · 104 ≤ numeros[i] ≤ 5 · 104


