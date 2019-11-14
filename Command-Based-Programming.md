The method of writing the robot program we use is called Command Based Programming.  Command based programming is a design pattern that helps us organize our robot programs.  Command based programming is when we create commands that tell the robot what to do and control it by sequencing those commands. By creating subsystems for the parts of the robot and commands that tell they subsystems what to do, we can control the robot using a complex series of those actions.

We can break the components of command based programming down into two main parts:

**Commands** - You can think of these as actions that the subsystems do.  They perform tasks based on the capabilities that are defined in the subsystem (Moving the motors, reading sensor data).  Commands can be ran in response to user input (button press) or be scheduled (autonomous).


**Subsystems** - Define the capabilities of each part of the robot.  Each subsystem refers to a section of the physical robot with a specific function (Drive train, Elevator, Shooter). These subsystems are how we interact with the robot.


### Examples

**Subsystem** - Drive train

This subsystem class would contain anything that pertains to that section of the robot: motor controllers that control the drive motors, encoders on the drive motors, gyro.

The drive train subsystem would have some methods that control the components of the subsystem.  This includes things like running motors and getting data from sensors.


* Drive train
  ```
  - arcadeDrive()
  - getEncoderValues()
  - getGyroAngle()
  ```

**Command** - Controller Drive

This command's purpose would be to move the robot based on input from the xbox controller.  It would be a default command which means it would always be running, not triggered by a button or scheduled in a group.

In the execute() method of the command we would: 
- get the input values of the xbox controller
- pass those values into our `arcadeDrive()` method to actually move the robot