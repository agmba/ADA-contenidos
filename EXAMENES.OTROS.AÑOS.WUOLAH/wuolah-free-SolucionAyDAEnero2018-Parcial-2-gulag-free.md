Análisis y Diseño de Algoritmos 30 de enero de 2018
Problema 1: Becas (3,5 puntos)
La Universidad ha convocado una serie de becas de colaboración con distintos departamentos y servicios para los
estudiantes. Afortunadamente, se han convocado N becas y solo hay N estudiantes que las han solicitado. Pero
tenemos el problema de asignar estudiante a cada una de las becas según las preferencias que se indicaron en las
solicitudes.
Cada estudiante ha tenido que elegir obligatoriamente 3 becas a las que deseaba optar.
Según la convocatoria, la beca asignada a un estudiante debe ser una de las elegidas por el estudiante.
En estas condiciones, no sabemos seguro si habrá una forma de hacer la asignación de becas para todos los
estudiantes. (No hay ningún criterio para priorizar a unos estudiantes sobre otros a la hora de asignar la beca.)
Datos:
- N: número de becas y de estudiantes
- Cada beca está identificada por un entero entre 1 y N.
- Cada estudiante está identificado por un entero entre 1 y N.
- Una matriz de Nx3 donde el valor almacenado en matriz[i][j] indica la beca que ha elegido el estudiante i como
opción j.
a) (1 punto) Indica qué esquema algorítmico debería usar el servicio de becas para hacer la asignación. Justifica la
respuesta.
b) (7 puntos) Desarrolla el algoritmo que resuelve el problema, explicando las estructuras de datos que utilices para
dar la solución y cómo se relaciona tu solución con el esquema algorítmico elegido.
c) (2 puntos) Para el curso que viene se hará un cambio en la normativa, de forma que cada estudiante elegirá las tres
becas por orden de preferencia, y se intentará favorecer que se pueda asignar la primera opción al mayor número
de estudiantes (aunque, si no es posible, se asignará la 2ª o la 3ª). ¿Qué esquema algorítmico habrá que utilizar en
este caso? Explica (sin implementar) los cambios que habría que hacer en el algoritmo anterior.
Una posible solución
a) El esquema adecuado para resolver este problema es el esquema de backtracking, ya que hay que ir probando
distintas combinaciones que cumplan las restricciones del problema para encontrar la solución (si existe).
Es posible que si le asignamos la primera opción a un estudiante tengamos solución pero si le asignamos la segunda,
no haya solución al problema. No tenemos ningún criterio que nos asegure la elección de la opción adecuada, por
eso no podemos usar un esquema voraz).
Nos interesa el esquema de backtracking que nos proporciona una solución (si existe). Podríamos calcular todas las
soluciones, pero no es necesario.
b) Antes de implementar la solución, vamos a explicar los puntos principales del esquema.
La solución a este problema se puede obtener de varias formas, según consideremos qué se va haciendo en cada etapa
del algoritmo.
- 1) Solución como secuencia de asignaciones de alumnos a becas. En la etapa i asignamos un estudiante a la beca
i. En el peor caso, tendríamos que ir probando nn casos. Esta solución debemos desecharla por ineficiente.
- 2) Solución como secuencia de asignaciones de becas a alumnos. En la etapa i asignamos una beca al estudiante i.
Las opciones en cada etapa las podemos ver de dos formas distintas:
ADA enero 2018 Parcial 2º - una posible solución 1

- 2.1) Tenemos 3 opciones, las 3 becas que ha elegido el estudiante. Para ver si una opción es aceptable
tenemos que ver si se le ha asignado esa beca a algún estudiante anterior. En el peor caso, tendríamos que ir
probando 3n casos.
- 2.2) Tenemos n opciones, las n becas disponibles. En este caso, para ver si es aceptable, tenemos que ver si
es una de las becas seleccionadas por el estudiante, y luego ver si se le ha asignado esa beca a un estudiante
anterior. En el peor caso, tendríamos que ir probando nn casos. Esta solución la desechamos por ineficiente.
Aunque cualquiera de estos tres planteamientos es posible, vamos a elegir el que tiene menos casos que probar (2.1).
Estructuras de datos
Además de las estructuras de datos que contienen a los datos de entrada, necesitamos un vector para almacenar la
solución. Será un vector de n enteros donde solucion[i] = X indica que la beca X se ha asignado al estudiante i.
También contaremos con un vector de N booleanos, lo denominaremos asignadas. De esta forma es muy rápida la
consulta para saber si una beca está asignada ya a un estudiante o no: asignadas[i]=0 indica que la beca i está sin
asignar, asignadas[i]=1 indica que la beca i está asignada a algún otro estudiante.
Etapa
En la etapa k se quiere asignar una beca al estudiante k-ésimo.
Opciones
En la etapa k tenemos como opciones posibles las becas que ha elegido ese estudiante (almacenadas en la fila k de la
matriz de entrada, las becas posibles para ese estudiante k están en m[k][0], m[k][1] o m[k][2]).
Aceptable
Hay que comprobar si la opción elegida para anotar en el vector solución (solucion[k]) ya ha sido asignada o no. Si ha
sido asignada, esa opción no es aceptable. ¿ asignadas[opción] = 0 ?
Solución completa
Tendremos una solución si tenemos una beca asignada a cada uno de los N estudiantes (por tanto, cuando la etapa sea
la N).
Anotar/cancelar
Las opciones se van almacenando en el vector de la solución. La asignación de beca se refleja en el vector asignadas:
asignadas[opción] = 1. Para la cancelación si utilizas el método aceptable que busca que no haya becas repetidas en
el vector solución, no hace falta cancelar anotación. Pero si utilizas el vector asignadas sí hará falta:
asignadas[opción] = 0.
Una solución en C/C++
// Por simplificar, tomaremos los identificadores de becas y estudiantes de 0 a N-1
const int N = 10;
// vector solución
typedef int vector[N];
// Matriz de datos
typedef int matriz[N][3];
ADA enero 2018 Parcial 2º - una posible solución 2

