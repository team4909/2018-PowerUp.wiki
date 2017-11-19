As part of our BionicFramework initiative, we have focused on a select few types of subsystems that are repeated throughout the years. All of the subsystems mentioned below will have code already written and can quickly be integrated. 

However, that's not to say we cannot do more, please create an issue if you think there is something we could add.

## Drivetrain:
- [Andymark Chassis](http://www.andymark.com/AM14U3-p/am-14u3.htm)
- {[ToughBox](http://www.andymark.com/tbmini-options-p/am-tbminioptions.htm) | [EvoShifter](http://www.andymark.com/EVO-s/643.htm) w/ [Single Solenoid](http://www.andymark.com/product-p/am-2344.htm)}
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

## LED Strips
- [Arduino R3](https://www.amazon.com/Arduino-Uno-R3-Microcontroller-A000066/dp/B008GRTSV6/ref=sr_1_4?s=industrial&ie=UTF8&qid=1509304530&sr=1-4&keywords=arduino+uno) wired via I2C
- [Adafruit Neopixels 1460 LED Strip](https://www.amazon.com/Adafruit-NeoPixel-Digital-RGB-Strip/dp/B00XQN3AF0/ref=sr_1_1?ie=UTF8&qid=1507808318&sr=8-1&keywords=neopixels+1460)
