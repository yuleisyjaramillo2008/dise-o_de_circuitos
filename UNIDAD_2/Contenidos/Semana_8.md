<a name="inicio"></a>

<div align="right">
  <a href="#final">
    <img src="https://img.shields.io/badge/⬇️_IR_AL_FINAL-FF9800?style=for-the-badge" alt="Ir al final">
  </a>
</div>

<div align="center">
  <h1>⚡ FLIP-FLOPS DISPARADOS POR FLANCO ⚡</h1>
  <h3>D, JK y T • Entradas asíncronas • Tablas características y de excitación</h3>
  <p><i>Unidad 2 • Semana 8 • Diseño de Circuitos Digitales</i></p>
</div>

---

## 🔄 Del Latch al Flip-Flop: disparo por flanco desde cero

### 📈 Flanco

Cuando representamos una señal de reloj obtenemos una escalera cuadrada que sube y baja entre 0V y 5V. Este esquema esta conformado por dos zonas planas (**nivel de alto** y **nivel alto**) y dos pares verticales llamadas **flancos**.

<div align="center">
  <img src="../Imagenes/señal_reloj.jpg" alt="Flancos y niveles en una señal digital" width="520">
  <p><em>Figura: Flancos y niveles en una señal digital.</em></p>
</div>

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  De esta manera podemos definir un <strong>flanco</strong> como el instante exacto en el que una señal cambia de estado (bajo a alto y alto a bajo).
</div>

<div align="center">

| 🟢 Flanco de subida | 🔴 Flanco de subida |
| :---: | :---: |
| el instante exacto en que el reloj pasa de 0 a 1 (borde positivo). | el instante exacto en que el reloj pasa de 1 a 0 (borde negativo). |

</div>

---

> ![Recordatorio y aclaración de funcionamiento](https://img.shields.io/badge/💡_RECORDATORIO_Y_ACLARACIÓN_DE_FUNCIONAMIENTO-D4A72C?style=flat-square)
>
> ![LATCH](https://img.shields.io/badge/LATCH-0969DA?style=flat-square)
> Mientras esta abierto (`EN=1`), se mantiene un camino directo entre la entrada y la `'D'` y la salida `'Q'`. Es decir, que cualquier cambio directo o ruido en `'D'` atraviesa el circuito y afecta a la salida.
>
> ---
>
> ![FLIP-FLOP](https://img.shields.io/badge/FLIP--FLOP-E67E22?style=flat-square)
> Por otro lado, el **Flip-Flop** ignora la entrada `D` durante casi todo el ciclo del reloj. Solo deja pasar el dato durante el instante exacto del flanco o salto (`0 -> 1` o `1 -> 0`), captura el dato que había en ese microsegundo y lo congela en `'Q'` (salida) hasta la siguiente foto (pase de dato).
>
> Gracias a esa captura o disparo instantáneo, si la señal `'D'` tiembla o rebota antes o después del clic, o hay ruido en algún componente la salida `'Q'` no se altera.

#### Símbolos Esquemáticos

Se puede representar el **latch** y **flip-flop** en diagramas esquemáticos.

<div align="center">

| Característica | 🔵 Latch D | 🟠 Flip-Flop D (↑) | 🟣 Flip-Flop D (↓) |
| :--- | :---: | :---: | :---: |
| **Símbolo** | <img src="../Imagenes/sin_triangulo.jpg" alt="Latch D por nivel (sin triángulo)" width="170"> | <img src="../Imagenes/con_triangulo.jpg" alt="Flip-Flop D flanco de subida" width="170"> | <img src="../Imagenes/con_triangulo_circulo.jpg" alt="Flip-Flop D flanco de bajada" width="170"> |
| **Entrada de control** | `EN` *(habilitación)* | `CLK` *(reloj)* | `CLK` *(reloj)* |
| **¿Qué lleva en el símbolo?** | Sin triángulo | Triángulo (`>`) | Bolita (`○`) + triángulo (`>`) |
| **Tipo de disparo** | Por nivel alto (`1`) | Flanco de subida (`0 → 1`) | Flanco de bajada (`1 → 0`) |
| **Nombre del borde** | — | Borde positivo | Borde negativo |
| **Comportamiento** | Es transparente mientras la señal se mantenga en nivel alto (`1`). | Reacciona únicamente en el instante exacto en que el reloj sube de `0 → 1`. | Captura el dato únicamente en el instante exacto en que el reloj baja de `1 → 0`. |

</div>

---

## 🔁 Del latch al flip-flop

### 🧠 Lo que ya se conoce y lo que falta

En la semana 7 se estudió el **latch**: un circuito que guarda un bit gracias a la **realimentación**, es decir, a que su salida regresa a la entrada. El latch D tiene una entrada de datos **D** y una habilitación **EN**.

| 🏷️ Habilitación | 📖 Explicación | 💡 Ejemplo explicativo |
|:---|:---|:---|
| <span style="color: #198754;"><strong>EN = 1</strong></span> | El latch es **transparente**: Q copia a D. | Si D cambia a 1, Q también cambia a 1. |
| <span style="color: #dc3545;"><strong>EN = 0</strong></span> | El latch **retiene** el dato. | Aunque D cambie, Q conserva su último valor. |

Esto sirve para guardar un dato, pero tiene una limitación importante al construir sistemas grandes: **el latch responde durante todo el tiempo en que la habilitación está activa**.

Si D cambia varias veces mientras EN = 1, Q cambia varias veces siguiéndola. No existe un instante único en el que se «tome la foto» del dato. Cuando hay muchos latches conectados entre sí, esta respuesta continua provoca **carreras**: la salida de uno cambia la entrada de otro mientras este todavía está abierto, y el resultado deja de ser predecible.

> 🎓 **Analogía:** el latch es como una puerta de cristal que se abre durante un tiempo: mientras está abierta, desde fuera se ve todo lo que pasa detrás. El flip-flop es como una cámara fotográfica: captura una imagen en el instante exacto del disparo y la conserva hasta el siguiente.

### 🎯 La solución: sincronizar por flanco

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  Un <strong>flip-flop disparado por flanco</strong> solo puede cambiar de estado en el instante en que el reloj pasa de 0 a 1 (<strong>flanco de subida</strong>) o de 1 a 0 (<strong>flanco de bajada</strong>). Entre un flanco y otro ignora lo que ocurra en sus entradas.
</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">⚙️ ¿Por qué se vuelve predecible el sistema?</strong><br>
  <ul>
    <li>Todos los flip-flops que comparten el reloj cambian en el mismo instante.</li>
    <li>Cada uno decide su nuevo estado a partir de valores que ya estaban estables antes del flanco.</li>
    <li>Por eso la sincronización por flanco permite que un sistema digital complejo funcione de forma ordenada.</li>
  </ul>
</div>

<div align="center">
  <img src="../Imagenes/S8_latch_vs_flipflop.png" alt="Comparación entre un latch D y un flip-flop D" width="750">
  <p><em>Figura: Con las mismas señales CLK y D, el latch copia D mientras CLK = 1; el flip-flop solo captura D en cada flanco de subida.</em></p>
</div>

**Lectura del primer ciclo:**

| Elemento | ¿Qué ocurre? | Q |
|:---:|:---:|:---:|
| Señal D | Vale 0 antes del flanco y pasa a 1 mientras CLK está en alto. | — |
| Latch | Como está habilitado, copia el 1 de inmediato. | 1 |
| Flip-flop | Captura el 0 que había justo antes del flanco y lo mantiene hasta el siguiente. | 0 |

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de latch y flip-flop</sub>
</div>

<br>

### 📝 Ejercicio 1.1: Latch o flip-flop

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide clasificar cada descripción como propia de un latch o de un flip-flop disparado por flanco:<br>a) La salida puede cambiar varias veces durante un mismo nivel alto del reloj.<br>b) La salida cambia solo en el instante de subida del reloj.<br>c) Se le llama «transparente».<br>d) Ignora los cambios de D entre dos flancos.
</div>

