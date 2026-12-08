# Mini CNC Plotter de dos ejes (X-Y) con PIC18F4550

```{=html}
<p align="center">
```
`<img src="assets/prototipo_cnc.jpeg" alt="Prototipo físico de la Mini CNC XY" width="720">`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<strong>`{=html}Diseño e implementación de una máquina CNC cartesiana
para el trazado automatizado de figuras geométricas.`</strong>`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
![PIC18F4550](https://img.shields.io/badge/MCU-PIC18F4550-blue)
![Lenguaje C](https://img.shields.io/badge/Lenguaje-C-orange)
![MikroC](https://img.shields.io/badge/IDE-MikroC%20PRO-red)
![SolidWorks](https://img.shields.io/badge/CAD-SolidWorks%202025-red)
![Proteus](https://img.shields.io/badge/Simulación-Proteus%208-green)
![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-yellow)
```{=html}
</p>
```

------------------------------------------------------------------------

## Índice

-   [1. Descripción general](#1-descripción-general)
-   [2. Objetivos](#2-objetivos)
-   [3. Características principales](#3-características-principales)
-   [4. Arquitectura del sistema](#4-arquitectura-del-sistema)
-   [5. Hardware y materiales](#5-hardware-y-materiales)
-   [6. Asignación de pines](#6-asignación-de-pines)
-   [7. Diseño mecánico](#7-diseño-mecánico)
-   [8. Firmware](#8-firmware)
-   [9. Funcionamiento](#9-funcionamiento)
-   [10. Compilación y programación](#10-compilación-y-programación)
-   [11. Alimentación y seguridad
    eléctrica](#11-alimentación-y-seguridad-eléctrica)
-   [12. Pruebas y resultados](#12-pruebas-y-resultados)
-   [13. Limitaciones conocidas](#13-limitaciones-conocidas)
-   [14. Posibles mejoras](#14-posibles-mejoras)
-   [15. Estructura del repositorio](#15-estructura-del-repositorio)
-   [16. Documentación](#16-documentación)
-   [17. Autores y créditos](#17-autores-y-créditos)
-   [18. Licencia](#18-licencia)

------------------------------------------------------------------------

## 1. Descripción general

Este repositorio contiene el desarrollo de una **Mini Máquina CNC
Plotter de dos ejes (X-Y)** controlada mediante un microcontrolador
**PIC18F4550**. El sistema está diseñado para realizar el trazado
automatizado de figuras geométricas básicas sobre una superficie plana.

El proyecto integra diseño mecánico, electrónica digital y de potencia,
programación de microcontroladores y control de motores paso a paso. La
estructura mecánica utiliza dos ejes cartesianos accionados por motores
NEMA 17 y mecanismos de transmisión mediante husillos trapezoidales T8.
Los motores son controlados por módulos DRV8825 a través de señales
digitales STEP y DIR.

La interacción con el usuario se realiza mediante tres pulsadores
físicos, que permiten seleccionar una de las rutinas geométricas
programadas. Una pantalla LCD de 16 × 2 caracteres presenta el mensaje
de bienvenida, el estado de espera y la figura que se está ejecutando.

Las figuras contempladas en el firmware son:

-   Cuadrado.
-   Triángulo.
-   Rombo.

El código fue desarrollado en lenguaje C en **MikroC PRO for PIC**. El
reporte técnico documenta también el diseño CAD realizado en SolidWorks
2025 y la validación electrónica mediante Proteus 8 Professional.

### Información académica

  -----------------------------------------------------------------------
  Campo                               Información
  ----------------------------------- -----------------------------------
  Institución                         Universidad de Guadalajara

  Centro universitario                Centro Universitario de Ciencias
                                      Exactas e Ingenierías (CUCEI)

  Programa educativo                  Ingeniería Robótica

  Unidad de aprendizaje               Seminario de Solución de Problemas
                                      de Sistemas Embebidos

  Proyecto                            Diseño e implementación de una Mini
                                      Máquina CNC de dos ejes (X-Y)

  Microcontrolador                    PIC18F4550

  Lenguaje                            C

  Entorno de desarrollo               MikroC PRO for PIC

  Diseño CAD                          SolidWorks 2025

  Simulación                          Proteus 8 Professional

  Fecha del reporte                   Mayo de 2026
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Objetivos

### Objetivo general

Diseñar e implementar una mini máquina CNC cartesiana de dos ejes (X-Y),
gobernada por un microcontrolador PIC18F4550, capaz de ejecutar el
trazado automático de figuras geométricas mediante motores paso a paso
NEMA 17 y drivers DRV8825, integrando pulsadores físicos y una interfaz
visual LCD para la interacción con el usuario.

### Objetivos específicos

-   Implementar el control de dos ejes ortogonales mediante motores paso
    a paso bipolares.
-   Desarrollar el firmware de control para el PIC18F4550 en MikroC PRO
    for PIC.
-   Diseñar una interfaz de usuario con pantalla LCD 16 × 2 y botones
    pulsadores.
-   Validar el comportamiento lógico y eléctrico mediante simulación en
    Proteus 8 Professional.
-   Diseñar en CAD y ensamblar una estructura mecánica fabricada en MDF.
-   Integrar los subsistemas mecánico, electrónico y de software.
-   Evaluar el desempeño físico, las tolerancias y las limitaciones de
    una mini CNC de bajo costo.

------------------------------------------------------------------------

## 3. Características principales

  Característica                         Descripción
  -------------------------------------- ---------------------------------
  Tipo de máquina                        CNC Plotter cartesiana
  Número de ejes                         2 (X-Y)
  Unidad de control                      PIC18F4550
  Actuadores                             2 motores paso a paso NEMA 17
  Drivers                                2 módulos DRV8825
  Interfaz de movimiento                 STEP/DIR
  Interfaz de usuario                    3 pulsadores y LCD 16 × 2
  Transmisión mecánica                   Husillos trapezoidales T8
  Guías                                  Barras de acero cromado de 8 mm
  Estructura                             MDF de 15 mm y 18 mm
  Área útil aproximada                   10 × 10 cm
  Figuras programadas                    Cuadrado, triángulo y rombo
  Alimentación de potencia documentada   24 V DC / 10 A

El área útil y las dimensiones de las figuras son aproximadas, de
acuerdo con el reporte del prototipo. La escala real depende del
montaje, la configuración de micropasos, la transmisión y la calibración
mecánica.

------------------------------------------------------------------------

## 4. Arquitectura del sistema

El sistema se puede dividir en cuatro bloques funcionales:

1.  **Interfaz de usuario:** los pulsadores permiten seleccionar la
    rutina y la LCD muestra el estado.
2.  **Unidad de control:** el PIC18F4550 lee las entradas y ejecuta las
    secuencias programadas.
3.  **Etapa de potencia:** los DRV8825 reciben STEP y DIR y suministran
    la corriente necesaria a los motores.
4.  **Sistema mecánico:** los motores accionan los husillos T8, que
    producen el desplazamiento lineal de los carros X e Y.

### Diagrama de bloques

``` mermaid
flowchart TD
    A[Alimentación eléctrica] --> B[PIC18F4550]

    subgraph HMI[Interfaz de usuario]
        C[Botón cuadrado]
        D[Botón triángulo]
        E[Botón rombo]
        F[LCD 16 x 2]
    end

    C --> B
    D --> B
    E --> B
    B --> F

    B --> G[Señales STEP y DIR]

    subgraph POTENCIA[Etapa de potencia]
        G --> H[DRV8825 eje X]
        G --> I[DRV8825 eje Y]
        H --> J[Motor NEMA 17 X]
        I --> K[Motor NEMA 17 Y]
    end

    subgraph MECANICA[Sistema mecánico]
        J --> L[Husillo T8 eje X]
        K --> M[Husillo T8 eje Y]
        L --> N[Movimiento cartesiano]
        M --> N
        N --> O[Herramienta de trazado]
    end
