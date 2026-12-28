<div align="right">
  <a href="#final">
    <img src="https://img.shields.io/badge/⬇️_IR_AL_FINAL-FF9800?style=for-the-badge" alt="Ir al final">
  </a>
</div>

<div align="center">
  <h1>⚡ ANÁLISIS DE LA LÓGICA SECUENCIAL ⚡</h1>
  <h3>Latches y señal de reloj: el circuito que recuerda</h3>
  <p><i>Unidad 2 • Semana 7 • Diseño de Circuitos Digitales</i></p>
</div>

---

# 🔀 Combinacional frente a la secuencial

| Pregunta clave | 🔵 Lógica Combinacional | 🟠 Lógica Secuencial |
| :--- | :---: | :---: |
| **Diagrama** | <img src="../Imagenes/combinacional.png" alt="Diagrama de circuito combinacional" width="220"> | <img src="../Imagenes/secuencial.png" alt="Diagrama de circuito secuencial" width="220"> |
| **¿Qué es?** | Un circuito que solo mira lo que pasa **ahora**. | Un circuito que mira lo que pasa **ahora** y también **lo que pasó antes**. |
| **¿Tiene memoria?** | **No.** No guarda nada. | **Sí.** Guarda datos (0 o 1). |
| **¿La salida vuelve a entrar?** | **No.** La señal va en una sola dirección: entra y sale. | **Sí.** Un cable regresa la salida hacia atrás para poder recordar el dato. |
| **¿Usa reloj?** | **No.** Reacciona al instante cuando cambias la entrada. | **Sí** (en la mayoría). Usa un pulso de reloj para marcar el ritmo de cuándo cambiar. |
| **¿Qué piezas usa?** | Solo compuertas lógicas (`AND`, `OR`, `NOT`, etc.). | Compuertas lógicas **+** bloques de memoria (*Latches* y *Flip-Flops*). |
| **Ejemplo de la vida real** | **Interruptor de luz común:** Si lo subes, prende; si lo bajas, apaga. No le importa cómo estaba antes. | **Botón *Power* del control de la TV:** El mismo botón sirve para prenderla si estaba apagada, o apagarla si estaba prendida. |
| **¿Dónde se usa?** | Sumadores, selectores de datos (`MUX`) y pantallas de 7 segmentos. | Contadores, cronómetros, registros y memorias. |

---

## 🔄 ¿Cómo se guarda el estado?

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Mecanismo de memoria:</strong><br>
  El estado se guarda mediante un <strong>lazo de realimentación</strong>: parte de la salida regresa a la entrada. De esta manera, el circuito se "escucha a sí mismo" y mantiene el dato sin olvidarlo.
</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889;">🧮 Capacidad de estados:</strong><br>
  Si un circuito guarda <strong><em>n</em> bits</strong>, puede representar <strong>2<sup>n</sup> estados distintos</strong>. Por ejemplo:
  <ul>
    <li>Con <strong>1 bit</strong> (<code>n = 1</code>): <code>2<sup>1</sup> = 2</code> estados (<code>0</code> o <code>1</code>).</li>
    <li>Con <strong>2 bits</strong> (<code>n = 2</code>): <code>2<sup>2</sup> = 4</code> estados (<code>00, 01, 10, 11</code>).</li>
    <li>Con <strong>3 bits</strong> (<code>n = 3</code>): <code>2<sup>3</sup> = 8</code> estados (<code>000</code> a <code>111</code>).</li>
  </ul>
</div>

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 1⚡</h3>
  <sub>Práctica de Lógica Combinacional vs. Secuencial</sub>
</div>

<br>

### 🔹 Ejercicio 1.1 · Clasificación de sistemas

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Clasifique cada sistema como <strong>combinacional</strong> o <strong>secuencial</strong> y justifique: 
</div>

<div align="center">

| Inciso | Sistema | ¿Recuerda el pasado? | Justificación directa | Tipo de circuito |
| :---: | :--- | :---: | :--- | :---: |
| **a)** | Comparador de dos números de 2 bits | ❌ No | Solo evalúa los dos números presentes en ese instante. | 🔵 **Combinacional** |
| **b)** | Semáforo peatonal con botón de solicitud | ✅ Sí | La luz de solicitud sigue encendida aunque ya se haya soltado el botón. | 🟠 **Secuencial** |
| **c)** | Decodificador BCD a 7 segmentos | ❌ No | Cada código binario siempre dibuja exactamente el mismo número. | 🔵 **Combinacional** |
| **d)** | Cerradura con clave `3 - 7 - 1` en orden | ✅ Sí | Importa la orden; debe recordar qué teclas ya fueron presionadas. | 🟠 **Secuencial** |
| **e)** | Interruptor de escalera que alterna la luz | ✅ Sí | Un mismo botón a veces enciende y a veces apaga según el estado previo. | 🟠 **Secuencial** |

</div>

<br>

---

### 🔹 Ejercicio 1.2 · Detectar memoria en una tabla de observaciones

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Se observó un sistema de una entrada <code>X</code> y una salida <code>Y</code> durante seis instantes: <code>X = 0, 1, 1, 0, 1, 1</code> e <code>Y = 0, 0, 1, 1, 1, 0</code>. <strong>Determinar si el sistema puede ser combinacional.</strong>
</div>

<div align="center">

| Instante | 1 | **2** | **3** | 4 | 5 | 6 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Entrada (`X`)** | `0` | **`1`** | **`1`** | `0` | `1` | `1` |
| **Salida (`Y`)** | `0` | **`0`** | **`1`** | `1` | `1` | `0` |

</div>

<br>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889;">🔎 Análisis rápido:</strong><br>
  Un circuito combinacional <strong>siempre</strong> entrega la misma salida cuando recibe la misma entrada. Sin embargo, si observas los instantes <strong>2 y 3</strong>, con la misma entrada (<code>X = 1</code>) la salida cambia de <code>0</code> a <code>1</code>. <em>(También ocurre lo mismo al comparar los instantes 1 y 4 con <code>X = 0</code>).</em>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <strong>No es combinacional.</strong> Como una misma entrada produce salidas diferentes según el momento, el sistema depende de su historia previa; por lo tanto, es <strong>secuencial</strong>.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## 🔄 Realimentación y biestables

### 🔗 Un lazo de inversores

#### 📘 Concepto:
Si conectamos la salida de un inversor a la entrada de otro, y la salida de este de vuelta a la entrada del primero, se forma un lazo.

<div align="center">
  <img src="../Imagenes/dos_inversores.png" alt="Lazo de dos inversores" width="500">
  <p><em>Figura: Lazo de dos inversores.</em></p>
</div>

Supongamos que el nodo A vale 1: el primer inversor produce 0, el segundo convierte ese 0 en 1 y devuelve un 1 al nodo. El valor que regresa coincide con el supuesto: el lazo es **consistente** y se sostiene solo. <br>

#### 🟢 Número de inversores PAR
Como el ejemplo anterior ***"dos inversores"*** el valor que regresa al nodo es el mismo por lo tanto el lazo es estable y hay **MEMORIA**.  
<div align="center">
  <img src="../Imagenes/par_inversores.png" alt="Lazo con número par de inversores" width="500">
  <p><em>Figura: Lazo con un número par de inversores (estable / memoria).</em></p>
</div>

#### 🔴 Número de inversores IMPAR
> **💡 Recordatorio: ¿Qué es un oscilador?**
>
> Es un circuito que **nunca se estabiliza** en un solo valor (0 o 1), sino que cambia constantemente de estado (de `0` a `1` y de `1` a `0`) generando una señal repetitiva de pulsos.
<br>
Con un número impar de inversores el número regresa invertido, de esta manera el nodo cambia cada que el valor da una vuelta y regresa otra vez, por lo tanto nunca se estabiliza: el ***circuito se convierte en un oscilador***. 
<div align="center">
  <img src="../Imagenes/impar_inversores.png" alt="Lazo con número impar de inversores" width="500">
  <p><em>Figura: Lazo con un número impar de inversores (oscilador).</em></p>
