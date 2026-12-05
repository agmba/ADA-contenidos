Tema 1.
Complejidad algorítmica

Casos de estudio
• Pertenece1
• Pertenece2
• Búsqueda del Máximo
|     | Algrts. | de Búsqueda |     |
| --- | ------- | ----------- | --- |
• MinMax1
• MinMax2
• Búsqueda Binaria
Algrts. iterativos
• Burbuja
• Selección Directa
• Inserción Directa
• Inserción Binaria
Algrts. de Ordenación
• Heapsort
• Quicksort
• Mergesort
|                    | • Caso | 1 Cálculo  | del Factorial |
| ------------------ | ------ | ---------- | ------------- |
| Algrts. recursivos | • Caso | 2 Búsqueda | Binaria       |
|                    | • Caso | 3 Torres   | de Hanoi      |
|                    | • Caso | 4          |               |
Casos de estudio

Introducción
| Complejidad  |               | de     |           | un         | algoritmo:  |     | eficiencia: |     |            | coste: |     |
| ------------ | ------------- | ------ | --------- | ---------- | ----------- | --- | ----------- | --- | ---------- | ------ | --- |
| rendimiento: |               | medida |           | de         | la cantidad |     | de recursos |     | necesarios |        |     |
| para         | su ejecución. |        |           |            |             |     |             |     |            |        |     |
|              | Complejidad  |        | temporal: |            | Eficiencia  |     | temporal:   |     | tiempo     |        | de  |
|              | ejecución     | de     | un        | algoritmo, |             | en  | función     | del | tamaño     |        | del |
problema.
|     | Complejidad |           | espacial: |      | Eficiencia |     | espacial:     |     | espacio |         | de  |
| --- | ------------ | --------- | --------- | ---- | ---------- | --- | ------------- | --- | ------- | ------- | --- |
|     | memoria      | utilizado |           | para | ejecutar   |     | el algoritmo, |     | en      | función |     |
|     | del tamaño   | del       | problema. |      |            |     |               |     |         |         |     |
Complejidad

Introducción
| Dos tipos | de análisis |     | de complejidad: |     |     |     |     |     |     |     |
| --------- | ----------- | --- | --------------- | --- | --- | --- | --- | --- | --- | --- |
 A posteriori: Pruebas: benchmarking: pruebas con una muestra
típica de los posibles datos de entrada del programa, midiendo los
|     | tiempos | de ejecución |     | para | cada | uno de | los | casos; | después | se  |
| --- | ------- | ------------ | --- | ---- | ---- | ------ | --- | ------ | ------- | --- |
realizan análisis estadísticos para inferir el rendimiento del
|     | programa. | Dependiente |     |     | de  | la máquina. |     | Es  | un método |     |
| --- | --------- | ----------- | --- | --- | --- | ----------- | --- | --- | --------- | --- |
relativamente fácil pero las conclusiones no siempre son fiables.
|     | Medida | real. |     |     |     |     |     |     |     |     |
| --- | ------ | ----- | --- | --- | --- | --- | --- | --- | --- | --- |
 A priori: Análisis: se usan procedimientos matemáticos para
determinar el coste. Las conclusiones son muy fiables pero, a
veces, su realización es difícil a efectos prácticos. Independiente
|     | de la máquina. |     | Medida | teórica. |     |     |     |     |     |     |
| --- | -------------- | --- | ------ | -------- | --- | --- | --- | --- | --- | --- |
En ambos casos tenemos una función temporal de los datos de entrada:
T(n): tiempo de ejecución de un algoritmo para una entrada de tamaño n
Complejidad

Operaciones elementales
Ejemplo: Algoritmo que suma todos los elementos de una matriz cuadrada de
| tamaño |       | n.     |                 |        |             |
| ------ | ----- | ------ | --------------- | ------ | ----------- |
| suma   | = 0;  |        |                 | 1 * Ta |             |
| i = 0; |       |        |                 | 1 * Ta |             |
| while  | (i <  | n) {   |                 | (n+1)  | * Tc        |
| j =    | 0;    |        |                 | n * Ta |             |
| while  | (j    | < n) { |                 | n * (n | + 1) * Tc   |
|        | suma  | = suma | + Matriz[i][j]; | n * n  | * (Ta + Ts) |
|        | j ++; |        |                 | n * n  | * (Ta + Ts) |
}
| i ++; |     |     |     | n * (Ta | + Ts) |
| ----- | --- | --- | --- | ------- | ----- |
}
Tiempo total = an2 + bn + c, donde a, b y c están en función del lenguaje, la
| máquina, |     | el compilador, | etc.         |       |     |
| -------- | --- | -------------- | ------------ | ----- | --- |
| ¿Quién   | es  | a? ¿Quién      | es b? ¿Quién | es c? |     |
Complejidad

Operaciones elementales
| Usaremos     |           | una      |       | función        |             | T(n)          |       | para      | representar    |       |        | el           | número     |     | de  |
| ------------ | --------- | -------- | ----- | -------------- | ----------- | ------------- | ----- | --------- | -------------- | ----- | ------ | ------------ | ---------- | --- | --- |
| unidades     |           | de       |       | tiempo         |             | que           | un    | algoritmo |                | tarda |        | en           | ejecutarse |     |     |
| para         | un        | problema |       |                | de          | tamaño        |       | n.        |                |       |        |              |            |     |     |
| Como         | el tiempo |          |       | de             | ejecución   |               |       | varía     | mucho          |       | de     | un ordenador |            |     | a   |
| otro,        | T(n)      |          | se    | toma           |             | como          |       | el        | número         |       | de     | operaciones  |            |     |     |
| elementales  |           |          |       | (asignaciones, |             |               |       |           | comparaciones, |       |        | operaciones  |            |     |     |
| aritméticas) |           |          | que   |                | se          | ejecutan      |       |           | (suponiendo    |       |        | un           | ordenador  |     |     |
| ideal        | donde     |          | cada  |                | una         | de            | estas |           | instrucciones  |       |        | consume      |            | una |     |
| unidad       | de        | tiempo). |       |                |             |               |       |           |                |       |        |              |            |     |     |
| Si T(n)      | es        | el       | coste |                | de          | un algoritmo, |       |           | podemos        |       | asumir |              | que        |     |     |
| n >=         | 0 y que   |          | T(n)  |                | es positiva |               |       | para      | cualquier      |       | valor  | de           | n.         |     |     |
Complejidad

Mejor invertir en un buen algoritmo que en una buena máquina
Supongamos un algoritmo Si ahora ejecutamos el Si ahora conseguimos un
| con |     | algoritmo |     |     | en una | algoritmo |     | mejor |     | para |
| --- | --- | --------- | --- | --- | ------ | --------- | --- | ----- | --- | ---- |
T(n) = 10-4 * 2n segundos: máquina 100 veces resolver el mismo
|              |            | más  | rápida: |      |               | problema, |        | aunque  |        | la  |
| ------------ | ---------- | ---- | ------- | ---- | ------------- | --------- | ------ | ------- | ------ | --- |
|              |            | T(n) | = 10-6  | * 2n | seg.          | máquina   |        | sea más | lenta: |     |
|              |            |      |         |      |               | T(n)      | = 10-2 | * n3    | seg.   |     |
| n            | T(n)       |      | n       |      | T(n)          |           |        |         |        |     |
|              |            |      |         |      |               | n         |        | T(n)    |        |     |
| 10 10-4*1024 | ≈ 0.1 seg. |      | 10      |      | 0.001 segundo |           |        |         |        |     |
10-2*1000
|     |     |     | 20  |     | 1 segundo | 10  |     | =   | 10 seg. |     |
| --- | --- | --- | --- | --- | --------- | --- | --- | --- | ------- | --- |
20 10-4*1048576 ≈ 104 seg.
|     |     |     | 30  |     | 20 minutos | 20  | 10-2*8000 | =   | 80 seg. |     |
| --- | --- | --- | --- | --- | ---------- | --- | --------- | --- | ------- | --- |
30 10-4*1073741824 ≈ 29 h.
|        |     |     | 38  |     | 35 días | 200  | 10-2*8000000 |     | ≈ 22 | h.  |
| ------ | --- | --- | --- | --- | ------- | ---- | ------------ | --- | ---- | --- |
| 38 > 1 | año |     |     |     |         |      |              |     |      |     |
|        |     |     | 45  |     | 1 año   | 1500 | 1 año        |     |      |     |
¡Mejor invertir en un buen algoritmo que en una buena máquina!
Complejidad

Otro ejemplo
Supongamos que para un cierto problema hemos hallado dos algoritmos A y B que
| lo    | resuelven. | Evaluamos      |     | sus costes |     | respectivos |     |     | y obtenemos: |            |     |     |     |     |     |     |     |
| ----- | ---------- | -------------- | --- | ---------- | --- | ----------- | --- | --- | ------------ | ---------- | --- | --- | --- | --- | --- | --- | --- |
| TA(n) | = 100      | * n            |     |            |     |             |     |     |              |            |     |     |     |     |     |     |     |
| TB(n) | = 2        | * n2           |     |            |     |             |     |     |              |            |     |     |     |     |     |     |     |
| ¿Cuál | de los     | dos algoritmos |     | es más     |     | eficiente?  |     |     |              |            |     |     |     |     |     |     |     |
| Si    | n < 50,    | B es           | más | eficiente  | que | A, aunque   |     |     | no           | demasiado. |     |     |     |     |     |     |     |
Si n > = 50, A es mucho más eficiente que B. La diferencia es
|     | más | apreciable | cuanto | mayor |     | se hace | n.  |       |     |     |            |     |     |     |       |     |     |
| --- | --- | ---------- | ------ | ----- | --- | ------- | --- | ----- | --- | --- | ---------- | --- | --- | --- | ----- | --- | --- |
|     |     |            |        |       |     | Es     |     | mucho |     | más | importante |     |     | la  | forma | de  | la  |
|     |     |            |        |       |     | función |     |       | (n  | en  | lugar      |     | de  | n2) | que   |     | las |
25000
|     |     |     |     |     |     | constantes |     |     |     | que | intervienen |     |     | (2  | frente |     | a   |
| --- | --- | --- | --- | --- | --- | ---------- | --- | --- | --- | --- | ----------- | --- | --- | --- | ------ | --- | --- |
20000
| opmeiT |     |     |     |     |       | 100).    |     |     |     |      |     |        |     |     |           |     |     |
| ------ | --- | --- | --- | --- | ----- | -------- | --- | --- | --- | ---- | --- | ------ | --- | --- | --------- | --- | --- |
| 15000  |     |     |     |     | TA(n) |          |     |     |     |      |     |        |     |     |           |     |     |
| 10000  |     |     |     |     | TB(n) |          |     |     |     |      |     |        |     |     |           |     |     |
|        |     |     |     |     |       | Además, |     |     |     | como | el  | tiempo |     | de  | ejecución |     |     |
5000
|     |     |     |     |     |     | del | algoritmo |     |     | depende |     | del | ordenador |     |     | en  | el  |
| --- | --- | --- | --- | --- | --- | --- | --------- | --- | --- | ------- | --- | --- | --------- | --- | --- | --- | --- |
0
|     |      |          |       |       |     | que       |     | lo ejecutemos |                 |     | (aparecerá  |             |     | multiplicado |      |      |     |
| --- | ---- | -------- | ----- | ----- | --- | --------- | --- | ------------- | --------------- | --- | ----------- | ----------- | --- | ------------ | ---- | ---- | --- |
|     | 1 31 | 52 73 94 | 16 37 | 58 79 |     |           |     |               |                 |     |             |             |     |              |      |      |     |
|     |      |          |       |       |     | por       |     | una           | determinada     |     |             | constante), |     |              |      | no   | es  |
|     |      | Tamaño n |       |       |     | necesario |     |               | que             | nos | preocupemos |             |     |              | por  | esos |     |
|     |      |          |       |       |     | factores  |     |               | multiplicativos |     |             |             | a   | la           | hora |      | de  |
|     |      |          |       |       |     | analizar  |     |               | la complejidad  |     |             | de          | un  | algoritmo.   |      |      |     |
Complejidad

