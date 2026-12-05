REPASO DE ADA - 100 PREGUNTAS TIPO TEST

1. Analiza el coste asintótico exacto del siguiente fragmento de código en función de n:

int x = 0;
for (int i = 1; i &lt; n; i *= 2) {
    for (int j = 0; j &lt; n; j++) {
        x++;
    }
}

a) O(n^2)

b) O(n log n)

c) O(n)

d) O(log n)

2. Dada la siguiente función recursiva, ¿qué salida produce la llamada imprimir(3)?

void imprimir(int n) {
    if (n &gt; 0) {
        cout &lt;&lt; n &lt;&lt; " ";
        imprimir(n - 1);
        cout &lt;&lt; n &lt;&lt; " ";
    }
}

a) 3 2 1 1 2 3

b) 3 2 1 0 1 2 3

c) 3 2 1 2 3

d) 3 2 1

3. ¿Qué valor devuelve la llamada misterio(4, 3)?

int misterio(int a, int b) {
    if (b == 0) return 1;
    if (b % 2 == 0) return misterio(a * a, b / 2);
    return a * misterio(a * a, b / 2);
}

a) 12

b) 64

c) 7

d) Bucle infinito

4. Considera la siguiente estructura de nodo y un puntero 'p' que apunta al nodo con valor 10 en la lista:
10 -> 20 -> 30 -> NULL. ¿Qué ocurre tras ejecutar la línea?

struct Nodo { int dato; Nodo* next; };
// p apunta al nodo 10
p-&gt;next = p-&gt;next-&gt;next;

a) La lista queda 10 -> 30 -> NULL y el nodo 20 se pierde (memory leak).

b) La lista queda 10 -> 20 -> NULL.

c) La lista queda 20 -> 30 -> NULL.

d) Segmentation fault.

5. Analiza la complejidad de la función g(n):

void g(int n) {
    for (int i = n; i &gt; 1; i /= 2) {
        for (int j = 0; j &lt; i; j++) {
            cout &lt;&lt; "*";
        }
    }
}

a) O(n log n)

b) O(n^2)

c) O(log n)

d) O(n)

6. ¿Qué valor final tiene la variable count tras este bucle?

int count = 0;
for (int i = 0; i &lt; 5; i++) {
    if (i == 2) continue;
    if (i == 4) break;
    count++;
}

a) 5

b) 4

c) 3

d) 2

7. ¿Qué hace la siguiente función con la pila 's' si se llama como funcion(s)?

void funcion(stack&lt;int&gt;&amp; s) {
    if (s.empty()) return;
    int x = s.top();
    s.pop();
    funcion(s);
    s.push(x);
}

a) Vacía la pila.

b) Duplica los elementos.

c) Invierte el orden de la pila.

d) No hace nada (la deja igual).

8. Calcula la complejidad del siguiente código anidado dependiente:

int k = 0;
for (int i = 0; i &lt; n; i++)
    for (int j = 0; j &lt; i; j++)
        k++;

a) O(n)

b) O(n log n)

c) O(n^2)

d) O(n^3)

9. Estás diseñando el sistema de navegación para un robot en un almacén automatizado. El mapa se
representa como un grafo donde los nodos son intersecciones y las aristas son pasillos, con pesos que
representan la distancia en metros. Algunas áreas tienen 'cintas transportadoras' de un solo sentido que
reducen drásticamente el tiempo de viaje (grafos dirigidos). Necesitas encontrar el camino más rápido
desde la zona de carga (A) hasta la zona de empaquetado (B). ¿Qué algoritmo garantiza la solución
óptima?

a) Algoritmo de Prim.

b) Algoritmo de Kruskal.

c) Algoritmo de Dijkstra.

d) Búsqueda en Profundidad (DFS).

10. Una empresa de logística debe cargar camiones con cajas de diferentes tamaños y valores
económicos. El objetivo es maximizar el valor total transportado sin exceder el límite de peso exacto del
camión. Las cajas NO se pueden fraccionar (o se lleva entera o no se lleva). ¿Qué estrategia es
necesaria?

a) Voraz basado en el mayor valor.

b) Voraz basado en el menor peso.

c) Voraz basado en el ratio valor/peso.

d) Programación Dinámica (Mochila 0/1).

11. Tienes que organizar el horario de un centro de conferencias con N solicitudes. Cada charla tiene
una hora de inicio y fin fijas. Quieres aceptar el MÁXIMO número de charlas compatibles (que no se
solapen). ¿Qué algoritmo voraz resuelve esto óptimamente?

a) Ordenar por inicio creciente.

b) Ordenar por duración (menor a mayor).

c) Ordenar por finalización creciente.

d) Requiere Programación Dinámica obligatoriamente.

