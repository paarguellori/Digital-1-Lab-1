# Informe de laboratorio 1: compuerta NOT TTL (74LS04) frente a CMOS (CD4069)

**Curso:** Electrónica Digital I · **Fecha de montaje:** 6 y 7 de diciembre de 2026

**Integrantes:**

- Nicolás Alexander Coronado Pérez (ncoronado@unal.edu.co)
- Juan Sebastián Ahumada Sierra (juahumadas@unal.edu.co)
- Pedro Alejandro Arguello Rivera (paarguellori@unal.edu.co)


## Resumen

Caracterizamos una compuerta NOT en dos tecnologías, TTL (74LS04) y CMOS (CD4069UB), con alimentación de 5 V. Para la mayoría de los parámetros comparamos tres fuentes: hoja de datos, simulación en Multisim y medición en el banco. Los parámetros fueron niveles de voltaje, tiempos, respuesta en frecuencia, corriente de alimentación, comportamiento con carga, fan-out y potencia. También verificamos las tablas de verdad de una AND (74LS08) y una OR (74HC32) con circuitos integrados, y analizamos su realización con relés.

El CD4069 se comportó como se espera de un CMOS:

- salida casi de riel a riel;
- un umbral único cerca de V_DD/2;
- corriente estática nula;
- consumo proporcional a la frecuencia (≈ 0.51 mA a 1 MHz, C_eq ≈ 100 pF).

El 74LS04 que montamos dio valores que no corresponden a una salida LS: V_OH prácticamente igual a V_CC, resistencia de salida de unos 13 a 28 Ω y umbrales cerca de 2.5 V. Lo registramos como observación con sus posibles causas. Todas las capturas y fotos del trabajo están dentro del informe, cada una en la sección donde se usa su dato.

## 1. Objetivos

- Analizar el comportamiento físico de una compuerta TTL y de una CMOS: niveles de voltaje, tiempos, respuesta en frecuencia, fan-out y potencia.
- Comparar los valores teóricos (hoja de datos), simulados y medidos, y explicar sus diferencias.
- Verificar físicamente las tablas de verdad de las compuertas AND y OR.
- Sacar implicaciones de diseño de la elección de tecnología (TTL o CMOS).

## 2. Marco teórico breve

**TTL LS (74LS04).** La entrada usa diodos Schottky en lugar del transistor multiemisor del TTL estándar, y los transistores llevan diodos Schottky para no saturarse. La salida es una etapa tótem-pole: un transistor (Darlington) que lleva la salida hacia V_CC a través de una resistencia limitadora, y otro que la lleva a tierra. Por esa estructura:

- Nivel alto: queda por debajo de V_CC (típico ≈ 3.4 V, mínimo garantizado 2.7 V) y la salida entrega poca corriente en alto (I_OH = 0.4 mA garantizados).
- Nivel bajo: absorbe más corriente (I_OL = 8 mA).
- Umbral de entrada: está cerca de 1.3 V.
- Consumo: el chip consume corriente de alimentación aunque no conmute, del orden de 1 a 4 mA para los seis inversores según el estado.
- Entrada al aire: se interpreta como 1 lógico, aunque es sensible al ruido.

**CMOS (CD4069UB).** Cada inversor es un par complementario: un transistor P hacia V_DD y uno N hacia tierra, y solo uno conduce en cada estado. Por eso:

- Salida: llega casi a V_DD y a 0 V sin carga.
- Umbral: el umbral típico es ≈ V_DD/2.
- Consumo: la corriente estática es casi nula, y el consumo aparece al conmutar, cuando se cargan y descargan las capacidades, así que crece con la frecuencia.
- Entrada al aire: queda en un nivel intermedio y hace conducir a los dos transistores a la vez, por lo que nunca debe dejarse al aire.

## 3. Materiales, montaje y método

### 3.1 Materiales e instrumentos

**Tabla 1.** Materiales e instrumentos.

| Elemento | Uso |
|---|---|
| SN74LS04N (Texas Instruments) | Inversor TTL |
| CD4069UBE (Texas Instruments) | Inversor CMOS |
| 74LS08 | AND TTL |
| SN74HC32N | OR CMOS (equivalente funcional del 74LS32, §7.1) |
| Fuente de laboratorio de 5 V | Alimentación |
| Protoboard | Montaje de todos los circuitos |
| Condensador de desacople (valor no registrado) | Entre los pines 14 y 7 en las medidas dinámicas |
| Resistencia de 1 Ω (marrón, negro, dorado) | Lectura de la corriente de alimentación (1 mV = 1 mA) |
| Resistencias de 330 Ω, 1 kΩ y 10 kΩ | Cargas de la salida |
| Resistencias de 220 Ω y 330 Ω, LEDs y switches | Montaje AND y OR |
| Generador de funciones JDS6600 | Entrada triangular y cuadrada de 0 a 5 V |
| Osciloscopio Tektronix TDS1012B (100 MHz, 1 GS/s): CH1 con sonda x1/x10 en 1X y CH2 con un cable directo (§4.3) | Formas de onda, cursores y medidas automáticas |
| Multímetro Ingco DCM10001 | Voltajes DC y mV sobre la resistencia de 1 Ω |
| Multisim, con *Real pin models* | Simulación (74LS04D y 4069BCP_5V) |

### 3.2 Distribución de pines

El 74LS04 y el CD4069 tienen la misma distribución de pines (Figura 1), y lo mismo pasa con el 74LS08 y el 74HC32 (Figura 2). En todos, el pin 7 es tierra y el pin 14 es la alimentación. Usamos siempre la primera compuerta de cada chip: en el inversor, entrada en el pin 1 y salida en el pin 2; en el AND y el OR, entradas en los pines 1 y 2 y salida en el pin 3.

![Distribución de pines del 74LS04 y del CD4069UB](capturas/Esquemas/pines_74LS04_CD4069.png)

*Figura 1. Distribución de pines del 74LS04 y del CD4069UB: seis inversores. Diagrama nuestro, hecho a partir de las hojas de datos de Texas Instruments.*

![Distribución de pines del 74LS08 y del 74HC32](capturas/Esquemas/pines_74LS08_74HC32.png)

*Figura 2. Distribución de pines del 74LS08 (AND) y del 74HC32 (OR): cuatro compuertas de dos entradas. Diagrama nuestro, hecho a partir de las hojas de datos.*

### 3.3 Banco de prueba del inversor

La Figura 3 muestra el montaje con el que medimos voltajes, tiempos y respuesta en frecuencia.

- Alimentación: la fuente alimenta el pin 14 a través de la resistencia de 1 Ω. El multímetro en mV sobre esa resistencia da la corriente de alimentación.
- Señales: el generador entra por el pin 1 (CH1) y la salida es el pin 2 (CH2).
- Desacople: en las medidas dinámicas pusimos un condensador de desacople entre los pines 14 y 7.
- Tensión en el chip: 5.048 V con el 74LS04 y 5.025 V con el CD4069, medidos con el multímetro entre los pines 14 y 7.

**Tabla 2.** Conexiones del banco de prueba del inversor (Figura 3).

| Elemento | Extremo 1 | Extremo 2 |
|---|---|---|
| Fuente de 5 V | Fuente (borne +) → resistencia R_s de 1 Ω, lado de la fuente | Fuente (borne −) → pin 7 (tierra del montaje) |
| Resistencia R_s de 1 Ω | Lado de la fuente ← fuente (borne +) | Lado del chip → pin 14 |
| Multímetro en mV DC | Multímetro (borne INPUT) → R_s, lado de la fuente | Multímetro (borne COM) → R_s, lado del pin 14 |
| Condensador de desacople (solo medidas dinámicas) | Condensador (terminal 1) → pin 14 | Condensador (terminal 2) → pin 7 |
| Generador JDS6600 | Generador (salida, vivo) → pin 1 | Generador (salida, tierra) → pin 7 |
| Sonda CH1 del osciloscopio | Sonda (punta) → pin 1 (entrada) | Sonda (pinza de tierra) → pin 7 |
| Sonda CH2 del osciloscopio | Sonda (punta) → pin 2 (salida) | Sonda (pinza de tierra) → pin 7 |
| Entradas no usadas del CD4069 (cuando estaban a tierra) | Pines 3, 5, 9, 11 y 13 (puentes, extremo 1) | Puentes (extremo 2) → pin 7 |

En el 74LS04 esas entradas quedaron al aire (sin conexión), y en el CD4069 también al principio; el párrafo siguiente dice en qué medidas.

La orientación del multímetro (borne INPUT del lado de la fuente) es la que da las lecturas positivas que registramos.

**Entradas no usadas.** En el 74LS04, que fue el primer chip que montamos, dejamos al aire las entradas de las otras cinco compuertas (pines 3, 5, 9, 11 y 13). En el CD4069 las conectamos a tierra (pin 7) en las medidas estáticas, en la repetición de V_OH y V_OL y en la segunda serie de corriente del barrido. En las medidas de umbrales, tiempos y formas de onda del barrido del CD4069, las entradas no usadas todavía estaban al aire. En §6.4 analizamos esa diferencia.

![Esquema del banco de prueba del inversor](capturas/Esquemas/esquema_banco_inversor.png)

*Figura 3. Banco de prueba del inversor (pines 1, 2, 7 y 14 de la Figura 1).*

### 3.4 Montaje para corriente estática y salida con carga

Para la corriente estática dejamos la entrada fija, sin generador, conectada al pin 7 (0 V) o al pin 14 (5 V). Para la salida con carga pusimos una resistencia R_L, como muestra la Figura 4:

- Para V_OH: R_L del pin 2 a tierra, con la entrada a 0 V.
- Para V_OL: R_L del pin 14 al pin 2, con la entrada a 5 V.

Medimos el voltaje con el multímetro entre el pin 2 y el pin 7. La alimentación sigue pasando por la misma R_s de 1 Ω de la Figura 3.

**Tabla 3.** Conexiones para la corriente estática y la salida con carga (Figura 4).

| Elemento | Extremo 1 | Extremo 2 |
|---|---|---|
| (a) Puente de entrada fija en 0 | Puente (extremo 1) → pin 1 | Puente (extremo 2) → pin 7 |
| (a) Puente de entrada fija en 1 | Puente (extremo 1) → pin 1 | Puente (extremo 2) → pin 14 |
| (b) R_L para V_OH (con el puente de entrada en 0) | R_L (terminal 1) → pin 2 | R_L (terminal 2) → pin 7 |
| (c) R_L para V_OL (con el puente de entrada en 1) | R_L (terminal 1) → pin 14 | R_L (terminal 2) → pin 2 |
| Multímetro en V DC (en b y c) | Multímetro (borne INPUT) → pin 2 | Multímetro (borne COM) → pin 7 |
| Multímetro en mV DC (en a) | Igual que en la Tabla 2, sobre R_s | Igual que en la Tabla 2 |

R_L fue de 1 kΩ y 330 Ω en el 74LS04, y de 10 kΩ y 1 kΩ en el CD4069.

![Esquemas para corriente estática y salida con carga](capturas/Esquemas/esquema_estatica_carga.png)

*Figura 4. Montajes para la corriente estática (a), V_OH con carga (b) y V_OL con carga (c).*

### 3.5 Simulación

Usamos Multisim con los modelos 74LS04D y 4069BCP_5V y la opción *Real pin models* activada, para que las salidas tengan niveles reales y no ideales.

