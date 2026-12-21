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
| Característica | 🔵 Lógica Combinacional | 🟠 Lógica Secuencial |
| :--- | :--- | :--- |
| **Definición** | Circuito digital cuya salida depende **únicamente** de la combinación actual de sus entradas. | Circuito digital cuya salida depende tanto de las **entradas actuales** como del **estado previo** (historia almacenada). |
| **¿Tiene memoria?** | **No.** No almacena datos ni recuerda qué pasó antes. | **Sí.** Guarda bits usando elementos biestables (circuito que mantiene un estado). |
| **Realimentación (Feedback)** | **No existe.** La señal fluye en una sola dirección: de la entrada hacia la salida. | **Sí existe.** Parte de la salida regresa a la entrada para sostener o modificar el estado. |
| **Señal de reloj (Clock)** | **No utiliza reloj.** Responde inmediatamente a los cambios en las entradas (salvo el retardo físico de las compuertas). | **Sí suele utilizar reloj** (circuitos síncronos) para sincronizar cuándo cambia de estado. Los *latches* asíncronos responden a niveles o habilitación. |
| **Velocidad de respuesta** | **Más rápida.** Solo existe el retardo de propagación ($t_{pd}$) de las compuertas lógicas. | **Más lenta.** Debe esperar a la señal de reloj y respetar tiempos de establecimiento ($t_{su}$) y mantenimiento ($t_h$). |
| **Componentes básicos** | Compuertas lógicas (`AND`, `OR`, `NOT`, `NAND`, `NOR`, `XOR`, `XNOR`). | Compuertas lógicas **+** elementos de memoria (*Latches* SR, D y *Flip-Flops* JK, D, T). |
| **Complejidad de diseño** | **Baja / Media.** Se diseña con tablas de verdad, álgebra de Boole y mapas de Karnaugh. | **Media / Alta.** Requiere diagramas de estado, tablas de transición, mapas de Karnaugh y diagramas de tiempo. |
| **Analogía cotidiana** | **Interruptor de luz tradicional:** Si presionas hacia arriba, enciende; si lo bajas, apaga. No le importa si hace 5 minutos estuvo prendida o apagada. | **Control de TV (botón Power) o ascensor:** El mismo botón enciende la TV si estaba apagada y la apaga si estaba encendida; el ascensor recuerda en qué piso está. |
| **Ejemplos de circuitos** | Sumadores, restadores, multiplexores (`MUX`), demultiplexores (`DEMUX`), codificadores, decodificadores (`74LS47`), comparadores. | *Latches* (`SR`, `D`), *Flip-Flops*, contadores binarios, registros de desplazamiento, memorias RAM y máquinas de estado (FSM). |



