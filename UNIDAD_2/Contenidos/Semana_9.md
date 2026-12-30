<a name="inicio"></a>

<div align="right">
  <a href="#final"><img src="https://img.shields.io/badge/⬇️_IR_AL_FINAL-FF9800?style=for-the-badge" alt="Ir al final"></a>
</div>

<div align="center">
  <h1>⚡ MÁQUINAS DE ESTADOS FINITOS ⚡</h1>
  <p><i>Unidad 2 • Semana 9 • Diseño de Circuitos Digitales</i></p>
</div>

---

## 🧠 De los flip-flops al sistema: la idea de estado

### 📌 ¿Qué es un estado?

<div style="background-color: #f0f7ff; border-left: 5px solid #0066cc; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #004c99; font-size: 1.05em;">📘 Definición:</strong><br>
  Un flip-flop guarda 1 bit. Un conjunto de <em>n</em> flip-flops guarda <em>n</em> bits, y esa combinación de bits es el <strong>estado</strong> del sistema: un resumen de todo lo que el circuito necesita recordar de su pasado para decidir qué hacer a continuación.
</div>

<div align="center">
<pre><code>Número de estados posibles = 2<sup>n</sup></code></pre>
</div>

| Flip-flops (n) | Combinaciones | Estados posibles (2<sup>n</sup>) |
|:---:|:---:|:---:|
| 1 | 0, 1 | 2 |
| 2 | 00, 01, 10, 11 | 4 |
| 3 | 000 a 111 | 8 |

### 🔄 Uso de flip-flops

Ahora se usan las flip-flops como **bloques para construir sistemas completos**: un controlador, un detector o un contador.

| 🏷️ Concepto | 📖 Explicación |
|:---|:---|
| <span style="color: #0066cc;"><strong>Circuito secuencial síncrono</strong></span> | Todos sus flip-flops comparten el mismo reloj y cambian en el mismo instante. |
| <span style="color: #6f42c1;"><strong>Máquina de estados finitos (FSM)</strong></span> | Modelo de un circuito que recuerda un resumen de su pasado en un número limitado de estados y cambia de uno a otro según sus entradas y el reloj para producir una salida. |

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS 1 ⚡</h3>
  <sub>Práctica de estados y flip-flops</sub>
</div>

<br>

### 📝 Ejercicio 1.1: Cuántos flip-flops hacen falta

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide determinar el número mínimo de flip-flops para representar: a) 6 estados; b) 20 estados; c) 33 estados; d) 64 estados.
</div>

Se busca el **menor** valor de *n* que cumpla 2<sup>n</sup> ≥ N, donde N es el número de estados.

| Inciso | Estados (N) | Comprobación | n |
|:---:|:---:|:---:|:---:|
| a | 6 | 2<sup>2</sup> = 4 no alcanza; 2<sup>3</sup> = 8 sí | 3 |
| b | 20 | 2<sup>4</sup> = 16 no alcanza; 2<sup>5</sup> = 32 sí | 5 |
| c | 33 | 2<sup>5</sup> = 32 no alcanza; 2<sup>6</sup> = 64 sí | 6 |
| d | 64 | 2<sup>6</sup> = 64 alcanza exactamente | 6 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> a) 3; b) 5; c) 6; d) 6 flip-flops.
</div>

### 📝 Ejercicio 1.2: Qué recuerda cada sistema

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Para cada sistema, se pide indicar qué información mínima constituye su estado: a) un contador de personas en un museo; b) una cerradura que exige teclear 3 dígitos seguidos; c) un semáforo peatonal que atiende botones.
</div>

En cada caso se responde la misma pregunta: **¿qué se debe recordar del pasado para decidir lo que sigue?**

| Sistema | Información que se recuerda |
|:---|:---|
| a) Contador de museo | Cuántas personas hay dentro. |
| b) Cerradura de 3 dígitos | Cuántos dígitos correctos seguidos se han tecleado (0, 1, 2 o 3). |
| c) Semáforo peatonal | La fase actual (verde, amarillo o rojo) y si hay una solicitud pendiente. |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> a) el número de personas; b) el número de aciertos consecutivos; c) la fase y la solicitud pendiente.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## ⚙️ Modelo de una máquina de estados: Moore y Mealy

### 🧩 Partes de una máquina de estados

<div align="center">
  <img src="../Imagenes/S9_estructura_secuencial.png" alt="Estructura de un circuito secuencial síncrono" width="750">
  <p><em>Figura: Estructura general de un circuito secuencial síncrono.</em></p>
</div>

| 🏷️ Parte | 📖 Explicación |
|:---|:---|
| <span style="color: #d97706;"><strong>Registro de estado</strong></span> | Son los flip-flops. Guardan el estado actual y lo actualizan en cada flanco de reloj. |
| <span style="color: #0066cc;"><strong>Lógica de estado siguiente</strong></span> | Circuito combinacional que, con el estado actual y las entradas X, calcula qué deben recibir las entradas de los flip-flops (D, T, o J y K). |
| <span style="color: #198754;"><strong>Lógica de salida</strong></span> | Circuito combinacional que produce la salida Z. |

### ⚖️ Moore y Mealy

La diferencia entre los dos modelos está **solo en la lógica de salida**.

| Característica | Modelo de Moore | Modelo de Mealy |
|:---|:---|:---|
| La salida depende de | Solo del estado: Z = f(Q) | Del estado y de la entrada: Z = f(Q, X) |
| Dónde se escribe en el diagrama | Dentro del estado | Sobre cada flecha (X/Z) |
| Cuándo cambia la salida | Tras un flanco, junto con el estado | En cuanto cambia X, sin esperar el flanco |
| Número de estados | Normalmente más | Normalmente menos |
| Ventaja | Salida estable, sin ruidos | Respuesta más rápida y menos flip-flops |

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de Moore y Mealy</sub>
</div>

<br>

### 📝 Ejercicio 2.1: Moore o Mealy según la descripción

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide clasificar cada salida: a) el motor de un portón se enciende cuando el sistema está en la fase «abriendo»; b) la alarma suena si el sistema está armado y el sensor marca intrusión en ese instante; c) un indicador muestra «bloqueado» mientras la máquina está en el estado de bloqueo; d) una señal se activa cuando el estado es «par» y la entrada vale 1.
</div>

**Pregunta clave:** ¿la salida depende solo del estado, o también de la entrada?