- Instrumentos virtuales: el generador de funciones, el osciloscopio con cursores y medidas automáticas, el multímetro en modo corriente y el análisis Transient con el Grapher.
- Entradas no usadas: en la simulación del CD4069 conectamos a tierra las entradas no usadas.
- Alimentación: en la simulación también pusimos la resistencia de 1 Ω en serie con la alimentación.

### 3.6 Origen de cada columna y siglas

- Teórico: sale de las hojas de datos de Texas Instruments, SN74LS04 (SDLS029C) y CD4069UB (SCHS054E), a 25 °C.
- Simulado: sale de Multisim.
- Medido: sale de nuestro montaje físico.

**Tabla 4.** Siglas usadas en el informe.

| Sigla | En inglés | Significado |
|---|---|---|
| V_IH | Input High voltage | Voltaje de entrada mínimo que la compuerta garantiza reconocer como 1 |
| V_IL | Input Low voltage | Voltaje de entrada máximo que la compuerta garantiza reconocer como 0 |
| V_OH | Output High voltage | Voltaje de salida en alto |
| V_OL | Output Low voltage | Voltaje de salida en bajo |
| V_th | Threshold voltage | Umbral real de conmutación: la entrada en la que cambia la salida |
| t_PLH / t_PHL | Propagation delay, Low to High / High to Low | Retardo entre la entrada y la salida cuando la salida sube / baja |
| t_r / t_f | Rise / fall time | Tiempo de subida / bajada de un flanco |
| I_IH / I_IL | Input High / Low current | Corriente de entrada en 1 / en 0 |
| I_OH / I_OL | Output High / Low current | Corriente que la salida entrega en 1 / recibe en 0 |
| I_alim. | Supply current | Corriente que el chip toma de la fuente |

**Nota sobre V_IH y V_IL.** En la hoja de datos, V_IH y V_IL son límites de peor caso. En la simulación y en el banco lo que medimos es el voltaje de entrada en el que la salida cambia:

- con la entrada subiendo, lo anotamos en la fila de V_IH;
- con la entrada bajando, en la fila de V_IL.

Son umbrales de conmutación (V_th), no los límites garantizados. Por eso pueden quedar entre los dos límites de la hoja, o incluso al revés uno del otro.

## 4. Resultados

### 4.1 Voltajes

**Condiciones:** señal triangular de 0 a 5 V a 1 kHz, y osciloscopio en modo YT con cursores de tiempo (CH1 = entrada, CH2 = salida). La triangular sube despacio (10 mV/µs), así que el voltaje de la entrada en el instante en que cambia la salida es el umbral. A 1 kHz el retardo del chip no altera la lectura.

**Tabla 5.** Voltajes de entrada y de salida, sin carga.

| Parámetro | 74LS04 Teórico | 74LS04 Simulado | 74LS04 Medido | CD4069 Teórico | CD4069 Simulado | CD4069 Medido | Unidad |
|---|---|---|---|---|---|---|---|
| V_IH (hoja: mín.; sim. y med.: umbral con la entrada subiendo) | 2.0 | 1.64 | 3.08 | 4.0 | 3.62 | 2.48 | V |
| V_IL (hoja: máx.; sim. y med.: umbral con la entrada bajando) | 0.8 | 0.79 | 2.16 | 1.0 | 1.37 | 2.52 | V |
| V_OH (hoja: mín.) | 2.7 | 3.5 | 5.12 | 4.95 | 5.0 | 5.08 | V |
| V_OL (hoja: máx.) | 0.5 | ≈ 0 | 0.00 | 0.05 | ≈ 0 | ≈ 0 | V |

**74LS04 simulado** (74LS04D, *Real pin models*, sin carga).

- Umbrales: con los cursores de tiempo, V_IH = 1.64 V (entrada subiendo, a 164 µs del valle) y V_IL = 0.79 V (entrada bajando, a 79 µs antes del valle siguiente).
- Niveles de salida: con MEASURE de CH2, V_OH = 3.5 V y V_OL ≈ 0 V.
- Dos umbrales: el modelo cambia en dos umbrales distintos según el sentido de la entrada (Figura 10).
- Capturas: Figura 5.

**74LS04 medido** (SN74LS04N, V_CC = 5.048 V, sin carga).

- Señal: triangular del JDS6600 de 5 V pico a pico con offset de 2.50 V.
- Niveles de salida: V_OH = 5.12 V y V_OL = 0.00 V, que son las medidas Máx. y Mín. de CH2.
- Método de los cursores: pusimos el cursor 1 en el valle de la triangular y el cursor 2 en el instante en que la salida cambia; el voltaje que marca el cursor 2 (fuente CH1) es el de la entrada en ese instante.
- Umbrales: V_IH = 3.08 V y V_IL = 2.16 V. La zona de cambio de la salida es una banda con ruido, así que tomamos su centro, con una incertidumbre de unos ±0.2 V.
- Sin generador: con el pin 1 a tierra, el pin 2 midió 4.8 V con el multímetro; con el pin 1 a 5 V, midió 0 V. Esa lectura de 4.8 V es menor que la que medimos después con 1 kΩ de carga (4.909 V, Tabla 10), lo que no es posible si la salida no cambió, porque la carga solo puede bajar el voltaje. No registramos en qué rango ni en qué momento se tomó; la tomamos como lectura aproximada y no la usamos en los cálculos.
- Repetición: el 7 de diciembre repetimos la medida con la tierra del montaje revisada y obtuvimos los mismos valores (Figura 7): V_OH ≈ 5.1 V, cambio con la entrada subiendo ≈ 3.0 V y con la entrada bajando ≈ 2.3 V, leídos en la pantalla sin cursores.
- Capturas: Figura 6.

![VIH 74LS04 simulado](capturas/74LS04/Simulacion/Caracterizacion/VIH_74LS04_sim.png)
![VIL 74LS04 simulado](capturas/74LS04/Simulacion/Caracterizacion/VIL_74LS04_sim.png)
![VOH y VOL 74LS04 simulado](capturas/74LS04/Simulacion/Caracterizacion/VOH_VOL_74LS04_sim.png)

*Figura 5. 74LS04 simulado: V_IH (Δt = 164 µs), V_IL (Δt = 79 µs) y V_OH/V_OL (MEASURE de CH2).*

![VOH y VOL 74LS04 medido](capturas/74LS04/Medicion/Caracterizacion/VOH_VOL_74LS04_med.jpg)
![VIH 74LS04 medido](capturas/74LS04/Medicion/Caracterizacion/VIH_74LS04_med.jpg)
![VIL 74LS04 medido](capturas/74LS04/Medicion/Caracterizacion/VIL_74LS04_med.jpg)

*Figura 6. 74LS04 medido: V_OH/V_OL (Máx. 5.12 V, Mín. 0.00 V), V_IH (3.08 V) y V_IL (2.16 V).*

![Verificación 74LS04](capturas/74LS04/Medicion/Caracterizacion/Verificacion_74LS04_med.jpg)

*Figura 7. 74LS04, repetición del 7 de diciembre con la tierra revisada: mismos niveles y umbrales que el día anterior.*

**CD4069 simulado** (4069BCP_5V, *Real pin models*, sin carga).

- Umbrales: V_IH = 3.62 V (entrada subiendo, a 362 µs del valle) y V_IL = 1.37 V (entrada bajando, a 137 µs antes del valle siguiente).
- Niveles de salida: con MEASURE de CH2, V_OH = 5 V y V_OL ≈ 0 V.
- Capturas: Figura 8.

**CD4069 medido** (CD4069UBE, V_DD = 5.025 V, sin carga). Usamos el mismo montaje y método que con el 74LS04. Los niveles de salida son de la repetición con las entradas no usadas a tierra; los umbrales, de la primera medida, con esas entradas todavía al aire.

- Niveles de salida: V_OH = 5.08 V y V_OL ≈ 0 V (Mín. de CH2: −0.04 V), a 1.000 kHz, con las entradas no usadas a tierra.
- Umbrales: el valor es el voltaje que marca el cursor 2 (fuente CH1). V_IH = 2.48 V (cursor 1 en el valle, 0.00 V; Δt = 248 µs). V_IL = 2.52 V (cursor 1 en el valle, 80 mV; cursor 2 en el flanco de bajada).
- Resultado: los dos umbrales coinciden dentro de la incertidumbre de unos ±0.1 V, así que el chip conmuta en un umbral único cerca de V_DD/2.
- Capturas: Figura 9.

![VIH CD4069 simulado](capturas/CD4069/Simulacion/Caracterizacion/VIH_CD4069_sim.png)
![VIL CD4069 simulado](capturas/CD4069/Simulacion/Caracterizacion/VIL_CD4069_sim.png)
![VOH y VOL CD4069 simulado](capturas/CD4069/Simulacion/Caracterizacion/VOH_VOL_CD4069_sim.png)

*Figura 8. CD4069 simulado: V_IH (Δt = 362 µs), V_IL (Δt = 137 µs) y V_OH/V_OL.*

![VOH y VOL CD4069 medido](capturas/CD4069/Medicion/Caracterizacion/VOH_VOL_CD4069_med.jpg)
![VIH CD4069 medido](capturas/CD4069/Medicion/Caracterizacion/VIH_CD4069_med.jpg)
![VIL CD4069 medido](capturas/CD4069/Medicion/Caracterizacion/VIL_CD4069_med.jpg)

*Figura 9. CD4069 medido: V_OH/V_OL (5.08 V y ≈ 0 V), V_IH (cursor 2 en 2.48 V) y V_IL (cursor 2 en 2.52 V).*

### 4.2 Curva de transferencia Vout contra Vin (simulada)

Obtuvimos las curvas con el osciloscopio de Multisim en modo B/A: la entrada triangular de 0 a 5 V a 1 kHz en el eje horizontal y la salida en el vertical. En los dos modelos la salida baja en un umbral cuando la entrada sube y vuelve a subir en otro umbral cuando la entrada baja, por eso cada curva tiene dos tramos verticales.

Esa separación es un comportamiento de los modelos de Multisim. Ni el 74LS04 ni el CD4069UB son disparadores Schmitt, y en el banco el CD4069 mostró un umbral único (§4.1).

![Curva Vout contra Vin del 74LS04](capturas/74LS04/Simulacion/Caracterizacion/VoutVin_74LS04_sim.png)

*Figura 10. Vout contra Vin, 74LS04 (simulado, modo B/A, 1 V/div).*

![Curva Vout contra Vin del CD4069](capturas/CD4069/Simulacion/Caracterizacion/VoutVin_CD4069_sim.png)

*Figura 11. Vout contra Vin, CD4069 (simulado, modo B/A, 1 V/div).*

### 4.3 Tiempos de retardo, subida y bajada

**Condiciones:** señal cuadrada de 0 a 5 V a 1 MHz, con subida y bajada de 10 ns en la simulación. El retardo no depende de la frecuencia, pero a 1 MHz los flancos se repiten seguido y es cómodo ampliarlos.

**Tabla 6.** Retardos de propagación y tiempos de la salida.

| Parámetro | 74LS04 Teórico | 74LS04 Simulado | 74LS04 Medido | CD4069 Teórico | CD4069 Simulado | CD4069 Medido | Unidad |
|---|---|---|---|---|---|---|---|
| t_PLH (típ.) | 9 | 19.0 | no concluyente | 55 | 82.6 | no medido | ns |
| t_PHL (típ.) | 10 | 13.85 | no concluyente | 55 | 92.9 | no medido | ns |
| t_r de la salida | – | – | 8.000 | 100 (típ.) | – | 136.0 | ns |
| t_f de la salida | – | – | 7.083 | 100 (típ.) | – | 54.67 | ns |