**Pregunta de control:** ¿el circuito responde durante un **intervalo** o solo en un **instante**? Si es durante un intervalo, es un latch; si es en un instante, es un flip-flop.

| Inciso | Razón | Tipo |
|:---:|:---:|:---:|
| a | Cambia varias veces durante un intervalo. | Latch |
| b | Solo cambia en el instante de subida. | Flip-flop |
| c | Ser transparente significa copiar D mientras EN = 1. | Latch |
| d | Entre flancos no responde a D. | Flip-flop |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> a) latch; b) flip-flop; c) latch; d) flip-flop.
</div>

### 📝 Ejercicio 1.2: Cuántas veces puede cambiar Q

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  El reloj de un latch D (EN = CLK) permanece 4 ms en alto y durante ese tiempo la señal D cambia 3 veces. Se pide determinar el número máximo de cambios de Q en ese nivel alto y compararlo con el de un flip-flop D de flanco de subida, que tiene un solo flanco en ese intervalo.
</div>

**Paso 1: al abrirse el latch.** Cuando EN pasa a 1, Q toma el valor actual de D. Si era distinto al que tenía guardado, se produce **1 cambio**.

**Paso 2: mientras está abierto.** Q sigue a D en cada una de sus variaciones, lo que suma **3 cambios**.

**Paso 3: el flip-flop.** Solo reacciona en el flanco y en el intervalo hay uno.

<div align="center">
<pre><code>Latch:      1 + 3 = 4 cambios como máximo
Flip-flop:  1 cambio como máximo</code></pre>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> el latch puede cambiar hasta 4 veces; el flip-flop, como máximo 1.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---


## ⏱️ Disparo por flanco y estructura maestro-esclavo

El latch responde durante **todo el tiempo** en que su habilitación está activa. El flip-flop, en cambio, responde solamente en un **instante**: el momento en que el reloj cambia de valor. A ese instante se le llama **flanco**.

### 🧩 Maestro y esclavo

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  Una forma clásica de construir un flip-flop consiste en conectar <strong>dos latches D en serie</strong> con habilitaciones opuestas. El primero se llama <strong>maestro</strong> y el segundo <strong>esclavo</strong>.
</div>

<div align="center">
  <img src="../Imagenes/S8_maestro_esclavo.png" alt="Estructura maestro-esclavo" width="650">
  <p><em>Figura: Dos latches con habilitaciones opuestas forman un flip-flop disparado por flanco de subida.</em></p>
</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">⚙️ ¿Cómo se logra el disparo por flanco?</strong><br>
  <ul>
    <li><strong>Cuando CLK = 0:</strong> el maestro está abierto y sigue a D. El esclavo está cerrado y conserva el valor de Q.</li>
    <li><strong>Cuando CLK sube:</strong> el maestro se cierra y guarda el valor que tenía D justo antes del flanco. El esclavo se abre y copia ese valor en Q.</li>
    <li><strong>Mientras CLK = 1:</strong> el maestro sigue cerrado, por lo que los cambios de D no pasan a la salida.</li>
  </ul>
</div>

> 💡 **Idea clave:** los dos latches nunca están abiertos al mismo tiempo. Funciona como una esclusa de dos compuertas: primero entra el dato y, después de cerrar la primera, se abre la segunda. Así, la respuesta por nivel del latch se convierte en una respuesta por flanco.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de flancos del reloj</sub>
</div>

<br>

### 📝 Ejercicio 2.1: Localizar los flancos

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un reloj de 100 Hz con ciclo de trabajo del 50 % comienza en <code>0</code> en t = 0 y permanece en bajo durante la primera mitad de su período. Se pide indicar los instantes de los flancos de subida y de bajada durante los primeros 40 ms.
</div>

**Paso 1: calcular el período.** El período es el inverso de la frecuencia.

<div align="center">
<pre><code>T = 1 / f = 1 / 100 Hz = 10 ms</code></pre>
</div>

**Paso 2: calcular la duración de cada mitad.** Con un ciclo de trabajo del 50 %, la señal permanece 5 ms en bajo y 5 ms en alto.

**Paso 3: ubicar los flancos.** La primera subida ocurre en 5 ms y se repite cada 10 ms. Cada bajada ocurre 5 ms después de una subida.

| Ciclo | 1 | 2 | 3 | 4 |
|:---:|:---:|:---:|:---:|:---:|
| Subida ↑ | 5 ms | 15 ms | 25 ms | 35 ms |
| Bajada ↓ | 10 ms | 20 ms | 30 ms | 40 ms |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> los flancos de subida ocurren en 5, 15, 25 y 35 ms; los de bajada, en 10, 20, 30 y 40 ms.
</div>

### 📝 Ejercicio 2.2: Cuándo cambia Q

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un flip-flop D de flanco de subida tiene Q = 0. El reloj tiene un período de 10 ms y sube en 5 ms y en 15 ms. La entrada D vale <code>0</code> hasta los 3 ms, <code>1</code> entre los 3 y los 8 ms, y <code>0</code> después de los 8 ms. Se pide determinar Q.
</div>

Solo importa el valor de D **justo antes de cada flanco de subida**.

| Flanco | Instante | D justo antes | Q después |
|:---:|:---:|:---:|:---:|
| 1 | 5 ms | 1 (desde los 3 ms) | 1 |
| 2 | 15 ms | 0 (desde los 8 ms) | 0 |

El cambio de D a los 8 ms ocurre con el reloj en alto, así que **no produce ningún efecto** hasta el siguiente flanco.

<div align="center">
  <img src="../Imagenes/S8_ej2_2_cuando_cambia_Q.png" alt="Solución del ejercicio 2.2" width="550">
  <p><em>Figura: Solución del ejercicio 2.2.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Q = 0 hasta los 5 ms, Q = 1 entre los 5 y los 15 ms, y Q = 0 desde los 15 ms.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 💾 Flip-flop D

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  El flip-flop D (de <em>data</em> o <em>delay</em>) es el más sencillo: en cada flanco activo copia en Q el valor que tiene la entrada D <strong>justo antes</strong> del flanco. Entre un flanco y otro, Q no cambia aunque D cambie.
</div>

### 🧮 Ecuación característica

<div align="center">
<pre><code>Q<sup>+</sup> = D</code></pre>
</div>

El símbolo Q<sup>+</sup> representa el **estado siguiente**, es decir, el valor que tendrá Q después del flanco.

| D | Q<sup>+</sup> (tras el flanco) | Acción |
|:---:|:---:|:---:|
| 0 | 0 | Pone Q en 0 |
| 1 | 1 | Pone Q en 1 |

