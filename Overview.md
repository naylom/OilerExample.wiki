Welcome to the OilerExample wiki!

The aim of the project is to produce a a sketch that uses a set of c++ objects to implement an oiling system. The intent has been to make the implementation generic an applicable to many circumstances although the first target implementation will be for a metal lathe.

Concepts
The code implements the following objects
* Timer - a simple scheduling mecahnism that allows other objects to have code run at regular intervals
* Motor - base class for two derived motors used to drive an oil pump
* FourPinStepperMotor - a class derived from Motor that adds functionality to use a four pin stepper driver and associated motor. This was tested using a ULN2003 stepper driver and 28BJY-48 stepper motor
* RelayMotor - a class derived from Motor that allow use of a relay to turn a DC motor on and off
* Oiler - the class that manages multiple motors and for each an associated input sensor that measures if the motor has produced output, which in the initial use case is drips of oil.
* TargetMachine - this class represents the machine to be oiled and is optional. If used it provides the Oiler class with the following information on the Target machine. If enabled it can report the amount of work done by the Target Machine. In the initial use case this will be revolutions of the lathe spindle, this can be used to start the oiler after so many revolutions. The other input is an indication that the lathe is powered on which also can be used by the Oiler to determine when oil should be delivered.

Microcontroller environment
This was developed for and tested on an arduino Uno.

Source code
The source code comprises of an example sketch - OilerExample.ino and Configuration.h plus the .h and cpp files to implement the classes above. The sketch demonstrates how to use the Oiler API and also provides a simple menu and stats display. 

The menu / stats display is coded to use cursor positioning rather than simply a scrolled set of messages. As such the basic arduino serial monitor is not adequate. This was tested by using the free PuTTY termainal emulator.
