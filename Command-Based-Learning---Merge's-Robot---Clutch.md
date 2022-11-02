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
Follow the instructions [here](https://github.com/ErikCald/ReadMeTutorials/wiki/Creating-a-new-subsystem-or-a-new-command#to-create-a-new-subsystem)to create a new subsystem. Make sure to make it a singleton class as well. <br />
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
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/43829793/199576969-50775aef-9f0a-4d46-aee7-d43f43463650.png"> <br />
<br />
<br />
You probablity notice there are errors. That's because we haven't added them to the Config file yet. Let's do that now. <br />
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
Follow the instructions [here](https://github.com/ErikCald/ReadMeTutorials/wiki/Creating-a-new-subsystem-or-a-new-command#to-create-a-new-command) to create a new command: 












