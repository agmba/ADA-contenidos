Divide y vencerás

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
Bibliografía :
vG. Brassard, P. Bratley: “Fundamentos de Algoritmia”. Ed. Prentice Hall, 1997.
vGuerequeta y Vallecillo: “Técnicas de diseño de algoritmos”, Univ. Málaga 1999.
vCormen et als.: “Introduction to algorithms”, MIT Press, Mc Graw Hill, 2001.
Contenidos

Divide y vencerás
Fundamentos:
Descomponer el problema inicial en k subproblemas del mismo tipo y
de menor tamaño.
Resolver independientemente todos los subproblemas (directamente
o aplicando el principio de 'divide y vencerás').
Combinar las soluciones parciales, para construir la solución del
problema original.
Requisitos, para que el esquema sea eficiente:
Subproblemas independientes entre sí. (Si no, no es eficiente la
aplicación de este esquema. Además, coste exponencial. Ej.:
Fibonacci, Hanoi.)
La división en subproblemas debe ser equilibrada. (Si no, costes
superiores. Ej.: peor caso de Quicksort.)
Divide y vencerás

Divide y vencerás
Ventajas:
Soluciones claras, legibles, simples
El tamaño del problema se reduce en cada paso à tiempos de
ejecución buenos (polinómicos o logarítmicos)
Se pueden transformar fácilmente en iterativos à mejora la
complejidad espacial y temporal (aunque menos legibles)
Inconvenientes:
Por ser recursivos: tiempo de ejecución y complejidad espacial
Divide y vencerás

Esquema general
función Divide_y_vencerás (X:Problema): Solución
inicio
si esCasoBase(X) entonces
S ß resuelveCasoBase(X)
si no
a ß dividir(X, Subproblema)
para i de 1 hasta a hacer
solParcial[i]ç Divide_y_vencerás(Subproblema[i])
finpara
S ß combinar (solParcial)
finsi
devuelve S
fin
Si a = 1, se denomina esquema de reducción o simplificación
Divide y vencerás

Divide y Vencerás
|     | #%" | ,   |     |        |       |
| --- | --- | --- | --- | ------ | ----- |
|     |     |     |     | #$ + % | " < ! |
" '!) =
"
,
|     | * &'"(!) |     | + %" | #$ " | $ ! |
| --- | -------- | --- | ---- | ---- | --- |
!
a:  número de subproblemas
n/b: tamaño de cada subproblema
cnk:coste de dividir y combinar; coste de resolver un problema elemental
! !
|     |     | $ %"& | !   | $% " | < # |
| --- | --- | ----- | --- | ---- | --- |
!
! !
| '   | "&! & | %"& | #$% &! | $% " | = # |
| --- | ----- | --- | ------ | ---- | --- |
#
!
|     |     | %"& | #$% " ! | $% " | > # ! |
| --- | --- | --- | ------- | ---- | ----- |
#
"
Divide y vencerás

Búsqueda binaria
| boolean | busqueda |     | (TVector | A, int | iz, int | de, TipoElemento | x)  |
| ------- | -------- | --- | -------- | ------ | ------- | ---------------- | --- |
{
| int | mitad; |     |     |     |     |     |     |
| --- | ------ | --- | --- | --- | --- | --- | --- |
| if  | (iz >  | de) |     |     |     |     |     |
return (false);
  else {
|     | mitad | = (iz | + de) | / 2; |     |     |     |
| --- | ----- | ----- | ----- | ---- | --- | --- | --- |
if (A[mitad] == x)
|      |   return(true); |     |     |     |     |     |     |
| ---- | --------------- | --- | --- | --- | --- | --- | --- |
       else
|      |    if (A[mitad] > x)  |        |              |     |              |      |     |
| ---- | --------------------- | ------ | ------------ | --- | ------------ | ---- | --- |
|      |                       | return | (busqueda(A, |     | iz, mitad-1, | x)); |     |
else
|     |     | return | (busqueda(A, |     | mitad+1,de,x)); |     |     |
| --- | --- | ------ | ------------ | --- | --------------- | --- | --- |
}
}
| ¿Coste | de este | algoritmo? |     | O (log n) |     |     |     |
| ------ | ------- | ---------- | --- | --------- | --- | --- | --- |
Divide y vencerás

Potencia BE.
Versión 1: BE es igual a BE-1*B si E>0
int potencia (int B, int E) {
int pot;
if (E == 0) {
pot = 1;
}
else {
pot = potencia(B, E-1) * B;
}
return pot;
}