<div align="center">
  <img src="../Imagenes/S8_ejemplo_FF_D.png" alt="Cronograma de ejemplo de un flip-flop D" width="650">
  <p><em>Figura: El flip-flop D toma el valor que D tenía justo antes de cada flanco de subida.</em></p>
</div>

**Lectura del ejemplo:**

| Flanco | D justo antes | Q después | Observación |
|:---:|:---:|:---:|:---:|
| 1 | 0 | 0 | D sube después del flanco, pero ya no cuenta. |
| 2 | 1 | 1 | Q pasa a 1. |
| 3 | 1 | 1 | Q se mantiene en 1. |
| 4 | 0 | 0 | Q baja a 0. |

> 🎓 **Analogía:** un flip-flop D se parece a un estudiante que copia lo que ve en el pizarrón en el momento exacto en que suena el timbre. Lo que se escriba después no cuenta hasta el próximo timbre.

### 🔧 ¿Para qué sirve?

Como Q entrega el dato que se capturó en el flanco y lo conserva hasta el siguiente, el flip-flop D se usa para **almacenar un bit** y para **retardar una señal** con respecto al reloj. Al encadenar varios flip-flops D se forman los **registros de desplazamiento**, que corresponden a la semana 10.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica del flip-flop D</sub>
</div>

<br>

### 📝 Ejercicio 3.1: Trazar un flip-flop D

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un flip-flop D de flanco de subida, con Q inicial en <code>0</code>, recibe las señales de la tabla. En cada ciclo, el primer valor de D corresponde a la mitad baja del reloj y el segundo a la mitad alta. Se pide determinar Q después de cada uno de los 8 flancos.
</div>

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| D (mitad baja) | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 |
| D (mitad alta) | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 |

**Resolución:**

1. El flanco de subida está entre la mitad baja y la mitad alta, así que se toma D en la **mitad baja** de cada ciclo.
2. Q copia ese valor en cada flanco.
3. Lo que valga D en la mitad alta no influye.

| Flanco | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Q | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 |

<div align="center">
  <img src="../Imagenes/S8_ej3_1_FF_D.png" alt="Solución del ejercicio 3.1" width="650">
  <p><em>Figura: Solución del ejercicio 3.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Q = 1, 1, 0, 1, 0, 0, 1, 1.
</div>

### 📝 Ejercicio 3.2: Dos flip-flops D en serie

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  La salida del primer flip-flop D (Q1) alimenta la entrada del segundo (Q2). Con D = 1, 0, 1, 1, 0, 0 antes de cada flanco y Q1 = Q2 = 0 al inicio, se pide determinar Q1 y Q2 después de cada flanco.
</div>

**Resolución:**

1. Q1 copia D en cada flanco.
2. Los dos flip-flops comparten el reloj, por lo que el segundo copia el valor que Q1 tenía **justo antes** del flanco, es decir, el del ciclo anterior.
3. Por eso Q2 repite la secuencia de Q1 con un ciclo de retraso.

| Flanco | 1 | 2 | 3 | 4 | 5 | 6 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| D antes del flanco | 1 | 0 | 1 | 1 | 0 | 0 |
| Q1 | 1 | 0 | 1 | 1 | 0 | 0 |
| Q2 | 0 | 1 | 0 | 1 | 1 | 0 |

<div align="center">
  <img src="../Imagenes/S8_ej3_2_dos_FF_D_serie.png" alt="Solución del ejercicio 3.2" width="650">
  <p><em>Figura: Solución del ejercicio 3.2.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Q1 = 1, 0, 1, 1, 0, 0 y Q2 = 0, 1, 0, 1, 1, 0. La salida Q2 es Q1 retrasada un ciclo, de modo que un dato necesita dos flancos para viajar desde la entrada D hasta Q2.
</div>

### 📝 Ejercicio 3.3: Período mínimo por tiempo de establecimiento

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un flip-flop D exige que D permanezca estable al menos t<sub>su</sub> = 20 ns antes del flanco. En un circuito, D cambia 30 ns después de cada flanco, porque proviene de otro flip-flop y de cierta lógica. Se pide calcular el período mínimo y la frecuencia máxima del reloj.
</div>

**Paso 1:** D termina de cambiar 30 ns después de un flanco.

**Paso 2:** luego debe permanecer estable 20 ns antes del flanco siguiente.

**Paso 3:** el período debe alcanzar para las dos cosas.

<div align="center">
<pre><code>T<sub>mín</sub> = 30 ns + 20 ns = 50 ns
f<sub>máx</sub> = 1 / 50 ns = 20 MHz</code></pre>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> T<sub>mín</sub> = 50 ns y f<sub>máx</sub> = 20 MHz. Con un reloj más rápido no se respeta t<sub>su</sub> y puede aparecer <strong>metaestabilidad</strong>, un estado indeciso en el que la salida tarda en definirse como 0 o como 1.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🔄 Flip-flop T

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  El flip-flop T (de <em>toggle</em>, conmutar) tiene una sola entrada T. Si T = 0, en el flanco conserva su estado; si T = 1, en el flanco <strong>invierte</strong> su estado.
</div>

### 🧮 Ecuación característica

<div align="center">
<pre><code>Q<sup>+</sup> = T ⊕ Q</code></pre>
</div>

El símbolo ⊕ representa la operación XOR.

| T | Q<sup>+</sup> | Acción |
|:---:|:---:|:---:|
| 0 | Q | Conserva |
| 1 | Q' | Conmuta |

<div align="center">
  <img src="../Imagenes/S8_ejemplo_FF_T.png" alt="Cronograma de ejemplo de un flip-flop T" width="650">
  <p><em>Figura: Q conmuta solo en los flancos en que T = 1.</em></p>
</div>

En el ejemplo, T vale 1 en los flancos 1, 2, 4 y 6, y vale 0 en los flancos 3 y 5. Partiendo de Q = 0, la salida **sube, baja, se queda, sube, se queda y baja**.

> 🎓 **Analogía:** es como un interruptor de pulsador alternante. Cada pulsación (T = 1) cambia la luz entre encendida y apagada; si no se pulsa (T = 0), la luz se queda como estaba.

### ➗ El divisor de frecuencia

Si T se deja fijo en `1`, Q conmuta en cada flanco de subida del reloj. Se necesitan **dos flancos** para que Q complete un ciclo, así que la frecuencia de Q es **la mitad** de la del reloj. Además, Q tiene un ciclo de trabajo del 50 %, aunque el reloj no lo tenga. Con *n* flip-flops T encadenados, la frecuencia se divide entre 2<sup>n</sup>.

<div align="center">
<pre><code>f<sub>Q</sub> = f<sub>CLK</sub> / 2
Con n etapas:  f<sub>salida</sub> = f<sub>CLK</sub> / 2<sup>n</sup></code></pre>
</div>

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica del flip-flop T</sub>
</div>

<br>

### 📝 Ejercicio 4.1: Trazar un flip-flop T

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un flip-flop T de flanco de subida, con Q inicial en <code>0</code>, recibe T = 0, 1, 1, 0, 1, 1 antes de los seis flancos. Se pide determinar Q después de cada flanco.
</div>

**Regla:** si T = 0, Q se conserva; si T = 1, Q se invierte.

