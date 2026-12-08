# EL3313 Proyecto 4: Control de corriente en un inversor monofasico mediante un regulador PR discreto sobre MicroBlaze V

Proyecto del curso EL3313 Taller de Diseño Digital, realizado en conjunto con EL4201 Procesamiento Electrónico de Potencia (Escuela de Ingeniería Electrónica, Tecnológico de Costa Rica, II Semestre 2026).

## Resumen del proyecto

Implementar un sistema embebido que regule la corriente de una carga RL alimentada por un inversor monofásico en puente H, de forma que siga una referencia senoidal de 50 Hz (0,2, 0,5 y 1,0 A pico) con una alimentación de 12 a 24 V. Un procesador MicroBlaze V (RISC-V de 32 bits sobre la FPGA) ejecuta en software un controlador proporcional-resonante (PR) discreto. Cuatro bloques de hardware se encargan de lo que exige temporización precisa: PWM Modulación PWM unipolar con tiempo muerto programable, tres frecuencias de conmutación, protección por falla y señal de sincronización hacia el ADC, un XADC Mide la corriente de la carga (12 bits, rango de 0 a 1 V), sincronizado con el PWM, un timer que sirve para la interrupción periódica que fija el período del lazo de control y por ultimo una AXI uarth que 	Exporta a la PC las muestras de corriente almacenadas.

## Estructura del repositorio

- `archivos-vivado/EL3313-P4.srcs/sources_1/bd/EL3313_P4`: Perifericos IP.
- `archivos-vivado/pwm/pwm_axi_lite.sv/`: Unico periferico de diseño prpopio, ejecuta la modulación por ancho de pulsos.
- `modulos/src/peripheral/`: GPIO, display 7 segmentos, buzzer, VGA, y módulos auxiliares.
- `modulos/src/uart/`: UART RX/TX y periférico serial.
- `modulos/ensamblador/assembly.py`: ensamblador/encoder para la ROM del juego.
- `modulos/tb/`: bancos de prueba para CPU, memoria, UART, GPIO y periféricos VGA.
- `pc_app/battleship_uart.py`: aplicación de terminal del Jugador 2.
- `pc_app/uart_protocol.py`: protocolo de trama serial del juego.
- `docs/diseño/planteamiento.md`: especificación y arquitectura del sistema.
- `docs/informe/informe.md`: documento técnico final del proyecto.
- `constraints/`: restricciones para la Basys 3 y documentación de uso.
└── build/    

## dependencias y archivos clave

## Reproducción y síntesis

## ejecucion
