It's possible to make your own ICSP cable. At the moment, I am using a [Sparkfun Tiny AVR Programmer](https://www.sparkfun.com/products/11801). It has been modified with normal DIP headers so that it can be used to communicate with the Tri-ger's ICSP pins on the back.

The pins on the programmer should be
1. RST
1. MOSI
1. MISO
1. 5V
1. SCK
1. GND

plug the opposite jumper wires into the [standard ICSP port](https://www.arduino.cc/en/Tutorial/ArduinoISP) like so where MISO is indicated with the number 1 and 5V is indicated with an arrow.
* MISO - 5V
* SCK - MOSI
* RST - GND

Wrap some tape around the cable and label it. Now you're ready to flash firmware!
![diy icsp cable](diy-icsp-cable.jpg)
