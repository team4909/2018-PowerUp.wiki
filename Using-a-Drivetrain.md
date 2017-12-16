Define in Robot
```java
public static BionicDrivetrain drivetrain;
```

Initialize in SubsystemInit()
```java
drivetrain = new Drivetrain(
	new Spark(0), // Drive Left Motors
	new Spark(1), // Drive Right Motors

	-1.0, // Rotation Const, used to Negate/Slow Effects of Turning
	
	oi.driverGamepad, oi.driverGamepadSpeedAxis,	// Move Stick/Axis
	oi.driverGamepad, oi.driverGamepadRotAxis 	// Rotate Stick/Axix
);
```

Use SetDriveDirection Command
```java
driverGamepad.buttonPressed(BionicF310.RT, new SetDriveDirection(Direction.Forward);
driverGamepad.buttonPressed(BionicF310.RT, new SetDriveDirection(Direction.Reverse);
```


Use SetDriveGear Command
```java
driverGamepad.buttonPressed(BionicF310.RT, new SetDriveGear(Gear.High);
driverGamepad.buttonPressed(BionicF310.RT, new SetDriveGear(Gear.Low);
```