```

### Secuencia general de operación

1.  Se energiza el sistema.
2.  El PIC18F4550 configura sus puertos de entrada y salida.
3.  Se inicializa la pantalla LCD.
4.  Se presenta el mensaje de bienvenida.
5.  El sistema muestra el estado `SISTEMA OK` y espera una selección.
6.  El usuario presiona uno de los tres pulsadores.
7.  El microcontrolador ejecuta la rutina geométrica correspondiente.
8.  Se generan las señales STEP y DIR para los drivers.
9.  Los motores desplazan los ejes mediante los husillos T8.
10. Al terminar la secuencia, el programa espera la liberación del
    pulsador y regresa al estado de espera.

------------------------------------------------------------------------

## 5. Hardware y materiales

### 5.1. Componentes electrónicos

  Componente         Especificación                       Cantidad
  ------------------ ---------------------------------- ----------
  Microcontrolador   PIC18F4550, encapsulado DIP-40              1
  Pantalla           LCD de 16 × 2 caracteres                    1
  Driver de motor    Módulo DRV8825 con disipador                2
  Motor              NEMA 17 bipolar, 1.5 A por fase             2
  Fuente             Conmutada de 24 V DC / 10 A                 1
  Pulsadores         Push-button normalmente abiertos            3
  Ventilador         12 V / 24 V DC para enfriamiento            1

### 5.2. Especificaciones de los motores

  Parámetro                                      Valor nominal
  ---------------------------------------------- --------------------------
  Configuración eléctrica                        Bipolar, 4 hilos
  Corriente nominal por fase                     1.5 A
  Ángulo de paso completo                        1.8°
  Resolución nominal                             200 pasos por revolución
  Torque de retención                            0.42 N·m
  Rango de alimentación indicado en el reporte   12--24 V DC

### 5.3. Componentes mecánicos

  Componente            Especificación                                           Cantidad
  --------------------- ------------------------------------------------- ---------------
  Tablero estructural   MDF de 18 mm (base y pórtico)                       Varias piezas
  Tablero auxiliar      MDF de 15 mm (carro y mesa)                         Varias piezas
  Husillos              Tornillos trapezoidales T8 con tuerca de bronce                 2
  Guías lineales        Barras de acero cromado de 8 mm                                 4
  Soportes lineales     Bloques con rodamiento SC8UU                                    8
  Acoplamientos         Coples flexibles de aluminio de 5 a 8 mm                        2
  Soportes de flecha    Soportes SK8 y rodamientos de apoyo                             4

### 5.4. Función de los principales componentes

**PIC18F4550:** ejecuta el programa principal, lee los botones, controla
la LCD y genera las señales digitales para los drivers.

**DRV8825:** controla la corriente de las fases de los motores paso a
paso y recibe las señales STEP y DIR.

**Motores NEMA 17:** convierten los pulsos eléctricos en desplazamientos
angulares discretos.

**Husillos T8:** convierten el movimiento rotacional de los motores en
desplazamiento lineal.

**Guías y rodamientos SC8UU:** proporcionan soporte y guían el
movimiento de los carros.

**LCD 16 × 2:** presenta los mensajes de operación y la rutina
seleccionada.

------------------------------------------------------------------------

## 6. Asignación de pines

Las conexiones de control de motores documentadas en el reporte y
definidas en el código fuente son las siguientes.

### 6.1. Señales de los motores

  Señal    Pin del PIC18F4550   Función
  -------- -------------------- ------------------------------
  X_STEP   RA0                  Tren de pulsos para el eje X
  X_DIR    RD0                  Sentido de giro del eje X
  Y_STEP   RA2                  Tren de pulsos para el eje Y
  Y_DIR    RD1                  Sentido de giro del eje Y

### 6.2. Pantalla LCD

La LCD está conectada en modo paralelo de 4 bits.

  Señal LCD   Pin del PIC18F4550
  ----------- --------------------
  RS          RB0
  EN          RB1
  D4          RB2
  D5          RB3
  D6          RB4
  D7          RB5

### 6.3. Pulsadores

  Pulsador    Entrada definida en el código   Acción
  ----------- ------------------------------- ------------------------------
  Cuadrado    RC0                             Ejecutar rutina de cuadrado
  Triángulo   RC1                             Ejecutar rutina de triángulo
  Rombo       RC2                             Ejecutar rutina de rombo

En el firmware, los botones se detectan cuando la entrada
correspondiente se encuentra en nivel lógico bajo (`0`). El circuito
debe proporcionar niveles lógicos definidos mediante las resistencias de
polarización adecuadas.

------------------------------------------------------------------------

## 7. Diseño mecánico

La máquina utiliza una arquitectura cartesiana de dos ejes ortogonales.
La estructura portante fue fabricada con tableros MDF de 18 mm y 15 mm,
cortados mediante tecnología CNC.

El diseño tridimensional se realizó en SolidWorks 2025 para revisar el
ensamblaje, la alineación de los ejes, los recorridos y los puntos de
fijación.

### Elementos del sistema mecánico

-   Base fija correspondiente al conjunto del eje Y.
-   Puente elevado correspondiente al eje X.
-   Barras de acero cromado de 8 mm.
-   Rodamientos lineales SC8UU.
-   Husillos trapezoidales T8.
-   Tuercas de bronce.
-   Acoplamientos flexibles de aluminio.
-   Carro móvil y soporte para la herramienta de escritura.

### Evidencia del prototipo

```{=html}
<p align="center">
```
`<img src="assets/prototipo_cnc.jpeg" alt="Prototipo físico ensamblado de la Mini CNC" width="720">`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<img src="assets/electronica_lcd.jpeg" alt="Electrónica de control, LCD y drivers" width="620">`{=html}
```{=html}
</p>
```

