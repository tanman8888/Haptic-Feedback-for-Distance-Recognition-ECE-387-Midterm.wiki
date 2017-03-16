This is my project using 0x00: get out of standby and use internal trigger (using GO command) mode.

Link to video demonstration:  https://www.youtube.com/watch?v=tvPiTj8DIzg

If you want to work purely with the waveforms that are pre-loaded on the haptic driver, then you will want to use this mode. It is very simple to work with this mode once you know how to call the functions correctly and how to wire it up.

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/internaltirgger_bb.png)

**There was no example code for this mode, so I had to come up with all of this on my own.**

My code can be found at: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/myProject/interTriggerMode

**Code Breakdown**

** I have provided some basic notes to help with understanding the call functions in the link below:**

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/Sparkfun-Haptic-Driver-Functions

Lines 4-7
```
#include <Sparkfun_DRV2605L.h>
#include <Wire.h>
#include <Ultrasonic.h>
SFE_HMD_DRV2605L HMD;     //Is needed for the haptic driver's library
```

   -This is needed to include the haptic driver's and the ultrasonic sensor's libraries

   -The wire is needed to bus the back EMF back to the driver to ensure that the motor is operating correctly

Line 9
```
Ultrasonic Ultrasonic(12, 13);
```

   -Declares the pin that will be used for the trigger and echo pins of the ultrasonic sensor

Lines 10-11
```
int distance=0;
int average=0;
```
   -Declares variables that I used to calculate the distance. (I ended up throwing out the average method for 
    calculating the distance, but its very simple. Start a for loop to add the values from the sensor

Line 15
```
HMD.Mode(0x00); //get out of standby and use internal trigger (using GO command)
```
   -This is used to declare which type of mode you want the driver to run on

Line 16
```
HMD.MotorSelect(0x0A); //This selects the type of motor that you are using. specific to the type of ERM that I used
```
   
   -This indicates the motor that you will be using. It can be found through the calibration mode.

Line 17
```
HMD.Library(6); //This selects the library that is used for the motor that your using. change to 7 for ERM motors
```

  - This selects the library that you will use for your type of motor. ie LRA or ERM

Line 18
```
HMD.begin(); // Initiates the chip
```

   - This initializes the chip

Line 23
```
 distance=Ultrasonic.distanceRead();    //Reads the distance from the ultrasonic sensor to an object. D=(time*speed of light)/2
```
   - This calculates the distance from the sensor in cm. The equation that is going on behind the scenes above.

Lines 24-46
```
if(distance<=15&&distance>10){
  HMD.Waveform(100,42);   //This lines up a waveform
  HMD.go();               // This drives the waveforsm that were lined up
  delay(50);              // Meant to hold the vibration for a certain time period
  HMD.stop();             // This stops driving the motor
  delay(50);              // this holds the steady state before there is another waveform driven
 }
 else if(distance<=10&&distance>5){
  HMD.Waveform(41,50);
  HMD.go();
  delay(30);
  HMD.stop();
  delay(30);
 }
 else if(distance<=5&&distance>0){
  HMD.Waveform(40,40);
  HMD.go();
  delay(10);
  HMD.stop();
  delay(10);
 }
 else
 HMD.stop();
```

   - This is what distinguishes between the different waveforms and the corresponding 
     distance. HMD.Waveform(waveform, sequence) will line up the waveform that you 
     desire and the sequence at which it will drive. Page 60 on the data sheet 
     provides a table of the different waveforms and what they feel like. I have 
     provided this link towards the top of the page. I found that braking and over driving
     motor with the .stop() and .go() functions wiht just the right amount of delay will
     make the haptics more recognizable to the user. The stop call in each if statement
     could be ommited from the code, but the haptics will be less recognizable.

Lines 48-56
```
 Serial.print(distance);
 if(distance<=15&&distance>10)
 Serial.println("Vibrate");
 else if(distance<=10&&distance>5)
 Serial.println("Vibrate!");
 else if(distance<=5&&distance>0)
 Serial.println("VIBRATE!!");
 else
 Serial.println();
```

   -This was used to print to the serial port the distances that are measured and 
    whether or not the motor should be driving.

The braking and overdriving combinations makes it seem like you are accessing a different wavefrom, but you are only changing the intervals at which it drives. So it is the same waveform that drives at varying rates to make it more noticeable.

**Please note that both the enable and in pins are connected to VCC. If you read the data sheet carefully, it states that for this mode, you need to ground the in pin. However, when I did this, the motor wouldn't drive. This is why i connect it to VCC.**

I created a revision of this script to provide more meaningful feedback:https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/myProject/revisionsToInternalTriggerMode