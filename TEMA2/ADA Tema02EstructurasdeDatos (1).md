ADA 19/20 Tema 2.
Estructuras de datos
Tema 2. Estructuras de Datos.
Las estructuras de datos implementan diferentes T.A.Ds, es decir dan soporte a los t.a.ds
permitiendo diferentes formas de implementarlos para facilitar la aplicación de las
diferentes operaciones que determinan el comportamiento de cada t.a.d.
En general son diferentes formas de almacenar información, datos.
Operaciones básicas, comunes: Crear, Insertar, esVacío, Borrar, Pertenece ó
RecuperaDato
El comportamiento de las operaciones “Insertar”, “Borrar” y “Pertenece” o
“Recupera_Dato” es lo que hace diferentes a los t.a.ds.
Además de estas operaciones básicas, cada t.a.d. puede añadir algunas otras, más
específicas.
Tema 2.1. Tablas y conjuntos.
Introducción: Relación De Las Dos Estructuras De Datos ......................................... 1
Tablas ............................................................................................................................... 1
Especificación Del Tad Tabla ........................................................................................ 2
Implementaciones De Una Tabla .................................................................................. 2
Conjuntos ........................................................................................................................ 4
Especificación Algebraica Del Tad Conjunto .............................................................. 4
Interfaz De Una Clase Conjunto ................................................................................... 5
Implementaciones De Un Conjunto .............................................................................. 5
BIBLIOGRAFÍA :
 X. Franch: “Estructuras de datos. Especificación, diseño e implementación”. Ediciones UPC.
Tercera edición, 1999.
 R. Peña: “Diseño de programas. Formalismo y abstracción”. Ed. Prentice Hall, 1998.
 F.M. Carrano, J.J. Prichard: “Data abstraction and problem solving with C++. Walls and
mirrors”. Ed. Addison Wesley, 2002.
 G. Brassard, P. Bratley: “Fundamentos de Algoritmia”. Ed. Prentice Hall, 1997.
Página 0

ADA 19/20 Tema 2.
Estructuras de datos
Tema 2.1 Tablas y conjuntos
Introducción: Relación de las dos estructuras de datos
 Tabla: colección de pares (clave, valor)
 Ejemplos típicos: tablas de símbolos de los compiladores, directorios de ficheros de
un sistema operativo ...
 Las dos operaciones básicas para las tablas:
- la inserción de un nuevo par
- la obtención del valor asociado a una clave
 TAD Tabla (ing., lookup table o symbol table)  Diccionario
 Si no existen valores asociados (lo único que interesa es saber si una cierta clave
está presente o no en la tabla)  conjuntos de claves (o también conjuntos
disjuntos).
Tablas
 También “Tablas Asociativas”.
 El TAD Tabla es parecido al TAD Vector, salvo que su índice no está restringido a
encontrarse entre dos cotas predeterminadas.
 Ejemplo (índices no acotados):
- Si T es una tabla, se pueden utilizar T[1] y después T[106] sin necesidad de
reservar un millón de posiciones de almacenamiento para la tabla.
- Mejor aún: se pueden utilizar cadenas en lugar de números como índice:
T["Marta"].
 Inconveniente: no se garantiza que el acceso a una posición requiera tiempo
constante.
 Objetivo: una implementación tal que las operaciones tengan
un coste temporal lo más bajo posible. Se puede llegar a
Página 1

ADA 19/20 Tema 2.
Estructuras de datos
conseguir O(1) con las denominadas tablas de dispersión
(tablas hashing).
- Restricción: que no haya dos pares con el mismo índice
(las tablas están orientadas al acceso individual).
Especificación del TAD Tabla
TIPO: tabla (clave, información)
OPERACIONES:
crea ( )  tabla // Crea una tabla vacia
asigna (tabla, clave, información)  tabla //añade una tupla (clave,
información)
borra (tabla, clave)  tabla //Elimina de la estructura de datos la
tupla (clave, información)
consulta(tabla, clave)  información //Devuelve la información
asociada a la tupla dada.
Toda estructura del tipo Tabla requiere al menos estas
operaciones.
Implementaciones de una tabla
Implementación con vectores o listas desordenados
- Inconveniente: coste O(n)
- Ventaja: simplicidad para n pequeña
Implementación con vectores o listas ordenados
Aplicable sólo si las claves presentan una operación "<" de comparación que
defina un orden total.
- Búsqueda lineal (secuencial): O (n)
- Búsqueda binaria: el coste de las consultas es O(log n).
- Búsqueda por interpolación: O(log log n).
(Las dos últimas sólo en el caso de vectores)
Página 2

ADA 19/20 Tema 2.
Estructuras de datos
Implementación con vectores y acceso directo a la posición
- Ventaja: coste constante. Siempre que se disponga un mecanismo ágil para
conocer la posición de cada clave.
- Inconveniente: el esquema es impracticable si n es muy grande y el
porcentaje de claves definidas es muy pequeño (lo que implica que la
mayoría de las posiciones del vector estarán sin usar) o no existe una función
inyectiva de las claves en los índices, que es lo más habitual.
-
Implementación con tablas de dispersión (hashing)
 Las tablas de dispersión (ing., hashing table) se parecen al esquema anterior en
que utilizan una función que asigna un entero a una clave, pero ahora no es
necesario que tal función sea inyectiva.
 Función de dispersión: su característica más importante es que, a pesar de su
no-inyectividad (que permite aprovechar mucho más el espacio), el coste de las
operaciones se puede mantener constante con gran probabilidad.
 Dos cuestiones:
- distribuir bien las claves
- función de dispersión relativamente rápida de calcular
 Inconveniente: claves con idéntico valor de dispersión (una colisión, puesto que
la posición del vector que le corresponde se encuentra ocupada). El tratamiento
de las colisiones da lugar a varias estrategias de implementación de las tablas de
dispersión.
Tablas recorribles
 Frecuentemente, es necesario que los elementos de una tabla no sólo sean
accesibles individualmente, sino también que se puedan obtener todos ellos, ya
sea ordenadamente o no.
 Con este objetivo, se define este nuevo tipo de datos, que pueden considerarse
como un híbrido entre una tabla y una secuencia de claves (lista con punto de
interés).
Página 3

ADA 19/20 Tema 2.
Estructuras de datos
Conjuntos
 Una variante del TAD Tabla bastante utilizada consiste en considerar conjuntos de
elementos, con operaciones de inserción y supresión individual de elementos y
comprobación de pertenencia, donde cada elemento del conjunto esté identificado
por una clave que sirva de referencia.
 En ocasiones, el identificador será el mismo elemento.
 Conjunto: Colección de elementos sin considerar orden, ni repetición. También
denominados Conjuntos disjuntos (Partición).
 Las implementaciones y los algoritmos sobre tablas se pueden adaptar al TAD
Conjunto con muy poco esfuerzo.
 Operaciones básicas: Crear, Insertar, esVacío, Pertenece, Borrar, Unión,
Intersección, Diferencia
 Otras operaciones: Cardinal, Elegir, Copiar, ...
 También se utilizan los Conjuntos recorribles, con las operaciones básicas para
poder ir seleccionando todos los elementos del conjunto.
Especificación del TAD Conjunto
TIPO: conjunto(elemento)
SINTAXIS:
crear ( )  conjunto
insertar (conjunto, elemento)  conjunto
esVacío (conjunto)  boolean
pertenece (conjunto, elemento)  boolean
borrar (conjunto, elemento)  conjunto
unión (conjunto, conjunto)  conjunto
intersección (conjunto, conjunto)  conjunto
diferencia (conjunto, conjunto)  conjunto
Página 4

