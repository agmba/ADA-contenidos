Análisis y diseño de algoritmos

Sesión 04

Contenidos que se trabajarán en la sesión

-  Árboles binarios y árboles binarios ordenados

Test 1

Sea  A  un  árbol  binario  ordenado  de  n  nodos,  en  el  que  todos  sus  elementos  son  distintos.
Entonces, el coste en el caso peor de la operación de búsqueda de un elemento que no está en el
árbol es:

a)   𝚯(n)
b)   𝚯(log n)
c)   O(log n)
d)   𝛀(log n) y O(n)

Test 2

¿Qué calcula el siguiente algoritmo?

módulo  ejercicio (ent A es ÁrbolBinario, ent/sal actual es entero)

devuelve

nada
  variables

x es entero

      izq,der es ÁrbolBinario

  inicio

si ! A.Vacio() entonces

A.HijoIzq (izq)
A.HijoDer (der)
A.Raiz (x)
actual ← actual + x

            ejercicio (izq, actual)
            ejercicio (der, actual)
      finsi
  fin

Llamada al módulo:

// Arb es un árbol

 n ← 0
 ejercicio(Arb, n)

a)   n devuelve la suma de los valores de los nodos que no son hojas en el árbol
b)   n devuelve la suma de los valores de las hojas del árbol
c)   n devuelve la suma de los valores de los nodos del árbol
d)   n devuelve el valor de la raíz del árbol

Test 3

Sea  A  un  árbol  binario  de  profundidad  k  con  n  nodos,  donde  n  =  2k-1.  Este  dato  nos  permite
saber, entre otras cosas, que:
a)   el árbol es completo
b)   el árbol es equilibrado
c)   existen en el árbol todos los nodos de nivel k
d)   a), b) y c) conjuntamente

Test 4

Supongamos  que  obtenemos  por  el  teclado  una  secuencia  ordenada  de  datos  la  cual  vamos
almacenando  en  una  determinada  estructura  de  datos.  Entonces,  conociendo  de antemano que
sobre  esta  estructura  vas  a  realizar  muchas  operaciones  de  búsqueda,  ¿qué  estructura  de
almacenamiento elegirías?
a)   Un árbol binario ordenado o árbol de búsqueda.
b)   Una lista enlazada dinámica.
c)   Una cola enlazada dinámica.
d)   Un vector.

Test 5

Un árbol binario ordenado se caracteriza porque:

a)  Se construye desde la raíz hasta las hojas, y no existe ninguna relación entre los datos.
b)  Se construye desde la raíz hasta las hojas y existe una relación exclusivamente jerárquica

entre los datos.

c)  Se construye desde la raíz hasta las hojas y existe una relación de orden entre los datos.
d)  Se construye desde las hojas a la raíz, y existe una relación jerárquica entre los datos.
e)  Se construye desde las hojas a la raíz, y existe una relación de orden entre los datos.

Test 6

¿Qué calcula el siguiente algoritmo?

módulo ejercicio (ent A es ÁrbolBinario) devuelve entero
  variables

izq, der es ÁrbolBinario

  inicio

  si A.Vacio() entonces

devolver 0

  si no

A.HijoIzq (izq);
A.HijoDer (der);
devolver ejercicio(izq) + ejercicio(der) + 1

        finsi
  fin

a)   El número de veces que aparece el hijo izquierdo y el hijo derecho en el árbol A.
b)   Cuántos niveles distintos tiene el árbol A.
c)   El nivel en el que se encuentra el (hijo izquierdo + el hijo derecho + 1) del árbol A.
d)   El grado del árbol A
e)   Ninguna de las anteriores.

Test 7

Dado el algoritmo descrito en el ejercicio anterior. Entonces, en el caso peor, el número de nodos
procesados:
a)   es proporcional al logaritmo siempre.
b)   sigue una función lineal siempre.
c)   es proporcional a n*log (n) siempre.
d)   depende del grado de equilibrio que tenga.
e)   ninguna de las anteriores.

Test 8

Dada la implementación siguiente, ¿qué calcula el módulo ejercicio?
módulo ejercicio (ent A es ÁrbolBinario, ent actual es entero,

  ent/sal enc es Bool, ent/sal n es entero,
  ent y es DatoÁrbol)

