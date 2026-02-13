# Actividad 0
## Investigar 
1. ¿Qué es Arduino?
Arduino es una plataforma de hardware y software libre que permite a los usuarios crear proyectos electrónicos interactivos conectando el mundo digital con el físico. Se compone de una placa electrónica con un microcontrolador y un entorno de desarrollo (IDE) en el que se puede escribir y cargar código para controlar componentes como sensores y motores. Es una herramienta accesible para principiantes en programación y electrónica, gracias a su facilidad de uso, bajo coste y una comunidad en línea muy activa que proporciona muchos recursos. 
<img width="274" height="184" alt="download" src="https://github.com/user-attachments/assets/c01d7394-8aa5-4c73-bef1-29cb6510c8b6" />

2. ¿Cuáles son sus características más importantes?
Las características son atributos o cualidades que distinguen a algo o alguien de sus semejantes, permitiendo su descripción o definición. Estas pueden ser objetivas, como la altura, o subjetivas, como la amabilidad. Se utilizan para identificar y comprender un objeto, persona o concepto, ya sean rasgos físicos, psicológicos, sociales o intelectuales. 

![download](https://github.com/user-attachments/assets/e8057f42-f1ec-4a73-b950-3cbcb3e73771)

3. ¿Cuál es el origen de Arduino?
Arduino nació en 2005 en el Instituto de Diseño Interactivo de Ivrea, Italia, como una herramienta educativa de bajo costo para estudiantes de diseño, creada por Massimo Banzi, David Cuartielles, David Mellis, Tom Igoe y Gianluca Martino, según Arduino.cl. Su objetivo era democratizar la electrónica al simplificar el acceso a la programación de dispositivos físicos, basándose en el proyecto Wiring y liberando su diseño para fomentar una comunidad abierta. El nombre proviene de un bar local de Ivrea, [el Bar di Re Arduino, según dimexideas.com](https://dimexideas.com/que-es-arduino/).
![download](https://github.com/user-attachments/assets/fe2ebfc5-3cf1-4173-88c5-a75c6b96ff60)

4. ¿Qué modelos de Arduino hay? Haz una tabla donde especifiques para cada modelo: microcontrolador, voltaje, pines digitales, entradas  analógicas, memoria, reloj.
Existen muchos modelos de Arduino, desde los populares Uno (ATmega328P, 5V, 14 pines, 6 analógicas) y Mega (ATmega2560, 5V, 54 pines, 16 analógicas) hasta los más recientes como el Uno R4, pero todos se basan en microcontroladores (AVR, ARM), operan típicamente a 5V o 3.3V, y varían en pines, memoria y velocidad, permitiendo diferentes capacidades para proyectos, desde básicos hasta avanzados. 

<img width="835" height="523" alt="image" src="https://github.com/user-attachments/assets/3eafedda-962c-405f-9729-955961f7af4b" />
![download](https://github.com/user-attachments/assets/49c2f202-6f27-4540-abbb-a7999d3ef05f)


5. ¿Para qué sirve un Arduino?
Arduino sirve para conectar el mundo físico y digital, permitiendo a usuarios, incluso principiantes, crear proyectos electrónicos interactivos mediante una placa de microcontrolador programable y un software de desarrollo (IDE) de código abierto. Se utiliza para automatizar tareas, controlar dispositivos como motores y luces, y desarrollar proyectos de robótica, Internet de las cosas (IoT) o domótica.  

![download](https://github.com/user-attachments/assets/33244e79-d99e-4c33-af0d-83fb3981956e)


6. ¿Qué lenguaje utiliza?
Arduino es una plataforma de electrónica de código abierto compuesta por hardware (placas de microcontrolador programables) y software (un entorno de desarrollo integrado o IDE) fáciles de usar. Está diseñada para que cualquier persona, desde aficionados y artistas hasta ingenieros, pueda crear proyectos interactivos que interactúen con el mundo físico.
<img width="300" height="168" alt="download" src="https://github.com/user-attachments/assets/7330bb1d-b3d7-42cb-9254-f803bbfe172e" />

7. ¿Qué es el Arduino IDE?
Arduino IDE es el software gratuito y de código abierto para computadoras que permite escribir, compilar y cargar programas (llamados "sketches") en placas Arduino. Combina herramientas esenciales en una sola aplicación, como un editor de texto para escribir código, un compilador para convertirlo a lenguaje de máquina, un cargador para enviarlo a la placa y un depurador para encontrar errores. Su uso es fundamental para interactuar con el hardware de Arduino y crear proyectos.

![download](https://github.com/user-attachments/assets/210ca6d4-f766-4e41-ad83-ccd0e8b7ada4)

## Pasos para poner a punto y instalar:
1. Buscar el Freenove & Arduino.
2. Después de instalar damos todos los permisos.
3. Instalamos el CH340 para Windows, lo utilizaremos para la placa ESP32-S3 WROOM para descargar los códigos.
4. Abrimos Arduino.
5. Instalamos los dos tipos de esp32.
6. Buscamos nuestro board y puerto.
7. Después vamos a Steck.

## M12UF1A1 - Blink y semáforo(1)

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c113c71b-7fff-9704-b019-882d92577299"><p dir="ltr" style="line-height:1.2;margin-left: 49.853418827056885pt;margin-top:44.5693359375pt;margin-bottom:0pt;"><span style="font-size:9.960000038146973pt;font-family:'Times New Roman',serif;color:#92d050;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Módulo Profesional Optativo </span><span style="font-size:9.960000038146973pt;font-family:'Times New Roman',serif;color:#5eb81e;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">000:&nbsp;</span></p><p dir="ltr" style="line-height:1.2;margin-left: 49.90321969985962pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9.960000038146973pt;font-family:'Times New Roman',serif;color:#92d050;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Bloque 2: </span><span style="font-size:9.960000038146973pt;font-family:'Times New Roman',serif;color:#5eb81e;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Arduino&nbsp;&nbsp;</span></p><p dir="ltr" style="line-height:1.2;margin-left: 49.883299350738525pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9.960000038146973pt;font-family:'Times New Roman',serif;color:#1d6fb7;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Actividad 1&nbsp;</span></p><p dir="ltr" style="line-height:1.2;margin-left: 50.012781620025635pt;margin-top:10.57666015625pt;margin-bottom:0pt;"><span style="font-size:9.960000038146973pt;font-family:'Times New Roman',serif;color:#92d050;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">CICLO FORMATIVO DE GRADO MEDIO EN </span><span style="font-size:9.960000038146973pt;font-family:'Times New Roman',serif;color:#1281b7;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">SMX&nbsp;&nbsp;</span></p><p dir="ltr" style="line-height:1.2;margin-left: 49.853418827056885pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9.960000038146973pt;font-family:'Times New Roman',serif;color:#92d050;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">MODALIDAD PRESENCIAL&nbsp;</span></p><p dir="ltr" style="line-height:1.2;margin-left: 49.86638116836548pt;margin-top:10.2166748046875pt;margin-bottom:0pt;"><span style="font-size:11.039999961853027pt;font-family:'Times New Roman',serif;color:#1281b7;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Nombre del alumno:David Blanco y Eulalia Fernández León</span></p><div dir="ltr" style="margin-left:49.49389886856079pt;" align="left">
OBJETIVOS | Capítulo 0 Blink y Capítulo 1 - LED
-- | --
RÚBRICA | 1. Respuestas completas a las preguntas. Bien desarrolladas. (1pto) 2. Aspecto del documento (1pto) 3. Faltas de ortografía (-0.05ptos) 4. Nombre del documento en el mismo formato que lo recibes:  M05UF1AX_NombreApellido.PDF 5. Documento en PDF. De no ser así no calificó. 6. Por cada día fuera del plazo de entrega: -1pto. 7. Actividades iguales: 0pto 8. Webgrafía: 1pto Aleatoriamente puedo llamar a uno de cada grupo para que muestre su documento y explique  los aspectos fundamentales.
DEDICACIÓN | 6 horas
REFERENCIA | Recursos de campus y bibliografía

Capítulo 0 Blink 
Objetivo: Utilizaremos el ESP32-S3 WROOM para controlar el parpadeo de un LED común. 
Lista de Componentes 
1) Placa ESP32 2) Cable USB 

El ESP32-S3 WROOM necesita una corriente de 5v, aunque en este tutorial lo vamos a conectar directamente al PC vía  el cable USB. 
Open Arduino IDE 2.0.0. Click Tools->Upload Mode. Select USB-OTG CDC(TinyUSB). 

Select the serial 
The computer port number of each user may be different. Please select the correct serial port according to your  computer. 

Cable USB lo necesitamos para que la placa ESP32 funcione.
Clicar el botón Upload y subirá y compilará el script correspondiente al ESP32-S3-WROOM. 

• Control y solución de las incidencias técnicas. 
• Buscar en el manual de referencia la información del led azul que parpadea. 
• ¿Qué son el void setup() and void loop() ? 
Void setup(): Es una función que se ejecuta una única vez al iniciar la placa. Se usa para configurar pines, velocidad del puerto serie, etc.


Void loop(): Es una función que se ejecuta de manera repetitiva e infinita. Es donde ocurre el comportamiento principal del programa (encender LEDs, leer sensores, etc.).

• ¿Qué quiere decir la línea: #define LED_BUITIN 2 ? Crea una etiqueta llamada LED_BUILTIN que equivale al número 2.
• ¿Qué quiere decir la línea delay(1000); ? Detiene el programa durante 1 segundo.

• Buscar información de cada función del script en: https://www.arduino.cc/reference/en/ ?

pinMode(pin, mode) → Configura un pin como entrada o salida.


digitalWrite(pin, value) → Envía un valor ALTO (HIGH) o BAJO (LOW) a un pin digital.


delay(ms) → Pausa el programa por la cantidad indicada de milisegundos.


Práctica 1: LED 
Objetivo: Ahora es que realmente vamos a comenzar a construir y explorar algunos proyectos basados en el chip ESP32-S3  WROOM. Utilizaremos para ello, nuestro chip para controlar el parpadeo de un LED común. 
Componentes necesarios 
1) Placa ESP32 → necesita una corriente de 5v, aunque en este tutorial lo vamos a conectar directamente al PC vía  el cable USB. 
2) GPIO Extension Board → lo necesitamos para saber cómo lo pondremos
3) Breadboard → lo necesitamos para para hacer la actividad
4) LED y resistencia  → lo necesitamos para que funcione correctamente el LED es para ver si enciende. La resistencia para que pase la corriente y luego vaya para el LED.
5) Jumper → Es el cable para que funcione.


