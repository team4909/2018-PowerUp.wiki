	drivetrain = new Drivetrain(
			new VictorSP(0), new VictorSP(1), // Drive Left Motors
			new Encoder(0, 1, true, EncodingType.k4X), // Drive Left Encoder
	
			new VictorSP(2), new VictorSP(3), // Drive Right Motors
			new Encoder(2, 3, true, EncodingType.k4X), // Drive Right Encoder
			
			1.0, // Distance per Encoder Pulse - Wheel Circumference / Pulses per Revolution - Allows for Encoder.getDistance(); on Output Shaft
			-1.0, // Rotation Const, used to Negate/Slow Effects of Turning
			
			oi.driverGamepad, oi.driverGamepadSpeedAxis,	// Move Stick/Axis
			oi.driverGamepad, oi.driverGamepadRotAxis 	// Rotate Stick/Axis
			
			// new Solenoid(0) // Shifting Solenoid
		);
		
//		public PIDConstants rotatePIDConstants = new PIDConstants(0.14, 0, 0.1, 0.6);
//		public PIDConstants drivePIDConstants = new PIDConstants(0.08, 0, 0, 1);
		