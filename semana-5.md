<p align="center"><a href="README.md"><img src="assets/tab-README-off.svg" alt="Inicio" height="40"></a> <a href="semana-1.md"><img src="assets/tab-semana-1-off.svg" alt="Semana 1" height="40"></a> <a href="semana-2.md"><img src="assets/tab-semana-2-off.svg" alt="Semana 2" height="40"></a> <a href="semana-3.md"><img src="assets/tab-semana-3-off.svg" alt="Semana 3" height="40"></a> <a href="semana-4.md"><img src="assets/tab-semana-4-off.svg" alt="Semana 4" height="40"></a> <a href="semana-5.md"><img src="assets/tab-semana-5-on.svg" alt="Semana 5" height="40"></a> <a href="glosario.md"><img src="assets/tab-glosario-off.svg" alt="Glosario" height="40"></a> <a href="fuentes.md"><img src="assets/tab-fuentes-off.svg" alt="Fuentes" height="40"></a></p>

<p align="center"><img src="assets/banner-semana-5.svg" alt="Semana 5: Selección y codificación de datos" width="100%"></p>

Esta semana la estudié por mi cuenta, así que escribo estos apuntes como si me los explicara a mí mismo. La idea es que, si los releo dentro de un mes, me acuerde de todo sin abrir el libro.

> [!NOTE]
> **Mi mapa de la semana.** Todo gira alrededor de dos preguntas:
>
> 1. **¿Cómo hago llegar un dato desde una de varias fuentes hasta uno de varios destinos?** Eso es *encaminar*. Lo resuelven el **multiplexor** y el **demultiplexor**.
> 2. **¿Cómo paso la misma información de una representación a otra?** Eso es *convertir*. Lo resuelven el **codificador** y el **decodificador** (y el decodificador BCD a siete segmentos es el ejemplo estrella).

## 1. Antes de empezar: ¿para qué sirve todo esto?

Un sistema digital real tiene muchas fuentes de datos (sensores, memorias, registros) y muchos destinos (displays, otros registros), pero muy pocas líneas para conectarlos. No puedo cablear cada fuente con cada destino: haría falta una maraña de cables. Entonces necesito bloques que **elijan** quién habla y quién escucha.

Por otro lado, el mismo número se puede escribir de varias formas: en binario puro, en BCD, "un cable por dígito" o como siete segmentos que se encienden. Cambiar de una forma a otra se llama **codificar** o **decodificar**.

> [!TIP]
> **Para no olvidarlo:** mux y demux *mueven* datos. Codificador y decodificador *traducen* datos.

Esta semana además se repasa algo de la semana 4: los sumadores y el comparador también salieron del **mismo procedimiento de diseño** (tabla de verdad → expresión → simplificar → circuito). Estos bloques nuevos se diseñan igual.

## 2. Multiplexor (MUX)

> [!NOTE]
> **Definición.** Un **multiplexor** tiene varias entradas de datos y una sola salida. Unas **líneas de selección** deciden cuál de las entradas de datos se copia a la salida. Con *n* líneas de selección puedo elegir entre **2ⁿ** entradas.

La imagen mental que me ayuda: es un **selector de canal**, como el interruptor rotativo de un ventilador. Gira la perilla (selección) y solo una de las entradas llega a la salida.

### MUX 2:1 (el más simple)

| S | Y |
|:-:|:-:|
| 0 | I₀ |
| 1 | I₁ |

```text
Y = S′·I0 + S·I1
```

Si S = 0, el segundo término se anula y queda I₀. Si S = 1, se anula el primero y queda I₁.

### MUX 4:1

| S₁ | S₀ | Y |
|:-:|:-:|:-:|
| 0 | 0 | I₀ |
| 0 | 1 | I₁ |
| 1 | 0 | I₂ |
| 1 | 1 | I₃ |

```text
Y = S1′S0′·I0 + S1′S0·I1 + S1S0′·I2 + S1S0·I3
```