ADA 19/20 Tema 2.
Estructuras de datos
Interfaz de una clase Conjunto
template <class TipoElemento>
class Conjunto
{
// atributos dependientes de la implementación
// TipoElemento: tipo base de los elementos del conjunto
public:
Conjunto (void);
void insertar (TipoElemento x);
boolean esVacio (void);
boolean pertenece (TipoElemento x);
void borrar (TipoElemento x);
void unión (Conjunto c1, Conjunto c2);
void intersección (Conjunto c1, Conjunto c2);
void diferencia (Conjunto c1, Conjunto c2);
};
Implementaciones de un Conjunto
 Vector de booleanos (1 bit): T, T, F, T, F, F,F,T, F, …
 Vector de elementos: a, b, c, d, ...
 Conjunto con una implementación dinámica (p.e. una lista con punteros).
Página 5

ADA 19/20 Tema 2.
Estructuras de datos
Tema 2.2: Árboles
INTRODUCCIÓN .......................................................................................................... 7
DEFINICIONES ............................................................................................................... 7
RECORRIDOS EN UN ÁRBOL .......................................................................................... 9
ÁRBOLES BINARIOS ................................................................................................ 10
ESPECIFICACIÓN ......................................................................................................... 10
INTERFAZ DE UNA CLASE ÁRBOL BINARIO ................................................................ 10
EJEMPLO: CÁLCULO DE LA PROFUNDIDAD ................................................................ 10
EJEMPLOS DE RECORRIDOS ........................................................................................ 11
POSIBLES IMPLEMENTACIONES .................................................................................. 13
ÁRBOLES BINARIOS ORDENADOS ...................................................................... 15
INTERFAZ DE UNA CLASE ÁRBOL BINARIO ORDENADO ............................................ 16
EJEMPLO: FUNCIÓN DE PERTENENCIA A UN ABO ..................................................... 16
EJEMPLO DE IMPLEMENTACIÓN DINÁMICA ............................................................... 17
ÁRBOLES AVL ............................................................................................................ 18
ÁRBOLES GENERALES ........................................................................................... 21
ESPECIFICACIÓN ALGEBRAICA ................................................................................... 21
REPRESENTACIÓN DE ÁRBOLES GENERALES MEDIANTE ÁRBOLES BINARIOS ........... 22
PROBLEMAS RESUELTOS ...................................................................................... 25
PROBLEMAS ............................................................................................................... 27
IMPLEMENTACIONES DE LAS COLAS DE PRIORIDAD ................................ 32
MÉTODO DE ORDENACIÓN MEDIANTE MONTÍCULOS (HEAPSORT) ..... 36
PROBLEMAS ............................................................................................................... 38
Bibliografía :
 Y. Langsam, M.J. Augenstein, A.M. Tenenbaum: Estructuras de datos con C y
C++. Ed. Prentice Hall, 1997.
 E. Horowitz, S. Sahni: Fundamentals of data structures in C++. Ed. Computer
Science Press, 1997.
 Narciso Martí; Yolanda Ortega; José A. Verdejo. Estructuras de datos y métodos
algorítmicos. Ejercicios resueltos. Editorial Pearson – Prentice Hall (Prentice
Práctica), 2004.
 R. Hernández, J.C. Lázaro, R. Dormido, S. Ros. Estructuras de datos y
algoritmos. Ed. Prentice-Hall, 2.000.
Página 6

ADA 19/20                                                                                                        Tema  2.
Estructuras de datos
| Tema 2.1:  |     |     | Árboles   |     |       |     |     |     |     |
| ---------- | --- | --- | --------- | --- | ----- | --- | --- | --- | --- |
Introducción

  Un árbol es una estructura de datos no lineal que establece una jerarquía entre sus
elementos.
  Ejemplo: Una expresión aritmética se puede representar con un árbol.
  Utilización: para representar taxonomías, jerarquías, índices en ficheros y bases de
datos, espacios de decisión en problemas, en la construcción de compiladores, etc.
Definiciones

  Un árbol A es una estructura de datos no lineal, homogénea, que establece una
jerarquía entre sus elementos.
  Nodo: elemento de un árbol.
  Definición recursiva de árbol:
| -   |     | A es un árbol vacío, si no tiene ningún nodo, o bien,   |     |     |     |     |     |     |     |
| --- | --- | ------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- |
-  A tiene un nodo especial llamado raíz de A, y contiene n ( 0) conjuntos
disjuntos  A1,  A2,  ...,  An,  cada  uno  de  los  cuales  es  un  árbol,  llamado
subárbol de A.
  Árbol vacío: no tiene ningún nodo.
  Raíz del árbol: nodo especial del que parten todos los subárboles descendientes.
  Hoja: subárbol que no tiene descendientes.

|     |     |     |     | 1   |     |     | Nivel 1 |     |     |
| --- | --- | --- | --- | --- | --- | --- | ------- | --- | --- |
|     |     |     |     |     | 4   | 5   |         |     |     |
|     | 2   |     | 3   |     |     |     | Nivel 2 |     |     |
|     |     | 6   | 7   | 8   | 9   | 10  |         |     |     |
Nivel 3
|     | 11  |     | 12  | 13  | 14  | 15  | Nivel 4 |     |     |
| --- | --- | --- | --- | --- | --- | --- | ------- | --- | --- |

|     |     |     |     |     |     |     |     |  Página 7  |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ---------- | --- |

ADA 19/20 Tema 2.
Estructuras de datos
A Raíz
SubArbol de A
B E
C D
F
Hoja
G H
Hoja
 El nodo A es la raíz.
 Los nodos (B,C,D) forman otro árbol, que es un subárbol del árbol A.
 Los nodos (F,G,H) forman otro árbol, cuya raíz es F, que a su vez es un subárbol de
E.
 Los nodos (C,D,G,H) son hojas del árbol, ya que no tienen descendientes.
 Se dice que A es el padre de B y E; y que B y E son hijos de A (B es el hijo
izquierdo y E el hijo derecho). Del mismo modo, se dice que B y E son hermanos.
 Un nodo sólo tiene un padre (o ninguno si es la raíz).
 Grado de un nodo: número de subárboles que tiene.
 Grado de un árbol: máximo de los grados de sus nodos.
 Árbol n-ario: cada nodo es, como máximo, de grado n.
 Árbol binario: árbol de grado 2. A cada uno de los subárboles se les denomina
subárbol derecho y subárbol izquierdo.
 Un nodo L es descendiente de un nodo M (y M es antecesor de L) si existe una
sucesión de hijos desde M hasta L. Para árboles binarios hablaremos de
descendiente derecho y descendiente izquierdo.
 Cada nodo de un árbol tiene asignado un número de nivel de la siguiente forma :
- El nodo raíz tiene siempre nivel 1.
- Al resto de los nodos se le asigna un número de nivel más que el número de
nivel del padre.
 Profundidad (altura) de un árbol: número máximo de nivel asignado a cualquiera
de sus nodos.
Página 8

ADA 19/20 Tema 2.
Estructuras de datos
 El número máximo de nodos en el nivel i-ésimo de un árbol de grado n es ni - 1; en
particular, para un árbol binario es 2i - 1. El número máximo de nodos en un árbol
binario de profundidad k es 2k - 1.
 Un árbol binario está equilibrado si, para cada uno de sus nodos, las alturas de sus
