Define in Robot
```java
public static Solenoid arm;
```

Initialize in SubsystemInit()
```java
arm = new Solenoid(1);
```

Use SetSingleSolenoid Command
```java
driverGamepad.buttonPressed(BionicF310.RT, new SetSingleSolenoid(Robot.arm, true));
```