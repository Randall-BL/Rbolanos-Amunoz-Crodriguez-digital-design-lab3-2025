# Laboratorio 3: Conecta 4 en FPGA con salida VGA

Laboratorio de lógica secuencial y controladores del curso Taller de Diseño Digital, Instituto Tecnológico de Costa Rica. Es un Conecta 4 para dos jugadores descrito en SystemVerilog para una FPGA Cyclone V.

## Módulos

- `vgaController`, `videoGen` y `pll`: salida de video VGA.
- `connect4_fsm`: máquina de estados del juego.
- `matrixTablero` y `matrixTableroControl`: tablero de 6×7 y su control.
- `winner_detection`: detecta 4 en línea en horizontal, vertical y diagonal.
- `startScreen` y `gameOverScreen`: pantallas de inicio y de fin.
- `Timer` y `Full_Timer`: temporizadores del turno.
- `random_selector`: elige una columna válida con un LFSR de 16 bits.
- `Button_debonce`: antirrebote de los botones.
- `arduino_interface`: recibe jugadas desde un Arduino por UART (`Arduino/Control8bot/Control8bot.ino`).
- `tb_toplevel_connect4.sv`: testbench del sistema completo.

## Cómo abrirlo

Abrir `VGA/VGA.qpf` en Quartus Prime. El enunciado está en `Lab_3_Logica_secuencial_y_controladores.pdf`.

## Equipo

Randall-BL, ChrisRC7 y AdrMuAl. Randall hizo el controlador VGA y el reloj, el tablero, la pantalla de inicio y el juego de prueba.
