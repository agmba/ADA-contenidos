COLECCIÓN  DE  PROBLEMAS
DE GRAFOS. CURSO 2025-2026
1. Seguridad Social........................................................................................................................... 1
2. Eurovisión .................................................................................................................................... 1
3. Caballeros, dragones y princesas .................................................................................................. 2
4. Número de caminos ...................................................................................................................... 2
5. Centro de un grafo. ....................................................................................................................... 2
6. TravelPlan .................................................................................................................................... 3
7. La Escuela .................................................................................................................................... 4
8. República de Fanfanistan ............................................................................................................. 4
9. República de Fanfanistan 2 .......................................................................................................... 4

1. Seguridad Social

El  Ministerio  de  Sanidad  y  Seguridad  Social  de  la  República  de  Fanfanistan  debe planificar
un  número  n  de  tareas  que  debe  llevar  a  cabo  para  mejorar  la  atención  sanitaria  de  los
ciudadanos  de  la  república.  Determinadas  acciones  llevan  asociadas  unas  restricciones  de
manera  que,  por  ejemplo,  antes  de  haber  finalizado  la  acción  i,  debe haberse completado la
acción j.

Como ese número de acciones es muy elevado, el Ministro no sabe por donde empezar  para que
el conjunto de acciones a realizar sea desarrollado de manera correcta. Por ese  motivo, el primer
paso  que  decide  acometer  es  encargar  un  programa  que  le  permita  ordenar esas acciones de
manera que se cumplan las restricciones impuestas.

Se te pide resolver el problema mediante los siguientes pasos:

a)

Indica cuáles serían las características principales del TAD que vas a usar para
resolver este problema.

b) Explica con un ejemplo ilustrativo la solución que debiera aportar el algoritmo a

desarrollar.

c) Diseñar  un  algoritmo  iterativo  con  complejidad  θ(n2)  que  ayude  al  ministro  a

determinar el orden en el que se deben desarrollar las acciones de mejora.

2. Eurovisión

Se  desea  implementar  un  sistema  automático  para  la  gestión  de  las  votaciones  de  los
participantes  en  el  concurso  de  Eurovisión,  en el  que participan  todos los  países  que integran
Europa  (49).  El  objetivo  es  mantener  la  información  de  los  valores  numéricos  de  las  10
votaciones que emite cada país (1, 2, 3, 4, 5, 6, 7, 8, 10 y 12) y a quién se le  asignan.

Se  desea  conocer  la  puntuación  total  que  recibe  cada  país,  así  como  los  países  que  le  han
votado  y  qué  puntuación  le  han  asignado.  De  esta  manera  se  pueden  analizar  las  posibles
afinidades entre los países participantes. Se pide:

a) ¿Cómo  utilizarías  un  grafo  para  gestionar  la  información  indicada?  Indica  detalladamente

sus principales características, para poder cumplir los objetivos que  se piden.

Implementa  las  funciones  siguientes  de  la  forma  más  explícita  posible,  indicando  los
parámetros de entrada, salida y entrada/salida de cada uno de los métodos o funciones concretas:

1

b) Función Pais_Ganador: debe indicar el país que ha obtenido mayor votación, junto  con los

países que le han votado, y la votación recibida por cada uno de ellos.

c) Función  Paises_a_Cero:  debe  indicar  el  número  de  países  que  no  han  recibido

puntuación.

d) Función  Amigos_del_Ganador:  Los  “amigos”  del  país  ganador,  teniendo  en  cuenta que
los amigos de un país P son aquellos a los que ha votado y los amigos de éstos. Por ejemplo,
si  España  ha  votado  a  Portugal,  y  Portugal  ha  votado  a  Italia,  entonces  los amigos de
España son Portugal e Italia (aunque España no haya votado a Italia).

3. Caballeros, dragones y princesas

Se  está  desarrollando  un  juego  de  ordenador  sobre  caballeros,  dragones  y  princesas  que  habitan  en
castillos.
En cada castillo sólo habita un personaje. Los dragones siempre devoran a todo aquel que pasa  por su
castillo.  El  juego  se  basa  en  alcanzar  distintos  castillos  partiendo  del  inicial  en  el  que  se  sitúa cada
jugador.

