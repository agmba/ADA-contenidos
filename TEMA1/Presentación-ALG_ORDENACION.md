ALGORITMOS DE
ORDENACIÓN
| Ø   | Burbuja   |         |     |     |     |
| --- | --------- | ------- | --- | --- | --- |
| Ø   | Selección | Directa |     |     |     |
| Ø   | Inserción | Directa |     |     |     |
| Ø   | Inserción | Binaria |     |     |     |
Especificación formal:
| Q º {1 £ | N AND "i,jÎ | {0..N-1}  i ≠ j ó | V[i] ≠ V[j] AND "iÎ | {0..N-1} U[i] = V[i]} |     |
| -------- | ----------- | ----------------- | ------------------- | --------------------- | --- |
V[i+1]  AND $
| R º | { (" iÎ {0..N-2},( V[i] £ |     | b Î {0..N-1}, V[i] = U[b] ) |     | }   |
| --- | ------------------------- | --- | --------------------------- | --- | --- |

ALGORITMO BURBUJA
| for (i=1; i               | < N; i++) { | V={4,1,3,5}, N=4                             |
| ------------------------- | ----------- | -------------------------------------------- |
| for (j=0; j < N-i; j++) { |             | à Bucle externo (i<4)=[1,2,3]                |
| if (V[j]                  | > V[j+1]) { |                                              |
| aux = V[j];               |             | i=1                                          |
| V[j] = V[j+1];            |             | à Bucle interno (j<3)=[0,1,2]                |
| V[j+1] = aux;             |             | j=0, ¿V[0] > V[1]? {4,1,3,5} SI, V={1,4,3,5} |
| }                         |             | j=1, ¿V[1] > V[2]? {1,4,3,5} SI, V={1,3,4,5} |
| }                         |             | j=2, ¿V[2] > V[3]? {1,3,4,5} NO              |
}
i=2
à
Bucle interno (j<2)=[0,1]
j=0, ¿V[0] > V[1]? {1,3,4,5} NO
j=1, ¿V[1] > V[2]? {1,3,4,5} NO
i=3
à Bucle interno (j<1)=[0]
j=0, ¿V[0] > V[1]? {1,3,4,5} NO

ALGORITMO BURBUJA
for (i=1; i < N; i++) { Tamaño del problema: Número de elementos del vector V (N).
for (j=0; j < N-i; j++) {
if (V[j] > V[j+1]) { Medida Significativa: Número de comparaciones con
| aux = V[j]; | elementos | del | vector |     | V.  |     |     |     |     |     |     |     |
| ----------- | --------- | --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
V[j] = V[j+1];
V[j+1] = aux; Caso Mejor = Caso Peor = Caso Medio: En todos los casos
}
|     | el orden      | de  | los | datos     |     | es independiente |     |        |     | del | número | de  |
| --- | ------------- | --- | --- | --------- | --- | ---------------- | --- | ------ | --- | --- | ------ | --- |
| }   | comparaciones |     | con | elementos |     |                  | del | vector | V.  |     |        |     |
}
|     | ¿Iteraciones | bucle   |       | externo? |         | Realiza |      | N-1 | iteraciones, |     | es  | decir, |
| --- | ------------ | ------- | ----- | -------- | ------- | ------- | ---- | --- | ------------ | --- | --- | ------ |
|     | desde        | 1 hasta | N-1.  |          |         |         |      |     |              |     |     |        |
|     | ¿Iteraciones | bucle   |       | interno? |         | Realiza |      | N-i | iteraciones, |     | es  | decir, |
|     | desde        | 0 hasta | N-i-1 | à        | 1 hasta |         | N-i  |     |              |     |     |        |
|     |              | 𝑵%𝟏     | 𝑵%𝒊   |          | 𝑵%𝟏     |         |      | 𝑵%𝟏 |              | 𝑵%𝟏 |     |        |
|     | 𝑻 𝑵          | = $     | $ 𝟏   | =        | $(𝑵     |         | − 𝒊) | = $ | 𝑵            | − $ | 𝒊 = |        |
|     |              | 𝒊"𝟏     | 𝒋"𝟏   |          | 𝒊"𝟏     |         |      | 𝒊"𝟏 |              | 𝒊"𝟏 |     |        |
|     |              |         |       | 𝑵 −      | 𝟏 *     | 𝑵 −     | 𝟏    | + 𝟏 |              |     |     |        |
|     | = 𝑵 *        | 𝑵 − 𝟏   | −     |          |         |         |      |     | =            |     |     |        |
𝟐
|     |       |       | 𝑵   | −   | 𝟏 * | 𝑵   | 𝑵 − | 𝟏 * | 𝑵   | 𝟏     |      |     |
| --- | ----- | ----- | --- | --- | --- | --- | --- | --- | --- | ----- | ---- | --- |
|     | = 𝑵 * | 𝑵 − 𝟏 | −   |     |     | =   |     |     | =   | * (𝑵𝟐 | − 𝑵) |     |
|     |       |       |     | 𝟐   |     |     |     | 𝟐   |     | 𝟐     |      |     |
𝜽(𝑵𝟐)
|     | à 𝑻(𝑵) | ∈   |     |     |     |     |     |     |     |     |     |     |
| --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

ALGORITMO BURBUJA
for (i=1; i < N; i++) { Tamaño del problema: Número de elementos del vector V (N).
for (j=0; j < N-i; j++) {
if (V[j] > V[j+1]) { Medida Significativa: Número de asignaciones
aux = V[j]; (lecturas/escrituras) de elementos del vector V.
V[j] = V[j+1];
V[j+1] = aux; Caso Mejor: El orden de los elementos del vector es
} ASCENDENTE, es decir, V[j] > V[j+1] es SIEMPRE falso.
}
} 𝑻 𝒏 = 𝟎
V={1,5,7,9}, N=4
à Bucle externo (i<4)=[1,2,3]
i=1
à Bucle interno (j<3)=[0,1,2]
j=0, ¿V[0] > V[1]? ¿1 > 5? NO
j=1, ¿V[1] > V[2]? ¿5 > 7? NO
j=2, ¿V[2] > V[3]? ¿7 > 9? NO
i=2
à Bucle interno (j<2)=[0,1]
j=0, ¿V[0] > V[1]? ¿1 > 5? NO
j=1, ¿V[1] > V[2]? ¿5 > 7? NO
i=3
à Bucle interno (j<1)=[0]
j=0, ¿V[0] > V[1]? ¿1 > 5? NO

ALGORITMO BURBUJA
for (i=1; i < N; i++) {
|     | Tamaño | del | problema: |     | Número |     |     | de elementos |     |     | del vector | V (N). |     |
| --- | ------ | --- | --------- | --- | ------ | --- | --- | ------------ | --- | --- | ---------- | ------ | --- |
for (j=0; j < N-i; j++) {
if (V[j] > V[j+1]) {
|     | Medida |     | Significativa: |     |     |     | Número |     |     | de  |     | asignaciones |     |
| --- | ------ | --- | -------------- | --- | --- | --- | ------ | --- | --- | --- | --- | ------------ | --- |
aux = V[j];
|     | (lecturas/escrituras) |     |     |     | de  | elementos |     |     | del vector |     | V.  |     |     |
| --- | --------------------- | --- | --- | --- | --- | --------- | --- | --- | ---------- | --- | --- | --- | --- |
V[j] = V[j+1];
V[j+1] = aux;
|     | Caso | Peor: | El  | orden |     | de  | los |     | elementos |     | del | vector | es  |
| --- | ---- | ----- | --- | ----- | --- | --- | --- | --- | --------- | --- | --- | ------ | --- |
}
|     | DESCENDENTE, |     |     |     | es  | decir, |     | V[j] | >   | V[j+1] | es  | SIEMPRE |     |
| --- | ------------ | --- | --- | --- | --- | ------ | --- | ---- | --- | ------ | --- | ------- | --- |
}
verdadero.
}
|     | ¿Iteraciones |     | bucle |     | externo? |     | Realiza |     | N-1 | iteraciones, |     | es  | decir, |
| --- | ------------ | --- | ----- | --- | -------- | --- | ------- | --- | --- | ------------ | --- | --- | ------ |
V={9,7,5,1}, N=4
|     | desde | 1 hasta |     | N-1. |     |     |     |     |     |     |     |     |     |
| --- | ----- | ------- | --- | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
à Bucle externo (i<4)=[1,2,3]
i=1 ¿Iteraciones bucle interno? Realiza N-i iteraciones, es decir,
à Bucle interno (j<3)=[0,1,2]
|     | desde | 0 hasta |     | N-i-1 | à   | 1 hasta |     | N-i |     |     |     |     |     |
| --- | ----- | ------- | --- | ----- | --- | ------- | --- | --- | --- | --- | --- | --- | --- |
j=0, ¿V[0] > V[1]? ¿9 > 7? SI, V={7,9,5,1}
j=1, ¿V[1] > V[2]? ¿9 > 5? SI, V={7,5,9,1}
j=2, ¿V[2] > V[3]? ¿9 > 1? SI, V={7,5,1,9}
|     |     | 𝑵%𝟏 | 𝑵%𝒊 |     |     | 𝑵%𝟏 |     |      |      |     | 𝑵%𝟏   | 𝑵%𝟏   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ---- | ---- | --- | ----- | ----- | --- |
| i=2 | 𝑻 𝑵 | = $ | $   | 𝟑   | =   | $   | 𝟑 * | (𝑵 − | 𝒊) = | 𝟑   | * $ 𝑵 | − $ 𝒊 | =   |
à Bucle interno (j<2)=[0,1]
|     |     |     | 𝒊"𝟏 𝒋"𝟏 |     |     | 𝒊"𝟏 |     |     |     |     | 𝒊"𝟏 | 𝒊"𝟏 |     |
| --- | --- | --- | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
j=0, ¿V[0] > V[1]? ¿7 > 5? SI, V={5,7,1,9}
j=1, ¿V[1] > V[2]? ¿7 > 1? SI, V={5,1,7,9}
|     |     |     |     |     | 𝑵   | −   | 𝟏 * | 𝑵 − | 𝟏   | + 𝟏 |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
i=3
|                           | = 𝟑 | * 𝑵 | * 𝑵 − | 𝟏 − |     |     |     |     |     |     | =   |     |     |
| ------------------------- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| à Bucle interno (j<1)=[0] |     |     |       |     |     |     |     | 𝟐   |     |     |     |     |     |
j=0, ¿V[0] > V[1]? ¿5 > 1? SI, V={1,5,7,9}
|     |     |     |       |     | 𝑵   | − 𝟏 | * 𝑵 |     |     | 𝑵   | − 𝟏 * 𝑵 |     |     |
| --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | ------- | --- | --- |
|     | = 𝟑 | * 𝑵 | * 𝑵 − | 𝟏 − |     |     |     | =   | 𝟑 * |     |         | =   |     |
|     |     |     |       |     |     | 𝟐   |     |     |     |     | 𝟐       |     |     |
𝟑
|     | =   | * (𝑵𝟐−𝑵) |     |     |     |     |     |     |     |     |     |     |     |
| --- | --- | -------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
𝟐
𝑶(𝑵𝟐)
|     | à 𝑻(𝑵) | ∈   |     |     |     |     |     |     |     |     |     |     |     |
| --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

ALGORITMO BURBUJA
| for (i=1; i | < N; i++) { |     |     |     |     |     |     |        |     |               |     |        |     |     |              |     |            |        |
| ----------- | ----------- | --- | --- | --- | --- | --- | --- | ------ | --- | ------------- | --- | ------ | --- | --- | ------------ | --- | ---------- | ------ |
|             |             |     |     |     |     |     |     | Tamaño |     | del problema: |     | Número |     |     | de elementos |     | del vector | V (N). |
for (j=0; j < N-i; j++) {
if (V[j] > V[j+1]) {
|     |     |     |     |     |     |     |     | Medida |     | Significativa: |     |     |     | Número |     |     | de  | asignaciones |
| --- | --- | --- | --- | --- | --- | --- | --- | ------ | --- | -------------- | --- | --- | --- | ------ | --- | --- | --- | ------------ |
aux = V[j];
|     |     |     |     |     |     |     |     | (lecturas/escrituras) |     |     |     | de  | elementos |     | del | vector | V.  |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --------------------- | --- | --- | --- | --- | --------- | --- | --- | ------ | --- | --- |
V[j] = V[j+1];
V[j+1] = aux;
|     |     |     |     |     |     |     |     | Caso | Medio: |     | El orden | de  | los | elementos |     | es  | aleatorio | y por tanto |
| --- | --- | --- | --- | --- | --- | --- | --- | ---- | ------ | --- | -------- | --- | --- | --------- | --- | --- | --------- | ----------- |
}
|     |     |     |     |     |     |     |     | debemos |     | contabilizar |     |     | la  | probabilidad |     | de  | realizar | o no las |
| --- | --- | --- | --- | --- | --- | --- | --- | ------- | --- | ------------ | --- | --- | --- | ------------ | --- | --- | -------- | -------- |
}
|     |     |     |     |     |     |     |     | asignaciones |     |     | en el | bucle | interno. |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ------------ | --- | --- | ----- | ----- | -------- | --- | --- | --- | --- | --- |
}
¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde 1 hasta N-1.
¿Iteraciones bucle interno? Realiza N-i iteraciones, es decir, desde 0 hasta N-i-1 à 1 hasta N-i
¿Probabilidad? Consideramos que en el 50% de los casos, la comparación V[j] > V[j+1] será FALSA (0
asignaciones) y el otro 50% de los casos, V[j] > V[j+1] será VERDADERO (3 asignaciones).
|     | 𝑵%𝟏 𝑵%𝒊 |     |       |     |     |     | 𝑵%𝟏 | 𝑵%𝒊 |     |     | 𝑵%𝟏      |      |      |     | 𝑵%𝟏 | 𝑵%𝟏   |     |     |
| --- | ------- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | -------- | ---- | ---- | --- | --- | ----- | --- | --- |
|     |         | 𝟏   |       |     | 𝟏   |     |     |     | 𝟑   |     | 𝟑        |      |      | 𝟑   |     |       |     |     |
| 𝑻 𝑵 | = $ $   |     | * 𝟑 + | 𝟏   | − * | 𝟎   | = $ | $   |     | =   | $ *      | (𝑵 − | 𝒊) = |     | * $ | 𝑵 − $ | 𝒊 = |     |
|     |         | 𝟐   |       |     | 𝟐   |     |     |     | 𝟐   |     | 𝟐        |      |      | 𝟐   |     |       |     |     |
|     | 𝒊"𝟏 𝒋"𝟏 |     |       |     |     |     | 𝒊"𝟏 | 𝒋"𝟏 |     |     | 𝒊"𝟏      |      |      |     | 𝒊"𝟏 | 𝒊"𝟏   |     |     |
| 𝟑   |         |     | 𝑵     | − 𝟏 | * 𝑵 | − 𝟏 | + 𝟏 |     |     |     |          |      |      |     |     |       |     |     |
| = * | 𝑵 * 𝑵 − | 𝟏 − |       |     |     |     |     | =   |     |     |          |      |      |     |     |       |     |     |
| 𝟐   |         |     |       |     | 𝟐   |     |     |     |     |     |          |      |      |     |     |       |     |     |
| 𝟑   |         |     | 𝑵     | − 𝟏 | * 𝑵 | 𝟑   | 𝑵   | − 𝟏 | * 𝑵 | 𝟑   |          |      |      |     |     |       |     |     |
| = * | 𝑵 * 𝑵 − | 𝟏 − |       |     |     | =   | *   |     |     | =   | * (𝑵𝟐−𝑵) |      |      |     |     |       |     |     |
| 𝟐   |         |     |       | 𝟐   |     | 𝟐   |     | 𝟐   |     | 𝟒   |          |      |      |     |     |       |     |     |
𝑶(𝑵𝟐)
| à 𝑻(𝑵) | ∈   |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |
| ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

ALGORITMO
SELECCIÓN DIRECTA
for (i=0; i < N-1; i++) {
| k = i;       | V={4,2,3,1}, N=4      |     |
| ------------ | --------------------- | --- |
| Min = V[i];  | à Bucle externo (i<3) |     |
for (j=i+1; j<N; j++) {
if (V[j] < Min) {
i=0, j=1, k=0, Min=V[i]=V[0]={4,2,3,1}
| k = j;      | #Buscar el mínimo, i=0 a N-1: {4,2,3,1} |     |
| ----------- | --------------------------------------- | --- |
| Min = V[j]; | à                                       |     |
Bucle interno (j<4)
| }   | j=1, ¿V[1] < Min? ¿{4,2,3,1} < 4? SI, k=1, Min=2 |     |
| --- | ------------------------------------------------ | --- |
}
j=2, ¿V[2] < Min? ¿{4,2,3,1} < 2? NO
V[k] = V[i];  j=3, ¿V[3] < Min? ¿{4,2,3,1} < 2? SI, k=3, Min=1
| V[i] = Min; | INTERCAMBIO: V={4,2,3,1} à | {1,2,3,4} |
| ----------- | -------------------------- | --------- |
}
i=1, j=2, k=1, Min=V[i]=V[1]={1,2,3,4}
#Buscar el mínimo, i=1 a N-1: {1,2,3,4}
à Bucle interno (j<4)
|     | j=2, ¿V[2] < Min? ¿{1,2,3,4} | < 2? NO |
| --- | ---------------------------- | ------- |
|     | j=3, ¿V[3] < Min? ¿{1,2,3,4} | < 2? NO |
INTERCAMBIO: V={1,2,3,4} à
{1,2,3,4}
i=2, j=3, k=2, Min=V[i]=V[2]={1,2,3,4}
#Buscar el mínimo, i=2 a N-1: {1,2,3,4}
à Bucle interno (j<4)
|     | j=3, ¿V[3] < Min? ¿{1,2,3,4} | < 3? NO   |
| --- | ---------------------------- | --------- |
|     | INTERCAMBIO: V={1,2,3,4} à   | {1,2,3,4} |

ALGORITMO
SELECCIÓN DIRECTA
| for (i=0; i | < N-1; i++) { |     |     |     |     |     |     |     |     |     |     |
| ----------- | ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
k = i; Tamaño del problema: Número de elementos del vector V (N).
Min = V[i];
for (j=i+1; j<N; j++) {  Medida Significativa: Número de comparaciones con elementos del
if (V[j] < Min) {
|     |     |     |     |     | vector V. |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --------- | --- | --- | --- | --- | --- | --- |
k = j;
Min = V[j];
Caso Mejor = Caso Peor = Caso Medio: En todos los casos el orden
} de los datos es independiente del número de comparaciones con
}
|     |     |     |     |     | elementos | del | vector V. |     |     |     |     |
| --- | --- | --- | --- | --- | --------- | --- | --------- | --- | --- | --- | --- |
V[k] = V[i];
V[i] = Min; ¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde
| }   |     |     |     |     | 0 hasta | N-2, o | lo que es | lo mismo, | desde | 1 hasta | N-1. |
| --- | --- | --- | --- | --- | ------- | ------ | --------- | --------- | ----- | ------- | ---- |
¿Iteraciones bucle interno? Realiza N-i-1 iteraciones, es decir,
|     |           |     |     |       | desde i+1 | hasta | N-1, o lo | que es | lo mismo, | desde | 1 hasta N-i-1. |
| --- | --------- | --- | --- | ----- | --------- | ----- | --------- | ------ | --------- | ----- | -------------- |
|     | 𝑵%𝟏 𝑵%𝒊%𝟏 |     | 𝑵%𝟏 |       |           |       |           |        |           |       |                |
| 𝑻 𝑵 | = $ $     | 𝟏 = | $(𝑵 | − 𝒊 − | 𝟏) =      |       |           |        |           |       |                |
|     |           |     |     |       |           |       |           |        | 𝑵 − 𝟏 *   | 𝑵     |                |
|     | 𝒊"𝟏 𝒋"𝟏   |     | 𝒊"𝟏 |       |           |       |           | =      |           | − 𝑵 − | 𝟏 =            |
𝟐
| 𝑵%𝟏 | 𝑵%𝟏 | 𝑵%𝟏 |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     |     |     |     |     |     |     |     | 𝟏   | 𝟏   |     |
𝑵𝟐
| = $ | 𝑵 − $     | 𝒊 − $ 𝟏 | =     |     |      |        |     | =   | * −    | * 𝑵 − 𝑵 | − 𝟏 = |
| --- | --------- | ------- | ----- | --- | ---- | ------ | --- | --- | ------ | ------- | ----- |
|     |           |         |       |     |      |        |     |     | 𝟐      | 𝟐       |       |
| 𝒊"𝟏 | 𝒊"𝟏       | 𝒊"𝟏     |       |     |      |        |     |     |        |         |       |
|     |           |         |       |     |      |        |     |     | 𝟏      | 𝟑       |       |
|     |           | 𝑵 − 𝟏   | * 𝑵 − | 𝟏 + | 𝟏    |        |     | =   | * 𝑵𝟐 − | * 𝑵 − 𝟏 |       |
|     |           |         |       |     |      |        |     |     | 𝟐      | 𝟐       |       |
| = 𝑵 | * 𝑵 − 𝟏 − |         |       |     | − (𝑵 | − 𝟏) = |     |     |        |         |       |
𝟐
|     |           | 𝑵 − 𝟏 | * 𝑵 |     |     |     |     |        |         |     |     |
| --- | --------- | ----- | --- | --- | --- | --- | --- | ------ | ------- | --- | --- |
|     |           |       |     |     |     |     |     | à 𝑻(𝑵) | ∈ 𝜽(𝑵𝟐) |     |     |
| = 𝑵 | * 𝑵 − 𝟏 − |       | − 𝑵 | − 𝟏 | =   |     |     |        |         |     |     |
𝟐

ALGORITMO
SELECCIÓN DIRECTA
for (i=0; i < N-1; i++) {
k = i; Tamaño del problema: Número de elementos del vector V (N).
Min = V[i];
for (j=i+1; j<N; j++) {  Medida Significativa: Número de asignaciones (lecturas/escrituras) de
if (V[j] < Min) {
|     |     | elementos |     | del vector | V.  |     |     |     |
| --- | --- | --------- | --- | ---------- | --- | --- | --- | --- |
k = j;
Min = V[j];
Caso Mejor: El orden de los elementos del vector es ASCENDENTE,
| }   |     | es  | decir, | V[j] < Min | es SIEMPRE | falso. |     |     |
| --- | --- | --- | ------ | ---------- | ---------- | ------ | --- | --- |
}
V[k] = V[i];  ¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde
V[i] = Min; 0 hasta N-2, o lo que es lo mismo, desde 1 hasta N-1.
}
¿Iteraciones bucle interno? Realiza N-i-1 iteraciones, es decir,
|     |     | desde | i+1 | hasta | N-1, o lo que | es lo | mismo, desde | 1 hasta N-i-1. |
| --- | --- | ----- | --- | ----- | ------------- | ----- | ------------ | -------------- |
V={1,2,3,4}, N=4
à Bucle externo (i<3)
i=0, j=1, k=0, Min=V[i]=V[0]={1,2,3,4}
|     |     |     |     | 𝑵%𝟏 | 𝑵%𝒊%𝟏 |     |     |     |
| --- | --- | --- | --- | --- | ----- | --- | --- | --- |
#Buscar el mínimo, i=0 a N-1: {1,2,3,4}
à Bucle interno (j<4)
|     |     |     | 𝑻 𝑵 | = $ 𝟏 | + $ | 𝟎 + 𝟏 + | 𝟏 = |     |
| --- | --- | --- | --- | ----- | --- | ------- | --- | --- |
j=1, ¿V[1] < Min? ¿{1,2,3,4} < 1? NO
j=2, ¿V[2] < Min? ¿{1,2,3,4} < 1? NO
|     |     |     |     | 𝒊"𝟏 | 𝒋"𝟏 |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
j=3, ¿V[3] < Min? ¿{1,2,3,4} < 1? NO
| INTERCAMBIO: V={1,2,3,4} à | {1,2,3,4} |     |     |     |     |     |     |     |
| -------------------------- | --------- | --- | --- | --- | --- | --- | --- | --- |
𝑵%𝟏
i=1, j=2, k=1, Min=V[i]=V[1]={1,2,3,4}
| #Buscar el mínimo, i=1 a N-1: {1,2,3,4} |     |     | = $ | 𝟑 = 𝟑 | * (𝑵 − 𝟏) | =   |     |     |
| --------------------------------------- | --- | --- | --- | ----- | --------- | --- | --- | --- |
à Bucle interno (j<4)
| j=2, ¿V[2] < Min? ¿{1,2,3,4} | < 2? NO   |     | 𝒊"𝟏  |     |     |     |     |     |
| ---------------------------- | --------- | --- | ---- | --- | --- | --- | --- | --- |
| j=3, ¿V[3] < Min? ¿{1,2,3,4} | < 2? NO   |     |      |     |     |     |     |     |
| INTERCAMBIO: V={1,2,3,4} à   | {1,2,3,4} |     |      |     |     |     |     |     |
|                              |           |     | = 𝟑𝑵 | − 𝟑 |     |     |     |     |
i=2, j=3, k=2, Min=V[i]=V[2]={1,2,3,4}
#Buscar el mínimo, i=2 a N-1: {1,2,3,4}
|     |     |     | 𝑻(𝑵) | ∈ 𝛀(𝑵) |     |     |     |     |
| --- | --- | --- | ---- | ------ | --- | --- | --- | --- |
à Bucle interno (j<4)
| j=3, ¿V[3] < Min? ¿{1,2,3,4} | < 3? NO   |     |     |     |     |     |     |     |
| ---------------------------- | --------- | --- | --- | --- | --- | --- | --- | --- |
| INTERCAMBIO: V={1,2,3,4} à   | {1,2,3,4} |     |     |     |     |     |     |     |

ALGORITMO
SELECCIÓN DIRECTA
for (i=0; i < N-1; i++) {
k = i; Tamaño del problema: Número de elementos del vector V (N).
Min = V[i];
for (j=i+1; j<N; j++) {  Medida Significativa: Número de asignaciones (lecturas/escrituras) de
if (V[j] < Min) {
|     |     | elementos |     |     | del vector |     | V.  |     |     |     |     |     |
| --- | --- | --------- | --- | --- | ---------- | --- | --- | --- | --- | --- | --- | --- |
k = j;
Min = V[j];
Caso Peor: El orden de los elementos del vector es DESCENDENTE, es
} decir, V[j] < Min es SIEMPRE verdadero. Como va ordenándose, no se
}
|     |     | cumple |     | siempre, |     | es  | imposible |     | (ver | ejemplo). |     |     |
| --- | --- | ------ | --- | -------- | --- | --- | --------- | --- | ---- | --------- | --- | --- |
V[k] = V[i];
V[i] = Min; ¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde 0
| }   |     | hasta | N-2, |     | o lo | que | es lo mismo, |     | desde |     | 1 hasta | N-1. |
| --- | --- | ----- | ---- | --- | ---- | --- | ------------ | --- | ----- | --- | ------- | ---- |
¿Iteraciones bucle interno? Realiza N-i-1 iteraciones, es decir, desde
V={4,3,2,1}, N=4
à Bucle externo (i<3) i+1 hasta N-1, o lo que es lo mismo, desde 1 hasta N-i-1.
i=0, j=1, k=0, Min=V[i]=V[0]={4,3,2,1}
| #Buscar el mínimo, i=0 a N-1: {4,3,2,1} |     |     |     | 𝑵%𝟏 |     | 𝑵%𝒊%𝟏 |        |     |     | 𝑵%𝟏 |     | 𝑵%𝒊%𝟏 |
| --------------------------------------- | --- | --- | --- | --- | --- | ----- | ------ | --- | --- | --- | --- | ----- |
| à Bucle interno (j<4)                   |     |     | 𝑻 𝑵 | = $ | 𝟏+  | $     | 𝟏 +𝟏+𝟏 |     | =   | $   | 𝟑+  | $ 𝟏 = |
j=1, ¿V[1] < Min? ¿{4,3,2,1} < 4? SI, Min=3
| j=2, ¿V[2] < Min? ¿{4,3,2,1} < 3? SI, Min=2 |     |     |     | 𝒊"𝟏 |     | 𝒋"𝟏 |     |     |     | 𝒊"𝟏 |     | 𝒋"𝟏 |
| ------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
j=3, ¿V[3] < Min? ¿{4,3,2,1} < 2? SI, Min=1
| INTERCAMBIO: V={4,3,2,1} à | {1,3,2,4} |     |     |     |     |     |     |     |     |     |     |     |
| -------------------------- | --------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|                            |           |     |     | 𝑵%𝟏 |     |     |     | 𝑵%𝟏 | 𝑵%𝟏 |     | 𝑵%𝟏 |     |
i=1, j=2, k=1, Min=V[i]=V[1]={1,3,2,4} = $ 𝟑+𝑵−𝒊−𝟏 = $𝟐+ $𝑵− $𝒊 =
#Buscar el mínimo, i=1 a N-1: {1,3,2,4}
|     |     |     |     | 𝒊"𝟏 |     |     |     | 𝒊"𝟏 | 𝒊"𝟏 |     | 𝒊"𝟏 |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
à Bucle interno (j<4)
| j=2, ¿V[2] < Min? ¿{1,3,2,4} | < 3? SI, Min=2 |     |     |        |     |     |     |     |     |     |     |     |
| ---------------------------- | -------------- | --- | --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- |
|                              |                |     |     |        |     |     |     |     | 𝑵−𝟏 | +𝑵  |     |     |
| j=3, ¿V[3] < Min? ¿{1,3,2,4} | < 2? NO        |     |     |        |     |     |     |     |     |     |     |     |
|                              |                |     | =   | 𝟐+ 𝑵−𝟏 |     | +𝑵+ | 𝑵−𝟏 | −   |     |     | =   |     |
| INTERCAMBIO: V={1,3,2,4} à   | {1,2,3,4}      |     |     |        |     |     |     |     |     | 𝟐   |     |     |
i=2, j=3, k=2, Min=V[i]=V[2]={1,2,3,4}
|     |     |     |     | 𝟏   | 𝟏   |     |     |     | 𝟏   |     | 𝟑   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
#Buscar el mínimo, i=2 a N-1: {1,2,3,4}
|                              |           |     | =    | +𝑵𝟐 | −     | +𝑵+𝟐+𝑵−𝟐 |     | =   | ∗𝑵𝟐 | +   | ∗𝑵−𝟐 |     |
| ---------------------------- | --------- | --- | ---- | --- | ----- | -------- | --- | --- | --- | --- | ---- | --- |
| à Bucle interno (j<4)        |           |     |      | 𝟐   | 𝟐     |          |     |     | 𝟐   |     | 𝟐    |     |
| j=3, ¿V[3] < Min? ¿{1,2,3,4} | < 3? NO   |     |      |     |       |          |     |     |     |     |      |     |
| INTERCAMBIO: V={1,2,3,4} à   | {1,2,3,4} |     |      |     |       |          |     |     |     |     |      |     |
|                              |           |     | 𝑻(𝑵) | ∈   | 𝑶(𝑵𝟐) |          |     |     |     |     |      |     |

ALGORITMO
| for (i=0; i |     | < N-1; i++) { |     |     |     |     |     |     |     |     |     |     |     | SELECCIÓN DIRECTA |     |     |
| ----------- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ----------------- | --- | --- |
k = i;
|     |     |     |     | Tamaño | del | problema: |     | Número |     | de  | elementos |     | del | vector | V (N). |     |
| --- | --- | --- | --- | ------ | --- | --------- | --- | ------ | --- | --- | --------- | --- | --- | ------ | ------ | --- |
Min = V[i];
for (j=i+1; j<N; j++) {
Medida Significativa: Número de asignaciones (lecturas/escrituras) de
if (V[j] < Min) {
|     |     |     |     | elementos |     | del | vector | V.  |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --------- | --- | --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
k = j;
Min = V[j];
Caso Medio: El orden de los elementos es aleatorio y por tanto
}
|     |     |     |     | debemos |     | contabilizar |     |     | la  | probabilidad |     |     | de  | realizar | o no | las |
| --- | --- | --- | --- | ------- | --- | ------------ | --- | --- | --- | ------------ | --- | --- | --- | -------- | ---- | --- |
}
|     |     |     |     | asignaciones |     | en  | el  | bucle | interno. |     |     |     |     |     |     |     |
| --- | --- | --- | --- | ------------ | --- | --- | --- | ----- | -------- | --- | --- | --- | --- | --- | --- | --- |
V[k] = V[i];
V[i] = Min;
¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde
}
|     |     |     |     | 0 hasta |     | N-2, o | lo que | es  | lo mismo, |     | desde |     | 1 hasta | N-1. |     |     |
| --- | --- | --- | --- | ------- | --- | ------ | ------ | --- | --------- | --- | ----- | --- | ------- | ---- | --- | --- |
𝑖
|     |     | 𝑁 − | 𝑖 − 1 |     |     |     |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
¿Iteraciones bucle interno? Realiza N-i-1 iteraciones, es decir, desde
|     |     |     | …   | i+1 hasta |     | N-1, | o lo | que | es lo | mismo, |     | desde | 1 hasta | N-i-1. |     |     |
| --- | --- | --- | --- | --------- | --- | ---- | ---- | --- | ----- | ------ | --- | ----- | ------- | ------ | --- | --- |
𝑉[𝑖]
1
¿Probabilidad? Tendremos que analizar las probabilidad de encontrar
Ordenado
2
1 el mínimo entre los elementos que tengamos en cada iteración del
3
|     |     |     |     | bucle | interno: |     |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | ----- | -------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
…
|     |     |     |     |     |     |     | 1   | 1   |     |     | 1   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
1
|     |     |     |     |     |     |     |     | +   | + ⋯+ |     | =   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- | --- | --- | --- | --- | --- | --- | --- |
𝑁−𝑖
|     |     |     |     |     |     |     | 2   | 3   |     | 𝑁   | − 𝑖 |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     | 2   |     | 4   |     |     |     |     |     |     |     |     |     |     |     |     |     |
*%+
|     | 0 1 2 | 3 4 | 5 6 |     |     |     |     |     | 1   |     |     | 1   |     |     |     |     |
| --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |       |     |     |     |     |     | =   | $   | ∗   | 𝟏 + | 1   | −   | ∗ 𝟎 |     |     |     |
|     | 1 2 6 | 3 9 | 4 7 |     |     |     |     |     |     |     |     |     |     |     |     |     |
|     |       |     |     |     |     |     |     |     | 𝑗   |     |     | 𝑗   |     |     |     |     |
(")
1
Ordenado
|     |     | 2   | 1   |     |     |     |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
3 1
𝑁 = 7
4
𝑖 = 2 1
5

ALGORITMO
SELECCIÓN DIRECTA
|     |     | 𝑵%𝟏 |     | 𝑵%𝒊 |     |       |     |     |       |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | ----- | --- | --- | ----- | --- | --- | --- | --- | --- |
|     |     |     |     |     | 𝟏   |       | 𝟏   |     |       |     |     |     |     |     |
| 𝑻   | 𝑵 = | $   | 𝟏 + | $   |     | ∗ 𝟏 + | 𝟏 − | ∗ 𝟎 | + 𝟏 + | 𝟏 = |     |     |     |     |
|     |     |     |     |     | 𝒋   |       | 𝒋   |     |       |     |     |     |     |     |
|     |     | 𝒊"𝟏 |     | 𝒋"𝟐 |     |       |     |     |       |     |     |     |     |     |
|     | 𝑵%𝟏 |     | 𝑵%𝒊 |     |     |       |     |     |       | 𝑵%𝟏 | 𝑵%𝟏 |     |     |     |
(𝑵−𝟏)
𝟏
|     |     |     |     |     |     |     |     |     |     | $𝒍𝒐𝒈(𝑵−𝒊) | = $𝒍𝒐𝒈(𝒊) | = (𝑵−𝟏)∗𝒍𝒐𝒈 |     | 𝑵−𝟏 − |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --------- | --------- | ----------- | --- | ----- |
|     | = $ | 𝟑   | + $ |     | =   |     |     |     |     |           |           |             |     |       |
𝟐
𝒋
|     |     |     |       |     |     |     |     |     |     | 𝒊"𝟏     | 𝒊"𝟏     |     |     |     |
| --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | ------- | ------- | --- | --- | --- |
|     | 𝒊"𝟏 |     | 𝒋"𝟐   |     |     |     |     |     |     |         |         |     |     |     |
|     |     |     |       |     |     |     |     |     |     | 𝒊 = 𝟏 → | 𝒍𝒐𝒈 𝑵−𝟏 |     |     |     |
|     | 𝑵%𝟏 |     |       |     |     |     |     |     |     | 𝒊 = 𝟐 → | 𝒍𝒐𝒈 𝑵−𝟐 |     |     |     |
|     | = $ | 𝟑   | + 𝒍𝒐𝒈 | 𝑵   | − 𝒊 | =   |     |     |     | 𝒊 = 𝟑 → | 𝒍𝒐𝒈 𝑵−𝟑 |     |     |     |
…
𝒊"𝟏
|     |     |     |     |     |     |       |     |     |     | 𝒊 = 𝑵−𝟏 | → 𝒍𝒐𝒈 𝑵−(𝑵−𝟏) |     | = 𝒍𝒐𝒈 | 𝟏   |
| --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- | ------- | ------------- | --- | ----- | --- |
|     | 𝑵%𝟏 |     | 𝑵%𝟏 |     |     |       |     |     |     |         |               |     |       |     |
|     | = $ | 𝟑 + | $   | 𝒍𝒐𝒈 | 𝑵   | − 𝒊 = |     |     |     |         |               |     |       |     |
|     | 𝒊"𝟏 |     | 𝒊"𝟏 |     |     |       |     |     |     |         |               |     |       |     |
𝑵 − 𝟏
|     | = 𝟑 * | 𝑵 − | 𝟏   | + 𝑵 | − 𝟏 | * 𝒍𝒐𝒈 | 𝑵 − 𝟏 − |     | =   |     |     |     |     |     |
| --- | ----- | --- | --- | --- | --- | ----- | ------- | --- | --- | --- | --- | --- | --- | --- |
𝟐
𝟓
|     | = 𝑵 | − 𝟏 | * 𝒍𝒐𝒈 | 𝑵   | − 𝟏 | + * | 𝑵 − 𝟏 |     |     |     |     |     |     |     |
| --- | --- | --- | ----- | --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- |
𝟐
|     | 𝑻(𝑵) | ∈ 𝑶(𝑵 | ∗   | 𝒍𝒐𝒈 | 𝑵 ) |     |     |     |     |     |     |     |     |     |
| --- | ---- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

ALGORITMO
INSERCIÓN DIRECTA
for (i=1; i<N; i++){ V={7,4,6,5,9}, N=5
X = V[i];
j = i - 1;
enc= false;
#Iter.1
while (j>=0 && !enc){
i=1, X=V[i]=4, j=i-1=0, enc=false
if (X < V[j]) { # Buscamos la posición de X en los i=1 elementos anteriores (parte ordenada)
V[j+1] = V[j]; ¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[0]? ¿4<{7,4,6,5,9}? SI
j = j - 1;
V[j+1]=V[j] | V[1]=V[0] | V:{7,7,6,5,9}
}
j=j-1=-1
else enc=true;
¿(j>=0) && (!enc)? NO
} V[j+1]=X | V[0]=4 | V:{4,7,6,5,9}
V[j+1] = X;
}
#Iter.2
i=2, X=V[i]=6, j=i-1=1, enc=false
# Buscamos la posición de X en los i=2 elementos anteriores (parte ordenada)
¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[1]? ¿6<{4,7,6,5,9}? SI
V[j+1]=V[j] | V[2]=V[1] | V:{4,7,7,5,9}
j=j-1=0
¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[0]? ¿6<{4,7,7,5,9}? NO
enc=true
¿(j>=0) && (!enc)? NO
V[j+1]=X | V[1]=6 | V:{4,6,7,5,9}

ALGORITMO
INSERCIÓN DIRECTA
for (i=1; i<N; i++){ V={7,4,6,5,9}, N=5
X = V[i];
j = i - 1;
enc= false;
#Iter.3
while (j>=0 && !enc){
i=3, X=V[i]=5, j=i-1=2, enc=false
if (X < V[j]) { # Buscamos la posición de X en los i=3 elementos anteriores (parte ordenada)
V[j+1] = V[j]; ¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[2]? ¿5<{4,6,7,5,9}? SI
j = j - 1;
V[j+1]=V[j] | V[3]=V[2] | V:{4,6,7,7,9}
}
j=j-1=1
else enc=true;
¿(j>=0) && (!enc)? SI
} ¿X<V[j]? ¿X<V[1]? ¿5<{4,6,7,7,9}? SI
V[j+1] = X; V[j+1]=V[j] | V[2]=V[1] | V:{4,6,6,7,9}
} j=j-1=0
¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[0]? ¿5<{4,6,6,7,9}? NO
enc=true
¿(j>=0) && (!enc)? NO
V[j+1]=X | V[1]=5 | V:{4,5,6,7,9}
#Iter.4
i=4, X=V[i]=9, j=i-1=3, enc=false
# Buscamos la posición de X en los i=4 elementos anteriores (parte ordenada)
¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[3]? ¿9<{4,5,6,7,9}? NO
enc=true
¿(j>=0) && (!enc)? NO
V[j+1]=X | V[4]=9 | V:{4,5,6,7,9}

ALGORITMO
for (i=1; i<N; i++){
INSERCIÓN DIRECTA
X = V[i];
j = i - 1;
Tamaño del problema: Número de elementos del vector V (N).
enc= false;
while (j>=0 && !enc){
Medida Significativa: Número de comparaciones con vector V.
if (X < V[j]) {
V[j+1] = V[j];
Caso Mejor: El orden de los elementos del vector es ASCENDENTE, es
j = j - 1;
decir, en el bucle interno, se hará una única comparación ¿X<V[j]?, a
}
continuación, enc=true (sale del bucle interno).
else enc=true;
}
¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde 1
V[j+1] = X;
hasta N-1.
}
V={1,2,3,4}, N=4
¿Iteraciones bucle interno? En este caso (caso mejor), realiza 1 única
iteración, es decir desde 1 hasta 1.
#Iter.1
i=1, X=V[i]=2, j=i-1=0, enc=false
¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[0]? ¿2<{1,2,3,4}? NO
enc=true *%9 9 *%9
¿(j>=0) && (!enc)? NO
𝑇 𝑁 = $ $𝟏 = $ 1 = 𝑁 − 1
V[j+1]=X | V[1]=2 | V:{1,2,3,4}
+"9 ("9 +"9
#Iter.2
i=2, X=V[i]=3, j=i-1=1, enc=false
¿(j>=0) && (!enc)? SI 𝑇 𝑁 ∈ Ω(𝑁)
¿X<V[j]? ¿X<V[0]? ¿3<{1,2,3,4}? NO
enc=true
¿(j>=0) && (!enc)? NO
V[j+1]=X | V[2]=3 | V:{1,2,3,4}
#Iter.3
i=3, X=V[i]=4, j=i-1=2, enc=false
¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[0]? ¿4<{1,2,3,4}? NO
enc=true
¿(j>=0) && (!enc)? NO
V[j+1]=X | V[3]=4 | V:{1,2,3,4}

ALGORITMO
for (i=1; i<N; i++){
INSERCIÓN DIRECTA
X = V[i];
j = i - 1;
| Tamaño | del | problema: |     | Número |     | de elementos |     | del | vector | V   | (N). |
| ------ | --- | --------- | --- | ------ | --- | ------------ | --- | --- | ------ | --- | ---- |
enc= false;
while (j>=0 && !enc){
| Medida | Significativa: |     |     | Número |     | de comparaciones |     |     | con | vector | V.  |
| ------ | -------------- | --- | --- | ------ | --- | ---------------- | --- | --- | --- | ------ | --- |
if (X < V[j]) {
V[j+1] = V[j];
Caso Peor: El orden de los elementos del vector es DESCENDENTE, es
j = j - 1;
| decir, | en  | el bucle |     | interno, | la  | posición | será | siempre | la  | posición | 0 de V. |
| ------ | --- | -------- | --- | -------- | --- | -------- | ---- | ------- | --- | -------- | ------- |
}
else enc=true;
¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde 1
}
| hasta | N-1. |     |     |     |     |     |     |     |     |     |     |
| ----- | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
V[j+1] = X;
}
¿Iteraciones bucle interno? En este caso (caso peor), realiza i
| iteraciones, |     | es  | decir | desde |     | i-1 hasta | 0.  |     |     |     |     |
| ------------ | --- | --- | ----- | ----- | --- | --------- | --- | --- | --- | --- | --- |
|              |     |     | *%9   | +     |     | *%9       |     |     |     |     |     |
|              | 𝑇   | 𝑁   | = $   | $1    |     | = $       | 𝑖 = |     |     |     |     |
|              |     |     | +"9   | ("9   |     | +"9       |     |     |     |     |     |
|              |     | 𝑁   | − 1   | ∗ 𝑁   | − 1 | + 1       |     |     |     |     |     |
|              | =   |     |       |       |     |           | =   |     |     |     |     |
2
|     |     | 𝑁 ∗ | (𝑁 − | 1)  |     |     |     |     |     |     |     |
| --- | --- | --- | ---- | --- | --- | --- | --- | --- | --- | --- | --- |
=
2
|     |     | 𝑁)  | − 𝑁 |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
=
2
|     | 𝑇   | 𝑁 ∈ | 𝑂(𝑁)) |     |     |     |     |     |     |     |     |
| --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- |

ALGORITMO
| for (i=1; i<N; i++){  |     |     |     |     |     |     | INSERCIÓN DIRECTA |     |
| --------------------- | --- | --- | --- | --- | --- | --- | ----------------- | --- |
X = V[i];
|         |      |     | Tamaño | del problema: | Número | de elementos | del vector | V (N). |
| ------- | ---- | --- | ------ | ------------- | ------ | ------------ | ---------- | ------ |
| j = i - | 1;   |     |        |               |        |              |            |        |
enc= false;
|     |     |     | Medida | Significativa: | Número | de comparaciones | con | vector V. |
| --- | --- | --- | ------ | -------------- | ------ | ---------------- | --- | --------- |
while (j>=0 && !enc){
if (X < V[j]) {
Caso Medio: El orden de los elementos es aleatorio y por tanto debemos
V[j+1] = V[j];
contabilizar la probabilidad de realizar o no las comparaciones con
| j = j - | 1;  |     |     |     |     |     |     |     |
| ------- | --- | --- | --- | --- | --- | --- | --- | --- |
elementos.
}
else enc=true;
¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde 1
}
|     |     |     | hasta | N-1. |     |     |     |     |
| --- | --- | --- | ----- | ---- | --- | --- | --- | --- |
V[j+1] = X;
}
¿Iteraciones bucle interno? Realiza i iteraciones, es decir desde i-1
|     |     |     | hasta | 0, depende | de la probabilidad. |     |     |     |
| --- | --- | --- | ----- | ---------- | ------------------- | --- | --- | --- |
Probabilidad: La probabilidad de encontrar el hueco (x<V[j] resulte falso) entre los i elementos será: 1/i.
Además, teniendo en cuenta que, dependiendo de la iteración en la que encuentre el hueco, se harán j
comparaciones.
| 0 1 2 | 3 4 | N-1 |     |     |     |     |     |     |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
𝑋 … i=1, el elemento X se comparará con 1 elemento, por tanto, probabilidad  ! de realizar la comparación.
!
|     | …   |     |     |     |     | !   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
𝑋 i=2, el elemento X se comparará con 2 elementos, por tanto, probabilidad  de realizar las {1,2} comparaciones.
"
|     | …   |     |     |     |     | !   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
𝑋 i=3, el elemento X se comparará con 3 elementos, por tanto, probabilidad  de realizar las {1,2,3} comparaciones.
#
𝑋 … i=4, el elemento X se comparará con 4 elementos, por tanto, probabilidad  ! de realizar las {1,2,3,4} comparaciones.
$
…
!
… 𝑋 i=N-1, el elemento X se comparará con N-1 elementos, por tanto, probabilidad  de realizar las {1,2,..,N-1} comparaciones.
%&!

ALGORITMO
INSERCIÓN DIRECTA
|     | *%9 + |       |     |       |     |     |     |     |     |
| --- | ----- | ----- | --- | ----- | --- | --- | --- | --- | --- |
|     |       | 1     | 1   |       |     |     |     |     |     |
| 𝑇 𝑁 | = $ $ | * 𝒋 + | 1 − | * 𝟎 = |     |     |     |     |     |
|     |       | 𝑖     | 𝑖   |       |     |     |     |     |     |
+"9 ("9
| *%9 | +     |     |     |     |     |         |         |         |     |
| --- | ----- | --- | --- | --- | --- | ------- | ------- | ------- | --- |
|     | 1     |     |     |     | 1   | 𝑁 − 1 * | 𝑁 − 1 + | 1       |     |
| = $ | $ * 𝑗 | =   |     |     |     |         |         |         |     |
|     |       |     |     |     | = * |         |         | + 𝑁 − 1 | =   |
𝑖
|     |     |     |     |     | 2   |         | 2       |     |     |
| --- | --- | --- | --- | --- | --- | ------- | ------- | --- | --- |
| +"9 | ("9 |     |     |     |     |         |         |     |     |
|     |     |     |     |     | 1   | 𝑁 − 1 * | 𝑁       |     |     |
| *%9 | +   |     |     |     |     |         |         |     |     |
|     |     |     |     |     | = * |         | + 𝑁 − 1 | =   |     |
1
|     |        |     |     |     | 2   | 2   |     |     |     |
| --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- |
| = $ | * $𝑗 = |     |     |     |     |     |     |     |     |
𝑖
| +"9 | ("9 |     |     |     |     |       |     |     |     |
| --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- |
|     |     |     |     |     | 𝑁)  | − 𝑁 𝑁 | − 1 |     |     |
|     |     |     |     |     | =   | +     | =   |     |     |
*%9
|     |            |     |     |     | 4   |     | 2   |     |     |
| --- | ---------- | --- | --- | --- | --- | --- | --- | --- | --- |
|     | 1 𝑖 ∗ (𝑖 + | 1)  |     |     |     |     |     |     |     |
| = $ | *          | =   |     |     |     |     |     |     |     |
𝑖 2
|     |     |     |     |     | 1   | 1   | 1   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
𝑁)
| +"9 |     |     |     |     | = * | + * 𝑁 | −   |     |     |
| --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- |
|     |     |     |     |     | 4   | 4     | 2   |     |     |
*%9
(𝑖 + 1)
|     |     |     |     |     | 𝑇(𝑁) | ∈ 𝑂(𝑁)) |     |     |     |
| --- | --- | --- | --- | --- | ---- | ------- | --- | --- | --- |
| = $ | =   |     |     |     |      |         |     |     |     |
2
+"9
*%9
1
| = * | $ 𝑖 + 1 = |     |     |     |     |     |     |     |     |
| --- | --------- | --- | --- | --- | --- | --- | --- | --- | --- |
2
+"9
*%9 *%9
1
| = * | $ 𝑖 + $ | 1 = |     |     |     |     |     |     |     |
| --- | ------- | --- | --- | --- | --- | --- | --- | --- | --- |
2
+"9 +"9

