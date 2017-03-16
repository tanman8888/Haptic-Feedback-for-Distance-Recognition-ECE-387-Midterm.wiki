![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/HC-SR04.jpg)

I chose to use the HC-SR04 because of how easy the libraries are to use. It's very straight forward to use and adds an element of environmental awareness to a project. It runs on 5 V and only requires two input pins on the Arduino. This sensor simply puts out an utrasonic frequency at rapid intervals and if the signal hits an object, then it will bounce back and the time will be recorded. The distance can then be calculate with the formula:

                                           Distance=(time*speed of light)/2

This formula provides the distance in centimeters. The function Ultrasonic.distanceRead() will actually perform this calculation. I have provided a link below for the data sheet, if you are more interested in how it works.

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Documentation/HCSR04%20ultrasonic%20sensor.pdf

The sensor's ranging distance is 2cm-4m. It seems to break down if there is an object very close to the sensor and give either negative values or random values entirely. i tinkered around with methods to try to avoid situations like this, but didn't seem to find anything that would be useful to my specific problem. I first created an algorithm to calculate the average distances over a short period of time, while throwing out negative values because distance shouldn't be negative for this situation. Second, I tried to set the bod rate low enough in hopes that if there were any negative values, that it would simply skip over them. This was the wrong approach entirely. My final solution  was to set my bod rate high enough so that there wouldn't be a noticeable vibration output. This worked quite well to cover up the flaws in the ultrasonic sensor's design.

Below is a link to the example code that is provided through the Arduino library.

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/HC-SR04-Ultrasonic-Sensor-Example