Tamaño del problema
| Tamaño  |           | del       | problema: |            | depende     |       | generalmente |           |       | de           | los datos |
| ------- | --------- | --------- | --------- | ---------- | ----------- | ----- | ------------ | --------- | ----- | ------------ | --------- |
| de      | entrada:  |           |           |            |             |       |              |           |       |              |           |
| En     | un        | algoritmo |           | para       | calcular    |       | la cantidad  |           | de    | dígitos      | de un     |
| número, |           | el tamaño |           | del        | problema    |       | es el        | número    |       | de cifras.   |           |
| En     | un        | algoritmo |           | de         | ordenación, |       | es el        | número    |       | de elementos |           |
| que     | hay       | que       | ordenar.  |            |             |       |              |           |       |              |           |
| En     | un        | algoritmo |           | de         | búsqueda,   |       | es el        | número    |       | de elementos |           |
| entre   | los       | que       | hay       | que        | buscar      | el    | elemento     |           | dado. |              |           |
| En     | un        | algoritmo |           | que        | actúa       | sobre | un           | conjunto, |       | es el        | número    |
| de      | elementos |           | que       | pertenecen |             |       | al conjunto. |           |       |              |           |
Complejidad

Tamaño del problema
Con mucha frecuencia, el coste de un algoritmo depende de la disposición
de los datos de entrada, y no sólo del tamaño de esos datos. En esos
| casos,    |     | podemos  |     | distinguir | entre: |       |       |        |          |               |
| --------- | --- | -------- | --- | ---------- | ------ | ----- | ----- | ------ | -------- | ------------- |
| Tsup(n): |     | coste    | del | caso       | peor:  | coste |       | máximo |          | del algoritmo |
| Tinf(n): |     | coste    | del | caso       | mejor: | coste |       | mínimo |          | del algoritmo |
| Tmed(n): |     | coste    |     | del caso   | medio: |       | coste |        | promedio |               |
| ¿Qué      | nos | interesa |     | medir?:    |        |       |       |        |          |               |
Operaciones elementales (OE): aquellas que el ordenador realiza en
tiempo acotado por una constante: operaciones aritméticas básicas,
asignaciones, saltos (llamadas a funciones, retorno de funciones, etc),
comparaciones y accesos a estructuras indexadas básicas (vectores y
matrices)
| Operaciones |     |     | significativas |     |     | (¿medidas |     |     | significativas?) |     |
| ------------ | --- | --- | -------------- | --- | --- | --------- | --- | --- | ---------------- | --- |
Complejidad

Medida significativa
| Problema: | búsqueda       |     | de            | un             | elemento  |             |               |            |          |
| --------- | -------------- | --- | ------------- | -------------- | --------- | ----------- | ------------- | ---------- | -------- |
| Medida:   | número         | de  | comparaciones |                |           | con         | un            | elemento   |          |
| Tamaño    | del problema   |     |               | (n): número    |           | de          | elementos     |            |          |
| Problema: | multiplicación |     |               | de             | dos       | matrices    |               | de números | reales   |
| Medida:   | número         | de  | sumas         | y              | productos |             | de            | reales     |          |
| Tamaño    | del problema   |     |               | (n): dimensión |           |             | de las        | matrices   |          |
| Problema: | resolución     |     | de            | un             | sistema   |             | de ecuaciones |            | lineales |
| Medida:   | número         | de  | operaciones   |                |           | aritméticas |               |            |          |
Tamaño del problema (n,m): número de ecuaciones y de incógnitas
| Problema: | ordenación   |     |               | de una      | serie      | de      | elementos |              |     |
| --------- | ------------ | --- | ------------- | ----------- | ---------- | ------- | --------- | ------------ | --- |
| Medida:   | número       | de  | comparaciones |             |            | y       | de        | intercambios |     |
| Tamaño    | del problema |     |               | (n): número |            | de      | elementos |              |     |
| Problema: | recorrido    |     | de            | un árbol    |            | binario |           |              |     |
| Medida:   | número       | de  | enlaces       |             | procesados |         |           |              |     |
| Tamaño    | del problema |     |               | (n): número |            | de      | nodos     | del árbol    |     |
RESUMIENDO:
El tiempo de ejecución de un algoritmo va a ser una función T(n) que mide el
número de operaciones (elementales o significativas) que realiza el algoritmo
| para | un tamaño |     | de  | entrada |     | dado | (n). |     |     |
| ---- | --------- | --- | --- | ------- | --- | ---- | ---- | --- | --- |

Ejemplo: ¿Cuál de los siguientes algoritmos es mejor para encontrar un
elemento en un vector de tamaño n?
Especificación formal:
| Q  {x=X Λ n = N Λ 1  |                         | N Λ i,j  | {0..N-1}  i ≠ j  | A[i] ≠ A[j] }  |     |     |     |
| ---------------------- | ----------------------- | ---------- | ----------------- | -------------- | --- | --- | --- |
| R  {               | {0..n-1} tq x = A[]  } |            |                   |                |     |     |     |
¿Qué nos interesa medir para comparar objetivamente los dos algoritmos? ¿Operaciones
elementales? ¿Comparaciones con respecto a los elementos del vector?
|                   |                |           |      | int Pertenece2 |               | (int A[n],    | int x) { |
| ----------------- | -------------- | --------- | ---- | -------------- | ------------- | ------------- | -------- |
| int Pertenece1    | (int           | A[n], int | x) { |                |               |               |          |
|                   |                |           |      | int i=0,       | encontrado=0; |               |          |
| int encontrado=0; |                |           |      |                |               |               |          |
|                   |                |           |      | while          | (i < n &&     | !encontrado)  | {        |
| for (int          | i=0; i<n; i++) |           |      |                |               |               |          |
|                   |                |           |      | if(x==A[i])    |               | encontrado=1; |          |
if(x==A[i])
|     |     |     |     | else | i++; |     |     |
| --- | --- | --- | --- | ---- | ---- | --- | --- |
encontrado=1;
}
| return | encontrado; |     |     |        |             |     |     |
| ------ | ----------- | --- | --- | ------ | ----------- | --- | --- |
|        |             |     |     | return | encontrado; |     |     |
}
}
O(n) siempre
N
| 1 = N |  T (n) | O(N | )   |     |     |     |     |
| ----- | ------- | ---- | --- | --- | --- | --- | --- |

¿Caso mejor y caso peor?
i=1
El segundo algoritmo no sólo depende del tamaño de la entrada,
sino también del orden en el que estén los datos.
Complejidad

Notaciones asintóticas
Para expresar las cotas de complejidad se utiliza una notación
| asintótica. |     |        | La   | más      |             | usual |     | es la          | notación |     | O (O           | grande) | que |
| ----------- | --- | ------ | ---- | -------- | ----------- | ----- | --- | -------------- | -------- | --- | -------------- | ------- | --- |
| indica      |     | una    | cota | superior |             |       | de  | la complejidad |          |     | del algoritmo. |         |     |
| Definición  |     | formal |      | de       | la notación |       |     | O (O           | grande)  |     |                |         |     |
Sea f(n) una función definida sobre los números enteros positivos n.
Diremos que T(n) es O(g(n)) sii  n , c >= 0 t.q. n >= n , T(n) <= c *
|     |     |     |     |     |     |     |     | 0   |     |     |     | 0   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
g(n).
T(n) nunca “crecerá más” que g(n) a partir de un pto. dado (un n dado).
Es decir, a partir de un cierto valor, T(n) está acotada superiormente por
| g(n) |          | multiplicada |      | por   | una | constante. |       |        |      |      |      |     |     |
| ---- | -------- | ------------ | ---- | ----- | --- | ---------- | ----- | ------ | ---- | ---- | ---- | --- | --- |
|      |          |              |      | 3n2   |     |            |       | O(n2)  |      |      |      |     |     |
|      | Ejemplo: |              | T(n) | =     | +   | 2n         | es    |        |      |      |      |     |     |
|      | n        | = 0          |      | c = 5 |     |            | n >= | n ,    | T(n) | <= c | * n2 |     |     |
|      | 0        |              |      |       |     |            |       | 0      |      |      |      |     |     |
|      |          |              |      |       | 3n2 | +          | 2n    | <= 5n2 |      |      |      |     |     |
Notaciones asintóticas

Notaciones asintóticas
| La         |             | notación |     |        |        | (Omega)    |             | indica |       | una |     | cota | inferior |     | de la   |
| ---------- | ----------- | -------- | --- | ------ | ------- | ---------- | ----------- | ------ | ----- | --- | --- | ---- | -------- | --- | ------- |
|            | complejidad |          |     |        | del     | algoritmo. |             |        |       |     |     |      |          |     |         |
| Definición |             |          |     | formal |         | de         | la notación |        |       |    |     |      |          |     |         |
| Sea        |             | g(n)     |     | una    | función |            | definida    |        | sobre |     |     | los  | números  |     | enteros |
|            | positivos   |          |     | n.     |         |            |             |        |       |     |     |      |          |     |         |
T(n) es (g(n)) sii  n , c >= 0 t.q. n >= n , T(n) >= c * g(n).
|     |     |     |     |     |     | 0                               |     |     |     |     |                        | 0   |     |     |     |
| --- | --- | --- | --- | --- | --- | ------------------------------- | --- | --- | --- | --- | ---------------------- | --- | --- | --- | --- |
|     |     |     |     |     | n<n | los puntos iniciales, para un n |     |     |     |     | suficientemente grande |     |     |     |     |
0
| T(n) |               | supera |     | en   | “casi  | todos” |              | los    | ptos | a      | f(n) |      |            |         |     |
| ---- | ------------- | ------ | --- | ---- | ------ | ------ | ------------ | ------ | ---- | ------ | ---- | ---- | ---------- | ------- | --- |
| Es   |               | decir, |     | a    | partir | de     | un           | cierto |      | valor, |      | T(n) | está       | acotada |     |
|      | inferiormente |        |     |      | por    | g(n)   | multiplicada |        |      |        | por  | una  | constante. |         |     |
|      |               |        |     |      | 3n2    |        |              | (n2)  |      |        |      |      |            |         |     |
|      | Ejemplo:      |        |     | T(n) | =      | + 2n   | es           |        |      |        |      |      |            |         |     |
|      | n             | = 0    | c   | = 3  |        | n     | >= n         | , T(n) | >=   | c      | * n2 |      |            |         |     |
|      |               | 0      |     |      |        |        |              | 0      |      |        |      |      |            |         |     |
|      |               |        |     |      | 3n2    | + 2n   | >= 3n2       |        |      |        |      |      |            |         |     |
Notaciones asintóticas

Notaciones asintóticas
| La  | notación |     | (tita) |     | indica |     | una |     | cota | exacta |     | de  | la complejidad |     |
| --- | -------- | --- | ------ | --- | ------ | --- | --- | --- | ---- | ------ | --- | --- | -------------- | --- |

