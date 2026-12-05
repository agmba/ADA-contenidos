Análisis y diseño de Algoritmos
1er parcial 16 enero 2023
Problema 1: Suma de sumas (3,5 puntos)
Se plantea el problema de calcular la suma de todos los valores de un triángulo como el que se muestra en la figura.
Para resolver esta suma basta con saber el valor de n, donde n indica el número de filas del triángulo, así como la
finalización de la suma mayor del triángulo.
Uno de los algoritmos que resuelve este problema es el que se denomina suma1(n) y se muestra junto a la figura:
int suma1(int n) {
1 int i, j, suma = 0;
1 + 2 for (i = 1; i <= n; i++) {
1 + 2 + 3 for (j = 1; j <= i; j++) {
1 + 2 + 3 + 4
suma = suma + j;
1 + 2 + 3 + 4 + 5
}
...
}
1 + 2 + 3 + 4 + 5 + 6 + 7 + ... + n
return suma;
}
Por ejemplo, debe devolver 10, la suma de todos los valores de las tres primeras filas.
suma1(3)
Sabemos, además que la suma de n números consecutivos se puede calcular aplicando el siguiente principio:
(división entera)
Sumatorio(1...n) = n*(n+1)/2
a) Desarrolla un algoritmo iterativo que resuelva el problema de forma más eficiente que suma1(n)
Para responder de forma correcta a esta cuestión debo diseñar un algoritmo que itere menos veces, o que pueda
evitar el bucle interno. Analizando el funcionamiento de suma1(n) veo que lo que hace en el bucle más interno,
es la suma de cada fila del triángulo así que ese bucle lo puedo sustituir haciendo el cálculo que me proponen en
el enunciado del ejercicio.
int suma2(int n) {
int i, suma = 0;
for (i = 1; i <= n; i++) {
suma+= i*(i+1)/2;
}
}
return suma;
}
b) Desarrolla un algoritmo recursivo que resuelva el mismo problema eficientemente.
Para responder de forma correcta a esta cuestión debo diseñar un algoritmo recursivo, me ayuda mucho haber
resuelto bien el algoritmo iterativo del apartado anterior. Para el diseño de algoritmos recursivos es importante
resolver primero el caso base, o caso de solución no recursiva.
int sumaRec(int n) {
int suma;
if (n == 1) suma=1;
else
suma= sumaRec(n-1) + n*(n+1)/2;
return suma;
}
c) Haz un estudio de complejidad de cada algoritmo que has desarrollado, y de suma1(n).
Para todos los algoritmos cuya complejidad voy a analizar a continuación el tamaño del problema viene
determinado por el valor de n, parámetro de entrada que indica el número de filas a sumar.
ADA enero de 2023 Parcial 1º 1

La medida significativa será el número de operaciones aritméticas que se realizan, esto es así porque se trata
de un problema de cálculo mediante sumas sucesivas o bien mediante otras operaciones matemáticas.

Función de tiempo y orden de complejidad para suma2(n):
No hay diferencias entre casos, pues la ejecución depende sólo del tamaño de entrada, no de la disposición
de los datos de entrada. El valor 4 dentro del sumatorio se corresponde con las operaciones de +, * y /.

n
| T(n) | =   | ∑ 4 = | 4⋅n ⇒T(n)∈O(n) |     |     |     |     |
| ---- | --- | ----- | -------------- | --- | --- | --- | --- |

i=1

Función de tiempo y orden de complejidad para sumaRec(n):
El tamaño del problema y la medida significativa se mantienen igual que en el apartado anterior.
Se trata de un algoritmo recursivo en el que el tamaño del problema se decrementa en 1 en cada llamada
recursiva. Hay una única llamada en el algoritmo y la constante c2 se corresponde con la complejidad
constante de hacer las operaciones de +, * y /.

     Sustituyendo la recurrencia por su valor:
|        |          | c , | si n≤1  |     |     |                          |     |
| ------ | --------- | --- | ------- | --- | --- | ------------------------ | --- |
|        |           | 1   |         |     |     | T(n)  = T(n-1) + 1 =     |     |
| T(n)= |           |     |         |     |     |                          |     |
|        | T(n−1)+c |     | ,si n>1 |     |     |   = (T(n-2) + 1) + 1 =   |     |
2
|     |     |     |     |     |     |   = T(n-3) + 1) + 2  |     |
| --- | --- | --- | --- | --- | --- | -------------------- | --- |

|     |     |     |     |     |     |   = T(n-4) + 1) + 3  |     |
| --- | --- | --- | --- | --- | --- | -------------------- | --- |
     Aplicando el primer teorema maestro:
….
En general T(n)= T(n-k) + k
Cuando k = n-1,   T(n) = T(1) + n-1 ,

y por tanto T(n) es O(n).
          a = 1;  b = 1;  k = 0
     T(n) es O(n0+1)  es decir  T(n) es O(n).

Función de tiempo y orden de complejidad para suma1(n):
No hay diferencias entre casos, pues la ejecución depende sólo del tamaño de entrada, no de la disposición
de los datos de entrada. En este algoritmo hay dos bucles anidados, y la operación que contabilizo es la suma
que se hace dentro de dicho bucle.

