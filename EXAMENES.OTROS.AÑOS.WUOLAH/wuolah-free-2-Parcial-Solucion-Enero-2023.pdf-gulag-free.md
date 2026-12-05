Análisis y diseño de Algoritmos

2º parcial

16 enero 2023

Problema 1: La próxima pandemia

(3,5 puntos)

Con  la  pandemia  actual  de  coronavirus  se  ha  visto  la  necesidad  de  conocer  y  controlar  los  contactos  entre  las
personas para evitar la difusión de las enfermedades contagiosas.

Un hospital ha recopilado una serie de datos sobre contactos estrechos y contagios en un periodo de tiempo y te
piden ayuda para, a partir de esos datos, responder a algunas preguntas.

Los datos son los siguientes:

-  Tienen datos de N personas
-  Cada persona está identificada por un número
-  Un  listado  de  P  pares (i, j)  que indican  que  la  persona  i pudo contagiar  a la persona j.  No hay certeza
absoluta, y por eso una persona puede aparecer como contagiada por varias personas. Por ejemplo, podemos
tener los pares (1, 3) y (2, 3).

a)  Elegir,  caracterizar  y justificar  el  TAD  más  apropiado  para  modelar esta  información, de  forma  que  se

pueda responder a las siguientes preguntas. (2 puntos)

b)  En las enfermedades contagiosas siempre se habla del paciente 0, la primera persona de una cadena de

contagios que no se sabe cómo se contagió, pero que se sabe que contagiaron a otras.

Explicar cómo se pueden caracterizar los pacientes 0 de este conjunto de datos y qué habría que

hacer para saber el número de pacientes 0 que hay en este conjunto de datos. (2 puntos)

c)  También es muy importante saber si hay gente que ha generado más o menos contagios directos e indirectos

(por medio de personas a las que se ha contagiado).

Dada una persona, queremos saber a cuántas personas ha podido contagiar, bien directamente o a partir de
cadenas de contagio.

Explicar cómo se calcularía este número de dos formas distintas. (2 puntos)

d)  También es importante conocer la cadena de contactos más corta que ha podido provocar que una persona

x contagie a otra y.

Dadas dos personas x e y, queremos saber el número mínimo de contactos de la cadena de contagios que se
inicia en x y termina en y.

Explicar cómo se calcularía este número de dos formas distintas. (2 puntos)

e)  Implementar un algoritmo para calcular lo que se pide en uno de los apartados b, c o d. (2 puntos)

a)  Elegir, caracterizar y justificar el TAD más apropiado para modelar esta información, de forma que

se pueda responder a las siguientes preguntas.

El problema nos plantea guardar información para conocer y controlar los contactos entre las personas para
evitar la difusión de enfermedades contagiosas.

Un grafo es el tipo de datos más adecuado para modelar este problema, ya que sirve para almacenar elementos
y relacionarlos (en este caso “pudo contagiar a”). A continuación, detallamos las características de este grafo
G(V,E):

  V  (conjunto  de  vértices):  conjunto  formado  por  las  personas  denominadas  “contacto  estrecho”  o

“contagio”.

  E  (conjunto  de  aristas):  conjunto  formado  por  las  relaciones  entre  los  vértices.  En  el  enunciado  nos
mencionan que “la persona i pudo contagiar a la persona j”, por tanto, existirá una arista dirigida entre
el vértice i y el vértice j.

  Será un grafo dirigido. El enunciado hace hincapié en que “una persona i pudo contagiar a una persona
j”, pero que no existe certeza absoluta en que la persona j haya podido contagiar a la persona i.  Por
tanto, las aristas se representarán como un par ordenado (i,j).

  Será un grafo no-etiquetado o no-valuado. En la relación de contagio entre dos personas (arista) no es
necesario almacenar ningún valor. Por comodidad, etiquetaremos con valor 1 cuando exista un “contagio”
y con valor 0 en caso contrario; de esta forma, podremos responder correctamente a los diferentes
enunciados.

  Será un grafo, posiblemente cíclico. Es posible encontrar ciclos de contagios, por ejemplo, la persona i
pudo contagiar a la persona j, la persona j pudo contagiar a la persona k, y la persona k pudo contagiar
a la persona i.

  No tiene por qué ser un grafo fuertemente conexo. No es posible asegurar que exista una “cadena de

contagio” (camino) desde cualquier persona a cualquier otra persona.

Veamos un ejemplo:

