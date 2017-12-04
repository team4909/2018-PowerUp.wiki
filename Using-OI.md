Define in OI
```
public final BionicF310 driverGamepad;
public final BionicAxis driverGamepadSpeedAxis;
public final BionicAxis driverGamepadRotAxis;
```
Initialize in OI
```
driverGamepad = new BionicF310(0);
driverGamepadSpeedAxis = BionicF310.LY;
driverGamepadRotAxis = BionicF310.RX;
```
Define Buttons
```
driverGamepad.buttonPressed(BionicF310.LB, new SetDriveGear(Robot.drivetrain, Gear.Low));
driverGamepad.buttonPressed(BionicF310.RB, new SetDriveGear(Robot.drivetrain, Gear.High));
driverGamepad.buttonPressed(BionicF310.Y, new SetDriveDirection(Robot.drivetrain, Direction.Forward));
driverGamepad.buttonPressed(BionicF310.A, new SetDriveDirection(Robot.drivetrain, Direction.Reverse));
```