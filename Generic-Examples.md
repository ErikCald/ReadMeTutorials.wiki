These page has a bunch of generic examples to control a CANSparkMax, a WPI_TalonSRX or pneumatics.

All the examples here will use generic names, make sure to pick good names that make sense for your variables, classes, subsystems and commands.

# CANSparkMax or WPI_TalonSRX
### Goal: Control a CANSparkMax or WPI_TalonSRX motor controller.
### Tasks: 
1. Create a Subsystem
2. Create a Command
3. Add a JoystickButton to RobotContainer.java to bind the commands to buttons

## Sample subsystem for a CANSparkMax
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/206102396-c48d02b0-025a-4abd-9ce5-82b8da30c79d.png"> <br />

## Sample subsystem for a WPI_TalonSRX
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/206102812-4069d06f-4bac-4787-a444-1a4fc3f5811f.png"> <br />

## Sample command to set either a CANSparkMax or WPI_TalonSRX at a constant speed
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/206108480-8ec5a681-cb8b-4b91-b894-66ea9784302a.png"> <br />


## Sample command to set either a CANSparkMax or WPI_TalonSRX at a speed controlled by an Xbox Controller
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/206103785-b3ba61e9-67b0-4bca-9fba-ae4f83f890bd.png"> <br />
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/206103927-a4078bbb-e8a0-4038-b350-b6bb25c5b7b0.png"> <br />

## Using a JoystickButton in RobotContainer to schedule SpinMotorConstantly while a button is held down.
Put this inside the configureButtonBindings method inside the RobotContainer. <br />
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/206105260-31f49ae8-834c-455d-928f-69da463113b2.png"> <br />

## Assign SpinMotorVariably as a default command 
SpinMotorVariably should always run since it moves the motor whenever the joystick is moved beyond 10% of the stick's travel. Setting it as a default command means it will be automatically scheduled whenever nothing else is scheduled for the subsystem. <br />
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/206106119-3d3bd3a1-8fa9-4b9a-b474-9ed10a4aa973.png"> <br />

# configureButtonBindings() inside RobotContainer
All JoystickButtons and default commands should be setup in configureButtonBindings() function which is inside RobotContainer.java.<br />
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/206106510-8344d0c8-8f35-4ea1-86d7-ab0ac90d16ad.png"> <br />
