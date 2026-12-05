Análisis y diseño de algoritmos

Sesión 11

Contenidos que se trabajarán en la sesión

-  Esquemas algorítmicos
-  Backtracking

Implementa los siguientes problemas.
En cada uno de ellos debes decidir las estructuras de datos donde vendrán los datos de entrada y
las  soluciones. También debes relacionar la implementación realizada con los elementos básicos
del esquema empleado.
Tras  pensar  cómo  se  va  a  resolver  el  problema,  responde  de  forma  breve  a  las  preguntas
planteadas.

Problema 1 - Asignación de tareas

Una  empresa  tiene  N  trabajadores  y  N  tareas  distintas  que  deben  realizarse  simultáneamente.
Cada trabajador i tarda un tiempo T[i][j] horas en completar la tarea j.

Sabiendo que cada trabajador debe hacer exactamente una tarea y cada tarea debe ser realizada
por  un único trabajador, diseña un algoritmo que encuentre la asignación que minimice el tiempo
total invertido (la suma de los tiempos de todos los trabajadores).

Ejemplo 1:   Entrada

N = 3
T =

9  2  7
6  4  3
5  8  1

Salida: Tiempo mínimo = 9 horas

Trabajador 0 → tarea 1 (2h)
Trabajador 1 → tarea 0 (6h)
Trabajador 2 → tarea 2 (1h)

Ejemplo 2:   Entrada

N = 4
T =

8 4 7 3
5 2 3 9
6 7 4 8
9 5 6 2

Salida: Tiempo mínimo = 15 horas
Trabajador 0 → tarea 1 (4h)
Trabajador 1 → tarea 2 (3h)
Trabajador 2 → tarea 0 (6h)
Trabajador 3 → tarea 3 (2h)

Pregunta 1: ¿Qué esquema algorítmico vas a usar para solucionar este problema? ¿Por qué?

Pregunta  2:  Si  se  usa  un  vector  unidimensional  solucion[N]  para  devolver  la  solución,  ¿qué
representan los índices del vector y qué representan los valores almacenados en cada posición?

Pregunta 3: Al usar el vector de la pregunta anterior para devolver la solución, ¿qué restricción del
enunciado  queda  garantizada  automáticamente  por  la  estructura  de  datos  sin  necesidad  de
comprobarla?

Pregunta  4:  Para  comprobar  si  una  tarea  h  ya  ha  sido  asignada  a  un  trabajador  anterior,  ¿qué
estructura  auxiliar  se  puede  utilizar  para  que  esa  comprobación  tenga  coste  O(1)  en  lugar  de
recorrer  el  vector  solución?  ¿Qué  deberíamos  hacer  en  ese  caso  para  AnotarOpción  y
CancelarAnotación?

Pregunta  5:  ¿A  qué  valor  se  debe  iniciar  mejorTiempo  antes  de  lanzar  la  primera  llamada
recursiva para garantizar que cualquier primera solución válida la mejore?

Pregunta  6:  ¿Cuál  es  el  tamaño  del  espacio  de  soluciones  factibles  de  este  problema  para  N
trabajadores y N tareas?

Pregunta  7:  ¿Cómo  cambiaría  la  función  aceptable  si  cada  trabajador  pudiera  realizar  como
máximo 2 tareas (habiendo M tareas, M > N).

Problema 2 - Números sin dígitos consecutivos repetidos y divisibles por K

Dados  dos  enteros,  N  y  K,  genera  todos  los  números  naturales  de  N  cifras  (sin  ceros  a  la
izquierda) que cumplan dos condiciones: no tener dos dígitos iguales seguidos y ser múltiplos de
K.

Ejemplo 1:
Entrada: N = 2, K = 15
Ejemplo 2:   Entrada: N = 2, K = 11
dos cifras tienen las dos cifras repetidas)
Ejemplo 3:
de 125 pero tiene 2 ceros seguidos)

Entrada: N = 3, K = 125

