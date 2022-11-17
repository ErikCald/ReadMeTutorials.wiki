The purpose of this repository is to introduce students to Ramsete to autonamously control a differential drive chassis.

# Git Steps 
Follow the instructions on the [Get help with Git](https://github.com/ErikCald/ReadMeTutorials/wiki/Get-help-with-Git#how-to-create-a-branch-on-githubcom) page. We will be working with the 2022-2706-FallRamsete repository, [https://github.com/FRC2706/2022-2706-FallRamseteLearning](https://github.com/FRC2706/2022-2706-FallRamseteLearning).
1. Create your own branch of this repository and put your name in the title of the branch
2. Clone this repository to your local machine
3. Go into your branch and code!

# Before you begin
I highly recommend you take the time to read the code and try to understand it. In VSCode, you can hover over the functions and it will show you the comments left by the programmer who wrote the function.<br />
<br />
**Major tip: In VSCode, if you auto-complete a class, VSCode will automatically find and add the import statement required for the class. For example, write "DifferentialDriveOdome" - and then hit tab or enter and it will automatically put "import edu.wpi.first.math.kinematics.DifferentialDriveOdometry;" at the top of the file.**

# Introduction to Ramsete
Ramsete is a system to autonamously control the robot. 

The way it works is by calculated what the robot should do (velocity of the motors) and where it should be (x,y coordinates on the field) at every point along the path. Then while RamseteCommand is scheduled, it compares where it should to where it is and adjusts what velocity of the motors to compensate for any errors.

It has a few key componements:
 - RamseteCommand
   - Given by WPILib
   - Controls the flow of logic for Ramsete
 - Odometry
   - Calculates where the robot is on the field
 - Kinematics
   - Converts a forward velocity and angular velocity into left and right velocities of the motors
 - Trajectorys
   - Stores what the robot should do and where it should be for every point along the path
 - Pose2d
   - This is a data object that stores a x, y location and a rotation.
 
# What you will be coding:
 - DriveSubsystem.java
 - Config.java
 
# Instructions
## Config.java
Let's start with Config.java. Here we will add all the constants that are needed for ramsete to work.
All the values given here are for the 2022 NEO chassis.
In Config.java, we add many public static varaibles that can be accessed by all other files.

Adds the CAN IDs of the drive motor controllers. Every device on the CAN bus has been assigned a number from 1 to 63 that can be used to access it.
```
    // Drivetrain CanIDs of the motors
    public static int LEFT_LEADER_CANID = 35;
    public static int RIGHT_LEADER_CANID = 33;
    public static int LEFT_FOLLOWER_CANID = 37;
    public static int RIGHT_FOLLOWER_CANID = 39;
```
<br />

Let's keep all the CAN IDs in the same location so add the CAN ID for the pigeon. The pigeon is a gyroscope that measures the heading of the robot and is needed for odometry.
```
    // CanID of the pigeon IMU
    public static int PIGEON_ID = 27;
```
<br />


Add the inversions for the motors. Often we need to reverse the direction of the motor because it's spinning the wrong direction. 
```
    // Drivetrain inversions
    public static boolean INVERT_LEFT_LEADER = false;
    public static boolean INVERT_RIGHT_LEADER = true;
    public static boolean INVERT_LEFT_FOLLOWER = false;
    public static boolean INVERT_RIGHT_FOLLOWER = true;
```
<br />


Add the track width, wheel diameter and kinematics.
```
    // TrackWidth-> Distance between the left and right side of the drivetrain. Crucial in DifferentialDriveKinematics, see below.
    public static double trackWidth = 0.51762;

    // Diameter of the drivetrain wheels in meters
    public static double drivetrainWheelDiameter = 0.1524; // 6 inches = 0.1524 meters
    
    // Kinematics-> Converts a velocity & angular velocity to left velocity and right velocity. This value can affect how accurate
    //                  the robot does turns in autonamous.
    public static DifferentialDriveKinematics differentialDriveKinematics = new DifferentialDriveKinematics(trackWidth);
```
<br />


Add the conversion ratios. The SparkMax uses the units of rotations and revolutions/minute. We calculate a ratio to change these units to meters and meters/second.
```
    // Conversion Ratios for the SparkMax units
    public static double DRIVETRAIN_GEAR_RATIO = 10.71;
    public static double ROTATIONS_TO_METERS = Math.PI * drivetrainWheelDiameter / DRIVETRAIN_GEAR_RATIO;
    public static double RPM_TO_METERS_PER_SECOND = ROTATIONS_TO_METERS * 0.1;
```
<br />

Add the current limter, voltage compensation and idle mode. Current limiter will prevent the motor controller from drawing more than the given current. Voltage compesnation on the SparkMax's prevent the motor controller from the drawing more than the given voltage.<br />
Idle mode decides what should happen when the controller is told to do nothing. Brake mode will apply a brake and coast mode will just let the robot coast.<br />
<br />
**It is very important that brake mode is set for Ramsete. If the robot is travelling very fast and someone emergency disables the robot, it can coast for more than 10 meters if brake mode is not set.**
```
    public static double DRIVESUBSYSTEM_VOLTAGECOMP = 9;
    public static int DRIVESUBSYTEM_CURRENTLIMIT = 20; //40;  // We will increase the current limit to 40 after you've proven your code works
    public static IdleMode DRIVESUBSYTEM_IDLEMODE = IdleMode.kBrake;
```
<br />

Add the System Identification data. SysID is a tool provided by WPILib to calculate the kS, kV and kA constants. These constants help to calculate the voltage needed to achieve a desired velocity and acceleration.<br />
The P gain we add or subtract the voltage to the motor to compensate for errors in the path.<br />
We will explore how to get these values on another day.
```
    /** 
     * System Identification data
     */
    // ksVolts -> adds +ksVolts or -ksVolts to overcome static friction in the direction of motion.
    // kvVoltSecondsPerMeter -> Adds the values number of volts for every meter per second of velocity desired.
    // kaVoltSecondsSquaredPerMeter -> Adds the values number of volts for every meter per second squared of acceleration desired.
    public static double ksVolts = 0.17003;
    public static double kvVoltSecondsPerMeter = 3.1455;
    public static double kaVoltSecondsSquaredPerMeter = 0.29864;
    public static SimpleMotorFeedforward drivetrainFeedforwards = new SimpleMotorFeedforward(
        ksVolts, kvVoltSecondsPerMeter, kaVoltSecondsSquaredPerMeter);

    // P Gain -> Motor voltage to apply for every m/s of error
    public static double kRamsetePGain = 0.00082467;
```
<br />

Lastly, add the data for generating trajectories. For now, we will use an object called TrajectoryGenerator since it's easier to start with. Later we will change to using PathWeaver and these values won't be used anymore.
```
    /** 
     * Generating Trajectories Data
     */
    // MaxVelocity -> When it plans the trajectories, it will plan to go to the given max velocity.
    // MaxAcceleration -> When it plans the trajectories, it will ramp up/ramp down by this amount.
    //                  It will not plan to accelerate faster than this value.
    public static double kMaxSpeedMetersPerSecond = 1.0;
    public static double kMaxAccelerationMetersPerSecondSquared = 0.5; // 2.0; // We will change this to 2.0 after you've proved your code works

    // voltageConstraint -> It will use this voltage constraint to make sure that the desired voltage given to a specific motor is achievable.
    //                          It will not allow any planned trajectory to tell a motor to go more than 10 volts.
    //                          This number is not 12 volts because it needs room to compensate.
    public static TrajectoryConstraint autoVoltageConstraint = new DifferentialDriveVoltageConstraint(new SimpleMotorFeedforward(Config.ksVolts,
                            Config.kvVoltSecondsPerMeter, Config.kaVoltSecondsSquaredPerMeter), Config.differentialDriveKinematics, 9); 

    // TrajectoryConfig -> This object holds max velocity, max acceleration, kinematics to make sure those are obeyed and constraints.
    public static TrajectoryConfig trajectoryConfig = new TrajectoryConfig(kMaxSpeedMetersPerSecond, kMaxAccelerationMetersPerSecondSquared)
        .setKinematics(differentialDriveKinematics).addConstraint(autoVoltageConstraint); 
```
<br />
Config.java should now look like this: <br />
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/43829793/200627915-b2e7b624-96df-4afa-a9f6-2d20196db7dc.png"> <br />
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/43829793/200628211-49a6218d-f70c-4586-a76c-63f6385283cb.png"> <br />
<br />

## DriveSubsystem.java
Next, let's write the subsystem. This will hide all the hardware involved with the drivetrain and provide public methods to access them. It also handles odometry.<br />
<br />
We start by making this class into a single-ton class. Merge has had a standard of making all subsystems a single-ton class. A single-ton class ensures that only one instance of the class can be constructed and uses a static getInstance() method to get that instance.
```
    // Instance for the Singleton class
    private static DriveSubsystem currentInstance;
```
```
    // Function to get the instance of the singleton class
    public static DriveSubsystem getInstance() {
        if (currentInstance == null) {
            currentInstance = new DriveSubsystem();
        }
        return currentInstance;
    }
```
<br />

Then let's setup all the variables needed. Put these at the top of the class right below the getInstance function. (in Java terms, these are instance variables)
```
    // SparkMax's
    private CANSparkMax leftLeader, rightLeader, leftFollower, rightFollower;

    // Gyro
    private PigeonIMU pigeon;

    // DifferentialDrive for teleop control
    private DifferentialDrive differentialDrive; 
    
    // Odometry to track the robot's location on the field
    private DifferentialDriveOdometry odometry;

    // NetworkTable Values
    private NetworkTableEntry xOdometry, yOdometry, rotOdometry;
```
<br />
Your instance variables should look like this: <br />
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/43829793/200627260-1714d168-035c-4307-b33c-d2e8cefb4878.png">

<br />

Next, write the constructor of our Subsystem. <br />
Start by constructing our 4 SparkMax's:
```
private DriveSubsystem() {
        /*
         * Construct SparkMaxs and pass settings 
         */
        leftLeader = new CANSparkMax(Config.LEFT_LEADER_CANID, MotorType.kBrushless);
        rightLeader = new CANSparkMax(Config.RIGHT_LEADER_CANID, MotorType.kBrushless);
        leftFollower = new CANSparkMax(Config.LEFT_FOLLOWER_CANID, MotorType.kBrushless);
        rightFollower = new CANSparkMax(Config.RIGHT_FOLLOWER_CANID, MotorType.kBrushless);
```
<br />

Still in the constructor, call restoreFactoryDefaults on all 4 SparkMax's. This will restore the motor controllers to a known group of settings to ensure we don't have any weird leftover settings on them.
```
        // Restore the SparkMax's to a know group of settings
        leftLeader.restoreFactoryDefaults();
        rightLeader.restoreFactoryDefaults();
        leftFollower.restoreFactoryDefaults();
        rightFollower.restoreFactoryDefaults();
```
<br />

Still in the constructor, make the followers follow the leaders. We have 2 of motors that are geared together onto the same wheel (and 2 pairs of motors for each side of the drivetrain). The leader motor does all the math, and the follower motor just copies the output voltage of the leader motor to make them spin at the same speed.
```
        // Make the followers copy the leaders
        leftFollower.follow(leftLeader);
        rightFollower.follow(rightLeader);
```
<br />

Still in the constructor, set the inversions of the motor controllers. Often we need to reverse the direction of the motor because it's spinning the wrong direction. 
```
        // Invert the motor direction
        leftLeader.setInverted(Config.LEFT_LEADER_INVERT);
        rightLeader.setInverted(Config.RIGHT_LEADER_INVERT);
        leftFollower.setInverted(Config.LEFT_FOLLOWER_INVERT);
        rightFollower.setInverted(Config.RIGHT_FOLLOWER_INVERT);
```
<br />

Still in the constructor, set the IdleMode of the motor controllers. Again, it's very important that these are set to brake mode when running Ramsete (make sure Config.DRIVESUBSYTEM_IDLEMODE is set to brakemode in Config.java). <br />
```
        // Set brake or coast mode. When the motor is doing nothing, brake mode applies a brake
        leftLeader.setIdleMode(Config.DRIVESUBSYTEM_IDLEMODE);
        rightLeader.setIdleMode(Config.DRIVESUBSYTEM_IDLEMODE);
        leftFollower.setIdleMode(Config.DRIVESUBSYTEM_IDLEMODE);
        rightFollower.setIdleMode(Config.DRIVESUBSYTEM_IDLEMODE);
```
<br />

Still in the constructor, set the conversion factors. The SparkMax uses the units of rotations and revolutions/minute. We calculate a ratio to change these units to meters and meters/second. <br />
```
        // Position conversion factor to change the units
        leftLeader.getEncoder().setPositionConversionFactor(Config.ROTATIONS_TO_METERS);
        rightLeader.getEncoder().setPositionConversionFactor(Config.ROTATIONS_TO_METERS);
        leftFollower.getEncoder().setPositionConversionFactor(Config.ROTATIONS_TO_METERS);
        rightFollower.getEncoder().setPositionConversionFactor(Config.ROTATIONS_TO_METERS);

        // Velocity conversion factor to change the units
        leftLeader.getEncoder().setVelocityConversionFactor(Config.RPM_TO_METERS_PER_SECOND);
        rightLeader.getEncoder().setVelocityConversionFactor(Config.RPM_TO_METERS_PER_SECOND);
        leftFollower.getEncoder().setVelocityConversionFactor(Config.RPM_TO_METERS_PER_SECOND);
        rightFollower.getEncoder().setVelocityConversionFactor(Config.RPM_TO_METERS_PER_SECOND);

```
<br />

Still in the constructor, set the voltage compenstation and current limit.  <br />
```
        // Prevents the motors from drawing more voltage than the specified amount
        leftLeader.enableVoltageCompensation(Config.DRIVESUBSYSTEM_VOLTAGECOMP);
        rightLeader.enableVoltageCompensation(Config.DRIVESUBSYSTEM_VOLTAGECOMP);
        leftFollower.enableVoltageCompensation(Config.DRIVESUBSYSTEM_VOLTAGECOMP);
        rightFollower.enableVoltageCompensation(Config.DRIVESUBSYSTEM_VOLTAGECOMP);

        // Prevent the motors from drawing more current than the specified amount
        leftLeader.setSmartCurrentLimit(Config.DRIVESUBSYTEM_CURRENTLIMIT);
        rightLeader.setSmartCurrentLimit(Config.DRIVESUBSYTEM_CURRENTLIMIT);
        leftFollower.setSmartCurrentLimit(Config.DRIVESUBSYTEM_CURRENTLIMIT);
        rightFollower.setSmartCurrentLimit(Config.DRIVESUBSYTEM_CURRENTLIMIT);
```
<br />

Still in the constructor, set the P constant for the PID controller. <br />
```
        // Set the P constant for the PID controller
        leftLeader.getPIDController().setP(Config.kRamsetePGain, 1);
        rightLeader.getPIDController().setP(Config.kRamsetePGain, 1);
        leftFollower.getPIDController().setP(Config.kRamsetePGain, 1);
        rightFollower.getPIDController().setP(Config.kRamsetePGain, 1);
```
<br />

Still in the constructor, construct the other objects needed.<br />
Odometry requires the inital heading of the robot which is why it calls getCurrentAngle. <br />
```
        /*
         * Construct other objects
         */
        pigeon = new PigeonIMU(Config.PIGEON_ID);

        odometry = new DifferentialDriveOdometry(Rotation2d.fromDegrees(getCurrentAngle())); 

        differentialDrive = new DifferentialDrive(leftLeader, rightLeader);
```
<br />

Still in the constructor, setup networktable entries for the odometry data.<br />
This will allow us to output data to networktables and read it from the driverstation. We will likely need this to troubleshoot faulty code.
```
        var table = NetworkTableInstance.getDefault().getTable("DrivetrainOdometry");
        xOdometry = table.getEntry("xOdometry");
        yOdometry = table.getEntry("yOdometry");
        rotOdometry = table.getEntry("rotOdometry"); 
```
<br />

We are finally done with the constructor. It should look like this:<br />
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/43829793/200627017-abaa05e9-6309-4955-908b-48621204c69e.png"> <br />
<img width="1000" alt="image" src="https://user-images.githubusercontent.com/43829793/200968207-a4f87389-3101-492c-b5d5-99fb48c12c66.png">

<br />
<br />
Now we need to write all the public methods and the periodic() method.<br />
<br />
Let's write the periodic function. Every subsystem can Override the periodic method and put some code in it. This method is automatically called by the CommandScheduler every 20ms. We will use it to repeatedly calculate the robot's location using odometry.

    @Override
    public void periodic() {

        /** 
         * Give heading (from gyro) and encoder data in meters to odometry to calculate a new robot pose.
         */
        Pose2d newPose = odometry.update(Rotation2d.fromDegrees(getCurrentAngle()), getLeftPosition(), getRightPosition());

        xOdometry.setDouble(newPose.getX());
        yOdometry.setDouble(newPose.getY());
        rotOdometry.setDouble(newPose.getRotation().getDegrees());
    }

<br />

Add the arcadeDrive function. This is not apart of Ramsete. It will allow us to make a ArcadeDriveCommand later to control the robot in teleop.
```
    /**
     * Arcade drive method for a differential drive robot.
     *
     * @param forward The robot's speed along the X axis [-1.0..1.0]. Forward is positive.
     * @param steering The robot's rotation rate around the Z axis [-1.0..1.0]. Clockwise is
     *     positive.
     */
    public void arcadeDrive(double forward, double steering) {
        differentialDrive.arcadeDrive(forward, steering);
    }
```
<br />

Add the stopMotors function. All subsystems with motors should have a stopMotors function. 
```
    /**
     *  Stop the motors from moving until told to move again.
     */
    public void stopMotors() {
        leftLeader.stopMotor();
        rightLeader.stopMotor();
        leftFollower.stopMotor();
        rightFollower.stopMotor();
    }
```
<br />

Add the getLeftPosition and getRightPosition functions. This will return the measured position of the left or right side of the drivetrain from the motor controllers.
```
    /**
     * Get the encoder data in meters
     */
    private double getLeftPosition() {
        return leftLeader.getEncoder().getPosition();
    }

    /**
     * Get the encoder data in meters
     */
    private double getRightPosition() {
        return rightLeader.getEncoder().getPosition();
```
<br />

Add the getCurrentAngle function. This is private on purpose and is different than the getHeading function we will create later. It will return the raw heading from the gyro. 
```
    /**
     * Get the fused heading from the pigeon
     * 
     * @return Heading of the robot in degrees
     */
    private double getCurrentAngle() {
        return pigeon.getFusedHeading();
    }
```
<br />

Add the getPose function. This will return the most recently calculated location of the robot from odometry.
```
    /**
     * Returns the a Pose2d of the current robot location
     * 
     * Odometry calculates a new pose every robot cycle and stores
     * the value so this method is only reading the stored value.
     * This means it already does only 1 hardware read every cycle instead of 
     * many things calling hardware redundantly.
     * 
     * @param Pose2d the current pose of the robot
     */
    public Pose2d getPose() { 
        return odometry.getPoseMeters();
    }
```
<br />

Add the getHeading function. This is different than the getCurrentAngle function. This heading is what all other files should use to get the heading of the robot. The odometry class does an gyro offset inside of it so this takes advantage of that fact. We often set the odometry at the start of a match.
```
    /**
     * This method will return the heading from odometry
     * 
     * Odometry keeps track of the gyro heading and in relation to
     * the value it was reset to using an offset so it's important to ask
     * the odometry for the rotation instead of directly from the gyro.
     * 
     * @param Rotation2d The heading. Rotation2d has a .getDegrees() & a .getRadians() method.
     */
    public Rotation2d getHeading() {
        return getPose().getRotation();
    }
```
<br />

Add the resetPose function. This will reset odometry to the given Pose2d.
```
    /**
     * Set the odometry to a given pose.
     * 
     * Necessary to do at the beginning of a match.
     * 
     * Very important to set the encoders to 0 when resetting odometry.
     * 
     * @param newPose New pose to set odometry to.
     */
    public void resetPose(Pose2d newPose) {
        leftLeader.getEncoder().setPosition(0);
        rightLeader.getEncoder().setPosition(0);
        odometry.resetPosition(newPose, Rotation2d.fromDegrees(getCurrentAngle()));
    }
```
<br />

Add the getLeftVelocity and getRightVelocity functions. These will return the measured velocity of the drivetrain from the motor controllers.
```
    /**
     * Get the velocity of the left side of the drivetrain
     * @return meters/second
     */
    public double getLeftVelocity() {
        return leftLeader.getEncoder().getVelocity();
    }

    /**
     * Get the velocity of the right side of the drivetrain
     * @return meters/second
     */
    public double getRightVelocity() {
        return rightLeader.getEncoder().getVelocity();
    }
```
<br />

Lastly, add the setRamsete function. This is a very important function to control the motors during ramsete.
```
    /**
     * Set the left and right volts of the drivetrain while running a small P loop to make sure 
     * the correct velocity is achieved.
     * 
     * This method of using SimpleMotorFeedforward and frc-characterization is copied from
     * RamseteCommand {@link RamseteCommand}. However, instead of running a PIDController in RamseteCommand, 
     * the PID loop is run on the SparkMax using ControlType.kVelocity. Only a P gain is required
     * since it only has to compensate for any error in SimpleMotorFeedforward.
     * 
     * See writeup on frc-characterization for more info on that equation and how to characterize.
     * 
     * @param leftVelocity Meters per second for the left side.
     * @param rightVelocity Meters per second for the right side.
     */
    public void setRamsete(double leftVolts, double rightVolts, double leftVel, double rightVel) {
        leftLeader.getPIDController().setReference(leftVel, ControlType.kVelocity, 1, leftVolts);
        rightLeader.getPIDController().setReference(rightVel, ControlType.kVelocity, 1, rightVolts);

        // Make sure motor safety knows the motors are being used
        differentialDrive.feed();

    }
```
Let's go through the setReference function carefuly:
 - leftVel or rightVel is the desired velocity of the motors
 - ControlType.kVelocity is telling the SparkMax to use the units of Velocity to calculate the PID loop.
 - We use slot 1 for Ramsete, leaving slot 0 available for teleop code.
 - leftVolts or rightVolts is the voltage to set the motors to. This value comes from the SysID measured values.<br /> 
<br /> 
The PID will compensate for any errors in the voltage calculation from SysID.
<br />


## Creating trajectories
<br />
With Config.java and DriveSubsystem.java prepared, read through the code that generates trajectories and scheduldes RamseteCommands. <br />
<br />
Go to RobotContainer.java, to the getAutonomousCommand() function. This function was put there by WPILib. When we return a command to this function, WPILib will schedule that command when we first enter autonomous mode from the driverstation.<br />
<br />
TrajectoryGenerator is temporary so the code is given to you. See the code below, it will create a trajectory that starts at a X:0, Y:0 and rotation:0 and ends at X:3, Y:0 and rotation:0. The units are meters for X and Y and degrees for rotation.
getConfig is a function to package what we wrote in Config.java for TrajectoryGenerator.<br />
<br />
Then it's putting the trajectory into a RamseteCommandMerge.<br />
<br />
Lastly, the code is putting the RamseteCommandMerge into a SequentialCommandGroup with a command that will reset odometry to the start of the ramsete path. Resetting odometry like this is common practice, typically done once at the start of the match.<br />
<br />

```
        // Example trajectory - Drive forward
        Trajectory trajectory1 = TrajectoryGenerator.generateTrajectory(List.of(
            new Pose2d(),
            new Pose2d(3, 0, Rotation2d.fromDegrees(0))),
            getConfig(0, 0, false));
        RamseteCommandMerge ramsete1 = new RamseteCommandMerge(trajectory1, "ExampleTrajectory-DriveForward");

        Command routine1 = new SequentialCommandGroup(
            resetOdometry(ramsete1),
            ramsete1
        );
```
<br />
<br />
Going through routine2, notice how this trajectory starts at X:0, Y:0 and rotation:0, and ends at X:3, Y:-0.5 and rotation:-30.<br />

```
// Example trajectory - Drive forward and left
        Trajectory trajectory2 = TrajectoryGenerator.generateTrajectory(List.of(
            new Pose2d(),
            new Pose2d(3, -0.5, Rotation2d.fromDegrees(-30))),
            getConfig(0, 0, false));
        RamseteCommandMerge ramsete2 = new RamseteCommandMerge(trajectory2, "ExampleTrajectory-ForwardAndLeft");

        Command routine2 = new SequentialCommandGroup(
            resetOdometry(ramsete2),
            ramsete2
        );
```
Look through the final routine, routine3 and try to predict what it will do. <br />
The final thing, look at the very bottom of getAutonamousCommand. We grab an integer from Networktables to select the routine and have a series of if else statements to select which routine to run. <br />

# Try your code!
Run your code on the Neo chassis. There are precautions that should be taken. See below:
 - Someone needs to have their finger over the enter button on the Driverstation at all times when running Auto. The enter button will disable the robot.
 - Think about what you expect the robot do to, make sure you have enough space and if the robot starts doing something different, disable immediately. Ramsete will accelerate to a speed, maintain it, then deceleration and land on a target location. If the robot doesn't accelerate or decelerate properly, disable immediately.
 - Following the instructions from the beginning, the motor controllers are current limiting the motor to 20 amps. This is an extremely low value for safety when first testing your code. After running a few successful ramsete routines, this should be moved up to the usually 40 amps.