12. Estás implementando un sistema de 'Deshacer' (Undo) para un editor de texto. Cada acción del
usuario se guarda para poder revertirla en orden inverso al que se realizó. ¿Qué estructura de datos es
la más natural?

a) Una Cola (Queue).

b) Un Montículo (Heap).

c) Una Pila (Stack).

d) Una Tabla Hash.

13. ¿Cuál es la solución de la recurrencia T(n) = 2T(n/2) + n (MergeSort)?

a) O(n)

b) O(n^2)

c) O(n log n)

d) O(log n)

14. Bucle: for(i=0; i<n; i++) for(j=i; j<n; j++) k++; Ejecuciones internas:

a) n^2

b) n(n+1)/2

c) n log n

d) n^2 - n

15. Recurrencia T(n) = T(sqrt(n)) + 1. Su complejidad es:

a) O(log n)

b) O(log log n)

c) O(sqrt(n))

d) O(1)

16. Relación asintótica FALSA:

a) n log n es O(n^2)

b) 2^n es O(3^n)

c) n! es O(2^n)

d) n^2 es Omega(n)

17. Acceso elemento i-ésimo lista enlazada simple:

a) O(1)

b) O(i)

c) O(log i)

d) O(n^2)

18. Las constantes se ignoran en notación asintótica porque:

a) Son siempre 1.

b) No afectan al crecimiento relativo para n grande.

c) Dependen del compilador.

d) Afectan más que el exponente.

19. Recurrencia T(n) = T(n-1) + n:

a) O(n)

b) O(n log n)

c) O(n^2)

d) O(2^n)

20. Peor caso QuickSort (pivote siempre el mínimo/máximo):

a) O(n log n)

b) O(n)

c) O(n^2)

d) O(n!)

21. Comparaciones búsqueda binaria peor caso (vector tamaño n):

a) n

b) log2(n) + 1

c) n/2

d) 1

22. Cambio de monedas voraz falla si:

a) Monedas {1, 2, 5}.

b) Sistema no canónico (ej: {1, 3, 4}).

c) Minimizar número monedas.

d) Cambio es cero.

23. En la mochila fraccionaria, ¿qué criterio voraz usamos?

a) Mayor valor total.

b) Menor peso.

c) Mayor ratio valor/peso.

d) Aleatorio.

24. El código de Huffman genera un árbol binario que minimiza:

a) La altura del árbol.

b) La longitud media ponderada del código (WPL).

c) El número de nodos.

d) La frecuencia máxima.

25. ¿Qué propiedad es clave para algoritmos voraces?

a) Subproblemas solapados.

b) Elección voraz y subestructura óptima.

c) Recursividad de cola.

d) Grafos acíclicos.

26. Algoritmo voraz para MST:

a) Floyd-Warshall

b) Bellman-Ford

c) Kruskal

d) DFS

27. En Huffman, freqs {A:5, B:9, C:12...}, ¿cuáles se unen primero?

a) E y F

b) A y B

c) A y C

d) Los dos nodos con menor frecuencia actual.

28. SJF (Shortest Job First) minimiza:

a) Tiempo total.

b) Tiempo medio de espera.

c) Número de tareas.

d) Uso de CPU.

29. Dijkstra es estrategia:

a) Divide y Vencerás.

b) Programación Dinámica.

c) Voraz (Greedy).

d) Backtracking.

30. Estructura eficiente para Kruskal (detectar ciclos):

a) Stack

b) Union-Find

c) Priority Queue

d) Hash Map

31. MergeSort fase 'combina':

a) Divide array.

b) Ordena in-situ.

c) Fusiona ordenados.

d) Elige pivote.

32. Karatsuba sirve para:

a) Ordenar.

b) Multiplicación rápida enteros grandes.

c) Caminos mínimos.

d) Sudokus.

33. QuickSort particionado balanceado (mitad/mitad):

a) O(n^2)

b) O(n)

c) O(n log n)

d) O(log n)

34. NO es Divide y Vencerás:

a) MergeSort

b) QuickSort

c) Búsqueda Binaria

d) Floyd-Warshall

35. Potencia x^n en O(log n) se calcula con:

a) Bucle simple.

b) Exponenciación binaria.

c) Recursión n-1.

d) Hash.

36. Diferencia PD vs Divide y Vencerás:

a) PD usa recursividad.

b) PD resuelve subproblemas solapados y tabula.

c) DyV es más rápido.

d) PD solo grafos.

37. Mochila 0/1, dp[i][w] representa:

a) Peso actual.

b) Si está en mochila.

c) Valor max con i objetos y capacidad w.

d) Valor objeto i.

38. Complejidad Floyd-Warshall:

a) O(V^2)

b) O(V^3)

c) O(V log V)

d) O(E + V)

39. LCS de 'ABC' y 'AC' es:

a) 1

b) 2

c) 3