Suponemos que ya está definido el TAD Personaje con todas las operaciones necesarias, entre ellas ¿es-
dragón?, ¿es-princesa? y ¿es-caballero?, que nos permiten saber averiguar qué tipo de personaje habita
en un castillo dado.

Se  denomina  conjunto  de  castillos  accesibles  desde  otro  castillo  dado  c  a  todos  aquellos  castillos
que son accesibles desde c sin encontrar ningún dragón en el camino.

a)

Indica y caracteriza el TAD más adecuado para representar los castillos en este juego.

b)

Implementa  en  pseudocódigo  un  algoritmo  eficiente  que  permita  calcular  el  conjunto  de  castillos
accesibles  para  todos  y  cada  uno  de  los  castillos  del  juego,  excepto  para  aquellos que tienen un
dragón (que justamente son los castillos que se tienen que esquivar).

4. Número de caminos

Sea  G  un  grafo  dirigido  y  sin  ciclos.  Modificar  el  algoritmo  de  F l o y d -Warshall  para
que
indique el  número  de  caminos  dirigidos  que  unen  cada  pareja  de  nodos.  Aplica  la
modificación propuesta al grafo de ejemplo siguiente:

2

1

4

3

5. Centro de un grafo.
Sea G un grafo no dirigido, y sea x un vértice de G. Se define la excentricidad de x en  G, y se
denota por Exc(x), como:

Exc(x) = Máximo(Distancia_Minima(x,y)), yV(G)

Se define el Centro de G, y se denota por Centro(G), como aquel vértice v V(G) tal  que:
2

v=Minimo(Exc(x)), xV(G)

Diseñar  un  algoritmo  que  obtenga  el  Centro  de  un  grafo.  Suponer  conocida  la  función
Distancia_Mínima(x,y), que obtiene la distancia mínima de x con respecto a todos los  vértices
yV(G). Describe cuál sería el algoritmo más correcto para implementar esa  función (tanto si
el grafo es valuado como no valuado).

6.  TravelPlan
TravelPlan  es  una  agencia  de  viajes  especializada  en  rutas  exóticas  que  llevan  a  lugares
privilegiados. La principal característica de TravelPlan es que existe una única ciudad  tal que,
partiendo de  ella, es posible alcanzar cualquier otro lugar exótico a través de una ruta única.

Madrid

Paris

Maurici

Seychelle

Prasli

Margarita

Madrid

Paris

Maurici

Seychelle

Prasli

Mahe

Margarita

Mahe

TravelPlan

Otras Agencias

Como  ejemplo,  podemos  observar  en  la  figura  anterior,  la  característica  que  diferencia  a
TravelPlan de otras agencias. En la figura de la izquierda podemos observar cómo desde  Madrid
se puede alcanzar cualquier otra ciudad exótica de manera única, mientras que  en la figura de
la derecha eso no se cumple.

Aunque parezca lo contrario, la estrategia de TravelPlan da buenos resultados por lo que  otras
agencias  de  la  competencia  quieren  imitarla;  es  decir,  dada  una  colección  de  lugares
exóticos,  contectados  mediante  una  serie  de  rutas,  desean  determinar  si  es  posible saber
cuál es esa ciudad privilegiada al estilo de TravelPlan.

a)  Indica  detalladamente  cuales  serían  las  características  principales  del  TAD  más
adecuado  que  las  agencias  de  la  competencia  necesitan  para  obtener  esa  ciudad
privilegiada.

b)  Diseñar  un  algoritmo  con  coste  (n2)  para  determinar  si  un  conjunto  de  rutas

planteado  por  una  agencia  de  la  competencia  a  TravelPlan  verifica  las
condiciones de TravelPlan y, en su caso, determinar esa ciudad privilegiada.

3

7. La Escuela

Una  comunidad  autónoma  decide  instaurar  una  nueva  escuela  para  cubrir  las  necesidades
escolares  de  un  conjunto  de  pueblos.  Todos  los  alcaldes  desean  que  la  nueva escuela se
edifique  en  su  pueblo,  pues  esto  supondría  que  los  niños  de  ese  pueblo,  no  tendrían  que
desplazarse a ningún otro sitio. Sin embargo, se opta por la solución más justa: la nueva escuela
se construirá en aquél pueblo que esté menos lejos de todos  los restantes.

