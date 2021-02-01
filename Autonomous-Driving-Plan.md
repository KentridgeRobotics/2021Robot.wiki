- Verify that the gyroscope and encoders work through in-person testing
- Make sure `AutoDriveLinear.java` works with simulation or in-person testing
- Write code for `AutoTurnStationary.java`. Also test in-person or simulate it
- Create and schedule command groups that use `AutoDriveLinear` and `AutoTurnStationary` to follow each path in the Galactic Search and AutoNav Challenge
- For the Galactic Search Challenge commands, add `ChomperCalibrateCommand`, `ChomperPIDCommand`, and `ChomperIntakeCommand` to pick up the balls

### Trajectory Generation - Nick
- Add a simulated drivetrain model to `DriveSubsystem` using `DifferentialDriveTrainSim`
- In `Constants.java`, add constants for the physical measurements of the robot and pass them into the constructor for `DifferentialDriveTrainSim`
- Add simulated hardware into `DriveSubsystem` such as `EncoderSim` and maybe `AnalogGyroSim`
- Add code to update the simulated sensor readings
- Update the robot's pose and odometry in a regular `periodic()` method. This includes adding a `Field2D` object
- Use Pathweaver to generate trajectories for the Galactic Search and AutoNav challenges
- Add the Pathweaver JSON files to the simulation

More documentation about trajectories [here](https://docs.wpilib.org/en/stable/docs/software/examples-tutorials/trajectory-tutorial/trajectory-tutorial-overview.html).
Could possibly look into [this simulation](https://www.chiefdelphi.com/t/infinite-recharge-at-home-autonav-challenges-using-wpilibs-drive-simulator/390485) as well

Documentation for drivetrain simulation [here](https://docs.wpilib.org/en/stable/docs/software/examples-tutorials/drivesim-tutorial/index.html)