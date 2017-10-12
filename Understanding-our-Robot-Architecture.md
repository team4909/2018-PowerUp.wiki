Going forward, our code will be designed slightly differently than the standard [WPILib](http://wpilib.screenstepslive.com/s/4485). We are in the process of writing our own framework to make it easier to reuse code from year-to-year. In the past, we've always started from scratch every year, and it makes it very difficult to get to the more advanced features such as vision.

The following should clarify a bit on how this framework will operate and 

## Our robot framework will be structured in the following packages: 
### org.team4909.bionic.utils.commands
This is where all the commands for standard subsystems in the robot framework live.
- Drive
- Rotate
- SetSolenoidState
- SetPosition
- SetVoltage
- SetVelocity
### org.team4909.bionic.utils.core
The core section sets the base of the robot itself
- AutoMap
- Command
### org.team4909.bionic.utils.oi
This is where the standard operator interface class will be. Here, all the controller types will have their buttons mapped to constant variables.
- BionicF310
### org.team4909.bionic.utils.subsystem
This is where all the standard subsystems live.
- Drivetrain
- Pneumatic Solenoid
- Voltage-based Motor Control
- Velocity-based Motor Control
- Position-based Motor Control

## Our code during the season will be structured in the following packages: 
### org.team4909.preseason2018.autonomous
This is where all the autonomous command groups and command mapping will happen.
- AutoMap
- ShootAndBoilerGear (uses AlignAndShoot and AlignBoilerGear)
### org.team4909.preseason2018.commands
This is where all the semi-auto command groups should happen. 
- AlignBoilerGear (uses Drive, Rotate, and SetPosition)
- ShootFromBoilerGear  (uses SetVelocity and SetVoltage)
### org.team4909.preseason2018.core
- Robot
- OI
- DashboardConfig