| Inciso | La salida depende de | Modelo |
|:---:|:---:|:---:|
| a | Solo del estado (abriendo) | Moore |
| b | Estado (armado) y entrada (sensor) | Mealy |
| c | Solo del estado (bloqueo) | Moore |
| d | Estado (par) y entrada | Mealy |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> a) Moore; b) Mealy; c) Moore; d) Mealy.
</div>

### 📝 Ejercicio 2.2: Identificar el modelo en una tabla de estados

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide clasificar las tablas A y B como de Moore o de Mealy.
</div>

**Tabla A:** tiene una columna Z propia, con una sola salida por estado.

| Estado | X=0 | X=1 | Z |
|:---:|:---:|:---:|:---:|
| S0 | S0 | S1 | 0 |
| S1 | S2 | S1 | 0 |
| S2 | S0 | S1 | 1 |

**Tabla B:** cada celda indica estado siguiente / salida.

| Estado | X=0 | X=1 |
|:---:|:---:|:---:|
| S0 | S0 / 0 | S1 / 0 |
| S1 | S2 / 0 | S1 / 1 |
| S2 | S0 / 1 | S1 / 0 |

En la tabla A la salida no depende de X. En la tabla B hay una salida para cada combinación de estado y entrada, así que sí depende de X.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> la tabla A es de Moore y la tabla B es de Mealy.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🗺️ Diagrama de estados y tabla de estados

### 👀 ¿Cómo se lee un diagrama de estados?

<div style="background-color: #f8f9fa; border-left: 5px solid #6f42c1; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #4c2889; font-size: 1.05em;">⚙️ Elementos del diagrama</strong><br>
  <ul>
    <li><strong>Círculo:</strong> representa un estado.</li>
    <li><strong>Flecha:</strong> representa una transición, que ocurre en el flanco de reloj. Su etiqueta indica la entrada que la provoca.</li>
    <li><strong>Lazo:</strong> flecha que sale y vuelve al mismo estado; significa que con esa entrada el sistema se queda donde está.</li>
    <li><strong>Moore:</strong> la salida se escribe dentro del círculo.</li>
    <li><strong>Mealy:</strong> la salida se escribe en la flecha con el formato X/Z (entrada / salida).</li>
  </ul>
</div>

<div align="center">
  <img src="../Imagenes/S9_diagrama_mealy_3_estados.png" alt="Diagrama de Mealy de tres estados" width="550">
  <p><em>Figura: Diagrama de Mealy de tres estados: cada flecha lleva X/Z.</em></p>
</div>

### 📋 De diagrama a tabla de estados

La tabla de estados contiene la misma información: **una fila por estado** y, para cada valor de la entrada, el estado siguiente (y la salida, en Mealy). Es el puente entre el dibujo y las ecuaciones, porque de ella salen las tablas de excitación y los mapas de Karnaugh.

> 💡 **Regla de control:** de cada estado debe salir exactamente una flecha por cada valor posible de las entradas.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de diagramas y tablas</sub>
</div>

<br>

### 📝 Ejercicio 3.1: Del diagrama a la tabla y a la traza

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Para el diagrama de Mealy anterior, se pide obtener la tabla de estados y determinar los estados y las salidas para la entrada X = 1, 1, 0, 0, 1, 0, partiendo de S0.
</div>

**Paso 1: leer las flechas de cada estado y formar la tabla.**

| Estado | X=0 (siguiente / Z) | X=1 (siguiente / Z) |
|:---:|:---:|:---:|
| S0 | S0 / 0 | S1 / 0 |
| S1 | S2 / 0 | S1 / 1 |
| S2 | S0 / 1 | S1 / 0 |

**Paso 2: hacer la traza.** En cada ciclo se sigue la flecha que corresponde al valor de X.

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 1 | 1 | 0 | 0 | 1 | 0 |
| Estado actual | S0 | S1 | S1 | S2 | S0 | S1 |
| Z | 0 | 1 | 0 | 1 | 0 | 0 |
| Estado siguiente | S1 | S1 | S2 | S0 | S1 | S2 |

Para el cronograma se usa la asignación S0 = 00, S1 = 01 y S2 = 10 (Q1 Q0).

<div align="center">
  <img src="../Imagenes/S9_ej3_1_traza.png" alt="Traza del ejercicio 3.1" width="650">
  <p><em>Figura: Traza del ejercicio 3.1.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> los estados actuales son S0, S1, S1, S2, S0, S1; la salida es Z = 0, 1, 0, 1, 0, 0 y el sistema termina en S2.
</div>

### 📝 Ejercicio 3.2: De un enunciado a un diagrama

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Una puerta automática tiene dos estados: cerrada (C) y abierta (A). Un sensor P vale 1 cuando detecta a una persona. En cada flanco de reloj, la puerta se abre si P = 1 y se cierra si P = 0. El motor de apertura está encendido solo en el estado A. Se pide obtener el diagrama, la tabla, el número de flip-flops y la ecuación de entrada.
</div>

**Paso 1: estados y modelo.** C tiene Z = 0 y A tiene Z = 1. Como la salida depende solo del estado, es un modelo de **Moore**.

**Paso 2: transiciones.** Desde cualquier estado, P = 1 lleva a A y P = 0 lleva a C. El diagrama queda así:

<div align="center">
<pre><code>C (Z=0) ── P=1 ──► A (Z=1)
A (Z=1) ── P=0 ──► C (Z=0)
Lazos:  C con P=0   ·   A con P=1</code></pre>
</div>

**Paso 3: tabla de estados.**

| Estado | P=0 | P=1 | Z |
|:---:|:---:|:---:|:---:|
| C (Q = 0) | C | A | 0 |
| A (Q = 1) | C | A | 1 |

**Paso 4: flip-flops y ecuaciones.** Con 2 estados se necesita 1 flip-flop. Se asigna C = 0 y A = 1. El estado siguiente siempre es igual a P.

<div align="center">
<pre><code>D = P
Z = Q</code></pre>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> se necesita un flip-flop D, con D = P y Z = Q.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🪜 Procedimiento de diseño de un circuito secuencial síncrono

### 🔢 Los seis pasos

| Paso | Qué se hace | Resultado |
|:---|:---|:---|
| 1 | Entender el requerimiento y dibujar el diagrama de estados (decidir Moore o Mealy). | Diagrama |
| 2 | Pasar el diagrama a tabla de estados. | Tabla de estados |
| 3 | Asignar un código binario a cada estado. | Tabla con bits |
| 4 | Con la tabla de excitación del flip-flop elegido, obtener las entradas (D, T o J, K) de cada transición. | Tabla de excitación |
| 5 | Simplificar con mapas de Karnaugh las ecuaciones de entrada y de salida. | Ecuaciones |
| 6 | Dibujar el circuito, simularlo y verificar cada transición. | Circuito verificado |

