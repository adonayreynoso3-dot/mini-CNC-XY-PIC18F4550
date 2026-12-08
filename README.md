# Mini CNC Plotter de 2 Ejes (X-Y) con PIC18F4550

<p align="center">
  <img src="assets/prototipo_cnc.jpeg" alt="Prototipo físico de la Mini CNC XY" width="700">
</p>

<p align="center">
  <strong>Diseño, construcción e implementación de una máquina CNC cartesiana de dos ejes para trazado automatizado de figuras geométricas.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microcontrolador-PIC18F4550-blue?style=for-the-badge" alt="PIC18F4550">
  <img src="https://img.shields.io/badge/Lenguaje-C-orange?style=for-the-badge" alt="Lenguaje C">
  <img src="https://img.shields.io/badge/IDE-MikroC%20PRO-red?style=for-the-badge" alt="MikroC">
  <img src="https://img.shields.io/badge/CAD-SolidWorks%202025-red?style=for-the-badge" alt="SolidWorks">
  <img src="https://img.shields.io/badge/Simulación-Proteus%208-green?style=for-the-badge" alt="Proteus">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License">
</p>

<p align="center">
  <a href="#-descripción-del-proyecto">Descripción</a> •
  <a href="#-arquitectura-del-sistema">Arquitectura</a> •
  <a href="#-hardware-y-componentes">Hardware</a> •
  <a href="#-firmware-y-programación">Firmware</a> •
  <a href="#-resultados-experimentales">Resultados</a> •
  <a href="#-documentación">Documentación</a>
</p>

---

## 1. Descripción del proyecto

Este repositorio contiene el desarrollo de una **Mini Máquina CNC Plotter de dos ejes (X-Y)**, diseñada y construida como una plataforma de automatización electromecánica de bajo costo, utilizando un microcontrolador **PIC18F4550** como unidad central de procesamiento.

El proyecto integra conocimientos de electrónica digital, programación de microcontroladores, control de motores paso a paso, electrónica de potencia, diseño mecánico CAD y sistemas embebidos.

La máquina permite realizar movimientos cartesianos en dos ejes ortogonales mediante dos motores paso a paso NEMA 17, controlados por módulos DRV8825. A través de tres pulsadores físicos, el usuario puede seleccionar diferentes rutinas de trazado geométrico:

- Cuadrado.
- Triángulo.
- Rombo.

Una pantalla LCD de 16 × 2 caracteres permite visualizar el estado del sistema y la figura que se encuentra en ejecución.

El firmware fue desarrollado en lenguaje C mediante **MikroC PRO for PIC**, implementando rutinas de generación de pulsos STEP/DIR, control de dirección de giro y secuencias de movimiento para ambos ejes.

La estructura mecánica fue diseñada mediante SolidWorks 2025 y construida utilizando MDF, husillos trapezoidales T8, guías lineales de acero y rodamientos SC8UU.

El prototipo fue sometido a pruebas de funcionamiento mediante simulación electrónica en Proteus 8 Professional y validación física del sistema ensamblado.

### Información académica

| Dato | Descripción |
|---|---|
| Proyecto | Diseño e implementación de una Mini CNC de dos ejes |
| Institución | Universidad de Guadalajara |
| Centro universitario | CUCEI |
| Carrera | Ingeniería en Robótica |
| Asignatura | Seminario de Solución de Problemas de Sistemas Embebidos |
| Microcontrolador | PIC18F4550 |
| Lenguaje | C |
| Entorno de desarrollo | MikroC PRO for PIC |
| Diseño mecánico | SolidWorks 2025 |
| Simulación electrónica | Proteus 8 Professional |
| Año de desarrollo | 2026 |

**Autores:**
- Adonay Reynoso Jaimes
- Jorge Ávila Ávila

---

## 2. Objetivos del proyecto

### Objetivo general

Diseñar e implementar una máquina CNC cartesiana de dos ejes (X-Y), controlada mediante un microcontrolador PIC18F4550, capaz de ejecutar automáticamente el trazado de figuras geométricas utilizando motores paso a paso NEMA 17, drivers DRV8825 y una interfaz de usuario compuesta por una pantalla LCD y pulsadores físicos.

