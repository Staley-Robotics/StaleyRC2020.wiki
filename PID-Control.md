PID Control stands for Proportional, Integral, Differential Control.
From [WPILib PID documentation](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/599721-operating-the-robot-with-feedback-from-sensors-pid-control)

### Why would you use PID: From [here.](https://frc-pdr.readthedocs.io/en/latest/control/pid_control.html)

PID is designed to intelligently approach the target to reach it as quickly as possible. For example, a heater would be turned off before it hit 23, say at 21 degrees, such that it naturally warms up to 23.

The basic idea in robotics is that you have a sensor like a potentiometer or encoder that can measure the variable you're trying to control with a motor. To move to a preset position, you predetermine what the encoder reading should be, then read the encoder's current reading. The difference represents how far the arm needs to move and is called the error. The idea is to run the motor in a direction that reduces the error. As it gets closer to the set point, it slows down and finally stops moving when the error is near zero.

#### Example code
```
public class Drive(){

    int P, I, D = 1;
    int integral, previous_error, setpoint = 0;
    Gyro gyro;
    DifferentialDrive robotDrive;

    public Drive(Gyro gyro){
        this.gyro = gyro;
    }

    public void setSetpoint(int setpoint)
    {
        this.setpoint = setpoint;
    }

    public void PID(){
        // Error = Target - Actual
        error = setpoint - gyro.getAngle();

        // Integral is increased by the error*time (which is .02 seconds using normal IterativeRobot)
        this.integral += (error*.02); 
        derivative = (error - this.previous_error) / .02;
        this.rcw = P*error + I*this.integral + D*derivative;
    }

    /** Code after **/
}
```
The line int P, I, D = 1 sets the P value to 1, I to 1, D to 1. This is done because it's simple. It's not right, you have to tune a PID System. Which means that the PID system is set up to solve the following equation for output: 
```
output = P×error + I×∑error + D×δerror/δt
Where P = 1, I = 1, D = 1.
```
Definitions

`output` is what gets fed to the motors. 

`P` is for **Proportional**. Which is multiplied directly by error.

`I` is for **Integral**. When controlling a motor with just `P`, you may find that it oscillates. One way to reduce this is to lower `P` which causes negative side-effects. By reducing `P` your motor may not go all the way. To overcome this, **Integral** is introduced. An **Integral** is the area under a curve. This means it will increase the longer the motor isn’t where it’s supposed to be. This reduces steady-state error, but it may increase settling time. 

`D` is for **Derivative**. If you notice it oscillating a little bit before settling with Integral filled out, you may need a **Derivative** gain. `δerror/δt` means the instantaneous rate of change of the error in respect to time. `D * δerror/δt` means that the constant that you feed to the PID for D will be multiplied by this instantaneous rate of change

### Using with flywheels (for shooters)

In a flywheel, a static voltage is always applied to get the motor to spin at a constant speed. For example, if your motor’s maximum RPM is 6000 RPM at 12V, then you should apply `12/6000×setPoint` volts to get the motor to spin at `setPoint` RPMs.

### Using with drive train

You do not have to do those calculations for PID values. Check out: [Paper for deriving values](https://www.chiefdelphi.com/t/paper-frc-drivetrain-characterization/160915)

With the robot drivetrain, many nonlinear factors should be considered because of the large mass and high friction. These terms are kF (static voltage for friction), kV (volts per speed) and kA (volts per acceleration). This model can be used to improve following motion profiles as well as improve open loop control.

### Tuning Method
Zeigler-Nichols tuning method works by increasing P until the system starts oscillating, and then using the period of the oscillation to calculate I and D.
1. Start by setting I and D to 0.
2. Increase P until the system starts oscillating for a period of Tu. You want the oscillation to be large enough that you can time it (using stopwatch or something). This maximum P will be referred to as Ku.
3. Use the chart below to calculate different P, I, and D values.
```
Control Types  	   P	     I	           D
      P	         .5*Ku	     -	           -
      P         .45*Ku	  .54*Ku/Tu	   -
      PID        .6*Ku	  1.2*Ku/Tu    3*Ku*Tu/40
```
### Conclusion
`P` control is best used on slow moving parts that aren’t subject to overshooting, or parts of the robot that don’t need complete accuracy. Turning the robot to a certain degree, for example, can be done with just `P` in some cases.

The most common control loop is `PI`. It combines simple `P` control with the fine tuning feature of an **Integral**. This is the one that teams are most likely to use.

Complete PID may be overkill for an FRC robot, but if you find that PI isn’t working enough, feel free to add `D`
