### Hardware
Understanding the code is only part of the battle which programmers must challenge. Understanding how individual pieces of hardware work, how we access them, and how they help us control and program the robot is imperative to effectively code our solutions. 

This page will only go into general information regarding the hardware found in the robot, for more specific information we'll make separate pages of the wiki which will further detail the more intricate and common pieces of hardware we use. 

## The roboRio 
The roboRio is the brain of the robot, acting as the computing center which commands the parts of the robot. It is this delicate piece of hardware which we push our code and control the robot. While there isn't much to talk about for the roboRio itself, there are many different plugins and utilities aboard it which warrant a separate page.

## Encoders, Motor Controllers and Motors
Motors rotate and spin and are the basis of many of the robot's systems. To access and tell the motors how to rotate and act, we have to employ a medium as a means of communication, Motor Controllers. Whenever we want to access a motor, we do so through its corresponding motor controller. 

Motor controllers are usually one of two kinds, either a VictorSPX or a TalonSRX. Talons are master motor controllers, meaning that they are what we give directions to in the code. Victors are followers, or slaves, and should follow what the Talons are doing. In other words, Victors follow Talons, so when changing on Talon the Victor should also follow that change. For a more in depth explanation, see the page over Victors and Talons.

Encoders are handy accessories which attach directly to the motor controller and motor. Encoders measure and tell us the rotations of a wheel or shaft, which we can use for a variety of different solutions. Like finding the distance traveled or speed of the wheel.

## Pneumatics and Pistons
Pneumatics is a network of tubing and air which allows us to change gears, use pistons and more. 

We control Pneumatics through a Pneumatics Control Module, or PCM. It is essentially the Pneumatics' version of a motor controller. Because of this, we must also access specific parts of the pneumatic network through ports on the PCM. To use Pneumatics, we must have tanks of compressed air which is essentially the power of the Pneumatics. The lower the pressure the lower the power of Pneumatics. To refill the pressure, we employ a pump which refills the tanks.

Pistons, or Solenoids, are a major piece of Pneumatics and gives a lot of functionality to the robot. For instance, Pistons are exemplary for pushing or moving things. Using Pistons, or any Pneumatic component, takes air away from the system, so overuse of Pneumatics isn't a good direction to go when designing a robot.
