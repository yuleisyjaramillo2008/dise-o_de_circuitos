<div align="right">
  <a href="#navegación">
    <img src="https://img.shields.io/badge/⬇️_IR_AL_FINAL-FF9800?style=for-the-badge" alt="Ir al final">
  </a>
</div>

<div align="center">
  <h1> Análisis de la lógica Secuencial <h1>
  <h2> Latches y señal de reloj: el circuito que recuerda </h2>
  <p><i>Unidad 2 • Semana 7 • Diseño de Circuitos Digitales</i></p>
</div>

---

# Combinacional frente a la secuencial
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

