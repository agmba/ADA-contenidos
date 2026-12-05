Complejidad de
algoritmos recursivos

Contenidos
|  Introducción |               |                  | a              | la recursividad |            |                 |        |       |
| -------------- | ------------- | ---------------- | -------------- | --------------- | ---------- | --------------- | ------ | ----- |
|                | CLASIFICACIÓN |                  | DE FUNCIONES   |                 | RECURSIVAS |                 |        |       |
|                | DISEÑO        | DE FUNCIONES     |                | RECURSIVAS      |            |                 |        |       |
|                | VENTAJAS      | E INCONVENIENTES |                |                 | DE         | LA RECURSIVIDAD |        |       |
|  Cálculo      |               | de               | la complejidad |                 |            |                 |        |       |
|                |  Caso1       | Cálculo          | del            | factorial       |            |                 |        |       |
|                |  Caso2       | Búsqueda         |                | binaria         |            |                 |        |       |
|                |  Caso3       | Torres           | de             | Hanoi           |            |                 |        |       |
|                |  Caso4       | Ordenación       |                | mediante        |            | mezcla          | (merge | sort) |
Contenidos

Introducción
| Recursividad:  |     | técnica |      | con      | la  | que | un problema |        | se resuelve |     |
| -------------- | --- | ------- | ---- | -------- | --- | --- | ----------- | ------ | ----------- | --- |
| sustituyéndolo |     | por     | otro | problema |     | de  | la misma    | forma, | pero        | más |
simple.
| Ejemplo: | Definición |     |        | de factorial | para | n   | >= 0. |     |     |     |
| -------- | ---------- | --- | ------ | ------------ | ---- | --- | ----- | --- | --- | --- |
| 0! =     | 1          |     |        |              |      |     |       |     |     |     |
| n! =     | n * (n-1)! |     | si n>0 |              |      |     |       |     |     |     |
 Ciertos problemas se adaptan de manera natural a soluciones
recursivas. Cuando la propia definición del problema es recursiva.
 Es una herramienta muy potente, útil y sencilla. Un número infinito
de operaciones de cálculo pueden describirse finitamente mediante
| un programa |     | recursivo |     | finito. |     |     |     |     |     |     |
| ----------- | --- | --------- | --- | ------- | --- | --- | --- | --- | --- | --- |
Complejidad de algoritmos recursivos

CLASIFICACIÓN DE FUNCIONES RECURSIVAS
| Según |     | desde        | dónde |          | se  | haga       | la  | llamada  | recursiva:  |
| ------ | --- | ------------ | ----- | -------- | --- | ---------- | --- | -------- | ----------- |
|        |    | Recursividad |       | directa: |     | la función |     | se llama | a sí misma. |
 Recursividad indirecta: la función A llama a la función B, y ésta llama a A.
Según el número de llamadas recursivas generadas en tiempo de
ejecución:
 Función recursiva lineal o simple: se genera una única llamada interna.
 Función recursiva no lineal o múltiple: se generan dos o más llamadas
internas.
Según el punto donde se realice la llamada recursiva, las funciones
| recursivas |     | pueden |     | ser: |     |     |     |     |     |
| ---------- | --- | ------ | --- | ---- | --- | --- | --- | --- | --- |
 Final: (Tail recursion): La llamada recursiva es la última instrucción que se
|     |     | produce | dentro |     | de la | función. |     |     |     |
| --- | --- | ------- | ------ | --- | ----- | -------- | --- | --- | --- |
 No final: (Nontail recursive function): Se hace alguna operación al volver
|     |     | de la llamada |     | recursiva. |     |     |     |     |     |
| --- | --- | ------------- | --- | ---------- | --- | --- | --- | --- | --- |
Complejidad de algoritmos recursivos

