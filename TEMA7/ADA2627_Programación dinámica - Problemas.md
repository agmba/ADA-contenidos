Programación dinámica
Problemas
Curso 26/27

Subir la escalera
Tienes que subir una escalera de N peldaños.
En cada paso puedes subir 1, 2 o 3 peldaños.
Diseña un algoritmo que calcule de cuántas formas distintas puedes
llegar exactamente al peldaño N.
Ejemplo:
| Para N = 4, hay 7 formas:  | 1+1+1+1,  | 1+1+2,  | 1+2+1,  |     |
| -------------------------- | --------- | ------- | ------- | --- |
|                            | 2+1+1,    | 2+2,    | 1+3,    | 3+1 |

Subir la escalera
formas[0..N]
0 1 2 3 4
formas[i]: número de formas distintas de llegar hasta el peldaño i
Si estoy en el peldaño 4, ¿desde qué peldaños he podido dar el último
paso?
- Desde el peldaño 3, con un paso de 1
- Desde el peldaño 2, con un paso de 2
- Desde el peldaño 1, con un paso de 3
formas[4] = formas[3]+formas[2]+formas[1]

Subir la escalera
0 1 2 3 4
formas[i]: número de formas distintas de llegar hasta el peldaño i
Peldaño 0 (suelo): 1 forma
Peldaño 1: 1 forma (1 paso de 1)
Peldaño 2: 2 formas (1+1, 2)
Peldaño 3: formas[2]+formas[1]+formas[0]

Caminos mínimos en una cuadrícula con costes
Dada una matriz de tamaño 𝑁×𝑀donde cada casilla  𝑖, 𝑗 contiene un peaje
| o coste positivo 𝐶 |     | 𝑖 𝑗 |     |     |     | 0,0 |
| ------------------ | --- | --- | --- | --- | --- | --- |
, un robot parte de la esquina superior izquierda
y debe llegar a la esquina inferior derecha (N-1, M-1).
En cada movimiento solo puede avanzar una casilla hacia la derecha o una
casilla hacia abajo. Calcula el coste mínimo del trayecto.
Ejemplo: (3×3)
|     | 1 3 | 1   |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- |
𝐶 =
|       | 1 5    | 1            |       |       |        |     |
| ----- | ------ | ------------ | ----- | ----- | ------ | --- |
|       | 4 2    | 1            |       |       |        |     |
| Coste | mínimo | = 7 (camino: | 1 → 3 | → 1 → | 1 → 1) |     |

Caminos mínimos en una cuadrícula con costes
Necesitamos una matriz costeMin del mismo tamaño que la matriz de
costes, 𝑁×𝑀.
costeMin[i][j] = coste mínimo acumulado para llegas desde (0, 0) hasta (i, j)
Si estoy en la casilla (i, j), ¿dónde he podido estar en el paso anterior?
- de arriba (i-1, j)
- de la izquierda (i, j-1)

Caminos mínimos en una cuadrícula con costes
Caso general:
costeMin[i][j] = C[i][j] + min (costeMin[i-1][j], costeMin[i][j-1])
Casos base: los bordes de la matriz
- costeMin[0][0] = C[0][0]
- Primera fila (i=0): solo puede venir de la izquierda:
costeMin[0][j] = C[0][j] + costeMin[0, j-1]
- Primera columna (j=0): solo puede venir desde arriba
costeMin[i][0] = C[i][0] + costeMin[i-1][0]

Caminos mínimos en una cuadrícula con costes
| 1 3 | 1   |     | 1   | 4 5 |
| --- | --- | --- | --- | --- |
𝐶 =
| 1 5 | 1   | costeMin | =  2 | 7 6 |
| --- | --- | -------- | ---- | --- |
| 4 2 | 1   |          | 6    | 8 7 |
¿Cómo recuperar por dónde hay que pasar para obtener el camino mínimo?
Mirando desde el final: vengo del vecino que tenga el menor costeMin
(2, 2) àmínimo (1, 2)=6, (2,1) = 8 à venimos de (1, 2) à mínimo (0, 2)=5, (1, 1) =
7 à venimos de (0, 2) à venimos de (0, 1) à venimos de (0, 0)

Cambio de monedas óptimo
Disponemos de monedas de valores 𝑀 = 𝑚 , 𝑚 , … , 𝑚 (en cantidad
! " #
ilimitada) y queremos devolver un importe exacto 𝐶.
Calcula el mínimo número de monedas necesario para sumar 𝐶
utilizando programación dinámica.
Ejemplo: 𝑀 = 1,3,4 , 𝐶= 6
Resultado: 2 monedas (3+3)

Cambio de monedas óptimo
0 1 2 3 4 5 6
minMonedas[0..C]
M = {1, 3, 4}
minMonedas[x] = mínimo número de monedas necesario para sumar
exactamente el importe x
Si ya tengo 6 céntimos en la mano, ¿cuál ha podido ser la última moneda? -
Moneda de 1: antes tenía 5 cts à total monedas: 1 + minMonedas[5]
- Moneda de 3: antes tenía 3 cts à total monedas: 1 + minMonedas[3]
- Moneda de 4: antes tenía 2 cts à total monedas: 1 + minMonedas[2]

Cambio de monedas óptimo
0 1 2 3 4 5 6
Casos iniciales:
minMonedas[0]=0
minMonedas[i]=+INFINITO (para i de 1 a C)
Caso general:
minMonedas[x] = 1 + min (minMonedas[x-m ] para todas las monedas ≤ x)
i