### 🔍 Detalles que conviene dominar

<div align="center">
<pre><code>Número de flip-flops:  n = ⌈log<sub>2</sub> N⌉
Combinaciones sin usar:  2<sup>n</sup> − N</code></pre>
</div>

El símbolo ⌈ ⌉ indica que el resultado se redondea hacia arriba. Por ejemplo, con N = 3 estados hacen falta 2 flip-flops y queda 1 combinación sin usar.

- **Estados no usados:** sus filas se marcan con X (indiferente) y se aprovechan en los mapas de Karnaugh para simplificar.
- **Elección del flip-flop:** con D las ecuaciones son directas (D = Q<sup>+</sup>); con T o JK suelen quedar más simples cuando hay conmutación.
- **Asignación de estados:** distintas asignaciones dan ecuaciones distintas y no hay una regla única. Si los estados vecinos difieren en un solo bit, la lógica suele simplificarse.
- **Reinicio:** el circuito debe poder llevarse a un estado inicial conocido con CLR' o PRE'.

> ⚠️ **Cómo evitar errores:** después del paso 5 se comprueban las ecuaciones en cada fila de la tabla de estados. Después del paso 6 se verifica en la simulación **cada** transición, no solo algunas.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica del procedimiento</sub>
</div>

<br>

### 📝 Ejercicio 4.1: Flip-flops y estados sin usar

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Para cada máquina, se pide indicar cuántos flip-flops se necesitan y cuántas combinaciones quedan sin usar: a) 5 estados; b) 9 estados; c) 12 estados; d) 8 estados.
</div>

| Inciso | N | n = ⌈log<sub>2</sub> N⌉ | Sin usar (2<sup>n</sup> − N) |
|:---:|:---:|:---:|:---:|
| a | 5 | 3 | 8 − 5 = 3 |
| b | 9 | 4 | 16 − 9 = 7 |
| c | 12 | 4 | 16 − 12 = 4 |
| d | 8 | 3 | 8 − 8 = 0 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> a) 3 flip-flops y 3 sin usar; b) 4 y 7; c) 4 y 4; d) 3 y 0.
</div>

### 📝 Ejercicio 4.2: Contador Gray con flip-flops T

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se desea un circuito que recorra 00 → 01 → 11 → 10 → 00 (código Gray). Con flip-flops T, se pide obtener las entradas T1 y T0 de cada estado y sus ecuaciones.
</div>

En un flip-flop T, **T = Q ⊕ Q<sup>+</sup>**: vale 1 solo cuando el bit cambia. Se compara bit a bit cada estado con el siguiente.

| Estado Q1 Q0 | Siguiente | T1 | T0 |
|:---:|:---:|:---:|:---:|
| 00 | 01 | 0 | 1 |
| 01 | 11 | 1 | 0 |
| 11 | 10 | 0 | 1 |
| 10 | 00 | 1 | 0 |

- **T1** vale 1 en 01 y 10, es decir, cuando Q1 y Q0 son distintos.
- **T0** vale 1 en 00 y 11, es decir, cuando Q1 y Q0 son iguales.

<div align="center">
<pre><code>T1 = Q1 ⊕ Q0
T0 = (Q1 ⊕ Q0)'</code></pre>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> T1 = Q1 ⊕ Q0 y T0 = (Q1 ⊕ Q0)'. El circuito se resuelve con una compuerta XOR y un inversor.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🔢 Ejemplo guiado: detector de paridad (Moore)

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Detector de paridad</sub>
</div>

<br>

### 📝 Ejercicio 5.1: Detector de paridad de unos

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un enlace serie envía un bit X en cada ciclo de reloj. Se quiere un circuito que ponga Z = 1 cuando el número de unos recibidos sea impar. Se pide diseñarlo con un flip-flop T, verificarlo y trazar la salida para X = 1, 0, 1, 1, 0, 1, 1, 1.
</div>

**Paso 1: estados.** Basta recordar si la cantidad de unos es par (P) o impar (I). Z depende solo del estado, así que es un modelo de Moore: P tiene Z = 0 e I tiene Z = 1.

<div align="center">
  <img src="../Imagenes/S9_ej5_1_diagrama_paridad.png" alt="Diagrama de estados del detector de paridad" width="500">
  <p><em>Figura: Diagrama de estados del detector de paridad (Moore).</em></p>
</div>

**Paso 2: tabla de estados.** Un 1 cambia la paridad y un 0 la conserva.

| Estado | X=0 | X=1 | Z |
|:---:|:---:|:---:|:---:|
| P | P | I | 0 |
| I | I | P | 1 |

**Paso 3: asignación.** 2 estados requieren 1 flip-flop: P = 0 e I = 1.

**Paso 4: excitación con T.** Se aplica T = Q ⊕ Q<sup>+</sup>.

| Q (estado) | X | Q<sup>+</sup> | T | Z |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 |

**Paso 5: ecuaciones.** La columna T es igual a X, así que no hace falta Karnaugh.

<div align="center">
<pre><code>T = X
Z = Q</code></pre>
</div>

**Paso 6: circuito.** Un flip-flop T cuya entrada T es X y cuya salida Q es Z. No necesita compuertas. Con un flip-flop D se obtendría D = Q ⊕ X.

**Verificación.** La salida de cada ciclo refleja los bits recibidos **antes** de ese ciclo, porque el bit actual se registra en el siguiente flanco.

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 1 |
| Estado | P | I | I | P | I | I | P | I |
| Z | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |

Después del octavo bit se han recibido 6 unos, por lo que el estado vuelve a ser P y Z queda en 0.

<div align="center">
  <img src="../Imagenes/S9_ej5_1_traza_paridad.png" alt="Traza del detector de paridad" width="650">
  <p><em>Figura: Traza del detector de paridad. Los números rojos identifican cada ciclo.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> T = X y Z = Q: un flip-flop T conectado directamente a la entrada es un detector de paridad de unos.
</div>

### 📝 Ejercicio 5.2: Paridad par

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide modificar el diseño anterior para que Z = 1 cuando el número de unos sea <strong>par</strong> (incluido cero) y obtener Z para X = 1, 0, 1, 1, 0, 1, 1, 1.
</div>

Los estados y las transiciones no cambian; solo cambia la salida: Z vale 1 en P y 0 en I. Como Q = 0 en P y Q = 1 en I, la salida es el complemento de Q.