Diseño de funciones recursivas
|         | El problema |         |             | original |      |           | se       | puede |         | transformar |        |     |            | en  | otro |
| -------- | ----------- | ------- | ----------- | -------- | ---- | --------- | -------- | ----- | ------- | ----------- | ------ | --- | ---------- | --- | ---- |
|          | problema    |         | similar     |          | ‘más |           | simple’. |       |         |             |        |     |            |     |      |
|         | Tenemos     |         | alguna      |          |      | manera    |          |       | directa |             |        | de  | solucionar |     |      |
|          | ‘problemas  |         | triviales’. |          |      |           |          |       |         |             |        |     |            |     |      |
| Ejemplo: |             | cálculo |             |          | del  | factorial |          |       | de      | un          | número |     | entero     |     | no   |
negativo.
| Pasos | de                | diseño: |     |     |          |     |           |      |     |     |           |     |     |     |     |
| ----- | ----------------- | ------- | --- | --- | -------- | --- | --------- | ---- | --- | --- | --------- | --- | --- | --- | --- |
|       | 1. Especificación |         |     |     |          | del | problema. |      |     |     |           |     |     |     |     |
|       | 2. Análisis       |         | por |     | casos    |     |           |      |     |     |           |     |     |     |     |
|       | 3. Resolución     |         |     |     | de cada  |     |           | caso |     |     |           |     |     |     |     |
|       | 4. Verificación   |         |     |     | o prueba |     |           | de   | que | es  | correcto. |     |     |     |     |
Diseño de funciones recursivas

Diseño de funciones recursivas
| Para |     | que un      | módulo |     | recursivo |       |     | sea | correcto      |     | debe | cumplir: |          |     |
| ---- | --- | ----------- | ------ | --- | --------- | ----- | --- | --- | ------------- | --- | ---- | -------- | -------- | --- |
|     | En  | el análisis |        |     | por       | casos |     |     | del problema: |     |      |          |          |     |
|      |     |             |        |     |           |       |     |     |               |     |      | Existe   | al menos | una |
condición de terminación. Para su resolución no es necesaria una
|     | llamada |     | recursiva. |     |     | Son |     | los | casos | triviales |     | que | se solucionan |     |
| --- | ------- | --- | ---------- | --- | --- | --- | --- | --- | ----- | --------- | --- | --- | ------------- | --- |
directamente.
|     |              | Si  | n   | = 0 ó | n = | 1, el | factorial |          | es 1. |             |     |     |              |     |
| --- | ------------ | --- | --- | ----- | --- | ----- | --------- | -------- | ----- | ----------- | --- | --- | ------------ | --- |
|    | Convergencia |     |     |       | de  | las   |           | llamadas |       | recursivas: |     |     |              |     |
|     |              |     |     |       |     |       |           |          |       |             |     |     | Cada llamada |     |
recursiva se realiza con un ‘dato más pequeño’, de forma que se
|     | llegue | a         | la  | condición |       | de  | terminación. |     |       |     |     |     |     |     |
| --- | ------ | --------- | --- | --------- | ----- | --- | ------------ | --- | ----- | --- | --- | --- | --- | --- |
|     |        | Factorial |     |           | (n) = | n * | Factorial    |     | (n-1) |     |     |     |     |     |
En la llamada, n va haciéndose más pequeño, y en algún momento
|     |              |     | llegará |     | a 0 | ó 1. |     |           |     |     |     |            |     |     |
| --- | ------------ | --- | ------- | --- | --- | ---- | --- | --------- | --- | --- | --- | ---------- | --- | --- |
|    | Demostración |     |         |     |     | por  | el  | Principio |     |     | de  | inducción: |     |     |
Si las
llamadas recursivas funcionan bien, el módulo completo funciona
bien:.
|     |     | Factorial(0) |     |     | =   | 1   |     |     |     |     |     |     |     |     |
| --- | --- | ------------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     | Factorial(1) |     |     | =   | 1   |     |     |     |     |     |     |     |     |
Para n > 1, si suponemos correcto el cálculo del factorial de (n –1),
|     |     | Factorial |     |     | (n) = | n * | Factorial |     | (n-1) |     |     |     |     |     |
| --- | --- | --------- | --- | --- | ----- | --- | --------- | --- | ----- | --- | --- | --- | --- | --- |
Diseño de funciones recursivas

Ventajas e inconvenientes de la recursividad.
Solución de problemas de manera natural, sencilla, comprensible
y elegante.
Facilidad para comprobar y verificar que la solución es correcta.
Inducción matemática.
 En general, las soluciones recursivas son menos eficientes en
