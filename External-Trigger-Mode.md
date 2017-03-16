This is my project using 0x01 to get out of standby + use External Trigger (edge triggered) mode.

Link to video demonstration: https://www.youtube.com/watch?v=RMJfwTVknIA

If you want to work create your own haptics or alter the pre-loaded waveforms, then use this mode. You are able to drive different haptics with the output pin on the Arduino. You can also access and alter the pre-loaded waveforms. So if you know that you want a double click, but at varying intensities, then this is the mode you will want to use.

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/external%20trigger.png)

**There was no example code for this mode, so I had to come up with this on my own.**

**My code can be found at:** https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/myProject/externalTriggerMode


**I have provided some basic notes to help with understanding the call functions in the link below:**

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/Sparkfun-Haptic-Driver-Functions

**Code Breakdown**

Lines 3-12

```
#include <Sparkfun_DRV2605L.h>
#include <Wire.h>
#include <Ultrasonic.h>
Ultrasonic Ultrasonic(12, 13);
const int out=6;
int distance=0;
int average=0;

SFE_HMD_DRV2605L HMD;    //This must be included for it to work
```
   -As with the internal trigger mode, you need to declare the libraries and variables
     that you be using. The wire is needed to bus the back EMF from the motor to the 
     chip to ensure that the motor is driving correctly.

Line 16
```
HMD.Mode(0x01); //external trigger mode 
```

   -This specifies the type of mode that you are working in

Lines 17-18
```
 HMD.MotorSelect(0x0A);
  HMD.Library(6); //change to 7 for ERM motors 
```

   -You need to specify the type of motor that you are using and also the
    library that you will use for the motor. More detailed information can
    be found in other pages, or in the data sheet for the haptic driver.

Line 19
```
 HMD.begin();
```

   -This initializes the chip.

Line 24
```
distance=Ultrasonic.distanceRead();
```

   -This calculates the distance measured by the ultrasonic sensor. This is
    calculated with D=(time*speed of light)/2 and will be reported in cm.

Lines 25-44
```
if(distance<=15&&distance>10){
  digitalWrite(out,HIGH);   // This sets the trigger pin high and since our enable is connected to VCC, when trigger is high ther motor vibrates.
  //HMD.Waveform(100,42);  //optional if you want to use their waveform
  delay(50);               // The higher this value, the slower it vibrates. This is because the longer it has to wait
                           // between high and low states which correlates to less vertical movement for the mass. Hence
                           //it vibrates slower.
  digitalWrite(out,LOW);  // Turning the trigger low stops the motor
 }
 else if(distance<=10&&distance>5){
  digitalWrite(out,HIGH); //Is similar but not equivalent to HMD.go()
  //HMD.Waveform(40,50);  //optional if you want to use their waveform
  delay(10);              // The smaller the value, the faster it vibrates. altering the braking and overdriving periods
                            is how you can create your own waveforms!
  digitalWrite(out,LOW);  //Is similar but not equivalent to HMD.stop();
 }
 else if(distance<=5&&distance>0){
  digitalWrite(out,HIGH);  
  //HMD.Waveform(41,50);  //optional if you want to use their waveform
  delay(1);               // The larger the value, the slower it vibrates
  digitalWrite(out,LOW);  
 }
 else
 digitalWrite(out,LOW); 
```

   -I believe that the embedded notes that I have added is a sufficient explanation
    of what is going on. For my project I created entirely new waveforms to drive. You 
    could also alter the pre-defined waveforms, but I though it would be more beneficial
    for my project to create my own.

The difference between driving and not driving (which is different from calling .go()
and .stop() calls) is what creates the distinct haptics. I was wanting to change the 
intensity by writing analog values to the chip, however it won't put out values to the 
motor if you try this direction.