| del        | algoritmo. |                 |         |     |      |             |        |        |            |          |     |         |       |         |
| ---------- | ---------- | --------------- | ------- | --- | ---- | ----------- | ------ | ------ | ---------- | -------- | --- | ------- | ----- | ------- |
| Definición |            | formal          |         |     | de   | la notación |        |        | asintótica |          |     |        |       |         |
| Sea        | g(n)       | una             | función |     |      | definida    |        |        | sobre      |          | los | números |       | enteros |
| positivos  |            | n.              |         |     |      |             |        |        |            |          |     |         |       |         |
| T(n)       | es         | (g(n))         | sii     |    | n ,  | c ,         | c      | >=     | 0 t.q.     |          |     |         |       |         |
|            |            |                 |         |     | 0    | 1           | 2      |        |            |          |     |         |       |         |
|            |            | n              | >=      | n   | , c  | *           | g(n)   | <=     | T(n)       | <=       | c   | * g(n). |       |         |
|            |            |                 |         |     | 0    | 1           |        |        |            |          |     | 2       |       |         |
| Es         | decir,     | a               | partir  |     | de   | un          |        | cierto |            | valor,   |     | T(n)    | está  | acotada |
| superior   |            | e inferiormente |         |     |      |             | (orden |        |            | exacto)  |     | por     | g(n). |         |
|            |            | Ejemplo:        |         |     | T(n) | =           | 3n2    | + 2n   |            | es (n2) |     |         |       |         |
Notaciones asintóticas

Por lo tanto:
T(n)=3n2+2n
Є Ɵ(n2)

Notaciones asintóticas
| Reglas   | de    | simplificación |     | y cálculo | de la | complejidad |
| -------- | ----- | -------------- | --- | --------- | ----- | ----------- |
| 1) Regla | de la | suma           |     |           |       |             |
Supongamos P1 y P2, dos fragmentos de programa con tiempos de
ejecución T1(n) y T2(n). Si T1(n) es O(f(n)) y T2(n) es O(g(n)),
entonces la ejecución de los dos fragmentos de programa es de
| orden    | O(máx(f(n), |          | g(n)).          |     |          |     |
| -------- | ----------- | -------- | --------------- | --- | -------- | --- |
|          | T1(n)       | + T2(n)  | es máx(O(f(n)), |     | O(g(n))) |     |
| 2) Regla | del         | producto |                 |     |          |     |
Supongamos P1 y P2, dos fragmentos de programa con tiempos de
ejecución T1(n) y T2(n). Si T1(n) es O(f(n)) y T2(n) es O(g(n)),
entonces:
|     | T1(n)*T2(n) |     | es O(f(n)*g(n)) |     |     |     |
| --- | ----------- | --- | --------------- | --- | --- | --- |
En particular, si T(n) es O(c f(n)), con c constante positiva, entonces,
| T(n) es | O(f(n)). |     |     |     |     |     |
| ------- | -------- | --- | --- | --- | --- | --- |
Notaciones asintóticas

Notaciones asintóticas
| Reglas | de  | simplificación |     | y cálculo | de  | la complejidad |     |     |
| ------ | --- | -------------- | --- | --------- | --- | -------------- | --- | --- |
3) Si el tiempo de ejecución sigue una función polinómica, los términos de
| orden   | inferior | no importan |       |              |          |     |     |     |
| ------- | -------- | ----------- | ----- | ------------ | -------- | --- | --- | --- |
| Si T(n) | = a nk   | + a nk-1    | + . . | . + a , T(n) | es O(nk) |     |     |     |
|         | k        | k-1         |       | 0            |          |     |     |     |
4) Si se realiza una operación para n/2, n/4, . . ., n/2p, con n = 2p,
entonces el número de operaciones será p = log n, y la complejidad es
| O(log | n).     |                |     |            |     |     |     |     |
| ----- | ------- | -------------- | --- | ---------- | --- | --- | --- | --- |
| 5) La | base de | los logaritmos |     | no importa |     |     |     |     |
Usamos siempre O(log n) sin indicar la base (log n = log n * log c).
|     |     |     |     |     |     | b   | c   | b   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
Notaciones asintóticas

Notaciones asintóticas
Complejidad de las instrucciones básicas (algoritmos iterativos)
Instrucciones de asignación, lectura, escritura, comparaciones
| (Operaciones | elementales): |     |     |     |     |     |
| ------------ | ------------- | --- | --- | --- | --- | --- |
O(1)
Secuencia:
| S1; S2        | O(máx(t      | ,        | t )) |         |         |     |
| ------------- | ------------ | -------- | ---- | ------- | ------- | --- |
|               |              | S1       | S2   |         |         |     |
| Instrucción  | condicional: |          |      |         |         |     |
| Si B entonces | S1 si no     | S2 finsi |      | O(máx(t | , t , t | ))  |
|               |              |          |      |         | B S1    | S2  |
Bucles:
| Mientras B hacer |     |     |     |     |     |     |
| ---------------- | --- | --- | --- | --- | --- | --- |
max_iter
(T  T )

| S   |     |     |     |     |     | S B |
| --- | --- | --- | --- | --- | --- | --- |
i=1
| Finmientras | (max_iter | en  | el caso | peor) |     |     |
| ----------- | --------- | --- | ------- | ----- | --- | --- |
Es posible que S dependa también del número de iteración en el que
| nos encontremos. |     |     |     | f (n) |     |     |
| ---------------- | --- | --- | --- | ----- | --- | --- |

|     |     | T (n) |  ( | T   | (n,i)) |     |
| --- | --- | ----- | ---- | --- | ------ | --- |
En ese caso:
S
i=1
Notaciones asintóticas

Funciones de complejidad más usuales
O(1) Complejidad constante: deseable, pero difícil o imposible de conseguir
O(log n)Complejidad logarítmica: habitualmente de solución recursiva; muy buena
| O(n)    | Complejidad  | lineal:      | bastante |         | buena       | y     | usual    |             |           |
| ------- | ------------ | ------------ | -------- | ------- | ----------- | ----- | -------- | ----------- | --------- |
| O(n*log | n) Frecuente | en problemas |          |         | recursivos; |       | bastante |             | buena     |
| O(n2)   | Complejidad  | cuadrática:  |          | aparece |             | en    | bucles   | y similares |           |
| O(n3)   | Complejidad  | cúbica:      | para     | muchos  |             | datos | crece    |             | en exceso |
O(nk) Complejidad polinómica (k > 3): si K crece en exceso, la complejidad tiende
|     | a ser bastante | alta |     |     |     |     |     |     |     |
| --- | -------------- | ---- | --- | --- | --- | --- | --- | --- | --- |
O(2n) Complejidad exponencial: Explosión combinatoria: no es práctico cuando n
|     | es grande. | Debe | evitarse. |     |     |     |     |     |     |
| --- | ---------- | ---- | --------- | --- | --- | --- | --- | --- | --- |
nóicuceje ed opmeiT
150
O(log n)
100
O(n)
O(n log n)
50
O(n2
0
O(n3)
|     |     | 1   | 14  | 27  | 40  | 53  | 66  | 79  | 92  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
O(2n)
Tamaño del problema n
Notaciones asintóticas

Cálculo del caso medio
En muchos algoritmos, el tiempo de ejecución depende, no sólo del tamaño
de los datos de entrada, sino también de los valores específicos. Así,
suelen estudiarse tres casos para un mismo algoritmo con un tamaño n
determinado:
| Caso | mejor: | traza | que | realiza | menos |                | instrucciones. |
| ----- | ------ | ----- | --- | ------- | ----- | -------------- | -------------- |
| Caso | peor:  | traza | que | realiza | más   | instrucciones. |                |
Caso medio: traza del algoritmo que realiza un número de instrucciones
igual a la esperanza matemática de la variable aleatoria definida por todas
las posibles trazas del algoritmo para un tamaño de entrada dado.

|     |     |     |     |     | p(i)T | (i) |     |
| --- | --- | --- | --- | --- | ----- | --- | --- |
i
Error frecuente: confundir el caso mejor con el caso de tamaño de
entrada n = 1 (el que menos instrucciones realiza en cualquier caso)
|     | Caso | mejor |            | demasiado |           | optimista |              |
| --- | ----- | ----- | ----------- | --------- | --------- | --------- | ------------ |
|     | Caso | peor  |  demasiado |           | pesimista |           |              |
|     | Caso | medio | muy        | exacto;   |           | ¿difícil  | de calcular? |
Cálculo del caso medio

Pasos para calcular la complejidad de un algoritmo
| Suma = | 0;  |     |     |          |       |        |               |     |
| ------ | --- | --- | --- | -------- | ----- | ------ | ------------- | --- |
|        |     |     |     | 1) ¿Cuál | es el | tamaño | del problema? |     |
i = 0;
|          |        |     |     | (Puede | depender | de más | de una | vble) |
| -------- | ------ | --- | --- | ------ | -------- | ------ | ------ | ----- |
| while (i | < n) { |     |     |        |          |        |        |       |
j = 0;
| while | (j < n) { |     |     |     |     |     |     |     |
| ----- | --------- | --- | --- | --- | --- | --- | --- | --- |
Suma = Suma + Matriz[i][j]; 2) ¿Cuál es la medida significativa?
|     | j ++; |     |     | ¿Qué | queremos | medir? |     |     |
| --- | ----- | --- | --- | ---- | -------- | ------ | --- | --- |
}
i++;
}
| ¿Qué hace | el algoritmo?   |              |     |     |     |     |     |     |
| --------- | --------------- | ------------ | --- | --- | --- | --- | --- | --- |
| Número   | de asignaciones | totales:     |     |     |     |     |     |     |
| Número   | de operaciones  | aritméticas: |     |     |     |     |     |     |
| Número   | de accesos      | a la matriz  | :   |     |     |     |     |     |
3)¿Se pueden distinguir casos mejor y peor? 4) Calcular T(n) y medidas asintóticas
Cálculo del caso medio

