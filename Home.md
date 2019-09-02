# Welcome to the Arduino-2560-In-Circuit-Tester-USB-Interface wiki!

This is the documentation for the ICT USB Interface and the Windows Application that is used to communicate with it.

## Primary Goal
The primary goal here is to move as much of the test code off Arduino as possible.  The idea being is it's a lot easier to create a new script and run it from the client app then it is to create a new driver and upload it to Arduino.  Anything that requires a lot of speed and cannot realistically be done from the Client App should be made as generic as possible so that other test scripts can use it if possible.

Another benefit to this approach is a lot of the details can be abstracted out making the scripts easier for novice programmers to write scripts and it makes the scripts more platform (6502 vs Z80, etc..) agnostic.  

## Getting it to Compile

You'll need to download Paul Swan's Repository here:
https://github.com/prswan/arduino-mega-ict

You can then download the IctUsbInterface.ino file.

In the Arduino IDE you'll need to add libraries:

* \libraries\InCircuitTester
* \libraries\C6502CCpu
* \libraries\DFR_Key
* \libraries\crc32
* \libraries\MemoryFree
* \libraries\CZ80Cpu
* \libraries\CAY38910
* \libraries\C6809ECpu

Video on getting it to compile:

https://www.youtube.com/watch?v=0vYs_Ps9toM

## More Information

Currently Supported Commands can be found here: [[Available Commands|In-Circuit-Tester-USB-Interface-Commands]]


For information on the Arcade PCB Debugger (Windows Software) see here:
[[Arcade PCB Debugger|Arcade PCB Debugger]]

Check out the [[Hardware Page | Hardware Setup]] to make sure you have your hardware setup correctly before starting.