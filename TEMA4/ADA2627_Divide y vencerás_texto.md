ADA Divide y vencerás
Divide y vencerás
DIVIDE Y VENCERÁS (DIVIDE AND CONQUER) ............................................................................................ 1
ESQUEMA GENERAL .................................................................................................................................... 2
ECUACIÓN DE RECURRENCIA. COSTE ......................................................................................................... 3
EJEMPLO: BÚSQUEDA BINARIA O DICOTÓMICA .......................................................................................... 3
EJEMPLO: ALGORITMO DE ORDENACIÓN MERGESORT ............................................................................... 4
EJEMPLO: ALGORITMO DE ORDENACIÓN RÁPIDA DE HOARE (QUICKSORT) ................................................ 5
EJEMPLO: MULTIPLICACIÓN DE ENTEROS GRANDES ................................................................................... 6
OTROS EJEMPLOS ........................................................................................................................................ 7
Divide y vencerás (Divide and conquer)
§ Para resolver un problema:
- Descomponer en k subproblemas del mismo tipo y de menor
tamaño
- Resolver independientemente todos los subproblemas (directamente
o aplicando el principio de 'divide y vencerás')
- Combinar las soluciones parciales obtenidas para construir la
solución del problema original
§ Ventajas
- Claros, legibles, simples
- El tamaño del problema se reduce en cada paso à tiempos de
ejecución buenos (polinómicos o logarítmicos)
- Se pueden transformar fácilmente en iterativos à mejora la
complejidad espacial y temporal (aunque menos legibles)
§ Inconvenientes
- Por ser recursivos: tiempo de ejecución y complejidad espacial
Página 1

ADA Divide y vencerás
§ Para que el esquema sea eficiente:
- Subproblemas independientes entre sí. (Si no, no pertenecen a este
esquema. Además, coste exponencial. Ej.: Fibonacci, Hanoi.)
- La división en subproblemas debe ser equilibrada. (Si no, costes
superiores. Ej.: peor caso de Quicksort.)
§ Problema del umbral: ¿cuándo se deben resolver directamente los
subproblemas?
Esquema general
función Divide_y_vencerás (X:Problema): Solución
inicio
si EsCasoBase(X) entonces
S ß ResuelveCasoBase(X)
si no
a ß Dividir(X, Subproblema)
para i de 1 hasta a hacer
SolParcial[i]ß Divide_y_vencerás(Subproblema[i])
finpara
S ß Combinar (SolParcial)
finsi
retorna (S)
fin
§ Si a = 1, se denomina esquema de reducción o simplificación
Página 2

ADA                                                                                                                                                  Divide y vencerás

| Ecuación de recurrencia. Coste  |     |     |     |       |     |     |
| ------------------------------- | --- | --- | --- | ----- | --- | --- |

|      | #%", |     | #$ +% | " < ! |     |     |
| ---- | ---- | --- | ----- | ----- | --- | --- |
| "'!) | = "  |     |       |       |     |     |
%",
|     | ! * &'"(!) | +   | #$ " | $ ! |     |     |
| --- | ---------- | --- | ---- | --- | --- | --- |
a:   número de subproblemas
n/b:  tamaño de cada subproblema
cnk:  coste de dividir y combinar; coste de resolver un problema elemental

|     | $%"&! | !   | $% " < #! |     |     |     |
| --- | ----- | --- | --------- | --- | --- | --- |
!
|       | %"&! |       | #!     |     |     |     |
| ----- | ---- | ----- | ------ | --- | --- | --- |
| '"&!& |      | #$%&! | $% " = |     |     |     |
|       | #    |       |        |     |     |     |
!
|     | %"&#$% | "!  | $% " > #! |     |     |     |
| --- | ------ | --- | --------- | --- | --- | --- |
#
"
| Ejemplo: Búsqueda binaria o dicotómica  |     |     |     |     |     |     |
| --------------------------------------- | --- | --- | --- | --- | --- | --- |

boolean Búsqueda (Vector A, int iz, int de, TipoElemento x)
{
     int mitad;
  if  (iz > de)
|     |   return (false);  |     |     |     |     |     |
| --- | ------------------ | --- | --- | --- | --- | --- |
  else {
|                   |   mitad = (iz + de) / 2;   |                                        |     |     |     |     |
| ----------------- | -------------------------- | -------------------------------------- | --- | --- | --- | --- |
|                   |   if (A[mitad] == x)       |                                        |     |     |     |     |
|                   |                            | return(true);                          |     |     |     |     |
|                   |   else                     |                                        |     |     |     |     |
|                   |        if (A[mitad] > x)   |                                        |     |     |     |     |
|                   |                            | return (Búsqueda(A, iz, mitad-1, x));  |     |     |     |     |
|             else  |                            |                                        |     |     |     |     |
               return (Búsqueda(A, mitad+1,de,x));
  }
}