<div align="center">
<pre><code>Z = Q'</code></pre>
</div>

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Z impar (anterior) | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| Z par = Q' | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Z = Q' = 1, 0, 0, 1, 0, 0, 1, 0.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🎯 Ejemplo guiado: dos unos seguidos (Mealy)

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Detector «11» de Mealy</sub>
</div>

<br>

### 📝 Ejercicio 6.1: Detector de dos unos consecutivos

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se quiere un circuito que ponga Z = 1 en el ciclo en que X vale 1 y la entrada del ciclo anterior también valió 1. Se permite solapamiento: 1, 1, 1 produce dos detecciones. Se pide diseñar una máquina de Mealy y trazar X = 0, 1, 1, 1, 0, 1, 1.
</div>

**Paso 1: estados.** Solo hay que recordar si el último bit fue 1.

- **A:** el último bit no fue 1 (o es el inicio).
- **B:** el último bit fue 1.

La salida depende de X, por lo que es de Mealy: Z = 1 solo si el estado es B y llega un 1.

<div align="center">
  <img src="../Imagenes/S9_ej6_1_diagrama_mealy_11.png" alt="Diagrama de Mealy del detector 11" width="500">
  <p><em>Figura: Diagrama de estados de Mealy del detector «11».</em></p>
</div>

**Paso 2: tabla de estados.**

| Estado | X=0 (siguiente / Z) | X=1 (siguiente / Z) |
|:---:|:---:|:---:|
| A | A / 0 | B / 0 |
| B | A / 0 | B / 1 |

**Paso 3: asignación.** A = 0 y B = 1, con 1 flip-flop.

**Paso 4: excitación.** Q<sup>+</sup> vale lo mismo que X, sin importar Q. Con un flip-flop D queda D = X; con uno T quedaría T = Q ⊕ X.

| Q | X | Q<sup>+</sup> | D | T | Z |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 1 |

**Paso 5: ecuaciones.**

<div align="center">
<pre><code>D = X
Z = Q · X</code></pre>
</div>

**Paso 6: circuito.** Un flip-flop D con D = X y una compuerta AND que combina Q y X para dar Z.

**Verificación.**

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 0 | 1 | 1 | 1 | 0 | 1 | 1 |
| Estado | A | A | B | B | B | A | B |
| Z | 0 | 0 | 1 | 1 | 0 | 0 | 1 |

<div align="center">
  <img src="../Imagenes/S9_ej6_1_traza_mealy_11.png" alt="Traza del detector 11 de Mealy" width="650">
  <p><em>Figura: En Mealy, Z puede cambiar en cuanto cambia X.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> D = X y Z = Q · X. El flip-flop recuerda el bit anterior y la AND detecta que los dos bits son 1.
</div>

### 📝 Ejercicio 6.2: Dos ceros consecutivos

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide diseñar un detector de Mealy que ponga Z = 1 cuando X = 0 y el bit anterior también fue 0, obtener las ecuaciones con un flip-flop D y trazar X = 1, 0, 0, 0, 1, 0, 0.
</div>

**Estados:** B = el último bit fue 0 (Q = 1) y A = el último bit no fue 0 (Q = 0). El estado siguiente vale 1 cuando X = 0. Z = 1 solo si el estado es B y llega un 0.

<div align="center">
<pre><code>D = X'
Z = Q · X'</code></pre>
</div>

Se parte de Q = 0:

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| Q | 0 | 0 | 1 | 1 | 1 | 0 | 1 |
| Z = Q · X' | 0 | 0 | 1 | 1 | 0 | 0 | 1 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> D = X' y Z = Q · X'. La salida es Z = 0, 0, 1, 1, 0, 0, 1.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🟢 Ejemplo guiado: la misma máquina en Moore

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Detector «11» de Moore</sub>
</div>

<br>

### 📝 Ejercicio 7.1: Detector «11» como máquina de Moore

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide resolver el detector de dos unos consecutivos con una salida de Moore, es decir, que dependa solo del estado. Se usan flip-flops D, las ecuaciones se obtienen con mapas de Karnaugh y se compara con la solución de Mealy.
</div>

**Paso 1: estados.** Hace falta un estado más.

- **A:** ningún uno pendiente (Z = 0).
- **B:** un uno recibido (Z = 0).
- **C:** al menos dos unos seguidos (Z = 1).

<div align="center">
  <img src="../Imagenes/S9_ej7_1_diagrama_moore_11.png" alt="Diagrama de Moore del detector 11" width="600">
  <p><em>Figura: Diagrama de estados de Moore del detector «11».</em></p>
</div>

**Paso 2: tabla de estados.**

| Estado | X=0 | X=1 | Z |
|:---:|:---:|:---:|:---:|
| A | A | B | 0 |
| B | A | C | 0 |
| C | A | C | 1 |

**Paso 3: asignación.** 3 estados requieren 2 flip-flops: A = 00, B = 01 y C = 10. La combinación 11 no se usa.

**Paso 4: tabla de excitación.** Con flip-flops D, D = Q<sup>+</sup>.

| Q1 Q0 | X | D1 D0 |
|:---:|:---:|:---:|
| 00 | 0 | 00 |
| 00 | 1 | 01 |
| 01 | 0 | 00 |
| 01 | 1 | 10 |
| 10 | 0 | 00 |
| 10 | 1 | 10 |
| 11 | 0 o 1 | X X (sin usar) |

**Paso 5: mapas de Karnaugh.**

<div align="center">
  <img src="../Imagenes/S9_ej7_1_karnaugh_D1.png" alt="Mapa de Karnaugh de D1" width="450">
  <p><em>Figura: Mapa de D1 con indiferentes (X): dos grupos de dos celdas.</em></p>
</div>

<div align="center">
<pre><code>D1 = X · Q1 + X · Q0 = X · (Q1 + Q0)
D0 = X · Q1' · Q0'
Z = Q1</code></pre>
</div>

**Paso 6: circuito.** 2 flip-flops D, 1 OR y 1 AND para D1, y 1 AND de tres entradas para D0. Las señales Q1' y Q0' las entregan los mismos flip-flops, así que no se necesitan inversores. La salida Z se toma directamente de Q1.

**Verificación.**

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 0 | 1 | 1 | 1 | 0 | 1 | 1 |
| Estado | A | A | B | C | C | A | B |
| Z | 0 | 0 | 0 | 1 | 1 | 0 | 0 |

