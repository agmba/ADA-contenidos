Esquema de ramificación y
poda (Branch & Bound)
Curso 26/27

Ramificación y poda – Branch & Bound
• Se usa en problemas de optimización (mejor solución)
• Esquema similar al esquema de backtracking donde se priorizan los
nodos con soluciones parciales más prometedoras y se podan los
caminos que se sabe no van a mejorar la solución actual.
• No se hace un recorrido en profundidad del espacio de soluciones.
• Se van explorando las ramas con soluciones parciales más
prometedorasà Necesitamos una función de estimación

Ramificación y poda – Branch & Bound
• Nodo vivo: nodo del espacio de soluciones del que no se han generado aún
todos sus hijos
• Nodo muerto: nodo del que no se van a generar más hijos porque:
- No tiene más hijos
- No es factible
- No dará una solución mejor que la mejor solución hasta ahora
• Nodo en curso o en expansión: nodo del que se están generando hijos
• Se mantiene un conjunto de nodos vivos.
• Se generan todos los hijos del nodo en curso, que formarán parte del conjunto
de nodos vivos. El más prometedor de los nodos vivos pasa a ser el nodo en
expansión.

Gestión de nodos vivos
Estrategias para elegir el siguiente nodo del conjunto de nodos vivos:
LIFO (Pila), FIFO (Cola), Cola con prioridad con función de estimación
• LIFO: se realiza una exploración en profundidad de los nodos à
obtiene rápido una primera solución completa
• FIFO: se realiza una exploración en anchura de los nodos à se usa
poco a no ser que las soluciones estén cerca de la raíz
• Cola con prioridad: se necesita una función para estimar cuál es el
nodo vivo más prometedor (más prioritario) à dirige la búsqueda a
los nodos más prometedores, podando zonas grandes

Gestión de la cola con prioridad
(Supongamos un problema de minimización.)
Para saber qué nodo es más prometedor y cuándo podar, se calculan dos
estimaciones para cada nodo X :
- Cota optimista C (X): El mejor coste que se podría llegar a conseguir
opt
desde X en el escenario ideal (un límite inferior). Probablemente no
factible.
- Cota pesimista C (X): Un coste que podemos conseguir desde X (un límite
pes
superior). Por ejemplo, completando la solución de forma voraz.
• Se verifica que: C (X) ≤ Coste real(X) ≤ C (X)
opt pes

Gestión de la cola con prioridad
• ¿Qué nodo expandir? El más prometedor
Se saca de la cola el nodo vivo con menor cota optimista, C (X)
opt
• ¿Qué nodos vivos se pueden podar?
- CotaGlobal: el mejor coste real (de soluciones completas) o coste
pesimista encontrado hasta ahora
- Si C (X) ≥ CotaGlobal, se poda la rama (no hay que expandir ese
opt
nodo X)

Esquema de ramificación y poda
| Módulo | RamificaciónYPoda | ( ) devuelve | (MejorSolución, MejorCoste) |
| ------ | ----------------- | ------------ | --------------------------- |
inicio
iniciarColaPrioridad (CP)       // Ordenada de menor a mayor CotaOptimista
| Y <- | NodoRaíz() |     |     |
| ---- | ---------- | --- | --- |
insertar(CP, Y, CotaOptimista(Y))
MejorSolución <- Ninguna
MejorCoste <- +INFINITO      // O CotaPesimista(Y) si tenemos una heurística inicial
mientras NO EsVacía(CP) y CotaOptimista(Mínimo(CP)) < MejorCoste hacer
| Y <- | ExtraerMínimo(CP)       // Sacamos el nodo vivo más prometedor |     |     |
| ---- | -------------------------------------------------------------- | --- | --- |
| para | cada hijo X de Y hacer                                         |     |     |
si EsFactible(X) y CotaOptimista(X) < MejorCoste entonces
si EsSoluciónCompleta(X) entonces
|     | si CosteReal(X) < MejorCoste |                 | entonces |
| --- | ---------------------------- | --------------- | -------- |
|     | MejorCoste                   | <- CosteReal(X) |          |
|     | MejorSolución                | <- X            |          |
finsi
si no
Insertar(CP, X, CotaOptimista(X))
finsi
finsi
finpara
finmientras
fin

