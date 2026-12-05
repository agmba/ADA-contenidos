ALGORITMOS DE
BÚSQUEDA
Ø Pertenece1, Pertenece2
| Ø Máximo   | de un vector |     |
| ---------- | ------------ | --- |
| Ø MinMax1, | MinMax2      |     |
| Ø Búsqueda | Binaria      |     |
Especificación formal:
| Q º {x=X Λ | n = N Λ 1 £ N Λ | "iÎ {0..N-1}  i ≠ j ó V[i] ≠ V[j] }  |
| ---------- | --------------- | ------------------------------------ |
R º { $bÎ {0..n-1} tq x = V[b]  }
1

PERTENECE 1
int Pertenece1 (int A[n], int x)
A={9,3,2,7,4}, x=2
{
encontrado=0
int encontrado=0;
for (int i=0; i<n; i++)
i=0
if(x==A[i])
A={9,3,2,7,4}, x=2
encontrado=1;
encontrado=0
return encontrado;
¿x==A[3]? ¿2==9? NO
}
i=1
A={9,3,2,7,4}, x=2
encontrado=0
¿x==A[1]? ¿2==3? NO
i=2
A={9,3,2,7,4}, x=2
encontrado=0
¿x==A[2]? ¿2==2? SI
à encontrado=1
i=3
A={9,3,2,7,4}, x=2
encontrado=1
¿x==A[3]? ¿2==7? NO
i=4
A={9,3,2,7,4}, x=2
encontrado=1
¿x==A[4]? ¿2==4? NO
2

PERTENECE 2
int Pertenece2 (int A[n], int x)
A={9,3,2,7,4}, x=2
{
encontrado=0
int i=0, encontrado=0;
while (i < n && !encontrado)
i=0
{
A={9,3,2,7,4}, x=2
if(x==A[i])
encontrado=0
encontrado=1;
¿x==A[3]? ¿2==9? NO
else
i++;
i=1
}
A={9,3,2,7,4}, x=2
return encontrado;
encontrado=0
}
¿x==A[1]? ¿2==3? NO
i=2
A={9,3,2,7,4}, x=2
encontrado=0
¿x==A[2]? ¿2==2? SI
à encontrado=1
3

PERTENECE 1
int Pertenece1 (int A[n], int x)
{ Tamaño del problema: Número de elementos del vector A (n).
int encontrado=0;
Medida Significativa: Número de comparaciones con
for (int i=0; i<n; i++)
elementos del vector A.
if(x==A[i])
encontrado=1;
return encontrado; Caso Mejor = Caso Peor = Caso Medio: En todos los casos,
independientemente de la posición del elemento a buscar
}
(x), el número de comparaciones con elementos del vector A
no cambia.
A={9,3,2,7,4}, x=2
encontrado=0
¿Iteraciones bucle? Realiza n iteraciones, es decir, desde 0
i=0 hasta n-1.
A={9,3,2,7,4}, x=2
encontrado=0
𝒏%𝟏 𝒏
¿x==A[3]? ¿2==9? NO
𝑻 𝒏 = $(𝟏) =$(𝟏) = 𝒏
i=1
A={9,3,2,7,4}, x=2 𝒊"𝟎 𝒊"𝟏
encontrado=0
¿x==A[1]? ¿2==3? NO à 𝑻(𝒏) ∈ 𝜽(𝒏)
i=2
A={9,3,2,7,4}, x=2
encontrado=0
¿x==A[2]? ¿2==2? SI
à encontrado=1
i=3
A={9,3,2,7,4}, x=2
encontrado=1
¿x==A[3]? ¿2==7? NO
i=4
A={9,3,2,7,4}, x=2
encontrado=1
4
¿x==A[4]? ¿2==4? NO

PERTENECE 2
int Pertenece2 (int A[n], int x)
{ Tamaño del problema: Número de elementos del vector A (n).
int i=0, encontrado=0;
Medida Significativa: Número de comparaciones con
while (i < n && !encontrado)
elementos del vector A.
{
if(x==A[i])
encontrado=1; Caso Mejor: elemento a buscar (x) en la primera posición.
else
¿Iteraciones bucle? Realiza 1 iteración.
i++;
}
return encontrado; 𝑻 𝒏 = 𝟏
}
à 𝑻(𝒏) ∈ 𝛀(𝟏)
A={2,3,9,7,4}, x=2
encontrado=0
i=0
A={2,3,2,7,4}, x=2
encontrado=0
¿x==A[3]? ¿2==2? SI
à encontrado=1
5

PERTENECE 2
int Pertenece2 (int A[n], int x)
{ Tamaño del problema: Número de elementos del vector A (n).
int i=0, encontrado=0;
Medida Significativa: Número de comparaciones con
while (i < n && !encontrado)
elementos del vector A.
{
if(x==A[i])
encontrado=1; Caso Peor: el elemento a buscar (x) está en la última posición
del vector A, o directamente no se encuentra en el vector A.
else
i++;
¿Iteraciones bucle? Realiza n iteraciones, es decir, desde 0
}
return encontrado; hasta n-1.
}
𝒏%𝟏 𝒏
𝑻 𝒏 = $(𝟏) =$(𝟏) = 𝒏
A={9,3,2,7,4}, x=5
encontrado=0
𝒊"𝟎 𝒊"𝟏
i=0
à 𝑻(𝒏) ∈ 𝑶(𝒏)
A={9,3,2,7,4}, x=5
encontrado=0
¿x==A[3]? ¿5==9? NO
i=1
A={9,3,2,7,4}, x=5
encontrado=0
¿x==A[1]? ¿5==3? NO
i=2
A={9,3,2,7,4}, x=5
encontrado=0
¿x==A[2]? ¿5==2? NO
i=3 i=4
A={9,3,2,7,4}, x=5 A={9,3,2,7,4}, x=5
encontrado=0 encontrado=1
¿x==A[3]? ¿5==7? NO ¿x==A[4]? ¿5==4? NO
6

PERTENECE 2
int Pertenece2 (int A[n], int x)
Tamaño del problema: Número de elementos del vector A (n).
{
int i=0, encontrado=0;
| Medida  | Significativa:  | Número  | de  | comparaciones  |     | con  |
| ------- | --------------- | ------- | --- | -------------- | --- | ---- |
while (i < n && !encontrado)
elementos del vector A.
{
if(x==A[i])
Caso  Medio:  el  elemento  a  buscar  (x)  puede  estar  en
encontrado=1;
cualquiera de las posiciones y por tanto, debemos estimar la
else
i++; probabilidad de encontrarse en una posición con respecto al
tamaño del vector A.
}
return encontrado;
} ¿Iteraciones bucle? Dependerá de la posición que ocupe el
elemento a buscar (x). Si consideramos que el elemento a
buscar x=2, entonces:
A={9,3,2,7,4}, x=2
encontrado=0
| •   | Si A={2,3,9,7,4} entonces x en posición i=0, por tanto, 1 comparación |     |     |     |     |     |
| --- | --------------------------------------------------------------------- | --- | --- | --- | --- | --- |
i=0
 A={9,3,2,7,4}, x=2 • Si A={3,2,9,7,4} entonces x en posición i=1, por tanto, 2 comparaciones
 encontrado=0
| •   | Si A={3,9,2,7,4} entonces x en posición i=2, por tanto, 3 comparaciones |     |     |     |     |     |
| --- | ----------------------------------------------------------------------- | --- | --- | --- | --- | --- |
 ¿x==A[3]? ¿2==9? NO
| •   | Si A={3,9,7,2,4} entonces x en posición i=3, por tanto, 4 comparaciones |     |     |     |     |     |
| --- | ----------------------------------------------------------------------- | --- | --- | --- | --- | --- |
i=1 • Si A={3,9,7,4,2} entonces x en posición i=4, por tanto, 5 comparaciones
 A={9,3,2,7,4}, x=2
 encontrado=0 • Si A={3,9,7,4,8} entonces x en posición i=?, por tanto, 5 comparaciones
 ¿x==A[1]? ¿2==3? NO
Podemos definir p como la probabilidad de que el elemento x
i=2
se encuentre en el vector A, por tanto, esta probabilidad se
 A={9,3,2,7,4}, x=2
 encontrado=0 distribuye entre todas las posiciones de A: p/n.
 ¿x==A[2]? ¿2==2? SI
|     | 𝒑   | 𝒑   | 𝒑   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- |
à encontrado=1
| 𝑻 𝒏 | = - 𝟏 + | - 𝟐 + ⋯+ | - 𝒏 + | 𝟏 − 𝒑 - | 𝒏 = |     |
| --- | ------- | -------- | ----- | ------- | --- | --- |
|     | 𝒏       | 𝒏        | 𝒏     |         |     |     |
𝒏
| 𝒑   |            |       |           | 𝒑    |         |     |
| --- | ---------- | ----- | --------- | ---- | ------- | --- |
| = - | 𝟏 + 𝟐 + ⋯+ | 𝒏 + 𝟏 | − 𝒑 - 𝒏 = | - $𝒊 | + 𝟏 − 𝒑 | - 𝒏 |
| 𝒏   |            |       |           | 𝒏    |         |     |
7
𝒊"𝟏

PERTENECE 2
int Pertenece2 (int A[n], int x)
Tamaño del problema: Número de elementos del vector A (n).
{
int i=0, encontrado=0;
|          |                     |     |     |     |     |     | Medida  |     | Significativa:  |     |     | Número  |     | de  | comparaciones  | con  |
| -------- | ------------------- | --- | --- | --- | --- | --- | ------- | --- | --------------- | --- | --- | ------- | --- | --- | -------------- | ---- |
| while (i | < n && !encontrado) |     |     |     |     |     |         |     |                 |     |     |         |     |     |                |      |
elementos del vector A.
{
if(x==A[i])
Caso  Medio:  el  elemento  a  buscar  (x)  puede  estar  en
encontrado=1;
cualquiera de las posiciones y por tanto, debemos estimar la
else
i++; probabilidad de encontrarse en una posición con respecto al
tamaño del vector A.
}
return encontrado;
}
Podemos definir p como la probabilidad de que el elemento x se encuentre en el vector A, por tanto, esta
probabilidad se distribuye entre todas las posiciones de A: p/n.
𝒏
|     | 𝒑      |     |     |        | 𝒑   | 𝒏 - 𝒏 + | 𝟏   |     |        | 𝒑   | - 𝒏 + | 𝟏   |     |     |     |     |
| --- | ------ | --- | --- | ------ | --- | ------- | --- | --- | ------ | --- | ----- | --- | --- | --- | --- | --- |
| 𝑻 𝒏 | = - $𝒊 | + 𝟏 | − 𝒑 | - 𝒏	 = | -   |         | +   | 𝟏 − | 𝒑 - 𝒏	 | =   |       | +   | 𝟏 − | 𝒑 - | 𝒏   |     |
|     | 𝒏      |     |     |        | 𝒏   | 𝟐       |     |     |        |     | 𝟐     |     |     |     |     |     |
𝒊"𝟏
|                      |     |     |     | '(  | )*'      |       |        | )*' |     |     |      |     |      |     | )*'  |     |
| -------------------- | --- | --- | --- | --- | -------- | ----- | ------ | --- | --- | --- | ---- | --- | ---- | --- | ---- | --- |
| Si p=1, entonces 𝑇   |     |     | 𝑛   | =   |          | + 1 − | 1 - 𝑛  | =   |     |     |      | à   | 𝑇(𝑛) | =   |      |     |
|                      |     |     |     |     | +        |       |        | +   |     |     |      |     |      |     | +    |     |
|                      |     |     |     |     | !⁄ ( )*' |       |        |     | )*' | )   | .)*' |     |      |     | .)*' |     |
| Si p=0,5, entonces 𝑇 |     |     | 𝑛   | =   | "        | +     | 1 − '⁄ | - 𝑛 | = + | =   |      | à   | 𝑇    | 𝑛 = |      |     |
+
|                    |     |     |     |     | +   |       |       |      | -   | +   | -   |     |      |     | -   |     |
| ------------------ | --- | --- | --- | --- | --- | ----- | ----- | ---- | --- | --- | --- | --- | ---- | --- | --- | --- |
|                    |     |     |     | /(  | )*' |       |       |      |     |     |     |     |      |     |     |     |
| Si p=0, entonces 𝑇 |     |     | 𝑛   | =   |     | + 1 − | 0 - 𝑛 | = 𝑛  |     |     |     | à   | 𝑇(𝑛) | =   | 𝑛   |     |
+
| à 𝑻(𝒏) | ∈ 𝑶(𝒏) |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |
| ------ | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
8