Los 100 ns teóricos del CD4069 son el tiempo de transición típico de la hoja (t_TLH y t_THL, máximo 200 ns) a V_DD = 5 V con C_L = 50 pF. La hoja del SN74LS04 no da tiempos de subida y bajada de la salida.

**Columna Simulado.** Usamos el análisis Transient (TMAX = 1 ns, sin carga) y leímos los retardos con los cursores del Grapher, entre el 50 % de la entrada (2.5 V) y el 50 % de la salida:

- 74LS04: el 50 % de la salida es 1.75 V, porque la salida llega a 3.5 V. Dio t_PLH = 19.0 ns y t_PHL = 13.85 ns.
- CD4069: el 50 % de la salida es 2.5 V. Dio t_PLH = 82.6 ns y t_PHL = 92.9 ns.
- Capturas: Figura 12.

**Columna Medido** (cuadrada a 1 MHz, 250 ns/div, sin carga).

- Retardos del 74LS04: no los pudimos determinar con confiabilidad, por tres razones:
  - La entrada del generador tiene flancos lentos: 35.67 ns de subida y 36.50 ns de bajada en CH1, mucho más lentos que la salida del chip.
  - Las dos sondas no eran iguales: una tenía atenuador x1/x10 y la otra era directa. Eso añade un desfase de unos pocos nanosegundos entre canales.
  - Con esas condiciones, el cruce de la salida por 2.5 V aparecía antes que el de la entrada, unos −3 ns. Un retardo negativo no es físico, así que registramos los retardos como *no concluyentes*.
- Retardos del CD4069: la entrada tenía los mismos flancos lentos (35.00 y 34.00 ns), así que por la misma razón no reportamos un valor de retardo.
- Tiempos de la salida: sí medimos los tiempos de subida y bajada de la salida, con las medidas automáticas de CH2 (Figura 13).
- Límite de las sondas y del osciloscopio: un tiempo de subida de 8 ns equivale a un ancho de banda de unos $0.35/8\ \text{ns} \approx 44$ MHz, y el propio osciloscopio (100 MHz) tiene un tiempo de subida de unos $0.35/100\ \text{MHz} = 3.5$ ns. Las sondas pasivas x1/x10 en posición 1X suelen tener un ancho de banda de solo algunos MHz (no anotamos el modelo de la nuestra, así que es un valor típico, no medido), lo que no permitiría ver flancos de 8 ns. Por eso creemos que en CH2 estaba el cable directo y no la sonda de atenuador. Tomamos los 8.0 y 7.1 ns del 74LS04 como lectura del instrumento y no como valor exacto del chip.
- Hipótesis sobre los 35 ns de la entrada: $0.35/35\ \text{ns} \approx 10$ MHz, que es del orden del ancho de banda de una sonda en 1X. Es posible que esos flancos "lentos" de CH1 sean el límite de la sonda y no del generador.

![tPLH 74LS04 simulado](capturas/74LS04/Simulacion/Caracterizacion/tPLH_74LS04_sim.png)
![tPHL 74LS04 simulado](capturas/74LS04/Simulacion/Caracterizacion/tPHL_74LS04_sim.png)
![tPLH CD4069 simulado](capturas/CD4069/Simulacion/Caracterizacion/tPLH_CD4069_sim.png)
![tPHL CD4069 simulado](capturas/CD4069/Simulacion/Caracterizacion/tPHL_CD4069_sim.png)

*Figura 12. Retardos simulados (Transient): 74LS04 t_PLH = 19.0 ns y t_PHL = 13.85 ns; CD4069 t_PLH = 82.6 ns y t_PHL = 92.9 ns.*

![Tiempos 74LS04 medidos](capturas/74LS04/Medicion/Caracterizacion/tiempos_74LS04_med.jpg)
![Tiempos CD4069 medidos](capturas/CD4069/Medicion/Caracterizacion/tiempos_CD4069_med.jpg)

*Figura 13. Tiempos medidos a 1 MHz. 74LS04: salida con subida de 8.000 ns y bajada de 7.083 ns. CD4069: salida con subida de 136.0 ns y bajada de 54.67 ns. La entrada tiene unos 35 ns en los dos casos.*

### 4.4 Respuesta en frecuencia

**Condiciones:**

- Señal cuadrada de 0 a 5 V (offset de 2.50 V) en 5 frecuencias entre 1 kHz y 1 MHz.
- En el osciloscopio usamos las medidas CH2 Máx. (V_OH), CH2 Mín. (V_OL) y CH1 Frecuencia; en las cinco frecuencias, la leída coincidió con la ajustada.
- La corriente de alimentación es el voltaje sobre la resistencia de 1 Ω (multímetro en mV DC; 1 mV = 1 mA).
- En la simulación, el multímetro de Multisim en modo A y DC marcó 88.818 pA en todas las frecuencias y en los dos chips, porque los modelos no representan el consumo.

**Tabla 7.** Respuesta en frecuencia del 74LS04.

| Frecuencia | Sim. V_OH (V) | Sim. V_OL (V) | Sim. I_alim. (mA) | Med. V_OH (V) | Med. V_OL (V) | Med. I_alim. (mA) |
|---|---|---|---|---|---|---|
| 1 kHz | 3.5 | ≈ 0 | ≈ 0 | 5.12 | 0.00 | 0.52 |
| 10 kHz | 3.5 | ≈ 0 | ≈ 0 | 5.12 | 0.00 | 0.29 |
| 100 kHz | 3.5 | ≈ 0 | ≈ 0 | ≈ 5 (*) | ≈ 0 (*) | 0.21 |
| 500 kHz | 3.5 | ≈ 0 | ≈ 0 | ≈ 5 (*) | ≈ 0 (*) | 0.36 |
| 1 MHz | 3.5 | ≈ 0 | ≈ 0 | ≈ 5 (*) | ≈ 0 (*) | 0.67 |

(*) A 100 kHz, 500 kHz y 1 MHz las medidas Máx./Mín. de CH2 dieron 7.56/−2.04 V, 7.64/−2.04 V y 7.64/−2.04 V. Son los picos de la oscilación (*ringing*) de cada flanco, no los niveles lógicos: las mesetas de la señal están en ≈ 5 V y ≈ 0 V.

**Tabla 8.** Respuesta en frecuencia del CD4069. V_OH y V_OL medidos son de la primera serie, con las entradas no usadas al aire; la corriente medida es de la segunda serie, con esas entradas a tierra (§6.4).

| Frecuencia | Sim. V_OH (V) | Sim. V_OL (V) | Sim. I_alim. (mA) | Med. V_OH (V) | Med. V_OL (V) | Med. I_alim. (mA) |
|---|---|---|---|---|---|---|
| 1 kHz | 5.0 | ≈ 0 | ≈ 0 | 5.20 | ≈ 0 | 0.00 (< 0.01) |
| 10 kHz | 5.0 | ≈ 0 | ≈ 0 | 5.28 | ≈ 0 | 0.00 (< 0.01) |
| 100 kHz | 5.0 | ≈ 0 | ≈ 0 | 5.28 | ≈ 0 | 0.06 |
| 500 kHz | 5.0 | ≈ 0 | ≈ 0 | 5.28 | ≈ 0 | 0.26 |
| 1 MHz | 5.0 | ≈ 0 | ≈ 0 | 5.20 | ≈ 0 | 0.51 |

**74LS04.**

- Simulado: las capturas muestran juntos el osciloscopio y el multímetro (Figura 14).
- Medido: la corriente es de 0.52, 0.29, 0.21, 0.36 y 0.67 mA y no sigue una tendencia clara con la frecuencia.
- Incoherencia en baja frecuencia: a 1 kHz, con 50 % de ciclo, esperábamos una corriente cercana al promedio de las dos corrientes estáticas (0.735 mA, Tabla 10), y medimos 0.52 mA. Hay dos limitaciones:
  - la exactitud del multímetro en el rango de mV;
  - el condensador de desacople, que estaba conectado en el barrido y no en las medidas estáticas.
- Capturas: osciloscopio en la Figura 15 y multímetro en la Figura 16.

**CD4069.**

- V_OH y V_OL: V_OH es el Máx. de CH2. V_OL lo registramos como ≈ 0 V, porque el Mín. de CH2 fue de −0.08 a −0.16 V, que es del orden del ruido de la medida.
- Máx. de CH2 por encima de 5 V: los valores de hasta 5.28 V vienen de la exactitud de la escala vertical del osciloscopio y de pequeños sobreimpulsos. En la Tabla 5 usamos la captura de caracterización (5.08 V).
- Ringing: no hubo oscilación en los flancos como la del 74LS04.
- Corriente: es casi proporcional a la frecuencia, como se espera de un CMOS. Su consumo dinámico es $I \approx C_{eq}\,V_{DD}\,f$; a 1 MHz da $C_{eq} \approx 0.51\ \text{mA}/(5.025\ \text{V}\cdot 1\ \text{MHz}) \approx 100$ pF, del orden de la suma de las capacitancias de la sonda, los cables, la protoboard y la salida (Figura 22). No medimos cada una por separado.
- Primera serie: la hicimos con las entradas no usadas al aire; está en §6.4.
- Capturas: Figuras 17, 18 y 19.

| | | |
|---|---|---|
| ![F1k 74LS04 sim](capturas/74LS04/Simulacion/Barrido/F1k_74LS04_sim.png) | ![F10k 74LS04 sim](capturas/74LS04/Simulacion/Barrido/F10k_74LS04_sim.png) | ![F100k 74LS04 sim](capturas/74LS04/Simulacion/Barrido/F100k_74LS04_sim.png) |
| ![F500k 74LS04 sim](capturas/74LS04/Simulacion/Barrido/F500k_74LS04_sim.png) | ![F1M 74LS04 sim](capturas/74LS04/Simulacion/Barrido/F1M_74LS04_sim.png) | |

*Figura 14. 74LS04 simulado a 1 kHz, 10 kHz, 100 kHz, 500 kHz y 1 MHz: osciloscopio (MEASURE Max/Min de CH2 y Freq de CH1) y multímetro (88.818 pA).*

| | | |
|---|---|---|
| ![F1k 74LS04 med](capturas/74LS04/Medicion/Barrido/F1k_74LS04_med.jpg) | ![F10k 74LS04 med](capturas/74LS04/Medicion/Barrido/F10k_74LS04_med.jpg) | ![F100k 74LS04 med](capturas/74LS04/Medicion/Barrido/F100k_74LS04_med.jpg) |
| ![F500k 74LS04 med](capturas/74LS04/Medicion/Barrido/F500k_74LS04_med.jpg) | ![F1M 74LS04 med](capturas/74LS04/Medicion/Barrido/F1M_74LS04_med.jpg) | |

*Figura 15. 74LS04 medido: forma de onda de salida a 1 kHz, 10 kHz, 100 kHz, 500 kHz y 1 MHz; desde 100 kHz aparece el ringing en los flancos.*

| | | |
|---|---|---|
| ![F1k Icc 74LS04](capturas/74LS04/Medicion/Barrido/F1k_Icc_74LS04_med.jpg) | ![F10k Icc 74LS04](capturas/74LS04/Medicion/Barrido/F10k_Icc_74LS04_med.jpg) | ![F100k Icc 74LS04](capturas/74LS04/Medicion/Barrido/F100k_Icc_74LS04_med.jpg) |
| ![F500k Icc 74LS04](capturas/74LS04/Medicion/Barrido/F500k_Icc_74LS04_med.jpg) | ![F1M Icc 74LS04](capturas/74LS04/Medicion/Barrido/F1M_Icc_74LS04_med.jpg) | |

