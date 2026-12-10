FreeRTOS - Animación LED

Descripción del proyecto

Proyecto académico de la materia Teoría y Práctica del IoT de Sistemas Embebidos, enfocado en la implementación de tareas mediante FreeRTOS y el control de una tira LED RGB WS2812B utilizando FastLED.

Herramientas utilizadas

Visual Studio Code

PlatformIO

STM32duino

STM32 Blue Pill F103C8

STM32duino FreeRTOS 10.3.3

FastLED 3.8.0

Wokwi

ESP32

Git y GitHub

Funcionamiento

El programa implementa dos tareas mediante FreeRTOS:

Generación de una animación de arcoíris en una tira de 30 LED RGB.

Control de una salida digital mediante intervalos de 500 milisegundos.

Resultados

El proyecto STM32duino se compiló correctamente en PlatformIO, utilizando el 8.4 % de memoria RAM y el 27.7 % de memoria Flash.

Debido a las dificultades encontradas durante la simulación con STM32, se realizó una demostración complementaria con ESP32 en Wokwi, donde se logró visualizar la animación RGB.

Simulación

https://wokwi.com/projects/483043995327666177

Lenguaje de programación

C++.
