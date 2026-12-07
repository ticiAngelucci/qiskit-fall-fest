# Guion de la defensa

Sobre tus diapos de Cuyo Rocket. Unos 30 minutos.
Hablá mirando a la mesa, no leas la diapo entera.

## Antes de entrar

Hay tres dibujos que dicen más de lo que la tesina puede sostener. No los tapes. Decilos como está escrito abajo.

- La diapo «¿Por qué computación cuántica?» habla de ir más rápido y de grandes volúmenes. Eso es la promesa del área, no tu resultado.
- La diapo «¿Por qué quantum?» dice que distingue mejor. En tu trabajo no quedó demostrado.
- La diapo «Demo cuántica» muestra precisión 0,8571, recall 0,8571 y una matriz 50 / 10 / 8 / 52. Eso no está en la tesina. Lo que sí está, sobre 120 casos, es: exactitud 0,8333, precisión 0,7500, recall 1,0000, F1 0,8571. La matriz de esa corrida no se pudo reconstruir. No la leas.

El 70 % y el 30 % del qubit también son un dibujo, no una medición tuya.

---

## 1. Portada — Cuyo Rocket
0:00 · 1 minuto

Señalá el título y presentate.

Decilo así:
«Buen día. Soy Ticiana Angelucci. Esta es la defensa de mi tesina, dirigida por el ingeniero Rodrigo Elgueta, en la Universidad Champagnat. El proyecto se llama Cuyo Rocket: Quantum Machine Learning aplicado a ciberseguridad. En media hora les cuento el problema, el camino clásico, el camino cuántico, y qué pasó cuando eso salió de la compu y corrió en un equipo de IBM y en un SpinQ.»

---

## 2. Hacia una nueva generación de soluciones
1:00 · 1 minuto y medio

Señalá el camino: salud, industria, energía, seguridad. Después el chip.

Decilo así:
«La idea de esta lámina es el horizonte, no el resultado. La computación cuántica se está probando en problemas distintos. El mío es el de la seguridad, el candado del final del camino. No vengo a decir que ya resuelve la salud, la industria o el clima. Vengo a contar qué se puede hacer hoy, con tres qubits, en un problema concreto de tráfico de red.»

---

## 3. Bit y qubit
2:30 · 2 minutos y medio

Señalá primero el bit, después el qubit. No te quedes en el 70 y el 30.

Decilo así:
«Un bit está en un solo estado: 0 o 1. Un qubit se prepara en una superposición. El dibujo pone 70 y 30 para que se vea la idea de probabilidad. Esos porcentajes no son una medición de mi experimento.

Cuando se mide, sale un resultado. No es una moneda que está en las dos caras al mismo tiempo.

Y una diferencia que voy a necesitar después: IBM estima esa probabilidad con muchas mediciones sueltas, los shots. SpinQ lee un ensamble, por resonancia magnética nuclear. No es el mismo tipo de lectura.»

---

## 4. ¿Por qué computación cuántica?
5:00 · 1 minuto y medio

No leas los tres carteles como si fueran tu tesis.

Decilo así:
«Esta lámina es la promesa del campo: problemas difíciles, muchos datos, varias industrias. Yo no demostré ninguna de esas tres frases. Mi tesina no muestra que lo cuántico sea más rápido, ni que analice grandes volúmenes. Al contrario: en el hardware me tuve que quedar en muestras muy chicas, y el clásico fue el que aguantó el archivo grande.

La dejo para decir de dónde sale la pregunta. La respuesta, en mi caso, es más modesta, y llega al final.»

---

## 5. Casos de uso
6:30 · 1 minuto

Recorré la grilla rápido y parate en ciberseguridad.

Decilo así:
«Se está explorando en salud, finanzas, logística, ambiente y espacio. Yo me quedo en esta: ciberseguridad, detección de amenazas. Y dentro de eso, un ataque que se puede explicar sin ser especialista.»

---

## 6. Problema de ciberseguridad — DDoS
8:00 · 3 minutos

Señalá las compus verdes, después las rojas, después el servidor.

Decilo así:
«Un DDoS es esto. Hay muchas conexiones normales, las verdes, y de golpe muchas conexiones maliciosas, las rojas, que no vienen a usar el servicio: vienen a saturarlo. El que sí necesitaba entrar no pasa. Es como un local con la vereda llena de gente que no va a comprar.

En una red real esas dos cosas viajan juntas. El detector tiene que separarlas.

Los datos son CICIDS2017, tráfico real y público. Me quedé con dos clases: benigno y DDoS. Cada fila es un flujo, el resumen de una conexión, no un paquete suelto.

También trabajé un segundo escenario, Live: ventanas de unos dos segundos de tráfico capturado. Está en la tesina. No es el resultado con el que cierro.»