*Figura 16. 74LS04, corriente de alimentación (mV sobre 1 Ω): 0.52, 0.29, 0.21, 0.36 y 0.67 mV a 1 kHz, 10 kHz, 100 kHz, 500 kHz y 1 MHz.*

| | | |
|---|---|---|
| ![F1k CD4069 sim](capturas/CD4069/Simulacion/Barrido/F1k_CD4069_sim.png) | ![F10k CD4069 sim](capturas/CD4069/Simulacion/Barrido/F10k_CD4069_sim.png) | ![F100k CD4069 sim](capturas/CD4069/Simulacion/Barrido/F100k_CD4069_sim.png) |
| ![F500k CD4069 sim](capturas/CD4069/Simulacion/Barrido/F500k_CD4069_sim.png) | ![F1M CD4069 sim](capturas/CD4069/Simulacion/Barrido/F1M_CD4069_sim.png) | |

*Figura 17. CD4069 simulado a 1 kHz, 10 kHz, 100 kHz, 500 kHz y 1 MHz (Max = 5 V, Min ≈ 0 V, 88.818 pA).*

| | | |
|---|---|---|
| ![F1k CD4069 med](capturas/CD4069/Medicion/Barrido/F1k_CD4069_med.jpg) | ![F10k CD4069 med](capturas/CD4069/Medicion/Barrido/F10k_CD4069_med.jpg) | ![F100k CD4069 med](capturas/CD4069/Medicion/Barrido/F100k_CD4069_med.jpg) |
| ![F500k CD4069 med](capturas/CD4069/Medicion/Barrido/F500k_CD4069_med.jpg) | ![F1M CD4069 med](capturas/CD4069/Medicion/Barrido/F1M_CD4069_med.jpg) | |

*Figura 18. CD4069 medido: salida a 1 kHz, 10 kHz, 100 kHz, 500 kHz y 1 MHz; la subida es más lenta que la bajada y no hay ringing.*

| | | |
|---|---|---|
| ![F1k Icc CD4069](capturas/CD4069/Medicion/Barrido/F1k_Icc_CD4069_med.jpg) | ![F10k Icc CD4069](capturas/CD4069/Medicion/Barrido/F10k_Icc_CD4069_med.jpg) | ![F100k Icc CD4069](capturas/CD4069/Medicion/Barrido/F100k_Icc_CD4069_med.jpg) |
| ![F500k Icc CD4069](capturas/CD4069/Medicion/Barrido/F500k_Icc_CD4069_med.jpg) | ![F1M Icc CD4069](capturas/CD4069/Medicion/Barrido/F1M_Icc_CD4069_med.jpg) | |

*Figura 19. CD4069, corriente de alimentación con las entradas no usadas a tierra: 0.00, 0.00, 0.06, 0.26 y 0.51 mV sobre 1 Ω a 1 kHz, 10 kHz, 100 kHz, 500 kHz y 1 MHz.*

### 4.5 Corrientes de entrada y de salida (solo teórico)

La guía pide comparar estas corrientes con la hoja de datos, no medirlas. Las usamos en el fan-out (§4.6 y §4.7) y en la potencia (§5).

**Tabla 9.** Corrientes de la hoja de datos (25 °C). El signo negativo indica que la corriente sale del pin.

| Parámetro | 74LS04 | CD4069 | Unidad |
|---|---|---|---|
| I_IH (máx.) | 20 | 1 | µA |
| I_IL (máx.) | −400 | −1 | µA |
| I_OH | −0.4 | −0.51 | mA |
| I_OL | 8 | 0.51 | mA |

**Condiciones de la hoja:**

- SN74LS04:
  - V_OL = 0.5 V con I_OL = 8 mA (0.4 V con 4 mA).
  - V_OH ≥ 2.7 V con I_OH = −0.4 mA.
  - Retardos con R_L = 2 kΩ y C_L = 15 pF, máximo 15 ns.
- CD4069UB, a V_DD = 5 V:
  - I_OH con V_O = 4.6 V; I_OL con V_O = 0.4 V (típica 1 mA).
  - V_OH = 4.95 V y V_OL = 0.05 V con |I_O| < 1 µA.
  - Corriente de entrada ±1 µA máximo, especificada a 18 V (típica ±10 pA).
  - Capacitancia de entrada de 10 pF típica y 15 pF máxima.
  - Retardos con C_L = 50 pF y R_L = 200 kΩ, máximo 110 ns.

### 4.6 74LS04: corriente estática y salida con carga (medido)

**Condiciones:** sin generador y con la entrada fija (Figura 4); sin el condensador de desacople; V_CC = 5.048 V. El montaje de V_OL es el de la Figura 4c, con R_L del pin 14 al pin 2.

**Tabla 10.** 74LS04: corriente estática y salida con carga.

| Medida | Condición | Resultado | Corriente de la salida | Resistencia de salida |
|---|---|---|---|---|
| I_alim., entrada en 0 V (salida alta) | salida sin carga | 0.75 mA | – | – |
| I_alim., entrada en 5 V (salida baja) | salida sin carga | 0.72 mA | – | – |
| V_OL con carga | 1 kΩ del pin 14 al pin 2 | 0.0656 V | ≈ 4.98 mA | ≈ 13 Ω |
| V_OL con carga | 330 Ω del pin 14 al pin 2 | 0.191 V | ≈ 14.7 mA | ≈ 13 Ω |
| V_OH con carga | 1 kΩ del pin 2 a tierra | 4.909 V | ≈ 4.91 mA | ≈ 28 Ω |
| V_OH con carga | 330 Ω del pin 2 a tierra | 4.664 V | ≈ 14.1 mA | ≈ 27 Ω |

**Cálculos:**

- Corriente de la salida: con V_OL es $(V_{CC}-V_{OL})/R$; con V_OH es $V_{OH}/R$.
- Resistencia de salida en bajo: $R_{OL} = V_{OL}/I$, por ejemplo $0.191/14.7\ \text{mA} \approx 13\ \Omega$.
- Resistencia de salida en alto: $R_{OH} = (V_{CC}-V_{OH})/I$, por ejemplo $(5.048-4.664)/14.1\ \text{mA} \approx 27\ \Omega$.
- Coherencia: con las dos cargas salen valores casi iguales, así que la medida es coherente.
- Capturas: Figura 20.

| | | |
|---|---|---|
| ![Icc estatico entrada 0 74LS04](capturas/74LS04/Medicion/Caracterizacion/Icc_estatico_in0_74LS04_med.jpg) | ![Icc estatico entrada 5 74LS04](capturas/74LS04/Medicion/Caracterizacion/Icc_estatico_in5_74LS04_med.jpg) | |
| ![VOL carga 1k 74LS04](capturas/74LS04/Medicion/Caracterizacion/VOL_carga1k_74LS04_med.jpg) | ![VOL carga 330 74LS04](capturas/74LS04/Medicion/Caracterizacion/VOL_carga330_74LS04_med.jpg) | |
| ![VOH carga 1k 74LS04](capturas/74LS04/Medicion/Caracterizacion/VOH_carga1k_74LS04_med.jpg) | ![VOH carga 330 74LS04](capturas/74LS04/Medicion/Caracterizacion/VOH_carga330_74LS04_med.jpg) | |

*Figura 20. 74LS04, en filas:*

- *corriente estática con la entrada en 0 V (0.75 mV) y en 5 V (0.72 mV);*
- *V_OL con 1 kΩ (65.6 mV) y con 330 Ω (0.191 V);*
- *V_OH con 1 kΩ (4.909 V) y con 330 Ω (4.664 V).*

**Fan-out (cálculo propio, 74LS04).** No lo medimos cargando la salida con entradas reales: lo calculamos a partir de las corrientes medidas con carga resistiva. El fan-out es cuántas entradas puede manejar una salida: la corriente que la salida puede dar o recibir, dividida entre la corriente que consume una entrada. Usamos las corrientes de entrada de la hoja (Tabla 9):

$$N_L = \frac{I_{OL}}{|I_{IL}|} = \frac{14.7\ \text{mA}}{0.4\ \text{mA}} \approx 36 \qquad N_H = \frac{I_{OH}}{I_{IH}} = \frac{14.1\ \text{mA}}{0.020\ \text{mA}} \approx 705$$

- Límite: el nivel bajo es el que limita, con al menos 36 entradas del mismo tipo. Es una cota inferior, porque con 14.7 mA el V_OL (0.191 V) sigue por debajo de 0.5 V.
- Valores garantizados: con los de la hoja (8 mA y 0.4 mA) el fan-out es 20 en los dos niveles, que es el valor de diseño.
- Limitación: este cálculo usa nuestro chip, cuyo comportamiento no corresponde a un LS típico (§6.2).

### 4.7 CD4069: corriente estática y salida con carga (medido)

**Condiciones:**

- Sin generador ni osciloscopio, con la entrada fija.
- V_DD = 5.025 V, medido entre el pin 14 y el pin 7.
- Entradas no usadas (pines 3, 5, 9, 11 y 13) a tierra.
- Multímetro en voltios DC entre el pin 2 y el pin 7.

**Tabla 11.** CD4069: corriente estática y salida con carga.

| Medida | Condición | Resultado | Corriente de la salida | Resistencia de salida |
|---|---|---|---|---|
| I_alim., entrada en 0 V (salida alta) | pin 1 al pin 7, sin carga | 0.00 mA | – | – |
| I_alim., entrada en 5 V (salida baja) | pin 1 al pin 14, sin carga | 0.00 mA | – | – |
| V_OH con carga | 10 kΩ del pin 2 al pin 7, pin 1 al pin 7 | 4.823 V | ≈ 0.48 mA | ≈ 419 Ω |
| V_OH con carga | 1 kΩ del pin 2 al pin 7, pin 1 al pin 7 | 3.571 V | ≈ 3.57 mA | ≈ 407 Ω |
| V_OL con carga | 10 kΩ del pin 2 al pin 14, pin 1 al pin 14 | 0.091 V | ≈ 0.49 mA | ≈ 185 Ω |
| V_OL con carga | 1 kΩ del pin 2 al pin 14, pin 1 al pin 14 | 0.921 V | ≈ 4.10 mA | ≈ 224 Ω |

**Corriente estática.** Dio 0.00 mV sobre la resistencia de 1 Ω con la entrada en 0 V y también en 5 V, es decir, menos de 0.01 mA.

- Por qué es lo esperado: en un CMOS con las entradas fijas ningún transistor conduce de forma continua entre V_DD y tierra.
- Captura: las dos lecturas fueron iguales y guardamos una captura representativa.

**Salida con carga.** Calculamos las corrientes y resistencias igual que en el 74LS04, con V_DD = 5.025 V.

- Resistencia en alto: ≈ 410 Ω con las dos cargas.
- Resistencia en bajo: sube con la corriente, de 185 a 224 Ω.
- Frente a la hoja:
  - con 0.48 mA la salida alta (4.823 V) está por encima de los 4.6 V garantizados;
  - con 0.49 mA la salida baja (0.091 V) está por debajo de los 0.4 V garantizados;
  - con 1 kΩ la salida entrega unos 4 mA, mucho más que los 0.51 mA garantizados, pero los niveles ya salen de lo garantizado (3.571 V en alto y 0.921 V en bajo).