MÁXIMO
int Máximo (int L[N])
L={5,6,2,7,4}
{
max = L[0] = 5
int max;
max = L[0];
i=1
for (i= 1; i< N; i++)
L={5,6,2,7,4}, max=5
if (max < L[i])
¿max < L[1]? ¿5 < 6? SI
max = L[i];
à max=6
return max;
}
i=2
L={5,6,2,7,4}, max=6
¿max < L[2]? ¿6 < 2? NO
i=3
L={5,6,2,7,4}, max=6
¿max < L[3]? ¿6 < 7? SI
à max = 7
i=4
L={5,6,2,7,4}, max=7
¿max < L[4]? ¿7 < 4? NO
SUPONEMOS QUE TODOS LOS VALORES DEL VECTOR L SON DIFERENTES
9

MÁXIMO
int Máximo (int L[N])
{ Tamaño del problema: Número de elementos del vector L (N).
int max;
Medida Significativa: Número de movimientos, es decir,
max = L[0];
asignaciones a la variable max.
for (i= 1; i< N; i++)
if (max < L[i])
max = L[i]; Caso Mejor: el número máximo del vector se encuentra en la
primera posición del vector L, es decir, en L[0]. Por tanto,
return max;
solo se hará una asignación de la variable max.
}
𝑻 𝑵 = 𝟏
L={7,6,2,5,4}
max = L[0] = 7
à 𝑻(𝑵) ∈ 𝛀(𝟏)
i=1
L={7,6,2,5,4}, max=7
¿max < L[1]? ¿7 < 6? NO
i=2
L={7,6,2,5,4}, max=6
¿max < L[2]? ¿7 < 2? NO
i=3
L={7,6,2,5,4}, max=6
¿max < L[3]? ¿7 < 5? NO
i=4
L={7,6,2,5,4}, max=7
¿max < L[4]? ¿7 < 4? NO
SUPONEMOS QUE TODOS LOS VALORES DEL VECTOR L SON DIFERENTES
10

