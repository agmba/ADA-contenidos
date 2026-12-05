Esquema de vuelta atrás
(backtracking)
Curso 26/27
Clase 1

Módulo que escriba en pantalla los números
binarios de 3 cifras
0 0 0
0 0 1
0 1 0
0 1 1
1 0 0
1 0 1
1 1 0
1 1 1

Módulo que escriba en pantalla los números
binarios de 3 cifras
void nBinarios3bits() {
| for | (int | i = 0; i <= 1; i++) { |                       |                            |
| --- | ---- | --------------------- | --------------------- | -------------------------- |
|     | for  | (int                  | j = 0; j <= 1; j++) { |                            |
|     |      | for                   | (int                  | k = 0; k <= 1; k++) {      |
|     |      |                       | cout                  | <<i<<" "<<j<<" "<<k<<endl; |
}
}
}
}

¿Qué escribe este módulo?
void QueEscribe() {
for (int i = 0; i <= 1; i++) {
cout << i << " ";
for (int j = 0; j <= 1; j++) {
cout << j << " ";
for (int k = 0; k <= 1; k++) {
cout << k <<endl;
}
}
}
}

¿Qué escribe este módulo?
0 0 0
1
1 0
1
1 0 0
1
1 0
1

Módulo que escriba en pantalla los números
decimales de 3 cifras
0 0 0
0 0 1
0 0 2
. . .
0 0 9
0 1 0
0 1 1
0 1 2
0 1 3
...
0 9 7
0 9 8
0 9 9
1 0 0
. . .
9 9 9

Módulo que escriba en pantalla los números
decimales de 3 cifras
void nDecimales3cifras() {
for (int i = 0; i <= 9; i++) {
for (int j = 0; j <= 9; j++) {
for (int k = 0; k <= 9; k++) {
cout <<i<<" "<<j<<" "<<k<<endl;
}
}
}
}

¿Qué habría que modificar para. . .?
• Módulo que escriba en pantalla los números en base octal de 5 cifras
• Módulo que escriba en pantalla los números en base hexadecimal de
4 cifras

Módulo que escriba en pantalla los números
binarios de 4 cifras
0 0 0 0 1 0 0 0
0 0 0 1 1 0 0 1
0 0 1 0 1 0 1 0
0 0 1 1 1 0 1 1
0 1 0 0 1 1 0 0
0 1 0 1 1 1 0 1
0 1 1 0 1 1 1 0
0 1 1 1 1 1 1 1

Módulo que escriba en pantalla los números
binarios de 4 cifras
void nBinarios4bits() {
for (int p = 0; p <= 1; p++) {
for (int i = 0; i <= 1; i++) {
for (int j = 0; j <= 1; j++) {
for (int k = 0; k <= 1; k++) {
cout <<p<<" "<<i<<" "<<j<<" "<<k<<endl;
}
}
}
}
}

Módulo que escriba en pantalla los números
decimales de 4 cifras
| 0 0 0 0  | 1 0 0 0  | 9 0 0 0  |
| -------- | -------- | -------- |
| 0 0 0 1  | 1 0 0 1  | 9 0 0 1  |
| 0 0 0 2  | 1 0 0 2  | 9 0 0 2  |
| 0 0 0 3  | 1 0 0 3  | 9 0 0 3  |
| . . .    | . . .    | . . .    |
| 0 0 1 0  | 1 0 1 0  | 9 0 1 0  |
0 0 1 1 1 0 1 1 . . . . . . . . . . . . . . . . . . . . . 9 0 1 1
| 0 0 1 2  | 1 0 1 2  | 9 0 1 2  |
| -------- | -------- | -------- |
| 0 0 1 3  | 1 0 1 3  | 9 0 1 3  |
| ...      | ...      | ...      |
| 0 0 9 7  | 1 0 9 7  | 9 0 9 7  |
| 0 0 9 8  | 1 0 9 8  | 9 0 9 8  |
| 0 0 9 9  | 1 0 9 9  | 9 0 9 9  |
| 0 1 0 0  | 1 1 0 0  | 9 1 0 0  |
| . . .    | . . .    | . . .    |
| 0 9 9 9  | 1 9 9 9  | 9 9 9 9  |

