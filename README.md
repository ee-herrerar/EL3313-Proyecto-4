# EL3313 Proyecto 4: Control de corriente en un inversor monofasico mediante un regulador PR discreto sobre MicroBlaze V

Proyecto del curso EL3313 Taller de Diseño Digital, realizado en conjunto con EL4201 Procesamiento Electrónico de Potencia (Escuela de Ingeniería Electrónica, Tecnológico de Costa Rica, II Semestre 2026).

## Resumen del proyecto

Implementar un sistema embebido que regule la corriente de una carga RL alimentada por un inversor monofásico en puente H, de forma que siga una referencia senoidal de 50 Hz (0,2, 0,5 y 1,0 A pico) con una alimentación de 12 a 24 V. Un procesador MicroBlaze V (RISC-V de 32 bits sobre la FPGA) ejecuta en software un controlador proporcional-resonante (PR) discreto. Cuatro bloques de hardware se encargan de lo que exige temporización precisa: PWM Modulación PWM unipolar con tiempo muerto programable, tres frecuencias de conmutación, protección por falla y señal de sincronización hacia el ADC, un XADC Mide la corriente de la carga (12 bits, rango de 0 a 1 V), sincronizado con el PWM, un timer que sirve para la interrupción periódica que fija el período del lazo de control y por ultimo una AXI uarth que 	Exporta a la PC las muestras de corriente almacenadas.

## Arquitectura del sistema

El sistema se integra mediante el Block Design EL3313_P4, cuyo módulo superior es EL3313_P4_wrapper. El diseño incorpora los siguientes bloques principales:

microblaze_riscv_0: procesador MicroBlaze V de 32 bits que ejecuta el software de control.

pwm_axi_lite_0: periférico PWM personalizado para la generación de las señales de conmutación del inversor.

xadc_wiz_0: adquisición de las señales analógicas correspondientes a la medición de corriente.

axi_timer_0: temporizador encargado de establecer el período del lazo de control.

AXI Interrupt Controller: controlador de interrupciones del procesador.

axi_uartlite_0: comunicación serial entre la FPGA y la computadora.

axi_gpio_0: lectura de los botones de la tarjeta FPGA.

Clocking Wizard: generación del reloj del sistema.

Block RAM: almacenamiento de instrucciones y datos del procesador.

AXI SmartConnect: interconexión entre el procesador y los periféricos.

El PWM es el único periférico de diseño propio; los demás corresponden a IP proporcionadas por AMD.

La comunicación entre el procesador y los periféricos se realiza mediante AXI4-Lite y registros mapeados en memoria.

## Estructura del repositorio

- `archivos-vivado/EL3313-P4.xpr`: proyecto de Vivado para la integración del sistema sobre la Basys 3.
- `archivos-vivado/EL3313-P4.srcs/sources_1/bd/EL3313_P4/`: Block Design del sistema, procesador MicroBlaze V, interconexión AXI y configuración de las IP.
- `archivos-vivado/EL3313-P4.srcs/constrs_1/`: restricciones de pines y señales de la FPGA.
- `archivos-vivado/EL3313_P4_wrapper.xsa`: plataforma de hardware exportada para el desarrollo del software en Vitis.
- `archivos-vivado/pwm/pwm_axi_lite.sv`: implementación del periférico PWM unipolar en SystemVerilog.
- `archivos-vivado/pwm/tb_pwm_axi_lite.sv`: banco de pruebas del periférico PWM.
- `ip_repo/pwm_axi_lite/`: periférico PWM empaquetado como IP personalizada para su integración mediante AXI4-Lite en Vivado.
- `software/main.c`: aplicación principal, inicialización de periféricos, manejo de interrupciones y validación del sistema.
- `software/pr.c` y `pr.h`: implementación del controlador proporcional-resonante discreto.
- `software/pwm.c` y `pwm.h`: interfaz de configuración y acceso a los registros del periférico PWM.
- `software/xadc.c` y `xadc.h`: adquisición y conversión de las muestras de corriente.
- `software/buffer.c` y `buffer.h`: almacenamiento de muestras de corriente.
- `software/gpio.c` y `gpio.h`: interfaz de acceso a los botones de la tarjeta FPGA.
- `docs/diseno/diseno.md`: especificación y arquitectura del sistema.
- `docs/diseno/figuras/`: diagramas y figuras del diseño.
- `docs/informe/informe.md`: documento técnico final del proyecto.
- `docs/informe/figuras-informe/`: resultados de simulación, mediciones experimentales y figuras del informe técnico.

## dependencias y archivos clave

Para reproducir el proyecto se requiere:

Hardware

Elemento	Detalle
Tarjeta FPGA	Digilent Basys 3 (Artix-7 xc7a35tcpg236-1) y cable USB micro-B
Etapa de potencia	Puente H con MOSFET y drivers de compuerta, carga RL, sensor o resistencia de medición de corriente, fuente DC de 12 a 24 V con limitación de corriente
Instrumentos	Osciloscopio (idealmente con sonda diferencial) y multímetro

Software

Herramienta	Versión	Uso
Vivado	2025.1 o posterior (desarrollado y probado con 2026.1); debe incluir MicroBlaze V	Síntesis, implementación, simulación
Vitis	La misma versión que Vivado	Compilar y depurar el software en C
Git	cualquiera	Clonar el repositorio
Terminal serie	PuTTY, Tera Term o minicom	Ver la salida de la UART
Icarus Verilog 12 o Verilator 5 (opcional)		Simular el PWM fuera de Vivado

## Reproducción y síntesis

## ejecucion
