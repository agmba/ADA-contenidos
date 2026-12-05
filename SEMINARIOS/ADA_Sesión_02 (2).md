Análisis y diseño de algoritmos

Sesión 02

Contenidos que se trabajarán en la sesión

-  Análisis de la complejidad de algoritmos de búsqueda lineal y binaria
-  Análisis de la complejidad de algoritmos de ordenación

Test 1

Considera la función siguiente, aplicada al vector L donde todos los elementos son distintos. (N es
una constante con el tamaño del vector.)
int maximo (int L[N]) {
    int i, max;
    max = L[0];
    for (i=1; i<N; i++)
        if (max < L[i])
           max = L[i];
    return  max;
}

Consideremos  como  medida  significativa  las  asignaciones  a  max.  Entonces,  el  número  de
asignaciones para los casos mejor y peor son, respectivamente:

a)  1  cuando  los  elementos  están  ordenados  ascendentemente  y  N  cuando  los  elementos

están en orden inverso.

b)  1  cuando  el  mayor  elemento  está  en  la  posición  inicial  y  N  cuando  los  elementos  están

ordenados ascendentemente.

c)  siempre tiene un coste lineal, independiente del orden inicial, pues todos los elementos son

distintos por hipótesis y se realiza un número fijo de iteraciones.

d)  depende siempre del valor de N; estén como estén dispuestos los datos, si N=1 se obtiene

el mejor caso, y el peor con el mayor número de N.

Test 2

Como medida significativa ideal en cualquier algoritmo de búsqueda tomarías:

a)   El número de comparaciones totales.
b)   El número de comparaciones con respecto a elementos del vector.
c)   El número de operaciones aritméticas.
d)   El número de asignaciones.
e)   El número de movimientos.

Test 3

Considera la función siguiente, que es un algoritmo típico de búsqueda.

     función pertenece (ent L: vector de N enteros, ent x: entero): entero

variables i, aux:entero;
inicio

aux ← -1
para  i de 0 a N-1 hacer

si L[i]==x entonces

aux ← i

finsi

finpara
retorna aux

fin

Supongamos  que  x  está  en  el  vector  y  que  todos  los  elementos  son  distintos.  En  ese  caso,  el
número de asignaciones a la variable aux dentro del bucle para es:

a)   (n+1)/2
b)   n/2
c)   (3/2) n
d)   1
e)   n

Test 4

Sea  a  un  vector  de  n  elementos  y  supongamos  que  todos  los  elementos  de  a  son  distintos.
Considera el siguiente algoritmo:

función ordena (ent/sal a:vector): nada
  variables

i,j,temp: entero

  inicio

    para i de 0 a n-2 hacer

   para j de n-1 a i+1 incr –1 hacer

          si a[j-1] > a[j] entonces

         temp ← a[j]
         a[j] ← a[j-1]
         a[j-1] ← temp

finsi
        finpara
    finpara
   finfunción

Si  consideramos  como  medida  significativa  el  número  de  movimientos  de  elementos  del
vector, entonces la complejidad del algoritmo es :

a)  Θ(n)
b)  Θ(n2)
c)  Ω(n) y Ο(n2)
d)  0 movimientos en el mejor caso y Ο(n2)

Test 5

Sea A un vector de n elementos y supongamos que todos los elementos de A son distintos.
Considera el siguiente algoritmo:

función Ordena (ent/sal a:vector): nada
   variables

i,j,k, x: entero

   inicio

para  i de 0 a n-2 hacer

k ← i

(1)      x ← a[i]

para  j de i+1 a n-1 hacer

(2)        si a[j] < x entonces

          k ← j
(3)           x ← a[j]
   finsi
   finpara
(4)      a[k] ← a[i]
(5)     a[i] ← x

finpara

finfunción

Nos interesa medir cuántas veces se ejecuta la instrucción 3.
Entonces, el caso mejor se obtiene cuando:
a)   cuando los datos vienen ordenados ascendentemente, que se ejecuta exactamente n veces
b)   cuando los datos vienen ordenados ascendentemente, que se ejecuta exactamente n-i veces
c)   cuando los datos vienen dispuestos en orden inverso, que se ejecuta exactamente n veces
d)   cuando los datos vienen dispuestos en orden inverso, que se ejecuta exactamente n-i veces
e)   ninguna de las anteriores