dos subárboles difieren como mucho en 1.
Recorridos en un árbol
 En PROFUNDIDAD: Buscando siempre nodos de máximo nivel. Suelen emplearse
algoritmos recursivos, o algoritmos secuenciales y pilas. Para el caso de los árboles
binarios puede hacerse de tres formas:
- En Inorden: Primero se recorre en Inorden el subárbol izquierdo, luego se trata
la raíz, y finalmente se recorre en Inorden el subárbol derecho.
Para el árbol de la primera figura sería: C - B - D - A - E - G - F - H
- En Preorden: Primero se trata la raíz, luego se recorre en Preorden el subárbol
izquierdo y después se recorre en Preorden el subárbol derecho.
Para el árbol de la primera figura sería: A - B - C - D - E - F - G - H
- En Postorden: Primero se recorre en Postorden el subárbol izquierdo, luego se
recorre en Postorden el subárbol derecho, y al final se trata la raíz.
Para el árbol de la primera figura sería: C - D - B - G - H - F - E - A
 En ANCHURA: Recorrer todos los nodos del nivel i antes de pasar a los nodos del
nivel i+1. Se emplean algoritmos secuenciales y colas.
Para el árbol de la primera figura sería:: A - B - E - C - D - F - G – H
Página 9

ADA 19/20 Tema 2.
Estructuras de datos
Árboles binarios
Especificación
TIPO: ArbolBin (Datos)
SINTAXIS:
Crear ( )  ArbolBin
Vacío (ArbolBin)  Boolean
Construir (ArbolBin, Datos, ArbolBin)  ArbolBin
HijoIzq (ArbolBin)  ArbolBin
HijoDer (ArbolBin)  ArbolBin
Raíz (ArbolBin)  Datos
Interfaz de una clase Árbol Binario
class ArbolBinario {
// atributos dependientes de la implementación
// Imprescindibles: Elemento y referencias al hijo izqdo y al dcho
public:
ArbolBinario(void);
boolean vacio(void);
ArbolBinario(ArbolBinario Izq, TipoDatos x, ArbolBinario Der);
ArbolBinario hijoIzq(void);
ArbolBinario hijoDer(void);
TipoDatos raíz (void);
};
Ejemplo: cálculo de la profundidad
int Profundidad (ArbolBinario a) {
ArbolBinario iz, de;
int prof;
if ( a.vacio () )
prof = 0;
else {
iz = a.hijoIzq( );
de = a.hijoDer ();
prof = máximo (Profundidad(iz), Profundidad(de)) + 1;
}
return (prof);
}
Página 10

ADA 19/20 Tema 2.
Estructuras de datos
int maximo (int n, int m) {
if (n > m)
return (n);
else
return (m);
}
Ejemplos de recorridos
Recorridos en PROFUNDIDAD de un árbol binario
void InOrden1 (ArbolBinario A)
{
ArbolBinario Izq, Der;
int X;
if (!A.vacio ())
{
Izq = A.hijoIzq ();
Der = A.hijoDer ();
X = A.raiz ( );
InOrden1 (Izq);
cout<< X << endl; //procesamiento de la raíz, según el caso
InOrden1 (Der);
}
}
void InOrden2 (ArbolBinario A)
{
if (!A.vacio ())
{
InOrden2 (A.hijoIzq());
cout<< A.raiz() << endl; //procesamiento de la raíz, según el caso
InOrden2 (A.hijoDer());
}
}
Página 11

ADA 19/20 Tema 2.
Estructuras de datos
void PreOrden (ArbolBinario A)
{
if (!A.vacio ()) {
cout << A.raiz () << endl; //procesamiento de la raíz, según el caso
PreOrden (A.hijoIzq());
PreOrden (A.hijoDer());
}
}
void PostOrden (ArbolBinario A)
{
if (!A.vacio ()) {
PostOrden (A.hijoIzq());
PostOrden (A.hijoDer());
cout << A.raiz () << endl; //procesamiento de la raíz, según el caso
}
}
Recorrido en ANCHURA de un árbol binario
void Anchura (ArbolBinario A)
{
ArbolBinario B;
Cola<ArbolBinario> C;
C.Crear ();
C.Insertar (A);
while (! C.Vacia ()) {
B = C.Frente ();
C.Borrar();
if (! B.Vacio ()) {
cout << B.raiz () << endl; //procesamiento de la raíz
C.Insertar (B.hijoIzq());
C.Insertar (B.hijoDer());
}
}
}
Página 12

ADA 19/20                                                                                                        Tema  2.
Estructuras de datos
Posibles implementaciones

  Implementación estática encadenada, usando vectores.


Implementación dinámica, usando punteros.

Para  la  implementación  estática  encadenada  se  usa  una  tabla  con  tres
entradas para cada nodo del árbol, en las que se almacenan la raíz, el índice
al hijo izquierdo y el índice al hijo derecho.

Inconveniente: hay que fijar de antemano el número máximo de nodos que
podrá tener el árbol.

A  continuación  se  puede  ver  la  representación  del  árbol  binario  de  la
página 2, según una implementación estática.

|     |     |     | SubArbol | SubArbol |     |     |
| --- | --- | --- | -------- | -------- | --- | --- |
Raíz
|     |     |     | Izquierdo | Derecho |     |     |
| --- | --- | --- | --------- | ------- | --- | --- |
|     |     | A   | 2         | 5       |     |     |
1
|     |     | 2 B | 3   | 4   |     |     |
| --- | --- | --- | --- | --- | --- | --- |
|     |     | C   | 0   | 0   |     |     |
3
|     |     | 4 D | 0   | 0   |     |     |
| --- | --- | --- | --- | --- | --- | --- |
|     |     | E   | 0   | 6   |     |     |
5
|     |     | 6 F | 7   | 8   |     |     |
| --- | --- | --- | --- | --- | --- | --- |
|     |     | G   | 0   | 0   |     |     |
7
|     |     | H   | 0   | 0   |     |     |
| --- | --- | --- | --- | --- | --- | --- |
8
|     |     | ... ... | ... | ... |     |     |
| --- | --- | ------- | --- | --- | --- | --- |

Siguiendo esta técnica podemos representar árboles de cualquier grado. De
esta forma, tendremos tantas columnas como grado tenga el árbol. Así, para
representar un árbol de grado K, usaríamos una tabla como la siguiente.

...
|     |      | Primer Segundo | Tercer |     | K-ésimo |     |
| --- | ---- | -------------- | ------ | --- | ------- | --- |
|     | Raíz | Hijo Hijo      | Hijo   |     | Hijo    |     |
|     | A    | 2 6            | 0      | ... | 0       |     |
1
...
|     | B   | 4 0 | 0   |     | 0   |     |
| --- | --- | --- | --- | --- | --- | --- |
2
|     | ... | ... ... | ... | ... | ... |     |
| --- | --- | ------- | --- | --- | --- | --- |
...

|     |     |     |     |     |  Página 13  |     |
| --- | --- | --- | --- | --- | ----------- | --- |

ADA 19/20 Tema 2.
Estructuras de datos
La implementación dinámica resuelve el problema de tener un tamaño
máximo, y podemos crear tantos nodos como nos permita la memoria
disponible.
En la figura siguiente aparece a la izquierda el esquema de un nodo de
árbol binario para una implementación dinámica, y a la derecha la
representación del árbol binario anterior mediante el uso de punteros.
A
Nodo
B E
C D F
DatosArbol
G H
Puntero al Puntero al
SubArbol izquierdo SubArbol derecho
Para implementar árboles de diferentes grados de forma dinámica podemos
usar nodos como el de la figura siguiente, de manera que tengamos tantos
campos puntero como grado tenga el árbol.
Raíz
.....
hijo 1 hijo 2 hijo K
Página 14