SE PIDE: Construir un algoritmo que permite decidir cuál es el pueblo que cumple ese  requisito.
Justifica tu solución indicando claramente cuál es el criterio que se ha seguido  para elegir un
pueblo frente a otro.

8.  República de Fanfanistan

En  la  República  de  Fanfanistan  las  relaciones  familiares  son  extremadamente
importantes. Si uno es pariente (aunque sea lejano) de un alto cargo de algún ministerio,  siempre
puede  conseguir  algún  puesto  cómodo  de  funcionario.  Para  tener  bien  claro quién debe hacer
favores a quién y no incurrir en enojosos equívocos, el primer  mandatario de  la  República ha
decretado  que  se    elabore  una  partición  de  toda  la  población  de  Fanfanistan  en  familias
disjuntas. Dicha partición se ha de obtener a partir  de las relaciones de parentesco directo entre
los ciudadanos.

a)  Indica cuál serían las características principales del TAD más adecuado para  poder

obtener la partición de la población deseada.

b) Indica  tres  maneras  alternativas  para  obtener  la  partición  de  la  población

requerida por el primer mandatario.

c)  Utilizando el algoritmo de Warshall, escribir un algoritmo que determine las

particiones de la población solicitadas por el primer mandatario.

9. República de Fanfanistan 2

En  la  República  de  Fanfanistan  las  relaciones  familiares  son  extremadamente
importantes. Si uno es pariente (aunque sea lejano) de un alto cargo de algún ministerio,  siempre
puede  conseguir  algún  puesto  cómodo  de  funcionario.  Para  tener  bien  claro cómo asignar los
puestos de funcionario, el primer mandatario de la República necesita  conocer  si  un  conjunto
de  personas  determinado  son  parientes  (aunque  sean  lejanos).  Dicha  relación  de  parentesco
lejano  se  ha  de  obtener  a  partir  de  las  relaciones  de parentesco directo entre los ciudadanos.
a)  Indica  cuales  serían  las  características  principales  del  TAD  más  adecuado  para

poder obtener la relación de parentesco solicitada.

b)  Indica  cuatro  maneras  alternativas  para  obtener  las  familias  de  un  conjunto  de
ciudadanos  V  de  Fanfanistan  (V  es  un  subconjunto  de  todos  los  ciudadanos  de la
república).

c)  Dado  un  conjunto  V  de  ciudadanos  de  Fanfanistan  y  utilizando  la  matriz  de  cierre
transitivo,  escribir  un  algoritmo  que  determine  si  los  ciudadanos  de  V  son
exclusivamente parientes entre si.

4

Venecia
En Venecia, la ciudad de los canales, se pueden visitar caminando todos los monumentos que
hay, sin necesidad de ir en góndola.

Desgraciadamente,  cada  vez  es  más  frecuente  el  fenómeno  del  “acqua  alta”,  periódicas
inundaciones que impiden caminar tranquilamente por la ciudad. Para solucionar el problema,
se levantan en algunas calles unas pasarelas elevadas que permiten ir y venir a los turistas de un
monumento a otro sin mojarse.

El Ayuntamiento de Venecia ve claro que lo más fácil sería poner una pasarela en cada calle,
pero  resulta  demasiado  caro  y  no  consiguen  los  resultados  deseados,  así  que  barajan  distintas
opciones, intentando en todas ellas que el número de metros de pasarela sea mínimo.

a) Elegir,  caracterizar  y  justificar  el  TAD  más  apropiado  para  modelar  los  puntos  de  interés
turístico y las pasarelas que deben ponerse durante las inundaciones.
b) Una opción barajada por el Ayuntamiento es poner el mínimo número de metros de pasarela
que permita a los turistas visitar todos los monumentos sin mojarse, independientemente de que
tengan que caminar más o menos para llegar de un sitio a otro.
Explica cómo se puede resolver este problema.
c) Tras un estudio, se comprueba que lo que hace la mayoría de los turistas es ir de la Catedral
de San Marcos al Puente Rialto, así que deciden poner las pasarelas sólo entre esos dos puntos.
Explica cómo pueden calcular cuál es el gasto en pasarelas para resolver este problema de forma
óptima.
d) Un constructor instala finalmente un montón de pasarelas muy estrechas, que sólo permiten ir
en una dirección (siempre la misma). El Ayuntamiento quiere ver si puede diseñar un circuito
turístico de manera que se visiten todos los monumentos de la ciudad. Además, quieren que sea
lo más corto posible.
¿Cómo cambiaría la caracterización del TAD? Explica cómo se podría encontrar ese circuito.
e) Implementa, en pseudocódigo, un algoritmo que solucione uno de los anteriores apartados b,
c o d.

