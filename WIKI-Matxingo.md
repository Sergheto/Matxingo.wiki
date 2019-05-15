Welcome to the Matxingo wiki!
Welcome to Matxingo 

-Componentes utilizados:

* Arduino mega
* Modulo GPS (NEO6MV2)
* Modulo tarjeta SD
* Modulo GSM/GPRS (A7)
* Pantalla Lcd (16x4)
* I2C
* LED
* 2xLM35
* Altavoz
* Microfono

-Librerias utilizadas
* #include <TinyGPS.h>
* #include <SoftwareSerial.h>
* #include <TinyGPS.h> // LIBRERIA DEL GPS
* #include <SD.h> // LIBRERIA SD
* #include <stdlib.h>// INCLUDES PARA EL MODULO A7
* #include<stdio.h> 
* #include<string.h>
* #include <LiquidCrystal_I2C.h> // Libreria LCD_I2C

-Conexiones:

Pins Totales utilizados en el Arduino MEGA

* Modulo GPS
-PIN 10 TX
-PIN 11 RX
-VCC 5V del Arduino
-GND del Arduino

* Modulo Tarjeta SD
-Pin 53 CS
-Pin 52 SCK
-Pin 51 SCK
-Pin 50 MISO
-VCC 5V del Arduino
-GND del Arduino

* Modulo GSM/GPRS
-Pin 12 TX
-Pin 13 RX
-VCC 5V del Arduino
-GND del Arduino

* LED
-Pin 2 pata positiva
-GND pata negativa

* Modulo i2c
-Pin 20 SDA
-PIN 21 SCL
-VCC 5V Arduino 
-GND del Arduino

* LCD
-Conectado al i2c

* 2 X LM35
-VCC 5V del arduino
-GND del arduino 
-VOUT0 al pin A0
-VOUT1 al pin A1




-Esquema Conexiones

El arduino mega estara alimentado por 9v y sera el encargado de suministrar 5v al resto de componentes
![](https://github.com/Sergheto/Matxingo/blob/master/SERGEI%20GITHUB%20MATXINGO.png?raw=true)


