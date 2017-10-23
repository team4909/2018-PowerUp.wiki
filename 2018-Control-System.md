As decided per issue #10:

## Drivetrain:
- [Andymark Chassis](http://www.andymark.com/AM14U3-p/am-14u3.htm)
- Gearbox Choices
  - [ToughBox](http://www.andymark.com/tbmini-options-p/am-tbminioptions.htm)
  - [EvoShifter Shifting Gearbox](http://www.andymark.com/EVO-s/643.htm)
    - [Single Solenoid](http://www.andymark.com/product-p/am-2344.htm) to enable defaulting to low gear
- [E4T Optical Encoders](http://www.andymark.com/E4T-OEM-Miniature-Optical-Encoder-Kit-p/am-3132.htm) for Each Side of the Chassis 
  - Wired via [TalonSRX Breakout Board](http://www.ctr-electronics.com/talon-srx-encoder-breakout-board.html)
- [TalonSRX Motor Controller](http://www.ctr-electronics.com/control-system/talon-srx.html) wired via CAN
- {4 | 6} [CIMs](http://www.andymark.com/CIM-Motor-p/am-0255.htm) for Drivetrain Motors
- [PigeonIMU](http://www.ctr-electronics.com/control-system/gadgeteer-imu-module-pigeon.html) wired via SRX for Gyro

## Velocity-based Motor Control:
- [TalonSRX Motor Controller](http://www.ctr-electronics.com/control-system/talon-srx.html) wired via CAN
- [VP Gearbox](https://www.vexrobotics.com/versaplanetary.html#v2) w/ [VP Encoder](https://www.vexrobotics.com/vexpro/motors-electronics/encoders/217-5046.html)

## Voltage-based Motor Motor Control:
- [REVSpark Motor Controller](http://www.revrobotics.com/spark/) wired via PWM

## Non-continuous Rotational Motor Control:
- [REVSpark Motor Controller](http://www.revrobotics.com/spark/) wired via PWM
- [Potentiometer](http://www.andymark.com/product-p/am-2619.htm) wired to Rio
- Limit switches on both ends wired directly to motor controller in an NO circuit

## Pneumatic Actuators
- {[Single](http://www.andymark.com/product-p/am-2344.htm) | [Double](http://www.andymark.com/CKD-4GA120-M5-E01-4-double-solenoid-valve-p/am-2343.htm)} Solenoid wired to PCM