### Objetivos específicos

1. Diseñar una estructura mecánica cartesiana que permita el desplazamiento independiente de los ejes X e Y.
2. Implementar el control de motores paso a paso bipolares mediante señales digitales STEP y DIR.
3. Desarrollar el firmware de control utilizando lenguaje C y MikroC PRO for PIC.
4. Implementar una interfaz de usuario mediante una pantalla LCD 16 × 2.
5. Incorporar pulsadores para seleccionar las rutinas de trazado.
6. Desarrollar secuencias de movimiento para dibujar figuras geométricas.
7. Diseñar e integrar las etapas electrónicas, mecánicas y de potencia.
8. Validar el funcionamiento mediante simulación y pruebas físicas.
9. Evaluar el comportamiento del prototipo e identificar sus limitaciones mecánicas y electrónicas.

---

## 3. Arquitectura del sistema

La máquina está organizada en cuatro subsistemas principales:

1. **Unidad de control:** procesa las entradas de los pulsadores y ejecuta las instrucciones del programa.
2. **Interfaz de usuario:** permite seleccionar las figuras y visualizar el estado del sistema.
3. **Etapa de potencia:** recibe las señales digitales del PIC18F4550 y controla los motores paso a paso.
4. **Sistema mecánico:** transforma el movimiento rotacional de los motores en desplazamientos lineales sobre los ejes X e Y.

### 3.1. Diagrama general de bloques

```mermaid
flowchart TD
    A["Alimentación eléctrica"] --> B["PIC18F4550"]

    subgraph HMI["Interfaz de usuario"]
        C["Botón cuadrado"]
        D["Botón triángulo"]
        E["Botón rombo"]
        F["LCD 16x2"]
    end

    subgraph CONTROL["Unidad de procesamiento"]
        B --> G["Lectura de entradas"]
        G --> H["Selección de rutina"]
        H --> I["Generación STEP / DIR"]
    end

    C --> G
    D --> G
    E --> G
    B --> F

    subgraph POTENCIA["Etapa de potencia"]
        I --> J["DRV8825 - Eje X"]
        I --> K["DRV8825 - Eje Y"]
        J --> L["Motor NEMA 17 - X"]
        K --> M["Motor NEMA 17 - Y"]
    end

    subgraph MECANICA["Sistema mecánico"]
        L --> N["Husillo T8 - X"]
        M --> O["Husillo T8 - Y"]
        N --> P["Movimiento cartesiano"]
        O --> P
        P --> Q["Herramienta de trazado"]
    end
```

### 3.2. Flujo de funcionamiento

El funcionamiento general del sistema es el siguiente:

1. Se energiza el circuito de control y la etapa de potencia.
2. El PIC18F4550 configura sus puertos de entrada y salida.
3. Se inicializa la pantalla LCD.
4. Se muestra el mensaje de bienvenida.
5. El sistema permanece en espera de una selección del usuario.
6. Al presionar uno de los pulsadores, se identifica la figura solicitada.
7. Se ejecuta la secuencia de movimientos correspondiente.
8. Los motores reciben las señales STEP y DIR.
9. Los husillos T8 convierten el movimiento rotacional en desplazamiento lineal.
10. La herramienta realiza el trazado de la figura sobre la superficie de trabajo.
11. Al finalizar, el sistema regresa al estado de espera.

---

## 4. Hardware y componentes

### 4.1. Microcontrolador PIC18F4550

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/4/4b/PIC18F4550.jpg" alt="Microcontrolador PIC18F4550" width="300">
</p>

El PIC18F4550 constituye la unidad central de procesamiento del proyecto.

Sus principales responsabilidades son:

- Configurar los puertos digitales.
- Leer los pulsadores de selección.
- Ejecutar las rutinas geométricas.
- Generar las señales STEP para los drivers.
- Establecer la dirección de giro mediante DIR.
- Actualizar la pantalla LCD.

### 4.2. Motores paso a paso NEMA 17

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/1/1e/NEMA17_stepper_motor.jpg" alt="Motor paso a paso NEMA 17" width="300">
</p>

Se utilizan dos motores paso a paso bipolares NEMA 17, uno para cada eje.

