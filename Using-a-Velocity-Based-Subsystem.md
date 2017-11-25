Create Subsystem Class and Configure Setpoints
```
package org.team4909.preseason2018.subsystems;

import org.team4909.bionic.utils.setpoints.VelocitySetpoint;
import org.team4909.bionic.utils.subsystems.BionicVelocitySubsystem;

import edu.wpi.first.wpilibj.SpeedController;

public class Shooter extends BionicVelocitySubsystem {
	public final VelocitySetpoint climb = new VelocitySetpoint(this, 1.0);
	
	public Shooter(SpeedController speedController) {
		super(speedController);
	}
	
	public Shooter(SpeedController speedController, boolean inverted) {
		super(speedController, inverted);
	}
}
```
Define in Robot Map
```
public static Climber climber;
```
Initialize in Robot Map
```
shooter = new Shooter(new Spark(7));
```
Use SetVoltage Command
```
driverGamepad.buttonHeld(BionicF310.RT, new SetVelocity(Robot.shooter.shoot));
```