d) 0

40. Memoización es:

a) Menos RAM.

b) Guardar resultados recursivos para no repetir.

c) Borrar caché.

d) Iterar.

41. Bellman-Ford es ejemplo de:

a) Voraz.

b) Programación Dinámica.

c) DyV.

d) Backtracking.

42. Problema NO eficiente con PD estándar:

a) N-Reinas (todas las soluciones).

b) Cadenas de matrices.

c) Levenshtein.

d) Camino DAG.

43. Mochila 0/1 con W muy grande (pseudo-polinómico):

a) Mejora.

b) Constante.

c) Empeora (O(N*W)).

d) Logarítmica.

44. Principio necesario para PD:

a) Incertidumbre.

b) Optimalidad de Bellman.

c) Exclusión.

d) Voraz.

45. Función poda en Backtracking:

a) Halla solución.

b) Determina si dejar de explorar una rama.

c) Imprime.

d) Reinicia.

46. Espacio estados N-Reinas (ingenuo):

a) N

b) N^2

c) N^N

d) N!

47. Coloreado grafos m colores busca:

a) Colorear aristas.

b) Vértices adyacentes distinto color.

c) Usar todos los colores.

d) Minimizar vértices.

48. Subconjuntos de {1, 2, 3} totales:

a) 3

b) 6

c) 8 (2^n)

d) 9

49. Poda mochila 0/1 Backtracking:

a) Peso > Capacidad.

b) No llena.

c) Valor par.

d) Quedan objetos.

50. Estructura lógica Backtracking:

a) Lineal.

b) DFS (Profundidad).

c) BFS (Anchura).

d) Aleatoria.

51. Salto del caballo busca:

a) Comer piezas.

b) Visitar cada casilla 1 vez.

c) Cruzar tablero.

d) Matar rey.

52. Hojas en árbol permutaciones N:

a) N

b) 2^N

c) N!

d) N^2

53. Instrucción clave backtrack tras recursión:

a) return true

b) Deshacer cambio (usado[i]=false)

c) break

d) continue

54. Grafo denso, E es aprox:

a) V

b) V^2

c) log V

d) 0

55. Detectar ciclo en DFS dirigido:

a) Aristas árbol.

b) Aristas retroceso (back-edges).

c) Aristas avance.

d) Aristas cruzadas.

56. Ordenación topológica requiere:

a) Cualquier grafo.

b) No dirigido.

c) DAG.

d) Árbol.

57. Dijkstra falla con:

a) Ciclos positivos.

b) Pesos negativos.

c) Dirigidos.

d) Decimales.

58. Camino mínimo pesos negativos (sin ciclos neg):

a) Dijkstra.

b) Prim.

c) Bellman-Ford.

d) DFS.

59. BFS halla camino más corto en:

a) Ponderados.

b) No ponderados (aristas peso 1).

c) Negativos.

d) Disconexos.

60. Componente fuertemente conexa:

a) Subgrafo donde todo nodo alcanza a otro y viceversa.

b) Sin ciclos.

c) Árbol.

d) Nodo aislado.

61. Dijkstra con matriz adyacencia:

a) O(E log V)

b) O(V^2)

c) O(V+E)

d) O(1)

62. Aristas en árbol expansión V vértices:

a) V

b) V - 1

c) V^2

d) E - 1

63. Prim empieza:

a) Ordenando aristas.

b) Nodo arbitrario, agrega arista más ligera conectada.

c) Flujos.

d) Quitando ciclos.

64. Algoritmo de Kahn:

a) Camino min.

b) TopoSort (grados entrada).

c) Flujo.

d) MST.

65. Suma grados grafo no dirigido:

a) E

b) 2E

c) V

d) V-1

66. Estructura Dijkstra eficiente:

a) Pila.

b) Cola.

c) Cola Prioridad (Min-Heap).

d) Lista.

67. V=100 E=200 es grafo:

a) Denso.

b) Disperso.

c) Completo.

d) Árbol.

68. Min-Heap mínimo está en:

a) Hojas.

b) Raíz.

c) Aleatorio.

d) Fin.

69. Insertar ABB desequilibrado peor caso:

a) O(log n)

b) O(n)

c) O(1)

d) O(n^2)

70. Búsqueda media Tabla Hash:

a) O(1)

b) O(n)

c) O(log n)

d) O(n log n)

71. Estructura LIFO:

a) Cola.

b) Pila (Stack).

c) Heap.

d) Grafo.

72. Cola prioridad eficiente usa:

a) Array.

b) Lista.

c) Binary Heap.

d) Pila.

73. Factor equilibrio AVL:

a) Altura izq - der.

b) Peso.

c) Nodos.

d) Grado.

74. Suma 1..n complejidad:

a) n

b) n!

c) n(n+1)/2

d) n^2