| Característica | Especificación |
|---|---|
| Tipo | Motor paso a paso bipolar |
| Número de motores | 2 |
| Corriente nominal | 1.5 A por fase |
| Ángulo de paso | 1.8° |
| Pasos por revolución | 200 |
| Torque de retención | 0.42 N·m |
| Alimentación de la etapa de potencia | 24 V DC |

Los motores permiten controlar el desplazamiento de los carros mecánicos mediante secuencias de pulsos eléctricos.

### 4.3. Drivers DRV8825

<p align="center">
  <img src="https://www.pololu.com/picture/view/0J4234" alt="Driver de motor paso a paso DRV8825" width="300">
</p>

Los módulos DRV8825 funcionan como interfaces de potencia entre el PIC18F4550 y los motores NEMA 17.

Se utiliza un driver independiente para cada eje.

Sus funciones principales son:

- Controlar motores paso a paso bipolares.
- Interpretar las señales STEP y DIR.
- Regular la corriente de los motores.
- Permitir diferentes resoluciones de micropasos.
- Proporcionar protección ante determinadas condiciones eléctricas y térmicas.

**Importante:** el ajuste de corriente mediante VREF es fundamental para evitar sobrecalentamiento, pérdida de torque y pérdida de pasos.

### 4.4. Pantalla LCD 16 × 2

<p align="center">
  <img src="assets/electronica_lcd.jpeg" alt="Circuito electrónico y pantalla LCD del proyecto" width="650">
</p>

La pantalla LCD permite visualizar información relacionada con el funcionamiento de la máquina.

Mensajes implementados:

- `MINI CNC XY`
- `PIC18F4550`
- `SISTEMA OK`
- `DIBUJANDO CUADRADO`
- `DIBUJANDO TRIANGULO`
- `DIBUJANDO ROMBO`

La comunicación se realiza en modo paralelo de 4 bits, utilizando seis señales del puerto B del microcontrolador.

### 4.5. Componentes electrónicos

| Componente | Especificación | Cantidad |
|---|---|---:|
| Microcontrolador | PIC18F4550 DIP-40 | 1 |
| Pantalla | LCD 16 × 2 | 1 |
| Drivers | DRV8825 | 2 |
| Motores | NEMA 17 bipolares | 2 |
| Fuente | 24 V DC / 10 A | 1 |
| Pulsadores | Push-button normalmente abiertos | 3 |
| Ventilador | 12 V / 24 V DC | 1 |

### 4.6. Componentes mecánicos

| Componente | Especificación | Cantidad |
|---|---|---:|
| Base estructural | MDF de 18 mm | Varias piezas |
| Estructura auxiliar | MDF de 15 mm | Varias piezas |
| Husillos | T8 con tuercas de bronce | 2 |
| Guías lineales | Barras de acero cromado de 8 mm | 4 |
| Rodamientos | SC8UU | 8 |
| Acoplamientos | Flexibles de aluminio de 5 a 8 mm | 2 |
| Soportes | SK8 y rodamientos de apoyo | 4 |

---

## 5. Diseño mecánico

El sistema mecánico utiliza una arquitectura cartesiana de dos grados de libertad.

Cada eje está constituido por un motor paso a paso, un husillo de transmisión, guías lineales y elementos de soporte.

### 5.1. Características constructivas

- Estructura fabricada en MDF.
- Dos ejes de desplazamiento ortogonales.
- Transmisión mediante husillos trapezoidales T8.
- Guías lineales de acero cromado de 8 mm.
- Rodamientos lineales SC8UU.
- Acoplamientos flexibles entre motores y husillos.
- Herramienta de escritura instalada en el carro móvil.

### 5.2. Área de trabajo

| Parámetro | Valor |
|---|---|
| Configuración | Cartesiana X-Y |
| Número de ejes | 2 |
| Área útil aproximada | 100 × 100 mm |
| Transmisión | Husillos T8 |
| Movimiento | Lineal en X e Y |
| Aplicación | Trazado de figuras geométricas |

### 5.3. Prototipo físico

<p align="center">
  <img src="assets/prototipo_cnc.jpeg" alt="Vista general del prototipo Mini CNC" width="750">
</p>

