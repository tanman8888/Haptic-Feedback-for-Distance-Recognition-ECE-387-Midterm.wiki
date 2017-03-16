This is my project using //Write 0x03 to get out of standby + PWM input and analog output mode.

Link to video demonstration: https://www.youtube.com/watch?v=a7YQQZ8JqlI&feature=youtu.be

If you would like to work with PWM, then this is the mode that you want to work in. This mode 
makes it easy to vary the intensity of the vibrations, if you understand what is going on.

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/PWM.png)

Example code I worked off of: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/Sparkfun-PWM-Example

**I have provided some basic notes to help with understanding the call functions:** https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/Sparkfun-Haptic-Driver-Functions

My code: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/myProject/PWMMode

Lines 11-12
```
const int out = 6;
const int intensity=5;
```

   -The initialization of the variables and the libraries is provided in the other examples that I have provided.
    The only difference with PWM is that you need to have an "enable" signal and also an "intensity" signal. Above is 
    simply declaring the ports on the Arduino that I will use.

Lines 16-22
```
  pinMode(out,OUTPUT);
  pinMode(intensity,OUTPUT);
  Serial.begin(9600);
  HMD.Mode(0x03); //PWM INPUT 
  HMD.MotorSelect(0x0A);
  HMD.Library(6); //change to 7 for ERM motors 
  HMD.begin();
```

   -To select the PMW mode, simply use 0x03 for the mode select. The rest of this has been explained elsewhere.
    You will also have to declare what type of pins you are using.

lines 27-47
```
distance=Ultrasonic.distanceRead();
 if(distance<=15&&distance>10){
  digitalWrite(out,HIGH);
  analogWrite(intensity,100);
  delay(100);
 }
 else if(distance<=10&&distance>5){
  digitalWrite(out,HIGH);
  analogWrite(intensity,80);
  delay(100);
 }
 else if(distance<=5&&distance>0){
  digitalWrite(out,HIGH);
  analogWrite(intensity,50);
  delay(100);
 }
 else{
 digitalWrite(out,LOW);
 analogWrite(intensity,0);
 }
 delay(100);
```
   -You need to have both an "enable" signal and an "intensity" signal. For there to
    even be output values, the enable pin needs to be high. To control the intensity of
    the vibrations, you can vary the analog output from pin 6 of the Arduino. For very 
    intense vibrations, write an analog value of 0. If you want a light vibration, then
    write a value close to 255. A value of 255 will actually not drive a motor. So the lower
    the analog "intensity" value, the harder the motor will vibrate. This was a struggle to 
    figure out, since the data sheet really didn't explain this aspect very well. If you want 
    the motor to quit receiving a signal in total, then the "enable" pin should be set to low
    and the "intensity" should be written as 255. Varying the delays and driving and braking
    can allow you to create your own waveforms. Writing different "intensity" values will
    alter the way that you recognize the haptics, but it doesn't allow you to create unique
    vibrations