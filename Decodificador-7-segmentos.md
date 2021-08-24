# Welcome to the Practica-1 wiki!
## Objetivos
**El objetivo de esta práctica es realizar un decodificador con un display de 7 segmentos y un pic18f45k50.**
**Esto se realizará con ayuda de MPLABX con el que programaremos en lenguaje de ensamblador el funcionamiento del microcontrolador.**

## Desarrollo
Para realizar esta práctica se tomarán como entradas un bus conformado por el puerto B y como salida el puerto D, de esta manera se tomarán los bits más significativos y los menos significativos como números independientes los cuales se sumarán y porsteriormente se mostrará su resultado correspondiente en Hexadecimal gracias a la utilización de un decoder.

Por lo tanto, el código cuenta con 4 partes importantes:

-Configuración de bits

-Declaraciones

-Loop principal

-Decoder

Al final resultado de la suma de los dos numeros manipulados por el registro B se muestra como caracter correspondiente al valor hexadecimal del resultado, debido a nuestra configuración del decoder cuando la suma exceda 0x0F mostrará encendidos todos los leds del display.

## Videos

De esta manera, el proyecto se realizará con Mplabx y se simulará con ayuda de Proteus.

Link para ver simulación: [Video simulación con Pic18 simulator](https://youtu.be/V8bdC2D3HnU)

Link para ver simulación: [Video simulación de circuito con Proteus](https://youtu.be/5VSFCxvpe50)

## Preguntas y Resultados

1) Debido a la situación de los pines tomé la desición de usar el registro completo para cada numero ya que no se contaba con metodos para tomar los valores de manera asincrona desde los mismos 4 bits por lo que se tuvieron dos numeros formados por 4 bits, entonces se tenian dos numeros de 4 bits en un mismo registro.
Con ayuda de dos mascaras se tomaron los bits más relevantes y lo mismo para los menos relevantes, para posteriormente sumarse en WREG y guardarse en la variable TEMP.

2) Entre los princippales problemas se tuvo que cambiar el concepto de los push botons debido a que se tomarian como pulso, y nosotros requerimos de un valor constante que perdura a traves del tiempo para poder mostrar como resultado, siendo sustituido por interruptores o switches.
Además, de tener problemas con el decocer haciendo una gran cantidad de pruebas para poder diseñar cada caracter.