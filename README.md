# Actividad-iniciaci-n-UC3MSafety
Proyecto programado en microprocesador StmNucleo-152re (Microprocesador de la familia ARM CORTEX M3, de 32 bits)

Como tarea de iniciación se hace un mini juego sencillo para recordar conceptos de programación de micros o FPGA y aprender a programar pantallas. El juego implementado consiste en esquivar obstáculos que se mueven por la pantalla y aguantar el máximo tiempo posible con un sistema de puntación implementado con Timers dentro del entorno STM32CubeIDE.

Para la programación se necesitaba de un montaje fisica en protoboard con 4 botones para el control de tu objeto que debe esquivar obstáculos. Para ello se hace programación de entradas y salidas GPIO a bajo nivel (Funciones "MODER", "OTYPER", "PUPDR"), configuración de timers con modificación de la base de tiempos (Reajuste en el código de Autoreload Register,ARR), Gestión de interrupciones NVIC para el botón de arranque de partida y deshabilitando su funcionamiento para evitar efecto antirrebote del botón mecánico y por conveniencia del programa, Se aplica conocimientos de programación general en C y uso de structs->Typedef...