- Capturas: Figura 21.

| | | |
|---|---|---|
| ![VDD CD4069](capturas/CD4069/Medicion/Caracterizacion/VDD_CD4069_med.jpg) | ![Icc estatico CD4069](capturas/CD4069/Medicion/Caracterizacion/Icc_estatico_in0_CD4069_med.jpg) | |
| ![VOH carga 10k CD4069](capturas/CD4069/Medicion/Caracterizacion/VOH_carga10k_CD4069_med.jpg) | ![VOH carga 1k CD4069](capturas/CD4069/Medicion/Caracterizacion/VOH_carga1k_CD4069_med.jpg) | |
| ![VOL carga 10k CD4069](capturas/CD4069/Medicion/Caracterizacion/VOL_carga10k_CD4069_med.jpg) | ![VOL carga 1k CD4069](capturas/CD4069/Medicion/Caracterizacion/VOL_carga1k_CD4069_med.jpg) | |

*Figura 21. CD4069, en filas:*

- *V_DD en el chip (5.025 V) y corriente estática (0.00 mV);*
- *V_OH con 10 kΩ (4.823 V) y con 1 kΩ (3.571 V);*
- *V_OL con 10 kΩ (0.091 V) y con 1 kΩ (0.921 V).*

**Fan-out (cálculo propio, CD4069).** Tomamos las corrientes de salida con las que la salida todavía cumple los niveles de la hoja (V_OH ≥ 4.6 V y V_OL ≤ 0.4 V), es decir, las de 10 kΩ, y la corriente de entrada máxima de la hoja (1 µA):

$$N_L = \frac{I_{OL}}{|I_{IL}|} = \frac{0.493\ \text{mA}}{1\ \mu\text{A}} \approx 493 \qquad N_H = \frac{I_{OH}}{I_{IH}} = \frac{0.482\ \text{mA}}{1\ \mu\text{A}} \approx 482$$

**Fan-out en corriente continua.** Son al menos unas 480 entradas; con los valores garantizados por la hoja (0.51 mA y 1 µA) serían 510.

**Fan-out real por capacidad.** En CMOS el límite real no es la corriente continua sino la capacidad. Cada entrada añade hasta 15 pF (máximo de la hoja). Diez entradas suman 150 pF, el triple de los 50 pF con los que la hoja especifica los retardos, y con la resistencia de salida medida (≈ 410 Ω en alto) eso alarga los flancos más o menos en la misma proporción. Por eso, en la práctica, el fan-out de un CMOS lo fija la velocidad que se necesita y no la corriente.

## 5. Cálculo de potencia

### 5.1 Objetivo y origen de los datos

La guía pide calcular la potencia de la salida, estática con $T_{on}$, $T_{off}$, $V_{OH}$ y $V_{OL}$, y dinámica, pero no da las fórmulas. Las que usamos son una propuesta nuestra y se explican en cada sección. Calculamos para una cuadrada de 1 MHz con 50 % de ciclo útil.

**Tabla 12.** Datos para el cálculo de potencia y su origen.

| Dato | Significado | 74LS04 | CD4069 | Unidad | Fuente |
|---|---|---|---|---|---|
| $V_{OH}$ con $I_{OH}$ | Salida en alto entregando su corriente nominal | 2.7 | 4.6 | V | Hojas de datos (condición de prueba de $I_{OH}$) |
| $V_{OL}$ con $I_{OL}$ | Salida en bajo recibiendo su corriente nominal | 0.5 | 0.4 | V | Hojas de datos (condición de prueba de $I_{OL}$) |
| $I_{OH}$ | Corriente de salida en alto (valor absoluto) | 0.4 | 0.51 | mA | Tabla 9 |
| $I_{OL}$ | Corriente de salida en bajo | 8 | 0.51 | mA | Tabla 9 |
| $\Delta V$ | Excursión de la salida al conmutar | 2.2 | 4.9 | V | 74LS04: 2.7 − 0.5 (garantizados, con carga); CD4069: 4.95 − 0.05 (sin carga) |
| $C_L$ | Capacitancia de carga | 15 | 50 | pF | Condiciones de prueba de los retardos en las hojas |
| $f$ | Frecuencia | 1 | 1 | MHz | Condición del laboratorio |

$$T = \frac{1}{f} = 1\ \mu\text{s} \qquad T_{on} = T_{off} = \frac{T}{2} = 0.5\ \mu\text{s}$$

### 5.2 Potencia estática de la salida

En cada estado usamos el voltaje y la corriente de ese estado, y el promedio pondera cada estado por el tiempo que dura:

$$P_{H} = V_{OH}\,I_{OH} \qquad P_{L} = V_{OL}\,I_{OL} \qquad P_{est} = \frac{T_{on}\,P_{H} + T_{off}\,P_{L}}{T_{on}+T_{off}}$$

**Qué representa cada término.**

- $P_H$ es la potencia que la salida en alto **entrega a la carga**.
- $P_L$ es la potencia que **se disipa en el transistor de salida** cuando recibe $I_{OL}$.
- Lo que se disipa dentro del chip en alto sería $(V_{CC}-V_{OH})\,I_{OH}$.

Seguimos la expresión que sugiere la guía, con los dos productos $V\cdot I$ de la salida. Los pares de voltaje y corriente son los de las condiciones de prueba de la hoja.

**74LS04**

$$P_H = (2.7\ \text{V})(0.4\ \text{mA}) = 1.08\ \text{mW} \qquad P_L = (0.5\ \text{V})(8\ \text{mA}) = 4\ \text{mW}$$

$$P_{est} = \frac{(0.5\ \mu\text{s})(1.08\ \text{mW}) + (0.5\ \mu\text{s})(4\ \text{mW})}{1\ \mu\text{s}} = 2.54\ \text{mW}$$

**CD4069**

$$P_H = (4.6\ \text{V})(0.51\ \text{mA}) = 2.346\ \text{mW} \qquad P_L = (0.4\ \text{V})(0.51\ \text{mA}) = 0.204\ \text{mW}$$

$$P_{est} = \frac{(0.5\ \mu\text{s})(2.346\ \text{mW}) + (0.5\ \mu\text{s})(0.204\ \text{mW})}{1\ \mu\text{s}} = 1.275\ \text{mW}$$

**Alcance.** $I_{OH}$ e $I_{OL}$ son las corrientes nominales de la salida, así que estos resultados corresponden al **peor caso**, con la salida cargada al máximo. Sin carga, la potencia de la salida es mucho menor.

**Consumo propio del chip.** Es aparte. En el 74LS04 lo domina la corriente de alimentación: la hoja da valores típicos de 1.2 mA con las salidas en alto y 3.6 mA en bajo, para los seis inversores. En el CD4069 esa corriente es prácticamente nula en estático.

### 5.3 Potencia dinámica de la salida

En cada cambio de estado la carga $C_L$ se carga y se descarga a través de la salida. Esa energía se gasta en cada ciclo, así que la potencia crece con la frecuencia:

$$P_{din} = C_L\,(\Delta V)^2\,f$$

$\Delta V$ es la excursión de la salida. En el 74LS04 usamos los niveles garantizados (2.7 − 0.5 V), porque son los únicos que la hoja da como límite. En el CD4069 usamos la excursión sin carga (4.95 − 0.05 V), porque una carga capacitiva pura no toma corriente continua y se carga casi hasta los rieles. Las dos bases no son iguales: con los niveles típicos sin carga del LS (≈ 3.4 − 0.25 ≈ 3.15 V), su $P_{din}$ sería ≈ 0.149 mW, el doble, pero sigue siendo mucho menor que el del CD4069.

**74LS04**

$$P_{din} = (15\times10^{-12}\ \text{F})\,(2.2\ \text{V})^2\,(10^{6}\ \text{Hz}) = 72.6\ \mu\text{W}$$

**CD4069**

$$P_{din} = (50\times10^{-12}\ \text{F})\,(4.9\ \text{V})^2\,(10^{6}\ \text{Hz}) = 1.2005\ \text{mW} \approx 1.20\ \text{mW}$$

La guía menciona los tiempos de subida y bajada. Esta expresión no los usa porque, con una carga capacitiva, la energía por ciclo es $C_L\,\Delta V^2$ sin importar lo rápido que conmute. Los tiempos sí importan en la corriente de cortocircuito de un CMOS, mientras los dos transistores conducen a la vez durante el flanco, y esa parte no la calculamos.

### 5.4 Potencia total

$$P_{tot} = P_{est} + P_{din}$$

**Tabla 13.** Potencia teórica de una salida a 1 MHz y potencia experimental del chip.

| | 74LS04 | CD4069 | Unidad |
|---|---|---|---|
| $P_{est}$ (teórico) | 2.54 | 1.275 | mW |
| $P_{din}$ (teórico) | 0.073 | 1.20 | mW |
| $P_{tot}$ (teórico, una salida) | 2.61 | 2.48 | mW |
| $P$ experimental, chip completo a 1 MHz | 3.38 | 2.56 | mW |
| $P$ experimental, chip completo en estático | 3.63 a 3.79 | ≈ 0 | mW |

**Fila experimental.** La calculamos como $P = V_{CC}\,I_{alim}$.

- 74LS04: $V_{CC}$ = 5.048 V. A 1 MHz, con $I_{alim}$ = 0.67 mA (Tabla 7), da 3.38 mW. En estático, con 0.72 y 0.75 mA (Tabla 10), da 3.63 y 3.79 mW.
- CD4069: $V_{DD}$ = 5.025 V. A 1 MHz, con 0.51 mA (Tabla 8), da 2.56 mW. En estático la corriente fue 0.00 mA.
- Por qué no es comparable con la teórica: es la potencia de todo el chip, con seis compuertas de las que solo una conmuta y con la salida sin carga. No es la de una salida cargada, así que no se compara directamente con la teórica.
- Parte dinámica del 74LS04: no pudimos separarla, porque la corriente a 1 MHz resultó menor que la estática y la diferencia queda dentro de la exactitud del multímetro.

### 5.5 Observaciones

- 74LS04: domina la parte estática, 2.54 de 2.61 mW (≈ 97 %), porque $I_{OL}$ es 8 mA.
- CD4069: la parte dinámica pesa casi lo mismo que la estática (1.20 frente a 1.28 mW), por la carga mayor (50 pF) y la excursión mayor (4.9 V).
- Frecuencia: $P_{din}$ crece de forma lineal con $f$, y $P_{est}$ no depende de ella. El CD4069 medido lo confirma (Figura 22).
- Totales teóricos parecidos: salen parecidos (2.61 y 2.48 mW) porque los calculamos con las corrientes nominales de la salida, no con el consumo real de cada chip. La comparación real entre TTL y CMOS la hacemos con las mediciones (§6 y §8).

## 6. Análisis

### 6.1 Simulación

