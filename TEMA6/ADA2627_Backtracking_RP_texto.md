ADA Backtracking y Ramificación y poda
Backtracking y Ramificación & Poda
BÚSQUEDA CON RETROCESO: VUELTA ATRÁS (BACKTRACKING) ............................................................. 2
ESQUEMA GENERAL (UNA SOLUCIÓN) ........................................................................................................ 2
EJEMPLO: LAS N REINAS ............................................................................................................................. 3
EJEMPLO: CICLOS HAMILTONIANOS ........................................................................................................... 7
EJEMPLO: LABERINTO ................................................................................................................................ 9
EJEMPLO: EXISTENCIA DE UN CICLO POR UN VÉRTICE .............................................................................. 12
OTROS PROBLEMAS .................................................................................................................................. 12
RAMIFICACIÓN Y PODA (BRANCH AND BOUND) ......................................................................................... 13
ESQUEMA GENERAL: OPTIMISTA-PESIMISTA (MINIMIZACIÓN) .................................................................. 15
EJEMPLO: ASIGNACIÓN DE TAREAS .......................................................................................................... 16
Página 1

ADA                          Backtracking y Ramificación y poda

| Búsqueda con retroceso: Vuelta atrás (Backtracking)  |     |     |     |     |     |     |
| ---------------------------------------------------- | --- | --- | --- | --- | --- | --- |

§  Se utiliza para resolver problemas donde la solución se pueda expresar
como una secuencia de decisiones.
§  Se generan todas las secuencias de forma sistemática y organizada
§  Es un método exhaustivo de prueba y error: Se hace un recorrido en
profundidad del espacio o árbol de búsqueda. Cuando se encuentra con un
camino acabado o por el que no se puede continuar, el algoritmo retrocede, y
lo intenta por otro camino
§  Si existe solución, se encuentra
§  Coste exponencial en el caso peor
| §  El algoritmo puede buscar:        |     | -   Una solución cualquiera  |     |     |     |     |
| ------------------------------------ | --- | ---------------------------- | --- | --- | --- | --- |
| -  Todas las soluciones              |     |                              |     |     |     |     |
| -  La mejor de todas las soluciones  |     |                              |     |     |     |     |
| Esquema general (una solución)       |     |                              |     |     |     |     |
Función VueltaAtrás (etapa) : boolean
inicio
  éxito ß Falso
  IniciarOpciones
  repetir
|     | SeleccionarNuevaOpción                   |                      |     |     |     |     |
| --- | ---------------------------------------- | -------------------- | --- | --- | --- | --- |
|     | si Aceptable entonces                    |                      |     |     |     |     |
|     |   AnotarOpción                           |                      |     |     |     |     |
|     |   si SoluciónCompleta entonces           |                      |     |     |     |     |
|     |     éxito ß Verdadero                    |                      |     |     |     |     |
|     |   si no                                  |                      |     |     |     |     |
|     |     éxitoßVueltaAtrás (etapa_siguiente)  |                      |     |     |     |     |
|     |     si  NO éxito entonces                |                      |     |     |     |     |
|     |                                          |   CancelarAnotación  |     |     |     |     |
|     |     finsi                                |                      |     |     |     |     |
|     |   finsi                                  |                      |     |     |     |     |
|     | finsi                                    |                      |     |     |     |     |
  hasta (éxito) O (ÚltimaOpción)
  retorna éxito
fin

|     |     |     |     |     |  Página 2  |     |
| --- | --- | --- | --- | --- | ---------- | --- |

ADA                          Backtracking y Ramificación y poda

| Ejemplo: Las n reinas  |     |     |     |     |     |     |     |
| ---------------------- | --- | --- | --- | --- | --- | --- | --- |

§  Colocar n reinas en un tablero de ajedrez sin que se den jaque (n = 8).

§  Dos reinas se dan jaque si comparten fila, columna o diagonal.

&"##
| §  Fuerza bruta: $ |     | != 4426165368  (si n = 8)  |     |     |     |     |     |
| ------------------ | --- | -------------------------- | --- | --- | --- | --- | --- |
$ !
% ! "

