# Create a new project

Follow the numbers and create a new project using the Romi - CommandBased

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/43829793/197934409-5dd93125-8f08-4f8d-8f83-0077181c6ea0.png">
<br />
<br />
<img width="800" alt="image" src="https://user-images.githubusercontent.com/43829793/197934539-bbdc7714-4cb2-41f3-a77c-2026688b3ffe.png">
<br />
<br />
<img width="800" alt="image" src="https://user-images.githubusercontent.com/43829793/197940972-9d38850c-744c-4c0d-881d-e33bd1b963c3.png">
<br />
<br />
<img width="1400" alt="image" src="https://user-images.githubusercontent.com/43829793/197934837-f8df87bb-38e6-4ae2-825d-73cc4d3f3550.png">

# RomiDrivetrain
This project has already prepared the drivetrain subsystem for us. Take a look at RomiDrivetrain:
<img width="1300" alt="RomiDrivetrain" src="https://user-images.githubusercontent.com/43829793/198130614-861376ec-d2c7-4d6c-b596-aa548ea1f0e1.png">

1. It extends SubsystemBase to make it a Subsystem.
2. It constructs 2 Sparks to control the left and right motors of the drivetrain. These are on PWM channels 0 and 1 for Romi.
3. It constructs a DifferentialDrive object.
4. It inverts the right-side motor.
5. It creates a public function that uses the arcadeDrive function of the DifferentialDrive class to drive the Romi.

## ArcadeDriveCommand
The subsystem is ready but to drive the robot we need an ArcadeDriveCommand to use the subsystem. <br />
<br />
Start by creating a Command file (right-click on the commands folder and click create a new class/command):<br />
![image](https://user-images.githubusercontent.com/43829793/197936344-888460bc-c4b6-4dc5-a6f5-68ac2d3d55c7.png)
<br />
<br />
<img width="800" alt="image" src="https://user-images.githubusercontent.com/43829793/197936475-0f5ef8ec-0722-450b-a11d-c7899f15641f.png">
<br />
<br />
<img width="800" alt="image" src="https://user-images.githubusercontent.com/43829793/197936539-a9056f8b-ca0f-4ff4-b8a8-a75b148c1c1d.png">
<br />
<br />
Write the ArcadeDriveCommand as follows (there are explanations below the image):<br />
<img width="1500" alt="image" src="https://user-images.githubusercontent.com/43829793/197937724-63a8e9aa-910d-406b-8ae0-071373f3f929.png">
<br />
1. extends CommandBase making this a command
2. Creates some instance variables to store the instance of the subsystem and the driver joystick
3. Gets the instances of the joystick and subsystem from constructor and assigns them to the previously created variables
4. Add the subsystem as the requirement for this command
5. In the execute function, the Joystick class has a function called getRawAxis to get the position of the joystick. This function requires the axis, so we pass it XboxController.Axis.kLeftY.value (or kRightX).
6. Lastly, the arcadeDrive function is passed the values of the Joystick to move the robot, which happens every 20ms.

<br />
<br />
<br />
Now we need to declare how this command should be scheduled. We will set this command as the default command so that whenever nothing is scheduled for the RomiDrivetrain subsystem, this command will be scheduled.
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/43829793/197939353-e0e6654a-11b2-452f-9a70-252e32f9c5eb.png">
<br />
<br />
1. configureButtonBindings is where we define all the driver inputs <br />
2. We create a Joystick on the first index as the driver joystick <br />
3. We construct the ArcadeDriveCommand and pass the joystick and the subsystem <br />
4. We set the ArcadeDriveCommand as the default command for this subsystem <br />
<br />
<br />
<br />
Now try it out! Drive the robot around.
<br />
<br />

# Practice: Control an LED

Your turn! You will try to make a LEDSubsystem, commands and bind them to buttons on the Joystick to control the LED on the romi.<br />
<br />
Here are the instructions: <br />
1. Create an LEDSubsystem ([Check here if you need a reminder](https://github.com/ErikCald/ReadMeTutorials/wiki/Romi-Command-Based-Tutorial-1#need-to-create-a-new-commmandsubsystem)) <br />
  a. Construct 2 DigitalOutput objects at the top: <br />
`private DigitalOutput m_greenLed = new DigitalOutput(1)` <br />
`private DigitalOutput m_redLed = new DigitalOutput(2)`<br />
  b. Make 2 functions to control the LEDS as follows: <br />

![image](https://user-images.githubusercontent.com/43829793/197943362-7315da8c-2ca0-4080-a555-000a8eed0b58.png)

2. Create some commands to control the LEDs using the 2 functions you wrote above. Make the following:<br />
  a. A command that turns the green LED on when the command is first scheduled and off when the command ends<br />
  b. A command that takes a Boolean in the constructor to turn the LED on or off, then it sets the red LED to the Boolean when the command is first scheduled.<br />

3. Construct your new subsystem in RobotContainer right below the RomiDrivetrain<br />
![image](https://user-images.githubusercontent.com/43829793/197948119-d7af22ac-d3b8-4474-a63b-e911a07ff7fb.png) <br />

4. Bind these commands to some buttons. Remember the JoystickButton class: `new JoystickButton(driverStick, XBoxController.Button.kA.value).whenPressed(PUT COMMAND HERE)`. Play around with the alternate functions to `whenPressed` like `whileHeld` <br />
<br />

Don't look at these until you've tried it on your own. <br />
This is what your LEDSubsystem should look like once you're done:<br />
https://drive.google.com/file/d/1dZPddMZi5RnXIA2YVFQHGahje83MmcBP/view?usp=sharing <br />

This is what your commands could look like when you're done: <br />
https://drive.google.com/file/d/1kTOeEwOnGI7FypmbmWgnM3qLNAudFPgk/view?usp=sharing <br />
https://drive.google.com/file/d/1-3n9vjnhxYgtDDON6SF9k0SxVj7YhDsl/view?usp=sharing <br />

This is what configureButtonBindings in RobotContainer could look like:<br />
https://drive.google.com/file/d/1W6Ac7pQAk1ZOWzYyy80svUOdeYBmZP35/view?usp=sharing <br />




<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />


# Need to create a new Commmand/Subsystem?
Right click the folder you want the file in. <br />
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/197944582-879682ee-bc8c-423c-b7cb-b39a6a218807.png"> <br />
 <br />
Click either Command or Subsystem. You might need to scroll down to see the subsystem. <br />
<img width="900" alt="image" src="https://user-images.githubusercontent.com/43829793/197944783-af3e9941-7710-4b37-99bb-bddf3f9f382d.png"> <br />
<br />
Name the file<br />
<img width="700" alt="image" src="https://user-images.githubusercontent.com/43829793/197945021-d134a9c7-04a5-476c-9da5-5596b5cc60e9.png"><br />