- **Niveles de salida.** El 74LS04 simulado entrega V_OH = 3.5 V, por encima del mínimo de la hoja (2.7 V) y cerca del típico de un LS. El CD4069 entrega 5.0 V. En los dos, V_OL ≈ 0 V.
- **Umbrales.** En el 74LS04 simulado la salida cambia en 1.64 V y en 0.79 V, y en el CD4069 en 3.62 V y en 1.37 V. Que haya dos umbrales es propio de los modelos (§4.2).
- **Retardos.** El 74LS04 simulado tiene t_PLH = 19.0 ns y t_PHL = 13.85 ns; el CD4069, 82.6 y 92.9 ns. El CD4069 es unas 4 a 7 veces más lento. Las hojas dan 9 y 10 ns para el 74LS04 (con 15 pF) y 55 ns para el CD4069 (con 50 pF); nuestras simulaciones van sin carga.
- **Respuesta en frecuencia.** Entre 1 kHz y 1 MHz los niveles no cambian en ninguno de los dos chips, porque el semiperiodo más corto (500 ns) es mucho mayor que los retardos simulados.
- **Consumo.** La corriente simulada es de 88.8 pA en los dos chips y en todas las frecuencias. Los modelos no representan el consumo, así que el consumo real sale de las mediciones.

### 6.2 74LS04 medido

- **Nivel bajo.** V_OL = 0.00 V sin carga, 0.0656 V con 4.98 mA y 0.191 V con 14.7 mA. Cumple la hoja (máximo 0.5 V con 8 mA) incluso con casi el doble de corriente.
- **Nivel alto.** El osciloscopio marca V_OH = 5.12 V, una lectura mayor que V_CC (5.048 V). La diferencia está dentro de la exactitud de la escala vertical del osciloscopio, del orden de ±3 % según el fabricante, y se suman los picos del ruido. Con el multímetro, más exacto en DC, la salida con cargas de 1 kΩ y 330 Ω midió 4.909 V y 4.664 V (la lectura sin carga de 4.8 V no es coherente con estas, §4.1). En todos los casos el nivel alto está muy cerca de V_CC.
- **Umbrales.** La salida cambia en 3.08 V con la entrada subiendo y en 2.16 V con la entrada bajando, alrededor de 2.6 V. El 74LS04 no es un disparador Schmitt, así que no atribuimos la separación de ≈ 0.9 V a una histéresis de diseño, y no determinamos su origen.
- **Tiempos.** La salida sube en 8.0 ns y baja en 7.1 ns, cerca del límite del cable de CH2 y del osciloscopio (§4.3). Los retardos no fueron concluyentes.
- **Frecuencia.** Entre 1 kHz y 1 MHz los niveles no cambian. Desde 100 kHz aparece oscilación en los flancos, con picos entre 7.6 V y −2.0 V. Es probable que venga de la conexión de CH2 por cable directo, con su tierra larga, y de flancos de unos 8 ns; no lo comprobamos.
- **Consumo.** La corriente medida está entre 0.2 y 0.75 mA, sin un crecimiento claro con la frecuencia.

**Estos valores no corresponden a una salida LS.** Juntando los datos:

- La salida alta llega casi a V_CC. En un LS la etapa de salida (Darlington con resistencia limitadora) deja la salida alta típicamente en ≈ 3.4 V.
- La resistencia de salida es de ≈ 27 Ω en alto y ≈ 13 Ω en bajo, casi simétrica. La hoja del LS solo garantiza 2.7 V con 0.4 mA en alto; con 14 mA, 35 veces más, una salida LS no se mantendría en 4.66 V.
- Los umbrales están cerca de 2.5 V, la mitad de la alimentación. En un LS el umbral típico es ≈ 1.3 V.
- La corriente de alimentación es casi la misma con la salida alta y con la salida baja (0.75 y 0.72 mA). Además, es menor que los valores típicos de la hoja (1.2 y 3.6 mA).

Ese conjunto se parece más al de un chip CMOS. La repetición del 7 de diciembre con la tierra revisada dio lo mismo (Figura 7), así que no lo atribuimos a una mala conexión de tierra. Las entradas al aire de las otras compuertas pueden explicar consumo extra y ruido, pero no el nivel de salida ni el umbral de la compuerta medida: en TTL una entrada al aire se comporta como un 1.

No determinamos la causa. Hay dos hipótesis:

1. El chip no corresponde a su marcación.
2. Es un efecto del montaje que no identificamos.

La prueba que distinguiría las dos es medir la corriente de la entrada con 0 V. Un LS da hasta −0.4 mA y un CMOS da prácticamente 0.

### 6.3 CD4069 medido

- **Niveles de salida.** V_OH = 5.08 V y V_OL ≈ 0 V sin carga, y cumplen la hoja (4.95 V mínimo y 0.05 V máximo). La lectura de V_OH, algo mayor que V_DD (5.025 V), está dentro de la exactitud de la escala vertical del osciloscopio.
- **Umbrales.** La salida cambia en 2.48 V y en 2.52 V, casi en el mismo punto, cerca de V_DD/2 y sin histéresis apreciable. La hoja garantiza V_IH ≥ 4.0 V y V_IL ≤ 1.0 V como límites de peor caso, y el chip real conmuta entre esos dos valores.
- **Tiempos.** La salida sube en 136 ns y baja en 54.7 ns: la subida es unas 2.5 veces más lenta que la bajada, lo que concuerda con R_OH ≈ 410 Ω frente a R_OL ≈ 185 a 224 Ω (§4.7). Además, la subida es unas 17 veces más lenta que la del 74LS04 (8.0 ns).
- **Frecuencia.** Entre 1 kHz y 1 MHz los niveles no cambian y no hay oscilación en los flancos.
- **Consumo.** Con las entradas no usadas a tierra, la corriente es 0.00 mA a 1 kHz y 10 kHz y crece casi en proporción a la frecuencia: 0.06, 0.26 y 0.51 mA a 100 kHz, 500 kHz y 1 MHz (Figura 22). Con la entrada fija es 0.00 mA. A 1 MHz el valor (0.51 mA) es parecido al del 74LS04 (0.67 mA), pero el CD4069 no consume nada en reposo.

![Corriente de alimentación contra frecuencia](capturas/Esquemas/grafica_Ialim_vs_f.png)

*Figura 22. Corriente de alimentación medida contra frecuencia (Tablas 7, 8 y 14). La recta punteada es $C_{eq}V_{DD}f$ con $C_{eq}$ = 100 pF.*

### 6.4 Entradas no usadas

En el 74LS04, el primer chip que montamos, no teníamos un esquema claro del circuito y dejamos al aire las entradas de las cinco compuertas que no usábamos. Al pasar al CD4069 notamos que una entrada CMOS sin conectar queda en un nivel intermedio y hace consumir corriente a la compuerta. Por eso las conectamos a tierra (pin 7) en las medidas estáticas y en la repetición de V_OH y V_OL, y repetimos el barrido de corriente con ellas a tierra para comprobarlo:

**Tabla 14.** CD4069: corriente de alimentación con las entradas no usadas al aire y a tierra.

| Frecuencia | I_alim. con entradas al aire (mA) | I_alim. con entradas a tierra (mA) |
|---|---|---|
| 1 kHz | 0.32 | 0.00 (< 0.01) |
| 10 kHz | 0.25 | 0.00 (< 0.01) |
| 100 kHz | 0.26 | 0.06 |
| 500 kHz | 0.45 | 0.26 |
| 1 MHz | 0.69 | 0.51 |

| | | |
|---|---|---|
| ![F1k Icc aire CD4069](capturas/CD4069/Medicion/Barrido/Entradas_al_aire/F1k_Icc_aire_CD4069_med.jpg) | ![F10k Icc aire CD4069](capturas/CD4069/Medicion/Barrido/Entradas_al_aire/F10k_Icc_aire_CD4069_med.jpg) | ![F100k Icc aire CD4069](capturas/CD4069/Medicion/Barrido/Entradas_al_aire/F100k_Icc_aire_CD4069_med.jpg) |
| ![F500k Icc aire CD4069](capturas/CD4069/Medicion/Barrido/Entradas_al_aire/F500k_Icc_aire_CD4069_med.jpg) | ![F1M Icc aire CD4069](capturas/CD4069/Medicion/Barrido/Entradas_al_aire/F1M_Icc_aire_CD4069_med.jpg) | |

*Figura 23. CD4069, primera serie con las entradas no usadas al aire: 0.32, 0.25, 0.26, 0.45 y 0.69 mV sobre 1 Ω a 1 kHz, 10 kHz, 100 kHz, 500 kHz y 1 MHz (compárese con la Figura 19).*

La comparación muestra de forma experimental que las entradas al aire agregaban consumo: a baja frecuencia eran casi todo el consumo.

- Comprobación de la primera serie: una lectura a 1 MHz con una resistencia de 330 Ω en lugar de 1 Ω dio 223.2 mV, equivalente a 0.68 mA, en concordancia con 0.69 mA.
- Qué serie usamos: conservamos las dos series para mostrar el proceso, pero en la Tabla 8 usamos la segunda.
- 74LS04: no repetimos sus mediciones con las entradas a tierra. Como explicamos en §6.2, las entradas al aire pueden explicar consumo adicional y ruido, pero no sus niveles de salida ni sus umbrales.

### 6.5 Márgenes de ruido

El margen de ruido es cuánto ruido soporta una conexión entre dos compuertas iguales sin que cambie el valor lógico: $NM_H = V_{OH} - V_{IH}$ y $NM_L = V_{IL} - V_{OL}$.

**Tabla 15.** Márgenes de ruido con los valores garantizados de la hoja y con los valores medidos.

| | 74LS04 hoja | 74LS04 medido | CD4069 hoja | CD4069 medido | Unidad |
|---|---|---|---|---|---|
| $NM_H = V_{OH}-V_{IH}$ | 2.7 − 2.0 = 0.7 | 5.12 − 3.08 = 2.04 | 4.95 − 4.0 = 0.95 | 5.08 − 2.48 = 2.60 | V |
| $NM_L = V_{IL}-V_{OL}$ | 0.8 − 0.5 = 0.3 | 2.16 − 0.00 = 2.16 | 1.0 − 0.05 = 0.95 | 2.52 − 0 = 2.52 | V |

Con los valores de la hoja, que son los que se usan para diseñar, el CMOS tiene márgenes mayores y simétricos (0.95 V). El TTL tiene un margen bajo pequeño (0.3 V), su punto débil frente al ruido. Los márgenes "medidos" usan el umbral real de nuestros chips en lugar del límite de peor caso, por eso salen mayores; sirven para comparar los chips montados, no para diseñar.

## 7. Compuertas AND y OR

### 7.1 Objetivo y método

Verificamos la tabla de verdad de una compuerta AND y de una OR con circuitos integrados.

- Compuerta usada: la primera de cada chip, con las entradas A y B en dos switches y la salida en un LED.
- Switches en lugar de pulsadores: así pudimos fotografiar cada combinación sin mantener un pulsador presionado.
- Combinaciones: fotografiamos cada una, (A, B) = (0, 0), (1, 0), (0, 1) y (1, 1), con los cuatro LEDs a la vista.

**Tabla 16.** Chips usados en AND y OR.

| Función | Chip | Familia |
|---|---|---|
| AND | 74LS08 | TTL |
| OR | SN74HC32N | CMOS de alta velocidad (HC) |

El laboratorio pide un OR TTL (74LS32), y no lo usamos. Usamos un 74HC32, que es un equivalente funcional: hace la misma función y tiene la misma distribución de pines (Figura 2), pero es CMOS y no TTL. Por eso la tabla de verdad del OR verifica la función lógica, no la familia TTL.

### 7.2 Montaje común

La Figura 24 muestra el montaje.