§  Como  dos  reinas  no  pueden  estar  en  la  misma  fila,  la  solución  puede
plantearse como una tupla (x , ..., x ) en  la que x es la columna en la que se
|     |     |     | 1   | n   | i   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
coloca la reina que está en la fila i.  Si n = 8,  88 = 16777216

§  Como dos reinas no pueden estar en la misma columna, todas las posibles
soluciones son permutaciones de la tupla (1, 2, ..., n). Si n=8, 8! = 40320

§  Pero  tampoco  es  necesario  generarlas  todas  (por  ejemplo,  cualquier
solución que empiece por (1, 2, ....) no son válidas)

§  Una posible solución de las 92 posibles para 8-reinas: (4,6,8,2,7,1,3,5)

|   1   | 2  3  4  | 5  6  7  | 8    |     |     |            |     |
| ----- | -------- | -------- | ---- | --- | --- | ---------- | --- |
| 1     |       R  |          |      |     |     |            |     |
| 2     |          |     R    |      |     |     |            |     |
| 3     |          |          |   R  |     |     |            |     |
| 4     |   R      |          |      |     |     |            |     |
| 5     |          |       R  |      |     |     |            |     |
| 6  R  |          |          |      |     |     |            |     |
| 7     |     R    |          |      |     |     |            |     |
| 8     |          |   R      |      |     |     |            |     |
|       |          |          |      |     |     |  Página 3  |     |

ADA Backtracking y Ramificación y poda
§ Organización en árbol del espacio de soluciones (para n = 4)
El espacio de soluciones está definido por todos los caminos desde la raíz a
las hojas (4! configuraciones). El árbol no se construye explícitamente,
sino implícitamente mediante las llamadas recursivas del algoritmo
Página 4

ADA                          Backtracking y Ramificación y poda

función posible(k:entero,x:vector[1..n]de entero):  boolean
{devuelve Verdadero sólo si se puede colocar una reina en la
fila k y en la columna x[k], con las k-1 reinas colocadas en
la posición indicada en x}
inicio
  i ß 1
jaque ß falso

  mientras (i < k) Y (NO jaque) hacer
   si (x[i]==x[k]) O (abs(x[i]-x[k])==abs(i-k)) entonces
|     | jaque ß verdadero  |     |     |     |
| --- | ------------------ | --- | --- | --- |
   si no
|     | i ß i + 1  |     |     |     |
| --- | ---------- | --- | --- | --- |
   finsi
  finmientras
  retorna (NO jaque)
fin

función nreinas (ent k: entero,
  ent/sal sol: vector[1..n] de entero): nada
{sol[1..k-1] están bien colocadas}
inicio
  para i de 1 a n hacer
|     | sol[k] ß i                   |                    |     |     |
| --- | ---------------------------- | ------------------ | --- | --- |
|     | si posible(k, sol) entonces  |                    |     |     |
|     |   si k == n entonces         |                    |     |     |
|     |                              | escribir (sol)     |     |     |
|     |   si no                      |                    |     |     |
|     |                              | nreinas(k+1, sol)  |     |     |
|     |   finsi                      |                    |     |     |
|     | finsi                        |                    |     |     |
  finpara
fin
| Llamada inicial:   | nreinas(1, sol)  |     |     |     |
| ------------------ | ---------------- | --- | --- | --- |

Nreinas.java
|     |     |     |     |  Página 5  |
| --- | --- | --- | --- | ---------- |

