Esquema de vuelta atrás
(backtracking)
Curso 26/27
Clase 2

Módulo que escriba en pantalla los números
binarios de 10 cifras con un número par de 0
void nBinariosNbits(tvector v, int N, int etapa) {
for (int i = 0; i <= 1; i++) {
v[etapa] = i;
if (etapa == N-1){
if (contarCeros(v, N)%2==0) {
mostrarVector(v, N);
}
} else
nBinariosNbits(v, N, etapa+1);
}
}
Llamada: nBinariosNbits(v, 10, 0);

Permutaciones de los números del 1 al 4
• Deben aparecer todos los valores del 1 al 4, sin repetir ninguno
• Deben salir todas las permutaciones posibles (hay 4!)
¿Qué habría que hacer?

Generar todos los números con 4 cifras del 1
al 4
1 1 1 1
1 1 1 2
1 1 1 3
…
1 2 1 1
1 2 1 2
…
2 1 1 1
2 1 1 2
…
2 4 4 4
3 1 1 1
3 1 1 2
…
4 4 4 1
4 4 4 2
4 4 4 3
4 4 4 4

Generar todos los números con 4 cifras del 1
al 4
| void | numerosCifras1a4 |      |                       | (tvector | v, int | N, int | etapa) { |
| ---- | ---------------- | ---- | --------------------- | -------- | ------ | ------ | -------- |
|      | for              | (int | i = 1; i <= 4; i++) { |          |        |        |          |
v[etapa] = i;
|     |     | if  | (etapa == N-1) |     |     |     |     |
| --- | --- | --- | -------------- | --- | --- | --- | --- |
mostrarVector(v, N);
else
numerosCifras1a4(v, N, etapa+1);
}
}
•
Llamada inicial: numerosCifras1a4 (v, 4, 0)

Generar todos los números con 4 cifras del 0
al 2
0 0 0 0
0 0 0 1
0 0 0 2
0 0 1 0
…
1 0 0 0
1 0 0 1
1 0 0 2
1 0 1 0
¿Qué habría que modificar?
…
2 0 0 0
2 0 0 1
…
2 2 1 2
2 2 2 0
2 2 2 1
2 2 2 2

Generar todos los números con 4 cifras del 0
al 2
| void | numerosCifras0a2 |      |                       | (tvector | v, int | N, int | etapa) { |
| ---- | ---------------- | ---- | --------------------- | -------- | ------ | ------ | -------- |
|      | for              | (int | i = 0; i <= 2; i++) { |          |        |        |          |
v[etapa] = i;
|     |     | if  | (etapa == N-1) |     |     |     |     |
| --- | --- | --- | -------------- | --- | --- | --- | --- |
mostrarVector(v, N);
else
numerosCifras0a2(v, N, etapa+1);
}
}
•
Llamada inicial: numerosCifras0a2(v, 4, 0);

Generar todos los números con 8 cifras del 0
al 2
¿Qué habría que modificar?

Generar todos los números con 8 cifras del 0
al 2
| void | numerosCifras0a2 |      |                       | (tvector | v, int | N, int | etapa) { |
| ---- | ---------------- | ---- | --------------------- | -------- | ------ | ------ | -------- |
|      | for              | (int | i = 0; i <= 2; i++) { |          |        |        |          |
v[etapa] = i;
|     |     | if  | (etapa == N-1) |     |     |     |     |
| --- | --- | --- | -------------- | --- | --- | --- | --- |
mostrarVector(v, N);
else
numerosCifras0a2(v, N, etapa+1);
}
}
•
Llamada inicial: numerosCifras0a2(v, 8, 0);

Hay que distinguir claramente:
• Etapas de la construcción de la solución
(número de cifras que tiene cada valor que
escribimos)
• Opciones en cada etapa de la solución
(valores posibles en cada posición)

Permutaciones de los números del 1 al 4
| 1 2 3 4 | 3 1 2 4 |                            |
| ------- | ------- | -------------------------- |
| 1 2 4 3 | 3 1 4 2 |                            |
| 1 3 2 4 | 3 2 1 4 |                            |
| 1 3 4 2 | 3 2 4 1 |                            |
| 1 4 2 3 | 3 4 1 2 |                            |
| 1 4 3 2 | 3 4 2 1 |                            |
| 2 1 3 4 | 4 1 2 3 | ¿Qué habría que modificar? |
| 2 1 4 3 | 4 1 3 2 |                            |
| 2 3 1 4 | 4 2 1 3 |                            |
| 2 3 4 1 | 4 2 3 1 |                            |
| 2 4 1 3 | 4 3 1 2 |                            |
| 2 4 3 1 | 4 3 2 1 |                            |

