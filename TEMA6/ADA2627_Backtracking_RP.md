Tema 06
Backtracking y
Ramificación y Poda

Contenidos
Ø INTRODUCCIÓN
ØDIVIDE Y VENCERÁS (DIVIDE AND CONQUER)
ØESQUEMA GENERAL
ØEJEMPLOS
ØALGORITMOS VORACES O ÁVIDOS (GREEDY ALGORITHMS)
ØESQUEMA GENERAL
ØEJEMPLO
ØBÚSQUEDA CON RETROCESO: VUELTA ATRÁS (BACKTRACKING)
ØESQUEMA GENERAL (UNA SOLUCIÓN)
ØEJEMPLOS
ØPROGRAMACIÓN DINÁMICA
ØESQUEMA GENERAL
ØEJEMPLOS
ØOTROS PROBLEMAS
Bibliografía :
vG. Brassard, P. Bratley: “Fundamentos de Algoritmia”. Ed. Prentice Hall, 1997.
vGuerequeta y Vallecillo: “Técnicas de diseño de algoritmos”, Univ. Málaga 1999.
vCormen et als.: “Introduction to algorithms”, MIT Press, Mc Graw Hill, 2001.
Contenidos

Vuelta atrás
Búsqueda con retroceso (Backtracking):
v
Se utiliza para resolver problemas donde la solución se pueda
v
expresar como una secuencia de decisiones.
Se generan todas las secuencias de forma sistemática y organizada
v
Es un método exhaustivo de prueba y error: Se hace un recorrido en
v
profundidad del espacio o árbol de búsqueda. Cuando se encuentra
con un camino acabado o por el que no se puede continuar, el
algoritmo retrocede, y lo intenta por otro camino
Si existe solución, se encuentra
v
Coste exponencial en el caso peor
v
El algoritmo puede buscar:
v
Una solución cualquiera
v
Todas las soluciones
v
La mejor de todas las soluciones
v

Esquema general
Si se busca sólo una solución:
v
Función VueltaAtrás (etapa) : boolean
inicio
éxito ß Falso
IniciarOpciones
repetir
SeleccionarNuevaOpción
si Aceptable entonces
AnotarOpción
si SoluciónCompleta entonces
éxito ß Verdadero
si no
éxitoßVueltaAtrás (etapa_siguiente)
si NO éxito entonces
CancelarAnotación
finsi
finsi
finsi
hasta (éxito) O (ÚltimaOpción)
retorna éxito
fin

Ejemplo:Las n reinas
Problema: Colocar n reinas en un tablero de ajedrez sin que se den jaque.
v
Supongamos n = 8.
Dos reinas se dan jaque si comparten fila, columna o diagonal.
v
Diferentes estrategias:
v
&"##
$ !
$ !
Fuerza bruta: = 4426165368 (si n = 8)
v !
% "
Como dos reinas no pueden estar en la misma fila, la solución puede
v
plantearse como una tupla (x , ..., x ) en la que x es la columna en la que se
1 n i
coloca la reina que está en la fila i. Si n = 8, 88 = 16777216
Como dos reinas no pueden estar en la misma columna, todas las posibles
v
soluciones son permutaciones de la tupla (1, 2, ..., n). Si n=8, 8! = 40320
Pero tampoco es necesario generarlas todas (por ejemplo, cualquier solución
v
que empiece por (1, 2, ....) no son válidas)

Ejemplo:Las n reinas
Una posible solución de las 92 posibles para 8-reinas: (4,6,8,2,7,1,3,5)
v
| 1 2 | 3 4 | 5 6 | 7 8 |
| --- | --- | --- | --- |
| 1   | R   |     |     |
| 2   |     | R   |     |
| 3   |     |     | R   |
4 R
| 5   |     |     | R   |
| --- | --- | --- | --- |
6 R
| 7   | R   |     |     |
| --- | --- | --- | --- |
| 8   |     | R   |     |

