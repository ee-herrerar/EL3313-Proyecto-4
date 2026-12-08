# EL3313 Proyecto 4: Control de corriente en un inversor monofasico mediante un regulador PR discreto sobre MicroBlaze V

Repositorio del Proyecto 4 del curso EL3313 Taller de Diseño Digital, realizado en conjunto con EL4201 Procesamiento Electrónico de Potencia de la Escuela de Ingeniería Electrónica del Tecnológico de Costa Rica, II Semestre 2026. El diseño del sistema se integra mediante un procesador MicroBlaze V, periféricos comunicados por AXI4-Lite y un periférico PWM personalizado desarrollado en SystemVerilog. El algoritmo de control se implementa en C y se ejecuta sobre el procesador.

## Resumen del proyecto

Implementar un sistema embebido que regule la corriente de una carga RL alimentada por un inversor monofásico en puente H, de forma que siga una referencia senoidal de 50 Hz (0,2, 0,5 y 1,0 A pico) con una alimentación de 12 a 24 V. Un procesador MicroBlaze V (RISC-V de 32 bits sobre la FPGA) ejecuta en software un controlador proporcional-resonante (PR) discreto. Cuatro bloques de hardware se encargan de lo que exige temporización precisa: PWM Modulación PWM unipolar con tiempo muerto programable, tres frecuencias de conmutación, protección por falla y señal de sincronización hacia el ADC, un XADC Mide la corriente de la carga (12 bits, rango de 0 a 1 V), sincronizado con el PWM, un timer que sirve para la interrupción periódica que fija el período del lazo de control y por ultimo una AXI uarth que 	Exporta a la PC las muestras de corriente almacenadas.

## Arquitectura del sistema

El sistema se integra mediante el Block Design EL3313_P4, cuyo módulo superior es EL3313_P4_wrapper. El diseño incorpora los siguientes bloques principales:
- microblaze_riscv_0: procesador MicroBlaze V de 32 bits que ejecuta el software de control.
- pwm_axi_lite_0: periférico PWM personalizado para la generación de las señales de conmutación del inversor.
- xadc_wiz_0: adquisición de las señales analógicas correspondientes a la medición de corriente.
- axi_timer_0: temporizador encargado de establecer el período del lazo de control.
- AXI Interrupt Controller: controlador de interrupciones del procesador.
- axi_uartlite_0: comunicación serial entre la FPGA y la computadora.
- axi_gpio_0: lectura de los botones de la tarjeta FPGA.
- Clocking Wizard: generación del reloj del sistema.
- Block RAM: almacenamiento de instrucciones y datos del procesador.
- AXI SmartConnect: interconexión entre el procesador y los periféricos.
El PWM es el único periférico de diseño propio; los demás corresponden a IP proporcionadas por AMD. La comunicación entre el procesador y los periféricos se realiza mediante AXI4-Lite y registros mapeados en memoria.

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

### Dependencias 

Para reproducir el proyecto se requieren los siguientes elementos.
Software
- Vivado 2026.1, versión de referencia del proyecto, con soporte para Artix-7 y MicroBlaze V.
- Vitis, preferiblemente de la misma versión que Vivado, para la compilación y ejecución del software en C.
- Git para obtener el repositorio.
- Una terminal serial como PuTTY, Tera Term o minicom.
- Icarus Verilog, opcionalmente, para ejecutar simulaciones del periférico PWM fuera de Vivado.
El software utiliza las bibliotecas y controladores del BSP de AMD para acceder a los periféricos, manejar interrupciones y realizar operaciones de entrada y salida mediante AXI4-Lite.
Hardware
- Tarjeta Digilent Basys 3 con FPGA Artix-7 xc7a35tcpg236-1.
- Cable USB micro-B para programación y comunicación serial.
- Inversor monofásico en puente H con MOSFET y drivers de compuerta.
- Carga RL y circuito de medición de corriente.
- Fuente de alimentación DC de 12 a 24 V con limitación de corriente.
- Osciloscopio y multímetro para las pruebas experimentales.
La etapa de potencia no es necesaria para ejecutar las simulaciones del PWM ni las pruebas digitales del controlador con las señales de conmutación deshabilitadas.

###  archivos clave

archivos-vivado/EL3313-P4.xpr: proyecto de integración del sistema.
archivos-vivado/EL3313_P4_wrapper.xsa: plataforma de hardware para Vitis.
ip_repo/pwm_axi_lite/pwm_axi_lite.sv: implementación RTL del PWM integrado en el sistema.
archivos-vivado/pwm/tb_pwm_axi_lite.sv: banco de pruebas del periférico PWM.
software/main.c: aplicación principal, controlador PR de punto fijo y manejo de interrupciones.
software/pwm.c: interfaz de acceso al periférico PWM.
software/xadc.c: adquisición y conversión de las muestras de corriente.
software/buffer.c: almacenamiento circular de las muestras.
docs/diseno/diseno.md: arquitectura y decisiones de diseño.
docs/informe/informe.md: resultados, análisis, conclusiones y limitaciones del proyecto.

