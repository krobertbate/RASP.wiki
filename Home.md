# Welcome to the RASP wiki!

RASP stands for (in this case) Rob's Allegro Sensor Programmer.

## Backstory:
I have recently retired and decided to work on some robotic projects that I have been dreaming about for many years. As part of the designs, I realized that I need some angle and linear sensors. After having worked at Allegro for a number of years I wished to use the sensors that I am familiar with. With this I ran into a few roadblocks. First, my platform of choice is the Apple Macintosh and Allegro does not support the Mac with any of it's tools and secondly, the cost of the ASEK programmers is outside of what I want to pay. So, since I have intimate knowledge of how these devices communicate I decided to build my own programmer.

## Hardware:
The first version of the hardware will be based around the STM32G431 on a NUCLEO-G431KB. I have a number of small boards that I designed that are used for the boosting of voltage for the higher voltages needed and buffering the input and output. I will include the KiCad projects for all of the boards.

## Software:
The software will be separated into 2 sections. The first is a library that I will endeavor to make independent of which STM32 it is working on and the second section will be the hardware support.

The commands are arranged into three sections, programmer, port, and device.

### Programmer
The programmer commands are ones that return the version, communication characteristics, the number of ports and also force reset and run the bootloader.

### Port
The port is a grouping of hardware resources like the DAC that controls Vcc, the ADC for the analog inputs, GPIO bits and if implemented, I2C and SPI.

### Device
A device is just the collection of parameters that are used to communicate with the hardware sensor. There are commands to create, destroy and return a list of current devices on the port. Other device commands include reading and writing the hardware sensor memory and reading the interpreting the output of the hardware sensor.