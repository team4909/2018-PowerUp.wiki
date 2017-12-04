Define in OI
```java
public final BionicF310 driverGamepad;
public final BionicAxis driverGamepadShooterSpeedAxis;
```

Initialize in OI
```java
driverGamepad = new BionicF310(0);
driverGamepadShooterSpeedAxis = BionicF310.LY;
```

Define Buttons in initButtons()
```java
driverGamepad.buttonPressed(BionicF310.LB, new SetVelocity(Robot.shooter.fullSpeed));
```