</div>

### 💾 Biestables y capacidad de memoria
La palabra **biestable** significa literalmente "dos estados estables" que son los que tiene un lazo par (el nodo vale 0 o vale 1) que almacena 1 bit. Mientras el lazo no se perturbe mantiene su valor guardado. <br>
Es por eso que para cambiar el dato de memoria se reemplaza los inversores (NOT) por compuertas lógicas que tengan una entrada extra (NOR o NAND). Una entrada sigue haciendo el lazo de realimentación para recordar, y la otra entrada sirve para meter órdenes desde afuera. <br>

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 2 ⚡</h3>
  <sub>Práctica de Realimentación, Consistencia y Capacidad de Memoria</sub>
</div>

<br>

### 🔹 Ejercicio 2.1 · Verificar la consistencia de un lazo

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  En un lazo de 4 inversores se supone que la entrada del primero vale <code>1</code>. Calcule el valor en la salida de cada inversor y decida si el supuesto es consistente. Repita con 5 inversores.
</div>

<div align="center">

| Lazo | Supuesto inicial | Recorrido paso a paso | Valor que regresa | ¿Coincide? | Resultado |
| :---: | :---: | :--- | :---: | :---: | :---: |
| **4 inversores (Par)** | `1` | `1 → 0 → 1 → 0 → 1` | **`1`** | ✅ Sí (Consistente) | 🟢 **Estable (Memoria)** |
| **5 inversores (Impar)** | `1` | `1 → 0 → 1 → 0 → 1 → 0` | **`0`** | ❌ No (Inconsistente) | 🔴 **Oscilador** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> Con <strong>4 inversores</strong> el lazo es estable (<strong>memoria</strong>). Con <strong>5 inversores</strong> no existe valor estable (<strong>oscilador</strong>).
</div>

<br>

---

### 🔹 Ejercicio 2.2 · Capacidad de almacenamiento

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  ¿Cuántos estados distintos puede guardar un banco de 6 biestables y cuántos bits son?
</div>

<div align="center">

| Dato | Cálculo / Explicación | Valor |
| :--- | :--- | :---: |
| **Capacidad en bits (<em>n</em>)** | Cada biestable almacena 1 bit (2 estados posibles) | **6 bits** |
| **Combinaciones (2<sup>n</sup>)** | <code>2 · 2 · 2 · 2 · 2 · 2 = 2<sup>6</sup></code> | **64 estados** |
| **Rango de valores** | Contando desde el cero | **`0` a `63`** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> Guarda <strong>6 bits</strong> y puede representar <strong>64 estados distintos</strong> (del <code>0</code> al <code>63</code>).
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

## 🔀 Compuertas NOR y NAND como inversores con interruptor

### 🎯 El valor dominante

En una compuerta hay un valor de entrada que **decide por sí solo** la salida, sin importar la otra entrada:

<div align="center">

| 🟠 Compuerta NOR | 🔵 Compuerta NAND |
| :---: | :---: |
| Basta un **`1`** para que la salida sea **`0`**. | Basta un **`0`** para que la salida sea **`1`**. |
| <img src="../Imagenes/NOR_1.png" alt="NOR con un 1: siempre da 0" width="260"> | <img src="../Imagenes/NAND_0.png" alt="NAND con un 0: siempre da 1" width="260"> |

</div>

<br>

> **💡 Valor de reposo**
>
> Por otro lado tenemos el valor de **reposo:** donde la compuerta deja pasar la otra entrada pero invertida.

<div align="center">

| 🟠 Compuerta NOR | 🔵 Compuerta NAND |
| :---: | :---: |
| Si la entrada es **`0`** revierte el valor de la otra entrada. | Si la entrada es **`1`** revierte el valor de la otra entrada. |
| <img src="../Imagenes/NOR_0.png" alt="NOR con un 0: invierte A" width="260"> | <img src="../Imagenes/NAND_1.png" alt="NAND con un 1: invierte A" width="260"> |

</div>

> [!NOTE]
> **Por qué importa**
>
> Reemplazar los inversores del lazo por NOR o NAND permite que una entrada de control, cuando se activa, **fuerce** la salida a un valor (escribir en la memoria) y, cuando está en reposo, deje que el lazo se sostenga solo (retener). Esa es la idea de los latches.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 3 ⚡</h3>
  <sub>Práctica de compuertas NOR y NAND como inversores con interruptor</sub>
</div>

<br>

### 🔹 Ejercicio 3.1 · Efecto de una entrada de control

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Complete la salida de cada compuerta (<code>A</code> es el dato, <code>X</code> es el control):<br>
  <strong>a)</strong> NOR con <code>X = 0</code>, <code>A = 1</code>; &nbsp;
  <strong>b)</strong> NOR con <code>X = 1</code>, <code>A = 0</code>; &nbsp;
  <strong>c)</strong> NAND con <code>X = 1</code>, <code>A = 0</code>; &nbsp;
  <strong>d)</strong> NAND con <code>X = 0</code>, <code>A = 1</code>.
</div>

<div align="center">

| Inciso | Compuerta | Control (`X`) | Dato (`A`) | Rol de `X` | Operación | Salida |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **a)** | **NOR** | `0` | `1` | Reposo (invierte `A`) | `NOR(0, 1)` | **`0`** *(invierte)* |
| **b)** | **NOR** | `1` | `0` | Dominante (fuerza `0`) | `NOR(1, 0)` | **`0`** *(forzada)* |
| **c)** | **NAND** | `1` | `0` | Reposo (invierte `A`) | `NAND(1, 0)` | **`1`** *(invierte)* |
| **d)** | **NAND** | `0` | `1` | Dominante (fuerza `1`) | `NAND(0, 1)` | **`1`** *(forzada)* |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <strong>a)</strong> <code>0</code> (invierte); &nbsp; <strong>b)</strong> <code>0</code> (forzada); &nbsp; <strong>c)</strong> <code>1</code> (invierte); &nbsp; <strong>d)</strong> <code>1</code> (forzada).
</div>

<br>

---

### 🔹 Ejercicio 3.2 · Un inversor con compuertas NAND

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Solo se dispone de un <strong>74LS00</strong> (4 compuertas NAND). Indique dos maneras de obtener un inversor.
</div>

<div align="center">

| Manera | Conexión | Expresión | Prueba con `A = 0` | Prueba con `A = 1` |
| :---: | :--- | :---: | :---: | :---: |
| **1** | Unir las dos entradas | `NAND(A, A) = A'` | `NAND(0, 0) = 1` | `NAND(1, 1) = 0` |
| **2** | Dejar una entrada fija en `1` (reposo) y usar la otra como dato | `NAND(A, 1) = A'` | `NAND(0, 1) = 1` | `NAND(1, 1) = 0` |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> Un inversor es una <strong>NAND</strong> con las entradas unidas o con una entrada conectada a <code>1</code>.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## 🔒 Latch SR con compuertas NOR

### 🛠️ Cómo está construido

Dos compuertas **NOR** se conectan **en cruz**: la salida de cada una regresa como entrada de la otra. Las dos entradas libres se llaman **`S`** (*Set*, poner a `1`) y **`R`** (*Reset*, poner a `0`), y las dos salidas son **`Q`** y **`Q'`**, que normalmente son complementarias (si una vale `1`, la otra vale `0`).