Potencia BE.
Versión 2: BE es BE/2*BE/2 si E par >0,…
int
potencia (int B, int E) {
int pot;
if (E == 0)
pot = 1;
else {
if (E%2==0)
pot = potencia(B, E/2)*potencia(B, E/2);
else
pot = potencia(B, E/2)*potencia(B, E/2)*B;
}
return pot;
}

Potencia BE.
Versión 2: BE es BE/2*BE/2 si E par >0,… (¡mejor!)
int potencia (int B, int E) {
int pot, aux;
if (E == 0)
pot = 1;
else {
aux = potencia(B, E/2);
if (E%2==0)
pot = aux * aux;
else
pot = aux * aux * B;
}
return pot;
}

Ordenación por Mezcla:
void Mezclar(vector A, indice iz, de,
mitad) {
vector B; indice k, j, i, h;
  j = mitad+1; h = iz; i = iz;
void Ordena(vector A, iz, de) {
while ((h <= mitad) && (j <= de)) {
indice mitad;
|     if (A[h] <= A[j]) {  |                            |   if (iz < de) {          |
| ------------------------ | -------------------------- | ------------------------- |
|                          | B[i] = A[h];  h = h + 1; } |    mitad = (iz + de) / 2; |
    else  {
ordena(A, iz, mitad);
|       | B[i] = A[j];  j = j + 1; } |     |
| ----- | -------------------------- | --- |
ordena(A, mitad+1, de);
    i = i + 1;
mezclar(A, iz, de, mitad);
  }
}
  if (h > mitad)
}
    for (k = j; k<=de; k++) {
void  MergeSort (vector A, indice n)
|       | B[i] = A[k];  i = i + 1; } |     |
| ----- | -------------------------- | --- |
{
|   else  | for (k = h; k <= mitad; k++) { |   Ordena(A, 0, n-1) |
| ------- | ------------------------------ | ------------------- |
|         |   B[i] = A[k];  i = i + 1 ;    | } }                 |
  for (k = iz; k<= de; k++)
|       | A[k] = B[k]; |     |
| ----- | ------------ | --- |
}
Divide y vencerás

Ordenación por Mezcla:
void Mezclar(vector A, indice iz, de,
mitad) {
vector B; indice k, j, i, h;
¿Cuál es la función de coste
  j = mitad+1; h = iz; i = iz;
de Mezclar ?
while ((h <= mitad) && (j <= de)) {
    if (A[h] <= A[j]) {
|       | B[i] = A[h];  h = h + 1; } |     |
| ----- | -------------------------- | --- |
T (N) € O(N)
n/2
mezclar
    else  {
|       | B[i] = A[j];  j = j + 1; } |     |
| ----- | -------------------------- | --- |
    i = i + 1;
  }
  if (h > mitad)
    for (k = j; k<=de; k++) {
n/2
|         | B[i] = A[k];  i = i + 1; }     |     |
| ------- | ------------------------------ | --- |
|   else  | for (k = h; k <= mitad; k++) { |     |
|         |   B[i] = A[k];  i = i + 1 ;    | }   |
  for (k = iz; k<= de; k++)
n
|       | A[k] = B[k]; |     |
| ----- | ------------ | --- |
}
Divide y vencerás

Ordenación por Mezcla:
void Ordena(vector A, iz, de) {
Consiste en dividir el vector en 2 subvectores, ordenarlos
indice mitad; mediante llamadas recursivas y finalmente combinar los 2
subvectores ya ordenados
if (iz < de) {
mitad = (iz + de) / 2;
ordena(A, iz, mitad);
T(n/2)
ordena(A, mitad+1, de); T(n/2) ¿Cuál es la ecuación de
mezclar(A, iz, de, mitad); n ≈ 2n recurrencia de Ordena ?
}
}
#( $ &# % %#"#$ $ !"!
' "%! = #
T(n) = 2·T(n/2) + n "
)*!"%+ %''"%& %! + %$ &# % >#"#$ < !"!
!
= 4·T(n/4) + 2n/2 + n
= 8·T(n/8) + 4n/4 +n + n
….
T(n) = 2K T(n/2K) + K·n . Si K = log n (n/2k = 1)
T(n) = n T(1) + log n · n à T(n) € O(n log n)
Divide y vencerás

