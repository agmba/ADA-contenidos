Análisis y diseño de algoritmos

Sesión 12

Contenidos que se trabajarán en la sesión

-  Esquemas algorítmicos
-  Ramificación y poda (Branch and bound)
-  Programación dinámica

Test 1

En  un  problema  de  minimización  resuelto  mediante  Ramificación  y  Poda  (Branch & Bound) con
cola de prioridad, ¿cuándo podemos podar un nodo vivo X sin expandir sus hijos?
a) Cuando su cota pesimista es mayor que su cota optimista (Cpes(X) > Copt(X)).
b)  Cuando  su  cota  optimista  es  mayor  o  igual que el mejor coste real de una solución completa
conocida hasta el momento (Copt(X) ≥ MejorCoste).
c)  Cuando  su  cota  optimista  es  estrictamente  menor  que  el  mejor  coste  real  conocido  hasta  el
momento (Copt(X) < MejorCoste).
d) Cuando el nodo tiene más de dos hijos factibles en el árbol de búsqueda.

Test 2

¿Cuál es la diferencia fundamental en la exploración del árbol de soluciones entre Backtracking y
Branch & Bound con cola de prioridad?
a)  Backtracking  solo  sirve  para  problemas  de  decisión  y  Branch  &  Bound  solo  sirve  para
problemas en los que se cuentan soluciones.
b)  Backtracking  siempre  recorre  el  árbol  en  anchura  (FIFO),  mientras  que  Branch  &  Bound  lo
recorre siempre en profundidad (LIFO).
c)  Backtracking  realiza  un  recorrido  en  profundidad  generando  un  hijo  cada  vez,  mientras  que
Branch  &  Bound  expande  todos  los  hijos  del  nodo  en  curso  y  selecciona  el  nodo  vivo  más
prometedor según una estimación.
d) En Branch & Bound nunca se poda ninguna rama hasta haber alcanzado al menos una solución
completa en el nivel hoja.

Test 3

En el problema de asignación de tareas (N trabajadores, N tareas, para minimizar el tiempo total)
mediante Ramificación y Poda, definimos la cota optimista Copt(X) como el tiempo acumulado en X
más la suma del mínimo de cada fila restante. ¿Por qué esta cota puede ser estrictamente menor
que el coste real de cualquier solución alcanzable desde X?
a)  Porque  puede  asignar  a dos trabajadores distintos una misma tarea si ambos tienen su coste
mínimo en dicha columna.
b) Porque la cota optimista siempre ignora el tiempo acumulado de las decisiones ya tomadas en
niveles anteriores.
c) Porque calcula el máximo de cada fila en lugar del mínimo.
d) Porque en problemas de minimización la cota optimista debe ser siempre un límite superior del
coste real.

Test 4

¿Qué  ocurre  en  el  esquema  de  Ramificación  y  Poda si gestionamos el conjunto de nodos vivos
mediante una estructura LIFO (pila) en lugar de una cola de prioridad?
a) El algoritmo deja de ser exacto y devuelve siempre una solución aproximada.
b) Se realiza una exploración en profundidad equivalente al Backtracking, obteniendo rápidamente
una primera solución completa pero perdiendo la guía hacia los nodos más prometedores.
c) Se realiza una exploración en anchura nivel a nivel, ideal cuando las soluciones óptimas están
muy profundas.
d) No es necesario comprobar si los nodos hijos son factibles antes de apilarlos.

Test 5

¿Cuál es la condición indispensable para poder aplicar el esquema de Programación Dinámica a
un problema de optimización?
a) Que los subproblemas en los que se divide sean completamente independientes entre sí, como
en Divide y Vencerás.
b)  Que  el  problema  pueda  resolverse  siempre  en  tiempo  lineal  O(n)  utilizando  únicamente  dos
variables auxiliares.
c) Que se cumpla el principio de optimalidad de Bellman: en toda secuencia de decisiones óptima,
cualquier subsecuencia debe ser también óptima.
d) Que el espacio de soluciones se explore de forma descendente mediante una cola de prioridad.

Test 6

