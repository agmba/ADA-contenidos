ADA Algoritmos voraces
La T.I.A.
El Superintendente de la T.I.A. ha organizado su red internacional de espionaje de forma que cada espía sólo
conoce y se pone en contacto con unos pocos espías. De esta manera, si alguno es descubierto, no tiene
información completa sobre la organización.
Cada par de espías que se conocen tienen un procedimiento para intercambiar mensajes (anuncios en el
periódico, una llamada telefónica, una carta, un correo electrónico, etc.). Por tanto, el tiempo que tarda un
mensaje de un espía a otro depende del medio utilizado. Podemos suponer que el tiempo que tarda un
determinado par de espías en enviarse un mensaje es siempre constante, y que uno puede enviar un mensaje a
todos sus conocidos simultáneamente.
El Superintendente es el único que conoce toda la estructura de la red de espionaje, los medios de
comunicación y los tiempos asociados.
El Superintendente se ha dado cuenta de que es peligroso que haya tantas comunicaciones entre espías, así
que ha decidido prohibir algunas de ellas. Sin embargo, no quiere que queden espías aislados.
a) Elegir, caracterizar y justificar el tipo abstracto de datos más adecuado para representar esta red de
espionaje y los tiempos que tardan en comunicarse entre ellos.
b) Describe e implementa cómo se podrían obtener las relaciones entre espías que hay que mantener de
forma que se minimice su número sin que se quede ningún espía aislado.
Grabar en un USB
Supongamos que queremos hacer una copia de seguridad de nuestros ficheros más importantes y para ello
sólo disponemos de un USB de 32Gb. Según esto tenemos n ficheros (f1, f2, f3 … fn) con distintos tamaños
(t1, t2, t3 … tn), respectivamente. Y además como nuestro USB tiene una capacidad máxima T (ya
mencionada anteriormente), se cumple que:
T < t1 + t2 + t3 + … + tn.
a) ¿Qué esquema utilizarías para implementar nuestro algoritmo si lo que queremos es maximizar el número
de ficheros que ha de contener el USB? Explicar convenientemente el motivo de tu elección.
b) Escribe el pseudocódigo del esquema elegido, indicando cuáles son los elementos más importantes para
resolver este problema e implementa el algoritmo, comparando, en todo momento, el código que desarrollas
con el esquema general anterior.
c) ¿Serviría ese mismo esquema si lo que queremos es minimizar el espacio libre que puede quedar sin
utilizar en el USB?
El fontanero diligente
Un fontanero tiene que hacer n reparaciones urgentes, y sabe de antemano el tiempo que le va a llevar cada
una de ellas, así para cada tarea E tardará t minutos.
i i
En su empresa le pagan comisión dependiendo de la satisfacción de cada cliente, que depende directamente
del tiempo que tardan en llegar para atender la reparación. Por esta razón, el fontanero necesita decidir el
orden en que atenderá las tareas, manteniendo como objetivo el que cada cliente tenga que esperar lo menos
posible.
Supongamos que todas las peticiones se plantean en el mismo momento.
a) Explica qué esquema general utilizarías para resolver este problema, y escríbelo en pseudocódigo.
b) Explica qué estructuras utilizarías para representar de manera eficiente la información de entrada y salida
del algoritmo.
c) Desarrolla, sobre el esquema anterior, un algoritmo que resuelva este problema.
Algoritmos voraces

| ADA  |     | Algoritmos voraces  |
| ---- | --- | ------------------- |
El camionero con prisa
Un camionero conduce desde Bilbao a Málaga siguiendo una ruta prefijada (950km) y llevando un camión
que le permite, con el tanque de gasolina lleno, recorrer 200 kilómetros sin parar. El camionero dispone de
un mapa de carreteras que le indica las distancias entre las gasolineras que hay en su ruta.

| Salida: Bilbao.  | G10: 50 km                 |     |
| ---------------- | -------------------------- | --- |
| G01: 30 km       | G11: 30 km                 |     |
| G02: 60 km       | G12: 60 km                 |     |
| G03: 40 km       | G13: 70 km                 |     |
| G04: 20 km       | G14: 90 km                 |     |
| G05: 10 km       | G15: 50 km                 |     |
| G06: 30 km       | G16: 40 km                 |     |
| G07: 40 km       | G17: 80 km                 |     |
| G08: 100 km      | G18: 60 km                 |     |
| G09: 80 km       | Llegada: Málaga: a 10 km.  |     |
Como va con prisa, el camionero desea pararse a repostar el menor número de veces posible. Al salir de
Bilbao, lleva el depósito lleno. ¿En qué gasolineras parará?
¿Qué esquema algorítmico sigue el algoritmo que proporciona la solución óptima? Desarrolla un algoritmo
que  resuelva  el  problema  en  general  (considerando  una  lista  de  distancias  entre  gasolineras  y  una
determinada capacidad del tanque).
Algoritmos voraces