- Alimentación: 5.0 V de la fuente de laboratorio. En la protoboard usamos un riel para +5 V (pin 14) y otro para Tierra (pin 7).
- Entradas: cada una tiene un switch de +5 V al pin (cerrado = 1) y una resistencia de 330 Ω del pin a Tierra (*pull-down*), que la mantiene en 0 con el switch abierto.
- Por qué el pull-down: sin esa resistencia la entrada quedaría al aire. En un TTL una entrada al aire suele leerse como 1, pero es sensible al ruido y no es buena práctica; en un CMOS queda indefinida.
- Por qué 330 Ω y no 10 kΩ: en un TTL la corriente de entrada en bajo es de hasta 0.4 mA, que sobre 330 Ω da 0.13 V. Con 10 kΩ el nivel subiría por encima de 0.8 V.

**Tabla 17.** Conexiones del montaje AND y OR (Figura 24). En el OR se cambia el 74LS08 por el 74HC32; las conexiones son las mismas salvo las de las compuertas sin usar.

| Elemento | Extremo 1 | Extremo 2 |
|---|---|---|
| Fuente de 5 V | Fuente (borne +) → riel de +5 V → pin 14 | Fuente (borne −) → riel de Tierra → pin 7 |
| Switch S_A (entrada A) | Switch (terminal 1) → riel de +5 V | Switch (terminal 2) → pin 1 |
| Resistencia de 330 Ω (*pull-down* de A) | Resistencia (terminal 1) → pin 1 | Resistencia (terminal 2) → riel de Tierra |
| Switch S_B (entrada B) | Switch (terminal 1) → riel de +5 V | Switch (terminal 2) → pin 2 |
| Resistencia de 330 Ω (*pull-down* de B) | Resistencia (terminal 1) → pin 2 | Resistencia (terminal 2) → riel de Tierra |
| Resistencia de 220 Ω (LED amarillo) | Resistencia (terminal 1) → riel de +5 V | Resistencia (terminal 2) → LED amarillo (ánodo) |
| LED amarillo, chip alimentado | LED (ánodo) ← resistencia de 220 Ω | LED (cátodo) → riel de Tierra |
| Resistencia de 330 Ω (LED rojo) | Resistencia (terminal 1) → pin 1 | Resistencia (terminal 2) → LED rojo (ánodo) |
| LED rojo, entrada A | LED (ánodo) ← resistencia de 330 Ω | LED (cátodo) → riel de Tierra |
| Resistencia de 330 Ω (LED naranja) | Resistencia (terminal 1) → pin 2 | Resistencia (terminal 2) → LED naranja (ánodo) |
| LED naranja, entrada B | LED (ánodo) ← resistencia de 330 Ω | LED (cátodo) → riel de Tierra |
| Resistencia de 330 Ω (LED azul) | Resistencia (terminal 1) → pin 3 (salida) | Resistencia (terminal 2) → LED azul (ánodo) |
| LED azul, salida | LED (ánodo) ← resistencia de 330 Ω | LED (cátodo) → riel de Tierra |
| Entradas fijas de las compuertas sin usar, en el AND (74LS08) | Pines 4, 9 y 12 (puentes, extremo 1) | Puentes (extremo 2) → riel de Tierra |
| Entradas fijas de las compuertas sin usar, en el OR (74HC32) | Pines 4, 9 y 12 (puentes, extremo 1) | Puentes (extremo 2) → riel de +5 V |

Los pines 5, 10 y 13 (la otra entrada de cada compuerta sin usar) quedaron al aire, sin conexión.

**Compuertas sin usar:**

- Una entrada de cada una: en el AND conectamos a Tierra los pines 4, 9 y 12, lo que deja la salida de esas compuertas en 0. En el OR conectamos esos mismos pines a +5 V, lo que deja la salida en 1.
- La otra entrada: los pines 5, 10 y 13 quedaron al aire. Con una entrada fija la salida queda definida, pero lo correcto es conectar también esas entradas (sobre todo en el 74HC32, que es CMOS) para evitar consumo extra y ruido.

**Comprobaciones previas** antes de cada serie de fotos: 5.0 V entre el pin 14 y el pin 7 con el LED amarillo encendido, y ≈ 0 V en el pin 1 con los switches abiertos.

![Esquema del montaje AND y OR](capturas/Esquemas/esquema_AND_OR.png)

*Figura 24. Montaje AND y OR. El OR usa el mismo circuito, con el 74HC32 en lugar del 74LS08.*

### 7.3 AND con el 74LS08 (TTL)

**Tabla 18.** Tabla de verdad del AND (74LS08).

| A | B | Salida esperada | Salida observada (LED azul) | Foto |
|---|---|---|---|---|
| 0 | 0 | 0 | apagado | Figura 25a |
| 1 | 0 | 0 | apagado | Figura 25b |
| 0 | 1 | 0 | apagado | Figura 25c |
| 1 | 1 | 1 | encendido | Figura 25d |

| | |
|---|---|
| ![AND A0B0](capturas/AND_74LS08/Medicion/AND_74LS08_A0B0_med.jpg) | ![AND A1B0](capturas/AND_74LS08/Medicion/AND_74LS08_A1B0_med.jpg) |
| (a) A = 0, B = 0 | (b) A = 1, B = 0 |
| ![AND A0B1](capturas/AND_74LS08/Medicion/AND_74LS08_A0B1_med.jpg) | ![AND A1B1](capturas/AND_74LS08/Medicion/AND_74LS08_A1B1_med.jpg) |
| (c) A = 0, B = 1 | (d) A = 1, B = 1 |

*Figura 25. AND con el 74LS08: el LED azul solo enciende con A = 1 y B = 1.*

### 7.4 OR con el 74HC32 (CMOS)

**Tabla 19.** Tabla de verdad del OR (74HC32).

| A | B | Salida esperada | Salida observada (LED azul) | Foto |
|---|---|---|---|---|
| 0 | 0 | 0 | apagado | Figura 26a |
| 1 | 0 | 1 | encendido | Figura 26b |
| 0 | 1 | 1 | encendido | Figura 26c |
| 1 | 1 | 1 | encendido | Figura 26d |

| | |
|---|---|
| ![OR A0B0](capturas/OR_74HC32/Medicion/OR_74HC32_A0B0_med.jpg) | ![OR A1B0](capturas/OR_74HC32/Medicion/OR_74HC32_A1B0_med.jpg) |
| (a) A = 0, B = 0 | (b) A = 1, B = 0 |
| ![OR A0B1](capturas/OR_74HC32/Medicion/OR_74HC32_A0B1_med.jpg) | ![OR A1B1](capturas/OR_74HC32/Medicion/OR_74HC32_A1B1_med.jpg) |
| (c) A = 0, B = 1 | (d) A = 1, B = 1 |

*Figura 26. OR con el 74HC32: el LED azul enciende si al menos una entrada vale 1.*

### 7.5 Análisis

- **Tablas de verdad.** Las dos compuertas cumplen su tabla de verdad en las cuatro combinaciones. La observación es lógica (LED encendido o apagado); en esta parte no medimos voltajes de salida.
- **Familias e interfaz.** La función lógica es la misma, pero la familia cambia los niveles:
  - Un 74HC garantiza reconocer como 1 a partir de ≈ 0.7·V_CC: ≈ 3.5 V a 5 V (su hoja tabula 3.15 V a 4.5 V). Su salida alta llega casi a V_CC.
  - Un LS solo garantiza 2.7 V en alto.
  - Por eso una salida LS no garantiza manejar una entrada HC. Para conectar TTL a CMOS se usa la familia HCT, con umbrales compatibles con TTL, o una resistencia de *pull-up*.
  - En sentido contrario, un HC sí maneja entradas LS, porque su salida alta y su corriente bastan.
- **Entradas sin usar.** Conectamos una entrada de cada compuerta sin usar a un nivel fijo. Las otras (pines 5, 10 y 13) quedaron al aire, lo que debe corregirse en un montaje definitivo (§6.4).
- **Pull-down de 330 Ω.** Con el switch abierto, la entrada queda en un nivel bajo definido. Con el switch cerrado, la resistencia toma ≈ 15 mA de la fuente y el LED indicador de esa entrada otros ≈ 9 mA (≈ 24 mA por entrada), aceptable en este montaje de pocos elementos.
- **LED en la salida.** El LED azul con 330 Ω pide de la salida varios mA en alto, más que los 0.4 mA que la hoja del 74LS08 garantiza para I_OH. El LED encendió en las cuatro combinaciones esperadas, pero esa salida trabajó fuera de su especificación en alto; en un montaje definitivo convendría manejar el LED con un transistor o conectarlo para que la salida absorba corriente en bajo.

### 7.6 AND y OR con relés: análisis y comparación con la compuerta integrada

La guía también pide AND y OR con relés de 5 V. Analizamos esas dos compuertas a partir de su principio de funcionamiento y comparamos las dos realizaciones físicas, relé e integrado. Los datos del relé salen del datasheet del SRD-05VDC-SL-C (Songle); los del chip, de nuestras mediciones.

El relé es un dispositivo **electromecánico**: una bobina genera un campo magnético (electroimán) que mueve un contacto metálico. La compuerta integrada es de **estado sólido**: usa transistores de semiconductor, con regiones dopadas, que conducen o no sin partes móviles.

- AND con relés: cada entrada (A y B) activa la bobina de un relé, y los contactos normalmente abiertos (NA) de los dos relés se conectan en serie.
- OR con relés: los mismos contactos se conectan en paralelo (Figura 28).

La Figura 27 muestra la distribución de terminales del relé según su datasheet.

![Relé SRD-05VDC-SL-C, vista inferior según el datasheet](capturas/Esquemas/rele_SRD05_vista_inferior_datasheet.png)

*Figura 27. Relé SRD-05VDC-SL-C, vista inferior (tomada del datasheet de Songle): bobina entre los dos terminales de la izquierda, terminal común en el centro a la izquierda, y contactos a la derecha.*

![Esquema de análisis de AND y OR con relés](capturas/Esquemas/esquema_reles_analisis.png)

*Figura 28. Esquema de análisis de AND (contactos en serie) y OR (contactos en paralelo) con relés.*

**Tabla 20.** Conexiones del esquema de análisis con relés (Figura 28). Los terminales del relé son los de la Figura 27: bobina, común (COM), normalmente abierto (NA) y normalmente cerrado (NC, sin usar).

| Elemento | Extremo 1 | Extremo 2 |
|---|---|---|
| Switch S_A | Switch (terminal 1) → riel de +5 V | Switch (terminal 2) → K1 (bobina, terminal 1) |
| Relé K1, bobina | K1 (bobina, terminal 1) ← switch S_A | K1 (bobina, terminal 2) → Tierra |
| Diodo de rueda libre de K1 | Diodo (cátodo) → K1 (bobina, terminal 1) | Diodo (ánodo) → Tierra |
| Switch S_B | Switch (terminal 1) → riel de +5 V | Switch (terminal 2) → K2 (bobina, terminal 1) |
| Relé K2, bobina | K2 (bobina, terminal 1) ← switch S_B | K2 (bobina, terminal 2) → Tierra |
| Diodo de rueda libre de K2 | Diodo (cátodo) → K2 (bobina, terminal 1) | Diodo (ánodo) → Tierra |
| AND: contactos en serie | +5 V → K1 (COM); K1 (NA) → K2 (COM) | K2 (NA) → resistencia de 330 Ω |
| OR: contactos en paralelo | +5 V → K1 (COM) y K2 (COM) | K1 (NA) y K2 (NA) unidos → resistencia de 330 Ω |
| Resistencia de 330 Ω | Resistencia (terminal 1) → contacto NA de salida (según AND u OR) | Resistencia (terminal 2) → LED de salida (ánodo) |
| LED de salida | LED (ánodo) ← resistencia de 330 Ω | LED (cátodo) → Tierra |