Módulo que escriba en pantalla los números
decimales de 4 cifras
void nDecimales4cifras() {
for (int p = 0; p <= 9; p++) {
for (int i = 0; i <= 9; i++) {
for (int j = 0; j <= 9; j++) {
for (int k = 0; k <= 9; k++) {
cout <<p<<" "<<i<<" "<<j<<" "<<k<<endl;
}
}
}
}
}

Módulo que, dado n (entre 1 y 4), escriba en
pantalla los números binarios de n cifras
| n: 3 | 0 0 0  | n: 2 | 0 0  |
| ---- | ------ | ---- | ---- |
|      | 0 0 1  |      | 0 1  |
|      | 0 1 0  |      | 1 0  |
|      | 0 1 1  |      | 1 1  |
1 0 0
1 0 1
1 1 0
1 1 1

Módulo que, dado n (entre 1 y 4), escriba en
pantalla los números binarios de n cifras
¿Qué habría que hacer?

Módulo que, dado n (entre 1 y 4), escriba en
pantalla los números binarios de n cifras
// Pre = {1 <= n <= 4}
else {
void nBinarios4bitsomenos(int n) {
cout <<p<<" "<<i<<" "<<j<<endl;
for (int p = 0; p <= 1; p++) {
}
if (n > 1) {
}
for (int i = 0; i <= 1; i++) {
}
if (n > 2) {
else {
for (int j = 0; j <= 1; j++) { cout <<p<<" "<<i<< endl;
if (n>3) { }
for (int k = 0; k <= 1; k++) { }
}
cout <<p<<" "<<i<<" "<<j<<" "<<k<<endl;
else {
}
cout <<p<<endl;
}
}
}
}

Módulo que escriba en pantalla los números
binarios de 10 cifras
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 1
¿Cómo lo implementamos?
0 0 0 0 0 0 0 0 1 0
0 0 0 0 0 0 0 0 1 1
0 0 0 0 0 0 0 1 0 0
0 0 0 0 0 0 0 1 0 1
. . . .
1 1 1 1 1 1 1 1 1 1

Módulo que, dado n entre 1 y 10, escriba en
pantalla los números binarios de n cifras
¿Qué habría que hacer?

Módulo que, dado n entre 1 y 10, escriba en
pantalla los números binarios de n cifras que
tengan un número par de 0
¿Qué habría que hacer?

¿Y si diseñamos estos algoritmos
usando un vector para
almacenar los valores?
Por lo menos, será más fácil hacer
comprobaciones antes de mostrar
lo que queramos...

Módulo que escriba en pantalla los números
binarios de 3 cifras
0 0 0
0 0 1
0 1 0
0 1 1
1 0 0
1 0 1
1 1 0
1 1 1