<div align="center">
  <img src="../Imagenes/S9_ej7_1_traza_moore_11.png" alt="Traza del detector 11 de Moore" width="650">
  <p><em>Figura: La salida de Moore aparece un ciclo después que la de Mealy.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> D1 = X · Q1 + X · Q0, D0 = X · Q1' · Q0' y Z = Q1.
</div>

### 📝 Ejercicio 7.2: Comparar Mealy y Moore

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide comparar los dos diseños del detector «11»: número de estados, flip-flops, compuertas y momento en que aparece cada salida con X = 0, 1, 1, 1, 0, 1, 1.
</div>

| Característica | Mealy | Moore |
|:---|:---|:---|
| Estados | 2 | 3 |
| Flip-flops D | 1 | 2 |
| Compuertas | 1 AND | 3 (1 OR, 1 AND y 1 AND de tres entradas) |

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Z de Mealy | 0 | 0 | 1 | 1 | 0 | 0 | 1 |
| Z de Moore | 0 | 0 | 0 | 1 | 1 | 0 | 0 |

La salida de Moore es la de Mealy **retrasada un ciclo**, porque debe esperar a que el flip-flop registre el segundo 1.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> Mealy usa menos hardware y responde antes; Moore tiene una salida más estable porque solo cambia tras un flanco. La elección depende del requisito.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🚦 Ejemplo guiado: semáforo con habilitación

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Semáforo de tres fases</sub>
</div>

<br>

### 📝 Ejercicio 8.1: Semáforo con entrada de avance

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un semáforo recorre verde → amarillo → rojo → verde. Avanza de fase en cada flanco de reloj solo si E = 1; si E = 0 se queda en la fase actual. Se pide diseñar el circuito con flip-flops D y obtener las ecuaciones de entrada y de salida con Karnaugh.
</div>

**Paso 1: estados.** G (verde), Y (amarillo) y R (rojo). La luz depende solo de la fase, así que es de Moore.

<div align="center">
  <img src="../Imagenes/S9_ej8_1_diagrama_semaforo.png" alt="Diagrama de estados del semáforo" width="600">
  <p><em>Figura: Diagrama de estados del semáforo; debajo de cada color está el código Q1 Q0.</em></p>
</div>

**Paso 2: tabla de estados.**

| Estado | E=0 | E=1 |
|:---:|:---:|:---:|
| G | G | Y |
| Y | Y | R |
| R | R | G |

**Paso 3: asignación.** G = 00, Y = 01 y R = 10. La combinación 11 queda sin usar (indiferente).

**Paso 4: excitación** (D = estado siguiente).

| Q1 Q0 | E | Q1<sup>+</sup> Q0<sup>+</sup> |
|:---:|:---:|:---:|
| 00 | 0 | 00 |
| 00 | 1 | 01 |
| 01 | 0 | 01 |
| 01 | 1 | 10 |
| 10 | 0 | 10 |
| 10 | 1 | 00 |
| 11 | 0 o 1 | X X |

**Paso 5: mapas de Karnaugh.**

<div align="center">
  <img src="../Imagenes/S9_ej8_1_karnaugh_D1.png" alt="Mapa de Karnaugh de D1 del semáforo" width="450">
  <p><em>Figura: Mapa de D1: un grupo se une por los bordes del mapa.</em></p>
</div>

<div align="center">
  <img src="../Imagenes/S9_ej8_1_karnaugh_D0.png" alt="Mapa de Karnaugh de D0 del semáforo" width="450">
  <p><em>Figura: Mapa de D0.</em></p>
</div>

<div align="center">
<pre><code>D1 = Q0 · E + Q1 · E'
D0 = Q1' · Q0' · E + Q0 · E'</code></pre>
</div>

**Salidas** (usando 11 como indiferente):

<div align="center">
<pre><code>Verde = Q1' · Q0'
Amarillo = Q0
Rojo = Q1</code></pre>
</div>