------------------------------------------------------------------------

## 8. Firmware

El código fuente principal se encuentra en:

``` text
src/main.c
```

Fue desarrollado en lenguaje C para el PIC18F4550 mediante MikroC PRO
for PIC.

### 8.1. Configuración de puertos

En el programa se configuran los puertos digitales y las entradas de los
pulsadores:

``` c
ADCON1 = 0x0F;
CMCON  = 0x07;

TRISA = 0x00;
TRISD = 0x00;

TRISC.F0 = 1;
TRISC.F1 = 1;
TRISC.F2 = 1;

LATA = 0x00;
LATD = 0x00;
```

La configuración establece los puertos A y D como salidas, mientras que
RC0, RC1 y RC2 se utilizan como entradas. También se inicializan los
registros de salida en cero.

### 8.2. Generación de pulsos STEP

El movimiento de cada motor se controla mediante pulsos digitales. Para
el eje X, el código utiliza:

``` c
void PasoX(){
   X_STEP = 1;
   Delay_us(1500);
   X_STEP = 0;
   Delay_us(1500);
}
```

Para el eje Y se utiliza el mismo principio. La función de movimiento
simultáneo activa las dos señales STEP:

``` c
void PasoXY(){
   X_STEP = 1;
   Y_STEP = 1;
   Delay_us(1500);

   X_STEP = 0;
   Y_STEP = 0;
   Delay_us(1500);
}
```