El TAD Grafo puede implementarse de tres formas: (i) lista de arcos, (ii) matriz de adyacencia o (iii) listas
de adyacencias. El resto de apartados del ejercicio se ven claramente condicionados por la decisión tomada.
En este caso, se utilizará la implementación: matriz de adyacencia.

b)  En las enfermedades contagiosas siempre se habla del paciente 0, la primera persona de una cadena

de contagios, que no se sabe cómo se contagió, pero que se sabe que contagió a otras.

Explicar cómo se pueden caracterizar los pacientes 0 de este conjunto de datos y qué habría que
hacer para saber el número de pacientes 0 que hay en este conjunto de datos.

Los pacientes 0 son aquellas personas que han iniciado una cadena de contagios; por tanto, en nuestro Grafo
los identificaremos como aquellos vértices con grado de entrada (aristas incidentes) igual a cero y grado de
salida (aristas adyacentes) mayor que cero. Si no se sabe quién lo contagión no tendrá ninguna arista entrante,
si inició una o varias cadena/s de contagios tendrá grado de salida mayor que 0.

En  nuestra  implementación,  para  saber  el  número  de  pacientes  0  que  hay,  recorreremos  la  matriz  de
adyacencia y contamos, para cada vértice el número de aristas incidentes (columnas, grado de entrada) y el
número de aristas adyacentes (filas, grado de salida).

Para  cada  casilla  en  la  matriz:  if  (Ady[fila][columna]  ==1)  incrementar  en  1  GradoSalida[fila]  y
GradoEntr[columna]. Así, para cada vértice V sabremos su grado de entrada y de salida.
En caso de cumplir la condición de ser paciente 0 (grado-entrada = 0 y grado-salida > 0), incrementamos un
contador de pacientes.
La complejidad será O(|V|2)
En nuestro ejemplo, encontramos 3 pacientes 0: persona1, persona9 y persona13. Podría haberse considerado
también a la persona15; sin embargo, ésta no ha contagiado aún a nadie, por tanto no ha iniciado una cadena
de contagio.

c)  También es muy importante saber si hay gente que ha generado más o menos contagios directos e

indirectos (por medio de personas a las que se ha contagiado).

Dada una persona, queremos saber a cuántas personas ha podido contagiar, bien directamente o a
partir de cadenas de contagio.

Explicar cómo se calcularía este número de dos formas distintas. (2 puntos)

Podría hacerse con un recorrido sobre el grafo, tanto en profundidad como en anchura. En ambos casos, se
parte  de  un  vértice  (persona  de  la  cuál  queremos  saber  a  cuántas  personas  ha  podido  contagiar  directa  o
indirectamente) y, dependiendo de la estrategia (profundidad o anchura), se van anotando en un conjunto de
visitados, aquellos vértices (personas) que son accesibles desde el mismo. Finalmente, se contaría el número
de vértices visitados y se restaría uno (vértice de partida).

La principal diferencia entre el recorrido en anchura y profundidad radica en el orden de visita de los vértices,
ya que el conjunto de visitados es idéntico. Por un lado, el recorrido en profundidad inicia en el vértice dado
y continúa recursivamente a través de vértices adyacentes en la medida de lo posible hasta llegar a un vértice
sin  nodos  adyacentes  no  visitados.  Por  otro  lado,  el  recorrido  en  anchura  visita  en  primer  lugar  todos  los
vértices adyacentes del mismo nivel antes de continuar con el siguiente nivel, para ello, hace uso de una cola.

Ambos recorridos tienen la misma complejidad temporal O(|V|2) con nuestra implementación con matriz de
adyacencia. Es así porque los dos recorridos se basan en las aristas del grafo, y como máximo, el grafo puede
tener V(V-1) aristas.

Otra respuesta aceptable, aunque no tan correcta, sería: Aplicando cualquiera de los dos algoritmos que nos
permiten obtener la matriz de cierre transitivo A+, es decir, “Multiplicación de matrices” o el algoritmo de
“Warshall”. Desechamos el algoritmo de “Multiplicación de Matrices” debido a su alta complejidad (O(|V|4)),
pero  es  aceptable  aplicar  el  de  “Warshal”,  aunque  tenga  complejidad  O(|V|3)  porque  una  vez  obtenida  la
matriz, se puede mantener almacenada para sucesivas consultas posteriores. La fila i-ésima de la matriz de
cierre transitivo nos informa de todos los vértices accesibles desde el vértice i.

