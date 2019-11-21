Motor controllers are how our programs interface with physical actuators on the robot. To do this we use TalonSRX's and Victor SPX's.
A Talon SRX is better than the Victor SPX, but that comes with a higher weight and a higher cost. However, we are able to use Victor SPX's as slaves to a Talon. This makes it so that if we want a multi-motor system where each motor is doing the exact same thing, like in a drive train, only one of the motors needs an expensive Talon SRX to it. The rest of the motors in the system can use a Victor SPX.

Talon SRX:
The Talon SRX can be controlled over the CAN bus or PWM interface. When using the CAN bus control, this device can take inputs from limit switches and potentiometers, encoders, or similar sensors in order to perform advanced control such as limiting or PID(F) closed loop control on the device.

Setting up: 
We use Talon SRX's with the CAN bus.   
You must assign Device IDs after hooking it up to prevent common-ID Talons (more than one Talon with the same device ID). This is a common problem condition that prevents reliable communication between the primary robot controller and other CAN devices.



add to software:
assigning Device IDs to prevent common-ID Talons (more than one Talon with the same device ID). 