En el problema de subir una escalera de N peldaños dando saltos de 1, 2 o 3 peldaños, ¿por qué
se inicializa formas[0] = 1 y qué relación de recurrencia se aplica para i ≥ 3?
a)  Porque  desde  el  suelo  hay  1  forma  de  no  moverse,  y  formas[i]  =  formas[i-1]  +  formas[i-2]  +
formas[i-3].
b)  Porque  el  primer  peldaño  cuesta  1  paso,  y  formas[i]  =  1  +  min(formas[i-1],  formas[i-2],
formas[i-3]).
c) Porque hay 1 salto máximo posible, y formas[i] = formas[i-1] * formas[i-2] * formas[i-3].
d) En realidad debe inicializarse formas[0] = 0, ya que subir 0 peldaños no requiere ningún salto.

Test 7

Disponemos  del  sistema  monetario  M  =  \{1,  3,  4\}  y  queremos  devolver  el importe C = 6 con el
mínimo  número  de  monedas.  ¿Qué  valor  almacenará  minMonedas[6]  al  aplicar  Programación
Dinámica?
a) Almacenará 3, porque la solución óptima es 4 + 1 + 1.
b)  Almacenará  2,  porque  evalúa  todas  las  últimas  monedas  posibles  y  encuentra  1  +
minMonedas[6 - 3] = 1 + 1 = 2 (correspondiente a 3 + 3).
c) Almacenará 4, porque existen 4 combinaciones distintas de monedas que suman 6.
d) Almacenará +INFINITO, porque el sistema monetario no es canónico.

Test 8

En  los  algoritmos de Warshall y Floyd (ambos ejemplos de Programación Dinámica sobre grafos
de n vértices), ¿qué representa el bucle externo para k de 1 a n?
a) El número máximo de aristas permitidas en el camino entre i y j.
b) El índice del vértice de origen desde el que se lanzan las búsquedas en anchura.
c) La ampliación progresiva del conjunto {1 … k} de vértices intermedios permitidos para conectar
cualquier par de vértices (i, j).
d) La cota optimista máxima aceptada antes de podar una arista del grafo.

Implementa los siguientes problemas.
En cada uno de ellos debes decidir las estructuras de datos donde vendrán los datos de entrada y
las  soluciones.  También  debes  relacionar  la  implementación  que  vas a hacer con los elementos
básicos del esquema empleado.
Tras  pensar  cómo  se  va  a  resolver  el  problema,  responde  de  forma  breve  a  las  preguntas
planteadas y valora si debes modificar alguna parte de tu implementación.

Problema 1 - Festival de música

 bandas. Para cada banda   conoces su hora
Vas a un festival de música de un día donde actúan
de  inicio  inicio[i],  su  hora  de  fin  fin[i]  y  cuánto  te  apetece  verla  (puntos[i]). Como los escenarios
están  lejos,  no  puedes  ver  dos  bandas  cuyos  horarios  se  solapen  (si  una termina a las 18:00 y
otra empieza a las 18:00, sí puedes llegar).

𝑁

𝑖

Ejemplo:
Datos de entrada (N = 7 conciertos, ordenados por hora de inicio)

ID

Grupo

Inicio (inicio[i])

Fin (fin[i])

Satisfacción (puntos[i])

0

1

2

3

4

5

6

Grupo A

Grupo B

16

16

Grupo C

17

Grupo D

19

Grupo E

20

Grupo F

21

Grupo G

22

18

19

21

20

22

23

24

40

50

90

35

45

30

25

La  solución  óptima  es:  Asistir  a  grupo  B  (16-19,  50  pts)  +  grupo  D  (19-20,  35  pts)  +  grupo  E
(20-22, 45 pts) + grupo G (22-24, 25 pts) = 155 puntos.

Pregunta 1
Prueba a resolver el ejemplo anterior siguiendo dos criterios voraces habituales: (a) elegir siempre
el concierto disponible que dé más puntos, (b) elegir siempre el que dure menos y (c) elegir el que
acabe antes. ¿Alguno de los tres consigue los 155 puntos de la solución óptima?