ALGORITMO
for (i=1; i<N; i++){
INSERCIÓN DIRECTA
X = V[i];
j = i - 1;
Tamaño del problema: Número de elementos del vector V (N).
enc= false;
while (j>=0 && !enc){
Medida Significativa: Número de asignaciones (lecturas/escrituras) de
if (X < V[j]) {
elementos del vector V.
V[j+1] = V[j];
j = j - 1;
Caso Mejor: El orden de los elementos del vector es ASCENDENTE.
}
else enc=true;
¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde 1
}
hasta N-1.
V[j+1] = X;
}
¿Iteraciones bucle interno? En este caso (caso mejor), realiza 1 única
V={1,2,3,4}, N=4
iteración, es decir desde 1 hasta 1. Sin embargo, no se realiza ninguna
asignación.
#Iter.1
i=1, X=V[i]=2, j=i-1=0, enc=false
¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[0]? ¿2<{1,2,3,4}? NO
enc=true *%9 9
¿(j>=0) && (!enc)? NO
𝑇 𝑁 = $ 𝟏 + $(𝟎) + 𝟏 =
V[j+1]=X | V[1]=2 | V:{1,2,3,4}
+"9 ("9
#Iter.2
i=2, X=V[i]=3, j=i-1=1, enc=false
*%9
¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[0]? ¿3<{1,2,3,4}? NO = $ 2 = 2 * 𝑁 − 1 = 2 * 𝑁 − 1
enc=true
¿(j>=0) && (!enc)? NO +"9
V[j+1]=X | V[2]=3 | V:{1,2,3,4}
𝑇 𝑁 ∈ Ω(𝑁)
#Iter.3
i=3, X=V[i]=4, j=i-1=2, enc=false
¿(j>=0) && (!enc)? SI
¿X<V[j]? ¿X<V[0]? ¿4<{1,2,3,4}? NO
enc=true
¿(j>=0) && (!enc)? NO
V[j+1]=X | V[3]=4 | V:{1,2,3,4}

