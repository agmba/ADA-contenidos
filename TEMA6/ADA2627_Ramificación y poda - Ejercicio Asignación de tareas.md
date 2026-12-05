| Análisis y diseño de algoritmos  |     |     |     |     |     |     |
| -------------------------------- | --- | --- | --- | --- | --- | --- |
Problema: Asignación de tareas

Hay que asignar n tareas a n agentes, de forma que cada agente realice exactamente una tarea.

En la tabla T están los datos que indican el tiempo que tarda cada agente en realizar cada tarea. T[i, j] representa el
tiempo que el agente i tarda en realizar la tarea j.

Se pide conocer la asignación óptima de tareas de modo que la suma total de tiempos sea mínima.
|     |     |   1    | 2   | 3   | 4   |     |
| --- | --- | ------ | --- | --- | --- | --- |
|     |     | a  94  | 1   | 54  | 68  |     |
|     |     | b  74  | 10  | 88  | 82  |     |
|     |     | c  62  | 88  | 8   | 76  |     |
|     |     | d  11  | 74  | 81  | 21  |     |

Etapa k: asignar al agente k un trabajo

Estimación de coste mínimo: coste mínimo de cada agente (se asignan sin comprobar si hay repetidos; optimista)
| Estimación coste mínimo  | a   | b   | c   | d   |     |     |
| ------------------------ | --- | --- | --- | --- | --- | --- |
| Solución:                | 2   | 2   | 3   | 1   |     |     |
Esta estimación no es
Coste real:  1  10  8  11  Total  solución porque se repite la
| Estimación mínimo:  |     |     |     |     | 30  asignación del trabajo 2  |     |
| ------------------- | --- | --- | --- | --- | ----------------------------- | --- |
Estimación de coste máximo: coste máximo de cada agente (se asignan sin comprobar si hay repetidos; pesimista)
| Estimación coste máximo  | a   | b   | c   | d   |     |     |
| ------------------------ | --- | --- | --- | --- | --- | --- |
| Solución:                | 1   | 3   | 2   | 3   |     |     |
Esta estimación no es
Coste real:  94  88  88  81  Total  solución porque se repite la
| Estimación mínimo:  |     |     |     |     | 351  asignación del trabajo 3  |     |
| ------------------- | --- | --- | --- | --- | ------------------------------ | --- |

Partimos de la solución vacía
| NODO 0              | a   | b   | c   | d   |        |     |
| ------------------- | --- | --- | --- | --- | ------ | --- |
| Solución:           |     |     |     |     |        |     |
| Coste real:         |     |     |     |     | Total  |     |
| Estimación mínimo:  | 1   | 10  | 8   | 11  | 30     |     |
Nodos vivos: {N0 (30)}
Selección: nodo 0  à Ramificación del nodo 0:
En la estimación del coste mínimo no se tienen en cuenta los trabajos ya asignados en la solución parcial; pero se
pueden repetir los otros trabajos.
| NODO 1              | a   | b   | c   | d   |        |     |
| ------------------- | --- | --- | --- | --- | ------ | --- |
| Solución:           | 1   |     |     |     |        |     |
| Coste real:         | 94  |     |     |     | Total  |     |
| Estimación mínimo:  |     | 10  | 8   | 21  | 133    |     |

| NODO 2              | a   | b   | c   | d   |        |     |
| ------------------- | --- | --- | --- | --- | ------ | --- |
| Solución:           | 2   |     |     |     |        |     |
| Coste real:         | 1   |     |     |     | Total  |     |
| Estimación mínimo:  |     | 74  | 8   | 11  | 94     |     |

| NODO 3              | a   | b   | c   | d   |        |     |
| ------------------- | --- | --- | --- | --- | ------ | --- |
| Solución:           | 3   |     |     |     |        |     |
| Coste real:         | 54  |     |     |     | Total  |     |
| Estimación mínimo:  |     | 10  | 62  | 11  | 137    |     |

| NODO 4              | a   | b   | c   | d   |        |     |
| ------------------- | --- | --- | --- | --- | ------ | --- |
| Solución:           | 4   |     |     |     |        |     |
| Coste real:         | 68  |     |     |     | Total  |     |
| Estimación mínimo:  |     | 10  | 8   | 11  | 97     |     |