La construcción integra la estructura mecánica, los motores, el sistema de transmisión y el circuito electrónico de control.

El diseño fue realizado considerando la ortogonalidad de los ejes y la estabilidad de los elementos móviles.

---

## 6. Asignación de pines del PIC18F4550

La siguiente tabla muestra las conexiones utilizadas en el firmware disponible en el repositorio.

### 6.1. Control de motores

| Señal | Puerto del PIC | Función |
|---|---|---|
| X_STEP | RA0 | Pulso de avance del eje X |
| X_DIR | RD0 | Dirección de giro del eje X |
| Y_STEP | RA2 | Pulso de avance del eje Y |
| Y_DIR | RD1 | Dirección de giro del eje Y |

### 6.2. Interfaz LCD

La pantalla utiliza comunicación paralela de cuatro bits.

| Señal LCD | Pin del PIC |
|---|---|
| RS | RB0 |
| EN | RB1 |
| D4 | RB2 |
| D5 | RB3 |
| D6 | RB4 |
| D7 | RB5 |

### 6.3. Pulsadores

| Pulsador | Pin del PIC | Función |
|---|---|---|
| Cuadrado | RC0 | Ejecutar cuadrado |
| Triángulo | RC1 | Ejecutar triángulo |
| Rombo | RC2 | Ejecutar rombo |

Los pulsadores están configurados como entradas digitales y el firmware detecta su activación mediante nivel lógico bajo.

**Nota:** el circuito debe contar con niveles lógicos definidos mediante las conexiones de polarización correspondientes. La configuración eléctrica completa de los pulsadores y las señales auxiliares debe consultarse en el esquema de conexión del montaje.

---

## 7. Firmware y programación

El firmware principal se encuentra en:

```text
src/main.c
```

Fue desarrollado en lenguaje C utilizando MikroC PRO for PIC.

Su estructura se basa en funciones independientes para controlar cada motor y ejecutar las trayectorias geométricas.

### 7.1. Configuración inicial

Durante el inicio se configuran los puertos del microcontrolador:

```c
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

Con esta configuración:

- Se deshabilitan las funciones analógicas de los pines correspondientes.
- Se configuran los puertos A y D como salidas.
- Se configuran RC0, RC1 y RC2 como entradas.
- Se inicializan los registros de salida en cero.

### 7.2. Generación de pulsos STEP

El movimiento de los motores se produce mediante pulsos digitales.

Ejemplo de la función utilizada para el eje X:

```c
void PasoX(){
   X_STEP = 1;
   Delay_us(1500);

   X_STEP = 0;
   Delay_us(1500);
}
```

El mismo principio se utiliza para el eje Y.

Cada ciclo contiene:

- 1500 microsegundos en nivel alto.
- 1500 microsegundos en nivel bajo.

Por lo tanto, el periodo nominal de cada ciclo de pulsos es de aproximadamente 3000 microsegundos, sin considerar el tiempo adicional de ejecución de instrucciones.

### 7.3. Funciones de movimiento

El firmware implementa tres funciones principales:

**MoverX()**

Permite desplazar el eje X mediante una cantidad determinada de pulsos.

```c
void MoverX(long pasos, char dir){
   X_DIR = dir;

   for(i=0; i<pasos; i++){
      PasoX();
   }
}
```

**MoverY()**

Permite desplazar el eje Y.

```c
void MoverY(long pasos, char dir){
   Y_DIR = dir;

   for(i=0; i<pasos; i++){
      PasoY();
   }
}
```

**MoverXY()**

Permite generar pulsos simultáneos para ambos motores.

```c
void MoverXY(long pasos, char dirX, char dirY){
   X_DIR = dirX;
   Y_DIR = dirY;

   for(i=0; i<pasos; i++){
      PasoXY();
   }
}
```

La función MoverXY genera el mismo número de pulsos para ambos ejes durante esa operación, produciendo movimientos diagonales.

### 7.4. Rutinas geométricas

El sistema dispone de tres rutinas de trazado.

#### A. Cuadrado

<p align="center">
  <img src="assets/resultado_trazos.jpeg" alt="Resultados de trazado de figuras geométricas" width="550">
</p>

La función `DibujarCuadrado()` ejecuta cuatro desplazamientos secuenciales:

1. Avance del eje X.
2. Avance del eje Y.
3. Regreso del eje X.
4. Regreso del eje Y.

Secuencia programada:

```c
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