<div align="center">
  <img src="../Imagenes/NOR.png" alt="Latch SR con dos compuertas NOR" width="420">
  <p><em>Figura: Latch SR construido con dos compuertas NOR conectadas en cruz.</em></p>
</div>

---

### ⚙️ Cómo funciona

La clave para entender este circuito es recordar la regla de oro de la compuerta **NOR**: **un `1` es dominante (fuerza la salida a `0`)** y **un `0` es reposo (deja que actúe como inversor)**.

| Entrada `S` | Entrada `R` | Salida siguiente (`Q`) | Salida (`Q'`) | Acción | ¿Qué pasa por dentro? |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **`0`** | **`0`** | **`Q`** *(sin cambio)* | **`Q'`** | 🟣 **Memoria** | Ambas NOR están en reposo (`0`) y actúan como inversores; el lazo sostiene el último valor guardado. |
| **`1`** | **`0`** | **`1`** | **`0`** | 🟢 **Set** *(poner a 1)* | `S = 1` domina en la NOR inferior y fuerza `Q' = 0`. Ese `0` sube a la NOR superior junto con `R = 0`, generando `Q = 1`. |
| **`0`** | **`1`** | **`0`** | **`1`** | 🔴 **Reset** *(poner a 0)* | Por simetría, `R = 1` domina en la NOR superior y fuerza `Q = 0`. Ese `0` baja a la NOR inferior junto con `S = 0`, generando `Q' = 1`. |
| **`1`** | **`1`** | **`0`** | **`0`** | ⚠️ **Prohibido** | Los dos `1` dominantes obligan a ambas compuertas a dar **`Q = Q' = 0`**, rompiendo la regla de que son opuestas. *(Se evita porque al soltar ambos botones a la vez el estado queda impredecible)*. |

<br>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">🧮 Ecuación característica:</strong><br>
  Válida siempre que <code>S</code> y <code>R</code> nunca valgan <code>1</code> al mismo tiempo (es decir, <code>S · R = 0</code>):<br>
  <div align="center" style="font-size: 1.15em; margin: 8px 0;">
    <strong><code>Q<sup>+</sup> = S + R' · Q</code></strong>
  </div>
  <strong>Descripción:</strong> El nuevo valor (<code>Q<sup>+</sup></code>) será <code>1</code> si hay una orden de <strong>Set</strong> (<code>S = 1</code>), <em>o</em> si el circuito ya guardaba un <code>1</code> (<code>Q = 1</code>) y nadie pidió <strong>Reset</strong> (<code>R' = 1</code>).
</div>

> [!WARNING]
> **💡 Analogía:**
>
> Es como el interruptor de una sala con **dos botones**: uno **verde** que enciende (`S`) y uno **rojo** que apaga (`R`). La luz queda tal como la dejó el último botón; soltar los botones (`S = R = 0`) no la cambia.

> [!NOTE]
> **⏱️ Retardo de respuesta:**
>
> Después de un **Set**, primero cambia **`Q'`** (una compuerta, `1 · tₚd`) y luego ese cambio viaja para actualizar **`Q`** (otra compuerta, `1 · tₚd`). Por eso el latch se estabiliza por completo tras **`2 · tₚd`**.

---

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 4 ⚡</h3>
  <sub>Práctica de Latch SR con compuertas NOR</sub>
</div>

<br>

### 🔹 Ejercicio 4.1 · Arranque y paro de un motor

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Un motor se controla con un <strong>latch SR de compuertas NOR</strong>: el botón de <strong>arranque</strong> va a <code>S</code>, el de <strong>paro</strong> a <code>R</code> y el motor se conecta a <code>Q</code>. Los botones se pulsan en 9 intervalos según la tabla. Determine <code>Q</code> y <code>Q'</code> en cada intervalo y la acción que corresponde.
</div>

<div align="center">

| Intervalo | `S` *(arranque)* | `R` *(paro)* | `Q` *(motor)* | `Q'` | Acción |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | `0` | `1` | **`0`** | `1` | 🔴 Paro *(Reset)* |
| **2** | `1` | `0` | **`1`** | `0` | 🟢 Arranque *(Set)* |
| **3** | `1` | `0` | **`1`** | `0` | 🟢 Arranque sostenido |
| **4** | `0` | `0` | **`1`** | `0` | 🟣 Memoria *(motor sigue)* |
| **5** | `0` | `1` | **`0`** | `1` | 🔴 Paro *(Reset)* |
| **6** | `0` | `0` | **`0`** | `1` | 🟣 Memoria *(apagado)* |
| **7** | `1` | `0` | **`1`** | `0` | 🟢 Arranque *(Set)* |
| **8** | `0` | `0` | **`1`** | `0` | 🟣 Memoria *(encendido)* |
| **9** | `0` | `1` | **`0`** | `1` | 🔴 Paro *(Reset)* |

</div>

<div align="center">
  <img src="../Imagenes/Ejercicio_4.1.png" alt="Diagrama de tiempos del ejercicio 4.1" width="520">
  <p><em>Figura: Diagrama de tiempos — Solución del ejercicio 4.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <code>Q = 0, 1, 1, 1, 0, 0, 1, 1, 0</code> y <code>Q'</code> es su complemento. El motor está <strong>encendido</strong> en los intervalos <strong>2, 3, 4, 7 y 8</strong>
</div>

<br>

---

### 🔹 Ejercicio 4.2 · Verificar la ecuación característica

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Compruebe que <strong><code>Q<sup>+</sup> = S + R' · Q</code></strong> reproduce la tabla del latch SR con NOR para todas las combinaciones de <code>S</code>, <code>R</code> y <code>Q</code>.
</div>

<div align="center">

| `S` | `R` | `Q` *(actual)* | Evaluación: `S + R' · Q` | `Q` siguiente (`Q⁺`) | Observación |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `0` | `0 + 1 · 0 = 0` | **`0`** | 🟣 Memoria |
| `0` | `0` | `1` | `0 + 1 · 1 = 1` | **`1`** | 🟣 Memoria |
| `0` | `1` | `0` | `0 + 0 · 0 = 0` | **`0`** | 🔴 Reset |
| `0` | `1` | `1` | `0 + 0 · 1 = 0` | **`0`** | 🔴 Reset |
| `1` | `0` | `0` | `1 + 1 · 0 = 1` | **`1`** | 🟢 Set |
| `1` | `0` | `1` | `1 + 1 · 1 = 1` | **`1`** | 🟢 Set |
| `1` | `1` | `0` | *No aplica* | **`—`** | ⚠️ Prohibido |
| `1` | `1` | `1` | *No aplica* | **`—`** | ⚠️ Prohibido |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> La ecuación coincide con la tabla en las <strong>seis filas válidas</strong>. En las dos filas con <code>S = R = 1</code> el latch está en <strong>estado prohibido</strong>.
</div>

<br>

---

### 🔹 Ejercicio 4.3 · Tiempo de estabilización

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Cada compuerta NOR de un latch tarda <strong>12 ns</strong>. Con el latch en <code>Q = 0</code>, se aplica <code>S = 1</code> con <code>R = 0</code>. ¿En qué instante cambia <code>Q'</code> y en cuál <code>Q</code>?
</div>

<div align="center">

| Paso | Qué ocurre | Compuertas recorridas | Tiempo acumulado |
| :---: | :--- | :---: | :---: |
| **1°** | Con `S = 1`, la NOR de `Q'` tiene un `1` dominante: **`Q'` cae a `0`** | 1 compuerta | **`12 ns`** |
| **2°** | La NOR de `Q` recibe `R = 0` y `Q' = 0`, por lo que entrega **`Q = 1`** | 2 compuertas (`12 + 12`) | **`24 ns`** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <strong><code>Q'</code></strong> cambia a <code>0</code> a los <strong>12 ns</strong> y <strong><code>Q</code></strong> cambia a <code>1</code> a los <strong>24 ns</strong>.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## ⚠️ El estado prohibido y la carrera

### 🚫 Por qué existe

Cuando S y R son 1 a la vez, ambas compuertas NOR reciben un 1 dominante y sus salidas valen 0. Q y Q' dejan de ser complementarias, y eso rompe la propia definición de latch: Q' debía ser el inverso de Q. Mientras S y R sigan en 1 el circuito es estable, pero la situación es lógicamente inválida.

---

### 🏁 El problema real: soltar las entradas

El problema aparece al abandonar ese estado. Si S y R pasan a 0 **exactamente al mismo tiempo**, las dos compuertas ven a la vez que su entrada de control se relaja. Ambas intentan subir a 1, cada una reduce la condición de la otra, y el resultado final depende de pequeñas diferencias de retardo: es una **carrera** y el resultado es impredecible. Si en cambio una entrada se suelta antes, esa pierde y manda la que sigue activa.

<div align="center">

| Desde `S = R = 1` ... | 🟠 En el latch NOR | 🔵 En el latch NAND *(desde `S' = R' = 0`)* |
| :--- | :---: | :---: |
| Se suelta primero la entrada R (o R') | Queda `S = 1`: `Q = 1` | Queda `S' = 0`: `Q = 1` |
| Se suelta primero la entrada S (o S') | Queda `R = 1`: `Q = 0` | Queda `R' = 0`: `Q = 0` |
| Se sueltan a la vez | Indefinido | Indefinido |

</div>

<div align="center">
  <img src="../Imagenes/carrera_latch.png" alt="Diagrama de tiempos mostrando la condición de carrera al soltar S y R a la vez" width="460">
  <p><em>Figura: Condición de carrera al soltar ambas entradas simultáneamente.</em></p>
</div>

<br>

> [!CAUTION]
> **🛑 Regla de diseño**
>
> Se debe garantizar `S·R = 0` (o `S'·R'` siempre distinto de 0 en NAND) con el diseño del circuito de control, no confiando en que el usuario no pulse ambos botones.

---

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 5 ⚡</h3>
  <sub>Práctica de estado prohibido, carreras y lógica de prioridad</sub>
</div>

<br>

### 🔹 Ejercicio 5.1 · Soltar los botones en un latch NAND

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Un latch con NAND tiene <code>S' = R' = 0</code>. Determine <code>Q</code> en estos tres casos: a) <code>S'</code> pasa a 1 y <code>R'</code> sigue en 0; b) <code>R'</code> pasa a 1 y <code>S'</code> sigue en 0; c) ambos pasan a 1 a la vez.
</div>