ADA Backtracking y Ramificación y poda
public class NReinas {
static int tamanio;
static int [ ] sol= new int [24];
private static boolean posible (int K )
{ int i=0;
boolean jaque= false;
while(i<k && !jaque) {
if((NReinas.sol[i] == NReinas.sol[k]) || (Math.abs(NReinas.sol[i] -
NReinas.sol[k]) == Math.abs(i-k)))
jaque=true;
else i++;
}
return !jaque
}
private static void mostrar() {
for(int i= 0;i<tamanio;i++){
System.out.print(NReinas.sol[i]+” , “);
}
System.out.println();
}
private static int VueltAtras ( int etapa)
{
for(int op=0; op< tamanio; op++) {
NReinas.sol[etapa]= op;
if (posible(etapa, sol){
if (etapa== tamanio-1)
mostrar();
else VueltAtras( etapa +1);
Página 6

ADA Backtracking y Ramificación y poda
} //if (posible...
} //for
return 0;
}
public static void main(String [] args) throws IOException {
BufferedReader in;
in = new BufferedReader(new InputStreamReader(System.in));
NReinas.tamanio = Integer.parseInt(in.readLine());
NReinas.VueltAtras(0);
}
}
Ejemplo: Ciclos hamiltonianos
§ Encontrar todos los ciclos hamiltonianos de un grafo.
- En el vector solución (x , ...., x ), x representa el vértice visitado en i-
1 n i
ésimo lugar en el ciclo.
- Si x , ...., x ya están asignados:
1 k-1
Página 7

ADA                          Backtracking y Ramificación y poda

-  k=1: x   podría ser cualquiera de los n vértices. Lo fijamos a x  =1.
|     | 1   |     |     | 1   |
| --- | --- | --- | --- | --- |
-  1<k<n: x  puede ser cualquier vértice no visitado (x ... x ) y que esté
|                             | k   |     | 1 k-1 |     |
| --------------------------- | --- | --- | ----- | --- |
| conectado con un arco con x |     | .   |       |     |
k-1
  k = n:  x  sólo puede ser el vértice que queda sin visitar y debe estar
| -               | n      |     |     |     |
| --------------- | ------ | --- | --- | --- |
| conectado con x |  y x   |     |     |     |
|                 | 1 n-1  |     |     |     |

-  Representación de la solución: vector de vértices

-  Llamada a la función
x[1] ß 1
para i de 2 a n hacer
  x[i] ß 0
finpara
hamiltoniano(2, x, ady)

función hamiltoniano (ent k: entero, ent/sal x: solución
  ent adyac: matrizady): nada
inicio
  repetir
// se genera el siguiente valor legal para el
// k-ésimo vértice del camino
|     | siguientev (x, k)      |                              |     |     |
| --- | ---------------------- | ---------------------------- | --- | --- |
|     | si x[k] != 0 entonces  |                              |     |     |
|     |   si k == n entonces   |                              |     |     |
|     |                        | escribirsolución (x)         |     |     |
|     |   si no                |                              |     |     |
|     |                        | hamiltoniano(k+1, x, adyac)  |     |     |
|     |   finsi                |                              |     |     |
|     | finsi                  |                              |     |     |
  hasta x[k] == 0
fin

función siguientev (ent/sal x: sol, ent k: entero,
ent adyac: matrizady): nada
{ x[1]...x[k-1] es un camino de k-1 vértices distintos. Si
x[k] = 0, es que no se ha asignado todavía ningún vértice.
Al  terminar,  x[k]  toma  el  valor  del  siguiente  vértice  (en
orden ascendente) que cumple:
- No aparece en x[1].. x[k-1]
- Está conectado con x[k-1].
|     |     |     |     |  Página 8  |
| --- | --- | --- | --- | ---------- |

ADA                          Backtracking y Ramificación y poda

- Si k == n, además estará conectado a x[1].
Si no hay ningún vértice más que cumpla eso, x[k] vale 0}
inicio
  repetir
|     | x[k] ß (x[k]+1)%(n+1)              |                                         |                     |     |     |     |
| --- | ---------------------------------- | --------------------------------------- | ------------------- | --- | --- | --- |
|     | si x[k] != 0 entonces              |                                         |                     |     |     |     |
|     |   encontrado ß falso               |                                         |                     |     |     |     |
|     |   si adyac[x[k-1], x[k]] entonces  |                                         |                     |     |     |     |
|     |                                    | j ß 1                                   |                     |     |     |     |
|     |                                    | encontrado ß verdadero                  |                     |     |     |     |
|     |                                    | mientras (j <= k-1) Y encontrado hacer  |                     |     |     |     |
|     |                                    |   si x[j] == x[k] entonces              |                     |     |     |     |
|     |                                    |                                         | encontrado ß falso  |     |     |     |
|     |                                    |   si no j ß j + 1                       |                     |     |     |     |
|     |                                    |   finsi                                 |                     |     |     |     |
|     |                                    | finmientras                             |                     |     |     |     |
|     |                                    | si encontrado entonces                  |                     |     |     |     |
|     |                                    |   si (k == n) Y NO adyac[x[n], 1]       |                     |     |     |     |
entonces encontrado ß falso
|     |          |   finsi  |     |     |     |     |
| --- | -------- | -------- | --- | --- | --- | --- |
|     |          | finsi    |     |     |     |     |
|     |   finsi  |          |     |     |     |     |
|     | finsi    |          |     |     |     |     |
  hasta (x[k]==0) O (encontrado)
fin
| Ejemplo: Laberinto  |     |     |     |     |     |     |
| ------------------- | --- | --- | --- | --- | --- | --- |

§  Nos  encontramos  en  una  entrada  de  un  laberinto  y  hay  que  intentar
encontrar una salida
§  Representación:  matriz  de  dimensión  n  x  n  marcadas  como  libre  u
ocupada (pared).
| §  Entrada: (1, 1).  |     | Salida: (n, n)  |     |     |     |     |
| -------------------- | --- | --------------- | --- | --- | --- | --- |
§  Algoritmo con backtracking:
| -  Se marcará en la matriz un camino solución  |     |     |     |     |     |     |
| ---------------------------------------------- | --- | --- | --- | --- | --- | --- |
-  Si por un camino se llega a una casilla desde la que es imposible
continuar, volverá hacia atrás y buscará otro camino
-  Hay  que  marcar  las  casillas  por  donde  se  ha  pasado  para  evitar
meterse varias veces en el mismo sitio, dar vueltas, etc.

|     |     |     |     |     |  Página 9  |     |
| --- | --- | --- | --- | --- | ---------- | --- |

ADA                          Backtracking y Ramificación y poda

|     |     | C     |       |     |     |     |
| --- | --- | ----- | ----- | --- | --- | --- |
|     |     | C  C  |   I   |     |     |     |
|     |     |   C   |   I   |     |     |     |
|     |     |   C   | I  I  |     |     |     |
|     |     |   C   |       |     |     |     |
|     |     |   C   | C     |     |     |     |
|     |     |       |       |     |     |     |
|     |     |       |       |     |     |     |

Cada casilla puede estar ocupada por un muro o no, y en este caso, no haber
pasado por ella, ser un camino posible hasta el momento o imposible.

Tipos
  laberinto es vector de n * n casilla

función camino ( ent/sal lab es laberinto,
sal fin es booleano)devuelve nada
inicio
  probar(0, 0, lab, fin)
fin

función probar ( ent x es entero, ent y es entero,
ent/sal lab es laberinto,
sal fin es booleano)
devuelve nada
inicio
  si (x, y) está fuera del laberinto entonces
|     | fin ß falso  |     |     |     |     |     |
| --- | ------------ | --- | --- | --- | --- | --- |
  si no
|     | si estado(lab[x, y]) <> libre entonces  |               |     |     |     |             |
| --- | --------------------------------------- | ------------- | --- | --- | --- | ----------- |
|     |   fin ß falso                           |               |     |     |     |             |
|     | si no                                   |               |     |     |     |             |
|     |   lab[x, y] ß camino                    |               |     |     |     |             |
|     |   si es_salida(x, y) entonces           |               |     |     |     |             |
|     |                                         | fin ß cierto  |     |     |     |             |
|     |                                         |               |     |     |     |  Página 10  |

ADA                          Backtracking y Ramificación y poda

|     |   si no  |                                    |     |              |     |
| --- | -------- | ---------------------------------- | --- | ------------ | --- |
|     |          | probar(x+1,y, lab, fin) //derecha  |     |              |     |
|     |          | si no fin entonces                 |     |  //abajo     |     |
|     |          |   probar(x, y+1, lab, fin)         |     |              |     |
|     |          | finsi                              |     |              |     |
|     |          | si no fin entonces                 |     | //izquierda  |     |
|     |          |   probar(x-1, y, lab, fin)         |     |              |     |
|     |          | finsi                              |     |              |     |
|     |          | si no fin entonces                 |     | //arriba     |     |
|     |          |   probar(x, y-1, lab, fin)         |     |              |     |
|     |          | finsi                              |     |              |     |
|     |          | si no fin entonces                 |     |              |     |
|     |          |   lab[x, y] ß imposible            |     |              |     |
|     |          | finsi                              |     |              |     |
|     |   finsi  |                                    |     |              |     |
|     | finsi    |                                    |     |              |     |
  finsi
fin
|     |     |     |     |     |  Página 11  |
| --- | --- | --- | --- | --- | ----------- |

ADA Backtracking y Ramificación y poda
Ejemplo: Existencia de un ciclo por un vértice
función ExisteCiclo (ent G: Grafo, ent origen: TipoVertice,
ent v: TipoVertice, ent visit: CjtoVertices, sal solución:
boolean): nada
inicio
si (origen == v) Y (visit.Cardinal > 2) entonces
solucion ß True
si no
Ady.Crear
G.Adyacentes (v,Ady)
visit.Insertar (v)
repetir
Ady.Elegir (nodo)
Ady.Borrar (nodo)
si (NO visit.Pertenece(nodo)) O
(nodo==origen) Y (visit.Cardinal>2)) entonces
ExisteCiclo (G,origen,nodo,visit,solucion)
finsi
hasta (solución) O (Ady.CjtoVacio)
finsi
fin
función HayCiclo (ent G:Grafo; ent origen: TipoVertice):
booleano
inicio
Enc ß False
C.Crear
ExisteCiclo(G, origen, origen, C, Enc)
retorna Enc
fin
Otros problemas
- Coloreado de grafos
- Recorrido del caballo de ajedrez
- El problema de la mochila 0-1
Página 12