Videojuegos
Una empresa especializada en el desarrollo de videojuegos de aventuras nos ha encargado el diseño de un
módulo común a muchas de las aplicaciones que ellos realizan.

Debemos decidir cuál es la estructura de datos que nos permitirá gestionar de forma eficiente los distintos
objetivos o tareas que deben superarse a lo largo de un juego para llegar al final.

Como suele ser habitual en estas aplicaciones no se puede realizar una determinada tarea si antes no se
han superado ciertos objetivos previos.

Todos sabemos que en los juegos de este estilo, los hechos no se suceden siempre en una única secuencia,
sino que suelen variar para darle más emoción al juego. Lo que si que permanece fijo son los objetivos
que se han de cumplir antes de poder realizar otros.

Por  ejemplo,  el  jugador  debe  conseguir  una  llave  para  abrir  una  puerta.  La  puerta  lo  lleva  a  una  cueva
donde puede encontrar un tesoro. Pero para verlo debe haber encontrado antes la linterna.

Si  conocemos  de  antemano  los  objetivos  que  componen  el  juego  y  cuáles  de  éstos  son  necesarios  para
alcanzar otro, se pide:

a)

b)

Indica y caracteriza la estructura de datos más adecuada para gestionar estos objetivos y tareas.
Pon un ejemplo.

Utilizando técnicas de programación orientada a objetos, escribe una operación que muestre por
pantalla una secuencia de objetivos de forma que, si un usuario la llevara a cabo, llegaría al final
del juego. (Si se necesitan operaciones auxiliares, también deben implementarse.)

Problemas de grafos

Tren

A la vista de los graves problemas que tienen las infraestructuras ferroviarias en Extremadura, se está haciendo
un estudio de viabilidad para rehacer, completamente, la red dentro de la región.

Se pondrán estaciones en N poblaciones de la región.

Esta nueva red unirá las poblaciones de Extremadura mediante una serie de trenes de cercanías bastante rápidos.
Y luego enlazará con las líneas de Alta Velocidad (AVE) que lleguen a la región.

Se ha decidido que la conexión con el AVE se realizará en una única población. En lugar de que la línea de
AVE tenga que parar en varias poblaciones cercanas y no pueda alcanzar su velocidad máxima, todos los viajeros
de Extremadura deberán ir desde su población hasta esa conexión con trenes de cercanías y cambiar allí al AVE.

¿En qué población se va a construir esa estación de conexión? En aquella que esté más cerca de todas las
restantes poblaciones de la región (es decir, la que esté menos lejos de todas simultáneamente).

Por ejemplo, si tenemos 3 ciudades, A, B y C, y las distancias mínimas entre ellas son las siguientes, la estación
de conexión se pondría en C.

Para ir desde C a las restantes ciudades hay que recorrer 140 km (80+60). Para ir a las otras habría que recorrer
más distancia (180 para ir desde A y 160 para ir desde B).

A

0

100

80

A

B

C

B

100

0

60

C

80

60

0

a) Elegir, caracterizar y justificar la estructura de datos más adecuada para modelar esta red de trenes

de cercanías.

b) ¿Qué algoritmo usar para devolver la ciudad que debe alojar la estación en el ejemplo dado?

Al calcular el total de kilómetros de vía férrea que habría que construir se ha visto que es imposible financiarlo.
Por eso se ha decidido eliminar algunas vías de forma que se pueda seguir yendo a esa estación de conexión
desde cualquier otra población, pero con el mínimo número de kilómetros de vía construidos.

c)  Explicar, cómo se puede resolver esta nueva situación, indicando el algoritmo que

se emplearía.

Problemas de grafos