Pregunta 2
Si  representas  las  decisiones  como  un  árbol  donde  en  cada  etapa  decides  si asistes o no a un
concierto,  ¿en qué orden te conviene tener los conciertos antes de empezar a explorar para que
comprobar si un nuevo concierto es compatible sea inmediato?

Pregunta 3
Imagina un festival con N = 40 conciertos. Si exploras el árbol en profundidad (probando siempre
primero "asistir"), ¿cuántas hojas podrías llegar a visitar en el peor caso? ¿Cómo podrías saber a
mitad  de  camino  —sin  llegar  al  final  del  día—  que  una  rama  ya  nunca  podrá  superar  la  mejor
puntuación que tienes guardada hasta el momento?

Problema 2 - Triángulo de números

Dado  un  triángulo  de  N  filas  de  números  enteros  positivos  (donde  la  fila  i  tiene i + 1 números),
encuentra el camino de suma máxima desde la cima (0, 0) hasta cualquier casilla de la última fila
N - 1. En cada paso, desde la posición (i, j) solo puedes bajar a la casilla directamente debajo (i +
1, j) o a su vecina derecha (i + 1, j + 1).

Puedes verlo como un triángulo o ajustando los valores a la izquierda:

         2
       3 4
     6 5 7
  20 1 2 3   --> Camino óptimo: 2 + 3 + 6 + 20 = 31

  2
  3  4
  6  5  7
20  1  2  3

Pregunta 1
En el triángulo de ejemplo de 4 filas, aplica la estrategia voraz de empezar en la cima (0, 0)y bajar
en  cada  paso  hacia  el  mayor de los dos números disponibles debajo. ¿Qué camino y qué suma
obtienes? ¿Coincide con la suma máxima posible (31)?

Pregunta 2
Si intentas resolver el problema probando todos los caminos posibles desde la cima hasta la base
mediante recursividad, ¿cuántos caminos distintos existen en un triángulo de N filas?

Pregunta 3
Tienes dos formas de plantear una tabla sumaMaxima[i][j]:

-  Enfoque  A  (de  arriba hacia abajo): sumaMaxima[i][j] = suma máxima para llegar desde la

cima (0,0) hasta (i, j).

-  Enfoque B (de abajo hacia arriba): sumaMaxima[i][j] = suma máxima para bajar desde (i, j)

hasta la última fila N-1.

Compara ambos: ¿en cuál de los dos necesitas controlar casos borde especiales en los laterales
izquierdo  (j  =  0)  y  derecho  (j  =  i)  del  triángulo,  y  en  cuál  sabes  directamente  dónde  está  la
respuesta final sin tener que buscar el máximo de toda una fila?

Pregunta 4
Siguiendo  el  recorrido  de  abajo  hacia  arriba,  ¿con  qué  valores  inicializas  la  última  fila
sumaMaxima[N - 1][j] y qué fórmula rellena cualquier casilla sumaMaxima[i][j] de una fila superior?

VPL 1: Ladrón de casas

Resuelve  el  siguiente  problema  en  C/C++  en  el  VPL  que  encontrarás  en  el  aula  virtual,
dentro de esta sesión.

Objetivo:  Calcular  la  máxima cantidad de dinero que un ladrón puede robar sin robar dos casas
adyacentes.

Eres  un  ladrón  profesional  planeando  robar  casas  a  lo  largo  de  una  calle. Cada casa tiene una
cierta  cantidad  de dinero. No puedes robar dos casas adyacentes, pues el sistema de seguridad
las conectaría y se activaría una alarma.

Pista:  Sea  max[i]  la  máxima  cantidad  que  puedes  robar  hasta  la  casa  i.  Para  la  casa  i  decide
entre  no  robarla  (y  tendrá el valor que hay en max[i-1]) o robarla (y tendrá el valor de dinero[i] +
max[i-2]) y elige el máximo.

Como  entrada  se  lee  un  entero  positivo  n  que  indica  cuántas  casas  hay,  y  a  continuación  se
leerán las n cantidades de dinero que hay en cada casa.

Entrada:
5
2 7 9 3 1

Salida:
12

Restricciones:
1 ≤ n ≤ 100
0 ≤ dinero[i] ≤ 400