<div align="center">

| Inciso | Estado resultante | Proceso | Respuesta |
| :---: | :---: | :--- | :---: |
| **a)** | `S' = 1`, `R' = 0` | Queda `S' = 1, R' = 0`: es la condición de reset, entonces `Q = 0`. | **`Q = 0`** |
| **b)** | `S' = 0`, `R' = 1` | Queda `S' = 0, R' = 1`: es la condición de set, entonces `Q = 1`. | **`Q = 1`** |
| **c)** | `S' = 1`, `R' = 1` | Los dos entran en memoria a la vez: carrera. | **indefinido** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> a) <code>Q = 0</code>; b) <code>Q = 1</code>; c) indefinido.
</div>

<br>

---

### 🔹 Ejercicio 5.2 · Evitar el estado prohibido con lógica de prioridad

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Se desea que un latch SR con NOR nunca reciba <code>S = R = 1</code> y que, si el usuario pulsa ambos botones (<code>s</code> y <code>r</code>), prevalezca el reset. Obtenga las ecuaciones de las entradas del latch y compruébelas.
</div>

* **Reset prioritario:** `R = r` (siempre pasa).
* **S solo pasa si `r` no está pulsado:** `S = s · r'`.
* **Comprobación:** `s = 1, r = 1 → S = 1·0 = 0, R = 1 → reset`. `s = 1, r = 0 → S = 1, R = 0 → set`. `s = 0, r = 1 → S = 0, R = 1 → reset`. `s = 0, r = 0 → memoria`.

<div align="center">

| `s` | `r` | `S` | `R` | Acción |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `0` | `0` | 🟣 Memoria |
| `1` | `0` | `1` | `0` | 🟢 Set |
| `0` | `1` | `0` | `1` | 🔴 Reset |
| `1` | `1` | `0` | `1` | 🔴 Reset (prioridad) |

</div>

