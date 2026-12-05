Análisis y diseño de algoritmos

Sesión 03

Contenidos que se trabajarán en la sesión

-  Análisis de la complejidad de algoritmos iterativos
-  Análisis de la complejidad de algoritmos recursivos

Test 1

Considera el siguiente algoritmo:
constantes

infinito = 9999999

función MinMax (sal min: entero, sal max: entero) : nada
variables

x: entero

inicio

min ← infinito
max ← 0
si leerNumero(x) entonces

// esta función devuelve falso cuando x es 0 (marca de
// fin de secuencia); x es el valor leído
min ← x
max ← x
mientras leerNumero(x) hacer

si x < min entonces
min ← x

si no

si max < x entonces
max ← x

finsi

finsi
finmientras

finsi

fin

Consideremos  como  medida  significativa  el  número  de  comparaciones  con  respecto  a  las
variables min y max. Sea n el número de elementos de la secuencia (sin contar la marca de fin 0).
Puedes suponer que todos los elementos de la secuencia son distintos.

Entonces, el caso mejor se obtiene:

a) cuando n es 0 o 1, que hay 0 comparaciones.
b) cuando los datos vienen ordenados ascendentemente, que hay n-1 comparaciones.
c) cuando los datos vienen ordenados ascendentemente, que hay 2(n-1) comparaciones.
d) cuando los datos vienen dispuestos en orden descendente, que hay n-1 comparaciones.
los  datos  vienen  dispuestos  en  orden  descendente,  que  hay  2(n-1)
e)  cuando
comparaciones.

Test 2

Sea  A un vector ordenado. El algoritmo de búsqueda binaria puede plantearse de varias formas,
en las que varía la condición de finalización. Una de ellas es la siguiente:

función busqueda (ent A: vector, ent iz: entero, ent de: entero,

  ent x: dato): boolean

variable

mitad : entero

inicio

si (iz > de) OR (a[iz] > x) OR (a[de]<x) entonces

devolver false

si no

mitad ← (iz + de) / 2
si (a[mitad]==x) entonces
devolver true

si no

devolver busqueda(A, iz, mitad-1, x) OR

    busqueda(A, mitad+1, de, x)

finsi

finsi

fin

Entonces, el caso general de su ecuación de recurrencia es:

a) 2*T(n-1) + 1
b) 2*T(n/2) +1
c) 2*T(n/2) + n + 1
d) 2*T(n-1) + n + 1
e) ninguna de las anteriores

Test 3

Dada la siguiente función recursiva:

constante

m = .... (m > 1)

función recursivo (ent n: entero) : entero
variables

suma, i : entero

inicio

si n <=1 entonces

devolver 1

si no

suma ← 0
para i de 1 a m hacer
suma ← suma + i

finpara
para i de 1 a m hacer

suma ← suma + recursivo (n-1)

finpara
devolver suma

finsi

fin

El caso general de su ecuación de recurrencia es:

a) T(n) = n * T(n-1) + 1
b) T(n) = m * T(n-1) + 1
c) T(n) = m + T(n-1) + 1
d) T(n) = 2 * m + T(n-1) + 1
e) T(n) = 2 * m + m * T(n-1) + 1

Test 4

Resolviendo  la  ecuación  de  recurrencia  del  algoritmo  del  ejercicio  anterior,  se  obtiene  que  su
función de coste más ajustada:
a) Pertenece a O (n * m)
b) Pertenece a O (n * log m )
c) Pertenece a O (n2)
d) Pertenece a O (nn)
e) Pertenece a O (mn)

Test 5

Dada la función siguiente:

función F (ent n: entero) : entero
variables

x, i: entero

inicio

si (n <= 1) entonces
devolver 1

si no

para i de 1 a n hacer

x ← 1
mientras x < n hacer

x ← x*2

finmientras

finpara
devolver F(n/2) + F(n/2)

finsi

fin

Entonces, el caso general de su ecuación de recurrencia es:

a) 2*T(n-1) + 1
b) 2*T(n/2) +1
c) 2*T(n/2) +n*logn
d) 2*T(n-1) + n
e) 2*T(n/2)

Test 6

Resolviendo  la  ecuación  de  recurrencia  del  algoritmo  del  ejercicio  anterior  se  obtiene  que  su
función de coste  más ajustada es:

a) O(2n)
b) O(n)
c) O(log n)
d) O(n * log2n)
e) O(n2)

Ejercicio 1

Supongamos la siguiente especificación de una función que calcula el valor be:

{Q} ≡ {b ≥ 0, e > 0}
función elevar (ent b: entero, ent e: entero) : entero
{R} ≡  {el resultado es be}

Se piden tres algoritmos distintos para resolver este problema.
Los algoritmos de los dos primeros apartados (a y b) se deben basar en la siguiente relación:

be = b * be-1 si e > 1

