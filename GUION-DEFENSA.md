# Guion de la defensa

Sobre las 15 diapos finales. Unos 30 minutos.
Hablá mirando a la mesa. No leas el párrafo entero de cada lámina.

---

## 1. Portada
0:00 · 1 minuto

«Buen día. Soy Ticiana Angelucci. Esta es la defensa de mi tesina, dirigida por el ingeniero Rodrigo Elgueta, en la Universidad Champagnat.

El proyecto se llama Cuyo Rocket: Quantum Machine Learning aplicado a ciberseguridad.

En media hora les cuento por qué vale la pena mirar hacia la computación cuántica, cómo se plantea el problema de un ataque DDoS, qué hizo el camino clásico, qué hizo el camino cuántico, y qué pasó cuando eso salió de la simulación y corrió en IBM y en SpinQ.»

---

## 2. Hacia una nueva generación de soluciones
1:00 · 1 minuto y medio

Señalá el camino y después el candado.

«Esta lámina es el horizonte, no el resultado. Salud, industria, energía, seguridad: hacia ahí puede ir esta tecnología.

La frase de abajo es la que importa. Esta tesina prueba una sola: la seguridad. No vengo a decir que la computación cuántica ya resuelve las otras.»

---

## 3. Bit y qubit
2:30 · 2 minutos y medio

Señalá primero el bit, después el qubit.

«Un bit es seguro. Si está en cero, es cero. Cada vez que lo mirás, te dice lo mismo.

La computadora cuántica no trabaja así. Trabaja con probabilidades.

Un qubit, antes de mirarlo, no tiene una respuesta fija. Tiene chances. Por ejemplo: 70% de salir cero y 30% de salir uno. Eso es un ejemplo para entenderlo, no un número de la tesina.

Lo mirás una vez y sale una sola de las dos. Lo preparás igual y lo mirás muchas veces, y no sale siempre lo mismo: se reparte según esa probabilidad.

Esa es la diferencia. La computadora clásica es segura. La cuántica es probabilística.»

---

## 4. ¿Por qué computación cuántica?
5:00 · 2 minutos y medio

Leé el subtítulo y después las tres tarjetas, despacio.

«El atractivo no es la máquina de hoy. Es la que se está construyendo.

El bit elige 0 o 1. Varios qubits pueden preparar un estado en el que esas posibilidades conviven, y la interferencia refuerza unas y apaga otras. Así se escribe la información de otra manera.

Ahí aparece el parecido. Dos estados se comparan por cuánto se solapan. Con tres qubits eso se simula sin problema. Con más qubits estables, esa comparación es el motivo para usar la máquina, y no la simulación.

Por eso conviene probarla antes de que sea grande. No para reemplazar lo que ya funciona. Para llegar al equipo de mañana sabiendo qué problema vale la pena llevarle.»

---

## 5. Casos de uso
7:30 · 1 minuto

Recorré la grilla rápido. Parate en ciberseguridad.

«Se está explorando en salud, finanzas, logística, ambiente y espacio. Digo explorando, no que ya esté resuelto.

Yo me quedo en esta: ciberseguridad, detección de amenazas. Y dentro de eso, un ataque que se puede explicar sin ser especialista.»

---

## 6. Problema de ciberseguridad
8:30 · 2 minutos y medio

Señalá las compus verdes, después las rojas, después el servidor.

«Un DDoS es esto. Hay conexiones benignas, tráfico legítimo, y conexiones maliciosas que no vienen a usar el servicio: vienen a saturarlo. El que sí necesitaba entrar no pasa.

El impacto es el de la derecha: el servicio cae o se pone lento, se pierde disponibilidad, y se afecta la operación.

Los datos son CICIDS2017, tráfico real y público. Me quedé con dos clases: BENIGNO y DDoS. Cada fila es un flujo, el resumen de una conexión, no un paquete suelto.

También trabajé un segundo escenario, Live: ventanas de unos dos segundos de tráfico capturado. Está en la tesina. No es el resultado con el que cierro.»

---

## 7. ¿Por qué quantum?
11:00 · 2 minutos y medio