<div align="center">
  <img src="../Imagenes/prioridad_reset.png" alt="Circuito de lógica de prioridad de reset antes del latch SR" width="460">
  <p><em>Figura: Circuito de protección con prioridad al reset (S = s · r', R = r).</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <code>S = s · r'</code> y <code>R = r</code>. Con ellas <code>S</code> y <code>R</code> nunca valen 1 a la vez.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## 🔁 Latch S'R' con compuertas NAND

### 🪞 La versión dual

Si el lazo se arma con **NAND** en lugar de NOR, el circuito hace lo mismo pero "al revés": las entradas son **activas en bajo**. El reposo es `S' = R' = 1` (cada NAND actúa como inversor) y un **`0`** es el valor dominante que fuerza la salida de esa compuerta a `1`.

<div align="center">
  <img src="../Imagenes/NAND_latch.png" alt="Latch S'R' con dos compuertas NAND" width="320">
  <p><em>Figura: Latch S'R' construido con dos compuertas NAND conectadas en cruz.</em></p>
</div>

<div align="center">

| `S'` | `R'` | Salida siguiente (`Q`) | Acción |
| :---: | :---: | :---: | :---: |
| `1` | `1` | **`Q`** *(sin cambio)* | 🟣 **Memoria** |
| `0` | `1` | **`1`** | 🟢 **Set** |
| `1` | `0` | **`0`** | 🔴 **Reset** |
| `0` | `0` | **`Q = Q' = 1`** | ⚠️ **Prohibido** |

</div>

> [!NOTE]
> **El apóstrofo importa**
>
> En `S'` y `R'` el orden se da con un `0`. Si los botones entregan `1` al pulsarse, hay que **invertirlos** antes del latch.

---

### 🧽 Aplicación: eliminar rebotes

Un interruptor mecánico, al cerrarse, **rebota**: el contacto toca y se separa varias veces en pocos milisegundos y genera pulsos falsos. Si un interruptor de dos posiciones se conecta a `S'` y `R'`, el **primer contacto** ya fija el estado. Los rebotes siguientes dejan `S' = R' = 1` (memoria) o repiten la misma orden, así que `Q` cambia **una sola vez**.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 6 ⚡</h3>
  <sub>Práctica de Latch S'R' con compuertas NAND</sub>
</div>

<br>

### 🔹 Ejercicio 6.1 · Pulsador sin rebotes

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Un interruptor de dos posiciones lleva <code>S'</code> a tierra en una posición y <code>R'</code> en la otra. Se pasa de la posición <code>R'</code> a la posición <code>S'</code> y el contacto <strong>rebota dos veces</strong>. Determine <code>Q</code>.
</div>

<div align="center">

| Intervalo | Qué pasa con el contacto | `S'` | `R'` | `Q` | Acción |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **1** | Posición inicial (`R'` a tierra) | `1` | `0` | **`0`** | 🔴 Reset |
| **2** | En el aire | `1` | `1` | **`0`** | 🟣 Memoria |
| **3** | Primer contacto con `S'` | `0` | `1` | **`1`** | 🟢 Set |
| **4** | Primer rebote | `1` | `1` | **`1`** | 🟣 Memoria |
| **5** | Segundo contacto | `0` | `1` | **`1`** | 🟢 Set |
| **6** | Segundo rebote | `1` | `1` | **`1`** | 🟣 Memoria |
| **7** | Contacto definitivo | `0` | `1` | **`1`** | 🟢 Set |

</div>

<div align="center">
  <img src="../Imagenes/Ejercicio_6.1.png" alt="Diagrama de tiempos del ejercicio 6.1" width="520">
  <p><em>Figura: Diagrama de tiempos — Solución del ejercicio 6.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <code>Q</code> pasa de <code>0</code> a <code>1</code> <strong>una sola vez</strong>, a pesar de tres contactos y dos rebotes.
</div>

<br>

---

### 🔹 Ejercicio 6.2 · Control de una bomba de agua

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Un tanque tiene dos sensores que entregan <code>0</code> cuando se activan: el de <strong>nivel bajo</strong> va a <code>S'</code> y el de <strong>nivel alto</strong> a <code>R'</code>. La bomba se conecta a <code>Q</code>. Determine el estado de la bomba y explique por qué el latch evita que se encienda y apague continuamente.
</div>

<div align="center">

| Intervalo | `S'` | `R'` | `Q` *(bomba)* | `Q'` | Acción |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | `0` | `1` | **`1`** | `0` | 🟢 Nivel bajo: enciende |
| **2** | `1` | `1` | **`1`** | `0` | 🟣 Nivel intermedio: memoria |
| **3** | `1` | `1` | **`1`** | `0` | 🟣 Nivel intermedio: memoria |
| **4** | `1` | `0` | **`0`** | `1` | 🔴 Nivel alto: apaga |
| **5** | `1` | `1` | **`0`** | `1` | 🟣 Memoria *(apagada)* |
| **6** | `1` | `1` | **`0`** | `1` | 🟣 Memoria *(apagada)* |
| **7** | `0` | `1` | **`1`** | `0` | 🟢 Nivel bajo: enciende |
| **8** | `1` | `1` | **`1`** | `0` | 🟣 Memoria *(encendida)* |

</div>

<div align="center">
  <img src="../Imagenes/Ejercicio_6.2.png" alt="Diagrama de tiempos del ejercicio 6.2" width="520">
  <p><em>Figura: Diagrama de tiempos — Solución del ejercicio 6.2.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> Bomba: <code>1, 1, 1, 0, 0, 0, 1, 1</code>. El latch recuerda la última orden, así que la bomba solo cambia en los <strong>extremos de nivel</strong> (histéresis) y no oscila en los niveles intermedios.
</div>

<br>

---

### 🔹 Ejercicio 6.3 · Botones activos en alto con un solo 74LS00

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Se dispone de dos botones que entregan <code>1</code> al pulsarse y de un solo <strong>74LS00</strong>. ¿Cómo se arma el latch y cuántas compuertas se usan?
</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">🔎 Análisis rápido:</strong><br>
  El latch NAND necesita entradas <strong>activas en bajo</strong>, así que cada botón debe invertirse antes de entrar.
</div>

<div align="center">

| Parte | Conexión | Compuertas NAND |
| :--- | :--- | :---: |
| **Latch** | Dos NAND en cruz | 2 |
| **Inversor de set** | Botón de set → NAND con entradas unidas → `S'` | 1 |
| **Inversor de reset** | Botón de reset → NAND con entradas unidas → `R'` | 1 |
| **Total** | Un solo circuito integrado 74LS00 | **4** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> Se usan las <strong>4 compuertas</strong> del 74LS00: 2 para el latch y 2 como inversores.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## 📥 Latch D

### 🤔 El problema del latch SR

El latch SR tiene **dos entradas que pueden contradecirse**. El latch D lo resuelve con una sola entrada de dato **`D`** y una entrada de habilitación **`EN`**. Antes del latch S'R' se ponen dos NAND de control:

* Con **`EN = 1`** producen `S' = D'` y `R' = D`, que nunca son `0` a la vez.
* Con **`EN = 0`** producen `S' = R' = 1` y el latch **retiene**.

<div align="center">
  <img src="../Imagenes/latch_D.png" alt="Latch D con cuatro compuertas NAND" width="480">
  <p><em>Figura: Latch D con 4 NAND (un 74LS00).</em></p>
</div>

<div align="center">

| `EN` | `D` | `Q` siguiente | Comportamiento |
| :---: | :---: | :---: | :---: |
| `0` | `X` | **`Q`** | 🟣 Retiene |
| `1` | `0` | **`0`** | 🔵 Transparente: copia `D` |
| `1` | `1` | **`1`** | 🔵 Transparente: copia `D` |

</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">🧮 Ecuación característica:</strong><br>
  <div align="center" style="font-size: 1.15em; margin: 8px 0;">
    <strong><code>Q<sup>+</sup> = EN · D + EN' · Q</code></strong>
  </div>
  <strong>Traducción simple:</strong> mientras <code>EN = 1</code> el latch es <strong>transparente</strong> (cualquier cambio de <code>D</code> llega a <code>Q</code> casi de inmediato). Al bajar <code>EN</code>, el último valor de <code>D</code> queda guardado.
</div>

> [!WARNING]
> **💡 Analogía:**
>
> Es una cámara que graba en directo mientras la luz roja está encendida (`EN = 1`) y que, al apagarla, deja en pantalla el último fotograma (retiene).

---

### 🧱 Expansión: registro de varios bits

Con **`n` latches D** que comparten la misma señal `EN` se forma un **registro de `n` bits**. En la práctica se usan circuitos integrados que ya traen varios: el **74LS75** incluye 4 latches y el **74LS373** incluye 8.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 7 ⚡</h3>
  <sub>Práctica de Latch D</sub>
</div>

<br>

### 🔹 Ejercicio 7.1 · Captura de una lectura de sensor

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Un latch D recibe <code>EN</code> y <code>D</code> durante 12 intervalos y su salida inicial es <code>Q = 1</code>. Determine <code>Q</code> en cada intervalo e indique en cuáles es transparente.
</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">🔎 Análisis rápido:</strong><br>
  Con <code>EN = 0</code> la salida no cambia; con <code>EN = 1</code> copia <code>D</code>.
</div>

<div align="center">

| Intervalo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EN`** | `0` | `1` | `1` | `0` | `1` | `0` | `0` | `1` | `1` | `0` | `1` | `0` |
| **`D`** | `0` | `0` | `1` | `1` | `1` | `0` | `1` | `0` | `1` | `1` | `0` | `0` |
| **`Q`** | `1` | `0` | `1` | `1` | `1` | `1` | `1` | `0` | `1` | `1` | `0` | `0` |

</div>

<div align="center">
  <img src="../Imagenes/Ejercicio_7.1.png" alt="Diagrama de tiempos del ejercicio 7.1" width="520">
  <p><em>Figura: Diagrama de tiempos — Solución del ejercicio 7.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <code>Q = 1, 0, 1, 1, 1, 1, 1, 0, 1, 1, 0, 0</code>. Es <strong>transparente</strong> en los intervalos <strong>2, 3, 5, 8, 9 y 11</strong>.
</div>

<br>

---

### 🔹 Ejercicio 7.2 · Verificar la ecuación del latch D

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Compruebe que <strong><code>Q<sup>+</sup> = EN · D + EN' · Q</code></strong> equivale a la tabla del latch D.
</div>

<div align="center">

| `EN` | `D` | `Q` *(actual)* | Evaluación: `EN · D + EN' · Q` | `Q⁺` | Observación |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `0` | `0 · 0 + 1 · 0 = 0` | **`0`** | 🟣 Retiene |
| `0` | `0` | `1` | `0 · 0 + 1 · 1 = 1` | **`1`** | 🟣 Retiene |
| `0` | `1` | `0` | `0 · 1 + 1 · 0 = 0` | **`0`** | 🟣 Retiene |
| `0` | `1` | `1` | `0 · 1 + 1 · 1 = 1` | **`1`** | 🟣 Retiene |
| `1` | `0` | `0` | `1 · 0 + 0 · 0 = 0` | **`0`** | 🔵 Copia `D` |
| `1` | `0` | `1` | `1 · 0 + 0 · 1 = 0` | **`0`** | 🔵 Copia `D` |
| `1` | `1` | `0` | `1 · 1 + 0 · 0 = 1` | **`1`** | 🔵 Copia `D` |
| `1` | `1` | `1` | `1 · 1 + 0 · 1 = 1` | **`1`** | 🔵 Copia `D` |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> La ecuación <strong>copia <code>D</code></strong> cuando <code>EN = 1</code> y <strong>conserva <code>Q</code></strong> cuando <code>EN = 0</code>, igual que la tabla en las 8 combinaciones.
</div>

<br>

---

### 🔹 Ejercicio 7.3 · Dimensionar un registro de 8 bits

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Se necesita guardar un byte con latches D. Calcule cuántas compuertas NAND y cuántos circuitos integrados harían falta con: <strong>a)</strong> compuertas 74LS00; <strong>b)</strong> 74LS75; <strong>c)</strong> 74LS373.
</div>

