# Synapsis modules

Synapsis module is a remote unit for comunication with server.
It have a set of sensors to measure and transmit some input signals, such as, temperature, umidity, wind force, distance, light intensity, electrical consumption and voltage, face and movments detection.
Some modules are capable of drive servo and stepper motors and work with leds, and lasers.

All modules are composed by a main board,a secondary board that change according to specific use and a power system.

## Synapsis main board (SMB)
###Specifications
* Dimension: ...
* Power supply: 5V 2000 mAH
* Power: 3.7V Li-Ion battery
* WiFi: 802.11 b/g/n

### Features
* Self voltage and current monitor.
* Deploy all services for I/O

### Components
* MCP73831 - Li-Ion battery charger controller
  * Voltage op: from 3.75 to 6 V, 7V max
  * Output Voltage: min 4.168V - typ 4.2V - max 4.232V
  * Temperature range: -40 + 125 °C
* AP1117 - Adjustable linear voltage reguator
  * VIn: from 0.3V to 18V
  * VOut: 5V 1A max
  * VRef: 1.25V
  * Dropout: 1.4V max
* ESP8266 - WiFi Board
* Atmel AtMega328P-AU - Microcontroller
Rendering   Scheme   Gerber




 