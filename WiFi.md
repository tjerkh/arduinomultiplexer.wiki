# Hardware
[[/images/ESP8266.png]]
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