a)  Escribir una versión iterativa del algoritmo y hacer un estudio de su eficiencia temporal.
b)  Escribir  una  versión  recursiva  del  algoritmo  y  hacer un estudio de su eficiencia temporal.

Compara ambas versiones.

También se puede usar como base la siguiente relación para escribir una versión más eficiente del
algoritmo (si e  > 1):

Si e es par, be = be/2 * be/2
Si e es impar, be = be/2 * be/2 * b

c)  Escribir una versión (iterativa o recursiva) del algoritmo que utilice esta relación y estudiar

cómo mejora su eficiencia temporal con respecto a la versión inicial correspondiente.

(En  los  estudios  pedidos  pueden  hacerse  las  suposiciones  necesarias  para  que,  sin  perder
generalidad,  los cálculos sean más fáciles. Se deben aplicar todas las técnicas que se conozcan
para  medir  la  complejidad  de  un  algoritmo.  No  es  necesario  contar  el  número  de  operaciones
elementales;  basta  con  hacer  el  análisis  en  base  a  las  operaciones  significativas  que  se
consideren.)

VPL: Función torre

Resuelve el siguiente problema en C/C++ en el VPL que encontrarás en el aula virtual, dentro de
esta  sesión.  Después,  responde  a  las  preguntas  sobre  la  complejidad  de  la  función  que  hayas
escrito para resolver el problema. No tengas en cuenta la lectura de los datos ni la escritura de los
resultados.

Dados un entero a y un entero no negativo n, necesitamos una función torre que calcule
no es a cuadrado elevado a n).

𝑛
)
(2
 (que

𝑎

La especificación de la función es:
{Q} ≡ {n ≥ 0}
función torre (ent a: entero, ent n: entero) : entero

{R} ≡  {el resultado es

𝑎

𝑛
)
(2
}

En  la  implementación  solo  se  deben  usar,  como  operaciones  aritméticas,  sumas,  restas  y
multiplicaciones. Y solo pueden realizarse, como máximo, n multiplicaciones.

Se debe tener en cuenta la siguiente relación:

𝑛
)
(2
 =

𝑎

𝑎

(2 * 2

𝑛−1
)
 =

𝑎

(2

𝑛−1
)
 *

𝑎

𝑛−1
)

(2

a) Resolver el problema en el VPL de la sesión, teniendo en cuenta las restricciones anteriores.
b) Realizar el análisis de la complejidad de la función desarrollada.

En el VPL, los valores de entrada serán a y n, y se escribirá como resultado
Hay que utilizar como tipo del resultado long long int, y probarlo con valores de a y n muy bajos
porque el valor resultante crece muy rápido.

𝑎

𝑛
)
(2
.

Entrada:
3
3
Salida:
6561

Entrada:
3
5
Salida:
1853020188851841

VPL (adicional): Raíz entera

Resuelve el siguiente problema en C/C++ en el VPL que encontrarás en el aula virtual, dentro de
esta  sesión.  Después,  responde  a  las  preguntas  sobre  la  complejidad  de  la  función  que  hayas
escrito para resolver el problema. No tengas en cuenta la lectura de los datos ni la escritura de los
resultados.

Dado  un  entero  no  negativo  n,  queremos  implementar  una  función  recursiva  que calcule la raíz
entera de n basándonos en el algoritmo de búsqueda binaria.

Por ejemplo: la raíz entera de 16 es 4; la raíz entera de 15 es 3; la raíz entera de 0 es 0.

La especificación de la función es:
{Q} ≡ {n ≥ 0}
función raizEntera (ent n: entero) : entero
{R} ≡  {el resultado es el mayor entero r tal que r2 ≤ n}

Una  forma  de  resolverlo  es  mediante  una  búsqueda  binaria.  Partimos  del  intervalo  entre  0  y  n,
ambos  incluidos.  Probamos  a  elevar  al  cuadrado  el  entero  que  está  en  la  mitad  del  intervalo.
Según ese cuadrado sea mayor o menor que n, nos quedamos con una mitad del intervalo o con
la otra. Se repite el proceso hasta que el cuadrado sea igual a n o nos quedemos sin intervalo que
revisar.

En el VPL, el valor de entrada será n, y se escribirá como resultado la raíz entera de n.
Podemos suponer que el tipo int es suficiente para todas las variables enteras utilizadas.

Entrada:
16
Salida:
4

Entrada:
15
Salida:
3

a) Resolver el problema en el VPL de la sesión, teniendo en cuenta las restricciones anteriores.
b) Realizar el análisis de la complejidad de la función desarrollada.
c) Revisa la siguiente solución iterativa de esa misma función. Analiza su complejidad y compárala
con la versión recursiva que has programado.

int raizEntera(int n) {
    int i = 0;
    while (i * i <= n) {
        i++;
    }
    return i - 1;
}