d)  También es importante conocer la cadena de contactos más corta que ha podido provocar que una

persona x contagie a otra y.
Dadas dos personas x e y, queremos saber el número mínimo de contactos de la cadena de contagios
que se inicia en x y termina en y.
Explicar cómo se calcularía este número de dos formas distintas.

Se puede calcular la cadena de contagios más corta con los algoritmos de  Floyd o Dijkstra. Por un lado, el
algoritmo  de  Floyd  calcula  los  caminos  más  cortos  entre  todos  los  pares  de  vértices  del  grafo,  con  una
complejidad O(|V|3). Por otro, el algoritmo de Dijkstra calcula la distancia más corta desde un vértice dado
hasta  el  resto  de  vértices,  siendo  su  complejidad  O(|V|2).  Dependiendo  del  número  de  consultas  y  la
heterogeneidad de las mismas, podríamos decantarnos por uno u otro algoritmo.

e)  Implementar un algoritmo para calcular lo que se pide en uno de los apartados b, c o d.

En este apartado hemos optado por calcular lo que se pide en el apartado b: número de pacientes 0. El siguiente
algoritmo recorre toda la matriz de adyacencia por tanto tiene una complejidad O(|V|2).

int contarPacientes0 (int matAdy[V][V])
{
  int pacientes0 = 0;
  for (int i=0; i<V; i++)
  {
    int ge = 0;
    int gs = 0;
    for (int j=0; (j < V) && (ge == 0); j++)
    {
      if (matAdy[i][j] == 1) //Si hay una arista que sale de i la cuento en gs
        gs++;
      if (matAdy[j][i] == 1) //Si hay una arista que llega a i la cuento en ge
        ge++;
    }
    if (ge == 0 && gs > 0)
      pacientes0++;
  }
  return pacientes0;
}

Otra version del mismo algoritmo, un poco menos eficiente aunque con el mismo orden de complejidad, O(|V|2)..
Ocupa más memoria, pero mantienene la información de los grados de entrada y salida de cada vértice para
posteriores consultas, si las hubiera.

int contarPacientes0 (int matAdy[V][V])
{
  int pacientes0 = 0;
   int ge[V] = {0};
   int gs[V] = {0};

  for (int fila=0; fila < V; fila++)
  {
    for (int colum=0; colum < V); colum++)
    {
      if (matAdy[fila][colum] == 1) {
        gs[fila]++;
        ge[colum]++;
      }
     }
   }

  for (int i=0; i<V; i++){
    if ((ge[i] == 0) && (gs[i] > 0))
      pacientes0++;
  }
  return pacientes0;
}

Problema 2: Distancia de Hamming

(3,5 puntos)

La distancia de Hamming entre dos números binarios es el número de posiciones correspondientes que son distintas.

Esta distancia se puede calcular usando la función XOR entre las dos secuencias de bits.
(a XOR b devuelve 0 si a y b son iguales y 1 si son distintos.)

Por ejemplo:

        A:   0 1 0 0 1 0 1 0 0 0
        B:   1 1 0 1 0 1 0 1 0 0
  A XOR B:   1 0 0 1 1 1 1 1 0 0

Por tanto, la distancia de Hamming entre estos dos números de 10 bits es 6, el número de unos en la cadena A XOR
B.

(En C/C++, el operador xor entre booleanos se puede poner como ^ o como xor directamente.)

Necesitamos un programa que, dado un número de N bits y una distancia H, genere todos los números de N bits
que están a una distancia de Hamming de H del número dado.

Por ejemplo, si N es 4, el número es el 0 0 0 0, y la distancia H es 2, debe generar los siguientes valores: (todos
los  números  de  4 bits  que están  a  una  distancia  de  Hamming  de 2  del  0  0  0  0).  El orden  en el que  vayan
apareciendo no es importante.

0 0 1 1
0 1 0 1
0 1 1 0
1 0 0 1
1 0 1 0
1 1 0 0

a)  Justificar el esquema algorítmico que se debe usar para resolver el problema.
El esquema más adecuado para resolver este problema será un backtracking, tenemos que ir generando
combinaciones de 1’s y 0’s que conforman números binarios. Ya hemos visto en clase que cuando se trata de
formar combinaciones, con algunas restricciones, el esquema de backtracking es muy adecuado.

Podríamos utilizar un esquema voraz que vaya generando todos los números binarios y aceptaremos como
solución, sólo aquellos que se ajusten a lo que indica el enunciado, distancia de Hamming H con A. Pero es la
solución menos eficiente.

