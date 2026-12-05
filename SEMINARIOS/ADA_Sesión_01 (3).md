Análisis y diseño de algoritmos Sesión 01
Contenidos que se trabajarán en la sesión
- Análisis de la complejidad de un algoritmo. Complejidad algorítmica.
- Tamaño del problema (n). Operaciones elementales. T(n)
- Función de crecimiento. Notaciones asintóticas: Ο, Ω, Θ
- Caso mejor, caso peor
Ejercicio 1
Para cada uno de los siguientes fragmentos de código calcula cuántas operaciones aritméticas se
realizan. Calcula también el número de comparaciones. ¿De qué depende el tamaño del
problema? Expresa en cada caso la correspondiente función T(n). Identifica, luego, su orden de
complejidad.
for (int i=1; i<=n;i++)
x ++;
____________________________________________________________
for (int i=1; i<=n;i++)
for (int j= 1; j<=n;j++)
for (int k = 1; k<=n; k++)
x ++;
____________________________________________________________
i = 1;
do {
x ++;
i = i + 2;
} while ( i <= n);
____________________________________________________________
for (int i = 1;i<=n; i++)
for (int j=1; j<=i; j++)
x ++;
____________________________________________________________
x = 1;
while (x < n)
x = 2 * x;
Ejercicio 2
Analiza el siguiente algoritmo. Para ello, responde a las siguientes preguntas.
a) ¿Qué problema resuelve, qué hace el algoritmo?
b) ¿Cómo resuelve el problema, qué estrategia utiliza?
c) ¿Te resulta familiar este tipo de algoritmo?
d) Identifica la variable que determina el tamaño del problema.
e) ¿Qué operaciones podemos elegir como medidas significativas?
f) Calcula T(n) y su orden de complejidad.

{Q} ≡ {a = A ∧ a ≥ 0 ∧ b = B ∧ b ≥ 0}
u = 0;
while (a > 0) {
if ( a%2 == 1 ) { // a es impar
u = u + b;
}
a = a / 2; // división entera
b = b * 2;
}
return u;
{R} ≡ {u = A*B}
Ejercicio 3
Analiza el siguiente algoritmo. Para ello, responde a las siguientes preguntas.
a) ¿Qué problema resuelve, qué hace el algoritmo?
b) ¿Cómo resuelve el problema, qué estrategia utiliza?
c) ¿Te resulta familiar este tipo de algoritmo?
d) Identifica la variable que determina el tamaño del problema.
e) ¿Qué operaciones podemos elegir como medidas significativas?
f) Calcula T(n) y su orden de complejidad.
{Q} ≡ {n ≥ 0}
a = 0;
b = n + 1;
while (b != a+1) {
m = (a + b) / 2;
mm = m * m;
if (mm <= n)
a = m;
else
b = m;
}
return a;
{R} ≡ {a2 ≤ n < (a+1)2}
Test 1
Considera la función siguiente, aplicada a un vector a de N elementos donde todos los
elementos son distintos.
int minimo (int a[N]) {
int min;
min = a[0];
for (int i = 1; i<N; i++)
if (min > a[i])
min = a[i];
return min;
}
Entonces, el número de asignaciones a la variable min para los casos mejor y peor es,
respectivamente:
a) 0 y n b) 1 y n c) 0 y n-1 d) 1 y n-1

Test 2
Considera la siguiente función. La medida significativa es el incremento de x (la instrucción x++).
int cuenta (int n) {

int x = 0;

for (int i = 1; i <= n; i++) {
|     |     |     |
| --- | --- | --- |
for (int j = 1; j <= i; j++) {
|     |            | x++;  |
| --- | ---------- | ----- |
|     |   }        |       |
|     | }          |       |
|     | return x;  |       |
}

Entonces, T(n) y el orden de complejidad es:
𝑛  ∈ Θ (𝑛)
| a)  𝑇(𝑛)  | =                         |     |
| --------- | ------------------------- | --- |
| b)  𝑇(𝑛)  | = 𝑛 𝑙𝑜𝑔 𝑛  ∈ Θ (𝑛 𝑙𝑜𝑔 𝑛)  |     |
2
| c)  𝑇(𝑛)  | = 𝑛 (𝑛+1)   ∈ Θ (𝑛 | 2 )  |
| --------- | ------------------ | ---- |
2
|           | 2            | 2   |
| --------- | ------------ | --- |
| d)  𝑇(𝑛)  | = 𝑛   ∈ Θ (𝑛 | )   |

Ejercicio adicional
Escribe una función que, dado un vector de N enteros y un entero x, devuelva el número de veces
que está x en el vector.

Analiza la complejidad del algoritmo respondiendo a las siguientes preguntas.
a)   Identifica el tamaño del problema.
b)   ¿Qué operaciones podemos elegir como medidas significativas?
c)   Caracteriza el caso mejor y peor.
d)   Calcula T(n) para el caso mejor y peor para las medidas significativas elegidas.