Módulo que escriba en pantalla los números
binarios de 3 cifras
const int MAX = 10;
typedef int tvector[MAX];
| // PRE = { 1 <= N <= MAX | }   |     |
| ------------------------ | --- | --- |
// Muestra las N primeras casillas del vector v
| void mostrarVector(tvector | v, int | N) { |
| -------------------------- | ------ | ---- |
for (int i = 0; i<N;i++) {
cout << v[i] << " ";
}
cout << endl;
}
| void nBinarios3bitsVector(tvector |     | v) { |
| --------------------------------- | --- | ---- |
¿¿ Cómo lo implementamos ??

Módulo que escriba en pantalla los números
binarios de 3 cifras
| void | nBinarios3bitsVector(tvector |      |                       |     | v) { |
| ---- | ---------------------------- | ---- | --------------------- | --- | ---- |
|      | for                          | (int | i = 0; i <= 1; i++) { |     |      |
v[0] = i;
|     | for | (int | j = 0; j <= 1; j++) { |     |     |
| --- | --- | ---- | --------------------- | --- | --- |
v[1] = j;
|     |     | for | (int | k = 0; k <= 1; k++) { |     |
| --- | --- | --- | ---- | --------------------- | --- |
v[2] = k;
mostrarVector(v, 3);
}
}
}
}

Módulo que escriba en pantalla los números
binarios de 3 cifras con un número par de 0
0 0 1
0 1 0
1 0 0
1 1 1

Módulo que escriba en pantalla los números
binarios de 3 cifras con un número par de 0
void nBinarios3bitsPar0Vector(tvector v) {
for (int i = 0; i <= 1; i++) {
v[0] = i;
for (int j = 0; j <= 1; j++) {
v[1] = j;
for (int k = 0; k <= 1; k++) {
v[2] = k;
if (contarCeros(v, 3)%2==0)
mostrarVector(v, 3);
}
}
}
}

¿Y si diseñamos estos algoritmos
usando recursividad?
Porque sigue siendo complicado añadir un
bucle para cada nueva cifra...

Módulo que escriba en pantalla los números
binarios de 3 cifras
void nBinarios3bitsVector(tvector v) {
for (int i = 0; i <= 1; i++) {
v[0] = i;
for (int j = 0; j <= 1; j++) {
v[1] = j;
for (int k = 0; k <= 1; k++) {
v[2] = k;
mostrarVector(v, 3);
}
}
}
}

Módulo que escriba en pantalla los números
binarios de 3 cifras
| etapa 1 | etapa 2 | etapa 3 |
| ------- | ------- | ------- |
| 0       | 0       | 0       |
1
|     | 1   | 0   |
| --- | --- | --- |
1
| 1   | 0   | 0   |
| --- | --- | --- |
1
|     | 1   | 0   |
| --- | --- | --- |
1

Módulo que escriba en pantalla los números
binarios de 3 cifras
| void | nBinariosNbits(tvector |                       | v, int | N, int | etapa) { |
| ---- | ---------------------- | --------------------- | ------ | ------ | -------- |
| for  | (int                   | i = 0; i <= 1; i++) { |        |        |          |
v[etapa] = i;
|     | if (etapa == N-1) |     |     |     |     |
| --- | ----------------- | --- | --- | --- | --- |
mostrarVector(v, N);
else
nBinariosNbits(v, N, etapa+1);
}
}
Llamada: nBinariosNbits(v, 3, 0);

Módulo que escriba en pantalla los números
binarios de 10 cifras
¿Qué habría que hacer?

Módulo que escriba en pantalla los números
binarios de 10 cifras
| void | nBinariosNbits(tvector |                       | v, int | N, int | etapa) { |
| ---- | ---------------------- | --------------------- | ------ | ------ | -------- |
| for  | (int                   | i = 0; i <= 1; i++) { |        |        |          |
v[etapa] = i;
|     | if (etapa == N-1) |     |     |     |     |
| --- | ----------------- | --- | --- | --- | --- |
mostrarVector(v, N);
else
nBinariosNbits(v, N, etapa+1);
}
}
Llamada: nBinariosNbits(v, 10, 0);

Módulo que escriba en pantalla los números
binarios de 10 cifras con un número par de 0
¿Qué habría que hacer?

Módulo que escriba en pantalla los números
binarios de 10 cifras con un número par de 0
void nBinariosNbits(tvector v, int N, int etapa) {
for (int i = 0; i <= 1; i++) {
v[etapa] = i;
if (etapa == N-1) {
if (contarCeros(v, N)%2==0) {
mostrarVector(v, N);
}
} else
nBinariosNbits(v, N, etapa+1);
}
}
Llamada: nBinariosNbits(v, 10, 0);

Módulo que escriba en pantalla los números
decimales de 5 cifras
¿Qué habría que hacer?

Módulo que escriba en pantalla los números
decimales de 5 cifras
| void | nDecimalesNbits(tvector |                       | v, int | N, int | etapa) { |
| ---- | ----------------------- | --------------------- | ------ | ------ | -------- |
| for  | (int                    | i = 0; i <= 9; i++) { |        |        |          |
v[etapa] = i;
|     | if (etapa == N-1) |     |     |     |     |
| --- | ----------------- | --- | --- | --- | --- |
mostrarVector(v, N);
else
nDecimalesNbits(v, N, etapa+1);
}
}
Llamada: nDecimalesNbits(v, 5, 0);

Permutaciones de los números del 1 al 4
• Deben aparecer todos los valores del 1 al 4, sin repetir ninguno
• Deben salir todas las permutaciones posibles (hay 4!)
1234, 1243, 1324, 1342, 1423, 1432, 2134, ….
¿Qué habría que hacer?