Señalá las tres columnas de izquierda a derecha.

«Acá se plantea la hipótesis, y la tesina la pone a prueba. No la doy por cierta.

Si cada flujo se escribe como un estado, el parecido entre estados puede ayudar a separar un flujo benigno de un ataque.

Cómo se prueba: el circuito arma el estado y mide el solapamiento. No etiqueta. Esa tabla de parecidos se la doy a una SVM clásica, y ella dice BENIGNO o DDoS.

Para qué sirve hacerlo ahora: si la computadora cuántica llega a ser útil, este problema ya tiene un camino armado. Y también queda visto qué todavía no deja.

La frase de abajo resume la defensa. El atractivo es futuro. El trabajo es ver, hoy, si ese camino se puede andar.»

---

## 8. Nuestra propuesta
13:30 · 1 minuto y medio

«La propuesta es evaluar si un esquema híbrido puede clasificar tráfico BENIGNO o DDoS.

A un lado, la referencia clásica. Al otro, el enfoque cuántico. No es un versus. No compiten en el mismo examen.

Abajo está lo que me propuse mirar: ver si el esquema se integra, registrar los tiempos y observar el ruido.

El modelo final no es un clasificador variacional. Esa etapa existió y se dejó. El circuito queda fijo. La decisión la toma la SVM.»

---

## 9. Camino clásico
15:00 · 2 minutos

Señalá datos, Random Forest, resultado.

«El camino clásico es un Random Forest. Ve 78 variables. Después hay un escalado y cuatro componentes principales. Cien árboles. Partición 80/20, semilla 42.

Aprende patrones y clasifica: BENIGNO o DDoS.

Abajo, las tres palabras son justas para este modelo, en este archivo: es robusto, tuvo una precisión altísima, y sí aguanta un volumen grande. El cuántico, hoy, no.»

---

## 10. Demo clásica
17:00 · 2 minutos y medio

Los números de esta lámina coinciden con la tesina. Leelos y parate.

«Estas métricas son sobre 45.143 casos de prueba. El archivo completo, después del filtro, tiene 225.711 registros.

Exactitud 0,9997. Precisión 0,9998. Recall 0,9996. F1 0,9997.

La matriz lo dice en crudo. De los benignos, seis fueron marcados como ataque. De los ataques, nueve no se vieron. El resto está bien. 19.532 más 6 más 9 más 25.596 es 45.143.

Dos cuidados, y sigo. Primero: 685 filas de prueba estaban repetidas en el entrenamiento. Sin duplicados, el F1 sigue en 0,9997. Segundo: esto no es una red en producción, y el bosque ve 78 variables. El circuito ve 3. No es el mismo examen.»

Si podés, mostrá una predicción en vivo y volvé a esta lámina. No leas código.

---

## 11. Camino cuántico
19:30 · 3 minutos

Señalá las cuatro cajas. Al final, leé el pie de la lámina. Es lo que te salva si preguntan por el dibujo.

«El camino cuántico es un kernel de fidelidad más una SVM clásica.

Primero elijo 3 características. Una por qubit. Tres no es un número mágico: es el tamaño del mapa.

Después las escribo en 3 qubits. El dibujo está simplificado. En simulación el mapa es ZZFeatureMap, lineal, con dos repeticiones. En IBM y en SpinQ es otro: una capa, con rotación y entrelazado solo entre vecinos, el 0 con el 1 y el 1 con el 2.

Tercero, la similitud. Cargo una muestra, deshago la otra, y miro cuánta probabilidad hay de volver a cero. Eso llena la matriz. Un valor cerca de 1 es muy parecido. Cerca de 0, casi nada.

Cuarto, la SVM clásica lee esa matriz y dice benigno o malicioso. El circuito no clasifica.»

---

## 12. Recorrido del experimento
22:30 · 2 minutos

Señalá las tres tarjetas y las fechas. No digas que SpinQ vino después de IBM.

«El recorrido es de la simulación al hardware real. Son tres estaciones, no un mismo experimento que se fue moviendo.

Simulación, en la compu.

IBM Quantum, hardware en la nube. La corrida de CICIDS que quedó es del 1 de septiembre de 2026, en el procesador ibm_fez.