|      |     | n  i   |  n  | n+1  | n2  | n           |     |
| ---- | --- | ------- | ---- | ---- | --- | ----------- | --- |
|      |     | ∑∑     | 1 ∑ |      |     | ⇒T(n2)∈O(n) |     |
| T(n) | =   |         | = i  | = n· | =   | +           |     |
|      |     |        |     |      |     |             |     |
|      |     |        |     | 2    | 2   | 2           |     |
|      |     | i=1 j=1 | i=1  |      |     |             |     |
d)  Compara los tres algoritmos en cuanto a su complejidad y escribe tus conclusiones sobre las diferentes
formas de resolver el problema.
El algoritmo suma1(n) desarrollado en el enunciado del ejercicio tiene una complejidad cuadrática, frente
a los dos algoritmos desarrollados en los apartados a) y b) que presentan un orden de complejidad lineal. Por
tanto, deberíamos decantarnos por uno de estas dos para resolver el problema planteado de la forma más
eficiente posible. Como ya sabemos, cada llamada a una función implica cierto trabajo para el procesador, tal
como guardar en la pila del sistema el estado de la función “llamante”, el paso de parámetros a la función
“llamada”, la dirección donde retomar el control de la función “llamante” al terminar la “llamada”, etc…
Viendo que el cálculo que se hace tanto en suma2(n) como en sumaRec(n) es similar, deberemos utilizar la
función suma2(n) para resolver este problema.

|                    |     |     |     |     |             |     |     |
| ------------------ | --- | --- | --- | --- | ----------- | --- | --- |
| ADA enero de 2023  |     |     |     |     | Parcial 1º  |     | 2   |

Problema 2: Árbol Suma (3,5 puntos)
Dado un árbol binario A, donde cada nodo tiene valores positivos y negativos. Se pide implementar una función
recursiva int ArbolSuma(ArBin* A) que convierta dicho árbol en un árbol donde cada nodo contenga la suma de
los subárboles izquierdo y derecho en el árbol original. Los valores de los nodos hoja se cambian a 0 y finalmente la
función devolverá la suma de todos los nodos del árbol.
Por ejemplo, para el siguiente árbol:
A continuación, a modo de aclaración, se muestra el proceso de manera ilustrada:
¡ATENCIÓN! La función int ArbolSuma(ArBin* A) retorna un valor diferente al valor que queda almacenado en
el nodo.
a) Diseña (de forma justificada) y desarrolla el algoritmo que se pide. No se dará por válido el código que no esté
explicado. (7 puntos)
b) Indica y justifica el orden de complejidad de la solución que propones. (3 puntos)
ADA enero de 2023 Parcial 1º 3

a) Diseña (de forma justificada) y desarrolla el algoritmo que se pide. No se dará por válido el código que
no esté explicado.
Se trata de hacer un recorrido que visite todos los nodos del árbol. Cómo debemos operar en la raíz con
información proporcionada por los dos hijos (cuando los haya), es decir, debemos procesar la información de la
raíz después de sus dos subárboles, se trata de un recorrido en “postorden”.
Int ejercicio_Enero_23 (ArBin *A)
{
if(A.es_vacio() ) returno 0; //Esta es la solución del caso base.
int dato = A.raiz(); //raíz() devuelve el valor que hay en la raíz del árbol.
int res = ejercicio_Enero_23 (A.hijoIzq() ) + ejercicio_Enero_23 (A.hijoDer() ); //Aplicar el modulo a los hijos y sumar.
Modificar_Dato( A, res); //Modificar el valor de la raíz del árbol A, con el valor indicado en el parámetros res.
return (dato+res); //Retorna el valor de res, más el valor que había en la raíz antes de ser modificada.
}
b) Indica y justifica el orden de complejidad de la solución que propones.
El algoritmo propuesto es recursivo y tiene dos llamadas recursivas, una sobre cada uno de sus hijos. Sin
embargo, dado que no sabemos si el árbol está mínimamente balanceado o muy desbalanceado NO PODEMOS
DECIR que la ecuación de recurrencia sea la siguiente:
 c , si n≤1
T(n)= 1 ¡¡ERROR MUY FRECUENTE!!
2T(n/2)+c ,si n>1
2
Para poder valorar la complejidad de este algoritmo, podemos considerar como tamaño del problema el número de nodos
que hay en el árbol, y entendiendo el algoritmo, se ve que todos los nodos del árbol son visitados una sola vez. Por tanto
podemos afirmar que el algoritmo tiene una complejidad lineal O(N).
A continuación os añadimos código para probar en VPL
#include <iostream>
#include "arbolBinario.h" /* *.h USADO EN EJERCICIOS VPL */
/* Habría que modificarlo para soportar números
negativos */
using namespace std;
int ejercicio_Enero23(Nodo* nodo)
{
// Caso base
if(nodo == NULL) return 0;
// Guardamos el valor antiguo
int d = nodo->dato;
// De manera recursiva, sumamos el resultado
// del subárbol izquierdo y derecho.
nodo->dato = ejercicio_Enero23 (nodo->hijoIzq) + ejercicio_Enero23 (nodo-
>hijoDer);
// Finalmente, devuelve el valor calculado y sumado al antiguo
return nodo->dato + d;
}
ADA enero de 2023 Parcial 1º 4

void recorridoInOrden(Nodo* nodo)
{
if (nodo == NULL) return;
recorridoInOrden(nodo->hijoIzq);
cout << nodo->dato << " ";
recorridoInOrden(nodo->hijoDer);
}
int main()
{
string cadena;
// Lectura del caso de prueba
cin >> cadena;
Nodo* arbolBinario = construirArbolBinario(cadena);
ejercicio_Enero23 (arbolBinario);
/* Realizar recorrido sobre arbolBinario para comprobar el resultado*/
recorridoInOrden(arbolBinario);
return 0;
}
ADA enero de 2023 Parcial 1º 5