#### B. Triángulo

La función `DibujarTriangulo()` realiza una secuencia de desplazamientos horizontales y diagonales.

```c
void DibujarTriangulo(){
   Lcd_Cmd(_LCD_CLEAR);
   Lcd_Out(1,1,"DIBUJANDO");
   Lcd_Out(2,1,"TRIANGULO");

   MoverX(2000, 1);

   MoverXY(1000, 0, 1);

   MoverXY(1000, 0, 0);
}
```

La secuencia combina movimientos individuales y movimientos simultáneos de los dos ejes.

#### C. Rombo

La función `DibujarRombo()` utiliza cuatro movimientos diagonales.

```c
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

Cada desplazamiento modifica la dirección de los motores y genera pulsos simultáneos para producir los lados de la figura.

**Consideración técnica:** las rutinas actuales utilizan cantidades fijas de pulsos. No implementan todavía un interpolador lineal general tipo Bresenham, coordenadas G-code, control de posición mediante encoders ni compensación de errores mecánicos.

---

## 8. Interfaz de usuario

La interacción con la máquina se realiza mediante tres botones físicos.

| Entrada | Acción |
|---|---|
| RC0 | Dibujar cuadrado |
| RC1 | Dibujar triángulo |
| RC2 | Dibujar rombo |

### Estados de operación

```mermaid
stateDiagram-v2
    [*] --> Inicializacion
    Inicializacion --> SistemaOK
    SistemaOK --> DibujandoCuadrado: Botón RC0
    SistemaOK --> DibujandoTriangulo: Botón RC1
    SistemaOK --> DibujandoRombo: Botón RC2

    DibujandoCuadrado --> SistemaOK
    DibujandoTriangulo --> SistemaOK
    DibujandoRombo --> SistemaOK
```

La programación incluye un retardo de 200 ms después de detectar un pulsador, utilizado como mecanismo básico de antirrebote.

Después de ejecutar la figura, el programa espera a que el botón sea liberado y posteriormente regresa al estado `SISTEMA OK`.

---

## 9. Estructura del repositorio

El proyecto está organizado para separar el código fuente, el firmware compilado, las fotografías y la documentación técnica.

```text
mini-CNC-XY-PIC18F4550/
│
├── README.md
│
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

### Descripción de directorios

| Directorio / Archivo | Descripción |
|---|---|
| `src/` | Código fuente del microcontrolador |
| `src/main.c` | Programa principal del proyecto |
| `build/` | Archivos compilados |
| `build/firmware.hex` | Firmware en formato Intel HEX |
| `assets/` | Fotografías del prototipo y resultados |
| `docs/` | Documentación técnica del proyecto |
| `docs/Technical_Report.pdf` | Reporte técnico completo |
| `LICENSE` | Licencia de distribución MIT |
| `README.md` | Documentación principal del repositorio |

---

## 10. Requisitos de software

Para modificar y compilar el proyecto se requiere:

| Herramienta | Aplicación |
|---|---|
| MikroC PRO for PIC | Desarrollo y compilación del firmware |
| Proteus 8 Professional | Simulación electrónica |
| SolidWorks 2025 | Diseño mecánico CAD |
| PICkit compatible | Programación del microcontrolador |
| MPLAB compatible | Herramientas auxiliares de programación y depuración |

### 10.1. Compilación del firmware

1. Descargar o clonar el repositorio.
2. Abrir MikroC PRO for PIC.
3. Crear o configurar un proyecto para el PIC18F4550.
4. Seleccionar el microcontrolador correcto.
5. Configurar la frecuencia del oscilador de acuerdo con el hardware implementado.
6. Incorporar el archivo `src/main.c`.
7. Verificar la configuración de las conexiones de la pantalla LCD.
8. Compilar el programa.
9. Revisar los posibles errores y advertencias.
10. Generar el archivo `.hex`.