ADA 19/20 Tema 2.
Estructuras de datos
Árboles Binarios Ordenados
 Característica de un árbol binario ordenado: todos los nodos del
subárbol izquierdo son menores que cualquiera de los nodos del
subárbol derecho.
 Si no permiten la inserción de elementos repetidos se denominan
árboles de búsqueda.
 Es una estructura muy eficiente para localizar elementos.
 Se define igual que el árbol binario general, salvo las operaciones de
inserción y borrado.
 Ejemplo: dos árboles binarios ordenados que almacenan los mismos
datos, pero con formas distintas según el orden de llegada de los datos.
7 9
5 9
1 10
1 6 14
6 14
5 7 19
10 19
Orden de llegada de los datos: Orden de llegada de los datos:
7 - 5 - 9 - 1 - 14 - 10 - 6 - 19 9 - 10 - 1 - 6 - 14 - 19 - 7 - 5
Página 15

ADA 19/20
Interfaz de una clase Árbol Binario Ordenado
class abo {
// atributos dependientes de la implementación
// Imprescindibles: Elemento y referencias al hijo izqdo y al dcho
public:
abo (void); //Crear=constructor en C++
int vacio(void);
abo hijoizq (void);
abo hijoder (void);
TipoDatos raiz (void);
void insertar (TipoDatos p);
void borrar (TipoDatos T);
};
Ejemplo: función de pertenencia a un ABO
boolean pertenece (abo A, TipoDatos T) {
if (A.vacio () ) {cout<<"Elemento no encontrado\n"; return FALSE;}
if (T == A.raiz () ){cout<<"Sí existe el elemento dentro del árbol.";
return TRUE;
}
if (T < A.raiz () ) { //podría necesitarse una función de comparación
return pertenece (A.hijoIzq(), T);
}
if (T > A.raiz ()) { //podría necesitarse una función de comparación
return pertenece (A.hijoder (), T);
}
}
Página 16

ADA 19/20
Ejemplo de implementación dinámica
class abo
{
typedef struct nodo {
TipoDatos info;
struct nodo *hizq, *hder;
} nodoArbol;
nodoArbol *e_arbol;
void insert (nodo *v);
nodoArbol *BorOrden (nodoArbol *A, TipoDatos x);
abo (nodoArbol *p) {e_arbol = p; }; //sobrecarga del constructor
public:
abo (void); //Crear=constructor en C++
//~ abo (void) //destructor
boolean vacio(void);
abo hijoizq (void);
abo hijoder (void);
TipoDatos raiz (void);
void insertar (TipoDatos p);
void borrar (TipoDatos T);
};
/*
La implementación de Crear, Vacío, HijoIzq, HijoDer y Raíz es
exactamente igual que para el caso de árboles binarios.
*/
Página 17

ADA 19/20
Árboles AVL
 Son árboles binarios ordenados y equilibrados. Mantienen las
características de un árbol de búsqueda y además la diferencia máxima
permitida de altura entre dos subárboles es de 1.
 Un árbol es AVL si cada uno de sus nodos es a su vez un árbol AVL.
 El nombre viene dado por las iniciales de sus creadores: Adelson-
Velskii y Landis, en una publicación soviética del año 1962.
 Surgen para prevenir el hecho de que el coste de las operaciones que
implican una búsqueda esté condicionado por el orden de
almacenamiento de los datos.
 Estos árboles aseguran que la búsqueda de cualquier elemento quede
acotada por una complejidad de orden O(log n).
 Las operaciones de inserción y de borrado, en ocasiones, implican la
reorganización de los nodos del árbol, manteniendo una estructura casi
óptima.
 Mejoran notablemente el coste de las operaciones que requieren
búsqueda en los árboles binarios, dado que tienden a mantenerse
equilibrados.
 El equilibrio se consigue reorganizando el árbol desde los niveles
inferiores. Si una operación modifica la estructura del árbol se estudia
desde las hojas hacia arriba para ver si hay algún nodo que no cumple
las restricciones AVL.
Página 18

ADA 19/20


Sí mantienen los requisitos AVL




 
  

No mantienen los requisitos AVL
    

  

Casos necesarios de rebalanceo:
 Los casos en los que se detecta que el árbol queda no balanceado están
muy tipificados y claramente analizados.
 Se simplifican en cuatro casos y sus correspondientes simetrías.
 En los esquemas que se presentan a continuación X, Y y Z representan
claves de los nodos del árbol, A, B, y C son subárboles cuya altura viene
indicada al lado.
Y
X
X
A Y C
h B C A B h+1
h h+1 h
h
Situación originada por una inserción en el subárbol de más a la derecha o
un borrado en el subárbol de más a la izquierda.
Página 19

ADA 19/20
Y
X
X
|     |     |     |     |     |     | A   |     | Y   |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
C
|     |     | B   |     | h   |     | h+1 B  |     | C   |     |     |     |     |
| --- | --- | --- | --- | --- | --- | ------ | --- | --- | --- | --- | --- | --- |
A
|     |     |     | h   |     |     |     | h   |     | h   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
h+1

Situación originada por una inserción en el subárbol de más a la izquierda o
un borrado en el subárbol de más a la derecha.

|     |     | X   |     |     |     |     |     | Y   |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
X
| A   |     |     | Z   |     |     |     |     |     | Z   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     |     |     | D   |     |     |     | C   |     | D   |     |     |
|     | h   | Y   |     |     |     |     |     |     |     |     |     |     |
A
B
|     |     |     | C   |     |     |     |     |     | h   |     | h   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     | B   |     |     | h   |     |     | h-  |     |     |     |     |     |
h
h
h-

Situación originada  por una operación de borrado en el subárbol A, o bien
por una inserción en el subárbol C.

Z
Y
X
|     |     |     | D   |     |     |     | X   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Z
h
|     | Y   |     |     |     |     |     |     |     |     | D   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A   |     |     |     |     |     |     | B   |     | C   |     |     |     |
A
| B   |     |     |     |     |     |     |     | h-  |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     | C   |     |     |     |     |     |     |     | h   | h   |     |
h
h
|     | h-  |     | h   |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Situación originada  por una operación de inserción en el subárbol C, o
bien por un borrado en el subárbol D.

|     |     |     |     |     |     |     |     |     |     |  Página 20  |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ----------- | --- | --- |

ADA 19/20
Árboles generales
Especificación algebraica
TIPO: ArbolG (Datos)
SINTAXIS:
Construir (Datos, BosqueArbol)  ArbolG
NHijos (ArbolG)  Natural
Hijo (ArbolG, Natural)  ArbolG
Raíz (ArbolG)  Datos
SEMÁNTICA :  ArbolG,B BosqueArbol,  i Natural
x Datos
Gens={Construir}
NHijos (Construir(x, B))  Cuántos (B)
Hijo (Construir(x, B), i)  si (Cuántos (B) < i) OR ( i = = 0)  Error
si no  i-ésimo (B, i)
Raíz (Construir(x, B))  x
BosqueÁrbol debe ser un TAD para definir una secuencia de árboles con
las siguientes operaciones: crear una secuencia sin árboles, añadir un árbol
al bosque, cuántos árboles hay en el bosque, obtener el árbol i-ésimo del
bosque, etc.
Otras operaciones sobre árboles generales:
Vacío, GradoÁrbol, CambiarRaíz, Destruir, Profundidad
Página 21

