
# Lab Report 9: Take Control: The PID Feedback Controller

* Benjamin Lin
* Avis Chen

  04/09/2025

# Lab Summary

In this lab, we explored how a PID controller can be used to maintain a system's output at a set value through experimentation with the wheeled robot we assembled in the previous two labs. By configuring and tuning the PID parameters, we demonstrated how feedback control enables autonomous robot behavior. This lab additionally served as an introduction to Arduino's library manager and the use of objects and methods that are not included within Arduino's standard library. 

# Methods/Tests: 

_Objective: Familiarize yourself with PID control systems._

This lab will require the following equipment:

•	A Computer running Arduino IDE.

•	SparkFun Inventor’s kit

•	RedBoard

•	Ultrasonic sensor

•	Two motors

•	Motor Driver

•	Battery pack

## Part 1: PID Use

### Step 1) Install PID_v2 Library

Open ArduinoIDE and install the PID_v2 Library. This is found under Library Manager>Tools>ManageLibraries. Then search for PID_v2. Install the latest library which is developed by Brett Beauregard.

### Step 2) Modify Robot Code

Begin with a copy of your robot code from Lab8. Include the library with the following code

```c++
#include <PID_V2.h>;

double Kp, Ki, Kd;
double measurement, output, setpoint;

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT); //Creates instance before the setup function is called
```

During this define your measurement, output, setpoint, Kp, Ki, and Kd as doubles. Additionally, initialize the PID object within setup using the functions below.

``` c++
void setup() {
    myPID.SetTunings(Kp, Ki, Kd); //Initializes the PID in the setup function
    myPID.SetMode(AUTOMATIC);

    // The rest of your setup (pins and motors) here.
}
```

Lastly, call myPID.Compute() at the start of loop(). Remove any code that relies on user input to function. Compile the code and address any errors that arise before moving on to the next part. 

``` c++
void loop() {
    distanceCheck(); //Sets measurement to the distance the sonic sensor is away from an obstacle

    //Calls PID in the loop function.
    myPID.Compute();  Changes the value of output based on Kp, Ki, Kd, measurement, and setpoint

    // The rest of your loop code here (print setpoint, measurement, and output to serialmonitor. Set motor speed)
}
```


## Part 2: Keep Your Distance

### Step 1) Map the PID output to motor speed

Without modification, the code that was set up in part 1 will only allow the robot to move forward. This is because myPID.compute() outputs a value between 0 and 255 whereas our motor controller accept values in a range from -255 to 255. To correct this, use an integer variable that is mapped from the PID's output to control the motor speed instead of using the output directly.    

### Step 2) Tune the system

Modify Kp, Ki, and Kd until the robot is able to maintain a set distance from an object or wall. The method we used was to start with Ki and Kd set to zero and tune Kp in isolation. At this point Kp should be adjusted such that the robot begins to move at a reasonable speed when far away from the setpoint. If the robot drives in the opposite direction that it needs to, set the PID's mode of operation as "REVERSE" instead of "DIRECT" during declaration.

Next, set Ki to a fraction of what Kp is. Modify Ki as needed to minimize the error between the robot's set point and the position it stops moving at. With Ki implemented the robot should reach the setpoint but may oscillate around the setpoint before it comes to rest.

Last, introduce Kd at a similarly small fraction of Kp. Tweak Kp, Ki, and Kd in small increments as needed to minimize the amount of oscillations the robot performs around the setpoint. 

# Results: 

## Part 1:

Our group found that the code worked for outputting values through serial communication. The code successfully compiled and allowed for our group to continue to the controlling and tuning stage for the robot. 

To pass the distance the sonic sensor read to the PID controller we modified our distanceCheck() function. In previous labs this function was used to pass back a variable to halt the robot if an obstacle was nearby. This functionality was removed and the function now writes the distance it calculates directly to the globally declared variable measurement, which the PID controller uses as its input. 

``` c++
  measurement = (duration*.0343)/2; // Stores the distance measured by the sonic sensor in cm
```

## Part 2:

Our final tuning values for the robot's PID system were:

``` c++
double Kp = 55, Ki = 2.5, Kd = 0.2;
```

With these values the robot was able to stabilize near the setpoint within five seconds of being moved. The robot was able to reach the setpoint regardless of it started too close to or far away from the wall. 

The robot tended to overshoot by 1-2 cm and "wobble" around the setpoint before settling. Each wobble would be significantly smaller than the previous and the robot would settle after oscillating around the setpoint 3 times. An artist's recreation of this behavior is shown below.

![](https://github.com/bean-lin/BAE305-SP25-Lab9/blob/main/PIDResponseSketch.png)

_Figure 1. A sketch representing how the robot oscillated around the setpoint before settling._

# Discussion: 

The first part of our lab was useful in showing the basics of PID controlling. We were able to see how to import a PID library and initialize all the necessary components to build our controls on. After our basic PID controls were imported, we were able to retrofit our code with the PID controls and compiled the code. We found that it was able to virtually complete all the necessary steps.

During our second part, we focused on the mapping and tuning the PID to control our robot in real time. We used a methodic approach to tune the system, starting with only changing the Kp value. We then moved on to Ki and Kd to help correct error over time and dampen oscillating movements respectively. We also found that we had to switch our PID into REVERSE to keep the robot moving in the correct direction.

# Conclusion: 

This lab successfully introduced us to implementing a PID controller on an Arduino-based robot. We learned how to install and configure the PID library, integrate real-time sensor feedback, and tune the controller to achieve stable behavior. By methodically adjusting Kp, Ki, and Kd, we were able to minimize error and oscillation, allowing the robot to maintain a consistent distance from obstacles. The lab demonstrated how feedback control systems operate and reinforced the importance of careful tuning and system integration in mechatronics.