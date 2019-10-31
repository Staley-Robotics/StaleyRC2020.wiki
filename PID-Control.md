PID Control

PID Control stands for Proportional, Integral, Differential Control.
From https://wpilib.screenstepslive.com/s/currentCS/m/java/l/599721-operating-the-robot-with-feedback-from-sensors-pid-control

Why would you use PID:
    From https://frc-pdr.readthedocs.io/en/latest/control/pid_control.html
    
    Let’s say you have a cold room, like 10 degrees. You want to warm it up to a nice 23 degrees (celsius). 
    Luckily you have a heater. You set it’s thermostat to 23, and it starts heating. 
    It heats as fast as it can, and quickly gets to 23 degrees. It immediatly turns off. 
    However, the coils on the heater are still warm, and continue to heat the air for a while after. 
    The room heats up to 25, before the coils cool down, and the room loses heat to the environment. 
    It dips down to 23 degrees, and the heater turns on - but it takes time for the coils to turn on, 
    and during this time the room cools down to 21 degrees. This oscilliation around the set point 
    slowly dies out, over a long period of time.

    PID is designed to intelligently approach the target to reach it as quickly as possible. 
    So in this example, the heater would have turned off before it hit 23, say at 21 degrees, such that 
    it naturally warms up to 23.

    In robotics, the same concept can be applied. Many teams use PID control to drive during autonomous, using
    encoders as their sensor, or while shooting, using cameras as their sensor, or for rotating, using gyros as their sensor.

The basic idea is that you have a sensor like a potentiometer or encoder that can measure the variable you're trying to control with a motor.
To move to a preset position, say for scoring, you predetermine what the encoder reading should be at
that preset point, then read the encoder's current reading. The different between the current value and the desired value 
represents how far the arm needs to move and is called the error. 
The idea is to run the motor in a direction that reduces the error, either clockwise or counterclockwise. 
And the amount of error (distance from your setpoint) determines how fast the arm should move. 
As it gets closer to the setpoint, it slows down and finally stops moving when the error is near zero.


Example code:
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
        error = setpoint - gyro.getAngle(); // Error = Target - Actual
        this.integral += (error*.02); // Integral is increased by the error*time (which is .02 seconds using normal IterativeRobot)
        derivative = (error - this.previous_error) / .02;
        this.rcw = P*error + I*this.integral + D*derivative;
    }

    public void execute()
    {
        PID();
        robotDrive.arcadeDrive(0, rcw);
    }
}
The line int P, I, D = 1 sets the P value to 1, I to 1, D to 1. This is done because it's simple. It's not right, you have to tune a PID System.

That line means that the PID system is set up to solve the following equation for output:
    output=P×error+I×∑error+D×δerror/δt
   
    The variables mean:

    output is what gets fed to the motors.
    P is multiplied directly by error. That's why it's called Proportional

    I is Integral. When controlling a motor with just P, you may find that it oscillates. One way to reduce this is to lower P
        This could have some bad side effects though. By reducing P
        your motor may not get all the way to where you want it to. It may be off by a few degrees or rotations. 
        To overcome this steady-state error, an Integral gain is introduced.

        The symbol besides error in I×∑error means sum. Integral is the area under a curve in calculus.
        This means the gain will increase more and more the longer the motor isn’t where it’s supposed to be.
        this reduces steady state error, it may increase settling time.
    D is for derivative:
        If you notice it oscillating a little bit before settling with Integral filled out, you may need a Derivate gain.
        
        δerror/δt means the instantaneous rate of change of the error in respect to time. 
        D * δerror/δt means that the constant that you feed to the PID for D will be multiplied by this instantaneous rate of change

    
Using with flywheels (shooter guy)
    In a flywheel, a static voltage is always applied to get the motor to spin at a constant speed. 
    For example, if your motor’s maximum RPM is 6000 RPM at 12V, then you should apply 12/6000×Setpoint
    volts to get the motor to spin at Setpoint RPM.

Using with drive train

    You don't really have to do this kind of big boy stuff but if you want to be a big boy use physics.
    Paper for deriving values
    https://www.chiefdelphi.com/t/paper-frc-drivetrain-characterization/160915


    With the robot drivetrain, many nonlinear factors should be considered because of the large mass and 
    high friction. These terms are kF (static voltage for friction), 
    kV (volts per speed) and kA (volts per acceleration). 
    This model can be used to improve following motion profiles as well as improve open loop control. 
    Team 449’s paper (above) on FRC drive characterization shows the derivation of these terms 
    as well as an empirical method of determining them.



Tuning Method:
    Zeigler-Nichols tuning method works by increasing P until the system starts oscillating, 
        and then using the period of the oscillation to calculate I and D.

    1. Start by setting I and D to 0.
    2. Increase P until the system starts oscillating for a period of Tu. 
        You want the oscillation to be large enough that you can time it (using stopwatch or something). 
        This maximum P will be referred to as Ku.
    3. Use the chart below to calculate different P, I, and D values.

    Control Types	P	I	        D
            P	.5*Ku	-	        -
            PI	.45*Ku	.54*Ku/Tu	-
            PID	.6*Ku	1.2*Ku/Tu	3*Ku*Tu/40

Conclusion:
    P control is best used on slow moving parts that aren’t subject to overshooting, 
        or parts of the robot that don’t need complete accuracy. Turning the robot to a certain degree, 
        for example, can be done with just P in some cases (but not all).

    The most common control loop is PI. It combines simple P control with the fine tuning 
        feature of an Integral gain. This is the one that teams are most likely to use. (if you aren't using D    just set D = 0)

    Complete PID may be overkill for an FRC robot, but if you find that PI isn’t working enough, 
        feel free to add D gain