## Instalacion

Clonar el repositorio mediante Git:

```bash
git clone https://github.com/ee-herrerar/EL3313-Proyecto-4.git
cd EL3313-Proyecto-4
```

Para preparar el entorno de desarrollo es necesario:

Instalar Vivado y Vitis con soporte para la familia Artix-7 y el procesador MicroBlaze V.

Abrir el proyecto archivos-vivado/EL3313-P4.xpr desde Vivado.

Verificar que el repositorio de IP personalizadas incluya la ruta ip_repo/pwm_axi_lite/.

Verificar que el archivo Constraints.xdc se encuentre agregado al proyecto.

Conectar la tarjeta Basys 3 mediante USB.

Si Vivado no reconoce el periférico PWM, se debe agregar el directorio ip_repo/pwm_axi_lite/ desde la configuración de repositorios de IP del proyecto y actualizar el catálogo.

En Linux puede ser necesario instalar los controladores del cable de programación incluidos en la instalación de Vivado.

## Compilación y síntesis

Hardware
El repositorio incluye el proyecto de Vivado, las fuentes RTL del periférico PWM, el Block Design, la IP personalizada y las restricciones correspondientes a la tarjeta FPGA.

Para reproducir la síntesis e implementación del sistema:
1. Abrir archivos-vivado/EL3313-P4.xpr.
2. Abrir y validar el Block Design EL3313_P4 mediante Validate Design.
3. Generar los productos de salida de las IP mediante Generate Output Products.
4. Generar nuevamente el HDL Wrapper si Vivado lo requiere y establecer EL3313_P4_wrapper como módulo superior.
5. Ejecutar Run Synthesis.
6. Ejecutar Run Implementation.
7. Ejecutar Generate Bitstream.
8. Exportar la plataforma de hardware mediante File → Export → Export Hardware, incluyendo el bitstream.
El repositorio también incorpora el archivo archivos-vivado/EL3313_P4_wrapper.xsa, que permite utilizar la plataforma de hardware previamente exportada para desarrollar el software en Vitis.

Si se modifica el Block Design o la IP del PWM, se debe generar nuevamente el bitstream y exportar una plataforma XSA actualizada.
Software
La aplicación del controlador se desarrolla en C y se compila mediante Vitis para el procesador MicroBlaze V.

Para compilar el software es necesario:
1. Abrir Vitis y seleccionar un espacio de trabajo.
2. Crear una plataforma de hardware a partir del archivo archivos-vivado/EL3313_P4_wrapper.xsa.
3. Seleccionar el procesador microblaze_riscv_0 y el entorno standalone.
4. Configurar la entrada y salida estándar mediante AXI UART Lite.
5. Crear un componente de aplicación vacío.
6. Agregar los archivos .c y .h contenidos en software/.
7. Compilar la plataforma y la aplicación mediante la opción Build.
La compilación genera el archivo ejecutable .elf correspondiente al programa que se ejecutará sobre el procesador.

Las direcciones de los periféricos se obtienen mediante el archivo xparameters.h, generado a partir de la plataforma de hardware.
Simulación del periférico PWM
El repositorio incluye un banco de pruebas autoverificable que permite comprobar el funcionamiento del periférico PWM de forma independiente al procesador y a la etapa de potencia.

El testbench verifica:
- Operaciones de lectura y escritura mediante AXI4-Lite.
- Frecuencias de conmutación.
- Referencias de modulación.
- Generación de señales complementarias.
- Configuración y cumplimiento del tiempo muerto.
- Protección por falla y enclavamiento.
- Deshabilitación y rehabilitación del periférico.
Para ejecutar la simulación desde Vivado, seleccionar el conjunto de simulación pwm_sim_1, establecer tb_pwm_axi_lite como módulo superior de simulación y ejecutar Run Behavioral Simulation.

También puede ejecutarse mediante Vivado XSim desde la terminal:

```bash
cd archivos-vivado/pwm
xvlog -sv pwm_axi_lite.sv tb_pwm_axi_lite.sv
xelab tb_pwm_axi_lite -s sim_pwm
xsim sim_pwm -runall
```

El banco de pruebas no forma parte del hardware sintetizable; se utiliza únicamente para verificar el comportamiento del periférico.
Versiones del periférico PWM
El repositorio conserva dos versiones del módulo pwm_axi_lite.sv:
- archivos-vivado/pwm/pwm_axi_lite.sv: versión utilizada para la simulación inicial y las pruebas a 10, 12,5 y 20 kHz.
- ip_repo/pwm_axi_lite/pwm_axi_lite.sv: versión empaquetada e integrada en el Block Design, con frecuencias de 10, 12,5 y 40 kHz.

| Selector | Versión de simulación | IP integrada | 
|---|---|---|
| 00	| 10 kHz | 10 kHz | 
| 01 | 12,5 kHz | 12,5 kHz | 
| 10 | 20 kHz | 40 kHz | 