No tiene sentido utilizar un esquema de divide y vencerás, aunque podríamos dividir el número de entrada
en  dos  partes,  la  distancia  de  haming  no  tiene  por  qué  estar  equilibrada  en  las  dos  partes,  y  no  serían
subproblemas independientes.

Resolver este problema mediante ramificación y poda, implicaría que hay soluciones mejores que otras y
sólo desarrollaríamos los nodos que nos puedan llevar a una mejor solución. Estos criterios no son adaptables
al problema que se plantea.

Tampoco parece que se pueda aplicar un esquema de programación dinámica, este esquema requiere una
definición  recursiva  del  problema  y  aunque  podamos  tenerla,  no  generaría  todos  los  binarios  que  tengan
distancia de Hamming H con A.

b)  Caracterizar y justificar las estructuras de datos más adecuadas para la entrada y salida de datos, y

los parámetros que se necesiten.

Además de los parámetros que se indican en el enunciado; N tamaño de bits del número de entrada, H
distancia de Hamming a mantener entre el número dado y los números “solución”, necesitaremos un vector

dónde guardar el número binario de entrada y además necesitaremos un vector, con las mismas características
que el de entrada, donde ir guardando las soluciones.

 Ejemplo de entrada: N:6,   H: 4,   A:

0  0

1  1

0  1

El número A está almacenado en un vector de tamaño N, que sólo contiene 0’s y 1’s.

Utilizaré  un  vector  “Solución”  de  tamaño  N,  que  sólo  contiene  0’s  y  1’s.  Es  decir  tiene  las  mismas
características que A. En este vector iremos generando los números binarios que están a distancia de Hamming
H de A. Por ejemplo:

0  0  0
1
0
1
0
1
1

0  1  0
0  1  0
1
0  0

…..

c)  Implementar  un  algoritmo  que  resuelva  el  problema,  explicando  con  detalle  la  relación  con  el

esquema algorítmico elegido.

1)  Una solución  muy  poco  eficiente  es aplicar el backtracking de tal forma que genera todos os  números
binarios  y  al  tener  generada  una  combinación  con  N  bits  (solución  completa)  comprobar  la  distancia  de
Hamming con el número A y si es H se muestra esa combinación. Esta idea generará 2N números binarios.
No necesitará un módulo aceptable, pero es la menos eficiente.

2)  Hay una solución un  poco  más  eficiente, que consiste en utilizar un módulo aceptable. De esta manera,
cuando la solución que se está generando (hasta la etapa actual) mantiene una distancia de Hamming con A,
menor o igual que H, aceptaremos esa opción, si la distancia se hace mayor que H rechazamos esa opción.
Esta solución mejora ligeramente el coste, aunque aún se puede mejorar más.

bool aceptable(vector ent, int H, vector v, int etapa, int opcion)

{ int i,cont=0;
    for(i=0; i<etapa; i++) {
        if (ent[i] != v[i]) cont ++;
    }
    if (ent[etapa] != opcion) cont++;
    if (etapa == MAX-1) return (cont==H);
    else return (cont<=H);
}

void escribir(vector v) {

int i;
for (i = 0; i<MAX; i++) {

cout <<v[i];

}
cout << endl;

}

void backtrack_2023 (vector ent, int H, vector v, int etapa) {

int opcion;
for (opcion = 0; opcion <= 1; opcion++) {

if(aceptable(ent, H, v, etapa, opcion)){

v[etapa] = opcion;

   if (etapa==MAX-1){

escribir(v);

}
else {
backtrack_2023(ent, H, v, etapa+1) ;
    }
}

}

}

3)  Una tercera solución, más eficiente que las dos anteriores, consiste en generar sólo números binarios
que tengan H 1´s. Estos números no estarán a distancia H de A, pero a la hora de escribir la solución,
puedo utilizar estos 1´s para mostrar el valor opuesto que tenga A en esas posiciones. Así se mostrarán
todos los números que estén a distancia H de A. Por tanto, en esta versión, aceptable sólo dará por
válidos números donde los 1’s no superen la cantidad de H y por tanto, no podrá haber más de N-H
posiciones con valor 0.