**Paso 6: circuito.** 2 flip-flops D, 1 inversor (para E'), compuertas AND para los términos de D1 y D0 (una de tres entradas), 2 OR y 1 AND para la luz verde. Las señales Q1' y Q0' salen directamente de los flip-flops.

**Verificación** con E = 1, 0, 1, 1, 1, 0, 1, 1:

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| E | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 1 |
| Fase | G | Y | Y | R | G | Y | Y | R |

<div align="center">
  <img src="../Imagenes/S9_ej8_1_traza_semaforo.png" alt="Traza del semáforo" width="650">
  <p><em>Figura: Traza del semáforo: en cada ciclo se enciende una sola luz.</em></p>
</div>

> ⚠️ **Reinicio:** si el circuito arrancara en el estado 11 con E = 0, se quedaría en él. Por eso al encender conviene llevarlo a 00 con CLR'.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> D1 = Q0 · E + Q1 · E' y D0 = Q1' · Q0' · E + Q0 · E'. Luces: verde = Q1' · Q0', amarillo = Q0 y rojo = Q1.
</div>

### 📝 Ejercicio 8.2: Otra asignación de estados

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se pide repetir el diseño del semáforo con la asignación en código Gray: G = 00, Y = 01 y R = 11 (el 10 queda sin usar), obtener D1 y D0 y comparar con la asignación binaria.
</div>

| Q1 Q0 | E | Q1<sup>+</sup> Q0<sup>+</sup> |
|:---:|:---:|:---:|
| 00 | 0 | 00 |
| 00 | 1 | 01 |
| 01 | 0 | 01 |
| 01 | 1 | 11 |
| 11 | 0 | 11 |
| 11 | 1 | 00 |
| 10 | 0 o 1 | X X |

- **D1** vale 1 en (01, E = 1) y en (11, E = 0). Con el indiferente 10, el segundo término se reduce a Q1 · E'.
- **D0** vale 1 en (00, E = 1), (01, E = 0), (01, E = 1) y (11, E = 0).

<div align="center">
<pre><code>D1 = Q1' · Q0 · E + Q1 · E'
D0 = Q0 · E' + Q1' · E</code></pre>
</div>

Las luces quedan: verde = Q1' · Q0', amarillo = Q1' · Q0 y rojo = Q1.

**Comparación:** la asignación binaria necesita una AND de tres entradas en D0 y la Gray la necesita en D1. El costo es similar.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> con código Gray, D1 = Q1' · Q0 · E + Q1 · E' y D0 = Q0 · E' + Q1' · E. Ambas asignaciones funcionan; cambia la distribución de la lógica.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🔎 Análisis de un circuito secuencial

### ↩️ El camino inverso

El análisis parte de un circuito ya dibujado y busca descubrir **qué hace**.

1. Leer del circuito las ecuaciones de entrada de cada flip-flop y las de la salida.
2. Con la ecuación característica de cada flip-flop, calcular el estado siguiente para todas las combinaciones de estado y entrada.
3. Calcular la salida en cada fila.
4. Dibujar el diagrama de estados.
5. Describir con palabras la función del circuito y probarla con una secuencia de entrada.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Práctica de análisis</sub>
</div>

<br>

### 📝 Ejercicio 9.1: Analizar un circuito de dos flip-flops D

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un circuito tiene dos flip-flops D con D1 = Q0, D0 = X y salida Z = Q1' · Q0 · X'. Los flip-flops arrancan en 00. Se pide obtener la tabla de estados, deducir la función y trazar X = 0, 1, 0, 1, 0, 0, 1, 0.
</div>

**Paso 1: estado siguiente.** Como D = Q<sup>+</sup>, se tiene Q1<sup>+</sup> = Q0 y Q0<sup>+</sup> = X. El circuito es un **registro de desplazamiento** de dos bits: Q0 guarda el último X y Q1 el anterior.

**Paso 2: tabla de estados.**

| Q1 Q0 | X | Q1<sup>+</sup> Q0<sup>+</sup> | Z |
|:---:|:---:|:---:|:---:|
| 00 | 0 | 00 | 0 |
| 00 | 1 | 01 | 0 |
| 01 | 0 | 10 | 1 |
| 01 | 1 | 11 | 0 |
| 10 | 0 | 00 | 0 |
| 10 | 1 | 01 | 0 |
| 11 | 0 | 10 | 0 |
| 11 | 1 | 11 | 0 |

**Paso 3: función.** Z = 1 cuando hace dos ciclos llegó un 0 (Q1 = 0), en el anterior llegó un 1 (Q0 = 1) y ahora llega un 0 (X = 0). Es decir, detecta la secuencia **010**, con solapamiento.

**Paso 4: traza.**

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 0 | 1 | 0 | 1 | 0 | 0 | 1 | 0 |
| Q1 Q0 | 00 | 00 | 01 | 10 | 01 | 10 | 00 | 01 |
| Z | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 1 |

<div align="center">
  <img src="../Imagenes/S9_ej9_1_traza_analisis.png" alt="Traza del análisis 9.1" width="650">
  <p><em>Figura: Traza del circuito analizado.</em></p>
</div>

> 💡 **Detalle:** al arrancar en 00, el circuito se comporta como si ya hubiera recibido ceros antes de la primera entrada.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> el circuito es un detector de la secuencia 010 con solapamiento; Z = 0, 0, 1, 0, 1, 0, 0, 1.
</div>

### 📝 Ejercicio 9.2: Analizar un circuito con flip-flops T

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un circuito tiene dos flip-flops T con T0 = X y T1 = X · Q0, y salida Z = Q1 · Q0. Los flip-flops arrancan en 00. Se pide obtener la tabla de estados, descubrir qué hace y trazar X = 1, 1, 1, 0, 1, 1, 1, 1.
</div>

En un flip-flop T, Q<sup>+</sup> = T ⊕ Q. Por tanto:

<div align="center">
<pre><code>Q0<sup>+</sup> = X ⊕ Q0
Q1<sup>+</sup> = (X · Q0) ⊕ Q1</code></pre>
</div>

| Q1 Q0 | X | Q1<sup>+</sup> Q0<sup>+</sup> | Z |
|:---:|:---:|:---:|:---:|
| 00 | 0 | 00 | 0 |
| 00 | 1 | 01 | 0 |
| 01 | 0 | 01 | 0 |
| 01 | 1 | 10 | 0 |
| 10 | 0 | 10 | 0 |
| 10 | 1 | 11 | 0 |
| 11 | 0 | 11 | 1 |
| 11 | 1 | 00 | 1 |

Con X = 0 no cambia nada. Con X = 1, Q0 conmuta siempre y Q1 conmuta cuando Q0 vale 1, así que la secuencia es 00 → 01 → 10 → 11 → 00.

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 |
| Q1 Q0 | 00 | 01 | 10 | 11 | 11 | 00 | 01 | 10 |
| Z | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> es un <strong>contador ascendente módulo 4</strong> con entrada de habilitación X; Z = 1 en el estado 11, el último valor de la cuenta.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## ✏️ Diseños propios

Los dos diseños siguientes se resuelven con el procedimiento de los seis pasos y sirven como modelo de lo que se espera en la práctica APE 08.

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Diseños completos</sub>
</div>

<br>

### 📝 Ejercicio 10.1: Detector de flanco de subida de una señal

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Se quiere un circuito que ponga Z = 1 durante un solo ciclo cuando una señal X pasa de 0 a 1. Se pide diseñar una máquina de Mealy con un flip-flop D y trazar X = 0, 0, 1, 1, 0, 1, 0, 0.
</div>

**Estados:** A = el bit anterior fue 0; B = el bit anterior fue 1. Z = 1 solo al pasar de A a B con X = 1.

<div align="center">
  <img src="../Imagenes/S9_ej10_1_diagrama_flanco.png" alt="Diagrama del detector de flanco" width="500">
  <p><em>Figura: Diagrama de estados del detector de flanco (Mealy).</em></p>
</div>

| Estado | X=0 (siguiente / Z) | X=1 (siguiente / Z) |
|:---:|:---:|:---:|
| A | A / 0 | B / 1 |
| B | A / 0 | B / 0 |

**Asignación y ecuaciones:** A = 0 y B = 1. El estado siguiente es igual a X, y la salida se activa en el estado A cuando X = 1.

<div align="center">
<pre><code>D = X
Z = Q' · X</code></pre>
</div>

**Circuito:** un flip-flop D con D = X y una compuerta AND con Q' y X.

**Verificación.**

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 |
| Estado | A | A | A | B | B | A | B | A |
| Z | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 |

<div align="center">
  <img src="../Imagenes/S9_ej10_1_traza_flanco.png" alt="Traza del detector de flanco" width="650">
  <p><em>Figura: Traza del detector de flanco de subida.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> D = X y Z = Q' · X. La salida es Z = 0, 0, 1, 0, 0, 1, 0, 0: un pulso por cada flanco de subida.
</div>

### 📝 Ejercicio 10.2: Cerradura con bloqueo por intentos fallidos

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Una cerradura electrónica recibe en cada ciclo X = 1 si el intento fue erróneo y X = 0 si fue correcto. Tras 3 intentos erróneos seguidos queda bloqueada (Z = 1) hasta un reinicio externo; un acierto antes del bloqueo devuelve el conteo a cero. Se pide diseñar la máquina de Moore con flip-flops D y trazar X = 1, 1, 0, 1, 1, 1, 1, 0.
</div>

**Paso 1: estados.** A = 0 errores, B = 1 error, C = 2 errores y D = bloqueada (Z = 1).

<div align="center">
  <img src="../Imagenes/S9_ej10_2_diagrama_cerradura.png" alt="Diagrama de estados de la cerradura" width="750">
  <p><em>Figura: Diagrama de estados de la cerradura (Moore).</em></p>
</div>

**Paso 2: tabla de estados.**

| Estado | X=0 | X=1 | Z |
|:---:|:---:|:---:|:---:|
| A | A | B | 0 |
| B | A | C | 0 |
| C | A | D | 0 |
| D | D | D | 1 |

**Paso 3: asignación.** A = 00, B = 01, C = 10 y D = 11. No quedan combinaciones sin usar, así que no hay indiferentes.

**Paso 4: excitación** (D = Q<sup>+</sup>).

| Q1 Q0 | X | D1 D0 |
|:---:|:---:|:---:|
| 00 | 0 | 00 |
| 00 | 1 | 01 |
| 01 | 0 | 00 |
| 01 | 1 | 10 |
| 10 | 0 | 00 |
| 10 | 1 | 11 |
| 11 | 0 | 11 |
| 11 | 1 | 11 |

**Paso 5: mapas de Karnaugh.**

<div align="center">
  <img src="../Imagenes/S9_ej10_2_karnaugh_D1.png" alt="Mapa de Karnaugh de D1 de la cerradura" width="450">
  <p><em>Figura: Mapa de D1 (función mayoría): tres grupos de dos celdas.</em></p>
</div>

<div align="center">
  <img src="../Imagenes/S9_ej10_2_karnaugh_D0.png" alt="Mapa de Karnaugh de D0 de la cerradura" width="450">
  <p><em>Figura: Mapa de D0: dos grupos de dos celdas.</em></p>
</div>

<div align="center">
<pre><code>D1 = Q1 · Q0 + Q1 · X + Q0 · X
D0 = Q0' · X + Q1 · Q0
Z = Q1 · Q0</code></pre>
</div>

**Verificación.**

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 0 |
| Estado | A | B | C | A | B | C | D | D |
| Z | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |

<div align="center">
  <img src="../Imagenes/S9_ej10_2_traza_cerradura.png" alt="Traza de la cerradura" width="650">
  <p><em>Figura: Traza del ejercicio 10.2.</em></p>
</div>

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> D1 = Q1 · Q0 + Q1 · X + Q0 · X, D0 = Q0' · X + Q1 · Q0 y Z = Q1 · Q0. La cerradura se bloquea en el séptimo ciclo y permanece bloqueada.
</div>

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🧪 Práctica APE 08: diseño de una máquina de estados finitos (preinforme)

### 🎯 ¿Qué pide la guía según el sílabo?

La práctica consiste en traducir un requerimiento de control a un diagrama de estados, obtener las ecuaciones de entrada de los flip-flops y simular el circuito verificando cada transición. Se entrega el diseño previo y el informe en el formato institucional. El requerimiento concreto lo define la guía del docente.

### 📝 Plantilla del diseño previo

| Paso | Qué entregar | Hecho |
|:---|:---|:---|
| 1. Requerimiento | Enunciado con palabras propias, entradas, salidas y decisión Moore o Mealy justificada | ⬜ |
| 2. Diagrama de estados | Todos los estados y una flecha por cada valor de las entradas | ⬜ |
| 3. Tabla de estados | Estado actual, X, estado siguiente y salida | ⬜ |
| 4. Asignación | Código de cada estado, número de flip-flops y estados sin usar | ⬜ |
| 5. Excitación | Entradas D, T o J y K por cada fila | ⬜ |
| 6. Karnaugh | Un mapa por cada ecuación, con grupos y expresión | ⬜ |
| 7. Circuito | Esquema y lista de integrados (74LS74, 74LS00, 74LS08, 74LS32, 74LS04) | ⬜ |
| 8. Reinicio | Cómo se lleva el circuito al estado inicial (CLR' o PRE') | ⬜ |

### ✅ Tabla de verificación de transiciones

El sílabo pide verificar cada transición, por lo que se completa una fila por cada flecha del diagrama.

| N.º | Estado actual | X | Siguiente esperado | Siguiente observado | Z esperada | Z observada | Coincide |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 |  |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |  |
| 5 |  |  |  |  |  |  |  |
| 6 |  |  |  |  |  |  |  |
| 7 |  |  |  |  |  |  |  |
| 8 |  |  |  |  |  |  |  |

### 🛠️ Sugerencias para simular

- Primero se resuelve el diseño completo a mano; la simulación solo lo confirma.
- Se usa un reloj lento o un pulsador para ver cada estado, y después uno rápido.
- Al inicio se aplica un pulso a CLR' para partir de un estado conocido; PRE' y CLR' quedan en 1 cuando no se usan.
- Se recorren todas las transiciones, incluidos los lazos.
- Si la simulación contradice el diseño en papel, se registra, se localiza la causa (ecuación mal simplificada o compuerta mal conectada) y se corrige.

### 📸 Capturas de la simulación

**Captura 1:** Esquema del circuito de la práctica en el simulador.

<!-- Al guardar la captura como Imagenes/Sim_FSM_Circuito.png, se quitan las marcas de comentario de la línea siguiente.
<div align="center"><img src="../Imagenes/Sim_FSM_Circuito.png" alt="Esquema del circuito de la práctica en el simulador" width="650"><p><em>Figura: Esquema del circuito de la práctica en el simulador.</em></p></div>
-->

> 🖼️ *Espacio reservado para la captura `Sim_FSM_Circuito.png`.*

**Captura 2:** Verificación de una transición.

<!-- Al guardar la captura como Imagenes/Sim_FSM_Transiciones.png, se quitan las marcas de comentario de la línea siguiente.
<div align="center"><img src="../Imagenes/Sim_FSM_Transiciones.png" alt="Verificación de una transición" width="650"><p><em>Figura: Verificación de una transición.</em></p></div>
-->

> 🖼️ *Espacio reservado para la captura `Sim_FSM_Transiciones.png`.*

**Observaciones y diferencias respecto a lo esperado:**

*(Pendiente de completar después de la simulación.)*

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 📋 Resumen de la semana

| Tema | Idea clave | Fórmula o regla |
|:---|:---|:---|
| Estado | Resumen del pasado que necesita el circuito | n flip-flops → 2<sup>n</sup> estados |
| Máquina de estados | Registro de estado, lógica de estado siguiente y lógica de salida | — |
| Moore | Salida solo del estado; se escribe dentro del círculo | Z = f(Q) |
| Mealy | Salida del estado y de la entrada; se escribe sobre la flecha | Z = f(Q, X) |
| Diseño | Diagrama, tabla, asignación, excitación, Karnaugh y circuito | n = ⌈log<sub>2</sub> N⌉ |
| Estados sin usar | Se marcan con X y se aprovechan al simplificar | 2<sup>n</sup> − N |
| Excitación | Depende del flip-flop elegido | D = Q<sup>+</sup>; T = Q ⊕ Q<sup>+</sup>; JK con X |
| Análisis | Del circuito a las ecuaciones, la tabla y el diagrama | Q<sup>+</sup> con la ecuación característica |

### 🧰 Circuito resuelto de cada tipo estudiado

| Tipo | Circuito | Ejercicios |
|:---:|:---:|:---:|
| Moore con un flip-flop | Detector de paridad con T | 5.1 y 5.2 |
| Mealy con un flip-flop | Detectores «11» y «00» | 6.1 y 6.2 |
| Moore con dos flip-flops | Detector «11» y semáforo | 7.1, 8.1 y 8.2 |
| Moore sin estados indiferentes | Cerradura con bloqueo | 10.2 |
| Mealy de detección de flanco | D = X, Z = Q' · X | 10.1 |
| Análisis de un circuito | Registro de desplazamiento y contador con T | 9.1 y 9.2 |

### ⚖️ Moore frente a Mealy

| Característica | Moore | Mealy |
|:---|:---|:---|
| Estados para detectar «11» | 3 | 2 |
| Flip-flops para detectar «11» | 2 | 1 |
| Momento de la salida | Tras el flanco (un ciclo después) | En el mismo ciclo en que llega la entrada |
| Riesgo de ruidos en la salida | Bajo | Mayor, porque sigue a la entrada |

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

## 🧩 Ejercicios integradores

<div align="center" style="background-color: #f6f8fa; border: 2px solid #0969da; border-radius: 10px; padding: 12px 20px; margin: 20px 0;">
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
  <sub>Aplicación de varios temas de la semana</sub>
</div>

<br>

### 📝 Ejercicio 13.1: Un solo pulso por pulsación

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Un pulsador, ya sincronizado con el reloj, permanece presionado durante 5 ciclos. Se conecta (a) directamente a un contador y (b) al detector de flanco de subida del ejercicio 10.1, cuya salida va al contador. Se pide determinar cuántos incrementos recibe el contador en cada caso y por qué el detector es necesario.
</div>

- **(a) Sin detector:** el contador suma en cada flanco de reloj en que su entrada vale 1, así que en 5 ciclos suma 5 veces.
- **(b) Con detector:** Z = 1 solo en el ciclo en que X pasa de 0 a 1, así que suma una vez.

El detector convierte una señal de nivel (larga) en un pulso de un solo ciclo.

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> (a) 5 incrementos; (b) 1 incremento. El detector de flanco evita contar varias veces una misma pulsación.
</div>

### 📝 Ejercicio 13.2: Elegir entre Moore y Mealy

<div style="background-color: #fff8c5; border-left: 5px solid #d4a72c; padding: 14px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #7d4e00; font-size: 1.05em;">📋 Enunciado:</strong><br>
  Para cada requisito, se pide elegir Moore o Mealy y justificarlo: a) la salida controla un display que no debe parpadear; b) el circuito debe reaccionar en el mismo ciclo en que llega la entrada y con el menor número de flip-flops; c) la salida controla un motor que no debe activarse por ruidos en la entrada.