Ejemplo: asignación de tareas
N = 3 (3 trabajadores, 3 tareas)
Queremos asignar una tarea distinta a cada trabajador minimizando el
tiempo total.
| Trabajador | Tarea 0 | Tarea 1 | Tarea 2 | Mínimo de la fila |
| ---------- | ------- | ------- | ------- | ----------------- |
| T0         | 10      | 12      | 2       | 2                 |
| T1         | 8       | 3       | 9       | 3                 |
| T2         | 4       | 7       | 6       | 4                 |
C (X) = TiempoAcumulado (X) +  ∑ el mínimo de cada fila que quede
opt
Mejor coste inicial: +INFINITO

Ejemplo: asignación de tareas
- Nodo raíz (nadie asignado): C (X) = 0 + (2+3+4) = 9
opt
CP = [(Raíz, cota=9)]
- Extraemos (Raíz, cota=9) Expandimos las 3 opciones para T0:
- Hijo A (T0 se asigna Tarea 0, coste 10): Cota = 10 + (3+4) = 17
- Hijo B (T0 se asigna Tarea 1, coste 12): Cota = 12 + (3+4) = 19
- Hijo C (T0 se asigna Tarea 2, coste 2): Cota = 2 + (3+4) = 9
- Se insertan en CP = [(C, 9), (A, 17), (B, 19)]
- Extraemos (C, cota=9) Expandimos las tareas libres para T1:
- Hijo C1 (T1 se asigna Tarea 0, coste 8): Cota = (2+8) + 4 = 14
- Hijo C2 (T1 se asigna Tarea 1, coste 3): Cota = (2+3) + 4 = 9
- Se insertan en CP = [(C2, 9), C1(14), (A, 17), (B, 19)]

Ejemplo: asignación de tareas
- Extraemos (T2, cota=9) Expandimos la tarea libre a T2:
- Hijo C2a (T2 se asigna Tarea 0, coste 4): Solución completa: Coste real:2+3+4=9
Actualizar: Mejor coste = 9, Mejor solución = [2, 1, 0]
- Se revisan los nodos vivos en CP, eliminando los que tengan una cota
optimista > Mejor coste (9)
- CP = [C1(14), (A, 17), (B, 19)]
- Se podan todos los nodos de CP porque tienen una cota optimista mayor que 9
- Fin del algoritmo: Mejor solución = [2, 1, 0]

Ejemplo 2: asignación de tareas
N = 3 (3 trabajadores, 3 tareas)
Queremos asignar una tarea distinta a cada trabajador minimizando el
tiempo total.
| Trabajador | Tarea 0 | Tarea 1 | Tarea 2 | Mínimo de la fila |
| ---------- | ------- | ------- | ------- | ----------------- |
| T0         | 11      | 2       | 7       | 2                 |
| T1         | 9       | 3       | 8       | 3                 |
| T2         | 4       | 6       | 5       | 4                 |
C (X) = TiempoAcumulado (X) +  ∑ el mínimo de cada fila que quede
opt
Mejor coste inicial: +INFINITO

Ejemplo 2: asignación de tareas
- Nodo raíz (nadie asignado): C (X) = 0 + (2+3+4) = 9
opt
CP = [(Raíz, cota=9)]
- Extraemos (Raíz, cota=9) Expandimos las 3 opciones para T0:
- Hijo A (T0 se asigna Tarea 0, coste 11): Cota = 11 + (3+4) = 18
- Hijo B (T0 se asigna Tarea 1, coste 2): Cota = 2 + (3+4) = 9
- Hijo C (T0 se asigna Tarea 2, coste 7): Cota = 7 + (3+4) = 14
- Se insertan en CP = [(B, 9), (C, 14), (A, 18)]
- Extraemos (B, cota=9) Expandimos las tareas libres para T1:
- Hijo B1 (T1 se asigna Tarea 0, coste 9): Cota = (2+9) + 4 = 15
- Hijo B2 (T1 se asigna Tarea 2, coste 8): Cota = (2+8) + 4 = 14
- Se insertan en CP = [(B2, 14), (C, 14), (B1, 15), (A, 18)]

Ejemplo2: asignación de tareas
- Extraemos (B2, cota=14) Expandimos la tarea libre a T2:
- Hijo B2a (T2 se asigna Tarea 0, coste 4): Solución completa: Coste real:2+8+4=14
Actualizar: Mejor coste = 14, Mejor solución = [1, 2, 0]
- Se revisan los nodos vivos en CP, eliminando los que tengan una cota
optimista > Mejor coste (14)
• CP = [(C, 14), (B1, 15), (A, 18)] Se podan todos los nodos de CP porque
tienen una cota optimista mayor o igual que 14
- Fin del algoritmo: Mejor solución = [1, 2, 0]
