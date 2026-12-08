# Guion de la defensa

Sobre las 15 diapos finales. Unos 30 minutos.

---

## 1. Portada

Buenas tardes. Soy Ticiana Angelucci. Esta es la defensa de mi tesina, dirigida por el ingeniero Rodrigo Elgueta, en la Universidad Champagnat.

El proyecto se llama Cuyo Rocket: Quantum Machine Learning aplicado a ciberseguridad.

En media hora les cuento por qué vale la pena mirar hacia la computación cuántica, cómo se plantea el problema de un ataque DDoS, qué hizo el camino clásico, qué hizo el camino cuántico, y qué pasó cuando eso salió de la simulación y corrió en IBM y en SpinQ (Y si..mas adelante voy a explicar que significa esto).

---

## 2. Hacia una nueva generación de soluciones

Esta diapositiva es el horizonte, no el resultado. Es a donde queremos llegar utilizando tecnología cuantica,en los campos de :Salud, industria, energía, seguridad.

La frase de abajo es la que importa. Esta tesina prueba una sola: la seguridad. No vengo a decir que la computación cuántica ya resuelve las otras pero si son areas de investigacion actualmente

---

## 3. Bit y qubit

Un bit es seguro. Si está en cero, es cero. Cada vez que lo mirás, te dice lo mismo,es como un interruptor. Está apagado o está prendido. Cero o uno. No hay otra.
La computadora cuántica no trabaja así. Trabaja con probabilidades.Un qubit, antes de mirarlo, no tiene una respuesta fija. Tiene chances. Por ejemplo: 70 % de salir cero y 30 % de salir uno. Eso es un ejemplo para entenderlo.Lo mirás una vez y sale una sola de las dos. Lo preparás igual y lo mirás muchas veces, y no sale siempre lo mismo: se reparte según esa probabilidad.Esa es la diferencia. 

Un qubit, hasta que se mide, combina posibilidades. Cuando se mide, sale un resultado. No es una moneda que está en las dos caras al mismo tiempo,es una girando.
La computadora clásica es segura. La cuántica es probabilística.
Esa diferencia la voy a usar en dos máquinas distintas. IBM estima la probabilidad con muchas mediciones sueltas, los shots. SpinQ lee un ensamble, por resonancia magnética nuclear. No es el mismo tipo de lectura.

---

## 4. ¿Por qué computación cuántica?


El atractivo no es la máquina de hoy. Es la que se está construyendo.

El bit elige 0 o 1. Varios qubits pueden preparar un estado en el que esas posibilidades conviven, y la interferencia refuerza unas y apaga otras. Así se escribe la información de otra manera.

Ahí aparece el parecido. Dos estados se comparan por cuánto se solapan. Con tres qubits eso se simula sin problema. Con más qubits estables, esa comparación es el motivo para usar la máquina, y no la simulación.

Por eso conviene probarla antes de que sea grande. No para reemplazar lo que ya funciona. Para llegar al equipo de mañana sabiendo qué problema vale la pena llevarle.

---

## 5. Casos de uso

Se esta explorando en estos campos
En salud, simular una molécula para buscar un medicamento. En finanzas, armar una cartera o medir un riesgo. En logística, elegir la mejor ruta cuando hay muchas paradas. En ambiente, entender el clima o un material que gaste menos energía. En el espacio, calcular una trayectoria o leer datos de un satélite.
Yo me quedo en esta: ciberseguridad, detectar una amenaza. Y dentro de eso, un ataque que se puede explicar sin ser especialista.

---

## 6. Problema de ciberseguridad


Antes del ejemplo, qué es un ataque. Es alguien que usa una red o un sistema para robar, para romper algo, o para impedir que los demás lo usen. 
No es ciencia ficción: pasa en bancos, en empresas y en servicios que usamos todos los días.Hay muchos tipos. 
Esta tesina mira uno solo: el DDoS.Un DDoS no viene a robar. Viene a saturar. Imaginá la puerta de un local. Hay gente que sí quiere entrar, el tráfico benigno. 
De golpe se junta una multitud que no viene a comprar: viene a tapar la puerta. El que sí necesitaba entrar no pasa. 
El servicio cae o se pone lento, y se corta la operación.
Los datos para entrenar al machine learning son de la base de datos del instituto de ciberseguridad de Canadá CICIDS2017, tráfico real y público. 
Me quedé con dos clases: BENIGNO y DDoS. Cada fila es un flujo, el resumen de una conexión, no un paquete suelto.
También trabajé un segundo escenario, Live: ventanas de unos dos segundos de tráfico capturado. Esta metodología la uso para simular situaciones mas reales que solo utilizar una fuente de datos
---

