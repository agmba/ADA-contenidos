Tema 6. Esquema de vuelta
atrás (backtracking)
Curso 26/27
Clase 5 y 6 - Problemas

Esquema de Backtracking o Vuelta atrás
(todas las soluciones)
Módulo VueltaAtrás (etapa)
inicio
IniciarOpciones
repetir
SeleccionarNuevaOpción
si Aceptable entonces
AnotarOpción
si SoluciónCompleta entonces
usar Solución
si no
VueltaAtrás (etapa_siguiente)
CancelarAnotación
finsi
finsi
hasta ÚltimaOpción
fin

Esquema de Backtracking o Vuelta atrás
(mejor solución)
Módulo VueltaAtrás (etapa)
inicio
IniciarOpciones
repetir
SeleccionarNuevaOpción
si Aceptable entonces
AnotarOpción
si SoluciónCompleta entonces
si Solución es mejor que MejorSol entonces
MejorSolución <- Solución
finsi
si no
VueltaAtrás (etapa_siguiente)
CancelarAnotación
finsi
finsi
hasta ÚltimaOpción
fin

Esquema de Backtracking o Vuelta atrás (una
solución)
Función VueltaAtrás (etapa): bool
Inicio
éxito <- falso
IniciarOpciones
repetir
SeleccionarNuevaOpción
si Aceptable entonces
AnotarOpción
si SoluciónCompleta entonces
éxito <- verdadero
si no
éxito <- VueltaAtrás (etapa_siguiente)
si NO éxito entonces
CancelarAnotación
finsi
finsi
finsi
hasta éxito o ÚltimaOpción
retorna éxito
fin

Esquema de Backtracking
• ¿Es adecuado un esquema de backtracking?
• ¿Tipo de backtracking? (una solución, todas, la mejor)
• Solución à Etapa à ¿Cómo es el espacio de soluciones?
• Estructuras de datos
• Etapa à ¿Opciones?
• ¿Aceptable?
• ¿Solución completa?
• Anotar/cancelar

Esquema de Backtracking
En todos los problemas:
• Indica, razonadamente, qué esquema es el más adecuado
para resolver este problema.
• Desarrolla un algoritmo que resuelva este problema
utilizando el esquema indicado en el apartado anterior.
• Indica explícitamente cómo se almacenarán los datos y los
resultados del programa, qué hace cada una de las funciones
del esquema anterior y de qué forma se implementan.

Las alforjas del campesino
Un campesino, con su burro, se dedica a transportar los productos de
su huerta, de mercado en mercado, y así los vende directamente al
| consumidor, |     | sin necesidad |     | de intermediarios. |     |     |     |     |
| ----------- | --- | ------------- | --- | ------------------ | --- | --- | --- | --- |
Previamente en su casa envasa los productos en paquetes pequeños y
| los lleva | ya  | etiquetados | con | el peso. |     |     |     |     |
| --------- | --- | ----------- | --- | -------- | --- | --- | --- | --- |
Por las mañanas, al cargar las alforjas del burro siempre tiene la
preocupación de equilibrar el peso dentro de las dos partes de las
| alforjas | del         | burro. |     |           |     |          |             |     |
| -------- | ----------- | ------ | --- | --------- | --- | -------- | ----------- | --- |
| Debes    | desarrollar |        | un  | algoritmo | que | resuelva | el problema | del |
campesino: dados los pesos de los paquetes, necesitamos decidir si
pueden ser agrupados en dos partes de forma que el peso en cada lado
| de las | alforjas | sea el | mismo. |     |     |     |     |     |
| ------ | -------- | ------ | ------ | --- | --- | --- | --- | --- |

Las alforjas del campesino
Etapa:
- se decide si el paquete i-ésimo va a una alforja o a la otra à Opciones: 0 / 1
- Versión 1: todas las opciones son aceptables; al final, se comprueba si
| los pesos | son | iguales |     |     |     |
| --------- | --- | ------- | --- | --- | --- |
- Versión 2: se incluye aceptable: no se sobrepasa el máximo de una
| alforja | (mitad | de los | pesos) |     |     |
| ------- | ------ | ------ | ------ | --- | --- |
- se elige un paquete para una alforja (en la otra estarán los restantes) à
| Opciones: | los paquetes |            | que no    | se han | elegido |
| --------- | ------------ | ---------- | --------- | ------ | ------- |
| - Cuidado | con las      | soluciones | repetidas |        |         |

K-consecutiva
Diremos que una permutación de los números de 1 a N es k-consecutiva si tiene k
pares de valores consecutivos.
Por ejemplo, si N vale 5:
1 2 3 4 5 es 4-consecutiva (el máximo valor posible cuando N es 5)
1 3 5 2 4 es 0-consecutiva
1 5 4 2 3 es 1-consecutiva
2 1 3 4 5 es 2-consecutiva
Necesitamos un programa que, dados N y K enteros (K>0, 0>=K<N), escriba todas
las permutaciones K-consecutivas de los números de 1 a N.
Por ejemplo: Si N = 3 y K=1, se debería escribir:
2 3 1
3 1 2

Peones
En 1906, en el Tribune londinense, un famoso columnista inglés
propuso el siguiente problema:
Colocar 16 peones en un tablero de ajedrez de forma que no se
encuentren 3 alineados en ninguna dirección. Por alineados se
entiende cualquier recta, ya sean filas, columnas o diagonales.
Escribir un programa que calcule todas las combinaciones posibles.

Una actividad en clase
En una actividad que deberemos realizar en clase en el próximo curso
tenemos que distribuir a los m estudiantes de la clase en equipos de 3
| personas | o menos. |     |     |     |     |
| -------- | -------- | --- | --- | --- | --- |
Cada estudiante tiene una cierta afinidad con cada uno de los otros
compañeros de clase, y esto queda reflejado en una matriz A de
dimensiones (m x m), y no necesariamente simétrica. A[i,j] indica la
| afinidad | de la | persona | i hacia | la persona | j.  |
| -------- | ----- | ------- | ------- | ---------- | --- |
Para que la actividad se desarrolle con éxito es muy importante formar
los equipos de manera que se maximice la suma de afinidades entre los
miembros de los equipos formados. Debes diseñar un algoritmo que
nos permita encontrar la mejor forma de hacer grupos de 3 o menos
| con toda | la clase. |     |     |     |     |
| -------- | --------- | --- | --- | --- | --- |
