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



