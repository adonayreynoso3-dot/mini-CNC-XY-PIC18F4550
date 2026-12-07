# 🛠️ Mini Máquina CNC Plotter XY con PIC18F4550

Diseño, simulación e implementación física de una máquina CNC de dos ejes (X-Y) de bajo costo orientada al trazado automatizado de figuras geométricas, desarrollada como proyecto final para la materia de **Seminario de Solución de Problemas de Sistemas Embebidos** (Ingeniería en Robótica - CUCEI, Universidad de Guadalajara).

![Prototipo Mini CNC](imagenes/ensamblaje_cnc.jepg)

## 🚀 Características Principales
* **Control Embebido:** Microcontrolador **PIC18F4550** programado en C utilizando **MikroC PRO for PIC**.
* **Control de Movimiento:** Generación de pulsos `STEP` y `DIR` sincronizados para interpolación lineal en ejes X, Y y movimientos diagonales simultáneos (`PasoXY`).
* **Interfaz Hombre-Máquina (HMI):** Pantalla **LCD 16x2** en modo paralelo de 4 bits que indica el estado del sistema y la figura en ejecución, controlada mediante 3 pulsadores físicos con antirrebote (*debouncing*).
* **Figuras Implementadas:** Cuadrado (~8 cm), Triángulo (~8 cm) y Rombo (~5 cm).

## ⚙️ Arquitectura del Sistema

### Hardware y Electrónica
* **Microcontrolador:** PIC18F4550 (Oscilador configurado, puertos digitales `ADCON1 = 0x0F`).
* **Etapa de Potencia:** 2 Drivers **DRV8825** calibrados por voltaje de referencia ($V_{REF}$) con disipadores y ventilación activa de 24V.
* **Actuadores:** 2 Motores paso a paso bipolares **NEMA 17** (1.8° por paso, 1.5 A, 0.42 Nm).
* **Alimentación:** Fuente conmutada de 24V / 10A.

### Mecánica (CAD en SolidWorks)
* Estructura de MDF de 15 mm y 18 mm cortada en router CNC.
* Transmisión mediante tornillos trapezoidales **T8**, tuercas de bronce, acoples flexibles (5 mm a 8 mm), barras cromadas de 8 mm y rodamientos lineales **SC8UU**.
* Área útil de trabajo: **10 x 10 cm**.

## 🔌 Mapa de Conexiones (Pinout)

| Función | Pin PIC18F4550 | Descripción |
| :--- | :--- | :--- |
| `X_STEP` / `X_DIR` | `RA0` / `RD0` | Pulsos y dirección del eje X |
| `Y_STEP` / `Y_DIR` | `RA2` / `RD1` | Pulsos y dirección del eje Y |
| `LCD_RS` / `LCD_EN` | `RB0` / `RB1` | Control de pantalla LCD 16x2 |
| `LCD_D4` - `LCD_D7` | `RB2` - `RB5` | Bus de datos de 4 bits para LCD |
| `BTN_CUADRADO` | `RC0` | Selección de rutina Cuadrado |
| `BTN_TRIANGULO` | `RC1` | Selección de rutina Triángulo |
| `BTN_ROMBO` | `RC2` | Selección de rutina Rombo |
# 2-Axis (X-Y) CNC Plotter — PIC18F4550 Embedded Controller

![MCU](https://img.shields.io/badge/MCU-PIC18F4550-blue?style=flat-square)
![Language](https://img.shields.io/badge/Firmware-C%20(MikroC%20PRO)-orange?style=flat-square)
![CAD](https://img.shields.io/badge/CAD-SolidWorks%202025-red?style=flat-square)
![Simulation](https://img.shields.io/badge/EDA-Proteus%208-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

End-to-end design, simulation, and hardware implementation of a low-cost **2-Axis (X-Y) CNC Plotter** driven by a **Microchip PIC18F4550** microcontroller. Developed as a capstone project for *Embedded Systems Problem-Solving Seminar* (B.S. in Robotics Engineering — CUCEI, University of Guadalajara).

<p align="center">
  <img src="assets/cnc_prototype.jepg" alt="Mini CNC XY Prototype" width="600"/>
</p>

---

## System Architecture


+-------------------+       STEP / DIR        +-------------------+       24V Phases       +------------------+
|                   | ----------------------> |  DRV8825 Driver X | ---------------------> |  NEMA 17 Stepper |
|   PIC18F4550      |                         +-------------------+                        |     (X-Axis)     |
|   Microcontroller |       STEP / DIR        +-------------------+       24V Phases       +------------------+
|   (MikroC PRO)    | ----------------------> |  DRV8825 Driver Y | ---------------------> |  NEMA 17 Stepper |
|                   |                         +-------------------+                        |     (Y-Axis)     |
+-------------------+                                                                      +------------------+
   ^             |
   | Pushbuttons | 4-bit Parallel Bus
   | (RC0-RC2)   v
+-------------------+
|  16x2 LCD HMI &   |
|  Physical Controls|
+-------------------+
## 📂 Estructura del Repositorio
* `/codigo`: Código fuente en C (`Proyecto_Final.c`) y archivo compilado listo para grabar (`Proyecto_Final.hex`).
* `/documentacion`: Reporte técnico completo con diagramas, cálculos y pruebas en Proteus (`Reporte_Proyecto_Final.pdf`).
* `/imagenes`: Evidencia fotográfica del montaje electrónico, pruebas en LCD y resultados físicos.

## 👥 Autores
* **Adonay Reynoso Jaimes**
* **Jorge Avila Avila**
```text
