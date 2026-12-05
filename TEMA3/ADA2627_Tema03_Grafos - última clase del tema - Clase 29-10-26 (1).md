ADA 26/27

Tema 3 – Grafos

Árbol genealógico
Te proponemos que intentes recomponer tu genealogía, aplicando los conocimientos adquiridos en la asignatura.

Solo te interesa conocer el nombre de tus ascendientes directos (padre, madre, abuelos, abuelas, bisabuelos, etc.),
no  otro  tipo  de  relaciones  (matrimonios,  hermanos,  primos,  suegras,  etc.).  Claro,  toda  esta  información  debes
almacenarla en una estructura de datos que te permita, por ejemplo, mostrar todos tus ascendientes, buscar uno
determinado, buscar el abuelo de tu bisabuela, etc.

En principio, piensas hacerlo sólo para ti, pero como ves que el asunto le interesa a otros familiares, estudias la
posibilidad de utilizar una estructura más general, donde puedas englobar las genealogías de tus familiares y amigos
(y así podríais saber si tenéis algún tatarabuelo común).

Algunas consideraciones para seleccionar la estructura adecuada:
-  Las operaciones normales se basan en la obtención o búsquedas de ascendientes, no de descendientes.
-  No hay que conocer a todos los ascendientes necesariamente. Por ejemplo, por la rama paterna podemos tener

sólo información de nuestros abuelos, pero por la materna podemos conocer hasta 5 generaciones atrás.

-  Puede darse el caso de que una determinada persona sea ascendiente tuyo por dos motivos. Por ejemplo, si tus
padres fueran primos, tus abuelos serían hermanos, y por tanto, tendrías bisabuelos comunes por parte materna
y  paterna.  Es  decir,  tus  padres  tienen  un  ascendiente  común.  A  este  tipo  de  ascendientes  los  llamaremos
"biascendientes", ya que podemos llegar a ellos por dos (o más) ramas familiares distintas.

1.  Caracteriza los TAD que emplearías, según los dos siguientes casos:

a)  Genealogía de una sola persona, suponiendo que no hay posibilidad de "biascendientes".
b)  Genealogía que nos permita trabajar con más de una persona, con "biascendientes".

2.  Para el caso b, escribir un procedimiento (empleando técnicas de POO) que, dado el nombre de una persona p,

diga si p tiene, entre los antepasados conocidos, algún "biascendiente".

El parque
El ayuntamiento va a convertir un terreno que tiene disponible en un parque público. En ese parque casi todo van a
ser zonas verdes, con árboles y plantas que no se podrán pisar, y unos caminos que unirán los distintos puntos de
interés que tiene el parque (el estanque, el merendero, las fuentes, etc.)

a)  Elegir,  caracterizar  y  justificar  la  estructura  de  datos  más  apropiada  para  modelar  los  puntos  de  interés  y  los
caminos del parque.

b) Como en verano hace demasiado calor, han decidido poner toldos en los caminos del parque para que la gente
pueda pasear a la sombra. Sin embargo, como no hay presupuesto suficiente para poner toldos en todos los caminos,
han decidido poner el número mínimo de metros de toldos que permitan pasear a la sombra y llegar a todos los
puntos de interés del parque, aunque no sea por el camino más corto.
Explica cómo se puede resolver este problema.

c) La concejalía de Deportes quiere señalizar el parque para convertirlo en un circuito urbano para los corredores
aficionados de la ciudad. Quiere saber si es posible, empezando por un determinado punto de interés, ir pasando
por todos los puntos de interés, sin repetir ninguno, y volviendo al punto inicial.
Explica cómo se puede resolver este problema.

d) El personal de servicio del parque está en continuo movimiento de un punto de interés al otro del parque y les
interesa ir lo más rápido posible de un sitio a otro. Quieren conocer cuál es la distancia entre dos puntos cualesquiera
del parque y por dónde tienen que ir.
Explica cómo se puede resolver este problema.

Clases de equivalencia
Queremos definir una estructura adecuada para almacenar elementos sobre los que hay definida una relación de
equivalencia º. (Nos sirven, por ejemplo, para trabajar con aritmética modular, fracciones equivalentes, semejanza
de triángulos, etc.) Las operaciones necesarias son las siguientes:

crear(S)
añadir(x,y,S)

Devuelve la estructura S vacía.
Inserta x en S (si ya pertenecía, no lo vuelve a insertar),
Inserta y en S (si ya pertenecía, no lo vuelve a insertar),
Hace que x e y sean equivalentes.