ADA 19/20
Representación de árboles generales mediante árboles binarios
La representación de árboles generales se puede llevar a cabo
generalizando lo visto para el caso de los árboles binarios, es decir,
podemos emplear nodos de tamaño variable o tablas de diferentes tamaños
según sea el grado del árbol.
Aunque su manipulación no es imposible, sí es mucho más difícil que en el
caso de nodos de tamaño fijo:
- Cada nodo tiene K campos hijo, donde K es el grado del árbol
(máximo grado de sus nodos). Esta solución exige una estimación
del número máximo de hijos.
- Por otra parte, se desaprovecha mucho espacio:
Si A es un árbol K-ario, es decir, un árbol de grado K, con n nodos,
cada uno de los cuales es de tamaño fijo, entonces n*(K-1) + 1 de los
n*K campos (n1) son enlaces nulos, pues sólo hay n-1 enlaces no
nulos.
- Ello implica, por ejemplo, que para un árbol 3-ario (de grado 3), más
de 2/3 de los enlaces son nulos.
- El número de enlaces nulos se aproxima al número total de enlaces.
Así, cuando el grado crece a valores muy altos, casi todos los enlaces
son nulos.
La importancia de usar árboles binarios para representar árboles generales
radica en el hecho de que para árboles binarios sólo cerca de la mitad de los
enlaces son nulos. Para obtener la representación binaria de un árbol hay
que tener en cuenta:
- Que el orden en el cual estén colocados los hijos no importa.
- Necesitábamos nodos con varios enlaces por la relación entre padres
e hijos.
La representación binaria la obtenemos estableciendo la relación entre
el hijo más a la izquierda y el hermano siguiente a la derecha. Cada nodo
tiene, como mucho, un hijo más a la izquierda, y éste como mucho, un
hermano a la derecha.
Página 22

ADA 19/20

A
|     | B   | C   |     | D   |     |     |
| --- | --- | --- | --- | --- | --- | --- |
| E   | F   | G   | H   | I   | J   |     |

Esta figura representa un árbol general de grado 3.

Su representación mediante un árbol binario es la siguiente:

A
|     | B   | C   |     | D   |     |     |
| --- | --- | --- | --- | --- | --- | --- |
| E   | F   | G   | H   | I   | J   |     |

|     |     |     |     |     |  Página 23  |     |
| --- | --- | --- | --- | --- | ----------- | --- |

ADA 19/20
A
B
E C
F G D
H
I
J
Si realizamos una implementación dinámica, el aspecto que presentaría
sería el siguiente:
A
B C D
E F G H I J
Página 24

ADA 19/20
Problemas resueltos
 Procedimiento iterativo para recorrer en InOrden un árbol binario,
haciendo uso de una pila: ¿Cómo se aplicaría el mismo sistema para un
recorrido en preorden? ¿Y en postorden?
void InOrden3 (Arbol A);
{
DatosArbol x;
arbolBinario B;
Pila <ArbolBinario> P;
P.Crear ();
B = A;
do {
while (!B.Vacio () ) {
P.Meter (B);
B = B.hijoIzq ()
}
if (!P.Vacia () ) {
B = P.Cima ();
P.Sacar ();
cout << B.Raiz () << endl; //PROCESAR LA RAÍZ SEGÚN EL CASO
B = B.hijoDer ();
}
} while (!P.Vacia () || !B.Vacio ())
}
Página 25

ADA 19/20

  Construir un procedimiento en C/C++ haciendo uso de POO que pase
una  expresión  de  notación  normal  con  paréntesis  a  notación  polaca
inversa, de ahí la pase a un árbol binario como el de la figura siguiente,
y finalmente evalúe la expresión, dando el resultado. La expresión viene
dada en forma de cadena de caracteres.

*
-
+
| 5   |     | /   |     | 9   | *   |     |
| --- | --- | --- | --- | --- | --- | --- |
|     | 3   | 2   |     | 4   | 2   |     |

Expresión original en notación normal con paréntesis:
(5+(3/2))*(9-(4*2))

Un recorrido en Inorden del árbol de la figura anterior se corresponde,
| salvo paréntesis, con la notación normal de expresiones:  |     |     |     |     |     |     |
| --------------------------------------------------------- | --- | --- | --- | --- | --- | --- |
5 + 3 / 2 * 9 - 4 * 2

Un recorrido en Preorden se corresponde con la notación polaca: primero
| aparece el operador y luego los dos operandos:  |     |     |     |     |     |     |
| ----------------------------------------------- | --- | --- | --- | --- | --- | --- |
* + 5 / 3 2 - 9 * 4 2

Un recorrido en Postorden se corresponde con la notación polaca inversa:
| primero aparecen los dos operandos y luego el operador :  |                        |     |     |     |     |     |
| --------------------------------------------------------- | ---------------------- | --- | --- | --- | --- | --- |
|                                                           | 5 3 2 / + 9 4 2 * - *  |     |     |     |     |     |

En cualquier caso, el resultado de evaluar la expresión debe dar:   6,5  (si
son enteros: 6)
|     |     |     |     |     |  Página 26  |     |
| --- | --- | --- | --- | --- | ----------- | --- |

ADA 19/20
Problemas
1. Modificar la función boolean PERTENECE (DatosArbol x,
ArbolBinarioOrdenado A); para que trabaje sobre toda clase de árboles
binarios.
2. Dado un árbol binario ordenado, y siguiendo técnicas de POO, construir
una función PADRE (Arbol, DatosArbol)  Arbol , que retorne el
árbol que es padre de un subárbol que tiene por raíz a x.
3. Modificar la función anterior para que trabaje sobre toda clase de árboles
binarios.
4. Diseñar una función que cuente el número de nodos de un árbol, según el
prototipo: int NumNodos (Arbol A);
5. Construir una función que cuente el número de hijos izquierdos que tiene
un árbol, según el prototipo: int NumIzquierdos(Arbol A);
6. Diseñar un procedimiento que copie un árbol en otro. El prototipo deberá
ser: void CopiaArbol (Arbol origen, Arbol &destino);
7. Implementar una función que determine si dos árboles son iguales.
boolean Iguales (Arbol A, Arbol B);
8. Construir una función que calcule el número de nodos que hay en un
nivel dado: int NodosNivel (Arbol A, int Nivel);
9. Diseñar una función que calcule el número de enlaces vacíos que tiene
un árbol, según el prototipo: int NumVacios (Arbol A);
10.Implementar una función que determine si un árbol está completo
(cuando tiene el máximo número de nodos para su profundidad):
boolean Completo (Arbol A);
11.Construir una función que cuente el número de nodos que hay hasta
llegar a un nivel dado. int NumNivel (Arbol A; int Nivel);
12.Dado un árbol binario y siguiendo técnicas de P.O.O., construir una
función EsHoja (Arbol) Boolean, que indique si el árbol es o no es
una hoja.
Página 27

ADA 19/20
13.Dado un árbol binario y siguiendo técnicas de P.O.O., construir una
función Nivel (Arbol, DatosArbol) Integer, que retorne el nivel del
nodo que tiene por raíz x.

14.Siguiendo técnicas de P.O.O., construir una función que decida si un
árbol binario A está equilibrado.

15.Dada  una  secuencia  de  números  ordenada  en  una  lista  y  siguiendo
técnicas de P.O.O., pasar dichos números a un árbol binario ordenado
equilibrado.