ALGORITMO
for (i=1; i<N; i++){
INSERCIÓN DIRECTA
X = V[i];
j = i - 1;
enc= false;
|     | Tamaño | del | problema: |     |     | Número | de elementos |     | del | vector | V   | (N). |
| --- | ------ | --- | --------- | --- | --- | ------ | ------------ | --- | --- | ------ | --- | ---- |
while (j>=0 && !enc){
if (X < V[j]) {
Medida Significativa: Número de asignaciones (lecturas/escrituras) de
V[j+1] = V[j];
|     | elementos |     | del | vector | V.  |     |     |     |     |     |     |     |
| --- | --------- | --- | --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- |
j = j - 1;
}
Caso Peor: El orden de los elementos del vector es DESCENDENTE, es
else enc=true;
} decir, en el bucle interno, la posición será siempre la posición 0 de V.
V[j+1] = X;
} ¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde 1
|     | hasta | N-1. |     |     |     |     |     |     |     |     |     |     |
| --- | ----- | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
¿Iteraciones bucle interno? En este caso (caso peor), realiza i
V={4,3,2,1}, N=4
à Bucle externo (i<4)=[1,2,3]
|     | iteraciones, |     | es  | decir | desde | i-1 | hasta | 0.  |     |     |     |     |
| --- | ------------ | --- | --- | ----- | ----- | --- | ----- | --- | --- | --- | --- | --- |
i=1, X=V[1]=3, j=0, enc=false
#Buscar lugar de X=2 en V={4,3,2,1}
à Bucle interno (j>=0 && !enc)
¿3 < 4? SI, V={4,4,2,1}, j=-1
|     |     | *%9 |     |     | +   |     | *%9 |     | *%9 | *%9 |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
#fin-bucle-while
V[0]=3 à V={3,4,2,1}
|     | 𝑇 𝑁 | =   | $ 1 | + $(1) |     | + 1 | = $ 2 | + 𝑖 = | $ 2 | + $ | 𝑖 = |     |
| --- | --- | --- | --- | ------ | --- | --- | ----- | ----- | --- | --- | --- | --- |
i=2, X=V[2]=2, j=1, enc=false
| #Buscar lugar de X=3 en V={3,4,2,1} |     |     | +"9 | ("9 |     |     | +"9 |     | +"9 | +"9 |     |     |
| ----------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
à Bucle interno (j>=0 && !enc)
¿2 < 4? SI, V={3,4,4,1}, j=0
| ¿2 < 3? SI, V={3,3,4,1}, j=-1 |     |     |     | 𝑁   | − 1 | * ( 𝑁 | − 1 + | 1)  |     |     | 𝑁) − | 𝑁   |
| ----------------------------- | --- | --- | --- | --- | --- | ----- | ----- | --- | --- | --- | ---- | --- |
#fin-bucle-while
|     | = 2 | * 𝑁 | − 1 + |     |     |     |     | = 2 | * 𝑁 − | 2 + |     | =   |
| --- | --- | --- | ----- | --- | --- | --- | --- | --- | ----- | --- | --- | --- |
V[0]=2 à V={2,3,4,1}
|     |     |     |     |     |     | 2   |     |     |     |     | 2   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
i=3, X=V[3]=1, j=2, enc=false
#Buscar lugar de X=1 en V={2,3,4,1}
|                                | 1   |     | 3   |     |     |     |     |     |     |     |     |     |
| ------------------------------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| à Bucle interno (j>=0 && !enc) |     | 𝑁)  |     |     |     |     |     |     |     |     |     |     |
|                                | =   | *   | − * | 𝑁 − | 2   |     |     |     |     |     |     |     |
¿1 < 4? SI, V={2,3,4,4}, j=1
|     | 2   |     | 2   |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
¿1 < 3? SI, V={2,3,3,4}, j=0
¿1 < 2? SI, V={2,2,3,4}, j=-1
| #fin-bucle-while | 𝑇 𝑁 | ∈ 𝑂(𝑁)) |     |     |     |     |     |     |     |     |     |     |
| ---------------- | --- | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
V[0]=1 à V={1,2,3,4}