| Análisis y diseño de algoritmos  |     |     |     |     |
| -------------------------------- | --- | --- | --- | --- |
Nodos vivos: { N2 (94), N4 (97), N1 (133), N3 (137) }
Selección: nodo 2 (coste estimado menor: 94) à ramificación del nodo 2
| NODO 5              | a  b   | c   | d          |     |
| ------------------- | ------ | --- | ---------- | --- |
| Solución:           | 2  1   |     |            |     |
| Coste real:         | 1  74  |     |   Total    |     |
| Estimación mínimo:  |        | 8   | 21  104    |     |

| NODO 6              | a  b   | c   | d          |     |
| ------------------- | ------ | --- | ---------- | --- |
| Solución:           | 2  3   |     |            |     |
| Coste real:         | 1  88  |     |   Total    |     |
| Estimación mínimo:  |        | 62  | 11  162    |     |

| NODO 7              | a  b   | c   | d          |     |
| ------------------- | ------ | --- | ---------- | --- |
| Solución:           | 2  4   |     |            |     |
| Coste real:         | 1  82  |     |   Total    |     |
| Estimación mínimo:  |        | 8   | 11  102    |     |

Nodos vivos: { N4 (97), N7 (102), N5 (104), N1 (133), N3 (137), N6 (162) }
Selección: nodo 4 (coste estimado menor: 97) à ramificación del nodo 4
| NODO 8              | a  b    | c   | D          |     |
| ------------------- | ------- | --- | ---------- | --- |
| Solución:           | 4  1    |     |            |     |
| Coste real:         | 68  74  |     |   Total    |     |
| Estimación mínimo:  |         | 8   | 74  224    |     |

| NODO 9              | a  b    | c   | D         |     |
| ------------------- | ------- | --- | --------- | --- |
| Solución:           | 4  2    |     |           |     |
| Coste real:         | 68  10  |     |   Total   |     |
| Estimación mínimo:  |         | 8   | 11  97    |     |

| NODO 10             | a  b    | c   | D          |     |
| ------------------- | ------- | --- | ---------- | --- |
| Solución:           | 4  3    |     |            |     |
| Coste real:         | 68  88  |     |   Total    |     |
| Estimación mínimo:  |         | 62  | 11  229    |     |

Nodos vivos: { N9 (97), N7 (102), N5 (104), N1 (133), N3 (137), N6 (162), N8 (224), N10 (229) }
Selección: nodo 9 (coste estimado menor: 97) à ramificación del nodo 9
| NODO 11             | a  b    | c   | D          |     |
| ------------------- | ------- | --- | ---------- | --- |
| Solución:           | 4  2    | 1   |            |     |
| Coste real:         | 68  10  | 62  |   Total    |     |
| Estimación mínimo:  |         |     | 81  221    |     |

| NODO 12             | a  b    | c   | d         |     |
| ------------------- | ------- | --- | --------- | --- |
| Solución:           | 4  2    | 3   |           |     |
| Coste real:         | 68  10  | 8   |   Total   |     |
| Estimación mínimo:  |         |     | 11  97    |     |

Nodos vivos: {N12 (97), }
Selección: nodo 12 (coste estimado menor: 97) à ramificación del nodo 97
| NODO 13    | a  b  | c   | d   |     |
| ---------- | ----- | --- | --- | --- |
| Solución:  | 4  2  | 3   | 1   |     |
Coste real:  68  10  8  11  Total  es solución (no se mete en
| Estimación mínimo:  |     |     |   97  el conjunto de nodos vivos)  |     |
| ------------------- | --- | --- | ---------------------------------- | --- |

Mejor solución hasta ahora: [a 4, b 2, c 3, d 1] Coste: 97

Nodos vivos: { N7 (102), N5 (104), N1 (133), N3 (137), N6 (162), N8 (224), N10 (229), N11 (221)}

Podamos todos los nodos vivos cuya estimación mínima sea superior a 97:

Nodos vivos: {  }

La solución anterior es la mejor solución del problema