Generar todos los números con 4 cifras del 1 al 4 -
¿Qué hay que modificar para las permutaciones?
| void | numerosCifras1a4 |      |                       | (tvector | v, int | N, int | etapa) { |
| ---- | ---------------- | ---- | --------------------- | -------- | ------ | ------ | -------- |
|      | for              | (int | i = 1; i <= 4; i++) { |          |        |        |          |
v[etapa] = i;
|     |     | if  | (etapa == N-1) |     |     |     |     |
| --- | --- | --- | -------------- | --- | --- | --- | --- |
mostrarVector(v, N);
else
numerosCifras1a4(v, N, etapa+1);
}
}
• Llamada inicial: numerosCifras1a4 (v, 4, 0)

Permutaciones de los números del 1 al 4
void permutacionesFB (tvector v, int N, int etapa) {
for (int i = 1; i <= 4; i++) {
v[etapa] = i;
if (etapa == N-1) {
if (hayRepetidos(v, N)==false) {
mostrarVector(v, N);
}
}
else
permutacionesFB(v, N, etapa+1);
}
}
Llamada inicial: permutacionesFB(v, 4, 0);

Permutaciones de los números del 1 al 4
bool hayRepetidos(tvector v, int n) {
bool rep;
rep = false;
for (int i=0; i<n; i++) {
for(int j=i+1; j<n; j++) {
if(v[i]==v[j])
rep = true;
}
}
return rep;
}

Permutaciones de los números del 1 al 4
• Esquema de fuerza bruta:
• Se generan todos los números de 4 cifras con
valores del 1 al 4
• Solo se muestran cuando no hay repetidos
• ¿Se puede mejorar?

Permutaciones de los números del 1 al 4
void permutaciones (tvector v, int N, int etapa) {
for (int i = 1; i <= 4; i++) {
v[etapa] = i;
if (hayRepetidos(v, etapa)==false) {
if (etapa == N-1) {
mostrarVector(v, N);
}
else
permutaciones(v, N, etapa+1);
}
}
}
Llamada inicial: permutaciones(v, 4, 0);

Permutaciones de los números del 1 al 4
• Se van comprobando soluciones parciales
• Si es aceptable (factible), continuamos
• Si no es aceptable, no hace falta seguir con esa
solución parcial

Permutaciones de los números del 1 al 4
• Además, en este caso, hayRepetidos se puede mejorar:
Solo hace falta comprobar que el último que se ha puesto no está repetido
bool hayRepetidos(tvector v, int n) {
bool rep;
rep = false;
for (int i=0; i<n-1; i++) {
if(v[i]==v[n-1])
rep = true;
}
}
return rep;
}

Esquema de Backtracking o Vuelta atrás
(todas las soluciones)
Módulo VueltaAtrás (etapa)
inicio
IniciarOpciones
repetir
SeleccionarNuevaOpción
si Aceptable entonces
AnotarOpción
si SoluciónCompleta entonces
usar Solución
si no
VueltaAtrás (etapa_siguiente)
CancelarAnotación
finsi
finsi
hasta ÚltimaOpción
fin

| Esquema de Backtracking |     |     |     | o Vuelta atrás |     |     |     |     |
| ----------------------- | --- | --- | --- | -------------- | --- | --- | --- | --- |
• Se utiliza para resolver problemas donde la solución se pueda
| expresar | como | una secuencia |     | de decisiones. |     |     |     |     |
| -------- | ---- | ------------- | --- | -------------- | --- | --- | --- | --- |
• Se generan todas las secuencias de forma sistemática y organizada
•
Es un método exhaustivo de prueba y error: Se hace un recorrido en
profundidad del espacio o árbol de búsqueda. Cuando se encuentra
| con         | un camino  | acabado      | o    | por el que | no se | puede | continuar, | el  |
| ----------- | ---------- | ------------ | ---- | ---------- | ----- | ----- | ---------- | --- |
| algoritmo   | lo intenta | por          | otro | camino     |       |       |            |     |
| • Si existe | solución,  | se encuentra |      |            |       |       |            |     |
•
| Coste | exponencial | en el | caso | peor |     |     |     |     |
| ----- | ----------- | ----- | ---- | ---- | --- | --- | --- | --- |

Backtrack en inglés:
- Volver hacia atrás
- Desandar el camino
- Retroceder
- Retractarse
- Cambiar de opinión

Esquema de Backtracking o Vuelta atrás
Varias versiones:
- Una solución cualquiera
- Todas las soluciones
- Mejor solución