> [!TIP]
> Fíjate: cada término es un **minitérmino de las selecciones** multiplicado por la entrada de datos correspondiente. Es una suma de productos que ya sé armar (semana 2).

### Circuitos integrados que tengo que ubicar

| Circuito | Qué es |
|:--|:--|
| **74LS157** | 4 multiplexores de 2:1 (con una selección común) |
| **74LS153** | 2 multiplexores de 4:1 (con selecciones comunes y habilitación propia) |
| **74LS151** | 1 multiplexor de 8:1, con salida normal y negada y habilitación |
| **74LS150** | 1 multiplexor de 16:1 |

> [!NOTE]
> La mayoría trae una entrada de **habilitación** (*enable* o *strobe*). Si no está activa, la salida queda en un nivel fijo sin importar la selección. Sirve para encadenar bloques.

## 3. Demultiplexor (DEMUX)

> [!NOTE]
> **Definición.** Un **demultiplexor** hace lo contrario del mux: tiene **una entrada de datos** y varias salidas. Las líneas de selección deciden por **cuál** salida sale el dato. Las demás quedan en 0.

Por eso se dice que mux y demux son **operaciones duales**: uno junta varias líneas en una y el otro reparte una línea en varias. Es la misma idea recorrida en sentido contrario.

### DEMUX 1:4

| S₁ | S₀ | Y₀ | Y₁ | Y₂ | Y₃ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | D | 0 | 0 | 0 |
| 0 | 1 | 0 | D | 0 | 0 |
| 1 | 0 | 0 | 0 | D | 0 |
| 1 | 1 | 0 | 0 | 0 | D |

```text
Y0 = D·S1′S0′    Y1 = D·S1′S0    Y2 = D·S1S0′    Y3 = D·S1S0
```

> [!TIP]
> **Truco que descubrí:** un demux 1:4 y un decodificador 2:4 con habilitación son **el mismo circuito**. Si uso la habilitación como entrada de datos D, el decodificador funciona como demux. Por eso el 74LS138 y el 74LS139 sirven para las dos cosas.

## 4. Decodificador

> [!NOTE]
> **Definición.** Un **decodificador** de *n* entradas tiene **2ⁿ salidas**. Para cada combinación de entrada se activa **una sola** salida. Cada salida es un **minitérmino** de las entradas.

### Decodificador 2:4 con habilitación E

| E | A₁ | A₀ | Y₀ | Y₁ | Y₂ | Y₃ |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | X | X | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | **1** | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | **1** | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | **1** | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 | **1** |

```text
Y0 = E·A1′A0′    Y1 = E·A1′A0    Y2 = E·A1A0′    Y3 = E·A1A0
```

### Los integrados importantes

| Circuito | Qué es | Detalles que anoto |
|:--|:--|:--|
| **74LS139** | 2 decodificadores de 2:4 | Salidas **activas en bajo** |
| **74LS138** | 1 decodificador de 3:8 | Salidas activas en bajo; tiene 3 habilitaciones: G1 (activa en alto), G2A y G2B (activas en bajo) |
| **74LS154** | 1 decodificador de 4:16 | Salidas activas en bajo |
| **74LS42** | BCD a decimal (1 de 10) | Solo las combinaciones 0 a 9 |

> [!WARNING]
> **Activo en bajo** quiere decir que la salida seleccionada es **0** y todas las demás son **1**. Lo contrario de lo que uno espera. En la hoja de datos se reconoce por la barra o el círculo en el nombre de la salida (por ejemplo, Ȳ₃). Si no lo tengo presente, voy a leer las tablas al revés.

### Decodificador como generador de funciones

Como cada salida es un minitérmino, puedo armar **cualquier función** sumando (OR) las salidas que me interesan. Con salidas activas en bajo, la suma se hace con una **NAND** (por De Morgan):

```text
F = Σm(3,5,6,7)  →  F = (Y3′ · Y5′ · Y6′ · Y7′)′
```