tiempo y espacio que las versiones iterativas, debido a las llamadas a
subprogramas, la creación de variables dinámicamente en la pila, la
duplicación de variables, etc.
 Algunas soluciones recursivas repiten cálculos innecesariamente.
Diseño de funciones recursivas

Ejemplos:
void pasarbinario (int N){
int fib (int n) {
if (N < 2) {
if (n <= 2)
cout << N;
return(1);
}
else
else {
return( fib(n-1)+fib(n-2) );
pasarbinario(N/2);
}
cout << N%2;
}
Cálculos repetidos
}
Diseño de funciones recursivas

Ventajas e inconvenientes de la recursividad.
 En general, cualquier función recursiva se puede transformar
en una función iterativa.
SoVluecniótanja d dee p lrao bfulenmciaósn ditee rmatainvae:r am náast uerfaicl,i esnetnec eilnla t,i empo y
ecsopmapcrioen. sible y elegante.
FacDielisdvaedn ptaajraa dceo mlap fruonbcaiór ny ivteerraiftiicvaar: qeune a llag usnoolusc cióans oess, cmourrye cta.
cInodmupclcicióand am; aatdeemmáátisc,a s.uelen necesitarse estructuras de datos
auxiliares
 En general, las soluciones recursivas son más ineficientes
en Stiie lma peofi cyi eenscpiaac eios uqnu ep laarsá mveertsroio cnreísti citoe,r ya tliav afus,n dceióbnid soe av ala as
llamejaedcausta ar fsruebcpureongterammeanste, ,l ac ocnrevaiecnióen e dsec rvibairri aubnleas s olución
diniátemraictiavma.ente en la pila, la duplicación de variables, etc.
 Algunas soluciones recursivas repiten cálculos
 La recursividad se puede simular con el uso de pilas para
innecesariamente.
transformar un programa recursivo en iterativo. Las pilas se
usan para almacenar los valores de los parámetros del
subprograma, los valores de las variables locales, y los
resultados de la función.
Diseño de funciones recursivas

Cálculo de la complejidad
• En un algoritmo recursivo, la función T(n) que establece
su tiempo de ejecución viene dada por una ecuación de
recurrencia, E(n) donde en la expresión aparece la propia
función T.
• T(n) = E(n), y en E(n) aparece la propia función T.
• Para resolver ese tipo de ecuaciones hay que encontrar una
expresión no recursiva de T.
int Fact (int n) {
c , si n1
if (n <= 1) 1
T (n) 

return(1); fact
T(n1)c , sin1

else 2
return( n * Fact(n-1));
}
Cálculo de la complejidad

Cálculo de la complejidad
int Fact (int n) {
c , si n 1
if (n <= 1)
1
T (n) 

return(1); fact
T(n 1)  c , si n 1

2
else
return( n * Fact(n-1));
}
 c1: tiempo de ejecución del caso trivial n <=1.
 Si n>1, el tiempo requerido por Fact puede dividirse en dos partes:
 T(n-1): La llamada recursiva a Fact con n-1.
 c2: El tiempo de evaluar la condición (n>1) y combinar
soluciones.
 Calcularemos una cota superior del tiempo de ejecución T(n) en el
caso peor, aunque se podrían calcular cotas del caso mejor y del caso
medio.
Cálculo de la complejidad

