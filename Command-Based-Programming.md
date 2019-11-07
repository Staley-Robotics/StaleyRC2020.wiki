The method of writing the robot program we use is called Command Based Programming.  Command based programming is a design pattern that helps us organize our robot programs.
# ----What do you mean by Command based programming? Give a more in-depth general overview. Something like "Command based programming is when we do ____ in order to do ____". Essentially explain design pattern.

We can break the components of command based programming down into two main parts:

**Commands** - You can think of these as actions that the subsystems do.  They perform tasks based on the capabilities that are defined in the subsystem.  Commands can be ran in response to user input (button press) or be scheduled (autonomous).
# ---- What do you mean by capabilities defined in subsystem.

**Subsystems** - Define the capabilities of each part of the robot.  Each subsystem refers to a section of the robot with a specific function. EX: Drive train, Elevator, Shooter
# ----Say that subsystems are how we interact with physical portions of robot.

### Examplesss

**Subsystem** - Drive train

This subsystem class would contain anything that pertains to that section of the robot: motor controllers that control the drive motors, encoders on the drive motors, gyro.

**The drive train would have some methods that do things with the components of the subsystem.**
# ----We do not understand bolded sentence. Define it. Give examples. Elaborate. Clarify. Describe.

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

### Conclusion

By creating subsystems for the parts of the robot and commands that tell they subsystems what to do, we can control the robot using a complex series of those actions.
# ----This sentence does not make sense. Either explain, give more depth, or remove it. It kinda sounds like the intro.