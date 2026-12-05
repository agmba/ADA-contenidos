Análisis y diseño de algoritmos

Sesión 10

Contenidos que se trabajarán en la sesión

-  Esquemas algorítmicos
-  Backtracking

Test 1

¿Cuál  es  la  diferencia  fundamental  entre  un  algoritmo  de  fuerza  bruta  y  el  esquema  de
Backtracking (vuelta atrás)?

a)  Fuerza  Bruta  utiliza  recursividad  y  Backtracking  utiliza  únicamente  bucles  iterativos

anidados.

b)  Backtracking  garantiza  siempre  un  tiempo  de  ejecución  polinomial,  mientras  que  Fuerza

Bruta es exponencial.

c)  Fuerza  Bruta  encuentra  todas  las  soluciones  posibles,  mientras  que  Backtracking  solo

puede encontrar la primera solución.

d)  Backtracking evalúa si las soluciones parciales de cada etapa son aceptables, descartando

ramas completas del árbol de búsqueda sin llegar a las hojas si no son factibles.

Test 2

Respecto  a  la  forma  en  que  el  esquema  general  de  Vuelta  Atrás explora el árbol de decisiones
para generar las soluciones:

a)  Selecciona siempre la rama más prometedora mediante una función heurística y nunca

vuelve atrás.

b)  Realiza un recorrido en anchura (por niveles), generando todas las soluciones parciales de

tamaño   antes de pasar a tamaño

𝑘

𝑘 + 1

.

c)  Realiza un recorrido en profundidad (DFS), avanzando por una rama hasta completar una

solución o encontrar una solución parcial no aceptable.

d)  Divide el problema en subproblemas independientes cuya solución se almacena en una

tabla.

Test 3

En  el  esquema  general  de  Vuelta  Atrás,  ¿cuál  es  el  propósito  de
CancelarAnotación tras la llamada recursiva VueltaAtrás(etapa_siguiente)?

la

instrucción

a)  Reiniciar el contador de etapas a cero para comenzar una nueva búsqueda desde la raíz.
b)  Eliminar la solución completa que se acaba de generar para liberar memoria.
c)  Detener  la  ejecución  del  algoritmo  una  vez  que  se  ha  encontrado  la  primera  solución

válida.

d)  Deshacer  los  cambios  realizados  en  las  estructuras  auxiliares  para  dejar  el  estado

preparado para probar la siguiente opción.

Test 4

En  el  problema  de  generar  todos  los  números  de  8  cifras  formados  únicamente  por  los  dígitos
{0, 1, 2}

:

a)  Hay 8 etapas y 3 opciones por etapa.
b)  Hay 3 etapas y 8 opciones por etapa.
c)  Las etapas corresponden a los dígitos

{0, 1, 2}

 y las opciones a las posiciones del vector.

d)  Hay

8
 etapas y 1 opción por etapa.
3

Test 5

¿Cuál  es  la  complejidad  temporal  en  el  peor  caso  de  un  algoritmo  basado  en  el  esquema  de
Backtracking?

a)  Lineal,
Θ(𝑛)
b)  Logarítmica,

, ya que solo recorre un vector de tamaño
𝑂(log 𝑛)

, debido a la poda de ramas no aceptables.

𝑛

.

c)  Polinomial,
d)  Exponencial, ya que en el peor caso puede explorar todo el árbol de búsqueda.

2
, equivalente a dos bucles anidados.
)
𝑂(𝑛

Problema 1 - Permutaciones de N elementos

Descarga el fichero permutaciones.cpp del aula virtual. Contiene la implementación del problema
de mostrar las permutaciones de los números de 1 a N (1<=N<=10) aplicando un esquema de
fuerza bruta y otro de backtracking.

Se han añadido instrucciones para ir mostrando y contando las opciones que se van probando.

●  Analiza la ejecución y compara el número de opciones que se prueban en cada esquema.
●  Puedes ejecutarlo con distintos números de cifras.
●  Puedes añadir instrucciones para mostrar las soluciones parciales.

Problema 2 - Anillo

Un anillo se compone de n círculos (siendo n un número par) como se puede ver en la figura siguiente.

Escribe un módulo tal que, dado un número n par, escriba todas las asignaciones posibles de los números
naturales  1,  2,  …  n  a  los  círculos  (sin  repetirlos)  de  forma  que  la  suma  de  los  números  en dos círculos
adyacentes sea un número primo.

Nota: el número del primer círculo (el situado más al norte) siempre debe ser el 1 (para no dar soluciones
idénticas rotadas).

Ejemplo:

Si n es 6:                     1 4 3 2 5 6

o 1 6 5 2 3 4

Si n es 8:                     1 2 3 8 5 6 7 4  o 1 2 5 8 3 4 7 6 o 1 4 7 6 5 8 3 2 o 1 6 7 4 3 8 5 2

a)    Indica qué esquema es el más adecuado para resolver este problema. Explica cómo se relacionan

las partes del esquema con el algoritmo que vas a desarrollar.

b)   Implementa el algoritmo que resuelva este problema utilizando el esquema indicado en el apartado

anterior.

Problema 3 - Sumas

Diseñar  un  algoritmo  que,  dado  un  número  entero  positivo  n,  escriba  todas  las  secuencias
estrictamente crecientes de naturales  que sumen n.
Por ejemplo, si n es 6, el programa debe escribir:

1+2+3
1+5
2+4
6

(La secuencia 3+3 no es estrictamente creciente.)

Indicar  razonadamente  qué  esquema  es  el  más  adecuado  para  resolver  este  problema.

a)
Desarrollar en pseudocódigo el esquema general para ese tipo de problemas.

b)
Implementa un algoritmo que resuelva este problema utilizando el esquema indicado en el
apartado  anterior.  Indica  explícitamente qué hace cada una de las funciones que hayas indicado
en el esquema general anterior.

VPL 1: Generador de subconjuntos

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Objetivo:  Generar  todos  los  subconjuntos  posibles  de  un  conjunto  de  enteros  no
repetidos.

Dado un conjunto de números enteros únicos, tu tarea es generar todos los subconjuntos
posibles sin repetir.

En la primera línea se leerá el número de valores n. En la siguiente línea se leerán los n
valores.

Entrada:
3
1 2 3
Salida:
1
1 2
1 2 3
1 3
2
2 3

3

Restricciones:

●  1 ≤ n ≤ 10
●  -10 ≤ numeros[i] ≤ 10

VPL 2: Generador de combinaciones

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Objetivo: Generar todas las combinaciones posibles de k números elegidos del rango [1,
n].

Dados  dos  enteros  n  y  k,  devuelve  todas  las  combinaciones  posibles  de  k  números
distintos del rango [1, n].

Entrada:

4 2

Salida:

1 2

1 3

1 4

2 3

2 4

3 4

Restricciones:

1 ≤ n ≤ 20

1 ≤ k ≤ n