ADA Backtracking y Ramificación y poda
Ramificación y poda (Branch and Bound)
§ Similar a los esquemas con backtracking, pero se podan los caminos que
se sabe que no van a mejorar la solución actual.
§ Nodo vivo: nodo del espacio de soluciones del que no se han generado aún
todos sus hijos.
§ Nodo muerto: nodo del que no se van a generar más hijos porque:
- No hay más
- No es factible
- No dará una solución mejor que la solución en curso
§ Nodo en curso o en expansión: nodo del que se están generando hijos.
§ Se generan todos los hijos del nodo en curso antes de que cualquier otro
nodo vivo pase a ser el nuevo nodo en curso. (No hay retroceso.) Es necesario
almacenar una lista de nodos vivos.
§ Existen distintas estrategias para elegir el siguiente nodo dentro de la lista
de nodos vivos: FIFO, LIFO, Cola de Prioridad, con función de estimación.
§ Es fundamental encontrar una buena manera de recorrer los nodos para
encontrar rápidamente las soluciones buenas.
Página 13

ADA Backtracking y Ramificación y poda
EXPLICACIÓN:
Se puede decir que las búsquedas en profundidad acaban de explorar los
nodos por orden inverso al de su creación, empleando una pila para almacenar
los nodos que se han generado pero no han sido examinados. Las búsquedas
en amplitud terminan de explorar los nodos en el mismo orden en que son
creados, utilizando una cola para almacenar los nodos que se han generado
pero no han sido examinados aún. Ramificación y poda utiliza cálculos
auxiliares para decidir en cada momento y una cola de prioridad para
almacenar los nodos que se han generado pero no han sido examinados aún
(gestión de nodos vivos), expandiendo en cada momento el nodo vivo “más
prometedor”:
En principio, la solución es expresable en forma de tupla X = (x …x )
1 n
Coste-estimado (X) = cota inferior al coste de la mejor solución alcanzable
desde X.
Coste-real (X) = coste de dicha mejor solución (normalmente este coste no se
conocerá salvo recorriendo todo el subárbol)
coste-estimado (X) £ coste-real (X)
El nodo más prometedor será aquel nodo vivo que tenga un coste estimado
mínimo. Si el coste estimado no es menor que el coste de la mejor solución
obtenida hasta el momento, eso significa que no merece la pena seguir
explorando la rama del árbol.
Página 14

