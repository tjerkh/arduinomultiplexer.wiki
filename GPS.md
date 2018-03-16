To get GPS information I used a CRIUS NEO-6 V3.0 GPS NEO-6 Module.  
[[/images/GPS.png]] 
![](https://github.com/tjerkh/arduinomultiplexer/blob/master![](/images/GPS.png))  
## Hardware
The CRIUS NEO Serial is 3Volts and the Arduino Mega is Serial is 5Volts it seems possible to connect the CRIUS NEO directly to the Arduino Mega. The 3Volts seems to be enough for the Arduino. Be aware though when sending data from the Arduino to the CRIUS NEO this might damage the CRIUS NEO. Using a voltage level adapter is recommended.  

|ESP8266|Arduino Mega|pin|
| ----------- | ----------- | ----------- |
|+5V|+5V||
|TXD|RXD||
|RXD|TXD||
|GND|GND||  
 
## Software
De standaard Baudrate van de CRIUS NEO staat ingesteld op 9600 baud.

Onderstaand een voorbeeld hoe de gps data in de Serial Monitor te tonen:  
```c_cpp
#define debug Serial    // use Serial for debug    
#define gps   Serial2   // use Serial2 to talk to gps   
  
void setup() {    
    // put your setup code here, to run once:    
    debug.begin(9600);    
    gps.begin(9600);    
}    
  
void loop() {    
   // put your main code here, to run repeatedly:    
    
  if (gps.available())    
  {    
    debug.write(gps.read());  
  }  
}  
```