Algoritmos de búsqueda
Especificación formal:
| Q  | {x=X Λ n = N Λ 1  |                         |      |       | N Λ i | {0..N-1}  i ≠ j  |               | V[i] ≠ V[j] }  |        |             |               |               |              |               |     |     |
| --- | ------------------ | ----------------------- | ---- | ----- | ------- | ----------------- | ------------- | -------------- | ------ | ----------- | ------------- | ------------- | ------------ | ------------- | --- | --- |
| R  | {               | {0..n-1} tq x = V[]  } |      |       |         |                   |               |                |        |             |               |               |              |               |     |     |
|     |                    |                         |      |       |         | Analizar          | la            | complejidad:   |        |             | tamaño        | del           | problema,    |               | n.  |     |
|     |                    |                         |      |       |         | Medida            | significativa |                |        | el          | número        |               | de           | comparaciones |     | con |
|     |                    |                         |      |       |         | elementos         |               | del            | vector |             |               |               |              |               |     |     |
|     | int Pertenece1     |                         | (int | A[n], | int x)  | {                 |               |                |        |             |               |               |              |               |     |     |
|     |                    |                         |      |       |         |                   |               |                | int    | Pertenece2  |               | (int          | A[n],        | int x)        | {   |     |
|     | int                | encontrado=0;           |      |       |         |                   |               |                |        |             |               |               |              |               |     |     |
|     | for                | (int i=0;               | i<n; | i++)  |         |                   |               |                |        | int i=0,    | encontrado=0; |               |              |               |     |     |
|     |                    | if(x==A[i])             |      |       |         |                   |               |                |        | while       | (i < n        | &&            | !encontrado) |               | {   |     |
|     |                    | encontrado=1;           |      |       |         |                   |               |                |        | if(x==A[i]) |               | encontrado=1; |              |               |     |     |
|     | return             | encontrado;             |      |       |         |                   |               |                |        | else        | i++;          |               |              |               |     |     |
}
}
|     | Nº de comparaciones (x=A[i]): |     |     |     |     |     |     |     |     | return | encontrado; |     |     |            |     |     |
| --- | ----------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | ------ | ----------- | --- | --- | ---------- | --- | --- |
|     |                               |     |     |     |     |     |     |     |     |        |             |     | •   | Caso mejor |     |     |
}
N
|     | 1  | = N |    | T (n)O(N) |     |     |     |     |     |     |     |     |     |           |     |     |
| --- | --- | --- | --- | ---------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --------- | --- | --- |
|     |     |     |     |            |     |     |     |     |     |     |     |     | •   | Caso peor |     |     |
i=1
|     |     |     |     |     |     |     |     |     |     |     |     |     | •   | Caso medio |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---------- | --- | --- |
Caso mejor≡Caso peor ≡ Caso medio
p
n
|     |     |     |           |     |     |     |     |     | T (n) | =   |     | (   |  i) |  (1 | p)  | n   |
| --- | --- | --- | --------- | --- | --- | --- | --- | --- | ----- | --- | --- | --- | ---- | ----- | ---- | --- |
|     |     |     | T(n)єθ(n) |     | )   |     |     |     |       |     |    |     |      |       |      |     |
n
i=1
P(i): probabilidad de que X
esté en la posición i.
Probabilidad de que no
|     |     |     |     |     | Nº de comparaciones  |     |     |     |     |     | esté en ninguna posición.  |     |     |     |     |     |
| --- | --- | --- | --- | --- | -------------------- | --- | --- | --- | --- | --- | -------------------------- | --- | --- | --- | --- | --- |
Se harán n comparaciones.
en cada caso: T(i)= i
Algoritmos de búsqueda

Ejercicio: Algoritmos de búsqueda
Nº de comparaciones (x=A[i]): Se hará una comparación si se encuentra el elemento a buscar
en la 1ª posición, 2 comparaciones si se encuentra en la 2ª posición … n comparación es en
| el caso |     | de que |     | se encuentre |     | en la | última | posición: |     |     |     |     |     |     |     |
| ------- | --- | ------ | --- | ------------ | --- | ----- | ------ | --------- | --- | --- | --- | --- | --- | --- | --- |
1xP(en 1ª posición) + 2xP(en la 2ª posición) + … + nxP(en la última posición)
int Pertenece2 (int A[n], int x) { Definimos entonces P como la probabilidad de que el
| int i=0,    | encontrado=0; |               |              |     |     |              |          |     |              |     |               |           |        |        |         |
| ----------- | ------------- | ------------- | ------------ | --- | --- | ------------ | -------- | --- | ------------ | --- | ------------- | --------- | ------ | ------ | ------- |
|             |               |               |              |     |     | elemento     |          |     | se encuentre |     | en el vector, | de        | manera | que    | si P=1, |
| while       | (i < n        | &&            | !encontrado) |     | {   |              |          |     |              |     |               |           |        |        |         |
|             |               |               |              |     |     | el           | elemento |     | se encuentra |     | con toda      | seguridad |        | en el  | vector. |
| if(x==A[i]) |               | encontrado=1; |              |     |     |              |          |     |              |     |               |           |        |        |         |
| else        | i++;          |               |              |     |     |              |          |     |              |     |               |           |        |        |         |
| }           |               |               |              |     |     | Si P=1/2     |          | el  | elemento     | se  | encuentra     | en        | el     | vector | con una |
| return      | encontrado;   |               |              |     |     | probabilidad |          |     | del 50%      |     |               |           |        |        |         |
}
Con esto la probabilidad de que el elemento se encuentre en la 1ª posición es P/n, igual que
| para | el resto |     | de  | las posiciones |     | del | vector. |     |     |     |     |     |     |     |     |
| ---- | -------- | --- | --- | -------------- | --- | --- | ------- | --- | --- | --- | --- | --- | --- | --- | --- |
Expresamos entonces la expresión anterior en forma de sumatorio:
|      |     |       | p   |            |     |       | p   |      |         |     | p n(n | 1) |     |          |     |
| ---- | --- | ----- | --- | ---------- | --- | ----- | --- | ---- | ------- | --- | ------ | --- | --- | -------- | --- |
|      |     | n     |     |            |     |       |     | n    |         |     |        |     |     |          |     |
| T(n) |     | = (  |     | i)       | (1 | p) n | =   | i  | (1 p) | n   | =     |     |    | (1 p)n |     |
|      |     |       | n   |            |     |       | n   |      |         |     | n      | 2   |     |          |     |
|      |     | i=1   |     |            |     |       |     | i=1  |         |     |        |     |     |          |     |
|      |     |       |     |            |     |       |     |      | n  1   |     |        |     |     |          |     |
| Si   | p=1 | (está | en  | el vector) |     |  T   | ( n | ) =  |         |     |        |     |     |          |     |
2
Algoritmos de búsqueda

Cálculo de series finitas
n
n

| 1) c | = cn |     |     |     |     |     |     |     |
| ---- | ---- | --- | --- | --- | --- | --- | --- | --- |

|     |     |     |     | 6)  | i2  | i = (n 1)2 | n1  | 2   |
| --- | --- | --- | --- | --- | --- | ----------- | ----- | --- |
i=1
i=1
n
|       | n   | ( n |  1) |     |     |     |     |     |
| ----- | --- | --- | ---- | --- | --- | --- | --- | --- |
|      |     |     |      |     | n 1 |     | 1   |     |
| 2 ) i | =   |     |      |     |     |     |     |     |

|     |     |     |     | 7 ) |     | = 2  |     |     |
| --- | --- | --- | --- | --- | --- | ----- | --- | --- |
2
|      |     |     |     |     |     | i   | n   |     |
| ---- | --- | --- | --- | --- | --- | --- | --- | --- |
| i =1 |     |     |     |     | 2   |     | 2   |     |
i=0
| n      | n(n |  1)(2n |  1) |     |     |     |     |     |
| ------ | --- | ------- | ---- | --- | --- | --- | --- | --- |
|  2    |     |         |      |     | n 1 |     |     |     |
| 3) i = |     |         |      |     |     |     |     |     |

|     |     | 6   |     | 8 ) |     |  log | n   |     |
| --- | --- | --- | --- | --- | --- | ----- | --- | --- |
i=1
i
i= 2
| n     |     | n 2 ( n |  1) 2 |     |      |         |     |     |
| ----- | --- | ------- | ------ | --- | ---- | ------- | --- | --- |
|  3   |     |         |        |     |      |         |     |     |
| 4 ) i | =   |         |        |     |      |         |     |     |
|       |     |         |        |     | n    |         | n   |     |
|       |     |         | 4      |     |     |         |     |     |
|       |     |         |        | 9)  | logi |  nlogn |    |     |
i=1
2
i=1
|     |     | n  | 1   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| n   |     | c   |  1 |     |     |     |     |     |

| 5 ) c | i = |     |     |     |     |     |     |     |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
|       |     | c   |  1 |     |     |     |     |     |
i = 0
Cálculo del caso medio

Máximo de un vector
|        |     |       |       |     |         |     |     | Supongamos | que todos | los elementos |     | son |
| ------ | --- | ----- | ----- | --- | ------- | --- | --- | ---------- | --------- | ------------- | --- | --- |
| ¿Casos |     | peor, | mejor |     | y medio | de  | un  |            |           |               |     |     |
distintos
| algoritmo |     |     | que   |     | encuentra  |     | el  |             |           |     |     |     |
| --------- | --- | --- | ----- | --- | ---------- | --- | --- | ----------- | --------- | --- | --- | --- |
| elemento  |     |     | mayor | en  | un vector? |     |     |             |           |     |     |     |
|           |     |     |       |     |            |     |     | ¿Tamaño del | problema? |     |     |     |
Nº de elementos del vector
| int Máximo |     | (   | int L[N]) | {   |     |     |     |                        |     |     |     |     |
| ---------- | --- | --- | --------- | --- | --- | --- | --- | ---------------------- | --- | --- | --- | --- |
|            |     |     |           |     |     |     |     | ¿Medida significativa? |     |     |     |     |
int max;
Nº de movimientos (asignaciones);
| max | = L[0]; |     |     |     |     |     |     |     |     |     |     |     |
| --- | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
ya que el nº de comparaciones es siempre n
| for (i= | 1;  | i< N;   | i++)  |     |     |     |     |               |             |      |          |     |
| ------- | --- | ------- | ----- | --- | --- | --- | --- | ------------- | ----------- | ---- | -------- | --- |
|         |     |         |       |     |     |     |     | Analizaremos: | Caso mejor, | peor | y medio. |     |
| if (max |     | < L[i]) |       |     |     |     |     |               |             |      |          |     |
|         | max | =       | L[i]; |     |     |     |     |               |             |      |          |     |
La probabilidad de que sea cierto es:
| return | max; |     |     |     |     |     |     |     |     |     |     |     |
| ------ | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
1/i → C.Favorables/C.Posibles
}
Caso mejor: Máx. en la 1ª posición (un movimiento) → Ω(1) y Ο(1)
Caso peor: Ordenados ascendentemente; (Máx. en la N-posición)
Nº movimientos
|      |        |     |     |     |     |     |     |     |     | →   | O(n) |     |
| ---- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- | --- |
| Caso | medio: |     |     |     |     |     |     |     |     |     |      |     |
N
|     |     |     | T   | (n) | = 1 | 1 | p(L[i]máx(L[1]...L[i])) |     |     |  0 | (1 | p)  |
| --- | --- | --- | --- | --- | ---- | --- | ----------------------- | --- | --- | ---- | --- | --- |
|     |     | 1   |     |     |      | i=2 |                         |     |     |      |     |     |
N
| =1 |    |    | log N | 1  |     |     |     |     |     |     |     |     |
| --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
1/i → C.Favorables/C.Posibles
i
i=2
Ejemplos del cálculo del caso medio