---

## 7. ¿Por qué quantum?
11:00 · 2 minutos y medio

Señalá las tres cajas: datos, transformación, comparación. No leas la frase «distingue mejor» como un hecho.

Decilo así:
«La razón de probarlo no es la velocidad. Es cambiar la forma de comparar.

El tráfico entra como números. Un mapa cuántico los escribe en un estado. La fidelidad estima qué tan parecidos son dos flujos. Con esa tabla de parecidos, un clasificador clásico pone la etiqueta.

El dibujo dice que así se distingue mejor lo normal de lo anómalo. En mi trabajo eso no quedó demostrado. El Random Forest, en el archivo grande, separó mejor. Lo que sí queda es la idea del método: el circuito no nombra el ataque. Mide el parecido.»

---

## 8. Nuestra propuesta
13:30 · 2 minutos

Señalá el «versus» y después las tres pastillas de abajo.

Decilo así:
«La propuesta es aplicar Quantum Machine Learning a la detección de anomalías en tráfico de red. No reemplacé el modelo clásico. Lo dejé como referencia y al lado armé un híbrido.

Lo que me propuse mirar es lo que dice abajo: la precisión, los tiempos y el ruido. Y hay que decirlo completo: la comparación es descriptiva. Las muestras no son las mismas, los mapas no son los mismos, y con cuatro casos de prueba no se puede elegir un ganador.

El modelo final no es un clasificador variacional. Esa etapa existió y se dejó. El circuito queda fijo. La decisión la toma una máquina de vectores de soporte.»

---

## 9. Camino clásico
15:30 · 2 minutos

Señalá datos, Random Forest, resultado.

Decilo así:
«El camino clásico es un Random Forest. Ve 78 variables numéricas, después hay un escalado y cuatro componentes principales. Cien árboles. Partición 80/20, semilla 42.

Aprende patrones y clasifica: benigno o anómalo. En el dibujo dice normal o anómalo. En el archivo las clases se llaman BENIGNO y DDoS.

Abajo, las tres palabras son justas para este modelo: es robusto, en este archivo tuvo una precisión altísima, y sí aguanta un volumen grande. El cuántico, hoy, no.»

---

## 10. Demo clásica
17:30 · 2 minutos y medio

Leé los cuatro números y la matriz. Estos sí coinciden con la tesina. 19.532 más 6 más 9 más 25.596 es 45.143, el conjunto de prueba. Seis falsas alarmas y nueve ataques no vistos.

Decilo así:
«Esta es la referencia, sobre 45.143 casos de prueba. Exactitud 0,9997. Precisión 0,9998. Recall 0,9996. F1 0,9997.

La matriz lo dice en crudo: de los benignos, seis fueron marcados como ataque. De los ataques, nueve no se vieron. El resto está bien.

El archivo completo, después del filtro, tiene 225.711 filas. Entrenó con 180.568.

Dos cuidados, y sigo. Primero: 685 filas de prueba estaban repetidas en el entrenamiento. Sin duplicados, el F1 sigue en 0,9997. Segundo: esto no es una red en producción, y no es el mismo examen que el de tres características. El bosque ve 78 variables. El circuito ve 3.»

Si podés, mostrá una predicción en vivo y volvé a esta lámina. No leas código.

---

## 11. Camino cuántico
20:00 · 3 minutos

Señalá las cuatro cajas. El circuito del dibujo está simplificado: solo se ven Hadamard.

Decilo así:
«El camino cuántico tiene cuatro pasos.

Primero elijo 3 características. Una por qubit. Tres no es un número mágico: es el tamaño del mapa.

Después las escribo en 3 qubits. El dibujo muestra solo las Hadamard, para que se entienda la superposición. El mapa que corrió en el equipo es más largo: una rotación por cada característica, y un entrelazado solo entre vecinos, el 0 con el 1 y el 1 con el 2. Es un mapa propio, de una capa. No es el ZZFeatureMap.

Tercero, la similitud. Cargo una muestra, deshago la otra, y miro cuánta probabilidad hay de volver a cero. Eso llena la matriz. Eso es el kernel de fidelidad.

Cuarto, la SVM clásica lee esa matriz y dice benigno o malicioso. El circuito no clasifica.

La simulación histórica usó otro mapa, el ZZFeatureMap lineal con dos repeticiones, y otra cantidad de datos: 476 de entrenamiento y 120 de prueba. No mezclo esa corrida con la del hardware.»

---

## 12. Recorrido del experimento
23:00 · 2 minutos

Señalá las tres estaciones. No digas que fue el mismo experimento numérico.

Decilo así:
«El recorrido es este: primero simulación, en la compu. Después IBM Quantum, hardware en la nube, el procesador ibm_fez. Después SpinQ Triangulum, el equipo de escritorio, en UNAHUR, entre el 11 y el 14 de agosto.