ADA                          Backtracking y Ramificación y poda

| Esquema general: optimista-pesimista (minimización)  |     |     |     |     |     |
| ---------------------------------------------------- | --- | --- | --- | --- | --- |

coste-optimista(X) = cota inferior al coste de la mejor solución alcanzable
desde X (antes coste-estimado (X)).

coste-pesimista(X) = cota superior del coste de la mejor solución alcanzable
desde X.

Por tanto, dichas cotas cumplen:

|     | coste-optimista(X) £ coste-real(X) £ coste-pesimista(X)  |     |     |     |     |
| --- | -------------------------------------------------------- | --- | --- | --- | --- |

El esquema general se muestra en el algoritmo siguiente:

función r-p-mín (T: árbol-estados) dev (sol-mejor: tupla, coste-mejor: valor)
vbles X, Y: nodo, CP: colapr[nodo]
  Y = raíz(T)
  CP = cp-vacía(); añadir (CP, Y)
  coste-mejor = coste-pesimista(Y)
  mientras ¬es-cp-vacía?(CP) Ù coste-optimista(minimo(CP))
£ coste-mejor hacer
  Y = mínimo(CP); eliminar-mín(CP)
  para todo hijo X de Y hacer
|     | si es-solución?(X) entonces                    |                                           |     |     |     |
| --- | ---------------------------------------------- | ----------------------------------------- | --- | --- | --- |
|     |   si coste-real(X) £ coste-mejor entonces      |                                           |     |     |     |
|     |                                                | coste-mejor = coste-real(X); sol-mejor=X  |     |     |     |
|     |   fsi                                          |                                           |     |     |     |
|     | sino                                           |                                           |     |     |     |
|     |   si es-completable?(X) Ù coste-optimista(X)   |                                           |     |     |     |
£coste-mejor
|     |   entonces  |                                               |     |     |     |
| --- | ----------- | --------------------------------------------- | --- | --- | --- |
|     |             | añadir(CP, X)                                 |     |     |     |
|     |             | si coste-pesimista(X) < coste-mejor entonces  |     |     |     |
|     |             |   coste-mejor = coste-pesimista(X)            |     |     |     |
|     |             | fsi                                           |     |     |     |
|     |   fsi       |                                               |     |     |     |
|     | fsi         |                                               |     |     |     |
  finpara
  finmientras
