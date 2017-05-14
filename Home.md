Welcome to the Modulo-iluminacion wiki!

# **MODULO DE ILUMINACIÓN** 

*UNIVERSIDAD NACIONAL DE COLOMBIA*

*Facultad de Ingeniería*

*Electrónica Digital II*


## **Integrantes**
Juan Pablo Romero Perez (jupromerope@unal.edu.co)

Alejandro Avila Reina (alavilare@unal.edu.co)

Arlin Lisette Ropero Infante(alroperoi@unal.edu.co).

## **Resumen**

Uno de los aspectos fundamentales del cuidado de peces en ambientes caseros son el ciclo de día y noche. Dicho ciclo es importante para controlar el nivel de estrés y crecimiento de los peces. Si el pez es propenso a estresarse, su calidad de vida disminuye y sera propenso a enfermedades. De igual manera la luz afecta al crecimiento de las plantas y corales que ayudan a la oxigenación del agua, reutilización de residuos y decoración de la pecera. 

El modulo de iluminación cuenta con luz blanca para las 12 horas de día que necesitan los peces, luz de luna y luces en distintos colores, que el usuario podrá elegir a gusto, y que se encenderan en la noche cuando haya luz en el ambiente, de tal forma que pueda disfrutar de su pecera sin interrumpir bruscamente el ciclo los peces. El modulo tambien le avisará el estado de las luces para que el pequeño ecosistema que hay en su pecera se mantega estable.

El módulo se acomodará a cambios de acuerdo a su rutina. Podrá poner modo viaje, que dará a los peces las 12 horas de luz de día y se apagarán apenas se cumpla dicho tiempo; también el modo normal, con el que podrá disponer de todos los efectos de luz y que podrá cambiar a gusto o dejar la configuración recomendada.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/acuario-azul.png)


## **Especificaciones**

El modulo cuenta con luz blanca para el día que durará 12 horas, luz azul con baja intensidad para la noche simulando la luz de luna y un efecto de colores que se activará si en el ambiente en el que se encuentra la pecera hay luz; se dispondrá de 8 colores que el usuario podrá configurar, como son: Naranja, rojo, rosado, violeta, azul, celeste, verde, amarillo.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/16650873_10208738916645465_1831219804_o%20(1).jpg)

## Componentes del sistema

Es necesario tener en cuenta los componentes para la realización de este proyecto, principalmente se tienen en cuenta los LED's, como se menciono antes son necesarios LED's, tanto de luz blanca, azul y RGB. Otro componente importante es el sensor de corriente, mostrado a continuación, por otra parte es importante comentar que se usa la Matrix creator, tarjeta de la cual se usa la FPGA en la que se sintetiza el procesador LM-32.

### Data LED de potencia  
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/LED.png)

### Sensor de corriente INA219
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/sensor%20de%20corriente.png)
_Esquema simplificado del sensor_

## **Conexiones**
Se conectará a la FPGA los LED's de luz blanca, una cinta de LED's RGB y un led de baja potencia de luz azul. Además, una foto-celda y un sensor de corriente de referencia ADAFR-904 y utiliza I2C, utiliza el chip INA219 es un sensor de corriente y monitor de potencia con una interfaz compatible con I2C o SMBUS. El dispositivo supervisa tanto la caída de voltaje de la derivación como la tensión de alimentación del bus, con tiempos de conversión programables y filtrado. Un valor de calibración programable, lecturas de corriente en amperios. Un registro multiplicador adicional calcula la potencia en vatios; este sensor se usará para monitorear la corriente que usaran los LED's y así saber su estado.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/conexiones.png)
_Diagrama de conexiones_


## **Diagrama de flujo**

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Diagrama1.jpeg)


## **Mapa de registro**

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/type%20struct.png)
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Iluminacion_wishbone.jpg)
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/functions%20soc.png)


## **Mapa de memoria**


![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Mapamem.jpg)

Como se puede ver en la figura se tienen las señales init, done y reset que son globales para todos los perifericos, por otra parte se tienen las señales que interactuan con el modulo i2c, las cuales primero pasan por el lm32. La señal i2c_out es una señal que nos va a permitir elegir cual de los registros del sensor se va a leer, el más usado será el de corriente, por otra parte la señal i2c_data es la lectura de la corriente que entrega el sensor la cual será procesada dentro del modulo. Por otra parte se tiene la matriz RGB la cual es la que se va a encargar de almacenar los datos de los efectos de colores que se quieren generar y por último la señal luz_data la cual va directamente a los led's de luz blanca o luz azul para la luz de día o la luz de luna.

# Avances
## Iluminación

Se diseña el circuito para los LED's de potencia como se muestra en la figura a continuación, así podemos asegurar 1W en cada LED y se controlen a partir de la tensión emitida por la FPGA. 

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Circuito.png)

Además del circuito de potencia, en la imagen se encuentra el circuito de comparación para determinar cuando hay luz exterior utilizando una fotocelda. 

Para la cinta de LED's RGB se deja especificado en el codigo como alta impedancia y se alimenta con 5VDC la cinta y se coloca una resitencia en serie de 220/1W en serie con la fuente.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/WhatsApp%20Image%202017-05-10%20at%209.54.37%20PM.jpeg)
[![Alt text](https://img.youtube.com/vi/VID/0.jpg)](https://drive.google.com/open?id=0B3sN1VfgQJtDaUprWExDVlVCQk0)

Luego se implementará las PCB's de cada modulo de iluminación para los LED's de potencia la cinta y el comparador. 

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/LED_PCB.png)

_PCB LED's de potencia_

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/fotocelda.png)

_PCB comparador para la fotocelda_

## **Comunicación I2C**

Iniciando por el micro controlador INA219 el cual requiere un puerto de dos pines para la fuente de alimentación, un puerto de dos pines para la comunicación I2C SDA y SCL.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/signals%20i2c.png)

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/i2c%20diagram.png)

## **Máquina de estados de los LED's RGB**
![maquina.png](https://bitbucket.org/repo/dqbr58/images/1241400854-maquina.png)
* READY: Estado de reposo y reinicio del módulo.
* READ: Toma el color enviado por software y evalúa su valor para establecer un valor de timer para generar una señal con un ciclo util especifico.
* H0, H1: Estados de señal en alto por el tiempo determinado anteriormente en timer, al terminar su proceso definen un nuevo valor de timer que será usado en el estado L1.
* L1: Estados de señal en nivel bajo durante el tiempo determinado anteriormente en timer.
* COUNT: Cuenta cuantos led's de la matrix se han recorrido y decide si se acaba el proceso o si es necesario repetir el los pasos anteriores, para lo que aumenta la dirección de la memoria en 4 .
* RESET: Pone en espera la máquina de estados, al terminar envía una señal de done y pone en 0 el timer, address lo iguala a la dirección inicial que recibe el modulo según el movimiento que se realiza y pone la cuenta de leds en 0.

## **Simulaciones**

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Simulacion%201.png)
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Simulacion%202.png)

## **Código**
El código que se ha desarrollado hasta el momento del proyecto puede ser consultado en el siguiente enlace:
https://drive.google.com/drive/folders/0BwCGhSNo658PZkFmTi0zdm9Bdlk?usp=sharing


