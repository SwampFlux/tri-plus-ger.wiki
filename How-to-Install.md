Welcome to the tri-ger-plus wiki!

This is where I will explain how to install the Tri+ger firmware on your module and, if you so choose, how to put the original factory firmware back.

At the moment, I am using a [Sparkfun Tiny AVR Programmer](https://www.sparkfun.com/products/11801). It has been modified with normal DIP headers so that it can be used to communicate with the Tri-ger's ICSP pins on the back.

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

Next, run ./write-firmware.sh (you may need to give the file executable permission via `chmod 744`)