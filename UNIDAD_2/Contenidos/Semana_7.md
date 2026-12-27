<div align="right">
  <a href="#navegación">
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
| **d)** | Cerradura con clave `3 - 7 - 1` en orden | ✅ Sí | Importa el orden; debe recordar qué teclas ya fueron presionadas. | 🟠 **Secuencial** |
| **e)** | Interruptor de escalera que alterna la luz | ✅ Sí | Un mismo botón a veces enciende y a veces apaga según el estado previo. | 🟠 **Secuencial** |

</div>

<br>

---

### 🔹 Ejercicio 1.2 · Detectar memoria en una tabla de observaciones

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Encabezado:</strong><br>
  Se observó un sistema de una entrada <code>X</code> y una salida <code>Y</code> durante seis instantes: <code>X = 0, 1, 1, 0, 1, 1</code> e <code>Y = 0, 0, 1, 1, 1, 0</code>. <strong>Determine si el sistema puede ser combinacional.</strong>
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