§  La complejidad de este algoritmo es O(log n).
|     |     |     |     |     |  Página 3  |     |
| --- | --- | --- | --- | --- | ---------- | --- |

ADA                                                                                                                                                  Divide y vencerás

| Ejemplo: Algoritmo de ordenación MergeSort   |     |     |     |     |     |
| -------------------------------------------- | --- | --- | --- | --- | --- |

void  MergeSort (vector A, indice n){
  ordena(A, 0, n-1)
}

void ordena(vector A, iz, de) {
  indice mitad;
  if (iz < de) {
|     | mitad = (iz + de) / 2;      |     |     |     |     |
| --- | --------------------------- | --- | --- | --- | --- |
|     | ordena(A, iz, mitad);       |     |     |     |     |
|     | ordena(A, mitad+1, de);     |     |     |     |     |
|     | mezclar(A, iz, de, mitad);  |     |     |     |     |
  }
}
void mezclar(vector A, indice iz, de, mitad) {
  vector B; indice k, j, i, h;
  j = mitad+1; h = iz; i = iz;
  while ((h <= mitad) && (j <= de)) {
|     | if (A[h] <= A[j]) {           |     |     |     |     |
| --- | ----------------------------- | --- | --- | --- | --- |
|     |   B[i] = A[h];  h = h + 1; }  |     |     |     |     |
|     | else  {                       |     |     |     |     |
|     |   B[i] = A[j];  j = j + 1;    |     |     | }   |     |
|     | i = i + 1;                    |     |     |     |     |
  }
  if (h > mitad)
|         | for (k = j; k<=de; k++) {       |                            |     |     |     |
| ------- | ------------------------------- | -------------------------- | --- | --- | --- |
|         |   B[i] = A[k];  i = i + 1;      |                            |     | }   |     |
|   else  | for (k = h; k <= mitad; k++) {  |                            |     |     |     |
|         |                                 | B[i] = A[k];  i = i + 1 ;  |     | }   |     |
  for (k = iz; k<= de; k++)
|     |   A[k] = B[k];  |     |     |     |     |
| --- | --------------- | --- | --- | --- | --- |
}
T (N) € O(N)

mezclar

|       | ìc , | si  | n £1(iz ³ de) |     |     |
| ----- | ---- | --- | ------------- | --- | --- |
| T (n) | = 1  |     |               |     |     |
í
| Ordena | 2·T(n/2)+ | n, si | n >1(iz < de) |     |     |
| ------ | --------- | ----- | ------------- | --- | --- |
î

T(n) = 2·T(n/2) + n
  = 4·T(n/4) + 2n/2 + n
  = 8·T(n/8) + 4n/4 +n + n
….
T(n) = 2K T(n/2K) + K·n  .    Si K = log n (n/2k = 1)
T(n) = n T(1) + log n · n  è T(n) € O(n·log n)

|     |     |     |     |     |  Página 4  |
| --- | --- | --- | --- | --- | ---------- |

ADA                                                                                                                                                  Divide y vencerás

Ejemplo: Algoritmo de ordenación rápida de Hoare (Quicksort)

void QuickSort (TipoVector V ) {
  orden (V, 0, N-1);
}

void orden (TipoVector V, int Izq, int Der) {
  int i, j;
  TipoElemento Pivote, Aux;

  if (Izq < Der) {
|     | i = Izq;                      |               |     |     |
| --- | ----------------------------- | ------------- | --- | --- |
|     | j = Der;                      |               |     |     |
|     | Pivote = V[(Izq+Der)/2];      |               |     |     |
|     | do {                          |               |     |     |
|     |   while (V[i] < Pivote) i++;  |               |     |     |
|     |   while (V[j] > Pivote) j--;  |               |     |     |
|     |   if (i < j) {                |               |     |     |
|     |                               | Aux = V[i];   |     |     |
|     |                               | V[i] = V[j];  |     |     |
|     |                               | V[j] = Aux;   |     |     |
|     |   }                           |               |     |     |
|     |  } while (i < j);             |               |     |     |
|     |  orden(V, Izq, j);            |               |     |     |
|     |  orden(V, i, Der);            |               |     |     |
  }
}