<div align="center">

| Inciso | Circuito integrado | Cálculo | Cantidad |
| :---: | :---: | :--- | :---: |
| **a)** | **74LS00** *(4 NAND)* | 8 bits × 4 NAND = 32 NAND; 32 / 4 = 8 | **8 integrados** |
| **b)** | **74LS75** *(4 latches)* | 8 / 4 = 2 | **2 integrados** |
| **c)** | **74LS373** *(8 latches)* | 8 / 8 = 1 | **1 integrado** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <strong>a)</strong> 32 NAND y 8 integrados; &nbsp; <strong>b)</strong> 2 integrados; &nbsp; <strong>c)</strong> 1 integrado.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## ⏰ La señal de reloj

### 📏 Qué es y cómo se mide

El **reloj** es una señal digital periódica que pasa de `0` a `1` y de `1` a `0` de forma regular. En los circuitos secuenciales sincrónicos marca **el instante en que se permite cambiar el estado**.

<div align="center">
  <img src="../Imagenes/senal_reloj.png" alt="Magnitudes de una señal de reloj" width="520">
  <p><em>Figura: Magnitudes de una señal de reloj.</em></p>
</div>

<div align="center">

| Magnitud | Símbolo | Definición | Fórmula |
| :--- | :---: | :--- | :---: |
| **Período** | `T` | Duración de un ciclo completo | `T = tH + tL` |
| **Frecuencia** | `f` | Ciclos por segundo (hertz) | `f = 1 / T` |
| **Ciclo de trabajo** | `D` | Porcentaje del período que está en alto | `D = tH / T × 100 %` |
| **Flancos** | — | Instantes de cambio: de subida (`0→1`) y de bajada (`1→0`) | — |

</div>

> [!NOTE]
> **Dato clave**
>
> Un ciclo de trabajo del 50 % se llama **onda cuadrada**. Los *flip-flops* de la semana siguiente reaccionan a un **flanco** concreto del reloj, por eso hay que identificarlos bien. Ojo: aquí `D` es el ciclo de trabajo, no la entrada del latch D.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 8 ⚡</h3>
  <sub>Práctica de señal de reloj</sub>
</div>

<br>

### 🔹 Ejercicio 8.1 · De los tiempos a la frecuencia

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Una señal permanece <strong>0,8 ms en alto</strong> y <strong>1,2 ms en bajo</strong>. Calcule <code>T</code>, <code>f</code> y <code>D</code>.
</div>

<div align="center">

| Dato | Cálculo | Valor |
| :--- | :--- | :---: |
| **Período (`T`)** | `0,8 + 1,2` | **2 ms** |
| **Frecuencia (`f`)** | `1 / 2 ms` | **500 Hz** |
| **Ciclo de trabajo (`D`)** | `0,8 / 2,0 × 100` | **40 %** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <code>T = 2 ms</code>, <code>f = 500 Hz</code>, <code>D = 40 %</code>.
</div>

<br>

---

### 🔹 Ejercicio 8.2 · De la frecuencia a los tiempos

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Un reloj de <strong>50 kHz</strong> tiene un ciclo de trabajo del <strong>25 %</strong>. Calcule <code>T</code>, <code>t<sub>H</sub></code> y <code>t<sub>L</sub></code>.
</div>

<div align="center">

| Dato | Cálculo | Valor |
| :--- | :--- | :---: |
| **Período (`T`)** | `1 / 50 000 Hz` | **20 µs** |
| **Tiempo en alto (`tH`)** | `0,25 × 20 µs` | **5 µs** |
| **Tiempo en bajo (`tL`)** | `20 µs − 5 µs` | **15 µs** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <code>T = 20 µs</code>, <code>t<sub>H</sub> = 5 µs</code>, <code>t<sub>L</sub> = 15 µs</code>.
</div>

<br>

---

### 🔹 Ejercicio 8.3 · Contar flancos

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Un contador cuenta cada <strong>flanco de subida</strong> de un reloj de <strong>4 Hz</strong>. ¿Cuántos conteos hace en 10 segundos y cuánto tarda en llegar a 100?
</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">🔎 Análisis rápido:</strong><br>
  Hay un flanco de subida por ciclo, es decir, <strong>4 por segundo</strong>.
</div>

<div align="center">

| Pregunta | Cálculo | Valor |
| :--- | :--- | :---: |
| **Conteos en 10 s** | `4 × 10` | **40 conteos** |
| **Tiempo para llegar a 100** | `100 / 4` | **25 s** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> Hace <strong>40 conteos</strong> en 10 s y llega a 100 en <strong>25 s</strong>.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## ⏱️ Tiempos que limitan a un latch

### 🛡️ Retardo y ventana de seguridad

Un latch real no es instantáneo ni ideal. Tres tiempos describen su comportamiento y su límite de uso:

| Tiempo | Nombre | ¿Qué significa? |
| :---: | :--- | :--- |
| **`tpd`** | Retardo de propagación | Lo que tarda la salida en reaccionar después de un cambio en la entrada. |
| **`tsu`** | Tiempo de establecimiento | Lo que `D` debe permanecer estable **antes** de que `EN` baje. |
| **`th`** | Tiempo de mantenimiento | Lo que `D` debe seguir estable **después** de que `EN` baje. |

<div align="center">
  <img src="../Imagenes/ventana_tiempos.png" alt="Ventana prohibida alrededor de la bajada de EN" width="520">
  <p><em>Figura: Ventana prohibida alrededor de la bajada de EN (aquí D cambia dentro de ella: violación).</em></p>
</div>

> [!CAUTION]
> **🛑 Metaestabilidad**
>
> Si `D` cambia dentro de la ventana `[EN − tsu, EN + th]` (donde `EN` es el instante en que baja), el latch no sabe qué valor guardar: la salida puede quedarse en un valor intermedio, ni `0` ni `1`, durante un tiempo impredecible. Es una falla difícil de depurar porque ocurre de forma intermitente.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 9 ⚡</h3>
  <sub>Práctica de tiempos de un latch</sub>
</div>

<br>

### 🔹 Ejercicio 9.1 · Ventana de estabilidad

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Un latch tiene <code>t<sub>su</sub> = 25 ns</code> y <code>t<sub>h</sub> = 3 ns</code>. <code>EN</code> baja en <code>t = 1200 ns</code>. ¿Cuáles de estos cambios de <code>D</code> son seguros: 1150, 1180, 1200 y 1210 ns?
</div>

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">🔎 Análisis rápido:</strong><br>
  La ventana empieza en <code>1200 − 25 = 1175 ns</code> y termina en <code>1200 + 3 = 1203 ns</code>.
