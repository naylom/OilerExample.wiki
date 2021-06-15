There are several places the functionality of the the example sketch and Oiler system can be changed / tweaked as follows:

## OilerExample.ino
This example sketch uses Configuration.h to adjust how the sketch sets up TheOiler. The following defines can be altered:

#define NUM_MOTORS				1<br>
This defines how many motors are going to be added to TheOiler. In this example there are two tables FourPinMotor and RelayMotor each with NUM_MOTOR entries. There are commented out lines that also show how to add a second motor to the table. If done this value need changing accordingly.<br>

#define OILED_DEVICE_ACTIVE_PIN1		2			// pin which will go high when machine being oiled is active<br>
#define OILED_DEVICE_ACTIVE_PIN2		3			// pin which will go high when machine being oiled is active<br>
This defines the arduino pin numbers given to TheOiler for each of two motors to identify the respective sensor pin that signals when motor output (an oil drip) is detected.<br>

#define ALERT_PIN				19	                // Pin to signal if not completed oiling in multiple of oiler start target (eg elapsed time / revs / powered on time)<br>
#define ALERT_THRESHOLD				2		        // Example only - set to twice normal target<br>
These define the pin number and mulitple values given to TheOiler when configuring the Alert feature<br>

#define ELAPSED_TIME_SECS			30			// number of seconds after which pump(s) is(are) started to deliver oil
The above is used when setting TheOiler.StartMode for modes that restart the motors after a given time

#define USING_STEPPER_MOTORS						// comment out if using relays
The above is used to tell the example sketch whether to use the FourPinMotor table or RelayMotor table when adding motors to TheOiler