Circuito a diseñar: 
Para comenzar a construir el circuito, desconecta la placa ESP32-S3 WROOM de la corriente (o del  PC). 
Vamos a construir nuestro circuito según se muestra en el diagrama. Solo después de construirlo es  que podemos conectarlo al PC para verificar que es correcto.

Según el circuito, si el nivel de salida GPIO2 del ESP32-S3 WROOM es alto, el LED se enciende y cuando el nivel de salida es bajo, el LED se apaga. Por lo tanto, podemos dejar que el GPIO2 emita circularmente niveles altos y bajos para hacer que el LED parpadee.

<img width="369" height="495" alt="image" src="https://github.com/user-attachments/assets/f62dfcca-5345-4ad3-90f1-de962c2a800a" />

Preguntas: 
1) Selecciona el extremo del jumper que está en el pin 2 y conéctalo donde dice 5V. ¿Qué ocurre con el led: parpadea? 
   El LED se enciende fijo.
   No parpadea porque al conectar GPIO2 directamente a 5V estás forzando un nivel alto permanente, ignorando el programa.

2) Conecta cada cable o jumper al polo (-) o GND y al polo (+)  de la pila. ¿Qué ocurre con el led: parpadea?
Si conectas el LED directamente al (+) de la pila con su resistencia → se enciende fijo.
Si conectas el LED directamente al (–) / GND sin tensión → no se enciende.
En ningún caso parpadea, porque ya no está controlado por el GPIO del ESP32.

PRÁCTICA 1: BLINK / LED

(1) Objetivo de la práctica

El objetivo de esta práctica es aprender a utilizar la placa ESP32-S3 WROOM para controlar el encendido y apagado de un LED mediante programación.
Se trabaja el programa básico Blink, que permite entender cómo funciona un pin GPIO como salida y cómo se ejecuta un programa en Arduino.

(2) Material y explicación de cada componente

ESP32-S3 WROOM
Microcontrolador que ejecuta el programa y controla el LED.

Cable USB
Sirve para alimentar la placa y cargar el código desde el ordenador.

GPIO Extension Board
Facilita la identificación de los pines GPIO.

Breadboard (protoboard)
Permite montar el circuito sin soldar.

LED
Elemento visual que se enciende y apaga.

Resistencia (220Ω)
Protege el LED limitando la corriente.

Cables jumper
Conectan la placa con los componentes.

(3) Esquema del circuito

<img width="982" height="235" alt="image" src="https://github.com/user-attachments/assets/e37782cf-e45f-46be-8f47-9c41679c81b4" />

(4) How To + Código explicado

<img width="369" height="520" alt="image" src="https://github.com/user-attachments/assets/961e2803-e4cd-491b-adcf-edefea974d6d" />

Explicación

#define LED_BUILTIN 2
Asigna el pin GPIO2 al LED.

setup()
Se ejecuta una sola vez y configura el pin como salida.

loop()
Se repite continuamente.

digitalWrite()
Enciende o apaga el LED.

delay(1000)
Espera 1 segundo.

(5) Vídeo de la práctica

(Estará enviado en la actividad porque el vídeo es demasiado grande como para que pueda meterlo en github.)


Práctica 2: SEMÁFORO 
Componentes necesarios 
1) Placa ESP32 →  necesita una corriente de 5v, aunque en este tutorial lo vamos a conectar directamente al PC vía  el cable USB. 
2) GPIO Extension Board → lo necesitamos para saber cómo lo pondremos.
3) Breadboard →  lo necesitamos para para hacer la actividad
4) LED y resistencia →  lo necesitamos para que funcione correctamente el LED es para ver si enciende. La resistencia para que pase la corriente y luego   vaya para el LED.
1x Led rojo 3mm 
1x Led amarillo 3mm  
1x Led verde 3mm 
3x resistencias de 220Ω 
5) Cables jumper →  Es el cable para que funcione. x3 

Para comenzar a construir el circuito, recuerda desconectar la placa ESP32-S3 WROOM de la  corriente (o del PC)! 
Objetivo: A partir de los conocimientos adquiridos en la anterior práctica hay que construir un prototipo de un semáforo  en el que las luces parpadeen de forma intermitente pero nunca a la vez. 
1. Elabora el diseño del circuito en Draw.io y elabora el código mediante el cual  funciona la práctica. 
2. Construye el circuito con la protoboard y graba un vídeo personal para subir al Github.

<img width="301" height="273" alt="image" src="https://github.com/user-attachments/assets/9c550624-e08a-4831-b51d-705921344a9e" />

<img width="277" height="330" alt="image" src="https://github.com/user-attachments/assets/f7fe7d92-4a21-40fd-8325-0abcbf3eccac" />

<img width="290" height="273" alt="image" src="https://github.com/user-attachments/assets/d23725dc-b935-4569-b42b-fdb9a2c4e762" />

(1) Objetivo de la práctica

El objetivo de esta práctica es construir un semáforo con tres LEDs (rojo, amarillo y verde) usando el ESP32-S3 WROOM, haciendo que las luces parpadeen de forma alterna y nunca a la vez, aplicando los conocimientos aprendidos en la práctica anterior.

(2) Material y explicación de cada componente

ESP32-S3 WROOM
Controla los tres LEDs.

Cable USB
Alimentación y programación.

GPIO Extension Board
Facilita las conexiones.

Breadboard
Montaje del circuito.

3 LEDs (rojo, amarillo y verde)
Representan las luces del semáforo.

3 resistencias de 220Ω
Protegen cada LED.

Cables jumper (x3 o más)
Realizan las conexiones.

(3) Esquema del circuito

<img width="539" height="169" alt="image" src="https://github.com/user-attachments/assets/7f8f0959-7028-4480-9197-b1bd69289f4e" />


(4) How To + Código explicado

<img width="387" height="529" alt="image" src="https://github.com/user-attachments/assets/5b4a784e-050b-476a-8aec-ae0724d9c788" />


Explicación

Cada #define asigna un GPIO a un LED.

pinMode() configura los pines como salida.

digitalWrite(HIGH) enciende el LED.

digitalWrite(LOW) lo apaga.

delay() controla el tiempo de cada luz.

(5) Vídeo de la práctica

(Estará enviado en la actividad porque el vídeo es demasiado grande como para que pueda meterlo en github.)

(6) Imagenes ejercicio

<img width="301" height="273" alt="image" src="https://github.com/user-attachments/assets/9c550624-e08a-4831-b51d-705921344a9e" />

<img width="277" height="330" alt="image" src="https://github.com/user-attachments/assets/f7fe7d92-4a21-40fd-8325-0abcbf3eccac" />

<img width="290" height="273" alt="image" src="https://github.com/user-attachments/assets/d23725dc-b935-4569-b42b-fdb9a2c4e762" />



## M12UF1A2-led+button

(1) Objetivo de la práctica

El objetivo de esta práctica es aprender a controlar un LED mediante un botón utilizando una placa Arduino. Se trabajarán los conceptos básicos de entrada, salida y control, comprendiendo cómo el microcontrolador interpreta el estado de un botón y actúa sobre un LED. Además, se refuerza el uso del entorno Arduino IDE, la lógica de programación y las estructuras de control básicas.

(2) Preguntas de la actividad

1. Selecciona el extremo del jumper que está en el pin 2 y conéctalo donde dice 5V.
¿Qué ocurre con el LED? Argumenta.
El LED no parpadea y permanece encendido de forma continua.
Esto ocurre porque al conectar el cable directamente al pin de 5V, se está suministrando una tensión
constante al LED. El microcontrolador deja de controlar el encendido y apagado desde el pin digital 2,
por lo que el código de parpadeo deja de tener efecto.

2. Conecta cada cable o jumper al polo (-) o GND y al polo (+) de la pila. ¿Qué ocurre
con el LED? Argumenta.
El LED no parpadea y se mantiene encendido de manera fija.
Esto sucede porque al alimentar el LED directamente desde la pila, el circuito deja de depender del
Arduino y del programa cargado. El LED recibe corriente continua sin ningún control lógico que
provoque el parpadeo.

<img width="280" height="282" alt="image" src="https://github.com/user-attachments/assets/81de5ad9-d221-427c-9301-bcb8ffadb1a4" />

3. ¿Cuáles son los pines de los LEDs en el semáforo?
LED rojo → pin 2
LED verde → pin 4
LED amarillo → pin 5

4. ¿Qué hace el código del semáforo?
El programa enciende y apaga los LEDs de forma secuencial, simulando el funcionamiento de un
semáforo sencillo. Cada LED parpadea dos veces antes de pasar al siguiente, utilizando retardos de
tiempo para controlar la duración de cada encendido y apagado.

