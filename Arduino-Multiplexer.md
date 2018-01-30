# Shopping List

| |Price|
| ------------- | ------------- |
|[ESP8266 Serial Wi-Fi Wireless Transceiver Module + Adapter Module for Arduino](http://www.dx.com/p/esp8266-serial-wi-fi-wireless-transceiver-module-adapter-module-for-arduino-blue-black-424780#.WIT1cLHMygQ)|€5|
|[CP2102 USB to TTL Serial Adapter Module for Lilypad / Arduino Pro Mini](http://www.dx.com/p/cp2102-usb-to-ttl-serial-adapter-module-for-lilypad-arduino-pro-mini-443779#.WIT2abHMygQ)|€3|
|[CRIUS NEO-6 V3.0 GPS NEO-6 Module](http://www.dx.com/p/crius-neo-6-v3-0-gps-neo-6-module-for-apm-mwc-pirot-rabbit-flight-controller-266784#.WIT3HbHMygQ)|€18,69|
|[LM2596S Step Down Module Buck Converter Power Module DC-DC Voltage Regulator](https://www.ebay.nl)|€1,24|
|Adruino Mega|€15|
|[5Pcs RS232 To TTL MAX3232 Converter Adaptor Module Serial Port Mini Board](https://www.ebay.nl)|€1|
|[10pcs Mini 8 Pin DIN Jack Circular PCB Mount Female Connector](https://www.ebay.nl)|€2,83|
# Voeding
![](https://github.com/tjerkh/arduinomultiplexer/blob/master/images/LM2596S.png)
Voor de voeding heb ik een simpele regelbare voeding op eBay gekocht.
* Input: DC 3V to 40V (input voltage must be higher than the output voltage to 1.5v above can not boost)
* Output: DC 1.25V to 35V voltage continuously adjustable, high-efficiency maximum output current of 3A.
Deze heb ik afgesteld op 9Volt en aangesloten op de Vin van de Arduino.
> VIN (sometimes labelled "9V"). The input voltage to the Arduino board when it's using an external power source (as opposed to 5 volts from the USB connection or other regulated power source). You can supply voltage through this pin, or, if supplying voltage via the power jack, access it through this pin. Note that different boards accept different input voltages ranges, please see the documentation for your board.
# WiFi
## Hardware
![](https://github.com/tjerkh/arduinomultiplexer/blob/master/images/ESP8266.png)
For the WiFi I used an ESP8266 module. This module operates on 3Volts. The 3Volt power supply from the Arduino can’t provide enough power to power the ESP8266 module. Fortunately this module came with an Adapter Module which made it possible to connect to the 5Volts power supply of the Arduino.
### Connecties met de Adapter ModuleSoftware
|ESP8266|Arduino Mega|pin|
| ------------ | ------------ | ------------ |
|+5V|+5V||
|TXD|RXD||
|RXD|TXD||
|GND|GND||  

![](https://github.com/tjerkh/arduinomultiplexer/blob/master/images/ESP8266_print.png)
## Software
De ESP8266 is met behulp van AT commandos te configureren, echter kwam ik ook de esp-link software (https://github.com/jeelabs/esp-link) tegen wat direct zou moeten doen wat ik wil.  
`esptool.py --port /dev/ttyUSB0 read_flash 0x00000 0xFFFF backup-0x00000.bin   `
`esptool.py --port /dev/ttyUSB0 read_flash 0x10000 0x3FFFF backup-0x10000.bin`
#### 32Mbit / 4Mbyte module
On Linux using esptool.py this turns into the following for a 32mbit=4MByte flash chip, such as an esp-12 module typically has:  
`curl -L https://github.com/jeelabs/esp-link/releases/download/v2.2.3/esp-link-v2.2.3.tgz | tar xzf -  `  
`cd esp-link-v2.2.3  `
`esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash -fs 32m -ff 80m 0x00000 boot_v1.5.bin 0x1000 user1.bin 0x3FE000 blank.bin`  
I use a high baud rate as shown above because I'm impatient, but that's not required.
#### 4Mbit / 512Kbyte module
`curl -L https://github.com/jeelabs/esp-link/releases/download/v2.2.3/esp-link-v2.2.3.tgz | tar xzf -  `
`cd esp-link-v2.2.3  `
`esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash -fs 4m -ff 40m 0x00000 boot_v1.5.bin 0x1000 user1.bin 0x7E000 blank.bin`  
The `-fs 4m -ff40m` options say 4Mbits and 40Mhz as opposed to 32Mbits at 80Mhz for the 4MByte flash modules. Note the different address for blank.bin (the SDK stores its wifi settings near the end of flash, so it changes with flash size).

> UART-WiFi transparent bridge esp-link proper flashing to ESP-01
> Recently I've got in my hands ESP8266-based ESP-01 boards which is now most unstable but most interesting boards seen so far.

> Task - to have transparent user-configurable bridge between telnet on WiFi and serial port.

> Search led first to ESP8266-transparent-bridge that is a nice piece of software, but it is configurable only from telnet - that makes it not really convenient to give out the bridge to end users.

> Next iteration of search led to esp-link - way more sophisticated bridge. But I failed with flashing - either locks or watchdog restarts.

> Simple step of actions (assuming you have ESP-01 with 4Mb flash chip)

> 1. Get NodeMCU flasher for Windows (yep, that's it, I failed doing the same with esptool on Mac - all I get are the watchdog reboots)

> 2. Set parameters to
> Baudrate: 230400
> Flash size: 4MByte
> Flash speed: 40MHz
> SPI Mode: DIO

> 3. Flash INTERNAL://NODEMCU firmware

> 4. Reboot ESP-01, check that ESP_xxxxx hotspot is here

> 5. Get esp-link firmware

> 6. Get esptool and install it (doesn't matter if it is run on Windows, Mac or Linux)

> 6. Flash esp-link firmware with

> esptool.py --port /dev/cu.SLAB_USBtoUART --baud 230400 write_flash -fs 32m -ff 40m --flash_mode dio    0x00000 boot_v1.5.bin 0x1000 user1.bin 0x3FE000 blank.bin

> Finally after that sequence of actions it works. I suspect that important things absent in original esp-link instruction is to have NodeMCU flashed first and in -ff and --flash_mode parameters of esptool.py

> The ESP can not act as gateway, since it does not have support for IP routing or masquerading. And a station that connects to an ESP may have more than one network interface, so the ESP may overwrite a previously set default route.

> @Beagle: according to the documentation you can prevent the ESP from announcing a route with
> CODE: SELECT ALL
> uint8 mode = 0;
> wifi_softap_set_dhcps_offer_option(OFFER_ROUTER, &mode); 

> See "2C-ESP8266__SDK__Programming Guide__EN_v1.2.0.pdf" pg. 61 - See more at: http://www.esp8266.com/viewtopic.php?f=6&t=1798#sthash.mB70BgMj.dpuf

> In user_interface.h there is wifi_softap_set_dhcps_offer_option(), which, as far as I can tell, controls whether to send routing-information to clients or not. wifi_softap_set_dhcps_offer_option(OFFER_ROUTER, 0) should disable sending that.
> I have not tried this, but after calling WiFi.begin() calling wifi_softap_set_dhcps_offer_option() might work.

> https://www.youtube.com/watch?v=lnP1NPB4zAE

> esptool.py --port /dev/cu.SLAB_USBtoUART --baud 460800 write_flash -fs 4m -ff 40m 0x00000 boot_v1.5.bin 0x1000 user1.bin 0x7C000 esp_init_data_default.bin 0x7E000 blank.bin


# GPS  
To get GPS information I used a CRIUS NEO-6 V3.0 GPS NEO-6 Module.  
![](https://github.com/tjerkh/arduinomultiplexer/blob/master/images/GPS.png)  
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
`#define gps   Serial2   // use Serial2 to talk to gps  `  
  
 void setup() {  `  
    `// put your setup code here, to run once:  `  
    `debug.begin(9600);  `  
    `gps.begin(9600);  `  
  `}  `  
  
`void loop() {  `  
  `// put your main code here, to run repeatedly:  `  
    
  `if (gps.available())  `  
  `{  `  
    `debug.write(gps.read());  `
  `}  `
`}  
```

AIS
Ik heb een Nasa AIS ontvanger (puur als gadget). Hier zit een RS232 aansluiting op, daarom heb ik er een RS232 To TTL MAX3232 Converter tussen gezet.









Marifoon
Om de marifoon van GPS informatie te voorzien wordt deze ook aangesloten d.m.v een RS232 To TTL MAX3232 Converter
Pin 4 Yellow NMEA IN(+) (from GPS)
Pin 5 Green NMEA IN(-) (from GPS)





als er nu 9,5 kts TWS is, en een TWA van 65 graden,
zit je tussen de 8 en 10 kts TWS, en wel op 1,5 boven de ondergrens van 8 en 0,5 onder de bovengrens van 10 kts. Dus op 75% van het verschil in snelheid tussen 8 en 10 kts.
Voor de TWA geldt iets soortgelijks: boven de 60, onder de 75, en wel op 33% van het verschil tussen die twee.

Neem dus 6,19 plus 0,75 maal (6,81-6,19) = 6,66 voor 60 TWA
Idem voor 10 kts: 6,47 plus 0,75 maal (6,98-6,47) = 6,85 voor 75 TWA.

Dan voor de TWA van 65 nog 0,33 maal met verschil van de 2 berekende waarden weer optellen bij de 6,66:
Target speed wordt dat 6,66 plus 0,33 maal (6,85-6,66) = 6,72 KTS, bij 65 TWA en 9,5 kts TWS.

zoiets...
Het kan vast ook andersom: eerst voor de TWA en dan voor de TWS.