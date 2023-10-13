# Driver L298N
##  Módulo Controlador de Motores L298N
El módulo L298N es un motor driver con un doble puente H que nos permite manejar dos motores DC o un motor paso a paso bipolar de entre 5V y 35V y de hasta 2 amperios, controlando la velocidad y el sentido de giro de nuestros motores y compatible con cualquier placa arduino y pinguino.

El módulo contiene además un regulador de voltaje de 5V (regulador LM7805) y un jumper que activa el regulador, lo que nos permite alimentar el módulo de 2 maneras diferentes dependiendo del voltaje que necesiten nuestros motores para funcionar.
## Partes de un L298N

![image](https://github.com/Santino123121/Motores_Arduino/assets/147212080/e766ca54-52ce-4bbf-bd9a-9cadc91b5054)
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

# Driver L9110
##  Motores de corriente continua
Los motores de corriente continua (motores DC) son unos de los actuadores más comunes. Su funcionamiento se basa en el alineamiento de dos campos magnéticos.

El estator, la parte fija del motor, dispone de un imán permanente que genera un campo magnético en el interior del motor.

En su interior introducimos una espira y hacemos circular una corriente eléctrica, con lo que se genera un campo magnético. El desfase angular entre ambos campos magnéticos genera un par de giro, que hace que el rotor gire hasta que los dos campos magnéticos se alineen.

![image](https://github.com/Santino123121/Motores_Arduino/assets/147212080/392a190b-09fa-4254-b0a1-edb9e0759b47)

Cuando ambos campos magnéticos estuvieran alineados el motor se pararía. Para que el motor gire continuamente vamos a invertir uno de los campos magnéticos, para lo cuál necesitamos invertir el sentido de la corriente que atraviesa la espira.

Para ello los motores DC los contactos que alimentan la espira están constituidos por un anillo partido que desliza sobre unos contactos eléctricos que rozan contra el mismo, transmitiendo la electricidad. Al anillo divido unido al eje se le denomina colector de delgas, mientras que a los contactos deslizantes se les denomina escobillas.

Al pasar un cierto ángulo las escobillas pasaran de una delga a la siguiente. Esto provoca la inversión de la corriente en la espira. De esta forma el conjunto escobillas – colector de delgas actúa como un inversor mecánico y permite al motor girar de forma continua.

La ventaja de este sistema es que la sincronización es siempre perfecta independientemente de la velocidad y par ejercidos, ya que es el propio ángulo de giro del motor el que marca la inversión de la corriente. El lado negativo es que el rozamiento supone una pérdida de eficiencia y reducen la vida útil del motor.