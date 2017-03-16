![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/having%20some%20fun.png)

This is simply integrating multiple components the make the project more of an actual embedded system.
Once I understood how to work with both the haptic driver and also the ultrasonic sensor, it was 
apparent that it would be easy to beef the project up. It may seem like a lot, but the biggest 
problem that I was faced with was find the bode rate could run all of the components correctly.
In the previous examples, the bode rate only effects the time at which the ultrasonic sensor read.
The bode rate for the haptic driver can cover a wide range ( I wasn't able to find a rate that wouldn't work,
but I'm sure that I haven't exhausted all of the possibilities), so I never messed with it once I go the 
ultrasonic sensor to behave the way that I wanted. I also found difficulties with the delays in the system that
I was using. You have to have a delay of at least 1 ms for the ultrasonic sensor to operate correctly, but this 
delay mad the LCD operate unexpectedly. There were also issues with the lcd.clear() function that I will explain later on.

Example code that was used for the beginning stages:

  Ultrasonic: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-     Base/HC-SR04-Ultrasonic-Sensor-Example

  PWM mode: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/Sparkfun-PWM-Example

  LCD: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/LCD

**My code:** https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/myProject/havingSomeFun



