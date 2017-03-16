![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/having%20some%20fun.png)

Link to a video demo: https://www.youtube.com/watch?v=R19BP-lYmb8&feature=youtu.be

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

Materials you will need, besides what was stated on the first page:

16x2 character LCD: https://www.sparkfun.com/products/709

   -Data sheet: https://www.sparkfun.com/datasheets/LCD/GDM1602K-Extended.pdf

Potentiometer (I used the Trimpot 10K with Knob): https://www.sparkfun.com/products/9806

   -Data sheet: https://www.sparkfun.com/datasheets/Components/General/TSR-3386.pdf

mini speaker (I used the PC Mount 12mm 2.048kHz): https://www.sparkfun.com/products/7950

   -Data sheet: http://cdn.sparkfun.com/datasheets/Components/General/cem-1203-42-.pdf

Example code that was used for the beginning stages:

  Ultrasonic: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/HC-SR04-Ultrasonic-Sensor-Example

  PWM mode: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/Sparkfun-PWM-Example

  LCD: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/LCD

**My code:** https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/myProject/havingSomeFun

I'm omitting comments for PWM mode and the ultrasonic sensor, because I've already addressed them: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/wiki/PWM-mode
so I'm simply going to point out some interesting points in this code.

Lines 9-10
```
Ultrasonic Ultrasonic(12, 13);        //This sets the pins that will control the two lights on the LCD
LiquidCrystal lcd(7, 11, 5, 4, 3, 2); //These are the pins that will control what is written on the LCD
```

   -As my notes suggest, you have to set two types of pins for the LCD to work correctly. There needs to be two pins
    that are used for the two different lights. There is a back light and a horizontal light that catches the crystals
    in it's path. The other six pins are used to convert the crystals into a liquid and draw the character that is 
    desired

Line 22
```
Serial.begin(9600);
```
   -If you use a different bode rate, then it all seems to fall apart

Lines 27-30
```
lcd.begin(16, 2);       //Initiates the two lights
  lcd.clear();            //Clear any display that may remain from a previous script
  // Print a message to the LCD.
  lcd.print("Distance in CM:");
```

  -The lcd.begin(16,2) turns on the two lights mentioned earlier. The lcd.clear() fucntion clears any remaining drawings
   on the screen. The lcd.print() function is used to draw characters to the screen.

Line 44
```
 delay(100);                //You need a delay for the ultrasonic sensor to work correclty. You cant have this too high though, because the LCD with act strangly
```
 
  -This delay is required for the ultrasonic sensor to work correctly, but if it's too high, then the LCD will act 
    strangly.

Line 68
```
 delay(100);            //This set everything into place for some reason. Without it, the system fails
```

   -I sadly can't explain why, but without this delay, the system fails.