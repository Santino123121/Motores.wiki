# Encoder Rotativo
## ¿Qué es?
En pocas palabras, un encoder es un dispositivo de detección que proporciona una respuesta. Los Encoders convierten el movimiento en una señal eléctrica que puede ser leída por algún tipo de dispositivo de control en un sistema de control, como en nuestro caso Arduino. El encoder envía una señal de respuesta que puede ser utilizado para determinar la posición, contar, velocidad o dirección. Un dispositivo de control puede usar esta información para enviar un comando para una función particular. 
## ¿Cómo funciona un encoder?
Dentro del encoder hay un disco ranurado que esta conectado al pin C, el común de tierra también tiene 2 pines compactos A y B, como se muestra en la imagen de abajo. Cuando giras el mando, A y B haces contacto con el pin común de tierra C, en orden especifico dependiendo en cual dirección tu gires el mando, Cuando hacen contacto con la común tierra, 2 señales son generadas.
Estas señales son de 90 grados fuera de fase porque uno pin hace contacto con el GND antes que el otro. Es referido como cuadratura de codificación.

![image](https://github.com/Santino123121/Motores/assets/147212080/6454d66c-873e-4729-a786-2939b7857964)


Cuando el mando es girado en sentido horario, el pin A es conectado a tierra antes que el pin B.Cuando el mando es girado en sentido antihorario, el pin B se conecta a tierra antes que el pin A.
Mientras monitoreamos cada pin que se conecta o desconecta a tierra, podemos determinar la dirección en cual el mando ha sido rotado. Esto se puede lograr simplemente observando cuando A cambia el estado de B.

## Salidas del Encoder Rotatorio y sus respectivas conexiones con Arduino

![image](https://github.com/Santino123121/Motores/assets/147212080/ebb71bf3-ad09-4c49-82e0-cfec2e992062)

* GND es la conexión a tierra
* VCC es la alimentación de voltaje positivo, la cual es típicamente entre 3.3 volts y 5 volts.
* SW es la salida del interruptor del botón pulsador (activación baja). Cuando el mando es presionado el voltaje baja
* DT (Output B) es similar a la salida CLK, pero tiene retardos por detrás del CLK por una fase de cambio de 90°. Esta salida es usada para determinar la rotación
* CLK (Output A) es el pulso de salida primaria es usada para determinar la cantidad de rotación cada vez que el mando es girado en cualquier dirección, por solo una click, la salida ‘CLK’ va a través de ciclos de altos y bajos.

La siguiente imagen muestra las conexiones

![image](https://github.com/Santino123121/Motores/assets/147212080/142f0eb8-b185-40d5-baa8-22ee3b22c612)

# PWM(Modulación por ancho de pulsos)
## ¿Qué es?
Para transmitir una señal, ya sea analógica o digital, se debe modular para que sea transmitida sin perder potencia o sufrir distorsión por interferencias. El PWM es una técnica que se usa para transmitir señales analógicas cuya señal portadora será digital. En esta técnica se modifica el ciclo de trabajo de una señal periódica (una senoidal o una cuadrada, por ejemplo), ya sea para transmitir información a través de un canal de comunicaciones o para controlar la cantidad de energía que se envía a una carga. El ciclo de trabajo (duty cycle) de una señal periódica es el ancho de su parte positiva, en relación con el período. Está expresado en porcentaje, por tanto, un duty cycle de 10% indica que está 10 de 100 a nivel alto.

![image](https://github.com/Santino123121/Motores/assets/147212080/bf857b45-684d-4775-925f-09d44e561c79)

## ¿Para qué se usa PWM?
Esta modulación es muy usada para controlar la cantidad de energía que se envía a una carga, es una técnica utilizada para regular la velocidad de giro de los motores, regulación de intensidad luminosa, controles de elementos termoeléctricos o controlar fuentes conmutadas entre otros usos.

La mayoría de los automatismos, incluido Arduino, no son capaces de proporcionar una señal analógica. Sólo pueden proporcionar una salida digital de -Vcc o Vcc. (por ejemplo, 0V y 5V). Entonces, para conseguir una señal analógica, la mayoría de los automatismos usan PWM. Se usa esta técnica porque como se ve en los ejemplos anteriores, no siempre quieres un valor digital de la señal (ON/OFF), si no que necesitaremos proporcionar un valor analógico de tensión que usarán para las aplicaciones deseadas.