## 7. ¿Por qué quantum?
Esta diapo no es un resultado. Es la apuesta.Hasta ahora un flujo es una fila de números. La pregunta es otra: si cada flujo lo escribo como un estado cuántico, 
y en vez de mirar los números miro si dos flujos se parecen, ¿esa diferencia alcanza para separar un benigno de un ataque?
Puede. Por eso es una hipótesis. No la doy por cierta. La tesina la arma y la corre.
El circuito hace una sola cosa: prepara el estado y mide ese parecido. No pone la etiqueta. Esa tabla se la paso a un modelo clásico,
una SVM(La SVM es un clasificador clásico. Traza la frontera entre benigno y ataque, apoyándose en los casos que quedan más cerca de esa frontera. El circuito no decide: solo le pasa qué tan parecidos son los flujos), y es esa la que dice BENIGNO o DDoS.
¿Por qué probarlo ahora, si la máquina todavía es chica? Porque el atractivo es futuro. Si algún día sirve, el camino ya está armado. Y si hoy no alcanza por los recursos de armarlo para una tesina,esta es una demo.

---

## 8. Nuestra propuesta
La propuesta cabe en una pregunta: ¿se puede armar algo que use las dos computadoras y, con eso, diga si un flujo es benigno o es un ataque?
A un lado dejo el camino de siempre, para tener con qué compararme. Al otro, el cuántico. No los pongo a pelear. No rinden el mismo examen(ya que por los recursos tengo que limitar las pruebas).
Lo que fui a mirar es concreto. Si las dos partes se enganchan y el esquema llega a correr. Cuánto tarda. Y qué pasa con el ruido cuando sale de la simulación y entra a una máquina de verdad.Una aclaración, porque el nombre confunde. Al principio el circuito también aprendía, vuelta tras vuelta. Eso lo dejé. En la defensa el circuito queda fijo: solo mide parecidos. Quien dice benigno o ataque es la SVM, el modelo clásico.

---

## 9. Camino clásico


El camino clásico es un Random Forest: un ensamble de árboles de decisión. Cada árbol se entrena con una muestra distinta y, en cada corte, elige entre un subconjunto aleatorio de variables. 
La clase final sale por votación mayoritaria.En esta tesina son 100 árboles. Las 78 variables se escalan y se reducen, por PCA, a 4 componentes principales. Partición 80/20, semilla 42.

Aprende patrones y clasifica: BENIGNO o DDoS.

Es robusto, tuvo una precisión altísima, y sí aguanta un volumen grande. El cuántico, hoy, no.

---

## 10. Demo clásica

Estas métricas son sobre 45.143 casos de prueba. El archivo completo, después del filtro, tiene 225.711 registros.

Exactitud 0,9997. Precisión 0,9998. Recall 0,9996. F1 0,9997.

La matriz lo dice en crudo. De los benignos, seis fueron marcados como ataque. De los ataques, nueve no se vieron. El resto está bien. 19.532 más 6 más 9 más 25.596 es 45.143.

Dos cuidados, y sigo. Primero: 685 filas de prueba estaban repetidas en el entrenamiento. Sin duplicados, el F1 sigue en 0,9997. Segundo: esto no es una red en producción, y el bosque ve 78 variables. El circuito ve 3. No es el mismo examen.
Acá muestro demostración en vivo
---

## 11. Camino cuántico


El camino cuántico es un kernel de fidelidad,es la medida de parecido entre dos flujos, una vez escritos como estados cuánticos + una SVM clásica.

Primero elijo 3 características. Una por qubit. Tres no es un número mágico: es el tamaño del mapa,ya que cada variable es un qubit.