</div>

<div align="center">

| Cambio de `D` | ¿Dónde cae? | Resultado |
| :---: | :---: | :---: |
| **1150 ns** | Antes de la ventana | ✅ Seguro |
| **1180 ns** | Dentro de la ventana | ❌ Viola `tsu` |
| **1200 ns** | Dentro de la ventana | ❌ Viola los tiempos |
| **1210 ns** | Después de la ventana | ✅ Seguro |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> La ventana va de <strong>1175 a 1203 ns</strong>. Son seguros <strong>1150 y 1210 ns</strong>; 1180 y 1200 ns violan los tiempos.
</div>

<br>

---

### 🔹 Ejercicio 9.2 · Tiempo mínimo antes de bajar EN

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  El dato <code>D</code> proviene de otro circuito que lo entrega <strong>40 ns</strong> después de su señal de disparo y el latch exige <code>t<sub>su</sub> = 20 ns</code>. ¿Cuánto debe esperarse, como mínimo, entre el disparo y la bajada de <code>EN</code>?
</div>

<div align="center">

| Paso | Qué ocurre | Tiempo acumulado |
| :---: | :--- | :---: |
| **1°** | El dato aparece después del disparo | **40 ns** |
| **2°** | Debe quedar estable antes de que `EN` baje (`40 + 20`) | **60 ns** |

</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-top: 12px;">
  <strong style="color: #146c43;">✅ Conclusión:</strong> <code>EN</code> debe bajar <strong>al menos 60 ns</strong> después del disparo de la fuente.
</div>

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

## ⏲️ Temporizador NE555 en modo astable

<div align="center">
  <img src="../Imagenes/NE555_real.jpg" alt="Circuito integrado NE555 real" width="400">
  <p><em>Figura 1: Temporizador NE555.</em></p>
</div>

> [!NOTE]
> **📘 Definición**<br>
> Los circuitos secuenciales necesitan una señal de reloj. Una forma sencilla de generarla es el **NE555 en modo astable**. *Astable* significa que **no tiene ningún estado estable**: su salida alterna sola entre 0 y 1, sin que nadie la toque.

---

### ⚙️ ¿Cómo funciona?

El circuito usa un condensador y dos resistencias. Dentro del integrado hay dos comparadores que vigilan la tensión del condensador: uno detecta **1/3** y el otro **2/3** de la alimentación (V<sub>cc</sub>).

| Fase | Qué pasa | Salida (pin 3) |
| :---: | :--- | :---: |
| **Carga** | El condensador se carga por R1 y R2 hasta llegar a 2/3 de V<sub>cc</sub> | `1` |
| **Descarga** | Al llegar a 2/3, el chip descarga el condensador por R2 hasta bajar a 1/3 de V<sub>cc</sub> | `0` |
| **Repetición** | Al llegar a 1/3, vuelve a empezar la carga | `1` |

<div align="center">
  <img src="../Imagenes/Grafica_NE555_astable.png" alt="Tensión del condensador y salida del 555" width="600">
  <p><em>Figura 2: Tensión del condensador (arriba) y salida del 555 (abajo).</em></p>
</div>

> [!TIP]
> **🏃 Analogía**<br>
> Se puede comparar con un tanque que se llena lento por una llave (R1 + R2) y se vacía por otra (R2). Cuando se llena hasta cierta marca, se abre el desagüe; cuando baja hasta la marca inferior, se vuelve a cerrar. Ese sube-y-baja repetido es el reloj.

---

### 🧮 Fórmulas

<div align="center">
<pre><code>t<sub>H</sub> = 0,693 · (R1 + R2) · C
t<sub>L</sub> = 0,693 · R2 · C
T = t<sub>H</sub> + t<sub>L</sub>        f = 1 / T = 1,44 / [(R1 + 2·R2) · C]
D = (R1 + R2) / (R1 + 2·R2) × 100 %</code></pre>
</div>

- El factor **0,693** es ln 2: el tiempo que tarda un condensador RC en ir entre 1/3 y 2/3 de V<sub>cc</sub>.
- El ciclo de trabajo **siempre es mayor que 50 %**, porque la carga pasa por más resistencia que la descarga.

---

### 🔌 Conexiones del NE555

| Pin | Nombre | Conexión en el astable |
| :---: | :--- | :--- |
| 1 | GND | Tierra |
| 2 | TRIG | Unido al pin 6 |
| 3 | OUT | **Salida de reloj** |
| 4 | RESET | A +5 V (si queda al aire puede reiniciarse solo) |
| 5 | CTRL | Condensador de 10 nF a tierra (reduce el ruido) |
| 6 | THR | Unido al pin 2 y al punto entre R2 y C |
| 7 | DIS | Punto entre R1 y R2 |
| 8 | VCC | +5 V |

**Montaje:** R1 va de +5 V al pin 7; R2 va del pin 7 al nodo de los pines 2 y 6; el condensador C va de ese nodo a tierra.

---

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 10⚡</h3>
  <sub>Práctica del NE555 astable</sub>
</div>

### Ejercicio 10.1: Calcular un astable

> [!IMPORTANT]
> **📋 Enunciado**<br>
> Un NE555 tiene **R1 = 2,2 kΩ**, **R2 = 22 kΩ** y **C = 470 nF**. Calcule t<sub>H</sub>, t<sub>L</sub>, T, f y D.

**Proceso:**

| Magnitud | Cálculo | Resultado |
| :---: | :--- | :---: |
| t<sub>H</sub> | 0,693 · (2,2 k + 22 k) · 470 n | **7,88 ms** |
| t<sub>L</sub> | 0,693 · 22 k · 470 n | **7,17 ms** |
| T | 7,88 + 7,17 | **15,05 ms** |
| f | 1 / 15,05 ms | **66,5 Hz** |
| D | 24,2 / 46,2 × 100 | **52,4 %** |

<div align="center">
  <img src="../Imagenes/Sim_NE555_Ejercicio_10_1.png" alt="Simulación del NE555 del ejercicio 10.1" width="600">
  <p><em>Figura 3: Simulación del NE555 con R1 = 2,2 kΩ, R2 = 22 kΩ y C = 470 nF.</em></p>
</div>

> [!TIP]
> **✅ Respuesta**<br>
> t<sub>H</sub> ≈ 7,88 ms, t<sub>L</sub> ≈ 7,17 ms, T ≈ 15,05 ms, **f ≈ 66,5 Hz** y D ≈ 52,4 %.

---

### Ejercicio 10.2: Diseñar un reloj de 1 kHz

> [!IMPORTANT]
> **📋 Enunciado**<br>
> Se desea un reloj de unos **1 kHz** con **C = 100 nF** y **R1 = 1 kΩ**. Obtenga R2, elija un valor comercial y calcule la frecuencia real.

**Proceso:**

1. R1 + 2·R2 = 1,44 / (f · C) = 1,44 / (1000 · 100 nF) = **14,4 kΩ**.
2. R2 = (14,4 k − 1 k) / 2 = **6,7 kΩ**.
3. Valor comercial más cercano: **6,8 kΩ**.
4. f real = 1,44 / [(1 k + 13,6 k) · 100 n] = **986 Hz**.

> [!TIP]
> **✅ Respuesta**<br>
> R2 = 6,8 kΩ (comercial). La frecuencia real es **≈ 986 Hz**.

---

### Ejercicio 10.3: Elegir el condensador