16.Sea A un árbol binario que es una representación de un árbol general.
Siguiendo técnicas de P.O.O., construir un procedimiento iterativo que
imprima  toda  la  jerarquía  del  árbol  general  por  niveles.  Obtener  la
complejidad del algoritmo construido.

17.Un árbol VALUADO (AV) es aquel en el que los caminos entre padres
e hijos tiene asignado un número que indica la distancia entre uno y otro
nodo. Por ejemplo:

5
|     |     | 6   | 2   |     |     |
| --- | --- | --- | --- | --- | --- |
|     |     | 3   | 7   |     |     |
3 1
|     |     | 1   | 4   |     |     |
| --- | --- | --- | --- | --- | --- |

En este AV, el nodo 3 es el hijo izquierdo de 5 y se encuentra situado a
una distancia de 6 unidades respecto de la raíz. Cada nodo del árbol tiene
la siguiente estructura :
|     | typedef struct NodoArbol {  |     |     |     |     |
| --- | --------------------------- | --- | --- | --- | --- |
|     |   int Clave;                |     |     |     |     |
|     |   int X,Y;                  |     |     |     |     |
|     | }                           |     |     |     |     |
|     |                             |     |     |     |     |

La  distancia  entre  un  nodo  de  coordenadas  (x1,y1)  y  su  padre  de
coordenadas (x2,y2) viene dada por ;
|     | distancia =  | x1)2 | y1)2   |     |     |
| --- | ------------ | ---- | ------ | --- | --- |
(x2 (y2

Un ABOV será un árbol binario ordenado valuado.

|     |     |     |     |  Página 28  |     |
| --- | --- | --- | --- | ----------- | --- |

ADA 19/20
Se pide diseñar un procedimiento tal que dado un ABOV muestre en
pantalla un listado de las hojas del árbol y su distancia a la raíz. Se
entiende como distancia la suma de los valores de los caminos existentes
entre la raíz y el nodo de que se trate. Para el ejemplo anterior, la salida
de este procedimiento debe ser :
|     |   nodo 1,  distancia 9  |     |     |     |     |     |     |     |     |
| --- | ----------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |   nodo 4,  distancia 7  |     |     |     |     |     |     |     |     |
|     |   nodo 7,  distancia 2  |     |     |     |     |     |     |     |     |

18.Diseñar un procedimiento que dado un árbol binario ordenado y el valor
de un nodo, imprima la suma de todos los nodos con valores menores
que él y que estén situados en niveles superiores (es decir, más lejanos
de la raíz que dicho nodo). El prototipo del procedimiento es:  void
Suma (Arbol A, DatosArbol x);

15
|     | 10  | 20  |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
5 12
| 3   | 7   | 13  |                                              |     |     |     |     |     |     |
| --- | --- | --- | -------------------------------------------- | --- | --- | --- | --- | --- | --- |
|     |     |     |   Ejemplo:    Suma (A,20)  devolverá :  40.  |     |     |     |     |     |     |

19.Un árbol de selección es un árbol binario donde cada nodo representa al
menor  de  sus  dos  hijos.  Construir  una  función  que,  dado  un  árbol
binario,  indique  si  es  o  no  un  árbol  de  selección.  El  prototipo  de  la
función debe ser   boolean ArbolDecision (Arbol A);

Ejemplos:
|     | 1   |     |     | 1   |     |     | 4   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1   |     | 2   | 5   |     | 1   | 4   |     | 1   |     |
| 5   | 1   | 3 2 | 5   | 4   | 3 1 | 5   | 4   | 3 1 |     |
|     | SI  |     |     | NO  |     |     | NO  |     |     |

20.Dado un árbol binario que es la representación de un árbol general,
construir en C/C++ haciendo uso de técnicas de P.O.O. una función que
calcule el grado del árbol general. El prototipo de la función debe ser
                  int Grado (ArbolBinario A);

|     |     |     |     |     |     |     |     |  Página 29  |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ----------- | --- |

ADA 19/20
Ejemplo :
| A   |     | A   |     |     |     |
| --- | --- | --- | --- | --- | --- |
| B C | D   | B   |     |     |     |
E C
| E F G | H   |       |     |     |     |
| ----- | --- | ----- | --- | --- | --- |
|       |     | F     | D   |     |     |
| I J K |     |       |     |     |     |
|       |     | I G H |     |     |     |
Arbol General A
J
K
Arbol binario que representa a A
La función devolverá 3.

21.En Inteligencia Artificial existe un algoritmo que propaga información hacia arriba
en un árbol de la siguiente forma :
- Si estamos en una hoja, se propaga el valor que devuelva una cierta función
heurística H.
- Si estamos en nodos situados en niveles impares, se propaga el máximo valor de
sus nodos inmediatamente sucesores.
- Si estamos en nodos situados en niveles pares, se propaga el mínimo valor de sus
nodos inmediatamente sucesores.
Se pide :  Haciendo uso de técnicas de P.O.O., construir una función que implemente
este algoritmo y devuelva el valor que se ha propagado hasta la raíz de un cierto árbol.
Determinar la complejidad de dicha función, cuyo prototipo debe ser  int MinMax
(Arbol A, int Nivel);
Se  puede  hacer  uso  de  las  siguientes  funciones  sin  necesidad  de  implementarlas
(siempre que se respete su sintaxis):

   int H (Arbol A);        {Devuelve el valor con que se etiqueta la hoja A}
  int Maximo (int a,int b);  { Devuelve el máximo de a y b }
  int Minimo (int a,int b);  { Devuelve el mínimo de a y b }
  boolean Impar (int n);  { Devuelve true si n es un número impar }

Ejemplo :

7 Valor que devuelve la función Min-Max
|     | 4   |     | 7   |     |     |
| --- | --- | --- | --- | --- | --- |
| 4   | 6   | 7   | 9   |     |     |
| 3 4 | 1 6 | 3 7 | 2 9 |     |     |
Valor devuelto por la función H
|     |     |     |     |  Página 30  |     |
| --- | --- | --- | --- | ----------- | --- |

ADA 19/20
Colas de prioridad (colas prioritarias)
 Son un tipo especial de conjunto, donde las operaciones de borrado y
consulta afectan siempre al elemento más prioritario (al cual en
principio denominaremos elemento menor), tratándose en definitiva de
una variación del TAD Tabla.
 Normalmente se toma como prioridad el valor del elemento y se admite
que cuanto menor es el valor, tanto más alta es la prioridad.
 Si los elementos se recuperan de menor a mayor, la cola de prioridad se
llama de mínimos.
 Si se cambia el convenio y los elementos se recuperan en orden
decreciente, la cola se llamaría de máximos.
 La diferencia esencial entre una cola de prioridad y una tabla viene
dada por la consulta y el borrado de elementos.
 Cola de prioridad (CP): se puede considerar como un caso
particular del TAD Tabla. Cada elemento tiene asociada una
prioridad (que suele ser la clave).
 Comportamiento de la CP: al igual que una cola FIFO, existe
una operación de inserción que incorpora nuevos elementos a
la cola y operaciones que consultan y eliminan el primer
elemento de la misma. Pero, a diferencia de las colas FIFO,
aquí los elementos son recuperados en orden de prioridad (el
primer elemento en salir es el de mayor prioridad).
 Un montículo (heap) es un tipo especial de árbol. Mediante
está estructura de datos se logra una implementación eficiente
de las CP.
Página 31

ADA 19/20
 Las aplicaciones de los montículos son numerosas. Destaca:
ordenación por el método del montículo (heapsort).
Operaciones del TAD ColaPrioritaria:
1. Crear una cola de prioridad vacía
2. Insertar un nuevo nodo en la cola de prioridad
3. Obtener el elemento menor de la cola (el más prioritario)
4. Borrar el elemento menor de la cola (el más prioritario)
5. Determinar si una cola de prioridad está vacía
Implementaciones de las colas de prioridad
A) ESTRUCTURAS LINEALES:
 La implementación de las colas prioritarias usando estructuras lineales es
costosa en alguna operación.
 Si mantenemos la lista desordenada, la inserción queda constante, pero la
supresión y la consulta exigen una búsqueda lineal.
 Si escogemos ordenar la lista, entonces es la inserción la operación que
requiere una búsqueda lineal a cambio del coste constante de la consulta,
mientras que la supresión depende de la representación concreta de la
lista.
 Una opción intermedia es mantener la lista desordenada durante las
inserciones y ordenarla a continuación, siempre que todas las inserciones
se hagan al principio y las consultas y las supresiones a continuación. En
este caso, el coste total resulta O(n log n), mejor que el coste O(n2) de
los dos casos anteriores.
B) IMPLEMENTACIÓN POR ÁRBOLES PARCIALMENTE
ORDENADOS Y CASI COMPLETOS:
 Existe una representación que garantiza el coste logarítmico de las