MÁXIMO
int Máximo (int L[N])
{ Tamaño del problema: Número de elementos del vector L (N).
int max;
Medida Significativa: Número de movimientos, es decir,
max = L[0];
asignaciones a la variable max.
for (i= 1; i< N; i++)
if (max < L[i])
max = L[i]; Caso Peor: el vector L está ordenado de manera ascendente.
El valor máximo se encuentra en la posición N-1. Por tanto
return max;
se realizarán N asignaciones de la variable max.
}
𝑵%𝟏 𝑵
L={1,2,3,4,5} 𝑻 𝑵 = 𝟏 + $ 𝟏 = $𝟏 = 𝟏 - 𝑵 = 𝑵
max = L[0] = 1
𝒊" 𝒊"𝟏
i=1 0
à 𝑻(𝑵) ∈ 𝑶(𝑵)
L={1,2,3,4,5}, max=1
¿max < L[1]? ¿1 < 2? SI
à max=2
i=2
L={1,2,3,4,5}, max=2
¿max < L[2]? ¿2 < 3? SI
à max=3
i=3
L={1,2,3,4,5}, max=3
¿max < L[3]? ¿3 < 4? SI
à max=4
i=4
L={1,2,3,4,5}, max=4
SUPONEMOS QUE TODOS LOS VALORES DEL VECTOR L SON DIFERENTES
¿max < L[4]? ¿4 < 5? SI
à max=5
11

MÁXIMO
int Máximo (int L[N])
Tamaño del problema: Número de elementos del vector L (N).
{
int max;
Medida  Significativa:  Número  de  movimientos,  es  decir,
max = L[0];
número de asignaciones a la variable max.
for (i= 1; i< N; i++)
if (max < L[i])
|     | Caso  | Medio:  |     | debemos  |     | considerar  |     |     | en  | cada  | iteración  |     | la  |
| --- | ----- | ------- | --- | -------- | --- | ----------- | --- | --- | --- | ----- | ---------- | --- | --- |
max = L[i];
probabilidad de que el valor sea o no el máximo, y por tanto,
return max;
} que se produzca la asignación. Es decir, en cada iteración, la
|     | probabilidad  |     |     | será  | el  ratio  |     | entre  | casos  |     | favorables  |     | y  casos  |     |
| --- | ------------- | --- | --- | ----- | ---------- | --- | ------ | ------ | --- | ----------- | --- | --------- | --- |
posibles.
L={5,6,2,7,4}
max = L[0] = 5
|     | •   | L={L , L | , L , … , L | }, i=0 à ¿prob. de que L |     |     |     |     |  actualice max? |     | # =100% |     |     |
| --- | --- | -------- | ----------- | ------------------------ | --- | --- | --- | --- | --------------- | --- | ------- | --- | --- |
|     |     | 0        | 1 2         | N-1                      |     |     |     | 0   |                 |     |         |     |     |
#
| i=1                   |     |          |             |                          |     |     |     |     |                 |     | #    |     |     |
| --------------------- | --- | -------- | ----------- | ------------------------ | --- | --- | --- | --- | --------------- | --- | ---- | --- | --- |
|                       | •   | L={L , L | , L , … , L | }, i=1 à ¿prob. de que L |     |     |     |     |  actualice max? |     | =50% |     |     |
|                       |     | 0        | 1 2         | N-1                      |     |     |     | 1   |                 |     |      |     |     |
|  L={5,6,2,7,4}, max=5 |     |          |             |                          |     |     |     |     |                 |     | $    |     |     |
#
 ¿max < L[1]? ¿5 < 6? SI • L={L , L , L , … , L }, i=2 à ¿prob. de que L  actualice max? =33,33%
|     |     | 0   | 1 2 | N-1 |     |     |     | 2   |     |     | %   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
à max=6
…
|     | •   | L={L , L | , L , … , L | }, i=N-1 à ¿prob. de que L |     |     |     |     |  actualice max? |     |     | #   |     |
| --- | --- | -------- | ----------- | -------------------------- | --- | --- | --- | --- | --------------- | --- | --- | --- | --- |
| i=2 |     | 0        | 1 2         | N-1                        |     |     |     |     | N-1             |     |     |     |     |
&
 L={5,6,2,7,4}, max=6