Cada ciclo contiene un nivel alto de 1500 µs y uno bajo de 1500 µs. El
periodo nominal es de aproximadamente 3000 µs, sin contar el tiempo
adicional de ejecución de instrucciones.

### 8.3. Funciones de desplazamiento

El firmware contiene tres funciones principales:

-   `MoverX(pasos, dir)`: establece la dirección del eje X y genera la
    cantidad indicada de pulsos.
-   `MoverY(pasos, dir)`: establece la dirección del eje Y y genera la
    cantidad indicada de pulsos.
-   `MoverXY(pasos, dirX, dirY)`: establece las direcciones de ambos
    ejes y genera pulsos STEP simultáneos para los dos motores.

Estas funciones permiten construir las secuencias de movimiento de las
figuras.

### 8.4. Rutina de cuadrado

La función `DibujarCuadrado()` ejecuta cuatro desplazamientos
secuenciales:

``` c
void DibujarCuadrado(){
   Lcd_Cmd(_LCD_CLEAR);
   Lcd_Out(1,1,"DIBUJANDO");
   Lcd_Out(2,1,"CUADRADO");

   MoverX(2000,1);
   MoverY(2000,1);
   MoverX(2000,0);
   MoverY(2000,0);
}
```

La secuencia realiza un movimiento en X, uno en Y y posteriormente los
movimientos de regreso.