MinMax
|                 |           |                | MinMax2 |      | (VAR     |     | Min,   | Max:     | Integer); |
| --------------- | --------- | -------------- | ------- | ---- | -------- | --- | ------ | -------- | --------- |
| MinMax          | (VAR Min, | Max: Integer); |         |      |          |     |        |          |           |
|                 |           |                | VAR     | x,y: | Integer; |     | Salir: | Boolean; |           |
| VAR x: Integer; |           |                |         |      |          |     |        |          |           |
{
{
|                  |     |      |     | if LeerNúmero(x) |     |     |     | then |     |
| ---------------- | --- | ---- | --- | ---------------- | --- | --- | --- | ---- | --- |
| if LeerNúmero(x) |     | then |     |                  |     |     |     |      |     |
{
{
|         |               |         |     | Min     | = x;          | Max | =    | x; y = x; |     |
| ------- | ------------- | ------- | --- | ------- | ------------- | --- | ---- | --------- | --- |
| Min     | = x; Max=     | x;      |     | Salir   | = False;      |     |      |           |     |
| while   | LeerNumero(x) | do      |     |         |               |     |      |           |     |
|         |               |         |     | while   | LeerNumero(x) |     |      | do        |     |
| if (Min | > x) then     |         |     |         |               |     |      |           |     |
|         |               |         |     | if      | LeerNumero(y) |     |      | {         |     |
| Min     | = x;          |         |     |         |               |     |      |           |     |
|         |               | 1       |     | if (x < | y) {          |     |      |           |     |
| else    | if (Max <     | x) then |     |         |               |     |      |           |     |
|         |               |         |     |         | if Min>       | x   | then | Min :=x;  |     |
2
| Max | = x; |     |     |     |        |     |        |     |      |
| --- | ---- | --- | --- | --- | ------ | --- | ------ | --- | ---- |
|     |      |     |     |     | If Max | <   | y then | Max | := y |
3
| }   |     |     |     |      | }   |     |     |     |     |
| --- | --- | --- | --- | ---- | --- | --- | --- | --- | --- |
| }   |     |     |     | else | {   |     |     |     |     |
}
|     |     |     |     |     | If Min | > y | then | Min | := y; |
| --- | --- | --- | --- | --- | ------ | --- | ---- | --- | ----- |
2
|     |     |     |     |     | If Max | <   | x then | Max | := x |
| --- | --- | --- | --- | --- | ------ | --- | ------ | --- | ---- |
3
}
|     |     |     |     | else | begin |     |     |     |     |
| --- | --- | --- | --- | ---- | ----- | --- | --- | --- | --- |
Medida significativa: Nº de comparaciones. if Min > x then Min := x;
|     |     |     |     | if Max | < x | then | Max | := x |     |
| --- | --- | --- | --- | ------ | --- | ---- | --- | ---- | --- |
¿Tienen igual orden de complejidad?
}
¿Cuál de los dos es más eficiente?
}
¿Siempre?
}
Ejemplos del cálculo del caso medio

MinMax
void MinMax (VAR Min, Max: Integer)
|     |     |     |     | Caso | mejor: |     |     |     |     |
| --- | --- | --- | --- | ---- | ------ | --- | --- | --- | --- |
{
int x;
Datos en orden descendente; n comparaciones
LeerNúmero(x);
Min = x; Max= x;
|     |     |     |     | Caso | peor: |     |     |     |     |
| --- | --- | --- | --- | ---- | ----- | --- | --- | --- | --- |
while (LeerNumero(x)) {
Que el 1er número sea el menor; 2n comparaciones
if (Min > x)
Min = x;
n
| else if (Max < x)  |          |     |     | Caso | medio: | T   | (n) =  | Comp | (i) |
| ------------------ | -------- | --- | --- | ---- | ------ | --- | ------- | ---- | --- |
|                    | Max = x; |     |     |      |        |     |         | med  |     |
i=1
}
| }    |     |          |         |     |         |      | Para cada nº leído |         |     |
| ---- | --- | -------- | ------- | --- | ------- | ---- | ------------------ | ------- | --- |
| Comp | (i) | = 1 p[x | = min(a |     | ...a )] |  2 | (1 p[x            | = min]) |     |
|      | med |          |         | 1   | i       |      |                    |         |     |
Si es el mínimo 1 comparación, sino son 2 comparaciones
|     | 1   | 1   | 1   |     |     |     | 1   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
n
| = 1 |  2 (1 | ) = 2 |    |  T | (n) | = (2 |  ) = 2n |  logn |     |
| ---- | -------- | ----- | --- | --- | --- | ----- | -------- | ------ | --- |
|      | i        | i     | i   |     | med |       | i        |        |     |
i=1
Ejemplos del cálculo del caso medio

MinMax
|     |     |     |     |     | Procedure |      | MinMax2  |        | (VAR | Min,     | Max: Integer); |
| --- | --- | --- | --- | --- | --------- | ---- | -------- | ------ | ---- | -------- | -------------- |
|     |     |     |     |     | VAR       | x,y: | Integer; | Salir: |      | Boolean; |                |
Cada 2 números, se hacen siempre
Begin
3 comparaciones:
|     |     |     |     |     | if LeerNúmero(x) |     |     |     | then |     |     |
| --- | --- | --- | --- | --- | ---------------- | --- | --- | --- | ---- | --- | --- |
3
Begin
| T (n) | =   |  n |  2 |     | Min   |                  | := x;         | Max:=  | x; y | := x; |     |
| ----- | --- | --- | --- | --- | ----- | ---------------- | ------------- | ------ | ---- | ----- | --- |
|       |     |     |     |     | Salir |                  | :=            | False; |      |       |     |
| med   | 2   |     |     |     |       |                  |               |        |      |       |     |
|       |     |     |     |     | while |                  | LeerNumero(x) |        |      | do    |     |
|       |     |     |     |     |       | if LeerNumero(y) |               |        |      | then  |     |
Si sólo tenemos un número
|     |     |     |     | 1   | if x | < y | then | begin  |     |      |     |
| --- | --- | --- | --- | --- | ---- | --- | ---- | ------ | --- | ---- | --- |
|     |     |     |     |     | 2    | if  | Min> | x then | Min | :=x; |     |
en vez de 2; si n es impar
|     |     |     |     |     |     | If  | Max | < y then | Max | :=  | y   |
| --- | --- | --- | --- | --- | --- | --- | --- | -------- | --- | --- | --- |
3
end
2n-logn
|     |     |     |     |     | else | begin |     |     |     |     |     |
| --- | --- | --- | --- | --- | ---- | ----- | --- | --- | --- | --- | --- |
3n/2
|     |     |     |     |     | 2   | If  | Min | > y then | Min | :=  | y;  |
| --- | --- | --- | --- | --- | --- | --- | --- | -------- | --- | --- | --- |
n
|     |     |     |     |     |     | If  | Max | < x then | Max | :=  | x   |
| --- | --- | --- | --- | --- | --- | --- | --- | -------- | --- | --- | --- |
3
end
|     |     |     |     |     |        | else | begin |          |     |     |     |
| --- | --- | --- | --- | --- | ------ | ---- | ----- | -------- | --- | --- | --- |
|     |     |     |     |     | if Min |      | > x   | then Min | :=  | x;  |     |
|     |     |     |     |     | if Max |      | < x   | then Max | :=  | x   |     |
hoja de cálculo
end
End
End;
Ejemplos del cálculo del caso medio

Búsqueda binaria
| int BúsqBinaria |             |                 | (int | A[n],           | int    | x)   | {      |     |        |                  |                |
| --------------- | ----------- | --------------- | ---- | --------------- | ------ | ---- | ------ | --- | ------ | ---------------- | -------------- |
| bool            | encontrado  |                 |      | = false         | , izq, | der, | mitad; |     |        |                  |                |
|                 |             |                 |      |                 |        |      |        |     | Medida |                  | significativa: |
| izq             | = 0;        |                 |      |                 |        |      |        |     |        |                  |                |
| der             | = n-1;      |                 |      |                 |        |      |        |     |        |                  |                |
|                 |             |                 |      |                 |        |      |        |     | nº     | de comparaciones |                |
| while           | ((izq<=der) |                 |      | && !encontrado) |        |      | {      |     |        |                  |                |
|                 | mitad       | =               | (izq | + der)          | / 2;   |      |        |     |        |                  |                |
|                 | if          | (x == A[mitad]) |      |                 |        |      |        |     |        |                  |                |
|                 |             | encontrado      |      |                 | = 1;   |      |        |     |        |                  |                |
|                 | else        | if              | (x < | A[mitad])       |        |      |        |     |        |                  |                |
|                 |             |                 | der  | = mitad         |        | – 1; |        |     |        |                  |                |
else
|     |     |     | izq | = mitad |     | + 1; |     |     |     |     |     |
| --- | --- | --- | --- | ------- | --- | ---- | --- | --- | --- | --- | --- |
}
| return |     | encontrado; |     |     |     |     |     |     |     |     |     |
| ------ | --- | ----------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
}
| Caso |     | mejor: |     | (x=A[N |     | div | 2]) | →   | 1 comparación |     |     |
| ---- | --- | ------ | --- | ------ | --- | --- | --- | --- | ------------- | --- | --- |
logn
| Caso |     | peor: |     | T   | (n) | =   |  2 = | 2log | n  | O(log | n)  |
| ---- | --- | ----- | --- | --- | --- | --- | ----- | ---- | --- | ----- | --- |
i=1
|      |     |        |     |     |     |     |     |     |     | En  | n: 1/(n) |
| ---- | --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | -------- |
| Caso |     | medio: |     |     |     |     |     |     |     |     |          |
CasosFavorables
|     |     |     |     |     |               |     |     |     |     | En  | n/2: 1/((n)/2)=2/(n) |
| --- | --- | --- | --- | --- | ------------- | --- | --- | --- | --- | --- | -------------------- |
|     |     |     |     |     | CasosPosibles |     |     |     |     | En  | n/4: 1/((n)/4)=4/(n) |
…
Algoritmos de búsqueda

Búsqueda binaria
| Caso | medio: |     |     |     |     |     |     |     |     |     |
| ---- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
CasosFavorables
|     |     |     |     |     |     |     |     | En n:   | 1/(n)           |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ------- | --------------- | --- |
|     |     |     |     |     |     |     |     | En n/2: | 1/((n)/2)=2/(n) |     |
CasosPosibles
|     |     |     |     |     |     |     |     | En n/4: | 1/((n)/4)=4/(n) |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ------- | --------------- | --- |
…
i1
2
| El bucle | se  | repite i veces | (log | n veces) | con | probabilidad: |     |     |     |     |
| -------- | --- | -------------- | ---- | -------- | --- | ------------- | --- | --- | --- | --- |
n
log n 2i1

|     |     |  T | (n) = 2 | i   |     |     |     |     |     |     |
| --- | --- | --- | ------- | --- | --- | --- | --- | --- | --- | --- |
n
i=1
|     |     |     |     | log | n   |     | log | n   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     |     |     | 2   |     |     | 1   |     |     |     |
 
|     |     |     |       |     |     | i  1 |     |     | i   |     |
| --- | --- | --- | ----- | --- | --- | ----- | --- | --- | --- | --- |
|     |     | T ( | n ) = |     | i  | 2     | =   | i  | 2 = |     |
|     |     |     |       | n   |     |       | n   |     |     |     |
|     |     |     |       | i = | 1   |       | i = | 1   |     |     |
Aplicando la serie finita nº 6
|     | 1   |     |     |     |     | 2   |     |     |     | 1   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
logn1
| =   | [(logn1)2 |     |     |    | 2] = | [(logn1)n |     | 1] | = 2logn2 |     |
| --- | ----------- | --- | --- | --- | ---- | ----------- | --- | --- | ---------- | --- |
|     | n           |     |     |     |      | n           |     |     |            | n   |
|     |             |     |     |  T | (n)  | O(log      | n)  |     |            |     |
Ejemplos del cálculo del caso medio