operaciones modificadoras de las CP, manteniendo el coste constante
de la consultora:
- Se usa una variante de árbol conocido como árbol parcialmente
ordenado, que verifica que todo nodo es menor que sus hijos, si
tiene.
Página 32

ADA 19/20
- Además, interesa que el árbol sea casi completo para asegurar una
buena eficiencia espacial y temporal.
- En esta clase de árbol el elemento menor reside en la raíz y, por lo
tanto, la ejecución de menor es constante.
Dado un árbol parcialmente ordenado es necesario acceder rápidamente
a la raíz y al último elemento en un recorrido por niveles; a la raíz,
porque en ella reside el elemento menor (si se trata de una cola de prioridad
de mínimos) y al último, porque es el elemento afectado al insertar o borrar.
Árbol parcialmente ordenado + casi completo  Montículo

B.1) INSERCIÓN en un árbol parcialmente ordenado y casi completo
 Se inserta el nuevo elemento en la 1ª posición libre (en un recorrido por
niveles del árbol). Esta inserción no da como resultado la propiedad de
los árboles parcialmente ordenados, puesto que el elemento insertado
puede tener mayor prioridad (más pequeño) que su padre. Por lo que se
hace necesario un proceso de reestructuración del árbol.
 En el caso peor el número de intercambios es igual al número de niveles
del árbol
 Suponiendo en cada intercambio tiempo constante O(log n)
B.2) BORRADO en un árbol parcialmente ordenado y casi completo
 Si por ejemplo se elimina la raíz, el resultado no presenta una estructura
arborescente. Por lo que se hace necesario un proceso de
reestructuración del árbol.
 Para formar un nuevo árbol casi completo simplemente se mueve el
último elemento. En general, esta nueva raíz no es más pequeña que sus
hijos, por lo que se deben de realizar INTERCAMBIOS, hasta que se
cumpla la relación de orden o vuelva a ser hoja.
 Igual que la inserción, el coste del borrado es O (log n)
Página 33

ADA 19/20
BORRADO (dos fases):
1. Sustituir la raíz por el valor del nodo más a la derecha del último nivel.
2. Hundir dicho valor.
4 8
5
6 5 6 5 6 8
7 10 8 7 10 7 10
Montículos para la implementación de C.P.
 Un montículo (Heap) es un TAD similar al ABO, aunque difieren
fundamentalmente en dos características:
- El montículo está parcialmente ordenado.
- El montículo está siempre equilibrado y es casi completo.
 Propiedad del montículo: el valor de cada nodo interno es menor o
igual que los valores de sus hijos.
 Para insertar y borrar elementos: flotar y hundir nodos en el montículo
 La característica crucial de este TAD es que la propiedad del montículo
se puede restaurar de forma eficiente si se modifica el valor de un nodo.
Diremos que el valor modificado ha flotado hasta su nueva posición
dentro del montículo.
Página 34

ADA 19/20

  Ejemplo: en la figura de la izquierda se añade un elemento con valor 3.
Al flotar, queda como resultado el montículo de la derecha.
1
1
|     | 5   | 2   |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- |
2
3
6
|        | 10  11  | 9   |        |        |     |     |
| ------ | ------- | --- | ------ | ------ | --- | --- |
|        |         |     | 6      | 5  11  | 9   |     |
| 8  15  | 3       |     |        |        |     |     |
|        |         |     | 8  15  | 10     |     |     |

Montículo en un vector
Para implementar árboles binarios se pueden organizar los nodos del árbol
dentro  de  un  vector  sin  necesidad  de  mantener  encadenamientos.  En
ocasiones también pueden considerarse representaciones encadenadas.
Para un árbol binario en el que las inserciones se hacen siempre en la
posición  libre  más  a  la  izquierda  del  último  nivel,  es  especialmente
indicada esta implementación:

                  1  2   3   4   5   6    7    8     9  10 .
1
VECTOR: 1  3  2  6  5  11  9  8  15  10

| 3   | 2   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- |
padre            i   j        2i          2i+1   2j  2j+1
i/2, j/2                    hijoizqdo     hijodcho
| 6      | 5  11  | 9   |     |     |     |     |
| ------ | ------ | --- | --- | --- | --- | --- |
| 8  15  | 10     |     |     |     |     |     |

  Si la enumeración del índice del vector empieza en 1; el nodo de la
posición i-ésima tiene su padre en la posición i/2 y encuentra su hijo
izquierdo en la posición 2i y su hijo derecho en la posición 2i+1.
  Si la enumeración del índice del vector empieza en 0; el nodo de la
posición i-ésima tiene su padre en la posición (i-1)/2 y encuentra su hijo
izquierdo en la posición 2i+1 y su hijo derecho en la posición 2i+2.
|     |     |     |     |     |  Página 35  |     |
| --- | --- | --- | --- | --- | ----------- | --- |

ADA 19/20
 Aplicando estos cálculos es fácil comparar un nodo con su padre en las
operaciones de flotar o con sus hijos para el proceso de hundir.
 Comparando con otras alternativas para implementar colas de
prioridad con n elementos, el montículo resulta claramente ventajoso:
Insertar Menor (consulta) Borrar
lista desordenada O(1) O(n) O(n)
lista ordenada O(n) O(1) O(1)
montículo O(log n) O(1) O(log n)
NOTA: Hay que comprobar si la cola de prioridad es de mínimos o
máximos para ver cómo tiene que estar implementado el montículo (en la
raíz del árbol el elemento menor o el mayor, respectivamente)
Método de ordenación mediante montículos (Heapsort)
 Ordenación por el método del montículo, algoritmo de Williams (64) o
Heapsort: algoritmo de ordenación en memoria interna basado en las
propiedades de los montículos.
 La idea del mismo es muy sencilla: dado un vector de n elementos, en
una primera fase, se construye con ellos un montículo de mínimos. A
continuación, se extrae sucesivamente el mínimo del montículo hasta
dejar éste vacío, y los elementos extraídos del montículo se van
copiando en posiciones consecutivas del vector, quedando éste
finalmente ordenado.
 Esta versión necesita un espacio adicional (n) por la variable del tipo
cola de prioridad.
 Se puede razonar sobre su corrección (verificación) utilizando tan solo
las propiedades de las colas de prioridad.
Página 36

ADA 19/20
 Es posible mejorar el coste en tiempo y en espacio del algoritmo