### 8.5. Rutina de triángulo

La función `DibujarTriangulo()` combina un desplazamiento horizontal con
dos desplazamientos diagonales:

``` c
void DibujarTriangulo(){
   Lcd_Cmd(_LCD_CLEAR);
   Lcd_Out(1,1,"DIBUJANDO");
   Lcd_Out(2,1,"TRIANGULO");

   MoverX(2000,1);
   MoverXY(1000,0,1);
   MoverXY(1000,0,0);
}
```

### 8.6. Rutina de rombo

La función `DibujarRombo()` utiliza cuatro desplazamientos diagonales:

``` c
void DibujarRombo(){
   Lcd_Cmd(_LCD_CLEAR);
   Lcd_Out(1,1,"DIBUJANDO");
   Lcd_Out(2,1,"ROMBO");

   MoverXY(1000,1,1);
   MoverXY(1000,1,0);
   MoverXY(1000,0,0);
   MoverXY(1000,0,1);
}
```

### 8.7. Interfaz y lectura de botones

El programa principal inicializa los puertos y la LCD, presenta el
mensaje de bienvenida y entra en un ciclo infinito de lectura de
pulsadores.

Cuando detecta un botón en nivel bajo, espera 200 ms, ejecuta la rutina
correspondiente, espera a que se libere el botón y muestra nuevamente
`SISTEMA OK`.

------------------------------------------------------------------------

## 9. Funcionamiento

La operación del prototipo es directa:

1.  Conectar la alimentación del sistema y verificar las conexiones.
2.  Encender el circuito de control.
3.  Esperar a que la LCD muestre el mensaje de bienvenida y
    posteriormente `SISTEMA OK`.
4.  Presionar el botón correspondiente a la figura deseada.
5.  Esperar a que la máquina complete la secuencia de movimiento.
6.  Verificar que la LCD regrese al estado de espera.

  Entrada   Rutina ejecutada   Mensaje en LCD
  --------- ------------------ -----------------------
  RC0       Cuadrado           DIBUJANDO / CUADRADO
  RC1       Triángulo          DIBUJANDO / TRIANGULO
  RC2       Rombo              DIBUJANDO / ROMBO

**Nota:** las rutinas se ejecutan de forma bloqueante. Durante el
trazado, el programa no realiza una lectura continua de los otros
botones.

------------------------------------------------------------------------

## 10. Compilación y programación

### 10.1. Requisitos

-   MikroC PRO for PIC.
-   Microcontrolador PIC18F4550.
-   Programador compatible con el PIC18F4550.
-   Fuente de alimentación adecuada para la etapa de control y potencia.
-   Drivers DRV8825 y motores conectados de acuerdo con el circuito.

Proteus 8 Professional se utilizó para la validación electrónica y
SolidWorks 2025 para el diseño mecánico. Los archivos nativos de estos
proyectos no forman parte de la estructura actual del repositorio.

### 10.2. Compilar el firmware

1.  Clonar o descargar este repositorio.
2.  Abrir MikroC PRO for PIC.
3.  Crear un proyecto para el microcontrolador PIC18F4550.
4.  Configurar la frecuencia del oscilador de acuerdo con el hardware
    físico.
5.  Incorporar el archivo `src/main.c`.
6.  Revisar las conexiones de la LCD y las definiciones de los pines.
7.  Compilar el programa.
8.  Corregir cualquier error de compilación.
9.  Generar el archivo HEX.

El repositorio incluye un firmware compilado previamente en
`build/firmware.hex`. Para reproducir exactamente la compilación se
requiere conocer y configurar los mismos parámetros del proyecto
original, incluyendo el oscilador y los bits de configuración.

### 10.3. Programar el PIC18F4550