|     |     |     |     |     |     | 1   |     | 1   |     | 1   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
 ¿max < L[2]? ¿6 < 2? NO
|     |     |     | 𝑇   | 𝑁 = | 1 - 1 + | -   | 1 + | - 1 | + ⋯+ |     | - 1 = |     |     |
| --- | --- | --- | --- | --- | ------- | --- | --- | --- | ---- | --- | ----- | --- | --- |
|     |     |     |     |     |         | 2   |     | 3   |      | 𝑁   |       |     |     |
| i=3 |     |     |     |     |         |     |     |     | 2    |     |       |     |     |
|     |     |     |     | 1   | 1       |     | 1   |     |      | 1   |       |     |     |
 L={5,6,2,7,4}, max=6
|                          |     | = 1 | - 1 | + + | + ⋯+ |     | 	=  | 1 + | $   | ≈   | 1 + log | 𝑁   |     |
| ------------------------ | --- | --- | --- | --- | ---- | --- | --- | --- | --- | --- | ------- | --- | --- |
|  ¿max < L[3]? ¿6 < 7? SI |     |     |     | 2   | 3    | 𝑁   |     |     |     | 𝑖   |         |     |     |
1"+
à max = 7
|     | à 𝑇 | 𝑁   | ∈ 𝑂(𝑙𝑜𝑔	𝑁) |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | ---------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
i=4
 L={5,6,2,7,4}, max=7
 ¿max < L[4]? ¿7 < 4? NO
SUPONEMOS QUE TODOS LOS VALORES DEL VECTOR L SON DIFERENTES
12
|     |     |     |     |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

MINMAX1
MinMax1 (int & Min, int & Max)
Secuencia a leer: {2,4,1,3,9}
{
int x;
#Inicio {2,4,1,3,9}
if LeerNúmero(x)
LeerNúmero(x) à x=2
{
Min=2
Min = x;
Max=2
Max= x;
while LeerNumero(x)
#Iteración 1 {4,1,3,9}
{
LeerNúmero(x) à x=4
if (Min > x)
¿Min > x? ¿2 > 4? NO
Min = x;
¿Max < x? ¿2 < 4? SI
else if (Max < x)
Max=4
Max = x;
}
#Iteración 2 {1,3,9}
}
LeerNúmero(x) à x=1
}
¿Min > x? ¿2 > 1? SI
Min=1
#Iteración 3 {3,9}
LeerNúmero(x) à x=3
¿Min > x? ¿1 > 3? NO
¿Max < x? ¿4 < 3? NO
#Iteración 4 {9}
LeerNúmero(x) à x=9
¿Min > x? ¿1 > 9? NO
¿Max < x? ¿4 < 9? SI
Max=9
13

MINMAX1
MinMax1 (int & Min, int & Max)
{ Tamaño del problema: Número de elementos en la secuencia
de entrada (N).
int x;
if LeerNúmero(x)
Medida Significativa: Número de comparaciones: (Min > x),
{
Min = x; (Max < x).
Max= x;
Caso Peor: se da cuando, en cada iteración, se ejecutan las dos
while LeerNumero(x)
operaciones de comparación: (Min > x) siempre falso. Esto
{
ocurre cuando el valor mínimo se lee al inicio.
if (Min > x)
Min = x;
2%'
else if (Max < x)
𝑇 𝑁 = $ 2 = 2 ∗ 𝑁 − 1 = 2𝑁 − 2
Max = x;
} 1"'
} à 𝑇 𝑁 ∈ 𝑂(𝑁)
}
#Inicio {1,4,3}
LeerNúmero(x) à x=1
Min=1
Max=1
#Iteración 1 {4,3}
LeerNúmero(x) à x=4
¿Min > x? ¿1 > 4? NO
¿Max < x? ¿1 > 4? SI
Max=4
#Iteración 2 {3}
LeerNúmero(x) à x=3
¿Min > x? ¿1 > 3? NO
¿Max < x? ¿4 > 3? NO
14

MINMAX1
MinMax1 (int & Min, int & Max)
{ Tamaño del problema: Número de elementos en la secuencia
de entrada (N).
int x;
if LeerNúmero(x)
Medida Significativa: Número de comparaciones: (Min > x),
{
Min = x; (Max < x).
Max= x;
Caso Mejor: se da cuando, en cada iteración, se ejecutan una
while LeerNumero(x)
única comparación: (Min > x) siempre verdadero. Esto
{
ocurre cuando la secuencia de entrada está ordenada de
if (Min > x)
Min = x; forma descendente.
else if (Max < x)
2%'
Max = x;
𝑇 𝑁 = $ 1 = 1 ∗ 𝑁 − 1 = 𝑁 − 1
}
} 1"'
} à 𝑇 𝑁 ∈ Ω(𝑁)
à Dado que 𝑂 𝑁 = Ω(𝑁) entonces, 𝑇 𝑁 ∈ 𝜽(𝑁)
#Inicio {4,3,1}
LeerNúmero(x) à x=4
Min=4
Max=4
#Iteración 1 {3,1}
LeerNúmero(x) à x=3
¿Min > x? ¿4 > 3? SI
Min=3
#Iteración 2 {1}
LeerNúmero(x) à x=1
¿Min > x? ¿3 > 1? SI
Min=1
15