Abajo dice “mismo experimento”. Lo digo con precisión: es la misma idea. Estimar un kernel de fidelidad y dejar que una SVM decida. No es el mismo circuito histórico, no puedo mostrar que hayan sido las mismas filas, y las dos máquinas no miden igual.

Por eso no comparo el impacto como si fuera una final. Lo que sí puedo decir es que el esquema salió del software y se ejecutó en dos tecnologías físicas distintas: superconductora, y de resonancia magnética nuclear.»

---

## 13. Demo cuántica
25:00 · 2 minutos

No leas la precisión, ni el recall, ni la matriz de esta lámina. No cierran con la tesina.

La matriz dibujada, 50 y 10 arriba, 8 y 52 abajo, suma 120, pero da otra exactitud, cerca de 0,85, no 0,8333. Y el recall de la tesina es 1: en ese informe no se escapó ningún ataque de la prueba. La precisión es 0,75, no 0,8571. El 0,8571 es el F1.

Decilo así:
«Esta lámina corresponde a la simulación, no al hardware. Son 120 casos de prueba, 3 qubits, kernel de fidelidad.

Los números que sostengo son los del informe: exactitud 0,8333, precisión 0,7500, recall 1,0000, F1 0,8571.

El recall 1 quiere decir que, en esa prueba, detectó todos los ataques. La precisión 0,75 quiere decir que también hubo falsas alarmas. La matriz caso por caso no se conservó, así que no la leo de esta diapo.

Y este 0,83 no se resta del resultado físico para decir cuánto “perdió” el equipo. Cambia el mapa y cambia el tamaño de la muestra.»

---

## 14. Resultados físicos
27:00 · 2 minutos

El rango 0,67 a 1,00 son los dos F1 de CICIDS en hardware, redondeados: IBM 0,6667 y SpinQ 1,00. No es un promedio, y no incluye Live.

Decilo así:
«A la izquierda, el clásico sigue en 0,9997. Abajo, el rango 0,67 a 1,00 no es el rendimiento del método. Son dos corridas retenidas, de cuatro casos cada una, sobre CICIDS.

IBM, el 1 de septiembre de 2026: 2 de 4 bien. Exactitud 0,50. F1 0,6667. Los dos benignos salieron como ataque. Eso es lo mismo que decir siempre “ataque” en un grupo balanceado de cuatro. 1024 shots por circuito, que no son 1024 experimentos. 11 segundos de QPU y 86 segundos del tramo cronometrado. Ninguno de los dos es la prueba de punta a punta.

SpinQ, la evaluación anotada el 14 de agosto: 4 de 4 bien en esa corrida. Exactitud 1,00. F1 1,00. Cerca de una hora para 26 circuitos, sin separar la espera de la medición. Esa hora no se compara con los 11 segundos.

Con cuatro casos, un acierto mueve la exactitud 25 puntos. Un 1,00 contra un 0,50 no dice qué plataforma detecta mejor.

Live, si lo preguntan: IBM acertó 1 de 4 y SpinQ 2 de 4. Misma lectura.

A la derecha, los límites sí son los del trabajo: tres qubits, ruido, cohortes chicas, y un kernel que se pone caro en cuanto crece la muestra. Por eso el hardware se quedó en 4 y 4.

La frase de abajo la diría así: el clásico mantiene un resultado muy alto en el archivo grande. El cuántico, en estas corridas, no lo alcanza. Lo que se valida es que el pipeline corrió en simulación y en dos equipos reales.»

---

## 15. Gracias
29:00 · 1 minuto

Decilo así:
«Gracias por acompañarme en este camino. Al ingeniero Rodrigo Elgueta, a la Universidad Champagnat, a la Universidad Nacional de Hurlingham por el acceso al Triangulum, y a IBM Quantum por la plataforma. Quedo en preguntas.»

Y te callás.

---

## Si te preguntan

**¿Hay ventaja cuántica?**
No.

**¿El circuito clasifica?**
No. Estima similitudes. Clasifica la SVM.

**¿Es un VQC?**
No. Fue una etapa anterior. El modelo de la defensa es un kernel de fidelidad más una SVM clásica.

**¿SpinQ le ganó a IBM?**
No se puede decir. Cuatro casos, máquinas distintas, filas que no puedo mostrar que sean las mismas.

**¿Por qué cuatro y cuatro?**
Porque el kernel compara pares y el costo crece con el cuadrado. Alcanza para ver que corre. No alcanza para medir poder predictivo.

**¿El 0,9997 es trampa por los duplicados?**
Había 685 filas de prueba repetidas en el entrenamiento. Sin duplicados, el F1 sigue en 0,9997.