| Flanco | T | Q antes | Q después | Acción |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 0 | 0 | 0 | Conserva |
| 2 | 1 | 0 | 1 | Conmuta |
| 3 | 1 | 1 | 0 | Conmuta |
| 4 | 0 | 0 | 0 | Conserva |
| 5 | 1 | 0 | 1 | Conmuta |
| 6 | 1 | 1 | 0 | Conmuta |

<div align="center">
  <img src="../Imagenes/S8_ej4_1_FF_T.png" alt="Solución del ejercicio 4.1" width="650">
  <p><em>Figura: Solución del ejercicio 4.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Q = 0, 1, 0, 0, 1, 0.
</div>

### 📝 Ejercicio 4.2: Ciclo de trabajo tras un divisor

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Una señal de reloj tiene un ciclo de trabajo del 20 % y T = 1. Se pide determinar el ciclo de trabajo de Q y su frecuencia respecto a la del reloj.
</div>

**Paso 1:** Q conmuta solo en los flancos de subida, que están separados por un período completo T<sub>clk</sub>. La duración del pulso del reloj no interviene.

**Paso 2:** Q permanece un período T<sub>clk</sub> en alto y otro período T<sub>clk</sub> en bajo.

**Paso 3:** entonces el período de Q es 2·T<sub>clk</sub>.

<div align="center">
<pre><code>Ciclo de trabajo de Q = T<sub>clk</sub> / (2 · T<sub>clk</sub>) = 50 %</code></pre>
</div>

<div align="center">
  <img src="../Imagenes/S8_ej4_2_ciclo_trabajo.png" alt="Solución del ejercicio 4.2" width="500">
  <p><em>Figura: Solución del ejercicio 4.2.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Q tiene un ciclo de trabajo del 50 % y una frecuencia f<sub>clk</sub>/2, sin importar el 20 % de la señal de entrada.
</div>

### 📝 Ejercicio 4.3: De un cristal a 1 Hz

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un reloj de pulsera usa un cristal de 32 768 Hz. Se pide calcular cuántos flip-flops T en cadena se necesitan para obtener 1 Hz.
</div>

Cada flip-flop divide entre 2, por lo que con *n* flip-flops se divide entre 2<sup>n</sup>.

<div align="center">
<pre><code>32 768 Hz / 2<sup>n</sup> = 1 Hz
2<sup>n</sup> = 32 768 = 2<sup>15</sup>
n = 15</code></pre>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> se necesitan 15 flip-flops T.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🎛️ Flip-flop JK

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  El flip-flop JK es el más completo. Tiene dos entradas: <strong>J</strong> (de <em>jump</em>, poner en 1) y <strong>K</strong> (de <em>kill</em>, poner en 0). Se parece al latch SR, pero <strong>no tiene estado prohibido</strong>: la combinación J = K = 1 hace que el flip-flop <strong>conmute</strong>.
</div>

| J | K | Q<sup>+</sup> | Acción |
|:---:|:---:|:---:|:---:|
| 0 | 0 | Q | Conserva |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | Q' | Conmuta |

### 🧮 Ecuación característica

<div align="center">
<pre><code>Q<sup>+</sup> = J · Q' + K' · Q</code></pre>
</div>

El nuevo valor es 1 en dos casos: cuando Q está en 0 y se pide ponerlo en 1 (J · Q'), o cuando Q ya vale 1 y no hay orden de borrado (K' · Q).

<div align="center">
  <img src="../Imagenes/S8_ejemplo_FF_JK.png" alt="Cronograma de ejemplo de un flip-flop JK" width="650">
  <p><em>Figura: Cada flanco aplica una de las cuatro acciones de la tabla.</em></p>
</div>

**Lectura del ejemplo:**

| Flanco | J | K | Acción | Q después |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 0 | 0 | Conserva | 0 |
| 2 | 1 | 0 | Set | 1 |
| 3 | 0 | 1 | Reset | 0 |
| 4 | 1 | 1 | Conmuta | 1 |
| 5 | 1 | 1 | Conmuta | 0 |

> 💡 **El JK es la «navaja suiza»:** con J = K = T se comporta como un flip-flop T, y con J = D y K = D' se comporta como un flip-flop D. Por eso puede reemplazar a los otros dos.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica del flip-flop JK</sub>
</div>

<br>

### 📝 Ejercicio 5.1: Trazar un flip-flop JK

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un flip-flop JK de flanco de subida, con Q inicial en <code>0</code>, recibe los valores de J y K de la tabla antes de cada uno de los 8 flancos. Se pide determinar Q después de cada flanco e identificar la acción.
</div>

| Flanco | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| J | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| K | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 1 |

**Resolución:** en cada flanco se busca la pareja (J, K) en la tabla y se aplica la acción sobre el valor anterior de Q.

| Flanco | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Acción | Set | Conserva | Reset | Conmuta | Conmuta | Conserva | Conmuta | Reset |
| Q | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 0 |

<div align="center">
  <img src="../Imagenes/S8_ej5_1_FF_JK.png" alt="Solución del ejercicio 5.1" width="650">
  <p><em>Figura: Solución del ejercicio 5.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Q = 1, 1, 0, 1, 0, 0, 1, 0.
</div>

### 📝 Ejercicio 5.2: Completar la tabla característica

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide completar Q<sup>+</sup> para las ocho combinaciones de J, K y Q con la ecuación Q<sup>+</sup> = J · Q' + K' · Q.
</div>

**Ejemplos de sustitución:**

<div align="center">
<pre><code>J=0, K=0, Q=1:  0·0 + 1·1 = 1   (conserva)
J=1, K=1, Q=1:  1·0 + 0·1 = 0   (conmuta)
J=0, K=1, Q=1:  0·0 + 0·1 = 0   (reset)</code></pre>
</div>

| J | K | Q | Q<sup>+</sup> |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> la tabla coincide con las cuatro acciones del flip-flop JK: conserva, reset, set y conmuta.
</div>

### 📝 Ejercicio 5.3: Elegir J y K

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se quiere que un flip-flop JK pase de Q = 0 a Q = 1 en el siguiente flanco. Se pide indicar qué valores pueden tener J y K.
</div>

Existen dos formas de lograrlo:

| Forma | J | K |
|:---:|:---:|:---:|
| Set | 1 | 0 |
| Conmutación | 1 | 1 |

En los dos casos J vale 1, mientras que K puede valer 0 o 1.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> J = 1 y K = X. La letra X significa <strong>indiferente</strong>: puede ser 0 o 1.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🚨 Entradas asíncronas: preajuste y borrado

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  Los flip-flops reales tienen dos entradas que actúan <strong>sin esperar al reloj</strong>: <strong>PRE'</strong> (preajuste, <em>preset</em>) pone Q = 1 y <strong>CLR'</strong> (borrado, <em>clear</em>) pone Q = 0. Se escriben con apóstrofo porque son <strong>activas en bajo</strong>: actúan cuando valen 0 y están inactivas cuando valen 1. Tienen prioridad sobre el reloj y sobre las entradas D, J, K o T.
</div>

