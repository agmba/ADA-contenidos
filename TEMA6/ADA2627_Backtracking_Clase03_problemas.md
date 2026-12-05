Esquema de vuelta atrás
(backtracking)
Curso 26/27
Clase 3 - Problemas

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

Números binarios sin dos 1 seguidos
Dado un número entero positivo N, diseñar un
algoritmo que muestre por pantalla todos los
números binarios de N cifras que no contengan
dos 1 consecutivos.
Resultado para N = 3:
000 001 010 100 101
(No se muestran 011, 110 ni 111)

Lanzamientos de dados que suman S
Dado un número de dados 𝑁 y una puntuación
objetivo 𝑆, diseñar un algoritmo que muestre por
pantalla todas las tiradas posibles de los 𝑁
dados
cuya suma sea exactamente 𝑆.
| Ejemplo para 𝑁 | = 3 dados y suma 𝑆 |       | = 5:  |       |       |
| -------------- | ------------------ | ----- | ----- | ----- | ----- |
| 1 1 3          | 1 2 2              | 1 3 1 | 2 1 2 | 2 2 1 | 3 1 1 |

Subconjuntos de suma dada
Sea W una secuencia de enteros no negativos y M
un número entero positivo.
Diseñar un algoritmo para encontrar todos los
posibles subconjuntos de W cuya suma sea
exactamente M.
W = [1, 2, 3, 4, 6] M = 7
Soluciones: [1, 6] [1, 2, 4] [3, 4]
