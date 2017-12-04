Define in Robot
```
public static BionicDrivetrain drivetrain;
```

Initialize in SubsystemInit()
```
drivetrain = new Drivetrain(
	new Spark(0), // Drive Left Motors
	new Spark(1), // Drive Right Motors

	-1.0, // Rotation Const, used to Negate/Slow Effects of Turning
	
	oi.driverGamepad, oi.driverGamepadSpeedAxis,	// Move Stick/Axis
	oi.driverGamepad, oi.driverGamepadRotAxis 	// Rotate Stick/Axix
);
```

Use SetDriveDirection Command
```
driverGamepad.buttonHeld(BionicF310.RT, new SetDriveDirection(Direction.Reverse);
```


Use SetDriveGear Command
```
driverGamepad.buttonHeld(BionicF310.RT, new SetDriveGear(Gear.Low);
```