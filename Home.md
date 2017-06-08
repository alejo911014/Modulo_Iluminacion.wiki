[Regresar al principal](https://bitbucket.org/lookingyou/autoquarium/wiki/Home)
***
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Logo.png)

UNIVERSIDAD NACIONAL DE COLOMBIA

Facultad de Ingeniería

Electrónica Digital II


***
##  Integrantes 
* Juan Pablo Romero Perez (jupromerope@unal.edu.co)
* Alejandro Avila Reina (alavilare@unal.edu.co)
* Arlin Lisette Ropero Infante(alroperoi@unal.edu.co).

***
##  Introducciòn

Uno de los aspectos fundamentales del cuidado de peces en ambientes caseros son el ciclo de día y noche. Dicho ciclo es importante para controlar el nivel de estrés y crecimiento de los peces. Si el pez es propenso a estresarse, su calidad de vida disminuye y sera propenso a enfermedades. De igual manera la luz afecta al crecimiento de las plantas y corales que ayudan a la oxigenación del agua, re utilización de residuos y decoración de la pecera. 

 [1. Descripción del problema](https://github.com/alejo911014/Modulo_Iluminacion/wiki#descripci%C3%B2n-del-problema)

[2. Descripción funcional](https://github.com/alejo911014/Modulo_Iluminacion/wiki#descrpci%C3%B2n-funcional)\
[2.1 Especificaciones](https://github.com/alejo911014/Modulo_Iluminacion/wiki#especificaciones)\
[2.2 Conexiones](https://github.com/alejo911014/Modulo_Iluminacion/wiki#conexiones)\
[2.3 Componentes](https://github.com/alejo911014/Modulo_Iluminacion/wiki#componentes)\
[2.4 Control de luces y colores](https://github.com/alejo911014/Modulo_Iluminacion/wiki#control-de-luces)\
[2.5 Maquina de estados](https://github.com/alejo911014/Modulo_Iluminacion/wiki#maquina-de-estados)\
[2.6 Protocolo I2C / Sensor de corriente](https://github.com/alejo911014/Modulo_Iluminacion/wiki#protocolo-i2c)

 [3. Arquitectura del sistema](https://github.com/alejo911014/Modulo_Iluminacion/wiki#arquitectura-del-sistema)

[3.1 Diagrama de flujo](https://github.com/alejo911014/Modulo_Iluminacion/wiki#diagrama-de-flujo)\
[3.2 Mapas de Registro](https://github.com/alejo911014/Modulo_Iluminacion/wiki#mapas-de-registro)\
[3.3 Mapa de memoria](https://github.com/alejo911014/Modulo_Iluminacion/wiki#mapa-de-memoria)

 [4. Prueba y simulaciòn](https://github.com/alejo911014/Modulo_Iluminacion/wiki#pruebas-y-simuaciones)\
 [5. Código](https://github.com/alejo911014/Modulo_Iluminacion/wiki#codigo)


***
##  Descripción del problema 

Por naturaleza los peces tienen la capacidad de sobrevivir a los ambientes en los que habitan siempre, debido al equilibrio que la naturaleza y ellos se brindan mutuamente, siempre y cuando estos no hayan sido alterados o contaminados por agentes externos. Pero al momento de querer adquirir estos seres acuáticos como mascotas se debe tener un cuidado muy especial para su supervivencia y desarrollo. En este caso hacemos énfasis en el cuidado y control de luz que regularmente necesitan los peces fuera de su habitad.  

El principal problema que abordamos y al cual buscamos solución es suplir la carencia de tiempo que los usuarios tienen al momento de cuidar a tan delicados seres como son los peces en cuanto a control de iluminación. Los usuarios dueños de peceras suelen retirarse a lugares lejanos, olvidar apagar o encender las luces de los acuarios alterando los ciclos alimentarios de los peces y de desarrollo de las plantas. 

Nuestro sistema de iluminación ayudara a los usuarios, a los peces y a las plantas a permanecer en un constante ciclo de iluminación que permitirá a los animales orientarse y alimentarse en sus horarios regulares, a las plantas a su correcto crecimiento todo esto gracias a la posibilidad de poder configurar los tiempos de encendido, apagado y cambio de color. 

![Iluminaciòn](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/pecera.png)

***
##  Descripción funcional 

El modulo de iluminación estará ubicado en la parte superior y central de la pecera para que pueda iluminar el estanque mientras la intensidad disminuye con la profundidad del agua. El sistema cuenta con luz blanca para las 12 horas de día que necesitan los peces, luz de luna y luces en distintos colores, que el usuario podrá elegir a gusto, y que se encenderán en la noche cuando haya luz en el ambiente, de tal forma que pueda disfrutar de su pecera sin interrumpir bruscamente el ciclo los peces. El modulo también le avisará el estado de las luces para que el pequeño ecosistema que hay en su pecera se mantega estable.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/funcionamiento.png)

El módulo se acomodará a cambios de acuerdo a su rutina. Podrá poner modo viaje, que dará a los peces las 12 horas de luz de día y se apagarán apenas se cumpla dicho tiempo; también el modo normal, con el que podrá disponer de todos los efectos de luz y que podrá cambiar a gusto o dejar la configuración recomendada.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/pecera1.jpeg)


###  Especificaciones  

El modulo cuenta con luz blanca para el día que durará 12 horas, luz azul con baja intensidad para la noche simulando la luz de luna por un breve periodo de tiempo y un efecto de colores que se activará si en el ambiente en el que se encuentra la pecera hay luz; se dispondrá de varias secuencias de colores que podrán ser seleccionadas por el usuario.

###  Conexiones  

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/conexiones.png)

Se conecta a la FPGA los LED's de potencia de luz blanca y luz azul, una cinta de LED's RGB, una foto-celda y un sensor de corriente de referencia INA219 que es un sensor de corriente y monitor de potencia con una interfaz compatible con I2C o SMBUS. El dispositivo supervisa la tensión y corriente de alimentación, con tiempos de conversión programables y filtrado, posee además un valor de calibración programable, lecturas de corriente en miliamperios y tensión en voltios. Un registro multiplicador adicional calcula la potencia en vatios; este sensor se usará para monitorear la corriente que usaran los LED's y así saber su estado.

###  Componentes 


* 1 Amplificador operacional cuádruple de propósito general LM324

* 1 LDR fotoresistencia

* 10 LEDs de potencia 1W (7 blancos y 3 azules)

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/led-potencia.jpg)

*Tira de leds

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/tira-led.jpg)

*Sensor INA219 Adafruit

Cuyo propósito es medir indirectamente el consumo de los LED's.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/ina.jpeg)

*Cintas de leds soldadas y permeabilizadas

Como propósito general de iluminación los LEDS fueron soldados en paralelo, yendo junto a la tira de leds.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/ledsBA.png)

Es importante comentar que se usa la Matrix creator, tarjeta de la cual se usa la FPGA en la que se sintetiza el procesador LM-32.


###  Control de luces   

Para la cinta de LED's RGB se deja especificado en el código como alta impedancia y se alimenta con 5V DC la cinta y se coloca una resistencia en serie de 220/1W en serie con la fuente.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/WhatsApp%20Image%202017-05-10%20at%209.54.37%20PM.jpeg)

Se diseña el circuito para los LED's de potencia como se muestra en la figura a continuación, así podemos asegurar 1W en cada LED y controlarlos a partir de la tensión emitida por la FPGA.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Circuito.png)

Además del circuito de potencia, en la imagen se encuentra el circuito de comparación para determinar cuando hay luz exterior utilizando una fotocelda. Con el circuito comparador y de potencia se realiza el esquemático completo del modulo de iluminación. Donde podemos ver que esta comprendido por 5 partes vistas de izquierda a derecha. La tensión de alimentación, modulo de potencia de los leds azules, la entrada y salida proveniente de la fpga y salida DATA hacia la cinta de leds, el segundo modulo de potencia de leds blancos con sensor y el circuito comparador que acompañara la foto celda para el control de iluminación de la luz de día. 

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Esquematico.png)

A continuación observamos una simulación del layout vista en la PBC indispensable para saber el tamaño que ocupara el circuito y gracias al software usado para el diseño se puede apreciar que el tamaño de la baquela fue de 12 cm cuadrados.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/PBC.png)

Finalmente se puede observar el circuito impreso junto a a sus componentes ya listos para funcionar. 

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/impreso.png)

###   Maquina de estados   
 
El siguiente diagrama muestra el proceso de la cinta de leds para mostrar color sobre sus 14 leds. 

![maquina.png](https://bitbucket.org/repo/dqbr58/images/1241400854-maquina.png)

* READY: Estado de reposo y reinicio del módulo.
* READ: Toma el color enviado por software y evalúa su valor para establecer un valor de timer para generar una señal con un ciclo util especifico.
* H0, H1: Estados de señal en alto por el tiempo determinado anteriormente en timer, al terminar su proceso definen un nuevo valor de timer que será usado en el estado L1.
* L1: Estados de señal en nivel bajo durante el tiempo determinado anteriormente en timer.
* COUNT: Cuenta los led's que se han recorrido y decide si se acaba el proceso o si es necesario repetir el los pasos anteriores.
* RESET: Pone en espera la máquina de estados, al terminar envía una señal de done y pone en 0 el timer y pone la cuenta de leds en 0.


###  Protocolo I2C  

El I2C es un bus con múltiples maestros, lo que significa que se pueden conectar varios chips al mismo bus y que todos ellos pueden actuar como maestro, sólo con iniciar la transferencia de datos.
 
_Funcionamiento del protocolo_

La condición inicial, de bus libre, es cuando ambas señales están en estado lógico alto. En este estado cualquier dispositivo maestro puede ocuparlo, estableciendo la condición de inicio (start). Esta condición se presenta cuando un dispositivo maestro pone en estado bajo la línea de datos (SDA), pero dejando en alto la línea de reloj (SCL).

El dispositivo maestro puede dejar libre el bus generando una condición de parada (o detención; stop en inglés).
Si se desea seguir transmitiendo, el dispositivo maestro puede generar otra condición de inicio en lugar de una condición de parada. Esta nueva condición de inicio se denomina "inicio reiterado" y se puede emplear para direccionar un dispositivo esclavo diferente o para alterar el estado del bit de lectura/escritura.
*
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/i2c%20sec.png)
*
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/i2c%20lectura.png)

El primer byte que se transmite luego de la condición de inicio contiene siete bits que componen la dirección del dispositivo que se desea seleccionar, y un octavo bit que corresponde a la operación que se quiere realizar con él (lectura o escritura). Si el dispositivo cuya dirección corresponde a la que se indica en los siete bits (A0-A6) está presente en el bus, éste contesta con un bit en bajo, ubicado inmediatamente luego del octavo bit que ha enviado el dispositivo maestro. 

Este bit de reconocimiento (ACK) en bajo le indica al dispositivo maestro que el esclavo reconoce la solicitud y está en condiciones de comunicarse. Aquí la comunicación se establece en firme y comienza el intercambio de información entre los dispositivos. Si el bit de lectura/escritura (R/W) fue puesto en esta comunicación a nivel lógico bajo (escritura), el dispositivo maestro envía datos al dispositivo esclavo. Esto se mantiene mientras continúe recibiendo señales de reconocimiento, y el contacto concluye cuando se hayan transmitido todos los datos.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/i2c%20diagram.png)

###  Sensor de corriente INA219 

Iniciando por el micro controlador INA219 el cual requiere un puerto de dos pines para la fuente de alimentación, un puerto de dos pines para la comunicación I2C SDA y SCL. 
 
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/sensor%20de%20corriente.png)
_Esquema simplificado del sensor_
***
##  Arquitectura del sistema 

###    Diagrama de flujo  


![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Diagrama1.jpeg)
###   Mapas de registro   


![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Modulo%202.png)
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Iluminacion_wishbone.jpg)


Como se puede ver en la figura se tienen las señales init, done y reset que son globales para todos los perifericos, por otra parte se tienen las señales que interactuan con el modulo i2c, las cuales primero pasan por el lm32. La señal i2c_out es una señal que nos va a permitir elegir cual de los registros del sensor se va a leer, el más usado será el de corriente, por otra parte la señal i2c_data es la lectura de la corriente que entrega el sensor la cual será procesada dentro del modulo. Por otra parte se tiene la matriz RGB la cual es la que se va a encargar de almacenar los datos de los efectos de colores que se quieren generar y por último la señal luz_data la cual va directamente a los led's de luz blanca o luz azul para la luz de día o la luz de luna.

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Modulo%203%20i2c.png)
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Modulo%204%20i2c.png)



###  Mapa de memoria  


![](https://github.com/alejo911014/Modulo_Iluminacion/raw/master/Modulo%201.png)

***
##  Pruebas y simulaciones  

* Funcionamiento de la cinta de leds

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Simulacion%201.png)
![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/Simulacion%202.png)

* Prueba simulando el circuito comparador(fotocelda)

https://www.youtube.com/watch?v=rs5MiX6dMe4\

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/gif.gif)

* Prueba de secuencia variable

https://www.youtube.com/watch?v=hNjX1B3OhY8\

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/gif%20(1).gif)

* Probando todos los Leds

Se simulara la oscuridad obstruyendo la salida de la fotocelda con un dedo observando el encendido de los leds blancos y azules. 

https://www.youtube.com/watch?v=SWnSNEiLtGY

![](https://github.com/alejo911014/Modulo_Iluminacion/blob/master/gif%20(2).gif)

***
##  Codigo 

El código que se ha desarrollado hasta el momento del proyecto puede ser consultado en el siguiente enlace:

https://drive.google.com/open?id=0BwCGhSNo658PT25kckNpZmdqUms



***
[Regresar al principal](https://bitbucket.org/lookingyou/autoquarium/wiki/Home)