ALGORITMO
for (i=1; i<N; i++){
INSERCIÓN DIRECTA
X = V[i];
| j = i - | 1;   |     |        |               |        |              |            |        |
| ------- | ---- | --- | ------ | ------------- | ------ | ------------ | ---------- | ------ |
|         |      |     | Tamaño | del problema: | Número | de elementos | del vector | V (N). |
enc= false;
while (j>=0 && !enc){
Medida Significativa: Número de asignaciones (lecturas/escrituras) de
if (X < V[j]) {
|     |     |     | elementos | del vector | V.  |     |     |     |
| --- | --- | --- | --------- | ---------- | --- | --- | --- | --- |
V[j+1] = V[j];
| j = j - | 1;  |     |     |     |     |     |     |     |
| ------- | --- | --- | --- | --- | --- | --- | --- | --- |
Caso Medio: El orden de los elementos es aleatorio y por tanto debemos
}
contabilizar la probabilidad de realizar o no las comparaciones con
else enc=true;
elementos.
}
V[j+1] = X;
¿Iteraciones bucle externo? Realiza N-1 iteraciones, es decir, desde 1
}
|     |     |     | hasta | N-1. |     |     |     |     |
| --- | --- | --- | ----- | ---- | --- | --- | --- | --- |
¿Iteraciones bucle interno? Realiza i iteraciones, es decir desde i-1 hasta
|     |     |     | 0, depende | de la probabilidad. |     |     |     |     |
| --- | --- | --- | ---------- | ------------------- | --- | --- | --- | --- |
Probabilidad: La probabilidad de encontrar el hueco entre los i elementos será: 1/i. Además, teniendo en
cuenta que, dependiendo de la iteración en la que encuentre el hueco, se harán j comparaciones.
Partiendo de la probabilidad de realizar la comparación X<V[j] (mismo caso anterior), vemos que es
exactamente igual, sin embargo, en la iteración en la que X<V[j] resulta FALSO (se encuentra el
hueco), la última asignación V[j+1]=V[j] no se realiza, en su lugar se realiza enc=true, por tanto,
| debemos | restar una | operación | al total. |     |     |     |     |     |
| ------- | ---------- | --------- | --------- | --- | --- | --- | --- | --- |