SpinQ Triangulum, hardware local, en UNAHUR. La visita fue del 11 al 14 de agosto de 2026. O sea: SpinQ fue antes que esa corrida de IBM. La flecha no es el calendario.

Abajo está la lectura. La misma idea, no el mismo experimento. Dos tecnologías distintas. Y los límites del hardware de hoy.»

---

## 13. Demo cuántica, simulación
24:30 · 2 minutos

«Esta lámina es solo simulación. No es el hardware.

Exactitud 0,8333. Precisión 0,7500. Recall 1,0000. F1 0,8571.

Son 120 casos de prueba y 476 de entrenamiento. Tres qubits.

El recall 1 quiere decir que, en esa prueba, detectó todos los ataques. La precisión 0,75 quiere decir que también hubo falsas alarmas. La matriz caso por caso no se conservó, por eso no está en la diapo.

Y este 0,83 no se resta del resultado físico para decir cuánto perdió el equipo. Cambia el mapa y cambia el tamaño de la muestra.»

---

## 14. Resultados físicos
26:30 · 2 minutos y medio

Leé las dos tarjetas de la izquierda y enseguida las de abajo. No las dejes sonar a partido.

«IBM, CICIDS, cuatro casos: F1 0,6667 y exactitud 0,50. Detectó los dos ataques y marcó los dos benignos como ataque. Eso es lo mismo que decir siempre “ataque” en un grupo balanceado de cuatro.

SpinQ, CICIDS, cuatro casos, en la evaluación que quedó: F1 1,00 y exactitud 1,00. Las cuatro bien.

Con cuatro casos, un acierto mueve la exactitud 25 puntos. Un 1,00 contra un 0,50 no dice qué plataforma detecta mejor. No se elige un ganador.

A la derecha, los límites. Tres qubits, no más. Las cohortes son chicas. El ruido sí modificó el kernel. Pero en IBM la predicción ya estaba en la referencia local: el error no lo explica solo el equipo.

Abajo, las tres frases con las que cierro el resultado. En el archivo grande, el clásico responde muy bien. Con cuatro casos se ve que el esquema corre. Queda armado el camino, y visto el límite de hoy.

Dos datos de tiempo, si preguntan. IBM: 1024 shots por circuito, 11 segundos de QPU y 86 segundos del tramo cronometrado. SpinQ: cerca de una hora para 26 circuitos, sin separar la espera de la medición. Esa hora no se compara con los 11 segundos. Y el 1024 de SpinQ no son 1024 tiros: la lectura es de ensamble.»

---

## 15. Gracias
29:00 · 1 minuto

«Gracias por acompañarme en este camino.

Al ingeniero Rodrigo Elgueta, a la Universidad Champagnat, a la Universidad Nacional de Hurlingham por el acceso al Triangulum, y a IBM Quantum por la plataforma.

Quedo en preguntas.»

Y te callás.

---

## Si te preguntan

**¿Hay ventaja cuántica?**
No. El atractivo es a futuro. Esta tesina no la demuestra.

**¿El circuito clasifica?**
No. Mide el parecido. Clasifica la SVM.

**¿Es un VQC?**
No. Fue una etapa anterior. Se dejó porque había que reentrenar el circuito en cada vuelta. El modelo de la defensa es un kernel fijo más una SVM clásica. No porque haya ganado en precisión.

**¿SpinQ le ganó a IBM?**
No se puede decir. Cuatro casos, máquinas distintas, y no puedo mostrar que hayan sido las mismas filas.

**¿Por qué cuatro y cuatro?**
Porque el kernel compara pares y el costo crece con el cuadrado. Alcanza para ver que corre. No alcanza para medir poder predictivo.

**¿Y Live?**
Está en la tesina. IBM acertó 1 de 4, F1 0,40. SpinQ acertó 2 de 4, F1 0,6667. Misma lectura: no rankea plataformas.

**¿El 0,9997 es trampa por los duplicados?**
Había 685 filas de prueba repetidas en el entrenamiento. Sin duplicados, el F1 sigue en 0,9997.