5. Explicación del bucle FOR
El bucle for se utiliza para repetir un conjunto de instrucciones un número determinado de veces.
Ejemplo:
for (int i = 0; i < 2; i++) {
 // código que se repite
}
En esta práctica, el bucle for permite que cada LED parpadee dos veces sin necesidad de repetir
manualmente las mismas líneas de código, haciendo el programa más claro y eficiente.


### Capítulo 2.1 – Button & Led

(3) Material y explicación de cada componente

Arduino UNO: Placa de desarrollo que actúa como unidad de control del sistema.

LED: Componente de salida que se enciende cuando recibe corriente eléctrica.

Botón pulsador: Componente de entrada que envía una señal al Arduino cuando se presiona.

Resistencia (220Ω – 330Ω): Protege el LED limitando la corriente.

Protoboard: Permite montar el circuito sin soldaduras.

Cables jumper: Realizan las conexiones entre los componentes.

(4) Esquema del circuito

<img width="677" height="334" alt="image" src="https://github.com/user-attachments/assets/f7b77f77-67b5-422b-854f-764984a07b10" />



(5) How To + Código explicado

<img width="785" height="595" alt="image" src="https://github.com/user-attachments/assets/7e759f25-3d19-4899-8d89-231a1b402bef" />


Explicacion del codigo

Este código de Arduino controla un LED usando un button , cuando presionamos el button, el LED se enciende; cuando lo sueltas se apaga. Se utiliza para aprender los fundamentos de entrada/salida digital en microcontroladores, cómo configurar pines y leer estados en tiempo real.

El código define dos pines PIN_LED (pin 2) para el LED y PIN_BUTTON (pin 13) para el button. La función setup () configura el pin del LED como salida (OUTPUT) y el button como entrada (INPUT), preparando el hardware para su uso.

La función loop() se ejecuta continuamente y lee el estado del button digitalREAD(PIN_BUTTON). Si el button está presionado (lee LOW, típico en circuitos con resistencia pull-up), enciende el LED como digitalWrite(PIN_LEED, HIGH); si no , lo apaga (LOW).


(6) Imagen para la entrada del blog o proyecto

6.1 Lo montamos como esta en el esquema del circuito, antes de empezar la prueba le hacemos un foto.

<img width="960" height="713" alt="image" src="https://github.com/user-attachments/assets/f081fbc3-67e4-46d2-a491-5ea8d4e8b886" />


6.2. Probamos a ver si funciona , funciona porque cuando le damos a button se enciende y cuando le damos a button se apaga.

<img width="2040" height="1536" alt="image" src="https://github.com/user-attachments/assets/d982658b-0651-439f-927d-df059c280505" />


<img width="2040" height="1536" alt="image" src="https://github.com/user-attachments/assets/edfb18e8-6ea7-46ab-8e74-9294a0f3ca79" />



### Capítulo 2.2 – Mini table Lamp

(3) Material y explicación de cada componente

Arduino UNO: Placa de desarrollo que actúa como unidad de control del sistema.

LED: Componente de salida que se enciende cuando recibe corriente eléctrica.

Botón pulsador: Componente de entrada que envía una señal al Arduino cuando se presiona.

Resistencia (220Ω – 330Ω): Protege el LED limitando la corriente.

Protoboard: Permite montar el circuito sin soldaduras.

Cables jumper: Realizan las conexiones entre los componentes.


(4) Esquema del circuito

<img width="729" height="409" alt="image" src="https://github.com/user-attachments/assets/aee47903-671b-432b-a60e-27be9d1a438c" />


(5) How To + Código explicado

<img width="755" height="797" alt="image" src="https://github.com/user-attachments/assets/7f2b36a9-538b-4e0e-a51c-00685bcda256" />

Este código de Arduino implementa un control tipo "lámpara de mesa" para un LED mediante un botón: cada pulsación invierte el estado del LED (enciende si está apagado, y viceversa). A diferencia del código anterior (que seguía el botón en tiempo real), este usa un mecanismo de debounce y detección de flanco para toggle, evitando activaciones múltiples accidentales.

Agrega un delay(20) inicial y final para debounce (elimina rebotes del botón), una verificación doble del estado LOW del botón (típico con pull-up), y un while que espera a que se suelte el botón antes de continuar. La función reverseGPIO(pin) invierte el estado actual del pin con !digitalRead(pin), logrando el efecto toggle.

Detecta botón presionado (LOW).
Espera 20ms y confirma (debounce).
Invierte LED con reverseGPIO.
Espera a soltar botón (while LOW), más 20ms de debounce.
Esto simula un interruptor real, donde un pulido basta para cambiar estado.


(6) Imagen para la entrada del blog o proyecto

6.1 Después de montar le hacemos una foto y luego lo probamos.

<img width="2040" height="1536" alt="image" src="https://github.com/user-attachments/assets/987189c0-1681-4cae-bbc6-f9df1277fd5e" />

6.2. Ahora lo probamos

<img width="2040" height="1536" alt="image" src="https://github.com/user-attachments/assets/cff8be5c-ed46-4481-ac8f-0ba8800cd80c" />

<img width="2040" height="1536" alt="image" src="https://github.com/user-attachments/assets/c86a4ba0-2e6c-4d82-a80e-a1c199cc903a" />
 
# M12UF1A3-LED_RGB

## Proyecto 5.1 Random Color Light (Luz de color aleatorio)

(1) Objetivo práctica

El objetivo de esta práctica es aprender a controlar un LED RGB mediante Arduino/ESP32, comprendiendo cómo funcionan los tres colores primarios  
(rojo, verde y azul) y cómo generar colores aleatorios utilizando programación y señales PWM.

(2) Preguntas de la actividad

1) Analizar y entender la diferencia entre un LED normal a un LED RGB. Para esto pueden crear una pequeña tabla de dos Columnas, donde la cabecera de   
   cada columna serán los dos tipos de LED analizados en clase y que tendrá dos filas asociadas a los elementos comunes y las diferencias entre ellos.

   LED normal: Emite un solo color y solo se puede encender o apagar.

   LED RGB: Integra tres LED (rojo, verde y azul) en uno solo y permite crear muchos colores variando su intensidad.

2) Que ocurriría en caso de invertir los colores del LED RGB por ejemplo que el pin 4 (Rojo) vaya a la pata del LED G(Verde) y el pin 0 a la pata del LED  
   R(Roja). Porque cree que pase esto argumente su respuesta.
   
   Los colores no se mostrarán correctamente.
   
   Por ejemplo, si el pin del rojo se conecta al verde, cuando el programa intente encender el rojo se encenderá el verde.
   Esto ocurre porque cada pin controla un color concreto del LED.

3) Que sucede si comentamos dentro de la función void loop{}, la llamada a la función setColor(red, green, blue). Argumente lo que observa, después de 
   volver a compilar el código.

   El LED deja de cambiar de color.
   Esto sucede porque setColor() es la función que envía los valores RGB al LED. Sin ella, no se actualiza el color aunque el programa siga ejecutándose.
   
   Buscar información de cada función del script en: https://www.arduino.cc/reference/en/?

   setup(): se ejecuta una vez y configura los pines

   loop(): se repite continuamente

   setColor(): establece el color del LED RGB

   random(): genera valores aleatorios

   ledcSetup(): configura el PWM

   ledcAttachPin(): asigna el pin al canal PWM

   ledcWrite(): controla el brillo del LED

   delay(): pausa la ejecución

   (3) Material y explicación de cada componente
   
Materiales:

LED RGB de cátodo común: permite mezclar rojo, verde y azul para obtener distintos colores.

Resistencias (220Ω-330Ω): limitan la corriente que pasa por cada LED y evitan que se queme.

ESP32 / Arduino: microcontrolador que envía señales para controlar el LED.

Cables de conexión / Protoboard: permiten montar el circuito sin soldadura.

Explicación:
Cada pin del LED RGB se conecta a un pin PWM del ESP32 mediante una resistencia. El pin común se conecta a positivo o negativo según el tipo de LED. Arduino genera valores aleatorios para cada color, creando cambios de luz multicolor.

(4) Esquema del circuito como se muestra mas abajo

<img width="632" height="359" alt="image" src="https://github.com/user-attachments/assets/99133550-ae8d-49d3-85dc-26a7561bc1d1" />


(5) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

<img width="850" height="675" alt="image" src="https://github.com/user-attachments/assets/c7b228b0-28ad-4c15-bea4-8a3f9585526e" />

La explicación del codigo:

Encabezado del programa el comentario. Nos informa no afecta al funcionamiento del programa. Sirve para documentar el código:nombre, propósito, aoutor y fecha.

Definición de pines de LED RGB. ledPins es un arreglo contastente de tipo byte. Contiene los pines fisicos del microcontrolador conectados a:ledPins[0] --> Rojo; ledPins[1] --> Verde; ledPins[2] --> Azul. const isgnifica que no se puede modificar.

Canales PWM (LEDC). Define los canales PWM usados por el ESP32. Cada color tiene su porpio canal: canal 0 --> Rojo; canal 1 --> Verde; canal 2 --> Azul. En ESP32 , el canal PWM es idependiente del pin.

Variables de color. Variables enteras que almacenan la intensidad de cada color. Valores entre 0 y 255: 0 --> apagado. 255 --> máximo brillo.

Función setup (). Se ejecuta una sola vez al iniciar el programa.Recorre los 3 colores (R,G,B). Para cada uno --> Asigna un canal PWM. Configura --> Frecuencia 1000 HZ. Resolución 8 bits -->  valores de 0 a 255.

Función loop(). Se ejcuta en bucle infinito. Genera valores aleatorios --> random(0,255) --> números entre 0 y 255. Asigna un color RGB aleatorio. Llama a setColor() para mostrarlo. Espera 200ms antes de cambiar de color.