> [!IMPORTANT]
> **📋 Enunciado**<br>
> Con **R1 = 1 kΩ** y **R2 = 47 kΩ** se quiere una frecuencia de unos **5 Hz**. Halle C, elija un valor comercial y calcule la frecuencia que se obtiene.

**Proceso:**

1. C = 1,44 / [(R1 + 2·R2) · f] = 1,44 / (95 000 · 5) = **3,03 µF**.
2. Valor comercial: **3,3 µF**.
3. f real = 1,44 / (95 000 · 3,3 µF) = **4,59 Hz**.

> [!TIP]
> **✅ Respuesta**<br>
> Con C = 3,3 µF resulta **f ≈ 4,59 Hz**. Con 2,7 µF daría 5,6 Hz; la elección depende de la tolerancia que se acepte.

<br>

---

<div align="center">
  <sub>✦ • ✦ • ✦</sub>
</div>

---

## 📈 Método para trazar diagramas de tiempo

> [!NOTE]
> **📘 Definición**<br>
> Un **diagrama de tiempo** muestra cómo cambian varias señales a lo largo del tiempo. Es la herramienta principal para analizar circuitos secuenciales.

### 🪜 Procedimiento

Para trazar el diagrama de un latch con precisión, se deben seguir estos pasos:

| Paso | Qué hacer |
| :---: | :--- |
| **1** | Dividir el eje en **intervalos**: un trazo vertical cada vez que cambie cualquier entrada. |
| **2** | En cada intervalo, **anotar la combinación** de entradas. |
| **3** | Buscarla en la tabla del latch y decidir si es **set, reset, memoria o prohibido**. |
| **4** | Si es memoria, **repetir** el valor del intervalo anterior. Si no hay intervalo anterior, la salida es desconocida (`?`). |
| **5** | Dibujar **Q** y luego **Q'** como su complemento (salvo en el estado prohibido). |
| **6** | **Marcar** el estado prohibido y el intervalo posterior si hay una carrera. |

> [!WARNING]
> **⚠️ Error frecuente**<br>
> Olvidar que la memoria **no es "0"**. Cuando S = R = 0, la salida **conserva el valor anterior**, que puede ser 0 o 1.

---

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIO 11⚡</h3>
  <sub>Problema inverso: deducir las entradas</sub>
</div>

### Ejercicio 11.1

> [!IMPORTANT]
> **📋 Enunciado**<br>
> Un latch SR con compuertas NOR muestra **Q = 0, 0, 1, 1, 1, 0, 0, 1** en 8 intervalos. Proponga una secuencia de **S** y **R** que produzca esa salida.

**Proceso:**

- Para que Q valga **0** se necesita *reset* o *memoria* con Q anterior en 0.
- Para que Q valga **1** se necesita *set* o *memoria* con Q anterior en 1.

| Intervalo | Q deseada | Decisión | S | R |
| :---: | :---: | :--- | :---: | :---: |
| 1 | 0 | No hay valor previo: se fuerza con reset | 0 | 1 |
| 2 | 0 | Sigue en 0: memoria | 0 | 0 |
| 3 | 1 | Sube: set | 1 | 0 |
| 4 | 1 | Sigue en 1: memoria | 0 | 0 |
| 5 | 1 | Sigue en 1: memoria | 0 | 0 |
| 6 | 0 | Baja: reset | 0 | 1 |
| 7 | 0 | Sigue en 0: memoria | 0 | 0 |
| 8 | 1 | Sube: set | 1 | 0 |

<div align="center">
  <img src="../Imagenes/Diagrama_Tiempos_Ejercicio_11.png" alt="Diagrama de tiempos del ejercicio 11.1" width="650">
  <p><em>Figura 4: Solución del ejercicio 11.1.</em></p>
</div>

<div align="center">
  <img src="../Imagenes/Sim_Latch_NOR_Ejercicio_11.png" alt="Simulación del ejercicio 11.1" width="550">
  <p><em>Figura 5: Simulación en Logisim del ejercicio 11.1.</em></p>
</div>

> [!TIP]
> **✅ Respuesta**<br>
> **S = 0, 0, 1, 0, 0, 0, 0, 1** y **R = 1, 0, 0, 0, 0, 1, 0, 0**.<br>
> La solución **no es única**: cuando Q se mantiene en 0 puede usarse (S,R) = (0,0) o (0,1); cuando se mantiene en 1, (0,0) o (1,0).

## 📋 Resumen de la semana

| Tema | Idea clave | Fórmula o regla |
| :--- | :--- | :--- |
| Combinacional / secuencial | La secuencial recuerda mediante realimentación | Y = f(X) frente a Y = f(X, estado) |
| Lazo de inversores | Par: memoria. Impar: oscilador | T = 2·N·t<sub>pd</sub> |
| NOR / NAND | Valor dominante fuerza la salida; reposo invierte | NOR domina con 1; NAND domina con 0 |
| Latch SR (NOR) | Entradas activas en 1 | Q<sup>+</sup> = S + R'·Q, S·R = 0 |
| Latch S'R' (NAND) | Entradas activas en 0; reposo S' = R' = 1 | Prohibido con S' = R' = 0 |
| Estado prohibido | Q y Q' dejan de ser complementarias; al soltar a la vez hay carrera | Evitar con lógica de prioridad |
| Latch D | Transparente con EN = 1, retiene con EN = 0 | Q<sup>+</sup> = EN·D + EN'·Q |
| Reloj | Señal periódica con flancos | f = 1/T, D = t<sub>H</sub>/T × 100 % |
| Tiempos | t<sub>su</sub> y t<sub>h</sub> definen la ventana segura | Violarlos causa metaestabilidad |
| NE555 astable | Condensador entre 1/3 y 2/3 de V<sub>cc</sub> | f = 1,44 / [(R1 + 2R2)·C] |

---

## ❓ Dudas Existentes

Durante el desarrollo y análisis práctico de los circuitos secuenciales, latches y el temporizador NE555 de esta semana, quedaron planteadas las siguientes inquietudes puntuales:

- **Estado prohibido en físico:** En un latch real (`74LS00` o `74LS02`), al soltar ambas entradas a la vez, ¿siempre gana la misma compuerta por su retardo interno o el resultado cambia al azar?
- **Valor inicial al encender:** Cuando se energiza un latch por primera vez sin pulsar nada, ¿qué valor toma `Q` (`0` o `1`) antes de aplicar un *set* o *reset*?
- **Frecuencia real del NE555:** Al armar el astable en protoboard, ¿qué tanto varía la frecuencia medida respecto a la fórmula teórica por la tolerancia de los condensadores?
- **Pin `RESET` del NE555:** ¿Basta con conectar el pin 4 directamente a `+5 V` o conviene usar una resistencia para evitar ruido?

---

**🤖 Declaración de uso de Inteligencia Artificial**
>
> Por medio de la presente declaro que, para la elaboración de la guía correspondiente a la **Semana 7**, se han utilizado las herramientas de inteligencia artificial **Gemini** (inteligencia artificial generativa, modelo de lenguaje multimodal de Google, versión **Gemini 2.5 Pro**) y **Claude** (inteligencia artificial generativa, modelo de lenguaje de Anthropic, versión **Claude 3.7 Sonnet**) como apoyo en la investigación, redacción, estructuración y creación del código Markdown y HTML del documento, así como para la generación de algunas de las imágenes ilustrativas presentadas en el cuaderno.
>
> Asimismo, se deja constancia de que dichas herramientas fueron empleadas para apoyar en la redacción de los encabezados de los ejercicios propuestos; sin embargo, su resolución completa ha sido realizada íntegramente por mi persona. De igual forma, todo el contenido técnico, las imágenes y los resultados han sido revisados, adaptados y verificados bajo mi propia responsabilidad.

---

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
