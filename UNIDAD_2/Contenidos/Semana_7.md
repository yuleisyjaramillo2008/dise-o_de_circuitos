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
  <h3 style="margin: 0; color: #0969da;">⚡ EJERCICIOS ⚡</h3>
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

Supongamos que el nodo A vale 1: el primer inversor produce 0, el segundo convierte ese 0 en 1 y devuelve un 1 al nodo. El valor que egresa coincide con el supuesto: el lazo es **consistente** y se sostiene solo. <br>

#### 🟢 Número de inversores PAR
Como el ejemplo anterior ***"dos inversores"*** el valor que regresa al nodo es el mismo por lo tanto el lazo es estable y hay **MEMORIA**.  
#### 🔴 Número de inversores IMPAR
> **💡 Recordatorio: ¿Qué es un oscilador?**
>
> Es un circuito que **nunca se estabiliza** en un solo valor (0 o 1), sino que cambia constantemente de estado (de `0` a `1` y de `1` a `0`) generando una señal repetitiva de pulsos.
<br>
Con un numero impar de inversores el número regresa invertido, de esta manera el nodo cambia cada que el valor da una vuelta y regresa otra vez, por lo tanto nunca se estabiliza: el ***circuito se convierte en un oscilador***. 








