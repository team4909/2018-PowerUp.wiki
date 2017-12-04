Define in Robot
```java
public static DoubleSolenoid gripper;
```

Initialize in SubsystemInit()
```java
gripper = new DoubleSolenoid(1,2);
```

Use SetSingleSolenoid Command
```java
driverGamepad.buttonPressed(BionicF310.RT, new SetDoubleSolenoid(Robot.gripper, Value.kForward));
```