**Análisis.** Con contactos NA, que cierran al aplicar 5 V a la bobina, la salida de cada circuito es la siguiente:

**Tabla 21.** Tabla de verdad esperada con relés.

| A | B | AND con relés (contactos en serie) | OR con relés (contactos en paralelo) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

En el AND la corriente llega al LED solo si los dos relés están activos; en el OR, si lo está alguno de los dos. Son las mismas tablas de verdad que obtuvimos con los integrados en §7.3 y §7.4.

Cada bobina toma ≈ 71 mA a 5 V, más de lo que puede dar la salida de una compuerta. Por eso las bobinas se activan directamente con los switches (o, desde una compuerta, con un transistor). Además, un diodo en paralelo con cada bobina absorbe el pico de voltaje que aparece al abrir el circuito.

**Tabla 22.** Comparación entre el relé y la compuerta integrada.

| Característica | Relé SRD-05VDC-SL-C | Compuerta integrada | Quién gana |
|---|---|---|---|
| Tiempo de conmutación | ≤ 10 ms (datasheet) | Retardo de 9 a 10 ns en el 74LS04 (hoja) y 19 ns simulado | Chip, por unas 10⁶ veces |
| Consumo | ≈ 71 mA, 0.36 W por bobina activa (datasheet) | 0.67 mA el 74LS04 y 0.51 mA el CD4069 a 1 MHz; 0.00 mA el CD4069 en estático (medido) | Chip |
| Desgaste | ≈ 10⁵ operaciones con carga y 10⁷ mecánicas (datasheet) | Sin partes móviles | Chip |
| Aislamiento entre control y salida | Bobina y contacto separados eléctricamente | No hay aislamiento | Relé |
| Corriente que maneja la salida | 10 A (datasheet) | Unos mA (nuestras cargas de 1 kΩ y 330 Ω) | Relé |

**Comparación.** El chip gana en velocidad, consumo y duración. El relé gana cuando hace falta aislar el circuito de control o manejar corrientes grandes. No hay uno mejor: cada uno resuelve un problema distinto.

En teoría se puede construir un procesador con relés, porque con ellos se obtienen AND, OR y NOT. De hecho, los primeros computadores electromecánicos, como el Z3 de Konrad Zuse, funcionaban así. Hoy no se hace porque un procesador moderno tiene miles de millones de compuertas, y con relés sería enorme, consumiría mucha energía y haría pocas operaciones por segundo.

La evolución de la computación (relé, tubo de vacío, transistor discreto, circuito integrado TTL y CMOS) consistió en cambiar la realización física de la misma lógica, ganando velocidad, consumo y tamaño.

## 8. Conclusiones

Para cada parámetro comparamos tres valores: el de la hoja de datos (límite garantizado, el ideal de diseño), el simulado en Multisim (el esperado con el modelo) y el medido en el banco. Los valores medidos son los reales del montaje, aunque no coincidan con la hoja, y los presentamos tal como salieron.

**Tabla 23.** Comparación de hoja, simulación y medición.

| Parámetro | Hoja (ideal) | Simulado (esperado) | Medido | Razón técnica de la diferencia |
|---|---|---|---|---|
| 74LS04 V_OH (V) | 2.7 mín. | 3.5 | 5.12 (osc.); 4.909 con 1 kΩ (multímetro) | La hoja da el mínimo con 0.4 mA y el modelo una salida LS típica. Nuestro chip lleva la salida alta hasta V_CC y con 14 mA sigue en 4.66 V (R_OH ≈ 27 Ω), lo que no corresponde a una salida LS (§6.2). |
| 74LS04 V_OL (V) | 0.5 máx. | ≈ 0 | 0.00 | Sin carga no cae voltaje en la salida; con 14.7 mA medimos 0.191 V (R_OL ≈ 13 Ω), por debajo del máximo de la hoja. |
| 74LS04 umbrales (V) | V_IH 2.0 / V_IL 0.8 | 1.64 / 0.79 | 3.08 / 2.16 | La hoja da límites de peor caso. Nuestros umbrales, cerca de V_CC/2, son más propios de un CMOS que de un TTL (§6.2). |
| 74LS04 t_r / t_f de la salida (ns) | – | – | 8.0 / 7.1 | Medidos a 1 MHz, con CH2 por cable directo, cerca del límite del osciloscopio. t_PLH y t_PHL no fueron concluyentes por los flancos lentos del generador (≈ 36 ns) y las sondas distintas. |
| CD4069 V_OH / V_OL (V) | 4.95 mín. / 0.05 máx. | 5.0 / ≈ 0 | 5.08 / ≈ 0 | Sin carga la salida llega a V_DD (5.025 V); la lectura algo mayor está dentro de la exactitud del osciloscopio. Con carga, R_OH ≈ 410 Ω y R_OL de 185 a 224 Ω. |
| CD4069 umbrales (V) | V_IH 4.0 / V_IL 1.0 | 3.62 / 1.37 | 2.48 / 2.52 | Los límites de la hoja son de peor caso. El chip real conmuta en un umbral único cerca de V_DD/2, sin histéresis, entre los dos límites. |
| CD4069 t_r / t_f de la salida (ns) | 100 / 100 (típ.) | – | 136 / 54.7 | Del mismo orden que el típico de la hoja (100 ns con 50 pF). La subida es más lenta por la mayor resistencia de salida en alto; es unas 17 veces más lenta que la del 74LS04. Los retardos de propagación (hoja 55 ns, simulado 83 a 93 ns) no los medimos. |
| Consumo a 1 MHz (mA) | – | ≈ 0 (el modelo no lo representa) | 0.67 (74LS04), 0.51 (CD4069) | Con una sola compuerta conmutando y sin carga, los dos valores son parecidos. El CD4069 consume 0.00 mA en estático y su consumo crece con la frecuencia; el 74LS04 consume de 0.72 a 0.75 mA en estático. |

**Conclusiones.**

1. **CD4069: comportamiento CMOS.** El CD4069 se comportó como se espera de un CMOS:
   - salidas casi de riel a riel;
   - un umbral único cerca de la mitad de la alimentación;
   - corriente estática nula;
   - consumo proporcional a la frecuencia (C_eq ≈ 100 pF).

   Es más lento que el 74LS04, sobre todo al subir, porque su resistencia de salida en alto es de unos 410 Ω.
2. **74LS04: no se comportó como un LS.** No coincidió con la hoja ni con la simulación en V_OH, en los umbrales, en la resistencia de salida ni en la corriente de alimentación. El conjunto de esos valores no corresponde a una salida TTL LS (§6.2). Lo registramos tal como lo medimos, sin forzarlo a coincidir. La repetición con la tierra revisada dio lo mismo, y las entradas al aire no explican esos niveles. La causa queda sin determinar, y la prueba de la corriente de entrada la decidiría.
3. **Lo que aprendimos del montaje.** El laboratorio no salió idealizado y eso es parte del resultado. En el primer montaje dejamos entradas al aire, usamos sondas distintas y un generador con flancos lentos. Al corregir las entradas en el CD4069, el consumo bajó de 0.69 a 0.51 mA a 1 MHz y de 0.32 a 0.00 mA a 1 kHz. Aprendimos tres cosas:
   - las entradas no usadas de una compuerta CMOS se conectan a un nivel fijo;
   - las sondas y el generador limitan lo que se puede medir de los retardos;
   - un valor medido se analiza, no solo se compara con la hoja.
4. **Fan-out.** Con las corrientes de salida medidas, el 74LS04 maneja al menos unas 36 entradas del mismo tipo (20 con los valores garantizados), y el CD4069 al menos unas 480 en corriente continua. En CMOS el límite práctico es la capacidad de las entradas (hasta 15 pF cada una), que alarga los flancos de una salida que ya es lenta. Los dos cálculos son una propuesta nuestra.
5. **Margen de ruido y diseño.** Con los valores garantizados, el CMOS tiene márgenes de ruido de 0.95 V en los dos niveles y el TTL solo 0.3 V en el nivel bajo. A cambio, el TTL es más rápido y maneja más corriente en bajo. Para mezclar familias hay que revisar los niveles: una salida LS no garantiza el 1 de una entrada HC, y para eso existe la familia HCT.
6. **AND y OR.** Verificamos la tabla de verdad con circuitos integrados, el AND con un 74LS08 (TTL) y el OR con un 74HC32 (CMOS, equivalente funcional del 74LS32), y las dos cumplieron las cuatro combinaciones. La realización con relés la analizamos a partir del datasheet: da las mismas tablas de verdad y pierde frente al chip en velocidad (unas 10⁶ veces), consumo y desgaste, y gana en aislamiento y en corriente de salida.
7. **Fuentes de error.**
   - los tiempos de 8 ns están cerca del límite de la conexión de CH2 y del osciloscopio;
   - las lecturas pequeñas de corriente están limitadas por la exactitud del multímetro en mV;
   - el fan-out lo calculamos a partir de las corrientes medidas con carga resistiva, no cargando la salida con N entradas reales;
   - los modelos de Multisim dan un consumo de 88.8 pA, así que la comparación de consumo es contra la hoja de datos.

## 9. Referencias

1. Texas Instruments, *SN54LS04, SN74LS04: Hex Inverters*, SDLS029C.
2. Texas Instruments, *CD4069UB CMOS Hex Inverter*, SCHS054E (revisión de enero de 2019).
3. Texas Instruments, hojas de datos de *SN74LS08* (AND de dos entradas) y *SN74HC32* (OR de dos entradas).
4. Songle Relay, *SRD-05VDC-SL-C*, datasheet.
5. Guía del Laboratorio 1, Electrónica Digital I (README del profesor, repositorio del curso).
6. Tektronix, manual de la serie TDS1000B/TDS2000B.

## Anexo A. Archivos de simulación

Los circuitos de Multisim con los que obtuvimos la columna Simulado están en la carpeta `simulaciones_multisim/` de esta entrega (formato `.ms14`, se abren con Multisim 14 o posterior):

- 74LS04: [Simu_TTL 74LS04_T1.ms14](simulaciones_multisim/74LS04/Simu_TTL%2074LS04_T1.ms14), [Simu_TTL 74LS04_T2.ms14](simulaciones_multisim/74LS04/Simu_TTL%2074LS04_T2.ms14) y [Simu_TTL 74LS04_T3.ms14](simulaciones_multisim/74LS04/Simu_TTL%2074LS04_T3.ms14).
- CD4069: [Simu_TTL CD4069_T1.ms14](simulaciones_multisim/CD4069/Simu_TTL%20CD4069_T1.ms14), [Simu_TTL CD4069_T2.ms14](simulaciones_multisim/CD4069/Simu_TTL%20CD4069_T2.ms14) y [Simu_TTL CD4069_T3.ms14](simulaciones_multisim/CD4069/Simu_TTL%20CD4069_T3.ms14).
- Otro archivo guardado en la carpeta del CD4069: [Simu_TTL 74LS04_LED.ms14](simulaciones_multisim/CD4069/Simu_TTL%2074LS04_LED.ms14).

Las 84 capturas y fotos del informe están en `capturas/`, con la misma organización que usamos durante el laboratorio (por chip, y dentro de cada uno, Simulación o Medición y Caracterización o Barrido).

