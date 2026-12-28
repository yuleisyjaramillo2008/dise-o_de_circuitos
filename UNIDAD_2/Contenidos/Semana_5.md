<a name="inicio"></a>

<div align="right">
  <a href="#final">
    <img src="https://img.shields.io/badge/⬇️_IR_AL_FINAL-FF9800?style=for-the-badge" alt="Ir al final">
  </a>
</div>

<div align="center">
  <h1>⚡ SELECCIÓN Y CODIFICACIÓN DE DATOS ⚡</h1>
  <p><i>Unidad 1 • Semana 5 • Diseño de Circuitos Digitales</i></p>
</div>

---
## 🧭 INTRODUCCIÓN

| Pareja | Bloque | Qué hace | Ejemplo cotidiano |
| :--- | :--- | :--- | :--- |
| Convertir representaciones | **Decodificador** | Número binario → una sola línea activa | Se marca el 14 en un casillero y se abre solo la puerta 14 |
| Convertir representaciones | **Codificador** | Una línea activa → número binario | Se pulsa un botón de la máquina expendedora y el sistema anota el número del producto |
| Encaminar datos | **MUX** | Varias entradas → una salida | El selector de entrada de un amplificador: llegan varias fuentes de audio y solo una suena |
| Encaminar datos | **DEMUX** | Una entrada → varias salidas | Una manguera con llaves de paso que riega una sola maceta a la vez |

---

## 🔀 Multiplexor (MUX)
<div align="center">
  <img src="../Imagenes/multiplexor_real.jpg" alt="Circuito integrado Multiplexor real" width="450">
  <p><em>Figura 1: Multiplexor real.</em></p>
</div>

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  Un multiplexor o selector de datos es aquel que tiene <strong>varias entradas</strong> pero solo <strong>una salida</strong>, es decir, solo deja pasar una de las entradas mediante una selección o control generado por bits (líneas de selección).
</div>

---

### 🧩 Partes de un MUX

| 🏷️ Parte | 📖 Explicación | 💡 Ejemplo explicativo |
| :--- | :--- | :--- |
| <span style="color: #0066cc;"><strong>📥 2<sup>n</sup> entradas de datos</strong></span> | Los datos de entrada solo pueden ser potencias de 2 | <code>2<sup>3</sup> = 8</code> (I<sub>0</sub>, I<sub>1</sub>, I<sub>2</sub>, I<sub>3</sub>, I<sub>4</sub>, I<sub>5</sub>, I<sub>6</sub>, I<sub>7</sub>) |
| <span style="color: #6f42c1;"><strong>🎛️ n líneas de selección</strong></span> | De la fórmula 2<sup>n</sup> que es igual a las entradas, <em>n</em> es la cantidad de bits que controlan la selección | <code>8 = 2<sup>3</sup></code> por lo tanto <code>n = 3</code>, es decir, habrá tres líneas de selección (3 bits) |
| <span style="color: #198754;"><strong>📤 1 salida (Y)</strong></span> | En todo MUX siempre habrá una sola salida | Salida <strong>Y</strong> |
| <span style="color: #d97706;"><strong>🔌 OPCIONAL:</strong></span> <strong>Entrada de habilitación</strong> | Es una entrada adicional que apaga o enciende el circuito | <ul><li><span style="color: #198754;"><strong>Si E=1</strong></span> el MUX funciona de manera normal.</li><li><span style="color: #dc3545;"><strong>Si E=0</strong></span> sin importar las entradas o las líneas de selección la salida (Y) es igual a 0.</li></ul> |

---

***EJEMPLOS:***
<br>
**MUX 2:1:** Tiene 2 entradas, por lo tanto tiene una línea de control. <br>

| S | Y |
| :--- | :--- |
| 0 | I0 |
| 1 | I1 |

<div align="center">
<pre><code>Y = S' · I<sub>0</sub> + S · I<sub>1</sub></code></pre>
</div>

---

**MUX 4:1:**
Tiene 4 entradas, es decir, 2² por lo tanto n=2 y habrá 2 líneas de selección. 
| S1 | S0 | Y |
| :--- | :--- | :--- |
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

<br>

<div align="center">
<pre><code>Y = S<sub>1</sub>' · S<sub>0</sub>' · I<sub>0</sub> + S<sub>1</sub>' · S<sub>0</sub> · I<sub>1</sub> + S<sub>1</sub> · S<sub>0</sub>' · I<sub>2</sub> + S<sub>1</sub> · S<sub>0</sub> · I<sub>3</sub></code></pre>
</div>

---

### 🧮 Ecuación Booleana

Para seleccionar una entrada y bloquear las demás se usan las compuertas lógicas **AND** y **OR**. Tomando el ejemplo anterior:

