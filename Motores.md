# Motor DC (Corriente Continua)
## ¿Cómo funciona?
El principio de funcionamiento de los motores eléctricos de corriente continua se basa en la repulsión que ejercen los polos magnéticos de un imán permanente cuando interactúan con los polos magnéticos de un electroimán que se encuentra montado en un eje. Este electroimán se denomina “rotor” y su eje le permite girar libremente entre los polos magnéticos norte y sur del imán permanente situado dentro de la carcasa o cuerpo del motor.

![image](https://github.com/Santino123121/Motores/assets/147212080/fd67c89a-4a6c-4505-891b-151803af974b)


Cuando la corriente eléctrica circula por la bobina de este electroimán giratorio, el campo electromagnético que se genera interactúa con el campo magnético del imán permanente. Si los polos del imán permanente y del electroimán giratorio coinciden, se produce un rechazo y un torque magnético o poco de fuerza que provoca que el rotor rompa la inercia y comience a girar sobre su eje en el mismo sentido de las manecillas del reloj en unos casos, o en sentido contrario, de acuerdo con la forma que se encuentre conectada al circuito la pila o la batería.

## Características del Motor Dc

![Captura de pantalla 2023-12-01 205106](https://github.com/Santino123121/Motores/assets/147212080/ec001438-6ffd-4b58-bd62-e8842ff5ffef)

El principal inconveniente que tienen estos motores es el mantenimiento costoso y laborioso, debido principalmente al desgaste que sufren las escobillas al entrar en contacto con las delgas.
## ¿Qué es un motor DC con caja reductora?
Es un dispositivo electromecánico que te permite reducir la velocidad del motor, traduciéndolo a una velocidad menor pero con una fuerza mecánica mayor. Este Motorreductor es ideal para crear tu propio auto robot y para la creación de plataformas robóticas.

## Lista de motores DC

* [Motor DC con alto torque/velocidad media](https://es.aliexpress.com/item/1005006210112297.html?spm=a2g0o.detail.0.0.13e01p3r1p3rVg&gps-id=pcDetailTopMoreOtherSeller&scm=1007.40000.327270.0&scm_id=1007.40000.327270.0&scm-url=1007.40000.327270.0&pvid=8030b7b3-88b4-41f2-b91d-67be01c01268&_t=gps-id:pcDetailTopMoreOtherSeller,scm-url:1007.40000.327270.0,pvid:8030b7b3-88b4-41f2-b91d-67be01c01268,tpp_buckets:668%232846%238108%231977&pdp_npi=4%40dis%21ARS%213278.01%212622.41%21%21%2129.00%21%21%402103244b17032893245111655e014c%2112000036293407121%21rec%21AR%21%21AB&search_p4p_id=202312221555245435128896477133480422_2)

* [Motor DC con alto torque/velocidad media](https://es.aliexpress.com/item/1005005256345408.html?spm=a2g0o.productlist.main.17.467266b2URfVG7&algo_pvid=4418af1b-28bc-465d-8cca-038d9a57d7e3&aem_p4p_detail=202312221542273017028215009340003628206&algo_exp_id=4418af1b-28bc-465d-8cca-038d9a57d7e3-8&pdp_npi=4%40dis%21ARS%211750.91%211190.26%21%21%2115.49%21%21%402101e54417032885474331829eace5%2112000032381282628%21sea%21AR%210%21AB&curPageLogUid=ImhYvTtTQVT9&search_p4p_id=202312221542273017028215009340003628206_9)

* [Brushless DC Motor con velocidad alta/medio torque](https://www.dfrobot.com/product-1364.html)

# Servomotor
## ¿Qué es y cómo funciona un Servomotor?
Un motor servo es un dispositivo actuador que tiene la capacidad de ubicarse en cualquier posición dentro de su rango de operación, y de mantenerse estable en dicha posición.

![image](https://github.com/Santino123121/Motores/assets/147212080/5cdc45e4-1530-41fb-83e5-ecd16e14691a)

Internamente un servomotor está constituido por un motor de corriente continua, acoplado a un reductor para reducir la velocidad de giro, junto con la electrónica necesaria para controlar su posición. Internamente un servomotor frecuentemente consta de un mecanismo reductor. Por tanto proporcionan un alto par y un alto grado de precisión (incluso décimas de grado). Por lo contrario, las velocidades de giro son pequeñas frente a los motores de corriente continua

## Tipos de Servomotores
Existen dos tipos de servomotores: analógicos y digitales, ambos son iguales a nivel de usuario, tienen la misma estructura y se controlan con las mismas señales PWM.
La principal diferencia entre ellos radica en la adición de un microprocesador en el circuito de control de los servomotores digitales. Este microprocesador se encarga de procesar la señal PWM de entrada y de controlar el motor mediante pulsos con una frecuencia 10 veces superior a los servos analógicos.

![image](https://github.com/Santino123121/Motores/assets/147212080/521c934a-0689-4c21-a125-945a784287c7)

Sus principales ventajas y desventajas son:
### Servos analógicos
Ventajas:
1. Menos costoso
2. Menor consumo de energía
3. Ruido audible de baja frecuencia

Desventajas:
1. Respuesta lenta
2. Gran zona de banda muerta de 8us
3. Torque de retención débil
4. Baja resolución: 256-512 pasos

### Aplicaciones típicas: 
• Aire > Aviones deportivos y a escala

• Superficie > Coches y camiones deportivos nivel 1/10

### Servos digitales
Ventajas:
1. Respuesta rápida y precisa
1. Excelente poder de retención: 3 a 5 veces el par de parada
1. Zona de banda muerta 1us: 8 veces mejor centrado
1. Excelente resolución para controles fluidos: 2048-4096 pasos

Desventajas:
1. Más caro  
1. Mayor consumo de energía
1. Ruido audible de alta frecuencia

### Aplicaciones típicas: 
• Aire > Aeronaves 3D y de patrones de todos los tamaños, jets y modelos a mayor escala

• Superficie > Autos y camionetas de alto rendimiento de todos los tamaños

## Características del Servomotor SG90
* Velocidad de operación sin carga:
* 0.12 segundos / 60 grados (4.8V)
* 0.10 segundos / 60 grados (6.0V)
* Par de torsión: 1.6kg · cm (4.8V)
* Temperatura de funcionamiento: -30 a +60 grados Celsius
* Ajustes de zona muerta: 5 microsegundos.
* Voltaje de funcionamiento: 3.5V ~ 6V
* Longitud del cable: 25cm
* Tamaño: 23x12.2x29mm
* Peso: 13g
* Función: Para Barco / Coche / Avión / Helicóptero / Robot
* Servo: Servo analógico.

[Raspberry Pi](https://youtu.be/xHDT4CwjUQE)