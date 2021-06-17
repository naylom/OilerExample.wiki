## Wiring guidance
TheOiler uses the arduino Uno as its platform. It connects to motors to drive pumps, detects output from those pumps via signals from an external sensor such as a Photo Interrupter, it can generate an Alert signal if oiling is taking too long and can receive signals from the machine being oiled to indicate it has power and also if it is performing work. The following outlines which arduino Pins are available for such connectivity
### Motors
The system currently supports either 4 pin stepper driver/motors or a 1 pin relay.<br>
Use digital pins for the output signals from the arduino to motor(s).<br>
### External sensors monitoring motors
Use any unused digital pins for the inputs from a Photo Interrupter style device.<br>
### Inputs from the machine being oiled
Use free digital pins for the two optional inputs from the machine being oiled.<br>
### Alert signal
Use any unused digital pin
## Software Configuration
There are several places the functionality of the the example sketch and Oiler system can be changed / tweaked as follows:

## OilerExample.ino
This example sketch uses Configuration.h to adjust how the sketch sets up TheOiler. The following defines can be altered:

#define NUM_MOTORS				1<br>
This defines how many motors are going to be added to TheOiler. In this example there are two tables FourPinMotor and RelayMotor each with NUM_MOTOR entries. There are commented out lines that also show how to add a second motor to the table. If done this value need changing accordingly.<br>

#define **OILED_DEVICE_ACTIVE_PIN1**		2			// pin which will go high when machine being oiled is active<br>
#define **OILED_DEVICE_ACTIVE_PIN2**		3			// pin which will go high when machine being oiled is active<br>
This defines the arduino pin numbers given to TheOiler for each of two motors to identify the respective sensor pin that signals when motor output (an oil drip) is detected.<br>

#define **ALERT_PIN**				19	                // Pin to signal if not completed oiling in multiple of oiler start target (eg elapsed time / revs / powered on time)<br>
#define **ALERT_THRESHOLD**				2		        // Example only - set to twice normal target<br>
These define the pin number and mulitple values given to TheOiler when configuring the Alert feature<br>

#define **ELAPSED_TIME_SECS**			30			// number of seconds after which pump(s) is(are) started to deliver oil
The above is used when setting TheOiler.StartMode for modes that restart the motors after a given time

#define **USING_STEPPER_MOTORS**						// comment out if using relays
The above is used to tell the example sketch whether to use the FourPinMotor table or RelayMotor table when adding motors to TheOiler

#define		**MACHINE_ACTIVE_PIN**			12<br>
Pin used to indicate machine is turned on, needs to be a pin that can be monitored by Pin Change Interrupts, set to NOT_A_PIN if this feature is not implemented<br>
#define		**MACHINE_ACTIVE_TIME_TARGET**	30<br>
Number of seconds of active time after which machine is ready to be oiled<br>
#define		**MACHINE_WORK_PIN**			13<br>
Pin on which pulse is sent when a unit of work is completed, needs to be a pin that can be monitored by Pin Change Interrupts, set to NOT_A_PIN if not implemented<br>
#define		**WORK_UNITS_TARGET**			3<br>
Number of signals that indicates machine is ready (eg how many revolutions of spindle)<br>


## TargetMachine.h
TheMachine represents the target machine being oiled. It is optional and does not need to be used. When in use it captures signals on two pins configured in TargetMachine.h. One pin is used to determine work done (in a lathe example this is used to indicate complete spindle revolutions using the ouput from a rotary encoder), the other pin is used to determine time the TargetMachine is powered on. The second is a less sophisticated version of the first and it is not necessary to implement both.

#define		**MACHINE_ACTIVE_PIN_MODE**		INPUT_PULLUP<br>
Change to INPUT if internal Arduino pullups not needed<br>
#define		**MACHINE_ACTIVE_PIN_SIGNAL**	CHANGE<br>
Callback invoked if signal CHANGES from HIGH to LOW or LOW to HIGH
#define		**MACHINE_ACTIVE_STATE**		HIGH<br>
Signal goes HIGH when active, change to LOW if that is how target machine works<br>
#define		**MACHINE_WORK_PIN_MODE**		INPUT_PULLUP<br>
Change to INPUT if internal Arduino pullups not needed<br>
#define		**MACHINE_WORK_PIN_SIGNAL**		FALLING<br>
Signal FALLS when unit completed, change to RISING if that is how target machine works<br>

## Oiler.h
The Oiler controls motors and optionally an alert pin. It also reads a sensor per motor to detect work done.<br>
#define		**MOTOR_WORK_SIGNAL_MODE**	FALLING<br>
Change in signal when motor output (eg oil seen) is signalled<br>
#define		**MOTOR_WORK_SIGNAL_PINMODE**	INPUT_PULLUP<br>
Change to INPUT if arduino internal inputs not required on sensor indicating motor has completed work (e.g. dripped oil)<br>
#define		**ALERT_PIN_ERROR_STATE**		HIGH<br>
Set to LOW or HIGH as required, this is the value the Alert output pin is set to when Alert is active<br>
#define		**TIME_BETWEEN_OILING**			30<br>
The default value used if not set by user - In seconds<br>
#define		**NUM_MOTOR_WORK_EVENTS**		3<br>
The default number of motor outputs (oil drips) after which motor is paused<br>
#define		**DEBOUNCE_THRESHOLD**			150UL<br>
Value in milliseconds, increase if drip sensor is registering too many drips per single drip<br>