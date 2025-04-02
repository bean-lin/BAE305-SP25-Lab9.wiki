
# Lab Report 9: Take Control: The PID Feedback Controller

* Benjamin Lin
* Avis Chen

  04/09/2025

# Lab Summary



# Methods/Tests: 

_Objective: Familiarize yourself with the Arduino IDE and Red Board (Arduino UNO)._

This lab will require the following equipment:

•	A Computer running Arduino IDE, and Chrome Browser.

•	SparkFun Inventor’s kit

o	RedBoard

o	Ultrasonic sensor

o	Two motors

o	Motor Driver

o	Battery pack

## Part 1: PID Use

### Step 1) Install PID_v2 Library

Open ArduinoIDE and install the PID_v2 Library. This is found under Library Manager>Tools>ManageLibraries. Then search for PID_v2. Install the latest library which is developed by Brett Beauregard.

### Step 2) Modify Robot Code

Begin with a copy of your robot code from Lab8. Include the library with the following code

```c++
#include <PID_V2.h>;

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT); //Creates instance before the functions are called

myPID.SetTunings(Kp, Ki, Kd); //Initializes the PID in the setup function
myPID.SetMode(AUTOMATIC);


myPID.Compute(); //Calls PID in the loop function
```

During this define your measurement, output, setpoint, Kp, Ki, and Kd as doubles.

### Step 3) Build your robot!

First, mount the DC motors to the bottom of the breadboard. Then, attach the binder clip to raise the back side of the robot. After this, mount the battery pack onto the bottom of the robot. Make sure that it does not impede or block the movement of the wheels or get in the way of the binder clip.

### Step 4) Let's drive

Take note of the minimum speed necessary to move the whole car. This will likely be different than the minimum speed to solely drive the motors found in Lab 6.

## Part 2: App development

### Step 1) Create an App Inventor 2 account

Visit [http://appinventor.mit.edu/explore/ai2/setup.html](http://appinventor.mit.edu/explore/ai2/setup.html) for instructions on account creation.

### Step 2) Create the project

Create a new project and incorporate the project member names for a unique ID. This will help ID the when downloaded. 

### Step 3) Design your app interface

In the app **Designer** workspace, designate a button for serial communication initialization, a label to display communication strings from the Arduino, and interface options for robot controls. Ensure the robot has at least 3 speeds and 4 directions (forwards, backwards, left, and right).

**Add app design screenshot**

### Step 4) ???

From the **Connectivity** section, include a **Serial** component and from the **Sensors* section, include a **Clock** element.

### Step 5) App logic

Switch to the **Blocks** section and produce the following block codes to communicate with the Arduino via Bluetooth APK app.

**Add screenshot of blocks from website**

# Results: 

## Part 1:

**Robot minimum speed input????**

The fully assembled robot is able to move forwards at a minimum of 50 out of 255 PWM (~20% Duty cycle). This is surprisingly similar to our results from Lab 6 where the minimum speed was also 50 out of 255 PWM. This indicates that the added weight of the assembled robot is not significantly different than the normal minimum motor load. However, when lowering the speed under 50, we did not notice one of the wheels moving while the other was stuck like in Lab 6.

## Part 2:

# Discussion: 

## Discussion Question:

**In Lab 6 we found out what was the minimum speed that will move the motors. What is the minimum speed that will move the complete car?**



# Conclusion: 