Resolver las ecuaciones de recurrencia
Para resolver las ecuaciones de recurrencia, se pueden
emplear tres métodos:
1. Suponer una solución f(n), y usar la recurrencia para
demostrar que T(n) = f(n). La prueba se hace generalmente
por inducción sobre n.
2. Usar soluciones generales para ciertas ecuaciones de
recurrencia conocidas: aplicación de los teoremas
maestros (obtenemos la función de coste, no el valor
exacto de T(n))
3. Sustituir las recurrencias por su igualdad hasta llegar a
cierta T(n ) que sea conocida.
0
Resolveremos los ejercicios mediante sustitución y lo
comprobaremos aplicando los teoremas maestros
Calcularemos una cota superior del caso peor (O(f(n))
Cálculo de la complejidad

Aplicación de los teoremas maestros
Teorema maestro 1: disminución del tamaño del problema
por sustracción
Sea T(n) el coste en el caso peor de un algoritmo que
satisface la siguiente ecuación de recurrencia:
donde c0 es el coste del caso base, a≥1 es el número de llamadas recursivas, b
≥ 1 es una constante que indica la disminución del tamaño del problema en
cada llamada recursiva y c nk es el coste de las operaciones adicionales de
preparación y combinación de los resultados.
Entonces:
Cálculo de la complejidad

Aplicación de los teoremas maestros
Ejemplo: factorial
int factorial (int n) {
if (n <=1)
return (1);
else
return(n*factorial(n-1));
}
c , si n  1
1
T (n) 

fact
T (n 1)  c , si n  1

2
Aplicando el teorema anterior: a=1, b=1, coste constante de
combinar los resultados: T(n) es O(n)
Cálculo de la complejidad

Aplicación de los teoremas maestros
Teorema maestro 2: disminución del tamaño del problema
por división
Sea T(n) el coste en el caso peor de un algoritmo que
satisface la siguiente ecuación de recurrencia:
donde c es el coste del caso base, a≥1 es el número de llamadas
0
recursivas, b ≥ 2 es una constante que indica el factor de división del
tamaño del problema en cada llamada recursiva y c nk es el coste de
las operaciones adicionales de preparación y combinación de los res
Entonces:
Cálculo de la complejidad

Aplicación de los teoremas maestros
Ejemplo: búsqueda binaria
boolean Búsqueda (Vector A, int iz, int de, TipoElemento x) {
int mitad;
if (iz > de) return (False);
else {
mitad = (iz + de) / 2;
if (A[mitad] == x)
return(True);
else if (A[mitad] > x)
return (Búsqueda(A, iz, mitad-1, x));
else return (Búsqueda(A, mitad+1,de,x));
}
a=1, b=2, coste constante de la
}
combinación de los resultados
c , si n1
(k=0)
1
T (n) 

BúsqBin
T(n/2)c , sin1 Por tanto, 1 = 20

2
T(n) es O(log n)
Cálculo de la complejidad

Cálculo de la complejidad por sustitución
Pasos:
- Plantear la ecuación de recurrencia
- Realizar varias sustituciones
- Plantear el término general
- Determinar el orden de complejidad
- Vamos a ver varios casos distintos y a verificar con los
teoremas maestros
Cálculo de la complejidad

1er caso de estudio
int Recursiva1 (int n) {
if (n <= 1)
return (1);
else
return(2 * Recursiva1(n-1));
}
El algoritmo que calcula el factorial se ajusta a este
esquema.
c , si n  1
1
T (n) 

fact
T (n 1)  c , si n  1

2
1º caso.

1er Caso. Ejemplo del factorial:
c , si n  1
1
T (n) 

fact
T (n 1)  c , si n  1

2
• T(n) = T(n-1) + c2
• = (T(n-2) + c2) + c2= T(n-2) + 2*c2 =
• = (T(n-3) + c2) + 2*c2 = T(n-3) + 3*c2 =
• . . .
• = T(n-k) + k *c2
Cuando k = n–1, tenemos que
T(n) = T(1) + c2*(n-1), y es O(n).
1º caso

2º caso de estudio
int Recursiva2 (int n) {
1, si n1
if (n <= 1)
T(n) 

return (1);
T(n/2)1, sin1

else
return (2 * Recursiva2(n /2));
}
| T(n) |         | = T(n/2) | +   | 1 = |     |     |
| ---- | ------- | -------- | --- | --- | --- | --- |
| =    | T(n/22) | +        | 2=  |     |     |     |
. . . .
| =   | T(n/2k) | +   | k   |     |     |     |
| --- | ------- | --- | --- | --- | --- | --- |
Como la ecuación n/2k = 1 se resuelve para k = log n, tenemos
2
que
| T(n) | =   | T(1)      | + log | n = | 1 + log | n,  |
| ---- | --- | --------- | ----- | --- | ------- | --- |
|      |     |           | 2     |     |         | 2   |
|      | y   | por tanto | T(n)  | es  | O(log   | n). |
2º caso.

Ejemplo Búsqueda Binaria:
boolean Búsqueda (Vector A, int iz, int de,
TipoElemento x)
{
int mitad;
¿Cuál es la ecuación
if (iz > de) return (False);
de recurrencia?
else {
mitad = (iz + de) / 2;
if (A[mitad] == x)
return(True);
else if (A[mitad] > x)
return (Búsqueda(A, iz, mitad-1, x));
else return (Búsqueda(A, mitad+1,de,x));
}
}
c , si n1
1
T (n)  T(n) € O(log n)

BúsqBin
T(n/2)c , sin1

2
Cálculo de la complejidad

Ejemplo Búsqueda Binaria:
boolean Búsqueda (Vector A, int iz, int de, TipoElemento x)
{
int mitad;
if ((A[iz]>x) || (A[de]<x) || (iz > de)) return (False);
else {
mitad = (iz + de) / 2;
if (A[mitad] == x) return(True);
else
return ( Búsqueda(A, iz, mitad-1, x) || Búsqueda(A, mitad+1,de,x));
}
}
 c , si n1
1
T (n) 
¿Cuál es la ecuación 
BúsqBin
2·T(n/2)c , sin 1
de recurrencia? 
2
Caso 3.
¿Con qué caso de los estudiados
se corresponde?
T(n) € O(log n)
Cálculo de la complejidad

Proceso de Inmersión
Realmente, la función de búsqueda binaria no tiene por qué tener
los parámetros Iz y De. La función original sería:
boolean Buscar ( Vector A, TipoElemento x) {
return(Búsqueda(A, 0, N-1, x));
}
Aquí se dice que la función Búsqueda está sumergida en Buscar, o
que hemos aplicado una inmersión de Búsqueda en Buscar.
Se definen inmersiones para que, con los nuevos parámetros, se
pueda hacer el diseño recursivo de la función inmersora (la
función más general, Búsqueda).
Cálculo de la complejidad

3er caso de estudio
int Recursiva3 (int n) { 1, si n  1
T (n) 

if (n <= 1)
2T (n 1) 1, si n  1

return(1);
else
return(Recursiva3(n-1)+ Recursiva3(n-1));
}
T(n) = 2*T(n-1) + 1 =
= 2*(2*T(n-2) + 1) + 1 = 22*T(n-2) + (22-1) =
. . . .
= 2k*T(n-k) + (2k-1)
Cuando k = n-1, T(n) = 2n-1*T(1) + 2n-1-1 ,
y por tanto T(n) es O(2n).
3er caso.

Diseña un algoritmo que resuelva el siguiente
problema:
 En el gran templo de Benarés, bajo la cúpula que señala el centro del
mundo, reposa una gran bandeja de cobre sobre la cual están colocadas
tres agujas de diamante. Se cuenta que tras la creación del universo, Dios
mandó colocar en una de las agujas sesenta y cuatro discos de oro puro,
ordenados por tamaños; desde el mayor que reposa en la bandeja, hasta
el más pequeño, en lo alto de la aguja. Se llama la torre de Brahma.
 Incansablemente día tras día los sacerdotes del templo se dedican a sus
meditaciones y buena parte de ellas se centran en el próximo movimiento
a realizar con los discos de la bandeja, haciéndoles pasar de una aguja a
| otra de | acuerdo | con       | las leyes | de         | Brahma: |       |
| ------- | ------- | --------- | --------- | ---------- | ------- | ----- |
|         |  Sólo  | se moverá |           | un disco   | cada    | vez.  |
|         | De una  | aguja     | a otra.   |            |         |       |
|         |  Nunca | un        | disco     | descansará |         | sobre |
|         | otro de | menor     | tamaño.   |            |         |       |
3er caso.

Ejemplo: Torres de Hanoi
| Módulo | Hanoi          | (ent: N | es entero, | I, F, A es  | caracter)  |     |
| ------ | -------------- | ------- | ---------- | ----------- | ---------- | --- |
| Si     | N = 1 entonces |         |            |             |            |     |
|        | escribir       | (“Mueve | disco      | de: “ I “ a | “ F “ .”); |     |
Sino
Hipótesis de inducción:
|       | Hanoi | ( N-1,     | I, A, F ); |     |     |                            |
| ----- | ----- | ---------- | ---------- | --- | --- | -------------------------- |
|       | Hanoi | ( 1, I, F, | A);        |     |     | Si N=2, I = “Inic”, F=     |
|       | Hanoi | ( N-1, A,  | F, I);     |     |     | “Final” y A = “Auxil”  la  |
| Finsi |       |            |            |     |     | traza sería:               |
Finmódulo
Hanoi ( 1, I, A, F);
Hanoi ( 1, I, F, A);
Hanoi ( 1, A, F, I);
En el caso trivial (N = 1) funciona.
Si N=2 funciona también.
“Mueve disco de: Inic  a Auxil .”;
“Mueve disco de: Inic a Final .”;
Luego para cualquier valor de N,
“Mueve disco de: Auxil a Final .”;
funcionará de forma correcta para N-1,
cuando N>1
3er caso.

Ejemplo Torres de Hanoi:
| Módulo | Hanoi    | (ent:    | N es entero, |     | I, F, | A es  | caracter) |     |
| ------ | -------- | -------- | ------------ | --- | ----- | ----- | --------- | --- |
| Si     | N = 1    | entonces |              |     |       |       |           |     |
|        | escribir | (“Mueve  | disco        | de: | “ I “ | a “ F | “ .”);    |     |
Sino
¿Cuál es la ecuación
|     | Hanoi | ( N-1, | I, A, F | );  |     |     |     |     |
| --- | ----- | ------ | ------- | --- | --- | --- | --- | --- |
de recurrencia?
|     | Hanoi | ( 1, I, | F, A);    |     |     |     |     |     |
| --- | ----- | ------- | --------- | --- | --- | --- | --- | --- |
|     | Hanoi | ( N-1,  | A, F, I); |     |     |     |     |     |
Finsi
Finmódulo
|     |     | c   | ,   |     |     | si n1 |     |     |
| --- | --- | --- | --- | --- | --- | ------ | --- | --- |

1
| T   | (n) |    |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

T(n) € O(2 n )
Hanoi
|     |     | 2·T(n1)c |     |     | ,   | sin | 1  |     |
| --- | --- | ---------- | --- | --- | --- | --- | --- | --- |

2
|     |      | 18.446.744 |     | .073.709.5 |     | 51.616 |     |     |
| --- | ---- | ---------- | --- | ---------- | --- | ------ | --- | --- |
|     | 2 64 |           |     |            |     |        |     |     |
365
|     |   5.053.902. |     | 485.9478.2 |     | 23,60 |     |     |     |
| --- | ------------- | --- | ---------- | --- | ----- | --- | --- | --- |
3er caso.

4º caso de estudio
int Recursiva4 (int n, int x) {
| int i; |     |     |     |     | 1,  | si n |  1 |
| ------ | --- | --- | --- | --- | --- | ---- | --- |

¿Cuál es la ecuación
| if (n <= 1)   |     |     | T(n) |    |     |     |     |
| ------------- | --- | --- | ---- | --- | --- | --- | --- |

return (1);
|     |     |     |     | deT r(encur1r)encnia?1, |     | si  | n  1 |
| --- | --- | --- | --- | -------------------------- | --- | --- | ----- |

else {
for (i=1;i<=n;i++) {
| x = x + 1;  |     | }   |     |     |     |     |     |
| ----------- | --- | --- | --- | --- | --- | --- | --- |
return( Recursiva4(n-1, x));
}
T(n) = T(n-1) + n+1  = (T(n-2) + (n-1)) + n+2  =
| = ((T(n-3)+(n-2))+(n-1)+n +3 =  |     |     |     | . . . .  |     |     |     |
| ------------------------------- | --- | --- | --- | -------- | --- | --- | --- |
k 1

| T (n) |  T (n |  k)  | (n  i) |  k |     |     |     |
| ----- | ------ | ------ | ------- | --- | --- | --- | --- |
i0
Si k = n-1,
T(n) = T(1) + ... 1 + (  ) =   = 1 + n (n-2) – (n+2)(n-1)/2+n-1.
Por tanto, T(n) es O(n2).
4º caso.

Ordenación por Mezcla:
void Mezclar(vector A, indice iz, de,
mitad) {
vector B; indice k, j, i, h;
void Ordena(vector A, iz, de) {
j = mitad+1; h = iz; i = iz;
indice mitad;
while ((h <= mitad) && (j <= de)) {
if (iz < de) {
if (A[h] <= A[j]) {
mitad = (iz + de) / 2;
B[i] = A[h]; h = h + 1; }
ordena(A, iz, mitad);
else {
ordena(A, mitad+1, de);
B[i] = A[j]; j = j + 1;}
mezclar(A, iz, de, mitad);
i = i + 1;
}
}
}
if (h > mitad)
void MergeSort (vector A, indice n)
for (k = j; k<=de; k++) {
{
B[i] = A[k]; i = i + 1; }
Ordena(A, 0, n-1)
else for (k = h; k <= mitad; k++) {
}
B[i] = A[k]; i = i + 1 ; }
for (k = iz; k<= de; k++)
A[k] = B[k];
}
Cálculo de la complejidad

Ordenación por Mezcla:
void Mezclar(vector A, indice iz, de,
mitad) {
vector B; indice k, j, i, h;
j = mitad+1; h = iz; i = iz;
¿Cuál es la función de
while ((h <= mitad) && (j <= de)) {
coste de Mezclar ?
if (A[h] <= A[j]) {
B[i] = A[h]; h = h + 1; }
n/2
else { T (N) € O(N)
mezclar
B[i] = A[j]; j = j + 1;}
i = i + 1;
}
if (h > mitad)
n/2 for (k = j; k<=de; k++) {
B[i] = A[k]; i = i + 1; }
else for (k = h; k <= mitad; k++) {
n B[i] = A[k]; i = i + 1 ; }
for (k = iz; k<= de; k++)
A[k] = B[k];
}
Cálculo de la complejidad

Ordenación por Mezcla:
void Ordena(vector A, iz, de) {
Este método utiliza un esquema algorítmico de
indice mitad; “Divide y Vencerás” para la ordenación. Su estrategia
consiste en dividir el vector en 2 subvectores,
if (iz < de) {
ordenarlos mediante llamadas recursivas y finalmente
mitad = (iz + de) / 2; combinar los 2 subvectores ya ordenados
ordena(A, iz, mitad); T(n/2)
ordena(A, mitad+1, de); T(n/2) ¿Cuál es la ecuación de
mezclar(A, iz, de, mitad); recurrencia de Ordena ?
n ≈ 2n
}
}
 c , si n  1(iz  de)
1
T (n) 

T(n) = 2·T(n/2) + n Ordena
2·T(n / 2)  n, si n  1(iz  de)

= 4·T(n/4) + 2n/2 + n
= 8·T(n/8) + 4n/4 +n + n
….
T(n) = 2K T(n/2K) + K·n . Si K = log n (n/2k = 1)
T(n) = n T(1) + log n · n  T(n) € O(n log n)
Cálculo de la complejidad

QuickSort (Hoare)
void Orden (TipoVector V, int Izq, int Der)
{
int i, j;
TipoElemento Pivote, Aux;
if (Izq < Der) {
i = Izq;
j = Der;
Pivote = V[(Izq+Der)/2];
¿Coste caso medio?
do {
¿Coste caso peor?
while (V[i] < Pivote) i++;
while (V[j] > Pivote) j--;
if (i < j) {
Aux = V[i];
V[i] = V[j];
V[j] = Aux;
}
void QuickSort (TipoVector V )
} while (i < j);
{
Orden(V, Izq, j); Orden (V, 0, N-1);
Orden(V, i, Der); }
}
}

QuickSort (Hoare)
Llamada inicial a la

subrutina:
void QuickSort (TipoVector V ) {
Orden (V, 0, N-1);
} O (n ·log n)
¿Coste en el caso medio?

T(n)= 2 T(n/2) + n
O (n2)
¿Coste en el caso peor?

si el pivote está mal
seleccionado

HeapSort
Método que ordena los elementos de un vector basándose en
las operaciones del T.A.D. “montículo”. Tiene dos versiones.
Se trata de hacer un análisis comparativo del coste de ambas
versiones.
 Versión 1 basada en la función flotar:
proc flotar(V[1..N] de elemento, entero
j)
void heapsort (ent/sal dato Vector)
i =j ;
{
mientras (i != 1 ) hacer
for (i=2; i =< n; i++)
si (V[i] < V[i div 2] entonces
flotar (dato, i);
aux = V[i div 2];
}
V[i div 2] = V[i];
T (n)= Σ(log i)= n·logn-n/2 V[i] = aux;
hepsort
T (i) Є O(log i)
T (n) Є O(n·log n) finsi flotar
hepsort
i = i div 2;
finmientras
finproc

HeapSort
proc hundir(V[1..N] de elemento, entero j,
n)
i =j ;  fin = falso;
|     |  V. 2 basada en la función  |     |     |     |          |                                |
| --- | ---------------------------- | --- | --- | --- | -------- | ------------------------------ |
|     | hundir:                      |     |     |     | mientras | (2 * i =< n) and (!fin ) hacer |
m = 2 * i;
| void heapsort |     | (ent/sal dato Vector) |     |     |     |     |
| ------------- | --- | --------------------- | --- | --- | --- | --- |
{
si (2 * i +1 =< n) entonces
for (i= (n div 2); i != 1; i--)
|     |     |     |     |     | si (V[2 * i +1] < V[2 * i ]) entonces |     |
| --- | --- | --- | --- | --- | ------------------------------------- | --- |
hundir (dato, i, n);
m = 2 * i + 1 ;
}
finsi
finsi
logn
| T   | (n)  | (  | j 1)2logn | j O(n) |     |     |
| --- | ----- | --- | ----------- | ------- | --- | --- |
si V[m] < V[i] entonces
hundir
j2
aux = V[m]; V[m] = V[i];
V[i] = aux;
n
|    |       |            |     |     | sino fin = cierto; |     |
| --- | ----- | ---------- | --- | --- | ------------------ | --- |
|     | i2i  | (n 1)2n1 |  2 |     |                    |     |
finsi
i1
T (i) Є O(log j)
hundir
i = m;
finmientras
finproc

Fibonacci 1:
Estudio de complejidad algorítmica de Fibonacci:
Referencia:  A gentle introduction to algorithm complexity for CS1 with nine variations on a theme by
Fibonacci
Óscar Martín-Sánchez, Cristobal Pareja-Flores
SIGCSE bulletin Vol. 27 No. 2 June 1995
fib(1) = fib(2) = 1
| fib(n) = fib(n-1) + fib(n-2)  si n  |       |            |     |     | 3   |
| ------------------------------------ | ----- | ---------- | --- | --- | --- |
| Primera                              |       | variación: |     |     |     |
| int                                  | fib   | (int n)    | {   |     |     |
| if                                   | (n <= | 2)         |     |     |     |
return(1);
else
|     | return( |     | fib(n-1)+fib(n-2) |     | );  |
| --- | ------- | --- | ----------------- | --- | --- |
}
|     |  Complejidad    |         | exponencial |        |           |
| --- | ---------------- | ------- | ----------- | ------ | --------- |
|     |  Se             | repiten | cálculos    |        |           |
|     |  Implementación |         |             | simple | y directa |
Cálculo de la complejidad

Fibonacci 2:
Segunda variación:
int fib (int n, int T[max]) {
if (T[n] == indefinido)
T[n] = fib(n-1, T) + fib(n-2, T);
return (T[n]);
}
// Inicialización: T[1] = T[2] = 1; el resto, indefinido
El número de llamadas recursivas al calcular fib(n) es 2T(n-2)
Complejidad lineal
Complejidad espacial aumenta
Cálculo de la complejidad

Fibonacci 3:
| Tercera | variación: |        |        |
| ------- | ---------- | ------ | ------ |
| int fib | (int n)    | {      |        |
| int     | i, ant,    | ult;   |        |
| ant     | = 1;       |        |        |
| ult     | = 1;       |        |        |
| for     | (i= 3;     | i<=n;  | i++) { |
|         | ult = ult  | + ant; |        |
|         | ant = ult  | – ant; |        |
 Complejidad lineal
}
| return | (ult); |     |     |
| ------ | ------ | --- | --- |
Cálculo de la complejidad