(una NAND de 4 entradas conectada a las salidas Ȳ₃, Ȳ₅, Ȳ₆ y Ȳ₇ de un 74LS138).

## 5. Codificador

> [!NOTE]
> **Definición.** Un **codificador** hace lo inverso del decodificador: tiene **2ⁿ entradas** y **n salidas**. Entrega en binario el número de la entrada que está activa.

### Codificador 4:2

| D₃ | D₂ | D₁ | D₀ | A₁ | A₀ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |

```text
A1 = D3 + D2        A0 = D3 + D1
```

(Son simples ORs: A₁ vale 1 si la entrada activa es la 2 o la 3, y A₀ vale 1 si es la 1 o la 3).

> [!WARNING]
> **Dos problemas de este codificador simple:**
>
> 1. Si **dos entradas están activas a la vez** (por ejemplo D₁ y D₂), la salida sale `11`, que es incorrecta.
> 2. Si **ninguna entrada está activa**, la salida es `00`, igual que cuando está activa D₀. No hay forma de distinguirlo.

### Solución: codificador de prioridad

Se le da **prioridad** a la entrada más alta: si varias están activas, gana la de mayor índice. Además se agrega una salida **V (válido)** que avisa si hay alguna entrada activa.

```text
A1 = D3 + D2
A0 = D3 + D2′·D1
V  = D3 + D2 + D1 + D0
```

> **Ejemplo resuelto:** D₁ y D₂ activas a la vez. A₁ = 1 (por D₂). A₀ = D₂′·D₁ = 0·1 = 0. Salida `10` = 2: gana D₂, la de mayor prioridad. Y V = 1 avisa que hay una entrada válida.

El integrado típico es el **74LS148**, un codificador de prioridad de 8 a 3 con entradas y salidas **activas en bajo**. Se usa, por ejemplo, para leer un teclado: cada tecla es una entrada y la salida me dice cuál se pulsó.

## 6. Decodificador BCD a siete segmentos

Este es el decodificador que más se ve en la vida real: convierte un dígito BCD (4 bits) en las señales que encienden los segmentos de un display.

```text
   aaa
  f   b
  f   b
   ggg
  e   c
  e   c
   ddd
```

> [!NOTE]
> **Dos tipos de display:**
>
> - **Cátodo común:** todos los cátodos van a tierra. Un segmento se enciende con **1**.
> - **Ánodo común:** todos los ánodos van a +5 V. Un segmento se enciende con **0**.
>
> Cada segmento es un LED, así que necesita su resistencia en serie. Con 330 Ω y 5 V (y unos 2 V de caída en el LED), pasa una corriente de unos 9 mA.

### Tabla de verdad (cátodo común, 1 = encendido)

| Dígito | A | B | C | D | a | b | c | d | e | f | g |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 0 | 1 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |
| 10 a 15 | | | | | X | X | X | X | X | X | X |

Las combinaciones 1010 a 1111 no existen en BCD, así que son **condiciones indiferentes (X)**. Aquí aplico lo de la semana 3.

### Minimizando el segmento *a* con Karnaugh

Unos en 0, 2, 3, 5, 6, 7, 8 y 9. X en 10 a 15.

| AB \ CD | 00 | 01 | 11 | 10 |
|:-:|:-:|:-:|:-:|:-:|
| **00** | **1** (m0) | 0 (m1) | **1** (m3) | **1** (m2) |
| **01** | 0 (m4) | **1** (m5) | **1** (m7) | **1** (m6) |
| **11** | X (m12) | X (m13) | X (m15) | X (m14) |
| **10** | **1** (m8) | **1** (m9) | X (m11) | X (m10) |

- **A**: las filas de abajo (11 y 10), un grupo de 8 aprovechando las X.
- **C**: las dos columnas de la derecha, otro grupo de 8.
- **BD**: m5, m7, m13 y m15.
- **B′D′**: las cuatro esquinas, m0, m2, m8 y m10.

