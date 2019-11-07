In the code, we need a way of knowing what state the physical components of the robot are in. Enums are the way that our team decided to solve this problem.

# Enums
An enumeration (enum) is used in any programming language to define a constant set of values. For example, the days of the week can be defined as an enumeration and used anywhere in the program.

Example:
```
public enum ShooterPivotSetpoints {
    GROUND, LOW, MID, HIGH, CARGO
}
```

Example 2:
```
public enum ShooterPivotStates {
    PID_CONTROL, USER_CONTROL
}
```

How to use:
1. In a subsystem, declare and initialize the enum
```        
public static ShooterPivotSetpoints pivotSetpoints;

public Shooter(){
    ....
    shooterPivotState = ShooterPivotStates.USER_CONTROL;
    ....
}
```
2. In a command (or anywhere, but we usually use them in commands), use the value in comparison.
```
if (shooter.shooterPivotState == ShooterPivotStates.USER_CONTROL)
```

# Advanced Enums
By default, enums can have limited usefulness as they only hold a name.

Here we needed a name and also a value. Enums by default are hollow - they are only a name. By using a
constructor, we attached a value to each name.
```
public enum XBoxButtons {
    kBumperLeft(5), 
    kBumperRight(6), 
    kStickLeft(9), 
    kStickRight(10);

    private final int value;

    XBoxButtons(int value) {
        this.value = value;
    }

    public int getvalue() {
        return value;
    }
}
```