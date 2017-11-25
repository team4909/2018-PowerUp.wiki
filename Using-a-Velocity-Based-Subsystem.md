Create Subsystem Class and Configure Setpoints
```
package org.team4909.preseason2018.subsystems;

import org.team4909.bionic.utils.setpoints.VelocitySetpoint;
import org.team4909.bionic.utils.setpoints.VoltageSetpoint;
import org.team4909.bionic.utils.subsystems.BionicVelocitySubsystem;
import com.ctre.CANTalon;

public class Shooter extends BionicVelocitySubsystem {
	public VelocitySetpoint fullSpeed  = new VelocitySetpoint(this, 3500.0);
	public VoltageSetpoint fullVoltage  = new VoltageSetpoint(this, 1.0);
	
	public Shooter(CANTalon speedController, double 0.004, double 0, double 0, double 0.028) {
		super(speedController, 0.004, 0, 0, 0.028);
	}
	
	public Shooter(CANTalon speedController, double p, double i, double d, double f, boolean inverted) {
		super(speedController, p, i, d, f, inverted);
	}
}

```
Define in Robot Map
```
public static Shooter shooter;
```
Initialize in Robot Map
```
shooter = new Shooter(new Spark(7));
```
Use SetVoltage Command
```
driverGamepad.buttonHeld(BionicF310.RT, new SetVelocity(Robot.shooter.shoot));
```