QuickSort (Hoare)
void Orden (TipoVector V, int Izq, int Der) {
  int i, j;
  TipoElemento Pivote, Aux;
if (Izq < Der) {
   i = Izq;
   j = Der; ¿Coste caso
Pivote = V[(Izq+Der)/2]; medio?
do { ¿Coste caso peor?
|      | while (V[i] < Pivote) i++; |                        |
| ---- | -------------------------- | ---------------------- |
|      | while (V[j] > Pivote) j--; |                        |
|      | if (i < j) {               |                        |
|      |   Aux = V[i];              |                        |
|      |   V[i] = V[j];             |                        |
|      |   V[j] = Aux;              | Técnicas de inmersión  |
|      | }                          | (función sumergida):   |
    } while (i < j);
void QuickSort (TipoVector V )
Orden(V, Izq, j);
{
Orden(V, i, Der);
  Orden (V, 0, N-1);
}
}
}
Divide y vencerás

QuickSort (Hoare)
Llamada inicial a la subrutina:
void QuickSort (TipoVector V ) {
Orden (V, 0, N-1);
}
¿Coste en el caso medio?
O (n ·log n)
T(n)= 2 T(n/2) + n
¿Coste en el caso peor?
O (n2)
si el pivote está mal
seleccionado
Divide y vencerás

Producto de números grandes (1/3)
Multiplicar dos enteros grandes u y v de n cifras
( n es grande y potencia de 2)
Coste del algoritmo clásico: θ(n2)
(considerando el nº de operaciones aritm.)
Vamos a comparar dos soluciones:
Primera solución
Se descomponen ambos números en dos mitades de igual tamaño
u = 10s w + x s = n / 2
v = 10s y + z 0 £ x, z £ 10s
Así, w, x, y, z tienen n/2 cifras
uv = 102s wy + 10s (wz+xy) + xz
Segunda solución: Algoritmo de Karatsuba y Ofman
Divide y vencerás

Producto de números grandes (2/3)
Primera aproximación:
función multiplica (u, v: entero) : entero
inicio
|     | u Ù | v son pequeños entonces |     |     |     |     |
| --- | --- | ----------------------- | --- | --- | --- | --- |
si
|     | retorna |     | MultiplicaciónClásica(u, v) |     |     |     |
| --- | ------- | --- | --------------------------- | --- | --- | --- |
si no
|     | s ß | n / 2   |     |     |         |     |
| --- | --- | ------- | --- | --- | ------- | --- |
|     | w ß | u / 10s |     | x ß | u % 10s |     |
;
|     | y ß v / 10s   |     |     | ;  z ß v % 10s |     |     |
| --- | ------------- | --- | --- | -------------- | --- | --- |
multiplica(w, y) * 102s
|     |  retorna |     |     |     |     | +   |
| --- | -------- | --- | --- | --- | --- | --- |
(multiplica(w, z) + multiplica(x, y))*10s
+  multiplica(x, z)
finsi
fin
¿Coste?
Sumas, multiplicaciones, divisiones y módulo por potencias de 10: θ(n)
| T(n) = 4 T(n/2) + θ |     |     | (n) à | T(n) θ | (n2) | (igual que el clásico) |
| ------------------- | --- | --- | ----- | ------ | ---- | ---------------------- |
Divide y vencerás

Producto de números grandes (3/3)
Algoritmo de Karatsuba y Ofman:
Vamos a calcular wy, wz+xy y xz con menos de 4 productos
r = (w + x) (y + z) = wy + (wz + xy) + xz
función multiplicaKO (u, v: entero) : entero
inicio
si u Ù v son pequeños entonces
retorna MultiplicaciónClásica(u, v)
si no
s ß n / 2
w ß u / 10s ; x ß u % 10s
y ß v / 10s ; z ß v % 10s
r ß multiplicaKO (w+x, y+z)
p ß multiplicaKO (w, y)
q ß multiplicaKO (x, z)
retorna p * 102s + (r-p-q) * 10s + q
finsi
Fin
Coste: T(n) = 3 T(n/2) + θ (n) à T(n) θ (nlog3) θ (n1'58)
Sólo es eficiente para números de longitud superior a 500 dígitos.
Divide y vencerás

Divide y Vencerás
Otros ejemplos :
Multiplicación de matrices cuadradas: Algoritmo de
Strassen θ(n2'81)
Búsqueda de la mediana (en general, problema de
selección)
Organización de torneos
Fibonacci ¡No es eficiente! ¡No se debe aplicar divide y
vencerás!
Divide y vencerás
