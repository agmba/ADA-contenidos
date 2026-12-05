ADA 26/27
(Diapositivas 38 a 43)

Tema 3 – Grafos

Árboles de expansión de coste mínimo      (Minimum Spanning Tree, MST)

Árbol libre: grafo no dirigido, conexo, acíclico

¿Cuántas aristas hay en un árbol libre de n vértices? ¿Por qué?

En un árbol libre, cualquier par de vértices está unido por un único camino.

§  Un subgrafo g’ de g es un árbol de expansión o de recubrimiento (spanning tree) para g si es un árbol libre

§  Un subgrafo g’ de g es un árbol de expansión de coste mínimo para g si es un árbol de expansión para g y no existe ningún otro
árbol de expansión g’’ tal que la suma de los pesos de las aristas de g’’ sea menor que la suma de los pesos de las aristas de g’

§  Propiedad de los árboles de expansión mínimos: sea g un grafo no dirigido conexo y etiquetado no negativamente, y sea U un
subconjunto de vértices de g (distinto del vacío). Si <u, v> es la arista más pequeña de g tal que uÎU y vÎV-U, existe algún árbol
de expansión mínimo que la contiene.

§  Dado un grafo, pueden existir varios árboles de expansión mínimos

¿Hay algún caso en el que podamos estar seguros de que el árbol de expansión de coste mínimo es único?

Algoritmos para obtener el árbol de expansión de coste mínimo de un grafo no dirigido, conexo y con etiquetas no negativas

-

Se basan en la propiedad de los árboles de expansión de coste mínimo

-  Algoritmo de Prim: empezando por un vértice cualquiera, se forma el conjunto de vértices U y se va añadiendo la menor arista

que tiene un vértice en U y el otro, no.

-  Algoritmo de Kruskal: a un árbol vacío se van añadiendo las aristas de menor coste que no provoquen ciclo

¿Para qué sirve calcular el árbol de expansión de coste mínimo?

Si comparamos las distancias entre dos vértices cualesquiera en un grafo y en su árbol de expansión de coste mínimo, ¿podemos asegurar
que la distancia mínima entre ellos será la misma en ambos casos?

Algoritmo  Prim (ent g: Grafo; sal gres: Grafo)
variables

Algoritmo  Kruskal (ent g: Grafo; sal gres: Grafo)
variables

U: CjtoVértices;
u, v: vértice;
x: etiqueta;

inicio

gres.crear();
U = {un vértice cualquiera}
mientras U no contenga todos los vértices hacer
    seleccionar <u, v, x> mínima tal que uÎU, vÏ U
    gres.insertar(u, v, x)
    U = U È {v}
finmientras

fin

U:CjtoVértices;
u, v: vértice;
x: etiqueta;

inicio

gres.crear()
insertar todos los vértices de g en gres
mientras gres no sea conexo hacer   *
      seleccionar arista a de coste mínimo no procesada
      si a no provoca ciclos entonces   *
          añadir la arista a a gres
      finsi
finmientras

fin
(*) ¿Cómo comprobamos esto?
¿Qué estructura de datos nos interesaría usar?

¿Cómo debe ser el grafo para que nos interese más aplicar Prim o Kruskal?

Venecia
En  Venecia,  la  ciudad  de  los  canales,  se  pueden  visitar  caminando  los  monumentos  que  hay, sin necesidad de ir en góndola.

Desgraciadamente,  cada  vez  es  más  frecuente  el  fenómeno  del  “acqua  alta”,  periódicas  inundaciones  que  impiden  caminar
tranquilamente  por  la  ciudad.  Para  solucionar  el  problema,  se levantan en algunas calles unas pasarelas elevadas que permiten
ir y venir a los turistas de un  monumento  a  otro  sin  mojarse.

El  Ayuntamiento  de  Venecia  ve  claro  que  lo  más  fácil  sería  poner  una  pasarela  en  cada  calle,  pero  resulta  demasiado  caro
y  no  consiguen  los  resultados  deseados,  así  que  barajan  distintas  opciones, intentando en todas ellas que el número de metros
de pasarela sea mínimo.

a)  Elegir,  caracterizar  y  justificar  el  TAD  más  apropiado  para  modelar  los  puntos  de  interés  turístico y las pasarelas que
deben ponerse durante las inundaciones.

b) Una  opción  barajada  por  el  Ayuntamiento  es  poner  el  mínimo  número  de  metros  de  pasarela  que  permita  a  los  turistas
visitar  todos  los  monumentos  sin  mojarse,  independientemente  de  que  tengan que caminar más o menos para llegar de un sitio
a otro. Explica cómo se puede resolver este problema.

c) Tras  un  estudio,  se  comprueba  que  lo  que  hace  la  mayoría  de  los  turistas  es  ir  de  la  Catedral  de San Marcos al Puente
Rialto, así que deciden poner las pasarelas sólo entre esos dos puntos.  Explica cómo pueden calcular cuál es el gasto en
pasarelas para resolver este problema de forma  óptima.

d) Un  constructor instala  finalmente  un  montón  de  pasarelas muy  estrechas, que  sólo  permiten  ir  en  una  dirección  (siempre  la
misma).  El  Ayuntamiento  quiere  ver  si  puede  diseñar  un  circuito  turístico de manera que se visiten todos los monumentos de
la ciudad.  Además,  quieren  que sea  lo más corto posible.
¿Cómo  cambiaría  la  caracterización  del TAD?  Explica  cómo  se  podría  encontrar ese  circuito.