Test 6

Considera el algoritmo descrito en el ejercicio anterior. Si consideramos como medida significativa
el número de comparaciones con respecto a los elementos del vector (instrucción 2), entonces la
complejidad del algoritmo es:
a)  Θ(n)
b)  Θ(n2)
c)  Ω(n) y Ο(n2)
d)  Ω(1) y Ο(n2)

Test 7

Considera el algoritmo descrito en el ejercicio anterior. Si consideremos como medida significativa
el número de movimientos de los elementos del vector (asignaciones donde intervienen elementos
del vector), entonces el número de movimientos medios es:

VPL: Suma de dos números

Resuelve el siguiente problema en C/C++ en el VPL que encontrarás en el aula virtual, dentro de
esta  sesión.  Después,  responde  a  las  preguntas  sobre  la  complejidad  de  la  función  que  hayas
escrito para resolver el problema. No tengas en cuenta la lectura de los datos ni la escritura de los
resultados.

Encontrar dos números distintos en un vector cuya suma sea igual al valor objetivo y devolver sus
posiciones (índices).
Dada una serie de números enteros y un valor objetivo entero, hay que encontrar dos números en
esa serie cuya suma sea exactamente igual al valor objetivo.
Se deben devolver las posiciones más bajas de los dos números que cumplan esa condición, en
orden creciente. (La primera posición es la 0.) Si no existe ningún par que sumen el valor objetivo,
debe devolver -1 -1.
Los datos de entrada serán:

●  El número de valores de la serie de enteros.
●  El valor objetivo.
●  La serie de enteros.

Entrada:
4
9
2 7 11 15

Salida:
0 1

Restricciones:

●  2 ≤ número de elementos en la entrada ≤ 104
●
●

-106 ≤ valores ≤ 106
-106 ≤ objetivo ≤ 106

a)  Identifica el tamaño del problema.
b)  ¿Qué operaciones podemos elegir como medidas significativas?
c)  ¿Qué suposiciones has hecho sobre los elementos del vector?
d)  Caracteriza el caso mejor y el caso peor.

e)  Calcula T(n) y el orden de complejidad para aquellos casos y medidas más interesantes.
f)  ¿Podríamos pedir que los datos de entrada cumplieran alguna condición para que el orden
de  complejidad  en  el  caso  peor  (considerando  todas  las  operaciones  elementales)  fuera
menor?

VPL: Anagrama válido

Resuelve el siguiente problema en C/C++ en el VPL que encontrarás en el aula virtual, dentro de
esta  sesión.  Después,  responde  a  las  preguntas  sobre  la  complejidad  de  la  función  que  hayas
escrito para resolver el problema. No tengas en cuenta la lectura de los datos ni la escritura de los
resultados.

Objetivo: Determinar si una cadena `t` es un anagrama de otra cadena `s`.
Un anagrama es una palabra o frase formada al reordenar las letras de otra. Dadas dos cadenas
de  caracteres,  `s`  y `t`, debéis escribir una función que compruebe si contienen exactamente los
mismos caracteres con las mismas frecuencias.
Pista:  Podéis  usar  un  vector  de  conteo  (suponiendo  un  conjunto  de  caracteres  limitado,  como
ASCII) o un mapa de frecuencias para comparar las ocurrencias de cada letra.
La salida será 1 si una de las cadenas es un anagrama de la otra, y 0 en cualquier otro caso.

Entrada:
anagram
nagaram

Salida:
1

Restricciones:

●  1 ≤ s.length, t.length ≤ 104
●  Las cadenas solo contienen letras minúsculas del alfabeto inglés (a, b, c, d, e, f, g, h, i, j, k,

l, m, n, o, p, q, r, s, t, u, v, w, x, y, z).

a)  Identifica el tamaño del problema.
b)  ¿Qué operaciones podemos elegir como medidas significativas?
c)  ¿Qué suposiciones has hecho sobre los elementos del vector?
d)  Caracteriza el caso mejor y el caso peor.
e)  Calcula T(n) y el orden de complejidad para aquellos casos y medidas más interesantes.
f)  ¿Se te ocurre alguna otra solución más eficiente?