Ejemplo:Las n reinas
Organización en árbol del espacio de soluciones para n = 4.
v
El espacio de soluciones está definido por todos los caminos desde
v
la raíz a las hojas (4! configuraciones). El árbol no se construye
explícitamente, sino implícitamente mediante las llamadas
recursivas del algoritmo.

Ejemplo:Las n reinas

Ejemplo:Las n reinas
función nreinas (ent k: entero, ent/sal sol:
vector[1..n] de entero): nada
{sol[1..k-1] están bien colocadas}
inicio
para i de 1 a n hacer
sol[k] ß i
si posible(k, sol) entonces
si k == n entonces
escribir (sol)
si no
nreinas(k+1, sol)
finsi
finsi
finpara
Fin
Llamada inicial: nreinas(1, sol)
v

Ejemplo:Las n reinas
Posible: Devuelve Verdadero sólo si se puede colocar una reina en la
v
fila k y en la columna x[k], con las k-1 reinas colocadas en la posición
indicada en x.
función posible(k:entero,x:vector[1..n]de entero):
boolean
inicio
i ß 1
jaque ß falso
mientras (i < k) Y (NO jaque) hacer
si (x[i]==x[k]) O (abs(x[i]-x[k])==abs(i-k))
entonces
jaque ß verdadero
si no
i ß i + 1
finsi
finmientras
retorna (NO jaque)
fin

