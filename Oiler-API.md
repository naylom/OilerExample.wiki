enum eStartMode { ON_TIME = 0, ON_POWERED_TIME, ON_TARGET_ACTIVITY, NONE };
enum eStatus { OILING = 0, OFF, IDLE};						// IDLE => waiting for start event

### OilerClass ( TargetMachineClass* pMachine = NULL );
> This is the call to create an Oiler object; this is automatically done for the user and should not be called. An object called TheOiler can be used
> in the same manner an Arduino coder might use Serial

### TheOiler.On ()
> This start all motors added to the Oiler (see later). There is no return value.

### TheOiler.Off ();					
> This stops all motors added to the Oiler (see later). There is no return value.

### TheOiler.AddMotor ( uint8_t uiPin, uint8_t uiWorkPin, uint8_t uiWorkTarget = NUM_MOTOR_WORK_EVENTS); 
> This adds information about a one pin relay motor to the Oiler.
> uiPin1 indicates the pins connected to the four pin stepper driver. Should be a digital pin number
> uiWorkPin is the pin on which an input signal is seen when the motor has caused output (eg a drip of oil) to be seen. Should be a digital pin number.
> uiWorkTarget is the number of outputs (e.g. drips of oil) after which the motor is stopped. If this is not provided a default of NUM_MOTOR_WORK_EVENTS  is used.
> This function returns true or false depending if the motor was added successfully.

### TheOiler.AddMotor ( uint8_t uiPin1, uint8_t uiPin2, uint8_t uiPin3, uint8_t uiPin4, uint32_t ulSpeed, uint8_t uiWorkPin, uint8_t uiWorkTarget = NUM_MOTOR_WORK_EVENTS );
> This adds information about a Four Pin Stepper motor to the Oiler. 
> Pin1 to Pin4 indicate the pins connected to the four pin stepper driver. Should be digital pin numbers
> ulSpeed allows the user to moderate the speed of signals sent to the stepper driver. 800 has been found to be a good top value. 
> uiWorkPin is the pin on which an input signal is seen when the motor has caused output (eg a drip of oil) to be seen. Should be a digital pin number.
> uiWorkTarget is the number of outputs (e.g. drips of oil) after which the motor is stopped. If this is not provided a default of NUM_MOTOR_WORK_EVENTS  is used.
> This function returns true or false depending if the motor was added successfully.

### TheOiler.SetMotorsForward ( void );
> Sets direction of all motors. Forwards and Backwards are relative to the users position to the motor. It will be necessary to see which direction this moves the motor in and change code using SetMotorsBackwards() (see later) if required.There is no return value.

### TheOiler.SetMotorsForward ( uint8_t uiMotorIndex );			
> Set the direction of a single specified motor using a index (starting at 0 ) to specify which motor. Motors are numbered in the order they are added. There is no return value.

### TheOiler.SetMotorsBackward ( void );
> Sets direction of all motors. Forwards and Backwards are relative to the users position to the motor. It will be necessary to see which direction this moves the motor in and change code using SetMotorsForwards() (see above) if required.There is no return value.

### TheOiler.SetMotorsBackward ( uint8_t uiMotorIndex );
> Set the direction of a single specified motor using a index (starting at 0 ) to specify which motor. Motors are numbered in the order they are added. There is no return value.

### TheOiler.MotorWork ( uint8_t uiMotorIndex );					
> This used internally by the Timer interrupt handler to capture a signal from a motor sensor when output (oil) is seen. DO NOT USE.

### TheOiler.SetStartMode ( eStartMode Mode, uint32_t uiModeTarget );
> This sets the mode of operation for the Oiler. It determines what is used to restart the motors and resume output (eg drips of oil).
> Mode this must be one of ON_TIME, ON_POWERED_TIME or ON_TARGET_ACTIVITY:
* ON_TIME simply restarts the pumps after uiModeTarget seconds have elapsed.
* ON_POWERED_TIME is only valid if  the Oiler has had a TargetMachine added (see later) and the TargetMachine is wired to indicate when the TargetMachine has power.
* ON_TARGET_ACTIVITY is only valid if  the Oiler has had a TargetMachine added (see later) and the TargetMachine is wired to indicate it has completed units of work (e.g. has completed a spindle revolution).
> uiModeTarget is the number of seconds (for ON_TIME or ON_POWERED_TIME) or units of work for ON_TARGET_ACTIVITY.
> This function returns true or false depending if the requested mode can be enabled.

### TheOiler.SetAlert ( uint8_t uiAlertPin, uint32_t uiAlertMultiple );
> This function optionally allow configuration of an alert if the oiler is not completing its work in a specified threshold.
> uiAlertPin - pin number that will be signalled when alert is raised
> uiAlertMultiple - alerts are raised if a multiple of the StartMode ModeTarget is reached. If set to say, two, then in ON_TIME mode the alert is raised if one or more of the added motors has not output its work (eg oil drips) in 2x the number of seconds provided in the SetStartMode call. In ON_POWERED_TIME, the alert is raised if one or more of the motos is has not output its work (eg oil drips) in 2x the number of powered on seconds provided in the SetStartMode call. In ON_TARGET_ACTIVITY mode the alert is raised if one or more of the motos is has not output its work (eg oil drips) in 2x the number of Target units of work (eg spindle revolutions) provided in the SetStartMode call.
> This function returns true or false depending if the requested alert can be enabled.

### TheOiler.GetStartMode ( void );
> This function returns the current operating mode of the Oiler. It can be one of ON_TIME, ON_POWERED_TIME, ON_TARGET_ACTIVITY or NONE

### TheOiler.GetStatus ( void );
> This function returns the current state of the motors. It can be one of OILING, OFF or IDLE. OILING implies at least one motor is moving, OFF means the Oiler is turned off. IDLE means the Oiler is waiting for a threshold to be breached in order to restart the motors.

### TheOiler.CheckElapsedTime ( void );
> This used internally by the Timer interrupt handler to capture a signal from a motor sensor when output (oil) is seen. DO NOT USE.

### TheOiler.CheckTargetReady ( void );
> This used internally by the Timer interrupt handler to capture a signal from a motor sensor when output (oil) is seen. DO NOT USE.

### TheOiler.AddMachine ( TargetMachineClass* pMachine );
> If the installation is able to provide feedback from the TargetMachine being oiled then the user should first configure TheMachine object (see TargetMachine API page) and then use this call to pass TheMachine object to TheOiler for future use. This is optional but adds capability to system.
> There is no return value from this function.

### TheOiler.GetMotorWorkCount ( uint8_t uiMotorNum );
> This function returns the number of work units (oil drips) seen from specified motor. MotorNum starts a zero for the first motor added. When the motor is restarted the count is reset.

### TheOiler.GetMotorState ( uint8_t uiMotorNum );
This function returns the state of specified motor. It can be one of STOPPED or RUNNING. MotorNum starts a zero for the first motor added.

### TheOiler.GetTimeOilerIdle ( void );
> This returns the number of seconds the Oiler has been idle (all motors off).

### TheOiler.GetTimeSinceMotorStarted ( uint8_t uiMotorIndex );
> This function returns the time in seconds since a specified motor started. MotorIndex starts a zero for the first motor added.

### TheOiler.AllMotorsStopped ( void );
> This function returns true if no motors active else false