bool vuelta_atras (int k, vector solucion, matriz m, vector asignadas) {
  int opcion;
  bool hay_solucion;
  hay_solucion = false;
  for (opcion = 0; opcion<3 && !hay_solucion; opcion++) {
    solucion[k] = m[k][opcion]; // Le asignamos la beca que eligió como
|     |     |     |     // i-ésima opción  |     |
| --- | --- | --- | ---------------------- | --- |
    if (asignadas[solución[k]]==0){ //Esto comprueba si es aceptable la opción
|     |   asignadas[solución[k]]=1;  |     |     |     |
| --- | ---------------------------- | --- | --- | --- |
      if (k==N-1) // hemos asignado una beca a cada estudiante.
|     |            | hay_solucion = true;                                |     |     |
| --- | ---------- | --------------------------------------------------- | --- | --- |
|     |   else  {  |                                                     |     |     |
|     |            | hay_solucion = vuelta_atras(k+1, solucion, m);      |     |     |
|     |            | asignadas[solución[k]]= 0   //deshacer anotación.   |     |     |
|     |            | }                                                   |     |     |
|     |   }        |                                                     |     |     |
|     | }          |                                                     |     |     |
  return hay_solucion;
   }

// Uso en el programa principal, tras leer datos

vector asignadas;  //Debe estar inicializado a 0 en todas sus posiciones.
if (vuelta_atras(0, solucion, m, asignadas)==true) {
|     | cout << "Esta es una posible solución: "<<endl;  |     |     |     |
| --- | ------------------------------------------------ | --- | --- | --- |
|     | mostrar_solucion(solucion);                      |     |     |     |
  }
  else  cout << "Para estos datos no hay solución."<< endl;
  }

c) (2 puntos) Para el curso que viene se hará un cambio en la normativa, de forma que cada estudiante elegirá las tres
becas por orden de preferencia, y se intentará favorecer que se pueda asignar la primera opción al mayor número de
estudiantes (aunque, si no es posible, se asignará la 2ª o la 3ª). ¿Qué esquema algorítmico habrá que utilizar en este
caso? Explica (sin implementar) los cambios que habría que hacer en el algoritmo anterior.

c)   El esquema algorítmico sigue siendo el mismo, backtracking, pero nos interesa ahora encontrar la mejor solución.
Necesitamos un criterio para comparar soluciones. Tal como dicen en el enunciado, os interesa maximizar las
asignaciones a la primera opción. Por tanto, para comparar y elegir la mejor se usaría el número de becas de la primera
opción asignadas en cada solución.
Habría que pasarle como parámetro un vector con la mejor solución hasta ahora (y preferiblemente también el número
de asignaciones en primera opción que tiene).
En el bucle con el que se pasa por todas las opciones de una etapa habría que quitar la condición !hay_solución para
que se encuentren todas las soluciones, no solo la primera.
Cuando tengamos una nueva solución h, compararemos el número de asignaciones en primera opción con el valor
correspondiente de la mejor solución hasta ahora y actualizaremos esa mejor solución si es necesario.

| ADA enero 2018  |     | Parcial 2º - una posible solución  |     | 3   |
| --------------- | --- | ---------------------------------- | --- | --- |