75. Recursión sin caso base:

a) 0

b) Stack Overflow.

c) Infinito ok.

d) No compila.

76. vector push_back amortizado:

a) O(n)

b) O(1)

c) O(log n)

d) O(n^2)

77. Colisión Hash:

a) Claves distintas, mismo hash.

b) Tabla llena.

c) Error.

d) No found.

78. Algoritmo estable:

a) Rápido.

b) Poca memoria.

c) Mantiene orden relativos iguales.

d) No falla.

79. Sort estable:

a) QuickSort.

b) HeapSort.

c) MergeSort.

d) SelectionSort.

80. Buscar en array que cambia poco:

a) Lineal.

b) Ordenar una vez + Binaria.

c) Voraz.

d) Backtracking.

81. TSP optimización es:

a) P

b) NP-Hard

c) O(n^2)

d) O(1)

82. Teorema Maestro T(n)=4T(n/2)+n:

a) O(n)

b) O(n^2)

c) O(n log n)

d) O(n^3)

83. T(n)=T(n/2)+1:

a) O(n)

b) O(1)

c) O(log n)

d) O(n log n)

84. Componentes conexas no dirigido:

a) BFS/DFS.

b) Dijkstra.

c) TopoSort.

d) Floyd.

85. Hijo izquierdo en Heap vector:

a) 2*i

b) 2*i + 1

c) i/2

d) i + 1

86. Subconjuntos de n elementos:

a) n!

b) n^2

c) 2^n

d) n

87. Backtracking hallar 1 solución:

a) return true (propagar).

b) continue.

c) print.

d) exit.

88. BuildHeap complejidad:

a) O(n log n)

b) O(n)

c) O(1)

d) O(n^2)

89. Colores grafo bipartito:

a) 1

b) 2

c) 3

d) 4

90. Subestructura óptima NO solapada:

a) PD.

b) Divide y Vencerás.

c) Voraz.

d) Backtracking.

91. Extraer mínimo Min-Heap:

a) O(1)

b) O(log n)

c) O(n)

d) n log n

92. Detectar bipartito:

a) BFS 2 colores.

b) Dijkstra.

c) Kruskal.

d) Prim.

93. Mochila fraccionaria propiedad:

a) Elección voraz.

b) Solo PD.

c) NP.

d) Exp.

94. Preorden árbol:

a) Raíz-Izq-Der.

b) Izq-Raíz-Der.

c) Izq-Der-Raíz.

d) Niveles.

95. Inorden ABB:

a) Aleatorio.

b) Ordenado creciente.

c) Decreciente.

d) Hojas primero.

96. Max aristas dirigido V:

a) V(V-1)

b) V(V-1)/2

c) V^2

d) 2V

97. Restricción tiempo fuerte evitar:

a) O(n log n)

b) O(n)

c) O(n^2) o Exp.

d) Constantes grandes.

98. Tiempo mínimo DAG tareas:

a) Camino más largo (crítico).

b) MST.

c) BFS.

d) Flujo.

99. Caso base recursión array simple:

a) n

b) 0 o 1.

c) n/2

d) Inf.

100. std::map implementa:

a) Hash.

b) Árbol Rojo-Negro.

c) Vector.

d) Lista.

101. std::unordered_map implementa:

a) Tabla Hash.

b) AVL.

c) Heap.

d) Pila.

102. Hanoi T(n)=2T(n-1):

a) n^2

b) n

c) 2^n

d) n!

103. K-ésimo menor O(n):

a) QuickSelect.

b) MergeSort.

c) HeapSort.

d) Lineal repetida.

104. Algoritmos con relajación aristas:

a) BFS.

b) DFS.

c) Dijkstra/Bellman.

d) Topo.

SOLUCIONARIO

1. b 2. c 3. b 4. a 5. d

6. c 7. d 8. c 9. c 10. d

11. c 12. c 13. c 14. b 15. b

16. c 17. b 18. b 19. c 20. c

21. b 22. b 23. c 24. b 25. b

26. c 27. d 28. b 29. c 30. b

31. c 32. b 33. c 34. d 35. b

36. b 37. c 38. b 39. b 40. b

41. b 42. a 43. c 44. b 45. b

46. c 47. b 48. c 49. a 50. b

51. b 52. c 53. b 54. b 55. b

56. c 57. b 58. c 59. b 60. a

61. b 62. b 63. b 64. b 65. b

66. c 67. b 68. b 69. b 70. a

71. b 72. c 73. a 74. c 75. b

76. b 77. a 78. c 79. c 80. b

81. b 82. b 83. c 84. a 85. b

86. c 87. a 88. b 89. b 90. b

91. b 92. a 93. a 94. a 95. b

96. a 97. c 98. a 99. b 100. b

101. a 102. c 103. a 104. c