Funcion setColor(). Ajusta el brillo de cada color del LED RGB. El led es de ánodo común. 0 --> LED encendido. 255 --> LED apagado. Por eso se invierte el valor. Si quieres mucho rojo (r = 255) --> PWM = 0. Si quieres poco rojo (r = 0) --> PWM = 255.

Flujo general del programa. Se configuran los pines y canales PWM. Se generan colores RGB aleatorios. Se ajusta el brillo de cada color. El LED cambia de color continuamente.

(6) Video de la practica

(7) Imagen para la entrada del blog o proyecto

<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/460b85ce-a1cc-4c45-955b-553ca4eb8609" />


<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/213f53fa-317c-4d69-917d-0b1019fe2917" />


<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/7bb9c8aa-7030-48bb-8f9b-e9305923002d" />


## Proyecto 5.2 RGB LED Controlado

(1) Objetivo práctica

   El objetivo de esta práctica es controlar de forma precisa los valores RGB del LED, eliminando la aleatoriedad para obtener colores específicos,   
   entendiendo cómo la combinación de intensidades influye en el color final mostrado.

(2) Preguntas de la actividad

1. ¿Qué función tendría que dejar de utilizar para evitar el cambio aleatorio de los colores dentro del ciclo infinito? Explique qué hace dicha función

   La función es random().
   Sirve para generar valores aleatorios para los colores RGB. Si se deja de usar, el LED mantiene colores fijos y controlados.

2. Utilice al menos dos combinaciones de colores (RGB) no aleatorias y argumente por qué se observa la tendencia hacia un color determinado

   Azul: RGB(0, 0, 255)
   Predomina el azul porque solo ese canal está activo.

   Amarillo: RGB(255, 255, 0)
   Se obtiene al combinar rojo y verde en valores altos, sin azul.

   El color resultante depende de la intensidad de cada canal RGB.

3. ¿Qué sucedería si utilizamos la función aleatoria pero regulamos los valores de random() pasando rangos concretos? ¿Sería una forma de regular la  
    coloración del LED RGB?
   El color sigue siendo aleatorio, pero con una tendencia a un color concreto.
   Sí, es una forma de regular la coloración del LED manteniendo control sobre los tonos.
   Buscar información de cada función del script en: https://www.arduino.cc/reference/en/?
   
   setup()
   Se ejecuta una sola vez al inicio del programa. Se utiliza para configurar los pines y los canales PWM.

   loop()
   Se ejecuta de forma infinita y es donde se controla el cambio de colores del LED RGB.

   random()
   Genera un número pseudoaleatorio dentro de un rango determinado. Se utiliza para variar los valores RGB.

   ledcSetup()
   Configura un canal PWM indicando la frecuencia y la resolución.

   ledcAttachPin()
   Asocia un pin físico del ESP32 a un canal PWM.

   ledcWrite()
   Envía un valor PWM a un canal, controlando el brillo del LED.

   delay()
   Introduce una pausa en la ejecución para que los cambios de color sean perceptibles.

   (3) Material y explicación de cada componente
   
   Materiales:

   LED RGB de cátodo común: permite controlar de manera precisa el color.

   Resistencias (220Ω-330Ω): protegen cada canal del LED.

   ESP32 / Arduino: controla el brillo de cada color mediante PWM.

   Cables / Protoboard: para el montaje del circuito.

   Explicación:
  Cada canal RGB se controla individualmente con valores fijos en vez de aleatorios. Esto permite obtener colores exactos y estudiar cómo la combinación  
  de intensidades determina el color final del LED.

(4) Esquema del circuito como se muestra mas abajo

<img width="675" height="372" alt="image" src="https://github.com/user-attachments/assets/ceb2e7bc-bf55-4f72-b9e9-598f42294395" />


(5) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

<img width="766" height="842" alt="image" src="https://github.com/user-attachments/assets/e7de86f8-8aea-4046-8de4-6b2c615a18ae" />

5.1 Definición de pines y canales PWM
    ¿Qué hacen? 
          ledPins[]: arreglo con los pines GPIO conectado a:
             15 --> Rojo
             2 --> Verde
             5 --> Azul
          chns[]: canales PWM del ESP32.
             Cada color usa un canal distinto.
   En el ESP32:
         Canal PWM ≠ Pin
         Un canal se configura y luego se asigna a un pin.


5.2 Función setup()
    Explicación paso a paso
         Este código se ejecuta una sola vez al iniciar.
         El for recorre los tres colores RGB:
            ledcSetup(chns[i], 1000, 8);
         Configura el canal PWM:
            Frecuencia: 1000 Hz
            Resolución: 8 bits (valores de 0 a 255)
            ledcAttachPin(ledPins[i], chns[i]);
            Asocia ese canal PWM a un físico.


5.3 Función loop()
    ¿Qué hace?
         Recorre valores de 0 a 255
         Para cada valor:
                   Calcula un color usando wheel(i)
                   Envía ese color al LED
                   Espera 20 ms
         Un efecto arcoíris suave, cambiando gradualmente de color.


5.4 Función setColor()
    ¿Qué hace?
         Recibe un número long que contiene el color RGB: 0xRRGGBB
     Descomposición del color
     
    Operación | Resultado
                -- | --
         rgb >> 16 | Rojo
          rgb >> 8 | Verde
          rgb >> 0 | Azul
            & 0xFF | Extrae solo 8 bits
     ¿Por qué 255 - valor?
         LED ánodo común:
        PWM | Estado
         -- | --
          0 | Encendido
        255 | Apagado


5.5 Función wheel()
             Limita pos a un valor entre 0–255.

5.6 Primer tramo (Rojo → Verde)
           Rojo baja
           Verde sube
           Azul = 0

5.7 Segundo tramo (Verde → Azul)
            Verde baja
            Azul sube
            Rojo = 0

5.8 Tercer tramo (Azul → Rojo)
           Azul baja
           Rojo sube
           Verde = 0
          🎨 Esto crea un ciclo completo de colores tipo arcoíris.


5.9 Flujo general del programa
          Configura PWM para R, G y B
          Recorre 0–255
          Genera colores RGB graduales
          Aplica PWM invertido (ánodo común)
          Produce un efecto arcoíris continuo



(6) Video de la practica

(7) Imagen para la entrada del blog o proyecto

<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/a6574c23-c656-4338-a141-96bbd688f771" />


<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/c8855990-300f-48e5-a431-6d450118e70a" />


<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/2261638f-ca65-4c26-9f5e-d2bf929355b0" />


<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/db8381f3-105a-4887-a0e4-070ab6156950" />


## Proyecto 5.3 Luz de Color Degradado

(1) Objetivo práctica

El objetivo de esta práctica es implementar transiciones suaves de color (gradiente) en un LED RGB, utilizando cálculos progresivos y funciones  
específicas para lograr un cambio continuo y fluido entre colores.

(2) Preguntas de la actividad

1) Que observa tras cargar y correr el código del programa con respecto a lo que vimos antes. Explique la diferencia y argumente que es el gradiente y que es lo que hace (En el código) que en este ejercicio se pueda observar.

Al ejecutar el programa, el LED RGB cambia de color de forma suave y progresiva, no brusca como antes.

El gradiente es una transición gradual entre colores, lograda porque los valores RGB se modifican poco a poco en el código, creando un efecto visual
continuo.

2) Explique que es el tipo de dato long y su diferencia con el int y porque se utiliza en el ejercicio.

Long permite almacenar números más grandes que int.

Se usa en este ejercicio porque los colores en formato hexadecimal (como 0xAABBCC) superan el límite de un int, evitando errores en el cálculo de los
colores.

3) Explique el funcionamiento de la función wheel de manera general.

La función wheel() genera colores RGB a partir de un valor entre 0 y 255. Permite recorrer el espectro de colores de forma gradual, haciendo posible el efecto de degradado en el LED RGB.

4) Busque en las referencias para que se utiliza la función ledcWrite() además indique cual es la salida de esta función y qué significado tiene en el  
   código.

ledcWrite() controla la intensidad PWM de cada color del LED RGB. No devuelve un valor visible, sino que regula el brillo (de 0 a 255), permitiendo mezclar colores y crear el degradado.

Buscar información de cada función del script en: https://www.arduino.cc/reference/en/ ?

setup() Se ejecuta una sola vez al iniciar el programa. Configura pines y PWM.

loop() Se ejecuta continuamente. Controla el cambio de colores.

ledcSetup() Configura el canal PWM (frecuencia y resolución).

ledcAttachPin() Asocia un pin físico a un canal PWM.

ledcWrite() Envía el valor PWM para controlar el brillo del LED.

delay() Pausa la ejecución para que los cambios sean visibles.

wheel() Genera colores RGB progresivos para el efecto gradiente.

(3) Material y explicación de cada componente

Materiales:

LED RGB de cátodo común: para generar transiciones suaves entre colores.

Resistencias (220Ω-330Ω): evitan sobrecarga en los LEDs.

ESP32 / Arduino: envía valores progresivos de color mediante PWM para crear el gradiente.

Cables / Protoboard: permiten realizar el montaje de manera segura.

Explicación:
El microcontrolador cambia los valores de los canales RGB de forma incremental, usando la función wheel() para obtener una transición continua de colores. Esto produce el efecto de gradiente o cambio suave de luz, en lugar de cambios abruptos como en el proyecto 5.1.

(4) Esquema del circuito como se muestra mas abajo

<img width="648" height="352" alt="image" src="https://github.com/user-attachments/assets/48a3b7e1-f240-4eb3-9903-4d179655abc4" />


(5) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