bool aceptableHamm(int H, vector v, int etapa, int opcion)
{  int i,cont1=0;
   int cont0=0;
   bool acepto=false;

    for(i=0; i<etapa; i++) {
        if (v[i] == 1) cont1 ++;
        else cont0++;
    }
    if (etapa == MAX-1) {
        if (opcion == 0) acepto = (cont1 == H);
        if (opcion == 1) acepto = (cont1 == H-1);
    }
   else {
   if (opcion == 0) acepto = (cont0 <(MAX-H));
   if (opcion == 1) acepto = (cont1 < H);
   }
   return acepto;
}

void escribirHamm(vector ent, vector v) {

int i;
for (i = 0; i<MAX; i++) {

if(v[i]==0) cout<<ent[i];
else cout<<(!ent[i]);

}
cout << endl;

}

void binariosHamm (vector ent, int H, vector v, int etapa) {

int opcion;

for (opcion = 0; opcion <= 1; opcion++) {
    if(aceptableHamm(H, v, etapa, opcion)){

v[etapa] = opcion;

if (etapa==MAX-1) {

escribirHamm(ent, v);}

binariosHamm(ent, H, v, etapa+1);

else{

}
}

}

}

El siguiente módulo main() sirve como ejemplo para probar las dos soluciones implementadas:

const int MAX = 6;

typedef int vector[MAX];
.
int main() {

vector v ={0};
vector entrada ={0,1,1,0,0,0};
int H= 3;

  backtrack_2023(entrada, H, v, 0); //Se aplica el backtracking desde la etapa 0.

   binariosHamm(entrada, H, v, 0);  //Se aplica el backtracking desde la etapa 0.

  return 0;
}

A continuación, incluimos código ejecutable, cada solución incluye un contador que mostrará cuántas llamadas
recursivas se hacen con cada método.

#include <iostream>

using namespace std;

const int MAX = 6;

typedef int vector[MAX];

bool aceptable(vector ent, int H, vector v, int etapa, int opcion)
{ int i,cont=0;
    for(i=0; i<etapa; i++) {
        if (ent[i] != v[i]) cont ++;
    }
    if (ent[etapa] != opcion) cont++;
    if (etapa == MAX-1) return (cont==H);
    else return (cont<=H);
}

bool aceptableHamm(int H, vector v, int etapa, int opcion)
{  int i,cont1=0;
   int cont0=0;
   bool acepto=false;

    for(i=0; i<etapa; i++) {
        if (v[i] == 1) cont1 ++;
        else cont0++;
    }
    if (etapa == MAX-1) {
        if (opcion == 0) acepto = (cont1 == H);
        if (opcion == 1) acepto = (cont1 == H-1);
    }
   else {
   if (opcion == 0) acepto = (cont0 <(MAX-H));
   if (opcion == 1) acepto = (cont1 < H);
   }
   return acepto;
}

void escribir(vector v) {

int i;
for (i = 0; i<MAX; i++) {
cout <<v[i];

}
cout << endl;
system("pause");

//
}

void escribirHamm(vector ent, vector v) {

//

int i;
cout<<"Hamm\n";
for (i = 0; i<MAX; i++) {

if(v[i]==0) cout<<ent[i];
else cout<<(!ent[i]);

}
cout << endl;
system("pause");

//
}

void binariosHamm (vector ent, int H, vector v, int etapa, int & contHamm) {

int opcion;

for (opcion = 0; opcion <= 1; opcion++) {
    if(aceptableHamm(H, v, etapa, opcion)){
v[etapa] = opcion;

if (etapa==MAX-1) {
   // escribir(v);
    //if(!aceptableHamm(H, v, etapa+1, 1))

escribirHamm(ent, v);}

else{
contHamm++;

binariosHamm(ent, H, v, etapa+1, contHamm);

}
}

}

}

void backtrack_2023 (vector ent, int H, vector v, int etapa, int & cont) {

int opcion;

for (opcion = 0; opcion <= 1; opcion++) {

if(aceptable(ent, H, v, etapa, opcion)){

v[etapa] = opcion;

   if (etapa==MAX-1){
      escribir(v);
}
else {
cont ++;

backtrack_2023(ent, H, v, etapa+1, cont);

    }

}

}

int main() {

vector v ={0};
vector entrada ={0,1,1,0,0,0};
int H= 3;
int cont=0;
int contHamm=0;

   backtrack_2023(entrada, H, v, 0, cont);
    cout<<"Cont binarios "<<cont<<endl;

   binariosHamm(entrada, H, v, 0, contHamm);
    cout<<"Cont Hamming "<<contHamm<<endl;

return 0;

}