Problema 2: El parque (3,5 puntos)
El ayuntamiento va a convertir un terreno que tiene disponible en un parque público.
En ese parque casi todo van a ser zonas verdes, con árboles y plantas que no se podrán pisar, y unos caminos que
unirán los distintos puntos de interés que tiene el parque (el estanque, el merendero, las fuentes, etc.)
a) (2 puntos) Elegir, caracterizar y justificar la estructura de datos más apropiada para modelar los puntos de interés y
los caminos del parque.
b) (2 puntos) Como en verano hace demasiado calor, han decidido poner toldos en los caminos del parque para que la
gente pueda pasear a la sombra. Sin embargo, como no hay presupuesto suficiente para poner toldos en todos los
caminos, han decidido poner el número mínimo de metros de toldos que permitan pasear a la sombra y llegar a todos
los puntos de interés del parque, aunque no sea por el camino más corto.
Explica cómo se puede resolver este problema.
c) (2 puntos) El concejal de Deportes quiere señalizar el parque para convertirlo en un circuito urbano para los
corredores aficionados de la ciudad. Quiere saber si es posible, empezando por un determinado punto de interés, ir
pasando por todos los puntos de interés, sin repetir ninguno, y volviendo al punto inicial.
Explica cómo se puede resolver este problema.
d) (2 puntos) El personal de servicio del parque está en continuo movimiento de un punto de interés al otro del parque
y les interesa ir lo más rápido posible de un sitio a otro. Quieren conocer cuál es la distancia entre dos puntos
cualesquiera del parque y por dónde tienen que ir.
Explica cómo se puede resolver este problema.
e) (2 puntos) Implementa una solución para alguno de los problemas anteriores b, c o d. (No tiene que ser una solución
completamente detallada.) (Podemos suponer que están ya implementadas todas las operaciones habituales del TAD
que hayas elegido para caracterizar el problema.)
Una posible solución
En este ejercicio había que demostrar el conocimiento de los principales algoritmos que trabajan sobre grafos,
determinando correctamente el problema que había que resolver y el algoritmo correspondiente para dar la
solución.
Las situaciones propuestas en los apartados b, c y d se corresponden con problemas típicos sobre grafos que se deben
conocer. No son válidas respuestas en las que no se reconoce el problema que se debe resolver. (El backtracking no
puede ser la manera de resolver todos los problemas.)
a) Un grafo es el tipo de datos más adecuado para modelizar el parque, ya que sirve para almacenar
elementos y relacionarlos (en este caso, según la relación “está comunicado con” o “se puede ir desde uno a
otro”).
Los puntos de interés y cruces de caminos serían los vértices. Los trozos de camino entre cruces o puntos de
interés, las aristas.
Será un grafo no dirigido y etiquetado (o valuado):
- No dirigido porque se puede pasear por los caminos en ambas direcciones.
- Etiquetado porque necesitamos conocer la longitud de cada trozo de camino.
Por lo que se dice en el enunciado, podemos suponer que es un grafo conexo. Si no, querría decir que
tenemos partes del parque inaccesibles desde otras zonas.
(Además, si no fuera conexo no podríamos resolver los apartados b y c.)
ADA enero 2018 Parcial 2º - una posible solución 4

b) El problema que se nos plantea aquí es determinar un árbol de expansión de coste mínimo del grafo
original: queremos obtener un grafo conexo (para que se pueda pasear entre todos los puntos de interés del
parque) pero donde el coste total de las aristas sea el mínimo (para gastar lo mínimo en toldos).
Conocemos dos algoritmos voraces que nos permiten construir el árbol de expansión de coste mínimo a
partir de un grafo no dirigido y valuado: los algoritmos de Prim y de Kruskal.
c) Según las indicaciones que nos dan, lo que queremos saber es si existe un ciclo de Hamilton en ese grafo:
un ciclo (camino que termina en el nodo en que empezó) que pasa por todos los nodos del grafo.
(No nos piden que sea de coste mínimo. En este caso, lo que nos estarían planteando es el problema del
viajante de comercio.)
Si queremos implementarlo, deberíamos usar un algoritmo de backtracking para encontrar ese ciclo
hamiltoniano. (Un recorrido en profundidad del árbol es un algoritmo de backtracking, pero habría que
modificarlo para poder detectar el ciclo.)
(Existe el concepto de ciclo de Hamilton, pero no existe un algoritmo de Hamilton para detectarlos. Algunas
personas nombran este algoritmo como solución del problema.)
d) Nos interesa construir una matriz d tal que d[[i][j] nos dé la distancia mínima entre dos puntos
cualesquiera i y j. (Esta matriz sería simétrica si el grado es no dirigido.)
El algoritmo conocido para calcular esos caminos mínimos es el algoritmo de Floyd, un algoritmo de
programación dinámica.
También podríamos usar el algoritmo de Dijkstra, pero éste nos da la distancia de un vértice a todos los
demás. Habría que ejecutarlo n veces para obtener los caminos entre todos los pares de vértices, lo que sería
más costoso.
Además de la matriz de distancias nos interesa también saber por dónde hay que ir. Para eso, a la vez que
construimos la matriz d con el algoritmo de Floyd, iríamos construyendo una matriz c donde c[i][j] indica un
nodo intermedio por el que hay que pasar si seguimos el camino mínimo de i a j. Con esta matriz se puede ir
reconstruyendo posteriormente el camino que hay que seguir para ir de i a j.
e) Lo más sencillo hubiera sido presentar el pseudocódigo del algoritmo de Prim, Kruskal (con las
operaciones básicas del TAD Grafo) o Floyd (suponiendo que tenemos el grafo implementado con una
matriz de adyacencia). El algoritmo para calcular el camino de Hamilton sería un algoritmo de backtracking
no complicado, pero sí más largo.
ADA enero 2018 Parcial 2º - una posible solución 5