<div align="center">
<pre><code>Y = S<sub>1</sub>' · S<sub>0</sub>' · I<sub>0</sub> + S<sub>1</sub>' · S<sub>0</sub> · I<sub>1</sub> + S<sub>1</sub> · S<sub>0</sub>' · I<sub>2</sub> + S<sub>1</sub> · S<sub>0</sub> · I<sub>3</sub></code></pre>
</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889;">⚙️ ¿Cómo funciona la selección?</strong>
  <ul>
    <li><strong>Minitérminos en S:</strong> Esta ecuación representa un minitérmino en <code>S</code> (donde <code>S = 1</code> y <code>S' = 0</code>), y cada combinación de <code>S</code> representa un número binario (<code>00</code>, <code>01</code>, <code>10</code> y <code>11</code>).</li>
    <li><strong>Condición de paso (AND):</strong> Solo deja pasar la entrada cuando la multiplicación (<strong>AND</strong>) entre las líneas de selección es <code>1</code>, ya que así no afecta al valor de la entrada.</li>
    <li><strong>Dependencia de la salida:</strong> Estas combinaciones de <code>S</code> se multiplican (<strong>AND</strong>) con una entrada (<code>I</code>) porque, siempre y cuando las líneas de selección sean iguales a <code>1</code>, el resultado dependerá o será igual a la entrada (<code>I</code>).</li>
  </ul>
</div>

#### 📊 Comportamiento de la compuerta AND como llave de paso

<div align="center">

| Selección (`S₁ · S₀`) | Entrada (`I`) | Salida (`Y`) | Estado |
| :---: | :---: | :---: | :--- |
| `0` | `0` | `0` | 🔴 Bloqueado (apagado) |
| `0` | `1` | `0` | 🔴 Bloqueado (apagado) |
| `1` | `0` | `0` | 🟢 Pasa el dato `I` (`0`) |
| `1` | `1` | `1` | 🟢 Pasa el dato `I` (`1`) |

</div>

---

### Formación de los circuitos 
Siguiendo el ejemplo de del MUX 4:1 se necesitara: <br>
* 2 NOT (para S₀` y S₁`´).
* 4 AND  de tres entradas.
* 1 OR de 4 entradas. <br>
***🔢 Integrados de la familia 74LS*** <br>

| Integrado | Qué contiene |
| :--- | :--- |
| 74LS157 | 4 multiplexores 2:1 |
| 74LS153 | 2 multiplexores 4:1 |
| 74LS151 | 1 multiplexor 8:1 |
| 74LS150 | 1 multiplexor 16:1 |
<br>

<div align="center">
  <img src="../Imagenes/MUX_4Entradas.png" alt="Circuito lógico de un Multiplexor de 4 entradas" width="600">
  <p><em>Figura 2: Implementación de un Multiplexor 4:1 con compuertas lógicas (NOT, AND y OR).</em></p>
</div>

En este circuito mediante las líneas de selección se eligió la entrada (01 = 2) que estará en la salida. Y como se puede ver I1 (la segunda entrada) es igual a 1 y Y = 1.  <br>

---

### Expanción 
Un MUX más grande se arma con MUX más chicos. Un MUX 8:1 son dos MUX de 4:1 que comparten S1 y S0 más un MUX 2:1 controlado por S2 que elige cuál de los dos resultados pasa. 

<div align="center">
  <img src="../Imagenes/Expansion_8entradas.jpg" alt="Expansión de Multiplexor a 8 entradas" width="550">
  <p><em>Figura 3: Expansión de un Multiplexor a 8 entradas (MUX 8:1).</em></p>
</div>

<br>

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de Multiplexores (MUX)</sub>
</div>

<br>
<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Una planta industrial requiere supervisar <strong>8 sensores digitales</strong> (<code>I<sub>0</sub></code> a <code>I<sub>7</sub></code>) enviando su señal a una única línea de monitoreo (<code>Y</code>), controlada por un selector binario y un interruptor maestro de mantenimiento (<code>E</code>). Si los sensores registran <code>I<sub>0</sub>=0, I<sub>1</sub>=1, I<sub>2</sub>=0, I<sub>3</sub>=1, I<sub>4</sub>=1, I<sub>5</sub>=0, I<sub>6</sub>=1, I<sub>7</sub>=0</code>, <strong>¿qué arquitectura de multiplexor (dimensionamiento, ecuación, compuertas, integrado comercial y expansión) se requiere, y cuál será el valor en la salida <code>Y</code> cuando <code>S<sub>2</sub>S<sub>1</sub>S<sub>0</sub> = 110</code> con <code>E = 1</code> y luego al cambiar a <code>E = 0</code>?</strong>
</div>

<div align="center">

| Parámetro | Valor / Dato |
| :--- | :--- |
| **Tipo de circuito** | MUX 8:1 con Enable |
| **Entradas de datos (2<sup>n</sup>)** | <code>2<sup>3</sup> = 8</code> (<code>I<sub>0</sub></code> a <code>I<sub>7</sub></code>) |
| **Líneas de selección (<em>n</em>)** | <code>n = 3</code> (<code>S<sub>2</sub></code>, <code>S<sub>1</sub></code>, <code>S<sub>0</sub></code>) |
| **Habilitación / Salida** | <code>E</code> (1 bit) / <code>Y</code> (1 salida) |
| **Compuertas discretas** | 3 NOT + 8 AND (4 ent.) + 1 OR (8 ent.) + 1 AND (2 ent.) = **13 compuertas** |
| **Integrado 74LS** | **74LS151** (1 MUX 8:1) |
| **Expansión** | 2 MUX 4:1 (**74LS153**) en <code>S<sub>1</sub>, S<sub>0</sub></code> + 1 MUX 2:1 (**74LS157**) en <code>S<sub>2</sub></code> |

</div>

<br>



<div align="center">
<pre><code>Y = E · ( S<sub>2</sub>'·S<sub>1</sub>'·S<sub>0</sub>'·I<sub>0</sub> + S<sub>2</sub>'·S<sub>1</sub>'·S<sub>0</sub>·I<sub>1</sub> + S<sub>2</sub>'·S<sub>1</sub>·S<sub>0</sub>'·I<sub>2</sub> + S<sub>2</sub>'·S<sub>1</sub>·S<sub>0</sub>·I<sub>3</sub> +
          S<sub>2</sub>·S<sub>1</sub>'·S<sub>0</sub>'·I<sub>4</sub> + S<sub>2</sub>·S<sub>1</sub>'·S<sub>0</sub>·I<sub>5</sub> + S<sub>2</sub>·S<sub>1</sub>·S<sub>0</sub>'·I<sub>6</sub> + S<sub>2</sub>·S<sub>1</sub>·S<sub>0</sub>·I<sub>7</sub> )</code></pre>
</div>

<br>

<div align="center">
  <img src="../Imagenes/MUX_8Entradas_Circuito.png" alt="Circuito lógico de un Multiplexor 8:1 con Enable" width="650">
  <p><em>Figura 4: Simulación en Logisim del Multiplexor 8:1 con entrada de habilitación (E).</em></p>
</div>

<div align="center">

| `E` | `S2 S1 S0` | Minitérmino activo (`= 1`) | Canal | Dato (`I`) | Salida (`Y`) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `1` | `000` | `S2' · S1' · S0'` | `I0` | `0` | `0` |
| `1` | `001` | `S2' · S1' · S0` | `I1` | `1` | `1` |
| `1` | `010` | `S2' · S1 · S0'` | `I2` | `0` | `0` |
| `1` | `011` | `S2' · S1 · S0` | `I3` | `1` | `1` |
| `1` | `100` | `S2 · S1' · S0'` | `I4` | `1` | `1` |
| `1` | `101` | `S2 · S1' · S0` | `I5` | `0` | `0` |
| **`1`** | **`110`** | **`S2 · S1 · S0'`** | **`I6`** | **`1`** | **`1`** |
| `1` | `111` | `S2 · S1 · S0` | `I7` | `0` | `0` |
| **`0`** | **`XXX`** | `0` | — | `X` | **`0`** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Con <code>E = 1</code> y <code>S<sub>2</sub>S<sub>1</sub>S<sub>0</sub> = 110</code>, se selecciona <code>I<sub>6</sub></code> y la salida es <strong><code>Y = 1</code></strong>; al pasar a <code>E = 0</code>, la salida es <strong><code>Y = 0</code></strong>.
</div>


<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

<br>

---


## 🔀 Demultiplexor (DEMUX)

<div align="center">
  <img src="../Imagenes/DEMUX_REAL.jpg" alt="Circuito integrado Demultiplexor real" width="450">
  <p><em>Figura 5: Demultiplexor real.</em></p>
</div>

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  
Un demultiplexor hace lo contrario del MUX: toma una sola entrada de datos (D) y la envía a una de varias salidas (la que indica la salida de selección), esta salida toma el valor lógico de la entrada y las demás quedan en 0. 

---

### 🧩 Partes de un DEMUX

| 🏷️ Parte | 📖 Explicación | 💡 Ejemplo explicativo |
| :--- | :--- | :--- |
| <span style="color: #198754;"><strong>📥 1 entrada de datos (D)</strong></span> | En todo DEMUX siempre habrá una sola entrada de datos, que es la señal que se quiere repartir | Entrada <strong>D</strong> |
| <span style="color: #6f42c1;"><strong>🎛️ n líneas de selección</strong></span> | Son los bits que indican por cuál salida debe salir el dato. Si hay 2<sup>n</sup> salidas, <em>n</em> es la cantidad de bits de selección | <code>8 = 2<sup>3</sup></code> por lo tanto <code>n = 3</code>, es decir, habrá tres líneas de selección (3 bits) |
| <span style="color: #0066cc;"><strong>📤 2<sup>n</sup> salidas</strong></span> | La cantidad de salidas es una potencia de 2. Solo una toma el valor de D y las demás quedan en 0 | <code>2<sup>3</sup> = 8</code> (Y<sub>0</sub>, Y<sub>1</sub>, Y<sub>2</sub>, Y<sub>3</sub>, Y<sub>4</sub>, Y<sub>5</sub>, Y<sub>6</sub>, Y<sub>7</sub>) |
| <span style="color: #d97706;"><strong>🔌 OPCIONAL:</strong></span> <strong>Entrada de habilitación</strong> | Es una entrada adicional que apaga o enciende el circuito | <ul><li><span style="color: #198754;"><strong>Si E=1</strong></span> el DEMUX funciona de manera normal.</li><li><span style="color: #dc3545;"><strong>Si E=0</strong></span> sin importar D ni las líneas de selección, todas las salidas (Y) valen 0.</li></ul> |

<br>

---

***Ejemplo*** <br>
**DEMUX 1:4** <br>
| S1 | S0 | Y0 | Y1 | Y2 | Y3 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | D | 0 | 0 | 0 |
| 0 | 1 | 0 | D | 0 | 0 |
| 1 | 0 | 0 | 0 | D | 0 |
| 1 | 1 | 0 | 0 | 0 | D |

<br>

<div align="center">
<pre><code>Y<sub>0</sub> = D · S<sub>1</sub>' · S<sub>0</sub>'      Y<sub>1</sub> = D · S<sub>1</sub>' · S<sub>0</sub>      Y<sub>2</sub> = D · S<sub>1</sub> · S<sub>0</sub>'      Y<sub>3</sub> = D · S<sub>1</sub> · S<sub>0</sub></code></pre>
</div>

<br>

---

### 🧮 Ecuación Booleana

Para enviar el dato a una sola salida y dejar las demás en 0 también se usan compuertas **AND**, pero aquí **no lleva OR**, porque cada salida es independiente. Tomando el ejemplo anterior (DEMUX 1:4):

<div align="center">
<pre><code>Y<sub>0</sub> = D · S<sub>1</sub>' · S<sub>0</sub>'
Y<sub>1</sub> = D · S<sub>1</sub>' · S<sub>0</sub>
Y<sub>2</sub> = D · S<sub>1</sub> · S<sub>0</sub>'
Y<sub>3</sub> = D · S<sub>1</sub> · S<sub>0</sub></code></pre>
</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889;">⚙️ ¿Cómo funciona la selección?</strong>
  <ul>
    <li><strong>Minitérminos en S:</strong> Cada ecuación contiene un minitérmino en <code>S</code> (donde <code>S = 1</code> y <code>S' = 0</code>), y cada combinación de <code>S</code> representa un número binario (<code>00</code>, <code>01</code>, <code>10</code> y <code>11</code>) que corresponde a una salida (<code>Y0</code>, <code>Y1</code>, <code>Y2</code> y <code>Y3</code>).</li>
    <li><strong>Condición de paso (AND):</strong> El dato <code>D</code> solo llega a la salida cuando el minitérmino de <code>S</code> vale <code>1</code>, ya que así la multiplicación (<strong>AND</strong>) no cambia el valor de <code>D</code>.</li>
    <li><strong>Salidas bloqueadas:</strong> En las demás salidas el minitérmino de <code>S</code> vale <code>0</code>, y como cualquier cosa multiplicada por <code>0</code> da <code>0</code>, esas salidas quedan apagadas sin importar el valor de <code>D</code>.</li>
  </ul>
</div>

#### 📊 Comportamiento de la compuerta AND como llave de paso

<div align="center">

| Minitérmino de S (`1` = seleccionado) | Dato (`D`) | Salida (`Y`) | Estado |
| :---: | :---: | :---: | :--- |
| `0` | `0` | `0` | 🔴 Bloqueado (apagado) |
| `0` | `1` | `0` | 🔴 Bloqueado (apagado) |
| `1` | `0` | `0` | 🟢 Pasa el dato `D` (`0`) |
| `1` | `1` | `1` | 🟢 Pasa el dato `D` (`1`) |

</div>

#### 🧪 Ejemplo numérico

Con `D = 1` y `S₁ S₀ = 10` (que es 2 en decimal):

| Salida | Cálculo | Resultado |
| :---: | :--- | :---: |
| `Y0` | `1 · 1 · 0 = 0` | `0` |
| `Y1` | `1 · 1 · 1 · ... ` | `0` |
| `Y2` | `1 · 1 · 1 = 1` | `1` ✅ |
| `Y3` | `1 · 1 · 0 = 0` | `0` |

El dato `D` sale únicamente por **Y2**. Si `D = 0`, todas las salidas valen `0`.

---

### 🔧 Formación del circuito

Siguiendo el ejemplo del DEMUX 1:4 se necesitará:

* 2 NOT (para S₁' y S₀').
* 4 AND de tres entradas (una por cada salida).

Total: **6 compuertas**. <br>

***🔢 Integrados de la familia 74LS*** <br>
| Integrado | Qué contiene |
| :--- | :--- |
| 74LS139 | 2 demultiplexores 1:4  |
| 74LS155 | 2 demultiplexores 1:4 |
| 74LS138 | 1 demultiplexor 1:8 |
| 74LS154 | 1 demultiplexor 1:16 |

<br>

<div align="center">
  <img src="../Imagenes/DEMUX_4Salidas.png" alt="Circuito lógico de un Demultiplexor de 4 salidas" width="600">
  <p><em>Figura 6: Implementación de un Demultiplexor 1:4 con compuertas lógicas (NOT y AND).</em></p>
</div>

---

### 🔧 Expansión

Un DEMUX más grande se arma con DEMUX más chicos. Un **DEMUX 1:16** es un **DEMUX 1:2** controlado por **S3**, que decide cuál de los dos DEMUX 1:8 recibe el dato **D**, más dos **DEMUX 1:8** que comparten **S2, S1 y S0**.

<div align="center">
  <img src="../Imagenes/demux_4.webp" alt="Demultiplexor de 4 salidas" width="550">
  <p><em>Figura 7: Demultiplexor 1:4.</em></p>
</div>

> **Nota sobre la figura:** en la imagen original las líneas de selección están rotuladas S1, S2, S3 y S1. En este cuaderno se leen así: **S3** controla el DEMUX 1x2, y **S2, S1 y S0** se comparten con los dos DEMUX 1:8. La entrada **I** de la figura es la entrada **D**.

| S3 | S2 S1 S0 | DEMUX 1:8 que recibe D | Salida que toma el valor de D |
| :---: | :---: | :---: | :---: |
| 0 | 000 a 111 | Inferior | Y0 a Y7 |
| 1 | 000 a 111 | Superior | Y8 a Y15 |

El DEMUX 1:8 que **no** es elegido recibe 0, así que todas sus salidas quedan en 0.

**Ejemplo:** con S3 S2 S1 S0 = 1010 (que es 10 en decimal), el dato sale por **Y10**.

<br>

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de Demultiplexores (DEMUX)</sub>
</div>

<br>

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un sistema de distribución automatizado recibe una señal única de control (<code>D</code>) desde un microcontrolador y debe enrutarla hacia <strong>8 actuadores independientes</strong> (<code>Y<sub>0</sub></code> a <code>Y<sub>7</sub></code>), gobernados por un selector binario de 3 bits y un botón maestro de seguridad (<code>E</code>). Si se envía el dato <code>D = 1</code> con el interruptor maestro activo (<code>E = 1</code>), <strong>¿qué arquitectura de demultiplexor (dimensionamiento, ecuaciones booleanas, compuertas, integrado comercial y expansión) se requiere, y cuál será el estado en las 8 salidas cuando <code>S<sub>2</sub>S<sub>1</sub>S<sub>0</sub> = 101</code> y luego al desactivar <code>E = 0</code>?</strong>
</div>

| Parámetro | Valor / Dato |
| :--- | :--- |
| **Tipo de circuito** | DEMUX 1:8 con Enable |
| **Entrada de datos** | `D` (1 línea única de información) |
| **Líneas de selección (<em>n</em>)** | <code>n = 3</code> (<code>S<sub>2</sub></code>, <code>S<sub>1</sub></code>, <code>S<sub>0</sub></code>) |
| **Salidas de datos (2<sup>n</sup>)** | <code>2<sup>3</sup> = 8</code> (<code>Y<sub>0</sub></code> a <code>Y<sub>7</sub></code>) |
| **Habilitación** | `E` (1 bit de control maestro) |
| **Compuertas discretas** | 3 NOT + 8 AND (5 ent.: `D`, `E`, `S2`, `S1`, `S0`) = **11 compuertas** *(sin OR)* |
| **Integrado 74LS** | **74LS138** (Decodificador/DEMUX 1:8 usando Enable como entrada de datos) |
| **Expansión** | 1 DEMUX 1:2 en `S2` + 2 DEMUX 1:4 (**74LS139**) compartiendo `S1, S0` |

<br>

<div align="center">
<pre><code>Y<sub>0</sub> = E · D · S<sub>2</sub>' · S<sub>1</sub>' · S<sub>0</sub>'       Y<sub>4</sub> = E · D · S<sub>2</sub> · S<sub>1</sub>' · S<sub>0</sub>'
Y<sub>1</sub> = E · D · S<sub>2</sub>' · S<sub>1</sub>' · S<sub>0</sub>        Y<sub>5</sub> = E · D · S<sub>2</sub> · S<sub>1</sub>' · S<sub>0</sub>
Y<sub>2</sub> = E · D · S<sub>2</sub>' · S<sub>1</sub> · S<sub>0</sub>'        Y<sub>6</sub> = E · D · S<sub>2</sub> · S<sub>1</sub> · S<sub>0</sub>'
Y<sub>3</sub> = E · D · S<sub>2</sub>' · S<sub>1</sub> · S<sub>0</sub>         Y<sub>7</sub> = E · D · S<sub>2</sub> · S<sub>1</sub> · S<sub>0</sub></code></pre>
</div>

<br>

<div align="center">
  <img src="../Imagenes/DEMUX_8Salidas_Compuertas.png" alt="Circuito lógico de un Demultiplexor 1:8 con Enable" width="650">
  <p><em>Figura 8: Simulación en Logisim del Demultiplexor 1:8 con entrada de habilitación (E).</em></p>
</div>

<div align="center">

| `E` | `D` | `S2 S1 S0` | Canal activo | `Y0` | `Y1` | `Y2` | `Y3` | `Y4` | `Y5` | `Y6` | `Y7` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1` | `1` | `000` | `Y0` | `1` | `0` | `0` | `0` | `0` | `0` | `0` | `0` |
| `1` | `1` | `001` | `Y1` | `0` | `1` | `0` | `0` | `0` | `0` | `0` | `0` |
| `1` | `1` | `010` | `Y2` | `0` | `0` | `1` | `0` | `0` | `0` | `0` | `0` |
| `1` | `1` | `011` | `Y3` | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `0` |
| `1` | `1` | `100` | `Y4` | `0` | `0` | `0` | `0` | `1` | `0` | `0` | `0` |
| **`1`** | **`1`** | **`101`** | **`Y5`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`1`** | **`0`** | **`0`** |
| `1` | `1` | `110` | `Y6` | `0` | `0` | `0` | `0` | `0` | `0` | `1` | `0` |
| `1` | `1` | `111` | `Y7` | `0` | `0` | `0` | `0` | `0` | `0` | `0` | `1` |
| **`0`** | **`X`** | **`XXX`** | *Ninguno* | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Con <code>E = 1</code>, <code>D = 1</code> y <code>S<sub>2</sub>S<sub>1</sub>S<sub>0</sub> = 101</code>, el dato se enruta únicamente hacia la salida <strong><code>Y<sub>5</sub> = 1</code></strong> mientras las demás quedan en <code>0</code>; al desactivar <code>E = 0</code>, <strong>todas las salidas (<code>Y<sub>0</sub></code> a <code>Y<sub>7</sub></code>) pasan a <code>0</code></strong>.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

<br>

## 🔓 Decodificador (Decoder)

<div align="center">
  <img src="../Imagenes/decodificador_real.jpg" alt="Circuito integrado Decodificador real" width="450">
  <p><em>Figura 9: Decodificador real (familia 74LS).</em></p>
</div>

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  Un decodificador es un circuito combinacional que funciona como un traductor de binario a señales individuales: recibe un <strong>código binario corto de <em>n</em> bits</strong> en sus entradas y activa <strong>una única línea específica</strong> entre <strong>2<sup>n</sup> salidas posibles</strong>, manteniendo todas las demás apagadas. A diferencia del DEMUX, no tiene un cable de datos que repartir; su único trabajo es leer la combinación binaria y encender el canal exacto que le corresponde.
</div>

---

### 🧩 Partes de un Decodificador

| 🏷️ Parte | 📖 Explicación | 💡 Ejemplo explicativo |
| :--- | :--- | :--- |
| <span style="color: #6f42c1;"><strong>🎛️ n entradas de código</strong></span> | Son los pines por donde entra el número binario que indica qué salida encender | <code>n = 3</code> líneas de entrada (<code>A<sub>2</sub></code>, <code>A<sub>1</sub></code>, <code>A<sub>0</sub></code>) |
| <span style="color: #198754;"><strong>📤 2<sup>n</sup> salidas individuales</strong></span> | Cada combinación binaria en la entrada enciende una única salida distinta | <code>2<sup>3</sup> = 8</code> salidas (<code>Y<sub>0</sub></code> a <code>Y<sub>7</sub></code>) |
| <span style="color: #d97706;"><strong>🔌 OPCIONAL:</strong></span> <strong>Habilitación (Enable)</strong> | Pin maestro que enciende o apaga todo el circuito. *(Si se usa como entrada de datos, el decodificador funciona igual que un DEMUX)* | <ul><li><span style="color: #198754;"><strong>Si E=1</strong></span> decodifica normalmente el código de entrada.</li><li><span style="color: #dc3545;"><strong>Si E=0</strong></span> todas las salidas permanecen apagadas sin importar el código.</li></ul> |

---

***EJEMPLOS:***
<br>
**Decodificador 2:4 (2 a 4):** Tiene 2 entradas binarias ($n = 2$), por lo tanto activa 1 de $2^2 = 4$ salidas posibles.<br>

| A1 | A0 | Y0 | Y1 | Y2 | Y3 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | **1** | 0 | 0 | 0 |
| 0 | 1 | 0 | **1** | 0 | 0 |
| 1 | 0 | 0 | 0 | **1** | 0 |
| 1 | 1 | 0 | 0 | 0 | **1** |

<br>

<div align="center">
<pre><code>Y<sub>0</sub> = A<sub>1</sub>' · A<sub>0</sub>'       Y<sub>1</sub> = A<sub>1</sub>' · A<sub>0</sub>       Y<sub>2</sub> = A<sub>1</sub> · A<sub>0</sub>'       Y<sub>3</sub> = A<sub>1</sub> · A<sub>0</sub></code></pre>
</div>

---

### 🧮 Ecuaciones Booleanas y Lógica Interna

Para que cada salida reconozca únicamente su número binario correspondiente, se usan **compuertas NOT** (para invertir los ceros) y **compuertas AND** (una por cada salida).

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889;">⚙️ ¿Cómo funciona la decodificación?</strong>
  <ul>
    <li><strong>Un minitérmino por salida:</strong> Cada salida tiene su propia compuerta AND conectada a una combinación única de entradas directas y negadas.</li>
    <li><strong>Exclusividad:</strong> Como solo una combinación binaria puede existir en las entradas al mismo tiempo, únicamente una compuerta AND cumple con tener todas sus entradas en <code>1</code>.</li>
    <li><strong>Salidas activas en bajo (Active-Low):</strong> En los chips comerciales 74LS se usan compuertas <strong>NAND</strong> en lugar de AND; por eso, la salida seleccionada marca <code>0</code> mientras las demás se quedan en <code>1</code>.</li>
  </ul>
</div>

#### 📊 Tipos especiales: Decodificador BCD a 7 Segmentos

Además de encender una sola línea, existen decodificadores diseñados para pantallas numéricas. Reciben un **código BCD** de 4 bits (dígitos del `0` al `9`) y encienden **varios segmentos a la vez** (`a, b, c, d, e, f, g`) para dibujar el número en un display.

<div align="center">

| Dígito Decimal | Código BCD (`D C B A`) | Segmentos encendidos | Visualización |
| :---: | :---: | :---: | :--- |
| **`0`** | `0000` | `a, b, c, d, e, f` | Forma el número **0** |
| **`1`** | `0001` | `b, c` | Forma el número **1** |
| **`5`** | `0101` | `a, f, g, c, d` | Forma el número **5** |
| **`8`** | `1000` | `a, b, c, d, e, f, g` | Forma el número **8** |

</div>

---

### Formación de los circuitos
Siguiendo el ejemplo del Decodificador 2:4 (sin Enable) se necesitará:<br>
- 2 NOT (para `A0'` y `A1'`).
- 4 AND de 2 entradas (una para cada salida `Y0` a `Y3`). *(Nota: Aquí no se usa compuerta OR porque cada salida es independiente).*<br>

***🔢 Integrados de la familia 74LS***<br>

| Integrado | Qué contiene | Tipo de salida |
| :--- | :--- | :--- |
| **74LS139** | 2 decodificadores 2:4 independientes | Activa en bajo (`0`) |
| **74LS138** | 1 decodificador 3:8 (con 3 pines Enable) | Activa en bajo (`0`) |
| **74LS154** | 1 decodificador 4:16 | Activa en bajo (`0`) |
| **74LS47** | Decodificador BCD a 7 segmentos (Ánodo común) | Activa en bajo (`0`) |
| **74LS48** | Decodificador BCD a 7 segmentos (Cátodo común) | Activa en alto (`1`) |

<br>

<div align="center">
  <img src="../Imagenes/Decodificador_2a4.png" alt="Circuito lógico de un Decodificador 2 a 4" width="600">
  <p><em>Figura 10: Implementación de un Decodificador 2:4 con compuertas lógicas (NOT y AND).</em></p>
</div>

En este circuito, al ingresar el código binario `10` (`A1 = 1, A0 = 0`), únicamente se cumple la condición de la tercera compuerta AND y se enciende la salida `Y2 = 1`.<br>

---

### 🧰 Decodificador + OR = cualquier función

Cada salida de un decodificador es un minitérmino, y toda función lógica es una suma (OR) de minitérminos. Entonces, para construir una función basta **unir con una OR las salidas de las filas donde la función vale 1**.

**Ejemplo: cerradura con código.** Una puerta debe abrirse (`F = 1`) solo si el código de 3 bits `A B C` es el 2, el 3 o el 5.

| Código | A B C | F |
| :---: | :---: | :---: |
| 0 | 0 0 0 | 0 |
| 1 | 0 0 1 | 0 |
| 2 | 0 1 0 | **1** |
| 3 | 0 1 1 | **1** |
| 4 | 1 0 0 | 0 |
| 5 | 1 0 1 | **1** |
| 6 | 1 1 0 | 0 |
| 7 | 1 1 1 | 0 |

Con un decodificador 3:8 de salidas activas en alto: `F = Y2 + Y3 + Y5` (una OR de 3 entradas).

Con el 74LS138, cuyas salidas son activas en bajo, se usa una NAND de 3 entradas: `F = NAND(Y2', Y3', Y5')`. Funciona por De Morgan: la NAND de señales negadas equivale a la OR de las señales directas.

| Código | Salida que vale 0 | Entradas de la NAND (`Y2'`, `Y3'`, `Y5'`) | F |
| :---: | :---: | :---: | :---: |
| 3 | `Y3'` | 1, 0, 1 | 1 |
| 5 | `Y5'` | 1, 1, 0 | 1 |
| 6 | `Y6'` (no está conectada) | 1, 1, 1 | 0 |

**Recursos usados:** 1 decodificador 74LS138 y 1 NAND de 3 entradas (74LS10).

---

### 🔧 El integrado 74LS138 en detalle

Es un decodificador 3:8. Sus pines se nombran distinto que en estos apuntes:

| Pin del integrado | Equivale en estos apuntes | Función |
| :---: | :---: | :--- |
| `A` | `A0` | Bit menos significativo del código |
| `B` | `A1` | Bit intermedio |
| `C` | `A2` | Bit más significativo |
| `G1` | — | Habilitación **activa en alto** |
| `G2A'`, `G2B'` | — | Habilitaciones **activas en bajo** |
| `Y0'` a `Y7'` | `Y0` a `Y7` | Salidas **activas en bajo** |

El apóstrofo (`Y5'`) indica que la salida es activa en bajo: la elegida vale `0` y las demás valen `1`.

<div align="center">
  <img src="../Imagenes/Decodificador_74LS138_pines.png" alt="Símbolo del 74LS138 con sus entradas, habilitaciones y salidas" width="450">
  <p><em>Figura: Símbolo del 74LS138 con las entradas A, B y C, las habilitaciones G1, G2A' y G2B', y las ocho salidas.</em></p>
</div>

**Ejemplo.** Con `C B A = 101` (el 5), el chip activa solo `Y5'`:

| Y0' | Y1' | Y2' | Y3' | Y4' | Y5' | Y6' | Y7' |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 1 | 1 | 1 | 1 | **0** | 1 | 1 |

**Las habilitaciones** funcionan como un interruptor general. El chip decodifica solo si `G1 = 1`, `G2A' = 0` y `G2B' = 0` a la vez:

| G1 | G2A' | G2B' | Estado | Salidas |
| :---: | :---: | :---: | :--- | :--- |
| 1 | 0 | 0 | Habilitado | Decodifica: una sola vale 0 |
| 0 | X | X | Deshabilitado | Todas valen 1 |
| X | 1 | X | Deshabilitado | Todas valen 1 |
| X | X | 1 | Deshabilitado | Todas valen 1 |

**Para que decodifique siempre:** `G1` a `+5 V`, y `G2A'` y `G2B'` a tierra.

> ⚠️ **Cuidado con las entradas al aire.** En la familia TTL una entrada sin conectar se lee como `1`. Si `G2A'` queda al aire, el chip queda deshabilitado, todas las salidas valen `1` y parece que "no funciona".

---

### 🔀 El decodificador también es un DEMUX

Un decodificador con entrada de habilitación hace el mismo trabajo que un DEMUX: **el dato entra por la habilitación y la selección entra por las entradas de código.**

Ejemplo con un decodificador 2:4 y el código `A1 A0 = 01`:

| E (hace de dato D) | Y0 | Y1 | Y2 | Y3 |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | **1** | 0 | 0 |

Es la misma tabla de un DEMUX 1:4 con `S1 S0 = 01`. Solo `Y1` copia el dato; las demás quedan fijas en `0`.

**En el 74LS138** (DEMUX 1:8):

- El dato `D` entra por una habilitación y `S2 S1 S0` entran por `C B A`.
- Con `D` en `G1` (y `G2A'` y `G2B'` a tierra), la salida elegida **sale invertida**: vale `0` cuando `D = 1`.
- Con `D` en `G2A'` (y `G1` a `+5 V`, `G2B'` a tierra), la salida elegida **copia al dato sin invertirlo**.

| Dato en `G1` | Estado del chip | Salida elegida | Las demás |
| :---: | :--- | :---: | :---: |
| 1 | Habilitado | 0 | 1 |
| 0 | Deshabilitado | 1 | 1 |

**Montaje con LED.** Cada LED va con el ánodo a `+5 V` a través de una resistencia de 330 Ω y el cátodo a una salida. Como las salidas son activas en bajo, **el LED enciende cuando la salida vale 0**. Si en `G1` entra una señal lenta (por ejemplo, 1 Hz del Arduino), solo el LED de la salida elegida parpadea; los demás permanecen apagados porque sus salidas siempre valen `1`.

<div align="center">
  <img src="../Imagenes/Decodificador_74LS138_DEMUX_LED.png" alt="74LS138 usado como DEMUX con un LED en la salida elegida" width="600">
  <p><em>Figura: El 74LS138 como DEMUX. El dato entra por G1 y el LED de la salida elegida parpadea.</em></p>
</div>

---

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIO RESUELTO ⚡</h3>
  <sub>Decodificador 74LS138 como Demultiplexor (DEMUX 1:8)</sub>
</div>

<br>

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  En una cabina de control de audio se dispone de <strong>8 líneas de monitoreo</strong> (<code>Y<sub>0</sub>'</code> a <code>Y<sub>7</sub>'</code>), cada una conectada al cátodo de un LED indicador cuyo ánodo va a <code>+5 V</code> mediante una resistencia de <code>330 Ω</code>. Para verificar continuidad sin encender todas las líneas a la vez, se envía un pulso de prueba (<code>D</code>) hacia un único canal seleccionado mediante 3 interruptores (<code>S<sub>2</sub> S<sub>1</sub> S<sub>0</sub></code>) usando un <strong>74LS138</strong>. <strong>Determine las conexiones de los pines de selección, habilitación y entrada de datos del 74LS138, y obtenga la tabla de estados de las salidas y de los LED cuando se selecciona el canal <code>S<sub>2</sub> S<sub>1</sub> S<sub>0</sub> = 011</code> para <code>D = 1</code> y <code>D = 0</code>, tanto conectando el dato en <code>G1</code> como conectándolo en <code>G2A'</code>.</strong>
</div>

<div align="center">

| Señal del sistema | Pin del `74LS138` (Caso 1: dato en `G1`) | Pin del `74LS138` (Caso 2: dato en `G2A'`) |
| :--- | :---: | :---: |
| Selector `S2` (MSB) | `C` | `C` |
| Selector `S1` | `B` | `B` |
| Selector `S0` (LSB) | `A` | `A` |
| Entrada de datos `D` | `G1` | `G2A'` |
| Habilitación fija 1 | `G2A' = GND` (`0`) | `G1 = +5 V` (`1`) |
| Habilitación fija 2 | `G2B' = GND` (`0`) | `G2B' = GND` (`0`) |

</div>

<br>

**Caso 1: Dato `D` conectado en `G1` (`G2A' = 0`, `G2B' = 0`, `C B A = 011`)**

<div align="center">

| `C B A` | `D` (`G1`) | `Y0'` | `Y1'` | `Y2'` | `Y3'` | `Y4'` | `Y5'` | `Y6'` | `Y7'` | LED 3 (`Y3'`) | Demás LED |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `011` | `1` | `1` | `1` | `1` | **`0`** | `1` | `1` | `1` | `1` | **Encendido** | Apagados |
| `011` | `0` | `1` | `1` | `1` | **`1`** | `1` | `1` | `1` | `1` | **Apagado** | Apagados |

</div>

<br>

**Caso 2: Dato `D` conectado en `G2A'` (`G1 = 1`, `G2B' = 0`, `C B A = 011`)**

<div align="center">

| `C B A` | `D` (`G2A'`) | `Y0'` | `Y1'` | `Y2'` | `Y3'` | `Y4'` | `Y5'` | `Y6'` | `Y7'` | LED 3 (`Y3'`) | Demás LED |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `011` | `0` | `1` | `1` | `1` | **`0`** | `1` | `1` | `1` | `1` | **Encendido** | Apagados |
| `011` | `1` | `1` | `1` | `1` | **`1`** | `1` | `1` | `1` | `1` | **Apagado** | Apagados |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Con <code>S<sub>2</sub>S<sub>1</sub>S<sub>0</sub> = 011</code> en <code>C B A</code>, el canal seleccionado es <strong><code>Y<sub>3</sub>'</code></strong> (LED 3) y las salidas <code>Y<sub>0</sub>', Y<sub>1</sub>', Y<sub>2</sub>', Y<sub>4</sub>', Y<sub>5</sub>', Y<sub>6</sub>', Y<sub>7</sub>'</code> permanecen en <code>1</code> (LED apagados):<br>
  • <strong>Dato en <code>G1</code> (<code>G2A' = G2B' = 0</code>):</strong> con <code>D = 1</code>, <code>Y<sub>3</sub>' = 0</code> (LED 3 encendido); con <code>D = 0</code>, <code>Y<sub>3</sub>' = 1</code> (LED 3 apagado).<br>
  • <strong>Dato en <code>G2A'</code> (<code>G1 = 1, G2B' = 0</code>):</strong> con <code>D = 0</code>, <code>Y<sub>3</sub>' = 0</code> (LED 3 encendido); con <code>D = 1</code>, <code>Y<sub>3</sub>' = 1</code> (LED 3 apagado).
</div>

### Expansión
Para formar un decodificador más grande se conectan varios decodificadores pequeños usando sus pines de habilitación (**Enable**). Por ejemplo, un **Decodificador 3:8** se arma con **dos decodificadores 2:4** que comparten `A1` y `A0`, mientras el bit más significativo (`A2`) habilita el primer bloque cuando vale `0` (salidas `Y0`–`Y3`) y el segundo bloque cuando vale `1` (salidas `Y4`–`Y7`).

<div align="center">
  <img src="../Imagenes/Expansion_Decodificador_3a8.jpg" alt="Expansión de Decodificador 2:4 a 3:8" width="550">
  <p><em>Figura 11: Expansión de dos Decodificadores 2:4 para formar un Decodificador 3:8.</em></p>
</div>

<br>

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de Decodificadores (Decoder)</sub>
</div>

<br>

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un sistema de almacenamiento automatizado cuenta con <strong>8 compartimentos de seguridad</strong> (<code>Y<sub>0</sub></code> a <code>Y<sub>7</sub></code>) y necesita abrir exactamente uno a la vez según el código de 3 bits enviado desde un panel de control (<code>A<sub>2</sub>A<sub>1</sub>A<sub>0</sub></code>), contando además con una llave maestra de encendido (<code>E</code>). <strong>¿Qué arquitectura de decodificador (dimensionamiento, ecuaciones, compuertas, integrado comercial y expansión) se requiere, y qué compartimento se abrirá cuando se envíe <code>A<sub>2</sub>A<sub>1</sub>A<sub>0</sub> = 100</code> con <code>E = 1</code> y luego al girar la llave a <code>E = 0</code>?</strong>
</div>

<div align="center">

| Parámetro | Valor / Dato |
| :--- | :--- |
| **Tipo de circuito** | Decodificador 3:8 con Enable (activo en alto) |
| **Entradas de código (<em>n</em>)** | <code>n = 3</code> (<code>A<sub>2</sub></code>, <code>A<sub>1</sub></code>, <code>A<sub>0</sub></code>) |
| **Salidas individuales (2<sup>n</sup>)** | <code>2<sup>3</sup> = 8</code> (<code>Y<sub>0</sub></code> a <code>Y<sub>7</sub></code>) |
| **Habilitación** | <code>E</code> (1 bit maestro) |
| **Compuertas discretas** | 3 NOT + 8 AND (4 ent.: `E`, `A2`, `A1`, `A0`) = **11 compuertas** |
| **Integrado 74LS** | **74LS138** (1 decodificador 3:8, salidas activas en bajo) |
| **Expansión** | 2 decodificadores 2:4 (**74LS139**) compartiendo <code>A<sub>1</sub>, A<sub>0</sub></code> + 1 NOT en <code>A<sub>2</sub></code> |

</div>

<br>

<div align="center">
<pre><code>Y<sub>0</sub> = E · A<sub>2</sub>' · A<sub>1</sub>' · A<sub>0</sub>'       Y<sub>4</sub> = E · A<sub>2</sub> · A<sub>1</sub>' · A<sub>0</sub>'
Y<sub>1</sub> = E · A<sub>2</sub>' · A<sub>1</sub>' · A<sub>0</sub>        Y<sub>5</sub> = E · A<sub>2</sub> · A<sub>1</sub>' · A<sub>0</sub>
Y<sub>2</sub> = E · A<sub>2</sub>' · A<sub>1</sub> · A<sub>0</sub>'        Y<sub>6</sub> = E · A<sub>2</sub> · A<sub>1</sub> · A<sub>0</sub>'
Y<sub>3</sub> = E · A<sub>2</sub>' · A<sub>1</sub> · A<sub>0</sub>         Y<sub>7</sub> = E · A<sub>2</sub> · A<sub>1</sub> · A<sub>0</sub></code></pre>
</div>

<br>

<div align="center">
  <img src="../Imagenes/Decodificador_3a8_Circuito.png" alt="Circuito lógico de un Decodificador 3:8 con Enable" width="650">
  <p><em>Figura 12: Simulación en Logisim del Decodificador 3:8 con entrada de habilitación (E).</em></p>
</div>

<div align="center">

| `E` | `A2 A1 A0` | Minitérmino activo (`= 1`) | `Y0` | `Y1` | `Y2` | `Y3` | `Y4` | `Y5` | `Y6` | `Y7` | Salida activa |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1` | `000` | `A2' · A1' · A0'` | `1` | `0` | `0` | `0` | `0` | `0` | `0` | `0` | `Y0` |
| `1` | `001` | `A2' · A1' · A0` | `0` | `1` | `0` | `0` | `0` | `0` | `0` | `0` | `Y1` |
| `1` | `010` | `A2' · A1 · A0'` | `0` | `0` | `1` | `0` | `0` | `0` | `0` | `0` | `Y2` |
| `1` | `011` | `A2' · A1 · A0` | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `0` | `Y3` |
| **`1`** | **`100`** | **`A2 · A1' · A0'`** | **`0`** | **`0`** | **`0`** | **`0`** | **`1`** | **`0`** | **`0`** | **`0`** | **`Y4`** |
| `1` | `101` | `A2 · A1' · A0` | `0` | `0` | `0` | `0` | `0` | `1` | `0` | `0` | `Y5` |
| `1` | `110` | `A2 · A1 · A0'` | `0` | `0` | `0` | `0` | `0` | `0` | `1` | `0` | `Y6` |
| `1` | `111` | `A2 · A1 · A0` | `0` | `0` | `0` | `0` | `0` | `0` | `0` | `1` | `Y7` |
| **`0`** | **`XXX`** | `0` | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | *Ninguna* |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Con <code>E = 1</code> y <code>A<sub>2</sub>A<sub>1</sub>A<sub>0</sub> = 100</code>, se activa únicamente el compartimento <strong><code>Y<sub>4</sub> = 1</code></strong> mientras los demás quedan en <code>0</code>; al girar la llave a <code>E = 0</code>, <strong>todas las salidas pasan a <code>0</code></strong> y ningún compartimento se abre.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## 🔐 Codificador (Encoder)

<div align="center">
  <img src="../Imagenes/codificador_real.jpg" alt="Circuito integrado Codificador real" width="450">
  <p><em>Figura 13: Codificador real (familia 74LS).</em></p>
</div>

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  Un codificador es un circuito combinacional que hace exactamente el trabajo inverso al decodificador: recibe <strong>varias señales individuales de entrada (2<sup>n</sup>)</strong> donde solo una se activa a la vez, y las resume en un <strong>código binario compacto de <em>n</em> bits</strong> en sus salidas. Su función principal es ahorrar líneas de conexión convirtiendo pulsaciones o señales independientes (como las teclas de un teclado) en unos y ceros que otro circuito pueda procesar.
</div>

---

### 🧩 Partes de un Codificador

| 🏷️ Parte | 📖 Explicación | 💡 Ejemplo explicativo |
| :--- | :--- | :--- |
| <span style="color: #0066cc;"><strong>📥 2<sup>n</sup> entradas individuales</strong></span> | Líneas independientes que representan cada opción o tecla disponible | <code>2<sup>3</sup> = 8</code> entradas (<code>I<sub>0</sub></code> a <code>I<sub>7</sub></code>) |
| <span style="color: #198754;"><strong>📤 n salidas de código</strong></span> | Pines que entregan el número binario correspondiente a la entrada activa | <code>n = 3</code> bits de salida (<code>Y<sub>2</sub></code>, <code>Y<sub>1</sub></code>, <code>Y<sub>0</sub></code>) |
| <span style="color: #6f42c1;"><strong>👑 Prioridad (Priority Encoder)</strong></span> | Función integrada en chips comerciales que decide cuál salida generar si se activan dos entradas al mismo tiempo (atiende siempre a la de mayor número) | Si se presionan <code>I<sub>2</sub></code> e <code>I<sub>5</sub></code> juntas, entrega el binario de <code>5</code> (<code>101</code>) |

---

***EJEMPLOS:***
<br>
**Codificador 4:2 (4 a 2):** Tiene $2^2 = 4$ entradas individuales (`I0` a `I3`), por lo tanto entrega un código binario de $n = 2$ bits (`Y1, Y0`).<br>

| `I3` | `I2` | `I1` | `I0` | `Y1` | `Y0` | Código generado |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `0` | `0` | `0` | **`1`** | `0` | `0` | `00` (Entrada `I0`) |
| `0` | `0` | **`1`** | `0` | `0` | `1` | `01` (Entrada `I1`) |
| `0` | **`1`** | `0` | `0` | `1` | `0` | `10` (Entrada `I2`) |
| **`1`** | `0` | `0` | `0` | `1` | `1` | `11` (Entrada `I3`) |

<br>

<div align="center">
<pre><code>Y<sub>1</sub> = I<sub>2</sub> + I<sub>3</sub>           Y<sub>0</sub> = I<sub>1</sub> + I<sub>3</sub></code></pre>
</div>

---

### 🧮 Ecuaciones Booleanas y Lógica Interna

A diferencia del decodificador (que usa compuertas NOT y AND), un codificador básico se construye únicamente con **compuertas OR**. Cada bit de salida se enciende cuando se activa cualquiera de las entradas que llevan un `1` en esa posición binaria.

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889;">⚙️ ¿Cómo se obtienen las ecuaciones?</strong>
  <ul>
    <li><strong>Bit Y<sub>0</sub> (peso 1):</strong> Debe valer <code>1</code> para los números impares (<code>I<sub>1</sub> = 01</code> e <code>I<sub>3</sub> = 11</code>), por eso se suman con una OR: <code>Y<sub>0</sub> = I<sub>1</sub> + I<sub>3</sub></code>.</li>
    <li><strong>Bit Y<sub>1</sub> (peso 2):</strong> Debe valer <code>1</code> para los números mayores o iguales a 2 (<code>I<sub>2</sub> = 10</code> e <code>I<sub>3</sub> = 11</code>), por eso: <code>Y<sub>1</sub> = I<sub>2</sub> + I<sub>3</sub></code>.</li>
    <li><strong>Entrada I<sub>0</sub> sin conexión:</strong> Cuando solo <code>I<sub>0</sub></code> está en <code>1</code>, ambas compuertas OR reciben <code>0</code> y la salida marca automáticamente <code>00</code>.</li>
  </ul>
</div>

#### 📊 Tipos especiales: Codificador de Prioridad y BCD

En la práctica pueden ocurrir dos pulsaciones accidentales al mismo tiempo. Para evitar errores, los integrados reales incorporan **lógica de prioridad** (gana la entrada de mayor índice) y salidas de validación (`GS` o `EO`).

<div align="center">

| Tipo de Codificador | Entradas $\rightarrow$ Salidas | Uso principal |
| :--- | :---: | :--- |
| **Binario estándar (8:3)** | `8` líneas $\rightarrow$ `3` bits | Conversión directa de 8 canales a binario natural (`000`–`111`) |
| **Decimal a BCD (10:4)** | `10` teclas (`0`–`9`) $\rightarrow$ `4` bits | Teclados numéricos que entregan código BCD `8421` (`0000`–`1001`) |

</div>

---

### Formación de los circuitos
Siguiendo el ejemplo del Codificador 4:2 básico se necesitará:<br>
- 0 NOT y 0 AND.
- 2 compuertas OR de 2 entradas (una para `Y1` y otra para `Y0`).<br>

***🔢 Integrados de la familia 74LS***<br>

| Integrado | Qué contiene | Característica |
| :--- | :--- | :--- |
| **74LS148** | Codificador de prioridad **8:3** (octal a binario) | Entradas y salidas activas en bajo (`0`), permite expansión |
| **74LS147** | Codificador de prioridad **10:4** (decimal a BCD) | Convierte 9 líneas activas (`1`–`9`) a BCD invertido (`0000` es reposo) |

<br>

<div align="center">
  <img src="../Imagenes/Codificador_4a2.png" alt="Circuito lógico de un Codificador 4 a 2" width="600">
  <p><em>Figura 14: Implementación de un Codificador 4:2 con compuertas lógicas (OR).</em></p>
</div>

En este circuito, al activar únicamente la entrada `I2 = 1` (tercera línea), la compuerta superior (`Y1`) recibe un `1` mientras la inferior (`Y0`) recibe `0`, generando en la salida el código binario `10` (2 en decimal).<br>

---

---

### 👑 Codificador con prioridad

Un codificador simple tiene un problema: si se pulsan **dos teclas a la vez**, entrega un código sin sentido. La solución es la **prioridad**: gana siempre la entrada de número mayor.

**Codificador con prioridad 4:2**, con una salida extra `V` (válido) que indica si hay alguna entrada activa:

| D3 | D2 | D1 | D0 | A1 | A0 | V |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 0 | 1 | X | 0 | 1 | 1 |
| 0 | 1 | X | X | 1 | 0 | 1 |
| 1 | X | X | X | 1 | 1 | 1 |

<div align="center">
<pre><code>A<sub>1</sub> = D<sub>3</sub> + D<sub>2</sub>
A<sub>0</sub> = D<sub>3</sub> + D<sub>2</sub>' · D<sub>1</sub>
V = D<sub>3</sub> + D<sub>2</sub> + D<sub>1</sub> + D<sub>0</sub></code></pre>
</div>

**Ejemplo:** con `D3 D2 D1 D0 = 0011` hay dos entradas activas y gana `D1`, así que `A1 A0 = 01` y `V = 1`.

La salida `V` es necesaria porque con `D0` activa o con **ninguna** entrada activa el código es el mismo (`00`); solo `V` las distingue.

---

### 🔢 El integrado 74LS148

Es un codificador de prioridad 8:3. Todas sus señales son **activas en bajo**:

| Pin | Función |
| :---: | :--- |
| `I0'` a `I7'` | Entradas: la tecla pulsada pone su entrada en `0` |
| `EI'` | Habilitación de entrada (debe estar en `0` para que funcione) |
| `A2'`, `A1'`, `A0'` | Salidas del número, **invertidas** |
| `GS'` | Vale `0` cuando hay al menos una tecla pulsada |
| `EO'` | Habilitación de salida, para conectar varios 74LS148 en cascada |

<div align="center">
  <img src="../Imagenes/Codificador_74LS148_pines.png" alt="Símbolo del 74LS148 con sus entradas y salidas" width="450">
  <p><em>Figura: Símbolo del 74LS148 con las ocho entradas, las tres salidas del número y GS'.</em></p>
</div>

Como las salidas están invertidas, el número sale en complemento: la tecla 5 (`101`) produce `A2' A1' A0' = 010`.

| Teclas pulsadas | Entrada que gana | Número | Salida `A2' A1' A0'` | `GS'` |
| :--- | :---: | :---: | :---: | :---: |
| Ninguna | — | — | 1 1 1 | 1 |
| Solo la 0 | `I0` | 000 | 1 1 1 | 0 |
| La 2 y la 5 | `I5` | 101 | 0 1 0 | 0 |
| Solo la 7 | `I7` | 111 | 0 0 0 | 0 |
| La 1, la 3 y la 4 | `I4` | 100 | 0 1 1 | 0 |

Con ninguna tecla y con solo la tecla 0 la salida es la misma (`111`). Lo que las distingue es `GS'`: vale `1` si no hay tecla y `0` si hay alguna.

---

### Expansión
Para ampliar un codificador (por ejemplo, unir **dos codificadores de prioridad 8:3** como el **74LS148** para formar un **Codificador 16:4**), se conecta la salida de habilitación (`EO`) del chip de mayor prioridad hacia la entrada de habilitación (`EI`) del chip de menor prioridad. De esta forma, si se activa cualquier entrada en el bloque superior (`I8`–`I15`), este bloquea automáticamente al bloque inferior (`I0`–`I7`) y activa el cuarto bit de salida (`Y3 = 1`).

<div align="center">
  <img src="../Imagenes/Expansion_Codificador_16a4.jpg" alt="Expansión de dos Codificadores 8:3 a 16:4" width="550">
  <p><em>Figura 15: Expansión en cascada de dos Codificadores de prioridad 8:3 para formar un Codificador 16:4.</em></p>
</div>

<br>

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de Codificadores (Encoder)</sub>
</div>

<br>

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Una central de alarmas industriales supervisa <strong>8 zonas independientes</strong> (<code>I<sub>0</sub></code> a <code>I<sub>7</sub></code>) y debe enviar hacia una pantalla central un código binario de 3 bits (<code>Y<sub>2</sub>Y<sub>1</sub>Y<sub>0</sub></code>) que identifique qué zona activó su sensor. <strong>¿Qué arquitectura de codificador (dimensionamiento, ecuaciones booleanas, compuertas e integrado comercial) se necesita, y cuál será el código binario entregado en <code>Y<sub>2</sub>Y<sub>1</sub>Y<sub>0</sub></code> si se dispara únicamente el sensor de la zona <code>I<sub>5</sub> = 1</code>?</strong>
</div>

<div align="center">

| Parámetro | Valor / Dato |
| :--- | :--- |
| **Tipo de circuito** | Codificador binario 8:3 |
| **Entradas individuales (2<sup>n</sup>)** | <code>2<sup>3</sup> = 8</code> zonas (<code>I<sub>0</sub></code> a <code>I<sub>7</sub></code>) |
| **Salidas de código (<em>n</em>)** | <code>n = 3</code> bits (<code>Y<sub>2</sub></code>, <code>Y<sub>1</sub></code>, <code>Y<sub>0</sub></code>) |
| **Compuertas discretas** | **3 compuertas OR** de 4 entradas cada una (una por cada bit de salida) |
| **Integrado 74LS** | **74LS148** (codificador de prioridad 8:3, entradas/salidas activas en bajo) |
| **Expansión** | Conexión en cascada (<code>EO</code> $\rightarrow$ <code>EI</code>) de dos **74LS148** para 16 zonas (<code>16:4</code>) |

</div>

<br>

<div align="center">
<pre><code>Y<sub>2</sub> = I<sub>4</sub> + I<sub>5</sub> + I<sub>6</sub> + I<sub>7</sub>
Y<sub>1</sub> = I<sub>2</sub> + I<sub>3</sub> + I<sub>6</sub> + I<sub>7</sub>
Y<sub>0</sub> = I<sub>1</sub> + I<sub>3</sub> + I<sub>5</sub> + I<sub>7</sub></code></pre>
</div>

<br>

<div align="center">
  <img src="../Imagenes/Codificador_8a3_Circuito.png" alt="Circuito lógico de un Codificador 8 a 3" width="650">
  <p><em>Figura 16: Simulación en Logisim del Codificador 8:3 con compuertas OR.</em></p>
</div>

<div align="center">

| Entrada activa (`= 1`) | `I7` | `I6` | `I5` | `I4` | `I3` | `I2` | `I1` | `I0` | `Y2` | `Y1` | `Y0` | Código binario |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `I0` | `0` | `0` | `0` | `0` | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `000` |
| `I1` | `0` | `0` | `0` | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `1` | `001` |
| `I2` | `0` | `0` | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `1` | `0` | `010` |
| `I3` | `0` | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `0` | `1` | `1` | `011` |
| `I4` | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `0` | `1` | `0` | `0` | `100` |
| **`I5`** | **`0`** | **`0`** | **`1`** | **`0`** | **`0`** | **`0`** | **`0`** | **`0`** | **`1`** | **`0`** | **`1`** | **`101`** |
| `I6` | `0` | `1` | `0` | `0` | `0` | `0` | `0` | `0` | `1` | `1` | `0` | `110` |
| `I7` | `1` | `0` | `0` | `0` | `0` | `0` | `0` | `0` | `1` | `1` | `1` | `111` |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Al activarse únicamente el sensor de la zona <strong><code>I<sub>5</sub> = 1</code></strong>, se encienden las salidas <code>Y<sub>2</sub> = 1</code> y <code>Y<sub>0</sub> = 1</code> mientras <code>Y<sub>1</sub> = 0</code>, entregando en la salida el código binario <strong><code>101</code></strong> (5 en decimal).
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## 🔢 Display de siete segmentos y decodificador BCD

<div align="center">
  <img src="../Imagenes/Display7seg_real.jpg" alt="Display de siete segmentos real" width="400">
  <p><em>Figura 17: Display de siete segmentos real.</em></p>
</div>

Un display de siete segmentos muestra un dígito encendiendo algunos de sus siete LED. Un decodificador BCD a siete segmentos recibe un número de 4 bits y entrega el patrón de segmentos que hay que encender para dibujar ese dígito.

### Los segmentos

Se nombran de la **a** a la **g**: a (arriba), b (arriba derecha), c (abajo derecha), d (abajo), e (abajo izquierda), f (arriba izquierda) y g (en medio). Muchos displays traen un octavo LED, el punto decimal (dp).

<div align="center">
  <img src="../Imagenes/Display7seg_segmentos.png" alt="Segmentos a a g de un display" width="350">
  <p><em>Figura 18: Segmentos del display. Ejemplo: el dígito 5 enciende a, c, d, f y g.</em></p>
</div>

### Cátodo común y ánodo común

| Tipo | Terminal común | El segmento enciende con | Decodificador |
| :--- | :--- | :---: | :--- |
| Cátodo común | A tierra (GND) | `1` | 74LS48 |
| Ánodo común | A +5 V | `0` | 74LS47 |

<div align="center">
  <img src="../Imagenes/Display7seg_catodo_anodo.jpg" alt="Conexión interna de un display de cátodo común y de ánodo común" width="550">
  <p><em>Figura 19: Conexión interna de un display de cátodo común y de ánodo común.</em></p>
</div>

### Otro decodificador: el CD4511

Además de la familia 74LS existe el **CD4511**, que es de la familia CMOS y maneja displays de cátodo común.

| Integrado | Familia | Display | Salidas | Con los códigos `1010` a `1111` |
| :--- | :---: | :--- | :--- | :--- |
| 74LS47 | TTL | Ánodo común | Activas en bajo | Dibuja figuras raras |
| 74LS48 | TTL | Cátodo común | Activas en alto | Dibuja figuras raras |
| CD4511 | CMOS | Cátodo común | Activas en alto | Apaga el display |

El CD4511 además tiene una entrada de memoria (`LE`) que congela el dígito mostrado. Y a diferencia de la familia TTL, en CMOS una entrada al aire queda indefinida, así que todas deben conectarse siempre.

### 🔌 Resistencias del display

Cada segmento es un LED, así que necesita una resistencia en serie para limitar la corriente:

<div align="center">
<pre><code>R = (V<sub>fuente</sub> − V<sub>LED</sub>) / I<sub>LED</sub></code></pre>
</div>

**Ejemplo.** Un LED de 1,9 V que debe llevar 8 mA con una fuente de 5 V:

`R = (5 − 1,9) / 0,008 = 387,5 Ω`, y el valor comercial más cercano es **390 Ω**, con una corriente real de unos 7,9 mA.

En la práctica se usaron resistencias de **330 Ω**: la corriente sube a unos 9,4 mA, dentro del rango seguro de un LED común (hasta unos 20 mA).

> ⚠️ **Una resistencia por segmento (siete en total), nunca una sola en el terminal común.** Con una sola, la corriente se reparte entre los segmentos encendidos: el dígito 1 (dos segmentos) brillaría mucho más que el 8 (siete segmentos).

### Código BCD

BCD significa decimal codificado en binario: cada dígito del 0 al 9 se escribe con 4 bits (`D C B A`, donde `D` es el más significativo). Los códigos `1010` a `1111` no son dígitos BCD y no deberían aparecer.

### Tabla de verdad (cátodo común, `1` = segmento encendido)

| Dígito | D C B A | a | b | c | d | e | f | g |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 0 0 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 0 0 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 0 0 1 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0 0 1 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0 1 0 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 0 1 0 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 0 1 1 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 0 1 1 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1 0 0 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1 0 0 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |
| — | 1 0 1 0 a 1 1 1 1 | X | X | X | X | X | X | X |

La `X` significa "no importa": esas combinaciones no existen en BCD. En esta tabla el 6 lleva el segmento a y el 9 lleva el d ("con cola"), que es como los dibuja el 74LS47. Para ánodo común se invierten todos los bits de la tabla.

### Ecuaciones de cada segmento

Usando las `X` para agrupar más y simplificando con mapas de Karnaugh se obtiene:

| Segmento | Ecuación mínima |
| :---: | :--- |
| a | `a = D + B + C·A + C'·A'` |
| b | `b = C' + B'·A' + B·A` |
| c | `c = C + B' + A` |
| d | `d = D + C'·A' + C'·B + B·A' + C·B'·A` |
| e | `e = A'·(C' + B)` |
| f | `f = D + C·B' + C·A' + B'·A'` |
| g | `g = D + C·B' + C'·B + B·A'` |

### Ejemplo: Karnaugh del segmento a

El segmento a vale `0` solo en los dígitos 1 y 4; en los demás vale `1`.

| D C \ B A | 00 | 01 | 11 | 10 |
| :---: | :---: | :---: | :---: | :---: |
| **00** | 1 | 0 | 1 | 1 |
| **01** | 0 | 1 | 1 | 1 |
| **11** | X | X | X | X |
| **10** | 1 | 1 | X | X |

Se forman cuatro grupos: las filas `11` y `10` completas dan **D**; las columnas `11` y `10` completas dan **B**; los códigos 5, 7, 13 y 15 dan **C·A**; y los códigos 0, 2, 8 y 10 (el mapa se "enrolla") dan **C'·A'**. Resultado: `a = D + B + C·A + C'·A'`.

<div align="center">
  <img src="../Imagenes/Display7seg_Karnaugh_a.jpeg" alt="Mapa de Karnaugh del segmento a hecho a mano" width="450">
  <p><em>Figura 20: Mapa de Karnaugh del segmento a, con sus grupos.</em></p>
</div>

### Integrados de la familia 74LS

| Integrado | Display que maneja | Salidas |
| :--- | :--- | :--- |
| 74LS47 | Ánodo común | Activas en bajo (`0` enciende) |
| 74LS48 | Cátodo común | Activas en alto (`1` enciende) |

Además de las 4 entradas BCD, traen tres pines de control:

- **LT (prueba de lámpara):** con `0` se encienden todos los segmentos (se ve un 8).
- **BI (apagado):** con `0` se apagan todos los segmentos.
- **RBI (supresión de ceros):** con `0` apaga el display cuando el dígito es 0.

Para que funcione normal, conecta los tres a `+5 V`. Con las combinaciones `1010` a `1111` el integrado dibuja figuras raras, no dígitos. Confirma los pines en la hoja de datos.

<div align="center">
  <img src="../Imagenes/Display7seg_74LS47_circuito.png" alt="Circuito con 74LS47 y display de ánodo común" width="650">
  <p><em>Figura 21: Display de ánodo común controlado por un 74LS47 con cuatro interruptores BCD.</em></p>
</div>

### Ejercicio resuelto

**Enunciado:** un display de ánodo común, controlado por un 74LS47, recibe el código BCD `0101`. ¿Qué dígito muestra y qué valor tiene cada salida?

**Solución:** `0101` es el dígito 5, que enciende a, c, d, f y g. Como el 74LS47 es de salidas activas en bajo, los segmentos que se encienden valen `0`:

| a | b | c | d | e | f | g |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 1 | 0 | 0 | 1 | 0 | 0 |

### Resultado obtenido en el simulador

| Entrada BCD | Dígito esperado | Dígito observado |
| :---: | :---: | :---: |
| `0000` | 0 | _(completa)_ |
| `0101` | 5 | _(completa)_ |
| `1001` | 9 | _(completa)_ |
| `1010` | sin dígito | _(describe la figura)_ |

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

---

# 🧠 Funciones con MUX

El multiplexor sirve para elegir entre señales, pero también para **construir cualquier función lógica sin simplificar nada**: en vez de armar compuertas, se conectan cables.

---

## 🎯 Qué es implementar una función con un MUX

Para armar una función con compuertas hay que hacer la tabla de verdad, simplificarla y cablear ANDs, ORs y NOTs. Con un MUX el camino es más corto.

Se puede imaginar como un **libro de respuestas**:

- Las **líneas de selección** son el número de página que se abre.
- Las **entradas de datos** son lo que está escrito en cada página.
- La **salida** es la respuesta que se lee.

Si en cada página se escribe lo que dice la tabla de verdad, el MUX responde igual que la función. La tabla queda "grabada" en los cables de datos, conectados a `+5 V` (un 1) o a tierra (un 0).

<div align="center">
  <img src="../Imagenes/Funciones_MUX_idea.jpeg" alt="Una tabla de verdad grabada en las entradas de un multiplexor" width="600">
  <p><em>Figura 1: La tabla de verdad se traspasa a las entradas de datos del MUX.</em></p>
</div>

> 💡 **Idea clave:** las variables eligen la fila y las entradas de datos guardan la respuesta de esa fila.

### Por qué funciona

La ecuación de un MUX 4:1 es:

<div align="center">
<pre><code>Y = S<sub>1</sub>'·S<sub>0</sub>'·I<sub>0</sub> + S<sub>1</sub>'·S<sub>0</sub>·I<sub>1</sub> + S<sub>1</sub>·S<sub>0</sub>'·I<sub>2</sub> + S<sub>1</sub>·S<sub>0</sub>·I<sub>3</sub></code></pre>
</div>

Cada término es un minitérmino de las selecciones multiplicado por una entrada. Si una entrada vale `1`, su minitérmino **entra** en la función; si vale `0`, **no entra**. Elegir qué minitérminos entran es justamente definir una función.

---

## 🛠️ Método 1: todas las variables en las selecciones

Se usa un MUX con tantas líneas de selección como variables tenga la función.

**Pasos**

1. Escribir la tabla de verdad.
2. Conectar cada variable a una selección (la más significativa a la selección más alta).
3. La fila *k* de la tabla corresponde a la entrada `Ik`.
4. En cada entrada poner el valor de `F` de su fila: `+5 V` si vale 1, tierra si vale 0.

### 📝 Ejercicio resuelto: el ventilador del invernadero

**Enunciado.** Un invernadero tiene tres sensores:

- `A = 1`: temperatura alta.
- `B = 1`: humedad alta.
- `C = 1`: puerta abierta.

El ventilador `F` debe encenderse cuando:

1. El ambiente es normal (ni temperatura ni humedad altas), con la puerta abierta o cerrada.
2. Solo la temperatura está alta y la puerta está cerrada.
3. Se dan las tres condiciones a la vez.

En cualquier otro caso queda apagado. Implementarlo con un MUX 8:1.

**Paso 1: tabla de verdad**

| Fila | A | B | C | Situación | F |
| :---: | :---: | :---: | :---: | :--- | :---: |
| 0 | 0 | 0 | 0 | Ambiente normal, puerta cerrada | **1** |
| 1 | 0 | 0 | 1 | Ambiente normal, puerta abierta | **1** |
| 2 | 0 | 1 | 0 | Solo humedad alta | 0 |
| 3 | 0 | 1 | 1 | Humedad alta, puerta abierta | 0 |
| 4 | 1 | 0 | 0 | Solo temperatura alta, puerta cerrada | **1** |
| 5 | 1 | 0 | 1 | Temperatura alta, puerta abierta | 0 |
| 6 | 1 | 1 | 0 | Temperatura y humedad altas | 0 |
| 7 | 1 | 1 | 1 | Las tres condiciones | **1** |

La función es `F(A,B,C) = Σm(0, 1, 4, 7)`.

**Paso 2: conexiones**

`A` va a `S2`, `B` a `S1` y `C` a `S0`. Cada entrada toma el valor de `F` de su fila:

| Entrada | I0 | I1 | I2 | I3 | I4 | I5 | I6 | I7 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Conexión | `+5 V` | `+5 V` | GND | GND | `+5 V` | GND | GND | `+5 V` |

**Paso 3: comprobación**

| A B C | Selecciones S2 S1 S0 | Entrada elegida | Valor | F en la tabla | ¿Coincide? |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 0 1 | 001 | `I1` | 1 | 1 | ✅ |
| 0 1 1 | 011 | `I3` | 0 | 0 | ✅ |
| 1 0 0 | 100 | `I4` | 1 | 1 | ✅ |
| 1 0 1 | 101 | `I5` | 0 | 0 | ✅ |
| 1 1 1 | 111 | `I7` | 1 | 1 | ✅ |

<div align="center">
  <img src="../Imagenes/Ejercicio_Invernadero_MUX8a1.png" alt="Circuito del ventilador del invernadero con un MUX 8:1" width="600">
  <p><em>Figura 2: Ventilador del invernadero con un MUX 8:1. A, B y C en las selecciones y los datos fijos a 5 V o tierra.</em></p>
</div>

**Recursos usados:** 1 MUX 8:1 (74LS151), sin compuertas extra.

---

## 🔁 Método 2: una variable viaja por los datos

El Método 1 tiene un costo: cada variable nueva **duplica** el tamaño del MUX. En el Método 2 la última variable no va a las selecciones, sino que **entra por los datos**, y se usa un MUX más chico.

**Pasos**

1. Elegir qué variable viaja por los datos (`X`). Las demás van a las selecciones.
2. Agrupar las filas en parejas que comparten las variables de selección y solo difieren en `X`.
3. En cada pareja mirar el par `(F con X=0, F con X=1)` y decidir la entrada:

| Par `(X=0, X=1)` | Qué hace `F` | Entrada del MUX |
| :---: | :--- | :---: |
| `(0, 0)` | Siempre vale 0 | `0` (tierra) |
| `(1, 1)` | Siempre vale 1 | `1` (+5 V) |
| `(0, 1)` | Copia a `X` | `X` |
| `(1, 0)` | Hace lo contrario de `X` | `X'` (con una NOT) |

> 💡 Una función de *n* variables cabe en un MUX con *n − 1* selecciones. Cada entrada solo puede ser `0`, `1`, `X` o `X'`.

### El mismo ventilador, ahora con un MUX 4:1

`A` va a `S1`, `B` a `S0` y `C` entra por los datos:

| A B | F con C=0 | F con C=1 | Qué hace F | Entrada |
| :---: | :---: | :---: | :--- | :---: |
| 0 0 | 1 | 1 | Siempre 1 | `I0 = 1` |
| 0 1 | 0 | 0 | Siempre 0 | `I1 = 0` |
| 1 0 | 1 | 0 | Contraria a C | `I2 = C'` |
| 1 1 | 0 | 1 | Igual a C | `I3 = C` |

**Comprobación**

| A B C | Entrada elegida | Valor | F en la tabla | ¿Coincide? |
| :---: | :---: | :---: | :---: | :---: |
| 0 0 1 | `I0` | 1 | 1 | ✅ |
| 0 1 1 | `I1` | 0 | 0 | ✅ |
| 1 0 1 | `I2 = C'` | 0 | 0 | ✅ |
| 1 1 1 | `I3 = C` | 1 | 1 | ✅ |

<div align="center">
  <img src="../Imagenes/Ejercicio_Invernadero_MUX4a1.png" alt="Ventilador del invernadero con un MUX 4:1" width="600">
  <p><em>Figura 3: Ventilador con un MUX 4:1. A y B seleccionan, C entra por los datos y I2 pasa por una NOT.</em></p>
</div>

**Recursos usados:** 1 MUX 4:1 (medio 74LS153) y 1 NOT (74LS04).

### Resultado

La misma función se obtuvo de dos maneras:

| | Método 1 | Método 2 |
| :--- | :---: | :---: |
| MUX usado | 8:1 | 4:1 |
| NOT extra | 0 | 1 |
| Entradas de datos | 8 fijas | 3 fijas y 1 con `C'` o `C` |

---

## 🧱 El camino clásico: con compuertas

Para comparar, la misma función del invernadero, `F(A,B,C) = Σm(0, 1, 4, 7)`, hecha con compuertas. Primero hay que simplificar con un mapa de Karnaugh:

| A \ BC | 00 | 01 | 11 | 10 |
| :---: | :---: | :---: | :---: | :---: |
| **0** | 1 | 1 | 0 | 0 |
| **1** | 1 | 0 | 1 | 0 |

- Las filas 0 y 1 forman un grupo: `A'·B'`.
- Las filas 0 y 4 forman otro (el mapa se "enrolla"): `B'·C'`.
- La fila 7 no tiene vecinos con 1, queda sola: `A·B·C`.

<div align="center">
<pre><code>F = A'·B' + B'·C' + A·B·C</code></pre>
</div>

<div align="center">
  <img src="../Imagenes/Funcion_Karnaugh_invernadero.jpeg" alt="Mapa de Karnaugh de la función del invernadero hecho a mano" width="450">
  <p><em>Figura: Mapa de Karnaugh de F = Σm(0, 1, 4, 7) con sus tres grupos.</em></p>
</div>

**Recursos usados:** 3 NOT, 2 AND de 2 entradas, 1 AND de 3 entradas y 1 OR de 3 entradas (en el chip, dos OR de 2 entradas). Son **4 integrados**: 74LS04, 74LS08, 74LS11 y 74LS32.

---

## 🔓 Método 3: decodificador 74LS138 + NAND

El decodificador ya entrega los ocho minitérminos. Solo hay que juntar los de las filas donde `F` vale 1.

**Pasos**

1. Conectar las variables a las entradas de código: `A` al pin `C`, `B` al pin `B` y `C` al pin `A` del integrado.
2. Habilitar el chip: `G1` a `+5 V`, `G2A'` y `G2B'` a tierra.
3. Las filas donde `F` vale 1 son la 0, la 1, la 4 y la 7.
4. Conectar `Y0'`, `Y1'`, `Y4'` e `Y7'` a una NAND de 4 entradas (74LS20).

**Por qué funciona:** las salidas son activas en bajo, así que la elegida vale `0`. Una NAND entrega `1` si **alguna** de sus entradas vale `0`; es decir, `F = 1` cuando se elige cualquiera de esas cuatro filas.

<div align="center">
<pre><code>F = NAND(Y0', Y1', Y4', Y7')</code></pre>
</div>

**Comprobación**

| A B C | Salida que vale 0 | Entradas de la NAND (`Y0'`, `Y1'`, `Y4'`, `Y7'`) | F |
| :---: | :---: | :---: | :---: |
| 0 0 1 | `Y1'` | 1, 0, 1, 1 | 1 |
| 0 1 1 | `Y3'` | 1, 1, 1, 1 | 0 |
| 1 0 0 | `Y4'` | 1, 1, 0, 1 | 1 |
| 1 1 0 | `Y6'` | 1, 1, 1, 1 | 0 |
| 1 1 1 | `Y7'` | 1, 1, 1, 0 | 1 |

<div align="center">
  <img src="../Imagenes/Funcion_74LS138_NAND.png" alt="74LS138 con una NAND de 4 entradas implementando la función del invernadero" width="600">
  <p><em>Figura: Método 3. El 74LS138 con una NAND de 4 entradas conectada a Y0', Y1', Y4' e Y7'.</em></p>
</div>

**Recursos usados:** 74LS138 y 74LS20, es decir, 2 integrados y una sola compuerta.

> 💡 **Truco:** si la función tuviera más unos que ceros, conviene tomar las filas donde `F` vale 0 y unirlas con una AND. Aquí serían las filas 2, 3, 5 y 6: `F = Y2'·Y3'·Y5'·Y6'`, porque esa AND vale 0 solo si se elige una de esas filas.

---

## ⚖️ La misma función de cuatro maneras

| Forma | ¿Hay que simplificar? | Integrados para `F = Σm(0, 1, 4, 7)` | Si la función cambia |
| :--- | :---: | :--- | :--- |
| Compuertas | Sí (Karnaugh) | 4: 74LS04, 74LS08, 74LS11, 74LS32 | Se rediseña casi todo |
| MUX 8:1 (Método 1) | No | 1: 74LS151 | Se cambian los cables de datos |
| MUX 4:1 (Método 2) | No | 1 (medio 74LS153) más una NOT | Se cambian los cables de datos |
| Decodificador + NAND (Método 3) | No | 2: 74LS138 y 74LS20 | Se cambian las salidas que llegan a la NAND |

**Conclusión:** las tres formas con bloques funcionales usan menos integrados y no exigen simplificar. El MUX 8:1 es la más directa (un solo chip); el MUX 4:1 permite un MUX más chico a cambio de una NOT; y las compuertas dan la expresión mínima, pero con más cableado.

---


## 🔌 Notas para el montaje

- Las entradas de datos sin usar se conectan siempre a `+5 V` o a tierra, nunca al aire.
- En el 74LS151 y el 74LS153 la habilitación es activa en bajo, así que se lleva a tierra.
- Para obtener `X'` se necesita una NOT (74LS04) entre la señal y la entrada.
- Revisar en la hoja de datos los pines de `+5 V` y tierra, y poner un capacitor de 0,1 µF cerca del integrado.

---

## ✏️ Ejercicio propuesto: la bomba de riego

**Enunciado.** Un sistema de riego tiene tres señales:

- `A = 1`: modo manual activado.
- `B = 1`: el suelo está seco.
- `C = 1`: el tanque tiene agua.

La bomba `F` debe encenderse cuando **exactamente una** de las dos condiciones `B` o `C` se cumple, sin importar el modo manual `A`.

Se pide:

1. La tabla de verdad de `F`.
2. El circuito con un MUX 4:1 (`A` en `S1`, `B` en `S0` y `C` por los datos).
3. Cuántas entradas de datos distintas aparecen y qué se puede concluir sobre el papel de `A`.

**Tabla de verdad:**

| A | B | C | F |
| :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |

**Parejas y entradas:**

| A B | F con C=0 | F con C=1 | Entrada |
| :---: | :---: | :---: | :---: |
| 0 0 | 0 | 1 | `I0 = C` |
| 0 1 | 1 | 0 | `I1 = C´` |
| 1 0 | 0 | 1 | `I2 = C` |
| 1 1 | 1 | 0 | `I3 = C´` |

**Comprobación y conclusión:**

- **Comprobación:** Si `A=0, B=0, C=1`, se elige `I0 = C = 1` (enciende). Si `A=1, B=1, C=1`, se elige `I3 = C' = 0` (apagada). Si `A=1, B=1, C=0`, se elige `I3 = C' = 1` (enciende).
- **Conclusión:** Solo aparecen **2 entradas de datos distintas** (`C` y `C'`), porque `I0 = I2 = C` e `I1 = I3 = C'`. Como los pares con `A=0` son idénticos a los pares con `A=1`, se demuestra que `A` es una variable redundante (no influye en la salida `F = B ⊕ C`) y el circuito podría reducirse incluso a un MUX 2:1 usando solo `B` como selector.

---

## 📋 Resumen de la semana

| Situación | Bloque | Integrado |
| :--- | :--- | :--- |
| Número de casillero → se abre solo esa puerta | Decodificador | 74LS138 (o 74LS139) |
| Botón pulsado → número de producto | Codificador con prioridad | 74LS148 |
| Elegir cuál de varias fuentes de audio suena | MUX | 74LS153 o 74LS151 |
| Repartir una señal a una sola de varias salidas | DEMUX | 74LS138 (dato por una habilitación) |
| Número BCD → dígito visible | Decodificador BCD a 7 segmentos | 74LS47 (ánodo común); 74LS48 o CD4511 (cátodo común) |
| Función lógica sin simplificar | MUX o decodificador + NAND | 74LS151, 74LS153 o 74LS138 + 74LS20 |

---

## ❓ Dudas Existentes

Durante el desarrollo y análisis práctico de los bloques combinacionales MSI de esta semana, quedaron planteadas las siguientes inquietudes puntuales para profundizar en futuras prácticas:

* **Retardos de propagación en cascada:** Al conectar múltiples multiplexores (`74LS151`) o decodificadores (`74LS138`) en cascada para ampliar el número de entradas o salidas, ¿cuánto afecta el retardo acumulado ($t_{pd}$) si se trabaja con frecuencias de reloj superiores a $1\text{ MHz}$ en protoboard?
* **Manejo físico de pines no utilizados en TTL:** Aunque en la teoría se indica que una entrada al aire en familia `74LS` tiende a leerse como un nivel lógico alto (`1`), en el montaje físico real sobre protoboard, ¿es estrictamente obligatorio colocar resistencias *pull-up* de $1\text{ k}\Omega$ a $+5\text{ V}$ en los pines de habilitación que no cambian para evitar falsos disparos por ruido eléctrico?
* **Disipación térmica del `74LS47` con display encendido:** Cuando el decodificador `74LS47` mantiene encendidos todos los segmentos simultáneamente (por ejemplo, al mostrar el dígito `8` durante varios minutos), ¿qué tanto influye reducir las resistencias limitadoras de $330\ \Omega$ a $220\ \Omega$ en el calentamiento del integrado sin comprometer su vida útil?

---

## 🤖 Declaración de Uso de Inteligencia Artificial

> Por medio de la presente declaro que se ha utilizado la herramienta de inteligencia artificial **Gemini** (modelo de lenguaje grande / asistente de IA multimodal desarrollado por Google), la inteligencia artificial **Claude** para el apoyo en la estructura y el diseño visual del documento en Markdown, y **Bard** para la búsqueda y recopilación inicial de información e investigación correspondiente a la **Semana 5**, encargándose además únicamente de generar los enunciados base de los ejercicios propuestos. Sin embargo, se aclara que toda la información desarrollada, la resolución de los ejercicios, los ejemplos, simulaciones y análisis presentados en este cuaderno son **100 % de mi autoría, Yuleisy Jaramillo**.

---

### Navegación

<div align="center">
  <a href="../Practicas/APE05_v2_Codificacion_decodificacion.pdf">
    <img src="https://img.shields.io/badge/📂%20%20%20%20VER%20PRÁCTICA%20APE%2005%20(PDF)%20%20%20%20-9C27B0?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Ver Práctica APE 05" height="45">
  </a>
</div>

<br>

<table border="0" cellspacing="10" cellpadding="10" align="center">
  <tr align="center">
    <td>
      <a href="../../UNIDAD_1/Contenidos/Semana_6.md">
        <img src="https://img.shields.io/badge/⬅️_SEMANA_6-2196F3?style=for-the-badge" alt="Ir a Semana 6">
      </a>
    </td>
    <td>
      <a href="#-selección-y-codificación-de-datos-">
        <img src="https://img.shields.io/badge/⬆️_SUBIR_AL_INICIO-4CAF50?style=for-the-badge" alt="Subir al inicio">
      </a>
    </td>
    <td>
      <a href="./Semana_7.md">
        <img src="https://img.shields.io/badge/SEMANA_7_➡️-4CAF50?style=for-the-badge" alt="Ir a Semana 7.md">
      </a>
    </td>
  </tr>
  <tr align="center">
    <td colspan="3">
      <a href="../README.md">
        <img src="https://img.shields.io/badge/💜_ÍNDICE_DE_LA_UNIDAD_2_(README)-673AB7?style=for-the-badge" alt="Regresar al README de Unidad 2">
      </a>
    </td>
  </tr>
</table>

<a name="final"></a>

## Navegación

<div align="center">
  <a href="../Practicas/APE06_Grupo7%20(1).pdf">
    <img src="https://img.shields.io/badge/📁_VER_PRÁCTICA_APE_06_(PDF)-8E24AA?style=for-the-badge" alt="Ver práctica APE 06 (PDF)">
  </a>
</div>

<br>

<div align="center">
  <table>
    <tr>
      <td align="center">
        <a href="./Semana_5.md">
          <img src="https://img.shields.io/badge/⬅️_SEMANA_5-039BE5?style=for-the-badge" alt="Semana 5">
        </a>
      </td>
      <td align="center">
        <a href="#inicio">
          <img src="https://img.shields.io/badge/⬆️_SUBIR_AL_INICIO-43A047?style=for-the-badge" alt="Subir al inicio">
        </a>
      </td>
      <td align="center">
        <a href="./Semana_8.md">
          <img src="https://img.shields.io/badge/SEMANA_8_➡️-43A047?style=for-the-badge" alt="Semana 8">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="3" align="center">
        <a href="../README.md">
          <img src="https://img.shields.io/badge/💜_ÍNDICE_DE_LA_UNIDAD_2_(README)-6A1B9A?style=for-the-badge" alt="Índice de la Unidad 2 (README)">
        </a>
      </td>
    </tr>
  </table>
</div>