**Importante:** el repositorio contiene el código fuente y un firmware previamente compilado. La configuración original completa del proyecto de MikroC, incluyendo sus opciones de compilación y configuración de bits, no está incluida en la estructura actual.

### 10.2. Programación del PIC18F4550

Una vez generado el archivo HEX:

1. Conectar el PIC18F4550 al programador compatible.
2. Abrir el software de programación correspondiente.
3. Seleccionar el dispositivo PIC18F4550.
4. Cargar `build/firmware.hex` o el nuevo archivo HEX generado.
5. Verificar que el dispositivo sea reconocido.
6. Programar el microcontrolador.
7. Verificar las conexiones del circuito.
8. Energizar el sistema y comprobar la inicialización de la LCD.

---

## 11. Alimentación y consideraciones eléctricas

La etapa de potencia utiliza una fuente conmutada de 24 V DC y 10 A para alimentar los módulos de control de motores.

Es importante considerar los siguientes puntos durante el montaje:

- Ajustar la corriente de los DRV8825 de acuerdo con las especificaciones de los motores y los módulos.
- Verificar la orientación de las conexiones de los devanados.
- Comprobar la conexión de las señales STEP y DIR.
- Mantener una referencia de tierra común entre las etapas de control y potencia, conforme al diseño eléctrico.
- Evitar conectar o desconectar motores con los drivers energizados.
- Utilizar disipadores y ventilación apropiados.
- Revisar la polaridad de la alimentación antes de energizar.
- Comprobar que los niveles eléctricos de las señales sean compatibles.

**Precaución:** los drivers DRV8825 pueden dañarse por conexiones incorrectas, cortocircuitos o desconexión de motores durante su funcionamiento.

---

## 12. Resultados experimentales

<p align="center">
  <img src="assets/resultado_trazos.jpeg" alt="Resultados físicos de las pruebas de trazado" width="700">
</p>

Durante las pruebas experimentales se verificó la integración de los subsistemas electrónico, mecánico y de programación.

### 12.1. Validación electrónica

Se comprobó:

- Inicialización del PIC18F4550.
- Funcionamiento de la pantalla LCD.
- Lectura de los tres pulsadores.
- Generación de señales STEP.
- Selección de dirección mediante DIR.
- Operación de los drivers DRV8825.

### 12.2. Validación mecánica

Se verificó:

- Desplazamiento del eje X.
- Desplazamiento del eje Y.
- Funcionamiento de los husillos T8.
- Movimiento coordinado de ambos ejes.
- Desplazamiento de la herramienta de escritura.
- Estabilidad general del prototipo durante las pruebas.

### 12.3. Pruebas de trazado

Se realizaron pruebas físicas de las rutinas geométricas programadas.

<p align="center">
  <img src="assets/prototipo_cnc.jpeg" alt="Máquina CNC ensamblada" width="48%">
  <img src="assets/electronica_lcd.jpeg" alt="Electrónica y pantalla LCD" width="48%">
</p>

<p align="center">
  <img src="assets/resultado_trazos.jpeg" alt="Trazos realizados por la máquina" width="600">
</p>

Los resultados permitieron comprobar la capacidad del prototipo para ejecutar movimientos automáticos y producir trazos geométricos sobre una superficie plana.

### 12.4. Problemáticas identificadas

Durante la implementación se identificaron algunas condiciones que afectan el desempeño:

**Calibración de corriente**

El ajuste incorrecto de VREF en los DRV8825 puede provocar calentamiento excesivo o insuficiente torque en los motores.

**Pérdida de pasos**

Las variaciones de carga, la fricción y las aceleraciones mecánicas pueden provocar que el motor no complete todos los desplazamientos solicitados.

**Vibraciones mecánicas**

La estructura y los elementos de transmisión pueden introducir vibraciones durante los movimientos.

**Holgura mecánica**

Las tolerancias de los husillos, tuercas y soportes pueden producir diferencias entre la posición solicitada y la posición física alcanzada.

**Sincronización**

Las rutinas actuales utilizan secuencias de pulsos fijas y movimientos simultáneos con igual cantidad de pasos. Esto limita la generación de trayectorias con pendientes arbitrarias.

---

## 13. Mejoras futuras

