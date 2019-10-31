Enums
These are basically booleans with different options than true/false.

Example:
    public enum ShooterPivotSetpoints {
        GROUND, LOW, MID, HIGH, CARGO
    }

Example 2:
    public enum ShooterPivotStates {
        PID_CONTROL, USER_CONTROL
    }

How to use:
    1. in a subsystem, declare and initialize the enum
        public static ShooterPivotSetpoints pivotSetpoints;

        public Shooter(){
            ....
            shooterPivotState = ShooterPivotStates.USER_CONTROL;
            ....
        }
    2. In a command (or anywhere, but we usually use them in commands), use the value in comparison.
        if (shooter.shooterPivotState == ShooterPivotStates.USER_CONTROL)
Advanced Enums
Here we needed a name and also a value. Names by default are hollow, they are only a name. By using a
constructor, we attached a value to each name.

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
