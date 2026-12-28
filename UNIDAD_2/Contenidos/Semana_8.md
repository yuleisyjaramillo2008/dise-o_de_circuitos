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

## 📥 Flip-Flop D disparo por flanco

En el flanco activo del reloj, copia el valor que tenga la entrada `D` y lo mantiene guardado hasta el siguiente flanco activo. Su ecuación característica es simplemente **`Q⁺ = D`**.

<div align="center">
  <img src="../Imagenes/Flip-flop_D.png" alt="Diagrama de tiempos comparando Latch D y Flip-Flop D disparado por flanco de subida" width="600">
  <p><em>Figura: Comparación en diagrama de tiempos entre un Latch D y un Flip-Flop D (↑).</em></p>
</div>

---

## 3. Flip-Flop JK disparado por flanco

El **flip-flop JK** es el más versátil porque **elimina el estado prohibido** del SR. Cuando $J = K = 1$, en lugar de dar un error, **invierte la salida** (modo *toggle* o conmutación). Su ecuación característica es $Q^+ = J \cdot Q' + K' \cdot Q$.

<div align="center">

| J | K | $Q^+$ | Acción (en el flanco activo) |
| :---: | :---: | :---: | :--- |
| 0 | 0 | Q | **Memoria:** conserva el valor actual |
| 0 | 1 | 0 | **Reset:** pone la salida en 0 |
| 1 | 0 | 1 | **Set:** pone la salida en 1 |
| 1 | 1 | Q' | **Toggle (conmutación):** invierte el estado |

</div>

<div align="center">
  <img src="../Imagenes/Flip-flop_JK_tiempos.png" alt="Diagrama de tiempos del Flip-Flop JK disparado por flanco de subida" width="620">
  <p><em>Figura: Diagrama de tiempos del Flip-Flop JK disparado por flanco de subida.</em></p>
</div>

---