El proyecto constituye una plataforma funcional para experimentar con sistemas CNC y control embebido. A partir de la arquitectura actual se pueden desarrollar las siguientes mejoras:

| Mejora | Descripción |
|---|---|
| Interpolación lineal | Implementar algoritmo de Bresenham para trayectorias generales |
| G-code | Incorporar interpretación de comandos G0 y G1 |
| Comunicación serial | Enviar instrucciones desde una computadora |
| Interfaz gráfica | Desarrollar una aplicación de control |
| Calibración de ejes | Convertir coordenadas en milímetros a pulsos |
| Finales de carrera | Incorporar sensores de referencia y protección |
| Homing | Implementar rutina de posicionamiento inicial |
| Control de velocidad | Incorporar perfiles de aceleración y desaceleración |
| Mejor precisión | Reducir holguras y mejorar la transmisión |
| Control de herramienta | Incorporar un mecanismo de elevación y descenso del marcador |
| Posicionamiento | Incorporar sensores de retroalimentación si se requiere |

Estas mejoras permitirían evolucionar el prototipo desde un trazador geométrico de rutinas predefinidas hacia una plataforma CNC programable.

---

## 14. Documentación técnica

El repositorio incluye el reporte técnico del proyecto en formato PDF.

**Documento:** `docs/Technical_Report.pdf`

El documento contiene:

- Introducción y objetivos.
- Marco teórico.
- Descripción de motores paso a paso.
- Funcionamiento de los drivers DRV8825.
- Características del PIC18F4550.
- Diseño mecánico.
- Lista de materiales.
- Metodología de desarrollo.
- Resultados experimentales.
- Evidencia fotográfica.
- Conclusiones.

El reporte complementa la información de este README y documenta el desarrollo académico y experimental de la máquina.

---

## 15. Conclusiones

El desarrollo de esta Mini CNC Plotter de dos ejes permitió integrar diferentes áreas de la ingeniería en un sistema mecatrónico funcional.

La implementación del PIC18F4550 como unidad central de procesamiento permitió desarrollar un sistema de control embebido capaz de interpretar entradas digitales, generar secuencias de pulsos y coordinar el movimiento de dos motores paso a paso.

La incorporación de los drivers DRV8825 facilitó el control de los motores NEMA 17, mientras que la estructura mecánica basada en husillos T8 y guías lineales permitió transformar los movimientos rotacionales en desplazamientos cartesianos.

Asimismo, la pantalla LCD y los pulsadores proporcionaron una interfaz de operación sencilla e independiente de una computadora.

Las pruebas físicas demostraron la capacidad del prototipo para realizar trazados geométricos mediante rutinas previamente programadas. También permitieron identificar aspectos importantes relacionados con la calibración de corriente, la precisión mecánica, las vibraciones y la sincronización de los movimientos.

En conjunto, el proyecto representa una aplicación práctica de los sistemas embebidos y la robótica, proporcionando una base para futuras implementaciones de máquinas CNC de mayor precisión y complejidad.

---

## 16. Licencia

Este proyecto se distribuye bajo la licencia **MIT**.

Puedes consultar los términos completos en el archivo [LICENSE](LICENSE).

Copyright (c) 2026 Adonay Reynoso.

---

## 17. Créditos

Proyecto desarrollado por estudiantes de Ingeniería en Robótica de la Universidad de Guadalajara, Centro Universitario de Ciencias Exactas e Ingenierías (CUCEI).

**Autores:**

- Adonay Reynoso Jaimes
- Jorge Ávila Ávila

**Áreas de desarrollo:**

- Sistemas embebidos.
- Electrónica digital.
- Electrónica de potencia.
- Programación de microcontroladores.
- Control de motores paso a paso.
- Diseño mecánico CAD.
- Automatización y robótica.

---

<p align="center">
  <strong>Mini CNC XY — PIC18F4550</strong>
  <br>
  Desarrollo e integración de sistemas embebidos aplicados a la automatización.
  <br><br>
  <img src="https://img.shields.io/badge/Universidad_de_Guadalajara-CUCEI-blue?style=flat-square">
  <img src="https://img.shields.io/badge/Ingeniería_en_Robótica-2026-orange?style=flat-square">
</p>