**a = A + C + BD + B′D′**

### Todos los segmentos (con las X aprovechadas)

| Segmento | Expresión mínima |
|:-:|:--|
| a | `A + C + BD + B′D′` |
| b | `B′ + C′D′ + CD` |
| c | `B + C′ + D` |
| d | `A + B′D′ + B′C + CD′ + BC′D` |
| e | `B′D′ + CD′` |
| f | `A + BC′ + BD′ + C′D′` |
| g | `A + B′C + BC′ + CD′` |

> [!TIP]
> Me sorprendió lo cortos que quedan **c** y **e**. Es el efecto de las X: sin ellas serían mucho más largos.

### Integrados reales

| Circuito | Display | Salidas |
|:--|:--|:--|
| **74LS47** | Ánodo común | Activas en bajo (colector abierto) |
| **74LS48** | Cátodo común | Activas en alto |

Los dos traen entradas extras: prueba de lámparas (*lamp test*) y borrado (*blanking*) para apagar ceros a la izquierda.

## 7. Expansión: bloques con más entradas

Si necesito un bloque más grande y solo tengo chips pequeños, los **encadeno** usando las líneas de selección y las habilitaciones.

> **Ejemplo resuelto: mux 8:1 con dos mux 4:1 y uno 2:1.**
> Las selecciones S₁S₀ van a los dos mux 4:1. El primero recibe I₀ a I₃ y el segundo I₄ a I₇. El bit más significativo S₂ controla un mux 2:1 que elige entre las dos salidas. Con S₂ = 0 sale el primero y con S₂ = 1 sale el segundo.

> **Ejemplo resuelto: decodificador 4:16 con dos 74LS138 (3:8).**
> Los tres bits bajos (A₂A₁A₀) van a las entradas de los dos chips. El bit más significativo (A₃) decide **cuál chip está habilitado**:
>
> - Chip de las salidas 0 a 7: se habilita cuando A₃ = 0 (A₃ a una G2 activa en bajo).
> - Chip de las salidas 8 a 15: se habilita cuando A₃ = 1 (A₃ a G1, que es activa en alto).
>
> Así la habilitación hace de "bit más alto".

## 8. Implementar funciones con un multiplexor

Esta es la idea que más me gustó de la semana.

> [!NOTE]
> **Regla.** Un mux de 2ⁿ entradas con *n* variables en las líneas de selección **es una tabla de verdad en un chip**. Conecto las variables a las selecciones y cada entrada de datos se pone en **0 o 1** según la columna de salida de la tabla. **No hace falta minimizar** nada.

### Ejemplo guiado: función de 3 variables con un mux de 8 canales

Quiero **F(A,B,C) = Σm(3,5,6,7)** (la alarma de tres sensores de la semana 2). Uso un 74LS151.

| Fila | A | B | C | F | Entrada del mux |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 | I₀ = 0 |
| 1 | 0 | 0 | 1 | 0 | I₁ = 0 |
| 2 | 0 | 1 | 0 | 0 | I₂ = 0 |
| 3 | 0 | 1 | 1 | **1** | I₃ = 1 |
| 4 | 1 | 0 | 0 | 0 | I₄ = 0 |
| 5 | 1 | 0 | 1 | **1** | I₅ = 1 |
| 6 | 1 | 1 | 0 | **1** | I₆ = 1 |
| 7 | 1 | 1 | 1 | **1** | I₇ = 1 |

Conexiones: A → S₂, B → S₁, C → S₀. Las entradas **I₃, I₅, I₆ e I₇ a +5 V** (1 lógico) y **I₀, I₁, I₂ e I₄ a tierra** (0 lógico). La salida Y es F.

### Truco: usar un mux más chico

Puedo ahorrar un nivel de selección usando **la última variable como dato**. Con un 4:1 y las selecciones A y B, miro para cada par de filas qué hace F respecto a C:

| A | B | Filas | F en función de C | Entrada del mux |
|:-:|:-:|:-:|:--|:-:|
| 0 | 0 | m0, m1 | F = 0 | I₀ = 0 |
| 0 | 1 | m2, m3 | F = C | I₁ = C |
| 1 | 0 | m4, m5 | F = C | I₂ = C |
| 1 | 1 | m6, m7 | F = 1 | I₃ = 1 |

Quedó con la mitad de un 74LS153, y las entradas ya no son solo 0 y 1: algunas son la variable C o su negada.

> **Ejemplo resuelto: la paridad.** F = Σm(1,2,4,7) es A ⊕ B ⊕ C. Con A y B en las selecciones: AB = 00 → F = C; AB = 01 → F = C′; AB = 10 → F = C′; AB = 11 → F = C. Entradas: I₀ = C, I₁ = C′, I₂ = C′, I₃ = C. Necesito un inversor para C′.

## 9. Comparación: compuertas contra multiplexor contra decodificador

Para la misma función F = Σm(3,5,6,7):

| Solución | Qué necesito | Circuitos integrados |
|:--|:--|:-:|
| **Compuertas** (F = AB + AC + BC) | 3 AND de 2 entradas y una OR de 3 (dos OR de 2) | 2 (74LS08 y 74LS32) |
| **Decodificador** | 74LS138 y una NAND de 4 entradas | 2 (74LS138 y 74LS20) |
| **Mux 8:1** | Un 74LS151, entradas a 0 o 1 | 1 |
| **Mux 4:1** | Media 74LS153, con C como dato | 1 (a medias) |

> [!TIP]
> **Mi conclusión.** Con compuertas hace falta simplificar para ahorrar; con el mux no. El mux es más rápido de diseñar y cambiar la función es solo recablear 0 y 1. Pero usa un chip grande para algo que a veces cabe en dos compuertas. Si la función es simple, conviene la minimización; si la función es complicada o cambia mucho, conviene el mux.

## 10. Lo que me puede confundir

> [!WARNING]
> - **El demux casi nunca tiene chip propio.** Son duales como idea, pero en la práctica el demux se consigue con un decodificador, usando la habilitación como entrada de datos.
> - **Activo en bajo.** Los 74LS138, 74LS139, 74LS154 y 74LS148 tienen salidas activas en bajo. Un 0 significa "seleccionado".
> - **El orden de las selecciones.** El 74LS151 rotula sus selecciones A, B y C, y la más significativa es C. No confundirlas con las variables de mi función: si conecto el orden al revés, la tabla sale permutada.
> - **Las X del display.** Se aprovechan al minimizar, pero un dígito mayor a 9 en la entrada puede mostrar basura. Hay que asegurarse de que nunca llegue.

## 11. Ejercicios de práctica con respuesta

<details><summary><b>a)</b> ¿Cuántas líneas de selección necesita un mux de 16 entradas?</summary>

4, porque 2⁴ = 16.
</details>

<details><summary><b>b)</b> Un mux 4:1 tiene I₀ = 1, I₁ = 0, I₂ = 1, I₃ = 1. ¿Qué sale con S₁S₀ = 10?</summary>

Sale I₂, es decir **1**.
</details>

<details><summary><b>c)</b> ¿Qué salidas se activan en un decodificador 3:8 con entrada 101?</summary>

Solo la salida **Y₅** (activa en alto), o con salidas activas en bajo, Ȳ₅ vale 0 y las demás 1.
</details>

<details><summary><b>d)</b> Con un 74LS151, ¿a qué conecto las entradas para F = Σm(0,7)?</summary>

I₀ e I₇ a +5 V (1) y las otras seis a tierra (0). Selecciones: A a S₂, B a S₁ y C a S₀.
</details>

<details><summary><b>e)</b> ¿Qué segmentos se encienden para mostrar el 4?</summary>

**b, c, f y g** (en la tabla: 0110011).
</details>

<details><summary><b>f)</b> ¿Cuántos 74LS138 necesito para un decodificador de 5 a 32?</summary>