1.  Conectar el PIC18F4550 al programador compatible.
2.  Abrir el software de programación.
3.  Seleccionar el dispositivo PIC18F4550.
4.  Cargar el archivo `build/firmware.hex` o el HEX recién compilado.
5.  Verificar que el programador reconozca el dispositivo.
6.  Programar el microcontrolador.
7.  Comprobar las conexiones antes de energizar el sistema.

------------------------------------------------------------------------

## 11. Alimentación y seguridad eléctrica

La documentación del proyecto especifica una fuente conmutada de 24 V DC
/ 10 A para la etapa de potencia.

Antes de operar el prototipo:

-   Verificar la polaridad de la fuente.
-   Revisar las conexiones de alimentación de los módulos DRV8825.
-   Ajustar el límite de corriente de cada driver conforme a la
    corriente nominal del motor y a las características de la placa
    utilizada.
-   Comprobar las conexiones de las bobinas de los motores.
-   Utilizar disipadores y ventilación apropiados.
-   Mantener una referencia de tierra común entre las señales de control
    y los drivers, de acuerdo con el diseño eléctrico.
-   No conectar ni desconectar motores mientras los drivers estén
    energizados.
-   Evitar cortocircuitos y revisar el cableado antes de encender.

**Advertencia:** una conexión incorrecta o un ajuste inadecuado de
corriente puede dañar los drivers, los motores o el microcontrolador. La
corriente nominal del motor no debe confundirse con el voltaje de
alimentación del driver.

------------------------------------------------------------------------

## 12. Pruebas y resultados

El reporte técnico documenta la validación mediante simulación en
Proteus 8 Professional y pruebas sobre el prototipo físico.

Durante las pruebas se verificaron:

-   Inicialización del PIC18F4550.
-   Comunicación paralela con la pantalla LCD 16 × 2.
-   Lectura de los tres pulsadores.
-   Generación de señales STEP.
-   Selección de dirección mediante DIR.
-   Operación de los módulos DRV8825.
-   Movimiento de los ejes X e Y.
-   Ejecución de las rutinas geométricas programadas.

### Evidencia de trazado

```{=html}
<p align="center">
```
`<img src="assets/resultado_trazos.jpeg" alt="Resultados experimentales de trazado geométrico" width="680">`{=html}
```{=html}
</p>
```
El reporte muestra pruebas de movimiento coordinado y resultados físicos
de trazos sobre papel, incluyendo figuras superpuestas.

### Observaciones experimentales

**Calibración de corriente en los DRV8825:** el ajuste de VREF influye
en el torque disponible y en el calentamiento de los motores y drivers.

**Pérdida de pasos:** una carga elevada, fricción o una configuración de
corriente inadecuada pueden ocasionar que el motor no complete el
movimiento solicitado.

**Vibraciones y holgura mecánica:** la rigidez de la estructura MDF y
las tolerancias de los elementos mecánicos pueden producir desviaciones
en los trazos y en los vértices.

**Sentido de giro:** fue necesario verificar la correspondencia entre
los niveles lógicos de DIR y el sentido físico de movimiento de cada
eje.

------------------------------------------------------------------------

## 13. Limitaciones conocidas

El firmware incluido corresponde a un trazador geométrico con rutinas
predefinidas. Es importante distinguir sus capacidades actuales de las
funciones que podrían incorporarse en versiones posteriores.

-   No incluye un intérprete de G-code.
-   No dispone de comunicación serial para enviar trayectorias desde una
    computadora.
-   No incorpora sensores de posición ni encoders de retroalimentación.
-   No implementa una rutina de homing con finales de carrera.
-   No cuenta con un sistema de coordenadas configurable por el usuario.
-   Los desplazamientos se definen mediante cantidades fijas de pulsos.
-   La función `MoverXY()` genera la misma cantidad de pulsos para ambos
    motores; por ello, no constituye un interpolador lineal general para
    cualquier pendiente.
-   Las rutinas de movimiento son bloqueantes.
-   La precisión depende de la calibración, la transmisión mecánica, la
    corriente del driver y la ausencia de pérdida de pasos.

