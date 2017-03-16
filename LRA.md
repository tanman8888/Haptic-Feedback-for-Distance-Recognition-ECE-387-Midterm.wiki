![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/VibrationMotor.jpg)

Linear resonant actuators (LRAs) are these cool little vibration motors that can be incorporated into an unimaginable amount of projects, yet they are very basic. These motors simply consist of a mass that is attached to a spring. As  a varying current flows through the spring, the mass will move up and down. This creates a sensation of vibration to the user. 

If you are interested in finding out more about this actuator, then the data sheet is provided below.

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Documentation/lra%20motor.pdf

When I was doing my research on what type of motors to use, there wasn't any negative feedback provided, so I thought that they would be rather easy to work with. However, this wasn't the case. The motor itself is very well built and compact, but the problems arise with the connecting wires. The wires have such a small gauge, that it makes it hard to work with them reliably.

1) You can't simply push the wires into a breadboard, because they will fall out as the motor vibrates. 

2) You can't wrap the wires around other wires to connect them to the breadboard, because it is unreliable and will eventually break off the wires. The connections were loose and re-twisting the wires made them fray at the connection points on the motor and they fell off

3) Most people online solder the motor to the header pins on the driver, but I still ran into the problem of the wires fraying and falling apart.

4) My final solution was to "pin" the wires into place with a cut off ends to a jumper cable. This seemed to work the most reliably for my particular project. I was able to move it around on the breadboard pretty easily, while also keeping a good connection.

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/broken%20lra.jpg)