</div>

| Inciso | Necesidad | Modelo |
|:---:|:---:|:---:|
| a | Salida estable entre flancos | Moore |
| b | Respuesta inmediata y menos hardware | Mealy |
| c | Inmunidad al ruido de la entrada | Moore |

<div style="background-color: #e6ffed; border-left: 5px solid #198754; padding: 12px; border-radius: 6px; margin-bottom: 16px;">
  <strong style="color: #146c43;">✅ Respuesta:</strong> a) Moore; b) Mealy; c) Moore.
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
| Finalidad | Apoyo en la redacción de explicaciones, adaptación a Markdown, revisión y resolución de ejercicios, y elaboración o ajuste de diagramas y mapas de Karnaugh de la semana 9. |
| Procedimiento de verificación aplicado por la estudiante | *(Pendiente de completar por la autora.)* |
| Partes elaboradas personalmente | *(Pendiente de completar por la autora.)* |

### 📚 Bibliografía

- Carpinelli, J. D. (2023). *An Animated Introduction to Digital Logic Design*. New Jersey Institute of Technology.
- Bégin, G. (2023). *Circuits logiques combinatoires et séquentiels*.
- Pedroni, V. A. (2020). *Circuit Design with VHDL*. The MIT Press.
- Sinche Cueva, L. D. (2026). Sílabo de Diseño de Circuitos. Universidad Nacional de Loja.
- Hojas de datos de los circuitos 74LS74, 74LS76, 74LS112, 74LS00, 74LS04, 74LS08 y 74LS32.

---
<div align="center"><sub>✦ • ✦ • ✦</sub></div>

---

### Navegación

<div align="center">
  <a href="../Practicas/APE08_Maquina_de_Estados.pdf">
    <img src="https://img.shields.io/badge/📂%20%20%20%20VER%20PRÁCTICA%20APE%2008%20(PDF)%20%20%20%20-9C27B0?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Ver Práctica APE 08" height="45">
  </a>
</div>

<br>

<table border="0" cellspacing="10" cellpadding="10" align="center">
  <tr align="center">
    <td>
      <a href="./Semana_8.md">
        <img src="https://img.shields.io/badge/⬅️_SEMANA_8-2196F3?style=for-the-badge" alt="Ir a Semana 8">
      </a>
    </td>
    <td>
      <a href="#inicio">
        <img src="https://img.shields.io/badge/⬆️_SUBIR_AL_INICIO-4CAF50?style=for-the-badge" alt="Subir al inicio">
      </a>
    </td>
    <td>
      <a href="./Semana_10.md">
        <img src="https://img.shields.io/badge/SEMANA_10_➡️-4CAF50?style=for-the-badge" alt="Ir a Semana 10">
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