En .java
public class NReinas {
static int tamanio;
static int [ ] sol= new int [24];
private static boolean posible (int K )
{ int i=0;
boolean jaque= false;
while(i<k && !jaque) {
if((NReinas.sol[i] == NReinas.sol[k]) ||
(Math.abs(NReinas.sol[i] - NReinas.sol[k]) == Math.abs(i-
k)))
jaque=true;
else i++;
}
return !jaque
}
private static void mostrar() {
for(int i= 0;i<tamanio;i++) {
System.out.print(NReinas.sol[i]+” , “); }
System.out.println();
}

En .java
private static int VueltAtras ( int etapa)
{
for(int op=0; op< tamanio; op++) {
NReinas.sol[etapa]= op;
if (posible(etapa, sol){
if (etapa== tamanio-1)
mostrar();
else VueltAtras( etapa +1);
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

Ejemplo: El Ministerio
El Ministro decide hacer trabajar a sus n funcionarios,
Distribuye el trabajo en n tareas, para repartir una a cada funcionario.
Todos los funcionarios son capaces de hacer cualquier trabajo, aunque
unos lo hacen de forma más eficiente que otros.
Ha hecho un cuadrante, (una matriz) E tal que E[i,j] representa la
eficiencia con la que el funcionario i realiza el trabajo j.
El Ministro desea conocer la asignación óptima de estos n trabajos a
los n funcionarios (una tarea para cada uno) de tal modo que la
suma total de eficacias sea máxima.
1 2 3 4
1
10 8 10 8
2
1 3 4 6
3
5 6 5 9
Solución: 1, 2, 4, 3. Eficiencia total=25.
4
2 1 3 3

Ejemplo: El Ministerio
| 1   | 2   | 3   | 4   |
| --- | --- | --- | --- |
1
| 10  | 8   | 10  | 8   |
| --- | --- | --- | --- |
2
| 1   | 3   | 4   | 6   |
| --- | --- | --- | --- |
3
| 5   | 6   | 5   | 9   |
| --- | --- | --- | --- |
4
| 2   | 1   | 3   | 3   |
| --- | --- | --- | --- |
Solución: 1, 2, 4, 3. Eficiencia total=25.

Ejemplo: El Ministerio (Solución)
void vueltaatras(matriz E, solucion &S, solucion &Mejor, int k) {
int op; // opciones en la etapa k: todas las tareas
for (op = 0; op < N; op++) { //se prueban todas las opciones
if (!existe(op, S, k)) { // si aceptable
S[k] = op; // anotar opción
if (k == N-1) { // si solución completa
if (eficienciasolucion(S, T)>eficienciasolucion(Mejor, T)){
cout << "La solución es mejor:" <<endl;
actualizarmejorsolucion(Mejor, S);
}
escribirsolucion(S, T);
}
else { // no esta completa, hay que continuar
vueltaatras(T, S, Mejor, k+1);
}
}
}
}

Ejemplo: Ciclos hamiltonianos
Problema: encontrar todos los ciclos hamiltonianos de un grafo.
v
Representamos la solución como un vector de vértices.
v

Ejemplo: Ciclos hamiltonianos
En el vector solución (x , ...., x ), x representa el vértice
v
1 n i
visitado en i-ésimo lugar en el ciclo.
Supongamos x , ...., x ya están asignados. Diferentes
v
1 k-1
casos a considerar:
k=1: x podría ser cualquiera de los n vértices.
v
1
Lo fijamos, x =1.
1
1<k<n: x puede ser cualquier vértice no visitado (x ... x ) y que
v
k 1 k-1
esté conectado con un arco con x .
k-1
k = n: x sólo puede ser el vértice que queda sin visitar y debe
v
n
estar conectado con x y
1 xn-1

Ejemplo: Ciclos hamiltonianos
| función                     | hamiltoniano | (ent | k: entero, ent/sal | x: solución |
| --------------------------- | ------------ | ---- | ------------------ | ----------- |
| ent adyac: matrizady): nada |              |      |                    |             |
inicio
repetir
// se genera el siguiente valor legal para el
| // k-ésimo | vértice del camino |     |     |     |
| ---------- | ------------------ | --- | --- | --- |
siguientev (x, k)
| si  | x[k] != 0 entonces |     |     |     |
| --- | ------------------ | --- | --- | --- |
si k == n entonces
|     | escribirsolución |     | (x) |     |
| --- | ---------------- | --- | --- | --- |
si no
hamiltoniano(k+1, x, adyac)
finsi
finsi
•Llamada a la función:
| hasta | x[k] == 0 |     |     |     |
| ----- | --------- | --- | --- | --- |
x[1] ß 1
fin
para i de 2 a n hacer
x[i] ß 0
finpara
hamiltoniano(2, x, ady)

Ejemplo: Ciclos hamiltonianos
función siguientev (ent/sal x: sol, ent k: entero, ent adyac: matrizady):
v
nada
Precondición: { x[1]...x[k-1] es un camino de k-1 vértices distintos. Si
v
x[k] = 0, es que no se ha asignado todavía ningún vértice. }
Postcondición: {x[k] toma el valor del siguiente vértice (en orden
v
ascendente) que cumple:
- No aparece en x[1].. x[k-1]
v
- Está conectado con x[k-1].
v
- Si k == n, además estará conectado a x[1].
v
Si no hay ningún vértice que cumpla eso, x[k] vale 0}
v

Ejemplo: Ciclos hamiltonianos
funciónn siguientev (ent/sal x: sol, ent k: entero, ent adyac:
matrizady): nada
inicio
repetir
Seleccionar siguiente opción aceptable
x[k] ß (x[k]+1)%(n+1)
si x[k] != 0 entonces
encontrado ß falso
si adyac[x[k-1], x[k]] entonces
j ß 1
encontrado ß verdadero
mientras (j <= k-1) Y encontrado hacer
si x[j] == x[k] entonces encontrado ß falso
si no j ß j + 1
finsi
finmientras
si encontrado entonces
si (k == n) Y NO adyac[x[n], 1] entonces
encontrado ß falso
finsi
finsi
finsi
finsi
hasta (x[k]==0) O (encontrado)
fin

Ejemplo: Ciclos hamiltonianos
Actividad:
v
En grupos de tres, responder:
v
Con respecto al algoritmos visto:
v
¿Se generan todos los posibles ciclos hamiltonianos?
v
¿Se obtiene el ciclo hamiltoniano óptimo?
v
¿Se te ocurren modificaciones para hacerlo más eficiente?
v
¿Se te ocurren modificaciones para conseguir el óptimo?
v

Ejemplo: Ciclos hamiltonianos
| función                      | hamiltoniano | (ent | k: entero, ent/sal |                             | x: solución,  |     |     |
| ---------------------------- | ------------ | ---- | ------------------ | --------------------------- | ------------- | --- | --- |
| ent/sal solmejor: solución,  |              |      |                    | ent adyac: matrizady): nada |               |     |     |
inicio
repetir
// se genera el siguiente valor legal para el
| // k-ésimo | vértice del camino |     |     |     |     |     |     |
| ---------- | ------------------ | --- | --- | --- | --- | --- | --- |
siguientev (x, k)
| si  | x[k] != 0 entonces |     |     |     |     |     |     |
| --- | ------------------ | --- | --- | --- | --- | --- | --- |
si k == n entonces
Si mejora(x, solmejor) entonces
copiar(x, solmejor)
finsi
si no
hamiltoniano(k+1, x, adyac)
finsi
•Llamada a la función:
finsi
| hasta | x[k] == 0 |     | x[1] ß                | 1; solmejor[1] <- |                  | 0   |     |
| ----- | --------- | --- | --------------------- | ----------------- | ---------------- | --- | --- |
| fin   |           |     | para i de 2 a n hacer |                   |                  |     |     |
|       |           |     |                       | x[i] ß            | 0; solmejor[i]<- |     | 0   |
finpara
hamiltoniano(2, x, ady)

Ejemplo: Laberinto
Nos encontramos en una entrada de un laberinto y hay que intentar encontrar
v
una salida
Representación: matriz de dimensión n x n marcadas como libre u ocupada
v
(pared). Entrada: (1, 1). Salida: (n, n)
C
Algoritmo con backtracking:
vSe marcará en la matriz un camino solución
C C I
vSi por un camino se llega a una casilla desde
C I la que es imposible continuar, volverá hacia
atrás y buscará otro camino
C I I
vHay que marcar las casillas (I ó C) por donde
se ha pasado para evitar meterse varias veces
C
en el mismo sitio, dar vueltas, etc.
vCada casilla puede estar ocupada por un
C C
muro o no, y en este caso, no haber pasado por
ella, ser un camino posible hasta el momento o
imposible.

Ejemplo: Laberinto
función probar ( ent x es entero, ent y es entero, ent/sal lab es laberinto,
sal fin es booleano)devuelve nada
inicio
si (x, y) está fuera del laberinto entoncesfin ß falso
si no
si estado(lab[x, y]) <> libre entoncesfin ß falso
si no lab[x, y] ß camino
si es_salida(x, y) entonces fin ß cierto
si no
probar(x+1,y, lab, fin) //derecha
si no fin entonces //abajo
probar(x, y+1, lab, fin)
finsi
si no fin entonces //izquierda
probar(x-1, y, lab, fin)
finsi
si no fin entonces //arriba
probar(x, y-1, lab, fin)
finsi
si no fin entonces
lab[x, y] ß imposible
finsi
finsi
finsi
finsi
fin

Ejemplo: Existencia de un ciclo por un vértice
función ExisteCiclo (ent G: Grafo, ent origen: TipoVertice,
ent v: TipoVertice, ent visit: CjtoVertices,
sal solución: boolean): nada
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

Ejemplo: Existencia de un ciclo por un vértice
| función | HayCiclo | (ent | G:Grafo; ent | origen: TipoVertice):  |
| ------- | -------- | ---- | ------------ | ---------------------- |
booleano
inicio
|   Enc | ß False |     |     |     |
| ----- | ------- | --- | --- | --- |
C.Crear
ExisteCiclo(G, origen, origen, C, Enc)
| retorna | Enc |     |     |     |
| ------- | --- | --- | --- | --- |
fin

Otros problemas
Coloreado de grafos
v
Recorrido del caballo de ajedrez
v
El problema de la mochila 0-1
v
Resolver el SUDOKU
v
La regla del carpintero
v
…..
v

Contenidos
Ø INTRODUCCIÓN
ØDIVIDE Y VENCERÁS (DIVIDE AND CONQUER)
ØESQUEMA GENERAL
ØECUACIÓN DE RECURRENCIA. COSTE
ØEJEMPLOS
ØALGORITMOS VORACES O ÁVIDOS (GREEDY ALGORITHMS)
ØESQUEMA GENERAL
ØEJEMPLOS
ØBÚSQUEDA CON RETROCESO: VUELTA ATRÁS (BACKTRACKING)
ØESQUEMA GENERAL (UNA SOLUCIÓN)
ØEJEMPLOS
ØRAMIFICACIÓN Y PODA (BRANCH AND BOUND)
ØESQUEMA GENERAL: OPTIMISTA-PESIMISTA
(MINIMIZACIÓN)
ØEJEMPLOS
ØPROGRAMACIÓN DINÁMICA
ØESQUEMA GENERAL
ØEJEMPLOS
ØOTROS PROBLEMAS
Bibliografía :
vG. Brassard, P. Bratley: “Fundamentos de Algoritmia”. Ed. Prentice Hall, 1997.
vGuerequeta y Vallecillo: “Técnicas de diseño de algoritmos”, Univ. Málaga
1999.
Contenidos
vCormen et als.: “Introduction to algorithms”, MIT Press, Mc Graw Hill, 2001.

Ramificación y poda
Branch and Bound
v
Similar a los esquemas con backtracking, pero se podan los caminos que se
v
sabe que no van a mejorar la solución actual.
Nodo vivo: nodo del espacio de soluciones del que no se han generado aún
v
todos sus hijos.
Nodo muerto: nodo del que no se van a generar más hijos porque:
v
No hay más
n
No es factible
n
No dará una solución mejor que la solución en curso
n
Nodo en curso o en expansión: nodo del que se están generando hijos.
v
Es fundamental encontrar una buena manera de recorrer los nodos vivos
v
para encontrar las soluciones buenas de forma eficiente.
Se generan todos los hijos del nodo en curso antes de que cualquier otro
v
nodo vivo pase a ser el nuevo nodo en curso (no hay retroceso.) Es necesario
almacenar una “lista” de nodos vivos.
Ramificación y poda

Ramificación y poda
Gestión de nodos vivos:
v
Estrategias para elegir el siguiente nodo dentro de la lista de nodos vivos:
v
FIFO, LIFO, Cola de Prioridad, con función de estimación de la prioridad.
Las búsquedas en profundidad acaban de explorar los nodos por orden
v
inverso al de su creación,
Empleando una pila para almacenar los nodos que se han generado
v
pero no han sido examinados.
Las búsquedas en amplitud terminan de explorar los nodos en el mismo
v
orden en que son creados,
Utilizan una cola para almacenar los nodos que se han generado pero
v
no han sido examinados aún.
Las búsquedas por prioridad necesitan cálculos auxiliares para decidir en
v
cada momento, cuál es el nodo vivo más prioritario.
Ramificación y poda

Ramificación y poda
Las búsquedas por prioridad necesitan cálculos auxiliares para decidir en
v
cada momento
Utilizan una cola de prioridad para almacenar los nodos que se han
v
generado pero no han sido examinados (gestión de nodos vivos),
expandiendo en cada momento el nodo vivo “más prometedor”:
coste-optimista(X) = cota inferior al coste de la mejor solución alcanzable
v
desde X (antes coste-estimado (X)).
coste-pesimista(X) = cota superior del coste de la mejor solución alcanzable
v
desde X.
Coste-real (X) = coste de dicha mejor solución (normalmente este coste no se
v
conocerá salvo recorriendo todo el subárbol)
Por tanto, dichas cotas cumplen:
v
coste-optimista(X) £ coste-real(X) £ coste-pesimista(X)
El nodo más prometedor será aquel nodo vivo que tenga un coste estimado
v
mínimo. Si el coste estimado no es menor que el coste de la mejor solución
obtenida hasta el momento, eso significa que no merece la pena seguir
explorando la rama del árbol.
Ramificación y poda

Ramificación y poda
Esquema general: optimista-pesimista (minimización)
v
función r-p-mín (T: árbol-estados) dev (sol-mejor: tupla,
coste-mejor: valor)
vbles X, Y: nodo, CP: colapr[nodo]
Y = raíz(T)
CP = cp-vacía(); añadir (CP, Y)
coste-mejor = coste-pesimista(Y)
mientras ¬es-cp-vacía?(CP) Ù
coste-optimista(minimo(CP)) £ coste-mejor hacer
Y = mínimo(CP); eliminar-mín(CP)
para todo hijo X de Y hacer
si es-solución?(X) entonces
si coste-real(X) £ coste-mejor entonces
coste-mejor = coste-real(X); sol-mejor=X
fsi
sino
si es-completable?(X) Ù
coste-optimista(X)£coste-mejor entonces
añadir(CP, X)
si coste-pesimista(X) < coste-mejor entonces
coste-mejor = coste-pesimista(X)
fsi
fsi
fsi
finpara
finmientras
finfunción
Ramificación y poda

Ramificación y poda
Ejemplo: Asignación de tareas
v
En el problema de la asignación, hay que
asignar n tareas, de forma que cada agente
realice exactamente una tarea, donde
teniendo en cuenta sus habilidades, realizan
en más o menos tiempo cada una ellas. La
información al respecto se recoge en la tabla
T[1..n, 1..n], donde T[i, j] representa el tiempo
que el agente i tarda en realiza la tarea j. Se
pide conocer la asignación óptima de tareas
de modo que la suma total de tiempos sea
mínima.
Ramificación y poda

Ramificación y poda
v SOLUCIÓN:
Las soluciones (permutaciones de {1, ..., n}) se representan mediante tuplas de la
forma
| (x , x , … x | ) donde x |     | es la tarea asignada al agente i. |     |     |     |     |     |     |     |
| ------------ | --------- | --- | --------------------------------- | --- | --- | --- | --- | --- | --- | --- |
| 1 2          | n         | i   |                                   |     |     |     |     |     |     |     |
!
|     |     |     |     |     |     |     |     | !   | [   | ]   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
El problema consiste en elegir los trabajos xi tales que se minimice:
|     |     |     |     |     |     |     |     |     | $   | "" # |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- |
"
"=!
Para ello se utilizarán las estimaciones para el esquema optimista-pesimista:
!
|             |     | [     | ]   |        | [ ] |     |     |     |     |     |
| ----------- | --- | ----- | --- | ------ | --- | --- | --- | --- | --- | --- |
| Optimista:  |     |       | !   |        |     |     |     |     |     |     |
| v           |     | (&) " | =   | $%&#'( | #   |     |     |     |     |     |
|             |     |       |     |        |     |     | 1 2 | 3   | 4   | 5   |
#="+!
|     |     |     |     |     |     | A   | 11 17 | 8   | 16  | 20  |
| --- | --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- |
donde rápido[i] = mín{T[i, j] | 1£j £n}
|     |     |     |     |     |     | B   | 9 7 | 12  | 6   | 15  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
v Pesimista:
!
|     |     | [   | ]   |     | [ ] |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
!
|     |     | (%) | " = | $%!&' | #   | C   | 13 16 | 15  | 12  | 16  |
| --- | --- | --- | --- | ----- | --- | --- | ----- | --- | --- | --- |
#="+!
|     |     |     |     |     |     | D   | 21 24 | 17  | 28  | 26  |
| --- | --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- |
donde lento[i] = máx{T[i, j] | 1£j £n}
|     |     |     |     |     |     | E   | 14 10 | 12  | 11  | 15  |
| --- | --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- |
Ramificación y poda

Ramificación y poda
v El cálculo previo de las estimaciones se realiza con la siguiente función:
| función | pre-cálculo-estimaciones(T[1..n, 1..n] de |     |                          | real+)  |
| ------- | ----------------------------------------- | --- | ------------------------ | ------- |
|         |                                           | dev | (opt[0..n], pes[0..n] de | real    |
| vbles   | rápido[1..n], lento[1..n] de              |     | real                     |         |
para i=1 hasta n hacer //cálculo de los mínimos y máximos por filas
rápido[i] = T[i,1]
    lento[i] = T[i,1]
|     | para j=2 hasta | n hacer |     |     |
| --- | -------------- | ------- | --- | --- |
rápido[i] = mín(rápido[i], T[i,j])
lento[i] = máx(lento[i], T[i,j])
    finpara
finpara
| opt[n] = 0; pes[n] = 0   |             |        | // Cálculo de las estimaciones |     |
| ------------------------ | ----------- | ------ | ------------------------------ | --- |
| para                     | i=n-1 hasta | 0 paso | –1 hacer                       |     |
opt[i] = opt[i+1] + rápido[i+1]
    pes[i] = pes[i+1] + lento[i+1]
  finpara
finfunción
Ramificación y poda

Ramificación y poda
En cada nodo, además de la información usual
(solución parcial, etapa y prioridad), se guardará
también información sobre el tiempo acumulado y
los trabajos que ya han sido asignados:
tipos
nodo = reg
sol[1..n] de 1..n
k: 0..n
tiempo: real
tiempo-opt: real //prioridad
asignado[1..n] de boolean
freg
ftipos
Ramificación y poda

Ramificación y poda
función asignaciones (T[1..n, 1..n] de real)  para t = 1 hasta n hacer
| dev | (sol-mejor[1..n] de | 1..n,  | si ¬X.asignado[t] entonces |     |
| --- | ------------------- | ------ | -------------------------- | --- |
tiempo-mejor: real) X.sol[X.k] = t; X.asignado[t] = cierto
vbles X, Y: nodo, CP: colapr[nodo],
X.tiempo = Y.tiempo + T[X.k, t]
opt[0..n], pes[0..n] de real
X.tiempo-opt = X.tiempo + opt[X.k]
(opt, pes) = pre-cálculo-estimaciones(T) si
X.tiempo-opt £ tiempo-mejor entonces
// generamos la raíz
si X.k = n entonces
Y.k = 0; Y.asignado[1..n]=[falso]
sol-mejor = X.sol;
| Y.tiempo = 0; Y.tiempo-opt = opt[0] |                    |     |     | tiempo-mejor = X.tiempo          |
| ----------------------------------- | ------------------ | --- | --- | -------------------------------- |
| C = cp-vacía(); añadir (CP, Y)      |                    |     |     | sino                             |
| Tiempo-mejor = pes[0]               |                    |     |     | añadir(CP, X)                    |
| mientras                            | ¬es-cp-vacía?(CP)  |     |     | tiempo-mejor = mín(tiempo-mejor, |
Ùmínimo(CP).tiempo-opt
X.tiempo+pes[X.k])
| £                                | tiempo-mejor hacer |     |     | fsi |
| -------------------------------- | ------------------ | --- | --- | --- |
| Y = mínimo(CP); eliminar-mín(CP) |                    |     | fsi |     |
// generamos los hijos de Y
X.asignado[t] = falso
X.k = Y.k +1; X.sol = Y.sol;
fsi
X.asignado = Y.asignado
fpara
fmientras
finfunción
Ramificación y poda
