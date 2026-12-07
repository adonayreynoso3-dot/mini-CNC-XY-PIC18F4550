# Plotter CNC de 2 Ejes (X-Y) — Control Embebido con PIC18F4550

![MCU](https://img.shields.io/badge/MCU-PIC18F4550-blue?style=flat-square)
![Lenguaje](https://img.shields.io/badge/Firmware-C%20(MikroC%20PRO)-orange?style=flat-square)
![CAD](https://img.shields.io/badge/CAD-SolidWorks%202025-red?style=flat-square)
![Simulación](https://img.shields.io/badge/EDA-Proteus%208-green?style=flat-square)
![Licencia](https://img.shields.io/badge/Licencia-MIT-lightgrey?style=flat-square)

Diseño, simulación e implementación física de una **máquina CNC plotter de dos ejes (X-Y)** de bajo costo controlada mediante un microcontrolador **Microchip PIC18F4550**. Proyecto desarrollado para la asignatura *Seminario de Solución de Problemas de Sistemas Embebidos* de la carrera de **Ingeniería en Robótica** (CUCEI, Universidad de Guadalajara).

<p align="center">
  <img src="assets/prototipo_cnc.jpeg" alt="Prototipo Mini CNC XY" width="620"/>
</p>

---

## Arquitectura del Sistema

El sistema está dividido en cuatro dominios acoplados: **Interfaz Usuario (HMI)**, **Procesamiento y Control Determinístico (MCU)**, **Etapa de Potencia y Conmutación** y **Transmisión Mecánica Cartesiana**.

```mermaid
flowchart LR
    subgraph HMI["Interfaz Hombre-Máquina (HMI)"]
        BTN["Botonera Física<br/>(RC0: Cuadrado | RC1: Triángulo | RC2: Rombo)"]
        LCD["Pantalla Alfanumérica<br/>LCD 16x2 (Modo 4-bits)"]
    end

    subgraph MCU["Unidad de Control (PIC18F4550)"]
        CORE["Núcleo C (MikroC PRO)<br/>ADCON1=0x0F | CMCON=0x07"]
        PULSE["Generador de Pulsos<br/>T = 3000 µs (STEP/DIR)"]
        INTERP["Interpolador Lineal<br/>MoverX / MoverY / MoverXY"]
        CORE --> INTERP --> PULSE
    end

    subgraph PWR["Potencia y Actuación (24V DC)"]
        PSU["Fuente Conmutada<br/>24V / 10A + Enfriamiento"]
        DRVX["Driver DRV8825 (Eje X)<br/>Limitación VREF"]
        DRVY["Driver DRV8825 (Eje Y)<br/>Limitación VREF"]
        MOTX["Motor NEMA 17 (X)<br/>1.8°/paso | 1.5A | 0.42 Nm"]
        MOTY["Motor NEMA 17 (Y)<br/>1.8°/paso | 1.5A | 0.42 Nm"]
        PSU --> DRVX & DRVY
        DRVX -- "Fases A+/A-/B+/B-" --> MOTX
        DRVY -- "Fases A+/A-/B+/B-" --> MOTY
    end

    subgraph MECH["Cinemática Cartesiana (SolidWorks)"]
        TRANS["Husillos T8 + Tuercas Bronce<br/>Guías 8mm + Rodamientos SC8UU"]
        WORK["Área Útil de Trazado<br/>100 mm × 100 mm"]
        TRANS --> WORK
    end

    BTN -- "Entradas Digitales<br/>(Pull-Up / Debounce)" --> CORE
    CORE -- "Bus Datos RB0-RB5" --> LCD
    PULSE -- "RA0 (STEP) / RD0 (DIR)" --> DRVX
    PULSE -- "RA2 (STEP) / RD1 (DIR)" --> DRVY
    MOTX & MOTY -- "Acoples Flexibles 5-8mm" --> TRANS