4 chips 74LS138 (4 × 8 = 32 salidas) y un decodificador 2:4 (media 74LS139) que, con los dos bits altos, habilita uno solo de los cuatro.
</details>

## 12. Preguntas clave para entender el tema

<details><summary><b>¿Por qué un sistema digital necesita multiplexores?</b></summary>

Porque hay muchas fuentes de datos y pocas líneas compartidas. El mux elige cuál fuente usa la línea en cada momento, sin tener que cablear todas contra todas.
</details>

<details><summary><b>¿En qué se parecen y en qué se diferencian un mux y un demux?</b></summary>

Son duales: el mux junta varias entradas en una salida y el demux reparte una entrada en varias salidas. Los dos usan líneas de selección para decidir el camino.
</details>

<details><summary><b>¿Qué significa que un decodificador entrega minitérminos?</b></summary>

Que cada salida vale 1 solo para una combinación de entrada. Por eso se pueden sumar las salidas necesarias para armar cualquier función.
</details>

<details><summary><b>¿Por qué un codificador simple falla y qué lo arregla?</b></summary>

Falla si hay dos entradas activas o ninguna. Lo arregla el codificador de prioridad, que da preferencia a la entrada más alta y trae una salida que indica si hay alguna entrada válida.
</details>

<details><summary><b>¿Por qué el display de siete segmentos se simplifica tanto?</b></summary>

Porque las combinaciones 1010 a 1111 nunca ocurren y se toman como indiferentes, lo que permite hacer grupos más grandes en el mapa.
</details>

<details><summary><b>¿Por qué un mux implementa cualquier función sin minimizar?</b></summary>

Porque funciona como una tabla de verdad: las variables eligen la fila y las entradas de datos guardan el valor de salida de cada fila.
</details>

<details><summary><b>¿Cuándo prefiero el mux y cuándo las compuertas?</b></summary>

Mux cuando quiero diseñar rápido o cuando la función puede cambiar. Compuertas, con la función minimizada, cuando la función es simple y quiero ahorrar circuitos integrados.
</details>

## 13. Resumen en una tabla

| Bloque | Entradas | Salidas | Qué hace | Circuitos |
|:--|:-:|:-:|:--|:--|
| **Multiplexor** | 2ⁿ datos + n selección | 1 | Elige una entrada | 74LS151, 74LS153, 74LS157 |
| **Demultiplexor** | 1 dato + n selección | 2ⁿ | Reparte el dato a una salida | 74LS138, 74LS139 |
| **Decodificador** | n | 2ⁿ | Activa la salida del número dado | 74LS138, 74LS139, 74LS154 |
| **Codificador** | 2ⁿ | n | Entrega en binario la entrada activa | 74LS148 |
| **BCD a 7 segmentos** | 4 | 7 | Enciende el dígito en un display | 74LS47, 74LS48 |

---

<p align="center"><a href="README.md"><img src="assets/tab-README-off.svg" alt="Inicio" height="40"></a> <a href="semana-1.md"><img src="assets/tab-semana-1-off.svg" alt="Semana 1" height="40"></a> <a href="semana-2.md"><img src="assets/tab-semana-2-off.svg" alt="Semana 2" height="40"></a> <a href="semana-3.md"><img src="assets/tab-semana-3-off.svg" alt="Semana 3" height="40"></a> <a href="semana-4.md"><img src="assets/tab-semana-4-off.svg" alt="Semana 4" height="40"></a> <a href="semana-5.md"><img src="assets/tab-semana-5-on.svg" alt="Semana 5" height="40"></a> <a href="glosario.md"><img src="assets/tab-glosario-off.svg" alt="Glosario" height="40"></a> <a href="fuentes.md"><img src="assets/tab-fuentes-off.svg" alt="Fuentes" height="40"></a></p>

<p align="center"><sub>Diseño de Circuitos · Erick Andrade Montero · Universidad Nacional de Loja</sub></p>