finfunción
|     |     |     |     |  Página 15  |     |
| --- | --- | --- | --- | ----------- | --- |

ADA                          Backtracking y Ramificación y poda

| Ejemplo: Asignación de tareas  |     |     |     |     |     |     |
| ------------------------------ | --- | --- | --- | --- | --- | --- |
En el problema de la asignación, hay que asignar n tareas, de forma que cada
agente  realice  exactamente  una  tarea,  donde  teniendo  en  cuenta  sus
habilidades, realizan en más o menos tiempo cada una ellas. La información
al respecto se recoge en la tabla  T[1..n,  1..n], donde T[i,  j]  representa  el
tiempo  que  el  agente  i  tarda  en  realiza  la  tarea  j.  Se  pide  conocer  la
asignación óptima de tareas de modo que la suma total de tiempos sea
mínima.

SOLUCIÓN:
Las soluciones (permutaciones de {1, ..., n}} se representan mediante tuplas
de la forma (x , x ,…x ) donde x es la tarea asignada al agente i.
|     | 1 2   |   n | i   |     |     |     |
| --- | ----- | --- | --- | --- | --- | --- |

El problema consiste en elegir los trabajos x tales que se minimice:
i
|     |     |     | !! [ ]   |     |     |     |
| --- | --- | --- | -------- | --- | --- | --- |
|     |     |     | $ ""# .  |     |     |     |
"
"=!
Para ello se utilizarán las estimaciones para el esquema optimista-pesimista:

| Optimista:    |     |     |     |     |     |     |
| ------------- | --- | --- | --- | --- | --- | --- |
!
|     |     |     | [ ] !      | [ ] |     |     |
| --- | --- | --- | ---------- | --- | --- | --- |
|     |     | (&) | " = $%&#'( | #   |     |     |
#="+!
Donde rápido[i] = mín{T[i, j] | 1£ j £ n}

Pesimista:
!
|     |     |     | [ ] !     | [ ] |     |     |
| --- | --- | --- | --------- | --- | --- | --- |
|     |     | (%) | " = $%!&' | #   |     |     |
#="+!
Donde lento[i] = máx{T[i, j] | 1£ j £ n}
|     |     |     |     |     |  Página 16  |     |
| --- | --- | --- | --- | --- | ----------- | --- |

