# •Driver L298N
##  Módulo Controlador de Motores L298N
El módulo L298N es un motor driver con un doble puente H que nos permite manejar dos motores DC o un motor paso a paso bipolar de entre 5V y 35V y de hasta 2 amperios, controlando la velocidad y el sentido de giro de nuestros motores, compatible con cualquier placa arduino, pinguino y Raspberry Pi, y valiendo aproximadamente unos 6 dólares.

El módulo contiene además un regulador de voltaje de 5V (regulador LM7805) y un jumper que activa el regulador, lo que nos permite alimentar el módulo de 2 maneras diferentes dependiendo del voltaje que necesiten nuestros motores para funcionar.
## Partes de un L298N

![image](https://github.com/Santino123121/ArduinoMotores/assets/147212080/c3265547-b95f-4282-a419-16eb26ecd5e5)

* Bornera de 3 pines para la alimentación del módulo (+12V, GND y +5V).
* Conector de 2 pines para el jumper de control del regulador de voltaje.
* Conector de 6 pines para el ingreso de señales TTL para el control de los motores (ENA, IN1, IN2, IN3, IN4 y ENB)
* Dos borneras de 2 pines para la salida a los motores.
## Alimentación del Módulo L298N
Con el jumper de 5V puesto (regulador activo) podemos controlar motores que funcionen entre 6V y 12V. Al estar activo el regulador, el pin de +5V tendrá un voltaje de 5V DC que podremos utilizar para alimentar un módulo externo. En este caso el pin funciona como salida y el módulo a alimentar no debe superar los 500 mA de consumo.

Por el contrario, si tenemos motores que trabajan con voltaje de entre 12V y 35V, deberemos desactivar el regulador quitando el jumper de 5V y utilizar 2 fuentes de alimentación diferentes. La primera a través del pin de +12V para alimentar los motores (el voltaje deberá ser equivalente al que necesiten los motores). La segunda fuente de alimentación la conectaremos a través del pin de +5V. En este caso el pin funciona como entrada y alimentará la parte lógica del L298N.

### Advertencia:
No conectes tensión de entrada al pin de +5V si tienes activado el regulador de tensión con el jumper colocado porque puedes provocar un corto y es posible que se dañe módulo.

## Control del Módulo L298N
El módulo L298N se controla desde una bornera de 6 pines. Los pines IN1, IN2 corresponden a las entradas de la bornera del MOTOR A (OUT1 y OUT2). Mientras que IN3, IN4 permiten controlar las entradas de la bornera del MOTOR B (OUT3 y OUT4) respectivamente.

Los pines ENA y ENB tienen un jumper a +5V y sirven para controlar la velocidad de los motores ingresando una señal PWM. Si no deseamos controlar la velocidad del motor debemos conectar el jumper, por el contrario, si queremos controlar la velocidad debermos retirar el jumper.

### Librería del Módulo L298N
Arduino:
* [L298N.cpp](https://github.com/Santino123121/ArduinoMotores/blob/main/L298N-Librerias/L298N.cpp)
* [L298N.h](https://github.com/Santino123121/ArduinoMotores/blob/main/L298N-Librerias/L298N.h)

Librería para usar el driver de motores L298N con 6 pines de control. Los archivos de librería L298N.h y L298N.cpp deben estar en la carpeta de librerías personales de Arduino. Las funciones de esa librería son L298N:
1. nombredelobjeto(IN1, IN2, IN3, IN4, ENA, ENB); // para crear el objeto que se usará luego declarando los pines de Arduino:
2. nombredelobjeto.forward(l,r,t); // movimiento hacia adelante con r,l velocidad de las ruedas izquierda y derecha, durante t tiempo en ms
3. nombredelobjeto.reverse(l,r,t); // movimiento hacia atrás con r,l velocidad de las ruedas izquierda y derecha, durante t tiempo en ms
4. nombredelobjeto.rotate(v,t); // gira con velocidad v durante un tiempo t (positivo o negativo para girar a derecha e izquierda)
5. nombredelobjeto.brake(t); // detiene durante un tiempo los dos motores

[Rasberry Pi](https://maker.pro/raspberry-pi/tutorial/how-to-control-a-dc-motor-with-an-l298-controller-and-raspberry-pi)
# •Driver L9110
##  Módulo Controlador de Motores L9110

El módulo L9110 es un motor driver con un doble puente H que nos permite manejar dos motores DC de entre 2,5V y 12V y de hasta 800 miliamperios, controlando el sentido de giro de nuestros motores, compatible con cualquier placa arduino y Raspberry Pi,y valiendo aproximadamente unos 3 dolares.

## Partes de un L9110
![image](https://github.com/Santino123121/ArduinoMotores/assets/147212080/f64dfc13-3ae7-4f96-961b-2dbaa520ff52)

La típica placa doble tiene cuatro fichas para atornillar los cables de los motores y seis pines:

* Dos de control PWM para el motor A (A-IA, A-IB).
* Dos para el motor B (B-IA, B-IB).
* Dos de alimentación desde las pilas o baterías (VCC, GND).

## Control del Módulo L9110

El módulo L9110 se controla desde una bornera de 4 pines. Los pines A-1A, A-1B corresponden a las entradas de la bornera del MOTOR A (OUT1 y OUT2). Mientras que B-1A, B-1B permiten controlar las entradas de la bornera del MOTOR B (OUT3 y OUT4) respectivamente.

### Librería del Módulo L9110
Arduino:
* [L9110.cpp](https://github.com/Santino123121/ArduinoMotores/blob/main/L9110-Librerias/L9110.cpp)
* [L9110.h](https://github.com/Santino123121/ArduinoMotores/blob/main/L9110-Librerias/L9110.h)

Librería para usar el driver de motores L9110 con 4 pines de control. Los archivos de librería L9110.h y L9110.cpp deben estar en la carpeta de librerías personales de Arduino.Las funciones de esa librería son L9110:
1. nombredelobjeto(aia, aib, bia, bib); // para crear el objeto que se usará luego declarando los pines de Arduino:
2. nombredelobjeto.forward(l,r,t); // movimiento hacia adelante con r,l velocidad de las ruedas izquierda y derecha, durante t tiempo en ms
3. nombredelobjeto.reverse(l,r,t); // movimiento hacia atrás con r,l velocidad de las ruedas izquierda y derecha, durante t tiempo en ms
4. nombredelobjeto.rotate(v,t); // gira con velocidad v durante un tiempo t (positivo o negativo para girar a derecha e izquierda)
5. nombredelobjeto.brake(t); // detiene durante un tiempo los dos motores

[Rasberry Pi](https://github.com/Kidde82/raspberry-pi-dc-motor-pwm/blob/master/README.md)
# •Shield Ardumoto
El módulo Shield Ardumoto es un módulo [L298N](#driver-l298n) premontado en una shield de Sparkfun para Arduino, donde las líneas de control ya están cableadas en las pistas de la shield, siendo mas compacto y teniendo un funcionamiento igual al modulo [L298N](#driver-l298n), una vez puesta sobre un Arduino UNO o un microcontrolador similar a este sólo hay que conectar la alimentación y los motores, llegando a valer aproximadamente unos 10 dólares.

![image](https://github.com/Santino123121/ArduinoMotores/assets/147212080/16abd026-c37a-4068-9a0f-23f86e4f5b93)


[Mas drivers](https://www.youtube.com/watch?v=ygrsIqWOh3Y)