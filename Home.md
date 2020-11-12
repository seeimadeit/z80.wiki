# Welcome to the z80 wiki!


## Initial project contains

z80 uController

8K ROM - AT28C64B

32K RAM - AS6C62256

GAL - RAM/ROM SELECT - ATF16V8CZ

OR GATE - SN74LS32N

ARDUINO MEGA

# Current status

ARDUINO provides a clock source. also hardware device that copies data entered into the arduino monitor to the z80. it will also display data sent from the z80 to the arduino monitor.

ROM - contains just enough code to receive and send data to/from the arduino. it's using mode 2 interrupts.

OR GATE - used to OR the z80 interrupt pin

GAL - determines which chip to select - either the rom or ram. its not configured to use all the ROM, this code will change

I do not have a schematic diagram or circuit board design yet. everything is plugged into a breadboard. when I'm comfortable I have the basics in place I'll create the documentation for it.


![](https://github.com/seeimadeit/z80/blob/main/initial/pictures/initialdesign.jpg)