Salida: 15, 30, 45, 60, 75, 90
Salida:  no hay solución (Todos los múltiplos de 11 de

Salida:  125, 250, 375, 625, 750, 875 (500 es múltiplo

Pregunta  1:  ¿Qué  variante  del  esquema  de  backtracking  vas  a  usar  para  solucionar  este
problema? ¿Por qué?

Pregunta  2:  ¿Qué  representa  la  etapa  en  tu  implementación?  ¿Cuántas  etapas  tiene  una
solución?

Pregunta  3:  ¿Qué  condición  debe  cumplir  un dígito d para ser aceptable en la posición indicada
por etapa?

Pregunta 4: ¿En qué parte del esquema se debe aplicar la condición de divisibilidad por k?

Pregunta 5: En lugar de reconstruir el entero completo recorriendo el vector solución al tener una
solución  completa,  ¿cómo  se  podría  mantener  y  pasar  como  parámetro  el  valor  numérico
acumulado hasta la etapa actual?

Pregunta 6: ¿Qué modificación habría que hacer en el esquema si el enunciado pidiera encontrar
el menor número de N cifras que cumpla ambas condiciones?

Problema 3 - Problema del cambio óptimo

Disponemos  de  monedas  de  N  valores  distintos  M  =  {m1,  m2,  .  .  .  mN} (en cantidad ilimitada de
cada tipo) y queremos devolver un importe exacto C.

Sabemos  que  el  sistema  de  monedas  utilizado  no  permite  seguir  una  estrategia  voraz  para
resolver el problema.

Diseña  un  algoritmo  que  encuentre  la  combinación  que  utilice  el  menor  número  posible  de
monedas para sumar exactamente C (o que indique si no es posible dar el cambio exacto).

Ejemplo 1:

Entrada: M = {1, 3, 4}
Salida: Mínimo de monedas: 2

Importe  C = 6

[3, 3]

Ejemplo 2:

Entrada: M = {4, 6, 10}
Salida: no hay solución

Importe C = 15

Ejemplo 3:

Entrada: M = {1, 5, 12, 25}
Salida: Mínimo de monedas: 4

Importe C = 16

[5, 5, 5, 1]

Pregunta  1:  ¿Qué  variante  del  esquema  de  backtracking  vas  a  usar  para  solucionar  este
problema? ¿Por qué?

Pregunta  2:  Este  problema  admite  dos  formas  distintas  de  definir  qué  es  una  etapa:  elegir  la
moneda i-ésima de la secuencia de pago, o decidir cuántas monedas usar de cada tipo. ¿Cuál de
los dos enfoques tiene una profundidad máxima del árbol de búsqueda acotada por N (el número
de  tipos  de  moneda)?  ¿Cuáles  serían las opciones según la definición que se haya elegido? ¿Y
cómo se detectaría que la solución ya es completa en cada caso?

Pregunta 3: Si se decide ir eligiendo una moneda en cada etapa, ¿cómo se pueden restringir las
opciones para evitar generar combinaciones idénticas en distinto orden?

Pregunta 4: ¿Qué condición debe cumplir una solución parcial para ser factible?

Pregunta  5:  ¿En qué orden nos interesaría que nos dieran el vector de monedas disponibles M?
¿En orden ascendente por valor, descendente o incluso sin ordenar?

Pregunta  6:  Si  en  el  enunciado  se  indicara  que,  de  cada  tipo  de  moneda  solo disponemos una
cantidad determinada, ¿en qué parte del esquema habría que introducir esta restricción?

Problema 4 - Palabras encadenadas

𝑁

Dada  una  lista  de
  palabras  distintas  (en  minúsculas  y  sin  tildes),  escribe  un  algoritmo  que
determine  si  es  posible  ordenarlas  todas  formando una cadena en la que cada palabra empiece
por  la  misma  letra  con  la  que  termina  la  palabra  anterior.  En  caso afirmativo, el programa debe
mostrar una secuencia válida; en caso contrario, indicará que no es posible.

Ejemplo 1:

Entrada: N = 4
Salida: hay solución: "perro" → "oso" → "oveja" → "arbol"

["oso", "arbol", "perro", "oveja"]

Ejemplo 2:

Entrada: N = 4
Salida: no hay solución

["casa", "arbol", "luna", "sol"]

Ejemplo 3:   Entrada: N = 5

["arbol", "silla", "nube", "leon", "elefante"]

Salida: hay solución:  "silla" -> "arbol" -> "leon" -> "nube" -> "elefante"

Pregunta  1:  ¿Qué  variante  del  esquema  de  backtracking  vas  a  usar  para  solucionar  este
problema? ¿Por qué?

Pregunta  2:  ¿Cómo debe venir la entrada de este problema? ¿Cómo será la estructura de datos
para almacenar la solución?

Pregunta 3: ¿Qué se hace en una etapa? ¿Cuáles son las opciones?

Pregunta  4:  ¿Qué  debe  cumplir  una  palabra  para  que  su  inclusión  en  la  solución  parcial  sea
aceptable?

Pregunta 5: ¿Cómo se sabe que se ha encontrado una solución completa?

Pregunta 6: ¿Qué comprobación habría que añadir si pidiéramos que la última palabra también se
encadene con la primera?

Pregunta 7: ¿Con qué problema clásico de teoría de grafos se corresponde este problema?