<img width="643" height="842" alt="image" src="https://github.com/user-attachments/assets/10cf5fdb-8269-453b-92d9-51f310cde358" />

Este código está diseñado para controlar un LED RGB utilizando un microcontrolador ESP32. Su función principal es crear un efecto de "rueda de colores" (arcoíris) que transiciona suavemente a través de todos los matices.

Definición de Variables Globales
En la parte superior, se definen los pines físicos y los canales de control:
ledPins[]: Es un arreglo que contiene los números de los pines físicos del ESP32 donde están conectados los colores Rojo, Verde y Azul (pines 15, 2 y 5).
chns[]: Define los canales de control PWM (Pulse Width Modulation). El ESP32 usa canales internos (0, 1 y 2) para gestionar la intensidad de cada pin de forma independiente.

Configuración: void setup()
Esta función se ejecuta una sola vez al encender el dispositivo.
ledcSetup(canal, frecuencia, resolución): Configura el control de los LEDs. Aquí usa una frecuencia de 1000 Hz y una resolución de 8 bits. Una resolución de 8 bits significa que puedes variar la intensidad del LED en un rango de 0 a 255.
ledcAttachPin(pin, canal): Vincula el pin físico del LED con el canal de control configurado previamente.

El Bucle Principal: void loop()
Es el corazón del programa que se repite infinitamente.
Recorre un ciclo de 0 a 255.
Para cada número (i), llama a la función wheel(i) para obtener un color y luego lo envía a setColor().
delay(20): Controla la velocidad de la transición. Si lo aumentas, los colores cambiarán más lento.

Función de Salida: void setColor(long rgb)
Esta función recibe un número de 24 bits que representa el color (formato RGB) y lo aplica a los LEDs.
Bit Shifting (>>): El código utiliza desplazamientos de bits para separar el número largo en tres componentes individuales:
rgb >> 16: Extrae el componente Rojo.
rgb >> 8: Extrae el componente Verde.
rgb >> 0: Extrae el componente Azul.
255 - ...: Esta resta sugiere que el LED es de Ánodo Común (se apaga con valores altos y se enciende con valores bajos).

. El Generador de Colores: long wheel(int pos)
Es una función matemática que convierte un solo número (0-255) en un color del arcoíris. Divide el espectro en tres partes:
0-84: Transición de Rojo a Verde.
85-169: Transición de Verde a Azul.
170-255: Transición de Azul a Rojo.
Retorna un valor de tipo long que empaqueta los tres colores en una sola variable para que setColor pueda procesarlos.


(6) Video de la practica

(7) Imagen para la entrada del blog o proyecto


<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/b7e162e6-e388-457b-a8e9-23192b487281" />



<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/62167530-56a5-4a24-83f2-c49434e93c73" />


<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/55fae086-debe-4bc9-9552-ab768992b067" />


<img width="1536" height="2040" alt="image" src="https://github.com/user-attachments/assets/ef1366de-9d64-4c8f-b814-b5268fe54c59" />


# M12UF1A4 - LED BAR

## Proyecto Led BAR

### (1) Objetivo de la practica

El objetivo de esta práctica es aprender a controlar una barra de LEDs utilizando Arduino (ESP32 Wrover), comprendiendo el funcionamiento de las salidas digitales, el uso de resistencias limitadoras y la programación de efectos de iluminación. En concreto, se implementa el efecto tipo “KITT” (movimiento de izquierda a derecha con rebote), y se amplía el proyecto añadiendo un botón para el control secuencial de los LEDs.

### (2) Material y explicación de cada componente

ESP32 Wrover: Microcontrolador encargado de ejecutar el programa y controlar las salidas digitales.

Barra LED (10 LEDs): Componente que integra 10 LEDs independientes en un solo encapsulado.

Resistencias de 220 Ω (10 unidades): Limitan la corriente que pasa por cada LED para evitar que se quemen.

Pulsador: Permite la interacción del usuario con el circuito.

Protoboard: Facilita el montaje del circuito sin necesidad de soldar.

Cables jumper: Conectan los diferentes componentes entre sí.

### (3) Esquema del circuito como se muestra mas abajo

<img width="559" height="261" alt="image" src="https://github.com/user-attachments/assets/3f60c26a-1394-4d5a-87e4-8001310cbbc2" />


### (4) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

/**********************************************************************
  Filename    : FlowingLight
  Description : Using ledbar to demonstrate flowing lamp.
  Auther      : www.freenove.com
  Modification: 2024/06/18
**********************************************************************/
byte ledPins[] = {15,2,0,4,5,18,19,21,22};
int ledCounts;

void setup() {
  ledCounts = sizeof(ledPins);
  for (int i = 0; i < ledCounts; i++) {
    pinMode(ledPins[i], OUTPUT);
  }
}

void loop() {
  for (int i = 0; i < ledCounts; i++) {
    digitalWrite(ledPins[i], HIGH);
    delay(100);
    digitalWrite(ledPins[i], LOW);
  }
  for (int i = ledCounts - 1; i > -1; i--) {
    digitalWrite(ledPins[i], HIGH);
    delay(100);
    digitalWrite(ledPins[i], LOW);
  }
}

¿Qué hace este programa?
Esta código enciende una serie de LEDs uno por uno en secuencia hacia adelante y luego hacia atrás , creando un efecto de "luz corriendo" (flowing light), como los paneles de luces decorativos.

4.1. Variables y arreglos
byte ledPins[]

Es un arreglo (array) que guarda los números de los pines donde están conectados los LEDs.

byte ledPins[] = {15,2,0,4,5,18,19,21,22};

🔹 byte → tipo de dato pequeño (0–255).
🔹 ledPins[] → nombre del arreglo.
🔹 Dentro están los pines físicos del microcontrolador.

Esto permite manejar muchos LEDs sin crear una variable para cada uno.

int ledCounts;

Guarda cuántos LEDs hay.

Se calcula después en setup():

ledCounts = sizeof(ledPins);

sizeof() devuelve el tamaño en bytes del arreglo.
Como byte ocupa 1 byte → el resultado es 9.

Entonces: Hay 9 LEDs.

4.2. Función setup()

void setup() {
  ledCounts = sizeof(ledPins);
  for (int i = 0; i < ledCounts; i++) {
    pinMode(ledPins[i], OUTPUT);
  }
}

Qué es setup()?

Es una función especial de Arduino que: Se ejecuta una sola vez al encender la placa.