ALGORITMO
INSERCIÓN DIRECTA
|     | *%9 |     |     | +   |     |     |     |     |     |     | *%9 | +   |     |     | *%9 |     | +   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     |     |     | 1   |     |     | 1   |     |     |     |     |     | 1   |     |     | 1   |     |
𝑇 𝑁 = $ 𝟏 + $ ∗ 𝒋 + 1 − ∗ 𝟎 − 1 + 𝟏 = $ 1 + $ ∗ 𝑗 = $ 1 + ∗ $𝑗 =
|     |     |     |     | 𝑖      |     |       | 𝑖   |     |        |      |       |     | 𝑖   |         |     | 𝑖   |     |
| --- | --- | --- | --- | ------ | --- | ----- | --- | --- | ------ | ---- | ----- | --- | --- | ------- | --- | --- | --- |
|     | +"9 |     | ("9 |        |     |       |     |     |        |      | +"9   | ("9 |     |         | +"9 |     | ("9 |
| *%9 |     |     |     |        |     | *%9   |     |     |        |      | *%9   | *%9 |     |         |     |     |     |
|     |     | 1   | (𝑖) | ∗ (𝑖 + | 1)  |       |     | 1   | 𝑖 ∗ (𝑖 | + 1) |       |     |     | (𝑖 + 1) |     |     |     |
| = $ | 1 + |     | ∗   |        |     | = $   | 1 + | ∗   |        |      | = $ 1 | + $ |     |         | =   |     |     |
|     |     | 𝑖   |     | 2      |     |       |     | 𝑖   |        | 2    |       |     |     | 2       |     |     |     |
| +"9 |     |     |     |        |     | +"9   |     |     |        |      | +"9   | +"9 |     |         |     |     |     |
|     |     |     | *%9 |        |     |       |     | *%9 |        | *%9  |       |     |     |         |     |     |     |
|     |     | 1   |     |        |     |       |     | 1   |        |      |       |     |     |         |     |     |     |
| = 𝑁 | − 1 | +   | ∗ $ | 𝑖 +    | 1 = | 𝑁 −   | 1 + | ∗ $ | 𝑖 +    | $    | 1 =   |     |     |         |     |     |     |
|     |     | 2   |     |        |     |       |     | 2   |        |      |       |     |     |         |     |     |     |
|     |     |     | +"9 |        |     |       |     |     | +"9    | +"9  |       |     |     |         |     |     |     |
|     |     | 1   |     | 𝑁 − 1  | ∗   | 𝑁 − 1 | + 1 |     |        |      |       |     |     |         |     |     |     |
| = 𝑁 | − 1 | +   | ∗   |        |     |       |     | + 𝑁 | − 1    | =    |       |     |     |         |     |     |     |
|     |     | 2   |     |        |     | 2     |     |     |        |      |       |     |     |         |     |     |     |
|     |     | 1   |     | 𝑁 − 1  | ∗ 𝑁 |       |     |     |        |      |       |     |     |         |     |     |     |
| = 𝑁 | − 1 | +   | ∗   |        |     | + 𝑁   | − 1 | =   |        |      |       |     |     |         |     |     |     |
|     |     | 2   |     | 2      |     |       |     |     |        |      |       |     |     |         |     |     |     |
𝑁)
|      |         |     | −   | 𝑁 𝑁 | − 1  |     |     |     |      |     |     |     |     |     |     |     |     |
| ---- | ------- | --- | --- | --- | ---- | --- | --- | --- | ---- | --- | --- | --- | --- | --- | --- | --- | --- |
| = 𝑁  | − 1     | +   |     | +   |      | =   |     |     |      |     |     |     |     |     |     |     |     |
|      |         |     | 4   |     | 2    |     |     |     |      |     |     |     |     |     |     |     |     |
| 1    |         |     |     |     |      |     | 1   |     |      |     |     |     |     |     |     |     |     |
|      |         |     | 𝑁)  |     |      |     |     | 𝑁)  |      |     |     |     |     |     |     |     |     |
| = ∗  | 4𝑁      | − 4 | +   | − 𝑁 | + 2𝑁 | − 2 | =   | ∗   | + 5𝑁 | − 6 |     |     |     |     |     |     |     |
| 4    |         |     |     |     |      |     | 4   |     |      |     |     |     |     |     |     |     |     |
| 𝑇(𝑁) | ∈ 𝑂(𝑁)) |     |     |     |      |     |     |     |      |     |     |     |     |     |     |     |     |

ALGORITMO
INSERCIÓN BINARIA
for(i=1; i<N; i++) {
X = V[i];
Izq = 0;
Der = i-1;
while (Izq <= Der) {
Medio = (Izq + Der)/2;
if (X < V[Medio]) s)
e
or
Der = Medio - 1; eri
nt
else
s
a
o
m
Izq = Medio + 1; orit
g
} al
s
o
for(j=(i-1); j>=Izq; j--) { e
l
d
a
m
V[j+1] = V[j];
e
u
q
} e s
el
V[Izq] = X ; u e
g
si
}
S
(
SI
LI
Á
N
A
L
E
O
M
S
MI
Ú
T
A
Z
LI
A
E
R