| §  Coste caso medio:  |     | O(n log n)  |     |     |
| --------------------- | --- | ----------- | --- | --- |
O(n2)    (si el pivote está mal seleccionado)
§  Coste caso peor:
|     |     |     |     |  Página 5  |
| --- | --- | --- | --- | ---------- |

ADA                                                                                                                                                  Divide y vencerás

| Ejemplo: Multiplicación de enteros grandes  |     |     |     |     |     |     |
| ------------------------------------------- | --- | --- | --- | --- | --- | --- |

§  Queremos  multiplicar  dos  enteros  grandes  u  y  v  de  n  cifras
(supongamos que n es potencia de 2)
θ(n2)
§  Coste del algoritmo clásico

Primera aproximación
-  Se descomponen ambos números en dos mitades de igual tamaño
u = 10s w + x
|                |     |   s = n / 2       |     |     |     |     |
| -------------- | --- | ----------------- | --- | --- | --- | --- |
| v = 10s y + z  |     |   0 £ x, z £ 10s  |     |     |     |     |
Por tanto, w, x, y, z tienen n/2 cifras
-
-  El resultado es uv = 102s wy + 10s (wz+xy) + xz

función multiplica (u, v: entero) : entero
inicio
  si u Ù v son pequeños entonces
|     | retorna MultiplicaciónClasica(u, v)  |     |     |     |     |     |
| --- | ------------------------------------ | --- | --- | --- | --- | --- |
  si no
|     | s ß n / 2                                        |      |              |     |     |     |
| --- | ------------------------------------------------ | ---- | ------------ | --- | --- | --- |
|     | w ß u / 10s                                      |      | x ß u % 10s  |     |     |     |
|     |                                                  | ;    |              |     |     |     |
|     | y ß v / 10s                                      |   ;  | z ß v % 10s  |     |     |     |
|     | retorna  multiplica(w, y) * 102s +               |      |              |     |     |     |
|     |      (multiplica(w, z) + multiplica(x, y))* 10s  |      |              |     | +   |     |
|     |      multiplica(x, z)                            |      |              |     |     |     |
  finsi
fin

Coste:
-  Sumas, multiplicaciones, divisiones y módulo por potencias de 10: θ(n)
T(n) !θ (n2)     (Igual que el clásico)
| -  T(n) = 4 T(n/2) + θ (n)  |     | à   |     |     |     |     |
| --------------------------- | --- | --- | --- | --- | --- | --- |

|     |     |     |     |     |  Página 6  |     |
| --- | --- | --- | --- | --- | ---------- | --- |

ADA                                                                                                                                                  Divide y vencerás

Algoritmo de Karatsuba y Ofman
-  Vamos a calcular wy, wz+xy y xz con menos de 4 productos
r = (w + x) (y + z) = wy + (wz + xy) + xz

función multiplicaKO (u, v: entero) : entero
inicio
  si u Ù v son pequeños entonces
|     | retorna MultiplicaciónClásica(u, v)  |     |     |     |     |
| --- | ------------------------------------ | --- | --- | --- | --- |
  si no
|     | s ß n / 2                    |                 |     |     |     |
| --- | ---------------------------- | --------------- | --- | --- | --- |
|     | w ß u / 10s                  | ;  x ß u % 10s  |     |     |     |
|     | y ß v / 10s                  | z ß v % 10s     |     |     |     |
|     |                              | ;               |     |     |     |
|     | r ß multiplicaKO (w+x, y+z)  |                 |     |     |     |
p ß multiplicaKO (w, y)
q ß multiplicaKO (x, z)
retorna  p * 102s + (r-p-q) * 10s + q

  finsi
fin

| T(n) = 3 T(n/2) + θ (n)  | à  T(n) ! θ (nlog 3) ! θ (n1'58)  |     |     |     |     |
| ------------------------ | --------------------------------- | --- | --- | --- | --- |
Sólo es eficiente para números de longitud superior a 500 dígitos.

| Otros ejemplos  |     |     |     |     |     |
| --------------- | --- | --- | --- | --- | --- |

-  Multiplicación de matrices cuadradas: Algoritmo de Strassen  θ(n2'81)
-  Búsqueda de la mediana (en general, problema de la selección)
-  Organización de torneos
| -  Fibonacci  | ¡No es eficiente! ¡No es divide y vencerás!  |     |     |     |     |
| ------------- | -------------------------------------------- | --- | --- | --- | --- |

|     |     |     |     |     |  Página 7  |
| --- | --- | --- | --- | --- | ---------- |
