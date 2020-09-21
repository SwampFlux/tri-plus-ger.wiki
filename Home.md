Thanks for your interest in Tri+ger. A reminder: this guide is a wiki. If you find mistakes, please try to find a solution and update the wiki for the next person. Thanks in advance.

## Getting started
To reprogram that brain, you first need to go grab an [ICSP Programmer](https://www.ebay.com/sch/i.html?_nkw=isp%20programmer). There are many flavors and many should all work fine as long as they have a 6-pin AVR ICSP connector and include ATMega328 in their list of compatible Atmel chips.

![USBTiny Programmer & ICSP connector](icsp.png)

Once you've got a programmer in hand, you can move on to the next step. If you have no interest in customizing options, you can also just [flash the .hex Files](Flashing-hex-Files).  

If at any point you feel like Tri+ger is not for you, you can [restore the factory firmware](Flashing-hex-Files#Restoring-Factory-Firmware).

## For advanced users & developers
Tri+ger has tweakable preferences. If you want access to these options or you are interested in developing the firmware further, an ICSP programmer with a power jumper is recommended. Leave the jumper connected to only the center pin so that **no power is transfered over USB**. Now you can [upload customized Tri+ger firmware from your text editor](Building-From-Source).
![Tri+ger loaded into Microsoft Visual Studio Code](development-environment.png)
