# To create a new subsystem

Right-click on the subsystem folder then go to the bottom and click "Create a new class/command" <br /> 
<img width="700" alt="image" src="https://user-images.githubusercontent.com/43829793/199569262-dcd82987-8427-4186-81a5-432b75954b9f.png"> <br /> 
<br /> 
<br /> 
Search for subsystem or scroll down and select the "Subsystem (New) A robot subsystem."
<img width="700" alt="image" src="https://user-images.githubusercontent.com/43829793/199569505-4fb423c9-27a4-4061-8bcd-e6c5b59e775d.png"> <br /> 
<br /> 
<br /> 

Give the subsystem a name. (Do not put .java here, WPILib will automatically set the filetype to .java) <br /> 
The naming standard for Java classes is to capitalize the first letter of each word (**AND the first letter of the class**). No spaces or underscores. <br /> 
Note: Java standards means if the first letter is uppercase then it's likely a class but if the first letter is lowercase then it's likely a variable. <br /> 
<img width="700" alt="image" src="https://user-images.githubusercontent.com/43829793/199569882-0a02e34f-7b8a-4b4d-b303-78b9a9158528.png"> <br /> 
<br /> 
<br /> 

After you've created the subsystem file, add code to make the subsystem a Single-ton class. Merge has a standard of making classes Single-ton classes so that the instance of a subsystem can be accessed through its getInstance function instead of constantly passing the instance through constructors.
To make the class a singleclass, add the following:
 <br /> 
<img width="800" alt="image" src="https://user-images.githubusercontent.com/43829793/199574715-428e92cd-3d21-4ce0-8fe1-27412e018fbf.png">
 - Your subsystem will have a different name, replace ExampleSubsystem with the name of your subsystem.  <br /> 
 - Make sure to change the constructor of the subsystem from public to private.  <br /> 

  <br /> 
 <br /> 



# To create a new command
Right-click on the command folder then go to the bottom and click "Create a new class/command" <br /> 

<img width="700" alt="image" src="https://user-images.githubusercontent.com/43829793/199570166-c0a60614-c0f7-42b0-a959-126349788142.png"> <br /> 
<br /> 
<br /> 

Select the "Command (New) A command."

<img width="700" alt="image" src="https://user-images.githubusercontent.com/43829793/199570345-1fa75b19-d677-42e0-999b-e364c05bac74.png"> <br /> 
<br /> 
<br /> 

Give the command a name. (Do not put .java here, WPILib will automatically set the filetype to .java) <br /> 
The naming standard for Java classes is to capitalize the first letter of each word (**AND the first letter of the class**). No spaces or underscores.<br /> 
Note: Java standards means if the first letter is uppercase then it's likely a class but if the first letter is lowercase then it's likely a variable. <br /> 

<img width="700" alt="image" src="https://user-images.githubusercontent.com/43829793/199570681-c8db6a51-36c2-4ccc-b924-3e73b1f162f1.png"> <br /> 

 <br /> 
 <br /> 
 <br /> 
 <br /> 
 <br /> 
 <br /> 
 <br /> 

# What are CAN ids?
The CAN bus is a communication protocol. Many devices can use the CAN bus to communicate back and forth to the roboRio. <br /> 
We assign each device a CAN id so that we can identify the devices on the CAN bus. <br /> 
When we construct different objects in code that use the CAN bus, we must tell them the CAN id of that device. <br /> 

 <br /> 
 <br /> 
 <br /> 
 <br /> 
 <br /> 
 <br /> 
 <br /> 

# Add phoenix library to WPILib VSCode

The instructions below are copied from [CTRE's documentation](https://docs.ctre-phoenix.com/en/stable/ch05a_CppJava.html?highlight=vs#frc-c-java-add-phoenix) <br /> 

Click the WPILib icon and then click Mange Vender Libraries: <br /> 
<img width="1200" alt="image" src="https://user-images.githubusercontent.com/43829793/199587974-8a3ff088-3d3c-462e-85a4-9d4f70ed6451.png">  <br /> 
<br /> 
Click, Install new libraries (online): <br /> 
<img width="700" alt="image" src="https://user-images.githubusercontent.com/43829793/199588040-32106aa1-e7b0-4c47-af85-9174211454b5.png">  <br /> 
<br /> 
Copy-Paste this url: <br /> 
```
https://maven.ctr-electronics.com/release/com/ctre/phoenix/Phoenix-frc2022-latest.json
```
<br /> 
<br /> 
Make sure to build the code.<br /> 