Después las escribo en 3 qubits. El dibujo está simplificado. En simulación el mapa es ZZFeatureMap,es un mapa de características codifica cada flujo en un circuito de 3 qubits., lineal, con dos repeticiones. 
En IBM y en SpinQ es otro: una capa, con rotación y entrelazado solo entre vecinos, el 0 con el 1 y el 1 con el 2.

Tercero, la similitud. Cargo una muestra, deshago la otra, y miro cuánta probabilidad hay de volver a cero. Eso llena la matriz. Un valor cerca de 1 es muy parecido. Cerca de 0, casi nada.

Cuarto, la SVM clásica lee esa matriz y dice benigno o malicioso. El circuito no clasifica.

---

## 12. Recorrido del experimento


Estas tres cajas no son el mismo archivo viajando. Son tres maneras de calcular el parecido entre flujos.La simulación corre en una computadora común. 
El circuito es ideal, sin el ruido de una máquina. Acá sí hay muestra para hablar de detección: 476 flujos para entrenar y 120 para probar. 
El mapa es el ZZFeatureMap, de dos repeticiones.IBM es otra física. El circuito sale de la compu y entra a un procesador superconductor, ibm_fez, en la nube. 
No lee el estado de una vez: repite la medición 1024 veces y con eso estima la probabilidad. La corrida de CICIDS que quedó es del 1 de septiembre. Y ya no entran 120 casos. Entran 4 de entrenamiento y 4 de prueba.
SpinQ es la tercera. Es un equipo de resonancia magnética nuclear, en la Unahur. No fui a la nube: fui al laboratorio, del 11 al 14 de agosto. O sea, antes que esa corrida de IBM. 
Y no se lee igual: SpinQ no tira 1024 veces. Lee de una sola vez un conjunto enorme de moléculas, y de esa señal sale la probabilidad.Por eso no se restan. Es la misma idea, un kernel de fidelidad y una SVM. No es el mismo experimento: cambia el mapa, cambia cuántos casos entran y cambia cómo se mide.

---

## 13. Demo cuántica, simulación


Esta diapo es solo simulación. No es el hardware.

Exactitud 0,8333. Precisión 0,7500. Recall 1,0000. F1 0,8571.

Son 120 casos de prueba y 476 de entrenamiento. Tres qubits.

El recall 1 quiere decir que, en esa prueba, detectó todos los ataques. La precisión 0,75 quiere decir que también hubo falsas alarmas. La matriz caso por caso no se conservó, por eso no está en la diapo.

Y este 0,83 no se resta del resultado físico para decir cuánto perdió el equipo. Cambia el mapa y cambia el tamaño de la muestra y también hay que tener en cuenta que en el caso físico nosotros manejamos
ruido cuántico que acá no existe

---

## 14. Resultados físicos

IBM, CICIDS, cuatro casos: F1 0,6667 y exactitud 0,50. Detectó los dos ataques y marcó los dos benignos como ataque. Eso es lo mismo que decir siempre “ataque” en un grupo balanceado de cuatro.

SpinQ, CICIDS, cuatro casos, en la evaluación que quedó: F1 1,00 y exactitud 1,00. Las cuatro bien.

Con cuatro casos, un acierto mueve la exactitud 25 puntos. Un 1,00 contra un 0,50 no dice qué plataforma detecta mejor. No se elige un ganador.

A la derecha, los límites. Tres qubits, no más. Las cohortes son chicas. El ruido sí modificó el kernel. Pero en IBM la predicción ya estaba en la referencia local: el error no lo explica solo el equipo.

Abajo, las tres frases con las que cierro el resultado. En el archivo grande, el clásico responde muy bien. Con cuatro casos se ve que el esquema corre. Queda armado el camino, y visto el límite de hoy.

Dos datos de tiempo, si preguntan. IBM: 1024 shots por circuito, 11 segundos de QPU y 86 segundos del tramo cronometrado. SpinQ: cerca de una hora para 26 circuitos, sin separar la espera de la medición. Esa hora no se compara con los 11 segundos. Y el 1024 de SpinQ no son 1024 tiros: la lectura es de ensamble. Igualmente mencionar que use la version gratuita de IBM,queda pendiente usarlo con mejores recursos y probarlo con IONQ

---

## 15. Gracias