El cartero perfeccionista
El Ayuntamiento de tu ciudad cambia con cierta frecuencia el sentido de circulación de las calles, debido
especialmente a la gran cantidad de nuevas viviendas y barrios que se van construyendo. Esto supone un
problema  para  el  cartero,  persona  un  tanto  perfeccionista  que  siempre  pretende  tener  optimizado  el
recorrido que debe hacer con su moto para no pasar dos veces por la misma calle y sin embargo recorrer
completamente toda la ciudad.

Tu puedes ayudar al cartero de tu ciudad instalando en su ordenador un programa que le permita obtener
un recorrido a su gusto cada vez que el Ayuntamiento cambie el sentido de las calles. (Puedes suponer
que siempre es posible encontrar una solución al problema de tu amigo sin hacerle pasar dos veces por la
misma calle)

Indica y caracteriza el T.A.D que utilizarías para resolver este problema.

q
q  Explica claramente en qué consistirá el programa que vas a desarrollar para tu amigo el cartero. Si

crees que es un algoritmo que ya existe, indícalo.

La ciudad del barro
En  la Ciudad  del  Barro  son  demasiado  tacaños  para  pavimentar  todas  las  calles  de  la  ciudad.
Sin embargo, tras varios meses de lluvias intensas, empiezan a estar cansados de enfangarse los
pies cada vez que salen a la calle.

Debido a su gran tacañería, en vez de pavimentar todas las calles de la ciudad, quieren
pavimentar  solamente  las  suficientes  para  poder  ir  de  una  intersección  a  otra  cualquiera  de  la
ciudad  siguiendo  una  ruta  pavimentada,  gastándose  tan  poco  dinero  como  sea  posible  en  la
realización de esta obra. Y es que a los residentes de la Ciudad del Barro, en el fondo, les gusta
el nombre de su ciudad, y tampoco les importa  caminar mucho, si eso les permite ahorrar algún
dinero.  Por  ello,  el  alcalde  tiene  interés  en  saber  qué  calles  debe  pavimentar  para  pagar  lo
mínimo.
a) Elegir y justificar la estructura de datos apropiada para resolver el problema, indicando todo

lo que sea necesario.

b) Decidir  y  justificar  qué  esquema  algorítmico  se  utilizaría  para  la  resolución  del  problema
planteado, escribiendo y explicando escuetamente el pseudocódigo del esquema escogido.
c) Si  hay  varias  opciones  de  implementación,  explícalas,  pero  desarrolla  sólo  una  de  ellas,
comparando  el  algoritmo  desarrollado  con  el  esquema  general  planteado  en  el  apartado
anterior.

Nuestro pequeño mundo
Tú conoces a Penélope Cruz. O tienes un conocido que conoce a Penélope Cruz. O tienes un conocido
que  conoce  a  un  conocido  de  Penélope  Cruz.  Probablemente,  si  los  elegimos  bien,  no  necesitaríamos
muchos más intermediarios para “conocer” a Penélope Cruz (o a Tom Cruise, si lo prefieres); parece ser
que para la mayoría de los casos, con 3 ó 4 es suficiente. Existe bastante literatura técnica sobre este tipo
de problemas aplicados a actores de cine, héroes de comic, comunidades científicas, etc.

Te  han  encargado  que  implementes  un  programa  que  nos  permita  gestionar  una  aplicación  de
este  tipo,  donde  nos  interesa  conocer  algunas  características  sobre  ese  “pequeño  mundo”  de  personas
(identificadas por un nombre) que están relacionados o no por un concepto tan vago como “se conocen“.

Vamos  a  utilizar  el  concepto  de  “conocido”  cuando  nos  refiramos  a  personas  que  se  conocen
realmente. Y el concepto de “posibles conocidos” cuando podamos encontrar una secuencia de personas
“conocidas” que nos lleven de uno a otro.
q  ¿Qué TAD emplearías para almacenar esta información? Caracterízalo completamente.
q  Explica cómo se obtendría, dada una persona p, sus conocidos.
q  Explica cómo se obtendrían todos los posibles conocidos de una persona p.
q  ¿Qué  habría  que  hacer  para  ver  si  cualquier  persona  es  un  posible  conocido  de  cualquier  otra

persona? Explica al menos dos formas distintas de calcularlo.

q  ¿Cómo  se  podría  calcular,  dadas  dos  personas,  el  número  mínimo  de  intermediarios  que  hay  entre

ellas? Explica al menos dos formas distintas de calcularlo.

Problemas de grafos