| PRE' | CLR' | Efecto |
|:---:|:---:|:---:|
| 1 | 1 | Funcionamiento normal con reloj |
| 0 | 1 | Q = 1 de inmediato (preajuste) |
| 1 | 0 | Q = 0 de inmediato (borrado) |
| 0 | 0 | Combinación que se debe evitar (en el 74LS74 deja Q = Q' = 1) |

<div align="center">
  <img src="../Imagenes/S8_ejemplo_asincronas.png" alt="Ejemplo de entradas asíncronas" width="650">
  <p><em>Figura: CLR' en bajo fuerza Q = 0 aunque D valga 1; PRE' en bajo fuerza Q = 1 aunque D valga 0.</em></p>
</div>

> ⚠️ **Cuidado:** las entradas asíncronas que no se usan deben conectarse a `1` (+5 V). Si se dejan al aire, las lecturas pueden ser erráticas. Se emplean sobre todo para dar un estado inicial conocido al encender el circuito.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de entradas asíncronas</sub>
</div>

<br>

### 📝 Ejercicio 6.1: Prioridad de las entradas asíncronas

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un flip-flop D de flanco de subida, con Q = 0, recibe D = 1, 0, 1, 1, 0, 1, 0, 0 antes de cada flanco. CLR' está en <code>0</code> durante el cuarto ciclo y PRE' durante el octavo. Se pide determinar Q al final de cada ciclo.
</div>

**Regla:** primero se revisan PRE' y CLR'. Solo si ambas valen 1 se copia D en el flanco.

| Ciclo | D | PRE' | CLR' | Q final | Motivo |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | 1 | 1 | 1 | Copia D |
| 2 | 0 | 1 | 1 | 0 | Copia D |
| 3 | 1 | 1 | 1 | 1 | Copia D |
| 4 | 1 | 1 | 0 | 0 | CLR' borra; se ignora D = 1 |
| 5 | 0 | 1 | 1 | 0 | Copia D |
| 6 | 1 | 1 | 1 | 1 | Copia D |
| 7 | 0 | 1 | 1 | 0 | Copia D |
| 8 | 0 | 0 | 1 | 1 | PRE' fuerza 1; se ignora D = 0 |

<div align="center">
  <img src="../Imagenes/S8_ej6_1_asincronas.png" alt="Solución del ejercicio 6.1" width="650">
  <p><em>Figura: Solución del ejercicio 6.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Q = 1, 0, 1, 0, 0, 1, 0, 1.
</div>

### 📝 Ejercicio 6.2: Estado inicial al encender

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Al conectar la alimentación, el estado de un flip-flop es desconocido. Se pide proponer cómo garantizar que el circuito arranque en Q = 0 y cómo hacer que arranque en Q = 1.
</div>

- **Para arrancar en Q = 0:** se aplica un pulso en bajo a CLR' (por ejemplo, con un pulsador de reinicio) y después se la deja en `1`.
- **Para arrancar en Q = 1:** se aplica el pulso en bajo a PRE' y después se la deja en `1`.
- Mientras se pulsa una de las dos entradas, la otra debe permanecer en `1`.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> un pulso en bajo en CLR' inicializa en 0 y un pulso en bajo en PRE' inicializa en 1. Después, ambas entradas deben quedar en 1.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 📊 Tablas característica y de excitación

Son dos tablas que responden preguntas opuestas:

| 🏷️ Tabla | 📖 Pregunta que responde | 💡 Uso |
|:---|:---|:---|
| <span style="color: #0066cc;"><strong>Característica</strong></span> | Con estas entradas y este estado actual, ¿cuál será el siguiente estado? | Trazar y analizar circuitos. |
| <span style="color: #6f42c1;"><strong>Excitación</strong></span> | Para pasar de un estado a otro, ¿qué entradas se deben colocar? | Diseñar circuitos (semana 9). |

### 🧮 Ecuaciones características

| Flip-flop | Ecuación característica | Entradas |
|:---:|:---:|:---:|
| D | Q<sup>+</sup> = D | D |
| T | Q<sup>+</sup> = T ⊕ Q | T |
| JK | Q<sup>+</sup> = J · Q' + K' · Q | J, K |

### 🗂️ Tabla de excitación

| Q | Q<sup>+</sup> | D | T | J | K |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | X |
| 0 | 1 | 1 | 1 | 1 | X |
| 1 | 0 | 0 | 1 | X | 1 |
| 1 | 1 | 1 | 0 | X | 0 |

La **X** (indiferente) indica que ese valor puede ser 0 o 1 sin afectar el resultado. Los valores de J y K se deducen de la tabla del flip-flop JK:

- Para pasar de **0 a 0** basta con J = 0; K puede ser cualquiera, porque con J = 0 y K = 1 el resultado sigue en 0.
- Para pasar de **0 a 1** basta con J = 1.
- Para pasar de **1 a 0** basta con K = 1.
- Para quedarse en **1** basta con K = 0.

> 💡 **Cómo recordarlo:** T = Q ⊕ Q<sup>+</sup> (vale 1 solo cuando hay cambio). D = Q<sup>+</sup> (copia el destino). En el JK, J interviene cuando se sale de 0 y K cuando se sale de 1.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de excitación</sub>
</div>

<br>

### 📝 Ejercicio 7.1: Entradas necesarias para una secuencia

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un flip-flop debe recorrer la secuencia de estados Q = 0, 1, 1, 0, 0, 1, 0 en seis flancos consecutivos. Con la tabla de excitación, se pide determinar las entradas D, T, J y K de cada transición.
</div>

**Paso 1:** se separa la secuencia en parejas (Q, Q<sup>+</sup>).

**Paso 2:** cada pareja se busca en la tabla de excitación.

| Flanco | Q | Q<sup>+</sup> | D | T | J | K |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 0 | 1 | 1 | 1 | 1 | X |
| 2 | 1 | 1 | 1 | 0 | X | 0 |
| 3 | 1 | 0 | 0 | 1 | X | 1 |
| 4 | 0 | 0 | 0 | 0 | 0 | X |
| 5 | 0 | 1 | 1 | 1 | 1 | X |
| 6 | 1 | 0 | 0 | 1 | X | 1 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> la tabla muestra las entradas necesarias en cada una de las seis transiciones.
</div>

### 📝 Ejercicio 7.2: Del JK al T

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide demostrar, con la tabla característica del JK, que al hacer J = K = T se obtiene el comportamiento del flip-flop T.
</div>

| T | J = K | Acción del JK | Q<sup>+</sup> |
|:---:|:---:|:---:|:---:|
| 0 | 0 | Conserva | Q |
| 1 | 1 | Conmuta | Q' |

Las dos filas son exactamente las de la tabla del flip-flop T.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> al unir J y K en una sola entrada T, el flip-flop JK se convierte en un flip-flop T.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🔁 Conversión entre tipos de flip-flop

Cada circuito integrado trae un tipo de flip-flop (el 74LS74 incluye dos D y el 74LS112 dos JK). Si el diseño necesita otro tipo, se obtiene añadiendo lógica a las entradas.

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">⚙️ Método general</strong><br>
  <ul>
    <li>Se escribe el estado siguiente que se desea, con la tabla característica del flip-flop <strong>deseado</strong>.</li>
    <li>Se obtiene la entrada del flip-flop <strong>disponible</strong> con su tabla de excitación.</li>
  </ul>
</div>

<div align="center">
  <img src="../Imagenes/S8_conversiones_flipflops.png" alt="Conversiones entre flip-flops" width="800">
  <p><em>Figura: Tres conversiones frecuentes: JK a D, JK a T y D a T.</em></p>
</div>

| Disponible | Se quiere | Conexión |
|:---:|:---:|:---:|
| JK | D | J = D, K = D' (un inversor) |
| JK | T | J = K = T (sin compuertas) |
| D | T | D = T ⊕ Q (una XOR) |
| D | JK | D = J · Q' + K' · Q (lógica combinacional) |

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de conversión</sub>
</div>

<br>

### 📝 Ejercicio 8.1: Verificar el JK convertido en D

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Con J = D y K = D', se pide determinar Q<sup>+</sup> para D = 0 y D = 1, con Q = 0 y Q = 1, usando la tabla del JK.
</div>

- Si **D = 0**, entonces J = 0 y K = 1: es un *reset* y Q queda en 0.
- Si **D = 1**, entonces J = 1 y K = 0: es un *set* y Q queda en 1.

| D | Q | J | K | Q<sup>+</sup> |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> en las cuatro combinaciones se cumple Q<sup>+</sup> = D, que es el comportamiento de un flip-flop D.
</div>

### 📝 Ejercicio 8.2: Verificar el D convertido en T

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Con D = T ⊕ Q, se pide determinar D y Q<sup>+</sup> para las cuatro combinaciones de T y Q.
</div>

La XOR vale 1 cuando T y Q son distintos. Como en el flip-flop D se cumple Q<sup>+</sup> = D, el nuevo valor de Q es T ⊕ Q.

| T | Q | D = T ⊕ Q | Q<sup>+</sup> |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Q<sup>+</sup> = T ⊕ Q: conserva con T = 0 y conmuta con T = 1.
</div>

### 📝 Ejercicio 8.3: El D convertido en JK

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide obtener la entrada D que hace que un flip-flop D se comporte como un JK y comprobarla en las ocho combinaciones.
</div>

**Paso 1:** se desea Q<sup>+</sup> = J · Q' + K' · Q.

**Paso 2:** en el flip-flop D se cumple Q<sup>+</sup> = D.

**Paso 3:** se igualan las dos expresiones.

<div align="center">
<pre><code>D = J · Q' + K' · Q</code></pre>
</div>

| J | K | Q | D | Q<sup>+</sup> |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> D = J · Q' + K' · Q. Se necesitan 2 compuertas AND, 1 OR y 1 inversor para K; la señal Q' ya la entrega el propio flip-flop.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 💡 Aplicaciones: divisor de frecuencia y reto del pulsador

### ➗ Divisor de frecuencia en cadena

Si la salida Q de un flip-flop T (con T = 1) se conecta al reloj del siguiente, cada etapa divide la frecuencia entre 2. Esta conexión es la base de los **contadores asíncronos** de la semana 10. Con disparo por flanco de subida, cada flip-flop conmuta cuando la salida de la etapa anterior sube.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de divisores</sub>
</div>

<br>

### 📝 Ejercicio 9.1: Divisor entre 8

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Tres flip-flops T (con T = 1) de flanco de subida se conectan en cadena: el reloj entra al primero y la salida de cada uno es el reloj del siguiente. El reloj es de 8 kHz y todos arrancan en Q = 0. Se pide determinar las frecuencias de Q0, Q1 y Q2 y trazar sus ondas durante 8 ciclos.
</div>

<div align="center">
<pre><code>Q0 = 8 kHz / 2 = 4 kHz
Q1 = 4 kHz / 2 = 2 kHz
Q2 = 2 kHz / 2 = 1 kHz</code></pre>
</div>

Q0 conmuta en cada flanco de subida del reloj, Q1 en cada flanco de subida de Q0 y Q2 en cada flanco de subida de Q1. Para el trazado se desprecia el retardo de cada etapa.

| Flanco del reloj | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Q2 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| Q1 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| Q0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Q2 Q1 Q0 en decimal | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |

<div align="center">
  <img src="../Imagenes/S8_ej9_1_divisor_8.png" alt="Solución del ejercicio 9.1" width="650">
  <p><em>Figura: Solución del ejercicio 9.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Q0 = 4 kHz, Q1 = 2 kHz y Q2 = 1 kHz, así que la salida final es el reloj dividido entre 8. Además, al leer Q2 Q1 Q0 como un número binario se observa una cuenta <strong>descendente</strong> de 7 a 0.
</div>

### 🔘 El reto de la semana 7: un pulsador que enciende y apaga

El reto consiste en que un pulsador encienda una lámpara con el primer toque y la apague con el segundo. Solo con compuertas no es posible, porque hace falta **memoria** y reaccionar **una sola vez por pulsación**. La solución es un flip-flop T con T = 1 cuyo reloj es el pulsador: cada flanco de subida invierte la lámpara.

El problema práctico es el **rebote**: un pulsador mecánico produce varios flancos falsos al cerrarse y cada uno haría conmutar al flip-flop. Para evitarlo, primero se limpia la señal del pulsador con el **latch NAND** de la semana 7 y su salida se usa como reloj del flip-flop T. Este circuito antirrebote requiere un pulsador de dos contactos (un conmutador con posición normalmente abierta y normalmente cerrada).

<div align="center">
  <img src="../Imagenes/S8_rebotes_pulsador.png" alt="Efecto del rebote del pulsador" width="750">
  <p><em>Figura: Sin el latch, los rebotes producen conmutaciones falsas; con el latch, cada pulsación produce exactamente una conmutación.</em></p>
</div>

> 💡 **Lo que se logra:** en tres pulsaciones, el pulsador directo genera 7 flancos de subida, por lo que la lámpara cambia 7 veces y su estado final depende de cuántos rebotes ocurran. Con el latch hay solo 3 flancos y la lámpara cambia exactamente tres veces: encendida, apagada y encendida.

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🔍 Método de trazado y análisis con flip-flops

### 🪜 Procedimiento

1. **Marcar los flancos activos** en el reloj (subida o bajada, según el símbolo) y numerarlos.
2. **Leer las entradas justo antes** de cada flanco.
3. **Calcular el estado siguiente** con la tabla característica del flip-flop.
4. **Aplicar las entradas asíncronas:** si PRE' o CLR' están activas, mandan sobre el resultado desde el instante en que se activan.
5. **Dibujar Q** cambiando **solo** en los flancos (o por las entradas asíncronas) y mantenerla constante en lo demás.

> ⚠️ **Errores frecuentes:** leer la entrada *después* del flanco en lugar de justo antes; hacer que Q cambie en la mitad del ciclo sin un flanco; y confundir el flanco de subida con el de bajada cuando el símbolo lleva burbuja.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de trazado</sub>
</div>

<br>

### 📝 Ejercicio 10.1: Latch frente a flip-flop con la misma señal

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un latch D (EN = CLK) y un flip-flop D de flanco de subida, ambos con Q inicial en <code>0</code>, reciben el mismo reloj y la misma señal D. Se pide determinar el valor de Q de cada uno al final de cada ciclo e indicar en qué ciclos difieren.
</div>

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| D (mitad baja) | 1 | 0 | 1 | 0 | 0 | 1 | 1 |
| D (mitad alta) | 0 | 1 | 1 | 0 | 1 | 0 | 1 |

- **Latch:** durante la mitad alta copia D, así que al final del ciclo vale lo mismo que D en la mitad alta.
- **Flip-flop:** captura D justo antes del flanco, es decir, el valor de la mitad baja.

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Q del latch | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| Q del flip-flop | 1 | 0 | 1 | 0 | 0 | 1 | 1 |
| ¿Difieren? | Sí | Sí | No | No | Sí | Sí | No |

<div align="center">
  <img src="../Imagenes/S8_ej10_1_latch_vs_FF.png" alt="Solución del ejercicio 10.1" width="650">
  <p><em>Figura: Solución del ejercicio 10.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> difieren en los ciclos 1, 2, 5 y 6, que son aquellos en los que las dos mitades de D son distintas.
</div>

### 📝 Ejercicio 10.2: ¿Qué flanco usa?

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un flip-flop JK con Q inicial en <code>0</code> recibe las entradas (J, K) de la tabla, con un valor en la mitad baja y otro en la mitad alta de cada ciclo. Se pide calcular Q después de cada ciclo si el disparo es por flanco de subida y si es por flanco de bajada.
</div>

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| (J, K) mitad baja | 10 | 00 | 11 | 01 | 10 | 11 |
| (J, K) mitad alta | 01 | 11 | 00 | 10 | 10 | 01 |

- **Flanco de subida:** se leen las entradas de la mitad baja (justo antes del flanco ↑).
- **Flanco de bajada:** se leen las entradas de la mitad alta (justo antes del flanco ↓).

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Q con flanco ↑ | 1 | 1 | 0 | 0 | 1 | 0 |
| Q con flanco ↓ | 0 | 1 | 1 | 1 | 1 | 0 |

<div align="center">
  <img src="../Imagenes/S8_ej10_2_flanco_subida_bajada.png" alt="Solución del ejercicio 10.2" width="750">
  <p><em>Figura: Solución del ejercicio 10.2: en rojo los flancos de subida y en azul los de bajada.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> con flanco ↑, Q = 1, 1, 0, 0, 1, 0. Con flanco ↓, Q = 0, 1, 1, 1, 1, 0.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🧪 Práctica APE 07: flip-flops y disparo por flanco (preinforme)

### 🎯 ¿Qué pide la guía según el sílabo?

La práctica consiste en simular flip-flops D y JK, verificar su respuesta ante flancos de subida y de bajada, comprobar el efecto de las entradas asíncronas y contrastar el latch con el flip-flop ante la misma señal. Se entrega el diseño previo y el informe en el formato institucional, contrastando lo que se predijo con lo que mide la simulación.

### 🔌 Circuito integrado 74LS74 (dos flip-flops D)

<div align="center">
  <img src="../Imagenes/S8_pines_74LS74.png" alt="Distribución de pines del 74LS74" width="400">
  <p><em>Figura: Distribución de pines del 74LS74 en vista superior. Conviene verificarla con la hoja de datos del fabricante.</em></p>
</div>

| Función | Pines (flip-flop 1) | Pines (flip-flop 2) |
|:---:|:---:|:---:|
| Dato D | 2 | 12 |
| Reloj CLK | 3 | 11 |
| Preajuste PRE' (activo en bajo) | 4 | 10 |
| Borrado CLR' (activo en bajo) | 1 | 13 |
| Salidas Q y Q' | 5 y 6 | 9 y 8 |
| Alimentación | VCC = 14 | GND = 7 |

> 📌 **Dato para el JK:** el 74LS74 se dispara por flanco de subida. Para flip-flops JK se puede usar el 74LS76 o el 74LS112, que se disparan por flanco de bajada; los pines se consultan en su hoja de datos.

### 🔮 Predicciones antes de simular (diseño previo)

| Experimento | Resultado esperado | Resultado medido en la simulación |
|:---|:---|:---|
| D con flanco de subida y D cambiando en el nivel alto | Q ignora el cambio y copia D solo en ↑ |  |
| JK con J = K = 1 y reloj | Q conmuta en cada flanco activo |  |
| Flanco de bajada en el JK | Q cambia en ↓, no en ↑ |  |
| CLR' = 0 con D = 1 y reloj activo | Q = 0 de inmediato y se ignora el reloj |  |
| PRE' = 0 con D = 0 y reloj activo | Q = 1 de inmediato y se ignora el reloj |  |
| Latch D y flip-flop D con la misma señal | El latch copia durante todo el nivel alto; el flip-flop solo en ↑ |  |

### 🛠️ Sugerencias para simular

- Se recomienda un reloj lento (por ejemplo, 1 Hz o un pulsador) para ver las transiciones, y después uno rápido para observar el cronograma.
- PRE' y CLR' se conectan a `1` cuando no se usan.
- Al comenzar, conviene aplicar un pulso a CLR' para partir de Q = 0.
- Para contrastar latch y flip-flop se usa el mismo reloj y la misma D, cambiando D mientras el reloj está en alto.
- Las diferencias entre lo previsto y lo observado se anotan y se explican, porque el sílabo lo valora de forma explícita.

### 📸 Capturas de la simulación

**Captura 1:** Flip-flop D con la señal D cambiando en el nivel alto del reloj.

<!-- Al guardar la captura como Imagenes/Sim_FF_D.png, se quitan las marcas de comentario de la línea siguiente.
<div align="center"><img src="../Imagenes/Sim_FF_D.png" alt="Flip-flop D con la señal D cambiando en el nivel alto del reloj" width="650"><p><em>Figura: Flip-flop D con la señal D cambiando en el nivel alto del reloj.</em></p></div>
-->

> 🖼️ *Espacio reservado para la captura `Sim_FF_D.png`.*

**Captura 2:** Flip-flop JK con J = K = 1 y reloj.

<!-- Al guardar la captura como Imagenes/Sim_FF_JK.png, se quitan las marcas de comentario de la línea siguiente.
<div align="center"><img src="../Imagenes/Sim_FF_JK.png" alt="Flip-flop JK con J = K = 1 y reloj" width="650"><p><em>Figura: Flip-flop JK con J = K = 1 y reloj.</em></p></div>
-->

> 🖼️ *Espacio reservado para la captura `Sim_FF_JK.png`.*

**Captura 3:** Efecto de PRE' y CLR'.

<!-- Al guardar la captura como Imagenes/Sim_Asincronas.png, se quitan las marcas de comentario de la línea siguiente.
<div align="center"><img src="../Imagenes/Sim_Asincronas.png" alt="Efecto de PRE' y CLR'" width="650"><p><em>Figura: Efecto de PRE' y CLR'.</em></p></div>
-->

> 🖼️ *Espacio reservado para la captura `Sim_Asincronas.png`.*

**Captura 4:** Latch D frente a flip-flop D con la misma señal.

<!-- Al guardar la captura como Imagenes/Sim_Latch_vs_FF.png, se quitan las marcas de comentario de la línea siguiente.
<div align="center"><img src="../Imagenes/Sim_Latch_vs_FF.png" alt="Latch D frente a flip-flop D con la misma señal" width="650"><p><em>Figura: Latch D frente a flip-flop D con la misma señal.</em></p></div>
-->

> 🖼️ *Espacio reservado para la captura `Sim_Latch_vs_FF.png`.*

**Observaciones y diferencias respecto a lo esperado:**

*(Pendiente de completar después de la simulación.)*

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 📋 Resumen de la semana

| Tema | Idea clave | Fórmula o regla |
|:---|:---|:---|
| Limitación del latch | Responde durante todo el nivel de EN y no en un instante | — |
| Disparo por flanco | Cambia solo en ↑ o en ↓; el símbolo lleva triángulo (y burbuja para ↓) | Maestro + esclavo |
| Flip-flop D | Copia D en el flanco | Q<sup>+</sup> = D |
| Flip-flop T | Conmuta si T = 1 | Q<sup>+</sup> = T ⊕ Q; con T = 1, f<sub>Q</sub> = f<sub>clk</sub>/2 |
| Flip-flop JK | Set, reset, conserva o conmuta; sin estado prohibido | Q<sup>+</sup> = J · Q' + K' · Q |
| Entradas asíncronas | PRE' y CLR' son activas en bajo, no esperan al reloj y tienen prioridad | PRE' = 0 → Q = 1; CLR' = 0 → Q = 0 |
| Tabla de excitación | Indica las entradas para pasar de Q a Q<sup>+</sup> | D = Q<sup>+</sup>; T = Q ⊕ Q<sup>+</sup>; JK con X |
| Conversión | Se añade lógica a las entradas | J = D, K = D' · J = K = T · D = T ⊕ Q |

### 🧰 Circuito resuelto de cada tipo estudiado

| Tipo | Circuito | Integrado | Ejercicios resueltos |
|:---:|:---:|:---:|:---:|
| Flip-flop D | Un D de flanco ↑ | 74LS74 | 3.1 y 3.2 |
| Flip-flop T | Un T con T = 1 o T variable | JK con J = K, o D con XOR | 4.1, 4.3 y 9.1 |
| Flip-flop JK | Un JK con J y K | 74LS76 o 74LS112 | 5.1 y 10.2 |
| Entradas asíncronas | PRE' y CLR' sobre un D | 74LS74 | 6.1 |
| Latch frente a flip-flop | Mismo D y mismo reloj en ambos | 74LS75 y 74LS74 | 10.1 |

### ⚖️ Latch frente a flip-flop

| Característica | Latch D | Flip-flop D |
|:---:|:---:|:---:|
| Sensible a | Nivel (EN = 1) | Flanco del reloj |
| La salida cambia | Durante todo el nivel activo | Solo en el instante del flanco |
| Estructura | 4 NAND | Dos latches (maestro-esclavo) |
| Uso típico | Retener un dato | Sistemas síncronos, contadores y registros |

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🧩 Ejercicios integradores

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Aplicación de varios temas de la semana</sub>
</div>

<br>

### 📝 Ejercicio 13.1: Reloj 555 y flip-flop T

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un temporizador NE555 en modo astable, con R1 = 1 kΩ, R2 = 47 kΩ y C = 3,3 µF, alimenta el reloj de un flip-flop T con T = 1 que enciende un LED. Se pide calcular la frecuencia del 555, la frecuencia del LED y el ciclo de trabajo del LED.
</div>

**Paso 1: frecuencia del 555.**

<div align="center">
<pre><code>f = 1,44 / [(R1 + 2·R2) · C]
f = 1,44 / (95 000 Ω · 3,3 µF) ≈ 4,59 Hz</code></pre>
</div>

**Paso 2: frecuencia del LED.** El flip-flop T divide entre 2.

<div align="center">
<pre><code>f<sub>LED</sub> = 4,59 Hz / 2 ≈ 2,30 Hz</code></pre>
</div>

**Paso 3: ciclo de trabajo.** La salida del 555 tiene un ciclo de (R1 + R2) / (R1 + 2·R2) = 48/95 ≈ 50,5 %, pero el flip-flop T con T = 1 entrega siempre un 50 %.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> el 555 oscila a unos 4,59 Hz y el LED parpadea a unos 2,30 Hz con un ciclo de trabajo del 50 %.
</div>

### 📝 Ejercicio 13.2: Sincronizar una señal asíncrona

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un botón, cuya señal no tiene relación con el reloj, debe leerse con un sistema de 10 MHz. Se usan dos flip-flops D en serie para reducir el riesgo de metaestabilidad. Se pide determinar el retardo mínimo y máximo con que el sistema ve el cambio del botón y explicar para qué sirve el segundo flip-flop.
</div>

**Paso 1:** se calcula el período del reloj.

<div align="center">
<pre><code>T = 1 / 10 MHz = 100 ns</code></pre>
</div>

**Paso 2:** el primer flip-flop captura el botón en el siguiente flanco, entre 0 y 100 ns después del cambio.

**Paso 3:** el segundo flip-flop copia la salida del primero un ciclo más tarde, lo que suma 100 ns.

**Paso 4:** ese ciclo adicional da tiempo para que la salida del primer flip-flop se estabilice, en caso de haber entrado en metaestabilidad.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> el sistema ve el cambio entre 100 ns y 200 ns después de pulsar (sin contar los retardos internos). El segundo flip-flop reduce la probabilidad de que un valor indeciso llegue al resto del circuito.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## ❓ Dudas Existentes

| N.º | Duda | Forma de resolverla (tutoría, lectura o práctica) | Resuelta |
|:---:|:---:|:---:|:---:|
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |
| 4 |  |  |  |
| 5 |  |  |  |

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🤖 Declaración de Uso de Inteligencia Artificial

| Campo | Detalle |
|:---|:---|
| Herramienta | Claude (Anthropic) |
| Finalidad | Apoyo en la redacción de explicaciones, adaptación a Markdown, revisión y resolución de ejercicios y elaboración o ajuste de diagramas de la semana 8. |
| Procedimiento de verificación aplicado por la estudiante | *(Pendiente de completar por la autora.)* |
| Partes elaboradas personalmente | *(Pendiente de completar por la autora.)* |

### 📚 Bibliografía

- Carpinelli, J. D. (2023). *An Animated Introduction to Digital Logic Design*. New Jersey Institute of Technology.
- Bégin, G. (2023). *Circuits logiques combinatoires et séquentiels*.
- Pedroni, V. A. (2020). *Circuit Design with VHDL*. The MIT Press.
- Sinche Cueva, L. D. (2026). Sílabo de Diseño de Circuitos. Universidad Nacional de Loja.
- Hojas de datos de los circuitos 74LS74, 74LS76, 74LS112 y 74LS75.

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

### Navegación

<div align="center">
  <a href="../Practicas/APE07_FlipFlops.pdf">
    <img src="https://img.shields.io/badge/📂%20%20%20%20VER%20PRÁCTICA%20APE%2007%20(PDF)%20%20%20%20-9C27B0?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Ver Práctica APE 07" height="45">
  </a>
</div>

<br>

<table border="0" cellspacing="10" cellpadding="10" align="center">
  <tr align="center">
    <td>
      <a href="./Semana_7.md">
        <img src="https://img.shields.io/badge/⬅️_SEMANA_7-2196F3?style=for-the-badge" alt="Ir a Semana 7">
      </a>
    </td>
    <td>
      <a href="#inicio">
        <img src="https://img.shields.io/badge/⬆️_SUBIR_AL_INICIO-4CAF50?style=for-the-badge" alt="Subir al inicio">
      </a>
    </td>
    <td>
      <a href="./Semana_9.md">
        <img src="https://img.shields.io/badge/SEMANA_9_➡️-4CAF50?style=for-the-badge" alt="Ir a Semana 9">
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