El testbench incluido corresponde a la versión inicial. Por lo tanto, sus resultados a 20 kHz no constituyen una validación directa de la configuración posterior a 40 kHz.

## Ejecucion 

Una vez generado el bitstream y compilado el software, el sistema puede ejecutarse sobre la tarjeta Basys 3.
1. Conectar la FPGA a la computadora mediante USB.
2. Programar la tarjeta desde Hardware Manager de Vivado o mediante Vitis.
3. Abrir una terminal serial conectada al puerto correspondiente a la Basys 3.
4. Cargar y ejecutar la aplicación en el procesador MicroBlaze V desde Vitis.
La comunicación serial utiliza 115200 baudios, 8 bits de datos, sin paridad, un bit de parada y sin control de flujo (8N1).

Al iniciar la aplicación, el software configura los periféricos, prepara el controlador PR, genera la tabla de referencia senoidal e inicia el temporizador.

La terminal muestra el siguiente mensaje de inicio:

``` bash
PR fijo Q24 / 40 kHz / PWM apagado
c=calibrar i=corriente n=estres x=detener e=exportar s=bloqueado
```

Comandos de la interfaz UART
Comando	Función
-c	Calibrar el offset del XADC.
-i	Consultar el código del ADC, voltaje y corriente medida.
-n	Iniciar la prueba de estrés del controlador PR.
-e	Exportar las muestras de corriente almacenadas.
-x	Detener la operación y deshabilitar el PWM.
-s	Solicitar el inicio del control en lazo cerrado. Bloqueado en la versión actual del firmware.
-1	Seleccionar una referencia de 0,2 A pico.
-2	Seleccionar una referencia de 0,5 A pico.
-3	Seleccionar una referencia de 1,0 A pico.
-m	Obtener estadísticas de 1000 lecturas del XADC.
-p	Realizar una prueba directa del PWM con referencia fija. Utilizar únicamente en condiciones seguras de prueba.


El software también permite exportar el contenido del búfer y detener la operación mediante los botones conectados al AXI GPIO.
Validación del controlador
La prueba de estrés se inicia mediante el comando n y permite evaluar la ejecución del controlador PR de punto fijo a una frecuencia nominal de 40 kHz, manteniendo el PWM deshabilitado.

La prueba contempla referencias de corriente de 200, 500 y 1000 mA, diez segundos de ejecución por cada amplitud, medición del tiempo de ejecución y periodicidad de las interrupciones, evaluación del controlador mediante aritmética de punto fijo y simulación de condiciones de sobrecorriente positiva y negativa.

La versión actual del firmware mantiene PR_CONFIGURADO = 0, por lo que el comando s no permite iniciar el control físico en lazo cerrado.


Parámetros del sistema

| Parámetro | Valor | 
|---|---|
| Reloj del sistema | 100 MHz  | 
| Frecuencia de referencia | 50 Hz | 
| Amplitudes de referencia| 0,2, 0,5 y 1,0 A pico | 
| Frecuencia nominal del controlador PR | 40 kHz | 
| Período de muestreo | 25 µs| 
| Ciclos de reloj por período de control | 2500 | 
| Muestras por período de referencia | 800 | 
| Frecuencia del PWM seleccionado en la IP integrada | 40 kHz | 
| Tiempo muerto configurado en el firmware  |  500 ns  | 
| Límite de corriente por software | ±1500 mA | 
| Formato de los coeficientes del PR | Q24 | 
| ormato de referencia del PWM | Q1.15 | 
| Comunicación UART  |  115200 baudios, 8N1 | 





Registros del periférico PWM
El periférico PWM se comunica con el procesador mediante cuatro registros accesibles a través de AXI4-Lite.

| Offset | Registro | Función | 
|---|---| --- | 
| 0x00 | CONTR | Habilitación del PWM, selección de frecuencia y estado de operación. | 
| 0x04 | REF	| Referencia de modulación con signo en formato Q1.15. | 
| 0x0 | DEADTIME  | Configuración del tiempo muerto en ciclos de reloj. |
| 0x0C | STATUS | Estado de la entrada de falla y falla enclavada. | 


El acceso a estos registros se realiza mediante las funciones implementadas en software/pwm.c y las definiciones contenidas en software/pwm.h.

## Estado actual del proyecto 

El proyecto se entrega con la descripción RTL del periférico PWM, el Block Design del sistema, la plataforma de hardware exportada, la aplicación en C, los bancos de prueba y la documentación técnica correspondiente.

La implementación incorpora las funcionalidades necesarias para la generación de señales PWM, adquisición de corriente, ejecución del controlador PR y comunicación serial.

Los resultados de simulación del periférico PWM, las mediciones experimentales y las limitaciones identificadas durante el desarrollo se presentan en el informe técnico.

La versión actual permite realizar pruebas digitales y diagnósticos temporales del controlador. Sin embargo, la validación completa del seguimiento de corriente sobre la etapa de potencia física requiere pruebas adicionales.