Estas limitaciones describen el firmware presente en `src/main.c` y no
impiden que el hardware sirva como plataforma para desarrollar nuevas
funciones.

------------------------------------------------------------------------

## 14. Posibles mejoras

Algunas extensiones que pueden desarrollarse a partir de esta versión
son:

  -----------------------------------------------------------------------
  Mejora                              Propósito
  ----------------------------------- -----------------------------------
  Interpolación de Bresenham          Coordinar los pulsos de X e Y para
                                      obtener líneas con diferentes
                                      pendientes

  Conversión de milímetros a pasos    Definir movimientos mediante
                                      unidades físicas

  G-code                              Permitir la ejecución de
                                      trayectorias CNC estándar

  Comunicación serial                 Enviar instrucciones desde una
                                      computadora

  Finales de carrera                  Establecer límites físicos y
                                      referencias

  Homing                              Definir un origen de máquina

  Perfiles de aceleración             Reducir vibraciones y pérdida de
                                      pasos

  Control de herramienta              Incorporar elevación y descenso del
                                      marcador

  Calibración mecánica                Mejorar la correspondencia entre
                                      desplazamiento solicitado y real

  Interfaz gráfica                    Facilitar la selección y envío de
                                      trayectorias
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 15. Estructura del repositorio

``` text
mini-CNC-XY-PIC18F4550/
│
├── README.md
├── LICENSE
│
├── assets/
│   ├── electronica_lcd.jpeg
│   ├── prototipo_cnc.jpeg
│   └── resultado_trazos.jpeg
│
├── build/
│   └── firmware.hex
│
├── docs/
│   └── Technical_Report.pdf
│
└── src/
    └── main.c
```

  Ruta                          Contenido
  ----------------------------- -----------------------------------------
  `README.md`                   Documentación principal del repositorio
  `LICENSE`                     Licencia MIT
  `assets/`                     Fotografías del prototipo y pruebas
  `build/firmware.hex`          Firmware compilado en formato Intel HEX
  `docs/Technical_Report.pdf`   Reporte técnico del proyecto
  `src/main.c`                  Código fuente del firmware

------------------------------------------------------------------------

## 16. Documentación

El reporte técnico completo se encuentra en:

[`docs/Technical_Report.pdf`](docs/Technical_Report.pdf)

Incluye:

-   Introducción y objetivos.
-   Marco teórico de CNC y motores paso a paso.
-   Descripción del DRV8825 y del PIC18F4550.
-   Diseño de la estructura mecánica.
-   Lista de materiales.
-   Metodología de desarrollo.
-   Diseño CAD y construcción del prototipo.
-   Validación electrónica e interfaz de usuario.
-   Pruebas de trazado geométrico.
-   Resultados y conclusiones.

------------------------------------------------------------------------

## 17. Autores y créditos

Proyecto desarrollado en la Universidad de Guadalajara, Centro
Universitario de Ciencias Exactas e Ingenierías (CUCEI), como parte de
la unidad de aprendizaje **Seminario de Solución de Problemas de
Sistemas Embebidos**.

**Autores:**

-   Adonay Reynoso Jaimes
-   Jorge Ávila Ávila

**Áreas de trabajo:**

-   Sistemas embebidos.
-   Programación de microcontroladores.
-   Electrónica digital y de potencia.
-   Control de motores paso a paso.
-   Diseño mecánico CAD.
-   Automatización y robótica.

------------------------------------------------------------------------

## 18. Licencia

Este proyecto se distribuye bajo los términos de la licencia **MIT**.
Consulta el archivo [`LICENSE`](LICENSE) para conocer las condiciones de
uso, copia, modificación y distribución.

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}Mini CNC XY ---
PIC18F4550`</strong>`{=html}`<br>`{=html} Universidad de Guadalajara ·
CUCEI · Ingeniería Robótica `<br>`{=html}`<br>`{=html}
`<em>`{=html}Desarrollo e integración de sistemas embebidos aplicados a
la automatización.`</em>`{=html}
```{=html}
</p>
```
