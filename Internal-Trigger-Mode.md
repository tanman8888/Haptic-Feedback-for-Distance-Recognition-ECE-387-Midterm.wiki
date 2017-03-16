This is my project using 0x00: get out of standby and use internal trigger (using GO command) mode.

If you want to work purely with the waveforms that are pre-loaded on the haptic driver, then you will want to use this mode. It is very simple to work with this mode once you know how to call the functions correctly and how to wire it up.

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/internaltirgger_bb.png)

**There was no example code for this mode, so I had to come up with all of this on my own.**

My code can be found at: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/myProject/interTriggerMode

**Code Breakdown**
** I have provided some basic notes to help with understanding the call functions in the link below:**

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/Sparkfun-Haptic-Driver-Functions

Lines 4-7
```  pinMode(out,OUTPUT);
  Serial.begin(9600);
  HMD.Mode(0x00); //get out of standby and use internal trigger (using GO command)
  HMD.MotorSelect(0x0A); //This selects the type of motor that you are using. specific to the type of ERM that I used
  HMD.Library(6); //This selects the library that is used for the motor that your using. change to 7 for ERM motors 
  HMD.begin(); // Initiates the chip
```

   -This is needed to include the haptic driver's and the ultrasonic sensor's libraries

   -The wire is needed to bus the back EMF back to the driver to ensure that the motor is operating correctly

Line 9

   -Declares the pin that will be used for the trigger and echo pins of the ultrasonic sensor

Lines 10-11

   -Declares variables that I used to calculate the distance. (I ended up throwing out the average method for 
    calculating the distance, but its very simple. Start a for loop to add the values from the sensor

Line 16

   -This is used to declare which type of mode you want the driver to run on

Line 17
   
   -This indicates the motor that you will be using. It can be found through the calibration mode.

Line 18

  - This selects the library that you will use for your type of motor. ie LRA or ERM

Line 19

   - This 