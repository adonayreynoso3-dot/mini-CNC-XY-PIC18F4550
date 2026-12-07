# Plotter CNC de 2 Ejes (X-Y) — Control Embebido con PIC18F4550

![MCU](https://img.shields.io/badge/MCU-PIC18F4550-blue?style=flat-square)
![Lenguaje](https://img.shields.io/badge/Firmware-C%20(MikroC%20PRO)-orange?style=flat-square)
![CAD](https://img.shields.io/badge/CAD-SolidWorks%202025-red?style=flat-square)
![Simulación](https://img.shields.io/badge/EDA-Proteus%208-green?style=flat-square)
![Licencia](https://img.shields.io/badge/Licencia-MIT-lightgrey?style=flat-square)

Diseño, simulación e implementación física de una **máquina CNC plotter de dos ejes (X-Y)** de bajo costo controlada mediante un microcontrolador **Microchip PIC18F4550**. Proyecto desarrollado para la asignatura *Seminario de Solución de Problemas de Sistemas Embebidos* de la carrera de **Ingeniería en Robótica** (CUCEI, Universidad de Guadalajara).

<p align="center">
  <img src="assets/prototipo_cnc.jpeg" alt="Prototipo Mini CNC XY" width="600"/>
</p>

---

## Arquitectura del Sistema

```text
+-------------------+       STEP / DIR        +-------------------+       Fases 24V        +------------------+
|                   | ----------------------> |  Driver DRV8825 X | ---------------------> |  Motor NEMA 17   |
|  Microcontrolador |                         +-------------------+                        |     (Eje X)      |
|    PIC18F4550     |       STEP / DIR        +-------------------+       Fases 24V        +------------------+
|   (MikroC PRO)    | ----------------------> |  Driver DRV8825 Y | ---------------------> |  Motor NEMA 17   |
|                   |                         +-------------------+                        |     (Eje Y)      |
+-------------------+                                                                      +------------------+
   ^             |
   | Pulsadores  | Bus Paralelo 4-bits
   | (RC0-RC2)   v
+-------------------+
|  Interfaz HMI     |
|  LCD 16x2 y       |
|  Control Físico   |
+-------------------+