pertenece(x,S)
equivalencia(x,S)

Devuelve TRUE si x pertenece a S y FALSE si no.
Devuelve {y Î S | x º y},

La operación equivalencia(x,S) devuelve en un conjunto todos los elementos de S que son equivalentes a x. Dicho
de otra forma, devuelve todos los elementos que se encuentran en la misma clase de equivalencia que x.

a)  Explica razonadamente qué estructura de datos se considera más adecuada para almacenar estos grupos de

elementos con relaciones de equivalencia. Pon un ejemplo.

b)  ¿A qué métodos del TAD elegido se corresponden las operaciones crear, añadir y pertenece?
c)  Explica e implementa la operación equivalencia.
d)  Según el TAD elegido, ¿se podría determinar cuántas clases de equivalencia hay en un grupo dado? Explícalo

sin implementarlo.

Ciudad del barro
En la Ciudad del Barro son demasiado tacaños para pavimentar todas las calles de la ciudad. Sin embargo, tras
varios meses de lluvias intensas, empiezan a estar cansados de enfangarse los pies cada vez que salen a la calle.

Debido a su gran tacañería, en vez de pavimentar todas las calles de la ciudad, quieren pavimentar solamente las
suficientes  para  poder  ir  de  una  intersección  a  otra  cualquiera  de  la  ciudad  siguiendo  una  ruta  pavimentada,
gastándose tan poco dinero como sea posible en la realización de esta obra. Y es que, a los residentes de la Ciudad
del Barro, en el fondo, les gusta el nombre de su ciudad, y tampoco les importa caminar mucho, si eso les permite
ahorrar algún dinero. Por ello, el alcalde tiene interés en saber qué calles debe pavimentar para pagar lo mínimo.

a) Elegir y justificar la estructura de datos apropiada para resolver el problema, indicando todo lo que sea necesario.
b) Decidir y justificar qué esquema algorítmico se utilizaría para la resolución del problema planteado, escribiendo y
explicando escuetamente el pseudocódigo del esquema escogido.
c) Si hay varias opciones de implementación, explícalas, pero desarrolla sólo una de ellas, comparando el algoritmo
desarrollado con el esquema general planteado en el apartado anterior.

Preguntas
P1. Para calcular el Árbol de Expansión de Coste Mínimo (MST) en un grafo no dirigido conexo, ¿qué algoritmo es
más adecuado si el grafo es muy denso (𝐸 ≈ 𝑉!)? ¿Y si es muy disperso (𝐸 ≈ 𝑉)?
P2. ¿Qué ocurre si intentamos aplicar los algoritmos de Prim o Kruskal sobre un grafo que NO es conexo?
P3. Si aumentamos el peso de todas las aristas de un grafo sumándoles una constante fija 𝑘 > 0, ¿cambia el Árbol
de Expansión Mínimo (MST) resultante? ¿Y el camino mínimo entre dos vértices?
P4. ¿Cómo podemos determinar si un grafo dirigido es fuertemente conexo usando el algoritmo de Warshall?
P5. ¿Podemos determinar si un grafo no dirigido es conexo mediante recorridos? Si se puede, ¿el recorrido debe
hacerse en profundidad (DFS) o en anchura (BFS)?
P6. Dado un grafo no dirigido, ¿cómo se pueden identificar y listar todas sus componentes conexas?
P7.  Si  todas  las  aristas  de  un  grafo  tienen  exactamente  el  mismo  peso  constante  (por  ejemplo,  peso 1),  ¿Cómo
podríamos calcular el camino más corto entre dos vértices si no sabemos implementar el algoritmo de Dijkstra?
P8. Si necesitamos calcular el camino mínimo entre dos vértices 𝐴 y 𝐵 en un grafo ponderado no dirigido con pesos
positivos, ¿qué algoritmo debemos usar y qué estructura adicional necesitamos para reconstruir la ruta exacta?
P9. ¿Cómo podemos determinar si eliminar un vértice determinado 𝑣 en un grafo conexo provoca que el grafo deje
de ser conexo?
P10. En la matriz resultante de aplicar el algoritmo de Warshall sobre un grafo dirigido, ¿qué significa que W[i][i] sea
igual a 0 para un vértice i? ¿Cómo será la diagonal principal de esa matriz si el grafo es acíclico?


