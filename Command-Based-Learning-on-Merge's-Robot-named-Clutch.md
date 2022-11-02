The plan is to write some code for our robot from the 2022 game year, named Clutch.

# Create a new project<br />
<img width="1000" alt="image" src="https://user-images.githubusercontent.com/43829793/199566850-fac3d80b-6bf1-4008-988e-8070f8ce2550.png"><br />
<br />
Give the project the name: FallLearning2022-Clutch  <br /> 
<img width="600" alt="image" src="https://user-images.githubusercontent.com/43829793/199567116-8a3d222c-71ba-4423-ba7c-1c0c022a490a.png"> <br />

# Change Constants.java to Config.java
Merge has a standard to have a Config.java file instead of a Constants.java.

Change the name of the Constants.java file to Config.java and change class name to Config: 
<img width="1300" alt="image" src="https://user-images.githubusercontent.com/43829793/199568162-a0e0f54e-f227-463e-bb53-069059f6cb83.png">


# Kicker mechanism
Clutch has a small pneumatic piston that changes the angle the ball comes out of the shooter. Let's make a subsystem and some commands to control the piston.<br /> 
<br /> 

## KickerSubsystem.java
Make a new subsystem with the name KickerSubsystem.java. <br /> 
Follow the instructions [here](https://github.com/ErikCald/ReadMeTutorials/wiki/Creating-a-new-subsystem-or-a-new-command#to-create-a-new-subsystem) to create a new subsystem. Make sure to make it a singleton class as well. <br />
<br /> 

Start by adding a DoubleSolenoid variable to control the piston. This is an object that handles the communication to the Solenoid to control the airflow in the piston. Right below the class definition, add the following local variable: <br /> 
`  private DoubleSolenoid solenoid;` <br /> 

<br /> 

Next, in the constructor of the KickerSubsystem, construct the solenoid: <br /> 
`solenoid = new DoubleSolenoid(Config.CTRE_PCM_CAN_ID, PneumaticsModuleType.CTREPCM, Config.KICKER_CHANNEL_FORWARD, Config.KICKER_CHANNEL_REVERSE);` <br /> 
<br /> 

Lastly, we need 2 functions to control the piston:
```
  public void kickerUp() {
    solenoid.set(Value.kForward);
  }

  public void kickerDown() {
    solenoid.set(Value.kReverse);
  }
```
<br /> 
It should look like this: <br />
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/43829793/199579130-ddc4ed19-3984-4676-8520-4de5f638b505.png">  <br />
<br />
<br />
You probably noticed there are errors. That's because we haven't added these values in the Config file yet. Let's do that now. <br />
Add the following to the config file: <br /> 

```
  public static int CTRE_PCM_CAN_ID = 1;

  public static int KICKER_CHANNEL_FORWARD = 6;
  public static int KICKER_CHANNEL_REVERSE = 1;
```
 <br /> 
 <br /> 

## Commands to control the KickerSubsystem
Next, we need to write some commands to control the KickerSubsystem.  <br /> 
 <br /> 

Make 2 new commands with the names of KickerUp and KickerDown. <br /> 
Follow the instructions [here](https://github.com/ErikCald/ReadMeTutorials/wiki/Creating-a-new-subsystem-or-a-new-command#to-create-a-new-command) to create a new command.<br /> 
<br /> 
Make your KickerUp command look like this: <br /> 
<img width="391" alt="image" src="https://user-images.githubusercontent.com/43829793/199579367-8f2e5679-5f24-4b2e-8140-ecd38d8b22c4.png">

<br /> 
Be careful, isFinished should return true to immediately end the command. <br /> 
<br /> 
Make a KickerDown command on your own. The only difference is it should call kickerDown instead of kickerUp. <br /> 

## Bind commands to buttons
The last step is to bind these commands to buttons. <br /> 
<br /> 

Head to RobotContainer.java. In the configureButtonBindings function, add the follow JoystickButtons to bind the commands to the X and B buttons: <br /> 

<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/199582120-2fa29db1-aacf-442c-8349-335f26befbbb.png">  <br />

Note: Instead of importing each command individually, you can add `import frc.robot.commands.*;` to import all the commands.  <br /> 

## Kicker mechanism done!
Try it on the robot and move the kicker back and forth! <br /> 
 <br /> 

# Intake mechanism
Clutch has a roller intake which is powered by a single motor. This motor is controlled by a TalonSRX motor controller.  <br /> 
To use this motor controller, need to setup our vender dependencies to have the phoenix libraries. Follow the instructions [here](https://github.com/ErikCald/ReadMeTutorials/wiki/Creating-a-new-subsystem-or-a-new-command#add-phoenix-library-to-wpilib-vscode) to setup the venderdeps.
 <br /> 

## RollerIntakeSubsystem.java
Make a new subsystem with the name RollerIntakeSubsystem.java. <br /> 
Follow the instructions [here](https://github.com/ErikCald/ReadMeTutorials/wiki/Creating-a-new-subsystem-or-a-new-command#to-create-a-new-subsystem) to create a new subsystem. Make sure to make it a singleton class as well. <br />
<br /> 
<br /> 

This time, before coding our subsystem, let's add the constants that we need to the Config.java file. Add the following to Config.java: <br />
```
    public static int INTAKE_CANID = 8;
    public static double INTAKE_DEFAULT_SPEED = 0.3;
```
<br />

Please read the short sentences [here](https://github.com/ErikCald/ReadMeTutorials/wiki/Creating-a-new-subsystem-or-a-new-command#what-are-can-ids) to learn about the CAN bus and CAN ids. <br />
<br />

Now back to RollerIntakeSubsystem.java. <br />

Add the instance variable for our motor controller: <br />
`  private WPI_TalonSRX intakeMotor;` <br />

Then go to the constructor of the subsystem, construct the motor and then run configFactoryDefault:   <br />
`  intakeMotor = new WPI_TalonSRX(Config.INTAKE_CANID);` <br />
`  intakeMotor.configFactoryDefault();` <br />

Next, add a function to control the motor: <br />
```
  public void spinIntake(double speed) {
    intakeMotor.set(speed);
  }
```

Lastly, add a stopMotors function. (All subsystems that have motors should have this)  <br />
```
  public void stopMotors() {
    intakeMotor.stopMotor();
  }
```
<br />
Your RollerIntakeSubsystem should look like this: <br />

<img width="1200" alt="image" src="https://user-images.githubusercontent.com/43829793/199589406-465292c0-63cc-4993-9c63-c16cd4c045d4.png">

## Commands for RollerIntakeSubsystem
Now we need some commands to control the roller intake. Let's add 2 commands. One will set the motor is a constant speed and the other will be variable and controlled by the drivers. <br />
<br />
Make 2 commands, called "ConstantIntake" and "VariableIntake". Remember the instructions [here](https://github.com/ErikCald/ReadMeTutorials/wiki/Creating-a-new-subsystem-or-a-new-command#to-create-a-new-command) if you need them. <br />
<br />
The ConstantIntake Command should look like this: <br />
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/199592418-13d499e1-28fb-4503-a666-a4328600071b.png">  <br />

Note: The spinIntake is put in the execute function. This is because WPILib has a motor safety system running in the background and if a motor is not given a speed to run at each robot cycle, then it will tell the motor to stop moving. That way, if the robot lags and the code loses control, the motor will stop moving before it can damage something. <br />
 <br />
The VariableIntake command should look like this: <br />
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/199592795-9940c612-fb27-48ca-9a5e-b943dea082fb.png">  <br />
 <br />
Note: Try adding a constant in Config.java for the INTAKE_DEADBAND and swapping all the 0.15 values for that constant.

## Binding commands to buttons and a default command.
Last step is to bind these commands to buttons and a default command. We're going to setup the VariableIntake to always be running unless the ConstantIntake command is running. To do this, add the following to configureButtonBindings in RobotContainer.java:  <br />
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/199593511-63859773-9d57-4e96-a52e-96578e1e3f0a.png"> <br />

## The RollerIntake is now complete!
Try out your code! <br />
<br />

# Challenges
Once you've completed everything above, try to make the following: <br />
<br />

1. An IntakePneumaticSubsystem to control the piston for the intake. <br />
   a. The solenoid channels are 4 for forward and 3 for reverse. <br />
   b. I recommend going back through the example for the Kicker. <br />
2. An IndexerSubsystem to control the indexer motor.  <br />
   a. Control it just like the intake motor for now. <br />
   b. The CANID for this motor is 7. <br />
   c. I recommend going back through the example for the RollerIntake. <br />
