ADA                          Backtracking y Ramificación y poda

El cálculo previo de las estimaciones se realiza con la siguiente función:

función pre-cálculo-estimaciones(T[1..n, 1..n] de real+)
dev (opt[0..n], pes[0..n] de real
vbles rápido[1..n], lento[1..n] de real
  para i=1 hasta n hacer //cálculo de los mínimos y máximos por filas
|     | rápido[i] = T[i,1]                    |     |     |
| --- | ------------------------------------- | --- | --- |
|     | lento[i] = T[i,1]                     |     |     |
|     | para j=2 hasta n hacer                |     |     |
|     |   rápido[i] = mín(rápido[i], T[i,j])  |     |     |
|     |   lento[i] = máx(lento[i], T[i,j])    |     |     |
|     | finpara                               |     |     |
  finpara
|   opt[n] = 0; pes[n] = 0    |     | // Cálculo de las estimaciones  |     |
| --------------------------- | --- | ------------------------------- | --- |
  para i=n-1 hasta 0 paso –1 hacer
|     | opt[i] = opt[i+1] + rápido[i+1]  |     |     |
| --- | -------------------------------- | --- | --- |
|     | pes[i] = pes[i+1] + lento[i+1]   |     |     |
  finpara
finfunción

En  cada  nodo,  además  de  la  información  usual  (solución  parcial,  etapa  y
prioridad), se guardará también información sobre el tiempo acumulado y los
trabajos que ya han sido asignados:
tipos
  nodo = reg
|     | sol[1..n] de 1..n  |              |     |
| --- | ------------------ | ------------ | --- |
|     | k: 0..n            |              |     |
|     | tiempo: real       |              |     |
|     | tiempo-opt: real   | //prioridad  |     |
asignado[1..n] de boolean
freg
ftipos
|     |     |     |  Página 17  |
| --- | --- | --- | ----------- |

ADA                          Backtracking y Ramificación y poda

El algoritmo siguiendo el esquema general es el siguiente:

función asignaciones (T[1..n, 1..n] de real)
dev (sol-mejor[1..n] de 1..n, tiempo-mejor: real)
vbles X, Y: nodo, CP: colapr[nodo], opt[0..n], pes[0..n] de real
  (opt, pes) = pre-cálculo-estimaciones(T)
  // generamos la raíz
  Y.k = 0; Y.asignado[1..n]=[falso]
  Y.tiempo = 0; Y.tiempo-opt = opt[0]
  C = cp-vacía(); añadir (CP, Y)
  Tiempo-mejor = pes[0]
mientras ¬es-cp-vacía?(CP) Ù mínimo(CP).tiempo-opt
£ tiempo-mejor hacer
Y = mínimo(CP); eliminar-mín(CP)
// generamos los hijos de Y
X.k = Y.k +1; X.sol = Y.sol; X.asignado = Y.asignado
para t = 1 hasta n hacer
si ¬X.asignado[t] entonces
X.sol[X.k] = t; X.asignado[t] = cierto
|     |   X.tiempo = Y.tiempo + T[X.k, t]          |                                                 |     |     |
| --- | ------------------------------------------ | ----------------------------------------------- | --- | --- |
|     |   X.tiempo-opt = X.tiempo + opt[X.k]       |                                                 |     |     |
|     |   si X.tiempo-opt £ tiempo-mejor entonces  |                                                 |     |     |
|     |                                            | si X.k = n entonces                             |     |     |
|     |                                            |     sol-mejor = X.sol; tiempo-mejor = X.tiempo  |     |     |
|     |                                            | sino                                            |     |     |
|     |                                            |     añadir(CP, X)                               |     |     |
|     |                                            |     tiempo-mejor = mín(tiempo-mejor,            |     |     |
X.tiempo+pes[X.k])
|     |                          | fsi  |     |     |
| --- | ------------------------ | ---- | --- | --- |
|     |   fsi                    |      |     |     |
|     |   X.asignado[t] = falso  |      |     |     |
|     | fsi                      |      |     |     |
     fpara
fmientras
finfunción

|     |     |     |     |  Página 18  |
| --- | --- | --- | --- | ----------- |