Recapitulando
| Algoritmos | de Búsqueda |     |     |     |
| ---------- | ----------- | --- | --- | --- |
• Pertenece1
| • Pertenece2 |            | Algoritmos | de Ordenación |     |
| ------------ | ---------- | ---------- | ------------- | --- |
| • Búsqueda   | del Máximo |            |               |     |
• Burbuja
• MinMax1
|     |     | • Inserción | Directa |     |
| --- | --- | ----------- | ------- | --- |
• MinMax2
| • Búsqueda | Binaria | • Selección | Directa  |        |
| ---------- | ------- | ----------- | -------- | ------ |
|            |         | • Inserción | Binaria  |        |
|            |         | • Odenación | mediante | mezcla |
Ejercicios
• Heapsort
al final del
• Quicksort
tema
Especificación formal de los algoritmos de ordenación:
Q  {1  N AND i,j {0..N-1}  i ≠ j  V[i] ≠ V[j] AND i {0..N-1} U[i] = V[i]}
R  { ( i {0..N-2},( V[i]  V[i+1]  AND    {0..N-1}, V[i] = U[] ) }
Ejemplos del cálculo del caso medio

Burbuja
|     |     | Tamaño del problema: |     |     | Tamaño del vector. N |     |     |     |     |     |
| --- | --- | -------------------- | --- | --- | -------------------- | --- | --- | --- | --- | --- |
Burbuja:
Medida significativa: Nº de comparaciones vs. Nº de movimientos
for (i=1; i < N; i++) {
|     |     | Nº de | comparaciones: |     | (v[j] | > v[j+1]): |     |     |     |     |
| --- | --- | ----- | -------------- | --- | ----- | ---------- | --- | --- | --- | --- |
for (j=0; j < N-i; j++) {
if (V[j] > V[j+1]) {
aux = V[j];
V[j] = V[j+1];
V[j+1] = aux;
|     |     |      |     | n1 | ni | n1    |     |     |     |     |
| --- | --- | ---- | --- | --- | --- | ------ | --- | --- | --- | --- |
|     |     | T(n) | =   |     | 1=  | (n i) |     | =   |     |     |
|     |     |      |     |   |    |        |     |     |     |     |
}
}
|     |     |     |     | i=1 | j=1 | i=1 |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
}
|     |       |      |       |     | (n   | 1)  n |     | (n  1) |  n   |     |
| --- | ----- | ---- | ----- | --- | ----- | ------ | --- | ------- | ----- | --- |
|     |       | = (n |  1)  |  n |      |        | =   |         |       |     |
|     |       |      |       |     |       | 2      |     | 2       |       |     |
|  T | (n)  | O(n  | 2 ),T | (n) |  (n | 2 )    |    | T (n)   |  (n | 2 ) |
Algoritmos de ordenación

Burbuja
|     |     | Nº de | movimientos |     |     |           |     |            |     |           |     |                 |     |
| --- | --- | ----- | ----------- | --- | --- | --------- | --- | ---------- | --- | --------- | --- | --------------- | --- |
|     |     |       |             |     |     | (lecturas | o   | escrituras | en  | setencias |     | de asignación): |     |
Procedure:
Caso mejor:
for (i=1; i < N; i++) {
|     |     |     |     |     |     |     |     |    | , v |    | v   |                 |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --------------- | --- |
|     |     |     |     |     |     |     |     |     | j   | [j] |     | [j 1] T(n) = 0 |     |
for (j=0; j < N-i; j++) {
if (V[j] > V[j+1]) {
Caso peor:
aux = V[j];
V[j] = V[j+1];
V[j+1] = aux;
|     |     |     |     |     |      | n     |  (n |  1) |     |       |     |       |     |
| --- | --- | --- | --- | --- | ---- | ----- | ---- | ---- | --- | ----- | --- | ----- | --- |
|     |     |     |     |     |      |       |      |      | T   | ( n ) |    | O ( n | 2 ) |
|     |     |     |     | T   | (n ) | = 3  |      |      |     |       |     |       |     |
}
2
}
| }   |      |        |     |      |     | n        |     |      |     |       |     | n 1 n i |     |
| --- | ---- | ------ | --- | ---- | --- | -------- | --- | ---- | --- | ----- | --- | --------- | --- |
|     |      |        |     |      |     |         |     |      |     |       |     |         |     |
|     | Caso | medio: | T   | (n ) | =   | (T (i)·P |     | (i)) |     | T ( n | ) = |           | 3 p |
|     |      |        |     |      |     |          |     |      |     |       |     | i=1 j =1  |     |
i=1
T(i) es 3, se harán 3 asignaciones con probabilidad P.
| P   | es la probabilidad de que |     |     |     | v[j] > v[j+1]. |     |     |     |     |     |     |     |     |
| --- | ------------------------- | --- | --- | --- | -------------- | --- | --- | --- | --- | --- | --- | --- | --- |
Si no hay elementos repetidos P= 1/2 (ó es menor ó es mayor), si hubiese
elementos repetidos P sería 1/3 (ó es menor ó es mayor ó es igual).
|     |      | n1   | ni | 3   | 3 n1 |         |     | 3n  (n |  1) |     |      |       |        |
| --- | ---- | ----- | --- | --- | ----- | ------- | --- | ------- | ---- | --- | ---- | ----- | ------ |
|     | T (n | ) =  |    | =   |      | (n  i) | =   |         |      |    | T (n | )  O | (n 2 ) |
|     |      |       |     | 2   | 2     |         |     | 4       |      |     |      |       |        |
|     |      | i=1   | j=1 |     | i=1   |         |     |         |      |     |      |       |        |
Es exactamente la mitad de la función T(n) en el caso peor.
Algoritmos de ordenación

Selección directa
En cada paso (i=1…n-1) este método busca el mínimo elemento del subvector
a[i…n] y lo intercambia con el elemento en la posición i. Se ajusta a un esquema
de algoritmo voraz, selecciona el mínimo de todos los candidatos y lo va
insertando en la solución, que en este caso viene siendo el mismo vector, para
optimizar el espacio.
for (i=0; i < N-1; i++) {
k = i;
Min = V[i];
for (j=i+1; j<N; j++) {
Posición Posición
ordenado
if (V[j] < Min) {
final inicial
k = j;
i j
Min = V[j];
}
desordenado
}
V[k] = V[i];
V[i] = Min;
}
Algoritmos de ordenación

Selección directa
for (i=0; i < N-1; i++) {
k = i;
|     |     |     |     |     | Posición  | Posición  |     |     |
| --- | --- | --- | --- | --- | --------- | --------- | --- | --- |
ordenado
| Min = V[i];  |     |     |     |     | final | inicial |     |     |
| ------------ | --- | --- | --- | --- | ----- | ------- | --- | --- |
for (j=i+1; j<N; j++) {
|     |     |     |     |     | i   | j   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
if (V[j] < Min) {
| k = j; |     |     |     |     |     | desordenado |     |     |
| ------ | --- | --- | --- | --- | --- | ----------- | --- | --- |
Min = V[j];
| }             | Tamaño del problema: viene determinado por la  |     |                                            |     |     |     |     |     |
| ------------- | ---------------------------------------------- | --- | ------------------------------------------ | --- | --- | --- | --- | --- |
| }             | variable N                                     |     | que indica el número de elementos que hay  |     |     |     |     |     |
| V[k] = V[i];  | en el vector.                                  |     |                                            |     |     |     |     |     |
V[i] = Min;
}
|     | Medida significativa: |     |     | Nº de comparaciones (v[j]<Min) |     |     |     |     |
| --- | --------------------- | --- | --- | ------------------------------ | --- | --- | --- | --- |
El nº de comparaciones es independiente del orden de los elementos
n1 ni n1
|     |     |     |     |     | (n  1) |  n | (n  1) |  n |
| --- | --- | --- | --- | --- | ------- | --- | ------- | --- |
 
| T(n) = | 1=  | (ni) | = (n |  1)  | n  | =   |     |     |
| ------ | --- | ----- | ---- | ------ | --- | --- | --- | --- |
|        |     |       |      |        | 2   |     | 2   |     |
i=1 j=1 i=1
(n2
|     |     |    | T (n) |     | )   |     |     |     |
| --- | --- | --- | ----- | --- | --- | --- | --- | --- |
Algoritmos de ordenación

Selección directa
for (i=0; i < N-1; i++) {
|     |     |     | Medida |     | significativa: |     |     |     |     |             |     |           |     |
| --- | --- | --- | ------ | --- | -------------- | --- | --- | --- | --- | ----------- | --- | --------- | --- |
|     |     |     |        |     |                |     |     | Nº  | de  | movimientos |     | (lecturas | o   |
k = i;
|     |     |     | escrituras |     | en  | sentencias |     | de asignación) |     |     |     |     |     |
| --- | --- | --- | ---------- | --- | --- | ---------- | --- | -------------- | --- | --- | --- | --- | --- |
Min = V[i];
| for (j=i+1; j<N; j++) {  |     |     | Caso | mejor: |     |         |     |          |     |     |             |     |     |
| ------------------------ | --- | --- | ---- | ------ | --- | ------- | --- | -------- | --- | --- | ----------- | --- | --- |
|                          |     |     |      |        |     | Siempre |     | es falso | que |     | V[j] < Min: |     |     |
if (V[j] < Min) {
k = j;
| Min = V[j]; |     |     |     |     |     | n1 |     |     |     |     |     |     |     |
| ----------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

|     |     |     |     | T (n) | =   | 3   | = 3 |  (n  | 1)  | T   | (n)   | (n) |     |
| --- | --- | --- | --- | ----- | --- | --- | --- | ------ | ---- | --- | ------- | --- | --- |
}
i=1
}
Caso peor: Siempre es cierto que V[j] < Min:
V[k] = V[i];
V[i] = Min;
}
|     |     |     |     | n1 | ni |     | n1 |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
(n 1)n
|     |     |       |     |    |    |     |    |        |     |     |           |     |     |
| --- | --- | ----- | --- | --- | --- | --- | --- | ------ | --- | --- | --------- | --- | --- |
|     |     | T (n) | =   | (3 |     | 1)  | =   | (3 (n |    | i)) | = 3(n 1) |    | =   |
2
|     |     |     |     | i=1 |     | j=1 | i=1 |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
1
|     |     |     |     | 2      |     |     |     |         |     | 2   |     |     |     |
| --- | --- | --- | --- | ------ | --- | --- | --- | ------- | --- | --- | --- | --- | --- |
|     |     | =   | (n | 5n6) |     | T  |     | (n)O(n |     |     | )   |     |     |
peor
2
Caso medio: Observa que el bucle interno es la búsqueda de un mínimo
| entre los | n-i | elementos |     | que | están, | aún, | desordenados. |     |     |     |     |     |     |
| --------- | --- | --------- | --- | --- | ------ | ---- | ------------- | --- | --- | --- | --- | --- | --- |
Algoritmos de ordenación

Selección directa
Caso medio: P es la probabilidad de que (v[j] < Min) sea verdadero. ½ , 1/3, ¼,
…..
|     |            |      | n1   |     | ni |      |     |     |     |          |           |           |         |     |     |
| --- | ---------- | ---- | ----- | --- | --- | ---- | --- | --- | --- | -------- | --------- | --------- | ------- | --- | --- |
|     |            |      |      |     |    |      |     |     |     |          | Posición  | Posición  |         |     |     |
|     | T          | (n ) | =     | (3  |    | (1  | p ) |     |     | ordenado |           |           |         |     |     |
|     |            |      |       |     |     |      |     |     |     |          | final     |           | inicial |     |     |
|     |            |      | i=1   |     | j=1 |      |     |     |     |          | i         |           | j       |     |     |
|     | CasosFavor |      | ables |     | 1   | 1 1  |     | 1   |     |          |           |           |         |     |     |
| p   | =          |      |       |     | = ó | ó    | ó  |     |     |          |           |           |         |     |     |
desordenado
|     |     | CasosPosib | les   |     | 2   | 3 4 | n   | i 1 |      |     |         |     |           |     |     |
| --- | --- | ---------- | ----- | --- | --- | --- | --- | ----- | ---- | --- | ------- | --- | --------- | --- | --- |
|     |     |            | n1  |     | ni | 1   |    | ni   | 1    | 1   | 1 1     | 1   |           |     |     |
|     |     |           |      |    |     |     |    |      |      |     |         |     |           |     |     |
| T   | (n) | =          | 3     |    |     |     |     |       |      | =  |  ...  |     | = log(ni |     | 1) |
|     |     |            |      |     |     |     |    |       |      |     |         |     |           |     |     |
|     |     |            |       |     | j   |  1 |     |       | j 1 | 2   | 3 4 ni |     | 1        |     |     |
|     |     |            |      |     |     |     |    |       |      |     |         |     |           |     |     |
|     |     |            | i=1   |     | j=1 |     |     | j=1   |      |     |         |     |           |     |     |
Serie nº 8
|     |      | n1 | n1 |         |     |     |     |     |     |     |     |     |     |     |     |
| --- | ---- | --- | --- | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |      |    |    |         |     |     |     |     |     |     |     |     |     |     |     |
|     | T(n) | =   | 3  | log(ni |     | 1) |     |     |     |     |     |     |     |     |     |
|     |      | i=1 | i=1 |         |     |     |     |     |     |     |     |     |     |     |     |
n n
|     |     |     |     |     |     |     | lognlog(n1)log(n2)...log(2) |     |     |     |     |     | = logi | = nlogn |     |
| --- | --- | --- | --- | --- | --- | --- | --------------------------------- | --- | --- | --- | --- | --- | ------- | --------- | --- |
2
i=2
Serie nº 9
n
T (n) = 3(n 1)  nlogn  = 2.5n 3 nlog n  T (n)O(nlog n)
med
2
Algoritmos de ordenación

Inserción directa
ordenado
| Void ordena | (int V[],     | int N) { |     |     |     | v[i] |     |     |     |     |
| ----------- | ------------- | -------- | --- | --- | --- | ---- | --- | --- | --- | --- |
| for(i =     | 1; i< N; i++) | {        |     |     |     |      |     |     |     |     |
i
desordenado
| X = V[i]; | // centinela   |     |          |                |     |       |               |     |          |     |
| --------- | -------------- | --- | -------- | -------------- | --- | ----- | ------------- | --- | -------- | --- |
|           |                |     | • Medida | significativa: |     | Nº de | comparaciones |     | (x<v[j]) |     |
| j = i -   | 1; enc= false; |     |          |                |     |       |               |     |          |     |
while (j≥0 && !enc) { • Caso mejor:  La comparación es “false”.
| if(X | < V[j] ) { |     |     |     |     |     |     |     |     |     |
| ---- | ---------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
N 1
|     | V[j+1]  | = V[j]; |     |     |       |     |        |       |         |      |
| --- | ------- | ------- | --- | --- | ----- | --- | ------ | ----- | ------- | ---- |
|     |         |         |     |     | T (n) | =  | 1 = (N | 1)  | T (n)  | (n) |
|     | j = j - | 1; }    |     |     |       |     |        |       |         |      |
i=1
| else   | enc=true; | } //while |        |         |     |           |     |       |             |     |
| ------ | --------- | --------- | ------ | ------- | --- | --------- | --- | ----- | ----------- | --- |
|        |           |           | • Caso | peor:   |     |           |     |       |             |     |
| V[j+1] | = X;      |           |        |         |     |           |     |       |             |     |
|        |           |           |        | N1 i   | N1 | (n)(n1) |     | n2 n |             |     |
|        |           |           | T(n)   | =  1= |    | i =       |     | =     | T(n)O(n2) |     |
} //for
|     |     |     |             |                   |     |     | 2   | 2   |     |     |
| --- | --- | --- | ----------- | ----------------- | --- | --- | --- | --- | --- | --- |
| }   |     |     |             | i=1 j=1           | i=1 |     |     |     |     |     |
|     |     | •   | Caso medio: | mientras X<V[j].  |     |     |     |     |     |     |
Algoritmos de ordenación

Inserción directa
ordenado
| Void ordena |       | (int V[], | int | N)  | {   |     |     |     |     |     |     | v[i] |     |     |     |     |     |
| ----------- | ----- | --------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- | --- | --- | --- | --- | --- |
| for(i =     | 1; i< | N; i++)   | {   |     |     |     |     |     |     |     |     |      |     |     |     |     |     |
i
desordenado
| X =   | V[i]; | // centinela |        |     |     |     |             |     |                |     |     |     |                  |     |          |     |     |
| ----- | ----- | ------------ | ------ | --- | --- | --- | ----------- | --- | -------------- | --- | --- | --- | ---------------- | --- | -------- | --- | --- |
|       |       |              |        |     |     | •   | Medida      |     | significativa: |     |     |     |                  |     |          |     |     |
|       |       |              |        |     |     |     |             |     |                |     |     | Nº  | de comparaciones |     | (x<v[j]) |     |     |
| j = i | - 1;  | enc=         | false; |     |     |     |             |     |                |     |     |     |                  |     |          |     |     |
| while | (j≥0  | && !enc)     |        | {   |     |     |             |     |                |     |     |     |                  |     |          |     |     |
|       |       |              |        |     |     | •   | Caso medio: |     |                |     |     |     |                  |     |          |     |     |
if(X < V[j] ) { • Hay i huecos posibles y cualquiera de ellos puede
ser el adecuado (equiprobables): P(i)=1/i .
|     |     | V[j+1]  | = V[j]; |     |     |     |                                                    |     |     |     |     |     |     |     |     |     |     |
| --- | --- | ------- | ------- | --- | --- | --- | -------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     |         |         |     |     | •   | Y el número de comparaciones (T(i))  pueden ser 1  |     |     |     |     |     |     |     |     |     |     |
|     |     | j = j - | 1;      | }   |     |     |                                                    |     |     |     |     |     |     |     |     |     |     |
ó 2 ó 3 ó 4…... ó i  hasta que encuentre dónde
| else    | enc=true; |     | }   | //while |     |     | insertar la X: T(i)=j . |     |      |     |     |     |         |     |       |     |     |
| ------- | --------- | --- | --- | ------- | --- | --- | ----------------------- | --- | ---- | --- | --- | --- | ------- | --- | ----- | --- | --- |
| V[j+1]  | = X;      |     |     |         |     |     |                         |     |      |     |     |     |         |     |       |     |     |
|         |           |     |     |         |     |     |                         |     |      |     | N1 |     |         |     | N1   | i   |     |
|         |           |     |     |         |     | N1 | i                       |     |      |     |     | 1   | 2 3     | i   |       |     | 1   |
|         |           |     |     |         |     |   |                         |     |      |     |    | (  |  ... |     | ) =  |    | j  |
| } //for |           |     |     | T(n)    |     | =   | T(i)                   |     | p(i) | =   |     |     |         |     |       |     |     |
|         |           |     |     |         |     |     |                         |     |      |     |     | i   | i i     | i   |       |     | i   |
|         |           |     |     |         |     | i=1 | j=1                     |     |      |     | i=1 |     |         |     | i=1   | j=1 |     |
}
|      | N11 |     | i  | N11 |     |     | (1i)i |    | 1   | N1   |     | 1 (N2 |  N 2) |     |     |           |     |
| ---- | ----- | --- | --- | ----- | --- | --- | ------ | --- | --- | ----- | --- | ----- | ------- | --- | --- | --------- | --- |
|      |     |    | j  |      |     |     |        |     |     |      |     |       |         |     |     | (n)O(n2) |     |
| T(n) | =     |     |     | =     |    |    |        |    | =   | (1i) |     | =     |         | T  |     |           |     |
|      |       |    |    |       |     |     |        |     |     |       |     |       |         |     | med |           |     |
|      |       | i   |     |       | i  |     | 2      |     | 2   |       |     | 2     | 2       |     |     |           |     |

|     | i=1 |  j=1 |    | i=1 |     |     |     |     |     | i=1 |     |     |     |     |     |     |     |
| --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Algoritmos de ordenación

Inserción directa
Void ordena (int V[], int N) { • Medida significativa: Nº de sentencias de asignación
|         |     |       |      |     |     |     | (Movimientos, |     |     | lecturas |     | o   | escrituras |     | en el | vector) |     |     |
| ------- | --- | ----- | ---- | --- | --- | --- | ------------- | --- | --- | -------- | --- | --- | ---------- | --- | ----- | ------- | --- | --- |
| for(i = | 1;  | i< N; | i++) | {   |     |     |               |     |     |          |     |     |            |     |       |         |     |     |
N1
| X = | V[i]; | // centinela |     |     |     |     |      |        |     |      |     |    |             |     |     |     |     |          |
| --- | ----- | ------------ | --- | --- | --- | --- | ---- | ------ | --- | ---- | --- | --- | ----------- | --- | --- | --- | --- | -------- |
|     |       |              |     |     |     | •   | Caso | mejor: |     | T(n) |     | =   | 2=2(n1)T |     |     |     |     | (n)(n) |
mejor
| j = i | - 1; | enc= | false; |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |
| ----- | ---- | ---- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
i=1
|        |           |        |       |           |     | •   | Caso  | peor:         |           | las     | comparaciones |         |       |         | son      | ciertas |              | siempre. |
| ------ | --------- | ------ | ----- | --------- | --- | --- | ----- | ------------- | --------- | ------- | ------------- | ------- | ----- | ------- | -------- | ------- | ------------ | -------- |
| while  | (j≥0      | &&     | !enc) | {         |     |     |       |               |           |         |               |         |       |         |          |         |              |          |
|        |           |        |       |           |     |     | En    | el bucle      |           | interno |               | se      | hacen |         | tantas   |         | asignaciones |          |
| if(X   | <         | V[j] ) | {     |           |     |     | como  | comparaciones |           |         |               | -       | 1(la  | última) |          |         |              |          |
|        |           |        |       |           |     |     |       |               | n1       |         | i1           |         |       |         | n1      |         |              |          |
|        |           | V[j+1] | =     | V[j];     |     |     |       |               |          |         |              |         |       |         |         |         |              |          |
|        |           |        |       |           |     |     | T (n) | =             |           | (2     |               | 1) =2(n |       |        | 1)      | (i      |  1)         | =        |
|        |           |        |       |           |     |     |       |               | i=1       |         | j=1           |         |       |         | i=1      |         |              |          |
|        |           | j = j  | - 1;  | }         |     |     |       |               |           |         |               |         |       |         |          |         |              |          |
|        |           |        |       |           |     |     |       |               |           | (n      | 1)(n        |         |      | 2)      | (n 1)(n |         |             | 2)       |
| else   | enc=true; |        |       | } //while |     |     | = 2(n | 1)           |           |        |               |         |       |         | =        |         |              |         |
|        |           |        |       |           |     |     |       |               |           |         |               | 2       |       |         |          | 2       |              |          |
| V[j+1] | =         | X;     |       |           |     |     |       |               |           |         |               |         |       |         |          |         |              |          |
|        |           |        |       |           |     |     |      | T             | (n)O(n2) |         |               |         |       |         |          |         |              |          |
} //for
max
|     |     |     |     |     |     | •   | Caso | medio: |     |     | Se hace un movimiento menos que las  |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | ---- | ------ | --- | --- | ------------------------------------ | --- | --- | --- | --- | --- | --- | --- |
}
comparaciones.
La última comparación es “false”.
|     | N11 |     | i  | N11 |     | (1i)i |     |     | 1   | N1 |     | 1   | (N2 |  N | 2) |     |     |     |
| --- | ----- | --- | --- | ----- | --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

|      |   |      | j1= |    |     |     |     |      |     | (1i) |     |     |     |     |      |     |     | (n)O(n2) |
| ---- | --- | ----- | ----- | --- | --- | --- | --- | ---- | --- | ------ | --- | --- | --- | --- | ---- | --- | --- | --------- |
| T(n) | =   |       |       |     |    |    |     | 1= |     |        |     | =   |     |     | 1T |     |     |           |
|      |     |      |      |     |     |     |     |      |     |        |     |     |     |     |      |     |     |           |
|      |     | i     |       |     |     | i   | 2   |      | 2   |        |     | 2   |     | 2   |      |     | med |           |
|      |     |       |       |     |    |     |     |     |     |        |     |     |     |     |      |     |     |           |
|      | i=1 |  j=1 |      |     | i=1 |     |     |      |     | i=1    |     |     |     |     |      |     |     |           |
Algoritmos de ordenación

Inserción binaria
ordenado
for(i=1; i< N; i++) {
Izq De i
X = V[i];
n-i veces
Izq = 0;
Der = i-1;
desordenad
while (Izq <= Der) {
o
Medio = (Izq + Der)/2;
if (X < V[Medio])
log i veces
Der = Medio - 1;
busca
else
Izq = Medio + 1;
}
for(j = i - 1; j >= Izq; j--) {
V[j+1] = V[j]; Izq veces.
}
Va desplazando hasta Izq
V[Izq] = X ;
}
Medida saignificativa: Nº de comparaciones (x<V[Medio]).
Bucle while: log i veces
N n

T(n) = logi  nlogn   T(n)(nlogn)
2
i=2

Inserción binaria
for(i=1; i< N; i++) {
ordenado
X = V[i];
n-i veces
|     |     |     |     |     |     |     |     |     |     | Izq |     | De  |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
i
Izq = 0;
Der = i-1;
while (Izq <= Der) {
desordenad
Medio = (Izq + Der)/2;
o
|     | if (X < V[Medio]) |     |     |     | log | i veces |     |              |     |     |     |         |       |     |
| --- | ----------------- | --- | --- | --- | --- | ------- | --- | ------------ | --- | --- | --- | ------- | ----- | --- |
|     |                   |     |     |     |     |         |     | ≈ insercción |     |     |     | directa | * 1/n |     |
|     | Der = Medio -     |     | 1;  |     |     |         |     |              |     |     |     |         |       |     |
busca
else
|     |     |     |     |     |     |     |     | Desde |     | i-1 | hasta | Izq | (≡j) |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ----- | --- | --- | ----- | --- | ---- | --- |
Izq = Medio + 1;
}
for(j = i - 1; j >= Izq; j--) {
n veces
V[j+1] = V[j];
| }   |     |     |     |     |               |     |     | Izq |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     |     |     |     | va colocando  |     |     |     |     |     |     |     | i   |     |
V[Izq] = X ;
hasta Izq
}
Medida significativa: Nº de movimientos (deben ser los mismos que en
|     | “inserción | directa”) |     |     |     |     |     |     |     |     |     |     |     |     |
| --- | ---------- | --------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
N
2
|     | Caso mejor: | (ya        | ordenado) |               | T(n)  | =    | =   | 2(n1) |        |    | T(n)O(n) |     |       |            |
| --- | ----------- | ---------- | --------- | ------------- | ----- | ---- | --- | ------- | ------ | --- | --------- | --- | ----- | ---------- |
|     |             |            |           |               |       | i=2  |     |         | n1    |     | i         |     |       |            |
|     |             |            |           |               |       |      |     | T(n)    | = (2 |     | 1)       | =   |       |            |
|     | Caso peor:  | (ordenados |           | inversamente) |       |      |     |         |        |     |           |     |       |            |
|     |             |            |           |               |       |      |     |         | i=1    |     | j=1       |     |       |            |
| n1 |             |            | (n 1)(N  |               | 11) |      |     | N 2     |        | N   | 1         |     |       |            |
| (2 |             |            |           |               |       |      |     |         |        |     |           | 2   |       | T(N)O(N2) |
| =   | i) = 2(N   | 1)       |           |               |       | = 2N | 2  |        |       | =   | (N        | 3N | 4)  |            |
|     |             |            |           | 2             |       |      |     | 2       |        | 2   | 2         |     |       |            |
i=1

|     |     |     |     |     | Inserción binaria – |     |     |     |     |     |     |     |     | caso medio |     |     |
| --- | --- | --- | --- | --- | ------------------- | --- | --- | --- | --- | --- | --- | --- | --- | ---------- | --- | --- |
ordenado
for(i=1; i< N; i++) {
| X = V[i]; |     |     |     |     |     |     |     | Izq |     | De  |     |     | i   |     |     |     |
| --------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Izq = 0;
Der = i-1;
| while (Izq <= Der) { |                        |     |     |      |        |     |     |     |     |     |     | desordenad |     |     |     |     |
| -------------------- | ---------------------- | --- | --- | ---- | ------ | --- | --- | --- | --- | --- | --- | ---------- | --- | --- | --- | --- |
|                      | Medio = (Izq + Der)/2; |     |     |      |        |     |     |     |     |     |     |            |     | o   |     |     |
|                      |                        |     |     | Caso | medio: |     |     |     |     |     |     |            |     |     |     |     |
if (X < V[Medio])
|     | Der = Medio - |     | 1;  |     |     |     |     |     |     |     |     |     |     |     |     |     |
| --- | ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
n1
|     | else |     |     | Mov | = 2(n | 1) |   | Mov |     | (s) |     |     |     |     |     |     |
| --- | ---- | --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |      |     |     |     | med   |     |     |     | med |     |     |     |     |     |     |     |
Izq = Medio + 1;
i=1
}
|     |     |     |     |     |     |     |     |     |     |     |     | 1   |     |     |     | 1   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     |     |     |     |     |     |     |    |     |     |    |     |    |     |    |     |
Mov(s) = 0,1,2,...,i 1;P Mov(s) = 0 = ;P Mov(s) = k = ;k =1,...,i
| for(j = i - |     | 1; j >= Izq; j--) { |     |     |     |     |     |     |     |     |     |     |     |     |     |     |
| ----------- | --- | ------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|             |     |                     |     |     |     |     |     |     |     |     |     | i   |     |     |     | i   |
V[j+1] = V[j];
|     |     |     |     |     | n   | i1 |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
1
| }   |     |     |     |      | (2 | (i |     |        |     |      |         |     |     |         |      |     |
| --- | --- | --- | --- | ---- | ---- | --- | --- | ------ | --- | ---- | ------- | --- | --- | ------- | ---- | --- |
|     |     |     |     | T(n) | =    |     |    | j 1)p |    | 0(1 | p);T(i) |     | = i |  j 1; | p(i) | =   |
V[Izq] = X ;
i
|     |     |     |     |     | i=2 | j=1 |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
}
|     |     |     |     |      |            |     | n1 1 | (i 1)i |     |     |     | (n  | 1)(n |  2) |     |     |
| --- | --- | --- | --- | ---- | ---------- | --- | ----- | ------- | --- | --- | --- | --- | ----- | ---- | --- | --- |
|     |     |     |     | T(n) | = 2(n 1) |    |       |         | =   | 2(n | 1) |    |       |      | =   |     |
|     |     |     |     |      |            |     | i     | 2       |     |     |     |     | 2     |      |     |     |
i=1
|     |       |       |     |     |      |      |     |     |     |     | Igual | que | la    | inserción |     | directa |
| --- | ----- | ----- | --- | --- | ---- | ---- | --- | --- | --- | --- | ----- | --- | ----- | --------- | --- | ------- |
|     |       | 1     |     |     |      |      |     | 1   |     |     |       |     |       |           |     |         |
|     |       |       |     | n2  |      |      |     | (n2 |     |     |       |     |       | O(n2)    |     |         |
|     | T (n) | = (4n |    | 4  |  3n |  2) | =   |     |    | n   |  2)  |    | T (n) |           |     |         |
|     |       | 4     |     |     |      |      |     | 4   |     |     |       |     |       |           |     |         |
Algoritmos de ordenación

ALGORITMOS DE ORDENACIÓN DE VECTORES
Función T(n) en cada caso
|     |     | Comparaciones |     |     | Movimientos |     |
| --- | --- | ------------- | --- | --- | ----------- | --- |
|     | min | med           | max | min | med         | max |
Burbuja
|     |     | (n-1)n/2 |     | 0   | 3(n-1)n/4 | 3·(n-1)·n/2 |
| --- | --- | -------- | --- | --- | --------- | ----------- |
Selecc
|     |     | (n-1)n/2 |     | 3(n-1) | nlogn+2,5n-3 | (n-1)(n+6)/2 |
| --- | --- | -------- | --- | ------ | ------------ | ------------ |
directa
Inserc
|     | n-1 | (n-1)(n+2)/4 | (n-1)n/2 | 2(n-1) | (n-1)(n+2)/4 | (n-1)(n+2)/2 |
| --- | --- | ------------ | -------- | ------ | ------------ | ------------ |
directa
Inserc
nlogn-n/2
| binaria |     |     |     | 2(n-1) | (n-1)(n+2)/4 | (n-1)(n+2)/2 |
| ------- | --- | --- | --- | ------ | ------------ | ------------ |
Algoritmos de ordenación

ALGORITMOS DE ORDENACIÓN DE VECTORES
NOTACIÓN ASINTÓTICA
| MÉTODOS | Cmin  | Cmed  | Cmax  | Mmin | Mmed  | Mmax  |
| ------- | ----- | ----- | ----- | ---- | ----- | ----- |
| Burbuja | Θ(n2) | Θ(n2) | Θ(n2) | Ω(1) | O(n2) | O(n2) |
Selección
|     |       | Θ(n2) | Θ(n2) |      |          | O(n2) |
| --- | ----- | ----- | ----- | ---- | -------- | ----- |
|     | Θ(n2) |       |       | Ω(n) | O(nlogn) |       |
directa
Inserción
|     | Ω(n) | O(n2) | O(n2) | Ω(n) | O(n2) | O(n2) |
| --- | ---- | ----- | ----- | ---- | ----- | ----- |
directa
Inserción
|     |          |          |          |      | O(n2) | O(n2) |
| --- | -------- | -------- | -------- | ---- | ----- | ----- |
|     | Θ(nlogn) | Θ(nlogn) | Θ(nlogn) | Ω(n) |       |       |
binaria
Algoritmos de ordenación

Ejercicios
1
i = N;
while (i>= 1) {
logN j := 1;
do {
logN
j = j*2;
} while j < N;
i = i / 2;
}
log2n
log n
2
for (i= N; i >=1;i--) {
j = 1;
while (j <= N)
j = j*2;
}
Ejercicios

Ejercicios
3
i = N;
do {
for( j= 1; j<=i; j++)
cout << j;
i = i / 2
} while (i > 1);
7
int Auxiliar (int Num) {
for (i = 1;i<=N; i++) {
int i, j;
a = Auxiliar(i);
for (j=1; j<=a;j++)
j = 0;
b = j + a;
for (i = 1; i<= Num; i++)
}
j = j+i;
return j;
}
N

T (n) = 1 = N
auxiliar
i=1
Ejercicios