MINMAX1
MinMax1 (int & Min, int & Max)
Tamaño del problema: Número de elementos en la secuencia
{
de entrada (N).
int x;
if LeerNúmero(x)
Medida  Significativa:  Número  de  comparaciones:  (Min  >  x),
{
| Min = x;  | (Max < x). |     |     |     |     |     |     |
| --------- | ---------- | --- | --- | --- | --- | --- | --- |
Max= x;
Caso Medio: estimamos en cada iteración i la probabilidad de
while LeerNumero(x)
| {   | que  | sea  el  valor  | mínimo  | (1  comparación)  |     | o  no  | (2  |
| --- | ---- | --------------- | ------- | ----------------- | --- | ------ | --- |
comparaciones):
if (Min > x)
Min = x;
| else if (Max < x)  | • i=1, {L | , L , L , … , L          | }               |                     |     |     |     |
| ------------------ | --------- | ------------------------ | --------------- | ------------------- | --- | --- | --- |
|                    |           | 0 1 2                    | N-1             |                     |     |     |     |
| Max = x;           |           |                          |                 | ! 𝟏                 |     |     |     |
|                    |           | Ø ¿prob. de que (Min > L | 1 ) sea cierto? |  à (𝟏 comparaciones |     |     |     |
" 𝟐
}
|     |     | Ø ¿prob. de que (Min > L | ) sea falso? | 1− ! 	à | 𝟏− 𝟏 (𝟐 comparaciones |     |     |
| --- | --- | ------------------------ | ------------ | ------- | --------------------- | --- | --- |
1
| }   |     |     |     | "   | 𝟐   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
}
|     | • i=2, {L | , L , L , … , L          | }             |                         |     |     |     |
| --- | --------- | ------------------------ | ------------- | ----------------------- | --- | --- | --- |
|     |           | 0 1 2                    | N-1           |                         |     |     |     |
|     |           | Ø ¿prob. de que (Min > L | ) sea cierto? | !  à 𝟏 (𝟏 comparaciones |     |     |     |
2
% 𝟑
|     |     |                          |              | !     | 𝟏                   |     |     |
| --- | --- | ------------------------ | ------------ | ----- | ------------------- | --- | --- |
|     |     | Ø ¿prob. de que (Min > L | ) sea falso? | 1−  à | 𝟏− (𝟐 comparaciones |     |     |
|     |     |                          | 2            | %     | 𝟑                   |     |     |
…
|     | • i=N-1, {L | , L , L , … , L | }   |     |     |     |     |
| --- | ----------- | --------------- | --- | --- | --- | --- | --- |
|     |             | 0 1 2           | N-1 |     |     |     |     |
! 𝟏
|     |     | Ø ¿prob. de que (Min > L | ) sea cierto?    |  à (𝟏 comparaciones |                     |     |     |
| --- | --- | ------------------------ | ---------------- | ------------------- | ------------------- | --- | --- |
|     |     |                          | N-1              | ' 𝑵                 |                     |     |     |
|     |     |                          |                  | !                   | 𝟏                   |     |     |
|     |     | Ø ¿prob. de que (Min > L | N-1 ) sea falso? | 1−  à               | 𝟏− (𝟐 comparaciones |     |     |
|     |     |                          |                  | '                   | 𝑵                   |     |     |
16

MINMAX1
MinMax1 (int & Min, int & Max)
Tamaño del problema: Número de elementos en la secuencia
{
de entrada (N).
int x;
if LeerNúmero(x)
Medida  Significativa:  Número  de  comparaciones:  (Min  >  x),
{
| Min = x;  | (Max < x). |     |     |     |     |     |     |     |     |     |     |     |
| --------- | ---------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Max= x;
Caso Medio: estimamos en cada iteración i la probabilidad de
while LeerNumero(x)
{ que  sea  el  valor  mínimo  (1  comparación)  o  máximo  (2
comparaciones):
if (Min > x)
Min = x;
|     |     |     | 1   |     | 1   | 1   | 1   |     |     | 1   |     | 1   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
else if (Max < x)
|     | 𝑇   | 𝑁 = | +1+ | 1−  |     | +2 + +1+ | 1−  | +2 +⋯+ |     | +1+ | 1−  | +2 = |
| --- | --- | --- | --- | --- | --- | -------- | --- | ------ | --- | --- | --- | ---- |
|     |     |     | 2   |     | 2   | 3        | 3   |        |     | 𝑁   | 𝑁   |      |
Max = x;
}
|     |     | 2   |     |     |     |       |     |     |     | 2%' | 2   |     |
| --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- |
| }   |     |     | 1   |     |     | 1     |     |     |     |     | 1   |     |
|     | =   | $   | -   | 1 + | 1 − | - 2 = |     |     | =   | $ 2 | − $ | =   |
}
|     |     |     | 𝑖   |     |     | 𝑖   |     |     |     |     |          | 𝑖   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | -------- | --- |
|     |     | 1"+ |     |     |     |     |     |     |     | 1"' | 1"+      |     |
|     |     |     | 2   |     |     |     |     | =   | 2 - | 𝑁 − | 1 − log𝑁 | =   |
|     |     |     |     | 1   |     | 2   |     |     |     |     |          |     |
|     |     | =   | $   | +   | 2 − | =   |     |     |     |     |          |     |
|     |     |     |     | 𝑖   |     | 𝑖   |     |     |     |     |          |     |
1"+
|     |     |     |     |     |     |     |     |     | = 2 | - 𝑁 − | log𝑁	 | − 2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ----- | ----- | --- |
2
|     |     |     |     |     | 1   |     |     |     | →   | 𝑇 𝑁 | ∈ 𝑂(𝑁) |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ------ | --- |
|     |     |     | = $ | 2   | −   | =   |     |     |     |     |        |     |
𝑖
1"+
|     |     |     | 2   |     | 2   |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
1
|     |     |     | = $2 | −   | $   | =   |     |     |     |     |     |     |
| --- | --- | --- | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
𝑖
17
|     |     |     | 1"+ |     | 1"+ |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

MINMAX2
MinMax2 (int & Min, int & Max)
Secuencia a leer: {2,4,1,3,9,7}
{
int x,y;
#Inicio {2,4,1,3,9,7}
if LeerNúmero(x)
LeerNúmero(x) à x=2
{
Min=2; Max=2; y=2
Min = x; Max = x; y = x;
while LeerNumero(x)
#Iteración 1 {4,1,3,9,7}
{
LeerNúmero(x) à x=4
if LeerNumero(y)
LeerNúmero(y) à y=1
{
¿x < y? ¿4 < 1? NO
if (x < y)
¿Min > y? ¿2 > 1? SI
{
Min=1
if (Min > x) Min = x;
¿Max < x? ¿2 < 4? SI
if (Max < y) Max = y;
Max=4
}
else
#Iteración 2 {3,9,7}
{
LeerNúmero(x) à x=3
if (Min > y) Min = y;
LeerNúmero(y) à y=9
if (Max < x) Max = x;
¿x < y? ¿3 < 9? SI
}
¿Min > x? ¿1 > 3? NO
}
¿Max < y? ¿4 < 9? SI
else
Max=9
{
if (Min > x) Min = x;
#Iteración 3 {7}
if (Max < x) Max = x
LeerNúmero(x) à x=7
}
LeerNúmero(y) à FALSO
}
¿Min > x? ¿1 > 7? NO
}
¿Max < x? ¿9 < 7? NO
18

MINMAX2
MinMax2 (int & Min, int & Max)
Secuencia a leer: {1,2,3,4,5,6} ASCENDENTE
{
int x,y;
#Inicio {1,2,3,4,5,6}
if LeerNúmero(x)
LeerNúmero(x) à x=1
{
Min=1; Max=1; y=1
Min = x; Max = x; y = x;
while LeerNumero(x)
#Iteración 1 {2,3,4,5,6}
{
LeerNúmero(x) à x=2
if LeerNumero(y)
LeerNúmero(y) à y=3
{
¿x < y? ¿2 < 3? SI
if (x < y)
¿Min > x? ¿1 > 2? NO
{
¿Max < y? ¿1 < 3? SI
if (Min > x) Min = x;
Max=3
if (Max < y) Max = y;
}
#Iteración 2 {4,5,6}
else
LeerNúmero(x) à x=4
{
LeerNúmero(y) à y=5
if (Min > y) Min = y;
¿x < y? ¿4 < 5? SI
if (Max < x) Max = x;
¿Min > x? ¿1 > 4? NO
}
¿Max < y? ¿3 < 5? SI
}
Max=5
else
{
#Iteración 3 {6}
if (Min > x) Min = x;
LeerNúmero(x) à x=6
if (Max < x) Max = x
LeerNúmero(y) à FALSO
}
¿Min > x? ¿1 > 6? NO
}
¿Max < x? ¿5 < 6? SI
}
Max=6
19

MINMAX2
MinMax2 (int & Min, int & Max)
Secuencia a leer: {6,5,4,3,2,1} DESCENDENTE
{
int x,y;
#Inicio {6,5,4,3,2,1}
if LeerNúmero(x)
LeerNúmero(x) à x=6
{
Min=6; Max=6; y=6
Min = x; Max = x; y = x;
while LeerNumero(x)
#Iteración 1 {5,4,3,2,1}
{
LeerNúmero(x) à x=5
if LeerNumero(y)
LeerNúmero(y) à y=4
{
¿x < y? ¿5 < 4? NO
if (x < y)
¿Min > y? ¿6 > 4? SI
{
Min=4
if (Min > x) Min = x;
¿Max < x? ¿6 < 5? NO
if (Max < y) Max = y;
}
#Iteración 2 {3,2,1}
else
LeerNúmero(x) à x=3
{
LeerNúmero(y) à y=2
if (Min > y) Min = y;
¿x < y? ¿3 < 2? NO
if (Max < x) Max = x;
¿Min > y? ¿4 > 2? SI
}
Min=2
}
¿Max < x? ¿6 < 3? NO
else
{
#Iteración 3 {1}
if (Min > x) Min = x;
LeerNúmero(x) à x=1
if (Max < x) Max = x
LeerNúmero(y) à FALSO
}
¿Min > x? ¿2 > 1? SI
}
Min=1
}
¿Max < x? ¿6 < 1? NO
20

MINMAX2
MinMax2 (int & Min, int & Max)
{ Tamaño del problema: Número de elementos de la secuencia
de entrada (N).
int x,y;
if LeerNúmero(x)
Medida Significativa: Número de comparaciones.
{
Min = x; Max = x; y = x;
while LeerNumero(x) Caso Mejor = Caso Peor = Caso Medio: Independientemente del
orden de la secuencia de entrada, siempre se realizan 3 operaciones
{
de comparación en cada iteración. La única excepción es cuando N es
if LeerNumero(y)
par, en cuyo caso, la última iteración solo realiza 2 comparaciones:
{
if (x < y)
¿Iteraciones bucle?
{
if (Min > x) Min = x;
{L , L , L , L , L , … , L , L }
0 1 2 3 4 N-2 N-1
if (Max < y) Max = y;
{L , L , L , L , L , … , L , L }
0 1 2 3 4 N-2 N-1
}
…
else
{L , L , L , L , L , … , L , L } IMPAR
0 1 2 3 4 N-2 N-1
{
{L , L , L , L , L , … , L , L } PAR
0 1 2 3 4 N-2 N-1
if (Min > y) Min = y;
if (Max < x) Max = x;
Al ir tomando los elementos de 2 en 2 los N-1 elementos de la
}
𝑵%𝟏
secuencia de entrada, se realizan: iteraciones.
}
𝟐
else
𝑵%𝟏
{ 𝟐
𝑵 − 𝟏
if (Min > x) Min = x; 𝑻 𝑵 = 𝟏 − 𝑵%𝟐 · 𝟐 + $ 𝟑 = 𝟏 − 𝑵%𝟐 · 𝟐 + 𝟑 -
𝟐
if (Max < x) Max = x 𝒊"𝟏
}
à 𝑻(𝑵) ∈ 𝜽(𝑵)
}
}
21

BÚSQUEDA BINARIA
int BúsqBinaria (int A[n], int x)
A: {2,7,12,15,20}
{
x: 7
int izq, der, mitad;
izq=0
izq = 0;
der=5-1=4
der = n-1;
while (izq<=der)
#Iteración 1
{
¿izq <= der? ¿0 <= 4? SI
mitad = (izq + der) / 2;
mitad=(0+4)/2=2
if (x == A[mitad])
A:{2,7,12,15,20}
return 1;
¿x == A[mitad]? ¿x == A[2]? ¿7 == 12? NO
else
¿x < A[mitad]? ¿7 < A[2]? ¿7 < 12? SI
if (x < A[mitad])
der=2-1=1
der = mitad – 1;
else
#Iteración 2
izq = mitad + 1;
¿izq <= der? ¿0 <= 1? SI
}
mitad=(0+1)/2=1
return 0;
A:{2,7,12,15,20} – der y mitad iguales
}
¿x == A[mitad]? ¿x == A[1]? ¿7 == 7? SI
return 1
22

BÚSQUEDA BINARIA
int BúsqBinaria (int A[n], int x)
{ Tamaño del problema: Número de elementos en el vector A (n).
int izq, der, mitad;
Medida Significativa: Número de comparaciones con elementos
izq = 0;
del vector A.
der = n-1;
while (izq<=der)
{ Caso Mejor: se produce cuando el elemento x que estamos
buscando se encuentra justamente en la mitad del vector A.
mitad = (izq + der) / 2;
if (x == A[mitad])
𝑇 𝑛 = 1
return 1;
else
à 𝑇 𝑛 ∈ Ω(1)
if (x < A[mitad])
der = mitad – 1;
else
izq = mitad + 1;
}
return 0;
}
A: {2,7,12,15,20}
x: 12
izq=0
der=5-1=4
#Iteración 1
¿izq <= der? ¿0 <= 1? SI
mitad=(0+4)/2=2
A:{2,7,12,15,20}
¿x == A[mitad]? ¿x == A[2]? ¿12 == 12? SI
return 1 23

BÚSQUEDA BINARIA
int BúsqBinaria (int A[n], int x)
Tamaño del problema: Número de elementos en el vector A (n).
{
int izq, der, mitad;
Medida Significativa: Número de comparaciones con elementos
izq = 0;
del vector A.
der = n-1;
while (izq<=der)
Caso Peor: se produce cuando el elemento x que estamos
{
buscando no se encuentra en el vector A. Por tanto, en cada
mitad = (izq + der) / 2;
iteración se realizarán 2 comparaciones.
if (x == A[mitad])
return 1;
¿Cuántas iteraciones del bucle? Como vamos reduciendo el
else
tamaño a la mitad, tenemos una reducción logarítmica.
if (x < A[mitad])
der = mitad – 1;
789)
else
𝑇 𝑛 = $ 2 = 2 - log𝑛
izq = mitad + 1;
1"'
}
à 𝑇 𝑛 ∈ 𝑶(log𝑛)
return 0;
}
#Iteración 2
¿izq <= der? ¿0 <= 1? SI
mitad=(0+1)/2=1
A: {2,7,12,15,20}
A:{2,7,12,15,20} – der y mitad iguales
x: 4
¿x == A[mitad]? ¿x == A[1]? ¿4 == 7? NO
izq=0
¿x < A[mitad]? ¿4 < A[1]? ¿4 < 7? SI
der=5-1=4
der=1-1=0
#Iteración 4
#Iteración 1
#Iteración 3 ¿izq <= der? ¿1 <= 0? NO
¿izq <= der? ¿0 <= 4? SI ¿izq <= der? ¿0 <= 0? SI return 0;
mitad=(0+4)/2=2
mitad=(0+0)/2=0
A:{2,7,12,15,20}
A:{2,7,12,15,20} – izq, der y mitad iguales
¿x == A[mitad]? ¿x == A[2]? ¿4 == 12? NO
¿x == A[mitad]? ¿x == A[0]? ¿4 == 2? NO
¿x < A[mitad]? ¿4 < A[2]? ¿4 < 12? SI
¿x < A[mitad]? ¿4 < A[0]? ¿4 < 2? NO
24
der=2-1=1
izq=0+1=1

BÚSQUEDA BINARIA
| int BúsqBinaria |     |     | (int A[n], int x) |     |     |     |     |     |     |     |     |     |     |     |
| --------------- | --- | --- | ----------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Tamaño del problema: Número de elementos en el vector A (n).
{
int izq, der, mitad;
Medida Significativa: Número de comparaciones con elementos
izq = 0;
del vector A.
der = n-1;
while (izq<=der)
Caso Medio: estimamos en cada iteración i la probabilidad de
{
que sea el valor x (1 comparación) o no (2 comparaciones),
|     | mitad | = (izq | + der) / 2; |     |     |     |     |     |     |     |     |     |     |     |
| --- | ----- | ------ | ----------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
tendremos en cuenta los casos favorables y posibles:
if (x == A[mitad])
return 1;
|     |     |     |     | i=1, {L | , L | , L , L | , L | , L , L | , L , L | , L , L | , L   | , L , L | , L   | , L }  |
| --- | --- | --- | --- | ------- | --- | ------- | --- | ------- | ------- | ------- | ----- | ------- | ----- | ------ |
|     |     |     |     |         | 0   | 1 2     | 3 4 | 5 6     | 7       | 8 9     | 10 11 | 12      | 13 14 | 15     |
else
|     | if (x < A[mitad]) |             |      |     |     |     |     | #   |     | #   |     |     |     |     |
| --- | ----------------- | ----------- | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |                   |             |      |     |     |     |     | à   | +1+ | 1−  | +2  |     |     |     |
|     |                   |             |      |     |     |     |     | '   |     | '   |     |     |     |     |
|     |                   | der = mitad | – 1; |     |     |     |     |     |     |     |     |     |     |     |
else i=2, {L , L , L , L , L , L , L , L , L , L , L , L , L , L , L , L }
|     |     |             |      |     | 0   | 1 2 | 3 4 | 5 6 | 7   | 8 9 | 10 11 | 12  | 13 14 | 15  |
| --- | --- | ----------- | ---- | --- | --- | --- | --- | --- | --- | --- | ----- | --- | ----- | --- |
|     |     | izq = mitad | + 1; |     |     |     |     |     |     |     |       |     |       |     |
|     |     |             |      |     |     |     | #   |     | #   | $   |       | $   |       |     |
|     |     |             |      |     |     | à   | +1+ | 1−  | +2= | +1+ | 1−    | +2  |       |     |
| }   |     |             |      |     |     |     | )⁄* |     | )⁄* | '   |       | '   |       |     |
return 0;
|     |     |     |     | i=3, {L | , L | , L , L | , L | , L , L | , L , L | , L , L | , L   | , L , L | , L   | , L } |
| --- | --- | --- | --- | ------- | --- | ------- | --- | ------- | ------- | ------- | ----- | ------- | ----- | ----- |
|     |     |     |     |         | 0   | 1 2     | 3 4 | 5 6     | 7       | 8 9     | 10 11 | 12      | 13 14 | 15    |
}
|     |     |     |     |         |     |         | #   |         | #       | )       |       | )       |       |       |
| --- | --- | --- | --- | ------- | --- | ------- | --- | ------- | ------- | ------- | ----- | ------- | ----- | ----- |
|     |     |     |     |         |     | à       | +1+ | 1−      | +2=     | +1+     | 1−    | +2      |       |       |
|     |     |     |     |         |     |         | )⁄+ |         | )⁄+     |         |       |         |       |       |
|     |     |     |     |         |     |         |     |         |         | '       |       | '       |       |       |
|     |     |     |     | i=4, {L | , L | , L , L | , L | , L , L | , L , L | , L , L | , L   | , L , L | , L   | , L } |
|     |     |     |     |         | 0   | 1 2     | 3 4 | 5 6     | 7       | 8 9     | 10 11 | 12      | 13 14 | 15    |
|     |     |     |     |         |     | à       | #   |         | #       | *       |       | *       |       |       |
|     |     |     |     |         |     |         | +1+ | 1−      | +2=     | +1+     | 1−    | +2      |       |       |
|     |     |     |     |         |     |         | )⁄, |         | )⁄,     | '       |       | '       |       |       |
Por tanto,
789)
|     |     |     |     |     |     |     |     | 21%' |       |     | 21%' |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ---- | ----- | --- | ---- | --- | --- | --- |
|     |     |     |     |     | 𝑇   | 𝑛 = | $   |      | - 1 + | 1   | −    | -   | 2   |     |
|     |     |     |     |     |     |     |     | 𝑛    |       |     | 𝑛    |     |     |     |
1"'
25

BÚSQUEDA BINARIA
789)
|     |     |     | 21%' |       |     | 21%' |     |     |     |     |     |     |             |     |     |
| --- | --- | --- | ---- | ----- | --- | ---- | --- | --- | --- | --- | --- | --- | ----------- | --- | --- |
| 𝑇   | 𝑛   | = $ |      | - 1 + | 1 − |      | - 2 | =   |     |     |     |     |             |     |     |
|     |     |     | 𝑛    |       |     | 𝑛    |     |     |     |     |     |     |             |     |     |
|     |     |     |      |       |     |      |     |     |     |     |     | 1   | 2(789))%'*' | −   | 1   |
1"'
|     |     |     |     |     |     |     |     |     | =   | 2 - log𝑛 | −   |     | -   |     | =   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | -------- | --- | --- | --- | --- | --- |
|     |     |     |     |     |     |     |     |     |     |          |     | 2𝑛  | 2   | − 1 |     |
789)
|     |     |     | 21%' |     | 21%' |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | ---- | --- | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
2 -
|     |     | = $ |     | + 2 − |     |     | =   |     |     |     |          |     |       |     |     |
| --- | --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | -------- | --- | ----- | --- | --- |
|     |     |     |     |       |     |     |     |     |     |     |          |     | 2789) | − 1 |     |
|     |     |     | 𝑛   |       | 𝑛   |     |     |     |     |     |          |     |       |     |     |
|     |     |     |     |       |     |     |     |     |     | =   | 2 - log𝑛 | −   |       | =   |     |
1"'
2𝑛
789)
|     |     |     | 21  |     | 21  |     |     |     |     |     |     |      |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- | --- | --- | --- |
|     |     |     |     |     |     |     |     |     |     |     |     |      | 𝑛 − | 1   |     |
|     |     | = $ |     | + 2 | −   | =   |     |     |     |     |     |      |     |     |     |
|     |     |     |     |     |     |     |     |     |     | =   | 2 - | log𝑛 | −   | =   |     |
|     |     |     | 2   | - 𝑛 | 𝑛   |     |     |     |     |     |     |      |     |     |     |
2𝑛
1"'
|     |     | 789) | 789) |     | 789) |      |     |     |     |     |     |        | 𝑛       | 1   |     |
| --- | --- | ---- | ---- | --- | ---- | ---- | --- | --- | --- | --- | --- | ------ | ------- | --- | --- |
|     |     | 21   |      |     |      | 21   |     |     |     |     |     |        |         |     |     |
|     |     |      |      |     |      |      |     |     |     | =   | 2 - | log𝑛   | − +     | =   |     |
|     |     |      |      |     |      |      |     |     |     |     |     |        | 2𝑛      | 2𝑛  |     |
|     | =   | $    | +    | $ 2 | − $  |      | =   |     |     |     |     |        |         |     |     |
|     |     | 2𝑛   |      |     |      | 𝑛    |     |     |     |     |     |        |         |     |     |
|     |     | 1"'  |      | 1"' | 1"'  |      |     |     |     |     |     |        |         |     |     |
|     |     |      |      |     |      |      |     |     |     |     |     |        | 1       | 1   |     |
|     |     |      |      |     |      |      |     |     |     |     | = 2 | - log𝑛 | − +     |     |     |
|     |     | 789) | 789) |     |      | 789) |     |     |     |     |     |        | 2       | 2𝑛  |     |
|     | 1   |      |      |     | 2    | - 1  |     |     |     |     |     |        |         |     |     |
|     |     |      | 21   |     |      |      | 21  |     |     |     |     |        |         |     |     |
| =   |     | - $  | +    | $ 2 | −    | -    | $   | =   |     |     |     |        |         |     |     |
|     | 2 - | 𝑛    |      |     | 2    | - 𝑛  |     |     |     |     |     |        |         |     |     |
|     |     | 1"'  |      | 1"' |      |      | 1"' |     |     |     |     |        |         |     |     |
|     |     |      |      |     |      |      |     |     |     |     | 𝑇   | 𝑛 ∈    | 𝑶(log𝑛) |     |     |
|     |     | 789) |      |     | 789) |      |     |     |     |     |     |        |         |     |     |
1
$(21)
|     |     | = $  | 2 − | -        |     | =   |     |     |     |     |     |     |     |     |     |
| --- | --- | ---- | --- | -------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     |      |     | 2 - 𝑛    |     |     |     |     |     |     |     |     |     |     |     |
|     |     | 1"'  |     |          | 1"' |     |     |     |     |     |     |     |     |     |     |
|     |     | 789) |     | (789))%' |     |     |     |     |     |     |     |     |     |     |     |
1
(21)
|     |     | = $ | 2 − | -   | $   |     | =   |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
2 - 𝑛
|     |     | 1"' |     |     | 1"/ |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
26

BÚSQUEDA BINARIA
27