variables

x es DatoÁrbol
izq, der es ÁrbolBinario

inicio

si !A.Vacio() entonces
actual ← actual+1

      A.HijoIzq (izq)
      A.HijoDer (der)
      A.Raiz (x)
      si x==y entonces

n ← actual
enc ← true

si no

ejercicio (izq, actual, enc, n, y)

           si !enc entonces

ejercicio (der, actual, enc, n, y)

                      finsi

      finsi
finsi

fin

Llamada al módulo:

// A es un árbol

 actual ← 0
 enc ← false
 ejercicio(A, actual, enc, n, y)

a)  El número de veces que aparece el nodo y dentro del árbol A.
b)  En cuántos niveles distintos está el nodo y dentro del árbol A.
c)  Determina si el nodo y se encuentra en el árbol A, y en ese caso nos dice en qué rama

está.

d)  Determina si el nodo y se encuentra en el árbol A, y en ese caso nos dice en qué nivel

está.

e)  La altura y el número de nodos que tiene el árbol A.

VPL: Profundidad o altura de un árbol binario

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Vamos  a  trabajar  con  árboles  binarios.  En  la  sección  de  esta  sesión  en  el  aula  virtual  puedes
encontrar un fichero ArbolBin.h con una clase ArbolBin muy simple para construir árboles binarios
de enteros (sin copia ni liberación de memoria).

En altura_esqueleto.cpp puedes encontrar el esqueleto para este VPL, donde se incluye la lectura
de los datos.

La   profundidad o altura de un árbol es el número máximo de nivel asignado a cualquiera de sus
nodos.

La profundidad o altura de un árbol se calcula como:

 1 + máximo (profundidad (hijoIzq), profundidad (hijoDer))

¿Cuál es el caso base?

Escribe una función que, dado un árbol binario, calcule su profundidad.

En el VPL se leerá primero un número entero no negativo n que indica el número de valores de la
representación  del  árbol  que  se  van  a  leer.  Y  luego,  se  leerán  n  números  enteros  que  son  los
valores  que  hay  almacenados  por  niveles  en  el  árbol.  Habrá  un  -1  si  es  un  subárbol  vacío.
(Cuando los subárboles son ya todos vacíos no hay que incluirlos.)

El número de nodos está en el rango [0, 104].

Entrada:
7
3 9 20 -1 -1 15 7
Salida:
3

Entrada:
1
4
Salida:
1

VPL: Recorridos en inorden y por niveles

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Vamos  a  trabajar  con  árboles  binarios.  En  la  sección  de  esta  sesión  en  el  aula  virtual  puedes
encontrar un fichero ArbolBin.h con una clase ArbolBin muy simple para construir árboles binarios
de enteros (sin copia ni liberación de memoria).

En  recorridos_esqueleto.cpp  puedes  encontrar  el  esqueleto  para  este  VPL,  donde  se  incluye  la
lectura de los datos.

Dado  un  árbol  binario,  escribe,  primero,  su  recorrido  en  inorden  y,  después,  su  recorrido  por
niveles (en anchura).

En el VPL se leerá primero un número entero no negativo n que indica el número de valores de la
representación  del  árbol  que  se  van  a  leer.  Y  luego,  se  leerán  n  números  enteros  que  son  los
valores  que  hay  almacenados  por  niveles  en  el  árbol.  Habrá  un  -1  si  es  un  subárbol  vacío.
(Cuando los subárboles son ya todos vacíos no hay que incluirlos.)

El número de nodos está en el rango [0, 104].

Entrada:
7
3 9 20 -1 -1 15 7

Salida:
9 3 15 20 7
3 9 20 15 7

En la implementación puedes usar la plantilla de clase queue.

Debes incluir la plantilla al principio: #include <queue>

Para definir una cola de árboles binarios: queue<ArbolBin> cola;

Las operaciones son:

cola.push(a);     // insertar al final
cola.front();     // consultar el primero
cola.pop();       // eliminar el primero
cola.empty();     // comprobar si está vacía


