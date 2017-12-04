Define in OI
```
public final BionicF310 driverGamepad;
public final BionicAxis driverGamepadShooterSpeedAxis;
```
Initialize in OI
```
driverGamepad = new BionicF310(0);
driverGamepadShooterSpeedAxis = BionicF310.LY;
```
Define Buttons
```
driverGamepad.buttonPressed(BionicF310.LB, new SetVelocity(Robot.shooter.fullSpeed));
```