heapsort si se trabaja directamente con la implementación del montículo
con un vector. El mismo vector que
 se va a ordenar sirve para este propósito, con lo que el consumo en
espacio adicional del algoritmo pasa a ser (1). Ello marca una
diferencia con respecto a otros algoritmos de ordenación interna de
eficiencia en tiempo O(n log n):
1) mergesort (ordenamiento por fusión) necesita un espacio adicional
en (n)
2) quicksort necesita un espacio, en promedio de orden log n y en el
caso peor (n), para la pila de activación de las llamadas recursivas.
 El algoritmo heapsort fue el primero desarrollado cuyo coste en el caso
peor está en O(n log n). Además, no necesita espacio adicional. Sin
embargo, su constante multiplicativa es ligeramente superior a la del
algoritmo quicksort.
 Ejemplo de ordenamiento heapsort mediante un montículo de mínimos:
3 8 4 | 1 5 2 6  3 8 | 2 1 5 4 6  3 | 1 2 8 5 4 6  1 3 2 8 5 4 6
Página 37

ADA 19/20
Problemas
1. ¿El vector de la figura representa un montículo?
5 1 2 8 6 10 3 9 4 7
0 1 2 3 4 5 6 7 8 9
2. ¿En el árbol binario completo de la figura, ¿las ramas de la raíz son
montículos? ¿y el árbol completo?
30
20 50
10 25 40 60
3. Considerar el montículo de la figura. Representar gráficamente el
montículo después de insertar 1 y a continuación eliminar el
elemento más prioritario.
Índice - Valor
3
0 - 33
1 - 4
4 5
2 - 5
3 - 6
6 7 11 9 4 - 7
5 - 11
8 15 10 6 - .9
7 – 8
8 – 15
9 – 10
Página 38

ADA 19/20
4. ¿Cuál es el contenido del montículo h, que inicialmente se encuentra
vacío, después del siguiente pseudocódigo que representa una
secuencia de operaciones?
h.InsertarMonticulo (7)
h.InsertarMonticulo (6)
h.InsertarMonticulo (4)
h.InsertarMonticulo (1)
h.InsertarMonticulo (9)
h.BorrarMonticulo (nodo)
h.InsertarMonticulo (2)
h.InsertarMonticulo (3)
h.BorrarMonticulo (nodo)
h.InsertarMonticulo (5)
5. ¿Cuál es el contenido del montículo que representa una cola
prioritaria, que inicialmente se encuentra vacía, después del siguiente
pseudocódigo que representa una secuencia de operaciones?
ColaP.InsertarCP (5)
ColaP.InsertarCP (2)
ColaP.InsertarCP (6)
ColaP.InsertarCP (3)
ColaP.InsertarCP (7)
ColaP.InsertarCP (4)
ColaP.BorrarCP (nodo)
ColaP.InsertarCP (9)
ColaP.InsertarCP (2)
ColaP.BorrarCP (nodo)
Junio 99, problema 2
Un montículo es un arbol binario completamente lleno, con la posible
excepción del último nivel, el cual se llena de izquierda a derecha, y en
el que para cada nodo p ocurre que el valor de p es menor que el valor de
sus dos hijos. Construir un algoritmo de complejidad lineal que, haciendo
uso de técnicas de POO, reciba un arbol binario y retorne un valor
booleano indicando si el árbol es o no un montículo.
Página 39

ADA 19/20
Junio 01, problema 2
Frecuentemente, cuando utilizamos conjuntos en el diseño de algoritmos, no
necesitamos operaciones tan potentes como la unión, intersección o diferencia. A
menudo, únicamente necesitamos mantener un conjunto de valores con inserciones y
eliminaciones periódicas, además de conocer si un elemento en particular está o no en el
conjunto. Como todos sabemos, este tipo de estructuras reciben el nombre de
DICCIONARIOS.
Además, sabemos que existen muchas alternativas distintas para representar Conjuntos
y, por consiguiente, diccionarios. Entre ellas, destacan el uso de un vector de booleanos,
listas enlazadas o incluso un árbol binario ordenado. Este ejercicio trata de una nueva
representación: el uso de "hashing abierto", el cuál se describe a continuación.
La idea esencial que subyace en el hashing abierto es que los (posiblemente infinitos)
miembros potenciales del conjunto se particionan en un número finito de clases
disjuntas. Si queremos tener N clases numeradas 0, 1, 2, …, n-1, se utiliza una función
hash h tal que a cada elemento x del tipo de datos de los miembros del conjunto, h(x) es
un entero entre 0 y n-1. Como podemos observar, la función h es una función
sobreyectiva. A x se le suele denominar clave y h(x) es el valor hash de x. Así, por
ejemplo, si el tipo de datos de los miembros del conjunto son los números naturales, ,
una función hash típica podría ser el módulo, donde x, h(x) = x mod n,
proporciona valores entre 0 y n-1. Como podemos observar, el valor de n es conocido a
priori.
Se pide:
a) Decide y justifica convenientemente cuál sería la estructura de datos que utilizarías
para representar diccionarios mediante funciones hash. Razona en términos de
eficiencia en tiempo y espacio.
b) Haciendo uso de clases estudiadas en la asignatura, proporciona la definición de la
clase Diccionario, e implementa las operaciones de pertenencia y borrado, de
acuerdo a la siguiente especificación.
 A, B Conjunto;  i,j  Elemento
Pertenece (Crear, i)  Falso
Pertenece (Insertar (A,i), j)  Si i=j  Cierto
si no 
Pertenece (A, j)
Borrar (Crear, i)  Crear
Borrar (Insertar (A,i), j)  Si i=j  Borrar (A, j)
si no 
Insertar (Borrar (A, j), i)
Utilizar una función hash genérica H para resolver el problema, donde
 x  Elemento, h(x)  {0..n-1}
Página 40

ADA 19/20
Febrero 05, problema 2
Se quieren construir un TAD Texto que permita almacenar (en memoria interna) y
gestionar todas las palabras que hay en un fichero de texto, junto con las frecuencias de
aparición.
(NOTA: Suponemos que el TAD necesario para ir obteniendo las palabras del fichero
ya está implementado.)
a) Al tener que ir actualizando la frecuencia de cada palabra a medida que se va
recorriendo el texto, ¿qué TAD conocido se ajusta mejor al problema? ¿Qué habría
que cambiar para este problema concreto? Explícalo.
b) ¿Cuáles serían las operaciones constructoras generadoras del TAD Texto? Explica
qué hacen y cuál es su sintaxis.
c) Especifica algebraicamente la operación está?(), que debe indicar si una palabra
determinada se encuentra o no en el texto.
Está? (Texto, Palabra)  Bool
d) Si deseamos implementar el TAD Texto, ¿cómo almacenarías las palabras para que
las búsquedas pudieran hacerse con un coste O(log n)?
e) ¿Cómo se almacenarían las palabras si es suficiente que el coste de las búsquedas
entre (log n) y O(n)?
f) Tomando como base el apartado anterior, implementar un algoritmo que muestre
todas las palabras en orden inverso, junto con su frecuencia en el texto, sin superar
el coste lineal.
g) ¿Cómo se almacenarían los datos si se desea mantener agrupadas las palabras según
la letra por la que empiezan y también con un coste O(log n) para la búsqueda?
¿Qué ventajas se obtienen al tener las palabras agrupadas según su inicial?
h) ¿En que cambiaría la implementación del apartado f si se trabajara con la estructura
del apartado g?
Página 41