Bucle for
for (int i = 0; i < ledCounts; i++) {
Este bucle:
🔁 Empieza en i = 0
🔁 Termina en i < ledCounts
🔁 Avanza de 1 en 1

pingMode()
pinMode(ledPins[i], OUTPUT);
Configura cada pin como salida para poder encender LEDs.

Como i cambia, se recorren todos los pines del arreglo.

Ejemplo:

i	ledPins[i]
0	15
1	2
2	0
3	4
...	...

4.3 Función loop()
void loop() {
Esta función: ♻ Se repite infinitamente mientras la placa esté encendida.

Primer recorrido: adelante
for (int i = 0; i < ledCounts; i++) {
  digitalWrite(ledPins[i], HIGH);
  delay(100);
  digitalWrite(ledPins[i], LOW);
}

📌 ¿Qué hace?
Enciende los LEDs desde el primero hasta el último.

🔧 Funciones usadas: digitalWrite(pin, HIGH)

Enciende el LED.
delay(100)

Espera 100 milisegundos (0.1 segundos).
digitalWrite(pin, LOW)

Apaga el LED.

Segundo recorrido: hacia atrás
for (int i = ledCounts - 1; i > -1; i--) {
Este bucle:
🔄 Empieza desde el último LED
🔄 Va retrocediendo
🔄 Termina en el primero

Hace exactamente lo mismo:
➡ enciende
➡ espera
➡ apaga
pero en orden inverso.

4.4 Resumen rápido del funcionamiento
1️⃣ Se guardan los pines en un arreglo.
2️⃣ Se calcula cuántos LEDs hay.
3️⃣ Se configuran como salida.
4️⃣ En el loop:se encienden uno por uno hacia adelante luego hacia atrás
5️⃣ El ciclo se repite.

### (5) Video de la practica

### (6) Imagen para la entrada del blog o proyecto

<img width="800" height="1200" alt="image" src="https://github.com/user-attachments/assets/2fb6b464-aa8d-4803-a933-1de5a1afb0d9" />

<img width="800" height="533" alt="image" src="https://github.com/user-attachments/assets/0a6e7eaa-34d6-4e33-a325-bad8384d6768" />


# A5 - Serial IO

### 6.1 Serial communication

### (1) Objetivo de la práctica

### (2) Material y explicación de cada componente

### (3) Esquema del circuito como se muestra mas abajo

<img width="552" height="136" alt="image" src="https://github.com/user-attachments/assets/42d974a7-bd6a-4385-9cbf-ddeed7acc0e4" />

### (4) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

/**********************************************************************
  Filename    : SerialToSerialBT
  Description : ESP32 communicates with the phone by bluetooth and print phone's data via a serial port
  Auther      : www.freenove.com
  Modification: 2024/06/19
**********************************************************************/
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;
String buffer;
void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32test"); //Bluetooth device name
  Serial.println("\nThe device started, now you can pair it with bluetooth!");
}

void loop() {
  if (Serial.available()) {
    SerialBT.write(Serial.read());
  }
  if (SerialBT.available()) {
    Serial.write(SerialBT.read());
  }
  delay(20);
}

### (5) Video de la practica

### (6) Imagen para la entrada del blog o proyecto

<img width="902" height="509" alt="image" src="https://github.com/user-attachments/assets/839be9ee-9363-42f0-9773-40be6d5b0344" />

### (7) Preguntas

1. ¿Que aparece en el serial monitor?
Primero un mensaje de bienvenida ("ESP32S3 iniciada!") y luego, cada segundo, el
tiempo transcurrido desde que se encendió la placa (ej: "Tiempo desde ejecución:
1.0 s").

2. Pulsa los botones de boot+EN que hay en la placa de Arduino, ¿qué ocurre? Ahora
pulsa solo EN, ¿qué ha ocurrido? ¿para qué nos puede servir esto?
Al pulsarlos juntos, la placa entra en modo de descarga (download mode), lo que
permite al ordenador escribir o "quemar" un nuevo programa en la memoria de la
placa.

Sirve para reiniciar (resetear) la placa. Reinicia el programa desde cero, ejecutando
de nuevo el bloque setup(). Es útil para depurar errores.

3. ¿Qué indica la línea de código “Serial.begin(115200);”?
Configura la velocidad de transmisión de datos a 115200 baudios. Es necesario
que el monitor de tu PC esté en la misma velocidad para leer los mensajes
correctamente.

4. Averigua que significa “%.1f s\n“.
%.1f: Muestra un número decimal con un solo dígito después de la coma.
s: Texto que indica "segundos".
\n: Indica un salto de línea para que el siguiente mensaje no salga pegado al
anterior.

### 6.2 Panel LCD1602 

### (1) Objetivo de la práctica

El objetivo de esta práctica es:

Aprender a utilizar una pantalla LCD1602 (16 columnas × 2 filas).

Mostrar texto y números usando Arduino / ESP32.

Comprender la comunicación mediante el bus I2C.

Conocer las funciones básicas de control de la pantalla.

Practicar el desplazamiento de mensajes (scroll).

### (2) Material y explicación de cada componente

Arduino / ESP32

Microcontrolador que envía la información a la pantalla.

🔹 Pantalla LCD1602 con módulo I2C

Pantalla de cristal líquido capaz de mostrar 32 caracteres.

Incluye un adaptador I2C para reducir el número de cables necesarios.

🔹 Cables Dupont

Permiten realizar las conexiones.

🔹 Protoboard

Base para montar el circuito sin soldar.

### (3) Esquema del circuito como se muestra mas abajo

<img width="512" height="262" alt="image" src="https://github.com/user-attachments/assets/ba43ff08-4288-420f-a68d-0088b49a5fb1" />

### (4) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

#include <Wire.h> 
#include <LiquidCrystal_I2C.h>

// La dirección I2C suele ser 0x27 o 0x3F [cite: 32, 101]
// Definimos 16 columnas y 2 filas para el modelo LCD1602 [cite: 32, 99]
LiquidCrystal_I2C lcd(0x27, 16, 2); 

void setup() {
  // Inicializamos la comunicación I2C con los pines SDA y SCL del ESP32
  // Por defecto en ESP32 son GPIO 21 (SDA) y GPIO 22 (SCL)
  lcd.init();          
  
  // Encendemos la retroiluminación [cite: 34]
  lcd.backlight();     
  
  // Ubicamos el cursor en la primera línea
  lcd.setCursor(0, 0); 
  lcd.print("Hola SMX!"); // Función para escribir en pantalla [cite: 38, 117]
  
  // Ubicamos el cursor en la segunda línea
  lcd.setCursor(0, 1);
  lcd.print("ESP32 LCD Test");
}

void loop() {
  // Ejemplo para la pregunta de desplazamiento (scroll) [cite: 38, 118]
  // Desplaza el contenido hacia la izquierda
  lcd.scrollDisplayLeft(); 
  delay(500); // Velocidad del desplazamiento
}

### (5) Video de la practica

### (6) Imagen para la entrada del blog o proyecto

<img width="677" height="507" alt="image" src="https://github.com/user-attachments/assets/b5ea3c1a-6758-48cb-a16e-8ea6c51bcc5d" />

### 6.3 Crear una estación meteorológica y recuperar los datos

### (1) Objetivo de la práctica

El objetivo de esta práctica es:

Construir una estación meteorológica básica.

Medir:

🌡️ Temperatura

💧 Humedad

Mostrar los valores en una pantalla LCD 16x2 con interfaz I2C.

Aprender a:

Usar sensores digitales.

Comunicarse por protocolo I2C.

Leer datos y mostrarlos en tiempo real.

Detectar errores de lectura del sensor.


### (2) Material y explicación de cada componente

🔹 ESP32 / Arduino compatible

Microcontrolador que ejecuta el programa y controla todos los dispositivos.

🔹 Sensor DHT11

Sensor digital que mide:

Temperatura (°C)

Humedad relativa (%)

Se comunica con un solo pin de datos.

🔹 Pantalla LCD 16x2 con I2C

Pantalla para mostrar información.

Ventaja del I2C:

Usa solo 2 cables:

SDA → datos

SCL → reloj

🔹 Cables Dupont

Para realizar las conexiones.

🔹 Protoboard

Para montar el circuito sin soldar.

### (3) Esquema del circuito como se muestra mas abajo

<img width="553" height="326" alt="image" src="https://github.com/user-attachments/assets/0fe2c39e-c0a3-4881-b03a-f19af3619ea2" />


### (4) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include "DHTesp.h"

#define SDA 14 //Define SDA pins
#define SCL 13 //Define SCL pins
DHTesp dht; // create dht object
LiquidCrystal_I2C lcd(0x27,16,2); //initialize the LCD
int dhtPin = 21; // the number of the DHT11 sensor pin

void setup() {
Wire.begin(SDA, SCL); // attach the IIC pin
if (!i2CAddrTest(0x27)) {
lcd = LiquidCrystal_I2C(0x3F, 16, 2);
}
lcd.init(); // LCD driver initialization
lcd.backlight(); // Open the backlight
dht.setup(dhtPin, DHTesp::DHT11); //attach the dht pin and initialize it
}

void loop() {
// read DHT11 data and save it
flag:TempAndHumidity DHT = dht.getTempAndHumidity();
if (dht.getStatus() != 0) { //Determine if the read is successful, and if it fails, go back to flag and re-read the data
goto flag;
}
lcd.setCursor(0, 0); //set the cursor to column 0, line 1
lcd.print("Temperature:"); //display the Humidity on the LCD1602
lcd.print(DHT.temperature);
lcd.setCursor(0, 1); //set the cursor to column 0, line 0
lcd.print("Humidity :"); //display the Humidity on the LCD1602
lcd.print(DHT.humidity);
delay(2000);
}

bool i2CAddrTest(uint8_t addr) {
Wire.beginTransmission(addr);
if (Wire.endTransmission() == 0) {
return true;
}
return false;
}

Librerías utilizadas
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include "DHTesp.h"

🔹 Wire.h

Permite usar el protocolo I2C.

🔹 LiquidCrystal_I2C.h

Controla la pantalla LCD.

🔹 DHTesp.h

Controla sensores DHT con ESP32.

📌 Definición de pines y objetos
#define SDA 14
#define SCL 13


Se definen los pines para I2C.

DHTesp dht;


Crea el objeto del sensor DHT.

LiquidCrystal_I2C lcd(0x27,16,2);


Inicializa la pantalla con dirección 0x27, tamaño 16 columnas y 2 filas.

int dhtPin = 21;


Pin donde está conectado el DHT11.

⚙️ Función setup()

Se ejecuta una sola vez al iniciar la placa.

Wire.begin(SDA, SCL);


Inicializa el bus I2C con los pines indicados.

🔍 Comprobación de dirección I2C
if (!i2CAddrTest(0x27)) {
  lcd = LiquidCrystal_I2C(0x3F, 16, 2);
}


👉 Algunas pantallas usan la dirección 0x27 y otras 0x3F.

Si no responde 0x27, prueba con 0x3F.

lcd.init();
lcd.backlight();


Inicializa la pantalla y enciende la luz trasera.

dht.setup(dhtPin, DHTesp::DHT11);


Indica:

Pin del sensor

Tipo: DHT11

🔁 Función loop()

Se repite continuamente.

📡 Lectura del sensor:
flag:
TempAndHumidity DHT = dht.getTempAndHumidity();


Lee temperatura y humedad y los guarda en la variable DHT.

❗ Control de error:
if (dht.getStatus() != 0) {
  goto flag;
}


Si falla la lectura, vuelve a intentarlo.

👉 goto fuerza repetir la lectura (aunque normalmente se evita, aquí es educativo).

🖥️ Mostrar en pantalla:
lcd.setCursor(0, 0);
lcd.print("Temperature:");
lcd.print(DHT.temperature);


Fila 1 → muestra la temperatura.

lcd.setCursor(0, 1);
lcd.print("Humidity :");
lcd.print(DHT.humidity);


Fila 2 → muestra la humedad.

delay(2000);


Actualiza cada 2 segundos.

🔍 Función para detectar LCD I2C
bool i2CAddrTest(uint8_t addr) {
  Wire.beginTransmission(addr);
  if (Wire.endTransmission() == 0) {
    return true;
  }
  return false;
}


Esta función:

Intenta comunicarse con una dirección I2C.

Si responde → devuelve true.

Si no → false.

### (5) Video de la practica

### (6) Imagen para la entrada del blog o proyecto


# M12UF1A6-WIFI

### 30.1 Station mode

(1) Objetivo de la practica

Configurar el ESP32 en modo Station (STA) para que se conecte a una red WiFi existente (router) y obtener una dirección IP válida dentro de la red local.

(2) Material y explicacion de cada componente

ESP32 → Microcontrolador con WiFi integrado (2.4 GHz).

Cable USB → Alimentación y programación.

PC con Arduino IDE → Para cargar el código y ver el monitor serie.

Router WiFi → Proporciona la red inalámbrica.

(3) Esquema del circuito como se muestra mas abajo

┌────────────┐        USB        ┌──────────────┐
│    ESP32   │ ───────────────▶ │      PC      │
│            │                  │ (Arduino IDE)│
└────────────┘                  └──────────────┘
       │
       │  WiFi (2.4 GHz)
       ▼
┌────────────────┐
│   Router WiFi  │
└────────────────┘


(4) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

🔎 Explicación paso a paso del código</h1>

1️⃣ Librerías
#include <WiFi.h>
#include <WebServer.h>
📌 ¿Qué hacen?
WiFi.h → Permite controlar la conexión WiFi del ESP32.
WebServer.h → Permite crear un servidor web (aunque en este código no se usa todavía).

2️⃣ Variables globales
char ssid_AP[] = "Kirby_ESP32";
char passwd_AP[] = "1234567";
🔹 ¿Qué son?
Son arreglos de caracteres (strings en C).
ssid_AP → Nombre de la red WiFi.
passwd_AP → Contraseña del WiFi.
📌 Se declaran como char[] porque la función WiFi.softAP() requiere cadenas tipo C.

3️⃣ Configuración de IP
IPAddress local_IP(192,168,1,150);
IPAddress gateway(192,168,1,1);
IPAddress subnet(255,255,255,0);
🔹 ¿Qué es IPAddress?
Es una clase que representa direcciones IP.
🔹 Significado de cada variable:
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-4e173216-7fff-5c6e-0223-a895d82c50e8"><div dir="ltr" style="margin-left:0pt;" align="left">
Variable | Significado
-- | --
local_IP | IP del ESP32
gateway | Puerta de enlace
subnet | Máscara de red

</div></b><!--EndFragment-->
</body>
</html>
📌 Esto permite asignar una IP fija al ESP32.

⚙️ Función setup()
void setup() {
📌 ¿Qué es?
setup() se ejecuta una sola vez cuando el ESP32 enciende.

🔹 Inicialización del monitor serial
Serial.begin(115200);
delay(2000);
Serial.begin(115200) → Inicia comunicación serial.
delay(2000) → Espera 2 segundos.

🔹 Desconectar WiFi anterior
WiFi.disconnect();
Desconecta cualquier conexión previa.

🔹 Cambiar modo WiFi
WiFi.mode(WIFI_AP);
Pone el ESP32 en modo Access Point.
📌 Modos posibles:
WIFI_STA → Cliente
WIFI_AP → Punto de acceso
WIFI_AP_STA → Ambos

🔹 Configurar IP del AP
WiFi.softAPConfig(local_IP, gateway, subnet)
Devuelve:
true → Configuración exitosa
false → Error
Se usa operador ternario:
Serial.println(WiFi.softAPConfig(local_IP, gateway,subnet) ? "Ready" : "Failed!");
👉 Esto significa:
if (resultado)
  imprimir "Ready"
else
  imprimir "Failed!"

🔹 Crear el Access Point
boolean result = WiFi.softAP(ssid_AP, passwd_AP);
📌 Crea la red WiFi usando:
ssid_AP
passwd_AP
Devuelve true si funciona.

🔹 Verificación con if
if(result){
Si el AP se creó correctamente:
Serial.println("Ready");


🔹 Mostrar IP del ESP32
WiFi.softAPIP().toString()
softAPIP() → Obtiene la IP.
toString() → Convierte a texto.

🔹 Mostrar MAC Address
WiFi.softAPmacAddress().c_str()
Obtiene la dirección MAC.
.c_str() convierte el objeto String a formato C.

🔁 Función loop()
void loop() {
}
📌 Se ejecuta continuamente.
En este caso está vacía porque solo queremos crear el AP.

🧩 Componentes del código explicados
🔹 Variables
Son espacios en memoria para guardar datos.
Ejemplos:
char ssid_AP[]
IPAddress local_IP
boolean result

🔹 Funciones
Bloques de código reutilizables.
Ejemplos:
setup()
loop()
WiFi.softAP()
WiFi.softAPConfig()

🔹 Condicional if
Permite ejecutar código solo si se cumple una condición.
if(result){
  // ejecutar
}

🔹 Operador Ternario
Forma corta de un if-else:
(condicion) ? valor_si_true : valor_si_false;

📶 ¿Qué ocurre físicamente?
Cuando el código corre:
El ESP32 crea la red Kirby_ESP32.
Tu celular o laptop puede conectarse.
El ESP32 actúa como mini-router.
Usa IP 192.168.1.150.

🚀 Resultado Final
Cuando abres el monitor serial verás algo como:
Setting soft-AP configuration ...
Ready
Setting soft-AP ...
Ready
Soft-AP IP address = 192.168.1.150
MAC address = 24:6F:28:XX:XX:XX
Setup End

🎯 Resumen ultra simple
Se definen variables (SSID, password, IP).
setup() configura el ESP32.
Se activa modo AP.
Se crea la red WiFi.
Se imprime información en serial.
loop() queda vacío.


(5) Video de la practica

(6) Imagen para la entrada del blog o proyecto

<img width="314" height="785" alt="image" src="https://github.com/user-attachments/assets/ad0040c4-478e-4be4-b787-a73a71aac25a" />

<img width="477" height="780" alt="image" src="https://github.com/user-attachments/assets/73a73bb7-fb84-4646-9a3d-fe7d01f00a62" />

### 30.2 Access Point mode

(1) Objetivo de la practica

Configurar el ESP32 para que cree su propia red WiFi (Access Point) y permitir que otros dispositivos se conecten a ella.

(2) Material y explicacion de cada componente

ESP32

Cable USB

PC

Smartphone o portátil para conectarse al AP

(3) Esquema del circuito como se muestra mas abajo

                 WiFi creada por el ESP32
               (Red: ESP32_AP - 2.4 GHz)

          📱 Smartphone        💻 Portátil
                 │                 │
                 │                 │
                 └────── WiFi ─────┘
                         │
                  ┌────────────┐
                  │   ESP32    │
                  │  (Modo AP) │
                  └────────────┘
                         │
                         │ USB
                         ▼
                  ┌──────────────┐
                  │      PC      │
                  │ (Arduino IDE)│
                  └──────────────┘


(4) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

1️⃣ Librerías
#include <WiFi.h>
#include <WiFiClient.h>
#include <WebServer.h>

📌 ¿Para qué sirven?
WiFi.h → Control total del WiFi del ESP32.
WiFiClient.h → Permite crear clientes TCP (útil para HTTP).
WebServer.h → Permite crear servidor web.
En este código aún no se usa el servidor, pero está preparado.

🧠 Variables Globales
char ssid[] = "RouterName";
char password[] = "Password";

👉 Credenciales del router al que el ESP32 se conectará en modo estación.
char ssid_AP[] = "Router_AP";
char passwd_AP[] = "Password_AP";

👉 Credenciales del punto de acceso que el ESP32 creará.

⚙️ Función setup()
Se ejecuta una sola vez al iniciar.

🔹 Inicialización
Serial.begin(115200);

Activa comunicación serial para depuración.

📡 PARTE 1: Activar modo Access Point

🔹 Desconectar WiFi anterior
WiFi.disconnect();

Evita conflictos si ya estaba conectado.

🔹 Seleccionar modo WiFi
WiFi.mode(WIFI_AP);

⚠️ Aquí hay algo importante:
Si quieres realmente AP + STA simultáneo, deberías usar:
WiFi.mode(WIFI_AP_STA);

Con WIFI_AP solamente, estás configurando solo modo AP inicialmente.

🔹 Crear el AP
boolean result = WiFi.softAP(ssid_AP, passwd_AP);

Crea red WiFi.
Devuelve true si fue exitoso.

🔹 Verificación
if(result){

Si funciona:
WiFi.softAPIP()

Obtiene IP del AP.
WiFi.softAPmacAddress()

Obtiene MAC.

🌐 PARTE 2: Activar modo Station

🔹 Conectar al router
WiFi.begin(ssid, password);

Inicia conexión como cliente.

🔹 Esperar conexión
while (WiFi.status() != WL_CONNECTED){
   delay(500);
   Serial.print(".");
}

🔎 ¿Qué hace?
WiFi.status() verifica estado.
WL_CONNECTED significa conectado.
El while crea un bucle hasta conectarse.

🔹 Obtener IP asignada por el router
WiFi.localIP();

Esta es la IP que el router le asignó al ESP32.

🔁 Función loop()
void loop() {
}

Está vacía porque solo se configuran los modos WiFi.

📊 Diferencia entre las dos IP
Cuando corre correctamente, tendrás:

<img width="477" height="154" alt="image" src="https://github.com/user-attachments/assets/70680c9c-2187-431e-8a33-eae374960327" />

👉 El ESP32 tendrá dos IP al mismo tiempo.

🧩 Componentes del código explicados

🔹 Variables
char ssid[]
boolean result

Almacenan datos en memoria.

🔹 Funciones importantes

<img width="314" height="333" alt="image" src="https://github.com/user-attachments/assets/f3725482-0b81-4090-9711-f0d87836454c" />

🔹 Estructura while
while(condición){
   código
}

Se ejecuta repetidamente mientras la condición sea verdadera.

⚠️ Mejora recomendada
Para que realmente funcione como AP + STA simultáneo, cambia:
WiFi.mode(WIFI_AP);

Por:
WiFi.mode(WIFI_AP_STA);

🧠 Flujo completo del programa
Inicia Serial.
Configura modo AP.
Crea red WiFi.
Muestra IP del AP.
Cambia a modo estación.
Se conecta al router.
Muestra IP del router.
Finaliza setup.

🎯 ¿Para qué sirve este modo dual?
Crear portal de configuración.
Hacer repetidor WiFi.
IoT que se conecta a internet y a usuarios locales.
Puente entre red local y dispositivo.

🚀 Resultado esperado en monitor serial
Setting soft-AP ...
Ready
Soft-AP IP address = 192.168.4.1
MAC address = XX:XX:XX:XX:XX

Setting Station configuration ...
Connecting to RouterName
.....
Connected, IP address:
192.168.1.105
Setup End


(5) Video de la practica

(6) Imagen para la entrada del blog o proyecto

<img width="255" height="777" alt="image" src="https://github.com/user-attachments/assets/139748ec-98b7-46f2-a69a-30f89a44f692" />


### 30.3 AP + Station Mode

(1) Objetivo de la practica

Configurar el ESP32 en modo dual:

Conectado al router (Station)

Creando su propia red WiFi (AP)

(2) Material y explicacion de cada componente

ESP32

Router

PC

Smartphone

(3) Esquema del circuito como se muestra mas abajo

                 WiFi creada por el ESP32
               (Red: ESP32_AP - 2.4 GHz)

          📱 Smartphone        💻 Portátil
                 │                 │
                 │                 │
                 └────── WiFi ─────┘
                         │
                  ┌────────────┐
                  │   ESP32    │◀───────── WiFi (Station)
                  │ (AP + STA) │           Router
                  └────────────┘
                         │
                         │ USB
                         ▼
                  ┌──────────────┐
                  │      PC      │
                  │ (Arduino IDE)│
                  └──────────────┘


(4) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

🧠 ¿Cómo funciona todo junto?
Crea su propia red WiFi.
Se conecta a internet por el router.
Sirve una página web accesible desde:
La IP del AP (ej: 192.168.4.1)
La IP que le asigna el router (ej: 192.168.1.120)

⚠️ ERROR IMPORTANTE EN TU CÓDIGO
Antes de explicar, hay 2 problemas:
❌ 1️⃣ Falta declarar el servidor
Debes agregar arriba:
WebServer server(80);


❌ 2️⃣ Error de comentario
Tienes:
/ Función que envía un mensaje...

Debe ser:
// Función que envía un mensaje...

o
/* Función que envía un mensaje */


🔎 Explicación por partes

📡 Parte 1 – Modo WiFi
Actualmente usas:
WiFi.mode(WIFI_AP);

🔴 Para que realmente sea AP + STA simultáneo, debería ser:
WiFi.mode(WIFI_AP_STA);


🌐 Parte 2 – Conexión al Router
WiFi.begin(ssid, password);

Inicia conexión en modo estación.
Luego:
while (WiFi.status() != WL_CONNECTED)

Espera hasta conectarse.

🖥️ Parte 3 – Servidor Web

🔹 Crear rutas
server.on("/", handle_OnConnect);

Cuando alguien entre a:
http://IP_DEL_ESP32/

Se ejecuta:
handle_OnConnect();


🔹 Página no encontrada
server.onNotFound(handle_NotFound);

Si la URL no existe → error 404.

🔹 Iniciar servidor
server.begin();

Comienza a escuchar en el puerto 80.

🔁 Loop principal
void loop() {
   server.handleClient();
}

⚡ MUY IMPORTANTE
Esta línea:
server.handleClient();

Permite que el ESP32 atienda peticiones web.
Si la quitas → el servidor no funciona.

🧩 Funciones del servidor

🔹 handle_NotFound()
server.send(404,"text/plain", "No hay respuesta");

Envía:
Código HTTP 404
Tipo texto plano
Mensaje personalizado

🔹 handle_OnConnect()
server.send(200, "text/html", SendHTML("Hola a todos"));

Envía:
Código 200 (OK)
Tipo HTML
Contenido generado por SendHTML()

🏗️ Función SendHTML()
Esta función construye una página HTML completa como texto.

🔹 ¿Qué es esto?
String ptr = "<!DOCTYPE html>";

Es una variable tipo String.
Luego se va concatenando:
ptr += "<html>";
ptr += "<head>";


🔹 Parte dinámica
Esta línea es clave:
ptr += S;

El parámetro S es lo que tú envías:
SendHTML("Hola a todos")

Por eso el texto cambia dinámicamente.

🧠 Flujo completo del programa
Se inicia Serial.
Se activa modo AP.
Se conecta al router.
Se inicia servidor web.
Entra en loop infinito.
Cuando alguien abre el navegador:
Se ejecuta handle_OnConnect()
Se genera HTML
Se envía al cliente

🌍 ¿Cómo probarlo?
Cargar código.
Ver IP en monitor serial.
Conectarte:
Desde celular al AP
O desde tu red local
Abrir navegador.
Escribir la IP.
Verás:
Kirby web
Hola a todos


🧠 Conceptos importantes que estás usando

<img width="380" height="370" alt="image" src="https://github.com/user-attachments/assets/353f2d2a-28d3-491b-be98-e72060ef336a" />


(5) Video de la practica

(6) Imagen para la entrada del blog o proyecto

<img width="320" height="783" alt="image" src="https://github.com/user-attachments/assets/bd74b1c4-c6c2-49a9-a835-b2db8cc8db83" />

### 30.4 Una página web en el ESP32 

(1) Objetivo de la practica

Crear un servidor web en el ESP32 accesible desde un navegador.

(2) Material y explicación de cada componente

ESP32

Router

Navegador web

(3) Esquema del circuito como se muestra mas abajo

        🌐 Navegador Web (PC / Móvil)
              http://IP_ESP32:PUERTO
                       │
                       │  HTTP
                       ▼
                ┌────────────┐
                │   ESP32    │
                │ Servidor   │
                │   Web      │
                └────────────┘
                       │
                       │ WiFi
                       ▼
                ┌────────────┐
                │   Router   │
                └────────────┘
                       │
                       │ USB
                       ▼
                ┌──────────────┐
                │      PC      │
                │ (Arduino IDE)│
                └──────────────┘

(4) How To + Codigo explicado: uso de las variables, funciones y demas componentes del codigo

🧠 ¿Cómo funciona todo junto?
Crea su propia red WiFi.
Se conecta a internet por el router.
Sirve una página web accesible desde:
La IP del AP (ej: 192.168.4.1)
La IP que le asigna el router (ej: 192.168.1.120)

⚠️ ERROR IMPORTANTE EN TU CÓDIGO
Antes de explicar, hay 2 problemas:
❌ 1️⃣ Falta declarar el servidor
Debes agregar arriba:
WebServer server(80);


❌ 2️⃣ Error de comentario
Tienes:
/ Función que envía un mensaje...

Debe ser:
// Función que envía un mensaje...

o
/* Función que envía un mensaje */


🔎 Explicación por partes

📡 Parte 1 – Modo WiFi
Actualmente usas:
WiFi.mode(WIFI_AP);

🔴 Para que realmente sea AP + STA simultáneo, debería ser:
WiFi.mode(WIFI_AP_STA);


🌐 Parte 2 – Conexión al Router
WiFi.begin(ssid, password);

Inicia conexión en modo estación.
Luego:
while (WiFi.status() != WL_CONNECTED)

Espera hasta conectarse.

🖥️ Parte 3 – Servidor Web

🔹 Crear rutas
server.on("/", handle_OnConnect);

Cuando alguien entre a:
http://IP_DEL_ESP32/

Se ejecuta:
handle_OnConnect();


🔹 Página no encontrada
server.onNotFound(handle_NotFound);

Si la URL no existe → error 404.

🔹 Iniciar servidor
server.begin();

Comienza a escuchar en el puerto 80.

🔁 Loop principal
void loop() {
   server.handleClient();
}

⚡ MUY IMPORTANTE
Esta línea:
server.handleClient();

Permite que el ESP32 atienda peticiones web.
Si la quitas → el servidor no funciona.

🧩 Funciones del servidor

🔹 handle_NotFound()
server.send(404,"text/plain", "No hay respuesta");

Envía:
Código HTTP 404
Tipo texto plano
Mensaje personalizado

🔹 handle_OnConnect()
server.send(200, "text/html", SendHTML("Hola a todos"));

Envía:
Código 200 (OK)
Tipo HTML
Contenido generado por SendHTML()

🏗️ Función SendHTML()
Esta función construye una página HTML completa como texto.

🔹 ¿Qué es esto?
String ptr = "<!DOCTYPE html>";

Es una variable tipo String.
Luego se va concatenando:
ptr += "<html>";
ptr += "<head>";


🔹 Parte dinámica
Esta línea es clave:
ptr += S;

El parámetro S es lo que tú envías:
SendHTML("Hola a todos")

Por eso el texto cambia dinámicamente.

🧠 Flujo completo del programa
Se inicia Serial.
Se activa modo AP.
Se conecta al router.
Se inicia servidor web.
Entra en loop infinito.
Cuando alguien abre el navegador:
Se ejecuta handle_OnConnect()
Se genera HTML
Se envía al cliente

🌍 ¿Cómo probarlo?
Cargar código.
Ver IP en monitor serial.
Conectarte:
Desde celular al AP
O desde tu red local
Abrir navegador.
Escribir la IP.
Verás:
Kirby web
Hola a todos


🧠 Conceptos importantes que estás usando

<img width="441" height="375" alt="image" src="https://github.com/user-attachments/assets/70020cea-3d6c-49f5-9a02-c6debdeedc6a" />


(5) Video de la practica

(6) Imagen para la entrada del blog o proyecto

<img width="382" height="646" alt="image" src="https://github.com/user-attachments/assets/7cf084d9-2342-421a-b0c7-85074a142aa1" />
